`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B holds 21,726 functions from `0x7000600000` to `0x7000bfffff`. 5,551 carry their own evidence: 1 is named by a symbol or an import, and the rest quote a string, a file name or a library. The other 16,175 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

5,551 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7000600000</code> – <code>0x700063ffff</code> · 341 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000600dc0` | `0x90` | 14 | guarded lazy init returning the `std::string` `"FluxHandle<>"` at class data +`0xc0` | body read (batch main-019) |
| `0x7000601a6c` | `0x188` | 3 | builds the handle debug text "!!(%s deleted object) RC:%d <&Handle0x%10x>" from the reference cou... | body read (batch main-019) |
| `0x7000601bf4` | `0x1c4` | 1 | builds a Describe debug dump through `f_7000607000` and `f_70005e9c30` | body read (batch 042) |
| `0x7000601f40` | `0x70` | 0 | serialises the "Null Handle" text at +`0x545` for the handle field reached through +`0x6b8` (slot 212) | body read (batch main-019) |
| `0x70006031ac` | `0x254` | 1 | drives the FHEM handle-manager report: walks the handle block and writes the dump through fwrite | body read (batch main-019) |
| `0x7000603400` | `0x558` | 1 | prints the handle-manager statistics: "FHEM:Total ACTIVE: %d", "FHEM:Available : %d", "FHEM:Reque... | body read (batch main-019) |
| `0x7000603bcc` | `0x14` | 2 | vector length-error wrapper for the +`0x4c0` container, then tail-calls `f_7000603be0` | body read (batch main-019) |
| `0x7000606a30` | `0x2e0` | 2 | writes a JSON array using snprintf-formatted keys and `f_70005dd430` | body read (batch 042) |
| `0x7000606ecc` | `0xb4` | 1 | late init of the "FluxPool" at +`0x120`: builds it through `f_700055afd0`/`f_700055b900` while the poin... | body read (batch main-019) |
| `0x7000607000` | `0x90` | 15 | guarded lazy init returning the `std::string` `"Method_Describe"` at class data +`0x140` | body read (batch main-019) |
| `0x7000607090` | `0x90` | 3 | guarded lazy init returning the `std::string` `"Method_OnDestroyNode"` at class data +`0x180` | body read (batch main-019) |
| `0x7000607120` | `0x90` | 4 | guarded lazy init returning the `std::string` `"Method_FluxNodeGroup"` at class data +`0x190` | body read (batch main-019) |
| `0x70006071b0` | `0x90` | 38 | guarded lazy init returning the `std::string` `"Method_Update"` at class data +`0x1a0` | body read (batch main-019) |
| `0x7000607240` | `0x90` | 6 | guarded lazy init returning the `std::string` `"Method_SetupShaders"` at class data +`0x1b0` | body read (batch main-019) |
| `0x70006072d0` | `0x90` | 50 | guarded lazy init returning the `std::string` `"Method_Render"` at class data +`0x1c0` | body read (batch main-019) |
| `0x7000607360` | `0x90` | 5 | guarded lazy init returning the `std::string` `"Method_RenderDeferred"` at class data +`0x1d0` | body read (batch main-019) |
| `0x70006073f0` | `0x90` | 1 | guarded lazy init returning the `std::string` `"Method_PreRender"` at class data +`0x1e0` | body read (batch main-019) |
| `0x7000607480` | `0x90` | 23 | guarded lazy init returning the `std::string` `"Method_RenderTool"` at class data +`0x1f0` | body read (batch main-019) |
| `0x7000607510` | `0x90` | 13 | guarded lazy init returning the `std::string` `"Method_PostLoadNotify"` at class data +`0x210` | body read (batch main-019) |
| `0x70006075a0` | `0x90` | 53 | guarded lazy init returning the `std::string` `"Method_NLjson"` at class data +`0x220` | body read (batch main-019) |
| `0x7000607630` | `0x90` | 4 | guarded lazy init returning the `std::string` `"Method_Residency"` at class data +`0x240` | body read (batch main-019) |
| `0x70006076c0` | `0x90` | 5 | guarded lazy init returning the `std::string` `"Method_Broadcaster"` at class data +`0x250` | body read (batch main-019) |
| `0x7000607778` | `0x168` | 2 | formats a message with vsnprintf then calls `f_700055a490` for archive load | body read (batch 042) |
| `0x70006078e4` | `0x19c` | 2 | reports allocator/timing statistics through "MemoryUsed (%s): %d bytes (%d kb) (%d mb)" and FluxM... | body read (batch main-019) |
| `0x7000607a80` | `0x90` | 6 | guarded lazy init returning the `std::string` `"Method_SceneAssociation"` at class data +`0x3c0` | body read (batch main-019) |
| `0x7000607b10` | `0x90` | 8 | guarded lazy init returning the `std::string` "FluxNodeArchive" at class data +`0x3d0` | body read (batch main-019) |
| `0x7000607ba0` | `0x270` | 5 | builds the node's "Members" list: opens the class broker via `f_700060efe0`, then adds members with... | body read (batch main-019) |
| `0x70006082b0` | `0x76c` | 0 | saves a scene to a `".json"` file: builds the path with strlen, serialises the node at +`0x2f8`/+`0x300` | body read (batch main-019) |
| `0x7000608e58` | `0x16c` | 1 | calls FluxNodeArchive::Load on the archive held at +`0x2f8` | body read (batch 042) |
| `0x7000608fc4` | `0x1cc` | 3 | loads a node archive, naming the file in the "FluxNodeArchive::Load (%s)" log line | body read (batch main-019) |
| `0x7000609e30` | `0x260` | 9 | loads the FluxNodeArchive and posts Method_SceneAssociation | body read (batch 042) |
| `0x700060a090` | `0x100` | 3 | iterates the "FluxNodeArchive" registry at +`0x3b8` under the +`0x3d8` guard, resetting the caller's... | body read (batch main-019) |
| `0x700060a190` | `0x210` | 3 | scene-association pass that first ensures the `"Method_SceneAssociation"` label at +`0x3c0`, then rec... | body read (batch main-019) |
| `0x700060a3a0` | `0x214` | 4 | second archive load path posting Method_SceneAssociation after `f_70005f7220` | body read (batch 042) |
| `0x700060a5b4` | `0x1f4` | 0 | reads the "Filename", "ReadOnly" and "ClassRestrictions" properties for the node, then loads via... | body read (batch main-019) |
| `0x700060a7a8` | `0x1d0` | 1 | parses JSON text into an object, logging pool address and destruction | body read (batch 042) |
| `0x700060a978` | `0x198` | 2 | parses a JSON document into the node tree via `f_700060ab10` | body read (batch 042) |
| `0x700060ab10` | `0xc60` | 2 | big node loader/factory: reads "Label"/"ClassRestrictions" and builds "ManagedNodes for %s" FluxN... | body read (batch main-019) |
| `0x700060b770` | `0x210` | 1 | applies loaded values and fires Method_PostLoadNotify | body read (batch 042) |
| `0x700060bb6c` | `0x1c4` | 1 | runs Method_NLjson on the node then calls `f_7000600fbc` | body read (batch 042) |
| `0x700060bd30` | `0x1f0` | 4 | tears down the archive: frees nodes and FluxNodeArchive handles | body read (batch 042) |
| `0x700060bf20` | `0xb0` | 0 | guards a recursive traversal, logging RECURSION DETECTED on repeats | body read (batch 042) |
| `0x700060c320` | `0x140` | 2 | swaps and applies an environment changer via `f_7001a50ff0` | body read (batch 042) |
| `0x700060c460` | `0x12c` | 1 | looks up a "FluxNodeArchive" by name: strcmp against the entries of the +`0x3d0` registry | body read (batch main-019) |
| `0x700060c58c` | `0x254` | 0 | registers the "Scene" node type: builds its method tables via `f_700060c7e0`/`f_700060c9f0` and friends | body read (batch main-019) |
| `0x700060c7e0` | `0x210` | 1 | clone of the broadcaster node in the Scene table: `0x30` bytes via operator new, name from `f_700060`... | body read (batch main-019) |
| `0x700060c9f0` | `0x310` | 1 | clone of the FluxNodeGroup node in the Scene table: `0x50` bytes, compared via `f_700060de20` | body read (batch main-019) |
| `0x700060cd00` | `0x210` | 1 | clone of the NLjson node in the Scene table: `0x30` bytes via operator new, name from `f_70006075a0` | body read (batch main-019) |
| `0x700060cf10` | `0x210` | 1 | clone of the attribute node in the Scene table: `0x30` bytes, name from the `"Method_Attribute"` acce... | body read (batch main-019) |
| `0x700060d120` | `0x210` | 1 | clone of the ImGui node in the Scene table: `0x30` bytes, then the Dear ImGui helper `f_700061cd50` | body read (batch main-019) |
| `0x700060d330` | `0x210` | 1 | clone of the update node in the Scene table: `0x30` bytes, name from the `"Method_Update"` accessor | body read (batch main-019) |
| `0x700060d540` | `0x210` | 1 | clone of an ImGui-widget node in the Scene table: `0x30` bytes via operator new then `f_700061ccc0` | body read (batch main-019) |
| `0x700060d750` | `0x204` | 1 | clone of the destroy-notify node (`"Method_OnDestroyNode"`), then tail-calls the empty stub f_70006... | body read (batch main-019) |
| `0x700060d954` | 0x4 | 1 | frees the node object (tail to free); slot 1 of the Scene table's node vtable `0x7002184b18` | body read (batch main-019) |
| `0x700060d990` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184b18` | body read (batch main-019) |
| `0x700060da6c` | 0x4 | 0 | tail-calls the `"Method_Broadcaster"` name accessor `f_70006076c0` (slot 3) | body read (batch main-019) |
| `0x700060db20` | `0x7c` | 0 | destructor of the FluxNodeGroup interface: installs the vtable from +`0x830`, releases the +`0x40` me... | body read (batch main-019) |
| `0x700060db9c` | `0x88` | 0 | deleting destructor: +`0x830` vtable install, +`0x40` release via `f_700054b114`, then tail-calls free | body read (batch main-019) |
| `0x700060dc5c` | 0x4 | 1 | slot 3 of the Scene table's FluxNodeGroup vtable: tail-calls the `"Method_FluxNodeGroup"` accessor... | body read (batch main-019) |
| `0x700060df60` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 1 of vtable `0x7002184bd0` | body read (batch main-019) |
| `0x700060df9c` | 0x4 | 0 | frees the object at `x0` (tail to free); slot 5 of vtable `0x7002184bd0` | body read (batch main-019) |
| `0x700060e010` | 0x4 | 0 | tail-calls the `"Method_NLjson"` name accessor `f_70006075a0` (slot 3) | body read (batch main-019) |
| `0x700060e124` | 0x4 | 0 | tail-calls the `"Method_Attribute"` name accessor `f_70006104f0` (slot 3) | body read (batch main-019) |
| `0x700060e550` | `0x15c` | 2 | allocates aligned storage, reporting MemAlign failure, then `f_700060e6ac` | body read (batch 042) |
| `0x700060e6ac` | `0x14` | 1 | reports a vector length error: passes the +`0x4c0` `std::vector` member to the length_error helper, t... | body read (batch main-020) |
| `0x700060e704` | `0x1c` | 0 | virtual thunk: reads the vtable pointer at +`0x20` and tail-dispatches through slot 2 (a Method_ImG... | body read (batch main-020) |
| `0x700060e720` | 0x4 | 0 | tail-calls `f_700061ccc0`, the Dear ImGui routine, for slot 3 of the Method_ImGuiTree vtable (5 lin... | body read (batch main-020) |
| `0x700060e818` | `0x1c` | 0 | virtual thunk for the Method_Update vtable: tail-dispatches through the +`0x20` member's slot 2 | body read (batch main-020) |
| `0x700060e834` | 0x4 | 0 | tail-calls `f_70006071b0`, the routine that uses `"Method_Update"`, for slot 3 of that vtable | body read (batch main-020) |
| `0x700060e92c` | `0x1c` | 0 | virtual thunk: dispatches through the vtable pointer at +`0x20`, slot 2 of the Method_ImGui class | body read (batch main-020) |
| `0x700060e948` | 0x4 | 0 | tail-calls `f_700061ccc0` (Dear ImGui) as slot 3 of the Method_ImGui vtable at `0x7002184cf8` | body read (batch main-020) |
| `0x700060ea40` | `0x1c` | 0 | virtual thunk for the Method_OnDestroyNode class: tail-dispatches through the +`0x20` member's slot 2 | body read (batch main-020) |
| `0x700060ea5c` | 0x4 | 0 | tail-calls `f_7000607090`, the routine that uses `"Method_OnDestroyNode"`, for slot 3 of that vtable | body read (batch main-020) |
| `0x700060eb10` | `0x10` | 0 | getter: returns 1 when the FluxNodeArchive's +`0x100` member is non-null, else 0 | body read (batch main-020) |
| `0x700060eb20` | `0x90` | 0 | lazy singleton accessor returning the static FluxNodeArchive at +`0x3d0` (guard byte at +`0x3d8`) | body read (batch main-020) |
| `0x700060ebb0` | `0xf4` | 0 | destroys a FluxNodeArchive: frees the +`0xa8` member via `f_700054a348`, then releases the +`0x3d0` sta... | body read (batch main-020) |
| `0x700060eecc` | `0x114` | 2 | tests bit 11 of the +`0x5c`/+`0x5e` flag word, then builds the FluxNodeArchive entry via `f_7000600e5c`... | body read (batch main-020) |
| `0x700060efe0` | `0x1b8` | 1 | registers the FluxNodeArchive class label and member tags via `f_7000600d10`/`f_7000601de8`, then pri... | body read (batch main-020) |
| `0x700060f1f0` | `0x170` | 2 | string-keyed lookup in the +0x8 tree using strcmp and operator new | body read (batch 042) |
| `0x700060f3f0` | `0x1d0` | 3 | nlohmann detail::iter_impl::operator->: picks the object or array iterator from m_type and assert... | body read (batch main-020) |
| `0x700060fa30` | `0x1c0` | 1 | nlohmann detail::iter_impl::operator== comparing two iterator positions, with operator++ tail-cal... | body read (batch main-020) |
| `0x7000610248` | `0x18` | 2 | vector length-error reporter: hands the +`0x4c0` vector member to `f_700000e650` and returns | body read (batch main-020) |
| `0x70006104f0` | `0x90` | 70 | lazy singleton accessor for the `"Method_Attribute"` table object at +`0x3f8` (guard byte at +`0x400`);... | body read (batch main-020) |
| `0x70006105f4` | `0x33c` | 1 | builds the label table: allocates with operator new from the thread-local memory pool and fills i... | body read (batch main-020) |
| `0x7000610b10` | `0x210` | 2 | fills the `"Method_Attribute"` table at +`0x400` under its static guard, building entries with f_7000... | body read (batch main-020) |
| `0x7000610d20` | `0x610` | 8 | property walker over float, int32, bool, Vec2, Vec3 and Vec4 attributes | body read (batch 042) |
| `0x7000611330` | `0x6c` | 1 | int32 attribute converter: resolves the int32 type via `f_7000549f20` and writes the text through t... | body read (batch main-020) |
| `0x700061139c` | `0x1f4` | 1 | visits an int32 property, reading the class at +`0xd08` | body read (batch 042) |
| `0x7000611590` | `0x5f0` | 10 | walks all six attribute types and snaps values via `f_70005f43e0` | body read (batch 042) |
| `0x7000611b80` | `0x1f0` | 2 | visits a float property through `f_7000601320` | body read (batch 042) |
| `0x7000611d70` | `0x5e0` | 16 | editor property walker over the six attribute types | body read (batch 042) |
| `0x7000612350` | `0x6c` | 2 | bool attribute converter: resolves the bool type via `f_7000549fb0` and stores the value through th... | body read (batch main-020) |
| `0x70006123bc` | `0x1f4` | 1 | visits a bool property, reading the class at +`0xd08` | body read (batch 042) |
| `0x70006125b0` | `0x600` | 2 | walks all attribute types when the +`0x60` pointer is set | body read (batch 042) |
| `0x7000612bb0` | `0x6c` | 2 | Vec2 attribute converter: uses the Vec2 type descriptor `f_7000619b90` and the +`0x250` name helper | body read (batch main-020) |
| `0x7000612c1c` | `0x1f4` | 2 | visits a Vec2 property, reading the class at +`0xd08` | body read (batch 042) |
| `0x7000612e10` | `0x780` | 6 | largest walker, 528 lines over the six attribute types | body read (batch 042) |
| `0x7000613590` | `0x6c` | 2 | Vec3 attribute converter: uses the Vec3 descriptor `f_7000619f20` and writes through +`0x250` | body read (batch main-020) |
| `0x70006135fc` | `0x1f4` | 3 | visits a Vec3 property, reading the class at +`0xd08` | body read (batch 042) |
| `0x70006137f0` | `0x770` | 4 | property walker used by texture and asset loads, six types | body read (batch 042) |
| `0x7000613f60` | `0x6c` | 2 | Vec4 attribute converter: uses the Vec4 descriptor `f_700061a2f0` and writes through +`0x250` | body read (batch main-020) |
| `0x7000613fcc` | `0x1f4` | 2 | visits a Vec4 property with 136 inline ops | body read (batch 042) |
| `0x70006141c0` | `0x70` | 1 | Mat33 attribute converter: Mat33 descriptor `f_700061aa20` plus the +`0x250` name helper; 33 lines wi... | body read (batch main-020) |
| `0x7000614230` | `0x70` | 1 | Mat34 attribute converter: Mat34 descriptor `f_700061aab0` plus the +`0x250` name helper | body read (batch main-020) |
| `0x70006142a0` | `0x870` | 12 | largest walker: 585 lines over the six attribute types | body read (batch 042) |
| `0x7000614b10` | `0x6c` | 3 | Mat44 attribute converter: Mat44 descriptor `f_700061ad00` plus the +`0x250` name helper; 3 callers | body read (batch main-020) |
| `0x7000614b7c` | `0x1f4` | 15 | visits a Mat44 property through `f_700061ad00` | body read (batch 042) |
| `0x7000614e80` | `0x6f0` | 1 | property walker that exits early when +`0x60` is null | body read (batch 042) |
| `0x7000615570` | `0x6c` | 2 | YOBB attribute converter: YOBB descriptor `f_700061b1a0` plus the +`0x250` name helper | body read (batch main-020) |
| `0x70006155dc` | `0x1f4` | 1 | visits a YOBB property through `f_700061b1a0` | body read (batch 042) |
| `0x7000615840` | `0x654` | 15 | walks properties then writes back through `f_70005f4380` | body read (batch 042) |
| `0x7000615e94` | `0x1ec` | 2 | visits a FluxHandle property through `f_7000600dc0` | body read (batch 042) |
| `0x7000616860` | `0x70` | 1 | BSphere attribute converter: uses the BSphere descriptor `f_700061b110` and the +`0x250` name helper | body read (batch main-020) |
| `0x70006168d0` | `0x6c` | 1 | `std::string` attribute converter: resolves the string type via `f_700054a040` and writes it through... | body read (batch main-020) |
| `0x700061693c` | `0x1f4` | 2 | visits a FluxLabel property via `f_7000549e00` | body read (batch 042) |
| `0x7000616b30` | `0x82c` | 1 | switches on the type at +0x4 then walks six attribute kinds | body read (batch 042) |
| `0x70006173ac` | 0x4 | 0 | tail-calls `f_700061ccc0` (Dear ImGui) for slot 3 of the Method_ImGui vtable at `0x7002184db0` | body read (batch main-020) |
| `0x7000617460` | `0x110` | 2 | string-keyed label lookup using strcmp, inserting a new entry | body read (batch 042) |
| `0x7000617570` | `0x90` | 0 | slot 0 of the int32 attribute vtable: tags the type from the +`0x888` entry at +`0x10`, releases the... | body read (batch main-020) |
| `0x7000617600` | `0x80` | 0 | slot 1 of the int32 attribute vtable: same type-tag set-up, then tail-calls `f_70005fb3f0` | body read (batch main-020) |
| `0x7000617680` | `0x288` | 0 | attribute getter for an int32 member via `f_700061ca00` | body read (batch 042) |
| `0x7000617910` | `0x90` | 0 | slot 0 of the float attribute vtable: tags the type from the +`0x890` entry at +`0x10` and finishes v... | body read (batch main-020) |
| `0x70006179a0` | `0x80` | 0 | slot 1 of the float attribute vtable: type-tag set-up from +`0x890`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000617a20` | `0x288` | 0 | attribute getter for a float member via `f_700061ca00` | body read (batch 042) |
| `0x7000617cb0` | `0x90` | 0 | slot 0 of the bool attribute vtable: tags the type from the +`0x898` entry and finishes via f_70006... | body read (batch main-020) |
| `0x7000617d40` | `0x80` | 0 | slot 1 of the bool attribute vtable: type-tag set-up from +`0x898`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000617dc0` | `0x288` | 0 | attribute getter for a bool member via `f_700061ca00` | body read (batch 042) |
| `0x7000618050` | `0x90` | 0 | slot 0 of the Vec2 attribute vtable: tags the type from the +`0x8a0` entry and finishes via f_70006... | body read (batch main-020) |
| `0x70006180e0` | `0x80` | 0 | slot 1 of the Vec2 attribute vtable: type-tag set-up from +`0x8a0`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000618160` | `0x288` | 0 | attribute getter for a Vec2 member via `f_700061ca00` | body read (batch 042) |
| `0x70006183f0` | `0x90` | 0 | slot 0 of the Vec3 attribute vtable: tags the type from the +`0x8a8` entry and finishes via f_70006... | body read (batch main-020) |
| `0x7000618480` | `0x80` | 0 | slot 1 of the Vec3 attribute vtable: type-tag set-up from +`0x8a8`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000618500` | `0x290` | 0 | attribute getter for a Vec3 member via `f_700061ca00` | body read (batch 042) |
| `0x70006187a0` | `0x90` | 0 | slot 0 of the Vec4 attribute vtable: tags the type from the +`0x8b0` entry and finishes via f_70006... | body read (batch main-020) |
| `0x7000618830` | `0x80` | 0 | slot 1 of the Vec4 attribute vtable: type-tag set-up from +`0x8b0`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x70006188b0` | `0x298` | 0 | attribute getter for a Vec4 member via `f_700061ca00` | body read (batch 042) |
| `0x7000618b50` | `0x90` | 0 | slot 0 of the Mat44 attribute vtable: tags the type from the +`0x8b8` entry and finishes via f_7000... | body read (batch main-020) |
| `0x7000618be0` | `0x80` | 0 | slot 1 of the Mat44 attribute vtable: type-tag set-up from +`0x8b8`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000618c60` | `0x2c8` | 0 | attribute getter for a Mat44 member via `f_700061ca00` | body read (batch 042) |
| `0x7000618f30` | `0x90` | 0 | slot 0 of the YOBB attribute vtable: tags the type from the +`0x8c0` entry and finishes via f_70006... | body read (batch main-020) |
| `0x7000618fc0` | `0x80` | 0 | slot 1 of the YOBB attribute vtable: type-tag set-up from +`0x8c0`, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000619040` | `0x290` | 0 | attribute getter for a YOBB member via `f_700061ca00` | body read (batch 042) |
| `0x70006192e0` | `0xc0` | 0 | slot 0 of the FluxHandle attribute vtable: tags the type from +`0x8c8` and describes the handle at... | body read (batch main-020) |
| `0x70006193a0` | `0xb0` | 0 | slot 1 of the FluxHandle attribute vtable: tag set-up plus the +`0x18` handle walk, then tail f_700... | body read (batch main-020) |
| `0x7000619450` | `0x2d4` | 0 | attribute getter for a FluxHandle member via `f_700061ca00` | body read (batch 042) |
| `0x7000619730` | `0xa0` | 0 | slot 0 of the FluxLabel attribute vtable: tags the type from +`0x8d0` and copies the label owned at... | body read (batch main-020) |
| `0x70006197d0` | `0x90` | 0 | slot 1 of the FluxLabel attribute vtable: tag set-up and label copy, then tail `f_70005fb3f0` | body read (batch main-020) |
| `0x7000619860` | `0x294` | 0 | attribute getter for a FluxLabel member via `f_7000549e00` | body read (batch 042) |
| `0x7000619b00` | `0x90` | 13 | guarded one-time initialisation of the static table at +`0x410` | body read (batch 042) |
| `0x7000619b90` | `0x90` | 15 | lazy singleton accessor returning the Vec2 Flux type descriptor at +`0x418` (guard byte at +`0x420`) | body read (batch main-020) |
| `0x7000619f20` | `0x90` | 16 | lazy singleton accessor returning the Vec3 Flux type descriptor at +`0x428` (guard byte at +`0x430`) | body read (batch main-020) |
| `0x700061a2f0` | `0x90` | 15 | lazy singleton accessor returning the Vec4 Flux type descriptor at +`0x438` (guard byte at +`0x440`) | body read (batch main-020) |
| `0x700061aa20` | `0x90` | 12 | lazy singleton accessor returning the Mat33 Flux type descriptor at +`0x488` (guard byte at +`0x490`) | body read (batch main-020) |
| `0x700061aab0` | `0x90` | 12 | lazy singleton accessor returning the Mat34 Flux type descriptor at +`0x498` (guard byte at +`0x4a0`) | body read (batch main-020) |
| `0x700061ad00` | `0x90` | 15 | lazy singleton accessor returning the Mat44 Flux type descriptor at +`0x4a8` (guard byte at +`0x4b0`) | body read (batch main-020) |
| `0x700061b110` | `0x90` | 12 | lazy singleton accessor returning the BSphere Flux type descriptor at +`0x4b8` (guard byte at +`0x4c0`) | body read (batch main-020) |
| `0x700061b1a0` | `0x90` | 14 | lazy singleton accessor returning the YOBB Flux type descriptor at +`0x4c8` (guard byte at +`0x4d0`) | body read (batch main-020) |
| `0x700061b870` | `0x220` | 14 | second nlohmann detail::iter_impl::operator-> copy: dispatches on m_type and asserts the iterator... | body read (batch main-020) |
| `0x700061ba90` | `0x1c4` | 15 | numeric conversion using pow, then `f_700061bc54` | body read (batch 042) |
| `0x700061bc54` | `0x14c` | 1 | nlohmann JSON number construction: zeroes the value then parses it with precision/float handling... | body read (batch main-020) |
| `0x700061bda0` | `0x1c0` | 8 | nlohmann iter_impl::operator-> used from DirectionalLight code: selects the object/array iterator... | body read (batch main-020) |
| `0x700061c0d0` | `0xe0` | 2 | nlohmann object/array build: zeroes the value, calls `f_7000619fb0`, then pushes via `f_700061c1b0` a... | body read (batch main-020) |
| `0x700061c1b0` | `0x1c0` | 12 | nlohmann iter_impl::operator-> copy: array/object iterator selected by m_type, asserting it is no... | body read (batch main-020) |
| `0x700061c4e0` | `0xe0` | 1 | nlohmann JSON: builds the value at `x0` from `f_700061a380` then tails the object push `f_700061c5c0` | body read (batch main-020) |
| `0x700061c5c0` | `0x1c0` | 3 | nlohmann iter_impl::operator-> instance used when walking "drawableStart" JSON: dispatch on m_typ... | body read (batch main-020) |
| `0x700061c8f0` | `0xe0` | 1 | nlohmann JSON: builds the value from `f_700061b570` then tails `f_700061c9d0` after the assert_invari... | body read (batch main-020) |
| `0x700061ca00` | `0x160` | 10 | builds a single-value attribute descriptor through Method_Attribute | body read (batch 042) |
| `0x700061cb60` | `0x160` | 10 | builds a two-value attribute descriptor through Method_Attribute | body read (batch 042) |
| `0x700061ccc0` | `0x90` | 75 | lazy singleton accessor for the `"Method_ImGui"` type descriptor at +`0x4e8` (guard byte at +`0x4f0`);... | body read (batch main-020) |
| `0x700061cd50` | `0x90` | 40 | lazy singleton accessor for the `"Method_ImGuiTree"` type descriptor at +`0x4f8` (guard byte at +`0x50`... | body read (batch main-020) |
| `0x700061cde0` | `0x52c` | 1 | walks the +`0x1e0` list and reports each object as "DELETED %s" or live with its refcount via f_700... | body read (batch main-020) |
| `0x700061d30c` | `0x208` | 1 | builds the `"Method_ImGuiTree"` type descriptor at +`0x500` under its static guard, filling entries v... | body read (batch main-020) |
| `0x700061d514` | `0x1c4` | 1 | draws an ImGui editor row for a DELETED object | body read (batch 042) |
| `0x700061d6d8` | `0x278` | 1 | formats the inspector header "%s (%d members)###%s" from the object's name, member count at +`0x38`... | body read (batch main-020) |
| `0x700061d950` | `0x66c` | 2 | recursive node-graph walk with a visited set: prints the "RECURSION DETECTED" and "DELETED %s" di... | body read (batch main-020) |
| `0x700061ea78` | `0x10` | 0 | getter: returns 1 when the UndoManager's +`0x100` member is non-null, else 0 | body read (batch main-020) |
| `0x700061ea88` | `0x90` | 0 | lazy singleton accessor returning the static UndoManager at +`0x650` (guard byte at +`0x658`) | body read (batch main-020) |
| `0x700061eb18` | `0xf4` | 0 | destroys UndoManager state: frees the +`0xa8` member via `f_700054a348` and releases the +`0x650` stati... | body read (batch main-020) |
| `0x700061efe0` | `0x1c0` | 1 | registers the UndoManager class label and member tags via `f_7000600d10`/`f_7000601de8`, printing the... | body read (batch main-020) |
| `0x700061f1a0` | `0x520` | 1 | grows and reorders a buffer using memmove plus operator new | body read (batch 042) |
| `0x700061f6c0` | `0x190` | 1 | inserts an element: memmove tail then operator new | body read (batch 042) |
| `0x700061f850` | `0x190` | 1 | shift-and-insert using memmove and operator new | body read (batch 042) |
| `0x700061fca4` | `0x1ac` | 1 | starts a coroutine via `f_70006406f0` and resets +`0x98` | body read (batch 042) |
| `0x7000621918` | `0x178` | 1 | script self-test: FindFirstObject then a SetAttr / GetAttr_s / GetAttr_h / GetAttr_f round-trip o... | body read (batch main-020) |
| `0x7000621a90` | `0x2f4` | 1 | finds the timer object with FindFirstObject and advances it | body read (batch 042) |
| `0x7000622134` | `0x1fc` | 2 | Vec2 attribute conversion via `f_7000619b90`, reads slot +`0xd08` | body read (batch 043) |
| `0x7000622330` | `0x1fc` | 4 | Vec3 attribute conversion via `f_7000619f20`, reads slot +`0xd08` | body read (batch 043) |
| `0x700062252c` | `0x1fc` | 3 | Vec4 attribute conversion via `f_700061a2f0`, reads slot +`0xd08` | body read (batch 043) |
| `0x7000622728` | `0x1fc` | 2 | Mat44 attribute conversion via `f_700061ad00`, reads slot +`0xd08` | body read (batch 043) |
| `0x7000622924` | `0x1fc` | 6 | FluxLabel attribute conversion via `f_7000549e00`, slot +`0xd08` | body read (batch 043) |
| `0x7000622b20` | `0x200` | 5 | bool attribute conversion via `f_7000549fb0`, reads slot +`0xd08` | body read (batch 043) |
| `0x7000622e60` | `0x3a0` | 1 | inserts map entry: operator new, `__next_prime`, `f_7000623200` | body read (batch 043) |
| `0x7000623200` | `0x260` | 1 | allocates bucket array; bad_array_new_length on bad size | body read (batch 043) |
| `0x70006235a0` | `0x3a0` | 1 | second map insert: operator new, `__next_prime`, `f_7000623940` | body read (batch 043) |
| `0x7000623940` | `0x260` | 1 | second bucket allocation with operator new and size guard | body read (batch 043) |
| `0x7000623ba0` | `0x310` | 2 | Lua traceback builder: emits "function '%s'" frames and the "stack traceback:" text after the sta... | body read (batch main-020) |
| `0x7000623eb0` | `0x60` | 9 | Lua stack-growth check that raises "stack overflow (%s)" through the "%s:%d: " error formatter | body read (batch main-020) |
| `0x7000623f10` | `0x120` | 41 | Lua argument checker: raises "bad argument #%d (%s)" / "calling '%s' on bad self (%s)" with the w... | body read (batch main-020) |
| `0x7000624030` | `0x100` | 55 | Lua message formatter: prefixes the text with "%s:%d: " from the current source and line via f_70... | body read (batch main-020) |
| `0x7000624130` | `0x100` | 2 | module registration: looks the module up in the `"_LOADED"` table (strncmp compare) and stores or r... | body read (batch main-020) |
| `0x7000624230` | `0x90` | 2 | Lua error helper for the file library: builds the "%s:%d: " location and passes the message to f_... | body read (batch main-020) |
| `0x70006242c0` | `0xb0` | 9 | file-error reporter: pairs the file name with strerror(errno) as "%s: %s" | body read (batch main-020) |
| `0x7000624370` | `0x90` | 1 | errno-based failure path for a file operation: reads errno, formats the message and returns status 3 | body read (batch main-020) |
| `0x7000624400` | `0xb0` | 2 | returns a value's type name: looks up the `"__name"` metafield, else the built-in type string | body read (batch main-020) |
| `0x7000624650` | `0x110` | 9 | type name for the argument-error path: resolves light userdata and `"__name"`-tagged types, then ta... | body read (batch main-020) |
| `0x7000624760` | `0x110` | 3 | Lua I/O option parser: matches the option characters and raises "invalid option '%s'" when none m... | body read (batch main-020) |
| `0x7000624a10` | `0x50` | 17 | value-presence check: raises "value expected" when the stack slot at `x1` holds nothing, via f_7000... | body read (batch main-020) |
| `0x7000624b60` | `0xb0` | 29 | stack value to integer: raises "number has no integer representation" when the number is not inte... | body read (batch main-020) |
| `0x7000624c10` | `0xc0` | 17 | range-checked integer conversion of a stack argument, with the same "number has no integer repres... | body read (batch main-020) |
| `0x7000624cd0` | `0x130` | 10 | grows the Lua string buffer: checks the request against the LUABOX block and raises "buffer too l... | body read (batch main-020) |
| `0x7000624e00` | `0xc0` | 1 | string buffer allocator: calls `f_7000629630`/`f_7000627510` and reports "not enough memory for buffe... | body read (batch main-020) |
| `0x7000624ec0` | `0x50` | 4 | bounds a copy with `f_7000624cd0` then memcpy | body read (batch 043) |
| `0x7000624f10` | `0x60` | 1 | strlen, bounds check, then memcpy into buffer | body read (batch 043) |
| `0x7000625120` | `0x280` | 3 | file open/reopen for the Lua I/O library: parses the mode, calls fopen, reports "cannot %s %s: %s" | body read (batch main-020) |
| `0x70006253a0` | `0x120` | 1 | reads stream +0x8 with getc, resets loader fields | body read (batch 043) |
| `0x70006254c0` | `0x80` | 0 | reads count from +0, fread into buffer, checks feof | body read (batch 043) |
| `0x7000625590` | `0x50` | 1 | measures string with strlen then calls `f_70006290e0` | body read (batch 043) |
| `0x7000625760` | `0x70` | 6 | gets an object's length and raises "object length is not an integer" when the length is not integral | body read (batch main-020) |
| `0x70006257d0` | `0x230` | 3 | luaL_tolstring: runs the "__tostring" metamethod, checks its return type, formats booleans and "_... | body read (batch main-020) |
| `0x7000625a00` | `0x110` | 9 | loads a Lua function body: rejects "too many upvalues" and guards with "stack overflow (%s)" whil... | body read (batch main-020) |
| `0x7000625bb0` | `0x170` | 1 | module lookup in the `"_LOADED"` table used by the coroutine library setup | body read (batch main-020) |
| `0x7000625d20` | `0x1d0` | 2 | builds lookup name: strlen, strstr, memcpy, `f_70006277d0` | body read (batch 043) |
| `0x7000625f70` | `0x50` | 0 | default Lua panic handler: formats the message and fprintf/fflush-es it as "PANIC: unprotected er... | body read (batch main-020) |
| `0x7000625fc0` | `0xc0` | 8 | Lua state creation check: rejects "multiple Lua VMs detected" and "core and library have incompat... | body read (batch main-020) |
| `0x7000626310` | `0x10` | 0 | loads 32-bit value and tails `f_700062a030` (stack overflow) | body read (batch 043) |
| `0x7000626f60` | `0x40` | 2 | parses string with `f_7000633800` (luaO_str2num), pushes result | body read (batch 043) |
| `0x70006278e0` | `0x60` | 1 | forwards six arguments then calls `f_7000633c60` and `f_700062cd80` | body read (batch 043) |
| `0x7000627940` | `0xa0` | 16 | spills arguments to stack, calls `f_7000633c60` and `f_700062cd80` | body read (batch 043) |
| `0x7000628f00` | `0x1d0` | 4 | protected call: guards with "C stack overflow" (`f_700062ab10`) and recovers via "error in error ha... | body read (batch main-020) |
| `0x70006293d0` | `0xe0` | 3 | index2value then `f_700062e630` (invalid key to next) | body read (batch 043) |
| `0x70006294b0` | `0xb0` | 5 | checks two arguments, guards length with `f_7000630ab0` | body read (batch 043) |
| `0x7000629560` | `0xd0` | 1 | index2value then length via `f_7000630db0` (get length of) | body read (batch 043) |
| `0x7000629800` | `0x1f0` | 3 | names an unnamed function: returns "(*no name)" when the closure has no debug name | body read (batch main-020) |
| `0x7000629d50` | `0x110` | 16 | throws a Lua error: fills the status byte at +0xc and longjmps, falling back to "error in error h... | body read (batch main-020) |
| `0x7000629e60` | `0x80` | 5 | protected execution: setjmp, swaps errorJmp at +`0x58` | body read (batch 043) |
| `0x700062a030` | `0x90` | 3 | stack space check: compares the +`0xb8` frame limit with `0xf0000` and raises "stack overflow" via f_... | body read (batch main-020) |
| `0x700062a190` | `0xb0` | 3 | stack room check: compares the free slots (+`0x30` - +`0x10`) with `0x1f` and raises "stack overflow" | body read (batch main-020) |
| `0x700062a240` | `0x130` | 3 | grows the Lua stack when the pending flags at +`0xa8`/+`0xcc` ask for it, raising "stack overflow" on... | body read (batch main-020) |
| `0x700062a5f0` | `0x520` | 4 | Lua call dispatch: enters a Lua or C function (debug name "call"), growing the stack and raising... | body read (batch main-020) |
| `0x700062ab10` | `0xa0` | 5 | C-call depth guard: increments the +`0xc6` counter and raises "C stack overflow" when it reaches `0xc8` | body read (batch main-020) |
| `0x700062abb0` | `0xa0` | 6 | call guard: bumps both the +`0xc4` and +`0xc6` depth counters and raises "C stack overflow" past the... | body read (batch main-020) |
| `0x700062ac50` | `0x340` | 1 | coroutine resume: validates the coroutine state and continues the yielded frame, reporting "canno... | body read (batch main-020) |
| `0x700062b1d0` | `0x90` | 1 | lua_yield: errors with "attempt to yield from outside a coroutine" or "attempt to yield across a... | body read (batch main-020) |
| `0x700062b260` | `0x190` | 3 | protected-call recovery: saves and restores the +`0xb0`/+`0xcc`/+`0xc4` state and reports "error in err... | body read (batch main-020) |
| `0x700062b4e0` | `0x140` | 0 | chunk loader: validates the mode string and raises "attempt to load a %s chunk (mode is '%s')" | body read (batch main-020) |
| `0x700062b620` | `0x50` | 1 | compares string objects: lengths at +`0x10` then memcmp | body read (batch 043) |
| `0x700062b910` | `0x1f0` | 1 | opens a Lua state: allocates the main state block via `f_700062b730` and fills +`0xd8`..+`0x530`, raisi... | body read (batch main-020) |
| `0x700062bb00` | `0x1d0` | 15 | allocates small block; memcpy/memcmp; `f_700062c050` on failure | body read (batch 043) |
| `0x700062bd70` | `0xd0` | 12 | interns string: strcmp/strlen then `f_700062bb00` | body read (batch 043) |
| `0x700062be40` | `0x60` | 1 | allocates `x1`+`0x28` bytes via `f_700062c270`/c050 | body read (batch 043) |
| `0x700062bea0` | `0x110` | 8 | counts a fixed-size table and raises "too many %s (limit is %d)" when it grows past its limit | body read (batch main-020) |
| `0x700062c050` | `0x20` | 2 | reports "memory allocation error: block too big" through the Lua error formatter `f_7000634bf0` | body read (batch main-020) |
| `0x700062cd80` | `0x180` | 17 | frees a Lua collectable: runs the finaliser path `f_700062c670` then the collector `f_7000635980`, re... | body read (batch main-020) |
| `0x700062d080` | `0x190` | 3 | runs the "__gc" metamethod of a collectable and reports failure as "error in `__gc` metamethod (%s)... | body read (batch main-020) |
| `0x700062d210` | `0x10` | 1 | loads top-`0x20`, tails `f_700062abb0` (C stack overflow) | body read (batch 043) |
| `0x700062d220` | `0x720` | 2 | barrier pass: flags +0x9, strchr scan, recurses | body read (batch 043) |
| `0x700062e190` | `0xb0` | 2 | type name for an error message: reads the value tag at +0x8 (`0x47` or `0x45`) and returns the "`__nam`... | body read (batch main-020) |
| `0x700062e4c0` | `0x100` | 3 | arithmetic operator dispatch: runs it via `f_700062e310`, raising "perform arithmetic on" or "perfo... | body read (batch main-020) |
| `0x700062e630` | `0x1f0` | 1 | table next: validates the key and continues the iteration, raising "invalid key to 'next'" for a... | body read (batch main-020) |
| `0x700062eba0` | `0x100` | 0 | table insert: resizes via `f_7000633400` and raises "table overflow" when the hash part cannot grow | body read (batch main-020) |
| `0x700062ed70` | `0x70` | 5 | table store front-end: checks the key against the nil sentinel (+`0x760`) and tails the real store... | body read (batch main-020) |
| `0x700062eeb0` | `0x470` | 4 | raw table store: hashes the key and raises "table index is nil" / "table index is NaN" for invali... | body read (batch main-020) |
| `0x700062f320` | `0x1a0` | 4 | metamethod slot: tag&`0x3f`, index `x8`*`0x20`, uses frexp | body read (batch 043) |
| `0x700062fb30` | `0xe0` | 5 | numeric conversion via `f_7000633800`, tag `0x13` path | body read (batch 043) |
| `0x700062fc10` | `0x1b0` | 8 | string/number conversion: tag 3 path, `f_7000633800` | body read (batch 043) |
| `0x700062fdc0` | `0x150` | 5 | gettable: walks the "__index" metamethod chain (limit `0x7d0`) and raises "'`__index`' chain too long... | body read (batch main-020) |
| `0x700062ff10` | `0x220` | 4 | settable: walks the `"__newindex"` metamethod chain (limit `0x7d0`) and raises the chain-too-long err... | body read (batch main-020) |
| `0x7000630130` | `0x350` | 2 | string less-than: strcoll/strlen, `f_700062e5c0` fallback | body read (batch 043) |
| `0x7000630480` | `0x380` | 2 | string less-equal: strcoll/strlen, `f_700062e5c0` fallback | body read (batch 043) |
| `0x7000630ab0` | `0x300` | 4 | string concatenation buffer: memcpy's the pieces, formats numbers with `f_7000633b80`, raises "stri... | body read (batch main-020) |
| `0x7000630db0` | `0x110` | 2 | length operator: switches on the value type (& `0x3f` cases 4 and `0x14`) and hands errors to f_70006... | body read (batch main-020) |
| `0x7000630ec0` | `0x50` | 2 | integer divide: raises "attempt to divide by zero" and otherwise returns sdiv64(`x1`, `x2`) | body read (batch main-020) |
| `0x7000630f10` | `0x50` | 2 | integer modulo: raises "attempt to perform 'n%%0'" when the divisor is zero, otherwise returns th... | body read (batch main-020) |
| `0x7000630f90` | `0x1a0` | 1 | concatenation: reads +`0x20`/+`0x28`, `f_7000630ab0` length guard | body read (batch 043) |
| `0x7000631130` | `0x2230` | 4 | the Lua VM interpreter: executes bytecode, including the numeric-for errors "'for' initial value... | body read (batch main-020) |
| `0x7000633450` | `0x2d0` | 1 | arithmetic dispatch on tag 0xd using pow and fmod | body read (batch 043) |
| `0x7000633800` | `0x300` | 5 | number lexer: scans the literal with the `".xXnN"` digit set, calls strtod and fixes the locale dec... | body read (batch main-020) |
| `0x7000633b80` | `0xe0` | 3 | number-to-string: snprintf's the literal, trims it with strspn("-0123456789") and fixes the local... | body read (batch main-020) |
| `0x7000633c60` | `0x470` | 4 | luaO_pushvfstring-style formatter: handles %s/%d and "(null)" and rejects an invalid option for l... | body read (batch main-020) |
| `0x70006340d0` | `0x70` | 20 | spills four args then calls `f_7000633c60` (Lua) | body read (batch 043) |
| `0x7000634140` | `0x170` | 3 | chunk source-name builder: prefixes the chunk's first line with the `"[string"` source marker for t... | body read (batch main-020) |
| `0x7000634380` | `0x1d0` | 1 | debug name lookup: fills "(*temporary)" / "(*vararg)" for stack slots that carry no debug informa... | body read (batch main-020) |
| `0x7000634550` | `0x1a0` | 1 | second slot-name variant (122 lines): returns "(*temporary)" or "(*vararg)" for unnamed stack slots | body read (batch main-020) |
| `0x70006346f0` | `0x4b0` | 6 | function-name resolution for tracebacks: derives "main", "metamethod", "for iterator" or `"=[C]"` f... | body read (batch main-020) |
| `0x7000634ba0` | `0x50` | 6 | type-error builder: composes "attempt to %s a %s value%s" with the value's `"__name"` and the detai... | body read (batch main-020) |
| `0x7000634d10` | `0x140` | 2 | describes where an erroring value lives (upvalue, constant, field, global) and builds the " (%s '... | body read (batch main-021) |
| `0x7000634e50` | `0x30` | 1 | concatenation type error: picks the non-string operand of the failed concat and reports it with t... | body read (batch main-021) |
| `0x7000634e80` | `0x70` | 1 | converts tag 3 value and calls `f_7000634ba0` | body read (batch 043) |
| `0x7000634ef0` | `0x70` | 1 | reports that a number has no integer representation, naming the offending operand through f_70006... | body read (batch main-021) |
| `0x7000634f60` | `0x70` | 2 | order-comparison error: compares both type names with strcmp and formats "attempt to compare two... | body read (batch main-021) |
| `0x7000635220` | `0x390` | 2 | names where a value comes from by decoding the bytecode: local, upvalue, constant, field, global,... | body read (batch main-021) |
| `0x70006355f0` | `0x60` | 3 | allocates stack object with memset, type 6 | body read (batch 043) |
| `0x7000635e60` | `0x170` | 1 | seeds from time(), locks via `f_700062b670`, `f_7000629e60` | body read (batch 043) |
| `0x7000636180` | `0x3b0` | 1 | registers Lua's reserved words and stores each token id in the TString extra byte at +0xa | body read (batch main-021) |
| `0x7000636530` | `0x50` | 6 | turns a token id into display text: character form for raw chars, quoted reserved word otherwise | body read (batch main-021) |
| `0x7000636580` | `0x10` | 28 | reads +`0x10` and tails `f_7000636590` (lexical element too long) | body read (batch 043) |
| `0x7000636590` | `0x140` | 8 | raises a lexer or parser error: builds the chunk id and line, appends the near-token suffix, then... | body read (batch main-021) |
| `0x7000636860` | `0x1cd0` | 2 | the lexer's main dispatch (llex): scans one token - string, long bracket, comment, numeral, symbo... | body read (batch main-021) |
| `0x7000638560` | `0xa0` | 1 | appends one byte to the lexer buffer, growing it, and errors "lexical element too long" at the limit | body read (batch main-021) |
| `0x7000638600` | `0xf0` | 1 | counts a newline in the lexer, consuming it, and errors "chunk has too many lines" at MAX_INT | body read (batch main-021) |
| `0x7000638920` | `0x3d0` | 1 | reads a numeral into the lexer buffer and converts it, raising "malformed number" when the conver... | body read (batch main-021) |
| `0x7000638cf0` | `0x1a0` | 1 | reads the digits of a hexadecimal escape, raising "hexadecimal digit expected" on a non-hex chara... | body read (batch main-021) |
| `0x7000639010` | `0xb0` | 3 | copies text block with memcpy | body read (batch 043) |
| `0x70006390c0` | `0x330` | 1 | loads a precompiled chunk: checks signature and header, then rebuilds the Proto; reports version... | body read (batch main-021) |
| `0x70006393f0` | `0x640` | 1 | reads one function prototype from the dumped chunk: code, constants, upvalues and nested protos | body read (batch main-021) |
| `0x7000639a30` | `0x40` | 3 | raises a chunk-load error: "%s: %s precompiled chunk" then throws with code 3 | body read (batch main-021) |
| `0x7000639a70` | `0xf0` | 1 | reads a length-prefixed string from the chunk, handling the `0xff` size form and reporting "truncated" | body read (batch main-021) |
| `0x7000639d70` | `0x130` | 2 | checks an upvalue count against the limit ("upvalues") and copies the upvalue descriptors into th... | body read (batch main-021) |
| `0x700063a000` | `0x80` | 5 | builds the "too many %s (limit is %d) in %s" message, naming "main function" or "function at line... | body read (batch main-021) |
| `0x700063a080` | `0x1100` | 3 | the parser's statement dispatcher: parses one statement and emits its code, creating the (for ind... | body read (batch main-021) |
| `0x700063b180` | `0x1a0` | 1 | parses a break or goto statement, resolving its label and rejecting a jump into a local's scope | body read (batch main-021) |
| `0x700063b320` | `0x340` | 3 | closes pending goto/break entries from the list at `x0`+`0x10`: scope check, jump patch, label-goto l... | body read (batch main-021) |
| `0x700063b660` | `0x410` | 8 | parses a primary expression: a parenthesised expr, a name, or '...' inside a vararg function | body read (batch main-021) |
| `0x700063ba70` | `0x2d0` | 2 | checks the token that closes a construct and raises the expected-token error naming the opener's... | body read (batch main-021) |
| `0x700063bd40` | `0x430` | 2 | reads a name (or '...') and creates the local, upvalue or global variable expression, counting "f... | body read (batch main-021) |
| `0x700063c170` | `0x250` | 4 | parses a simple or sub-expression and reports "unexpected symbol" for a token that cannot start one | body read (batch main-021) |
| `0x700063c500` | `0x160` | 2 | declares the pending local variables: copies name and line entries into the proto and enforces th... | body read (batch main-021) |
| `0x700063c730` | `0x200` | 1 | parses a call's argument list; errors "function arguments expected" when the token cannot start a... | body read (batch main-021) |
| `0x700063ca00` | `0x170` | 1 | closes upvalue list via `f_7000639d70` (upvalues) | body read (batch 043) |
| `0x700063cbf0` | `0x60` | 1 | reports a goto whose label is not visible ("no visible label '%s' for <goto> at line %d") or sits... | body read (batch main-021) |
| `0x700063cc50` | `0x100` | 3 | reports a goto that jumps into the scope of a local and clips the pending label entries | body read (batch main-021) |
| `0x700063d150` | `0x250` | 1 | parser entry for a nested statement or expression; reports "syntax error" and the "C levels" nest... | body read (batch main-021) |
| `0x700063d450` | `0xa0` | 1 | checks a nesting counter against its limit and raises "control structure too long" | body read (batch main-021) |
| `0x700063d4f0` | `0xd0` | 3 | records the patch target at +`0x28`, emits the instruction and errors "control structure too long"... | body read (batch main-021) |
| `0x700063d600` | `0xa0` | 3 | stores the current label target at +`0x24` and checks the nesting counters, erroring "control struc... | body read (batch main-021) |
| `0x700063d6a0` | `0xc0` | 3 | sets a label's target (`x2`) at +`0x24` and patches it through `f_700063d760` | body read (batch main-021) |
| `0x700063d760` | `0x120` | 3 | patches a jump list into the code buffer, masking instruction bits and erroring "control structur... | body read (batch main-021) |
| `0x700063d8e0` | `0x100` | 16 | appends one instruction to the proto's code array, growing it up to the "opcodes" limit | body read (batch main-021) |
| `0x700063da60` | `0x40` | 1 | checks that `x1` more registers fit under the proto's maxstacksize, else "function or expression ne... | body read (batch main-021) |
| `0x700063daa0` | `0x50` | 6 | register-limit check helper: compares freereg+`x1` with maxstacksize and reports the too-many-regis... | body read (batch main-021) |
| `0x700063db30` | `0x170` | 4 | appends a constant to the proto's constant array, growing it up to the "constants" limit, and ret... | body read (batch main-021) |
| `0x700063dce0` | `0xc0` | 4 | emits a comparison or arithmetic instruction with the operand packed at bits 14 and up, plus the... | body read (batch main-021) |
| `0x700063df50` | `0xa0` | 8 | discharges an expression operand into a register and appends the operator instruction via f_70006... | body read (batch main-021) |
| `0x700063dff0` | `0x370` | 5 | emits a binary or unary operation and rewrites the following jump targets, capping at `0x7fff` | body read (batch main-021) |
| `0x700063e360` | `0x110` | 9 | generates code for a comparison or arithmetic expression: checks the operand kind, loads both ope... | body read (batch main-021) |
| `0x700063e710` | `0x110` | 1 | emits the code for an expression whose operand carries the `0x100` flag, reusing `f_700063e360` and t... | body read (batch main-021) |
| `0x700063e820` | `0x1e0` | 2 | emits the test and jump sequence of a comparison expression (kinds 4 to 7) and patches the result... | body read (batch main-021) |
| `0x700063ea00` | `0x230` | 2 | emits the logical-operator test sequence (operand kinds 0x7 and 0xc) and hands the jump list to f... | body read (batch main-021) |
| `0x700063ec30` | `0x190` | 3 | emits the jump and test pair for the 0x1, 0x3 and 0xb expression kinds and patches the resulting... | body read (batch main-021) |
| `0x700063ee10` | `0x390` | 1 | discharges an expression of kind 2 or 3 into a register through `f_700063f1a0` and the code emitter | body read (batch main-021) |
| `0x700063f390` | `0x130` | 1 | regulates a call or multi-value expression (kind 0xc) and fixes the free-register count afterwards | body read (batch main-021) |

</details>
<details>
<summary><code>0x7000640000</code> – <code>0x700067ffff</code> · 214 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70006406f0` | `0x180` | 1 | opens the standard libraries by registering the package, coroutine, table, string, math and utf8... | body read (batch main-021) |
| `0x7000640870` | `0x90` | 0 | Lua's base library opener: creates the global table and registers the base functions plus `_VERSIO`... | body read (batch main-021) |
| `0x7000640900` | `0x80` | 0 | implements assert(): returns all arguments when the first is true, otherwise raises "assertion fa... | body read (batch main-021) |
| `0x7000640980` | `0x100` | 0 | implements collectgarbage(opt): parses the option (collect, count, ...) and reports the collector... | body read (batch main-021) |
| `0x7000640b90` | `0x70` | 0 | implements getmetatable(): returns the `__metatable` field of the value's metatable, or the metatab... | body read (batch main-021) |
| `0x7000640d60` | `0x180` | 0 | implements load(): compiles a chunk from a string or reader function and pushes the resulting fun... | body read (batch main-021) |
| `0x7000640f50` | `0xa0` | 0 | implements pairs(): honours a `__pairs` metamethod, else returns next, the table and nil | body read (batch main-021) |
| `0x7000641090` | `0x1a0` | 0 | implements print(): converts each argument with tostring, joins with tabs and writes the line wit... | body read (batch main-021) |
| `0x7000641280` | `0x60` | 0 | implements rawget(): requires a table first argument and returns the raw value stored at the key | body read (batch main-021) |
| `0x7000641390` | `0xe0` | 0 | implements rawset(): converts key and value and stores them in the table, with an index-range check | body read (batch main-021) |
| `0x7000641470` | `0xb0` | 0 | implements setmetatable(): refuses a protected metatable with "cannot change a protected metatable" | body read (batch main-021) |
| `0x7000641520` | `0x200` | 0 | implements tonumber(): converts a string in the requested base, reporting "base out of range" for... | body read (batch main-021) |
| `0x7000641720` | `0x40` | 0 | converts arg 1 to a string with luaL_tolstring (`f_70006257d0`) | body read (batch 044) |
| `0x7000641760` | `0x60` | 0 | implements select(): validates the index or value list ("value expected") and returns the request... | body read (batch main-021) |
| `0x7000641900` | `0xe0` | 0 | implements the load reader loop: requires the reader to return a string, guarding nested-function... | body read (batch main-021) |
| `0x7000641a40` | `0x310` | 0 | builds the package library: searchers table, LUA_PATH, `__gc` and the _5_3 entries | body read (batch main-021) |
| `0x7000641d50` | `0x80` | 0 | gets object length via luaL_len (`f_7000625760`), compares with 1 | body read (batch 044) |
| `0x7000641dd0` | `0xa0` | 0 | implements package.loadlib's front end: reads the module state (init or absent) and forwards to t... | body read (batch main-021) |
| `0x7000641f50` | `0xe0` | 2 | returns the "dynamic libraries not enabled" error for any loadlib request, since the game ships n... | body read (batch main-021) |
| `0x7000642030` | `0x1c0` | 4 | builds a package path string with strlen, strchr and `f_7000627240` | body read (batch 044) |
| `0x70006421f0` | `0x80` | 0 | implements the package `_PRELOAD` accessor: reads the preload table and pushes the named entry | body read (batch main-021) |
| `0x7000642270` | `0x150` | 0 | implements the package.path accessor: validates "'package.%s' must be a string" and stores the path | body read (batch main-021) |
| `0x70006423c0` | `0x150` | 0 | implements the package.cpath accessor: validates "'package.%s' must be a string" and loads the C... | body read (batch main-021) |
| `0x7000642510` | `0x1c0` | 0 | implements package.loadlib's path splitting: scans for '.', validates the cpath string and report... | body read (batch main-021) |
| `0x70006426d0` | `0xd0` | 2 | builds the luaopen_%s symbol name for a module (hyphens replaced) and returns the searcher function | body read (batch main-021) |
| `0x70006427a0` | `0x270` | 0 | implements require(): walks package.searchers, reports "module '%s' not found:%s" and caches the... | body read (batch main-021) |
| `0x7000642a10` | `0x60` | 0 | validates Lua 5.4 core via luaL_checkversion_(127.0, `0x88`) | body read (batch 044) |
| `0x7000642ad0` | `0xb0` | 0 | implements coroutine.resume(): requires a thread ("thread expected") and forwards the arguments t... | body read (batch main-021) |
| `0x7000642bb0` | `0xe0` | 0 | implements coroutine.status(): maps the thread state to suspended, running, normal or dead | body read (batch main-021) |
| `0x7000642d00` | `0x30` | 0 | coroutine.yield: tails lua_yield (`f_700062b1d0`) with arg count | body read (batch 044) |
| `0x7000642d60` | `0x120` | 2 | the coroutine resume core: moves arguments between threads and rejects dead or non-suspended coro... | body read (batch main-021) |
| `0x7000642f80` | `0x1b0` | 0 | implements table.concat(): joins the array part and reports a bad element by index and type | body read (batch main-021) |
| `0x7000643130` | `0x110` | 0 | implements table.insert(): shifts elements up and checks the position and argument count | body read (batch main-021) |
| `0x70006432e0` | `0x110` | 0 | implements table.unpack(): returns elements i to j and errors "too many results to unpack" past t... | body read (batch main-021) |
| `0x70006433f0` | `0xf0` | 0 | implements table.remove(): removes the element at pos, shifting the tail down, with bounds checks | body read (batch main-021) |
| `0x70006434e0` | `0x290` | 0 | implements table.move(): copies n elements with wrap-around and size checks on both ranges | body read (batch main-021) |
| `0x7000643770` | `0xb0` | 0 | implements table.sort's front end: validates the table ("array too big") and starts the quicksort | body read (batch main-021) |
| `0x7000643820` | `0x120` | 4 | table-argument check for the table library: requires a table or honours `__index`, `__newindex` and _... | body read (batch main-021) |
| `0x7000643940` | `0x520` | 1 | the sort loop: compares elements with the order function and errors "invalid order function for s... | body read (batch main-021) |
| `0x7000643f20` | `0x1f0` | 0 | registers the io library: creates the FILE* metatable and the stdin and stdout default file objects | body read (batch main-021) |
| `0x7000644110` | `0xa0` | 0 | implements io.close(): dispatches to the handle's close method and errors "attempt to use a close... | body read (batch main-021) |
| `0x70006441b0` | `0x80` | 0 | implements io.flush(): flushes the default output file and reports "standard %s file is closed" | body read (batch main-021) |
| `0x7000644230` | `0x30` | 0 | implements io.input(): returns the current input file held in the io state's `_IO_input` slot | body read (batch main-021) |
| `0x7000644260` | `0x1f0` | 0 | implements io.open(): calls fopen and reports "cannot open file '%s' (%s)" with the errno text | body read (batch main-021) |
| `0x7000644450` | `0x130` | 0 | validates an fopen mode string ("invalid mode") and opens the file for the io library | body read (batch main-021) |
| `0x7000644580` | `0x30` | 0 | implements io.output(): returns the current output file held in the io state's `_IO_output` slot | body read (batch main-021) |
| `0x70006445b0` | `0xa0` | 0 | implements io.popen(): always fails with "'popen' not supported" and returns nil plus a message | body read (batch main-021) |
| `0x7000644650` | `0x90` | 0 | implements io.read(): reads from the default input file through the read engine | body read (batch main-021) |
| `0x70006446e0` | `0x90` | 0 | checks that the value is an open file handle (+0x8 non-zero) and returns it, else reports "closed... | body read (batch main-021) |
| `0x7000644770` | `0x90` | 0 | implements io.write(): writes the arguments to the default output file through the format and wri... | body read (batch main-021) |
| `0x7000644800` | `0x70` | 0 | method helper: fetches the file from the argument, fails on a closed one, then tail-dispatches th... | body read (batch main-021) |
| `0x7000644870` | `0x130` | 2 | opens a file for the io library: parses name and mode, calls fopen and boxes the handle in a FILE... | body read (batch main-021) |
| `0x70006449a0` | `0x50` | 0 | implements file:close(): fcloses the handle and returns the success flag plus a message | body read (batch main-021) |
| `0x70006449f0` | `0x1a0` | 0 | implements io.lines(): iterates one file's lines, reporting "file is already closed" when the han... | body read (batch main-021) |
| `0x7000644b90` | `0x560` | 3 | the read engine: walks the format string and collects the requested values, rejecting an "invalid... | body read (batch main-021) |
| `0x70006450f0` | `0x140` | 1 | scans a decimal number with getc into a size-checked buffer | body read (batch 044) |
| `0x7000645230` | `0x100` | 1 | scans a hex numeral with isxdigit and getc | body read (batch 044) |
| `0x7000645330` | `0x40` | 0 | exit path helper: fetches the file argument and tail-calls the exit routine `f_7000624370` | body read (batch main-021) |
| `0x7000645370` | `0x150` | 2 | the write engine: formats each value (`"%.14g"` for numbers) and fprintf's it to the file | body read (batch main-021) |
| `0x70006454c0` | `0x60` | 0 | implements file:flush(): fflush's the handle and returns the closed-file error when it is null | body read (batch main-021) |
| `0x7000645520` | `0xd0` | 0 | implements the file read iteration: checks the handle and argument count, then reads the next chunk | body read (batch main-021) |
| `0x70006455f0` | `0x70` | 0 | implements file:read(): validates the handle and forwards to the read engine with two arguments | body read (batch main-021) |
| `0x7000645660` | `0xe0` | 0 | implements file:seek(): maps the set, cur or end option and calls fseek, returning the new position | body read (batch main-021) |
| `0x7000645740` | `0xb0` | 0 | implements file:setvbuf(): parses the mode option and the size, then calls setvbuf | body read (batch main-021) |
| `0x70006457f0` | `0x70` | 0 | implements file:write(): checks the handle and tail-calls the write engine with two arguments | body read (batch main-021) |
| `0x7000645860` | `0x70` | 0 | file read helper: validates the handle and reports when the file's +0x0 pointer is empty | body read (batch main-021) |
| `0x70006458d0` | `0x70` | 0 | implements the file tostring metamethod: prints "file (%p)" or "file (closed)" from the handle | body read (batch main-021) |
| `0x7000645940` | `0x60` | 0 | refuses to close a standard file: reports "cannot close standard file" and clears the handle | body read (batch main-021) |
| `0x70006459a0` | `0xd0` | 0 | opens the string library: builds its table and installs it behind `"__index"` so methods work on st... | body read (batch main-021) |
| `0x7000645a70` | `0x130` | 0 | implements string.sub(): converts the range indices and slices, reporting "string slice too long" | body read (batch main-021) |
| `0x7000645ba0` | `0xf0` | 0 | implements string.rep(): repeats a string n times, reporting "value out of range" for a bad count | body read (batch main-021) |
| `0x7000645c90` | `0xc0` | 0 | implements string.dump(): serialises a Lua function, refusing a C function with "unable to dump g... | body read (batch main-021) |
| `0x7000645d60` | `0x740` | 0 | implements string.format(): scans the format string and applies flags, width and precision, rejec... | body read (batch main-021) |
| `0x7000646550` | `0x510` | 0 | implements string.gsub(): applies the replacement string, table or function, rejecting an invalid... | body read (batch main-021) |
| `0x7000646aa0` | `0xa0` | 0 | lowercases a string through tolower and `f_7000625010` | body read (batch 044) |
| `0x7000646b50` | `0x160` | 0 | checks and builds the gsub result string, reporting "resulting string too large" past the limit | body read (batch main-021) |
| `0x7000646e30` | `0xa0` | 0 | uppercases a string through toupper and `f_7000625010` | body read (batch 044) |
| `0x7000646ed0` | `0x9a0` | 0 | implements string.pack(): encodes the format's items with size and alignment checks and overflow... | body read (batch main-021) |
| `0x7000647870` | `0x110` | 0 | validates a pack or unpack format and accumulates the resulting size, rejecting a "variable-lengt... | body read (batch main-021) |
| `0x7000647980` | `0x4c0` | 0 | implements string.unpack(): decodes items from the data string, reporting "data string too short" | body read (batch main-021) |
| `0x7000647e60` | `0x320` | 2 | prepares the pattern matcher for find, gmatch and match: records the special-character mask and e... | body read (batch main-021) |
| `0x7000648180` | `0xb40` | 3 | the pattern matcher core: matches classes, %b blocks and captures, reporting the malformed-patter... | body read (batch main-021) |
| `0x7000648cc0` | `0x110` | 1 | classifies a pattern char with tolower, isalnum, ispunct, iscntrl | body read (batch 044) |
| `0x7000648dd0` | `0xd0` | 2 | returns one capture's extent, reporting "unfinished capture" or an invalid capture index | body read (batch main-021) |
| `0x7000648ea0` | `0x200` | 0 | pushes a match capture as a Lua value (substring or position), reporting an invalid capture index | body read (batch main-021) |
| `0x70006490a0` | `0x100` | 3 | parses one pack or unpack format option's size and alignment, rejecting an invalid option after 'X' | body read (batch main-021) |
| `0x70006491a0` | `0x4b0` | 1 | reads the optional size suffix of a pack option and validates it against the option's limits | body read (batch main-021) |
| `0x7000649650` | `0x190` | 1 | decodes one integer or float of the given width from the data, rejecting a value that does not fit | body read (batch main-021) |
| `0x70006497e0` | `0xf0` | 0 | registers the math library: creates its table and sets huge, maxinteger and mininteger | body read (batch main-021) |
| `0x7000649950` | `0x40` | 0 | math.acos: acos(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x7000649990` | `0x40` | 0 | math.asin: asin(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x70006499d0` | `0x60` | 0 | math.atan: atan2(arg1, arg2 defaulting to 1.0) | body read (batch 044) |
| `0x7000649ad0` | `0x40` | 0 | math.cos: cos(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x7000649b10` | `0x50` | 0 | math.deg: multiplies arg 1 by 57.29577951308232 (180/pi) | body read (batch 044) |
| `0x7000649b60` | `0x40` | 0 | math.exp: exp(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x7000649cb0` | `0x100` | 0 | implements math.fmod(): computes the remainder and reports "zero" for a zero divisor | body read (batch main-021) |
| `0x7000649e00` | `0xc0` | 0 | `math.log`: chooses log2, log or log10 from the base argument | body read (batch 044) |
| `0x7000649ec0` | `0xb0` | 0 | implements math.min: folds the argument list keeping the smaller value, "value expected" when it... | body read (batch main-021) |
| `0x7000649f70` | `0xb0` | 0 | implements math.max: folds the argument list keeping the larger value, "value expected" when it i... | body read (batch main-021) |
| `0x700064a0e0` | `0x50` | 0 | math.rad: multiplies arg 1 by 0.017453292519943295 (pi/180) | body read (batch 044) |
| `0x700064a130` | `0x130` | 0 | implements math.random(): scales rand() into the requested interval, rejecting an empty or too la... | body read (batch main-021) |
| `0x700064a260` | `0x30` | 0 | math.randomseed: converts arg 1 and calls srand then rand | body read (batch 044) |
| `0x700064a290` | `0x40` | 0 | math.sin: sin(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x700064a2d0` | `0x60` | 0 | math.sqrt: fp_op_d SQRT on arg 1 then push | body read (batch 044) |
| `0x700064a330` | `0x40` | 0 | math.tan: tan(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x700064a370` | `0xa0` | 0 | implements math.tointeger(): returns the value as an integer when it has one, else nil | body read (batch main-021) |
| `0x700064a410` | `0x40` | 0 | math.cosh: cosh(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x700064a450` | `0x40` | 0 | math.sinh: sinh(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x700064a490` | `0x40` | 0 | math.tanh: tanh(arg 1) pushed by `f_7000627790` | body read (batch 044) |
| `0x700064a4d0` | `0x60` | 0 | pow: computes pow(arg1, arg2) and pushes it | body read (batch 044) |
| `0x700064a530` | `0x50` | 0 | frexp: returns mantissa and exponent from frexp | body read (batch 044) |
| `0x700064a580` | `0x50` | 0 | ldexp: ldexp(arg1, checked integer arg2) | body read (batch 044) |
| `0x700064a5d0` | `0x40` | 0 | log10: computes log10(arg 1) and pushes it | body read (batch 044) |
| `0x700064a610` | `0x80` | 0 | registers the utf8 library: creates its table with six functions and sets the charpattern field | body read (batch main-021) |
| `0x700064a690` | `0x200` | 0 | implements utf8.offset(): walks continuation bytes to find a character boundary, rejecting a mid-... | body read (batch main-021) |
| `0x700064a890` | `0x200` | 0 | implements utf8.codepoint(): decodes codepoints from the string, rejecting an invalid UTF-8 code | body read (batch main-021) |
| `0x700064aa90` | `0x120` | 0 | implements utf8.char(): encodes each numeric code point into UTF-8 bytes, "value out of range" fo... | body read (batch main-021) |
| `0x700064abb0` | `0x1e0` | 0 | validates the start and end positions of a string slice for the utf8 library | body read (batch main-021) |
| `0x700064adf0` | `0x190` | 0 | implements the utf8.codes iterator: decodes the next code point and reports "invalid UTF-8 code" | body read (batch main-021) |
| `0x700064afe0` | `0x180` | 0 | the debug shell hook: prints `"lua_debug>"`, reads a line with fgets and runs it as "=(debug command)" | body read (batch main-021) |
| `0x700064b1c0` | `0x1a0` | 0 | implements debug.sethook(): validates the thread and the hook mask or name ("external hook") and... | body read (batch main-021) |
| `0x700064b360` | `0x440` | 0 | implements debug.getinfo(): fills source, short_src, linedefined and lastlinedefined for a functi... | body read (batch main-021) |
| `0x700064b7a0` | `0x1b0` | 0 | implements debug.getlocal(): resolves the stack level and pushes the local's name and value | body read (batch main-021) |
| `0x700064ba30` | `0x130` | 0 | implements debug.getupvalue(): validates the upvalue index and pushes its name and value | body read (batch main-021) |
| `0x700064bb60` | `0x80` | 0 | implements debug.setupvalue(): stores the new value into the upvalue, rejecting an invalid index | body read (batch main-021) |
| `0x700064bc30` | `0x250` | 0 | debug-library accessor: validates thread and arguments, looks a name up (`__mode`) and pushes one v... | body read (batch main-021) |
| `0x700064be80` | `0x150` | 0 | debug-library function walking the call levels: rejects a level out of range and pushes one value | body read (batch main-021) |
| `0x700064bfd0` | `0x60` | 0 | debug.setmetatable front end: accepts only nil or a table as the new metatable | body read (batch main-021) |
| `0x700064c0c0` | `0xe0` | 0 | debug traceback: type check then `f_7000623ba0` 'stack traceback:' | body read (batch 044) |
| `0x700064c250` | `0x1c0` | 1 | builds the camera-target controller from a JSON config: bCamTgt at +`0xc8`, AutoUpdate at +`0xcc`, Ra... | body read (batch main-021) |
| `0x700064c590` | `0x90` | 1 | returns the LookatTool singleton at `x0`+`0x7b0`, building it once behind `__cxa_guard_acquire` | body read (batch main-021) |
| `0x700064c760` | `0x240` | 3 | updates a LookAt controller: honours the enable byte at +`0xcc` and recomputes the target from +`0x438` | body read (batch main-021) |
| `0x700064c9a0` | `0x760` | 0 | applies the node's pending action ("Execute (Apply Now)") and rebuilds its child list | body read (batch main-021) |
| `0x700064d314` | `0x1dc` | 0 | registers four Method_Broadcaster callbacks and builds object at +`0xe0` | body read (batch 044) |
| `0x700064d4f0` | `0x310` | 1 | allocates a `0x50`-byte Method_Broadcaster listener with operator new and registers it | body read (batch main-021) |
| `0x700064d800` | `0x210` | 1 | allocates a `0x30`-byte Method_Update listener and hooks it to the broadcaster | body read (batch main-021) |
| `0x700064da10` | `0x210` | 1 | allocates a `0x30`-byte Method_Attribute listener and hooks it to the broadcaster | body read (batch main-021) |
| `0x700064dc20` | `0x204` | 1 | allocates a `0x30`-byte Method_PostLoadNotify listener and hooks it to the broadcaster | body read (batch main-021) |
| `0x700064de24` | 0x4 | 1 | deleting destructor for the vtable `0x7002185bf8` node: tail-calls free() on the object | body read (batch main-021) |
| `0x700064de60` | 0x4 | 0 | deleting destructor: tail-calls free() on the object (vtable slot 5) | body read (batch main-021) |
| `0x700064ded4` | `0x7c` | 0 | destructor of the Method_NLjson node: rebinds its vptr and destroys the +`0x40` member | body read (batch main-021) |
| `0x700064df50` | `0x88` | 0 | deleting destructor of the Method_NLjson node: rebinds the vptr then frees the object | body read (batch main-021) |
| `0x700064e010` | 0x4 | 1 | one-line thunk into the Method_NLjson routine `f_70006075a0` | body read (batch main-021) |
| `0x700064e314` | 0x4 | 0 | deleting destructor: tail-calls free() on the vtable `0x7002185c78` object | body read (batch main-021) |
| `0x700064e350` | 0x4 | 0 | deleting destructor: tail-calls free() on the object (vtable slot 5) | body read (batch main-021) |
| `0x700064e354` | `0x18` | 0 | dispatches the AutoUpdate node: forwards `x1`/`x2` to `f_700064c250` with (`x2`+0x8 == 0) as the flag | body read (batch main-021) |
| `0x700064e3cc` | 0x4 | 0 | one-line thunk into the Method_Update routine `f_70006071b0` | body read (batch main-021) |
| `0x700064e4e0` | 0x4 | 0 | one-line thunk into the Method_Attribute routine `f_70006104f0` | body read (batch main-021) |
| `0x700064e5f4` | 0x4 | 0 | one-line thunk into the Method_PostLoadNotify routine `f_7000607510` | body read (batch main-021) |
| `0x700064e6b8` | `0x90` | 0 | lazily constructs and returns the LookatTool singleton at `x0`+`0x7b0` behind `__cxa_guard_acquire` | body read (batch main-021) |
| `0x700064e748` | `0xf4` | 0 | resets and destroys the LookatTool singleton, releasing its +`0xa8` member under the guard | body read (batch main-021) |
| `0x700064e870` | `0x150` | 0 | copy-assigns the LookatTool state: builds a value from `x0`+`0x100` and releases the old buffers | body read (batch main-021) |
| `0x700064e9c0` | `0xa0` | 0 | move-assigns the LookatTool state from `x1` into `x0`+`0x100`, taking over the pointer | body read (batch main-021) |
| `0x700064ea60` | `0x1c0` | 1 | registers the "LookatTool" class label with the Flux class broker behind a one-time guard, then f... | body read (batch main-022) |
| `0x700064ec20` | `0x110` | 3 | strcmp lookup that allocates and returns the object at +`0x7d0` | body read (batch 044) |
| `0x700064ee60` | `0x90` | 4 | returns the lazily constructed `"Method_Context"` object at this+`0x7c0` after a guard check | body read (batch main-022) |
| `0x700064eef0` | `0x90` | 2 | returns the lazily constructed `"Method_Manipulator"` object at this+`0x7d0` after a guard check | body read (batch main-022) |
| `0x700064f120` | `0x14` | 5 | abort path for a bad_optional_access raised by libc++ built without exceptions; tails a noreturn... | body read (batch main-022) |
| `0x7000650010` | `0x3c0` | 2 | copies a block with memcpy while growing the `f_7000651b30` vector | body read (batch 044) |
| `0x70006503d0` | `0x9a0` | 1 | FluxBinaryFileV1 serializer: writes the tagged binary format, escaping control characters in strings | body read (batch main-022) |
| `0x7000651b30` | `0x198` | 1 | vector reallocation: operator new, memset, bad_array_new_length guard | body read (batch 044) |
| `0x7000651cc8` | `0x18` | 2 | aborts through the libc++ "vector" length_error path using the message buffer at `x0`+`0x4c0` | body read (batch main-022) |
| `0x7000651f2c` | `0x14` | 1 | aborts with the libc++ "vector" length_error text at `x0`+`0x4c0`, then tails `f_7000651f40` | body read (batch main-022) |
| `0x7000651fe0` | `0x374` | 4 | computes the All-Star vote player ranking, looping over every player in the roster | body read (batch main-022) |
| `0x700065236c` | `0x3c` | 1 | clears structs at +0x0, +`0x4b4` and +`0x968`, zeroes +`0x12d0` | body read (batch 044) |
| `0x7000652a90` | `0x398` | 1 | produces the amateur progression report: formats `"AmateurProgression_%d.txt"` and walks the player... | body read (batch main-022) |
| `0x7000652e28` | `0x4e8` | 1 | writes one player's block of the amateur progression dump, flagging two-way players | body read (batch main-022) |
| `0x7000653310` | `0x8d0` | 1 | writes the per-player header and potential lines ("- %s - Age %d", "POT = %d") into the amateur dump | body read (batch main-022) |
| `0x7000653be0` | `0x734` | 1 | second per-player section of the amateur dump, branching on the +`0xa2` byte flag | body read (batch main-022) |
| `0x7000654360` | `0x450` | 1 | applies one attribute change to a player and logs "%s - %d -> %d"; tails the no-attribute error | body read (batch main-022) |
| `0x70006547b0` | `0xa60` | 1 | larger variant of the attribute applier: branches on the +`0xa2` byte and logs "%s - %d -> %d" | body read (batch main-022) |
| `0x7000655334` | `0xfc` | 1 | validates a player position, calls `f_7000655210` and `f_7000655430` | body read (batch 044) |
| `0x7000655670` | `0xc0` | 1 | sets the attribute at +`0x200` with bounds `0x0a`..`0x63` | body read (batch 044) |
| `0x7000655730` | `0x140` | 1 | sets the attribute whose encoded id is "cFFKKA7Ac" on a player, returning early when `x0` is null | body read (batch main-022) |
| `0x700065f9a0` | `0x8c` | 1 | compares byte `x1` with `x2`, memcpy copies matching record | body read (batch 045) |
| `0x700065ffe0` | `0xf0` | 1 | scans a container via `f_7000deb60c` comparing strings with strcmp | body read (batch 045) |
| `0x70006600d0` | `0x3c8` | 4 | writes a `"Franchise_Options"` save row with the calendar_date key, numbers formatted by `std::to_st`... | body read (batch main-022) |
| `0x7000662770` | `0xc0` | 3 | memsets a buffer sized from `x1`, then calls `f_700181ae6c` | body read (batch 045) |
| `0x7000662bac` | `0x1a0` | 5 | initialises output to `0xffff` then fills via `f_7000742c70` | body read (batch 045) |
| `0x7000662da0` | `0x1d0` | 4 | sorts records with qsort then rebuilds via `f_7000662a64` | body read (batch 045) |
| `0x7000662f70` | `0x220` | 1 | memsets then qsorts `0x10`-byte records, calling `f_7000742c70` | body read (batch 045) |
| `0x7000663230` | `0x240` | 2 | qsorts records then calls `f_700181ac8c` and `f_7000742c70` | body read (batch 045) |
| `0x7000663620` | `0x11c` | 1 | memsets and qsorts a table, calling `f_7000742b70` | body read (batch 045) |
| `0x70006651f0` | `0x40` | 1 | zeroes a `0x18`-stride array at +`0x1380` then memsets `0x1384` | body read (batch 045) |
| `0x7000665d70` | `0x250` | 1 | memsets the table at +`0xe148` then fills it via `f_70017d4034` | body read (batch 045) |
| `0x7000666aa0` | `0x1b0` | 1 | qsorts a table at +`0x1c000` via `f_7001824b74` | body read (batch 045) |
| `0x7000668090` | `0x3f0` | 5 | compares name strings at +`0x1d8` using strcmp and `f_70018bace8` | body read (batch 045) |
| `0x70006693e0` | `0x3a4` | 1 | writes the "FranchiseDraftSummary" row with season_year, num_drafted and unsigned_picks | body read (batch main-022) |
| `0x700066995c` | `0xc64` | 1 | writes a franchise big-board row: franchise_id, calendar_date, big_board_type/priority and contra... | body read (batch main-022) |
| `0x700066a5c0` | `0x5fc` | 1 | produces the draft-pick injury dump: formats `"DraftPickInjuries_%d.txt"` and walks the roster | body read (batch main-022) |
| `0x700066abbc` | `0x334` | 1 | attribute applier for the draft-injury dump; logs "%s - %d -> %d" and errors through `f_700183c0c8` | body read (batch main-022) |
| `0x700066aef0` | `0x274` | 1 | attribute-applier variant that keeps `x1` in a stack slot and bails on a null `x0` | body read (batch main-022) |
| `0x700066b164` | `0xe48` | 1 | largest attribute applier: walks the table at +`0x1c4` and calls the ability setters `f_70006b3cd0` a... | body read (batch main-022) |
| `0x700066d338` | `0x65c` | 1 | writes a `"CGE_PromptResponse"` game-state row keyed by franchise_id and calendar_date | body read (batch main-022) |
| `0x700066d994` | `0x7c8` | 2 | writes the `"CGE_GameInProgress"` row with the same franchise_id and calendar_date keys | body read (batch main-022) |
| `0x700066e400` | `0xda0` | 1 | builds and looks up a player record from the literal first/last names "Jeff" "Bagwell" (hard-code... | body read (batch main-022) |
| `0x700066f770` | `0x594` | 1 | SCREAM audio: sets up modulation destinations and warns about ScreamPlatformInit.maxModulationDests | body read (batch main-022) |
| `0x7000670490` | `0x5c0` | 4 | dispatches training-mode setup and prints "ERROR: Invalid training mode type: %d" for an unknown... | body read (batch main-022) |
| `0x70006714b0` | `0xec` | 1 | compares name strings with strcmp while scanning entries | body read (batch 046) |
| `0x700067159c` | `0x84` | 1 | name test: strcmp of the two name fields at +`0x50` and +`0x60` against "Jackie" and "Robinson" | body read (batch main-022) |
| `0x7000672140` | `0xd90` | 4 | bigger name-pair routine: matches "Jackie"/"Robinson" and then fills a record via memset and f_70... | body read (batch main-022) |
| `0x7000673e70` | `0x768` | 1 | zeroes `0x1900` bytes then sorts the table with qsort | body read (batch 046) |
| `0x7000677950` | `0x860` | 3 | writes a scout-assignment save row (scout_assignment_type, big_board_type, list_origin) | body read (batch main-022) |
| `0x70006781b0` | `0x558` | 1 | writes the "BudgetRemaining" franchise row from the budget_remaining field | body read (batch main-022) |
| `0x7000678708` | `0x634` | 6 | writes a "RemovedFromFABB" row keyed by franchise_id, calendar_date and player_id | body read (batch main-022) |
| `0x700067a1a8` | 0x8 | 1 | thunk: tail-calls `f_700067a1b0`, the builder of the "attrib" table | body read (batch main-022) |
| `0x700067a1b0` | `0xfb8` | 1 | builds the "attrib" table: allocates with operator new[], memsets it and frees on the guard path | body read (batch main-022) |
| `0x700067b180` | `0x620` | 1 | copies keys with operator new, strncpy and memcpy | body read (batch 046) |
| `0x700067bee0` | `0x404` | 1 | scans tree comparing keys with memcmp from +0x8 | body read (batch 046) |
| `0x700067c2e4` | `0x50` | 1 | recursively frees both tree children then the node | body read (batch 046) |
| `0x700067c460` | `0x404` | 1 | scans tree comparing keys with memcmp from +0x8 | body read (batch 046) |
| `0x700067c864` | `0x5c` | 1 | recursively frees both tree children then the node | body read (batch 046) |
| `0x700067c8c0` | `0x110` | 1 | looks up a key in the tree with memcmp | body read (batch 046) |
| `0x700067c9d0` | `0x7d0` | 0 | reads the attrib_boost, attrib_value and show_token fields into a stat record, freeing its temp s... | body read (batch main-022) |

</details>
<details>
<summary><code>0x7000680000</code> – <code>0x70006bffff</code> · 40 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000683f54` | `0x30c` | 1 | computes expf ratio between two looked-up values | body read (batch 046) |
| `0x7000685aa0` | `0x359c` | 1 | loads and parses the personality table XML (`"frontend//personality_table.xml"`) for the career fro... | body read (batch main-022) |
| `0x700068b7a8` | `0x728` | 3 | sorts collected entries with qsort comparator `f_700077a414` | body read (batch 046) |
| `0x700068f3e0` | `0xfc` | 0 | null-checks both arguments then compares strings with strncmp | body read (batch 047) |
| `0x700068fc40` | `0x20` | 2 | aborts through the libc++ "vector" length_error path with the text buffer at `x0`+`0x4c0` | body read (batch main-022) |
| `0x7000690f90` | `0x4fc` | 1 | sorts an array with qsort and logs duplicate assignments | body read (batch 047) |
| `0x7000692500` | `0x24` | 0 | deleting destructor: calls `f_700069245c` then frees the object | body read (batch 047) |
| `0x7000699ec4` | `0x18c` | 1 | picks a random attribute and reports an unknown index | body read (batch 047) |
| `0x700069a3f0` | `0xa8` | 1 | sets an attribute by index, error path through `f_700183c0c8` | body read (batch 047) |
| `0x700069a498` | `0x68` | 1 | sets an attribute when index is at most `0x63`, else logs error | body read (batch 047) |
| `0x700069ac00` | `0x290` | 2 | formats the "Style %d" label with snprintf, falling back to "Default" | body read (batch main-022) |
| `0x700069ba30` | `0x118c` | 1 | loads the create-player animation definitions (CreatePlayerAnimDefns.xml) and builds the clip list | body read (batch main-022) |
| `0x700069cbbc` | `0x124` | 2 | allocates from the UI Engine Mem Pool and copies two fields | body read (batch 047) |
| `0x700069cce0` | `0x254` | 1 | builds an INV_ANON inventory entry and registers it | body read (batch 047) |
| `0x700069e180` | `0x3ac` | 1 | extracts the "Use" token from a text line (strstr then memcpy/strcpy) into the caller's buffer | body read (batch main-022) |
| `0x700069f1b0` | `0x224` | 3 | formats text with snprintf after strlen and strncpy | body read (batch 047) |
| `0x70006a0480` | `0x24e0` | 0 | vtable slot 3: builds the player card text (2884 lines) with the `"[NONE]"` fallback | body read (batch main-022) |
| `0x70006a9e64` | `0x26c` | 1 | clears the `0x20`-byte list header at +`0x820` then sorts it | body read (batch 047) |
| `0x70006aa26c` | `0x5c` | 0 | compares two objects by strcmp on the strings at +`0x40` | body read (batch 047) |
| `0x70006aae80` | `0x14` | 1 | aborts through the libc++ "vector" length_error path, then tails `f_70006aae94` | body read (batch main-022) |
| `0x70006aae94` | `0x14` | 3 | the same "vector" length_error abort reached from three callers, tailing `f_70006aaea8` | body read (batch main-022) |
| `0x70006ab0a0` | `0x840` | 1 | loads PersonalizedAnims.xml and parses its numeric ids with atoi into the animation table | body read (batch main-022) |
| `0x70006ac344` | `0x2f4` | 8 | validates the position argument and prints "ERROR! Invalid position for player in GeneratePlayer!" | body read (batch main-022) |
| `0x70006b3164` | `0x1fc` | 1 | formats player string with snprintf, calls `f_70018bae60` | body read (batch 048) |
| `0x70006b3360` | `0x1a0` | 1 | byte range check then strcmp name lookup | body read (batch 048) |
| `0x70006b3500` | `0x184` | 1 | builds key with snprintf then strcmp matches entry | body read (batch 048) |
| `0x70006b3f64` | `0x29c` | 3 | zeroes buffer with memset then fills via `f_7001844d48` | body read (batch 048) |
| `0x70006b4200` | `0xd0` | 2 | finds a player index by name, strcasecmp-ing over the roster | body read (batch main-022) |
| `0x70006b4a50` | `0x494` | 2 | selects a canned presentation line among the "Joanna", "Random" and "Recap" entries | body read (batch main-022) |
| `0x70006b4ee4` | `0x448` | 2 | copies player data with memcpy after null checks | body read (batch 048) |
| `0x70006b56c0` | `0x19c` | 21 | strcmp-matching a name and writing count to `x3` | body read (batch 048) |
| `0x70006b65e0` | `0x23c` | 1 | encodes the `x2`/`x3` string through the `"Z.147:=@CFILORUX"` character set using `f_70006b5bb4` | body read (batch main-022) |
| `0x70006b682c` | `0xd4` | 4 | memset buffer then fills via `f_70006b6900` and `f_70006b6c10` | body read (batch 048) |
| `0x70006b6900` | `0x310` | 3 | collects entries, memcpy copies then qsort sorts | body read (batch 048) |
| `0x70006b6f9c` | `0xd4` | 2 | memset then fill via `f_70006b7070` and `f_70006b6c10` | body read (batch 048) |
| `0x70006b7070` | `0x300` | 2 | builds record list with `f_70006b5bb4` and memcpy | body read (batch 048) |
| `0x70006b7370` | `0x1f0` | 1 | memset then qsort with `f_70006b65e0` comparator | body read (batch 048) |
| `0x70006b7a30` | `0x2c0` | 2 | collects via `f_70006b5bb4` then qsort sorts | body read (batch 048) |
| `0x70006b7cf0` | `0x170` | 1 | computes totals via `f_70006b6330` then qsort | body read (batch 048) |
| `0x70006ba860` | `0xb0` | 0 | vtable slot 2: lazily allocates the `0xbb0`-byte sit-tree object (FESitchTree.sit) at +`0xa80` | body read (batch main-022) |

</details>
<details>
<summary><code>0x70006c0000</code> – <code>0x70006fffff</code> · 103 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70006c37f4` | `0xb8` | 0 | hash lookup at +`0xda0`, parses result text with atof | body read (batch 049) |
| `0x70006c6810` | `0x68` | 0 | vtable slot 15: copies the DialogSceneFE.dsd path (max `0xff`) into +`0x6c8` and allocates a `0x68`-byt... | body read (batch main-022) |
| `0x70006c6990` | `0x24c` | 0 | formats bytes at +`0x34c`..+`0x34e` with `std::to_string` | body read (batch 050) |
| `0x70006c6ff8` | `0x44` | 0 | vtable slot 8: when the +`0x170` flag is set, runs the "Exit" helper and stores its result at +`0x174` | body read (batch main-022) |
| `0x70006c703c` | `0xcc` | 0 | vtable slot 9: runs the "Complete Alt" action `f_70006ce88c`, the Exit helpers, then dispatches the... | body read (batch main-022) |
| `0x70006c74b0` | `0x54` | 0 | vtable slot 40: starts the background movie through the PlayMovieBkgd path `f_70004cc464` | body read (batch main-022) |
| `0x70006c7504` | `0x30` | 0 | vtable slot 41: stops the movie through `f_70004cc564` ("StopMovie") when the check passes | body read (batch main-022) |
| `0x70006c9420` | `0xf8` | 1 | rebuilds vector at +0x8 with `f_70006c9518` team-league objects | body read (batch 050) |
| `0x70006c9518` | `0x3ec` | 2 | writes the "RTTSTeamLeague" row with league_id and calendar_date | body read (batch main-022) |
| `0x70006c9b68` | `0x100` | 0 | compares key at +`0x6c8` then parses value with atoi | body read (batch 050) |
| `0x70006c9d7c` | `0xcc` | 0 | vtable slot 14: builds the "Camera Playlist %d : View %d" / "Camera View %d" debug labels | body read (batch main-022) |
| `0x70006c9fe4` | `0x1c` | 3 | aborts through the libc++ "vector" length_error path with the text at `x0`+`0x4c0` | body read (batch main-022) |
| `0x70006ca000` | `0x190` | 0 | vtable slot 225: initialises the minigame block at +`0x6c8` (0.15 and 2.0 doubles) and calls f_7001... | body read (batch main-022) |
| `0x70006cb618` | `0x29c` | 0 | vtable slot 5: loads the presentation data files (SPresDataFE.spf, PresAudio_*.paf, PresOsdEventD... | body read (batch main-022) |
| `0x70006cc000` | `0x7c` | 0 | vtable slot 115: formats the record id at `x1`+0x4 through the "cras" formatter and calls `f_7001a3f180` | body read (batch main-022) |
| `0x70006cc07c` | `0x7c` | 0 | vtable slot 116: the same id formatting and "cras" line, but calling `f_7001a3f7c4` | body read (batch main-022) |
| `0x70006cc0f8` | `0x608` | 0 | vtable slot 61: debug-prints the streaming/loaded presentation id, author line and sub-pres/canne... | body read (batch main-022) |
| `0x70006cc700` | 0xc | 0 | vtable slot 4: returns the class-name string "PresEngineBase" held at this+`0xb79` | body read (batch main-022) |
| `0x70006cca04` | 0xc | 0 | returns this+`0xb79`, the object's embedded "PresEngineBase" name string | body read (batch main-023) |
| `0x70006cce6c` | `0x344` | 0 | StartActor path: picks one of the four BodyMeta model names to build the actor that is being spawned | body read (batch main-023) |
| `0x70006cd834` | 0xc | 0 | returns this+`0xe7b`, the object's embedded "SceneBase" class-name string | body read (batch main-023) |
| `0x70006cd910` | 0xc | 0 | returns this+`0xe7b`, the embedded "SceneBase" class-name string | body read (batch main-023) |
| `0x70006cd94c` | 0xc | 0 | returns this+`0xe7b`, the embedded "SceneBase" class-name string | body read (batch main-023) |
| `0x70006cd9b8` | 0x4 | 0 | destructor slot: tail-calls free (`f_70005b19d0`) on this | body read (batch main-023) |
| `0x70006cda2c` | `0x74` | 1 | initializes score and reward record at +`0xad8` | body read (batch 050) |
| `0x70006cdaa0` | `0x860` | 1 | loads frontend//rtts//MiniGames.xml and logs "score: %s, reward: %s" while filling the RTTS minig... | body read (batch main-023) |
| `0x70006ce7f0` | `0x9c` | 1 | handles Complete Alt path, reads flag +`0x1c`, calls `f_70006cfb54` | body read (batch 050) |
| `0x70006ce88c` | `0x870` | 2 | RTTS minigame completion: clears +`0x1c` and writes minigame_id/difficulty/was_skipped, logging "Co... | body read (batch main-023) |
| `0x70006d03a8` | `0x4a4` | 0 | enters the DOWN_IDLE state: resets via `f_70006cfeac`, clears +`0x44` and allocates new arrays | body read (batch main-024) |
| `0x70006d084c` | `0x158` | 0 | replay-complete RTTS message: checks the `x3`+`0x38`/+`0x10` pointers then tails `f_70006d0cd8` | body read (batch main-024) |
| `0x70006d0cd8` | `0x88` | 3 | copies a string with strncpy and calls `f_70005e6b40` | body read (batch 050) |
| `0x70006d1710` | `0x80` | 0 | IDLE-state virtual handler: indirect call through vtable +`0xd8`, stores the result at +`0x28` | body read (batch main-024) |
| `0x70006d1790` | `0x144` | 0 | ACTION-state virtual handler: indirect call through vtable +`0x58`, then `f_7001442f9c` and `f_700144b034` | body read (batch main-024) |
| `0x70006d18d4` | `0x14c` | 0 | RESULT-state virtual handler: takes a boolean in `x1` and dispatches through vtable +`0x60` | body read (batch main-024) |
| `0x70006d1e6c` | `0x110` | 0 | IDLE-state virtual handler: +`0xd8` dispatch then a musttail call through the object's +`0x20` method | body read (batch main-024) |
| `0x70006d2440` | `0x1a8` | 0 | RESULT-state virtual handler: vtable +`0xd8` dispatch plus `f_7001442f9c` parameter writes | body read (batch main-024) |
| `0x70006d25e8` | `0x1d0` | 0 | slot 10 handler of the RESULT/TRANS class: +`0xd8` dispatch then a musttail vtable +`0x20` call | body read (batch main-024) |
| `0x70006d2828` | `0x15c` | 0 | TRANS-state virtual handler: +`0xd8` dispatch then musttail call through vtable +`0x20` | body read (batch main-024) |
| `0x70006d2984` | `0xf4` | 0 | slot 10 handler of the TRANS/RESULT class: +`0xd8` dispatch, keeps `x1`, then a vtable +`0x20` tail | body read (batch main-024) |
| `0x70006d5050` | `0x3ac` | 0 | pitch-selection step: switches between the RTTSMG_P_FB/CURVE/CHANGE modes and copies names with s... | body read (batch main-024) |
| `0x70006d6100` | `0x560` | 0 | formats state with snprintf and calls `f_7000ab9a3c` | body read (batch 050) |
| `0x70006d6c50` | `0x284` | 2 | clears the batter-vs-pitcher matchup stats to 0 and logs which pair was cleared | body read (batch main-024) |
| `0x70006d6ed4` | `0xe0` | 1 | string fixup on a HiddenFluxNode name, then tail-calls `f_7000574c40` | body read (batch main-024) |
| `0x70006d90b0` | `0x270` | 1 | memsets block from +`0x2a0` and compares 64-bit values | body read (batch 051) |
| `0x70006da4e0` | `0x360` | 1 | loads a named asset through `f_70007703f0` and caches it | body read (batch 051) |
| `0x70006dbc60` | `0x630` | 1 | clears `0x40` bytes at +`0x426` and loads an asset | body read (batch 051) |
| `0x70006ddc00` | `0x480` | 1 | memsets a `0x1d8`-byte block and rebuilds records | body read (batch 051) |
| `0x70006de080` | `0x690` | 1 | memsets a block then parses text numbers with atof | body read (batch 051) |
| `0x70006e072c` | `0x44` | 0 | sets the show flag then calls `f_70006fe6b4` ShowPresentation | body read (batch 051) |
| `0x70006e0dd8` | `0xa8` | 2 | loads a Texture resource into +`0x768` then calls `f_70006e0e80` | body read (batch 051) |
| `0x70006e8a10` | `0xa0` | 2 | copies `0x410` bytes into +`0x250` and registers the record | body read (batch 051) |
| `0x70006e8ab0` | `0x3dc` | 1 | matches a record by name with strcmp and byte +`0x26` | body read (batch 051) |
| `0x70006e8edc` | `0xe0` | 6 | looks up a record by name and compares halfword at +0x4 | body read (batch 051) |
| `0x70006ea334` | `0xf0` | 1 | looks up a record keyed by roster_player_id | body read (batch 051) |
| `0x70006ea424` | `0x13c` | 1 | looks up a player record keyed by roster_player_id | body read (batch 051) |
| `0x70006ea560` | `0x25c` | 1 | matches table entries by name against the list at +`0x6c0` | body read (batch 051) |
| `0x70006eacc8` | `0x50` | 2 | forwards attribute set to `f_700183c0c8` after `f_7001843d80` | body read (batch 051) |
| `0x70006eaea0` | `0x314` | 1 | loads one of the Frontend Schedule career files (162, spring, tripleA, `doubleA.bin`) | body read (batch main-024) |
| `0x70006eb1f4` | `0x30` | 1 | applies `schedule_constants.bin` to the looked-up object | body read (batch 051) |
| `0x70006eb224` | `0x7c` | 1 | loads `schedule_constants.bin` and `tripleA.bin`, builds the schedule | body read (batch 051) |
| `0x70006eb2a0` | `0xe40` | 1 | builds the schedule table with memset and per-entry builders | body read (batch 051) |
| `0x70006ef568` | `0xbcc` | 3 | 843-line scheduler: dispatches on a schedule id (`x1` <= `0x3e`) to one of the ScheduleTo* transitions | body read (batch main-024) |
| `0x70006f0648` | `0xa88` | 1 | builds a two-part label in the "%s (%s)" shape (memset buffer plus formatters) and posts it | body read (batch main-024) |
| `0x70006f3644` | `0x1a8` | 1 | formats a contract/money figure with snprintf in the `"%d.%dM"` pattern | body read (batch main-024) |
| `0x70006f38d4` | `0x338` | 1 | formats the three-part "%s %s^n^^n^%s" line into a padded buffer | body read (batch main-024) |
| `0x70006f3c0c` | `0x3ec` | 1 | builds the `"%d/%d"` progress counter and pushes it to the UI layer | body read (batch main-024) |
| `0x70006f4054` | `0x430` | 1 | second `"%d/%d"` counter builder: masks the posted id with `0xfc` and reads through `f_70007695f8` | body read (batch main-024) |
| `0x70006f4c3c` | `0x38` | 2 | schedules RTTS amateur celebration `0x2d` when the state check passes | body read (batch 052) |
| `0x70006f4c74` | `0x38` | 1 | schedules RTTS amateur celebration `0x2e` when the state check passes | body read (batch 052) |
| `0x70006f4cac` | `0x38` | 1 | schedules RTTS amateur celebration `0x2f` when the state check passes | body read (batch 052) |
| `0x70006f51c0` | `0x360` | 1 | contracts-table formatter: builds the padded single-name cell then the two-name label with snprintf | body read (batch main-024) |
| `0x70006f5730` | `0x4e0` | 1 | concatenates padded name cells with strcat into the contracts string, using the EMPTY sentinel | body read (batch main-024) |
| `0x70006f5c10` | `0x508` | 1 | two-name label builder with a `0x18` stack slot guard that hands off to `f_70008a78ac` | body read (batch main-024) |
| `0x70006f6118` | `0x188` | 1 | two-name label builder for the `x2` != 0 case, writing through `f_70008a78ac` and `f_700070d47c` | body read (batch main-024) |
| `0x70006f6464` | `0x180` | 1 | two-name label builder taking three args; builds the text only when `x3` != 0 | body read (batch main-024) |
| `0x70006f65e4` | `0x178` | 1 | another two-name label builder with the `x3` != 0 guard and a `f_7000c9e854` formatting tail | body read (batch main-024) |
| `0x70006f675c` | `0x29c` | 1 | formats a money figure as `"%.2fM"` with snprintf after reading the record via `f_70008a78ac` | body read (batch main-024) |
| `0x70006f69f8` | `0x198` | 1 | two-name label builder with the `x2` != 0 guard and `f_7000480d58`/`f_700047f664` value reads | body read (batch main-024) |
| `0x70006f6b90` | `0x1a0` | 2 | shared two-name label builder used by two call sites, guarded by `x2` != 0 | body read (batch main-024) |
| `0x70006f6d30` | `0x128` | 1 | two-name label builder that posts id `0x13` and appends the EMPTY sentinel | body read (batch main-024) |
| `0x70006f6e58` | `0x250` | 1 | 160-line two-name label builder with the EMPTY sentinel and `f_70004bb3b0` value formatting | body read (batch main-024) |
| `0x70006f70a8` | `0x250` | 1 | twin of `0x70006f6e58` (same single caller and callees) for the other field variant | body read (batch main-024) |
| `0x70006f8f34` | `0x274` | 1 | two-name label builder that copies with strncpy and formats the value via `f_70004bb3b0` | body read (batch main-024) |
| `0x70006f91a8` | `0x230` | 1 | posts id `0x13` and builds a two-name label unless the read id byte equals 4 | body read (batch main-024) |
| `0x70006f93d8` | `0x230` | 1 | same id-byte-4 guarded label builder as `0x70006f91a8`, serving the other caller | body read (batch main-024) |
| `0x70006f9608` | `0x22c` | 1 | two-name label builder: loads the row with `f_700076c680` then requests column 8 via `f_700076c360` | body read (batch main-024) |
| `0x70006f9834` | `0x22c` | 1 | twin of `0x70006f9608` that requests column 9 instead of 8 | body read (batch main-024) |
| `0x70006f9a60` | `0x18c` | 1 | two-name label builder that requests column 7 via `f_700076c360` and then reads with `f_700067e500` | body read (batch main-024) |
| `0x70006fa040` | `0x498` | 1 | 319-line two-name label builder that posts id `0x13` and fills a stack cell | body read (batch main-024) |
| `0x70006fa4d8` | `0x244` | 2 | two-caller label builder zeroing a `0x200`-byte buffer then formatting via `f_70004ba010` | body read (batch main-024) |
| `0x70006fa860` | `0xcac` | 1 | 868-line column-label builder mixing record reads (`f_7001825c20`/`f_7001825660`) with strcat | body read (batch main-024) |
| `0x70006fb50c` | `0x2c0` | 1 | formats a minor-league money value with snprintf in the `"%d.%dM"` shape | body read (batch main-024) |
| `0x70006fb8bc` | `0x154` | 1 | label builder guarded by `f_70008a78ac` then `f_70018199e4`, writing snprintf output | body read (batch main-024) |
| `0x70006fba10` | `0xc8` | 1 | short label builder reading the +`0xc8` field after the two guards | body read (batch main-024) |
| `0x70006fbad8` | `0xc8` | 1 | the same +`0xc8` label builder, reached from caller `0x70007b2e98` | body read (batch main-024) |
| `0x70006fbba0` | `0xc8` | 1 | the same +`0xc8` label builder, reached from caller `0x70007b3634` | body read (batch main-024) |
| `0x70006fbc68` | `0x1bc` | 1 | label builder that tests `f_700076c320` and zeroes a `0x200`-byte buffer | body read (batch main-024) |
| `0x70006fbe24` | `0x180` | 1 | label builder writing into the `x29`-`0xf8` stack buffer with the EMPTY sentinel | body read (batch main-024) |
| `0x70006fc09c` | `0x168` | 1 | schedules ManuallySimmedAmateurDraft when the state check passes | body read (batch 052) |
| `0x70006fdb78` | `0x60` | 1 | schedules the contract-reveal presentation: tests `f_7000aa617c` then calls `f_70008a0b00` | body read (batch main-024) |
| `0x70006fdbd8` | `0x60` | 1 | schedules the last-chance-opportunity presentation, body identical to `0x70006fdb78`; not ASTC code | body read (batch main-024) |
| `0x70006fe2a0` | `0x414` | 1 | 283-line label builder calling `f_7000725020`/`f_7001825c20` around a `0x2e8` stack block | body read (batch main-024) |
| `0x70006fe6b4` | `0xcc` | 2 | shows the presentation: `f_7000725020`/`f_7000725070` then `f_70008a0b00` | body read (batch main-024) |

</details>
<details>
<summary><code>0x7000700000</code> – <code>0x700073ffff</code> · 45 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000703cb0` | `0x2f0` | 1 | dumps one notification map entry in the brace format and recurses into `f_7000704b34` | body read (batch main-024) |
| `0x7000707ad0` | `0x394` | 1 | looks up a player by name on a team and logs the could-not-find error when missing | body read (batch main-024) |
| `0x7000713450` | `0x2c4` | 5 | removes a player, logging through `f_700073c700` on failure | body read (batch 053) |
| `0x7000713d5c` | `0xc0` | 1 | removes a player keyed at +`0x98`, error-logs via `f_700073c700` | body read (batch 053) |
| `0x700071ccc8` | `0x364` | 3 | writes the amateur-draft save keys (calendar_date, user_draft_picks) for a manual sim | body read (batch main-024) |
| `0x700071d02c` | `0x14` | 1 | `std::vector` bounds check for the +`0x4c0` vector: throws the length_error path then `f_700071d040` | body read (batch main-024) |
| `0x700071e5ac` | `0x184` | 3 | designates a player for assignment; logs the unable-to-remove-player error string when it fails | body read (batch main-024) |
| `0x7000720980` | `0x600` | 11 | validates that no player is assigned to more than one team and logs the error | body read (batch main-024) |
| `0x7000721c30` | `0x180` | 2 | validates the player position, error-logging through `f_70006ac344` | body read (batch 053) |
| `0x7000724190` | `0xf8` | 1 | builds a player name string with strncpy and strncat | body read (batch 053) |
| `0x7000724990` | `0x200` | 3 | allocates a stats view with operator new then calls `f_7000724878` | body read (batch 053) |
| `0x7000724bb4` | `0x23c` | 1 | builds the messages/Inbox UI path and loads it through the AssetBinder helpers | body read (batch main-024) |
| `0x7000725070` | `0x20` | 4 | tail memcpy of `0xbe0` bytes from the [+`0x9a0`] buffer | body read (batch 054) |
| `0x7000725090` | `0x234` | 6 | range-checks the id (`x1`-`0x19` <= 9) and fills the Y057 row through `f_70007d02e8` | body read (batch main-024) |
| `0x70007252c4` | `0xbc` | 3 | formats a date through `f_70004d274c` with %.2d pattern | body read (batch 054) |
| `0x7000725810` | `0x3484` | 1 | 3744-line contract formatter: parses years and option periods and concatenates the salary text | body read (batch main-024) |
| `0x7000728c94` | `0x4c` | 1 | gets the id 0xc label and appends it with strcat | body read (batch 054) |
| `0x7000728ce0` | `0x1b0` | 1 | iterates entries appending their text into a buffer with strcat | body read (batch 054) |
| `0x7000728e90` | `0x3c` | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| `0x7000728ecc` | `0xd4` | 1 | appends a sub-object string or empty fallback via strcat | body read (batch 054) |
| `0x7000728fa0` | `0x44` | 1 | gets the id 0xe label and appends it with strcat | body read (batch 054) |
| `0x7000728fe4` | `0x38` | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| `0x700072901c` | `0x38` | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| `0x7000729054` | `0x4c` | 1 | gets the id `0x10` label and appends it with strcat | body read (batch 054) |
| `0x70007290a0` | `0x4b4` | 1 | builds the two-name plus tied-for reference line | body read (batch main-024) |
| `0x700072b0e0` | `0x254` | 1 | loads the 'Y057' row and updates through the setters | body read (batch 054) |
| `0x700072b520` | `0x170` | 1 | checks argument <= `0x21` then loads the 'Y057' row | body read (batch 054) |
| `0x700072d1bc` | `0x44` | 1 | manager `0x13` query then tails the delete-message handler | body read (batch 054) |
| `0x700072d200` | `0x44` | 1 | manager `0x13` query then tails the delete-all handler | body read (batch 054) |
| `0x700072d25c` | `0xa4` | 1 | creates a 'New Message' notification under Notification System | body read (batch 054) |
| `0x700072d300` | `0x3a4` | 2 | builds a Notification System record stamped with the current time | body read (batch main-024) |
| `0x700072d7a0` | `0x138` | 1 | second Notification System path: stamps the time and posts via `f_70018263f8`/`f_700182cfc0` | body read (batch main-024) |
| `0x700072dbc8` | `0x48` | 2 | recursively frees tree nodes, clears links, tails the deallocator | body read (batch 054) |
| `0x700072fce0` | `0x680` | 1 | adds a player to the organization; logs the add-failed error when the roster insert fails | body read (batch main-024) |
| `0x7000732050` | `0x4c8` | 2 | collects entries into an array and sorts them with qsort | body read (batch 054) |
| `0x7000733a50` | `0x1a0` | 1 | collects records and sorts them with qsort | body read (batch 054) |
| `0x7000733bf0` | `0x1a50` | 3 | 1882-line decoder of the encoded player strings into record fields | body read (batch main-024) |
| `0x7000735d00` | `0x1f0` | 1 | collects records into an array, sorts, then fetches by key | body read (batch 054) |
| `0x7000736aac` | `0x34` | 1 | frees the +`0x780` object and clears the pointer | body read (batch 054) |
| `0x7000736ae0` | `0x100` | 1 | fills `0x341c` bytes with `0xff` and reports duplicate assignment | body read (batch 054) |
| `0x7000739de0` | `0x7d0` | 1 | record tree walk keyed on the `_XMLLODSLRIGLMAPUDTA` field | body read (batch 054) |
| `0x700073b1e0` | `0x16c` | 1 | clears the `0xd070`-byte table and sorts it with qsort | body read (batch 054) |
| `0x700073c1f8` | `0x28` | 1 | removes a player then reports the failing removal | body read (batch 054) |
| `0x700073c220` | `0x4e0` | 4 | promotes a player to closer (CP) and logs the promote-failed error | body read (batch main-024) |
| `0x700073c700` | `0xb04` | 6 | benches a player out of the closer role and logs the bench-failed error | body read (batch main-024) |

</details>
<details>
<summary><code>0x7000740000</code> – <code>0x700077ffff</code> · 54 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700074443c` | `0xb4` | 2 | sets an attribute by index or logs a no-attribute error | body read (batch 054) |
| `0x70007444f0` | `0x214` | 1 | loads the player file via `f_7000743840` then deserialises it | body read (batch 054) |
| `0x7000744d00` | `0xa4` | 2 | logs the player loop count then iterates with `f_7000658af0`/`f_7000658ba0` | body read (batch main-024) |
| `0x70007467b0` | `0x280` | 5 | switches a mode 0..10 through the table named by the 6666 literal and the `f_70017d2b`* accessors | body read (batch main-024) |
| `0x7000747fe0` | `0x450` | 1 | fills a roster entry with the oooo placeholder pattern via `f_70017d2b00`/`f_70007696a4` | body read (batch main-024) |
| `0x700074894c` | `0x518` | 1 | sorts entries with qsort then calls `f_7000748e64` | body read (batch 055) |
| `0x70007490c0` | `0x948` | 1 | collects and sorts records with qsort, then walks them | body read (batch 055) |
| `0x7000749a08` | `0x134` | 1 | builds a 6-entry list, sorts it, calls `f_7000748690` | body read (batch 055) |
| `0x7000749b3c` | `0x134` | 1 | builds an 8-entry list, sorts it, calls `f_7000748690` | body read (batch 055) |
| `0x700074a08c` | `0xd28` | 1 | large sorted record builder calling `f_7000767898` and `f_700185bcf0` | body read (batch 055) |
| `0x700074b080` | `0x6d0` | 1 | sorts a list with qsort then walks it via `f_700185bcf0` | body read (batch 055) |
| `0x700074d290` | `0x1910` | 1 | 1640-op memset-and-fill routine calling `f_700074d178` | body read (batch 055) |
| `0x700074eba0` | `0xc44` | 1 | 801-op memset builder calling `f_700184a540`/`f_7001849974` | body read (batch 055) |
| `0x700074f8a0` | `0x1910` | 1 | 1660-op builder storing pointers into array [`x9`+(`x8`<<3)] | body read (batch 055) |
| `0x7000753f10` | `0x238` | 6 | clears output pointer, memsets, then calls `f_700074f8a0` | body read (batch 055) |
| `0x70007541d0` | `0x25c` | 11 | memsets output then tail-calls `f_700075442c` after `f_700074d290` | body read (batch 055) |
| `0x7000757380` | `0x290` | 6 | memsets `0xe00` bytes then initialises via `f_700184e4bc` | body read (batch 055) |
| `0x7000758a70` | `0x3e0` | 1 | memsets then reports duplicate assignment via `f_7000720980` | body read (batch 055) |
| `0x7000759650` | `0x578` | 2 | generates female players onto teams when the FEMALE_ROSTERS game option is enabled | body read (batch main-024) |
| `0x700075a960` | `0x80` | 1 | initialises `0x398`-byte block and pointers +`0x398`/+`0x3a0`/+`0x400` | body read (batch 055) |
| `0x700075d200` | `0x6d0` | 1 | tests sign bit of +`0x398` then memsets and rebuilds | body read (batch 055) |
| `0x700075e514` | `0x48` | 3 | allocates object with operator new and stores at +`0x7d8` | body read (batch 055) |
| `0x700075e55c` | `0x30` | 3 | frees object at +`0x7d8` and clears the pointer | body read (batch 055) |
| `0x700075e64c` | `0x9b4` | 2 | writes the franchise/career save settings (num_mlb_games, num_milb_games, game_mode) | body read (batch main-024) |
| `0x7000761320` | `0x62c` | 1 | builds and sorts a table with qsort, calls `f_700079ed40` | body read (batch 055) |
| `0x70007626c8` | `0x178` | 1 | computes power-based formula using pow and `f_7000761d60` | body read (batch 056) |
| `0x7000763388` | `0x188` | 1 | guards `x0` <= `0x1d`, then sorts array with qsort | body read (batch 056) |
| `0x7000765360` | `0xf84` | 1 | logs the home and away notable players of the game, including the NULL case "Away notable player... | body read (batch main-025) |
| `0x700076b434` | `0x388` | 1 | formats a "%s: %d for %d" stat line into the caller buffer with strlen and strcat | body read (batch main-025) |
| `0x700076b7bc` | `0xc0` | 1 | formats a pitcher line "%s: %s IP, %d BB, %d K" with strncpy and the %1.2f formatter `f_7001859b50` | body read (batch main-025) |
| `0x700076cd4c` | `0xdc` | 1 | copies string with strncpy, sets +`0x40` zero and +`0x44` = 6 | body read (batch 056) |
| `0x700076ce28` | `0x1c` | 1 | zeroes `0x28` bytes at `x0` then strncpy of `0x27` | body read (batch 056) |
| `0x700076ce44` | `0x1c` | 1 | zeroes +0x8, +`0x10`, +`0x28` then strncpy `0x13` bytes | body read (batch 057) |
| `0x70007700ec` | `0xd4` | 0 | compares +0x4 ints then strcmp, zero when null | body read (batch 057) |
| `0x7000770900` | `0x190` | 6 | logs "Looping over all teams to find a player" and prints "Found %s %s on the %s roster" once the... | body read (batch main-025) |
| `0x7000770a90` | `0x19c` | 13 | builds array with `f_7000771b10` then sorts with qsort | body read (batch 057) |
| `0x7000771890` | `0x168` | 3 | loads list at +`0x6c0` and sorts it with qsort | body read (batch 057) |
| `0x7000771b10` | `0x544` | 20 | memsets a buffer, fills it, then qsorts | body read (batch 057) |
| `0x7000772250` | `0x2c0` | 1 | fills candidate list from `f_700181c8f8` and qsorts | body read (batch 057) |
| `0x70007727f0` | `0x2d4` | 1 | guarded list build then qsort | body read (batch 057) |
| `0x7000772b00` | `0x260` | 5 | guards `x0`-`0x1d` then qsorts built table | body read (batch 057) |
| `0x7000772d60` | `0x324` | 1 | two loaders, builds table via `f_7000771b10`, qsorts | body read (batch 057) |
| `0x7000773800` | `0x2e0` | 1 | loads count at +0 then sorts list with qsort | body read (batch 057) |
| `0x7000773ae0` | `0x2c0` | 3 | qsorts `0x4368`-byte table using `f_7000def868` | body read (batch 057) |
| `0x7000774820` | `0x260` | 1 | memsets a record then fills it via five helpers | body read (batch 057) |
| `0x7000774c30` | `0x4b0` | 3 | memsets and allocates then calls `f_70007750e0` | body read (batch 057) |
| `0x700077aa60` | `0x30` | 2 | opens via `f_7001863710` then memsets via `f_70018639e4` | body read (batch 057) |
| `0x700077aca0` | `0x70` | 0 | compares +0x8 values then strcmp, zero when null | body read (batch 057) |
| `0x700077ad10` | `0x230` | 7 | memsets, fills via `f_7000771b10`, then qsorts | body read (batch 057) |
| `0x700077b2f0` | `0xd0` | 4 | stores `x8` into +`0xd80` object then memsets `0x320` bytes | body read (batch 057) |
| `0x700077b3c0` | `0x2e0` | 15 | if non-null sorts records with qsort and five helpers | body read (batch 057) |
| `0x700077f200` | `0x268` | 1 | collects entries then qsorts with comparator `f_700077ee6c` | body read (batch 058) |
| `0x700077f468` | `0x14` | 1 | tail qsorts entries of size `0x18` using comparator at +`0xd98` | body read (batch 058) |
| `0x700077f8dc` | `0x424` | 1 | collects entries via `f_700079b240` then qsorts them | body read (batch 058) |

</details>
<details>
<summary><code>0x7000780000</code> – <code>0x70007bffff</code> · 60 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000781110` | `0x278` | 3 | builds array via `f_700181ac54` then qsorts it | body read (batch 058) |
| `0x7000782750` | `0x224` | 2 | clears record then qsorts via `f_7000782974` | body read (batch 058) |
| `0x70007852e4` | `0x6cc` | 5 | builds a list in stack slots then qsorts it | body read (batch 058) |
| `0x70007882a0` | `0x274` | 1 | builds candidate array, qsorts it, calls `f_700079ae2c` | body read (batch 058) |
| `0x7000789970` | `0x1ef0` | 1 | CPU trade logic driver: prints "*** CPU Trade Logic for %s ***" then loops the teams making trade... | body read (batch main-025) |
| `0x700078b860` | `0x3a8` | 1 | adds the user team to the list of teams with matching players ("User team (%s) randomly added") b... | body read (batch main-025) |
| `0x700078bcf4` | `0x4c` | 1 | formats two strings through `f_7001844144` after null check | body read (batch 058) |
| `0x700078d6bc` | `0x34` | 1 | clears record then calls CPU trade logic `f_7000789970` | body read (batch 058) |
| `0x700079255c` | `0x430` | 1 | reads a "sKFF"-tagged chunk through `f_70006b3748` and `f_70006b3c50` and returns a success bool | body read (batch main-025) |
| `0x7000793538` | `0x38` | 1 | tail qsorts `0x12c` entries of `0x68` bytes | body read (batch 058) |
| `0x7000795a10` | `0x1c20` | 1 | loads `"frontend//franchise//TradeScoreSystem.xml"` and scores trades from rolePct, positionPct, si... | body read (batch main-025) |
| `0x700079cf60` | `0xc40` | 1 | 871-line reader for a "PsKFF"-tagged block: header check then record loop through `f_700079e3b0` | body read (batch main-025) |
| `0x70007a1a5c` | `0x14` | 5 | calls nlohmann JSON `f_70007a1a70` then tail-calls `f_70007a2420` | body read (batch 059) |
| `0x70007a1a70` | `0x9b0` | 6 | nlohmann JSON loader for `"FRONTEND/Uniforms/MlbUnis.json"` (library code) | body read (batch main-025) |
| `0x70007a2420` | `0x9cc` | 1 | nlohmann JSON loader for `"FRONTEND/Uniforms/MlbUniRules.json"` (library code) | body read (batch main-025) |
| `0x70007a2e24` | `0xf8` | 4 | reads JSON-backed field at +`0xe70`, returns it when positive | body read (batch 059) |
| `0x70007a2f1c` | `0x114` | 8 | returns `LD16[field+0x1c]` from the JSON object | body read (batch 059) |
| `0x70007a3330` | `0x328` | 3 | builds the uniform JSON structure via `f_70007a1a70` | body read (batch 059) |
| `0x70007a3658` | `0x110` | 5 | calls nlohmann JSON `f_70007a1a70` then returns 0 | body read (batch 059) |
| `0x70007a381c` | `0x74` | 2 | fetches a JSON field then tail-calls `f_70007a3890` | body read (batch 059) |
| `0x70007a3cd0` | `0xdc` | 1 | copies and compares helmet decal name strings | body read (batch 059) |
| `0x70007a3dac` | `0x744` | 1 | parses one uniform entry's uniform_path, assetname, dpy_name, decalInfo and gameid fields into th... | body read (batch main-025) |
| `0x70007a44f0` | `0x450` | 2 | parses a uniform rule object (teamid, uni_id, pants_id, cap_id, percentage) and aborts via f_7001... | body read (batch main-025) |
| `0x70007a4940` | `0x170` | 4 | reads a JSON value via `f_7000013788` then frees it | body read (batch 059) |
| `0x70007a4ab0` | `0x11c` | 2 | copies name vector with strcpy and reallocates via `f_700055b040` | body read (batch 059) |
| `0x70007a4bcc` | `0x14` | 1 | `std::vector` length_error path: throws through `f_700000e650` labelled "vector", then tails `f_70007a`... | body read (batch main-025) |
| `0x70007a77a0` | `0x350` | 14 | places a player on a team and reports "ERROR: Unable to remove player from team when attempting t... | body read (batch main-025) |
| `0x70007a80f4` | `0xec` | 1 | withdraws a player from a team, logging "ERROR: Unable to remove player from team when attempting... | body read (batch main-025) |
| `0x70007a8fa0` | `0x1c4` | 2 | computes a sinf-based angle then calls `f_70018c1360` | body read (batch 059) |
| `0x70007abd0c` | `0x4e4` | 3 | builds logo names around "LogoAll" with snprintf and fills eight logo slots through indirect calls | body read (batch main-025) |
| `0x70007ac374` | `0x5c` | 1 | parses a `"CUSTOMTD_%d_%d"` key with sscanf into two ids and forwards them to `f_70007ac3d0` | body read (batch main-025) |
| `0x70007ac554` | `0xf8` | 4 | formats a `"CUSTOMTD_%d_%d"` key with snprintf and resolves it through `f_70016a9f80` | body read (batch main-025) |
| `0x70007ac64c` | `0x9c` | 3 | builds the `"CUSTOMTD_%d_%d"` key and inserts it into the list at +`0x1a0` via `f_70016c0640` | body read (batch main-025) |
| `0x70007ac6e8` | `0xd0` | 2 | writes the `"CUSTOMTD_%d_%d"` key for index `x1`-1 (1..4) into `x2` and returns whether it worked | body read (batch main-025) |
| `0x70007ac7b8` | `0x74` | 1 | formats the `"CUSTOMTD_%d_%d"` key and picks its dword from the +`0x1d0` table for index `x1`-1 | body read (batch main-025) |
| `0x70007ac82c` | `0x88` | 1 | formats the `"CUSTOMTD_%d_%d"` key and strcpy's the paired name from the +`0x5c0`/+`0x5d4` tables | body read (batch main-025) |
| `0x70007ac8b4` | `0xd0` | 1 | validates index `x1` through `f_70007ac1f0`, then builds and registers the `"CUSTOMTD_%d_%d"` key via f... | body read (batch main-025) |
| `0x70007ac984` | `0xa8` | 1 | formats the `"CUSTOMTD_%d_%d"` key and inserts it into the +`0x1a0` list; returns early on index -1 | body read (batch main-025) |
| `0x70007ad984` | `0x6c` | 2 | walks the colour list, warning on an invalid MLB colour index | body read (batch 059) |
| `0x70007ad9f0` | `0x154` | 1 | sets an MLB colour by index and prints "WARNING: Invalid MLB Color index. Color not set." for a b... | body read (batch main-025) |
| `0x70007adb74` | `0xc0` | 14 | composes an MLB colour from league (1..`0x1d`) and index, warning when either is out of range | body read (batch main-025) |
| `0x70007adc34` | `0x44` | 1 | writes one of three team-colour bytes at +`0x2d8` and warns with "WARNING: Attempting to set a team... | body read (batch main-025) |
| `0x70007adc78` | `0x6c` | 3 | packs the three team-colour bytes at +`0x2d8`..+`0x2da` into one 0xRRGGBB value; warns on a bad index | body read (batch main-025) |
| `0x70007adce4` | `0x1a0` | 6 | sets a uniform colour through the attribute table, printing "Trying to set uniform color on a non... | body read (batch main-025) |
| `0x70007af740` | `0x468` | 0 | builds the `"game_options"`/"ModeOptions" option list for game_mode `0x29` (295 lines) | body read (batch main-025) |
| `0x70007afbf0` | `0x18` | 0 | forwards to the FEMALE_ROSTERS option query `f_7000759650` | body read (batch 060) |
| `0x70007b0368` | `0x38` | 0 | when `f_700075aaac` true, calls end_date_selected handler `f_700075e64c` | body read (batch 060) |
| `0x70007b15b0` | `0x2c` | 3 | six-call franchise init ending in tail `f_7000744d00` (InitPlayers) | body read (batch 060) |
| `0x70007b15dc` | `0x44` | 2 | franchise reset sequence ending in tail `f_70007b02a0` | body read (batch 060) |
| `0x70007b1ba8` | `0x208` | 1 | retires a player: prints "Retiring %s %s db index = %d" then locates his roster entry with f_7000... | body read (batch main-025) |
| `0x70007b1db0` | `0x580` | 2 | records a retirement: zeroes the `0x640`-byte player record and prints "Retired player: %s %s" | body read (batch main-025) |
| `0x70007b3668` | `0x18` | 0 | forwards to error reporter `f_7000707ad0` (player not found) | body read (batch 060) |
| `0x70007b3680` | `0x150` | 0 | DetermineArbitrationDates: walks the players computing arbitration dates, logging the first date... | body read (batch main-025) |
| `0x70007b3b20` | `0x33c` | 0 | adds a Rule 5 draft pick to his new organization, logging "Error adding Rule 5 draft pick to his... | body read (batch main-025) |
| `0x70007b3f6c` | `0x18` | 0 | forwards to `f_700071fad0` with its string table | body read (batch 060) |
| `0x70007b9b7c` | `0x18` | 0 | forwards to `f_7000765360` logging home notable player | body read (batch 060) |
| `0x70007ba1b0` | `0x340` | 3 | builds INV_ANON string list at +`0x730` using strlen | body read (batch 060) |
| `0x70007ba4f0` | `0x238` | 1 | parses upper-case numeric strings with snprintf, toupper, atof | body read (batch 060) |
| `0x70007beee0` | `0x4c0` | 1 | clears struct via `f_70007be284` then strncpy a name | body read (batch 061) |
| `0x70007bfaa0` | `0x110` | 1 | type-0xd handler formatting %s (%s) via `f_70006fa860` | body read (batch 061) |

</details>
<details>
<summary><code>0x70007c0000</code> – <code>0x70007fffff</code> · 106 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70007c0d90` | `0x100` | 0 | EventEndOfSeason::UpdateROYServiceTimes: loops over the player count at +`0x32` updating service time | body read (batch main-025) |
| `0x70007c2180` | `0x10` | 0 | returns the name pointer at +`0xc66`, the "cEventExitGameModeClient" event name | body read (batch main-025) |
| `0x70007c22a0` | `0x130` | 0 | writes `AmateurProgression_%d.txt` via `f_7000652a90` | body read (batch 061) |
| `0x70007c2490` | `0x130` | 0 | calls pow then scales values | body read (batch 061) |
| `0x70007c2700` | `0x294` | 0 | UpdateContracts: loops over the player count at +`0x38` and re-signs contracts | body read (batch main-025) |
| `0x70007c2af0` | `0x188` | 0 | memsets `0xd070` bytes then qsorts the table | body read (batch 061) |
| `0x70007c2c90` | `0x40` | 0 | formats %d.%dM via `f_70006fb50c` after query | body read (batch 061) |
| `0x70007c3544` | `0x250` | 0 | logs *** 2-way Player *** via `f_700066a5c0` | body read (batch 061) |
| `0x70007c3934` | `0xec` | 0 | handles a type-`0x3e` lineup event: prints "replaced with: %s %s" and resets the matchup records | body read (batch main-025) |
| `0x70007c477c` | `0x50` | 1 | allocates with operator new then copies [`x19`+`0xa30`] | body read (batch 061) |
| `0x70007c4804` | `0x70` | 0 | RTTS player-data init: memset and Initializing RttsPlayerData log | body read (batch 061) |
| `0x70007c4874` | `0x28` | 0 | vtable slot 4: runs the RTTS helpers `f_7000437610` and `f_70004375a0`, then applies operation `0x2a` | body read (batch main-025) |
| `0x70007c6fd0` | `0x50` | 1 | allocates with operator new then copies [`x19`+`0xa38`] | body read (batch 061) |
| `0x70007c84e8` | `0x18c` | 3 | lazy singleton init with `__cxa_guard` acquire/release | body read (batch 061) |
| `0x70007c8674` | `0xec` | 2 | thread-safe lazy construction of object at +`0xc80` | body read (batch 061) |
| `0x70007cb284` | `0x2c40` | 1 | huge team-colour setter warning on invalid assignment | body read (batch 061) |
| `0x70007cdec4` | `0x5c` | 1 | allocates then tail-calls `f_70005e6830` for object at +`0xac0` | body read (batch 061) |
| `0x70007ce014` | `0x4c` | 1 | tears down object at +`0xac0` via `f_70005e69d0` and free | body read (batch 061) |
| `0x70007ce760` | `0x720` | 2 | player database loader: walks the D_PLR_PROFILE/D_PLYR_CONTRACT sections tagged `"[DESC]"` and copi... | body read (batch main-025) |
| `0x70007cee80` | `0x10` | 0 | tail-call thunk into the "PARTNERSHIPS" table builder `f_70007cee90` | body read (batch main-025) |
| `0x70007cee90` | `0x40` | 1 | vtable slot 235: registers the "PARTNERSHIPS" name (element size `0x20`) on the collection at +`0xae`... | body read (batch main-025) |
| `0x70007ceed0` | `0x254` | 1 | tree routine calling `f_7000df1d30` and puts | body read (batch 061) |
| `0x70007cf1c0` | `0x10` | 0 | tail-call thunk into the `"YEAR_START_RATE"` table builder `f_70007cf1d0` | body read (batch main-025) |
| `0x70007cf1d0` | `0x130` | 1 | vtable slot 236: registers the goal, rating and security names (YEAR_START_RATE, SUB_GOALS, RATIN... | body read (batch main-025) |
| `0x70007cf300` | `0x1c0` | 1 | reads one GM expectation field through `f_7000df1d30` and `f_7000df1d00`, logging the "s9Amp" key whe... | body read (batch main-025) |
| `0x70007cf640` | `0x30` | 0 | destructor: calls `f_70007cf63c` then frees object | body read (batch 061) |
| `0x70007cf670` | `0x2d0` | 1 | loads the D_GM_HISTORY and D_GM_EXPECTATION manager record, parsing each expectation through f_70... | body read (batch main-025) |
| `0x70007cfad0` | `0x10` | 0 | tail-call thunk into the `"COMPLETED_GOAL"` table builder `f_70007cfae0` | body read (batch main-025) |
| `0x70007cfae0` | `0x80` | 1 | vtable slot 237: registers PROGRESS, GOAL, DIVISION_RANK, OVERALL_RANK and COMPLETED_GOAL on the... | body read (batch main-025) |
| `0x70007cfb60` | `0x1c0` | 1 | reads a field of the second GM expectation record via `f_70007cfd20`, logging the "s9Amp" key when... | body read (batch main-025) |
| `0x70007cfe0c` | 0x4 | 1 | tail-call thunk into the "s9Amp" reader `f_70007cfb60` | body read (batch main-025) |
| `0x70007cfe10` | `0x10` | 0 | tail-call thunk into the `"EXPECTATION_RES"` table builder `f_70007cfe20` | body read (batch main-025) |
| `0x70007cfe20` | `0x70` | 1 | vtable slot 238: registers YEAR, TEAM, EXPECTATION and EXPECTATION_RES on the collection at +`0xa18` | body read (batch main-025) |
| `0x70007cfe90` | `0x1c0` | 1 | reads a field of the third GM expectation record via `f_70007d0050`, logging the "s9Amp" key on fai... | body read (batch main-025) |
| `0x70007d010c` | 0x4 | 1 | tail-call thunk into the third "s9Amp" reader `f_70007cfe90` | body read (batch main-025) |
| `0x70007d0870` | `0xf0` | 1 | logs ERROR over-assignment message via `f_7000720980` | body read (batch 061) |
| `0x70007d0a50` | `0xb4` | 0 | when setting `0x14` is 4 handles budget_remaining field | body read (batch 061) |
| `0x70007d1bc0` | `0x1cf8` | 0 | franchise season save/load: copies franchise_id and season_year and the world_series_winner/loser... | body read (batch main-025) |
| `0x70007d3bb8` | `0x1f8` | 0 | handles INV_ANON inventory object at +`0x730` | body read (batch 061) |
| `0x70007d4150` | `0x98` | 0 | formats hex digits via `f_7001538a18`, reads table +`0x350` | body read (batch 062) |
| `0x70007d4c8c` | 0xc | 6 | returns the embedded "UIScreen" name pointer at +`0x6a` | body read (batch main-025) |
| `0x70007d4c98` | 0xc | 6 | returns the embedded "UITemplate" name pointer at +`0x2b1` | body read (batch main-025) |
| `0x70007d5310` | `0x3c` | 0 | vtable slot 239: registers the "UIScreen" and "UITemplate" names (+`0x6a`, +`0x2b1`) via `f_70018a38a0` | body read (batch main-025) |
| `0x70007d6fec` | `0xac` | 3 | lazily initialises a static guard then per-type value | body read (batch 062) |
| `0x70007d71a8` | `0x9c` | 2 | lazily initialises a static guard then per-type value | body read (batch 062) |
| `0x70007d7564` | `0x60` | 1 | calls cosf on member float when type bits are `0x200` | body read (batch 062) |
| `0x70007d75c4` | `0xd8` | 1 | computes angle with atan2f then sinf and cosf | body read (batch 062) |
| `0x70007d769c` | `0x60` | 1 | calls sinf on member float when type bits are `0x200` | body read (batch 062) |
| `0x70007d76fc` | `0xd8` | 1 | computes angle with atan2f then sinf and cosf | body read (batch 062) |
| `0x70007daaf0` | `0x30` | 0 | deleting destructor: calls `f_70007daa74` then frees | body read (batch 063) |
| `0x70007dad10` | `0x10` | 0 | tail-call thunk into the "SEMIDRKGRY" colour-table builder `f_70007dad20` | body read (batch main-025) |
| `0x70007dad20` | `0xa14` | 1 | vtable slot 240: fills the six-entry colour palette (GOLD, WHITE, BLACK, ORIGINAL, MIDGRY, BLUE)... | body read (batch main-025) |
| `0x70007db7b0` | `0x44` | 1 | folds a string to a lowercase hash via tolower | body read (batch 063) |
| `0x70007dc550` | `0x110` | 3 | compares a string key with memcmp over its bytes | body read (batch 063) |
| `0x70007dc660` | `0x184` | 1 | key compare by memcmp then insert via `f_70007dc7e4` | body read (batch 063) |
| `0x70007dc7e4` | `0xfc` | 1 | shifts string bytes with memmove, then `f_70007dc8e0` basic_string | body read (batch 063) |
| `0x70007dc8e0` | `0x20` | 14 | `std::string` length_error path at +`0x73b`: throws through `f_700000e650` labelled `"basic_string"` | body read (batch main-025) |
| `0x70007dd1e8` | `0x18` | 1 | `std::vector` length_error path at +`0x4c0` through `f_700000e650` | body read (batch main-025) |
| `0x70007dd7fc` | `0x144` | 2 | allocates a `0x98`-byte object with operator new and initialises | body read (batch 063) |
| `0x70007ddba4` | `0x24` | 0 | deleting destructor: `f_70007dd940` then frees | body read (batch 063) |
| `0x70007ddbc8` | `0x28` | 0 | deleting destructor for subobject at -`0x20` | body read (batch 063) |
| `0x70007df734` | `0x24` | 0 | deleting destructor: `f_70007e10f0` then frees | body read (batch 063) |
| `0x70007dff10` | `0x404` | 1 | walks the tree comparing strings with memcmp | body read (batch 064) |
| `0x70007e0314` | `0xec` | 1 | stores a memmove-copied string key, throwing on overflow | body read (batch 064) |
| `0x70007e05e4` | `0x1c` | 1 | `std::vector` length_error throw at +`0x4c0` (12 lines, 2 trap sites) | body read (batch main-025) |
| `0x70007e0880` | `0x14` | 2 | `std::vector` length_error throw at +`0x4c0`, then tails `f_70007e0894` | body read (batch main-025) |
| `0x70007e0978` | `0x24` | 0 | destructor: calls `f_70007e08c0` then frees the object | body read (batch 064) |
| `0x70007e0fe4` | `0x10c` | 11 | resets the node and copies a string in | body read (batch 064) |
| `0x70007e125c` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees the object | body read (batch 064) |
| `0x70007e1620` | `0x170` | 3 | lowercases a string and compares it with stored keys | body read (batch 064) |
| `0x70007e1790` | `0x3a4` | 2 | walks the tree comparing keys case-insensitively | body read (batch 064) |
| `0x70007e1b34` | `0x1a0` | 3 | compares string keys then inserts via `f_70007e32d0` | body read (batch 064) |
| `0x70007e1cd4` | `0x10c` | 4 | allocates strlen+`0x10` bytes and builds the key string | body read (batch 064) |
| `0x70007e1de0` | `0x100` | 1 | lowercases the key then calls `f_70007e1b34` | body read (batch 064) |
| `0x70007e1fe8` | `0x1e8` | 1 | inserts a string entry and grows the table via `f_70007e21d0` | body read (batch 064) |
| `0x70007e2550` | `0x1e0` | 7 | updates the entry from `f_70007e21d0` with a copied string | body read (batch 064) |
| `0x70007e32d0` | `0x170` | 11 | assigns a string key with memmove and a length check | body read (batch 064) |
| `0x70007e3830` | `0x6c0` | 3 | formats and stores a "content" string with sprintf, sized by strlen, through the `f_7000a63b28` all... | body read (batch main-025) |
| `0x70007e3ef0` | `0xd0` | 1 | validates a non-empty string and compares its length | body read (batch 064) |
| `0x70007e40b0` | `0x4d0` | 1 | compares records by the 32-bit field at +`0x1c` | body read (batch 064) |
| `0x70007e4740` | `0x1d4` | 8 | parses a key string with strchr, strncpy and atoi | body read (batch 064) |
| `0x70007e4970` | `0x128` | 35 | formats the key with vsprintf then parses via `f_70007e4740` | body read (batch 064) |
| `0x70007e4a98` | `0xfc` | 74 | formats a key with vsprintf and parses it with atoi | body read (batch 064) |
| `0x70007e4b94` | `0xfc` | 20 | formats a key with vsprintf and parses it with atoi | body read (batch 064) |
| `0x70007e4c90` | `0x108` | 2 | formats a key with vsprintf and parses it with atof | body read (batch 064) |
| `0x70007e4d98` | `0x2f8` | 1 | formats and appends a named entry to the string buffer | body read (batch 064) |
| `0x70007e5188` | `0xf0` | 12 | formats a key with vsprintf then parses via `f_70007e4740` | body read (batch 064) |
| `0x70007e5688` | `0xfc` | 5 | formats and parses an integer key | body read (batch 064) |
| `0x70007e5784` | `0x10c` | 1 | formats and parses a float key with atof | body read (batch 064) |
| `0x70007e5be0` | `0x20` | 1 | `std::vector` length_error throw at +`0x4c0` (13 lines, 3 trap sites) | body read (batch main-025) |
| `0x70007e5e00` | `0x4c` | 0 | vtable slot 241: registers "vcount", `"to_str"` and `"str_len"` (+`0x5b1`, +`0xcbe`, +`0x2ec`) via `f_70018a`... | body read (batch main-025) |
| `0x70007e5e4c` | `0x124` | 1 | inserts a string entry, memmove then `f_70007db7f4` | body read (batch 064) |
| `0x70007e6058` | `0xe0` | 1 | appends a string and stores the new length at +`0x30` | body read (batch 064) |
| `0x70007e6138` | `0xe8` | 1 | appends a string and stores the 32-bit length at +`0x30` | body read (batch 064) |
| `0x70007eb3cc` | `0x14` | 2 | `std::vector` length_error throw at +`0x4c0`, then tails `f_70007eb3e0` | body read (batch main-025) |
| `0x70007ee6e0` | `0x20` | 3 | `std::vector` length_error stub: adds `0x4c0` to this and calls the length_error handler `f_700000e650` | body read (batch main-026) |
| `0x70007ee9e0` | `0x14` | 2 | `std::vector` length_error stub on this+`0x4c0`, then tail-calls the `f_70007ee9f4` thunk | body read (batch main-026) |
| `0x70007eed90` | `0x10` | 0 | vtable trampoline (0 callers) that tail-calls the slot-242 ORIENTATION getter `f_70007eeda0` | body read (batch main-026) |
| `0x70007eeda0` | `0xbc` | 1 | slot-242 field registration: declares ORIENTATION with MIN_VALUE/MAX_VALUE/CURR_VALUE at +`0x818` a... | body read (batch main-026) |
| `0x70007f0f7c` | `0x2dc` | 1 | computes a distance between two records with sqrtf | body read (batch 064) |
| `0x70007f4930` | `0x10` | 0 | zero-caller trampoline that tail-calls the slot-243 CURRENT_TEMPLATE_INDEX_NZ getter `f_70007f4940` | body read (batch main-026) |
| `0x70007f4940` | `0x1ec` | 1 | slot-243 registration: describes CURRENT_TEMPLATE_INDEX/TYPE, CELL_INDEX and CURRENT_INDEX fields... | body read (batch main-026) |
| `0x70007fba8c` | `0x14` | 2 | `std::vector` length_error stub: this+`0x4c0` then the length_error handler, finishing in `f_70007fbaa0` | body read (batch main-026) |
| `0x70007fbd14` | `0x14` | 1 | `std::vector` length_error stub for a different object; this+`0x4c0` then tail to `f_70007fbd28` | body read (batch main-026) |
| `0x70007fcc30` | `0x10` | 0 | trampoline for the row-template instance property; tails the slot-244 getter `f_70007fcc40` | body read (batch main-026) |
| `0x70007fcc40` | `0x448` | 1 | slot-244 registration: writes CURRENT_ROW / CURRENT_ROW_TEMPLATE_INSTANCE field descriptors into... | body read (batch main-026) |

</details>
<details>
<summary><code>0x7000800000</code> – <code>0x700083ffff</code> · 37 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000806160` | `0x14` | 1 | `std::vector` length_error stub on this+`0x4c0`, finishing in the `f_7000806174` handler thunk | body read (batch main-026) |
| `0x7000806174` | `0x1c` | 4 | shared `std::vector` length_error handler (4 callers): adds `0x4c0` to this and calls `f_700000e650` | body read (batch main-026) |
| `0x700080d214` | `0xec` | 1 | fetches the glow/blur sprite gradient (string at `x1`+`0x275`) and stores it in the +`0xae0` effect slot | body read (batch main-026) |
| `0x700080da18` | `0x980` | 1 | builds the rotated glow/blur quad with cosf/sinf and writes the two vertex pairs at +`0x20` and +`0x28` | body read (batch main-026) |
| `0x700080e398` | `0x4f0` | 1 | creates a temporary blur render target via `f_70008102dc` | body read (batch 065) |
| `0x700080f6ac` | `0x1b0` | 1 | creates the offscreen UI render target named by the format `"UIOffscreenRT_%d_%d"` for a width/heig... | body read (batch main-026) |
| `0x700080f89c` | `0x4a8` | 1 | sets up the UI effect camera (uiElementEffect::s_pEffectCamera) and its RenderToTextureDepthBuffe... | body read (batch main-026) |
| `0x700080ffa8` | `0x114` | 1 | builds offscreen render target through `f_700080f6ac` | body read (batch 066) |
| `0x70008102dc` | `0x75c` | 1 | allocates the temporary blur render target `"UITempBlurRT_%d_%d"` and runs the blur pass (13 indire... | body read (batch main-026) |
| `0x7000810eec` | `0x38` | 0 | frees the pointer at +0x8 when it is non-zero | body read (batch 066) |
| `0x7000810f24` | `0xd4` | 1 | prepares the "UIEffectSpriteRT" render texture: passes this+`0xa10` to `f_7000875588` and sizes it 0x... | body read (batch main-026) |
| `0x7000810ff8` | `0xbc` | 1 | reads flag byte +`0x3b`, binds texture via `f_70008a2370` | body read (batch 066) |
| `0x7000811248` | `0x4d4` | 1 | draws the element through the UIColorDodge blend mode onto the UIOverlay layer via `f_70007d7c48`/f... | body read (batch main-026) |
| `0x700081171c` | `0x514` | 1 | runs the horizontal glow/blur row pass: binds "Camera", the "BlurA" texture and the UIGlowBlurRow... | body read (batch main-026) |
| `0x7000811c30` | `0x4b4` | 1 | drives the UI effect camera's per-frame draw, dispatching the camera virtual method at vtable +`0x70` | body read (batch main-026) |
| `0x70008121b0` | `0x10` | 0 | zero-caller trampoline to the slot-247 NUM_DATAPOINTS getter `f_70008121c0` | body read (batch main-026) |
| `0x70008121c0` | `0x70` | 1 | slot-247 registration writing the DATAPOINT / NUM_DATAPOINTS property table into [`x1`+`0xf40`] | body read (batch main-026) |
| `0x7000812230` | `0x3c0` | 1 | large texture-bind build using `f_70008a2370` and `f_7000875370` | body read (batch 066) |
| `0x7000816170` | `0xdc0` | 1 | 3520-byte layout pass that rotates using cosf | body read (batch 066) |
| `0x7000817f38` | `0xd8` | 30 | shared 30-caller texture setter using `f_70008a2370` | body read (batch 066) |
| `0x7000818c48` | `0x80` | 1 | zeroes `0xa80` bytes at +`0xb78` and links +`0xb80` | body read (batch 066) |
| `0x700081a9a0` | `0x10` | 0 | zero-caller trampoline to the slot-248 CURRENT_INDEX_NZ getter `f_700081a9b0` | body read (batch main-026) |
| `0x700081a9b0` | `0x2c8` | 1 | slot-248 registration: writes CURRENT_INDEX/ROW/COL and CELL_INDEX descriptors for the table at [... | body read (batch main-026) |
| `0x70008227b4` | `0x6c` | 1 | logs the element mask then calls `f_700081cae0` | body read (batch 066) |
| `0x7000822820` | `0x770` | 2 | draw/update of the horizontal-list element; logs itself with "uiElementDataHorizontalList Mask 0x... | body read (batch main-026) |
| `0x7000828f24` | `0x14` | 5 | `std::vector` length_error stub on this+`0x4c0` used by 5 call sites, finishing in `f_7000828f38` | body read (batch main-026) |
| `0x700082a528` | `0x128` | 1 | computes a distance with sqrtf when flag words differ | body read (batch 066) |
| `0x700082a85c` | `0x80` | 1 | zeroes `0xa80` bytes at +`0xba0` and links +`0xba8` | body read (batch 066) |
| `0x700082c580` | `0x10` | 0 | zero-caller trampoline to the slot-249 CURRENT_INDEX_NZ getter `f_700082c590` | body read (batch main-026) |
| `0x700082c590` | `0x2c8` | 1 | slot-249 registration for the list: CURRENT_INDEX/ROW/COL and CELL_INDEX descriptors off [`x8`+`0xba0`] | body read (batch main-026) |
| `0x7000834484` | `0x6c` | 1 | applies uiElementDataList mask and dispatches to `f_70008a1820` | body read (batch 067) |
| `0x70008344f0` | `0x7a0` | 2 | draw/update of the vertical list element; logs itself with "uiElementDataList Mask 0x%lx" | body read (batch main-026) |
| `0x700083ac94` | `0x148` | 1 | gets texture via `f_70008a2370` when bit0 of +`0x41` set | body read (batch 067) |
| `0x700083b710` | `0x1f8` | 1 | sorts entries with qsort then calls `f_700083c380` and `f_700083c920` | body read (batch 067) |
| `0x700083d904` | `0x110` | 4 | reads texture via `f_70008a2370` when `x3` bit0 set | body read (batch 067) |
| `0x700083f440` | `0x10` | 0 | zero-caller trampoline to the slot-251 CAN_SCROLL_RIGHT getter `f_700083f450` | body read (batch main-026) |
| `0x700083f450` | `0x98` | 1 | slot-251 registration exposing CAN_SCROLL_LEFT/RIGHT/UP/DOWN/VERT/HORZ through the table at [`x1`+0... | body read (batch main-026) |

</details>
<details>
<summary><code>0x7000840000</code> – <code>0x700087ffff</code> · 35 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000842090` | `0x10` | 0 | zero-caller trampoline to the slot-252 MIN_STR getter `f_70008420a0` | body read (batch main-026) |
| `0x70008420a0` | `0xf4` | 1 | slot-252 registration: writes MIN_STR / MAX_STR / POINT field descriptors for the block at +`0x7d0`... | body read (batch main-026) |
| `0x7000844918` | `0x2c` | 1 | formats a float with the %.1f callee `f_7000844968` | body read (batch 067) |
| `0x7000844944` | `0x24` | 1 | forwards stack argument to the %.1f formatter `f_7000844968` | body read (batch 067) |
| `0x7000844968` | `0x2a8` | 2 | formats a value with the `"%.1f"` format into a temporary string for a table cell (3 indirect calls) | body read (batch main-026) |
| `0x7000844c10` | `0x10` | 0 | zero-caller trampoline to the slot-253 VALUE_STR getter `f_7000844c20` | body read (batch main-026) |
| `0x7000844c20` | `0x58` | 1 | slot-253 registration for VALUE / VALUE_STR: `0x40`-byte descriptor into [`x1`+`0xfb0`], name at this+0... | body read (batch main-026) |
| `0x7000845834` | `0x2c` | 1 | formats a float via the %.1f callee `f_7000845884` | body read (batch 067) |
| `0x7000845860` | `0x24` | 2 | forwards to the %.1f formatter `f_7000845884` | body read (batch 067) |
| `0x7000845884` | `0x158` | 2 | single-value flavour of the `"%.1f"` formatter: builds one formatted string instead of the table's... | body read (batch main-026) |
| `0x7000845a80` | `0x148` | 4 | reads texture entry via `f_70008a2370` gated on +`0x49` flags | body read (batch 067) |
| `0x7000846a40` | `0x148` | 1 | reads texture entry via `f_70008a2370` gated on +`0x10` flags | body read (batch 067) |
| `0x70008487c4` | `0x1a0` | 1 | updates text lighting params via `f_70008aabe0` | body read (batch 067) |
| `0x7000849890` | `0x10` | 0 | zero-caller trampoline to the slot-256 ACTIVE_TAB_TEXT getter `f_70008498a0` | body read (batch main-026) |
| `0x70008498a0` | `0x80` | 1 | slot-256 registration exposing TAB_COUNT, ACTIVE_TAB, ACTIVE_TAB_TEXT and PARENT_TAB for the tab... | body read (batch main-026) |
| `0x700084b164` | `0x80` | 1 | zeros a `0x1800`-byte buffer at +`0xc00` with memset | body read (batch 067) |
| `0x700084d060` | `0x10` | 0 | zero-caller trampoline to the slot-257 CURRENT_INDEX_NZ getter `f_700084d070` | body read (batch main-026) |
| `0x700084d070` | `0x400` | 1 | slot-257 registration for the table: CURRENT_INDEX/ROW/COL, ACTIVE_ROW and CELL_ROW descriptors f... | body read (batch main-026) |
| `0x700085cb60` | `0x9a0` | 2 | draw of the table data element, logging itself with "uiElementDataTable Mask 0x%lx" | body read (batch main-026) |
| `0x7000869080` | `0x10` | 0 | zero-caller trampoline to the slot-258 ELEMENT getter `f_7000869090` | body read (batch main-026) |
| `0x7000869090` | `0x40` | 1 | slot-258 registration of the ELEMENT string property: `0x20`-byte descriptor into [`x1`+`0xc28`], name... | body read (batch main-026) |
| `0x7000869330` | `0x15c` | 4 | parses equipment attribute text, calls `f_7000874130` | body read (batch 068) |
| `0x700086a644` | `0x1a8` | 1 | handles NEW_UILightingPararms callback via `f_70008b22d0` | body read (batch 068) |
| `0x700086ba80` | `0x10` | 0 | zero-caller trampoline to the slot-259 CAN_SCROLL_RIGHT getter `f_700086ba90` | body read (batch main-026) |
| `0x700086ba90` | `0xb8` | 1 | slot-259 registration: NUM_ROWS, CURRENT_ROW and the six CAN_SCROLL_* flags for the widget at [`x1`... | body read (batch main-026) |
| `0x700086f8f0` | `0x41c` | 1 | draw of the text-box element, comparing bit 19 of +`0x26` against `x1`'s byte; logs "uiElementDataTex... | body read (batch main-026) |
| `0x7000870998` | `0xf8` | 1 | opens the on-screen keyboard ("Enter Text") for the text box and applies the typed value through... | body read (batch main-026) |
| `0x700087121c` | `0x80` | 3 | copies a text string with strncpy into +`0x8c` buffer | body read (batch 068) |
| `0x70008747c0` | `0x170` | 7 | builds a localised asset path with snprintf using the format `"%s.lang_%s"` into a `0x400`-byte buffer | body read (batch main-026) |
| `0x7000874a08` | `0x38` | 4 | frees the buffer at +0x0 and nulls the pointer | body read (batch 069) |
| `0x7000874db0` | `0x58c` | 1 | normalises a name in place with toupper, strlen and memmove | body read (batch 069) |
| `0x700087550c` | `0x14` | 1 | `std::string` out_of_range stub: this+`0x73b` then the out_of_range handler `f_7000011d30`, finishing i... | body read (batch main-026) |
| `0x7000875520` | `0x20` | 2 | `std::string` length_error handler on this+`0x73b`, calling `f_700000e650` (two callers) | body read (batch main-026) |
| `0x7000875588` | `0x38` | 2 | allocates a 1000-entry `0x3e80`-byte array and zeroes the count | body read (batch 069) |
| `0x700087c0d0` | `0x974` | 1 | computes a transform with powf, sinf, cosf, sqrtf, exp2f | body read (batch 069) |

</details>
<details>
<summary><code>0x7000880000</code> – <code>0x70008bffff</code> · 194 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000880104` | `0xa4` | 1 | copies a name with strncpy into a node and reinserts it | body read (batch 069) |
| `0x7000883ca8` | 0x4 | 0 | deleting destructor of a 3-slot vtable (`0x700218e8e8` slot 1): tail-calls free | body read (batch main-026) |
| `0x7000883d10` | 0x4 | 0 | deleting destructor of the sibling 3-slot vtable (`0x700218e910` slot 1): tail-calls free | body read (batch main-026) |
| `0x70008844b0` | `0x2dc` | 1 | substitutes the `"<VALUE>"` placeholder in a template string, comparing tags with strcasecmp and re... | body read (batch main-026) |
| `0x7000886ca0` | `0x70` | 1 | creates the +`0x7b0` object with operator new when absent | body read (batch 070) |
| `0x7000886d40` | `0x100` | 1 | builds an ActionShots graphic: resolves the platform ART/ActionShots/ActionGeneric path and loads... | body read (batch main-027) |
| `0x7000886e40` | `0xa4` | 2 | second ActionShots loader: same ActionGeneric art path, keyed off the third argument `x2` | body read (batch main-027) |
| `0x7000887f68` | `0x418` | 6 | evaluates a power curve with powf and stores the float | body read (batch 070) |
| `0x70008884ec` | `0x38` | 1 | formats the GameColors asset path then tail-calls `f_7000888524` to load that colour table | body read (batch main-027) |
| `0x7000888524` | `0x1f0` | 1 | loads and parses the GameColors table: snprintf path, AssetBinder lookup, operator new for the co... | body read (batch main-027) |
| `0x7000888980` | 0x4 | 0 | deleting destructor: tail call to operator delete | body read (batch main-027) |
| `0x70008889d0` | `0x40` | 8 | registers the UI Engine Mem Pool allocator with the pool manager (third argument 1) | body read (batch main-027) |
| `0x7000888ad0` | `0xd0` | 3 | builds the kUIEventEnter%d event name for a screen change, indexing the +`0x7e0` table and returnin... | body read (batch main-027) |
| `0x7000888bb0` | `0x10` | 0 | one-line forwarder to `f_7000888bc0`, the ALT_SELECTION_STR action descriptor builder | body read (batch main-027) |
| `0x7000888bc0` | `0xc8` | 1 | fills a UI action descriptor from the object at `x1`+`0xcc0` with TITLE, BODY, SELECTION_STR and ALT_... | body read (batch main-027) |
| `0x7000888cb4` | `0x21c` | 0 | layout and paint pass for the selection box: formats the "^b2^ %s" label and lays out the rows | body read (batch main-027) |
| `0x7000888ed0` | `0x84` | 1 | formats a message with vsnprintf and clears byte +`0x43` | body read (batch 070) |
| `0x7000888fa8` | `0x74` | 0 | constructor of the selection box: builds the SelectionBoxTable table and sets the +`0x7f5` byte | body read (batch main-027) |
| `0x7000889060` | `0x68` | 0 | completion handler: when +`0x7d9` is set and the +`0x7b0` object exists, dispatches the SelBoxComplet... | body read (batch main-027) |
| `0x7000889138` | 0xc | 1 | copies the `0x7c0`-byte selection-box state into the clone at `x0`+`0x20` with memcpy | body read (batch main-027) |
| `0x7000889190` | `0x1f8` | 0 | looks a SelBoxComplete item up by name with strcasecmp over the +`0x7e0` list, then dispatches it | body read (batch main-027) |
| `0x7000889388` | `0x58` | 11 | zeroes the `0x790`-byte region and clears +`0x798` through +`0x7a8` | body read (batch 070) |
| `0x70008893e0` | `0x240` | 2 | copies a string into the +`0x790` buffer and stores length +`0x7b4` | body read (batch 070) |
| `0x7000889620` | `0x168` | 7 | copies the string at +`0x68` into the widget buffer, then `f_70008893e0` | body read (batch 070) |
| `0x7000889788` | `0x20` | 1 | zeroes `0x40` bytes then copies `x1` into the buffer with strncpy | body read (batch 070) |
| `0x70008897a8` | `0x8c` | 2 | copies `0x40` bytes into the buffer and sets the +`0x7b0` header | body read (batch 070) |
| `0x7000889868` | `0x5c` | 2 | replaces the entry at +`0xce8`, allocating with operator new | body read (batch 070) |
| `0x70008898e8` | `0x5c` | 2 | releases the object at +`0x9d8`, decrementing its +0x8 count | body read (batch 070) |
| `0x7000889944` | `0x2c` | 1 | initialises a `0x7e84`-byte object with memset | body read (batch 070) |
| `0x7000889a00` | `0x60` | 19 | advances the +`0x7e90` ring index and zeroes `0x7d8` bytes | body read (batch 070) |
| `0x7000889a60` | `0x128` | 9 | copies ring slots at +`0x7e90` and keeps their count | body read (batch 070) |
| `0x7000889bbc` | `0x5c` | 10 | clears the +`0x7e91` key with memset | body read (batch 070) |
| `0x7000889c18` | `0xb8` | 11 | copies the +`0x7e90` record and forwards to `f_70018b7cf0` and `f_70018b8590` | body read (batch 070) |
| `0x7000889cd0` | `0x20` | 1 | registers the UI_DOWNLOAD cache with `0xfa0` entries and 3 sub-tables | body read (batch main-027) |
| `0x7000889cf0` | `0x10` | 1 | path join helper: appends the name at +`0x9e0` to a base path and tail-calls `f_70018b8590` | body read (batch main-027) |
| `0x7000889e10` | `0x50` | 2 | sprintf wrapper: writes the formatted text into the +`0x9e0` buffer of the object at `x0` | body read (batch main-027) |
| `0x7000889e60` | `0x3c` | 0 | resolves the +`0x9e0` key through the LRUCache helper, then tail-calls `f_70000001d0` with the +`0xcf8`... | body read (batch main-027) |
| `0x7000889e9c` | `0xb0` | 3 | zeroes the +`0x4200` stat block and stores `x1` at +`0x4200` | body read (batch 070) |
| `0x7000889f4c` | `0x148` | 69 | copies the +`0x4200` through +`0x4298` stat fields from `x1` | body read (batch 070) |
| `0x700088a1e4` | `0x14` | 3 | clears the `0x4200`-byte table and the count byte at +`0x42a1` | body read (batch 070) |
| `0x700088a310` | `0xd8` | 1 | copies the `0x100`-byte record at +`0x200` selected by `x1` | body read (batch 070) |
| `0x700088c0c8` | `0x5c` | 2 | recursively frees the binary tree at `x1` | body read (batch 070) |
| `0x700088c124` | `0x1c` | 4 | bounds-check failure path: raises the vector length_error for the container at +`0x4c0` | body read (batch main-027) |
| `0x700088e540` | `0x60` | 0 | wires a uiExecutor callback: reads the executor at +`0xef0`/+`0xf78` and stores a byte at +`0x1c` | body read (batch main-027) |
| `0x700088e5a0` | `0x28` | 19 | sets up the +`0xb68` tag string: stores the `0x4d52`/`0x290000` word at +0x8 and the platform text poin... | body read (batch main-027) |
| `0x700088e5c8` | `0x5c` | 14 | snprintf wrapper that formats a platform-rooted path after writing the same `0x4d52`/`0x290000` tag word | body read (batch main-027) |
| `0x700088e624` | `0x8c` | 17 | third platform path formatter; skips when `x1` is null and returns the +`0xb78` buffer | body read (batch main-027) |
| `0x700088e8c0` | `0x960` | 2 | big UI asset builder (668 lines): creates Texture and FontProject assets with operator new and As... | body read (batch main-027) |
| `0x700088fe28` | `0x14` | 1 | vector bounds check on the container at +`0x4c0` then tail-call to `f_700088fe3c` | body read (batch main-027) |
| `0x700088fe7c` | 0x4 | 0 | deleting destructor for the same interface: tail call to operator delete | body read (batch main-027) |
| `0x700089038c` | 0x8 | 0 | adjusting destructor thunk: subtracts `0x20` from the this pointer and tail-calls the destructor f_... | body read (batch main-027) |
| `0x7000890394` | 0x8 | 0 | same destructor thunk with a `0x28` offset, the second base class in the object | body read (batch main-027) |
| `0x700089039c` | 0x4 | 0 | destructor slot without pointer adjustment: tail-calls `f_7000890364` | body read (batch main-027) |
| `0x70008903a0` | 0x8 | 0 | destructor thunk with the -`0x20` adjust, vtable `0x700218ec80` slot 1 | body read (batch main-027) |
| `0x70008903a8` | 0x8 | 0 | destructor thunk with the -`0x28` adjust, vtable `0x700218ecb8` slot 1 | body read (batch main-027) |
| `0x700089050c` | `0x38` | 0 | forwards the by-value argument block on the stack to the name setter `f_70008903b0` after a -`0x28` t... | body read (batch main-027) |
| `0x7000890a10` | `0x168` | 3 | loads the team logos: builds the Logo, LogoNormalMap and LeagueLogos texture paths and allocates... | body read (batch main-027) |
| `0x7000890b78` | `0x13c` | 1 | one-time loader for the ChalkLogos texture with the extension suffix, guarded by `__cxa_guard_acquire` | body read (batch main-027) |
| `0x7000890cb4` | `0x430` | 1 | the bulkier chalk-logo loader: same extension naming with 183 more ops and 5 indirect calls | body read (batch main-027) |
| `0x70008910e4` | `0x368` | 1 | loads the four arena uniform logos: HOME and AWAY Logo with their LogoNormalMap pairs | body read (batch main-027) |
| `0x700089164c` | `0xb4` | 2 | checks the +`0xda8` logo list then calls `f_7000891700` to build the LogoNormalMap texture | body read (batch main-027) |
| `0x7000891700` | `0x200` | 1 | builds the extension-suffixed normal-map name and creates the texture record with operator new | body read (batch main-027) |
| `0x7000891904` | `0xb0` | 15 | looks up a CUSTOMTD_%d_%d custom-team asset, then calls `f_70008919b4` | body read (batch 071) |
| `0x7000891d80` | `0x15c` | 1 | formats the CUSTOMTD key and looks up custom-team data | body read (batch 071) |
| `0x7000891f20` | `0x2e4` | 1 | second-stage logo loader: takes seven arguments, formats the extension-suffixed name and fills th... | body read (batch main-027) |
| `0x7000892ae0` | `0x3b4` | 11 | movie setup: builds the CROSS movie path plus .%s_srt and .en_srt subtitle names and starts playback | body read (batch main-027) |
| `0x7000892e94` | `0x2fc` | 1 | replaces a byte buffer with free/operator new[]/memset and logs a time range | body read (batch 071) |
| `0x7000893968` | 0x4 | 0 | deleting destructor of the uiUtilsPoolClient interface: tail call to operator delete | body read (batch main-027) |
| `0x7000893978` | `0x18` | 0 | returns the +`0xd34` base offset of the uiUtilsPoolClient object | body read (batch main-027) |
| `0x7000893990` | `0x49c` | 1 | parses the clip record list with sscanf and `std::stoi` into `0x18`-byte entries | body read (batch main-027) |
| `0x7000893e2c` | `0x14` | 1 | vector bounds check at +`0x4c0`, then tail-call to `f_7000893e40` | body read (batch main-027) |
| `0x70008949ac` | `0x50` | 1 | clears global +`0xde0` and calls the NetworkBranding texture loader | body read (batch 071) |
| `0x70008949fc` | `0x154` | 1 | loads the NetworkBranding texture for ids 0 to 2 after a range check, with the extension suffix | body read (batch main-027) |
| `0x7000894cb0` | `0x10` | 0 | one-line forwarder to `f_7000894cc0`, the marketplace-sell action builder | body read (batch main-027) |
| `0x7000894cc0` | `0x98` | 1 | fills the marketplace-sell descriptor with SUBJECT, CATEGORY, TEXT, ICON and IS_MARKETPLACE_SELL... | body read (batch main-027) |
| `0x7000894d84` | `0x21c` | 0 | layout pass for the is_marketplace_sell dialog: drives `f_7000df0e34` and the text helpers over `x2`... | body read (batch main-027) |
| `0x70008953c0` | `0x100` | 8 | builds a New Message notification and appends it to the queue | body read (batch 071) |
| `0x700089c9e0` | `0x524` | 5 | screen transition: logs the uiEngine Entering screen line and runs the enter hooks | body read (batch main-027) |
| `0x700089e150` | `0x338` | 3 | lock, builds UI record and posts kUIEventEnter event | body read (batch 072) |
| `0x700089fb40` | `0x1b0` | 1 | lock, finds entry by name using strcasecmp | body read (batch 072) |
| `0x700089fcf0` | `0xcc` | 2 | lock, compares names with strcasecmp, returns match | body read (batch 072) |
| `0x700089fe60` | `0x128` | 1 | lock, finds named entry with strcasecmp, copies string | body read (batch 072) |
| `0x70008a0b00` | `0x4f8` | 80 | screen enter path with 80 callers: fires the kUIEventEnter event via `f_7000888ad0` and runs the pu... | body read (batch main-027) |
| `0x70008a1590` | `0x1b0` | 18 | lock, memcpy element into container then rebalances | body read (batch 072) |
| `0x70008a1e40` | `0x100` | 1 | copies name string with strlen and memcpy into +`0x90` map | body read (batch 072) |
| `0x70008a2370` | `0x6c` | 11 | texture handle resolve: compares the incoming id with *`x19` and looks it up through `f_70018a41c0` | body read (batch main-027) |
| `0x70008a2584` | `0xb4` | 4 | memcpy element into container, then calls `f_7000896c90` | body read (batch 072) |
| `0x70008a2710` | `0x200` | 1 | lock, builds record from string arg and stores element | body read (batch 072) |
| `0x70008a2c00` | `0x20` | 2 | vector bounds check at +`0x4c0`; 3 unreachable traps in the 32-byte body | body read (batch main-027) |
| `0x70008a42d0` | `0x70` | 2 | recursively frees tree nodes with free | body read (batch 072) |
| `0x70008a464c` | `0x14` | 1 | vector bounds check at +`0x4c0` then tail-call to `f_70008a4660` | body read (batch main-027) |
| `0x70008a4660` | `0xb0` | 4 | finds list tail at +0x8 and frees nodes | body read (batch 072) |
| `0x70008a5440` | `0x20` | 1 | vector bounds check at +`0x4c0`; 3 trap sites | body read (batch main-027) |
| `0x70008a56e0` | `0xb0` | 1 | walks list at +0x8 and frees nodes recursively | body read (batch 072) |
| `0x70008a5790` | `0x1c0` | 2 | copies vector elements with memcpy, calls `f_70008a5950` | body read (batch 072) |
| `0x70008a5950` | `0x20` | 1 | vector bounds check at +`0x4c0` on the `0x70008a5790` caller path | body read (batch main-027) |
| `0x70008a5a80` | `0x110` | 1 | walks list at +0x8, frees each node | body read (batch 072) |
| `0x70008a5d38` | `0x18` | 3 | vector bounds check at +`0x4c0`, one trap, three call sites | body read (batch main-027) |
| `0x70008a6580` | `0xb0` | 1 | walks list at +0x8, frees nodes then recursion | body read (batch 072) |
| `0x70008a682c` | `0x140` | 16 | reads current thread and fills two-qword handle | body read (batch 072) |
| `0x70008a696c` | `0x108` | 16 | stores 16 bytes into +`0xe68` owner, tail `f_7000573d04` | body read (batch 072) |
| `0x70008a6a74` | `0x1ac` | 1 | builds thread record from +`0xe20`, calls `f_7000573b00` | body read (batch 072) |
| `0x70008a6c20` | `0x1a8` | 1 | builds thread record from +`0xe20`, calls `f_700089aa98` | body read (batch 072) |
| `0x70008a7850` | `0x5c` | 2 | replaces singleton at +`0xe70` with newly allocated object | body read (batch 072) |
| `0x70008a78d0` | `0x5c` | 2 | releases singleton at +`0xdd8` when refcount drops | body read (batch 072) |
| `0x70008a7998` | `0xec` | 0 | selection-box completion: picks the +`0x7b8` or +`0x7b0` object, invokes it and clears the +`0x7d9` flag | body read (batch main-027) |
| `0x70008a8608` | 0xc | 0 | returns the UI_SEL_BOX widget-name pointer at offset +`0xe16` | body read (batch main-027) |
| `0x70008a87ec` | 0xc | 0 | returns the Selection Box 2 widget-name pointer at +`0x8f6` | body read (batch main-027) |
| `0x70008a87f8` | 0xc | 0 | returns the SelectionBox2 type-name pointer at +`0x15e` | body read (batch main-027) |
| `0x70008a8954` | `0x5c` | 104 | lazy-initialises global at +`0xeb8` under cxa guard | body read (batch 072) |
| `0x70008a89b0` | `0x5c` | 2 | allocates and installs singleton at +`0xec0` | body read (batch 072) |
| `0x70008a8a30` | `0x5c` | 2 | releases singleton at +`0xec8` when refcount drops | body read (batch 072) |
| `0x70008a8a8c` | `0x1b4` | 0 | creates the SelectionBoxLayout resource after checking +`0x840` and +`0x848`, via `f_700133fcc0` | body read (batch main-027) |
| `0x70008a8c40` | `0x580` | 0 | warning-dialog layout: builds the Warning Box from the +`0x850` and +`0x7e8` objects | body read (batch main-027) |
| `0x70008a94fc` | `0x2c` | 0 | virtual copy: fields +`0x7c0`..+`0x7d0` then memcpy | body read (batch 072) |
| `0x70008a9528` | 0xc | 0 | returns the UI_SUBMENU_SEL_BOX widget-name pointer at +`0x8b6` | body read (batch main-027) |
| `0x70008a9620` | 0xc | 0 | returns the SubMenu Selection Box 2 widget-name pointer at +`0x827` | body read (batch main-027) |
| `0x70008a962c` | 0xc | 0 | returns the SubMenuSelectionBox2 type-name pointer at +`0xc55` | body read (batch main-027) |
| `0x70008a9774` | `0xcc` | 3 | lock, clears +`0x30`/+`0x40` and loads TeamBranding texture | body read (batch 072) |
| `0x70008a9840` | `0x160` | 1 | loads the TeamBranding texture for ids 0 to 9 with the extension suffix | body read (batch main-027) |
| `0x70008aa018` | `0x16c` | 3 | lock, releases resources and clears byte flag +`0xfa8` | body read (batch 072) |
| `0x70008aa370` | `0x590` | 3 | formats text with sprintf, memsets and lays out runs | body read (batch 072) |
| `0x70008aa900` | `0x130` | 7 | walks C string bytes, calls strlen, returns length | body read (batch 072) |
| `0x70008aabe0` | `0xd40` | 1 | per-frame UI shader constants: fills the UITextHandler UVP-matrix and lighting-parameter callbacks | body read (batch main-027) |
| `0x70008ab9d0` | `0x1200` | 1 | glyph geometry pass using cosf, sinf and memcpy | body read (batch 072) |
| `0x70008acc70` | `0x540` | 4 | text run layout: builds the paragraph runs and the bracket bar progress string through the f_7000... | body read (batch main-027) |
| `0x70008ad8c0` | `0x4d0` | 3 | converts UTF-8 string to codepoints via `f_70008ad698` | body read (batch 072) |
| `0x70008add90` | `0xe0` | 1 | measures and converts UTF-8 string to wide characters | body read (batch 072) |
| `0x70008af7c0` | `0x2f0` | 1 | copies token text with memcpy and computes width | body read (batch 072) |
| `0x70008b010c` | `0x2e8` | 1 | guarded lazy init copying object at +`0xbf0` via `f_70008b0694` | body read (batch 073) |
| `0x70008b0930` | `0xd0` | 7 | zeroes 32-byte struct, stores string pointer `x1` and calls strlen | body read (batch 073) |
| `0x70008b0c80` | `0x1fc` | 2 | builds or compares text using `f_70013035b0` empty-string helper | body read (batch 073) |
| `0x70008b1270` | `0x14` | 1 | vector bounds check at +`0x4c0` then tail-call to `f_70008b1284` | body read (batch main-027) |
| `0x70008b1310` | `0x818` | 6 | formats text with sprintf and memset, sets flag dword +0x8 | body read (batch 073) |
| `0x70008b22d0` | `0xd10` | 2 | the NEW variant of the UI shader-constant callback: fills the NEW UVP-matrix and lighting-paramet... | body read (batch main-027) |
| `0x70008b51e4` | `0x2e8` | 1 | guarded lazy init copying object at +`0xbf0` via `f_70008b0694` | body read (batch 073) |
| `0x70008b5530` | `0x8b0` | 5 | renders equipment attribute rows: formats `"^d%d^"` values against the EQUIPMENT_ATTRIBUTE_VALUE st... | body read (batch main-027) |
| `0x70008b7590` | `0x310` | 1 | copies a string into field +`0x10`, checks +`0x66` flag | body read (batch 073) |
| `0x70008b7f30` | `0x14` | 1 | vector bounds check at +`0x4c0` then tail-call to `f_70008b7f44` | body read (batch main-027) |
| `0x70008b7f44` | `0x14` | 2 | `std::string::at` on the member at +`0x73b`: forms the element pointer, then calls the out_of_range r... | body read (batch main-028) |
| `0x70008b7f80` | `0x400` | 1 | sets up the UI screen memory pools and registers the font, action-shot and scoreboard-image art r... | body read (batch main-028) |
| `0x70008b844c` | `0x64` | 9 | frees pointer through UI Engine Mem Pool via `f_700055afd0` | body read (batch 073) |
| `0x70008b84b0` | `0x64` | 725 | frees object through UI Engine Mem Pool singleton +`0xf78` | body read (batch 073) |
| `0x70008b8514` | `0x1c` | 6 | tails pool free `f_700055b040` with arguments 0 and 1 | body read (batch 073) |
| `0x70008b8530` | `0x20` | 793 | tails UI Engine Mem Pool free `f_700055b040` with 0, 1 | body read (batch 073) |
| `0x70008b85b0` | `0x6c` | 2 | aligned allocation wrapper calling `f_700055a820` with size `x1` | body read (batch 073) |
| `0x70008b8628` | `0x48` | 1 | allocates via operator new and links node at +`0x100` | body read (batch 073) |
| `0x70008b8670` | `0x3c` | 1 | unlinks and frees the list head stored at +`0x100` | body read (batch 073) |
| `0x70008b86ac` | `0x11c` | 2 | thread-scoped setup using `nn::os::GetCurrentThread` and timeout `0x270f` | body read (batch 073) |
| `0x70008b87c8` | `0x150` | 92 | per-thread lock init using g_ThreadId and `f_7000888a54` | body read (batch 073) |
| `0x70008b9590` | `0xe0` | 1 | builds the platform path for the gradient-effect texture and allocates its record with operator n... | body read (batch main-028) |
| `0x70008b9670` | `0xf0` | 1 | maps a gradient type 0..2 to its shader name (linear, sphere or reflective) and copies it into `x1` | body read (batch main-028) |
| `0x70008b9b20` | `0x1d0` | 2 | builds heap string copy with strlen, operator new, memmove | body read (batch 073) |
| `0x70008ba570` | `0x70` | 1 | creates element for slot +`0x140` with operator new, `f_70008b8a24` | body read (batch 073) |
| `0x70008ba6c0` | `0x120` | 3 | keys map entry by string: strlen, operator new, memcpy, `f_70008bab70` | body read (batch 073) |
| `0x70008ba7e0` | `0x250` | 3 | string-keyed lookup: allocates copy, memcmp, frees on miss | body read (batch 073) |
| `0x70008baa30` | `0xf0` | 1 | `std::map` lookup in the tree rooted at +0x8: walks keys with memcmp and reports "map::at: key not... | body read (batch main-028) |
| `0x70008bab20` | `0x50` | 1 | recursively frees tree children at +0x0 and +0x8, then node | body read (batch 073) |
| `0x70008bab70` | `0x1e0` | 1 | inserts string key into tree using memcmp and operator new | body read (batch 073) |
| `0x70008bad60` | `0x190` | 1 | builds a SpecialtyLogos texture filename with snprintf under a `__cxa_guard` and allocates the record | body read (batch main-028) |
| `0x70008baef0` | `0x60` | 1 | releases object at +`0x158` via `f_70012e7ed0` and free | body read (batch 073) |
| `0x70008bb040` | `0xd0` | 1 | copies chars with strncpy then trims whitespace using isspace | body read (batch 073) |
| `0x70008bc2a0` | `0x180` | 1 | allocates `0x9d0`-byte object, zeroes +`0x9c0` and +`0x9c8` | body read (batch 073) |
| `0x70008bc600` | `0x30` | 1 | returns the entry of the 12-slot table at +`0xd40` indexed by the u32 at +`0xe00`, else the UNKNOWN l... | body read (batch main-028) |
| `0x70008bc9c0` | `0x1e0` | 1 | vtable slot 271: fills the option dictionary at +`0x980` with NAME, VALUE, VALUE_NUM, MIN_VALUE_NUM... | body read (batch main-028) |
| `0x70008bcde8` | `0x648` | 5 | parses one option record (opt_type, name, display_name, values, display_values, tool_tip) into th... | body read (batch main-028) |
| `0x70008bde14` | `0x21c` | 4 | formats %s%d%s string, allocating and moving bytes | body read (batch 073) |
| `0x70008be218` | `0x68` | 23 | bounds-checked read of the +`0x28` vector: stores the element through `x2` and returns 1, else logs t... | body read (batch main-028) |
| `0x70008be280` | `0xa0` | 36 | finds an option by name in the list at +`0x10` via `f_70008c1498`, reporting the not-found message wh... | body read (batch main-028) |
| `0x70008be320` | `0xa0` | 9 | same named-option search but comparing through `f_70008c13e0`; logs the not-found message for a miss | body read (batch main-028) |
| `0x70008be3c0` | `0x44` | 1 | bounds-checks option index `x1` and tail-dispatches the element's vtable slot +`0x40`; returns 0 afte... | body read (batch main-028) |
| `0x70008be404` | `0x44` | 1 | same index guard, dispatching vtable slot +`0x48` of the selected option instead | body read (batch main-028) |
| `0x70008be448` | `0x44` | 2 | same index guard, dispatching vtable slot +`0x50` of the selected option instead | body read (batch main-028) |
| `0x70008be48c` | `0x70` | 2 | bounds-checked boolean query on option `x1`: loads the element and returns a 0/1 flag, 0 for an out... | body read (batch main-028) |
| `0x70008be4fc` | `0xa0` | 1 | dynamic option index guard over the +`0x10` and +`0x28` lists; returns the BADOPTIDX text at +`0x191` w... | body read (batch main-028) |
| `0x70008be59c` | `0x98` | 1 | same two-list index guard but returns a null pointer instead of the BADOPTIDX text | body read (batch main-028) |
| `0x70008be634` | `0xa4` | 1 | third copy of the two-list dynamic index guard, returning the BADOPTIDX literal at +`0x191` | body read (batch main-028) |
| `0x70008be6d8` | `0x98` | 1 | dynamic index guard reached from the player-creation upload path; returns null when the index is... | body read (batch main-028) |
| `0x70008be770` | `0xa0` | 1 | fourth copy of the dynamic index guard, with two trap sites; returns null on an out-of-range index | body read (batch main-028) |
| `0x70008be810` | `0x9c` | 4 | named-option lookup that returns the BADOPTNAME text and tail-dispatches the found option's vtabl... | body read (batch main-028) |
| `0x70008be8ac` | `0xf4` | 6 | looks up named option, warns via `f_70008be9a0` when missing | body read (batch 073) |
| `0x70008be9a0` | `0x380` | 2 | inserts or erases a named option in the list at +`0x10`, shifting the tail with memmove and raising... | body read (batch main-028) |
| `0x70008bed20` | `0x260` | 1 | removes option from vector, shifting entries with memmove | body read (batch 073) |
| `0x70008bf160` | `0x48` | 4 | predicate on the +`0x58` byte of option `x1`; returns 1 when the index is out of range | body read (batch main-028) |
| `0x70008bf1a8` | `0x48` | 1 | same predicate on the +`0x59` byte of option `x1`; returns 0 when the index is out of range | body read (batch main-028) |
| `0x70008bf1f0` | `0x50` | 1 | same predicate on the +`0x5a` byte of option `x1`, returning 0 out of range; two trap sites | body read (batch main-028) |
| `0x70008bf240` | `0x70` | 9 | writes the 0/1 flag `x2` into the option at index `x1` (index -1 skips the check); logs the range err... | body read (batch main-028) |
| `0x70008bf380` | `0x4c8` | 1 | parses dynamic option index with atoi, errors on out of range | body read (batch 073) |
| `0x70008bf848` | `0x98` | 1 | dynamic option index guard used by the `0x70008bf380` group; returns null for an out-of-range index | body read (batch main-028) |
| `0x70008bf968` | `0x18` | 4 | throws `std::length_error` for the vector at +`0x4c0` | body read (batch main-028) |
| `0x70008bfc38` | `0x18` | 2 | throws `std::out_of_range` for the vector at +`0x4c0` | body read (batch main-028) |
| `0x70008bfc60` | `0x80` | 1 | vtable slot 272: fills the option dictionary at +`0x948` with TOTAL_PAGES, PAGE, PAGE_SIZE and VALU... | body read (batch main-028) |
| `0x70008bfe70` | `0x134` | 2 | allocates `0x40` bytes, fills vector, deletes via `f_70008bffa4` | body read (batch 073) |
| `0x70008bffb0` | `0x240` | 7 | string compare with memcmp against key from `f_7001539890` | body read (batch 073) |

</details>
<details>
<summary><code>0x70008c0000</code> – <code>0x70008fffff</code> · 236 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70008c01f0` | `0x200` | 6 | second memcmp-based key lookup over larger object | body read (batch 073) |
| `0x70008c03f0` | `0xf0` | 0 | vtable slot 3: memcmp comparison of list at +`0x88` | body read (batch 073) |
| `0x70008c04e0` | `0xf0` | 0 | vtable slot 21: memcmp comparison of list at +`0x88` | body read (batch 073) |
| `0x70008c05d0` | `0xec` | 0 | vtable slot 22: memcmp compare, also loads dword +`0x68` | body read (batch 073) |
| `0x70008c0954` | `0x48` | 0 | vtable slot 13: clamps `x1` into the +`0x88` list range and returns the element's string, else the EM... | body read (batch main-028) |
| `0x70008c099c` | `0x3c` | 0 | vtable slot 24: returns the string held by the indexed element (+`0x30` or its inline buffer), else... | body read (batch main-028) |
| `0x70008c0a18` | `0x90` | 0 | vtable slot 19: builds the EnumDynamicFocus widget name into a `0x80` buffer with snprintf and hand... | body read (batch main-028) |
| `0x70008c0bb4` | `0x1f0` | 0 | vtable slot 18: copies name with strncpy, returns ordering bool | body read (batch 073) |
| `0x70008c1064` | `0x14` | 1 | throws `std::length_error` for the vector at +`0x4c0`, then tails to the out_of_range reporter | body read (batch main-028) |
| `0x70008c1078` | `0x14` | 2 | throws `std::out_of_range` for the vector at +`0x4c0`, then tails to `f_70008c108c` | body read (batch main-028) |
| `0x70008c13e0` | `0xb8` | 3 | compares short or long string representation with memcmp | body read (batch 073) |
| `0x70008c1498` | `0x88` | 5 | string lookup: strlen and memcmp, then `f_70008c1520` | body read (batch 073) |
| `0x70008c1538` | `0x34` | 3 | constructs string at this+`0x40` from strlen input, tails `f_70000e38a8` | body read (batch 073) |
| `0x70008c1638` | `0x340` | 0 | vtable slot 19: validates the entered text, filters invalid characters and shows the filtered-cha... | body read (batch main-028) |
| `0x70008c1b50` | `0xec` | 1 | formats a label into the caller's buffer with snprintf from the string pairs returned by `f_70008c`... | body read (batch main-028) |
| `0x70008c1c3c` | `0x44` | 2 | formats the name at +`0x7c` and the string at +`0xa0` into a `0x20`-byte buffer with snprintf | body read (batch main-028) |
| `0x70008c1c80` | `0xec` | 1 | six-argument variant of the label formatter, taking its text pair from `f_70008c11dc` before snprintf | body read (batch main-028) |
| `0x70008c1e40` | `0x40` | 0 | vtable slot 3: atoi parse then stores +`0x78` and +`0x98` | body read (batch 073) |
| `0x70008c1e80` | `0x5c` | 0 | vtable slot 4: formats max(+`0x68`, `x1`) into a `0x20`-byte buffer with the name at +`0x7c` | body read (batch main-028) |
| `0x70008c1edc` | `0x48` | 0 | vtable slot 7: formats the two strings at +`0xa0` and +`0xb8` with the name at +`0x7c` into a `0x20`-byte... | body read (batch main-028) |
| `0x70008c1f24` | `0x8c` | 0 | vtable slot 21: stores the clamped range into +`0x68`/+`0x6c`, then formats the label with snprintf | body read (batch main-028) |
| `0x70008c23c0` | `0xb0` | 1 | vtable slot 273: fills the option dictionary at +`0xcb8` with HOURS, MINUTES, DAYS, SECONDS, LEFT a... | body read (batch main-028) |
| `0x70008c2470` | `0x54` | 13 | zeroes `0x110` bytes at this+`0x10` with memset | body read (batch 073) |
| `0x70008c2588` | `0x2c4` | 10 | formats a countdown label: an invalid marker when the +`0x140` code is 5, else the days/hours/minut... | body read (batch main-028) |
| `0x70008c2914` | `0x5c` | 2 | allocates and constructs object for slot +`0x4e8` when empty | body read (batch 073) |
| `0x70008c29a8` | `0x28` | 5 | bool test on singleton +`0xc98`, with cleanup path freeing memory | body read (batch 073) |
| `0x70008c29d0` | `0x90` | 0 | vtable slot 7 of the text-entry widget: accepts character codes up to `0x2c` and calls the Enter Te... | body read (batch main-028) |
| `0x70008c2d60` | 0xc | 2 | getter: returns the ScreenFlow object address at +`0xdc0` | body read (batch main-028) |
| `0x70008c2d90` | `0x14` | 0 | vtable slot 274: forwards the +`0xdc0` ScreenFlow object and the table at +`0x4f0` to `f_70018a38a0` | body read (batch main-028) |
| `0x70008c2e50` | `0x30` | 0 | deleting destructor: `f_70008c2dc0` then tail free | body read (batch 073) |
| `0x70008c3170` | `0xa0` | 1 | destroys container: `f_70008c2f40` then free and `f_7000899b60` | body read (batch 073) |
| `0x70008c3660` | `0xf8` | 1 | vtable slot 275: fills the +`0xd98` option dictionary with the IS_INLINE, NUM_INLINE_CHARS, MAX_INL... | body read (batch main-028) |
| `0x70008c3784` | `0x1dc` | 0 | vtable slot 12: builds the coloured `"^c%d^"` rich-text prefix and appends the following text into... | body read (batch main-028) |
| `0x70008c39d8` | `0x5c` | 2 | allocates `0x1078`-byte object with operator new and constructs it | body read (batch 073) |
| `0x70008c3a78` | `0xd8` | 1 | compares names with strcmp then virtual-dispatches | body read (batch 073) |
| `0x70008c3b50` | `0x188` | 1 | builds the NSW_KEYBOARD texture name from the width/height at +`0x388`/+`0x38c` and loads it into +0x... | body read (batch main-028) |
| `0x70008c3e04` | `0x1f0` | 0 | parses option text with atoi and applies via `f_7000aa617c` | body read (batch 073) |
| `0x70008c422c` | `0xa8` | 1 | index range guard then resolves via `f_70018a38a0` | body read (batch 073) |
| `0x70008c42d4` | `0xb0` | 0 | same option-index guard variant calling `f_70018a38a0` | body read (batch 073) |
| `0x70008c4384` | `0xdc` | 0 | parses two-part option with atoi, range-guarded | body read (batch 073) |
| `0x70008c47a4` | `0xcc` | 0 | atoi parse with different range-error path `f_70008be448` | body read (batch 073) |
| `0x70008c49c8` | `0x98` | 0 | atoi parses and advances index via `f_70008c0ae8` | body read (batch 073) |
| `0x70008c4c28` | `0x38` | 0 | logs "NOTIFICATION DISPLAYING" and stores the current chrono timestamp into the +`0xf0` field | body read (batch main-028) |
| `0x70008c4c60` | `0xf0` | 0 | logs "NOTIFICATION PRESSED", dispatches the notification index at +`0xe9` (max 0xf) into its handle... | body read (batch main-028) |
| `0x70008c4d50` | `0xe0` | 0 | logs "NOTIFICATION CLOSED", dispatches the +`0xe9` index into the close-handler table and returns 0 | body read (batch main-028) |
| `0x70008c652c` | `0x8c4` | 1 | loads a team's record (name, abbreviation, location, wins, losses, audio_comm_name) into the team... | body read (batch main-028) |
| `0x70008c6df0` | `0x2988` | 3 | loads a team's uniform set (cap, jersey and sleeve, home and away, plus favourite colours) from J... | body read (batch main-028) |
| `0x70008c97e0` | `0x560` | 4 | rebuilds the arena player pools and logs the sizes of the free, my-team, opponent and map player... | body read (batch main-028) |
| `0x70008c9d70` | `0x3c` | 27 | sets the arena sub-mode at +`0xe58`, logging "Arena Sub Mode Transitioning from [%u] to [%u]" | body read (batch main-028) |
| `0x70008caac8` | `0x2f8` | 2 | parses a uniform colour attribute (atoi plus string split with memmove) and reports the out-of-bo... | body read (batch main-028) |
| `0x70008caeb0` | `0x2c8` | 2 | second uniform colour parser: writes the value through `f_70007adf64` with the same out-of-bounds m... | body read (batch main-028) |
| `0x70008cb178` | `0x1270` | 5 | sets uniform colour at +`0x8a8`, warns via `f_70007adce4` | body read (batch 074) |
| `0x70008cc3e8` | `0x54` | 1 | looks up the arena_team description from the team JSON at +`0xc8c` through `f_7000a659c0` | body read (batch main-028) |
| `0x70008cc510` | `0x288` | 1 | rebuilds player table +`0xcf8`, logs team player count | body read (batch 074) |
| `0x70008cc798` | `0x198` | 2 | counts the players on both teams before and after the generation pass, logging the BEFORE and AFT... | body read (batch main-028) |
| `0x70008cc930` | `0x8a0` | 1 | generates a created player's attributes and appearance from the stat, appearance and attribute na... | body read (batch main-028) |
| `0x70008cd1d0` | `0x7e0` | 1 | rebuilds the team roster from the arena_player table, logging the starting count and writing item... | body read (batch main-028) |
| `0x70008cd9b0` | `0xa00` | 1 | parses the arena_player JSON list into the player records, logging each new player; tail-calls th... | body read (batch main-029) |
| `0x70008ce730` | `0x1b0` | 4 | reads the `"face_scan_guid"` token and stores the resulting id in the player's +`0x94` field, refresh... | body read (batch main-029) |
| `0x70008ce8e0` | `0x580` | 2 | parses the player_attributes table (hit_zones, bat_prc_c_field) into the player object, convertin... | body read (batch main-029) |
| `0x70008cee60` | `0x620` | 2 | parses the player_stats table into the player object, reading the energy field | body read (batch main-029) |
| `0x70008cf4d0` | `0x2f0` | 2 | looks up the lineup entry at +`0x6c0` and logs an error when that slot holds no valid player | body read (batch main-029) |
| `0x70008cfb6c` | `0x378` | 2 | loads `CROSS/DefaultLogo/DD_DefaultLogo.bin` as the default logo, releasing the previous buffer at... | body read (batch main-029) |
| `0x70008cfee4` | `0x74` | 2 | loads `DD_DefaultLogo.bin` when +`0xc80` buffer empty | body read (batch 074) |
| `0x70008cff58` | `0x78` | 2 | copies default logo bytes with memcpy `f_7001c1fba0` | body read (batch 074) |
| `0x70008d0178` | `0x114` | 1 | formats the team file path `"%s%d/team.xml"` from the arena_teams base and returns it as a `std::string` | body read (batch main-029) |
| `0x70008d028c` | `0x114` | 4 | formats the team logo path `"%s%d/logo.bin"` from the arena_teams base into a `std::string` | body read (batch main-029) |
| `0x70008d03a0` | `0x2890` | 3 | parses the arena_team response and applies the team's primary and secondary uniform colours, warn... | body read (batch main-029) |
| `0x70008d2d90` | `0x5f0` | 1 | walks the arena_player entry and fills the appearance_names, stat_names and attribute_names table... | body read (batch main-029) |
| `0x70008d3380` | `0x7f4` | 1 | parses the arena_player appearance_names block only when the +`0xc98` and +`0xca0` pointers differ, f... | body read (batch main-029) |
| `0x70008d3b74` | `0x58` | 2 | queries LogoAll at +`0x848` via `f_70007abd0c` | body read (batch 074) |
| `0x70008d3df0` | `0x174` | 1 | reads the primary/secondary saturation and brightness tokens and stores the resulting value in th... | body read (batch main-029) |
| `0x70008d4808` | `0x2a4` | 1 | compares the series name at +`0x6f8` against the World/Championship Series names and returns the ma... | body read (batch main-029) |
| `0x70008d4aac` | `0x2a4` | 1 | second copy of the series-name classifier, reading the field at +`0x718` instead of +`0x6f8` | body read (batch main-029) |
| `0x70008d4d90` | `0x90` | 2 | looks up home_uniform_id inside the uniforms map and returns the uniform id through the out point... | body read (batch main-029) |
| `0x70008d4e20` | `0xaa0` | 1 | scans the arena_player and singles_player entries for the roster_area/order slot, logging its tim... | body read (batch main-029) |
| `0x70008d5910` | `0x374` | 1 | moves schedule entries with memmove and rebuilds tree | body read (batch 074) |
| `0x70008d5f10` | `0x200` | 1 | reads the schedule/series/game node's home_team and away_team ids and resolves the team through f... | body read (batch main-029) |
| `0x70008d6110` | `0x2f0` | 1 | loads a team record from the team JSON node: name, location, special_logo_id, jersey_team_id and... | body read (batch main-029) |
| `0x70008d6400` | `0x4c8` | 2 | loads a team into the pool entry at team_index: name, special_logo_id and score, called from both... | body read (batch main-029) |
| `0x70008d68c8` | `0x100` | 2 | branches on +`0x105c` calling DiamondDynasty helper `f_70009062fc` | body read (batch 074) |
| `0x70008d69c8` | `0x454` | 1 | fills a placeholder team city from the "Lichtenstein"/"New Orleans" pair when the league team fie... | body read (batch main-029) |
| `0x70008d6ef0` | `0x6d0` | 1 | emits the MiniSeasonGameEnter telemetry event with mini_season_id, challenge_id, game_number and... | body read (batch main-029) |
| `0x70008d75c0` | `0x720` | 1 | rebuilds the selected team's player list from arena_player/singles_player, logging "Selected Team... | body read (batch main-029) |
| `0x70008d7ce0` | `0x180` | 5 | erases vector range at +`0x558` with memmove, calls `f_70008d8c20` | body read (batch 074) |
| `0x70008d80b0` | `0x110` | 1 | guarded one-time init at +`0xe48` with `__cxa_guard_acquire` | body read (batch 074) |
| `0x70008d8c0c` | `0x14` | 3 | `std::vector` range-check helper for the vector at +`0x4c0`: calls the length_error thrower, then tai... | body read (batch main-029) |
| `0x70008d8c20` | `0x260` | 8 | erases elements at +`0x560` with memmove and `f_70000e3894` | body read (batch 074) |
| `0x70008d93a0` | `0x20` | 8 | `std::vector` at +`0x4c0` out-of-range check: raises length_error through `f_700000e650` with no tail d... | body read (batch main-029) |
| `0x70008d93c0` | `0x14c` | 5 | vector insert at +`0x4c0` using memmove and `f_70000e3894` | body read (batch 074) |
| `0x70008d950c` | `0x14` | 6 | `std::vector` at +`0x4c0` range-check helper ending in a tail call to `f_70008d9520` | body read (batch main-029) |
| `0x70008d9578` | `0x18` | 1 | `std::vector` at +`0x4c0` range-check helper reached from the player-list parser; throws through f_70... | body read (batch main-029) |
| `0x70008d98b0` | `0x20` | 1 | `std::vector` at +`0x4c0` range-check helper called from the element-move routine `f_70008d9590` | body read (batch main-029) |
| `0x70008d9a2c` | `0x134` | 3 | inserts element with memmove, destroying old strings | body read (batch 074) |
| `0x70008d9b60` | `0x20` | 3 | `std::vector` at +`0x4c0` range-check helper used by the league entry builders; throws through f_7000... | body read (batch main-029) |
| `0x70008d9cfc` | `0x144` | 5 | copies element into new buffer with memmove | body read (batch 074) |
| `0x70008d9e40` | `0x20` | 5 | `std::vector` at +`0x4c0` range-check helper shared by five callers including `f_70008d9e60` | body read (batch main-029) |
| `0x70008da1ec` | `0x14` | 1 | `std::vector` at +`0x4c0` range-check helper used by the team player-list rebuild, tail to `f_70008da200` | body read (batch main-029) |
| `0x70008da200` | `0x438` | 2 | constructs object using universalProfile helper `f_7000a23bcc` | body read (batch 074) |
| `0x70008da660` | `0x1ec` | 4 | vector rebuild with memmove and `f_70008d950c` | body read (batch 074) |
| `0x70008dbf40` | `0xf8` | 11 | builds string at +`0x400` with strlen and memmove | body read (batch 074) |
| `0x70008dc118` | `0xa8` | 2 | creates or returns the `"arena_teams"` table entry for the object at `x0`+0x8 | body read (batch main-029) |
| `0x70008dc1c0` | `0xa8` | 1 | creates or returns the `"cloud_saves"` table entry for the object at `x0`+0x8 | body read (batch main-029) |
| `0x70008dc268` | `0xa4` | 1 | creates or returns the `"league_players"` table entry, called from the league player path builder | body read (batch main-029) |
| `0x70008dc30c` | `0xa4` | 1 | creates or returns the `"league_coaches"` table entry, called from the coach path builder | body read (batch main-029) |
| `0x70008dc7bc` | `0x34` | 2 | mode deactivate: logs the deactivate placeholder message and sets the state field +`0xc4` to 2 | body read (batch main-029) |
| `0x70008dc7f0` | `0x40` | 2 | mode activate: logs the activate placeholder message and sets the state field +`0xc4` to 2 | body read (batch main-029) |
| `0x70008dce7c` | `0x178` | 13 | tokenizes one field into a fixed array and logs the token count with "There are [%u] tokens per [... | body read (batch main-029) |
| `0x70008dcff4` | `0x9c` | 5 | reads the use_online_db flag and applies the player profile attributes, writing the id at +`0x94` | body read (batch main-029) |
| `0x70008dd090` | `0x13c` | 1 | loads the profile identity fields (roster_player_id, first and last name ids) and logs the missin... | body read (batch main-029) |
| `0x70008dd1cc` | `0xba4` | 1 | parses the full player profile into the object: first and last name, roster_player_id and the sec... | body read (batch main-029) |
| `0x70008ddd70` | `0x58c` | 3 | parses the roster player record: item_id, player_type_id, series_id, rarity_id and matchup_rating | body read (batch main-029) |
| `0x70008de2fc` | `0xe44` | 2 | applies the rank change and the batting attribute updates (contact_left, contact_right, power_lef... | body read (batch main-029) |
| `0x70008df140` | `0x2e0` | 5 | type-dispatch on `0x7c02`, reports STRING/VOID error `f_70008df420` | body read (batch 074) |
| `0x70008df420` | `0x420` | 6 | converts one loader token to a typed value; reports the string/void type error and rebuilds the t... | body read (batch main-029) |
| `0x70008df840` | `0x2a0` | 10 | reads the player_appearances node's ACCESSORIES list, comparing keys with memcmp before copying t... | body read (batch main-029) |
| `0x70008dfae0` | `0x300` | 9 | applies every player_appearances token through `f_70008df420`, with a bounds check on the token index | body read (batch main-029) |
| `0x70008dfde0` | `0x6d0` | 4 | second player_attributes writer: reads the JSON node at `x0` (null checked) and stores the hit_zone... | body read (batch main-029) |
| `0x70008e0570` | `0x354` | 1 | parses the player_stats table for the league player loader, applying each stat through `f_70008df420` | body read (batch main-029) |
| `0x70008e08c4` | `0x868` | 1 | parses the player identity block: first and last name, weight, height, throw_hand and jersey_number | body read (batch main-029) |
| `0x70008e112c` | `0x16c` | 1 | returns whether the "general" section of the player data exists, looked up under the +0x0 object | body read (batch main-029) |
| `0x70008e1298` | `0x138` | 1 | queries the appearance/accessories section of the player data and returns a boolean | body read (batch main-029) |
| `0x70008e13d0` | `0x80` | 1 | queries the player_attributes section of the player data and returns a boolean | body read (batch main-029) |
| `0x70008e1450` | `0x90` | 1 | queries the player_career_stats section through `f_700099a1f0` and returns a boolean | body read (batch main-029) |
| `0x70008e14e0` | `0x94` | 1 | walks the player_last_year_stats list with `f_700099a1e4`, stepping while entries are found | body read (batch main-029) |
| `0x70008e1574` | `0x17c` | 14 | inserts string element with memmove, tails `f_70008e16f0` | body read (batch 074) |
| `0x70008e1ed0` | `0x204` | 4 | copies +`0xfd0` settings struct and frees old strings | body read (batch 074) |
| `0x70008e2a14` | `0xa8` | 2 | guarded lazy init of global at +`0x970` | body read (batch 074) |
| `0x70008e2abc` | `0xa8` | 2 | guarded lazy init of global at +`0x978` | body read (batch 074) |
| `0x70008e2b88` | `0x40` | 2 | forwards buffer +`0x458` to `f_7000a65bd8` XML size cap | body read (batch 074) |
| `0x70008e2bc8` | `0xb8` | 1 | appends string at +`0x458` using memmove | body read (batch 074) |
| `0x70008e2db0` | `0x190` | 3 | formats string with snprintf then appends via memmove | body read (batch 074) |
| `0x70008e3070` | `0x5e0` | 2 | parses the program record (sort_priority, tickets_earned, total_program_tickets, stages) into the... | body read (batch main-029) |
| `0x70008e3a80` | `0x150` | 1 | allocates `0x2000`-byte buffer, strcpy and strcat, frees | body read (batch 074) |
| `0x70008e3bd0` | `0x1f0` | 4 | copies string with memcpy and calls `f_70008e5100` | body read (batch 074) |
| `0x70008e3dc0` | `0x2a8` | 1 | concatenates strings with strncpy/strcat then `f_70008e3a80` | body read (batch 074) |
| `0x70008e4068` | `0x30` | 2 | stores 24-byte struct at +`0x488`, calls player.set_player_settings | body read (batch 074) |
| `0x70008e42f0` | `0x250` | 18 | switches the online mode: logs "Online mode switch, %d -> %d" and reconfigures the COTW/league/DD... | body read (batch main-029) |
| `0x70008e5100` | `0x1b0` | 15 | grows string buffer with operator new[], strcpy, free | body read (batch 074) |
| `0x70008e52b0` | `0x1f0` | 16 | lookup by memcmp over string keys, erases with memmove | body read (batch 074) |
| `0x70008e54a0` | `0x178` | 7 | resizes vector with memset then calls `f_70008e5618` | body read (batch 074) |
| `0x70008e5618` | `0x18` | 10 | `std::vector` at +`0x4c0` range-check helper that goes straight to the length_error thrower with no t... | body read (batch main-029) |
| `0x70008e5630` | `0x130` | 4 | resizes vector counted by shift of 2, calls `f_70008e5760` | body read (batch 074) |
| `0x70008e5760` | `0x20` | 26 | `std::vector` at +`0x4c0` range-check helper with 26 callers; throws length_error via `f_700000e650` | body read (batch main-029) |
| `0x70008e5780` | `0x18c` | 6 | shrinks vector using memmove then destroys emptied slots | body read (batch 074) |
| `0x70008e5d50` | `0x110` | 1 | compares keys with memcmp then frees nodes `f_7000011b50` | body read (batch 074) |
| `0x70008e6624` | `0x14` | 27 | `std::vector` at +`0x4c0` range-check helper that finishes with a tail call to `f_70008e6638` | body read (batch main-029) |
| `0x70008e6638` | `0x18` | 3 | `std::vector` at +`0x4c0` range-check helper called from `f_70008e3650`, `f_70008e6960` and the tail above | body read (batch main-029) |
| `0x70008e6944` | `0x1c` | 3 | `std::vector` at +`0x4c0` range-check helper used by the program-stage vector routines | body read (batch main-029) |
| `0x70008e6ff0` | `0x160` | 1 | clears the COWLiveLeaderboard state: memset of `0x124` bytes at +`0x788` plus resets of +`0x658` and +0... | body read (batch main-029) |
| `0x70008e79e0` | `0xfbc` | 1 | builds the matchup info record (stadium_id, time_of_day, cloud_cover, attendance, description) in... | body read (batch main-029) |
| `0x70008e8b3c` | `0x1f8` | 1 | maps a batted-ball result string to its enum id with a strcmp chain over the "Line Drive" family... | body read (batch main-029) |
| `0x70008e8d34` | `0x50` | 1 | reads the is_accepted flag into +`0x65c` and an int into +`0x658`, then frees the buffer at +`0x678` | body read (batch main-029) |
| `0x70008e9380` | `0x20` | 2 | `std::vector` at +`0x4c0` range-check helper called from `f_70008e8f90` and `f_70008e90b8` | body read (batch main-029) |
| `0x70008e9764` | `0x1c` | 2 | `std::vector` at +`0x4c0` range-check helper with a 28-byte body and two trap sites | body read (batch main-029) |
| `0x70008e99f0` | `0x20` | 2 | `std::vector` at +`0x4c0` range-check helper used by the `f_70008e9780` and `f_70008e9d50` routines | body read (batch main-029) |
| `0x70008e9e9c` | `0x14` | 2 | `std::vector` at +`0x4c0` range-check helper tail-calling `f_70008e9eb0` after the length_error thrower | body read (batch main-029) |
| `0x70008ea180` | `0x3d0` | 6 | harvests league coach mugs into the league data and logs how many coaches were harvested for mug... | body read (batch main-029) |
| `0x70008ea550` | `0x120` | 4 | releases the league news and chat objects at +`0x7a8`/+`0x7b0` according to their type names | body read (batch main-029) |
| `0x70008eaaac` | 0x4 | 0 | vtable slot 6 forwards to the shared mode-deactivate method `f_70008dc7bc` | body read (batch main-029) |
| `0x70008eaab0` | 0x4 | 0 | vtable slot 5 forwards to the shared mode-activate method `f_70008dc7f0` | body read (batch main-029) |
| `0x70008eaab4` | `0x114` | 1 | formats the league player file path `"%s%d/player.xml"` from the league_players base into a `std::st`... | body read (batch main-029) |
| `0x70008eabc8` | `0x114` | 2 | formats the coach file path `"%s%d/player.xml"` from the league_coaches base into a `std::string` | body read (batch main-029) |
| `0x70008eacdc` | `0x178` | 2 | formats the draft list path `"%s%s/draft_list_%d.xml"` with the league id rendered as hex | body read (batch main-029) |
| `0x70008eae54` | `0x194` | 4 | loads one league team and its league_players and league_team_stats records, keyed by mlb_team_id | body read (batch main-029) |
| `0x70008eafe8` | `0x668` | 1 | parses the league team standings: total_wins, streak, div_wins and games_back into the team stat... | body read (batch main-029) |
| `0x70008eb650` | `0x6f0` | 1 | fills one league player's stat, appearance and attribute name tables from the league_player JSON... | body read (batch main-029) |
| `0x70008ebd40` | `0x670` | 1 | validates the league player list for pitching_position and pitching_role and logs the player coun... | body read (batch main-029) |
| `0x70008ec3b0` | `0x3c4` | 1 | reads the league_player depth-chart positions and warns when an online player id is not found | body read (batch main-029) |
| `0x70008ec774` | `0x19c` | 2 | applies the energy and injury fields to a league player, logging the missing profile attributes w... | body read (batch main-029) |
| `0x70008ec97c` | `0x538` | 1 | parses the league record: league_status, commissioner id and username, lobby_channel_id and name | body read (batch main-029) |
| `0x70008eceb4` | `0x424` | 2 | maps a league state string (PLAYOFFS/FINISHED/OFFSEASON) to its enum and logs the state change line | body read (batch main-029) |
| `0x70008ed310` | `0x3f0` | 2 | parses the response/players list into the league player vector spanning +`0x6f8` and +`0x700` | body read (batch main-029) |
| `0x70008ed7e0` | `0x390` | 1 | parses the coach players list at +`0x748`/+`0x750`, filling each entry through `f_70008e08c4` | body read (batch main-029) |
| `0x70008edc50` | `0x360` | 1 | handles a league news/chat push notification, parsing the sender with strtoull and filtering igno... | body read (batch main-029) |
| `0x70008ee16c` | `0x198` | 3 | appends a new league news/chat message to the stash and logs the league, message and message type... | body read (batch main-029) |
| `0x70008eec90` | `0x218` | 3 | ProcessPendingNewChatMessages: walks the pending chat list at +`0x828` and skips the ignored messages | body read (batch main-029) |
| `0x70008eefc0` | `0x440` | 1 | sets the pending-news flag at +`0x7c4` and posts a league news entry with its target_ids | body read (batch main-029) |
| `0x70008ef400` | `0x4b8` | 1 | formats a league news line with the CDataLeague field separators and the formatted date-time of t... | body read (batch main-029) |
| `0x70008ef8b8` | `0x138` | 4 | CDataLeague::GetFormattedDateTime: strftime a timestamp into text and log when localtime fails | body read (batch main-029) |
| `0x70008ef9f0` | `0x588` | 2 | builds a chat line with the `"]:^c4^^n^"` separators and the formatted date-time of the entry | body read (batch main-029) |
| `0x70008f0600` | `0x484` | 1 | UpdateLeagueNewsStash: appends a news/chat entry with type_id and team_id and advances the stash... | body read (batch main-029) |
| `0x70008f0a90` | `0x314` | 0 | OnPrivacyBatchComplete: retries the pending chat messages once the privacy batch has finished | body read (batch main-029) |
| `0x70008f1334` | `0x1c` | 1 | `std::vector` at +`0x4c0` range-check helper called from the coach-mug harvester | body read (batch main-029) |
| `0x70008f2318` | `0x178` | 1 | posts the Home Run Derby stats named `"hrd.post_stats"` and clears the pending byte at +`0x669` | body read (batch main-029) |
| `0x70008f2490` | `0xd4` | 0 | posts the Home Run Derby round results (place, home_runs, longest, best_round) through `f_7000a14360` | body read (batch main-029) |
| `0x70008f2a60` | `0x2a8` | 1 | harvests league players position by position and logs the per-position harvest count | body read (batch main-029) |
| `0x70008f2d08` | `0x2e0` | 2 | sets up a league player from its mlb_player_data: player_json, roster_player_id and primary_position | body read (batch main-029) |
| `0x70008f2fe8` | `0x6c` | 1 | pops a free player from the +`0x670`/+`0x678` list and logs the out-of-free-players failure when it i... | body read (batch main-029) |
| `0x70008f3cd0` | `0x3e0` | 1 | fetches a roster player from the game session cache and logs the failure with the player id | body read (batch main-029) |
| `0x70008f4158` | `0xbc` | 0 | marks the game session disconnected when olClient reports a failure code | body read (batch main-029) |
| `0x70008f4214` | `0x2b8` | 0 | handles the received game session details and disconnects when the session has gone away; eight i... | body read (batch main-029) |
| `0x70008f44cc` | `0x410` | 1 | sends the game session request, clearing the +`0x21` byte and resetting the +`0x618` sub-object | body read (batch main-029) |
| `0x70008f4b30` | `0xec` | 1 | logs the received game session details and sets up the session socket and buffers | body read (batch main-029) |
| `0x70008f4c1c` | `0x334` | 1 | applies the session player add and remove list ("ADDED"/"REMOVED") and updates the voice chat mem... | body read (batch main-029) |
| `0x70008f5034` | `0x15c` | 1 | htons/ntohs port conversion building a socket address | body read (batch 075) |
| `0x70008f5190` | `0x15c` | 2 | tears the session down when no session was received, logging the disconnect reason | body read (batch main-029) |
| `0x70008f536c` | `0x120` | 7 | htons port then sends via socket helpers | body read (batch 075) |
| `0x70008f6404` | `0x14` | 6 | `std::vector` at +`0x4c0` range-check helper tail-calling `f_70008f6418` after the length_error thrower | body read (batch main-029) |
| `0x70008f6474` | `0x90` | 0 | vtable slot 4: logs the RDP connection failure and marks the session disconnected at +`0x20` | body read (batch main-029) |
| `0x70008f8b6c` | `0x14` | 5 | `std::vector` at +`0x4c0` range-check helper tail-calling `f_70008f8b80` after the length_error thrower | body read (batch main-029) |
| `0x70008f97e4` | `0x14` | 3 | `std::vector` at +`0x4c0` range-check helper tail-calling `f_70008f97f8` | body read (batch main-029) |
| `0x70008f9b70` | `0x20` | 20 | `std::vector` at +`0x4c0` length check: calls the length_error thrower; shared by 20 callers | body read (batch main-030) |
| `0x70008f9e10` | `0x14` | 1 | `std::vector` at +`0x4c0` length check, then tail-call `f_70008f9e24`; one caller | body read (batch main-030) |
| `0x70008fa260` | `0x4b4` | 1 | league team-screen handler: seeds the +`0xd20` view state (a double plus int fields) and reads the... | body read (batch main-030) |
| `0x70008fa8e0` | `0x32c` | 0 | reads the +`0xf18` stash of the DiamondDynasty league and emits its cards' roster_player_id values | body read (batch main-030) |
| `0x70008fac50` | 0x4 | 1 | base destructor step of the HallOfFameView pool object: tail-call to `f_7000ab3610` | body read (batch main-030) |
| `0x70008fadc0` | `0x778` | 0 | emits a league team record: arena_team_id plus the rwdh_id/lwdh_id pair and rwdh_pos, appending n... | body read (batch main-030) |
| `0x70008fb538` | `0x1d0` | 0 | writes a team's arena_player_ids and pitching_positions/pitching_roles lists through the ,%zu app... | body read (batch main-030) |
| `0x70008fb708` | `0x4a8` | 0 | writes the annual program overview: recently_earned, single_player_progress/multiplayer_progress... | body read (batch main-030) |
| `0x70008fbbb0` | `0x430` | 0 | writes a tournament_team entry: player_id, mini_run_id, custom_team_id, team_id and squad_type | body read (batch main-030) |
| `0x70008fbfe0` | `0x150` | 0 | returns the ARENA game block: remote/host player and team ids plus game_type | body read (batch main-030) |
| `0x70008fc130` | `0x100` | 0 | writes the player's stadium selection (stadiums/stadium) from the id at +`0x1a0` | body read (batch main-030) |
| `0x70008fc230` | `0x1fc` | 0 | writes actionshot_handle with original_teams/team_id entries, then tail-calls `f_70008fc42c` for Ar... | body read (batch main-030) |
| `0x70008fc42c` | `0x100` | 1 | writes the Arena_Matchup_Info block: roster_player_id and squad_type read from the record at +`0x14c` | body read (batch main-030) |
| `0x70008fc52c` | `0x60` | 0 | writes item_mlb_player_id (the int at +`0xdd8`) and the matching appearance_names entry | body read (batch main-030) |
| `0x70008fc58c` | `0x230` | 0 | writes DD tutorial task state (dd_tutorial_tasks/current_step) and the post_game_summary_moment r... | body read (batch main-030) |
| `0x70008fc7bc` | `0x80` | 0 | reads the y2y_tutorial node and writes its complete flag | body read (batch main-030) |
| `0x70008fc83c` | `0x98` | 0 | writes the group_ids list from the +`0xf58` group table (first of the two group_ids writers) | body read (batch main-030) |
| `0x70008fc8d4` | `0x8c` | 0 | second group_ids writer: same +`0xf58` guard but a shorter body (16 elided ops) and an extra tail c... | body read (batch main-030) |
| `0x70008fc960` | `0x80` | 0 | writes the set_ids list out of the +`0xf58` set table | body read (batch main-030) |
| `0x70008fc9e0` | `0x394` | 0 | serialises the Situation block: version, inning, inningIsTop, balls and the runner-on-base flags | body read (batch main-030) |
| `0x70008fcd74` | `0x98` | 0 | reads dd tutorial_progress.step and logs the new value with the DD Tutorial Progress message | body read (batch main-030) |
| `0x70008fce0c` | `0x98` | 0 | second copy of the tutorial_progress.step writer, logging the parsed step value | body read (batch main-030) |
| `0x70008fcea4` | `0x9c` | 0 | third copy of the tutorial_progress.step writer, 46 lines and one unreachable trap site | body read (batch main-030) |
| `0x70008fcf40` | `0xaf0` | 0 | walks the mission_ids ring and writes each SinglesMissionProgress entry (mission_id and state) | body read (batch main-030) |
| `0x70008fda30` | `0x148` | 1 | writes SinglesSetProgress records: set_id and state for every id in set_ids | body read (batch main-030) |
| `0x70008fdb78` | `0x5c` | 0 | writes the player_id key (from the +`0x1a0` id) for the InProgressRaids section | body read (batch main-030) |
| `0x70008fdbd4` | `0x7c` | 0 | reads the +`0xf08` team and writes team_id together with the quick_sell_value of the team's cards | body read (batch main-030) |
| `0x70008fdc50` | `0x1720` | 0 | large mini-season writer: start_new, run_id, season_length/game_length and the team_replace_index... | body read (batch main-030) |
| `0x70008ff370` | `0x27c` | 0 | writes one mini-season schedule game: away/home team ids and squad types keyed by run_id | body read (batch main-030) |
| `0x70008ff5ec` | `0x318` | 0 | applies one cpu-simulated day: winner, away/home ids, squads and the stat_names columns | body read (batch main-030) |
| `0x70008ff904` | `0x1bc` | 0 | copies the away_squad/home_squad stat arrays into the mini-season record with memcpy/memmove | body read (batch main-030) |
| `0x70008ffac0` | `0x70` | 0 | writes mini_run_id (int at +`0xfac`) and the reset_stats byte at +`0xfbc` | body read (batch main-030) |
| `0x70008ffb30` | `0x424` | 0 | builds the ARENA_CLV reward table: win_rewards and lb_rewards per tier with that tier's items | body read (batch main-030) |
| `0x70008fff9c` | `0xb0` | 0 | writes the XP_PROGRAM_ID field from the current xp_program_id for the OnlineQueryView screen | body read (batch main-030) |

</details>
<details>
<summary><code>0x7000900000</code> – <code>0x700093ffff</code> · 404 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x700090004c` | `0xa8` | 0 | reads the PACKS store SALE_INFO entry and writes sale_time_left plus the product list | body read (batch main-030) |
| `0x70009000f4` | `0xb0` | 0 | resolves the NOTIFICATION_ITEM node and applies its item_id through the item setter | body read (batch main-030) |
| `0x70009001a4` | `0x6c` | 0 | reads the NUM_PACKS_OWNED counter and mirrors it into the packs field | body read (batch main-030) |
| `0x7000900210` | `0x210` | 0 | writes the arena_player appearance_names table, one entry per name token | body read (batch main-030) |
| `0x7000900420` | `0xcb0` | 0 | created-player bio writer: first/last name ids, bat_hand and throw_hand, resolved through the +0x... | body read (batch main-030) |
| `0x70009010d0` | `0x7d0` | 0 | loads a team logo blob under a mutex: locks, allocates and memsets the destination, then sets the... | body read (batch main-030) |
| `0x70009018a0` | `0x200` | 0 | rebuilds the arena_player.view list, comparing the +`0xd90` pointer against the +`0xd98` array end | body read (batch main-030) |
| `0x7000901ee0` | `0x54` | 0 | checks whether the SALE_INFO countdown at +`0x258` has expired against the clock returned by f_7001... | body read (batch main-030) |
| `0x7000901fb8` | `0x44` | 0 | cycles index +`0x100` upward on right-stick input | body read (batch 075) |
| `0x7000901ffc` | `0x48` | 0 | cycles index +`0x100` downward on left-stick input | body read (batch 075) |
| `0x70009021cc` | `0x378` | 0 | applies a new_position change to a DiamondDynasty lineup element (`std::string` resize plus memmove) | body read (batch main-030) |
| `0x70009028ac` | `0x240` | 1 | writes season, phase and expire for the time_capsules list; parses the season with atoi | body read (batch main-030) |
| `0x7000902bc0` | `0x41c` | 0 | writes the ARENA_HOME_TEAM / ARENA_AWAY_TEAM and DEF_CARD keys for a DiamondDynasty arena game | body read (batch main-030) |
| `0x70009030b0` | `0x1b0` | 0 | maps the arena sub-mode name (NORMAL_RANKED, NORMAL_UNRANKED, NORMAL_VSCPU, ...) and logs the sub... | body read (batch main-030) |
| `0x7000903274` | `0x214` | 0 | decompresses the team `logo.bin` and logs the before/after sizes on success | body read (batch main-030) |
| `0x70009034dc` | `0x5ac` | 0 | builds the moment key (moment_group/moment_set/moment_id) for a game, using `std::to_string` on the... | body read (batch main-030) |
| `0x7000903c68` | `0x188` | 0 | creates the challenge-module object for the named arena mode (NORMAL_RANKED through TOURNAMENT) w... | body read (batch main-030) |
| `0x7000903e48` | `0xc8` | 0 | reads the goals and fails counters out of the +`0xfd0` moment object after strcmp on the key | body read (batch main-030) |
| `0x7000903f38` | `0x150` | 0 | allocates a `0x70`-byte node and sprintfs the ARENA_HOME_TEAM/ARENA_AWAY_TEAM keys into it | body read (batch main-030) |
| `0x7000904118` | `0xec` | 0 | reads the first/second/third ordinal standings from the +`0xfd0` season object | body read (batch main-030) |
| `0x7000904278` | 0x4 | 0 | thin forwarder into the DiamondDynasty navigation routine `f_700090e0e0` | body read (batch main-030) |
| `0x7000904318` | `0x174` | 0 | opens the Head2Head_MatchFailed dialog and moves focus; switches on the +`0x230` node state (0..3) | body read (batch main-030) |
| `0x70009045f4` | `0x64` | 0 | handles the reset key: strcmp against reset, then clears the match state | body read (batch main-030) |
| `0x70009050d0` | `0x50` | 1 | polls the async H2H controller at +`0xa8` and logs the wait result as an int | body read (batch main-030) |
| `0x7000905558` | `0x19c` | 0 | advances the Head2Head match-failed state machine on the +`0x228` node and re-focuses the dialog | body read (batch main-030) |
| `0x7000905750` | `0x360` | 0 | files a player_complaint for an offensive username with the opponent's AccountId and PLAYER_NAME | body read (batch main-030) |
| `0x7000905b58` | `0x18` | 0 | forwards to the pool_refresh_time updater and returns 0 | body read (batch 076) |
| `0x7000905b70` | `0x18` | 0 | forwards to the No Opponent check and returns 0 | body read (batch 076) |
| `0x7000905d74` | `0x130` | 0 | stores a string under onboarding_phase using strlen and memmove | body read (batch 076) |
| `0x7000905ea4` | `0x90` | 1 | parses the DIFFMOD_OUT string with atoi and stores the difficulty code (bounded to 5) | body read (batch main-030) |
| `0x7000905f64` | `0x128` | 0 | maps the PLAY_TYPE_* string (NONE/COOP/VS/AI/VS_COOP) to the internal play type | body read (batch main-030) |
| `0x70009062fc` | `0xac` | 72 | resolves the DiamondDynasty manager chain (+`0x770` then +`0x160` then +`0xc8`) for its 72 callers | body read (batch main-030) |
| `0x70009063a8` | `0x4a8` | 1 | appends the arena_team_id integer to a CSV string with the ,%zd format | body read (batch main-030) |
| `0x7000906850` | `0x4cc` | 1 | appends a size_t list (pitching_positions) to a CSV buffer using the ,%zu format | body read (batch main-030) |
| `0x7000906d1c` | `0x29c` | 0 | builds the achievement/ARENA_HOME_STATIC view node: allocates it, fills it from the +`0x90` view an... | body read (batch main-030) |
| `0x7000906fd8` | `0x260` | 0 | vtable slot 7 of the DiamondDynasty module: clears the +`0xc0` node (zeroes its first byte) through... | body read (batch main-030) |
| `0x7000907238` | `0xb88` | 0 | fills the ARENA_PANELS task rows of the DD home screen: Achievement_ST, SQUAD_STATS.OVR and the t... | body read (batch main-030) |
| `0x70009082f0` | `0x290` | 6 | rebuilds the arena_team player list and dumps its size and each player's team number | body read (batch main-030) |
| `0x7000908580` | `0x100` | 1 | writes mini_season team[index].name for a season record | body read (batch main-030) |
| `0x7000908680` | `0x100` | 1 | writes mini_season team[index].stadiumId for a season record | body read (batch main-030) |
| `0x7000908780` | `0x100` | 1 | writes mini_season team[index].teamPlayerId for a season record | body read (batch main-030) |
| `0x7000908880` | `0x6c0` | 1 | writes the WBC pool entry: wbc_pools[pool].team_index and its special_logo_id | body read (batch main-030) |
| `0x7000908f40` | `0x304` | 1 | builds the mini_season team record line: name, wins and games back with the game's colour markup | body read (batch main-030) |
| `0x7000909244` | `0x22c` | 5 | resolves a mini-season slate entry: away and home team ids for schedule day/game, used by 5 callers | body read (batch main-030) |
| `0x7000909470` | `0x29b4` | 2 | very large mini-season string builder: formats true/false and decimal values into the season blob... | body read (batch main-030) |
| `0x700090c5e0` | `0x1e0` | 1 | writes the mini_season results string for the season record (assign via `f_70015410b4`) | body read (batch main-030) |
| `0x700090c8fc` | `0x78` | 2 | reads the energy field and maps it (input 1..3) for the organization panel display | body read (batch main-030) |
| `0x700090d000` | `0x5ac` | 1 | builds the DiamondDynasty logo state: reads the +`0xcc0` logo object and sprintfs the LOGOLOGOLOGOL... | body read (batch main-030) |
| `0x700090d5ac` | `0x274` | 2 | copies the LOGOLOGOLOGOLOGO key text into the logo cache slot with snprintf and strncpy | body read (batch main-030) |
| `0x700090d820` | `0x438` | 3 | writes the async H2H pool block: player rank, pool_trophies/pool_max and the pool_refresh_time stamp | body read (batch main-030) |
| `0x700090de60` | `0x280` | 5 | button-click handler for the DiamondDynasty screen: reads the clicked view node and refreshes its... | body read (batch main-030) |
| `0x700090e0e0` | `0x1e4` | 2 | resolves a DiamondDynasty nav item (dd_Home, dd_Play, dd_Progress, dd_Collect) by strcmp on its name | body read (batch main-030) |
| `0x700090e2c4` | `0x13c` | 1 | starts DiamondDynasty logo creation: writes the LOGOLOGOLOGOLOGO key and checks the DDLogoCreated... | body read (batch main-030) |
| `0x700090e5c4` | `0xa8` | 1 | validates lineup players and logs the invalid-player message | body read (batch 076) |
| `0x700090efc0` | `0xb74` | 2 | difficulty/ratings scaler that logs its HIGHEST RATINGS messages as it moves between Allstar, vet... | body read (batch main-030) |
| `0x700090fbe0` | `0x160` | 2 | formats the pool refresh countdown from time() as hours and minutes | body read (batch main-030) |
| `0x700090fd40` | `0x950` | 2 | fills the opponent card of the H2H lobby: OPPONENT_ACCTID, OPPONENT_BG/ICON/RANK and the rank text | body read (batch main-030) |
| `0x7000910690` | `0x190` | 3 | creates the ASYNCMATCH opponent panel object, showing No Opponent when the account id is unset | body read (batch main-030) |
| `0x7000910820` | `0xd18` | 2 | fills the ARENA_PANELS roster rows: position, BADGE slots and the best player per row | body read (batch main-030) |
| `0x7000911538` | `0x164` | 18 | writes DD_LINEUP_DATA: the starters, bench and relief lists at +`0xe84` for one lineup slot | body read (batch main-030) |
| `0x700091169c` | `0x23c` | 1 | recomputes the pool refresh deadline from pool_refresh_secs after a match update notification | body read (batch main-030) |
| `0x70009118d8` | `0x418` | 2 | creates the ASYNCSERIES panel and writes the SERIES.NAME text from the +`0xa0` series object | body read (batch main-030) |
| `0x7000911cf0` | `0x750` | 8 | builds a player's fielding record: position, is_oop/is_2nd flags, throw_hand and fielding_ability | body read (batch main-030) |
| `0x7000912440` | `0x5e0` | 1 | builds the Battle Royale progress record: br_wins/br_losses, br_will_reward and the captains' pos... | body read (batch main-030) |
| `0x7000912c68` | 0xc | 0 | vtable slot 4: returns the DiamondDynasty key string that starts at this+`0xfa5` | body read (batch main-030) |
| `0x7000912c98` | 0xc | 0 | vtable slot 4 of `0x7002191390`: returns the DiamondDynasty key string at this+`0xfa5` | body read (batch main-030) |
| `0x7000913018` | `0x19c` | 1 | reads the current difficulty (DIFFMOD_OUT) into a small struct and applies it through the value s... | body read (batch main-030) |
| `0x700091468c` | `0x14` | 15 | `std::vector` at +`0x4c0` length check, then tail-call `f_70009146a0`; 15 callers | body read (batch main-030) |
| `0x700091482c` | `0x14` | 6 | `std::vector` at +`0x4c0` length check, then tail-call `f_7000914840`; 6 callers | body read (batch main-030) |
| `0x7000914840` | `0x14` | 2 | `std::vector` at +`0x4c0` length check, then tail-call `f_7000914854` (its destructor) | body read (batch main-030) |
| `0x7000914940` | `0x490` | 0 | hex-encodes state with the 0123456789abcdef table | body read (batch 076) |
| `0x7000914de8` | 0xc | 0 | vtable slot 5: returns the CChallengeModuleSetupVsCpuArena class-name string at this+`0x66e` | body read (batch main-030) |
| `0x7000914e10` | `0x24` | 0 | vtable slot 1 destructor stub of CChallengeStateInfoVsCPUArenaSetup: single `f_7001541118` call | body read (batch main-030) |
| `0x7000914e3c` | 0xc | 0 | vtable slot 3: returns the CChallengeStateInfoVsCPUArenaSetup class-name string at this+`0xa33` | body read (batch main-030) |
| `0x7000914e48` | `0x38` | 1 | sets vtable +`0xc8` then logs the arena sub-mode transition | body read (batch 076) |
| `0x700091558c` | `0x3a0` | 0 | switches the arena sub-mode to ARENAGAUNT (7) and builds the gauntlet module object | body read (batch main-030) |
| `0x700091592c` | `0x3a0` | 0 | switches the arena sub-mode to ARENAEVENT (10) and builds the event module object | body read (batch main-030) |
| `0x7000916030` | `0x38` | 1 | sets vtable +`0xf0` then logs the casual-coop sub-mode transition | body read (batch 076) |
| `0x7000916220` | `0x28` | 1 | sets vtable +`0xd60` then logs the sub-mode 3 transition | body read (batch 076) |
| `0x70009163b4` | `0x1d0` | 0 | clears the arena roster: resets the player maps and logs the free/owned player counts | body read (batch main-030) |
| `0x7000916590` | `0x170` | 3 | loads the item_archetype list (indices 1..`0x30`) into the card's archetype slots | body read (batch main-030) |
| `0x7000916700` | `0x200` | 4 | parses the item_equips list with atoi and installs the item's equip slots | body read (batch main-030) |
| `0x7000916900` | `0x260` | 3 | parses the item_perks list with atoi and fills the perk slots of the item card | body read (batch main-030) |
| `0x7000916b60` | `0x144` | 3 | reads a card's position and role, then forwards to the item_equips loader | body read (batch main-030) |
| `0x7000916d5c` | `0x224` | 0 | builds the arena team view: picks arena_team.view vs view_by_team from the +0x4 sub-mode and copi... | body read (batch main-030) |
| `0x7000916f80` | `0x120` | 0 | builds a squad request from the `"squad_type"`/`"team_id"`/`"custom_team_id"` keys via `f_70008c9dac` | body read (batch main-031) |
| `0x70009170a0` | `0x31c` | 0 | builds a matchmaking request from `"vs_type"`, "matchmaking" and `"tournament_team"` plus the team keys | body read (batch main-031) |
| `0x70009174e0` | `0x9c0` | 1 | applies the arena team's primary/secondary hue, saturation and brightness values to the team colours | body read (batch main-031) |
| `0x7000917ea0` | `0x3dc` | 1 | resolves each `"roster_player_id"` in `"arena_players"` and logs "WARNING id NOT FOUND!!!!" when an i... | body read (batch main-031) |
| `0x7000918294` | `0xfc` | 0 | mini-season stats view task: allocates a `0x20`-byte request and stores the "arena_mini_season.view... | body read (batch main-031) |
| `0x7000918390` | `0x33c` | 0 | builds the away/home squad stat blocks (`"stat_names"`, `"home_stats"`, `"away_stats"`) from the mini-s... | body read (batch main-031) |
| `0x7000918760` | `0x9c0` | 1 | parses the batting stat keys `"b_hr"`, `"b_double"`, `"b_triple"`, `"b_bb"`, `"b_hbp"`, `"b_sf"` into the sta... | body read (batch main-031) |
| `0x7000919134` | `0xf4` | 0 | loading-screen task: allocates a `0x20`-byte request and stores the "arena_squad.get_loading_screen... | body read (batch main-031) |
| `0x7000919228` | `0x358` | 0 | derives `"home_team_is_custom"`/`"away_team_is_custom"` from the home/away squad-type and team-id keys | body read (batch main-031) |
| `0x7000919614` | `0xec` | 0 | opponent-uniform view task: allocates a `0x20`-byte request and stores the "arena_team.view_uniform... | body read (batch main-031) |
| `0x7000919700` | `0x1e4` | 0 | reads the player's uniform colours (hue/saturation/brightness pairs) out of the "uniform_favorite... | body read (batch main-031) |
| `0x70009199fc` | `0x304` | 1 | decompresses an arena logo and logs "Decompression Complete. Before[%d] After[%d]" or the failure... | body read (batch main-031) |
| `0x7000919d00` | `0x94` | 1 | drives the DiamondDynasty sequence: transition then `f_7000907f10` | body read (batch 076) |
| `0x7000919f0c` | `0x114` | 0 | stadiums view task: checks the "DiamondDynasty" mode, then builds the "arena_buy_stadiums.unlocke... | body read (batch main-031) |
| `0x700091a020` | `0x14c` | 0 | adds the "stadium"/"stadiums" entries for the given `"player_id"` to the stadium request | body read (batch main-031) |
| `0x700091aee8` | `0x17c` | 0 | team-view task: picks the `"singles_mission.view_teams"` or `"raids.view_team"` key and fills the +0x... | body read (batch main-031) |
| `0x700091b064` | `0x17c` | 0 | collects `"team_ids"` into the raid request and stores `"raid_team_id"` | body read (batch main-031) |
| `0x700091b1e0` | `0x4ec` | 2 | fills an arena team record: "name", "abbreviation", "location", `"jersey_index"`, `"jersey_team_id"` | body read (batch main-031) |
| `0x700091ba3c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArenaFriend: tail-calls free | body read (batch main-031) |
| `0x700091ba40` | 0xc | 0 | returns the object's name pointer at `x0`+`0x344` ("CChallengeModuleSetupArenaFriend") | body read (batch main-031) |
| `0x700091ba4c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArenaGauntlet: tail-calls free | body read (batch main-031) |
| `0x700091ba50` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa28` ("CChallengeModuleSetupArenaGauntlet") | body read (batch main-031) |
| `0x700091ba5c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArenaEvent: tail-calls free | body read (batch main-031) |
| `0x700091ba60` | 0xc | 0 | returns the object's name pointer at `x0`+`0xbe8` ("CChallengeModuleSetupArenaEvent") | body read (batch main-031) |
| `0x700091ba6c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupRegular (table `0x70021961d0`): tail-calls free | body read (batch main-031) |
| `0x700091ba70` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa56` ("CChallengeModuleSetupRegular") | body read (batch main-031) |
| `0x700091ba7c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaClear: tail-calls free | body read (batch main-031) |
| `0x700091ba80` | 0xc | 0 | returns the object's name pointer at `x0`+`0x92f` ("CChallengeModuleArenaClear") | body read (batch main-031) |
| `0x700091ba8c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaOppUniform: tail-calls free | body read (batch main-031) |
| `0x700091ba90` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa73` ("CChallengeModuleArenaOppUniform") | body read (batch main-031) |
| `0x700091ba9c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaLogosSaveOpp: tail-calls free | body read (batch main-031) |
| `0x700091baa0` | 0xc | 0 | returns the object's name pointer at `x0`+`0xed2` ("CChallengeModuleArenaLogosSaveOpp") | body read (batch main-031) |
| `0x700091bab4` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaLogosSaveMine: tail-calls free | body read (batch main-031) |
| `0x700091bab8` | 0xc | 0 | returns the object's name pointer at `x0`+`0x94a` ("CChallengeModuleArenaLogosSaveMine") | body read (batch main-031) |
| `0x700091bacc` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaLogosSerialize: tail-calls free | body read (batch main-031) |
| `0x700091bad0` | 0xc | 0 | returns the object's name pointer at `x0`+`0x6d6` ("CChallengeModuleArenaLogosSerialize") | body read (batch main-031) |
| `0x700091bae4` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaSetupGameDB: tail-calls free | body read (batch main-031) |
| `0x700091baec` | 0xc | 0 | returns the object's name pointer at `x0`+`0xbce` ("CChallengeModuleArenaSetupGameDB") | body read (batch main-031) |
| `0x700091baf8` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaSetupGameDBSingles: tail-calls free | body read (batch main-031) |
| `0x700091bb00` | 0xc | 0 | returns the object's name pointer at `x0`+`0x369` ("CChallengeModuleArenaSetupGameDBSingles") | body read (batch main-031) |
| `0x700091bb0c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaSetupDefender: tail-calls free | body read (batch main-031) |
| `0x700091bb14` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa93` ("CChallengeModuleArenaSetupDefender") | body read (batch main-031) |
| `0x700091bb20` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaSetupControllers: tail-calls free | body read (batch main-031) |
| `0x700091bb28` | 0xc | 0 | returns the object's name pointer at `x0`+`0x8d0` ("CChallengeModuleArenaSetupControllers") | body read (batch main-031) |
| `0x700091bb34` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaChooseStarter: tail-calls free | body read (batch main-031) |
| `0x700091bb3c` | 0xc | 0 | returns the object's name pointer at `x0`+`0xb45` ("CChallengeModuleArenaChooseStarter") | body read (batch main-031) |
| `0x700091bb48` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleCheckRosters: tail-calls free | body read (batch main-031) |
| `0x700091bb50` | 0xc | 0 | returns the object's name pointer at `x0`+`0xff2` ("CChallengeModuleCheckRosters") | body read (batch main-031) |
| `0x700091bb5c` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleCheckTeam: tail-calls free | body read (batch main-031) |
| `0x700091bb64` | 0xc | 0 | returns the object's name pointer at `x0`+`0x70` ("CChallengeModuleCheckTeam") | body read (batch main-031) |
| `0x700091bb70` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArena: tail-calls free | body read (batch main-031) |
| `0x700091bb74` | 0xc | 0 | returns the object's name pointer at `x0`+0xf ("CChallengeModuleSetupArena") | body read (batch main-031) |
| `0x700091bb80` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArenaCoop: tail-calls free | body read (batch main-031) |
| `0x700091bb84` | 0xc | 0 | returns the object's name pointer at `x0`+`0x297` ("CChallengeModuleSetupArenaCoop") | body read (batch main-031) |
| `0x700091bb90` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupArenaKoth: tail-calls free | body read (batch main-031) |
| `0x700091bb94` | 0xc | 0 | returns the object's name pointer at `x0`+`0x26c` ("CChallengeModuleSetupArenaKoth") | body read (batch main-031) |
| `0x700091bba0` | 0xc | 0 | returns the object's name pointer at `x0`+`0xfb3` ("CChallengeModuleArenaTeamView") | body read (batch main-031) |
| `0x700091bbb4` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaMiniSeasonStatsView: tail-calls free | body read (batch main-031) |
| `0x700091bbb8` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa4b` ("CChallengeModuleArenaMiniSeasonStatsView") | body read (batch main-031) |
| `0x700091bbc4` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaLoadingScreen: tail-calls free | body read (batch main-031) |
| `0x700091bbc8` | 0xc | 0 | returns the object's name pointer at `x0`+`0x3f4` ("CChallengeModuleArenaLoadingScreen") | body read (batch main-031) |
| `0x700091bc1c` | 0xc | 0 | returns the object's name pointer at `x0`+`0x1c` ("CChallengeModuleArenaLogos") | body read (batch main-031) |
| `0x700091bc38` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleArenaStadiums: tail-calls free | body read (batch main-031) |
| `0x700091bc3c` | 0xc | 0 | returns the object's name pointer at `x0`+`0x595` ("CChallengeModuleArenaStadiums") | body read (batch main-031) |
| `0x700091bc48` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSinglesTeamView: tail-calls free | body read (batch main-031) |
| `0x700091bc4c` | 0xc | 0 | returns the object's name pointer at `x0`+`0xb68` ("CChallengeModuleSinglesTeamView") | body read (batch main-031) |
| `0x700091cc14` | `0x25c` | 0 | play-now setup: allocates an 8-byte task for the +`0x2b8` object and posts it via `f_70009321b0` | body read (batch main-031) |
| `0x700091ce84` | `0x214` | 0 | ranked play-now setup: builds the +`0x2b8` task and posts it via `f_70009321b0` | body read (batch main-031) |
| `0x700091d2f8` | `0xdc` | 0 | allocates the `0xb0`-byte `"playnow_game_options"` record and fills its defaults (`0xff` difficulty bytes) | body read (batch main-031) |
| `0x700091d470` | `0x6c4` | 0 | discover-match setup: allocates the `0xb0`-byte "playnow_game_options" record and fills "ARENA_PANE... | body read (batch main-031) |
| `0x700091db34` | `0x22c` | 0 | host/guest dispatch: logs "CHALLENGESYSTEM: I AM THE HOST" or "CHALLENGESYSTEM: THEY ARE THE HOST" | body read (batch main-031) |
| `0x700091e19c` | `0x2ac` | 0 | solo discover-match setup: allocates the `0xb0`-byte `"playnow_game_options"` record with `0xff` defaults | body read (batch main-031) |
| `0x700091f1c0` | `0xc4` | 0 | game-option view task: builds the `0x20`-byte request with the `"game_option.view"` key from the +0x7... | body read (batch main-031) |
| `0x700091f284` | `0x1e4` | 0 | serialises the game options: "game_type" set to "EXHIBITION" plus "hitting_difficulty"/"pitching_... | body read (batch main-031) |
| `0x700091f51c` | `0xd4` | 0 | mission view task: fills the request with the `"mission.view_client"` key and posts it | body read (batch main-031) |
| `0x700091f5f0` | `0xb0` | 0 | writes the "mission"/"missions" entries of the mission list at +`0x530` during serialisation | body read (batch main-031) |
| `0x7000920e00` | `0x13c` | 9 | copies the game_option.view string into the +`0x320` object | body read (batch 076) |
| `0x7000920f3c` | `0x2d4` | 1 | fetch-user-settings: strcmp's the `"game_option.view"` key against "ARENA"/`"CASUAL_COOP"` to pick th... | body read (batch main-031) |
| `0x7000921210` | `0x1154` | 0 | serialises the full options block: "game_type", "hitting_difficulty", "pitching_difficulty", "inn... | body read (batch main-031) |
| `0x7000922400` | `0x210` | 1 | parses the "Innings" option value: strcmp's the key and rebuilds the value string with memmove | body read (batch main-031) |
| `0x7000922a10` | `0x510` | 2 | builds and sends the peer sync packet: htons port, strncpy payload; logs "Sending sync up ready m... | body read (batch main-031) |
| `0x7000922f20` | `0x150` | 0 | peer-ready handler: when the +0xe flag is set it logs the peer-ready line and sends the message | body read (batch main-031) |
| `0x7000923474` | `0x18c` | 0 | casual co-op search: logs "CHALLENGESYSTEM: Searching for casual co-op matchmaking session" and s... | body read (batch main-031) |
| `0x7000923600` | `0x3a4` | 0 | challenge failure handler: picks the null-match-session or match-failure line and reports it | body read (batch main-031) |
| `0x70009239a4` | `0x218` | 1 | connects to the co-op matchmaking session at +`0x2f8` and starts the connect API `f_70009b6bb0` | body read (batch main-031) |
| `0x7000923bbc` | `0x6c` | 7 | counts the +`0x70` list and logs the co-op matchmaking session | body read (batch 076) |
| `0x7000923c28` | `0x2f4` | 2 | co-op session event: prints the session line with LOCKED/UNLOCKED and routes the player events | body read (batch main-031) |
| `0x7000923f1c` | `0xec` | 0 | connection-established callback: logs the line and forwards the peer id to `f_7000923c28` | body read (batch main-031) |
| `0x7000924008` | `0x38` | 0 | connection-failed callback: logs the failure line and sets the +`0x58` error flag | body read (batch main-031) |
| `0x7000924040` | `0x2c0` | 0 | player add/remove hook: prints the co-op player line with "ADDED" or "REMOVED" and updates the ro... | body read (batch main-031) |
| `0x7000924650` | `0x440` | 1 | per-player input event: logs the processing line and rejects players that are not valid | body read (batch main-031) |
| `0x7000924a90` | `0x124` | 1 | invalid-player handler: logs "CHALLENGESYSTEM: Match player %u is not valid!" and removes the player | body read (batch main-031) |
| `0x7000924bb4` | `0x334` | 0 | casual co-op setup: builds the +`0x2b8` task and posts it via `f_70009321b0` with "EXHIBITION" | body read (batch main-031) |
| `0x70009250a4` | `0x164` | 0 | match-ready handler: logs "CHALLENGESYSTEM: MATCH IS READY" and starts the match | body read (batch main-031) |
| `0x700092533c` | `0x1dc` | 0 | spawns work on a new `nn::os` thread | body read (batch 076) |
| `0x70009262a8` | `0x30` | 0 | party-match-finished: looks up the "CoOpLobby" service via `f_7000b70898` and calls `f_7000b72510` | body read (batch main-031) |
| `0x70009262d8` | `0x2e8` | 0 | party-match setup: builds the +`0x2b8` task and posts it via `f_70009321b0` with `"CASUAL_COOP"` | body read (batch main-031) |
| `0x70009265c0` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupRegular (table `0x70021970c0`): tail-calls free | body read (batch main-031) |
| `0x70009265c4` | 0xc | 0 | returns the object's name pointer at `x0`+`0xa56` ("CChallengeModuleSetupRegular") | body read (batch main-031) |
| `0x70009265d0` | 0x4 | 0 | deleting-destructor slot 1 of CChallengeModuleSetupPlayNow: tail-calls free | body read (batch main-031) |
| `0x70009265d4` | 0xc | 0 | module-name getter: returns this+`0xa78`, the "CChallengeModuleSetupPlayNow" name | body read (batch main-032) |
| `0x70009265e0` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) to release the object, nothing else | body read (batch main-032) |
| `0x70009265e4` | 0xc | 0 | module-name getter: returns this+`0xa56`, the "CChallengeModuleSetupRegular" name | body read (batch main-032) |
| `0x70009265f0` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the WaitFaceScans module object | body read (batch main-032) |
| `0x70009265f8` | 0xc | 0 | module-name getter: returns this+`0xe12`, the "CChallengeModuleWaitFaceScans" name | body read (batch main-032) |
| `0x7000926618` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the UserSettings module | body read (batch main-032) |
| `0x700092661c` | 0xc | 0 | module-name getter: returns this+`0xe92`, the "CChallengeModuleUserSettings" name | body read (batch main-032) |
| `0x7000926628` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the AudioUnlockables module | body read (batch main-032) |
| `0x700092662c` | 0xc | 0 | module-name getter: returns this+`0xac2`, the "CChallengeModuleAudioUnlockables" name | body read (batch main-032) |
| `0x7000926638` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the DefaultOrFavoriteTeamSet module | body read (batch main-032) |
| `0x7000926640` | 0xc | 0 | module-name getter: returns this+`0xa89`, the "CChallengeModuleDefaultOrFavoriteTeamSet" name | body read (batch main-032) |
| `0x700092664c` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the SetupGameDB module | body read (batch main-032) |
| `0x7000926654` | 0xc | 0 | module-name getter: returns this+`0x4e8`, the "CChallengeModuleSetupGameDB" name | body read (batch main-032) |
| `0x7000926660` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the Start module | body read (batch main-032) |
| `0x7000926664` | 0xc | 0 | module-name getter: returns this+`0x9c2`, the "CChallengeModuleStart" name | body read (batch main-032) |
| `0x7000926670` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the StartCoop module | body read (batch main-032) |
| `0x7000926674` | 0xc | 0 | module-name getter: returns this+`0x5f7`, the "CChallengeModuleStartCoop" name | body read (batch main-032) |
| `0x7000926680` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the StartSharedSpace module | body read (batch main-032) |
| `0x7000926684` | 0xc | 0 | module-name getter: returns this+`0xef4`, the "CChallengeModuleStartSharedSpace" name | body read (batch main-032) |
| `0x7000926690` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the DownloadRoster module | body read (batch main-032) |
| `0x7000926698` | 0xc | 0 | module-name getter: returns this+`0xfdb`, the "CChallengeModuleDownloadRoster" name | body read (batch main-032) |
| `0x70009266a4` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the MaintanenceWarning module | body read (batch main-032) |
| `0x70009266a8` | 0xc | 0 | module-name getter: returns this+`0xeaf`, the "CChallengeModuleMaintanenceWarning" name | body read (batch main-032) |
| `0x70009266b4` | `0xd4` | 0 | constructor: installs vtables at +0x0 (`x8`+`0x410`) and +`0x48` (`x9`+`0x358`) and runs 5 virtual base con... | body read (batch main-032) |
| `0x7000926788` | `0xcc` | 0 | slot 1 of the SetupCasualCoop vtable: reinstalls the +0x0/+`0x48` vtables, 5 virtual calls, then ta... | body read (batch main-032) |
| `0x7000926854` | 0xc | 0 | module-name getter: returns this+`0xbf8`, the "CChallengeModuleSetupCasualCoop" name | body read (batch main-032) |
| `0x7000926860` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the RequestSharedSpace module | body read (batch main-032) |
| `0x7000926864` | 0xc | 0 | module-name getter: returns this+`0x979`, the "CChallengeModuleRequestSharedSpace" name | body read (batch main-032) |
| `0x7000926870` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the CrossPlayWarning module | body read (batch main-032) |
| `0x7000926874` | 0xc | 0 | module-name getter: returns this+`0x7a`, the "CChallengeModuleCrossPlayWarning" name | body read (batch main-032) |
| `0x7000926880` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the PartyMatchFinished module | body read (batch main-032) |
| `0x7000926884` | 0xc | 0 | module-name getter: returns this+`0x3ac`, the "CChallengeModulePartyMatchFinished" name | body read (batch main-032) |
| `0x7000926890` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the SetupPartyMatch module | body read (batch main-032) |
| `0x7000926894` | 0xc | 0 | module-name getter: returns this+`0xff9`, the "CChallengeModuleSetupPartyMatch" name | body read (batch main-032) |
| `0x70009268a0` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the SetupPlayNowRanked module | body read (batch main-032) |
| `0x70009268a4` | 0xc | 0 | module-name getter: returns this+`0xc18`, the "CChallengeModuleSetupPlayNowRanked" name | body read (batch main-032) |
| `0x70009268c0` | 0xc | 0 | module-name getter: returns this+`0xc10`, the "CChallengeModuleDiscoverMatch" name | body read (batch main-032) |
| `0x70009268cc` | 0xc | 0 | module-name getter: returns this+`0x3cf`, the "CChallengeModuleDiscoverSoloMatch" name | body read (batch main-032) |
| `0x7000926900` | 0xc | 0 | module-name getter: returns this+`0x96c`, the "CChallengeModuleJoinMatch" name | body read (batch main-032) |
| `0x7000926914` | 0xc | 0 | module-name getter: returns this+`0x9b`, the "CChallengeModuleJoinSoloMatch" name | body read (batch main-032) |
| `0x7000926920` | 0xc | 0 | module-name getter: returns this+`0x986`, the "CChallengeModuleInitStadium" name | body read (batch main-032) |
| `0x7000926940` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the NegotiateSettings module | body read (batch main-032) |
| `0x7000926944` | 0xc | 0 | module-name getter: returns this+`0x8f6`, the "CChallengeModuleNegotiateSettings" name | body read (batch main-032) |
| `0x7000926950` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the FetchMissions module | body read (batch main-032) |
| `0x7000926954` | 0xc | 0 | module-name getter: returns this+`0x3f1`, the "CChallengeModuleFetchMissions" name | body read (batch main-032) |
| `0x7000926960` | 0x4 | 0 | vtable slot 1 delete stub: tails `f_70005b19d0` (free) for the PlayType module | body read (batch main-032) |
| `0x7000926964` | 0xc | 0 | module-name getter: returns this+`0x637`, the "CChallengeModulePlayType" name | body read (batch main-032) |
| `0x7000926a1c` | 0xc | 0 | module-name getter: returns this+`0x4a4`, the "CChallengeModuleFetchUserSettings" name | body read (batch main-032) |
| `0x7000926a28` | 0xc | 0 | module-name getter: returns this+`0x504`, the "CChallengeModuleSyncUp" name | body read (batch main-032) |
| `0x7000926a54` | 0xc | 0 | module-name getter: returns this+`0xbc2`, the "CChallengeModuleDiscoverCoopMatch" name | body read (batch main-032) |
| `0x7000926a7c` | 0xc | 0 | module-name getter: returns this+`0x3f4`, the "CChallengeModuleDiscoverSharedSpaceMatch" name | body read (batch main-032) |
| `0x7000926a88` | 0xc | 0 | module-name getter: returns this+`0xe30`, the "CChallengeModulePartySync" name | body read (batch main-032) |
| `0x7000926b54` | `0x2c` | 0 | destructor wrapper: runs `f_7000926bc0` (vtable +`0x200`) then frees the +`0x18` member | body read (batch main-032) |
| `0x7000926b88` | `0x2c` | 0 | destructor wrapper: runs `f_7000926bc0` then frees the +`0x18` member (second small vtable) | body read (batch main-032) |
| `0x7000926cd4` | `0x2c` | 0 | destructor wrapper: runs `f_7000926bc0` then frees the +`0x18` member (third copy of the cleanup) | body read (batch main-032) |
| `0x700092703c` | `0x14` | 2 | libstdc++ `std::vector` range-check path for the +`0x4c0` member: reports a length_error then tails f... | body read (batch main-032) |
| `0x7000927050` | `0x20` | 3 | libstdc++ `std::vector` length_error path for the +`0x4c0` member; builds the message then traps | body read (batch main-032) |
| `0x7000927fd0` | `0x14` | 1 | libstdc++ `std::vector` range-check path for the +`0x4c0` member: reports the length_error then tails... | body read (batch main-032) |
| `0x70009287e8` | `0x87c` | 1 | challenge-list insert: logs "CHALLENGESYSTEM: Adding %s to challenge list" and builds and stores... | body read (batch main-032) |
| `0x700092a5f4` | 0x8 | 1 | passes this+`0x48` as the record to `f_700092a5fc`, the new-challenge handler | body read (batch main-032) |
| `0x700092a5fc` | `0x824` | 1 | handles a received challenge: logs "CHALLENGESYSTEM: New Challenge Received [ID:%u] [NAME:%s]", r... | body read (batch main-032) |
| `0x700092b004` | `0x58` | 1 | chat send: sets +`0x41` and sends message type 6 | body read (batch 076) |
| `0x700092b05c` | `0x120` | 1 | sends the queued chat message, comparing +`0x10` and +`0x38` | body read (batch 076) |
| `0x700092b17c` | `0x44` | 1 | chat send type 2: clears +`0x41` and sends via +`0x38` | body read (batch 076) |
| `0x700092b3fc` | `0x9c` | 1 | chat send type 3 with the argument from +`0x38` | body read (batch 076) |
| `0x700092b624` | `0x43c` | 2 | sets the MLBNet player and opponent ids: logs "CHALLENGESYSTEM: MLBNET SET MYID[%d] OPPID[%d]" an... | body read (batch main-032) |
| `0x700092bc30` | `0x5c` | 6 | chat send type 1 through the +`0x38` object | body read (batch 076) |
| `0x700092c12c` | `0x2c` | 0 | destructor wrapper: runs `f_700092c010` (vtable +`0x500`) then frees the +`0x18` member | body read (batch main-032) |
| `0x700092c268` | `0x1e8` | 7 | maps the invite type byte at +`0x26` (0..13) to a 4-byte kind tag by jump table; default writes 0x6... | body read (batch main-032) |
| `0x700092c450` | `0x170` | 3 | copies the 22-byte invite label for the +`0x26` type (5..13) by jump table: "League Invite", "Co-op... | body read (batch main-032) |
| `0x700092c5c0` | `0x560` | 3 | builds the invite body sentence from the +`0x26` type: "would like to play a co-op game with you."... | body read (batch main-032) |
| `0x700092d7c0` | `0x8f8` | 3 | fills the play-now matchmaking option set (options[hitting_difficulty] ... options[quick_counts])... | body read (batch main-032) |
| `0x700092e0b8` | `0x10` | 4 | tail thunk into `f_700153ac00` with this+`0x40` and this+`0x58` (the "XBLWEB" service helper) | body read (batch main-032) |
| `0x700092e230` | 0x4 | 1 | slot 0 deleting destructor: tails `f_700092c010` (vtable +`0x500` destructor) | body read (batch main-032) |
| `0x700092e234` | `0x2c` | 0 | destructor wrapper: calls `f_700092e230` (which tails `f_700092c010`) and frees the +`0x18` member | body read (batch main-032) |
| `0x700092e470` | `0x9c0` | 0 | formats one game-option row: composes the label from "Game Tips", "Tutorial Tips", "Game Mode", "... | body read (batch main-032) |
| `0x700092ee30` | `0x350` | 1 | reads a game_option record and resolves its display_name/value pair for the Presentation Mode row | body read (batch main-032) |
| `0x700092f180` | `0xd0` | 4 | converts an option's enum/int value: warns "We have a Option that's not an Enum or Int" and guard... | body read (batch main-032) |
| `0x700092fd50` | `0x2c` | 0 | destructor wrapper: runs `f_700092fd3c` (vtable +`0xc80`, then `f_700092c010`) and frees the +`0x18` member | body read (batch main-032) |
| `0x7000930444` | `0xaa8` | 0 | builds the ranked game's key/value payload: league_id, is_ranked true/false, opponent_name and es... | body read (batch main-032) |
| `0x700093117c` | `0x2c` | 0 | destructor wrapper: runs `f_70009310d4` (vtable +`0x4f8`, releases +`0x198`) and frees the +`0x18` member | body read (batch main-032) |
| `0x70009311a8` | `0xcc` | 2 | builds the `"raid_"` key from this+`0x130` and copies the 16-byte id at `x1`+0x8 into +`0x138` | body read (batch main-032) |
| `0x7000931db0` | `0x27c` | 1 | CChallengeSystem::DoProcessState worker: times out, errors or advances to the next challenge module | body read (batch main-032) |
| `0x7000932354` | `0x14` | 1 | libstdc++ `std::vector` range-check path for the +`0x4c0` member: reports the length_error then tails... | body read (batch main-032) |
| `0x7000932968` | `0x54` | 0 | league team-setup step: takes the manager's +`0x350` object, calls `f_700076cb60` with its +`0x10` fiel... | body read (batch main-032) |
| `0x70009329bc` | `0x80` | 0 | league clear step: checks the manager's +`0x290` then resets the league data through `f_70009373a8` a... | body read (batch main-032) |
| `0x7000932a58` | `0xd8` | 0 | publishes the league.game_details challenge message: gets the packet object and writes its fixed... | body read (batch main-032) |
| `0x7000932b30` | `0x334` | 0 | fills the league game key set (league_id, mlb_team_id_home/away, total_games) to set the mode up... | body read (batch main-032) |
| `0x7000932f94` | `0xcc` | 0 | publishes the league.team_view challenge message with a `0x20`-byte fixed field | body read (batch main-032) |
| `0x7000933060` | `0x164` | 0 | builds the league team/player key set: league_id, mlb_team_id, league_team, player_id | body read (batch main-032) |
| `0x7000933388` | `0xd8` | 0 | builds the league.sliders_view request object and stores it at +`0x18` of the module at `x20` | body read (batch main-033) |
| `0x7000933460` | `0x168` | 0 | fills a league slider payload: league_id plus league_slider/data JSON keys into the request | body read (batch main-033) |
| `0x7000933674` | `0x130` | 0 | setup-game query: compares the league state at +`0x6c0` with 2 and returns 2 | body read (batch main-033) |
| `0x70009337a4` | 0x4 | 0 | deleting destructor: tail-calls free on the object | body read (batch main-033) |
| `0x70009337a8` | 0xc | 0 | returns `x0 + 0x9dc`, the name-string slot for CChallengeModuleSetupLeague | body read (batch main-033) |
| `0x70009337b4` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupLeagueAI vtable slot 1) | body read (batch main-033) |
| `0x70009337b8` | 0xc | 0 | returns `x0 + 0x104`, the name slot for CChallengeModuleSetupLeagueAI | body read (batch main-033) |
| `0x70009337c4` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueTeamSetup vtable slot 1) | body read (batch main-033) |
| `0x70009337cc` | 0xc | 0 | returns `x0 + 0x9b3`, the name slot for CChallengeModuleLeagueTeamSetup | body read (batch main-033) |
| `0x70009337d8` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueClear vtable slot 1) | body read (batch main-033) |
| `0x70009337dc` | 0xc | 0 | returns `x0 + 0xb71`, the name slot for CChallengeModuleLeagueClear | body read (batch main-033) |
| `0x70009337e8` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueSetupGameDB vtable slot 1) | body read (batch main-033) |
| `0x70009337f0` | 0xc | 0 | returns `x0 + 0x9fa`, the name slot for CChallengeModuleLeagueSetupGameDB | body read (batch main-033) |
| `0x70009337fc` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueGameDetails slot 1) | body read (batch main-033) |
| `0x7000933800` | 0xc | 0 | returns `x0 + 0x43b`, the name slot for CChallengeModuleLeagueGameDetails | body read (batch main-033) |
| `0x700093380c` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueTeam vtable slot 1) | body read (batch main-033) |
| `0x7000933810` | 0xc | 0 | returns `x0 + 0x117`, the name slot for CChallengeModuleLeagueTeam | body read (batch main-033) |
| `0x700093381c` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleLeagueSlider vtable slot 1) | body read (batch main-033) |
| `0x7000933820` | 0xc | 0 | returns `x0 + 0x9f8`, the name slot for CChallengeModuleLeagueSlider | body read (batch main-033) |
| `0x7000933a98` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleWaitForInvite vtable slot 1) | body read (batch main-033) |
| `0x7000933aa0` | 0xc | 0 | returns `x0 + 0xc2e`, the name slot for CChallengeModuleWaitForInvite | body read (batch main-033) |
| `0x7000933aec` | `0xd0` | 0 | builds the league.settings_view object: a `0x28`-byte value on the stack, stored at `x20`+`0x18` | body read (batch main-033) |
| `0x7000933bbc` | `0x120` | 0 | assembles the league_settings/game_settings request: league_id, setting, name, broadcast_views | body read (batch main-033) |
| `0x7000933cdc` | `0xf4` | 0 | logs whether the league game is ranked, choosing the RANKED or NOT RANKED message | body read (batch main-033) |
| `0x7000933dd0` | `0x504` | 1 | applies league setting entries by name: innings, batting_difficulty, pitching_difficulty via strc... | body read (batch main-033) |
| `0x70009342d4` | 0x4 | 0 | deleting destructor, tail free (CLeagueOptionsModule vtable slot 1) | body read (batch main-033) |
| `0x70009342d8` | 0xc | 0 | returns `x0 + 0xf46`, the name slot for CLeagueOptionsModule | body read (batch main-033) |
| `0x70009343c0` | `0x30` | 0 | virtual destructor: calls `f_70009343bc` then free | body read (batch 077) |
| `0x70009343f0` | `0x190` | 1 | applies one exhibition game-room setting option and logs its type index; 129 lines | body read (batch main-033) |
| `0x70009346e4` | 0xc | 0 | returns `x0 + 0xb9b`, the name slot for CExhibitionOptionsModule | body read (batch main-033) |
| `0x7000934750` | 0x8 | 1 | sets the +`0x38` rotation field from `x1` (pitcher rotation slot) | body read (batch main-033) |
| `0x7000934758` | 0x8 | 3 | getter: returns the +`0x38` field, read by the NUM STARTERS/CLOSERS/RELIEVERS report | body read (batch main-033) |
| `0x70009358dc` | 0xc | 0 | returns the Head2Head_MatchFailed label at +`0x3d5` and hands it to the focus setter `f_7000a8e3ec` | body read (batch main-033) |
| `0x70009358e8` | `0x98` | 0 | head-to-head result callback: resolves the match and calls the DiamondDynasty focus path with Mat... | body read (batch main-033) |
| `0x7000935980` | `0x104` | 1 | logs "Async matchmaking completed with match %s - %s" and stores the match state byte at +`0x19` | body read (batch main-033) |
| `0x7000935a8c` | `0x30` | 0 | formats an "Async match progress update (%d, %d) - %s" line from bytes +`0x20`/+`0x21`, log type 0xc | body read (batch main-033) |
| `0x7000935abc` | `0x30` | 0 | same progress-update log formatter (log type 0xc) on the second vtable, slot 3 of `0x70021983a8` | body read (batch main-033) |
| `0x7000935cac` | `0x220` | 1 | joins an async match: sets +`0x28` = 2 and logs "Joining async match %s session %s" or the failure... | body read (batch main-033) |
| `0x7000935ee0` | `0x174` | 1 | logs 'Joining solo game session' and builds join request | body read (batch 077) |
| `0x7000936054` | `0x138` | 1 | starts a solo game session and logs "Joining solo game session %s" | body read (batch main-033) |
| `0x70009361e8` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupAsyncMatch vtable slot 1) | body read (batch main-033) |
| `0x70009361ec` | 0xc | 0 | returns `x0 + 0xc3e`, the name slot for CChallengeModuleSetupAsyncMatch | body read (batch main-033) |
| `0x70009361f8` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupAsyncOnboardingMatch slot 1) | body read (batch main-033) |
| `0x70009361fc` | 0xc | 0 | returns `x0 + 0x57a`, the name slot for CChallengeModuleSetupAsyncOnboardingMatch | body read (batch main-033) |
| `0x7000936208` | 0x4 | 0 | deleting destructor, tail free (SetupAsyncOnboardingCardgameMatch slot 1) | body read (batch main-033) |
| `0x700093620c` | 0xc | 0 | returns `x0 + 0x69c`, the name slot for CChallengeModuleSetupAsyncOnboardingCardgameMatch | body read (batch main-033) |
| `0x7000936218` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupAsyncUnrankedMatch slot 1) | body read (batch main-033) |
| `0x700093621c` | 0xc | 0 | returns `x0 + 0x84b`, the name slot for CChallengeModuleSetupAsyncUnrankedMatch | body read (batch main-033) |
| `0x7000936228` | 0x4 | 0 | deleting destructor, tail free (SetupAsyncRankedCardgameMatch slot 1) | body read (batch main-033) |
| `0x700093622c` | 0xc | 0 | returns `x0 + 0x5a4`, the name slot for CChallengeModuleSetupAsyncRankedCardgameMatch | body read (batch main-033) |
| `0x7000936238` | 0x4 | 0 | deleting destructor, tail free (SetupAsyncUnrankedCardgameMatch slot 1) | body read (batch main-033) |
| `0x700093623c` | 0xc | 0 | returns `x0 + 0xadf`, the name slot for CChallengeModuleSetupAsyncUnrankedCardgameMatch | body read (batch main-033) |
| `0x7000936248` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupAsyncDebugMatch slot 1) | body read (batch main-033) |
| `0x700093624c` | 0xc | 0 | returns `x0 + 0xe4`, the name slot for CChallengeModuleSetupAsyncDebugMatch | body read (batch main-033) |
| `0x700093626c` | 0x4 | 0 | deleting destructor, tail free (CChallengeModuleSetupAsyncJoin vtable slot 1) | body read (batch main-033) |
| `0x7000936270` | 0xc | 0 | returns `x0 + 0xc4c`, the name slot for CChallengeModuleSetupAsyncJoin | body read (batch main-033) |
| `0x70009362e0` | `0x6c` | 0 | virtual destructor: calls `f_70008f5de8` then free | body read (batch 077) |
| `0x700093634c` | 0xc | 0 | returns `x0 + 0xb0f`, the name slot for CChallengeModuleSetupSoloGameJoin | body read (batch main-033) |
| `0x7000936358` | 0xc | 0 | returns `x0 + 0x873`, the name slot for CChallengeModuleDiscoverAsyncMatch | body read (batch main-033) |
| `0x7000936370` | 0xc | 0 | returns `x0 + 0x64f`, the name slot for CChallengeModuleJoinAsyncMatch | body read (batch main-033) |
| `0x70009363e8` | `0x6c` | 0 | virtual destructor: clears +`0xff0` pointer, frees object | body read (batch 077) |
| `0x7000936454` | 0xc | 0 | returns `x0 + 0x59`, the name slot for CChallengeModuleJoinSoloGame | body read (batch main-033) |
| `0x7000936460` | `0x10` | 0 | tail-calls the roster team-name UI filler `0x7000936470` (RSTICK_TEAM_NAME) | body read (batch main-033) |
| `0x7000936470` | `0x134` | 1 | fills a roster row: team name at +`0xc5e` plus RSTICK_TEAM_LOGO, MUGSHOT and PLAYER_MODEL pointers | body read (batch main-033) |
| `0x70009365a4` | `0xa0` | 0 | checks `x2`, calls free-agent round helper `f_70008ec97c` | body read (batch 077) |
| `0x7000936644` | `0x68` | 0 | builds a league_player_id lookup from the +`0x740` player id and the appearance_names map | body read (batch main-033) |
| `0x70009366ac` | `0x48` | 0 | logs "Exiting League Office and resetting ID", clears the league id at +`0x690` and resets the leag... | body read (batch main-033) |
| `0x70009367e4` | `0x3c` | 0 | loads `stats.bin` via `f_70009a34ac` then runs league reset | body read (batch 077) |
| `0x7000936820` | `0x390` | 0 | iterates players, builds '%s%d/player.xml' paths | body read (batch 077) |
| `0x7000936c4c` | `0x24` | 0 | virtual destructor: calls `f_7000936bec` then free | body read (batch 077) |
| `0x7000936c70` | `0x300` | 0 | starts the league mug download pass over the player list and trims it when it grows too large | body read (batch main-033) |
| `0x7000936f70` | `0x190` | 1 | drops the last player id from the mug download list when it overflows, keyed on +`0x740` | body read (batch main-033) |
| `0x7000937100` | `0x190` | 1 | same overflow trim for the coach mug list, keyed on +`0x790` | body read (batch main-033) |
| `0x7000937290` | `0xa8` | 0 | switches the online mode to 2 and logs the switch through `f_70008e42f0` | body read (batch main-033) |
| `0x7000937338` | `0x70` | 0 | walks the +`0x98` child list and switches each node's online mode, logging each change | body read (batch main-033) |
| `0x70009373a8` | `0x68` | 23 | mode query (23 callers): returns the "Leagues" label at +`0x3ad` when `f_7001824b74`(`0x13`) & `0xff` equ... | body read (batch main-033) |
| `0x70009376e0` | `0x6b0` | 2 | reads a league player's position, sec_positions, is_oop, throw_hand and fielding_ability from the... | body read (batch main-033) |
| `0x7000937d90` | `0x6a4` | 2 | builds league invite records from the league_invites JSON: sender and commissioner platform ids | body read (batch main-033) |
| `0x7000938434` | `0xd0` | 1 | compares range +0x8, memmoves, builds 'Leagues' string | body read (batch 077) |
| `0x7000938504` | 0xc | 1 | returns the "Leagues" label pointer at +`0x3ad` (slot 4 of the mode class) | body read (batch main-033) |
| `0x7000938534` | 0x4 | 0 | deleting destructor for the basic_string-like class: tail-calls free | body read (batch main-033) |
| `0x7000938538` | `0x248` | 0 | string append at a position: capacity check at +`0x18`, then strlen and memmove into the buffer | body read (batch main-033) |
| `0x7000938780` | `0x160` | 1 | second half of the string copy: strlen/memmove plus the +`0x18` length update; called from `0x700093`... | body read (batch main-033) |
| `0x70009389b4` | 0x4 | 0 | deleting destructor for the `0x7002198a80` container class: tail free | body read (batch main-033) |
| `0x7000938ae4` | 0x4 | 0 | deleting destructor for the `0x7002198ae8` container class: tail free | body read (batch main-033) |
| `0x70009392d8` | `0x60` | 1 | handles platform session left: `f_7000939338`, `f_700093d7ec` | body read (batch 077) |
| `0x7000939338` | `0x424` | 1 | party state machine: switches on the state at +`0x58` (0..`0x11`) and drives ChangeState/StartCreate/... | body read (batch main-033) |
| `0x70009397ac` | `0x84` | 1 | party transition kNoParty -> kCreateParty, logging the ChangeState line | body read (batch main-033) |
| `0x7000939830` | `0x74` | 1 | sets the party state at +`0x58` and logs the transition using the name table at +`0xe38` | body read (batch main-033) |
| `0x70009398a4` | `0xa8` | 1 | party transition kNoParty -> kJoinParty, carrying the join request arguments | body read (batch main-033) |
| `0x7000939a5c` | `0x150` | 4 | leaves the party: clears +`0x4c`, tears down +`0x80` and moves to kLeaveParty | body read (batch main-033) |
| `0x7000939e10` | `0x148` | 1 | connects the conductor client and logs the server address and port | body read (batch main-033) |
| `0x7000939f58` | `0x184` | 1 | party timeout handler: compares the timer at +`0x50` + `0x7530` and moves the state to kPartyError | body read (batch main-033) |
| `0x700093a0dc` | `0x2ac` | 1 | creates the platform party: logs StartCreate and the platform name | body read (batch main-033) |
| `0x700093a388` | `0x2b0` | 1 | id +`0x48` lookup then hex-format via `f_7001538a18` | body read (batch 077) |
| `0x700093a638` | `0x1fc` | 1 | id +`0x48` lookup, hex-format via `f_7001538a18` | body read (batch 077) |
| `0x700093a834` | `0x30c` | 1 | joins a platform party: logs StartJoin with the party and platform names | body read (batch main-033) |
| `0x700093ac10` | `0x48c` | 1 | migrates to another party: logs StartMigrate with the party and platform names | body read (batch main-033) |
| `0x700093b09c` | `0xe4` | 0 | connects the party socket at +`0x98` for kConnectParty, falling back to kPartyError | body read (batch main-033) |
| `0x700093b1a8` | `0x190` | 0 | platform party-connect callback: logs the success line and moves to kInParty from states 0xe or 5 | body read (batch main-033) |
| `0x700093b338` | `0x74` | 0 | logs a party error message and stores the new state at +`0x58` | body read (batch main-033) |
| `0x700093b498` | `0x8c` | 0 | logs the current party state name from the +`0xe38` table and stores the new state | body read (batch main-033) |
| `0x700093b54c` | `0xc8` | 0 | frees list at +`0x60` after clearing vtable pointer | body read (batch 077) |
| `0x700093b614` | `0x8c` | 0 | second copy of the state-name logging and store, on the kInParty path | body read (batch main-033) |
| `0x700093b6a0` | `0x84` | 0 | handles the platform session leaving: moves to kLeftPlatformSession and records the +`0x190` value | body read (batch main-033) |
| `0x700093b8fc` | `0x58` | 3 | recursively frees binary tree nodes and their payloads | body read (batch 077) |
| `0x700093c308` | `0x38` | 0 | scoped-lock helper: runs the class lock `f_700093c0e0`, then the atomic release `f_7001541118` on the... | body read (batch main-034) |
| `0x700093c340` | `0x118` | 1 | party-manager StartCreate handler: stores `x1`'s +0x8 pair into this+`0x40` and continues into f_7000... | body read (batch main-034) |
| `0x700093ca70` | `0xb4` | 0 | party-session handler: compares the session id at +`0x150` and logs the olClient-failure disconnect... | body read (batch main-034) |
| `0x700093cb24` | `0x2e4` | 0 | party-state callback: logs the party as open or closed via "[CPartySession] Party is now %s" and... | body read (batch main-034) |
| `0x700093ce08` | `0x238` | 1 | party session request: takes the +`0x100` lock and sends the session request, logging "[CPartySessi... | body read (batch main-034) |
| `0x700093d1ac` | `0x144` | 1 | party creation result: copies the new party id into +`0x108` and logs success or "Party creation fa... | body read (batch main-034) |
| `0x700093d2f0` | `0x1b0` | 1 | party join result: reports the joined party id on success or the failure code with "Party join fa... | body read (batch main-034) |
| `0x700093d4a0` | `0x284` | 1 | party member change: removes voice chat member via `f_70018cc528` | body read (batch 077) |
| `0x700093d7ec` | `0x130` | 1 | session-timeout handler: marks the party disconnected when no session arrived, after the TLS-chan... | body read (batch main-034) |
| `0x700093dcdc` | `0x44` | 0 | destructor: installs vtable +`0xa98`, destroys the member at +0x8 through its virtual slot, then fr... | body read (batch main-034) |
| `0x700093dd20` | `0x44` | 0 | destructor twin: installs vtable +`0xa98`, virtual-destroys the +0x8 member and tail-calls free() | body read (batch main-034) |
| `0x700093dd64` | `0x44` | 0 | destructor: sets vtable +`0xa90`, runs the +0x8 member's virtual destructor, then free() | body read (batch main-034) |
| `0x700093dda8` | `0x48` | 0 | destructor with a trap site: vtable +`0xa90`, virtual destroy of +0x8, tail free() | body read (batch main-034) |
| `0x700093df94` | `0x1c` | 1 | vector length_error throw: offsets `x0` by `0x4c0` and calls `f_700000e650` | body read (batch main-034) |
| `0x700093e488` | `0x14` | 4 | vector length_error throw used by four callers: +`0x4c0` then `f_700000e650`, tail into `f_700093e49c` | body read (batch main-034) |
| `0x700093eaa8` | `0x2c` | 0 | CNetSoloGame slot 1: locks the +`0x10` node with `f_700093e6e0` and then calls `f_7001541118` | body read (batch main-034) |
| `0x700093eae4` | `0x158` | 1 | random-pool seeding: logs "RANDOM POOL SEEDS %lx %lx" and copies the seed state from `x0`+`0x10` into... | body read (batch main-034) |
| `0x700093ed1c` | `0xe4` | 1 | second random-pool seed site: stores the 16-byte seed pair at +`0x190` under the olAtomic lock f_70... | body read (batch main-034) |
| `0x700093f730` | `0x100` | 2 | locks +`0x10` and lazily initializes statics via guarded init | body read (batch 077) |
| `0x700093f830` | `0xf8` | 2 | locks +`0x10`, guarded static init, fills array +`0x238` | body read (batch 077) |
| `0x700093f928` | `0x60` | 0 | CNetSoloGame: logs the async match-join progress on channel 0xc | body read (batch main-034) |
| `0x700093f988` | `0xa8` | 0 | CNetSoloGame slot 3: copies `x1`'s fields into this+`0x250`..+`0x268` and logs the arena sub-mode trans... | body read (batch main-034) |
| `0x700093fa30` | `0x2a8` | 0 | CNetSoloGame slot 4: per-match setup that reaches `f_7000954c00` and logs "AWAY %d" | body read (batch main-034) |

</details>
<details>
<summary><code>0x7000940000</code> – <code>0x700097ffff</code> · 204 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000940174` | `0x7c` | 0 | slot 10: stores `x1`'s +0x8 word at +`0x800` and calls the ForceRefresh log | body read (batch main-034) |
| `0x70009401f0` | `0xd14` | 1 | roster/gameDB loader: resolves a team and its players, logging the failed-fetch messages and ACCT... | body read (batch main-034) |
| `0x70009419bc` | `0x14` | 2 | vector length_error throw: +`0x4c0` then `f_700000e650` and a tail into `f_70009419d0` | body read (batch main-034) |
| `0x7000941dcc` | `0x14` | 3 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_7000941de0` | body read (batch main-034) |
| `0x7000942fa0` | `0xf4` | 4 | destroys table at +`0x410` via `f_70008f59ac` then frees | body read (batch 077) |
| `0x7000943094` | `0x44` | 0 | destructor: installs the +`0xc58` vtable, virtual-destroys the +0x8 member and tail-calls free() | body read (batch main-034) |
| `0x70009430d8` | `0x44` | 0 | second destructor with the same +`0xc58` vtable: virtual-destroys +0x8 and tails free() | body read (batch main-034) |
| `0x70009439bc` | `0x14` | 3 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_70009439d0` | body read (batch main-034) |
| `0x7000943c64` | `0x14` | 2 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_7000943c78` | body read (batch main-034) |
| `0x7000943cd8` | `0x58` | 1 | CPerkManager constructor: logs its ctor line, installs the +`0xd28` vtable and zeroes the list fields | body read (batch main-034) |
| `0x7000943e60` | `0xc4` | 2 | CPerkManager destructor: logs its ~tor line, installs the +`0xd28` vtable and frees the local vector | body read (batch main-034) |
| `0x7000943f24` | `0x2c` | 0 | destroys perk manager via `f_7000943e60` then `f_7001541118` | body read (batch 077) |
| `0x7000943f50` | `0x50` | 10 | creates singleton perk manager at +`0xf40` via `f_7000943cd8` | body read (batch 077) |
| `0x70009440d0` | `0x14` | 2 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_70009440e4` | body read (batch main-034) |
| `0x7000944c34` | `0x10` | 0 | logs "Koth session connection established!" on channel 0xe | body read (batch main-034) |
| `0x7000944c44` | `0x10` | 0 | logs "Koth session connection failed!" on channel 0xe | body read (batch main-034) |
| `0x7000944c54` | `0x48` | 0 | Koth roster log: formats the player line with ADDED or REMOVED chosen from a flag byte | body read (batch main-034) |
| `0x70009454a0` | `0x228` | 1 | disconnect formatter: snprintfs "%s Disconnected." and queues the notification | body read (batch main-034) |
| `0x70009456c8` | `0x138` | 1 | handles disconnect: logs '%s Disconnected.', calls `f_7000945800` | body read (batch 077) |
| `0x7000945800` | `0x24c` | 1 | copies profile name string, references 'XBLWEB' | body read (batch 077) |
| `0x7000945ce0` | `0x120` | 0 | map-node deep copy: strlen plus memmove of the key and the `std::string` at +`0x18` of the node | body read (batch main-034) |
| `0x700094659c` | `0x354` | 0 | universal-profile update dispatcher: compares the profile type at +`0x82c` and fans out to the XP/s... | body read (batch main-034) |
| `0x7000946b60` | `0xd0` | 1 | universal-profile XP step: fetches the profile at +`0x318` and applies the daily XP-cap check | body read (batch main-034) |
| `0x7000946ca0` | `0xa8` | 1 | reads the profile at +`0x318` and forwards its +`0x160` member through `f_7000a350f8` | body read (batch main-034) |
| `0x7000946dd8` | `0x48` | 1 | guards profile +`0x318`, calls `f_7000a355a8` (invalid time played) | body read (batch 077) |
| `0x7000946e68` | `0xe8` | 1 | requests the `0xc800`-byte UNIVERSAL_PROFILE_VIEW and stores the returned count at +`0x1c` | body read (batch main-034) |
| `0x70009487d0` | `0x280` | 6 | timed profile write: stamps time() and serialises the profile range with memmove before the save... | body read (batch main-034) |
| `0x7000948f70` | `0x20` | 2 | vector length_error throw: offsets `x0` by `0x4c0` and calls `f_700000e650` (three trap sites) | body read (batch main-034) |
| `0x7000949280` | `0x20` | 2 | vector length_error throw for the +`0x1d8` profile container: two trap sites, +`0x4c0` then `f_700000e650` | body read (batch main-034) |
| `0x7000949578` | `0x18` | 2 | vector length_error throw (24 bytes, one trap site): +`0x4c0` then `f_700000e650` | body read (batch main-034) |
| `0x70009498b0` | `0x14` | 2 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_70009498c4` | body read (batch main-034) |
| `0x70009499dc` | `0x2c` | 0 | AsyncChallenge constructor wrapper: builds the +`0xfe8` vtable object via `f_7000949910` then calls f... | body read (batch main-034) |
| `0x7000949a08` | 0xc | 0 | name accessor: returns the AsyncChallenge literal at +`0xa2c` | body read (batch main-034) |
| `0x7000949b94` | `0xbc` | 2 | counts `0x18`-byte records at +`0x68`, lazy static init | body read (batch 077) |
| `0x700094a328` | `0x14` | 2 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_700094a33c` | body read (batch main-034) |
| `0x700094a410` | `0x44` | 1 | AsyncController destructor: installs the +`0x30` vtable, destroys the +`0x40` member and tails f_7001... | body read (batch main-034) |
| `0x700094a480` | 0xc | 0 | name accessor: returns the AsyncController literal at +`0xc75` | body read (batch main-034) |
| `0x700094a494` | `0x38` | 4 | ForceRefresh: logs "ASYNC: ForceRefresh was called!", clears the +`0x98` timer and tails `f_700094a4cc` | body read (batch main-034) |
| `0x700094b834` | 0xc | 14 | getter: returns the address of the controller's +`0xb0` field (used by TOK_ASYNC_BREAKDOWN_SIZE) | body read (batch main-034) |
| `0x700094bd74` | `0x7c` | 0 | match-list timeout: logs "ASYNC: Gave up waiting for match list." and resets the pending request | body read (batch main-034) |
| `0x700094bdf0` | `0x270` | 0 | AsyncController response router: logs the forfeit response and fans out to the forfeit/score/nudg... | body read (batch main-034) |
| `0x700094c580` | `0x190` | 1 | viewed-score handler: logs whether the match is complete, using the not-complete wording from "is... | body read (batch main-034) |
| `0x700094c710` | `0x120` | 1 | validity handler: logs the valid/invalid match verdict with the "is not" variant | body read (batch main-034) |
| `0x700094c830` | `0x120` | 1 | nudge handler: logs "ASYNC: Received match nudge response" and refreshes when the +`0x78` callback... | body read (batch main-034) |
| `0x700094ece4` | `0x1c` | 4 | vector length_error throw for the match-list container: two trap sites, +`0x4c0` then `f_700000e650` | body read (batch main-034) |
| `0x700094f668` | `0x14` | 2 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_700094f67c` | body read (batch main-034) |
| `0x700094fe00` | `0x434` | 0 | points/payoff handler: logs the received status and payoff messages and applies them to the score... | body read (batch main-034) |
| `0x7000950238` | `0x14` | 1 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_700095024c` | body read (batch main-034) |
| `0x7000950424` | `0x2c` | 0 | CRosterCache slot 1: runs the destructor `f_70009502d0` (frees the +`0x1330` tree) then `f_7001541118` | body read (batch main-034) |
| `0x7000950450` | `0x40` | 1 | lock wrapper calling expiry pass `f_7000950490` for +`0x28` | body read (batch 078) |
| `0x7000950490` | `0x180` | 1 | expires one cache entry and logs "CRosterCache: Expiring entry %d. %d entries remain." | body read (batch main-034) |
| `0x70009508a0` | `0x2c0` | 1 | builds a `0x70`-byte roster request and sends it down the dummy service path | body read (batch main-034) |
| `0x7000950b60` | `0x508` | 1 | sends the roster service request and reports a send failure to the server | body read (batch main-034) |
| `0x7000951068` | `0x58` | 4 | registers roster completion via `f_70009510c0`, stores result at +`0x10` | body read (batch 078) |
| `0x70009510c0` | `0x318` | 1 | requests roster players one id at a time, logging "CRosterCache: Requesting roster player id %d" | body read (batch main-034) |
| `0x70009515b0` | `0x2e0` | 1 | raid-team request builder: packs the raid team and players, then calls `f_7000951890` | body read (batch main-034) |
| `0x7000951890` | `0x500` | 2 | arena roster query: builds the arena team/players keys and sends the DB request | body read (batch main-034) |
| `0x7000951eb0` | `0x2e0` | 1 | arena-roster refresh after a player-count update: same shape as `0x70009515b0`, ends at `f_7000951890` | body read (batch main-034) |
| `0x7000952190` | `0x2d0` | 2 | league-team request builder: fills the league keys and calls `f_7000952460` | body read (batch main-034) |
| `0x7000952460` | `0x500` | 1 | league roster query: sends the league team/players DB request through `f_7000a659c0` | body read (batch main-034) |
| `0x7000952960` | `0x230` | 1 | processes one roster-player add: logs the add line and inserts the player into the tree | body read (batch main-034) |
| `0x7000952b90` | `0xf0` | 0 | response slot 2: logs the received player id, stores the entry and reports the pending ids | body read (batch main-034) |
| `0x7000952c80` | `0x2c0` | 2 | builds the pending-id string with snprintf and logs "CRosterCache: Waiting for %d entries. Pendin... | body read (batch main-034) |
| `0x7000952f40` | `0xf0` | 0 | slot 3 twin of `0x7000952b90`: same received-player logging, storing through `f_7000956250` | body read (batch main-034) |
| `0x7000953220` | `0x1e8` | 0 | roster-request completion: counts processed and found results and logs the summary line | body read (batch main-034) |
| `0x7000953514` | `0x7c` | 0 | diamond-dynasty roster update: logs the team's player total and refreshes the list | body read (batch main-034) |
| `0x70009536d8` | `0x3c` | 0 | league team-stats update: calls `f_70008e04b0` and hands the +`0x10` member to `f_70008eae54` | body read (batch main-034) |
| `0x7000953aec` | `0x14` | 1 | vector length_error throw: +`0x4c0`, `f_700000e650`, tail `f_7000953b00` | body read (batch main-034) |
| `0x7000953b58` | `0x14` | 4 | vector length_error throw shared by four roster-cache callers: +`0x4c0` then `f_700000e650` | body read (batch main-034) |
| `0x7000953ba0` | 0x4 | 1 | Rosters-state slot 0: tail-jumps to `f_7001530ebc` | body read (batch main-034) |
| `0x7000953bd0` | 0xc | 0 | name accessor: returns the Rosters literal at +`0x723` | body read (batch main-034) |
| `0x7000954c00` | `0x630` | 3 | roster rebuild: clears +`0x38`, memsets the arrays and labels each side with "AWAY %d" / "HOME %d" | body read (batch main-035) |
| `0x7000955330` | `0x240` | 0 | dumps the roster: qsort over the player array then per-entry lines "[%d] num( %d ) id( %d )" via... | body read (batch main-035) |
| `0x7000955570` | `0x1f0` | 1 | substitution bookkeeping: finds the batter or pitcher entry and logs "FOUND BATTER %s AS %s in in... | body read (batch main-035) |
| `0x7000956090` | `0xc4` | 2 | loads career stat totals via `f_700183a360` into entry | body read (batch 078) |
| `0x7000956154` | `0x1c` | 0 | tail-calls `f_700183a360`, the `"m_pCareerStatTotals"` accessor; three unreachable trap sites | body read (batch main-035) |
| `0x7000956314` | 0x4 | 0 | frees the object (tail to free), 4-byte body; player-record vtable slot 1 | body read (batch main-035) |
| `0x7000956318` | `0x98` | 0 | writes the `"m_pProfile"` member: field writer at `x0`+`0x502`, then returns the equality bit | body read (batch main-035) |
| `0x70009563b0` | `0x13c` | 0 | writes the five stats pointers (m_pStatsSeason/Perm/TripleA/DoubleA/Game) at `x0`+`0x381` and returns... | body read (batch main-035) |
| `0x700095654c` | `0x98` | 0 | writes the `"m_pOffseasonData"` member at `x0`+`0x3f6` through the field writer and returns the compare... | body read (batch main-035) |
| `0x70009565ec` | `0xa0` | 0 | writes the `"m_pCareerStats"` member at `x0`+`0xc4c` and returns whether it matches the caller's copy | body read (batch main-035) |
| `0x700095668c` | `0x98` | 0 | writes the `"m_pCareerStatTotals"` pointer member at `x0`+`0x31a` through `f_7001818878` | body read (batch main-035) |
| `0x700095672c` | `0x98` | 0 | writes the `"m_pRecentGames"` member at `x0`+`0xd96` through `f_70017d341c` and returns the compare bit | body read (batch main-035) |
| `0x70009567c4` | `0x98` | 0 | writes the `"m_pMatchupStats"` member at `x0`+`0xa7f` through `f_7001834928` and returns the compare bit | body read (batch main-035) |
| `0x700095686c` | `0x1b0` | 0 | writes the `"m_nPlayerNum"` field at `x0`+`0xe13`; throws bad_function_call when the callable is empty | body read (batch main-035) |
| `0x7000956aac` | 0x4 | 0 | frees an equipment object (tail to free), 4-byte body; equipment vtable slot 1 | body read (batch main-035) |
| `0x7000956ab0` | `0x98` | 0 | writes the `"m_pAccessories"` member: field writer at `x0`+`0x313`, then returns the equality bit | body read (batch main-035) |
| `0x7000956b48` | `0x98` | 0 | writes the `"m_pAppearance"` member at `x0`+`0xb34` through `f_70017c3130` and returns the compare bit | body read (batch main-035) |
| `0x7000956be0` | `0x98` | 0 | writes the `"m_pAttr"` member at `x0`+`0x79d` through `f_700183b52c` (the m_pPitcherAttr writer) | body read (batch main-035) |
| `0x7000956c78` | `0x98` | 0 | writes the `"m_anims"` member at `x0`+0x6 through `f_700183b4b4` and returns the compare bit | body read (batch main-035) |
| `0x7000956d10` | `0x98` | 0 | writes the `"m_audio"` member at `x0`+`0x5a6` through `f_700183c558` and returns the compare bit | body read (batch main-035) |
| `0x7000956da8` | `0x98` | 0 | writes the `"m_contract"` member at `x0`+`0x272` through `f_700183c5a4` and returns the compare bit | body read (batch main-035) |
| `0x7000956e40` | `0x98` | 0 | writes the `"m_playerFlags"` member at `x0`+`0xd2d` through `f_700183c5e4` and returns the compare bit | body read (batch main-035) |
| `0x7000956ed8` | `0x98` | 0 | writes the `"m_quirks"` member at `x0`+`0x35` through `f_70017d33f4` and returns the compare bit | body read (batch main-035) |
| `0x7000956f70` | `0x98` | 0 | writes the `"m_stanceData"` member at `x0`+`0xa18` through `f_7001859aa0` and returns the compare bit | body read (batch main-035) |
| `0x7000957008` | `0xc4` | 0 | writes `"m_nPosition"` (`x0`+`0x17`, slot at `x29`+`0x18`) then continues into `f_70009570cc` for the service... | body read (batch main-035) |
| `0x70009570cc` | `0x81c` | 1 | player-status writer: m_nEnergy, m_nConfidence, the injury timers and MLB service days at `x0`+`0x78`... | body read (batch main-035) |
| `0x70009578e8` | `0x5f4` | 1 | identity writer: m_nDatabaseIndex, m_nPlayerID, m_nFirstNameID, m_nLastNameID at `x0`+`0x7f3`, chaini... | body read (batch main-035) |
| `0x7000957edc` | `0x1e8` | 1 | injury-date writer: `"m_nInjuryDate"` at `x0`+`0x22b`, chaining to `f_70009580c4` | body read (batch main-035) |
| `0x70009580c4` | `0x688` | 1 | team/roster-status writer: m_nTeam, m_nPrevRule5Org, m_nPitcherRole, m_nAcquiredFrom, m_nOnlineID... | body read (batch main-035) |
| `0x700095874c` | `0x2c24` | 1 | biggest member writer in the batch: hand, weight, height, age and bat-handedness of the player at... | body read (batch main-035) |
| `0x700095b370` | `0xc0` | 0 | name writer: serializes `"m_firstName"` and `"m_lastName"` from `x0`+`0x84b` through `f_700096d50c` | body read (batch main-035) |
| `0x700095b430` | 0x4 | 0 | frees a gear-colour object (tail to free), 4-byte body; vtable `0x7002199990` slot 1 | body read (batch main-035) |
| `0x700095b434` | `0xc90` | 0 | equipment writer: bat grip, batting gloves, catcher mask and shin guard, chest protector, sleeves... | body read (batch main-035) |
| `0x700095c0c4` | `0x1e4` | 1 | bat writer: serializes `"m_nBat"` from `x0`+`0x405` and chains into `f_700095c2a8` | body read (batch main-035) |
| `0x700095c2a8` | `0x23f0` | 1 | appearance-gear writer: cap style, pants, jersey, shin-guard pattern, bat knob, turtle neck at `x0`... | body read (batch main-035) |
| `0x700095e698` | `0x135c` | 0 | accessory-colour writer: serializes `"m_nAccessoryColors"` at `x0`+`0xfbf` and memsets the colour block... | body read (batch main-035) |
| `0x700095fe20` | 0x4 | 1 | frees an appearance object (tail to free), 4-byte body; vtable `0x7002199ac0` slot 1 | body read (batch main-035) |
| `0x700095fe24` | `0x1e8` | 0 | skin-effect writer: `"m_nCurrentSkinEffect"` from `x0`+`0x63b`, chaining to `f_700096000c` | body read (batch main-035) |
| `0x700096000c` | `0x1a38` | 1 | body-shape writer: skin U/V, weight adjust, head, neck and shoulder scale at `x0`+`0xac2`, 1863 lines | body read (batch main-035) |
| `0x7000961a44` | `0xeb8` | 0 | face writer: eye colour, face-scan flag, brow and sideburns style, bat stance at `x0`+`0x9a7` | body read (batch main-035) |
| `0x70009628fc` | `0x21d0` | 1 | appearance-value array writer: copies the `"m_appearanceValues"` table at `x0`+`0x536`, 2558 lines | body read (batch main-035) |
| `0x7000964acc` | `0x19a8` | 0 | facial-hair and colour writer: memsets the colour block and writes `"m_nFacialHairStyle"` from `x0`+0... | body read (batch main-035) |
| `0x7000966540` | 0x4 | 1 | frees a stats object (tail to free), 4-byte body; vtable `0x7002199bf0` slot 1 | body read (batch main-035) |
| `0x7000966544` | `0x3c` | 0 | pitcher-attribute pointer writer: flushes `"m_pPitcherAttr"` (`x0`+`0xc95`) and returns 1 when the valu... | body read (batch main-035) |
| `0x7000966580` | `0x510` | 0 | batted-ball writer: fly/ground-ball, left-field and right-field percentages at `x0`+`0x1e3`, chaining... | body read (batch main-035) |
| `0x7000966a90` | `0x1514` | 1 | batting ratings writer: WAR rank, rank, contact and power vs left/right at `x0`+`0x34d`, 1504 lines | body read (batch main-035) |
| `0x7000967fa4` | `0x1170` | 0 | hit-zone writer: the six m_nHitZoneRight0..5 values at `x0`+`0xaa7`, 1244 lines | body read (batch main-035) |
| `0x7000969114` | `0x180` | 1 | pitch-type table writer: memsets and serializes `"m_nPitchTypes"` at `x0`+`0xc94` | body read (batch main-035) |
| `0x7000969294` | `0x4ec` | 0 | pitcher-rating block writer: memsets then serializes `"m_nPitcherAttributes"` at `x0`+`0x46e` | body read (batch main-035) |
| `0x7000969858` | 0x4 | 1 | frees a celebration/stance object (tail to free); vtable `0x7002199d20` slot 1 | body read (batch main-035) |
| `0x700096985c` | `0x318` | 0 | home-run swing writer: `"m_nHomeRunLeft"` and `"m_nHomeRunRight"` at `x0`+`0xf1c`, chaining to `f_7000969b74` | body read (batch main-035) |
| `0x7000969b74` | `0x7a0` | 1 | style writer: batting style, home-run celebration, pitching style, base-hit celebration, closer e... | body read (batch main-035) |
| `0x700096a464` | 0x4 | 0 | frees a music-index object (tail to free), 4-byte body; vtable `0x7002199e50` slot 1 | body read (batch main-035) |
| `0x700096a468` | `0xe8` | 0 | walk-up music start-index writer: the three start indices at `x0`+`0x9dc`, chaining to `f_700096a550` | body read (batch main-035) |
| `0x700096a550` | `0xec` | 1 | music-index writer: homerun, mound and batter walk-up music indices at `x0`+`0x160` | body read (batch main-035) |
| `0x700096a63c` | 0x4 | 1 | frees a contract object (tail to free), 4-byte body; vtable `0x7002199f80` slot 1 | body read (batch main-035) |
| `0x700096a640` | `0x1e8` | 0 | contract-type writer: serializes `"m_nType"` from `x0`+`0xd25` and chains into `f_700096a828` | body read (batch main-035) |
| `0x700096a828` | `0x408` | 1 | contract-terms writer: length, current year, options, win-now, extension and region at `x0`+`0xc32`,... | body read (batch main-035) |
| `0x700096ac30` | `0x394` | 1 | salary writer: `"m_nTotalSalary"` and `"m_nCurrSalary"` from `x0`+`0x738`, chaining to `f_700096afc4` | body read (batch main-035) |
| `0x700096b008` | 0x4 | 1 | frees a player-flag object (tail to free), 4-byte body; vtable `0x700219a0b0` slot 1 | body read (batch main-035) |
| `0x700096b00c` | `0xbdc` | 0 | player-flag writer: m_bRealPlayerFakeHead, m_bCreatedPlayer, m_bOldTimer, m_bFlashback, m_bTwoWay... | body read (batch main-035) |
| `0x700096bc64` | 0x4 | 1 | frees a quirk object (tail to free), 4-byte body; vtable `0x700219a1e0` slot 1 | body read (batch main-035) |
| `0x700096bc68` | `0x1350` | 0 | batter-quirk writer: HomeBody, RoadWarrior, FirstPitchHitter, DeadRed, BreakingBallHitter, Unfaze... | body read (batch main-035) |
| `0x700096d02c` | 0x4 | 1 | frees a stance-offset object (tail to free), 4-byte body; vtable `0x700219a310` slot 1 | body read (batch main-035) |
| `0x700096d030` | `0x31c` | 0 | batting-stance offset writer: hand offsets and rotations, hand waggle, back-elbow offset at `x0`+`0xd4c` | body read (batch main-035) |
| `0x700096d67c` | 0x4 | 1 | frees a batting-stats object (tail to free), 4-byte body; vtable `0x700219a440` slot 1 | body read (batch main-035) |
| `0x700096d680` | `0xa0` | 0 | pitching-stats pointer writer: flushes `"m_pPitchingStats"` at `x0`+`0x2b2` and returns the equality bit | body read (batch main-035) |
| `0x700096d720` | `0x1f64` | 0 | split-stats writer: games, at-bats vs RSP and by month/opponent hand at `x0`+`0x5d5`, 2224 lines | body read (batch main-035) |
| `0x700096f684` | `0xdc4` | 0 | batting-splits writer: at-bats by hand, home/away, hits and runs batted in at `x0`+`0x847`, 989 lines | body read (batch main-035) |
| `0x7000970448` | 0x4 | 1 | frees a pitching-game object (tail to free), 4-byte body; vtable `0x700219a570` slot 1 | body read (batch main-035) |
| `0x700097044c` | `0x2a28` | 0 | pitching-games writer: games home/away/this month/series and games started at `x0`+`0x4c2`, 2980 lines | body read (batch main-035) |
| `0x7000972e74` | `0x1010` | 0 | second batting-splits writer: at-bats by handedness and RSP plus the hits columns at `x0`+`0x847`, 11... | body read (batch main-035) |
| `0x7000973f84` | 0x4 | 1 | frees a free-agency object (tail to free), 4-byte body; vtable `0x700219a6a0` slot 1 | body read (batch main-035) |
| `0x7000973f88` | `0x98` | 0 | offers writer: serializes the `"m_offers"` list at `x0`+`0x863` through `f_7001836524` (the m_fInterest w... | body read (batch main-035) |
| `0x7000974020` | `0x318` | 0 | free-agency writer: `"m_nPrevOrg"` and `"m_nRetirementReason"` at `x0`+`0x30b`, chaining to `f_7000974338` | body read (batch main-035) |
| `0x7000974338` | `0x23c` | 1 | free-agent flag writer: m_bFreeAgent, draft compensation, 40-man block, Super2, qualifying offer... | body read (batch main-035) |
| `0x7000974574` | `0x1b0` | 1 | arbitration-date writer: serializes `"m_nArbitrationDate"` at `x0`+`0xb95` and chains to `f_7000974724` | body read (batch main-035) |
| `0x7000974724` | `0x1b0` | 1 | previous-salary writer: serializes `"m_nPrevSalary"` at `x0`+`0xba8` and chains to `f_70009748d4` | body read (batch main-035) |
| `0x70009748d4` | `0x1b0` | 1 | arbitration-offer writer: serializes `"m_nArbitrationOffer"` at `x0`+`0x220` and chains to `f_7000974a84` | body read (batch main-035) |
| `0x7000974a84` | `0x78` | 1 | progression table writer: memsets and serializes `"m_nAttributeProgression"` at `x0`+`0x686` | body read (batch main-035) |
| `0x7000974afc` | 0x4 | 0 | frees a contract/interest object (tail to free), 4-byte body; vtable `0x700219a7d0` slot 1 | body read (batch main-035) |
| `0x7000974b00` | `0x98` | 0 | contract block writer: serializes `"m_contract"` at `x0`+`0x272` through `f_700183c5a4` | body read (batch main-035) |
| `0x7000974b98` | `0x1b0` | 0 | organization writer: serializes `"m_nOrg"` at `x0`+`0x873` and chains to `f_7000974d48` | body read (batch main-035) |
| `0x7000974d48` | `0x1b0` | 1 | age writer: serializes `"m_nAge"` at `x0`+`0x49` and chains to `f_7000974ef8` | body read (batch main-035) |
| `0x7000974ef8` | `0x1b0` | 1 | interest writer: serializes the `"m_fInterest"` float at `x0`+`0xd75` and ends the chain in `f_70009750a8` | body read (batch main-035) |
| `0x70009750a8` | 0x4 | 1 | frees a career-stats object (tail to free), 4-byte body; vtable `0x700219a900` slot 1 | body read (batch main-035) |
| `0x70009750ac` | `0x98` | 0 | awards writer: serializes the `"m_awards"` block at `x0`+`0xdf6` through `f_70017cc280` | body read (batch main-035) |
| `0x7000975144` | `0x720` | 0 | career counting-stats writer: errors, caught stealing, doubles, games played, GIDP over a callabl... | body read (batch main-035) |
| `0x7000975864` | `0x438` | 0 | second counting-stats writer: at-bats, batting strikeouts, hits, assists, innings played, putouts... | body read (batch main-035) |
| `0x7000975c9c` | 0x4 | 0 | frees an awards object (tail to free), 4-byte body; vtable `0x700219aa30` slot 1 | body read (batch main-035) |
| `0x7000975ca0` | `0x1020` | 0 | award writer: MVP, Cy Young, Rookie of the Year, Hank Aaron, All-Star, Gold Glove at `x0`+`0x316`; 3... | body read (batch main-035) |
| `0x7000976dcc` | 0x4 | 1 | frees a career stat-line object (tail to free), 4-byte body; vtable `0x700219ab60` slot 1 | body read (batch main-035) |
| `0x7000976dd0` | `0x18a0` | 0 | career hitting line writer: at-bats, games, hits, doubles, errors, triples and more, 1685 lines | body read (batch main-035) |
| `0x7000978670` | `0x2d4` | 0 | innings writer: converts and serializes `"m_nInningsPitched"` and `"m_nInningsPlayed"`, chaining to f... | body read (batch main-035) |
| `0x7000978944` | 0x4 | 1 | frees a single-game stat block (tail to free), 4-byte body; vtable `0x700219ac90` slot 1 | body read (batch main-035) |
| `0x7000978948` | `0x98` | 0 | single-game block writer: serializes `"m_singleGameData"` at `x0`+`0xd81` through `f_7001855220` | body read (batch main-035) |
| `0x70009789e0` | 0x4 | 0 | frees a pitching-line object (tail to free), 4-byte body; vtable `0x700219adc0` slot 1 | body read (batch main-035) |
| `0x70009789e4` | `0x5a8` | 0 | pitching line writer: innings pitched, hits allowed, earned/allowed runs, home runs allowed, stri... | body read (batch main-035) |
| `0x7000978f8c` | 0x4 | 0 | frees a game-log entry (tail to free), 4-byte body; vtable `0x700219aef0` slot 1 | body read (batch main-035) |
| `0x7000978f90` | `0x29c` | 0 | game-log line writer: database index, home runs, at-bats, hits, triples, RBIs at `x0`+`0x7f3`, 191 lines | body read (batch main-035) |
| `0x7000979278` | `0x248` | 1 | builds the `"league.enter_game"` request: league_id, home_mlb_team_id, home_player_id, away team an... | body read (batch main-035) |
| `0x70009794c0` | `0x740` | 0 | parses a response's items (is_home, roster_player_id) and applies the "SinglesMissionProgress" va... | body read (batch main-035) |
| `0x7000979c00` | `0x278` | 19 | shared service entry with 19 callers: prints "STARTING SERVICE [%s]" and copies the request body... | body read (batch main-035) |
| `0x7000979e78` | `0x200` | 2 | builds the `"raids.start_node"` request with team_id and node_index parameters | body read (batch main-035) |
| `0x700097a078` | `0x124` | 1 | sends the `"coachs_run.enter_stadium_game"` request through the shared service entry `f_7000979c00` | body read (batch main-035) |
| `0x700097a19c` | `0x2e4` | 2 | posts the in-game challenge stats (points, hits, pitches, longest_hit, high_momentum) via "challe... | body read (batch main-035) |
| `0x700097a480` | `0x200` | 1 | requests a leaderboard page ("challenge.view_leaderboard") with offset, page, per_page and type "... | body read (batch main-035) |
| `0x700097a680` | `0x420` | 0 | parses a leaderboard response into per-player entries: username, points and hits, 281 lines | body read (batch main-035) |
| `0x700097aaa0` | `0xa98` | 1 | posts a finished game (`"league.post_game"`) with is_sim, discard_stats and both player ids, possib... | body read (batch main-035) |
| `0x700097b538` | `0x12c` | 2 | sends the `"textures.texture"` request through the shared service entry `f_7000979c00` | body read (batch main-035) |
| `0x700097b664` | `0x8c` | 0 | reads the "textures" response object and hands each "texture" entry's content_url to the download... | body read (batch main-035) |
| `0x700097b6f0` | `0x224` | 1 | fills the "telemetry.get_params" request: ClientInternalType, sieEvents/brazeEvents, platform "co... | body read (batch main-035) |
| `0x700097b914` | `0x78` | 0 | parses the "response" object's "param" field and passes the event list to `f_7001548320` | body read (batch main-035) |
| `0x700097b98c` | `0x24c` | 1 | sends the `"telemetry.get_survey"` request with survey_id through the shared service entry | body read (batch main-035) |
| `0x700097bbd8` | `0x35c` | 1 | parses a survey response into foundSurvey/title/question/option1 and formats the text with snprintf | body read (batch main-035) |
| `0x700097bf34` | `0x10c` | 2 | sends the `"player.get_player_settings"` request through the shared service entry `f_7000979c00` | body read (batch main-035) |
| `0x700097c040` | `0xe4` | 0 | handler for `"CGameServicesMLB::OnGetPlayerSettings"`: logs the tag and parses response.player.sett... | body read (batch main-035) |
| `0x700097c124` | `0x158` | 1 | sends `"player.set_player_settings"` carrying the "data" payload through the shared service entry | body read (batch main-035) |
| `0x700097c27c` | `0x10` | 0 | log-only handler: tail-calls `f_7001539c80` with category 0xd and the "CGameServicesMLB::OnSetPlaye... | body read (batch main-035) |
| `0x700097c28c` | `0x138` | 1 | sends the `"program.all_progress"` request through the shared service entry `f_7000979c00` | body read (batch main-035) |
| `0x700097c3c4` | `0x9c` | 0 | logs "debug service response %s" and applies the returned debug parameters through `f_70008e3070` | body read (batch main-035) |
| `0x700097c460` | `0x14c` | 1 | sends `"msstore.update_user_purchase_service_id"` carrying the user_purchase_id parameter | body read (batch main-035) |
| `0x700097c5ac` | `0x134` | 2 | sends the `"show_shop_product.redeem_all"` request through the shared service entry `f_7000979c00` | body read (batch main-035) |
| `0x700097c6e4` | `0x124` | 1 | sends the `"arena_mini_season.start_game"` request with run_id through the shared service entry | body read (batch main-035) |
| `0x700097c808` | `0x3bc` | 1 | sends `"arena_mini_season.score_cpu_game"` with winner, sim_game, stat_names and the away/home squa... | body read (batch main-035) |
| `0x700097cbc4` | `0x16c` | 1 | builds an async.view_item_cards request from the item_ids list and the is_home flag, then hands i... | body read (batch main-036) |
| `0x700097d4d0` | `0x250` | 1 | CLiveRoster::Load: reads the rosters/stats/players binaries and cancels the auto load when the se... | body read (batch main-036) |
| `0x700097dad0` | `0x1f0` | 0 | vtable slot 13 getter: map lookup on +0x8, then materialises the stored values into a `std::vector`... | body read (batch main-036) |
| `0x700097dcc0` | `0x1f0` | 0 | vtable slot 14 getter: same lookup as slot 13 but a different element converter, `f_70008f9b70`, bu... | body read (batch main-036) |
| `0x700097deb0` | `0x180` | 0 | vtable slot 15 getter: lookup on +0x8 then `f_70008e5760` builds the returned vector; shorter 384-b... | body read (batch main-036) |
| `0x700097e030` | `0x180` | 0 | vtable slot 16 getter: same lookup chain as slots 13-15 with the `f_70008e6624` vector builder as i... | body read (batch main-036) |
| `0x700097ea20` | `0x70` | 2 | registers player fields: jersey number, flags, contract length | body read (batch 078) |
| `0x700097ea90` | `0x30a0` | 1 | parses the player identity block (first/last name, name ids, throw hand, jersey number) from the... | body read (batch main-036) |

</details>
<details>
<summary><code>0x7000980000</code> – <code>0x70009bffff</code> · 176 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000981b30` | `0x2a0` | 1 | parses the player_flags block (i_am_legend and friends) into the +`0x20` sub-object of the player r... | body read (batch main-036) |
| `0x7000981dd0` | `0x5d0` | 1 | parses the animation style block (batting style, HR celebration, pitching style) into +`0x38`, then... | body read (batch main-036) |
| `0x70009823a0` | `0x4b0` | 2 | parses the contract block (length, used, option) into the +`0x50` section of the player transform,... | body read (batch main-036) |
| `0x70009829c0` | `0xd00` | 2 | parses the batting-stance body offsets (hand, elbow, back foot) into the +`0x98` struct; 911 lines | body read (batch main-036) |
| `0x70009836c0` | `0x1fe0` | 1 | parses the appearance values (head shape, hair style, face hair, skin) into +`0xb0`, then tails int... | body read (batch main-036) |
| `0x70009856a0` | `0x4290` | 2 | parses the equipment block (arm bands, wrist guard, bat grip pattern); 4628 lines, the second lar... | body read (batch main-036) |
| `0x7000989930` | `0x2c00` | 1 | parses batting tendencies and attributes (BAT_PRC_*, PLR_ATTRIBUTES, HIT_ZONES) into +`0xe0`, then... | body read (batch main-036) |
| `0x700098c530` | `0xaa40` | 2 | parses the pitcher/batter split stat table (AT_BATS_RHP/LHP/RSP/H/A/TMON); 11826 lines, the large... | body read (batch main-036) |
| `0x7000996f70` | `0x2c80` | 1 | parses career counting stats (games, home runs, walks, stolen bases) into +`0x128`, then tails into... | body read (batch main-036) |
| `0x700099a030` | `0x148` | 12 | generic transform-section reader with 12 callers: reads the section at `x3` and logs a failure when... | body read (batch main-036) |
| `0x700099a178` | 0xc | 1 | section wrapper for the general transform block at +`0x20`: tail-calls the shared reader `f_700099a030` | body read (batch main-036) |
| `0x700099a184` | 0xc | 1 | section wrapper for the general transform block at +`0x38`: tail-calls `f_700099a030` with `x3` = `x0`+`0x38` | body read (batch main-036) |
| `0x700099a190` | 0xc | 1 | section wrapper for the general transform block at +`0x50`; forwards `x0`+`0x50` to the shared reader | body read (batch main-036) |
| `0x700099a19c` | 0xc | 1 | section wrapper for the general transform block at +`0x68`; tail-call into the shared section reader | body read (batch main-036) |
| `0x700099a1a8` | 0xc | 1 | section wrapper for the general transform block at +`0x80`; tail-calls `f_700099a030` | body read (batch main-036) |
| `0x700099a1b4` | 0xc | 1 | section wrapper for the general transform block at +`0x98`; forwards to the shared reader with `x4` = `x3` | body read (batch main-036) |
| `0x700099a1c0` | 0xc | 1 | section wrapper for the accessories block at +`0xb0`: tail-calls `f_700099a030` | body read (batch main-036) |
| `0x700099a1cc` | 0xc | 2 | section wrapper for the +`0xc8` block shared by appearances and accessories; two callers reach it | body read (batch main-036) |
| `0x700099a1d8` | 0xc | 1 | section wrapper for the player_attributes block at +`0xe0`: tail-calls the shared reader | body read (batch main-036) |
| `0x700099a1e4` | 0xc | 1 | section wrapper for last year's stats at +`0x110`: tail-calls `f_700099a030` | body read (batch main-036) |
| `0x700099a1f0` | 0xc | 1 | section wrapper for the career stats block at +`0x128`: tail-calls `f_700099a030` | body read (batch main-036) |
| `0x700099b2f8` | `0x60` | 0 | slot-1 destructor of the vtable `0x700219b238` class (sibling strings `"basic_string"`): vtable reset... | body read (batch main-037) |
| `0x700099b358` | `0x120` | 0 | `std::basic_string` insert/append: strlen of the source, reallocates the string at +`0x20`, memmove o... | body read (batch main-037) |
| `0x700099b548` | `0x14` | 11 | throws `std::length_error` via `f_700000e650` for the container at object+`0x4c0`, then tail-calls f_70... | body read (batch main-037) |
| `0x700099ccf0` | `0x280` | 0 | slot-2 bulk method of vtable `0x700219b5f8`: 640 B loop over a container (`f_70008f9b70`, "vector") k... | body read (batch main-037) |
| `0x700099d200` | `0x200` | 0 | slot-2 bulk method of vtable `0x700219b658`: 512 B loop over a collection (`f_70008e6624`, "vector")... | body read (batch main-037) |
| `0x700099d560` | `0x280` | 0 | slot-2 bulk method of vtable `0x700219b688`: 640 B loop over a container through the "vector" helpe... | body read (batch main-037) |
| `0x700099df50` | `0x280` | 0 | slot-2 bulk method of vtable `0x700219b7a8`: 640 B container loop using the "vector" helper f_70008... | body read (batch main-037) |
| `0x70009a2dc0` | `0x58` | 0 | clears +0xc then calls CLiveRosterEngine FetchLatestRosterInfo | body read (batch 079) |
| `0x70009a2e18` | `0xf4` | 0 | starts a live-roster fetch: sets the roster state at `x21`+0xc to 3, calls `f_7000a8597c`, then runs... | body read (batch main-038) |
| `0x70009a2f24` | `0x48` | 1 | registers the roster commands LRE_FetchLatestRosterArgs, LRE_FetchLatestRosterAndSaveArgs and LRE... | body read (batch main-038) |
| `0x70009a2f74` | `0x538` | 6 | CLiveRosterEngine::FetchLatestRosterInfo: switches on the roster index at +0x8 (jump table at +0x... | body read (batch main-038) |
| `0x70009a34ac` | `0x2b0` | 23 | roster activation entry: sets the state word at `x19`+0xc to 3, loads the roster pack and fails out... | body read (batch main-038) |
| `0x70009a375c` | `0x100` | 2 | CLiveRosterEngine::CheckRoster: picks the roster from the +`0x278` table by the state at +0xc and r... | body read (batch main-038) |
| `0x70009a385c` | `0x140` | 8 | CLiveRosterEngine::LoadRosterFileFromDisk: takes the file name in `x1` and the state at +0xc, loads... | body read (batch main-038) |
| `0x70009a399c` | `0xe0` | 1 | CLiveRosterEngine::PumpRosterDownload: checks the roster chosen by +0xc, logs completion and retu... | body read (batch main-038) |
| `0x70009a3a7c` | `0x260` | 3 | CLiveRosterEngine::ActivateRosterFile: opens roster_LIVE.dat, roster.dat or roster_MTO.dat and in... | body read (batch main-038) |
| `0x70009a3cdc` | `0xe0` | 1 | returns the latest live-roster tag: guard-protected lookup of "LATEST" in LIVE_ROSTERS, used by t... | body read (batch main-038) |
| `0x70009a3dfc` | `0x64` | 1 | fills the "ForceAdvance" command buffer at `x0`+0x8 (length `0x18` at +0x8) and submits it through f_... | body read (batch main-038) |
| `0x70009a3ee4` | `0x1e0` | 1 | when +`0x30` nonzero, uses GetCurrentThread then `f_7000aa617c` | body read (batch 079) |
| `0x70009a46bc` | `0x158` | 0 | builds and sends the player.friend_list_changed service request, logging "Successfully sent" or "... | body read (batch main-038) |
| `0x70009a4834` | `0x50` | 0 | forwards into the +`0x10` sub-object's vtable slot +`0x10`, then tail-calls the block-list requester... | body read (batch main-038) |
| `0x70009a4910` | `0x198` | 0 | sends the seasons.get_season_teams_info service request carrying the season_id parameter | body read (batch main-038) |
| `0x70009a4aa8` | `0x174` | 0 | CNetPlayer::OnAuthEvent: maps the auth result code at +`0x18` to a new CNetPlayerAuth state via f_7... | body read (batch main-038) |
| `0x70009a52fc` | `0x1b8` | 1 | CNetPlayer::Update state machine: switches on the state at +`0x1c` (0..6) into the connect, wait an... | body read (batch main-038) |
| `0x70009a55a8` | `0x354` | 1 | sends the SessionHeartbeat event with event_type, seconds_since_last_input, `sp`-int and cert fields | body read (batch main-038) |
| `0x70009a5954` | `0xa0` | 3 | CNetPlayer::ForceDisconnect: logs the force-disconnect line, clears the +`0xe8` lock and destroys t... | body read (batch main-038) |
| `0x70009a5f0c` | `0x1b4` | 2 | sends the player.get_friend_list request and logs the FRIEND LIST request line with its sent-or-f... | body read (batch main-038) |
| `0x70009a60c0` | `0x4e0` | 0 | parses the friend-list service response (Friends, FriendEntry, AcctId, Username) into the player'... | body read (batch main-038) |
| `0x70009a6960` | `0x30c` | 3 | sends the player.get_block_list request with the platform_blocks array and logs the BLOCK LIST re... | body read (batch main-038) |
| `0x70009a6e58` | `0x68` | 3 | on +`0xc0` subobject calls `f_70009b2a54`, `f_70009b8cd8`, CrossPlay check | body read (batch 079) |
| `0x70009a6ec0` | `0xac` | 12 | one-time init guarded by `__cxa_guard_acquire` around +`0xf98` | body read (batch 079) |
| `0x70009a71ec` | `0x154` | 1 | CNetPlayer::ConnectConductorSession: formats the conductor server address from the +`0x28` object a... | body read (batch main-038) |
| `0x70009a7340` | `0x114` | 1 | CNetPlayer::UpdateWaitConductorConnect: compares elapsed time since +`0x38` against `0x7531` and repo... | body read (batch main-038) |
| `0x70009a7454` | `0x300` | 1 | CNetPlayer::ConnectServiceSession: resolves the service server from the +`0x28` object and opens th... | body read (batch main-038) |
| `0x70009a7754` | `0xac` | 1 | CNetPlayer::UpdateWaitServiceConnect: times out the wait for the service connection after `0x7531`... | body read (batch main-038) |
| `0x70009a7800` | `0x9c` | 0 | net-event handler: if bit 0 of `x4` is set it calls `f_70009b29b0` on the object at +`0xc0`, then tests... | body read (batch main-039) |
| `0x70009a78e0` | `0x170` | 0 | parses the Blocks array of a block-list response, logging "BLOCK LIST: START PROCESSING" before b... | body read (batch main-039) |
| `0x70009a7a50` | `0x110` | 1 | walks block list vector, calls CNetPlayer CreateAccount `f_70009a7b60` | body read (batch 079) |
| `0x70009a7b60` | `0x20` | 2 | CreateAccount event: forwards +`0xc0` to `f_70009b333c` when +`0x28` is set, else logs the null-paramet... | body read (batch main-039) |
| `0x70009a7ba0` | `0x5fc` | 0 | parses a squad-list response (teams_info, my_squad, squads, squad, name) into the session object | body read (batch main-039) |
| `0x70009a89b8` | `0x14` | 4 | `std::vector` range-check helper: indexes the vector at +`0x4c0` through `f_700000e650`, then continues... | body read (batch main-039) |
| `0x70009a922c` | `0x14` | 2 | `std::vector` range-check helper for the container at +`0x4c0`, tail-continuing at `f_70009a9240` | body read (batch main-039) |
| `0x70009a9aa4` | `0x1c` | 2 | range-check helper for the `std::vector` at +`0x4c0`; no tail call, 2 trap sites | body read (batch main-039) |
| `0x70009a9c8c` | `0x14` | 1 | vector bounds helper for the +`0x4c0` container, tail-calling `f_70009a9ca0` | body read (batch main-039) |
| `0x70009a9d00` | `0x490` | 0 | FDI proxy response handler: on a server error it logs and skips the callback; memmove-copies the... | body read (batch main-039) |
| `0x70009aa190` | `0x4c0` | 1 | builds the get_batting_percentiles query with h_user_id/env/is_online/item_id/game_year and sends it | body read (batch main-039) |
| `0x70009aa650` | `0x4c0` | 1 | builds and sends the get_pitching_percentiles query with the same h_user_id/env/item_id/game_year... | body read (batch main-039) |
| `0x70009aab10` | `0x540` | 1 | reads the batting percentile response fields (average, OBP, slugging, OPS, HR) into the caller's... | body read (batch main-039) |
| `0x70009ab050` | `0x3d0` | 1 | reads the pitching percentile response fields (ERA, WHIP, K/9, BB/9, games, innings pitched) into... | body read (batch main-039) |
| `0x70009ab420` | `0x1a0` | 3 | issues the get_LiveGameStats request after `f_70009b69f8` builds the URL; 3 callers in the live-gam... | body read (batch main-039) |
| `0x70009ab5c0` | `0x3b0` | 1 | parses a Games entry: away/home team and pitcher names plus away_pitcher_num | body read (batch main-039) |
| `0x70009ab970` | `0x180` | 2 | fires the 20/45/60/90/120-minute play-session survey triggers from a minute counter | body read (batch main-039) |
| `0x70009abb00` | `0x240` | 1 | builds the get_showInGameSurvey query (h_user_id, survey_type) and requests the in-game survey | body read (batch main-039) |
| `0x70009abd40` | `0x13c` | 1 | telemetry survey: checks `f_70009ac428` then calls `f_70009ac46c` | body read (batch 079) |
| `0x70009abf50` | `0x14` | 1 | vector check on +`0x4c0` that tail-continues at `f_70009abf64` | body read (batch main-039) |
| `0x70009abf64` | `0x14` | 2 | second vector check on the +`0x4c0` container, tail-calling `f_70009abf78` | body read (batch main-039) |
| `0x70009abf78` | `0x18` | 2 | leaf vector check on +`0x4c0` with no tail call; 1 trap site | body read (batch main-039) |
| `0x70009ac138` | `0x2f0` | 0 | logs "Got user survey selection: %d" and stores survey_id/survey_response, marking InGameSurveyTaken | body read (batch main-039) |
| `0x70009acdc0` | `0x2c` | 0 | SeasonController constructor lane: calls the base constructor `f_70009acbc0` then `f_7001541118` | body read (batch main-039) |
| `0x70009acdec` | 0xc | 0 | returns `x0`+`0x71d`, the address of the object's embedded "SeasonController" name | body read (batch main-039) |
| `0x70009acfc0` | `0x730` | 0 | season response handler: compares the result code and logs start/abandon completion, then tails f... | body read (batch main-039) |
| `0x70009adb10` | `0x110` | 1 | logs the scout completion for a season area, taking the result from the +0x8/+`0x10` fields | body read (batch main-039) |
| `0x70009adc20` | `0x1a0` | 1 | logs the scout completion with area, location and idx byte fields, then calls `f_70008f6810` | body read (batch main-039) |
| `0x70009af5f0` | `0x20` | 5 | leaf vector bounds check on the +`0x4c0` container; 3 trap sites, no tail call | body read (batch main-039) |
| `0x70009af8a4` | `0x1c` | 4 | vector bounds helper for the +`0x4c0` container used by the container walkers; 2 trap sites | body read (batch main-039) |
| `0x70009affa4` | `0x14` | 3 | vector check tail-continuing at `f_70009affb8`; 3 callers | body read (batch main-039) |
| `0x70009affb8` | `0x14` | 6 | vector check tail-continuing at `f_70009affcc`; 6 callers | body read (batch main-039) |
| `0x70009affcc` | `0x14` | 4 | vector check tail-continuing at `f_70009affe0`; 4 callers | body read (batch main-039) |
| `0x70009affe0` | `0x20` | 5 | terminal vector check on the +`0x4c0` container; 3 trap sites, no tail call | body read (batch main-039) |
| `0x70009b1c7c` | `0x14` | 1 | vector check on +`0x4c0` tail-continuing at `f_70009b1c90` | body read (batch main-039) |
| `0x70009b24ac` | `0x24` | 1 | calls `f_70009b24d0` then tail-calls auth SetState `f_70009b25b8` | body read (batch 079) |
| `0x70009b24d0` | `0xe8` | 1 | CNetPlayerAuth::SetState: maps the auth state to its name and logs the %s => %s transition | body read (batch main-039) |
| `0x70009b25b8` | `0x230` | 1 | auth state-machine step: 14-way jump on the state at +0xc, running the idle handler that connects... | body read (batch main-039) |
| `0x70009b27f8` | `0x11c` | 1 | auth-state switch for kAuthWaitSessionConnect/kAuthSessionConnected(±Mobile) that clears the +0x4... | body read (batch main-039) |
| `0x70009b2914` | `0x9c` | 7 | auth-state name lookup over the 14-entry table at +`0x858`, reporting "unhandled state" out of range | body read (batch main-039) |
| `0x70009b2a9c` | `0x188` | 1 | auth UpdateIdle: waits `0x3c` ticks on the timer at +`0xf0` and connects to the authentication server | body read (batch main-039) |
| `0x70009b2c24` | `0x274` | 1 | SetState transition handler: measures elapsed time against the +`0x48` stamp and runs cleanup or se... | body read (batch main-039) |
| `0x70009b2e98` | `0x464` | 1 | OnAuthComplete: logs the mode and auth state (or registration complete) and drives the state machine | body read (batch main-039) |
| `0x70009b333c` | `0x1cc` | 1 | account-creation state machine: switches on the auth state and calls CPluginAuth::RegisterAccount | body read (batch main-039) |
| `0x70009b3508` | `0x1c4` | 1 | login state machine: walks the auth states and calls CPluginAuth::Login, reporting a disconnected... | body read (batch main-039) |
| `0x70009b36d4` | `0x80` | 1 | auth event handler: resolves the state name from the +`0x858` table and logs the SetState transition | body read (batch main-039) |
| `0x70009b3760` | `0xb4` | 4 | reads user name at +`0x228`, calls RecoverMLBTSUsername `f_70009b3814` | body read (batch 079) |
| `0x70009b3814` | `0x10c` | 2 | RecoverMLBTSUsername request: checks the session at +`0x30`/+`0x50` and calls the plugin's recover-us... | body read (batch main-039) |
| `0x70009b3920` | `0x10c` | 1 | ResetMLBTSPassword request: validates the session then calls the plugin's password-reset API | body read (batch main-039) |
| `0x70009b3a2c` | `0x120` | 1 | ChangePassword request: validates the session then calls the plugin's change-password API | body read (batch main-039) |
| `0x70009b4f7c` | `0x74` | 1 | calls `f_70009b7c80`, virtual +`0x100`, then msstore update `f_700097c460` | body read (batch 079) |
| `0x70009b5194` | `0x14` | 7 | vector check on +`0x4c0` tail-continuing at `f_70009b51a8`; 7 callers | body read (batch main-039) |
| `0x70009b526c` | `0x14` | 3 | vector check on +`0x4c0` tail-continuing at `f_70009b5280` | body read (batch main-039) |
| `0x70009b59b8` | `0x324` | 14 | starts a download: logs the URL, sets the If-None-Match header and records the internal/external... | body read (batch main-039) |
| `0x70009b5cdc` | `0x20` | 10 | sets the external download buffer (+`0x38` pointer, +`0x40` size) and logs the change | body read (batch main-039) |
| `0x70009b5cfc` | `0x20` | 4 | sets the internal download buffer (+`0x28` pointer, +`0x34` size) and logs the change | body read (batch main-039) |
| `0x70009b5dfc` | `0x294` | 1 | download completion slot: logs the result code on error or the downloaded file size and releases... | body read (batch main-039) |
| `0x70009b60f8` | `0x78` | 1 | initialises platform layer with `nn::nifm` handles, calls `f_700151eb2c` | body read (batch 079) |
| `0x70009b61c0` | `0x30` | 0 | tail-calls aligned allocator `f_700055a820` (MemAlign) | body read (batch 079) |
| `0x70009b620c` | `0x74` | 1 | allocates `0x110`-byte object, calls server.select parser `f_70009b6520` | body read (batch 079) |
| `0x70009b628c` | `0x184` | 1 | COnline setup/teardown: clears +`0x98` and the +`0x10` pair, then rebuilds the SDK network objects | body read (batch main-039) |
| `0x70009b643c` | `0xe4` | 2 | constructor: vtable from +`0x418`, calls server.select parser `f_70009b6520` | body read (batch 079) |
| `0x70009b6520` | `0x3d4` | 2 | handles a `"server.select"` message: marks +`0x91` and parses the server list into the object at +`0x408` | body read (batch main-039) |
| `0x70009b6a54` | `0x84` | 2 | logs the network burndown message at level `0xb4` and resets the connection via `f_700152485c` | body read (batch main-039) |
| `0x70009b6fc8` | `0xd8` | 0 | resume-from-suspend path: sets +`0x569`, notifies the +`0x70` object and calls ResumeFromSuspend | body read (batch main-039) |
| `0x70009b74d4` | `0x10c` | 1 | resolves session then calls CNetPlayer CreateAccount `f_70009a7b60` | body read (batch 079) |
| `0x70009b7638` | 0x8 | 0 | tail-calls the olAtomic lock routine `f_7001537d68` on the +`0xa0` sub-object | body read (batch main-039) |
| `0x70009b7640` | `0x434` | 1 | parses a `"server="` URL parameter with strncasecmp and stores the value in the +`0xd0` server list | body read (batch main-039) |
| `0x70009b7a74` | `0xdc` | 1 | one-time guarded comparison of value at +`0xed0`/+`0x88` | body read (batch 079) |
| `0x70009b8210` | `0x144` | 2 | per-frame online update: ProcessDeferredContexts plus the deferred-context, stats and service pol... | body read (batch main-039) |
| `0x70009b8458` | `0x508` | 1 | connection state update: reports connecting progress and advances the +`0x50` login object | body read (batch main-039) |
| `0x70009b8a9c` | `0x23c` | 1 | sends the BootStart message carrying build_version (build string `"v17.0"`) and returns success | body read (batch main-039) |
| `0x70009b9140` | `0xfc` | 2 | network burndown: logs the reset to SC_SERVER_DNS_STABLE, reloads `stats.bin` and restarts the DNS-... | body read (batch main-039) |
| `0x70009b92b0` | `0xb4` | 25 | constructor of the CNetHeap pool-buddy-1 object: sets +0x8/+`0x10`/+`0x18` and installs the vtable fr... | body read (batch main-040) |
| `0x70009ba1c0` | `0x20` | 0 | strncpy of `x1` into the `0x4000`-byte field at +`0xcc` (tail call to strncpy) | body read (batch main-040) |
| `0x70009ba1e0` | `0x20` | 0 | twin of `0x70009ba1c0`: `0x4000`-byte strncpy into the +`0xcc` buffer, 3 trap sites | body read (batch main-040) |
| `0x70009ba200` | `0xa0` | 3 | copies the string at +`0xcc` into the caller buffer with strncpy | body read (batch 080) |
| `0x70009ba2a0` | `0xa0` | 3 | copies the string at +`0xcc` into the caller buffer with strncpy | body read (batch 080) |
| `0x70009ba340` | `0x1e0` | 1 | decodes a buffer using key helper `f_70009ba520` and alphabet `f_7001539cf0` | body read (batch 080) |
| `0x70009ba640` | `0x1e0` | 3 | decodes a buffer using key helper `f_70009ba520` and alphabet `f_7001539e10` | body read (batch 080) |
| `0x70009bad58` | `0x178` | 1 | UpdateConnectingProgress bookkeeping: runs `f_70009baed0` then builds the connecting-screen progres... | body read (batch main-040) |
| `0x70009bb3b0` | `0x11c` | 1 | kInitiateForceExitNetDlg handler: checks the +0xc flag and moves the session along the force-exit... | body read (batch main-040) |
| `0x70009bb4cc` | `0xf8` | 1 | reads +`0x348`, builds NetDialogs, transitions state via `f_70009bd880` | body read (batch 080) |
| `0x70009bb5c4` | `0x16c` | 1 | CheckMaintenance step: rejects a null platform pointer, fires the maintenance check, then transit... | body read (batch main-040) |
| `0x70009bb730` | `0x10c` | 1 | auth-mode branch: reads the auth mode at [+`0xc0`]+`0xf8` and moves the session to state `0x13` | body read (batch main-040) |
| `0x70009bb83c` | `0x308` | 1 | ForceExitNetDlg handler: fire the force-exit dialog through NetDialogs, log success or error, the... | body read (batch main-040) |
| `0x70009bbd5c` | `0x210` | 1 | second ForceExit path: clears the NetDialogs entry after the +`0x348` lookup and logs the fire result | body read (batch main-040) |
| `0x70009bc150` | `0x4b0` | 1 | session-connect handler: probes `f_70009b73ac`/`f_70009b7454` and reports a failed network session co... | body read (batch main-040) |
| `0x70009bc600` | `0x1c0` | 2 | ForceExit dialog variant: sets the dialog up through `f_7001654444` and transitions into the error-... | body read (batch main-040) |
| `0x70009bc7c0` | `0xf0` | 1 | username-recovery flow: reads the NetDialogs fields and calls `f_70009b3814` to recover the MLBTS u... | body read (batch main-040) |
| `0x70009bc938` | `0x1c0` | 1 | ForceExit dialog variant through `f_7001654654`: log success or error and set the next state | body read (batch main-040) |
| `0x70009bcaf8` | `0xf0` | 1 | password-reset flow: reads the dialog fields and calls `f_70009b3920` to reset the MLBTS password | body read (batch main-040) |
| `0x70009bccdc` | `0x204` | 1 | ForceExit dialog variant through `f_70016550f8` with the kErrorPending bookkeeping | body read (batch main-040) |
| `0x70009bcee0` | `0x17c` | 1 | ChangePassword flow: fetches the new password from the net dialog and calls `f_70009b3a2c`, logging... | body read (batch main-040) |
| `0x70009bd190` | `0x204` | 1 | ForceExit dialog variant through `f_7001654ec0`, logging success or error before the transition | body read (batch main-040) |
| `0x70009bd394` | `0x434` | 1 | reconnect flow: leaves the tutorial, cancels the session state at +`0x88` and shows the network err... | body read (batch main-040) |
| `0x70009bd7c8` | `0xb8` | 1 | small force-exit helper: allocates `0x20` bytes, installs a TLS+`0x158` vtable and returns the dialog... | body read (batch main-040) |
| `0x70009bd880` | `0x2cc` | 35 | CNetSessionManager::SetState: names the new state in `x1`, logs the transition and stores it at +0x8 | body read (batch main-040) |
| `0x70009bdb4c` | `0x2d8` | 1 | deeplink request handler: stamps the +0x4 seen flag and switches on the request type at +0x0 | body read (batch main-040) |
| `0x70009bde70` | `0x110` | 0 | ProcessDeferredContexts: walks the service list at +`0x58` and runs each deferred context, logging... | body read (batch main-040) |
| `0x70009bdf80` | `0xd4` | 1 | same deferred-context runner, entered only when the state at +0x8 is `0x28` or `0x29` | body read (batch main-040) |
| `0x70009be054` | `0x4c` | 0 | OnExitNetDlg: resets the network object and transitions the session to state `0x2c` | body read (batch main-040) |
| `0x70009be180` | `0x10c` | 1 | reads +`0xed0`, calls `f_70009c019c`, tails state transition `0x15`/`0x1c` | body read (batch 080) |
| `0x70009be28c` | `0x88` | 0 | OnCheckedMaintenance callback: advances the session from state 9 to state 0xa | body read (batch main-040) |
| `0x70009be324` | 0xc | 0 | clears byte +`0x79` and transitions to state `0x20` | body read (batch 080) |
| `0x70009be350` | `0x10` | 0 | sets byte +`0x79` to 1 and transitions to state `0x20` | body read (batch 080) |
| `0x70009be360` | `0x5b4` | 0 | OnNetworkErrorDialogDismissed: a `0x2c`-case state switch that validates the session state and logs... | body read (batch main-040) |
| `0x70009be918` | `0xd8` | 0 | OnNetworkReconnectDialogDismissed: logs the call and branches on the +`0x88` dialog state (7) | body read (batch main-040) |
| `0x70009be9f0` | `0x17c` | 0 | QueuePendingEntitlementsCheck: walks the +`0x58` vector and queues each pending entitlement check | body read (batch main-040) |
| `0x70009bebac` | `0xfc` | 1 | ShowNetworkErrorDialog: builds the dialog through NetDialogs and logs success or error | body read (batch main-040) |
| `0x70009bef7c` | `0x14` | 2 | `std::vector` member access at +`0x4c0` that calls the length_error thrower `f_700000e650` when out of... | body read (batch main-040) |
| `0x70009bf010` | `0x40` | 1 | loads the server list: frontend/servers_local.xml first, then frontend/servers.xml through f_7000... | body read (batch main-040) |
| `0x70009bf050` | `0x3dc` | 2 | parses a server-list XML into the session server table (server/name/short_name/maintenance_loc/au... | body read (batch main-040) |
| `0x70009bf454` | `0xc0` | 1 | advances the server-selection handshake at +`0x140`: switch on 1/2/3 drives the DNS and config steps | body read (batch main-040) |
| `0x70009bf514` | `0xdc` | 1 | marks the server as selected (+`0x140` = 3) and resolves config.mlb.mlbtheshow.net | body read (batch main-040) |
| `0x70009bf5f0` | `0x178` | 1 | picks the saved server out of the list at +`0x88` and logs "Selected Server: %s" | body read (batch main-040) |
| `0x70009bf768` | `0xc0` | 2 | sets the selected-server index at +`0x80` and logs the new choice | body read (batch main-040) |
| `0x70009bf828` | `0x5c` | 1 | returns the +`0x51` string or the +`0x58` pointer when the +`0x50` field memcmp-matches "bypass", else 0 | body read (batch main-040) |
| `0x70009bf884` | `0xa8` | 2 | resolves the cert/prod environment string at +`0x964` and hands it to the server selector `f_70009bf5f0` | body read (batch main-040) |
| `0x70009bfe70` | `0x1b8` | 0 | builds the host name with snprintf `"mlb%d"` and falls back to the development endpoint | body read (batch main-040) |

</details>
<details>
<summary><code>0x70009c0000</code> – <code>0x70009fffff</code> · 285 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x70009c0040` | `0x15c` | 0 | server-list refresh: stamps +`0x140` = 3 and re-parses frontend/servers_local.xml then frontend/ser... | body read (batch main-040) |
| `0x70009c0710` | `0x20` | 4 | `std::vector` index guard for the container at +`0x4c0`; throws length_error through `f_700000e650` | body read (batch main-040) |
| `0x70009c0c10` | `0xa4` | 2 | cert-download step: switches on the +0x8 state (1/2/3) and runs the client_trust/client_cert inst... | body read (batch main-040) |
| `0x70009c0cb4` | `0xfc` | 1 | checks for `client_cert.txt` and `client_trust.txt` and starts the downloader when either is missing | body read (batch main-040) |
| `0x70009c0f10` | `0x3ec` | 1 | CCertDownloader download step: formats the `"mlb%02d"` cert URL, logs the attempt and issues the re... | body read (batch main-040) |
| `0x70009c1324` | `0x1b8` | 0 | CCertDownloader response handler: marks +`0x20` done, copies the response body and logs the null/ze... | body read (batch main-040) |
| `0x70009c1508` | `0x128` | 1 | lazy singleton init guarded by `__cxa_guard_acquire`, reads +`0xc80`/+`0xc88` | body read (batch 080) |
| `0x70009c1ad0` | `0x4c` | 2 | destructor: installs vtable from +`0x5a0` and frees the +`0x10` pointer | body read (batch 080) |
| `0x70009c1d50` | `0xd0` | 1 | registers the ARENALOGIC/UTILS script constants: binds the +`0x720` and +`0x7d0` pointers into the ta... | body read (batch main-040) |
| `0x70009c1e20` | `0x6c0` | 0 | tokenizes the list body while tracking CURRENT_LIST_IDX and appending each element's text | body read (batch main-040) |
| `0x70009c2514` | `0x24` | 0 | deleting destructor: calls `f_70009c2510` then frees | body read (batch 080) |
| `0x70009c2538` | `0x264` | 1 | builds the OnlineQueryView screen: creates the DiamondDynasty/HotBar widgets and wires their call... | body read (batch main-040) |
| `0x70009c279c` | `0x3e4` | 0 | parses key/value text with strcmp and atof into a container | body read (batch 080) |
| `0x70009c2c80` | `0xc0` | 2 | compares two small-string objects with memcmp | body read (batch 080) |
| `0x70009c2d40` | `0xacc` | 0 | walks the utliff/tliff table emitting `"[%d].%s]"` and `".VCOUNT]"` keys into the output buffer | body read (batch main-040) |
| `0x70009c380c` | 0xc | 1 | returns the object's name pointer at +`0x67d` ("OnlineQueryView") | body read (batch main-040) |
| `0x70009c396c` | `0x50` | 1 | allocates a `0x1360`-byte online pool view via `f_70009d3c20` | body read (batch 080) |
| `0x70009c39bc` | `0x64` | 1 | OnlineQueryView shutdown: logs "SHUTTING DOWN ONLINEQUERYVIEW" and releases the +`0x1b8` pointer | body read (batch main-040) |
| `0x70009c3a30` | `0xf64` | 1 | registers the big script constant table (LEAGUELOGIC, NETWORK_STORE, NP_USERNAME, BESTUSERNAME...... | body read (batch main-040) |
| `0x70009c4994` | `0x108` | 0 | writes the "Roster Update" popup record: fills a `0x200`-byte struct and fwrites it out | body read (batch main-040) |
| `0x70009c4ad0` | `0x2c4` | 2 | clears the online controllers on a lost connection: sets the +`0x215` cancel flag and the +`0x250` re... | body read (batch main-040) |
| `0x70009c4d94` | `0x74` | 0 | network reboot completion: logs "Network Reboot Complete" and tears down the session object at +`0xa0` | body read (batch main-040) |
| `0x70009c4e40` | `0x8c` | 0 | checks the roster through `f_70009a375c` after `f_70009d5390`/`f_70008dc780` | body read (batch 080) |
| `0x70009c4ecc` | `0x50` | 0 | sets byte +`0xcf1` and dispatches event `0x23` on `stats.bin` read | body read (batch 080) |
| `0x70009c4f1c` | `0x6c` | 0 | clears the +`0xcf1` flag and checks for a Live Roster update, logging "Live Roster" | body read (batch main-040) |
| `0x70009c4fdc` | `0x58` | 0 | attribute name test: returns 1 when the string at `x3` equals "lock" | body read (batch main-040) |
| `0x70009c50b0` | `0xb8c` | 0 | attribute-table walker reading continue/no_warn/stash/child directives and routing to the bail sc... | body read (batch main-040) |
| `0x70009c5d74` | `0x128` | 0 | compares a name with two string tables via strcmp, returns 6 | body read (batch 080) |
| `0x70009c6014` | `0x5c` | 0 | reads UCCHALLENGE_IS_NEW and has_payout from the attribute table and returns the resulting int | body read (batch main-040) |
| `0x70009c6070` | `0x20` | 0 | runs `f_70009b7c80` then the redeem_all script command | body read (batch 080) |
| `0x70009c6090` | `0x174` | 0 | walks the Entitlements table and applies each entitlement's use_count | body read (batch main-040) |
| `0x70009c6204` | `0x180` | 0 | OnlineQueryView::WaitSync: logs the COMPLETE1/2/3 markers while polling the sync counter | body read (batch main-040) |
| `0x70009c6384` | `0x24` | 0 | OnlineQueryView::Flush: logs the flush and returns 0 | body read (batch main-040) |
| `0x70009c63a8` | `0x3b0` | 0 | OnlineQueryView::CancelReady: sets the host/peer cancel states to kCancelling and logs the ready-... | body read (batch main-040) |
| `0x70009c6854` | `0xcc` | 0 | converts the first argument with atoi and strlen into a saved value | body read (batch 080) |
| `0x70009c6920` | `0x1c4` | 0 | parses a name/value pair with strcmp and atoi into the config object | body read (batch 080) |
| `0x70009c6ae4` | `0x24` | 1 | calls LoadRosterFileFromDisk on the +`0x290` object with NULL | body read (batch 080) |
| `0x70009c6b28` | `0x38` | 0 | StartCertDownload: logs the call and kicks the cert downloader object at +`0xd8` | body read (batch main-040) |
| `0x70009c6cd0` | `0xb4` | 0 | stores atoi(argument) at +`0xd50` and reads +`0xd60` | body read (batch 080) |
| `0x70009c6e18` | `0x15c` | 0 | parses an unsigned 64-bit value with strtoull into the config | body read (batch 080) |
| `0x70009c7230` | `0x328` | 1 | resolves an audio "value" attribute and re-points it to the standard master voice, logging the re... | body read (batch main-040) |
| `0x70009c75f8` | `0x1c8` | 0 | parses an "entry" attribute pair from the state buffer and stores the value string | body read (batch main-040) |
| `0x70009c77c0` | `0x430` | 1 | second-level entry path: parses entry/value pairs and re-inserts them into the attribute table | body read (batch main-040) |
| `0x70009c7bf0` | `0x2b0` | 0 | third-level entry path: parses nested entry/value pairs into the attribute table | body read (batch main-040) |
| `0x70009c7ea0` | `0x258` | 0 | reads the utliff/tliff localisation entries from the attribute table and copies their values | body read (batch main-040) |
| `0x70009c80f8` | `0x268` | 1 | parses indexed `"entry[%d]"` keys and writes each value into the table | body read (batch main-040) |
| `0x70009c8360` | `0x218` | 1 | single-level entry handler: parses the entry attribute and stores its value string | body read (batch main-040) |
| `0x70009c8578` | `0x1dc` | 1 | value-only attribute handler: decodes the value string and stores it in the table | body read (batch main-040) |
| `0x70009c8754` | `0x1e0` | 1 | second value-only handler with a longer numeric conversion path before storing | body read (batch main-040) |
| `0x70009c8934` | `0x21c` | 1 | value handler with a `0xf0`-byte frame: decodes a nested value list into the attribute table | body read (batch main-040) |
| `0x70009c8b50` | `0x21c` | 1 | attribute-list getter: takes element 0 of the array at `x3` and copies its "value" text (strlen + m... | body read (batch main-041) |
| `0x70009c8d6c` | `0x21c` | 1 | second inlined copy of the "value" attribute getter; same strlen/memmove copy, reached from the p... | body read (batch main-041) |
| `0x70009c8f88` | `0x234` | 1 | third copy of the "value" getter, keeping element 0 in `x20`; copies the attribute text into `x0` | body read (batch main-041) |
| `0x70009c91bc` | `0x224` | 1 | fourth copy of the "value" getter, with an extra early-out branch before the copy is performed | body read (batch main-041) |
| `0x70009c978c` | `0x2b4` | 0 | looks the "OnlineQueryView" node up by name (`f_70007de56c`) and copies its value text; 692B, two t... | body read (batch main-041) |
| `0x70009c9e40` | `0x2a0` | 0 | converts a script argument with atoi then applies `f_70007df6f8`/`f_70007dbe00` | body read (batch 080) |
| `0x70009cb84c` | `0x174` | 1 | atoi plus basic_string handling: parses an integer string field | body read (batch 080) |
| `0x70009cb9c0` | `0x298` | 0 | parses an integer and a basic_string into the config | body read (batch 080) |
| `0x70009cbd28` | `0x68` | 0 | invokes a slot on the +`0xd70` object and logs a focus failure | body read (batch 080) |
| `0x70009cbe2c` | `0xb0` | 0 | parses an integer argument and applies `f_7000aa6248` and `f_70004c79c0` | body read (batch 080) |
| `0x70009cbedc` | `0xb8` | 0 | compares the argument string with "normal" (strcmp) and calls `f_7000aa56c0` / `f_70004c7270`; returns 0 | body read (batch main-041) |
| `0x70009cbf94` | `0x64` | 0 | converts an argument with atoi and passes it to `f_7000a31784` | body read (batch 080) |
| `0x70009cbff8` | `0x70` | 0 | atoi argument into `f_7000a31798` and clears byte +`0x69e` | body read (batch 080) |
| `0x70009cc068` | `0xb8` | 0 | handles the "check"/"clear" strings: strcmp dispatch, then clears the byte at +`0x69e`; returns 0 | body read (batch main-041) |
| `0x70009cc120` | `0x2d8` | 0 | parses a string argument with atoi then calls `f_70008e0510` | body read (batch 080) |
| `0x70009cc3f8` | `0x33c` | 0 | fills the secondary position/role table from the `"sec_positions"`, `"sec_roles"` and `"two_way"` attri... | body read (batch main-041) |
| `0x70009cc734` | `0x138` | 0 | reads the "value" attribute of the +`0x160` sub-object (`x20` = `LD64[x8 + 0x10]`) and applies it via f... | body read (batch main-041) |
| `0x70009cc86c` | `0xf4` | 0 | reads the "value" attribute, defaulting `x20` to 0 when it is absent, then stores it with `f_7000a65090` | body read (batch main-041) |
| `0x70009cc960` | `0xf4` | 0 | duplicate of the previous "value" reader with the same callee set; 244B, 71 lines | body read (batch main-041) |
| `0x70009cca54` | `0xd4` | 0 | reads "value" through the +`0x160` object into a zeroed stack temp and stores it via `f_7000a65090`;... | body read (batch main-041) |
| `0x70009ccbcc` | `0xac` | 0 | reads the "value" attribute of the +`0xf18` node and bails out to return 0 when the element pointer... | body read (batch main-041) |
| `0x70009ccc78` | `0x384` | 0 | large argument parser: atoi and basic_string into a container | body read (batch 080) |
| `0x70009ccffc` | `0xb24` | 1 | parses the six team colour keys (primary/secondary hue, saturation, brightness) with atoi out of... | body read (batch main-041) |
| `0x70009cdb20` | `0x560` | 0 | resolves a telemetry attribute name and logs "No matching value for %s, not sending telemetry" wh... | body read (batch main-041) |
| `0x70009ce080` | `0x994` | 0 | validates an entered text length against min/max and raises the "Error" box with the length messa... | body read (batch main-041) |
| `0x70009cea14` | `0x90` | 1 | validates a string entry via `f_700088fec0`/`f_700089067c` and changes focus | body read (batch 080) |
| `0x70009ceae0` | `0xc8` | 0 | validates an option index (out-of-range message) then sets the option | body read (batch 080) |
| `0x70009cebc8` | `0xb4` | 0 | converts one argument with atoi then calls `f_70008bbd80` | body read (batch 080) |
| `0x70009cec7c` | `0xb4` | 0 | converts one argument with atoi then calls `f_70008bbd80` (second variant) | body read (batch 080) |
| `0x70009ced30` | `0x144` | 0 | maps a direction attribute via strcasecmp on "RIGHT"/"LEFT"/"DOWN" and drives the ui move helpers | body read (batch main-041) |
| `0x70009cee74` | `0x174` | 0 | second direction reader: zeroes its 16-bit stack slots then resolves "RIGHT"/"LEFT"/"DOWN" with s... | body read (batch main-041) |
| `0x70009cefe8` | `0x48` | 0 | optional argument through atoi into `f_70005e6b40` | body read (batch 080) |
| `0x70009cf060` | `0x58` | 0 | reads the singleton via `f_70008dc780` and stores atoi(argument) | body read (batch 080) |
| `0x70009cf0b8` | `0x11c` | 0 | parses an argument string into the `f_70008dc780` object via atoi | body read (batch 080) |
| `0x70009cf1d4` | `0x11c` | 1 | parses an argument string into the `f_70008dc780` object via atoi | body read (batch 080) |
| `0x70009cf948` | `0x364` | 0 | BranchOnDynamicPanel: switches the dynamic panel source among featured/play/collect/packs and res... | body read (batch main-041) |
| `0x70009cfcac` | `0x34` | 0 | stores atoi(argument) at +`0xe60` | body read (batch 080) |
| `0x70009cfce0` | `0x67c` | 0 | writes the Dynamic_Panel script args (panel_index, destination_index, second_content, info_text)... | body read (batch main-041) |
| `0x70009d0570` | `0xe4` | 1 | profile-update dispatcher: atoi of the profile type, logs "Trying to update invalid profile type[... | body read (batch main-041) |
| `0x70009d066c` | `0x3b4` | 0 | FileLoadAndStash completion: strcasecmp against "GAMEDATA", allocates the buffer with operator ne... | body read (batch main-041) |
| `0x70009d0a28` | `0x1f0` | 0 | reads the +`0xed8` online manager and copies its "SessionId" field into the object with memmove | body read (batch main-041) |
| `0x70009d0c50` | `0x1f0` | 0 | handles the `"Challenge_Failed"` online event: clears the +`0x30` byte and tail-dispatches the +`0x38`... | body read (batch main-041) |
| `0x70009d0ef8` | `0x94` | 0 | copies the "MatchId" of the current league match into +`0x168`; returns 0 when either lookup fails | body read (batch main-041) |
| `0x70009d10e4` | `0x80` | 0 | parses a boolean attribute: strcasecmp against "false" plus a second literal, then updates the +0... | body read (batch main-041) |
| `0x70009d1164` | `0x64` | 0 | case-insensitive compare with a literal table, result stored at +`0xee8` | body read (batch 080) |
| `0x70009d1228` | `0x90` | 0 | when the co-op lobby is in state 4, calls the CoOpLobby methods | body read (batch 080) |
| `0x70009d12b8` | `0x60` | 0 | CoOpLobby state-4 check then `f_7000b72594` and `f_7000b7302c` | body read (batch 080) |
| `0x70009d1318` | `0xcc` | 0 | atoi argument into the CoOpLobby via `f_7000b70a20` | body read (batch 080) |
| `0x70009d13e4` | `0x5c` | 0 | CoOpLobby state-4 check then `f_7000b70e5c` | body read (batch 080) |
| `0x70009d1440` | `0x6c` | 0 | CoOpLobby state-4 check then `f_7000b70e54` and `f_7000b74020` | body read (batch 080) |
| `0x70009d14ac` | `0x50` | 0 | returns whether the CoOpLobby field +`0x104` equals 5.0 | body read (batch 080) |
| `0x70009d15c0` | `0x7c` | 0 | CoOpLobby helper passing two arguments to `f_7000b6e1f4` | body read (batch 080) |
| `0x70009d163c` | `0x58` | 0 | CoOpLobby state-4 gate then reads one of its fields | body read (batch 080) |
| `0x70009d1694` | `0x80` | 0 | on CoOpLobby state 4, exits the screen via `f_7000b7302c`/`f_70009d9234` | body read (batch 080) |
| `0x70009d1748` | `0xc4` | 0 | starts the Co-Op find-opponents flow when the lobby is state 4 | body read (batch 080) |
| `0x70009d1974` | `0x1bc` | 0 | CallGroup helper: logs "ScreenSet is null for %d to call CallGroup %s" when the screen set is mis... | body read (batch main-041) |
| `0x70009d1b30` | `0x1d8` | 0 | GenerateRandomNum command: atoi of the bounds and a draw from `std::uniform_int_distribution` over... | body read (batch main-041) |
| `0x70009d1d08` | `0x220` | 0 | fills an OnlineQueryView team record from the team_id / division_id / league_id / is_mlb / celebr... | body read (batch main-041) |
| `0x70009d1fb0` | `0x1f0` | 0 | parses the `"dyn_tiles"` JSON list; logs "json parse failed for %s" and starts the commerce catalog... | body read (batch main-041) |
| `0x70009d21a0` | `0x54` | 0 | writes the "platform" attribute and `"content_update_type"` = `"LIVE_ROSTERS"` into the config node;... | body read (batch main-041) |
| `0x70009d21f4` | `0x24c` | 0 | reads the GLOBAL/playnow_settings tuning (coeff_f1a, coeff_f2a, coeff_f3a) out of the config into... | body read (batch main-041) |
| `0x70009d2440` | `0xe8` | 0 | queues the HIGH_PRIORITY_NEWS items by news_items.item[%d].screen_duration and then calls ShowTop... | body read (batch main-041) |
| `0x70009d2528` | `0x358` | 0 | serialises the pitcher rotation into sp_slot_%d / releiver_slot_%d / closer_slot_%d keys with snp... | body read (batch main-041) |
| `0x70009d2880` | `0x3c` | 0 | writes the `"team_id"` attribute from the team id returned by `f_700065f168`; returns 0 | body read (batch main-041) |
| `0x70009d28bc` | `0xb8` | 0 | writes the "platform"/"player" attributes from the league player record (+`0x1a0`) into the node at... | body read (batch main-041) |
| `0x70009d2974` | `0x1e0` | 0 | picks the event list branch (ARENA or LEAGUE) from the +`0xca0` mode and writes event_type_string /... | body read (batch main-041) |
| `0x70009d2b60` | `0x108` | 0 | writes the `"mission_id"` attribute from the +`0xd50` dword of the mission record; returns 0 | body read (batch main-041) |
| `0x70009d2c68` | `0x94` | 0 | InventoryView trace block: logs "InventoryView START" / "InventoryView END" around SaveUserInvent... | body read (batch main-041) |
| `0x70009d2cfc` | `0x158` | 0 | InventoryClient trace block: logs "InventoryClient START"/1/2 and sends the mode, templates and v... | body read (batch main-041) |
| `0x70009d2e54` | `0xa0` | 0 | writes the `"league_id"` and `"league_game_id"` attributes from the league record; returns 0 | body read (batch main-041) |
| `0x70009d2ef4` | `0x9c` | 0 | resolves the "screen"/`"SCREEN_TEX"` texture against the +`0x160` object and applies it via `f_7000a8a844` | body read (batch main-041) |
| `0x70009d2f90` | `0x360` | 0 | fills a DYNAMIC_PANELS "Tiles" entry: platform_product_id, type and the "sale" flag from the +0xe... | body read (batch main-041) |
| `0x70009d32f0` | `0x124` | 0 | copies the new_tile_ids list into dyn_tile_ids under the DYNAMIC_PANELS/general node | body read (batch main-041) |
| `0x70009d3430` | `0x200` | 0 | writes the equipment prop set (grp_luid, kit_id, cat_id) from the player equipment record at +`0x550` | body read (batch main-041) |
| `0x70009d3630` | `0x2c8` | 0 | serialises the item_ids list as text through the `std::ostream` helpers after resolving the +`0x730`... | body read (batch main-041) |
| `0x70009d38f8` | `0x90` | 1 | writes the AccountLink `"valid_seconds"` from time() into the +`0xec8` field; first copy of the pair | body read (batch main-041) |
| `0x70009d3988` | `0x90` | 0 | identical second copy of the AccountLink valid_seconds writer (time() into +`0xec8`), reached from... | body read (batch main-041) |
| `0x70009d3a18` | `0xa8` | 0 | writes the DD_TEAM_INFO `"player_id"` from the +`0xa658` slot of the +`0x318` DD team block | body read (batch main-041) |
| `0x70009d3ac0` | `0x5c` | 0 | looks up the child named "Rooster" in the OnlineQueryView tree at +`0xf18` and writes its value out | body read (batch main-041) |
| `0x70009d3b1c` | `0x104` | 0 | reads Program_Info/Program_Group_Name into the program_group_name node and resolves the "program"... | body read (batch main-041) |
| `0x70009d3c20` | `0x388` | 1 | pool report: logs "ONLINE POOL[%d] - %s" per pool and walks the transaction list via `f_70009e071c`... | body read (batch main-041) |
| `0x70009d3ff0` | `0x570` | 2 | OnlineQueryView slot 0: installs the +`0x7e8`/+`0x10` sub-object pointer at `x0` and runs the ONLINE PO... | body read (batch main-041) |
| `0x70009d468c` | 0x8 | 0 | thunk: subtracts 8 from `x0` and tail-calls the OnlineQueryView slot-0 method at `0x70009d3ff0` | body read (batch main-041) |
| `0x70009d46a0` | `0x4cc` | 1 | OnlineQueryView slot 10: stashes the ready-state config flags and reports the length of the produ... | body read (batch main-041) |
| `0x70009d4b6c` | `0x58` | 4 | sets the host-ready state field +`0x24c` and logs the transition with the state name from the +`0xb2`... | body read (batch main-041) |
| `0x70009d4bc4` | `0x58` | 3 | peer-ready twin of `0x70009d4b6c`: compares +`0x250` and logs with the same state-name table; 4 callers | body read (batch main-041) |
| `0x70009d4c1c` | `0x8c` | 11 | reader of the "value" attribute under +`0x160`: builds a `0x70`-byte node and applies it through f_70... | body read (batch main-041) |
| `0x70009d4ca8` | 0x8 | 0 | thunk: subtracts 8 from `x0` and tail-calls the slot-10 method `f_70009d46a0` (vtable `0x700219eac8` sl... | body read (batch main-041) |
| `0x70009d4cb0` | `0x2c` | 0 | slot 11: calls `f_70007df4d0` on +0x8, then stores a dword into the league singleton's +`0x2b8` field | body read (batch main-041) |
| `0x70009d4cdc` | `0x28` | 0 | twin of `0x70009d4cb0` without the +0x8 adjust: still writes the +`0x2b8` dword of the league singleton | body read (batch main-041) |
| `0x70009d4d04` | `0xcc` | 6 | logs the allocator memory report: last call mem delta, total allocated / free / allocated space;... | body read (batch main-041) |
| `0x70009d4dd0` | `0x550` | 1 | walks the ArchetypeItems and PerkItems lists and applies the UNSEEN_ITEMS item results; 1360B | body read (batch main-041) |
| `0x70009d57c0` | `0x58` | 3 | logs "Network Reboot Complete" and restarts the online network burndown; returns 0xd | body read (batch main-041) |
| `0x70009d5824` | `0x1f44` | 2 | OnlineQueryView slot 12: the 8004B front-end/bail-reconnect handler that rebuilds the menu tree a... | body read (batch main-041) |
| `0x70009d7938` | 0x8 | 1 | thunk: moves `x0` back 8 bytes and tail-calls the slot-12 handler `f_70009d5824` | body read (batch main-041) |
| `0x70009d7940` | `0x8e4` | 1 | ready-state machine step: handles kReadyIdle and drives the UI ready/sync transitions plus the ne... | body read (batch main-041) |
| `0x70009d83a4` | `0x358` | 2 | refreshes the high-priority news ticker: reads vcount/delay/screen_duration per item and hides th... | body read (batch main-041) |
| `0x70009d86fc` | `0x2d4` | 1 | refreshes the dynamic tile view (dynamic_tiles.view vs view_mobile) and clears the +`0xcf3` byte | body read (batch main-041) |
| `0x70009d89d0` | `0x3ac` | 1 | handles a lost opponent connection: logs "CONNECTION WITH OPPONENT LOST!" then clears the online... | body read (batch main-041) |
| `0x70009d8d7c` | `0x468` | 2 | OnlineQueryView::ProcessUIEvent: logs event/controller/screen, handles host and peer sync and the... | body read (batch main-041) |
| `0x70009d9670` | `0x1fc` | 0 | OnlineQueryView slot 16: loops over the active "Service" entries and shuts each one down; 508B | body read (batch main-041) |
| `0x70009d986c` | `0x158` | 2 | checks flag +`0xcf0` then builds the dd_NavDimaondDynasty_BETA path | body read (batch 081) |
| `0x70009d99c4` | `0x390` | 1 | tests whether the current screen is a Diamond Dynasty nav screen by strcmp on the dd_Nav* / ol_Bo... | body read (batch main-041) |
| `0x70009d9d5c` | `0x4f4` | 1 | loads the Online\Leagues\lg_Events screen data and switches the online mode | body read (batch main-041) |
| `0x70009da680` | `0xf0` | 1 | matches a screen name against ol_ChallengeList/Request/Review/Status, ol_FriendList and ol_Univer... | body read (batch main-041) |
| `0x70009da770` | `0x3ec` | 0 | OnlineQueryView slot 2 (OnScreenEnter): sets the host/peer cancel state fields and reads kReadyCa... | body read (batch main-041) |
| `0x70009dab5c` | `0x24c` | 2 | screen-exit bookkeeping for the "GameBoot" screen: records time_on_screen and copies the screen n... | body read (batch main-041) |
| `0x70009dada8` | `0x100` | 1 | OnlineQueryView slot 6: opens the on-screen "Keyboard" for text entry and runs the exit routine f... | body read (batch main-041) |
| `0x70009daea8` | `0x14c` | 0 | builds the "In RTTS, %s %s %s" telemetry context line from the Road-to-the-Show career state | body read (batch main-041) |
| `0x70009daff4` | `0x2c` | 0 | sends the "In PostSeason" telemetry event with id 0xf through `f_70009b45d0` | body read (batch main-041) |
| `0x70009db020` | `0x2b0` | 0 | formats the franchise context line "In Franchise, %s, %s, %d-%d, %s in %s." from the record and d... | body read (batch main-041) |
| `0x70009db7f8` | `0x108` | 3 | maps the bail option text (ignore / bail_screen / bail_online / cancel / continue / ignore_ddt) t... | body read (batch main-041) |
| `0x70009db900` | `0x710` | 0 | fills the team/organisation info block from the +`0x158` singleton, with "null" and "with the organ... | body read (batch main-041) |
| `0x70009dc608` | `0xcc` | 0 | ReceiveUIEvent: when the +`0xa98` view's +`0x18c` is set, logs the event and forwards it to `f_70015386d0` | body read (batch main-041) |
| `0x70009dc6d4` | `0x1f0` | 0 | OnlineQueryView slot 7 (OnEvent): guards on the +`0xcd8` byte, then logs and forwards the event, us... | body read (batch main-041) |
| `0x70009dc920` | `0x90` | 41 | shared "value" attribute reader over the +`0xf18` node used by 41 writers; stashes the value then a... | body read (batch main-041) |
| `0x70009dcad0` | `0x70` | 4 | clears the three qwords at the destination and reads the "value" of the +`0x160` child into `x0` | body read (batch main-041) |
| `0x70009dcb40` | `0x230` | 1 | formats a `"%s_%s%d"` lookup key with snprintf and resolves it through `f_70007df6f8` / `f_70009de510` | body read (batch main-041) |
| `0x70009dd5d8` | 0xc | 0 | returns the OnlineQueryView object plus `0x67d` (name/string view accessor) | body read (batch main-041) |
| `0x70009dd5e4` | 0xc | 0 | same +`0x67d` OnlineQueryView accessor reached through vtable `0x700219eac8` slot 4 | body read (batch main-041) |
| `0x70009ded50` | `0x1b4` | 3 | `std::__1::uniform_int_distribution` operator(): reduces the random draw into the [lo,hi] range at... | body read (batch main-041) |
| `0x70009df600` | `0x7b8` | 2 | fills the CoOpLobby lineup entries (local, remote1, remote2) and appends the captain_id with spri... | body read (batch main-041) |
| `0x70009e0110` | `0x4c0` | 1 | builds a CoOpLobby request once `f_70008dc780` returns an object | body read (batch 081) |
| `0x70009e071c` | `0xe6c` | 1 | fills the online transaction-name table (26 entries from AllStarVoting to FriendsList) into the o... | body read (batch main-041) |
| `0x70009e1680` | `0x290` | 0 | slot 2 of the Friend Request message type: stamps time(), compares the payload and forwards the r... | body read (batch main-041) |
| `0x70009e1910` | `0x330` | 1 | client push-notification dispatcher: reports unmatched types and refreshes the friend list, troph... | body read (batch main-041) |
| `0x70009e1c40` | `0x670` | 1 | Friend Request body: builds and compares the request blob (memcmp/strlen) and files it into the f... | body read (batch main-041) |
| `0x70009e22b0` | `0x220` | 1 | parses a presence record: Username, DisplayText, AcctIdStr and OnlinePlatform into the contact st... | body read (batch main-041) |
| `0x70009e24d0` | `0x40c` | 1 | parses a league chat/news push (username, type_id, message_time, sender_platform_id, team_id, tex... | body read (batch main-041) |
| `0x70009e28dc` | `0x140` | 1 | applies a stubs/wallet reward update: reads stubs_earned and stubs_platform from the type-3 payload | body read (batch main-041) |
| `0x70009e2a1c` | `0x178` | 1 | builds a system_error/error_info record: strtol of the code plus the `nn::err::ErrorCode` display_m... | body read (batch main-041) |
| `0x70009e2f10` | `0x20` | 5 | throws the libc++ "vector" length_error through `f_700000e650` after adding `0x4c0`; exception helper | body read (batch main-041) |
| `0x70009e3154` | `0x48` | 2 | shows the online icon bar: logs "Iconbar:Online icons are shown" and calls HideExtraInfo | body read (batch main-041) |
| `0x70009e319c` | `0x38` | 1 | logs "Iconbar:Regular screen sets are now set to shown" and sets the +0x8 byte on the icon-bar ob... | body read (batch main-041) |
| `0x70009e31d4` | `0xa4` | 1 | unselects the online icons: logs it, clears the +0x9 byte and moves focus to NOFOCUS | body read (batch main-041) |
| `0x70009e32c0` | 0x4 | 1 | COnlineSimulator slot 0: tail-calls the base destructor/cleanup `f_70007e10f0` | body read (batch main-041) |
| `0x70009e33d8` | `0x1e4` | 1 | runs the online simulation step: logs ONLINE SIMULATION STARTED / kSimCheckedInAway and advances... | body read (batch main-041) |
| `0x70009e35bc` | 0xc | 0 | returns the COnlineSimulator object plus `0xb5c` (class-name accessor, 12 bytes) | body read (batch main-041) |
| `0x70009e36f0` | `0xcc` | 0 | builds the `"arena_quests.fight"` service request: mode byte `0x24` plus a two-character code at `sp`+0... | body read (batch main-041) |
| `0x70009e37bc` | `0x150` | 0 | writes the conquest request fields terr_id, terr_from, action, uuid and skill_level from the +0x1... | body read (batch main-041) |
| `0x70009e390c` | `0x94` | 1 | vtable slot 3: checks +`0x24` mode 4 and runs the service | body read (batch 081) |
| `0x70009e39a0` | 0x4 | 0 | virtual destructor stub: tail operator delete for CChallengeModuleConquestFight (4 bytes) | body read (batch main-041) |
| `0x70009e39a4` | 0xc | 0 | returns the CChallengeModuleConquestFight object plus `0x103` (class-name accessor, 12 bytes) | body read (batch main-041) |
| `0x70009e39b0` | 0xc | 0 | returns the CChallengeModuleSimulate object plus `0x318` (class-name accessor, 12 bytes) | body read (batch main-041) |
| `0x70009e39bc` | 0xc | 0 | returns the CChallengeModuleSync object plus `0xb4b` (class-name accessor, 12 bytes) | body read (batch main-041) |
| `0x70009e3a90` | `0x300` | 1 | builds the stadium and weather settings block from the keys stadium, broadcastTheme and retractab... | body read (batch main-042) |
| `0x70009e3d90` | `0x188` | 2 | parses one player-settings key/value pair: compares the key against stadium/timeOfDay/cloudCover... | body read (batch main-042) |
| `0x70009e4164` | `0x128` | 1 | guards on the +`0x20` flag then parses the CNETDOWNLOAD buffer | body read (batch 081) |
| `0x70009e428c` | `0x25c` | 1 | parses the server maintenance block: message, patch_notes_uri, currently_under_maintenance and st... | body read (batch main-042) |
| `0x70009e44e8` | `0x44` | 0 | deleting-destructor thunk: installs the vtable from +`0x8d0`, then frees the +0x8 member | body read (batch main-042) |
| `0x70009e452c` | `0x44` | 0 | second deleting-destructor thunk with the same +`0x8d0` vtable fixup; releases the +0x8 member and... | body read (batch main-042) |
| `0x70009e4650` | `0x174` | 3 | hex-encodes and sends the mobile auto-login request via `f_70009e47c4` | body read (batch 081) |
| `0x70009e47c4` | `0x15c` | 5 | once-guarded init running string escaping and reading +`0xc80`/+`0xc88` | body read (batch 081) |
| `0x70009e4a30` | `0x240` | 1 | hex-encodes the request built from the +0x8 vector | body read (batch 081) |
| `0x70009e504c` | `0x318` | 1 | parses a device-info JSON document with atomic refcounts at +`0xc80`/+`0xc88` | body read (batch 081) |
| `0x70009e53f0` | `0x3f0` | 1 | CDeviceInfo::ParseJsonData: reads the mlbts_cred entry's key_id, device_id and pub_key and logs a... | body read (batch main-042) |
| `0x70009e57e0` | `0x310` | 2 | serialises the device credential entries (key_id, device_id, pub_key) back into JSON with the quo... | body read (batch main-042) |
| `0x70009e5fe8` | `0x18` | 3 | `std::vector` range helper: throws the length_error path for the vector at +`0x4c0` | body read (batch main-042) |
| `0x70009e6458` | `0x1b8` | 2 | CPluginAuth::RegisterAccount: returns early when the +`0x38` session is not connected, else arms th... | body read (batch main-042) |
| `0x70009e6610` | `0x7c` | 2 | CPluginAuth::SetState: when +`0x5c` differs from the new state, logs the transition and stores it back | body read (batch main-042) |
| `0x70009e668c` | `0x15c` | 2 | CPluginAuth::Login: guards on the +`0x38` session, then sets +`0x5c` and stores the new code at +`0x158` | body read (batch main-042) |
| `0x70009e67e8` | `0x170` | 1 | CPluginAuth::RecoverMLBTSUsername: validates the session, clears the +`0x1d8` buffer and sets the +... | body read (batch main-042) |
| `0x70009e6958` | `0x170` | 1 | reset-password request: same session guard as recover-username but clears the +`0x160` buffer befor... | body read (batch main-042) |
| `0x70009e6ac8` | `0x18c` | 1 | change-password request: session guard, clears the +`0x1f0` buffer and arms the request state at +0... | body read (batch main-042) |
| `0x70009e6cf0` | `0x54` | 0 | auth state setter: clears the +`0x248` flag, logs the CPluginAuth state change and writes +`0x5c` | body read (batch main-042) |
| `0x70009e6d44` | `0x5c` | 0 | session-guarded state setter: only when the +`0x38` session is valid does it clear +`0x248` and updat... | body read (batch main-042) |
| `0x70009e79fc` | `0x44` | 1 | CPluginAuth::NotifyComplete: logs, then dispatches the +`0x48` OnComplete callback | body read (batch main-042) |
| `0x70009e8e10` | `0x374` | 1 | AttemptLinkDevice2Mlbts: builds the device-link request and passes the true/false flags | body read (batch main-042) |
| `0x70009e92c0` | `0x424` | 1 | CPluginAuth::SaveCredentialsToDevice: serialises the credentials into the CDeviceInfo reached fro... | body read (batch main-042) |
| `0x70009e9790` | `0x390` | 2 | SendMobileAutoLogin: RSA-encrypts the blob and copies it with strncpy, reporting an encryption fa... | body read (batch main-042) |
| `0x70009e9fd8` | `0xc8` | 1 | selects the com.playstation.pc_as_mobile plugin using the id at +`0x58` | body read (batch 081) |
| `0x70009ea5b0` | `0x64c` | 3 | builds the mobile auto-login request for com.playstation.pc_as_mobile with a time() timestamp | body read (batch main-042) |
| `0x70009eacc8` | `0x44` | 0 | deleting-destructor thunk: installs the vtable from +`0x910`, releases the +0x8 member, tails to free | body read (batch main-042) |
| `0x70009ead0c` | `0x44` | 0 | duplicate deleting-destructor thunk for the same +`0x910` vtable; frees the +0x8 member | body read (batch main-042) |
| `0x70009ec328` | `0x2a4` | 0 | sends the matchmaking challenge request and reports a failed send with the challenge-request erro... | body read (batch main-042) |
| `0x70009ec5d0` | `0x1f0` | 1 | hex-encodes the challenge message from +`0xa38` and sends it | body read (batch 081) |
| `0x70009ecd58` | `0x27c` | 1 | formats the challenge request text with snprintf before sending | body read (batch 081) |
| `0x70009ecfd4` | `0x200` | 1 | formats a request with snprintf and appends it via `f_70009ef660` | body read (batch 081) |
| `0x70009ed5f0` | `0x74` | 0 | challenge state setter: virtual call on slot +`0x60`, then logs the state change and warns the sess... | body read (batch main-042) |
| `0x70009ed664` | `0x84` | 0 | challenge timeout check: compares the +`0x250` deadline with the clock and logs an error when it ex... | body read (batch main-042) |
| `0x70009ed6e8` | `0x308` | 0 | challenge reply-entry handler: clears +`0x250` and processes the kMatchSessionReady message | body read (batch main-042) |
| `0x70009edd2c` | `0x10c` | 2 | challenge result handler: on an empty opponent list logs the no-opponents error and fails the match | body read (batch main-042) |
| `0x70009ee2d0` | `0x420` | 1 | match-start handler: copies the match payload into +`0x2b8` and transitions to kMatchReady | body read (batch main-042) |
| `0x70009eea48` | `0x68` | 1 | match-ready follow-up: copies `x20`+`0x20` into +`0x2b8`, reads the +`0x240` counter and logs the transition | body read (batch main-042) |
| `0x70009efda4` | `0x1c` | 2 | `std::vector` range helper: throw path for the vector at +`0x4c0` | body read (batch main-042) |
| `0x70009f00c4` | `0x1c` | 2 | second `std::vector` range helper for the +`0x4c0` vector; throw path only | body read (batch main-042) |
| `0x70009f00e0` | `0x1d0` | 4 | chat send helper: rejects payloads of `0x800` bytes or more, copies the payload with memcpy and sen... | body read (batch main-042) |
| `0x70009f02b0` | `0x118` | 10 | same bounded chat send used by the challenge system when it adds an entry to the challenge list | body read (batch main-042) |
| `0x70009f100c` | `0x288` | 2 | sends the conductor query: stamps +`0xf0` from the +`0xf8` clock and reports a failed send | body read (batch main-042) |
| `0x70009f2410` | `0xa90` | 4 | collects entries and sorts them with qsort | body read (batch 081) |
| `0x70009f33c8` | `0xd0` | 2 | sends a chat message: stores the type at +`0x68` then transmits | body read (batch 081) |
| `0x70009f3498` | `0x68` | 1 | builds the 8-byte chat header from +`0x68` and logs it | body read (batch 081) |
| `0x70009f3550` | `0x118` | 1 | parses the string with strlen and atoi, returning the buffer | body read (batch 081) |
| `0x70009f4014` | `0x10` | 0 | logs the HRD session connection success message | body read (batch main-042) |
| `0x70009f4024` | `0x10` | 0 | logs the HRD session connection failure message | body read (batch main-042) |
| `0x70009f4034` | `0x48` | 0 | logs an HRD roster change, choosing the ADDED or REMOVED word for the player | body read (batch main-042) |
| `0x70009f5b90` | `0x230` | 1 | logs a disconnect and tears down the session's connections and objects | body read (batch main-042) |
| `0x70009f5efc` | `0x1a4` | 1 | logs the %s Disconnected. message and tears down the connection | body read (batch 081) |
| `0x70009f60a0` | `0x258` | 1 | builds XBLWEB auth string via strlen and memmove | body read (batch 082) |
| `0x70009f65b0` | `0x1c4` | 1 | builds XBLWEB string using flags +`0x62` and +`0x63` | body read (batch 082) |
| `0x70009f7824` | `0x120` | 0 | string assignment helper: strlen plus memmove into the buffer, then releases the old storage and... | body read (batch main-042) |
| `0x70009f8128` | `0x78` | 2 | auth event handler reading object +`0x10` via `f_70014f4a70` | body read (batch 082) |
| `0x70009f847c` | `0x14` | 1 | vector range helper at +`0x4c0`: length_error check, then tail-call the element handler `f_70009f8490` | body read (batch main-042) |
| `0x70009f858c` | 0xc | 0 | returns the service name pointer at +`0xa1d`, whose text is Service | body read (batch main-042) |
| `0x70009f85c0` | `0x330` | 6 | sends a service request: marshals the +`0x10` name into the message and reports a failed send | body read (batch main-042) |
| `0x70009f9070` | `0x560` | 0 | slot 11: dispatches the reply and updates the dialogs object handed to `f_70016527d8` | body read (batch main-042) |
| `0x70009f9eb4` | `0x68` | 1 | CRaidManager constructor: installs the vtable, zeroes +`0x10`/+`0x18`/+`0x28`/+`0x30` and logs | body read (batch main-042) |
| `0x70009f9f1c` | `0x70` | 1 | CRaidManager destructor: logs, exits the current raid and releases the sub-objects | body read (batch main-042) |
| `0x70009f9f8c` | `0x84` | 3 | ExitCurrentRaid: leaves the game session only when the +`0xc8`/+`0xc9` flags say one is active | body read (batch main-042) |
| `0x70009fa010` | `0x2a0` | 2 | CRaidManager teardown walking +0x8..+`0x10` list | body read (batch 082) |
| `0x70009fa2b0` | `0x2c` | 0 | calls CRaidManager destructor then operator delete `f_7001541118` | body read (batch 082) |
| `0x70009fa2dc` | `0x50` | 4 | replaces pointer at +`0x70` with new CRaidManager | body read (batch 082) |
| `0x70009fa364` | `0x8c` | 1 | picks the AvailableRaids or InProgressRaids array by a flag and adds the raid entry to it | body read (batch main-042) |
| `0x70009fa3f0` | `0x3e0` | 1 | reads one raid entry's Name, Description, Timed, TimeText and IsCoop fields for the raid list UI | body read (batch main-042) |
| `0x70009fac10` | `0x5d8` | 2 | parses the raid list reply into entries: name, description, texture and entry_fee | body read (batch main-042) |
| `0x70009fb1e8` | `0x218` | 2 | parses RAID_PLAYERS: allocates a `0x70` player record and fills name/valid | body read (batch main-042) |
| `0x70009fb400` | `0x860` | 2 | parses RAID_REWARD%d blocks into reward rows with display, use_bar, type and rarity | body read (batch main-042) |
| `0x70009fbc60` | `0x10a0` | 3 | parses RaidProgress: State, EquippedPerks and the item list with type_id | body read (batch main-042) |
| `0x70009fcd00` | `0x258` | 1 | reads the RaidProgress node's Data/Node/State/MomentId into the progress object at +`0x70` | body read (batch main-042) |
| `0x70009fcfc4` | `0x3cc` | 1 | builds a comma-separated player-id list with the ,%lu format into the string buffer | body read (batch main-042) |
| `0x70009fd3b0` | `0x850` | 1 | parses the raid result: Rewards items, stubs and score_modifier, including failure rows | body read (batch main-042) |
| `0x70009fdc00` | `0x160` | 1 | fills the raid progress node with TeamId, State, Data and MomentId | body read (batch main-042) |
| `0x70009fddac` | `0x158` | 0 | RemovePlayer: finds player via `f_70009b69f8`, then `f_7000a000b0` | body read (batch 082) |
| `0x70009fdf04` | `0x17c` | 1 | RaidGameSession::AddPlayer: appends a `0x60`-byte player record and logs the join | body read (batch main-042) |
| `0x70009fe080` | `0x18c` | 2 | RaidGameSession::RemovePlayer: finds the player record by id and erases it | body read (batch main-042) |
| `0x70009fe20c` | `0x4c` | 1 | RaidGameSession::OnConnect: logs once and sets the +`0xc8` connected flag | body read (batch main-042) |
| `0x70009fe258` | `0x38` | 0 | OnDisconnect: clears state, tail-calls `f_7000944024` | body read (batch 082) |
| `0x70009fe290` | `0xd0` | 2 | RaidGameSession::OnDisconnect: logs, clears the session hook and the +`0x20` flag | body read (batch main-042) |
| `0x70009fe360` | `0x278` | 2 | applies the equipped perk ids, logging Perk Id[%d] was not found for each miss | body read (batch main-042) |
| `0x70009fea70` | `0x2d4` | 3 | copies a vector of strings: memmove with a `0x40`-byte stride plus basic_string copies | body read (batch main-042) |
| `0x70009fedf4` | `0x14` | 1 | vector range helper at +`0x4c0`, then tail-call the element handler `f_70009fee08` | body read (batch main-042) |
| `0x70009ff178` | `0x18` | 1 | `std::vector` range helper for the +`0x4c0` vector with one trap site | body read (batch main-042) |
| `0x70009ff190` | `0x2a4` | 1 | AddPlayer: copies player record with memmove, grows vector | body read (batch 082) |
| `0x70009ff434` | `0x14` | 1 | vector range helper at +`0x4c0`, then tail-call `f_70009ff448` | body read (batch main-042) |
| `0x70009ff4ec` | `0x54` | 1 | clamps the starting-score difference at +0x8 to be non-negative and warns when the player starts... | body read (batch main-042) |

</details>
<details>
<summary><code>0x7000a00000</code> – <code>0x7000a3ffff</code> · 129 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000a00308` | `0x14` | 1 | vector range helper at +`0x4c0`, then tail-call `f_7000a0031c` | body read (batch main-042) |
| `0x7000a07d2c` | `0x14` | 4 | vector range helper at +`0x4c0`, then tail-call `f_7000a07d40` | body read (batch main-042) |
| `0x7000a07f40` | `0x14` | 4 | vector range helper at +`0x4c0`, then tail-call `f_7000a07f54` | body read (batch main-042) |
| `0x7000a082ac` | `0x14` | 4 | vector range helper at +`0x4c0`, then tail-call `f_7000a082c0` | body read (batch main-042) |
| `0x7000a08600` | `0x14` | 4 | vector range helper at +`0x4c0`, then tail-call `f_7000a08614` | body read (batch main-042) |
| `0x7000a088d0` | `0x7b0` | 1 | formats names into game-log text via `f_7001844100` | body read (batch 082) |
| `0x7000a0a630` | `0x17b0` | 1 | box-score writer: emits the %d,%d,%d stat lines from the game log at +`0x998` | body read (batch main-042) |
| `0x7000a0bf30` | `0x240` | 1 | builds score-poster request with INV_ANON and posts it | body read (batch 082) |
| `0x7000a0c620` | `0x718` | 1 | builds the pinch-hitter text %s%s, PH-%s from the substitution record | body read (batch main-042) |
| `0x7000a0ce20` | `0x300` | 1 | formats the pinch-hit line %c - Batted for %s in the %s. for the play log | body read (batch main-042) |
| `0x7000a0d120` | `0x300` | 1 | formats the pinch-run line %d - Ran for %s in the %s. | body read (batch main-042) |
| `0x7000a0d420` | `0x920` | 1 | formats the pitcher decision text: (W, d-d), (L, d-d), (S, d), (H, d) or (BS, d) | body read (batch main-042) |
| `0x7000a0dd40` | `0x180` | 2 | formats innings pitched as %d.%d (outs converted to thirds) into the buffer | body read (batch main-042) |
| `0x7000a0dec0` | `0xd20` | 1 | formats a player stat line %s %d (%d)%s for the box score | body read (batch main-042) |
| `0x7000a0f08c` | `0x290` | 3 | posts the finished score and reports a failed post with the failed-transaction count and NP id | body read (batch main-042) |
| `0x7000a0f390` | `0xc20` | 5 | builds the post-game summary for an EXHIBITION game and skips simulated games with no log | body read (batch main-042) |
| `0x7000a12970` | `0x6f4` | 30 | transaction runner: requires the context to be idle, checks the NP and service plugin, then runs... | body read (batch main-042) |
| `0x7000a13064` | `0x234` | 1 | LoadPrototypeResponse: builds FRONTEND/UI_PROTO/%s/%s.xml and parses it once under a guard | body read (batch main-042) |
| `0x7000a13298` | `0x418` | 0 | matches a pool reply by its +`0x20` id, handling the timedout, status and message keys | body read (batch main-042) |
| `0x7000a136ec` | `0x38` | 3 | CContentDownloader::Cancel looks up then calls `f_70009f8ba0` | body read (batch 082) |
| `0x7000a13980` | `0x44` | 0 | deleting-destructor thunk: installs the +`0xd60` vtable, releases the +0x8 member, tails to free | body read (batch main-042) |
| `0x7000a139c4` | `0x44` | 0 | duplicate deleting-destructor thunk for the same +`0xd60` vtable; frees the +0x8 member | body read (batch main-042) |
| `0x7000a166f0` | `0x1050` | 2 | parses the moment result into success/failed with reward_stubs, reward_xp and moment_id | body read (batch main-042) |
| `0x7000a17e10` | `0x6e8` | 3 | builds the at-bat summary text using the On Base and Outs labels | body read (batch main-042) |
| `0x7000a1b27c` | `0x5e4` | 2 | fills the team stat record keyed SAVE, GAMES, HOLD, HITS, WALKS and RUNS | body read (batch main-042) |
| `0x7000a1bba0` | `0x14` | 2 | vector range helper at +`0x4c0`, then tail-call `f_7000a1bbb4` | body read (batch main-042) |
| `0x7000a1d3d4` | `0x14` | 2 | vector range helper at +`0x4c0`, then tail-call `f_7000a1d3e8` | body read (batch main-042) |
| `0x7000a1d7a4` | `0x8c` | 1 | texture download start: calls `f_7000a1dd40` ReadTexturesDiskOnline | body read (batch 083) |
| `0x7000a1d830` | `0x510` | 1 | live-content disk load: builds the platform LIVE path and reports hashed disk asset name collisions | body read (batch main-042) |
| `0x7000a1dd40` | `0x4f0` | 1 | ReadTexturesDiskOnline: counts the texture_cache.xml file entries and starts the texture loader | body read (batch main-042) |
| `0x7000a1e404` | `0x3c` | 2 | MD5-check state step: `f_7000a1e440` then `f_7000a1e700` | body read (batch 083) |
| `0x7000a1e440` | `0x2c0` | 1 | download state step: on an MD5 pass moves to kStateDisc, otherwise starts the server download | body read (batch main-042) |
| `0x7000a1e700` | `0x164` | 2 | download state machine error/advance via `f_7000a210c0` | body read (batch 083) |
| `0x7000a1e864` | `0xe0` | 2 | texture compress path guarded by +`0x60`, calls `f_700129da3c` | body read (batch 083) |
| `0x7000a1ea20` | `0xc0` | 13 | decodes the downloaded image with libwebp then advances state | body read (batch 083) |
| `0x7000a1eae0` | `0x200` | 2 | queues a texture download from its content_url and name into the live-content list | body read (batch main-042) |
| `0x7000a1f270` | `0x2d0` | 1 | rewrites the texture_cache.xml file list with the downloaded entries and logs the final XML size | body read (batch main-042) |
| `0x7000a1f7c0` | `0x350` | 2 | prunes cache entries over the size cap and logs each one it drops | body read (batch main-042) |
| `0x7000a1fb10` | `0xbb0` | 1 | webp download state handler: on an MD5 pass moves to kStateDisc, else erases the map entry and se... | body read (batch main-042) |
| `0x7000a206c0` | `0x6a0` | 1 | texture hunt: checks the disk for the file and starts the download when it is missing | body read (batch main-042) |
| `0x7000a20d60` | `0x68` | 2 | thread-local init for TextureSet::s_bEnableAddToGlobalList, walks +`0xeb8` | body read (batch 083) |
| `0x7000a20dc8` | `0x2f8` | 2 | computes a file's MD5 and compares it with the target hash, logging the mismatch | body read (batch main-042) |
| `0x7000a210c0` | `0x38c` | 1 | download completion: on an MD5 failure removes the dead entry, otherwise drops or flags the entry | body read (batch main-042) |
| `0x7000a216f8` | `0x18` | 1 | `std::vector` length_error throw helper: adds +`0x4c0` to `x0` and calls the exception routine `f_700000`... | body read (batch main-043) |
| `0x7000a22b80` | `0xe8` | 3 | logs "CFaceScanCache : Added scan %s." after adding a face scan, calling `f_7000a23a80` and f_70015... | body read (batch main-043) |
| `0x7000a22d20` | `0x284` | 1 | loads a saved face scan through the `".dat"` path helper and logs the loaded byte count or the load... | body read (batch main-043) |
| `0x7000a22fa4` | `0x11c` | 3 | builds the face-scan file name from `f_7001538a18` hex digits plus `".dat"` and NUL-terminates the st... | body read (batch main-043) |
| `0x7000a23140` | `0x128` | 2 | queues a face-scan download through the CFaceScanCache helpers | body read (batch 083) |
| `0x7000a23268` | `0x10c` | 1 | checks whether a scan already exists in the cache and otherwise logs "CFaceScanCache : Queueing s... | body read (batch main-043) |
| `0x7000a23374` | `0x184` | 1 | starts the CNET download for a face scan (buffer size log via `f_70009b59b8`) and reports started o... | body read (batch main-043) |
| `0x7000a234f8` | `0x280` | 1 | adds the downloaded scan to the cache after checking the download state at +`0x28` and logs added o... | body read (batch main-043) |
| `0x7000a23778` | `0x26c` | 1 | builds the `"player_creations"` path with `f_70008dc780`/`f_70008dc084` and copies it with memmove at +... | body read (batch main-043) |
| `0x7000a23bcc` | `0x360` | 2 | resets the "universalProfile" object: zeroes +`0x218` and calls six small setters (`f_7000a38ad0`..f_... | body read (batch main-043) |
| `0x7000a23f2c` | `0x5f4` | 1 | fills the offensive XP grant table (hit, perfectHit, extraBases, runs, homeRun, homeRunDerby) fro... | body read (batch main-043) |
| `0x7000a24520` | `0x990` | 3 | fills the difficulty option list ("Hitting Difficulty", "options[hitting_difficulty]") into the "... | body read (batch main-043) |
| `0x7000a259a0` | `0xaf4` | 0 | collects the game's XP grants (fielding Error/Putout, baserun stolenBase/taggedOut, offensive run... | body read (batch main-043) |
| `0x7000a26774` | `0xe4` | 1 | formats the "UNIVERSAL PROFILE: VALUE[%d]" debug line from the counter at +`0xa5b8` and prints it v... | body read (batch main-043) |
| `0x7000a26c20` | `0x478` | 1 | adds offensive XP grants by name (plate appearance, hit, extraBases, homeRun, strikeout) through... | body read (batch main-043) |
| `0x7000a27098` | `0x1e4` | 2 | looks an XP grant up by prefix (offensive/baserun/defensive/fielding) with strstr and warns "Atte... | body read (batch main-043) |
| `0x7000a27390` | `0x80c` | 1 | parses the `"universal_profile"` response into the +`0xa808` struct: level, display_level and prestig... | body read (batch main-043) |
| `0x7000a27b9c` | `0x544` | 2 | reads a stat record and keeps the client and game-best values (`"client_value"`, `"game_best_value"`) | body read (batch main-043) |
| `0x7000a28118` | `0x108` | 3 | parses the "response" node into `x0`'s object via `f_7000a62db4`, which reports a failed parse | body read (batch main-043) |
| `0x7000a28220` | `0x1880` | 1 | applies the `"universal_profile"` JSON to the profile: client_xp plus the league/dd/playnow/playoff... | body read (batch main-043) |
| `0x7000a29c74` | `0x250` | 2 | applies the wallet JSON: currency_earned, currency_platform, currency_other and faction_tickets | body read (batch main-043) |
| `0x7000a29ec4` | `0x8c` | 1 | formats two ints into the text field at +`0xa5b8` | body read (batch 083) |
| `0x7000a29f50` | `0x280` | 1 | parses the `"%d-%d"` pair kept at +`0xa558` into two integers with atoi and memmove-based string hand... | body read (batch main-043) |
| `0x7000a2f4c0` | `0x470` | 1 | classifies the training mode from `f_7001826310` and logs DEMO_MODE, HRD or TRAININGMODE_INVALID | body read (batch main-043) |
| `0x7000a2ffb0` | `0x378` | 1 | profile banner update via `f_7000a3a9c8`, `f_7000a3a7bc`, `f_7000a38b40` | body read (batch 083) |
| `0x7000a30390` | `0xa34` | 2 | second `"universal_profile"` parser: writes level/display_level/prestige_anim into the struct at +0... | body read (batch main-043) |
| `0x7000a30dc4` | `0xec` | 2 | stashes the client_currency_wallet_purchased/earned values from the wallet at +`0xa5b8` and tails f... | body read (batch main-043) |
| `0x7000a310bc` | `0x14` | 3 | clears the `0x2c0`-byte client_mission_ids array at +`0xa8f8` with memset | body read (batch main-043) |
| `0x7000a310d0` | `0x30` | 0 | virtual async-write callback: logs "UNIVERSAL PROFILE async file write COMPLETE" then tails f_700... | body read (batch main-043) |
| `0x7000a31100` | `0x130` | 6 | async file write bookkeeping: clears the busy byte at +`0x278`, logs the queued count and starts th... | body read (batch main-043) |
| `0x7000a31230` | `0x30` | 0 | COMPLETE callback for the 9-slot vtable copy: this = `x0 - 0x8`, logs and tails `f_7000a31100` | body read (batch main-043) |
| `0x7000a31260` | `0x30` | 0 | STOPPED callback: logs "UNIVERSAL PROFILE async file write STOPPED" and tails the queue bookkeepi... | body read (batch main-043) |
| `0x7000a31290` | `0x30` | 0 | 9-slot STOPPED callback: this = `x0 - 0x8`, logs and tails `f_7000a31100` | body read (batch main-043) |
| `0x7000a312c0` | `0x30` | 0 | FAILED callback: logs "UNIVERSAL PROFILE async file write FAILED" and tails the queue bookkeeping | body read (batch main-043) |
| `0x7000a312f0` | `0x30` | 0 | 9-slot FAILED callback: this = `x0 - 0x8`, logs and tails `f_7000a31100` | body read (batch main-043) |
| `0x7000a314f0` | `0x258` | 3 | compares the `"category_name"`/`"texture_name"` fields of an entry at +`0x245` against wanted names wit... | body read (batch main-043) |
| `0x7000a319b0` | `0x2e0` | 2 | adds an entry to vector +`0xa750`, warns on empty name | body read (batch 083) |
| `0x7000a31e50` | `0x3b0` | 1 | parses the `"challenge_options"` JSON from the gameroom response: min_length, max_length and step | body read (batch main-043) |
| `0x7000a326d0` | `0x4b4` | 1 | walks the `"tendency_games"` array, matching keys with the `"UPR_"` prefix via strncmp | body read (batch main-043) |
| `0x7000a32b84` | `0x204` | 3 | zeroes the six universal_profile time slots at +`0x40`..+`0x98` and qsorts the `0x10`-byte records | body read (batch main-043) |
| `0x7000a3357c` | `0x284` | 2 | adds a tutorial entry, warns on empty via `f_7000a3a844` | body read (batch 083) |
| `0x7000a33b78` | `0x178` | 2 | records the daily XP cap hit: stores the cap at +`0x184`, clears +`0x188` and shows a "Warning" dialog | body read (batch main-043) |
| `0x7000a33cf0` | `0x660` | 1 | formats the profile screen values, substituting "Missing Value" when a stat is absent | body read (batch main-043) |
| `0x7000a355a8` | `0x12c` | 1 | validates the server's time-played answer (delta vs `0x28`), logs the invalid-response message and... | body read (batch main-043) |
| `0x7000a35700` | `0x61c` | 1 | gates XP awards (team change, training mode, options explorer, playgo) and logs "GRANT EARNED: %s... | body read (batch main-043) |
| `0x7000a36f84` | `0x14` | 1 | `std::vector` length_error throw helper at +`0x4c0`; after the throw call it tails `f_7000a36f98` | body read (batch main-043) |
| `0x7000a36f98` | `0x18` | 2 | `std::vector` length_error throw helper (`x0` += `0x4c0` then `f_700000e650`), shared by two callers | body read (batch main-043) |
| `0x7000a37234` | `0x1c` | 1 | third `std::vector` length_error throw site: adds +`0x4c0` to `x0` and calls the exception routine | body read (batch main-043) |
| `0x7000a37994` | `0x1c` | 2 | `std::vector` length_error throw site shared by `f_7000a37250` and `f_7000a373b8` | body read (batch main-043) |
| `0x7000a37c7c` | `0x14` | 1 | `std::vector` length_error throw helper; after the throw call it tails `f_7000a37c90` | body read (batch main-043) |
| `0x7000a38390` | `0x14` | 1 | `std::vector` length_error throw helper called from `f_7000a2f930`; tails `f_7000a383a4` | body read (batch main-043) |
| `0x7000a38608` | `0x18` | 3 | `std::vector` length_error throw helper with three callers (the XP-grant paths) | body read (batch main-043) |
| `0x7000a3a818` | `0x2c` | 1 | stores the argument and the current time() at +0x8 | body read (batch 083) |
| `0x7000a3a844` | `0x80` | 2 | adds a tutorial-screen record (name plus timestamp) to the profile list, warning on an empty name | body read (batch main-043) |
| `0x7000a3a8c4` | `0x80` | 2 | adds a new-tag record to the profile list, warning when the tag name is empty | body read (batch main-043) |
| `0x7000a3a944` | `0x84` | 1 | clears the profile banner/icon fields and stores the "profilebanner_theshow_logo" and "icon_thesh... | body read (batch main-043) |
| `0x7000a3a9c8` | `0xb4` | 1 | sets the banner and icon from the flag byte at `x19`+`0x18`, writing the two The Show logo names | body read (batch main-043) |
| `0x7000a3add0` | `0x310` | 1 | logs the universal_profile.view_vanity action then walks the list | body read (batch 083) |
| `0x7000a3b0e0` | `0x340` | 1 | builds the `"universal_profile.view_vanity"` query with the acct_ids list and sends it via `f_70009f`... | body read (batch main-043) |
| `0x7000a3b420` | `0x17c` | 0 | parses the "vanities" array into vanity entries (acct_id, icon, nameplate) | body read (batch main-043) |
| `0x7000a3b7e0` | `0xe0` | 32 | telemetry event entry point (32 callers): fills the `"event_type"`/"data" node and hands it to f_70... | body read (batch main-043) |
| `0x7000a3b8c0` | `0x3ac` | 1 | writes the telemetry header: client_timestamp, user_id, platform, client_ipaddress, client_timezone | body read (batch main-043) |
| `0x7000a3bfd8` | `0x78` | 21 | guards on `f_70009b69f8` then tails telemetry AllowEvent `f_7000a3c050` | body read (batch 084) |
| `0x7000a3c050` | `0x140` | 13 | decides whether a telemetry event is allowed and logs "Telemetry::AllowEvent [%s] : [%s]" with al... | body read (batch main-043) |
| `0x7000a3c388` | 0x8 | 2 | 8-byte forwarder to `f_7000a3c390`, which serializes the "events" array | body read (batch main-043) |
| `0x7000a3c390` | `0x358` | 1 | serializes the "events" array with a "count" element and the per-event fields | body read (batch main-043) |
| `0x7000a3c7cc` | `0x2b0` | 1 | sends the "MenuScreen" telemetry event: menu_screen, referrer_menu, time_on_screen, game_mode, re... | body read (batch main-043) |
| `0x7000a3ca7c` | `0x170` | 2 | sends the "StoreStart" telemetry event with the store_session_id | body read (batch main-043) |
| `0x7000a3cbec` | `0x228` | 2 | sends the "ItemDetailView" telemetry event with store_session_id and the product id | body read (batch main-043) |
| `0x7000a3ce14` | `0x248` | 2 | sends the "CartResult" telemetry event with result_code and store_session_id | body read (batch main-043) |
| `0x7000a3d05c` | `0x1ac` | 2 | sends the "StoreEnd" telemetry event with duration_secs and did_purchase | body read (batch main-043) |
| `0x7000a3d208` | `0x1a8` | 2 | sends the "SocialInteraction" telemetry event with target account id/name and interaction_type | body read (batch main-043) |
| `0x7000a3d3b0` | `0x3c0` | 3 | sends the "CommercePurchaseProduct" event with item_id, item_name, item_cost and uuid | body read (batch main-043) |
| `0x7000a3d770` | `0x248` | 2 | sends the "CommerceConsumeEntitlement" event with result_code and uuid | body read (batch main-043) |
| `0x7000a3d9bc` | `0xc4` | 1 | sends the "CrossPlay" telemetry event with the allow flag | body read (batch main-043) |
| `0x7000a3da80` | `0x118` | 1 | sends the "ResumeFromSuspend" telemetry event with the oldSessionId | body read (batch main-043) |
| `0x7000a3db9c` | `0x1f4` | 1 | sends the "TcMomentStart" event with time_capsule_id, game_id, moment_id and phase | body read (batch main-043) |
| `0x7000a3dd90` | `0x38` | 4 | tests `f_70000a7fa0` then tail-calls telemetry AllowEvent `f_7000a3c050` | body read (batch 084) |
| `0x7000a3ddc8` | `0x12c` | 1 | looks an event name up in the `"all_events"` table at +`0xb8` and compares it with the range at +`0xc0` | body read (batch main-043) |
| `0x7000a3def4` | `0x4c` | 2 | operator new[] for `x0`+`0x20` and zeroes size field +`0x14` | body read (batch 084) |
| `0x7000a3e374` | `0x44` | 1 | clears +`0x34` then tails sync-catch logger `f_7000a44550` | body read (batch 084) |
| `0x7000a3e3bc` | `0x24` | 0 | deleting destructor: operator delete[] then free | body read (batch 084) |
| `0x7000a3e3e0` | `0xd0` | 10 | resumable body: switch on `pc`, memcpy, `f_7000a3df40` | body read (batch 084) |
| `0x7000a3e74c` | `0x58` | 1 | allocates `0x88`-byte object and registers it through `f_7000a53070` | body read (batch 084) |
| `0x7000a3ee10` | `0xbd0` | 1 | coroutine cancel/catch block: reports "<<CS>> SYNC CANCEL CATCH for %s" while unwinding the state... | body read (batch main-043) |
| `0x7000a3f9e0` | `0x5b0` | 1 | coroutine throw path: logs "<<TS>> SYNC THROW for %s" / "<<TS>> SYNC CANCEL THROW for %s" and unw... | body read (batch main-043) |

</details>
<details>
<summary><code>0x7000a40000</code> – <code>0x7000a7ffff</code> · 187 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000a40070` | `0x40` | 0 | vtable slot 7: frees object at +`0xac0` via `f_7000a5391c` | body read (batch 084) |
| `0x7000a400b0` | `0xf9c` | 0 | large coroutine step (2016 lines) running the game-mode sync body, reporting failures as "<<CS>>... | body read (batch main-043) |
| `0x7000a44550` | `0x2a8` | 1 | vtable slot 9 sync method: zeroes +`0x9c`, writes a `0x3e99`-derived constant to +`0xdc` and catches vi... | body read (batch main-043) |
| `0x7000a456c0` | `0x48` | 2 | frees pointer at +0x0 then returns field +0x8 | body read (batch 084) |
| `0x7000a45a04` | `0x178` | 4 | sets state 7 at +0x8 and copies payload with memcpy | body read (batch 084) |
| `0x7000a45d4c` | `0x88` | 3 | stores 7 tag then tail memcpy of `0x130` bytes | body read (batch 084) |
| `0x7000a45fdc` | `0xd8` | 2 | dispatches on the 16-bit code at +0x4 toward the online bullpen and fielder-decision actions | body read (batch main-043) |
| `0x7000a4689c` | `0x60` | 26 | htons a 16-bit value, stores it, sets type 7 | body read (batch 084) |
| `0x7000a468fc` | `0xfc` | 3 | sends a small network packet (htons of a constant) and reports "Bad Packet" when the send fails | body read (batch main-043) |
| `0x7000a4768c` | `0x44` | 2 | creates the "Network gameload keepalive" task with id 0xe via `f_7001537ef8` on the +`0x9c0` object | body read (batch main-043) |
| `0x7000a47914` | `0x11c` | 1 | resets +`0xf8`, +`0x164` then logs connect via `f_7000a47a30` | body read (batch 084) |
| `0x7000a47a30` | `0xf0` | 1 | parses the "olHost", `"olConnect="` and `"online="` command-line arguments with strncasecmp | body read (batch main-043) |
| `0x7000a47ca0` | `0x30` | 1 | maps the code at +`0x1a0` (1..`0x10`) through the table at +`0x734` to a string at +`0x33b` | body read (batch main-043) |
| `0x7000a47cd0` | `0x40` | 1 | returns the "error" text of the last store result, falling back to the constant at +`0xc5a` | body read (batch main-043) |
| `0x7000a47d10` | `0x300` | 0 | network message dispatcher: decodes with ntohs and handles chat, raid and audio-unlock messages | body read (batch main-043) |
| `0x7000a48010` | `0x164` | 1 | builds message with htons length then calls `f_7000a487b0` | body read (batch 084) |
| `0x7000a48174` | `0x9c` | 1 | resolves peer via `f_70008e04b0` and sends a packet | body read (batch 084) |
| `0x7000a48210` | `0x5a0` | 1 | handles the "received sync up ready message from peer": copies ids with strncpy into +`0xab0` and u... | body read (batch main-043) |
| `0x7000a489c0` | `0x550` | 3 | applies the peer's user settings and logs the HOME/AWAY index, server and client values | body read (batch main-043) |
| `0x7000a48f10` | `0x514` | 1 | serializes the game settings packet: innings, hitting/pitching_difficulty, quick_counts, injuries... | body read (batch main-043) |
| `0x7000a494d0` | `0x210` | 1 | matches the "Innings" setting name with strcmp and rewrites the string at +`0xb88` | body read (batch main-043) |
| `0x7000a496e0` | `0xc4` | 5 | htons/htonl header then memcpy payload and `f_70015427b0` | body read (batch 084) |
| `0x7000a497a4` | `0x7c` | 4 | builds four-argument message with htons length and sends | body read (batch 084) |
| `0x7000a49820` | `0x84` | 2 | sends each changed user setting and logs "USERSETTING SENDING: INDEX[%u] VALUE [%u]" | body read (batch main-043) |
| `0x7000a498a4` | `0x47c` | 2 | builds and sends the audio-unlock packet (htons fields) and logs "AUDIOUNLOCK SENDING: INDEX[%u]... | body read (batch main-043) |
| `0x7000a49e88` | `0x114` | 1 | inserts bytes into buffer at +`0x10` using memmove | body read (batch 084) |
| `0x7000a49f9c` | `0x48` | 5 | sets the online state at +`0x18c` and prints the Setting-Online-to-ONLINE_NOT banner with puts | body read (batch main-043) |
| `0x7000a49fe4` | `0x1b4` | 7 | sets the online state with the puts banner and resets the network session behind +`0xee0` | body read (batch main-043) |
| `0x7000a4a1f0` | `0xd8` | 4 | enters the online-game state (mode byte 8), calls `f_7000a525f0` and tails `f_7000a08844` | body read (batch main-043) |
| `0x7000a4a2c8` | `0x7c` | 2 | logs the solo online-game banner, clears the byte at +`0x188` and tails `f_7000a08844` | body read (batch main-043) |
| `0x7000a4a344` | `0x40` | 1 | logs the home-run-derby online-game banner and clears the byte at +`0x188` | body read (batch main-043) |
| `0x7000a4a384` | `0x40` | 1 | logs the King-of-the-Hill online-game banner and clears the byte at +`0x188` | body read (batch main-043) |
| `0x7000a4a7b0` | `0x10` | 1 | forwards field +`0x1a8` to TheShowNation helper `f_7000a557e4` | body read (batch 084) |
| `0x7000a4a81c` | `0x239c` | 0 | huge (2398-line) match telemetry builder: stadium_id, play_mode, training_mode, arena_submode, ma... | body read (batch main-043) |
| `0x7000a4cbb8` | `0x1738` | 1 | match-end telemetry: adds duration_secs and local_player_count plus the mode fields to the same r... | body read (batch main-043) |
| `0x7000a4e340` | `0xd90` | 1 | builds the "GameOptions" block: resolution, arena_submode, game_mode, play_mode, training_mode | body read (batch main-043) |
| `0x7000a4f0d0` | `0x4cc` | 1 | builds the "MyArenaTeamComposition" node: arena_mode, player_ids, series_ids, matchup_stars | body read (batch main-043) |
| `0x7000a4f59c` | `0x78` | 5 | builds a `std::string` from an integer via to_string | body read (batch 084) |
| `0x7000a4f614` | `0x560` | 17 | maps the mode id from `f_70008c9788` (0..0xe) to a mode name such as "Extra Innings" or "Tournament" | body read (batch main-043) |
| `0x7000a4fb74` | `0x7c` | 2 | builds a `std::string` from a number via to_string | body read (batch 084) |
| `0x7000a4fbf0` | `0x2860` | 1 | largest telemetry builder (2753 lines): home_team/away_team plus home_score/away_score and arena_... | body read (batch main-043) |
| `0x7000a525f0` | `0xf0` | 1 | logs the current training type: batter, pitching, fielder or base-running training | body read (batch main-043) |
| `0x7000a526e0` | `0x90` | 1 | dump helper calling TOTAL/MAX reporter `f_7000a61860` | body read (batch 084) |
| `0x7000a52770` | `0x2e4` | 1 | allocates array with operator new[], memsets, indexes at +`0x28` | body read (batch 084) |
| `0x7000a52a60` | `0x1c` | 1 | clears buffer with memset using size from +0x8 | body read (batch 084) |
| `0x7000a52b50` | `0x68` | 1 | destructor freeing +0x0 and +`0x10` via delete[] and free | body read (batch 084) |
| `0x7000a52bb8` | `0x34` | 3 | allocates `0x38`-byte object and stores it at +`0xab8` | body read (batch 084) |
| `0x7000a52bec` | `0x3c` | 3 | frees object at +`0xab8` and clears the pointer | body read (batch 084) |
| `0x7000a53070` | `0x178` | 1 | lazy singleton init: operator new[], SCREAM ctor `f_7000a53278` | body read (batch 084) |
| `0x7000a53278` | `0x6a4` | 1 | SCREAM audio: builds the ring/radial sound list with operator new[] (`0x55d0` bytes) and memset | body read (batch main-043) |
| `0x7000a5391c` | `0x64` | 1 | frees pointers at +`0x18` and +`0x10` | body read (batch 084) |
| `0x7000a53a60` | `0x5b0` | 1 | SCREAM audio: updates the Catch/Throttle sounds through 11 indirect calls in the audio vtable | body read (batch main-043) |
| `0x7000a54010` | `0x64c` | 1 | SCREAM audio: syncs the five fielder ring sounds (catch, loco, puppet, tag, throw) | body read (batch main-043) |
| `0x7000a5465c` | `0x194` | 1 | checks message type `0x7d` then memcpy and `f_7000a547f0` | body read (batch 084) |
| `0x7000a547f0` | `0x1e0` | 1 | copies payload from +`0x41b8` ring with memcpy, advances cursor | body read (batch 084) |
| `0x7000a55240` | `0xc8` | 3 | frees an entry found through pointer at +0x8 | body read (batch 084) |
| `0x7000a55320` | `0x3f0` | 2 | sync puppet ring update writing `0xff` at +`0x1c` and +`0x24` | body read (batch 084) |
| `0x7000a5576c` | `0x78` | 1 | resets fields at +`0x90`/+`0x294` then memsets `0x200` bytes | body read (batch 084) |
| `0x7000a557e4` | `0x11c` | 1 | starts the online session against `"www.theshownation.com"` and sets the ready byte at +`0x90` of the... | body read (batch main-043) |
| `0x7000a55b10` | `0x2c0` | 1 | builds the home/away connection string from the +`0x678` session object via `f_7000a56dd4` | body read (batch main-043) |
| `0x7000a55dd0` | `0x330` | 2 | switches the online mode, seeds the random pools and logs "RANDOM POOL SEEDS %lx %lx" | body read (batch main-043) |
| `0x7000a56100` | `0x244` | 1 | switches online mode, logging via `f_70008e42f0` | body read (batch 084) |
| `0x7000a56344` | `0x26c` | 2 | parses the matchmaking argument string (server `"44.224.210.176"`, `"(%dv%d"`, `"{%dv%dg%d"`, "(WATCH")... | body read (batch main-043) |
| `0x7000a565b0` | `0x34` | 1 | strncpy `0x80` bytes into +`0x10` and terminate at +`0x8f` | body read (batch 084) |
| `0x7000a565f0` | `0x3e0` | 1 | opens `"frontend/GameOnly_hmac_key.bin"` and labels the session "quick game <%d>" | body read (batch main-043) |
| `0x7000a56dd4` | `0xce8` | 19 | large session setup serialising into +`0x154` with memcpy | body read (batch 084) |
| `0x7000a57abc` | `0x2b0` | 2 | serialises a peer record with strncpy and memcpy, then `f_7000a487b0` | body read (batch 084) |
| `0x7000a58890` | `0x38` | 1 | allocates `0xa40`-byte session and stores at global +`0x678` | body read (batch 084) |
| `0x7000a588c8` | `0x38` | 1 | frees pointer at +`0xc00` and clears it | body read (batch 084) |
| `0x7000a58c8c` | `0xa4` | 2 | guarded one-time init then tail `f_7000a58d40` | body read (batch 084) |
| `0x7000a5ad10` | `0x38` | 2 | copies a `0x130`-byte record from array at +`0x988` | body read (batch 084) |
| `0x7000a5b260` | `0x100` | 1 | parses one criteria condition element, storing its field/condition/value strings into the criteri... | body read (batch main-044) |
| `0x7000a5b360` | `0x6d0` | 1 | maps a condition field name to its numeric id with a strcasecmp chain over type_id / rarity_id /... | body read (batch main-044) |
| `0x7000a5ba30` | `0xe8` | 2 | compares strings with strcasecmp and returns code 4 | body read (batch 084) |
| `0x7000a5bb94` | `0x184` | 1 | parses a progress criteria record: reads progress_current/progress_max, converts with atoi and st... | body read (batch main-044) |
| `0x7000a5bd18` | `0x688` | 1 | maps a progress stat name to its id with strcasecmp over INNINGS / AT_BATS / GAMES / RUNS / HITS... | body read (batch main-044) |
| `0x7000a5c420` | `0x6f0` | 1 | parses a stat-criteria XML block: name, criteria_id, sub_mode and the condition list, keeping the... | body read (batch main-044) |
| `0x7000a5cb10` | `0x124` | 3 | stream extraction into a `std::string` with istream helpers | body read (batch 084) |
| `0x7000a5cc34` | `0xac` | 0 | destroys iostream members using basic_streambuf/basic_iostream | body read (batch 084) |
| `0x7000a5ce60` | `0x320` | 1 | condition-check result logger via `f_7000a5d2a0` | body read (batch 084) |
| `0x7000a5d180` | `0x120` | 1 | debug dumper for one criteria record: prints a banner plus the F/C/V/PI/PC/PM fields of the recor... | body read (batch main-044) |
| `0x7000a5d2a0` | `0x160` | 1 | prints one condition-check result line and returns 1 when the check passed, 0 otherwise | body read (batch main-044) |
| `0x7000a5da00` | `0xabc` | 1 | SCREAM audio (`snd_stream_scream.cpp`): token splitter that counts the tokens of a stream string an... | body read (batch main-044) |
| `0x7000a5e5ec` | `0xd4` | 1 | atoi on stored string, compares result via switch on operator code `x2` | body read (batch 085) |
| `0x7000a5ec80` | `0x2a0` | 1 | builds a mission criteria record from XML (criteria_id, sub_mode) and reallocates the criteria ve... | body read (batch main-044) |
| `0x7000a5ef20` | `0x1cc` | 1 | parses criteria_id with stoi and builds a criteria object | body read (batch 085) |
| `0x7000a5f244` | `0xa8` | 0 | ostream inserter writing members, tests flag at +`0x48` | body read (batch 085) |
| `0x7000a5f2ec` | `0xb0` | 0 | ostream inserter, adjusts virtual base through vtable[-`0x18`] | body read (batch 085) |
| `0x7000a5f39c` | `0xb0` | 0 | ostream inserter freeing a temporary buffer via free | body read (batch 085) |
| `0x7000a5f44c` | `0xb0` | 0 | ostream inserter with flag +`0x48`, frees temporary via free | body read (batch 085) |
| `0x7000a5f4fc` | `0xb8` | 0 | ostream inserter on virtual base, frees temporary via free | body read (batch 085) |
| `0x7000a5f5b4` | `0x5c` | 0 | destructor: resets vtable from +`0xf38`, destroys streambuf at +`0x40` | body read (batch 085) |
| `0x7000a5f610` | `0x64` | 0 | deleting destructor: resets vtable +`0xf38`, frees buffer via free | body read (batch 085) |
| `0x7000a5fd50` | `0x20` | 2 | `std::vector` length_error trap: reports the vector literal through `f_700000e650` at offset +`0x4c0`,... | body read (batch main-044) |
| `0x7000a60044` | `0x14` | 2 | `std::vector` length_error path that reports the vector literal and then continues into `f_7000a60058` | body read (batch main-044) |
| `0x7000a60220` | `0x230` | 3 | inserts element with memmove, rebalances via `f_7000a60450` | body read (batch 085) |
| `0x7000a60450` | `0x180` | 1 | copies string elements with memmove and `f_70000e3894` | body read (batch 085) |
| `0x7000a608c8` | `0x18` | 1 | `std::vector` length_error trap: adds `0x4c0` to `x0` and calls `f_700000e650` with the vector message (2... | body read (batch main-044) |
| `0x7000a608e0` | `0xac` | 1 | allocates `0x1400` bytes with operator new[] and initialises `0x80` entries | body read (batch 085) |
| `0x7000a6098c` | `0x3c` | 1 | frees buffer at +0x0 and zeroes the pair | body read (batch 085) |
| `0x7000a609c8` | `0x34` | 2 | allocates `0x68`-byte object, stores it at global+`0xc50` | body read (batch 085) |
| `0x7000a609fc` | `0x3c` | 2 | destroys object at global+`0xc50` and clears the pointer | body read (batch 085) |
| `0x7000a60a70` | `0x320` | 1 | decompresses a block and prints BAD COMPRESS when the size check at +`0x14` fails, calling `f_7000a4`... | body read (batch main-044) |
| `0x7000a60d90` | `0x300` | 1 | clears a buffer with memset then calls `f_7000a45844` | body read (batch 085) |
| `0x7000a61090` | `0x170` | 1 | copies a block with memcpy, source chosen by compare | body read (batch 085) |
| `0x7000a61340` | `0x50c` | 1 | allocates a buffer with operator new[] and fills it | body read (batch 085) |
| `0x7000a6184c` | `0x14` | 1 | null-checked deallocator: returns when `x0` is null, otherwise tails to free | body read (batch main-044) |
| `0x7000a61860` | `0x780` | 2 | allocates a `0x158`-byte record with operator new[] and walks a string table, printing SKIP lines a... | body read (batch main-044) |
| `0x7000a61fe0` | `0x3c0` | 1 | allocates a `0x4b8`-byte block with operator new[] and fills it | body read (batch 085) |
| `0x7000a623a0` | `0x110` | 1 | builds stats block, logs TOTAL/MAX, frees the temporary | body read (batch 085) |
| `0x7000a62974` | `0xdc` | 134 | stores a string into map entry via strlen/memmove, tail `f_7000a62a50` | body read (batch 085) |
| `0x7000a62db4` | `0x124` | 32 | parses a result object, allocating the node with operator new; logs ResultObject FAILED TO PARSE... | body read (batch main-044) |
| `0x7000a62ed8` | `0xe8` | 20 | lazily builds the global name-hash map, returns interned entry | body read (batch 085) |
| `0x7000a62fc0` | `0x2e8` | 4 | interns a name into the string-to-hash table, reporting a StringToHashAdd collision when the new... | body read (batch main-044) |
| `0x7000a633a0` | `0x190` | 1 | prints the dedupe-key histogram: totals for keys used once, twice, three times, more than three a... | body read (batch main-044) |
| `0x7000a63530` | `0x370` | 1 | parses serialized object text and feeds `f_7000a638a0` | body read (batch 085) |
| `0x7000a63c90` | `0x1a0` | 279 | reads a string attribute by name using strlen | body read (batch 085) |
| `0x7000a63e30` | `0x150` | 25 | reads a float attribute by name via atof | body read (batch 085) |
| `0x7000a63f80` | `0x150` | 1 | reads a float attribute via atof then stores extra fields | body read (batch 085) |
| `0x7000a640d0` | `0x170` | 74 | parses a text setting into a value, comparing the input against the literal true with strcasecmp;... | body read (batch main-044) |
| `0x7000a64240` | `0x170` | 24 | reads an int attribute by name via atoi | body read (batch 085) |
| `0x7000a643b0` | `0x170` | 1 | reads an int attribute by name via atoi | body read (batch 085) |
| `0x7000a64520` | `0x170` | 502 | reads a long attribute by name via strtol | body read (batch 085) |
| `0x7000a64690` | `0x170` | 8 | reads an attribute by name via sscanf | body read (batch 085) |
| `0x7000a64800` | `0x1d0` | 6 | reads an int attribute by name via atoi, third variant | body read (batch 085) |
| `0x7000a649d0` | `0x1d0` | 5 | reads an int attribute by name via atoi, fourth variant | body read (batch 085) |
| `0x7000a64ba0` | `0x1f0` | 153 | reads an unsigned attribute by name via strtoul | body read (batch 085) |
| `0x7000a64d90` | `0x160` | 41 | reads an attribute by name via sscanf into two values | body read (batch 085) |
| `0x7000a65030` | `0x60` | 2 | formats into a `0x40`-byte buffer with snprintf then stores | body read (batch 085) |
| `0x7000a65090` | `0x60` | 106 | formats with snprintf and stores a named attribute | body read (batch 085) |
| `0x7000a650f0` | `0x60` | 12 | formats with snprintf and stores a named attribute | body read (batch 085) |
| `0x7000a65150` | `0x60` | 4 | formats with snprintf and stores a named attribute | body read (batch 085) |
| `0x7000a65210` | `0x40` | 2 | parses string member +`0x58` with atoi into *`x19` | body read (batch 085) |
| `0x7000a65760` | `0x260` | 1 | copies key/value pairs into a map bucket with memmove | body read (batch 085) |
| `0x7000a65bd8` | `0x288` | 13 | writes the XML header and checks the estimated document size, warning that a string was reallocat... | body read (batch main-044) |
| `0x7000a65e60` | `0x270` | 1 | serializes an object to XML text, sanitizing strings | body read (batch 085) |
| `0x7000a67160` | `0x370` | 3 | XML escaping pass: replaces &, <, >, quote and apostrophe with their entities, reporting Trying t... | body read (batch main-044) |
| `0x7000a674d0` | `0x41c` | 1 | walks XML text, sanitizing and escaping strings | body read (batch 085) |
| `0x7000a67a10` | `0x44` | 20 | constructor: sets vtable +`0x840`, memsets `0x1d4` bytes at +`0x4c` | body read (batch 085) |
| `0x7000a67bf4` | `0x48` | 3 | maps a singles reward type 8..`0x1f` to its table entry at +`0xb18`, logging SinglesRewardData(): Typ... | body read (batch main-044) |
| `0x7000a67c94` | `0x1ac` | 1 | resets the singles manager: zeroes the +`0x78`, +`0x18`/+`0x20` and +`0x10`/+`0x28`/+`0x40` sub-objects and t... | body read (batch main-044) |
| `0x7000a68398` | `0x3d8` | 4 | single-player challenge save loader: dispatches on SinglesChecksum / SinglesGroups / SinglesSets... | body read (batch main-044) |
| `0x7000a68770` | `0x2e0` | 2 | loads the singles checksum file, reading each value element of the Checksum section of the SINGLE... | body read (batch main-044) |
| `0x7000a68a50` | `0x580` | 1 | loads the singles groups file: walks every Group node of SINGLES GROUPS FILE XML into the Singles... | body read (batch main-044) |
| `0x7000a68fd0` | `0x740` | 1 | loads the singles sets file: reads Name, Description and GroupId for each SinglesMissionGroup node | body read (batch main-044) |
| `0x7000a69710` | `0xca0` | 1 | loads the singles moments file and drives the found-count dialog that asks whether to save and ap... | body read (batch main-044) |
| `0x7000a6a3b0` | `0x3e0` | 1 | serializes a moment object into XML elements | body read (batch 085) |
| `0x7000a6a8d0` | `0xe24` | 1 | front-end element factory: builds a menu element from XML (MLElement name=%s) and maps style name... | body read (batch main-044) |
| `0x7000a6bc10` | `0x350` | 1 | builds an array member with memmove from `f_7000a80d10` | body read (batch 085) |
| `0x7000a6bf60` | `0x694` | 1 | parses result object fields including USER WIN into structure | body read (batch 085) |
| `0x7000a6d050` | `0x490` | 150 | returns the global game-state singleton, thread-guarded | body read (batch 085) |
| `0x7000a6dbf0` | `0x580` | 7 | parses a numeric list from text with atoi into a vector | body read (batch 085) |
| `0x7000a6e170` | `0x580` | 3 | parses a numeric list from text with atoi, second variant | body read (batch 085) |
| `0x7000a6e6f0` | `0x4e0` | 7 | parses a string list into a vector via strlen and memmove | body read (batch 085) |
| `0x7000a6f910` | `0x320` | 3 | formats criteria progress into a text line via snprintf | body read (batch 085) |
| `0x7000a70c64` | `0x19c` | 1 | matches two card records on rarity_id and type_id and copies the better one, comparing the +`0x50`... | body read (batch main-044) |
| `0x7000a70e00` | `0x1080` | 1 | serializes a moment totals block: winning_totals, losing_totals and bonus_totals entries with the... | body read (batch main-044) |
| `0x7000a72aa0` | `0x1c0` | 1 | reads the outs_remaining situation value, matches it with strcmp and passes the setup object on t... | body read (batch main-044) |
| `0x7000a73580` | `0x6a0` | 6 | moment-criteria reader: matches the situation key outs_remaining and dispatches the parsed values... | body read (batch main-044) |
| `0x7000a73c20` | `0xbb0` | 7 | builds a moment setup from its XML: OptionsList, GameplaySetupData, OpponentTeamData, UsersTeamDa... | body read (batch main-044) |
| `0x7000a75080` | `0x6c0` | 14 | stashes the selected moment criteria: copies the criteria, goals and bonus_goals lists with their... | body read (batch main-044) |
| `0x7000a758a8` | `0x548` | 1 | formats one criteria entry: builds its desc and status text with snprintf and appends it to the c... | body read (batch main-044) |
| `0x7000a75f60` | `0x1d0` | 1 | parses a totals block: reads value and success under winning_totals and losing_totals into the re... | body read (batch main-044) |
| `0x7000a76b00` | `0x420` | 2 | walks a stat_binder block, pulling its condition, field, value and mode pairs; the map already na... | body read (batch main-044) |
| `0x7000a76f20` | `0xec0` | 1 | reads the three bonus criteria blocks first_bonus, second_bonus and third_bonus out of the moment... | body read (batch main-044) |
| `0x7000a77de0` | `0x1f0` | 1 | parses a moment lock settings: team_lock, series_lock and rarity_lock plus attempts, type and num... | body read (batch main-044) |
| `0x7000a781d0` | `0x6e0` | 1 | reads the gameplay options block: Balks, Ejections, GuessPitch, Quadrant, Classic and No Feedback... | body read (batch main-044) |
| `0x7000a788b0` | `0x130` | 2 | reads a team block: switches on TeamType between mlb_team and custom_team and stores TeamId, with... | body read (batch main-044) |
| `0x7000a789e0` | `0x358` | 1 | reads the criteria team block: TeamType selects mlb_team, custom_team or user_dd_team, then Crite... | body read (batch main-044) |
| `0x7000a78d38` | `0x28c` | 1 | reads the four current-player slots (cpu and user batter/pitcher) together with the two is-starte... | body read (batch main-044) |
| `0x7000a78fc4` | `0x25c` | 1 | parses a Type/Value pair into the starting situation variant object, delegating the sub-object bu... | body read (batch main-044) |
| `0x7000a79220` | `0x550` | 1 | reads the starting-situation gameplay block: HittingStyle, PitchLocation, the two AI bunt flags a... | body read (batch main-044) |
| `0x7000a79cd0` | `0xd90` | 6 | parses a moment reward list, reading type, value, rarity_id, type_id and last_name for each rewar... | body read (batch main-044) |
| `0x7000a7aa60` | `0xeec` | 8 | parses a moment header (name, description, num_games, cur_game, remaining_games) and refuses non-... | body read (batch main-044) |
| `0x7000a7b94c` | `0x54` | 13 | computes SinglesChecksum through `f_7000a68398` with flag 1 | body read (batch 085) |
| `0x7000a7bcf0` | `0x2e0` | 1 | loads the onboarding progress block: onboarding_phase, moments_total, moments_complete and the tr... | body read (batch main-044) |
| `0x7000a7c2d0` | `0x14` | 3 | `std::vector` length_error path that reports the vector literal and then continues into `f_7000a7c2e4` | body read (batch main-044) |
| `0x7000a7c2e4` | `0x30c` | 6 | assigns string members from another object via memmove | body read (batch 085) |
| `0x7000a7c5f0` | `0x174` | 1 | copies string vector elements, tail `f_7000a7c778` | body read (batch 085) |
| `0x7000a7c764` | `0x14` | 3 | `std::vector` length_error path at +`0x4c0` whose tail continues into `f_7000a7c778` | body read (batch main-044) |
| `0x7000a7c778` | `0x18` | 4 | `std::vector` length_error trap with the vector literal, four callers, ends inside the length_error... | body read (batch main-044) |
| `0x7000a7d828` | `0x18` | 2 | `std::vector` length_error trap reached from the groups vector code: reports the vector literal, 24... | body read (batch main-044) |
| `0x7000a7dd88` | `0x18` | 2 | `std::vector` length_error trap for the sets parser, raised at `x0 + 0x4c0` on the vector literal | body read (batch main-044) |
| `0x7000a7e7d0` | `0x20` | 5 | the most-reached `std::vector` length_error trap here: five callers, vector literal reported at `x0`... | body read (batch main-044) |
| `0x7000a7ea68` | `0x14` | 3 | `std::vector` length_error path that reports the vector literal and continues into `f_7000a7ea7c` | body read (batch main-044) |
| `0x7000a7ea7c` | `0x14` | 3 | `std::vector` length_error path whose tail continues into `f_7000a7ea90`, shared by three call sites | body read (batch main-044) |
| `0x7000a7fea4` | `0x1c` | 2 | `std::vector` length_error trap used by the two situation-vector resizers, 28 bytes with two trap s... | body read (batch main-044) |

</details>
<details>
<summary><code>0x7000a80000</code> – <code>0x7000abffff</code> · 438 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000a80190` | `0x20` | 2 | `std::vector` length_error trap for the situation data, 32 bytes and three trap sites at `x0 + 0x4c0` | body read (batch main-044) |
| `0x7000a805cc` | `0x14` | 2 | `std::vector` length_error path that reports the vector literal and continues into `f_7000a805e0` | body read (batch main-044) |
| `0x7000a816ec` | `0x32c` | 0 | formats hex text into buffer at +`0x2b8` | body read (batch 086) |
| `0x7000a81a18` | 0x4 | 0 | deleting destructor for CChallengeModuleSetupVsMLBArena: tails to free with no member releases | body read (batch main-044) |
| `0x7000a81a1c` | 0xc | 0 | class-name accessor: returns `x0 + 0x3ed`, the CChallengeModuleSetupVsMLBArena literal | body read (batch main-044) |
| `0x7000a81a28` | `0x24` | 0 | destructor hook for CChallengeStateInfoVsMLBArenaSetup: saves `x0` and calls `f_7001541118` with no m... | body read (batch main-044) |
| `0x7000a81a54` | 0xc | 0 | returns the CChallengeStateInfoVsMLBArenaSetup class-name pointer at `x0 + 0xdba` | body read (batch main-044) |
| `0x7000a81e04` | 0x4 | 0 | deleting destructor for CChallengeModuleSingles: a bare tail to free | body read (batch main-044) |
| `0x7000a81e08` | 0xc | 0 | class-name accessor returning `x0 + 0x889`, the CChallengeModuleSingles literal | body read (batch main-044) |
| `0x7000a81f50` | `0x2d4` | 1 | sets up the solo-play fielders: sets the +`0x5b` flag, logs the SOLO SETUP PLAY batter/1B/2B/3B lin... | body read (batch main-044) |
| `0x7000a82224` | `0x4c` | 0 | progress hook per tick: when the +`0x58` flag is set it runs `f_7000a81f50` and increments the +`0x60`... | body read (batch main-044) |
| `0x7000a82420` | `0x70c` | 0 | 913-line play-vtable slot 3 handler: rewrites the play state string through the marker table and... | body read (batch main-044) |
| `0x7000a82d8c` | `0x98` | 0 | swing-result packet handler: range-checks the id `0x86`..`0x90`, ORs the table flag into +`0x34` and re... | body read (batch main-044) |
| `0x7000a82e24` | `0x70` | 0 | network byte-order fixup: converts the two 16-bit fields of the packet with ntohs and rejects it... | body read (batch main-044) |
| `0x7000a82e94` | `0x70` | 0 | the same ntohs pair fixup for the second play vtable (slot 11): converts the +0x0/+0x2 words and... | body read (batch main-044) |
| `0x7000a82f04` | `0x68` | 0 | progress-off hook: logs the progress-off line, clears the +`0x5a` flag and copies the +0x9 byte int... | body read (batch main-044) |
| `0x7000a82f6c` | `0x68` | 0 | progress-off hook of the second play vtable: the same two logs but working on the +0x8, +0xa and... | body read (batch main-044) |
| `0x7000a82fd4` | `0x34` | 0 | game-over hook: logs the game-over line, clears +`0x5a` and sets the finished flag at +`0x5c` | body read (batch main-044) |
| `0x7000a83008` | `0x34` | 0 | game-over hook of the second play vtable: logs the game-over line, clears +0xa and sets +0xc | body read (batch main-044) |
| `0x7000a84728` | `0x58` | 0 | queries the universal profile: fetches it, checks the +`0x318` object and returns 0 when either is... | body read (batch main-044) |
| `0x7000a84780` | `0x1d0` | 0 | profile-view response handler: parses the reply and logs the view-profile timeout, setting cancel... | body read (batch main-044) |
| `0x7000a84a60` | `0xbc` | 0 | checks the stubs earning cap: reads the +`0x318` wallet and calls the client currency wallet purcha... | body read (batch main-044) |
| `0x7000a84b1c` | `0x4c` | 0 | sets client_currency_wallet_purchased in UNIVERSAL_PROFILE | body read (batch 086) |
| `0x7000a84b68` | `0x324` | 0 | loads a viewed profile: player_id, vanity and the equipped nameplate fields into the UNIVERSAL_PR... | body read (batch main-044) |
| `0x7000a84ecc` | 0x4 | 1 | UniversalProfileState virtual slot 0: a bare forwarder to `f_70007e10f0` with no extra work | body read (batch main-044) |
| `0x7000a84ef4` | `0x18` | 0 | UniversalProfileState slot 6: runs `f_70007df4cc` then `f_7000a84f0c` with `x1` = 1, i.e. a refresh req... | body read (batch main-044) |
| `0x7000a84f0c` | `0xe0` | 9 | issues the universal-profile refresh: takes the +`0x318` profile and runs the query with a response... | body read (batch main-044) |
| `0x7000a84fec` | 0x4 | 0 | UniversalProfileState slot 7: pure forwarder to `f_70007df4d0` | body read (batch main-044) |
| `0x7000a84ff0` | `0x284` | 2 | builds the universal-profile view request: packs username, vanity and level_prog into the UNIVERS... | body read (batch main-044) |
| `0x7000a85274` | 0xc | 1 | returns the UniversalProfileState class-name pointer at `x0 + 0xce` | body read (batch main-044) |
| `0x7000a852a4` | 0x4 | 0 | deleting destructor with no member cleanup: a bare tail to free for the `0x70021a1128` vtable | body read (batch main-044) |
| `0x7000a853d4` | 0x4 | 0 | deleting destructor for the string-holding class: a bare tail to free | body read (batch main-044) |
| `0x7000a85b58` | `0x1b4` | 2 | content-downloader cancel: formats the log text through the string helpers at +`0xf8` and drops the... | body read (batch main-044) |
| `0x7000a86968` | `0x254` | 4 | content-downloader disk load: rejects the load when m_state is wrong and rebuilds the +`0xf8` file-... | body read (batch main-044) |
| `0x7000a86bbc` | `0x36c` | 3 | loads a downloaded file from disk, computes its MD5 and logs the loaded/error/empty variants of t... | body read (batch main-044) |
| `0x7000a87280` | `0x318` | 1 | content-downloader fetching step: pulls the next pending entry, logs the download URL and starts... | body read (batch main-044) |
| `0x7000a87598` | `0x1bc` | 1 | content-downloader dequeue: validates m_state, pops the pending queue with memmove and reports th... | body read (batch main-044) |
| `0x7000a87754` | `0x188` | 2 | content-downloader fetch URL: destroys the old fetch at +`0xf0`, checks the service context and sta... | body read (batch main-044) |
| `0x7000a878dc` | `0xbc` | 1 | content-downloader fetching failure path: indexes the state table by +`0x24` and logs the UpdateFet... | body read (batch main-044) |
| `0x7000a87998` | `0x20c` | 1 | content-downloader save step: stores the fetched content to disk, logging when the automatic rost... | body read (batch main-044) |
| `0x7000a87ba4` | `0x410` | 0 | parses the content_update JSON: uuid, created_at, content_url and description per content_update_... | body read (batch main-044) |
| `0x7000a881c0` | `0x24c` | 2 | builds the download file name: writes NULL for an empty string, appends .zip and checks the parse... | body read (batch main-044) |
| `0x7000a884ac` | `0xd4` | 2 | formats a `0x21`-byte hash as hex text | body read (batch 086) |
| `0x7000a88580` | `0xdc` | 2 | content-downloader start download: validates the URL and content size, sets the external buffer a... | body read (batch main-044) |
| `0x7000a88720` | `0x180` | 1 | builds the User part of the request path, falling back to the literal at +`0x8a1` when the +`0xc00` u... | body read (batch main-044) |
| `0x7000a89ed0` | `0x100` | 1 | converts a stadium id between MLB25 and MLB24 by comparing the +`0x68` word and then re-dispatches... | body read (batch main-044) |
| `0x7000a89fd0` | `0x20` | 1 | tests type field +`0x60` against RIFF tag | body read (batch 086) |
| `0x7000a89ff0` | `0x64` | 1 | copies payload when +`0x60` equals the RIFF tag | body read (batch 086) |
| `0x7000a8a0b0` | `0x10` | 0 | tiny forwarder into `f_7000a8a0c0`, the CURRENCY_TRUNC number formatter | body read (batch main-044) |
| `0x7000a8a0c0` | `0x784` | 1 | initializes the currency/trend display block at +`0xbd8` with its six format ids and their float co... | body read (batch main-044) |
| `0x7000a8a870` | `0x18d0` | 1 | giant action-shot text builder: formats player and team fields into colour-coded strings keyed by... | body read (batch main-044) |
| `0x7000a8c140` | `0x110` | 1 | formats a signed 3-digit suffix with the ,%03d%s pattern into the caller buffer using snprintf an... | body read (batch main-044) |
| `0x7000a8c250` | `0xc0` | 1 | formats a number as plain units, thousands or millions depending on magnitude | body read (batch main-044) |
| `0x7000a8c310` | `0x318` | 4 | formats a date/time pair: combines the ISO timestamp and the long display form into one two-part... | body read (batch main-044) |
| `0x7000a8c628` | `0x2c` | 4 | team-id lookup: range-checks `x0`+1 against `0x1e` and indexes the table at +`0x83c`, falling back to t... | body read (batch main-044) |
| `0x7000a8c654` | `0x28` | 2 | second team-id lookup: bound `0x1d`, table at +`0x8b8` and the same TEAMIDERROR fallback at +`0xf75` | body read (batch main-044) |
| `0x7000a8c67c` | `0x24` | 1 | formats the CARD_%d_%d key from `x0` and `x1` and tail-calls the shared key formatter `f_7000200044` | body read (batch main-044) |
| `0x7000a8c6a0` | `0xa4` | 1 | formats the four-byte CARD_%02X_%02X_%02X_%02X key and tail-calls `f_7000200044` | body read (batch main-044) |
| `0x7000a8c744` | `0x15c` | 1 | builds a two-part key from the packed id at +0x4 and calls the `f_7000df0f50` / `f_7000df0fd0` pair | body read (batch main-044) |
| `0x7000a8cbbc` | `0x5c8` | 7 | formats a gameplay duration in minutes with snprintf and appends it to the caller string (7 callers) | body read (batch main-044) |
| `0x7000a8d9a0` | `0x7b8` | 2 | screen-stack pop loop: pops the screen set until the target is on top, warns when it pops past it... | body read (batch main-044) |
| `0x7000a8e158` | `0x78` | 22 | fires an animation on the current screen set, logging the fired animation or that the current scr... | body read (batch main-044) |
| `0x7000a8e1d0` | `0x94` | 1 | fires the icon-bar animation: asks `f_7000aa617c` for the icon set and logs the fired animation or... | body read (batch main-044) |
| `0x7000a8e264` | `0xc4` | 5 | focuses the icons screen set (id `0x19`) and logs the SetFocusIcons attempt with the focus changed... | body read (batch main-044) |
| `0x7000a8e328` | `0xc4` | 1 | focuses the online screen set (id `0x1a`) and logs the SetFocusOnline attempt with the focus result | body read (batch main-044) |
| `0x7000a8e3ec` | `0x1d0` | 30 | generic SetFocus for 30 call sites: picks the online or icons set by querying the two screen-set... | body read (batch main-044) |
| `0x7000a8e5bc` | `0x8c` | 1 | focus helper: asks the two screen-set queries which set is active (`0x19` or `0x1a`) and logs Unknown... | body read (batch main-044) |
| `0x7000a8e7a0` | `0x64` | 1 | clears the text input element: locates it through `f_7000a8e694` and logs failed to locate text inp... | body read (batch main-044) |
| `0x7000a8e804` | `0x8c` | 3 | reads the text input element current string at +`0x30` and reports failed to locate text input when... | body read (batch main-044) |
| `0x7000a8ef40` | `0x118` | 1 | formats time text with `f_70004bb1ec` %d%s | body read (batch 086) |
| `0x7000a8f8c0` | `0xb0` | 4 | opens a zip pak: checks the `0x4b50` PK header, clears the +`0x28` count and logs the pak's file count | body read (batch main-045) |
| `0x7000a8f970` | `0x1ac` | 4 | looks a file up by name in the open pak and unpacks it, comparing names with strcasecmp/strcmp | body read (batch main-045) |
| `0x7000a8fb1c` | `0x198` | 1 | zlib 1.2.12 inflate wrapper for one pak entry: reads the +0x8 method word, reports init failure o... | body read (batch main-045) |
| `0x7000a8fcb4` | `0xe8` | 0 | reads the DATA_REWARDS CURRENT_REWARD entry for the current team_id and returns the item pointer | body read (batch main-045) |
| `0x7000a8fde0` | `0x170` | 0 | builds the reward list from DATA_REWARDS: walks items/item_archetype_id and collects popper_item_... | body read (batch main-045) |
| `0x7000a8ff60` | `0x94` | 1 | vtable slot 289: writes the `0x20`-byte TEAM_INX entry at +`0xe18` plus a descriptor at `x1`, then tail... | body read (batch main-045) |
| `0x7000a8fff4` | `0x84` | 0 | ol_RewardPopup virtual slot 8: resets the popup through `f_7000df0dd4` and reloads the reward index... | body read (batch main-045) |
| `0x7000a900b0` | 0x4 | 1 | ol_RewardPopup destructor slot: 4-byte tail thunk to `f_70007e10f0` | body read (batch main-045) |
| `0x7000a900d8` | `0x24` | 0 | ol_RewardPopup slot 6: calls `f_70007df4cc` then clears the +`0x98` dword | body read (batch main-045) |
| `0x7000a900fc` | `0x7c` | 0 | ol_RewardPopup slot 7: fetches the CURRENT_REWARD record at +`0x1f8` and pushes it into the popup | body read (batch main-045) |
| `0x7000a901ec` | `0x17c` | 0 | screen registration for ol_RewardPopup: builds the path, matches names with strcasecmp, one indir... | body read (batch main-045) |
| `0x7000a90368` | `0x50` | 2 | opens ol_RewardPopup from object at +`0x1f8` | body read (batch 086) |
| `0x7000a903b8` | `0x8c` | 1 | finds the loaded ol_RewardPopup object by name (strcmp) and re-binds it with the +`0xff` argument | body read (batch main-045) |
| `0x7000a90444` | 0xc | 0 | ol_RewardPopup slot 4: returns the object's name pointer at +`0x80e` | body read (batch main-045) |
| `0x7000a90474` | 0x4 | 0 | vector vtable `0x70021a1330` slot 1: tail-calls free() on the container storage | body read (batch main-045) |
| `0x7000a905a4` | 0x4 | 0 | `std::string` vtable `0x70021a1398` slot 1: tail-calls free() on the string buffer | body read (batch main-045) |
| `0x7000a905a8` | `0x248` | 0 | `std::string` virtual `0x70021a1398` slot 2: bounds check at +`0x18`, then strlen+memmove to rewrite th... | body read (batch main-045) |
| `0x7000a907f0` | `0x160` | 1 | `std::string` virtual `0x70021a1398` slot 3: second mutator using strlen/memmove with a length_error... | body read (batch main-045) |
| `0x7000a90a54` | 0x4 | 1 | OnlineHRD vtable slot 0 destructor thunk: tails to `f_7000ab3610` | body read (batch main-045) |
| `0x7000a90a7c` | `0x18` | 0 | OnlineHRD slot 6: switches the online mode to 4 and logs the transition | body read (batch main-045) |
| `0x7000a90a94` | `0x48` | 0 | OnlineHRD slot 7: on teardown, skips a negative mode, resets with `f_70009d5320` and restores the mode | body read (batch main-045) |
| `0x7000a90adc` | 0xc | 0 | OnlineHRD slot 4: returns the object's name pointer at +`0xe75` | body read (batch main-045) |
| `0x7000a90b3c` | 0x4 | 1 | ShowLive vtable slot 0 destructor thunk: tails to `f_7000ab3610` | body read (batch main-045) |
| `0x7000a90b64` | `0x8c` | 0 | ShowLive slot 6: enters the In Play Now Live mode (to 5) and starts its setup flow | body read (batch main-045) |
| `0x7000a90bf0` | `0x50` | 0 | ShowLive slot 7: tears down the In Play Now Live state via `f_70007ae5bc` and restores the mode | body read (batch main-045) |
| `0x7000a90c40` | 0xc | 0 | ShowLive slot 4: returns the name pointer at +`0x82` | body read (batch main-045) |
| `0x7000a90c70` | `0x50` | 0 | matches the "challenge" name at +`0xd87` and, when `x3` is given, sets the matchup_info_texture; retu... | body read (batch main-045) |
| `0x7000a90cc0` | `0x634` | 0 | builds a paged, sorted result request: reads offset, page, per_page and sort_column and fills the... | body read (batch main-045) |
| `0x7000a91324` | 0x4 | 1 | COTW vtable slot 0 destructor thunk: tails to `f_7000ab3610` | body read (batch main-045) |
| `0x7000a9134c` | `0x18` | 0 | COTW slot 6: switches the online mode to 1 and logs the transition | body read (batch main-045) |
| `0x7000a91364` | `0x28` | 0 | COTW slot 7: calls `f_70009d5320` and, when it returns non-null, switches the mode to 0 | body read (batch main-045) |
| `0x7000a9138c` | 0xc | 0 | COTW slot 4: returns the name pointer at +`0xe8b` | body read (batch main-045) |
| `0x7000a913bc` | 0x4 | 0 | `std::string` vtable `0x70021a1578` slot 1: tail-calls free() on the buffer | body read (batch main-045) |
| `0x7000a913c0` | `0x248` | 0 | `std::string` virtual `0x70021a1578` slot 2: bounds check at +`0x18` then strlen+memmove rewrite | body read (batch main-045) |
| `0x7000a91608` | `0x160` | 1 | `std::string` virtual `0x70021a1578` slot 3: reuses the +`0x18` storage with strlen+memmove and a throw... | body read (batch main-045) |
| `0x7000a9183c` | `0x98` | 1 | formats a chat key with snprintf(`"CHATTEXT_%d_%d"`, ...) and posts it to the chat widget at +`0xb30` | body read (batch main-045) |
| `0x7000a919b0` | `0x42c` | 1 | sends a chat message via `f_70009f00e0` | body read (batch 086) |
| `0x7000a91f7c` | `0x98` | 1 | formats a chat key with snprintf(`"CHATOOB_%d_%d"`, ...) and posts it to the widget at +`0xb90` | body read (batch main-045) |
| `0x7000a920d0` | `0x42c` | 1 | sends a chat message via `f_70009f00e0` on another channel | body read (batch 086) |
| `0x7000a92614` | `0x2c` | 0 | registers the HitZone widget: calls `f_70004811d4` with `x1`=1 on the +`0xe48` object and returns 0 | body read (batch main-045) |
| `0x7000a9289c` | `0xd0` | 0 | flips the +`0x5c0` flag and reloads either the DATA_STATS_ONLINE or the plain DATA_STATS row | body read (batch main-045) |
| `0x7000a92acc` | `0x134` | 1 | loads DATA_ITEM_PLAYER records, 2133 ops | body read (batch 086) |
| `0x7000a92c00` | `0x70` | 1 | resolves the DATA_ITEM_PLAYER record (key at +`0xdc4`, sub-key +`0xb91`) and returns 0; three trap sites | body read (batch main-045) |
| `0x7000a92c70` | `0x8a8` | 0 | discards a PXP reroll: validates the item id at +`0x470` and rewrites pxp_level_replaced and the at... | body read (batch main-045) |
| `0x7000a93518` | `0x5d8` | 0 | parses an ITEM_MODS entry (category, rarity, item via atoi) into the item's mod group list | body read (batch main-045) |
| `0x7000a93af0` | `0x1018` | 0 | walks the item_ids table for the running game mode, advancing cur_idx and rebuilding the token/pl... | body read (batch main-045) |
| `0x7000a94b08` | `0xa8` | 1 | attaches the captain entry (captain_id from +`0x454`) to the lineup under the CAPT key | body read (batch main-045) |
| `0x7000a94bb0` | `0x1c0` | 0 | emits the tutorial entry: reads item_id (+`0x454`) and the +`0x470` flag and writes the item id back | body read (batch main-045) |
| `0x7000a94d70` | `0x260` | 0 | writes cur_reroll_upgrade_id and the reroll_upgrade block for the selected item id at +`0x454` | body read (batch main-045) |
| `0x7000a94fd0` | `0x254` | 0 | swaps a reroll upgrade: copies swap_in_upgrade_id and upgrade_level into the item when +`0x470` is... | body read (batch main-045) |
| `0x7000a95250` | `0x578` | 1 | vtable slot 290: builds the PLAYER attribute table (NUM_ATTRIBS/ATTRNAME/ATTRVAL) at +`0x2a8`, tail... | body read (batch main-045) |
| `0x7000a95ae8` | `0x88` | 0 | ItemPlayerCard slot 6 (reset): zeroes +`0x5a0`/+`0x59c`/+`0x608`/+`0x640` and fills +`0x5c8` with `0x09` bytes | body read (batch main-045) |
| `0x7000a95b70` | `0xe8` | 0 | ItemPlayerCard slot 7: allocates a `0x20`-byte node for the card's +`0xc50` widget and links it | body read (batch main-045) |
| `0x7000a95ce8` | `0x828` | 0 | ItemPlayerCard slot 8 (draw): reads DATA_ITEM_PLAYER and lays out the card text, incl. pitches.pi... | body read (batch main-045) |
| `0x7000a96980` | `0x210` | 3 | formats the four skill labels (PITCHING, FIELDING, BATTING, BASERUNNING) with snprintf into the card | body read (batch main-045) |
| `0x7000a96b90` | `0x5a0` | 1 | rebuilds the market_history list on the item card: clears +`0x5a0` and appends the rows keyed at +0... | body read (batch main-045) |
| `0x7000a97130` | `0x510` | 1 | computes the PXP upgrade-button state from cur_level, my_seq, next_pxp_at and seq_total | body read (batch main-045) |
| `0x7000a9776c` | `0x1d4` | 3 | copies ItemPlayerCard fields and stores at +`0x4c0` | body read (batch 086) |
| `0x7000a97940` | 0xc | 1 | ItemPlayerCard slot 4: returns the name pointer at +`0x841` | body read (batch main-045) |
| `0x7000a97970` | `0x20` | 2 | `std::vector` bounds check on the container at +`0x4c0`; throws length_error through `f_700000e650` | body read (batch main-045) |
| `0x7000a97adc` | `0x14` | 2 | vector bounds throw on +`0x4c0` followed by operator delete of the container | body read (batch main-045) |
| `0x7000a97af0` | 0x4 | 1 | vtable `0x70021a18a0` slot 1: tail-calls free() on the container storage | body read (batch main-045) |
| `0x7000a97c20` | 0x4 | 0 | `std::string` vtable `0x70021a1908` slot 1: tail-calls free() on the buffer | body read (batch main-045) |
| `0x7000a97c24` | `0x248` | 0 | `std::string` virtual `0x70021a1908` slot 2: bounds check at +`0x18` then strlen+memmove rewrite | body read (batch main-045) |
| `0x7000a97e6c` | `0x160` | 1 | `std::string` virtual `0x70021a1908` slot 3: writes the result string through strlen+memmove with a t... | body read (batch main-045) |
| `0x7000a980a0` | 0x4 | 0 | vtable `0x70021a1980` slot 1: tail-calls free() on the container storage | body read (batch main-045) |
| `0x7000a989a0` | `0x20` | 1 | `std::vector` bounds check on the +`0x4c0` container, throwing through `f_700000e650` | body read (batch main-045) |
| `0x7000a98b74` | `0x2c` | 0 | second HitZone registration: calls `f_70004811d4` on +`0xe48` with `x1`=1 and returns 0 | body read (batch main-045) |
| `0x7000a98dfc` | `0x13c` | 0 | flips the +`0x5c0` flag and reloads the advanced (DATA_STATS_ADV_ONLINE) stats row | body read (batch main-045) |
| `0x7000a98f38` | `0x168` | 0 | parses atoi and loads DATA_ITEM_PLAYER records, 1186 ops | body read (batch 086) |
| `0x7000a990a0` | `0xdd4` | 0 | walks the appearance_names token list for item_ids/cur_idx and rebuilds the player appearance list | body read (batch main-045) |
| `0x7000a99e74` | `0xac` | 1 | appearance-panel copy of the captain setup: writes captain_id/CAPT from the +`0x454` slot | body read (batch main-045) |
| `0x7000a99f20` | `0x1b0` | 0 | advances the item_id/game_mode_id pair, checking +`0x454`+1 and +`0x470`+1 before writing | body read (batch main-045) |
| `0x7000a9a0d0` | `0x230` | 0 | writes cur_reroll_upgrade_id into the reroll Upgrade block of the selected item (+`0x454`) | body read (batch main-045) |
| `0x7000a9a300` | `0x254` | 0 | swap-in upgrade copy on the appearance card: validates +`0x470` and writes swap_in_upgrade_id and u... | body read (batch main-045) |
| `0x7000a9a580` | `0x4b8` | 1 | vtable slot 291: builds the second PLAYER attribute table at +`0x720` (NUM_ATTRIBS/ATTRNAME/ATTRVAL) | body read (batch main-045) |
| `0x7000a9ac74` | `0x5c` | 0 | ItemPlayerCard_Old slot 6 (reset): zeroes +`0x5a0`/+`0x5a4` and fills +`0x578`..+`0x590` with `0x0a` bytes | body read (batch main-045) |
| `0x7000a9acd0` | `0xe4` | 0 | ItemPlayerCard_Old slot 7: allocates a `0x20`-byte node for the +`0xc50` widget and links it | body read (batch main-045) |
| `0x7000a9ae44` | `0x79c` | 0 | ItemPlayerCard_Old slot 8 (draw): lays out the old card from DATA_ITEM_PLAYER and pitches.pitch.v... | body read (batch main-045) |
| `0x7000a9b9a0` | `0x210` | 3 | old-card copy of the four skill label formatter (PITCHING, FIELDING, BATTING, BASERUNNING) | body read (batch main-045) |
| `0x7000a9bbb0` | `0x5a0` | 1 | old-card market_history builder: clears the +`0x5a4` count and reads the +`0x5ce` key | body read (batch main-045) |
| `0x7000a9c150` | `0x510` | 1 | old-card PXP upgrade-button state from cur_level, my_seq, next_pxp_at and seq_total | body read (batch main-045) |
| `0x7000a9c78c` | `0x1d4` | 3 | copies ItemPlayerCard_Old fields and stores at +`0x4c0` | body read (batch 086) |
| `0x7000a9c960` | 0xc | 1 | ItemPlayerCard_Old slot 4: returns the name pointer at +`0x372` | body read (batch main-045) |
| `0x7000a9c990` | `0x20` | 2 | old-card vector bounds check on the +`0x4c0` container, throwing through `f_700000e650` | body read (batch main-045) |
| `0x7000a9cafc` | `0x14` | 2 | old-card vector bounds throw followed by operator delete of the container | body read (batch main-045) |
| `0x7000a9cb10` | 0x4 | 1 | vtable `0x70021a1bd8` slot 1: tail-calls free() on the container storage | body read (batch main-045) |
| `0x7000a9cc40` | 0x4 | 0 | old-card `std::string` vtable `0x70021a1c40` slot 1: tail-calls free() on the buffer | body read (batch main-045) |
| `0x7000a9cc44` | `0x248` | 0 | old-card `std::string` virtual slot 2: bounds check at +`0x18` then strlen+memmove rewrite | body read (batch main-045) |
| `0x7000a9ce8c` | `0x160` | 1 | old-card `std::string` virtual slot 3: strlen+memmove result writer with a length_error path | body read (batch main-045) |
| `0x7000a9d0c0` | 0x4 | 0 | vtable `0x70021a1cb8` slot 1: tail-calls free() on the container storage | body read (batch main-045) |
| `0x7000a9d9c0` | `0x20` | 1 | vector bounds check on the +`0x4c0` container, throwing through `f_700000e650` | body read (batch main-045) |
| `0x7000a9db94` | `0x188` | 0 | CChallengeModuleSetupRaids::Start: allocates and wires the raid challenge object at +`0x2b8` | body read (batch main-045) |
| `0x7000a9dd1c` | `0x40` | 0 | CChallengeModuleRaidsSendInvite::Start: sends the queued invites and logs the sent count | body read (batch main-045) |
| `0x7000a9ddb0` | `0x16c` | 0 | CChallengeModuleRaidsJoinMatch::Start: creates the challenge and logs its creation | body read (batch main-045) |
| `0x7000a9df1c` | `0x1a0` | 0 | CChallengeModuleRaidsJoinMatch::Update: polls the match and logs when it is ready | body read (batch main-045) |
| `0x7000a9e0bc` | `0x274` | 0 | CChallengeModuleRaidsJoinGameSession::Start: builds the session id at +`0x164` and starts the join | body read (batch main-045) |
| `0x7000a9e330` | `0x50` | 1 | closes the pending session callback: clears +`0xa48` and reports RaidGameSession::OnConnect | body read (batch main-045) |
| `0x7000a9e380` | `0x114` | 0 | CChallengeModuleRaidsJoinGameSession::Update: state machine on +0x8 (3/2/1) reporting local ready | body read (batch main-045) |
| `0x7000a9e498` | `0x84` | 0 | builds Hello text then htons and `f_7000a49d68` | body read (batch 086) |
| `0x7000a9e564` | 0x4 | 0 | CChallengeModuleSetupRaids vtable slot 1: tail-calls free() | body read (batch main-045) |
| `0x7000a9e568` | 0xc | 0 | returns the class name pointer at +`0xcb9` ("CChallengeModuleSetupRaids") | body read (batch main-045) |
| `0x7000a9e57c` | 0x4 | 0 | CChallengeModuleRaidsSendInvite vtable slot 1: tail-calls free() | body read (batch main-045) |
| `0x7000a9e580` | 0xc | 0 | returns the class name pointer at +`0xcc6` ("CChallengeModuleRaidsSendInvite") | body read (batch main-045) |
| `0x7000a9e594` | 0xc | 0 | returns the class name pointer at +`0xe99` ("CChallengeModuleRaidsJoinMatch") | body read (batch main-045) |
| `0x7000a9e5a8` | 0x4 | 0 | CChallengeModuleRaidsJoinGameSession vtable slot 1: tail-calls free() | body read (batch main-045) |
| `0x7000a9e5ac` | 0xc | 0 | returns the class name pointer at +`0xb6` ("CChallengeModuleRaidsJoinGameSession") | body read (batch main-045) |
| `0x7000a9e5c0` | 0xc | 0 | returns the class name pointer at +`0xeb8` ("CChallengeModuleRaidsMatchDone") | body read (batch main-045) |
| `0x7000a9eed8` | `0x70` | 2 | loads NLB and JETER storyline XML via `f_7000a9ef48` | body read (batch 086) |
| `0x7000a9ef48` | `0x308` | 1 | parses NLB and JETER storyline XML, logs final size | body read (batch 086) |
| `0x7000a9f250` | `0x680` | 2 | parses the NLB storylines XML file into storyline records (name, description, name_texture) | body read (batch main-046) |
| `0x7000a9f8d0` | `0x8d0` | 2 | parses the Jeter storyline XML into chapter records (storyline_group, chapter, criteria_description) | body read (batch main-046) |
| `0x7000aa0470` | `0xac` | 1 | copies string via memmove and basic_string then tails `f_7000aa051c` | body read (batch 087) |
| `0x7000aa0630` | `0x370` | 3 | rebuilds vector at +`0x10` with memmove then tails `f_7000aa09a0` | body read (batch 087) |
| `0x7000aa0f78` | `0x18` | 4 | length_error path for the vector at `x0`+`0x4c0`: formats the "vector" message and calls the exceptio... | body read (batch main-046) |
| `0x7000aa1270` | `0x14` | 1 | length_error reporter for the second vector at `x0`+`0x4c0`, then tail into `f_7000aa1284` | body read (batch main-046) |
| `0x7000aa17c8` | `0x48` | 0 | parses first argument with atoi and logs selected server | body read (batch 087) |
| `0x7000aa19d4` | `0x48` | 0 | parses text with strtol and stores it at +`0xb8` | body read (batch 087) |
| `0x7000aa1b40` | `0x274` | 0 | formats a "%04d-%02d-%02d 00:00:00" timestamp buffer from strtol-parsed fields; reads the object... | body read (batch main-046) |
| `0x7000aa1fe0` | `0x914` | 0 | serialises the account settings (timezone, is_dst, favorite_team_id, content_restricted, textures... | body read (batch main-046) |
| `0x7000aa28f4` | `0x74` | 1 | reads the "platform" value from the "console" params and writes it into the caller's object at +0... | body read (batch main-046) |
| `0x7000aa2968` | `0x64` | 0 | reads the `"is_linked"` field of the "AccountLink" JSON object and stores the parsed boolean | body read (batch main-046) |
| `0x7000aa29cc` | `0x68` | 0 | fetches the "Token" field and logs "Purchase service token: %s" | body read (batch main-046) |
| `0x7000aa2a34` | `0xd4` | 0 | parses the EULA policy (policy_type / is_accepted) and records EULA_ACCEPTED | body read (batch main-046) |
| `0x7000aa2b08` | `0x60` | 0 | reads `"fav_team"` from the "AccountSettings" JSON and writes it to the caller's out param | body read (batch main-046) |
| `0x7000aa2ba8` | `0x3c` | 0 | assigns string argument to member string at +`0xc0` | body read (batch 087) |
| `0x7000aa2be4` | `0x3c` | 0 | assigns string argument to member string at +`0xd8` | body read (batch 087) |
| `0x7000aa2c20` | `0x3c` | 0 | assigns string argument to member string at +`0xf0` | body read (batch 087) |
| `0x7000aa2c5c` | `0x3c` | 0 | assigns string argument to member string at +`0x108` | body read (batch 087) |
| `0x7000aa2c98` | `0x3c` | 0 | assigns string argument to member string at +`0x120` | body read (batch 087) |
| `0x7000aa2cd4` | `0x3c` | 0 | assigns string argument to member string at +`0x138` then tails `f_7000df0950` | body read (batch 087) |
| `0x7000aa2d20` | `0x1b0` | 1 | vtable slot 292: fills the login tab's six field entries (EMAIL, PASSWORD, BIRTH_MONTH/DAY/YEAR)... | body read (batch main-046) |
| `0x7000aa3088` | `0x24` | 0 | destructor: calls `f_7000aa2f64` then frees this | body read (batch 087) |
| `0x7000aa31e4` | `0xfc` | 0 | vtable slot 8: renders the entry's value field as "********" via the text helpers | body read (batch main-046) |
| `0x7000aa32e0` | 0xc | 0 | vtable slot 4: returns the `"ol_OnlineEntry"` label pointer at this+`0x959` | body read (batch main-046) |
| `0x7000aa3444` | `0x94` | 0 | compares field +`0x18` with argument then allocates via operator new | body read (batch 087) |
| `0x7000aa3d34` | `0x18c` | 1 | advances the register state machine at +0xc and logs "CNetPlayerAuthRegister::SetRegisterState :... | body read (batch main-046) |
| `0x7000aa3ec0` | `0xd0` | 0 | logs "CNetPlayerAuthRegister::OnAuthComplete : %s complete." or the failed variant, chosen by LD3... | body read (batch main-046) |
| `0x7000aa3f90` | `0x16c` | 1 | register-state setter: reads the state at +0xc, guards on the +`0x408` session and logs the state c... | body read (batch main-046) |
| `0x7000aa42ac` | `0x44` | 2 | sets the state at +0xc to 3 and clears +`0x30`, logging "CNetPlayerAuthRegister::SetState : state i... | body read (batch main-046) |
| `0x7000aa4480` | `0xc0` | 1 | vtable slot 293: fills the announcement dialog at this+`0x9e8` from ANNC_DLG_TITLE / ANNC_DLG_INFO | body read (batch main-046) |
| `0x7000aa4540` | `0x98` | 0 | tests the EULA flags at +`0xb0`/+`0xb1`/+`0xb6` and runs the "EULA Show Accept" path | body read (batch main-046) |
| `0x7000aa4644` | `0x44` | 0 | assigns optional string argument to member string at +`0xb8` | body read (batch 087) |
| `0x7000aa4688` | `0x44` | 0 | assigns optional string argument to member string at +`0xd0` | body read (batch 087) |
| `0x7000aa46cc` | `0x44` | 0 | assigns optional string argument to member string at +`0xe8` | body read (batch 087) |
| `0x7000aa4710` | `0x5c` | 0 | returns the stored policy text (inline at +`0xb9` or heap pointer at +`0xc0`) after comparing it with... | body read (batch main-046) |
| `0x7000aa476c` | `0x44` | 0 | parses decimal argument text with strtol base 10 | body read (batch 087) |
| `0x7000aa47b0` | `0x44` | 0 | parses decimal argument text with strtol and applies it | body read (batch 087) |
| `0x7000aa47f4` | `0x7c` | 0 | reads the `"current_announcement"` property and stores it into the +`0x98` slot | body read (batch main-046) |
| `0x7000aa4870` | `0x224` | 0 | builds the policy JSON (policy_type / policy / is_accepted) from the text at +`0xb9`/+`0xc8` | body read (batch main-046) |
| `0x7000aa4a94` | `0xc0` | 1 | parses `"was_accepted"` for the PRIVACY policy and updates the stored flag | body read (batch main-046) |
| `0x7000aa4b54` | `0x74` | 0 | sets the announcements-loaded flag at +`0xb3` and reads the `"announcement_list"` array | body read (batch main-046) |
| `0x7000aa4d18` | `0x24` | 0 | destructor calling `f_7000aa4c18` then frees this | body read (batch 087) |
| `0x7000aa4d3c` | `0x100` | 0 | vtable slot 6 (ol_Announcements): resets the announcement state at +`0xa8`/+`0xb0`..+`0xb6` and refresh... | body read (batch main-046) |
| `0x7000aa4f5c` | 0xc | 0 | vtable slot 4: returns the `"ol_Announcements"` label pointer at this+`0xca4` | body read (batch main-046) |
| `0x7000aa5570` | `0x24` | 0 | destructor calling `f_7000aa556c` then frees this | body read (batch 087) |
| `0x7000aa559c` | 0xc | 0 | vtable slot 4: returns the `"ol_LoginMisc"` label pointer at this+`0xfb0` | body read (batch main-046) |
| `0x7000aa55d0` | `0xf0` | 5 | looks up entry in map at +`0xa38` and compares names with strcmp | body read (batch 087) |
| `0x7000aa57c4` | `0x188` | 1 | lazily creates the per-thread object at +`0xe20` using tpidr, the g_ThreadId init routine and `nn::o`... | body read (batch main-046) |
| `0x7000aa594c` | `0x588` | 0 | vtable slot 2: builds the CareerData/options/quirks screen, binding its textures through the Asse... | body read (batch main-046) |
| `0x7000aa6394` | `0x1f8` | 0 | initialises per-thread object via `nn::os::GetCurrentThread` | body read (batch 087) |
| `0x7000aa698c` | `0x44` | 1 | prints the "**********************************ENTERING FRONTEND." banner with five puts calls | body read (batch main-046) |
| `0x7000aa69d0` | `0x194` | 0 | requests input `0x16` state 4 and creates object via operator new | body read (batch 087) |
| `0x7000aa6d78` | `0xa8` | 0 | vtable slot 0: records the frontend exit time and logs "FE EXIT %2.2f" | body read (batch main-046) |
| `0x7000aa6e20` | `0x84` | 0 | vtable slot 1: prints "Time to exit frontend: %5.2f" and the leaving-frontend banner | body read (batch main-046) |
| `0x7000aa708c` | `0x24` | 0 | destructor calling `f_7000aa7088` then frees this | body read (batch 087) |
| `0x7000aa74a0` | `0x78` | 0 | handles event `0x298`: when its payload is 1, plays the PLAY_BALL / RTTS_START_GAME sound at volume... | body read (batch main-046) |
| `0x7000aa7544` | `0x114` | 0 | routes the SFX/crowd/menu volume settings (events `0x10e` and `0x170`, kind 4) to the mixer | body read (batch main-046) |
| `0x7000aa76c8` | `0x23c` | 0 | switches on mining-game sound ids `0x244`..`0x2db` and starts the matching MG_* effect | body read (batch main-046) |
| `0x7000aa7904` | `0xa0` | 0 | handles `"STOP_ALL_SCENE_SOUNDS"`: stops the scene emitters and resets the scene-sound state | body read (batch main-046) |
| `0x7000aa79a4` | `0x18` | 0 | plays the `"DRAFT_ENTER"` scene sound: event 3 with volume `0x400` | body read (batch main-046) |
| `0x7000aa7d1c` | `0x5c4` | 1 | switches on scene-sound ids `0x78`..`0x99` and starts the matching close/enter sound | body read (batch main-046) |
| `0x7000aa84c0` | `0x740` | 1 | vtable slot 295: builds the profile card widgets (name plate and icon textures, movies) and submi... | body read (batch main-046) |
| `0x7000aa8d80` | `0x98` | 0 | searches the list at +`0xf04` for the entry whose name matches "plus" with strcasecmp | body read (batch main-046) |
| `0x7000aa8e18` | `0x130` | 0 | parses float argument with atof for parameter index | body read (batch 087) |
| `0x7000aa8f48` | `0x1ac` | 0 | parses the practice-mode argument and returns the Batting/Pitching practice entry (BATTING_PRACTI... | body read (batch main-046) |
| `0x7000aa90f4` | `0x4c` | 0 | parses int with atoi and calls `f_70005e6b40` | body read (batch 087) |
| `0x7000aa91d4` | `0x184` | 0 | parses a one-argument config value and writes the resulting boolean to *`x21`, defaulting to "false" | body read (batch main-046) |
| `0x7000aa93f8` | `0xf8` | 0 | parses movie argument and calls `f_7000892ae0` for CROSS Movies | body read (batch 087) |
| `0x7000aa9590` | `0x10c` | 1 | parses movie id and starts playback via `f_7000892ae0` | body read (batch 087) |
| `0x7000aa969c` | `0x3d0` | 1 | parses the tutorial FMV record (animation_skipped, duration_sec) into the TutorialFMV object | body read (batch main-046) |
| `0x7000aa9b30` | `0x30` | 0 | stores atoi result into field at +`0xae8` | body read (batch 087) |
| `0x7000aa9c34` | `0x64` | 0 | parses int, adds one and calls `f_70008dc780` | body read (batch 087) |
| `0x7000aa9ec0` | `0x644` | 0 | records a screen mark: classifies it against NULL/PREV/CHAL/SAFE/OFFLINE and logs it with the mar... | body read (batch main-046) |
| `0x7000aaa504` | `0x3c` | 1 | parses int and applies it twice via `f_7001340450` | body read (batch 087) |
| `0x7000aaa540` | `0x34` | 0 | sets controller style set from atoi argument | body read (batch 087) |
| `0x7000aaa60c` | `0x740` | 0 | serialises the display settings (video_width, video_height, video_mode, connection_type) into JSO... | body read (batch main-046) |
| `0x7000aaad94` | `0xa0` | 0 | parses int and applies it via `f_70004ba12c` and `f_70007a4c40` | body read (batch 087) |
| `0x7000aaae34` | `0x18c` | 0 | parses int and applies it via `f_70004ba284` and `f_70004ba15c` | body read (batch 087) |
| `0x7000aab170` | `0x1f4` | 0 | parses int and applies it via `f_70007a62d0` | body read (batch 087) |
| `0x7000aab364` | `0x234` | 0 | builds handler via `f_70018a38a0` and applies an integer parameter | body read (batch 087) |
| `0x7000aab610` | `0x50` | 0 | returns whether the config value at *`x2` is "true" (strcmp) and applies it via `f_70008e0510` | body read (batch main-046) |
| `0x7000aab6d0` | `0x14c` | 0 | copies text with strncpy then calls `f_7000aa9590` | body read (batch 087) |
| `0x7000aab870` | `0x88` | 1 | allocates new node for list at +`0x520` and calls `f_7000aa8c30` | body read (batch 087) |
| `0x7000aab8f8` | `0x88` | 0 | resolves id `0x1a` through the name table and runs the `"TopLevel_ToOnline"` transition when `x1` == 3 | body read (batch main-046) |
| `0x7000aabae4` | `0x59c` | 1 | applies the `"_BKG"` background variant of the widget texture through `f_7000df0dd4` and `f_7000df0ed0` | body read (batch main-046) |
| `0x7000aac080` | `0xf4` | 5 | resizes string with strlen and memmove | body read (batch 087) |
| `0x7000aac44c` | `0x48` | 1 | allocates object with operator new and stores it at +`0x200` | body read (batch 087) |
| `0x7000aac494` | `0x30` | 1 | frees object at +`0x200` and clears the pointer | body read (batch 087) |
| `0x7000aac590` | `0x90` | 1 | copies string into buffer at +`0x550` with strncpy | body read (batch 087) |
| `0x7000aac620` | `0xa0` | 6 | iterates string at +`0x550` with virtual calls and strncpy | body read (batch 087) |
| `0x7000aac734` | `0x9c` | 0 | parses a "true"/"false" (or numeric) config value into the out value behind `x3` | body read (batch main-046) |
| `0x7000aaca2c` | `0x168` | 0 | parses an argument list into ids, resolving each item through `f_7000aaf7a8` and falling back to atoi | body read (batch main-046) |
| `0x7000aacb94` | `0x50` | 0 | parses int from text then dispatches a virtual call | body read (batch 087) |
| `0x7000aacbec` | `0x3e0` | 0 | builds the "Help" screen text: resolves id `0x1a` through the name table and appends the help entries | body read (batch main-046) |
| `0x7000aad0e0` | `0xf0` | 0 | parses int and applies it via `f_70008a6ea4` and `f_70007d4d00` | body read (batch 087) |
| `0x7000aad670` | `0x604` | 1 | vtable slot 297: builds the level/notification entries (NUM_NOTIFICATIONS, CROSSPLAY_STATE) and s... | body read (batch main-046) |
| `0x7000aae6a8` | `0xbc` | 1 | zeroes struct at +`0x98` with memset and installs vtable from +`0x5e0` | body read (batch 087) |
| `0x7000aaea38` | `0xac` | 0 | parses the "BoldText" attribute, stores the flag at +`0x1518` and refreshes via `f_7000ab0188` | body read (batch main-046) |
| `0x7000aaeb1c` | `0x40` | 0 | parses unsigned with strtoul and stores at +`0x151c` | body read (batch 087) |
| `0x7000aaf7a8` | `0x218` | 5 | parses a text argument against the "NONE" keyword with strcasecmp/atoi and returns the enum 0xb w... | body read (batch main-047) |
| `0x7000aafb00` | `0x250` | 2 | builds a challenge record: allocates `0x70` bytes and fills the CHALLENGES/players username, NAME a... | body read (batch main-047) |
| `0x7000aafe98` | 0xc | 0 | vtable slot 4: returns the address of the "HotBar" name string at this+`0x33` | body read (batch main-047) |
| `0x7000aafed0` | 0x4 | 0 | deleting destructor: tails operator delete (`f_70005b19d0`) on this | body read (batch main-047) |
| `0x7000aaffc0` | 0x4 | 0 | deleting destructor: frees this through `f_70005b19d0` (operator delete) | body read (batch main-047) |
| `0x7000ab012c` | `0x5c` | 1 | allocates node with operator new and stores it at +`0x668` | body read (batch 087) |
| `0x7000ab01ac` | `0x5c` | 1 | destroys object at +`0xa28` and frees it | body read (batch 087) |
| `0x7000ab0208` | `0xfc` | 0 | parses a "true"/"false" text setting with strcasecmp and atoi and stores the resulting flag | body read (batch main-047) |
| `0x7000ab0304` | `0xc0` | 0 | parses a bool and applies it to the top bar: picks the "TopBar Dimmer ON"/"TopBar Dimmer OFF" tex... | body read (batch main-047) |
| `0x7000ab03c4` | `0x70` | 0 | shows the TopBar element at +`0x308` through `f_700089dba8` only when the +`0x32d` hidden flag is set;... | body read (batch main-047) |
| `0x7000ab0434` | `0x64` | 0 | hides the TopBar element at +`0x308` when the +`0x32d` flag is set, then returns 0 | body read (batch main-047) |
| `0x7000ab04e8` | `0x4c` | 0 | shows the Logo element at +`0x308` ("Logo Show") when the +`0x32e` flag is set | body read (batch main-047) |
| `0x7000ab0534` | `0x40` | 0 | hides the Logo element ("Logo Hide") and clears the +`0x32e` shown flag | body read (batch main-047) |
| `0x7000ab05c8` | `0xbc` | 0 | formats with snprintf and zeroes fields +`0x288` through +`0x300` | body read (batch 087) |
| `0x7000ab0684` | `0x48` | 0 | atoi's option, stores boolean at +`0x35a`, tails `f_7000df0950` | body read (batch 088) |
| `0x7000ab06cc` | `0xfc` | 0 | parses the "true" argument with strcasecmp/atoi and forwards the result to `f_7000aaf1b8` | body read (batch main-047) |
| `0x7000ab07c8` | `0x338` | 1 | builds the team-select screen: picks among TeamSelect_Franchise/Playoffs/Career and drives f_7000... | body read (batch main-047) |
| `0x7000ab0b10` | `0x560` | 1 | vtable slot 298: builds the online profile screen widgets (SCREEN_NAME, LOGO_TAB, RSTICK_MODE_TAB... | body read (batch main-047) |
| `0x7000ab1070` | `0x150` | 1 | constructs help view (vtable +`0xd48`), tails `f_70005e6830` | body read (batch 088) |
| `0x7000ab12e0` | `0x68` | 3 | shows the TopBar and stores the resulting +`0x32d` shown flag; called from the currency update path | body read (batch main-047) |
| `0x7000ab1348` | `0x60` | 2 | hides the TopBar when the +`0x32d` flag is set and updates that flag | body read (batch main-047) |
| `0x7000ab13b8` | `0x9c` | 2 | song callout driver: when +`0x35b` is set, shows or kills the "ShowSongCallout"/"KillSongCallout" e... | body read (batch main-047) |
| `0x7000ab14c4` | `0x40` | 2 | sets the top-bar dimmer: stores `x1`&1 at +`0x32c` and swaps the two "TopBar Dimmer" strings | body read (batch main-047) |
| `0x7000ab1b8c` | `0x1c` | 3 | shows the `"RStick_Left"` hint on the element at +`0x308` | body read (batch main-047) |
| `0x7000ab1ba8` | `0x1c` | 3 | shows the `"RStick_Right"` hint on the element at +`0x308` | body read (batch main-047) |
| `0x7000ab1bc4` | `0x1c` | 8 | shows the `"RStick_Up"` hint on the element at +`0x308`; 8 call sites | body read (batch main-047) |
| `0x7000ab1be0` | `0x1c` | 8 | shows the `"RStick_Down"` hint on the element at +`0x308`; 8 call sites | body read (batch main-047) |
| `0x7000ab1bfc` | `0x94` | 1 | turns on the network traffic readout: starts the traffic updater, shows "ShowNetworkTraffic" and... | body read (batch main-047) |
| `0x7000ab1c90` | `0x90` | 5 | turns off the network traffic readout: stops the traffic updater and clears the +`0x364` flag | body read (batch main-047) |
| `0x7000ab1d24` | `0x48` | 2 | shows the top news ticker ("ShowTopNews") and sets the +`0x351` flag | body read (batch main-047) |
| `0x7000ab1d6c` | `0x40` | 2 | hides the top news ticker ("HideTopNews") when the +`0x351` flag is set | body read (batch main-047) |
| `0x7000ab1dac` | `0x1c` | 1 | shows the connected-profile panel ("ShowConnectedProfile") on the +`0x308` element | body read (batch main-047) |
| `0x7000ab1dc8` | `0x1c` | 1 | hides the connected-profile panel ("HideConnectedProfile") on the +`0x308` element | body read (batch main-047) |
| `0x7000ab1de4` | `0x50` | 1 | shows the `"PRESTIGE_UP"` notification when `f_700089dab0` reports the element exists | body read (batch main-047) |
| `0x7000ab1e34` | `0x2c` | 11 | shows or hides the extra info line by picking "ShowExtraInfo"/"HideExtraInfo" from the `x1` bool | body read (batch main-047) |
| `0x7000ab222c` | `0x5c` | 1 | shows the "ShowSongCallout" text when +`0x35a` is set and +`0x35b` clear, timed by +`0x35c`/+`0x360` | body read (batch main-047) |
| `0x7000ab2324` | 0x4 | 0 | deleting destructor: frees this via `f_70005b19d0` (operator delete) | body read (batch main-047) |
| `0x7000ab2340` | 0xc | 0 | returns the address of the `"NAV_BAR"` label at this+`0xe58` | body read (batch main-047) |
| `0x7000ab2784` | `0x84` | 1 | looks up the "item" node under +`0xb10` and hands it to `f_7000a65a70` | body read (batch main-047) |
| `0x7000ab2808` | `0x54` | 0 | atoi's `x3`[0], passes number to `f_7000aa60e4` | body read (batch 088) |
| `0x7000ab2964` | `0x7c` | 0 | if a game is already in progress, jumps to the `"Goto_GameInProgress"` screen and pushes UI event `0x1a` | body read (batch main-047) |
| `0x7000ab2b18` | `0xa0` | 0 | script handler for "ModeEntry": compares the action with "Pending"/"Reset" using strcmp and appli... | body read (batch main-047) |
| `0x7000ab2bcc` | `0x198` | 0 | loads a named roster (Default/Injury) and logs "Loading %s roster, use cache is %d" | body read (batch main-047) |
| `0x7000ab2ff8` | `0x10c` | 0 | formats text with sprintf then tails `f_7000ab264c` | body read (batch 088) |
| `0x7000ab339c` | `0x34` | 0 | shows connected profile via `f_7000ab1dac` after `f_7000ab0188` | body read (batch 088) |
| `0x7000ab33d0` | `0x34` | 0 | hides connected profile via `f_7000ab1dc8` after `f_7000ab0188` | body read (batch 088) |
| `0x7000ab3404` | `0x104` | 0 | reads the `"view_mode"`/`"care_packages_only"` script args and switches to CARE_PACKAGES_ONLY for mode 4 | body read (batch main-047) |
| `0x7000ab3508` | 0x4 | 0 | deleting destructor: frees this through `f_70005b19d0` (operator delete) | body read (batch main-047) |
| `0x7000ab3614` | 0x4 | 0 | vtable slot 2 of the DiamondDynasty screen: tails `f_70007dee00` | body read (batch main-047) |
| `0x7000ab3618` | 0x4 | 0 | vtable slot 3 of the DiamondDynasty screen: tails `f_70007df180` | body read (batch main-047) |
| `0x7000ab37f0` | `0x188` | 0 | script handler for "ignoreCPURosterControl": reads the "CPURosterControl" switch and applies it | body read (batch main-047) |
| `0x7000ab3a38` | `0x188` | 0 | atoi's option string `x3`[0], calls `f_70006ef4a0` | body read (batch 088) |
| `0x7000ab3c10` | `0xe0` | 1 | vtable slot 300: fills the org-index list widgets (ORG_INDEX, NAME, NUM_USER_TEAMS) then commits | body read (batch main-047) |
| `0x7000ab40f4` | `0x104` | 6 | sorts a 4-byte element array with qsort | body read (batch 088) |
| `0x7000ab4800` | `0x150` | 0 | atoi's argument then calls `f_700088e520` and `f_700065efb0` | body read (batch 088) |
| `0x7000ab4950` | `0x1f0` | 0 | parses option with atoi, calls `f_700076ca50` | body read (batch 088) |
| `0x7000ab4bac` | `0xbc` | 0 | atoi's `x3`[0] then calls `f_700065fad0` | body read (batch 088) |
| `0x7000ab4ce0` | `0x5c` | 1 | allocates node with operator new into list +`0x560` | body read (batch 088) |
| `0x7000ab4d60` | `0x5c` | 1 | drops refcount +0x8, frees object at global+`0xd8` | body read (batch 088) |
| `0x7000ab4dbc` | `0x64` | 0 | walks list at +`0x20` matching atoi'd value | body read (batch 088) |
| `0x7000ab4e20` | `0x84` | 0 | script handler for "Show": parses the argument with atoi and shows or hides (0) the widget | body read (batch main-047) |
| `0x7000ab4ea4` | `0x4c` | 0 | script handler for "Hide": hides the widget at +`0x20` when the +`0x28` flag is set | body read (batch main-047) |
| `0x7000ab4f2c` | `0x5c` | 2 | shows the widget at +`0x20` with the "Show" text when the +`0x28` flag is set | body read (batch main-047) |
| `0x7000ab4f88` | `0x48` | 2 | hides the widget at +`0x20` with the "Hide" text when the +`0x28` flag is set | body read (batch main-047) |
| `0x7000ab52bc` | `0x7c` | 1 | creates the "FESystem" object: builds its name and registers it via `f_700054aab8`/`f_700054b114` | body read (batch main-047) |
| `0x7000ab5340` | `0xb4` | 0 | lazy singleton init guarded by `__cxa_guard_acquire` | body read (batch 088) |
| `0x7000ab5414` | `0xf8` | 0 | vtable slot 20: reads the +`0x74`/+`0x75` flags and routes to the "Com Crowd"/"Bad Packet" handlers | body read (batch main-047) |
| `0x7000ab550c` | `0x4c` | 0 | formats `"FRONTEND_%i"` from the +`0x15c` counter with snprintf and increments that counter | body read (batch main-047) |
| `0x7000ab5558` | `0x2e8` | 0 | frontend data loader: reads `rosters.bin/stats.bin` and warns "Problem reading rosters.bin!" throug... | body read (batch main-047) |
| `0x7000ab5840` | `0x13c` | 0 | allocates `0x10` bytes and strcpy's a name | body read (batch 088) |
| `0x7000ab597c` | `0xb0` | 0 | copies a string, builds request with float 10.0 | body read (batch 088) |
| `0x7000ab5a2c` | `0x1e4` | 0 | slot 30: strcpy then CreatePlayer request | body read (batch 088) |
| `0x7000ab5c9c` | `0x224` | 0 | slot 15: copies jukebox song name, builds request | body read (batch 088) |
| `0x7000ab5ec0` | `0x1a0` | 0 | slot 17: builds FrameRateSummary request | body read (batch 088) |
| `0x7000ab6060` | `0x228` | 0 | loads the common crowd assets, logging whether it runs on a worker thread | body read (batch main-047) |
| `0x7000ab6288` | `0x28c` | 0 | vtable slot 12: the "Load Player Assets Thread" body — loads assets and logs "Full load time %3.2f" | body read (batch main-047) |
| `0x7000ab6514` | `0x8c` | 2 | calls SetView on object at +`0x18` | body read (batch 088) |
| `0x7000ab65b8` | `0x3a8` | 0 | vtable slot 13: the frontend "main" update tick, calling Method_Update plus 11 virtual dispatches | body read (batch main-047) |
| `0x7000ab6960` | `0x1e4` | 1 | large init: memset then `f_70017651d0` and `f_7000ab6ff0` | body read (batch 088) |
| `0x7000ab6df4` | `0x138` | 0 | slot 44: virtual call via vtable+`0x20`, GraphicsContext TLS | body read (batch 088) |
| `0x7000ab6f34` | 0xc | 0 | returns the address of the "FRONTEND" name string at this+`0x7cc` | body read (batch main-047) |
| `0x7000ab6f80` | `0x34` | 0 | slot 1 destructor: installs vtable, calls `f_70003af07c` and free | body read (batch 088) |
| `0x7000ab71e8` | `0x5c` | 2 | lazy getter: creates and caches the "FEPlayByPlay" object pointer at +`0x160` | body read (batch main-047) |
| `0x7000ab7254` | `0x60` | 1 | constructs FEPlayByPlay view, vtable from +`0x7c0` | body read (batch 088) |
| `0x7000ab732c` | `0x204` | 0 | FEPXP audio update: checks the init flag, touches the marker/track tables and starts playback | body read (batch main-047) |
| `0x7000ab7554` | `0x50` | 0 | validates a SKAT event id (`0x421`) and logs the "FEPXP" uninitialized-parameter warning; returns 0... | body read (batch main-047) |
| `0x7000ab7874` | `0x40` | 0 | manual audio stop: clears the event buffer, logs "[Cleared Event Buffer]" and issues the stop req... | body read (batch main-047) |
| `0x7000ab7b18` | `0x98` | 0 | vtable slot 5: applies the "MLBAudio_FE No Music" mix state to the SCREAM backend | body read (batch main-047) |
| `0x7000ab7fa8` | `0x140` | 0 | loads the FEPXP audio bank: opens the PXP marker/track/control tables and builds the marker pool | body read (batch main-047) |
| `0x7000ab80e8` | `0x3c` | 1 | memsets `0x2e4` bytes to `0xff`, stores `0x11c` at +`0x2e0` | body read (batch 088) |
| `0x7000ab8124` | `0x168` | 0 | fade state machine testing table bit, logs `f_70003df4b8` | body read (batch 088) |
| `0x7000ab828c` | `0x5c` | 0 | checks whether the "MLBAudio_FE No Music" mix is active and, if not, moves the fade to the stop s... | body read (batch main-047) |
| `0x7000ab82e8` | `0x5c` | 1 | allocates node with operator new into list +`0x958` | body read (batch 088) |
| `0x7000ab8368` | `0x5c` | 1 | releases object at global+`0x168` with free | body read (batch 088) |
| `0x7000ab8698` | `0xbc` | 0 | UpdateState handler: maps the +`0xf8` state through the +`0xfcc` table into +`0xf4` and refreshes the l... | body read (batch main-047) |
| `0x7000ab8840` | `0x44` | 0 | stores +`0x20`/+`0x1c` then calls `f_7000462570` | body read (batch 088) |
| `0x7000ab88cc` | `0x64` | 0 | atoi's `x3`[0] and compares with `0xff` | body read (batch 088) |
| `0x7000ab8968` | `0x64` | 0 | atoi's `x3`[0], then compares +`0x344` | body read (batch 088) |
| `0x7000ab89dc` | `0x5c` | 0 | atoi's `x3`[0] and compares with 8 | body read (batch 088) |
| `0x7000ab8a38` | `0x64` | 0 | atoi's `x3`[0] then reads bytes at +`0x138`/+`0x128` | body read (batch 088) |
| `0x7000ab8ab4` | `0x7c` | 0 | atoi's `x3`[0] then long dispatch over many fields | body read (batch 088) |
| `0x7000ab8b40` | `0x5d8` | 1 | vtable slot 302: builds the scoreboard widgets (GAME_INDEX, SCORE, TIME, TIMER_BAR, ATTEMPTS_CURR... | body read (batch main-047) |
| `0x7000ab9118` | `0x4a4` | 0 | vtable slot 11: formats the clock text with `":%02d"` and pushes it into the widget | body read (batch main-047) |
| `0x7000ab95bc` | `0x11c` | 1 | constructor: memset at +`0x104`, refcount 1, tails `f_700089d4e0` | body read (batch 088) |
| `0x7000ab96d8` | `0x60` | 6 | writes the RTTS minigame state: `x1`/`x2` at +`0xf8`/+`0xfc`, the +`0x100` flag from `x3`, then refreshes the... | body read (batch main-047) |
| `0x7000ab9738` | `0x38` | 7 | resets the +`0xf0`/+`0xf4` state and shows the "UpdateState" label when the +`0x218`/+`0x220` queue is no... | body read (batch main-047) |
| `0x7000ab98c0` | `0x38` | 1 | shows the input prompt: stores `x1`&1 at +`0x128` and shows the "ShowInput" label | body read (batch main-047) |
| `0x7000ab98f8` | `0x34` | 2 | hides the input prompt: stores `x1` at +`0x138` and shows the "HideInput" label | body read (batch main-047) |
| `0x7000ab9934` | `0x2c` | 3 | shows the "Reset Balls" label when the RTTS queue at +`0x218`/+`0x220` is non-empty | body read (batch main-047) |
| `0x7000ab99ac` | `0x84` | 7 | chooses the RTTSMG_5_SEC/RTTSMG_10_SEC countdown text from the time left and copies it with strncpy | body read (batch main-047) |
| `0x7000aba100` | `0xc4` | 1 | vtable slot 303: fills the inbox badge widgets (NUM_MESSAGES, HAS_UNSEEN_MESSAGES, IS_AMATEUR_EXP... | body read (batch main-047) |
| `0x7000aba204` | `0x24` | 0 | destructor: calls `f_7000aba200` then free | body read (batch 088) |
| `0x7000aba228` | `0x94` | 0 | allocs and rebuilds object list at +`0xc0` | body read (batch 088) |
| `0x7000aba470` | `0x90` | 6 | pushes the "RttsStateMode" screen: with the +`0x160` object set, calls `f_70018a38a0` and `f_70007e12c0` | body read (batch main-047) |
| `0x7000aba54c` | 0xc | 0 | returns the "RttsStateMode" name string at this+`0x53d` | body read (batch main-047) |
| `0x7000aba57c` | 0x4 | 0 | deleting-destructor thunk: tail-calls free on this, nothing else | body read (batch main-048) |
| `0x7000aba6ac` | 0x4 | 0 | free() thunk for this object: vtable slot 1 of the second table | body read (batch main-048) |
| `0x7000aba7e0` | `0x10` | 0 | trampoline into `f_7000aba7f0`, the widget builder for the perk-unlock counters | body read (batch main-048) |
| `0x7000aba7f0` | `0x50` | 1 | writes the `"NUM_UNLOCKED_PERKS"`/`"UNLOCK_PERK_ID"` descriptor at +`0x7f0` (`0x40` bytes) and tail-calls... | body read (batch main-048) |
| `0x7000aba874` | `0xe0` | 0 | PerkUnlock widget slot 8: rebuilds its rows through `f_7000df0e34`, `f_7000df0aa0` and `f_7000df0dd4` | body read (batch main-048) |
| `0x7000abaa4c` | `0x18c` | 0 | loads the PerkUnlock Career view by name (`f_7000aa617c` + strcasecmp) and attaches it through f_70... | body read (batch main-048) |
| `0x7000ababd8` | `0x24` | 0 | destructor: calls `f_70007e10f0` then free | body read (batch 088) |
| `0x7000ababfc` | 0xc | 0 | returns this+`0x60`, the PerkUnlock sub-object pointer | body read (batch main-048) |
| `0x7000abac30` | `0x10` | 0 | trampoline into `f_7000abac40`, the widget builder that fills the "CARD" layout | body read (batch main-048) |
| `0x7000abac40` | `0x1e4` | 1 | fills the "CARD" widget descriptor at +`0x860`: zeroed fields plus a small float and a double default | body read (batch main-048) |
| `0x7000abae40` | `0x164` | 0 | formats the `"ARENACARD%d"` name and updates arena card slots while the +`0xa0` index stays 7 or less | body read (batch main-048) |
| `0x7000abafb0` | `0x1dc` | 0 | reads the `"REWARD_DATA"` items block into the arena slots and zeroes the +`0xa0` index | body read (batch main-048) |
| `0x7000abb1c8` | `0x24` | 0 | destructor: calls `f_7000abb1c4` then free | body read (batch 088) |
| `0x7000abb2cc` | `0x198` | 2 | builds reward rows with repeated `f_70007df44c` lookups of "REWARD_DATA"/"DD_GR_DATA" plus an "AREN... | body read (batch main-048) |
| `0x7000abb4b4` | `0x8c` | 1 | resolves the `"dd_GameRewards"` entry by name (strcmp) and commits it through `f_700089c840` | body read (batch main-048) |
| `0x7000abb540` | `0xd8` | 0 | slot 8: formats `"ARENACARD%d"` into a local then builds the row via `f_7000df0aa0` and `f_7000df1080` | body read (batch main-048) |
| `0x7000abb618` | 0xc | 0 | returns this+`0x760`, the `"dd_GameRewards"` sub-object | body read (batch main-048) |
| `0x7000abb648` | 0x4 | 0 | third vtable's free thunk: deleting-destructor tail-call, no other work | body read (batch main-048) |
| `0x7000abb778` | 0x4 | 0 | free thunk for the string-owning element; the class cites basic_string | body read (batch main-048) |
| `0x7000abb77c` | `0x248` | 0 | string assign: size check at +`0x18`, then strlen and memmove into the element buffer | body read (batch main-048) |
| `0x7000abb9c4` | `0x160` | 1 | string append variant: `f_70008dc780` then strlen/memmove into the same buffer | body read (batch main-048) |
| `0x7000abbbf8` | `0x11c` | 0 | parses the `"AG_SUMMARY"` block (`"home_team"`, `"away_team"`, `"sub_mode"`) and returns whether it was f... | body read (batch main-048) |
| `0x7000abbd1c` | `0x758` | 0 | handles the arena game summary record: "uuid", `"mini_run_id"`, `"opp_team_idx"`, `"is_winning_team"` | body read (batch main-048) |
| `0x7000abc4a4` | 0x4 | 1 | dd_PostGameSummary constructor thunk: tail-calls `f_70007e10f0` | body read (batch main-048) |
| `0x7000abc4a8` | `0x24` | 0 | destructor: calls `f_7000abc4a4` then free | body read (batch 088) |
| `0x7000abc550` | `0xd8` | 0 | slot 7: `f_70007df4d0` then loads the `"AG_SUMMARY"` record for the view update | body read (batch main-048) |
| `0x7000abc69c` | `0x180` | 0 | loads the Online dd_PostGameSummary view: key 6 lookup, strcasecmp match, then binds it | body read (batch main-048) |
| `0x7000abc86c` | `0x8c` | 1 | finds the `"dd_PostGameSummary"` entry by strcmp and writes it with `f_700089c840` | body read (batch main-048) |
| `0x7000abc8f8` | 0xc | 0 | returns this+`0x15`, the `"dd_PostGameSummary"` node offset | body read (batch main-048) |
| `0x7000abc928` | 0x4 | 0 | free thunk for the post-game-summary table: tail-calls free | body read (batch main-048) |
| `0x7000abca58` | 0x4 | 0 | free thunk for a third string element table | body read (batch main-048) |
| `0x7000abca5c` | `0x248` | 0 | string assign, 163 lines: strlen/memmove into the element at `x3` after a +`0x18` bounds check | body read (batch main-048) |
| `0x7000abcca4` | `0x160` | 1 | string append, 103 lines: `f_70008dc780` first, then memmove at the end of the buffer | body read (batch main-048) |
| `0x7000abcee0` | `0x4ac` | 1 | Diamond Dynasty setup calling `f_7000a8a870` and `f_7000df0c00` | body read (batch 088) |
| `0x7000abd38c` | `0x2d0` | 58 | appends text: strlen plus memmove into buffer | body read (batch 088) |
| `0x7000abd65c` | `0x74` | 4 | searches or appends string with strlen, calls `f_7000c9e16c` | body read (batch 088) |
| `0x7000abd6d0` | `0x17c` | 0 | reads the `"face_scans"` entry for `"face_id"` and logs "***** cCreatePlayerView. Got id[%s]" | body read (batch main-048) |
| `0x7000abe4b4` | `0x88` | 0 | clears +`0x132`, atoi's `x3`[0], calls `f_7000abdb00` | body read (batch 088) |
| `0x7000abea50` | `0x3c` | 0 | parses `x3`[0] with strtoul | body read (batch 088) |
| `0x7000abea8c` | `0x104` | 0 | atoi's option then calls `f_700069da08` and `f_700069f444` | body read (batch 088) |
| `0x7000abec3c` | `0x120` | 0 | atoi's option then calls `f_700069b4e0` and `f_700069b320` | body read (batch 088) |
| `0x7000abf620` | `0x31c` | 0 | guards +`0xdf4`, builds PLR_FE area via `f_7000ac8ed0` | body read (batch 088) |
| `0x7000abfdcc` | `0x68` | 0 | atoi's option, compares +`0x284` with `0x225` | body read (batch 088) |

</details>
<details>
<summary><code>0x7000ac0000</code> – <code>0x7000afffff</code> · 440 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000ac05b0` | `0x4f0` | 0 | walks the "GENRE"/"MUSIC" tables with `f_70008bb110` and ends in three indirect calls | body read (batch main-048) |
| `0x7000ac0aa0` | `0x4d4` | 0 | builds PLR_FE card entry via `f_7000ac8ed0` | body read (batch 088) |
| `0x7000ac16ac` | `0x70` | 0 | atoi's option then calls `f_7000acad8c` ClosePopup | body read (batch 088) |
| `0x7000ac2264` | `0x26c` | 0 | formats timestamp via snprintf and copies with strncpy | body read (batch 089) |
| `0x7000ac24d0` | `0x10` | 0 | trampoline into `f_7000ac24e0`, the option-name tab builder | body read (batch main-048) |
| `0x7000ac24e0` | `0x8c0` | 1 | builds the category tab strip from `"NUM_HIGHLEVEL_CATS"`/`"HIGHLEVEL_CAT_NAME_TAB"` and tail-calls f... | body read (batch main-048) |
| `0x7000ac32e4` | `0xdc` | 0 | CreatePlayer screen enter: resets state, calls SaveUtil, loads the player anim-definition XML and... | body read (batch main-048) |
| `0x7000ac33c0` | `0x290` | 0 | writes the selected `"1/%s"` entry: strncpy of the name at +`0x7e8` then `f_70008ad8c0` | body read (batch main-048) |
| `0x7000ac3650` | `0x288` | 0 | writes the unselected `"0/%s"` entry; same strncpy path as its 1/%s twin | body read (batch main-048) |
| `0x7000ac392c` | `0x114` | 0 | clears the +`0x9b` flag, resets the online keyboard and calls `f_7000ac3a40` to build the player list | body read (batch main-048) |
| `0x7000ac3aec` | `0x13d8` | 1 | serialises the created player's appearance: hand offsets, `"region_code"`, `"was_randomized"`, CLOSER... | body read (batch main-048) |
| `0x7000ac4ef0` | `0x1200` | 0 | CreatePlayer slot 9: rebuilds the attribute widgets and writes the "OVERALL: %d" line | body read (batch main-048) |
| `0x7000ac6558` | `0x250` | 1 | wraps a style name in the `"^c%d^"` colour markup with strcat | body read (batch main-048) |
| `0x7000ac71f0` | `0xc10` | 5 | builds Use-menu entries, allocates via operator new | body read (batch 089) |
| `0x7000ac84ac` | `0x1f8` | 3 | creates the analog-stick widgets: "CreatePlayerAnalogArea" and "CreatePlayerColorAnalogArea" vari... | body read (batch main-048) |
| `0x7000ac8ed0` | `0x414` | 5 | loads `"PLR_FE"` and fills the player-editor slots through `f_7000ac9da0` | body read (batch main-048) |
| `0x7000ac9ce8` | `0xb8` | 1 | applies the selected/unselected label pair (`"1/%s"` / `"0/%s"`) through `f_7000aca930` | body read (batch main-048) |
| `0x7000aca4e4` | `0xf8` | 1 | resolves player by name via `f_70006b4200` and `f_700181a6bc` | body read (batch 089) |
| `0x7000aca7a4` | `0x168` | 1 | player lookup through `f_70006b4200`, `f_7001844768`, `f_700181b000` | body read (batch 089) |
| `0x7000aca930` | `0x45c` | 5 | main editor action: `f_7000692524` gate, then `f_7000aca7a4` and `f_70016c3990` under the "YYIUD" tag | body read (batch main-048) |
| `0x7000acad8c` | `0x4d8` | 3 | closes the popup (`f_7000aa8358`) and applies the "MUSIC" option through `f_7000acd6c4` | body read (batch main-048) |
| `0x7000ace020` | 0xc | 0 | returns this+`0x605`, the "CreatePlayer" text slot | body read (batch main-048) |
| `0x7000ace050` | 0x4 | 0 | free thunk (deleting destructor) on a 3-slot helper table | body read (batch main-048) |
| `0x7000ace070` | 0x4 | 0 | free thunk for the string element table | body read (batch main-048) |
| `0x7000ace074` | `0x248` | 0 | string assign: bounds check at +`0x18` then strlen/memmove into the buffer | body read (batch main-048) |
| `0x7000ace2bc` | `0x160` | 1 | string append: `f_70008dc780` then memmove of the tail | body read (batch main-048) |
| `0x7000ace4f0` | 0x4 | 0 | free thunk for the next element table | body read (batch main-048) |
| `0x7000ace620` | 0x4 | 0 | free thunk: no work besides the tail-call to free | body read (batch main-048) |
| `0x7000ace74c` | 0x4 | 0 | free thunk whose sibling slot allocates a map node with operator new | body read (batch main-048) |
| `0x7000ace844` | 0x4 | 0 | free thunk on a 3-slot table | body read (batch main-048) |
| `0x7000ace8a4` | `0xd8` | 3 | OnlineQueryView warning box: stores the two pointer fields and raises "^^^^^ Warning box: %s." | body read (batch main-048) |
| `0x7000ace984` | `0x24` | 0 | warning-box destructor: calls `f_7000ace8a4` then frees | body read (batch 089) |
| `0x7000ace9a8` | `0x28` | 0 | warning-box destructor at this-8: `f_7000ace8a4` then free | body read (batch 089) |
| `0x7000aceb94` | `0x1984` | 0 | request dispatcher: allocates handlers for "ol_ChallengeStatus", "dd_MySquad", "ol_RankedPlayNowL... | body read (batch main-048) |
| `0x7000ad06a4` | `0xa4` | 0 | logs "StartDisconnectWarningBox!! %s(%s)" and raises the warning box with `f_7001539c80` | body read (batch main-048) |
| `0x7000ad0748` | `0x98` | 0 | tears the warning box down: clears +`0x98`/+`0x99` and the +`0xf5a` flag, then calls `f_70009b8d18` | body read (batch main-048) |
| `0x7000ad07e0` | `0x780` | 0 | clears every notification widget ("IconBar_ClearAll", "ChallengeRecieved_ClearAll", "InstantMessa... | body read (batch main-048) |
| `0x7000ad0fdc` | `0x170` | 1 | CoOpLobby handler: `f_7000df0e34` then `f_7000b72910` | body read (batch 089) |
| `0x7000ad1154` | `0x210` | 0 | sets host and peer ready state from arguments | body read (batch 089) |
| `0x7000ad1364` | `0xdc` | 1 | maps the block reason against "parentalblock", "chatdisabled" and "needpremium" | body read (batch main-048) |
| `0x7000ad1440` | `0x550` | 0 | handles the chat action list ("plus", "plusplus") and reports "action. %d != %d" mismatches | body read (batch main-048) |
| `0x7000ad1990` | `0x2b0` | 0 | slot 27: walks the +`0x240` list against the +`0x238` hash and feeds `f_70009a6df0` | body read (batch main-048) |
| `0x7000ad1c40` | `0xe4` | 0 | slot 28: compares the chat names with strcasecmp and routes to `f_70009a6df0`/`f_70009a7030` | body read (batch main-048) |
| `0x7000ad262c` | 0xc | 0 | returns this+`0xd1c`, the `"ol_ChallengeRequest"` node | body read (batch main-048) |
| `0x7000ad2640` | 0x4 | 0 | slot 8: tail-call into the "ChallengeOptions" view builder `f_7000b012c0` | body read (batch main-048) |
| `0x7000ad2ff0` | `0x37c` | 0 | reads the "STATUS" block ("title", "status") and pushes a "StatusMessage" through `f_70009d5320` | body read (batch main-048) |
| `0x7000ad35cc` | 0x4 | 1 | CChallengeSystemState constructor thunk: tail-calls `f_70007e10f0` | body read (batch main-048) |
| `0x7000ad35fc` | 0xc | 0 | returns this+`0x796`, the "CChallengeSystemState" node | body read (batch main-048) |
| `0x7000ad362c` | 0x4 | 0 | free thunk on the challenge-state table | body read (batch main-048) |
| `0x7000ad3854` | `0xb0` | 0 | CoOpLobby query: `f_70008e16f0`, `f_7000b72740`, `f_7000b737a8` | body read (batch 089) |
| `0x7000ad390c` | `0x5c` | 0 | checks lobby state +`0xc0`==4, calls `f_7000b72430` | body read (batch 089) |
| `0x7000ad3968` | `0x5c` | 0 | checks lobby state +`0xc0`==4, calls `f_7000b72430` | body read (batch 089) |
| `0x7000ad39c4` | `0x5c` | 0 | checks lobby state +`0xc0`==4, calls `f_7000b72430` | body read (batch 089) |
| `0x7000ad3a20` | `0x5c` | 0 | checks lobby state +`0xc0`==4, calls `f_7000b72430` | body read (batch 089) |
| `0x7000ad3a7c` | `0x3c` | 0 | CoOpLobby query via `f_7000b723bc` | body read (batch 089) |
| `0x7000ad3ab8` | `0x34` | 0 | CoOpLobby query via `f_7000b72488` | body read (batch 089) |
| `0x7000ad3d60` | `0x10` | 0 | trampoline into `f_7000ad3d70`, the team-rank row builder | body read (batch main-048) |
| `0x7000ad3d70` | `0x114` | 1 | writes the `"HOME_TEAM"`/`"TEAM_RANK"`/`"TEAM_RANK_INV"` row from +`0xd18` and +`0xd30`, then tail-calls f_... | body read (batch main-048) |
| `0x7000ad3e88` | `0x290` | 0 | ol_RankedPlayNow slot 8: builds the ranked-play widgets via `f_7000df0dd4`/`f_7000df0aa0` and the rat... | body read (batch main-048) |
| `0x7000ad422c` | `0x90` | 3 | resolves the `"ol_RankedPlayNow"` object (`f_700088e520`) and stores it via `f_7000aac52c`/`f_70007de56c` | body read (batch main-048) |
| `0x7000ad42bc` | `0x16c` | 2 | pitcher scroll: checks the +`0xc00` lobby pointer then runs "ScrollPitcherUp"/"ScrollPitcherDown" | body read (batch main-048) |
| `0x7000ad4428` | `0xc0` | 1 | stores the pair at +`0xc8` and resolves the "PlayerCard" object for it | body read (batch main-048) |
| `0x7000ad45d0` | `0x430` | 1 | formats %d%s and stores result at +`0x1cc` | body read (batch 089) |
| `0x7000ad4a00` | `0x88` | 0 | slot 7: forwards into the CoOpLobby path via `f_7000b70760` and reads the +`0x418` flag | body read (batch main-048) |
| `0x7000ad4ec8` | 0xc | 0 | returns this+`0x110`, the `"ol_RankedPlayNow"` data start | body read (batch main-048) |
| `0x7000ad4f00` | 0x4 | 0 | free thunk for the ranked-play table | body read (batch main-048) |
| `0x7000ad5030` | 0x4 | 0 | free thunk on the last helper table of the batch | body read (batch main-048) |
| `0x7000ad51e0` | `0x3c` | 0 | logs Focus FAILED message via `f_7000a8e3ec` | body read (batch 089) |
| `0x7000ad521c` | `0x34` | 0 | resets state and reports `stats.bin` read problem | body read (batch 089) |
| `0x7000ad5280` | 0x4 | 1 | destructor body of the TeamSelect screen object: tail-calls `f_7000badae0` | body read (batch main-049) |
| `0x7000ad52b0` | 0xc | 0 | returns `x0 + 0x677`, the address of the "TeamSelect" screen-name literal | body read (batch main-049) |
| `0x7000ad52ec` | 0x4 | 0 | virtual deleting destructor: tail-calls free (`f_70005b19d0`) on `x0` | body read (batch main-049) |
| `0x7000ad544c` | 0x4 | 1 | destructor body of the PlayNowPassThrough screen object: tail-calls `f_70007e10f0` | body read (batch main-049) |
| `0x7000ad547c` | 0xc | 0 | returns `x0 + 0x23e`, the address of the "PlayNowPassThrough" name literal | body read (batch main-049) |
| `0x7000ad54c0` | `0xe0` | 1 | builds a `0x20`-byte `"ROOM_TEXTURE_SLOT"` UI element at +`0x3c8` from the +`0xfb0`/+`0xfd8`..+`0xff0` fields... | body read (batch main-049) |
| `0x7000ad55d8` | 0x4 | 3 | destructor body of the ol_GameRoom screen object: tail-calls `f_7000ad5f40` | body read (batch main-049) |
| `0x7000ad56d4` | 0xc | 0 | returns `x0 + 0xdc5`, the address of the `"ol_GameRoom"` class-name string | body read (batch main-049) |
| `0x7000ad5704` | 0x4 | 0 | deleting destructor slot that tail-calls free (`f_70005b19d0`) | body read (batch main-049) |
| `0x7000ad5834` | 0x4 | 0 | deleting destructor of a basic_string-holding node: tail-calls free | body read (batch main-049) |
| `0x7000ad5838` | `0x248` | 0 | string-node clone: strlen measures, `f_700154104c`/`f_70004c8040` size the storage, memmove copies, t... | body read (batch main-049) |
| `0x7000ad5a80` | `0x160` | 1 | second clone variant: `f_70008dc780` first, then the strlen/memmove copy of the stored payload | body read (batch main-049) |
| `0x7000ad5cb4` | 0x4 | 0 | deleting destructor: tail-calls free; its vtable's slot 2 allocates tree nodes | body read (batch main-049) |
| `0x7000ad5dac` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000ad5dcc` | 0x4 | 0 | tail-calls free on `x0`; the slot-1 destructor of vtable `0x70021a5858` | body read (batch main-049) |
| `0x7000ad5f78` | `0x44` | 0 | slot-6 handler: on "CHATROOM ACTIVATED" logs message 0xd and copies the +`0x1a8` id into +`0xd8` | body read (batch main-049) |
| `0x7000ad5fbc` | `0x24` | 0 | slot-7 handler: deactivates the +`0x98` chatroom then logs "CHATROOM DEACTIVATED" as message 0xd | body read (batch main-049) |
| `0x7000ad5fe0` | `0x164` | 0 | builds the "CHATROOM_DATA" request: channel and name fields plus "game_options" and "CHALLENGE_FO... | body read (batch main-049) |
| `0x7000ad6368` | `0xe0` | 1 | requests the `"lobby_channel_players"` page for the channel id at +`0xd8` with page/per_page/ping arg... | body read (batch main-049) |
| `0x7000ad6448` | `0x15c` | 0 | runs the `"lobby_channel_player.list"` response handler, logging "ProcessLists GetChannelPlayers!" | body read (batch main-049) |
| `0x7000ad65a4` | `0xc4` | 0 | reads `"CURRENT_PLAYER"` and copies the result into a CMLBPlayer with `f_7000ad8074` | body read (batch main-049) |
| `0x7000ad6b04` | `0xe0` | 1 | allocates and copies a basic_string node at +0x8 | body read (batch 089) |
| `0x7000ad6c1c` | `0x20` | 1 | fires the activation callback then logs "PlayerList ACTIVATED" as message 0xd | body read (batch main-049) |
| `0x7000ad6c3c` | `0x20` | 1 | fires the deactivation callback then logs "PlayerList DEACTIVATED" as message 0xd | body read (batch main-049) |
| `0x7000ad6c5c` | `0xec` | 0 | resolves `"current_player"`, validates the id with `f_7000ad8074`, then runs `f_70009d5320` and f_70009... | body read (batch main-049) |
| `0x7000ad6d48` | `0x50` | 3 | boolean test that the `"current_player"` entry exists; on failure calls the copyFromResult warning... | body read (batch main-049) |
| `0x7000ad6d98` | `0x100` | 0 | shows the challenge options in the icon bar for the `"current_player"` id in the +`0x18` stack slot | body read (batch main-049) |
| `0x7000ad6e98` | `0x100` | 0 | second IconBar_ShowChallengeOptions variant (71 lines) with the same +`0x18` id slot and a shorter... | body read (batch main-049) |
| `0x7000ad6f98` | `0x184` | 0 | longest challenge-options variant (104 lines): id from the -0x8 stack slot, then the icon-bar update | body read (batch main-049) |
| `0x7000ad711c` | `0x108` | 0 | resolves `"current_player"` and passes the -0x8 stack slot as the player id to the two trailing hel... | body read (batch main-049) |
| `0x7000ad7224` | `0xe8` | 0 | 66-line challenge-options variant using the +`0x18` player-id slot | body read (batch main-049) |
| `0x7000ad730c` | `0x110` | 0 | 76-line challenge-options variant with the id in the -0x8 slot and both `x22` and `x21` saved | body read (batch main-049) |
| `0x7000ad741c` | `0xac` | 1 | 50-line `"current_player"` helper that ends in `f_70015246ac`/`f_70015277b0` and returns 0 | body read (batch main-049) |
| `0x7000ad74d0` | `0xb8` | 0 | writes the player/buddy/account id fields and logs "FAILED TO SET CURRENT PLAYER ID" when the loo... | body read (batch main-049) |
| `0x7000ad7588` | `0xe8` | 0 | current_player helper that finishes in the invite routines `f_70009b69f8` / `f_700153b110` | body read (batch main-049) |
| `0x7000ad7d5c` | `0x160` | 1 | maps a decoded value to a CMLBPlayer skill id; the out-of-range path logs the invalid-skill warning | body read (batch main-049) |
| `0x7000ad7ecc` | `0x198` | 1 | maps a decoded value (minus 3) to the player state enum and zeroes +`0x64`; unknown values hit the... | body read (batch main-049) |
| `0x7000ad8074` | `0x54c` | 12 | copyFromResult for a CMLBPlayer: copies username, platform, platform_id, player_id and buddy_id o... | body read (batch main-049) |
| `0x7000ad85c0` | `0x228` | 3 | snprintf's a player record (acct_id, username, platform, platform_id, skill, presence) into an 0x... | body read (batch main-049) |
| `0x7000ad8a5c` | `0x11c` | 2 | builds chat text elements from CHATTEXT and CHATOOB ids | body read (batch 089) |
| `0x7000ad8b78` | `0x2d4` | 0 | builds a chat line with the `"^c%d^%s^c%d^:"` colour prefix (strlen, memmove) and sends it via f_70... | body read (batch main-049) |
| `0x7000ad8f6c` | `0x104` | 0 | rejects a too-fast chat send by posting the SYSTEM line "Please wait a while before sending anoth... | body read (batch main-049) |
| `0x7000ad9070` | `0x134` | 2 | chat poster: formats the `"^c%d^%s^c%d^:"` prefix and hands the line to `f_7000a919b0` | body read (batch main-049) |
| `0x7000ad91a4` | `0x50` | 1 | adds the `"lobby_channel_id"` from +`0x1a8` and a "ping" field to the request; returns 0 | body read (batch main-049) |
| `0x7000ad9a74` | `0xdc` | 0 | builds the `"PLAYER_PROFILE_VIEW"` request from player_id and player_profile.username; two trap sites | body read (batch main-049) |
| `0x7000ad9b60` | `0xb4` | 1 | gamer-card widgets: `"PLAYER_TEXTURE"`, `"PSN_AVATAR"`, `"RANK_TEXTURE"` and `"LAST_LOGIN"` from the +0xc... | body read (batch main-049) |
| `0x7000ad9c48` | 0x4 | 1 | destructor body of the ol_GamerCard screen object: tail-calls `f_70007e10f0` | body read (batch main-049) |
| `0x7000ad9cb8` | `0x2dc` | 0 | renders the gamer card: reads player_profile.last_login, team_id and skill_level_name and compose... | body read (batch main-049) |
| `0x7000ad9f94` | `0x1a4` | 1 | picks the rank artwork (OnlineRank-Rookie through OnlineRank-Legend) and applies it via `f_7000df0dd4` | body read (batch main-049) |
| `0x7000ada138` | 0xc | 0 | returns `x0 + 0x9c6`, the address of the `"ol_GamerCard"` class-name string | body read (batch main-049) |
| `0x7000ada168` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000ada16c` | `0x248` | 0 | string-node clone: strlen to measure, `f_700154104c`/`f_70004c8040` to size, memmove to copy | body read (batch main-049) |
| `0x7000ada3b4` | `0x160` | 1 | second clone variant of that string node: `f_70008dc780` first, then the measure/copy path | body read (batch main-049) |
| `0x7000ada5e8` | `0x180` | 0 | copies the session id from +`0x98` to +0x8 and posts the "ActionToUse" command through `f_70009b6a1c` | body read (batch main-049) |
| `0x7000ada768` | `0x90` | 0 | snprintf's the UCC value at +0x4 into a `0x10`-byte buffer and stores a "UccIdListing" record at +`0xa0` | body read (batch main-049) |
| `0x7000ada7f8` | `0xd8` | 0 | handles a "GameBootInvite": checks the session, then sends the "Target" invite via `f_7000a3bfd8` | body read (batch main-049) |
| `0x7000ada98c` | 0xc | 0 | returns `x0 + 0xf66`, the address of the `"ol_HandleSystemMessage"` class-name string | body read (batch main-049) |
| `0x7000ada9bc` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000adaaf0` | `0x30c` | 0 | parses the `"MARKET_DATA"` item list: sets `"has_newly_completed_orders"` and the dynamic_filters arr... | body read (batch main-049) |
| `0x7000adadfc` | `0xdc` | 0 | fills `"ITEM_ORDERS_DATA"`: items_to_sell/SELL_ORDERS_DATA and items_to_buy/BUY_ORDERS_DATA keyed b... | body read (batch main-049) |
| `0x7000adaed8` | `0xd4` | 0 | copies one market order (listing_id, is_instant, is_sell, quantity, price) into the fields at +0x... | body read (batch main-049) |
| `0x7000adafdc` | 0x4 | 1 | destructor body of the ol_MarketplaceTutorial screen object: tail-calls `f_7000add390` | body read (batch main-049) |
| `0x7000adb00c` | 0xc | 0 | returns `x0 + 0xf3c`, the address of the `"ol_MarketplaceTutorial"` class-name string | body read (batch main-049) |
| `0x7000adb03c` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000adb040` | `0x248` | 0 | string-node clone: strlen, then `f_700154104c`/`f_70004c8040` sizing and a memmove copy | body read (batch main-049) |
| `0x7000adb288` | `0x160` | 1 | clone variant: `f_70008dc780` first, then the measure/copy of the stored string payload | body read (batch main-049) |
| `0x7000adb4bc` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000adb5ec` | 0x4 | 0 | deleting destructor that tail-calls free; its vtable's slot 2 allocates tree nodes | body read (batch main-049) |
| `0x7000adb6e4` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000adb720` | `0x120` | 1 | sets up the `"AUGMENT_TIMER"`/`"ORDER_PAYOUT"` widgets at +`0x4c8` from the +`0x7f0` timer object; three... | body read (batch main-049) |
| `0x7000adb840` | `0x64c` | 0 | builds the `"MARKET_FILTER"` search request (page, item_ref_id, search_text, main_filter, start_fil... | body read (batch main-049) |
| `0x7000adbe8c` | `0xdc` | 0 | second ITEM_ORDERS_DATA filler: writes items_to_sell and items_to_buy from the listing_id at +`0xa0` | body read (batch main-049) |
| `0x7000adbf68` | `0xe8` | 0 | order-copy variant that also writes is_quacktion beside listing_id, is_instant, is_sell, quantity... | body read (batch main-049) |
| `0x7000adc050` | `0x40` | 0 | copies the parsed response into the `"MY_ORDERS_DATA"` node; returns 0 | body read (batch main-049) |
| `0x7000adc090` | `0x60` | 0 | stores the page number from +`0x9c` and writes the `"COMPLETED_ORDERS_DATA"` node | body read (batch main-049) |
| `0x7000adc0f0` | `0x50` | 0 | writes the item_id from +`0xb8` and the +`0xa0` listing id into the request | body read (batch main-049) |
| `0x7000adc140` | `0x230` | 0 | walks the "MARKET_DATA" items array into item records, reporting "source element is not a table o... | body read (batch main-049) |
| `0x7000adc370` | `0xc8` | 0 | reads `"items.total_pages"` with atoi into the +`0x98` page count of the market view | body read (batch main-049) |
| `0x7000adc438` | `0xc8` | 0 | reads `"orders.total_pages"` with atoi into the +`0x9c` page count of the completed-orders view | body read (batch main-049) |
| `0x7000adc500` | `0x5c` | 0 | applies the `"SEARCH_FILTER"` node: sets the text at +0x8 and copies it via `f_70018a38a0`/`f_70007df500` | body read (batch main-049) |
| `0x7000adc55c` | `0x6c` | 0 | marks the `"SEARCH_FILTER"` engaged: sets +`0x98` to 1, clears +`0xf0` and writes +`0x1b0` | body read (batch main-049) |
| `0x7000adc5c8` | `0x1cc` | 0 | dispatches the marketplace action string (SELLINSTANT, BUYINSTANT, GETPRICE, SETPRICE, CANCEL) wi... | body read (batch main-049) |
| `0x7000adc794` | `0x7c` | 0 | opens the "Enter Price" text input and parses the entered value (base 0xa) when accepted | body read (batch main-049) |
| `0x7000adc810` | `0x114` | 0 | computes the sale payout from `"marketplace.sales_tax"` for the entered price on ITEM_ORDERS_DATA | body read (batch main-049) |
| `0x7000adc924` | `0x168` | 0 | handles the "Search" text box: reads the input, runs atoi/strlen on it and forwards to `f_700153a190` | body read (batch main-049) |
| `0x7000adcac8` | `0x7c` | 0 | resolves MARKET_DATA_ITEM and copies ref_id/type_id into the item selection with `f_7000a64520` | body read (batch main-049) |
| `0x7000adcb44` | `0x58` | 0 | instantiates the "MarketplaceFilter" UI with a 17-value argument block on the stack, then calls f... | body read (batch main-049) |
| `0x7000adcb9c` | `0xd0` | 0 | builds the "Market Options" menu (Buy/Sell Options, My Active Orders, Completed Orders, Cancel) f... | body read (batch main-049) |
| `0x7000adcc6c` | `0x2fc` | 0 | builds a sell-order dialog from BUY_ORDERS_DATA (item, price) after copying the "Market Options"... | body read (batch main-049) |
| `0x7000adcf68` | `0x260` | 1 | builds the "Create Buy Order" dialog: SELL_ORDERS_DATA item and price plus a Cancel entry | body read (batch main-049) |
| `0x7000add1c8` | `0x148` | 1 | order options dialog: asks "Are you sure you wish to cancel this order?" and looks up the order's... | body read (batch main-049) |
| `0x7000add604` | `0xfc` | 0 | updates the marketplace timer text, switching to "^c2^EXPIRED" when the remaining time reaches zero | body read (batch main-049) |
| `0x7000add730` | 0xc | 0 | returns `x0 + 0xb0e`, the address of the `"ol_Marketplace"` class-name string | body read (batch main-049) |
| `0x7000add760` | 0x4 | 0 | slot-1 deleting destructor that tail-calls free | body read (batch main-049) |
| `0x7000add764` | `0x248` | 0 | string-node clone: strlen measure, `f_70004c8040` sizing, memmove copy, then the tail dispatch | body read (batch main-049) |
| `0x7000add9ac` | `0x160` | 1 | clone variant of that string node, starting with `f_70008dc780` before the measure/copy path | body read (batch main-049) |
| `0x7000addf84` | 0x4 | 1 | constructor entry for the OpenPacksTutorial screen object: tail-calls `f_7000adf5a0` | body read (batch main-050) |
| `0x7000addfb0` | 0xc | 0 | returns a pointer `0x6c8` bytes into `x0`, the tutorial screen's own name field | body read (batch main-050) |
| `0x7000addfe4` | `0x248` | 0 | `std::string`-keyed map accessor: copies the key with strlen/memmove after the +`0x18` size check, th... | body read (batch main-050) |
| `0x7000ade22c` | `0x160` | 1 | string-key lookup that complements its slot-2 sibling: rebuilds the key with strlen/memmove and c... | body read (batch main-050) |
| `0x7000ade590` | `0x10` | 0 | forwarding stub to `f_7000ade5a0`, the method that lays out the TOTAL_ITEMS_VISIBLE row | body read (batch main-050) |
| `0x7000ade5a0` | `0x260` | 1 | item-browser layout: writes the +`0x638` block fields for TOTAL_ITEMS_VISIBLE, ITEM_PREVIEW_INDEX a... | body read (batch main-050) |
| `0x7000ade800` | `0x190` | 0 | parses a PM_DATA_REWARDS packet: formats `"CARD%d"` item keys from item_id and appends them to items | body read (batch main-050) |
| `0x7000ade990` | `0xd0` | 0 | reads item_draft_pack_id out of a reward packet and branches on the lookup result | body read (batch main-050) |
| `0x7000adea60` | `0xd8` | 0 | numeric field parser: zeroes a 16-bit slot and lets `f_70008bb110` fill it before the "item" lookup | body read (batch main-050) |
| `0x7000adeb38` | `0x8c` | 0 | checks the PM_DATA_REWARDS item entry and returns 2 when the lookup hits | body read (batch main-050) |
| `0x7000adebe0` | `0x36c` | 0 | builds a player card from a reward packet: atoi on roster_player_id plus team_id, rarity_id and t... | body read (batch main-050) |
| `0x7000adef4c` | `0x70` | 0 | matches the "CHECK" field name with two strcmp calls at +`0x721` and +`0xfd3` and returns a byte at +... | body read (batch main-050) |
| `0x7000adefbc` | `0xb4` | 0 | resolves a type_id field from the +`0x768` sub-object into a reward type code | body read (batch main-050) |
| `0x7000adf090` | `0x1b0` | 0 | walks the REVEAL_ARRAY of a PM_DATA_REWARDS packet, matching entry value and type_id | body read (batch main-050) |
| `0x7000adf2a0` | `0xf4` | 0 | applies the RTTS focused package read from the +`0x768` data: RTTS_FOCUSED_PACKAGE_TYPE and `_ID` | body read (batch main-050) |
| `0x7000adf394` | `0x80` | 0 | parses the is_care_package boolean of a reward entry and returns it | body read (batch main-050) |
| `0x7000adf414` | `0x154` | 0 | turns a type_id into a text label: allocates `0x61` bytes and strcpy's the resolved name | body read (batch main-050) |
| `0x7000adf5a0` | 0x4 | 2 | constructor entry for the OpenPacks screen object: tail-calls `f_70007e10f0` | body read (batch main-050) |
| `0x7000adf5f0` | `0x6c` | 0 | activates the tutorial screen: calls `f_70007df4d0`, builds the UI via `f_70006cb5f0` and shows it | body read (batch main-050) |
| `0x7000adf65c` | `0x1cc` | 0 | handles a PM_DATA_REWARDS item input event: copies the event id and the +`0x1c8` pointer, then runs... | body read (batch main-050) |
| `0x7000adf828` | 0xc | 0 | returns a pointer `0xfc1` bytes into `x0`, the OpenPacks screen's name field | body read (batch main-050) |
| `0x7000adf85c` | `0x248` | 0 | string-keyed accessor: builds the key with strlen/memmove inside the +`0x18` check, then calls f_70... | body read (batch main-050) |
| `0x7000adfaa4` | `0x160` | 1 | key-lookup sibling of slot 2: copies the string key and re-enters `f_70008dc780` | body read (batch main-050) |
| `0x7000adff20` | `0x10` | 0 | forwarding stub to `f_7000adff30`, the HOLD_FILL / HOLD_MAX meter builder | body read (batch main-050) |
| `0x7000adff30` | `0xc0` | 1 | hold-meter layout: stores the +`0x8f8` string at `x1`+0x0, zeroes `x1`+`0x28`, then `f_7000df0950` on the +... | body read (batch main-050) |
| `0x7000adfff0` | `0xa0` | 0 | reads the DL_DATA is_first_login and is_daily_login flags and combines them into one answer | body read (batch main-050) |
| `0x7000ae0090` | `0x6c` | 0 | reads the DL_DATA has_unlimited_reward flag and returns it | body read (batch main-050) |
| `0x7000ae00fc` | `0x84` | 0 | matches the "INFO" tag with strcmp when the field count is 2 and extracts the payload | body read (batch main-050) |
| `0x7000ae0180` | `0xa4` | 0 | one-time registration of the `"CheckWSNotify.not"` handler behind a `__cxa_guard` latch | body read (batch main-050) |
| `0x7000ae0224` | `0x174` | 0 | walks the +`0xc80`/+`0xc88` notify list and installs the CheckWSNotify handler once | body read (batch main-050) |
| `0x7000ae0470` | `0x2a0` | 0 | parses a DL_DATA_REWARDS login packet: snprintf'd `"CARD%d"` keys plus login_data fields feed the i... | body read (batch main-050) |
| `0x7000ae0710` | `0x1c4` | 0 | fills the policy record: passes policy_type and the policy text to `f_7000a14c98`, then copies the... | body read (batch main-050) |
| `0x7000ae08d4` | `0x30` | 1 | forwards the survey_info byte at +`0x98` into `f_7000a14188` | body read (batch main-050) |
| `0x7000ae0944` | 0x4 | 1 | constructor entry for the DailyLogin screen object: tail-calls `f_70007e10f0` | body read (batch main-050) |
| `0x7000ae0ad8` | 0xc | 0 | returns a pointer `0x498` bytes into `x0`, the DailyLogin screen's name field | body read (batch main-050) |
| `0x7000ae0c3c` | `0x248` | 0 | string-keyed container operation: copies the key with strlen/memmove after the +`0x18` check, then... | body read (batch main-050) |
| `0x7000ae0e84` | `0x160` | 1 | second half of the string-key lookup: rebuilds the key copy and calls `f_70008dc780` from slot 3 | body read (batch main-050) |
| `0x7000ae10c0` | `0x10` | 0 | forwarding stub to `f_7000ae10d0`, the method that writes the PLACEHOLDER row | body read (batch main-050) |
| `0x7000ae10d0` | `0xa8` | 1 | placeholder row: writes the +`0x90d` string at the pointer held in `x1`+`0x40` with size `0x20`, then f_7... | body read (batch main-050) |
| `0x7000ae1178` | `0xc4` | 0 | builds a DOCLIST page record: page count from +`0xd0` plus the document_category and total_pages fi... | body read (batch main-050) |
| `0x7000ae123c` | `0xc0` | 0 | writes a DOCTEXT entry: document_category and title, then the document body at +`0xb8` | body read (batch main-050) |
| `0x7000ae131c` | `0x118` | 0 | parses the DOCLIST "document" ordinal into a 16-bit slot and fetches that DOCTEXT content | body read (batch main-050) |
| `0x7000ae1680` | `0x88` | 0 | loads the Handbook content page: sets the +`0xd0` flag once the +`0x98` content object exists | body read (batch main-050) |
| `0x7000ae17dc` | 0xc | 0 | returns a pointer `0xff1` bytes into `x0`, the Handbook screen's name field | body read (batch main-050) |
| `0x7000ae1810` | `0x248` | 0 | string-keyed container accessor: key copy through strlen/memmove then `f_70008dc780` | body read (batch main-050) |
| `0x7000ae1a58` | `0x160` | 1 | key-lookup companion of slot 2 in the same vtable: copies the key and calls `f_70008dc780` | body read (batch main-050) |
| `0x7000ae1dc0` | `0x10` | 0 | forwarding stub to `f_7000ae1dd0`, the method that writes the CUR_ROW field | body read (batch main-050) |
| `0x7000ae1dd0` | `0xa4` | 1 | CUR_ROW row: writes the +`0x4ec` string at the pointer held in `x1`+`0xcf0` with size `0x20`, then f_7000... | body read (batch main-050) |
| `0x7000ae1e74` | `0xb8` | 0 | atoi-parses `x3`[0] and branches into CoOpLobby helpers | body read (batch 090) |
| `0x7000ae1f2c` | `0x1d0` | 0 | parses the gameroom game options: strcmp against playnow and the Coop_NonDD_Casual / Coop_DD_Casu... | body read (batch main-050) |
| `0x7000ae2240` | `0x1ac` | 0 | bounds-checks an option index and raises the "option index out of range" error through `f_70008be218` | body read (batch main-050) |
| `0x7000ae23ec` | `0x64` | 2 | writes the playnow_game_options record: byte `0x28` at +`0xa8` and the +`0xa74` pointer at +`0xb1` | body read (batch main-050) |
| `0x7000ae24d0` | `0x90` | 2 | resolves the ol_ChallengeSettings object: clears the out pointer, calls `f_700088e520` and returns... | body read (batch main-050) |
| `0x7000ae258c` | `0x90` | 0 | applies a CHALLENGE_OPTIONS selection: parses the option text at +`0xb1d` and rebuilds the settings... | body read (batch main-050) |
| `0x7000ae268c` | `0xe0` | 2 | switches on a byte argument, rejecting out-of-range option index | body read (batch 090) |
| `0x7000ae276c` | `0x74` | 1 | writes the SettingsTable selection: stores `x1` at +`0xa0` then resolves the table row | body read (batch main-050) |
| `0x7000ae27e0` | 0xc | 0 | returns a pointer `0x8a7` bytes into `x0`, the ChallengeSettings screen's name field | body read (batch main-050) |
| `0x7000ae2814` | `0x248` | 0 | string-keyed accessor in vtable `0x70021a6fb8`: key copy with strlen/memmove then `f_70008dc780` | body read (batch main-050) |
| `0x7000ae2a5c` | `0x160` | 1 | slot-3 companion of the string-key lookup: rebuilds the key and calls `f_70008dc780` | body read (batch main-050) |
| `0x7000ae2dc0` | `0x10` | 0 | forwarding stub to `f_7000ae2dd0`, the method that builds the PITCHER_STAT_VALUE row | body read (batch main-050) |
| `0x7000ae2dd0` | `0x2ac` | 1 | pitcher stat row: fills the PITCHER_FIRST/LAST/POS/NUMBER/TEAM label entries from the +`0xbb8` record | body read (batch main-050) |
| `0x7000ae3140` | `0x54` | 0 | shows the Challenge EULA accept prompt: reads the +`0x128` flag and the +`0x120` screen object | body read (batch main-050) |
| `0x7000ae31a8` | `0x50` | 0 | loads `stats.bin` resources 5 and `0x13`, reports failure | body read (batch 090) |
| `0x7000ae3234` | `0x6c` | 0 | submits COWEULA acceptance: policy_type plus the policy text, then the accepted result through f_... | body read (batch main-050) |
| `0x7000ae3338` | `0xa0` | 0 | loads the ChallengeInfoAndEULA page and hides UI widgets `0x4b` and `0x4a` | body read (batch main-050) |
| `0x7000ae3410` | `0x548` | 0 | challenge info input handler: dispatches on the event id and logs the missing-pitcher or missing-... | body read (batch main-050) |
| `0x7000ae3958` | 0xc | 0 | returns a pointer `0x8c9` bytes into `x0`, the cotw_NavMain screen's name field | body read (batch main-050) |
| `0x7000ae3abc` | `0x248` | 0 | string-keyed container accessor: key built with strlen/memmove under the +`0x18` check, then f_7000... | body read (batch main-050) |
| `0x7000ae3d04` | `0x160` | 1 | slot-3 companion of the string-key lookup: copies the key and re-enters `f_70008dc780` | body read (batch main-050) |
| `0x7000ae3f40` | `0x10` | 0 | forwarding stub to `f_7000ae3f50`, the PITCHER_PROFILE panel builder | body read (batch main-050) |
| `0x7000ae3f50` | `0x690` | 1 | pitcher profile panel: fills the six PITCHER_ label entries starting from the +`0xc10` record | body read (batch main-050) |
| `0x7000ae4be8` | `0x1468` | 1 | builds the hrd roster/player widget whose label prints the "X %d" count with snprintf; slot 8 ren... | body read (batch main-051) |
| `0x7000ae6050` | 0xc | 1 | returns `x0 + 0xc67`, the address of the `"cotw_Info"` name string | body read (batch main-051) |
| `0x7000ae6080` | 0x4 | 0 | freeing destructor slot: tail-calls free on the object; slot 1 of vtable `0x70021a7350` | body read (batch main-051) |
| `0x7000ae62a0` | 0xc | 0 | returns `x0 + 0x425`, the address of the `"hrd_BatterSelect"` screen name | body read (batch main-051) |
| `0x7000ae62d0` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a74f8`: tail-calls free | body read (batch main-051) |
| `0x7000ae6400` | `0xe4` | 0 | reads the `"my_stats"` section ("hrds", `"most_hr"`, "longest") through `f_7000a659c0`/`f_7000a64ba0` and... | body read (batch main-051) |
| `0x7000ae64e4` | `0x2c0` | 0 | builds the "friend" tag string with strlen/memmove and hands it to the XBL service routine f_7001... | body read (batch main-051) |
| `0x7000ae6b18` | `0x1c8` | 0 | challenge check: reads `f_70009b6a1c` and the +`0x1b0` sub-object, shows the `"Challenge_Failed"` messa... | body read (batch main-051) |
| `0x7000ae6ea8` | `0x134` | 0 | HRD lobby button handler: acts on "LeaveHRDLobbyScreen", "FailJoinFriendLobby" and "HRD_LaunchGam... | body read (batch main-051) |
| `0x7000ae7000` | `0x10` | 0 | tail-call trampoline into `f_7000ae7010`, the stadium-surface-type user-data setter | body read (batch main-051) |
| `0x7000ae7010` | `0x280` | 1 | user-data setter: fills the `"NUM_PLAYERS"`/`"PLAYER_NAME"` text slots at +`0x498` and tails `f_7000df0950` | body read (batch main-051) |
| `0x7000ae7350` | `0x114` | 0 | hrd_Lobby refresh: reads the session at +`0x78` via `f_70009b69f8` and calls the HideExtraInfo helper... | body read (batch main-051) |
| `0x7000ae751c` | `0x5f0` | 0 | draws the HRD lobby panel: picks the "Turf"/"Grass" surface text and the "Launching..."/"Please W... | body read (batch main-051) |
| `0x7000ae8010` | `0x304` | 1 | dumps the HRD lobby state as debug lines such as "m_iNumPlayersInLineup == %d" and "m_LineupPlaye... | body read (batch main-051) |
| `0x7000ae8338` | 0xc | 0 | returns `x0 + 0x920`, the address of the `"hrd_Lobby"` name string | body read (batch main-051) |
| `0x7000ae8368` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7738`: tail-calls free | body read (batch main-051) |
| `0x7000ae87e8` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a77b0`: tail-calls free | body read (batch main-051) |
| `0x7000ae8918` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7818`: tail-calls free | body read (batch main-051) |
| `0x7000ae8b10` | `0x280` | 0 | league player-card loader: reads the `"league_player_id"` at +`0x98` and fills `"hit_zones"`/"HitZone"... | body read (batch main-051) |
| `0x7000ae8f20` | `0x10` | 0 | tail-call trampoline into `f_7000ae8f30`, the PAGE user-data setter | body read (batch main-051) |
| `0x7000ae8f30` | `0xb8` | 1 | PAGE text setter: writes the +`0x678` label at +`0x4e8`, sets its +`0x16` flag and tails `f_7000df0950` | body read (batch main-051) |
| `0x7000ae90d4` | 0xc | 0 | returns `x0 + 0xf07`, the address of the "lgPlayerCardInfo" name string | body read (batch main-051) |
| `0x7000ae9104` | 0xc | 0 | returns `x0 + 0xa8c`, the address of the `"lg_PlayerCard"` name string | body read (batch main-051) |
| `0x7000ae9134` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a79c0`: tail-calls free | body read (batch main-051) |
| `0x7000ae9678` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7a70`: tail-calls free | body read (batch main-051) |
| `0x7000ae97b0` | `0x10` | 0 | tail-call trampoline into `f_7000ae97c0`, the SETTAB user-data setter | body read (batch main-051) |
| `0x7000ae97c0` | `0xac` | 1 | SETTAB text setter: labels the +`0x3b8` control from the +`0x746` string, sets its +`0x16` flag, tails... | body read (batch main-051) |
| `0x7000ae986c` | `0x368` | 0 | league awards query: writes `"league_id"` and the `"LG_AWARD_FILTER"`/"awards" filter values into the... | body read (batch main-051) |
| `0x7000ae9bd4` | `0x134` | 0 | parses the `"LG_AWARD_PLAYER_DATA"` rows and logs "source element is not a table or list" when the... | body read (batch main-051) |
| `0x7000ae9d08` | `0x84` | 0 | reads the `"LG_AWARD_CP_DATA"` section through `f_70007df6f8` and `f_70007dbe00` and returns 2 when the... | body read (batch main-051) |
| `0x7000ae9e44` | `0x88` | 0 | refreshes the AwardDescTextArea widget at +`0x5c` via `f_7000a8e694` and clears the +`0xa0` text pointer | body read (batch main-051) |
| `0x7000ae9fbc` | 0xc | 0 | returns `x0 + 0x6dd`, the address of the `"lg_Awards"` name string | body read (batch main-051) |
| `0x7000ae9fec` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7b88`: tail-calls free | body read (batch main-051) |
| `0x7000aea46c` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7c00`: tail-calls free | body read (batch main-051) |
| `0x7000aea59c` | `0x7c` | 0 | injury query: writes `"league_id"` and reads the `"LG_INJURY_DATA"` table for the current league | body read (batch main-051) |
| `0x7000aea618` | `0x9c` | 0 | walks the `"players.player[%d].id"` entries out of the `"LG_INJURY_DATA"` table and returns 0 | body read (batch main-051) |
| `0x7000aea71c` | 0xc | 0 | returns `x0 + 0xb3b`, the address of the `"lg_DisabledList"` name string | body read (batch main-051) |
| `0x7000aea74c` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7d00`: tail-calls free | body read (batch main-051) |
| `0x7000aeabcc` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7d78`: tail-calls free | body read (batch main-051) |
| `0x7000aead00` | `0x10` | 0 | tail-call trampoline into `f_7000aead10`, the CURRENT_YEAR user-data setter | body read (batch main-051) |
| `0x7000aead10` | `0x80` | 1 | CURRENT_YEAR text setter: points the +`0x430` control at the +`0xf18` string, sets the +`0x16` flag, ta... | body read (batch main-051) |
| `0x7000aead90` | `0x104` | 0 | parses the "LG_DH_DATA" "picks" array into the DH pick list and returns 2 for a bad node ("source... | body read (batch main-051) |
| `0x7000aeae94` | `0x1dc` | 0 | sends the `"LG_DH_DATA"` draft request for the +`0x98` index and stores the "response" buffer through... | body read (batch main-051) |
| `0x7000aeb238` | 0xc | 0 | returns `x0 + 0x672`, the address of the `"lg_DraftHistory"` name string | body read (batch main-051) |
| `0x7000aeb268` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a7e90`: tail-calls free | body read (batch main-051) |
| `0x7000aeb3a0` | `0x10` | 0 | tail-call trampoline into `f_7000aeb3b0`, the CURRENT_PLAYER_INDEX user-data setter | body read (batch main-051) |
| `0x7000aeb3b0` | `0x1b8` | 1 | draft HUD text setter: fills the "DRAFTER", "TIMER" and `"ROUND_NUMBER"` labels behind the +`0x480` b... | body read (batch main-051) |
| `0x7000aeb568` | `0x170` | 0 | draft queue query: writes "round"/`"league_draft"` and reads `"queued_players"` and `"position_counts"` | body read (batch main-051) |
| `0x7000aeb6d8` | `0x218` | 0 | draft status query: writes `"league_draft_status"`/`"league_status"`, reads `"event_timer_in_seconds"`... | body read (batch main-051) |
| `0x7000aeb8f0` | `0x140` | 0 | paged draft list request: writes "page", `"mlb_team_id"` and "filter", then reads `"draft_list"` for... | body read (batch main-051) |
| `0x7000aeba30` | `0x150` | 0 | draft list request that also reads `"total_pages"` from the `"potential_players"` result to size the... | body read (batch main-051) |
| `0x7000aebb80` | `0xa4` | 0 | toggles the byte at +`0x138` and posts "I have activated auto draft mode" or "I have deactivated au... | body read (batch main-051) |
| `0x7000aebc24` | `0x64` | 0 | sends the `"league_player_id"` of the player at +`0xf4` into the `f_7000a14538` request at `x1`+`0x896` | body read (batch main-051) |
| `0x7000aebc88` | `0x64` | 0 | duplicate body of `0x7000aebc24`: again sends the +`0xf4` index with `"league_player_id"` to `f_7000a14538` | body read (batch main-051) |
| `0x7000aebcec` | `0x90` | 0 | sends both `"league_player_id1"` and `"league_player_id2"` for the player at +`0xf4` in one request | body read (batch main-051) |
| `0x7000aebd7c` | `0x88` | 0 | marks the player at +`0xf4` as "DRAFTED" by writing `"league_player_id"` and calling `f_7000ad9234` | body read (batch main-051) |
| `0x7000aebe04` | `0x104` | 0 | scout report loader: reads `"league_scout_report_id"` and fills `"PROSPECT_DATA"` for the player row | body read (batch main-051) |
| `0x7000aebf08` | `0xc8` | 0 | reads "LD_PLAYER_DATA_CURRENT_PLAYER" and stores the 16-bit value at +`0x100`, then processes "LD_P... | body read (batch main-051) |
| `0x7000aec034` | `0xe8` | 0 | reads `"LD_PLAYER_DATA"`/"player" only when the league mode at +`0x690` equals 8 | body read (batch main-051) |
| `0x7000aec11c` | `0xbc` | 0 | collects the `"existing_players"` entries of `"LD_AMP_DATA"` into the +`0xb74` table | body read (batch main-051) |
| `0x7000aec1d8` | `0x150` | 0 | resolves which draft view is active by strcmp against the view names, then loads `"LD_ROUND_DATA"`... | body read (batch main-051) |
| `0x7000aec440` | `0x248` | 0 | builds the "Custom Leagues Draft" player menu with "Queue Player", "Draft Player" and "Swap Playe... | body read (batch main-051) |
| `0x7000aec688` | `0x1b4` | 0 | builds the drafted-players view menu ("View Selected Team's Drafted Players", "My Draft Queue") f... | body read (batch main-051) |
| `0x7000aec83c` | `0x32c` | 0 | drives the draft countdown: sends `"league_draft.check_status"`/`"league_draft.view"` and updates the... | body read (batch main-051) |
| `0x7000aecd70` | `0x2bc` | 0 | formats the draft clock into the timer label with `"%02d:%02d:%02d"`, or `"---:--:--"` before the fir... | body read (batch main-051) |
| `0x7000aed168` | `0x474` | 0 | draws the draft board: renders "Awaiting activation" status and the `"^c%d^%s"` player rows | body read (batch main-051) |
| `0x7000aed5dc` | 0xc | 1 | returns `x0 + 0xa4a`, the address of the `"lg_Draft"` name string | body read (batch main-051) |
| `0x7000aed610` | 0x4 | 0 | freeing destructor slot of vtable `0x70021a8248`: tail-calls free | body read (batch main-051) |
| `0x7000aee7f0` | `0x10` | 0 | one-line forwarder to `f_7000aee800`, the paging setter that writes the free-agent index | body read (batch main-052) |
| `0x7000aee800` | `0x118` | 1 | fills the pager text slots (`"TOTAL_PAGES"`, `"CURRENT_PAGE"`, `"CURRENT_FA_INDEX"`) on the +`0x570` obje... | body read (batch main-052) |
| `0x7000aee918` | `0x35c` | 0 | loads a free-agent page: reads "league_id"/"page"/"per_page", applies "LG_FA_FILTER" and fills "F... | body read (batch main-052) |
| `0x7000aeec74` | `0x30` | 0 | writes `"league_player_id"` from the 32-bit +`0xa0` field through `f_7000a14538`, then returns 0 | body read (batch main-052) |
| `0x7000aeeca4` | `0x30` | 0 | duplicate of `0x7000aeec74`: writes `"league_player_id"` from +`0xa0` via `f_7000a14538` | body read (batch main-052) |
| `0x7000aeecd4` | `0x104` | 0 | stores a 16-bit count at +`0x98` and builds the `"FAP_FA_DATA"` / `"FAP_FA_DATA_CURRENT_PLAYER"` player... | body read (batch main-052) |
| `0x7000aeedd8` | `0x104` | 0 | same table build for the second pool: count to +`0x9c` and "FAP_TP_DATA" / "FAP_TP_DATA_CURRENT_PLA... | body read (batch main-052) |
| `0x7000aeefcc` | `0xc8` | 0 | raises the "Sign Player" / "Cancel" confirmation dialog over "FREE AGENT POOL" from `"FAP_FA_DATA"` | body read (batch main-052) |
| `0x7000aef094` | `0xc8` | 0 | raises the "Release Player" / "Cancel" dialog over "FREE AGENT POOL" from the `"FAP_TP_DATA"` entry | body read (batch main-052) |
| `0x7000aef19c` | 0x4 | 1 | vtable slot 0 of the `"lg_FreeAgents"` screen class: tail-calls `f_70007e10f0` (its teardown) | body read (batch main-052) |
| `0x7000aef290` | 0xc | 0 | returns the pointer at +`0xe31`, the `"lg_FreeAgents"` screen-name literal | body read (batch main-052) |
| `0x7000aef990` | `0x10` | 0 | forwards to `f_7000aef9a0`, the routine that sets the free-agent screen's tab | body read (batch main-052) |
| `0x7000aef9a0` | `0xac` | 1 | sets "SETTAB": writes the halfword at +`0x16` = 1 and the label pointer on the +`0x608` object, then... | body read (batch main-052) |
| `0x7000aefa4c` | `0x2b8` | 0 | loads a league leaders page: applies `"LG_LEADER_FILTER"` and fills `"LG_LEADER_DATA"` plus the playe... | body read (batch main-052) |
| `0x7000aefd04` | `0x138` | 0 | parses one leader player row into "LG_LEADER_CP_DATA", reading "mlb_team_id" from the "LG_LEADER_... | body read (batch main-052) |
| `0x7000aefe3c` | `0x84` | 0 | opens the `"LG_LEADER_CP_DATA"` record with `f_70007df6f8`, probes it via `f_70007dbe00` and clears the... | body read (batch main-052) |
| `0x7000aeff78` | `0x9c` | 0 | sets the "LeaderDescTextArea" body text with `f_7000a8e694` and records the screen object at +`0xac` | body read (batch main-052) |
| `0x7000af0074` | `0x8c` | 0 | handles a leaders-screen action: looks the code up with `f_7000df0aa0` on the +`0x608` table and rout... | body read (batch main-052) |
| `0x7000af0100` | 0xc | 0 | returns the pointer at +`0x1c2`, the `"lg_LeagueLeaders"` screen-name literal | body read (batch main-052) |
| `0x7000af06e0` | `0x10` | 0 | forwards to `f_7000af06f0`, which fills the trade screen's index and budget labels | body read (batch main-052) |
| `0x7000af06f0` | `0x1b4` | 1 | fills the trade screen labels ("TRADING_MY_INDEX", "TRADING_TGT_INDEX", "VALUE_LEFT"/"VALUE_RIGHT... | body read (batch main-052) |
| `0x7000af08a4` | `0x47c` | 0 | loads the league trade page: applies `"LG_TRADE_FILTER"` and fills the my-side and target current-p... | body read (batch main-052) |
| `0x7000af0d20` | `0x448` | 0 | builds the trade player lists: `"LGT_MY_DATA"`/`"LGT_TARGET_DATA"`/`"LGT_TARGET_TEAM_DATA"` with snprin... | body read (batch main-052) |
| `0x7000af1184` | `0x250` | 0 | picks the target team's players by strcmp against "MYTEAM" and writes "LGT_TARGET_DATA_CURRENT_PL... | body read (batch main-052) |
| `0x7000af13d4` | `0x16c` | 0 | compares "MYTEAM" against "TARGETTEAM" and calls `f_7000af1d20` to compare both sides' budget | body read (batch main-052) |
| `0x7000af1540` | `0xc8` | 0 | matches `"my_team"` with strcmp and builds `"player[%d].id"` keys for the `"LGT_MY_DATA"` list | body read (batch main-052) |
| `0x7000af1608` | `0x248` | 0 | builds the trade-offer message "Hello, I have offered you a trade from:" with the "username" of t... | body read (batch main-052) |
| `0x7000af1898` | 0x4 | 1 | vtable slot 0 of the `"lg_MakeTrade"` screen class: tail-calls `f_70007e10f0` (its teardown) | body read (batch main-052) |
| `0x7000af18c0` | `0x74` | 0 | resets the make-trade screen fields (+`0x98`, +`0xa8`, +`0xb8`, +`0xc8`) and re-installs the "LG_TRADE_FI... | body read (batch main-052) |
| `0x7000af1934` | `0x7c` | 0 | re-reads the trade filter through `f_70009d5320` twice and refreshes the list before tail-calling f... | body read (batch main-052) |
| `0x7000af19b0` | `0x1f0` | 0 | formats a trade value with snprintf `"%.2fm"` and pushes it through `f_7000df0ed0` to the label table... | body read (batch main-052) |
| `0x7000af1ba0` | `0x180` | 1 | walks the `"LGT_TARGET_DATA"` player list and calls `f_7000af1d20` to recompute the budget; 3 trap sites | body read (batch main-052) |
| `0x7000af1d20` | `0x620` | 3 | recomputes the trade budget from the salary of both rosters ("LGT_My_TEAM_DATA" vs "LGT_TARGET_TE... | body read (batch main-052) |
| `0x7000af2340` | 0xc | 0 | returns the pointer at +`0x7a2`, the `"lg_MakeTrade"` screen-name literal | body read (batch main-052) |
| `0x7000af2a38` | `0xd0` | 0 | loads the Hall of Fame page for a league: reads `"league_id"`/"page" and fills `"HOF_DATA"` and the c... | body read (batch main-052) |
| `0x7000af2b08` | `0x100` | 0 | parses one `"HOF_DATA"` row (`"league_player"`, `"mlb_team_id"`) into the `"HOF_DATA_CURRENT_PLAYER"` record | body read (batch main-052) |
| `0x7000af2c08` | `0xa4` | 0 | converts the `"total_pages"` field of `"HOF_DATA"` with atoi and returns the page count | body read (batch main-052) |
| `0x7000af2cac` | `0x70` | 0 | opens the `"HOF_DATA_CURRENT_PLAYER"` record via `f_70007df6f8`/`f_70007dbf20` and updates the selected... | body read (batch main-052) |
| `0x7000af2d54` | 0x4 | 1 | vtable slot 0 of the `"lg_HallOfFameInductees"` screen class: tail-calls `f_70007e10f0` | body read (batch main-052) |
| `0x7000af2e30` | 0xc | 0 | returns the pointer at +`0xe4a`, the `"lg_HallOfFameInductees"` screen-name literal | body read (batch main-052) |
| `0x7000af3434` | `0x1d8` | 0 | loads a challenge record for the list: probes with `f_70009d986c` against "CHALLENGES" and returns... | body read (batch main-052) |
| `0x7000af360c` | `0x18` | 0 | calls the PLAYER_INFO lookup and returns 0 | body read (batch 090) |
| `0x7000af3624` | `0x38` | 0 | clears engine flag +`0x390` after the PLAYER_INFO refresh | body read (batch 090) |
| `0x7000af368c` | 0x4 | 1 | vtable slot 0 of the `"ol_ChallengeList"` screen class: tail-calls `f_70007e10f0` | body read (batch main-052) |
| `0x7000af3750` | `0x244` | 2 | allocates a `0x70`-byte "CHALLENGE" entry from the "CHALLENGES"/"players" record and fills NAME/use... | body read (batch main-052) |
| `0x7000af3e10` | 0xc | 0 | returns the pointer at +`0x5da`, the `"ol_ChallengeList"` screen-name literal | body read (batch main-052) |
| `0x7000af4660` | `0x10` | 0 | forwards to `f_7000af4670`, the buddy-list refresh | body read (batch main-052) |
| `0x7000af4670` | `0x370` | 1 | fills the buddy list labels (`"BUDDY_NAME"`, `"BUDDY_TOTAL"`, `"BUDDY_IS_EMPTY"`) on the +`0xeb8` object,... | body read (batch main-052) |
| `0x7000af5234` | `0xac` | 0 | validates the profile placeholder literal with strtol/strcmp/strlen and bails on short or empty i... | body read (batch main-052) |
| `0x7000af53d0` | `0x338` | 0 | friend-action dispatcher: strcmp against "invite"/"accept"/"cancel"/"unfriend"/"ignore"/"block",... | body read (batch main-052) |
| `0x7000af5dc4` | `0x384` | 1 | builds the friend request for `"CURRENT_PLAYER"`: keeps `x2`/`x5` across `f_7000ad7c18` and then calls th... | body read (batch main-052) |
| `0x7000af631c` | `0x2f0` | 0 | loads the `"CURRENT_PLAYER"` friend record and returns early unless `f_7000aac4c4` reports the player... | body read (batch main-052) |
| `0x7000af660c` | `0x2f4` | 0 | the same `"CURRENT_PLAYER"` load as `0x7000af631c` with extra frame state and 3 unreachable trap sites | body read (batch main-052) |
| `0x7000af6900` | `0x578` | 0 | builds the friends screen data: honours "include_friends"/"include_invites"/"include_ignores"/"in... | body read (batch main-052) |
| `0x7000af6e78` | `0x68` | 0 | writes the friend answer: "target_accept" from the +`0xa0` byte, "target_acctid" from +`0xa8`, then "... | body read (batch main-052) |
| `0x7000af6ee0` | `0x6a0` | 0 | builds the player-search request (`"search_text"`, `"include_vanity"`, `"result_limit"`) and collects t... | body read (batch main-052) |
| `0x7000af7580` | `0x90` | 1 | posts a request keyed `"acct_id"` and "PENALTY" after a current_player check; returns 0 | body read (batch main-053) |
| `0x7000af7d18` | `0xc44` | 0 | large virtual method (vtable `0x70021a92c0` slot 8) that lays out the friend/player list screen aro... | body read (batch main-053) |
| `0x7000af895c` | `0xb4` | 0 | player-list ACTIVATED handler: clears the +`0x138`, +`0x130`, +`0x13c`, +`0x1e0` and +`0x1c8` fields | body read (batch main-053) |
| `0x7000af8a10` | `0x8c` | 0 | player-list DEACTIVATED handler: calls `f_7000af93a0` and skips the rest when bit 31 of `x20` is set | body read (batch main-053) |
| `0x7000af9790` | 0xc | 0 | returns the pointer at `x0`+`0xc7d`, the `"ol_FriendList"` member | body read (batch main-053) |
| `0x7000af97c0` | 0x4 | 0 | deleting-destructor slot of vtable `0x70021a9328`: tail-calls free | body read (batch main-053) |
| `0x7000af98f0` | 0x4 | 0 | deleting-destructor slot of vtable `0x70021a9390`: tail-calls free | body read (batch main-053) |
| `0x7000af99e8` | 0x4 | 0 | deleting-destructor slot of vtable `0x70021a93d0`: tail-calls free | body read (batch main-053) |
| `0x7000af9a08` | 0x4 | 0 | free() slot of the basic_string-shaped vtable `0x70021a93f8` | body read (batch main-053) |
| `0x7000af9f4c` | `0x14` | 2 | `std::vector` range check: reports the length_error message owner at +`0x4c0` and tail-calls `f_7000af`... | body read (batch main-053) |
| `0x7000af9f60` | `0x2e0` | 7 | copy-constructs a record: word copy, memmove, vector insert | body read (batch 090) |
| `0x7000afa240` | `0x168` | 5 | appends a record to the vector at this+0 | body read (batch 090) |
| `0x7000afa400` | `0x10` | 0 | wrapper that tail-calls the CURRENT_TRADE_INDEX page method `f_7000afa410` | body read (batch main-053) |
| `0x7000afa410` | `0x130` | 1 | fills the trade-list labels TRANSACTION_STATE, TRADE_DATE, CURRENT_TRADE_INDEX, CURRENT_PAGE and... | body read (batch main-053) |
| `0x7000afa540` | `0x158` | 0 | requests a league trades page (league_id, trade_status, page, per_page) and stores CURRENT_TRADE... | body read (batch main-053) |
| `0x7000afa698` | `0x94` | 0 | posts a league_trade_id request for the CURRENT_TRADE record | body read (batch main-053) |
| `0x7000afa854` | `0xac` | 0 | league_trade_id request that also carries `"is_approved"`, the trade approve POST | body read (batch main-053) |
| `0x7000afa900` | `0x94` | 0 | decodes a trade status: strcmp against "PROPOSED", "ACCEPTED" and "COMPLETE" | body read (batch main-053) |
| `0x7000afaa68` | `0xf8` | 0 | parses the league_trade reply into CURRENT_TRADE; returns 2 when the source element is not a tabl... | body read (batch main-053) |
| `0x7000afab60` | `0x68` | 0 | decodes the trade action argument: strcmp against "approve" then "veto" | body read (batch main-053) |
| `0x7000afabc8` | `0x1e4` | 0 | builds the league_trade request from mlb_team_id, home_team_id and away_team_id and writes the TR... | body read (batch main-053) |
| `0x7000afae58` | `0x228` | 0 | fills the trade rows: reads expiration_date and groups them as Trades Proposed, Accepted and Comp... | body read (batch main-053) |
| `0x7000afb080` | 0xc | 0 | returns the +`0xe96` pointer, the `"lg_Transactions"` screen name | body read (batch main-053) |
| `0x7000afb0b0` | 0x4 | 0 | free() slot of the second basic_string-shaped vtable, `0x70021a9618` | body read (batch main-053) |
| `0x7000afb530` | 0x4 | 0 | free() slot of vtable `0x70021a9690` | body read (batch main-053) |
| `0x7000afb660` | 0x4 | 0 | free() slot of vtable `0x70021a96f8` | body read (batch main-053) |
| `0x7000afb758` | 0x4 | 0 | free() slot of vtable `0x70021a9738` | body read (batch main-053) |
| `0x7000afb778` | `0x148` | 0 | requests league_settings for league_id and fills LG_SETTINGS_DATA with can_edit and settings_list | body read (batch main-053) |
| `0x7000afb8c0` | `0x74` | 0 | requests the league_id settings list (LG_SETTINGS_LIST) and passes it to `f_70018a38a0` | body read (batch main-053) |
| `0x7000afb9cc` | 0xc | 0 | returns the +`0xea6` pointer, the `"lg_TeamSettings"` screen name | body read (batch main-053) |
| `0x7000afb9fc` | 0x4 | 0 | free() slot of the league-settings basic_string vtable `0x70021a9810` | body read (batch main-053) |
| `0x7000afbe7c` | 0x4 | 0 | free() slot of vtable `0x70021a9888` | body read (batch main-053) |
| `0x7000afc070` | `0x10` | 0 | wrapper that tail-calls the CURRENT_PAGE method `f_7000afc080` | body read (batch main-053) |
| `0x7000afc080` | `0xc0` | 1 | paging label: writes the CURRENT_PAGE and TOTAL_PAGES strings into the +`0x518` labels object | body read (batch main-053) |
| `0x7000afc140` | `0x90` | 0 | requests the league events page (league_id, page) and stores the reply in LGEDATA | body read (batch main-053) |
| `0x7000afc1d0` | `0xf8` | 0 | parses `"events.total_pages"` with atoi into the LGEDATA page count | body read (batch main-053) |
| `0x7000afc338` | `0xc8` | 0 | refreshes the events total_pages label: subtracts 1 from the parsed count and updates the +`0x518`... | body read (batch main-053) |
| `0x7000afc400` | 0xc | 0 | returns the +`0x46f` pointer, the `"lg_Events"` screen name | body read (batch main-053) |
| `0x7000afc430` | 0x4 | 0 | free() slot of the lg_Events basic_string vtable `0x70021a99c0` | body read (batch main-053) |
| `0x7000afc8b0` | 0x4 | 0 | free() slot of vtable `0x70021a9a38` | body read (batch main-053) |
| `0x7000afc9e0` | `0x7c` | 0 | requests the league_id all-star data into LG_AS_DATA | body read (batch main-053) |
| `0x7000afca5c` | `0x7c` | 0 | sends a league "action" request and compares the 16-bit field at +`0x98` with 3 | body read (batch main-053) |
| `0x7000afcba0` | 0xc | 0 | returns the +`0x55f` pointer, the `"lg_AdvancementStatus"` screen name | body read (batch main-053) |
| `0x7000afcbd0` | 0x4 | 0 | free() slot of the advancement basic_string vtable `0x70021a9b50` | body read (batch main-053) |
| `0x7000afd050` | 0x4 | 0 | free() slot of vtable `0x70021a9bc8` | body read (batch main-053) |
| `0x7000afd180` | `0x1d0` | 0 | fills the player card colours (primary_hue, primary_saturation, primary_brightness) for the "play... | body read (batch main-053) |
| `0x7000afd4e0` | `0x10` | 0 | wrapper that tail-calls the PAGE method `f_7000afd4f0` | body read (batch main-053) |
| `0x7000afd4f0` | `0x214` | 1 | PAGE label builder: writes the page counter and the `0x3e190000` float into the +`0x158` label fields | body read (batch main-053) |
| `0x7000afd704` | `0x144` | 0 | sets the BAR_PAGE / bar_page stat bar for the card using `"player.is_pitcher"` | body read (batch main-053) |
| `0x7000afd848` | `0x160` | 0 | updates the stat-bar page count from `"statbars.statpage.vcount"` | body read (batch main-053) |
| `0x7000afd9a8` | `0x78` | 0 | returns the card's stat page value, or 0 when the ddPlayerCardInfo lookup fails | body read (batch main-053) |
| `0x7000afdaf8` | 0xc | 0 | returns the +`0xee3` pointer, the "ddPlayerCardInfo" screen name | body read (batch main-053) |
| `0x7000afdb28` | 0xc | 0 | returns the +`0x295` pointer, the `"dd_PlayerCard"` screen name | body read (batch main-053) |
| `0x7000afdb58` | 0x4 | 0 | free() slot of the dd_PlayerCard basic_string vtable `0x70021a9d90` | body read (batch main-053) |
| `0x7000afdfd8` | 0x4 | 0 | free() slot of vtable `0x70021a9e08` | body read (batch main-053) |
| `0x7000afe1cc` | 0x4 | 0 | free() slot of vtable `0x70021a9ea8` | body read (batch main-053) |
| `0x7000afe2fc` | `0x1fc` | 0 | rebuilds DD_LINEUP_DATA from LINEUPS: strcmp on position, with BENCH as the alternative | body read (batch main-053) |
| `0x7000afe4f8` | `0x78` | 0 | looks up the CURRENT_PLAYER node at +`0x68` and returns 0 when the lookup fails | body read (batch main-053) |
| `0x7000afe570` | `0x1bc` | 0 | assigns the selected player to display_position, formatting the `"^c%d^%s"` colour tag with snprintf | body read (batch main-053) |
| `0x7000afe72c` | `0x1c8` | 0 | formats the selected DD lineup player row: reads CURRENT_PLAYER/lineup_position and snprintfs the... | body read (batch main-054) |
| `0x7000afe8f4` | `0x314` | 0 | writes the arena team's DD lineup card: selected and candidate player rows, name/description thro... | body read (batch main-054) |
| `0x7000afec08` | `0x14c` | 0 | writes the candidate player row for the CURRENT_PLAYER/lineup_position pair; both exits return 0 | body read (batch main-054) |
| `0x7000afed54` | `0x1ec` | 0 | writes the assign-selected-player record carrying lineup_position and order_index for the arena team | body read (batch main-054) |
| `0x7000afef70` | 0x4 | 1 | dd_Lineups vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | body read (batch main-054) |
| `0x7000afef98` | 0x4 | 0 | dd_Lineups vtable slot 6 thunk to `f_70007df4cc` (base teardown) | body read (batch main-054) |
| `0x7000afef9c` | 0x4 | 0 | dd_Lineups vtable slot 7 thunk to `f_70007df4d0` (base property update) | body read (batch main-054) |
| `0x7000afefa0` | 0xc | 0 | returns this+`0x7fb`, the dd_Lineups class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000afefd0` | 0x4 | 0 | destructor thunk: tail-calls free on the object; vtable `0x70021aa020` slot 1 of 6 | body read (batch main-054) |
| `0x7000aff100` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of the string-owner interface at vtable `0x70021aa088` | body read (batch main-054) |
| `0x7000aff580` | `0x184` | 0 | splits the DD rotation/pitcher data: strcmp on the requested kind picks DD_ROTATION_DATA or DD_BU... | body read (batch main-054) |
| `0x7000aff704` | `0x70` | 0 | looks up CURRENT_PLAYER under the +`0x68` subtree with `f_70007dbf20` and runs `f_7000a64520` on the hit | body read (batch main-054) |
| `0x7000aff774` | `0x19c` | 0 | snprintfs the CURRENT_PLAYER display_name as `"^c%d^%s"` for the DD_ASSIGN_SELECTED_PLAYER row | body read (batch main-054) |
| `0x7000aff910` | `0x12c` | 0 | reads arena_pitching_rotation for the arena team and writes the ROTATION and BULLPEN data blocks | body read (batch main-054) |
| `0x7000affa3c` | `0x184` | 0 | writes the player1[pitching_position] and pitching_role entries for the arena pitcher picked by a... | body read (batch main-054) |
| `0x7000affbf0` | 0x4 | 1 | dd_PitchingRotation vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | body read (batch main-054) |
| `0x7000affc18` | 0x4 | 0 | dd_PitchingRotation vtable slot 6 thunk to `f_70007df4cc` | body read (batch main-054) |
| `0x7000affc1c` | 0x4 | 0 | dd_PitchingRotation vtable slot 7 thunk to `f_70007df4d0` | body read (batch main-054) |
| `0x7000affc20` | 0xc | 0 | returns this+`0x86c`, the dd_PitchingRotation class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000affc50` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa1e0` | body read (batch main-054) |
| `0x7000affd80` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa248` | body read (batch main-054) |

</details>
<details>
<summary><code>0x7000b00000</code> – <code>0x7000b3ffff</code> · 574 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000b003a8` | `0x108` | 0 | builds a RAID entry: reads UNIVERSAL_PROFILE_VIEW's response and copies its name and description... | body read (batch main-054) |
| `0x7000b004b0` | `0x10` | 0 | tail-calls `f_7000b004c0`, the property writer that declares MOST_PLAYED_HAS_RECORD | body read (batch main-054) |
| `0x7000b004c0` | `0x220` | 1 | declares the most-played history record at +`0x308` (0.15/2.0 float fields) and finishes through f_... | body read (batch main-054) |
| `0x7000b00710` | 0x4 | 1 | ol_ChallengeReview vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | body read (batch main-054) |
| `0x7000b00738` | `0x24` | 0 | slot 6 of ol_ChallengeReview: base `f_70007df4cc` then tail-call `f_7000b0075c`, which reloads Challe... | body read (batch main-054) |
| `0x7000b0075c` | `0x134` | 1 | reads the ChallengeOptions entry's CHALLENGETYPE field (+`0x26` byte) and dispatches on the type value | body read (batch main-054) |
| `0x7000b00918` | `0x3e8` | 0 | emits the challenge review's year-by-year player history rows from UNIVERSAL_PROFILE_VIEW (player... | body read (batch main-054) |
| `0x7000b00d00` | 0xc | 1 | returns this+`0xd99`, the ol_ChallengeReview class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000b00d30` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa388` | body read (batch main-054) |
| `0x7000b00e90` | 0x4 | 1 | ol_ChallengeRequest vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | body read (batch main-054) |
| `0x7000b00e98` | 0x4 | 0 | vtable slot 1 thunk to `f_70007df4cc` (base teardown) in the ChallengeOptions overlay object | body read (batch main-054) |
| `0x7000b00e9c` | 0x4 | 0 | vtable slot 2 thunk to `f_70007df4d0` (base property update) in the ChallengeOptions overlay object | body read (batch main-054) |
| `0x7000b00ea0` | `0xf8` | 0 | loads the ChallengeOptions schema with `f_70018a38a0` and registers each option (enum/int validatio... | body read (batch main-054) |
| `0x7000b01098` | `0x9c` | 0 | builds the ChallengeOptions view pairs at +`0x2b8` and +`0x350`, allocating the row with operator new | body read (batch main-054) |
| `0x7000b01134` | `0x134` | 0 | resolves ChallengeOptions and stores each CHALLENGE_FORCED_OPTIONS entry's type into the forced-o... | body read (batch main-054) |
| `0x7000b012c0` | `0x220` | 1 | iterates the ChallengeOptions vector at +`0xc48` and builds each option, bounds-checked by `f_70008b`... | body read (batch main-054) |
| `0x7000b01500` | `0x10` | 1 | tail-call chain step into `f_7000b01510`, the function that declares the CHALLENGE_OPTION property | body read (batch main-054) |
| `0x7000b01510` | `0x248` | 1 | declares the CHALLENGE_OPTION property block at +`0x480` (float fields at +`0x54`/+`0x64`) and tail-cal... | body read (batch main-054) |
| `0x7000b01758` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa518` | body read (batch main-054) |
| `0x7000b01888` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa580` | body read (batch main-054) |
| `0x7000b019c0` | `0x10` | 0 | tail-call chain step into `f_7000b019d0`, which declares the SELECTED_OPTION_IDX property | body read (batch main-054) |
| `0x7000b019d0` | `0xac` | 1 | declares SELECTED_OPTION_IDX at base +`0x570`: a 16-bit flag at +`0x16` and the name pointer taken fr... | body read (batch main-054) |
| `0x7000b01bc4` | `0x74` | 0 | loads the SEARCH_FILTER block (`x0`+0x8) and writes its page index through `f_7000a14360` | body read (batch main-054) |
| `0x7000b01ce0` | `0x1dc` | 0 | rebuilds the FilteringOverlay's category_filters and search_filters tables from the GLOBAL_SEARCH... | body read (batch main-054) |
| `0x7000b01ebc` | `0xf4` | 1 | turns a search_filter index in `x4` into its filter descriptor, bounds-checked by `f_70008bf240` | body read (batch main-054) |
| `0x7000b02114` | 0xc | 0 | returns this+`0xc00`, the FilteringOverlay class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000b02144` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa698` | body read (batch main-054) |
| `0x7000b02274` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa700` | body read (batch main-054) |
| `0x7000b0280c` | `0x18` | 0 | triggers the position_player_duty action and returns 0 | body read (batch 090) |
| `0x7000b02824` | `0xcc` | 0 | builds command `0x5c85` and dispatches position_player_duty | body read (batch 090) |
| `0x7000b028f0` | `0x10` | 0 | tail-call chain step into `f_7000b02900`, which declares the SELECTED_MENU_INDEX property | body read (batch main-054) |
| `0x7000b02900` | `0x238` | 1 | declares the menu-state block at +`0x680` (SELECTED_MENU_INDEX, FACESCAN_ACTIVE, MUGSHOT_OPTIONS, H... | body read (batch main-054) |
| `0x7000b02b38` | `0x48` | 0 | starts SaveUserInventory when the +`0xf38` object is ready | body read (batch 090) |
| `0x7000b02b80` | `0x2a0` | 0 | walks mission_ids and emits a formatted progress row per mission, including the is_complete flag | body read (batch main-054) |
| `0x7000b02e90` | `0x2c` | 0 | BpCustomize slot 6: runs base `f_70007df4cc` and `f_7000b02ebc`, then clears the byte at +`0xf8` | body read (batch main-054) |
| `0x7000b03180` | 0xc | 0 | returns this+`0x824`, the BpCustomize class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000b031b0` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa8e8` | body read (batch main-054) |
| `0x7000b032e0` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa950` | body read (batch main-054) |
| `0x7000b03790` | `0x1c` | 0 | logs the free-player list size via `f_70008c97e0` | body read (batch 090) |
| `0x7000b037cc` | `0x84` | 0 | reads ARENA_PANELS, compares the mode id against `0xea61` and checks DiamondDynasty/item_exclusive... | body read (batch main-054) |
| `0x7000b0389c` | `0x3c` | 0 | releases the ARENA_PANELS panel held at +`0xa0` through `f_70015411f0` and clears the field | body read (batch main-054) |
| `0x7000b038f0` | `0x20` | 0 | clears the DiamondDynasty field +`0x268` | body read (batch 090) |
| `0x7000b03918` | `0x68` | 0 | posts an ARENA_NOTIF of the requested type to the notification list, resolving the type through f... | body read (batch main-054) |
| `0x7000b03980` | `0x170` | 0 | fills the P_DATA program's reward and item rows, reading the program id at +`0x1b8` | body read (batch main-054) |
| `0x7000b03af0` | `0x10` | 0 | tail-call chain step into `f_7000b03b00`, which declares the OP_PLAYER_TOTAL_CARDS property | body read (batch main-054) |
| `0x7000b03b00` | `0x374` | 1 | declares the opponent-team property block at +`0x9b0` (OP_TEAM_LOGO/NAME/RATING/RANK/AVG/ERA) and t... | body read (batch main-054) |
| `0x7000b03f04` | `0x70` | 1 | dd_NavDiamondDynasty slot 0: sets the vtable at +`0xab0`, frees the +`0x98` sub-object, then construc... | body read (batch main-054) |
| `0x7000b03f98` | `0x4d0` | 0 | builds the DD nav badge rows: BADGE%d/BEST%d labels and the 2500+ text from the DD profile; slot 8 | body read (batch main-054) |
| `0x7000b04468` | `0x10c` | 1 | dd_NavDiamondDynasty slot 6: reloads the PopupTab widget and resolves its DD data with `f_70009062fc` | body read (batch main-054) |
| `0x7000b045c0` | `0x34` | 0 | returns the dd_NavDiamondDynasty or dd_NavDiamondDynasty_BETA name string depending on one bit fr... | body read (batch main-054) |
| `0x7000b04618` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aab38` | body read (batch main-054) |
| `0x7000b04748` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aaba0` | body read (batch main-054) |
| `0x7000b04bc8` | `0x38` | 0 | rebuilds DYNAMIC_PANELS from the items list | body read (batch 090) |
| `0x7000b04c00` | `0x110` | 0 | lists the RECENT items as CARD%d rows, pulling each item through `f_7000a659c0` and `f_7000a65a70` | body read (batch main-054) |
| `0x7000b04efc` | 0x4 | 1 | dd_Home vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | body read (batch main-054) |
| `0x7000b04f00` | `0x24` | 0 | deleting destructor: calls `f_7000b04efc` then frees | body read (batch 091) |
| `0x7000b04f24` | `0x18` | 0 | dd_Home slot 6: calls `f_70007df4cc` and `f_70008e0510` then tail-calls the DiamondDynasty resolver f... | body read (batch main-054) |
| `0x7000b04f3c` | 0x4 | 0 | dd_Home vtable slot 7 thunk to `f_70007df4d0` | body read (batch main-054) |
| `0x7000b04f80` | `0x160` | 1 | builds the DYNAMIC_PANELS tile grid, naming each cell CARD_%d_%d from the Tiles item list | body read (batch main-054) |
| `0x7000b050e0` | `0xf8` | 1 | loads the RECENT items under the +`0x176` subtree and writes each as a CARD%d row | body read (batch main-054) |
| `0x7000b051d8` | 0xc | 0 | returns this+`0xf74`, the dd_Home class-name string for vtable slot 4 | body read (batch main-054) |
| `0x7000b05208` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aacb0` | body read (batch main-054) |
| `0x7000b05338` | 0x4 | 0 | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aad18` | body read (batch main-054) |
| `0x7000b057c0` | `0x8a0` | 0 | parses the DD response's mode/data blocks (SINGLE_PLAYER vs MULTIPLAYER) and fills the upcoming_r... | body read (batch main-054) |
| `0x7000b06060` | `0x20` | 0 | clears the int at +`0x268` on the DiamondDynasty global | body read (batch 091) |
| `0x7000b06080` | `0x1d4` | 0 | parses the string option with strlen and memmove, tail `f_7000b06254` | body read (batch 091) |
| `0x7000b0627c` | `0x48` | 0 | returns 0 if `x3` is null; otherwise fetches the DiamondDynasty object and hands the SINGLE_PLAYER... | body read (batch main-055) |
| `0x7000b062c4` | `0xbc` | 0 | same guarded label registration for the multiplayer reward row: bails on a null `x3`, then feeds f_... | body read (batch main-055) |
| `0x7000b06380` | `0x140` | 0 | builds the CARD%d pack-preview text with sprintf and reads the only_packs, preview, rewards and c... | body read (batch main-055) |
| `0x7000b064c0` | `0x220` | 0 | parses the season info block: reads ratings, rewards and rating_coop and builds the cooperative r... | body read (batch main-055) |
| `0x7000b066f0` | `0x1cc` | 1 | slot 335 UI binder: writes the layout fields at +`0xbf0` of the object (floats and pointers) and ta... | body read (batch main-055) |
| `0x7000b068f0` | `0x24` | 0 | deleting destructor: calls `f_7000b068ec` then frees | body read (batch 091) |
| `0x7000b06974` | `0x64` | 0 | binds the Achievement_WS_L list row: copies the item id from +0x0, loads the label at +`0xf0` and c... | body read (batch main-055) |
| `0x7000b069d8` | `0x244` | 1 | fills a mode card from the node at `x1`+`0x112`: reads updated, name, mode_name and percent_complete,... | body read (batch main-055) |
| `0x7000b06c1c` | 0xc | 1 | name accessor for the dd_Play action: returns `x0` advanced by `0x897`, the pointer to that label | body read (batch main-055) |
| `0x7000b0938c` | `0x13c` | 1 | copy-constructs a string vector into `x0` using memmove | body read (batch 091) |
| `0x7000b094c8` | `0x14` | 2 | throws the vector length_error for the container at +`0x4c0` through `f_700000e650`, then tail-calls... | body read (batch main-055) |
| `0x7000b094dc` | `0x48` | 1 | looks up the P_OVERVIEW node and hands it to `f_7000b09eb0`, which builds the CARD_%d_%d list | body read (batch main-055) |
| `0x7000b09524` | `0x48` | 0 | looks up the DATA_PROG node and hands it to `f_7000b0a0c0`, which resolves the final_reward cards | body read (batch main-055) |
| `0x7000b0956c` | `0x48` | 0 | looks up the P_STATS node and hands it to `f_7000b0a230`, which resolves the next_reward stat cards | body read (batch main-055) |
| `0x7000b095b4` | `0x48` | 0 | looks up the P_PXP node and hands it to `f_7000b09ff0`, which builds the PXP card rows | body read (batch main-055) |
| `0x7000b0963c` | `0xc0` | 0 | reads the programs array out of the P_STATS node and walks each program entry, 26 ops elided | body read (batch main-055) |
| `0x7000b096fc` | `0x60` | 0 | guarded registration of the P_OVERVIEW row: returns 0 on a null `x3`, else calls `f_7000b09eb0` with... | body read (batch main-055) |
| `0x7000b0975c` | `0x48` | 0 | guarded registration of the LASTFIVE row: returns 0 on a null `x3`, else passes the label at `x2`+0xb... | body read (batch main-055) |
| `0x7000b097a4` | `0x98` | 0 | applies the position and level filters to the PXP card list: compares filter_position and filter_... | body read (batch main-055) |
| `0x7000b0983c` | `0x48` | 0 | guarded registration of the DATA_PROG row: returns 0 on a null `x3`, else registers the label at `x2`... | body read (batch main-055) |
| `0x7000b09884` | `0x48` | 0 | guarded registration of the P_STATS row: returns 0 on a null `x3`, else registers the label at `x2`+0... | body read (batch main-055) |
| `0x7000b098cc` | `0x40` | 0 | guarded registration of the DASHBOARD row, without the DiamondDynasty lookup: null-check `x3`, then... | body read (batch main-055) |
| `0x7000b0990c` | `0x44` | 0 | accumulates the float at +`0x9c`, stores 0 back and, when the sum exceeded 8.0, calls `f_7000a8e648`... | body read (batch main-055) |
| `0x7000b09960` | `0x238` | 1 | slot 336 UI binder: writes the layout constants around +`0xda0` and tail-calls `f_7000df0950` with th... | body read (batch main-055) |
| `0x7000b09c2c` | `0x24` | 0 | deleting destructor: calls `f_7000b09bd0` then frees | body read (batch 091) |
| `0x7000b09c80` | `0x230` | 0 | slot 8 binder for the online stats page: reads the row id, then builds the PXPCARD%d, STATCARD%d,... | body read (batch main-055) |
| `0x7000b09eb0` | `0x140` | 2 | walks the programs list and fills each program item under the CARD_%d_%d names, 50 ops elided | body read (batch main-055) |
| `0x7000b09ff0` | `0xd0` | 2 | reads the cards node at `x1`+`0x89e` and builds the PXPCARD%d entries, 26 ops elided | body read (batch main-055) |
| `0x7000b0a0c0` | `0x170` | 1 | picks final_reward and next_reward out of the programs list and names the resulting cards CARD%d;... | body read (batch main-055) |
| `0x7000b0a230` | `0x11c` | 1 | reads the rewards list, takes next_reward and builds STATCARD%d entries for the stats page | body read (batch main-055) |
| `0x7000b0a34c` | 0xc | 0 | name accessor for the progress page: returns `x0` advanced by `0xf41`, the pointer to dd_Progress | body read (batch main-055) |
| `0x7000b0ade0` | `0x40c` | 0 | loads DD_BUILD_INVENTORY, enumerates its items as CARD%d and reads the PLAYER_UPDATES info block;... | body read (batch main-055) |
| `0x7000b0b1ec` | `0x110` | 0 | walks the team items across DD_TEAM_ITEMS, DD_AUDIO and DD_BUILD_INVENTORY for the audio_view inv... | body read (batch main-055) |
| `0x7000b0b2fc` | `0x1b4` | 0 | filters the Stadium Sounds and Home Run Call unlockables by filter_type and filter_series, testin... | body read (batch main-055) |
| `0x7000b0b4b0` | `0x100` | 0 | reads the card_data node at `x1`+`0xda8`, adds an items/item entry and names it CARD%d; 36 ops elided | body read (batch main-055) |
| `0x7000b0b5b0` | `0x280` | 0 | walks PLAYER_UPDATES info impacteds and rewrites each affected entry super_charges under the CARD... | body read (batch main-055) |
| `0x7000b0b840` | `0x1e8` | 1 | slot 337 UI binder: writes the layout fields around +`0xef0` and tail-calls `f_7000df0950` for the AW... | body read (batch main-055) |
| `0x7000b0ba70` | `0x24` | 0 | deleting destructor: calls `f_7000b0ba6c` then frees | body read (batch 091) |
| `0x7000b0bb3c` | 0xc | 0 | name accessor for the build page: returns `x0` advanced by `0xb28`, the pointer to dd_Build | body read (batch main-055) |
| `0x7000b0c11c` | `0x74` | 0 | when `x3` is set, reads the collection_groups array and registers the DATA_CGS label; 35 lines, 3 t... | body read (batch main-055) |
| `0x7000b0c380` | `0x24` | 0 | deleting destructor: calls `f_7000b0c37c` then frees | body read (batch 091) |
| `0x7000b0c40c` | 0xc | 0 | name accessor for the collect page: returns `x0` advanced by `0xabd`, the pointer to dd_Collect | body read (batch main-055) |
| `0x7000b0ca00` | `0x308` | 1 | slot 339 UI binder at +`0x2b0`: wires up the colour picker and audio page widgets (picker colour, c... | body read (batch main-055) |
| `0x7000b0cd6c` | `0x3bc` | 0 | validates the create-team name entry: atoi on the argument, reports Error and filters invalid cha... | body read (batch main-055) |
| `0x7000b0d128` | `0xe8` | 0 | atoi-parses option string, drives `f_7000b0d210` SatValHorizontalSelector | body read (batch 091) |
| `0x7000b0d210` | `0x318` | 1 | builds the colour-wheel selectors (hue vertical, hue, sat/val horizontal and vertical) when the b... | body read (batch main-055) |
| `0x7000b0d528` | `0x44` | 0 | atoi-parses the option and checks (value/2) equals 6 | body read (batch 091) |
| `0x7000b0d658` | `0x184` | 0 | compares an input key with strcmp and reads team.vcount and location.vcount from the ARENA_AUDIO_... | body read (batch main-055) |
| `0x7000b0d7dc` | `0x128` | 0 | resolves the team[%d].index/name and location[%d].index/name entries, indexing the table at +`0x1d`... | body read (batch main-055) |
| `0x7000b0d904` | `0x180` | 0 | audio preview: dispatches through vtable slot `0x40` and, on failure, reports that audio cannot be... | body read (batch main-055) |
| `0x7000b0da84` | `0x4c` | 0 | resets both locations through `f_70008cb178` (location[%d].name) | body read (batch 091) |
| `0x7000b0dad0` | `0xdf8` | 0 | large arena-audio rebuild of the team and location lists (934 lines) that also logs the invalid M... | body read (batch main-055) |
| `0x7000b0ea18` | `0x48` | 0 | atoi-parses option, applies accent colour via `f_7000b12164` | body read (batch 091) |
| `0x7000b0ea60` | `0x39c` | 0 | handles the team-edit dialog result: strcmp against confirm, then writes the three bytes at +`0xb7`... | body read (batch main-055) |
| `0x7000b0edfc` | `0xac` | 0 | formats the Color%d widget name from the picker index at +`0x200` and the colour byte at +`0x219`, th... | body read (batch main-055) |
| `0x7000b0eea8` | `0xec` | 0 | applies the Color%d command: atoi on the argument and adds the result to the value at +`0x210`, the... | body read (batch main-055) |
| `0x7000b0ef94` | `0xc0` | 0 | applies the Team%d command: atoi on the argument and adds it to the value at +`0x214`, warning when... | body read (batch main-055) |
| `0x7000b0f054` | `0x7c` | 0 | atoi delta added into byte +`0x218`, builds MLBColor%d%d | body read (batch 091) |
| `0x7000b0f0d0` | `0x2e0` | 0 | ASTC codec helper reached from the team-name verify path: formats the DD_CreateTeamNamesVerifyFai... | body read (batch main-055) |
| `0x7000b0f3b0` | `0xd8` | 1 | reads psnMatchEventId out of the object at +`0x408`, validates it through three PS4/PSN helpers and... | body read (batch main-055) |
| `0x7000b0f488` | `0x21c` | 0 | parses the team identity: name, abbreviation, location and the primary/secondary hue, saturation... | body read (batch main-055) |
| `0x7000b0f6b0` | `0x1e0` | 0 | applies team-edit data into the arena team record: arena_team_id plus the name, abbreviation, loc... | body read (batch main-055) |
| `0x7000b0f890` | `0x27c` | 0 | rebuilds the teams and locations totals for ARENA_AUDIO_TEAMS and ARENA_AUDIO_LOCATIONS; 116 ops... | body read (batch main-055) |
| `0x7000b0fefc` | `0x24` | 0 | deleting destructor: calls `f_7000b0fc50` then frees | body read (batch 091) |
| `0x7000b0ff20` | `0x640` | 0 | team-edit page slot 8 builder: fills the Team Color 1/2 rows and the SELECT COMM. NAME and LOCATI... | body read (batch main-055) |
| `0x7000b10560` | `0x790` | 0 | colour-wheel page slot 6: creates the hue vertical, sat/val horizontal and vertical selector widg... | body read (batch main-055) |
| `0x7000b10cf0` | `0x470` | 1 | creates the HueTexture and SatValTexture images named m_pTeamColorTex[%d] and stores them in the... | body read (batch main-055) |
| `0x7000b11450` | `0x170` | 1 | sanitises input string, builds FavoriteColorSpriteUE_%d via `f_7000b115c0` | body read (batch 091) |
| `0x7000b115c0` | `0xd0` | 2 | formats FavoriteColorSpriteUE_%d with snprintf and passes it to the sprite helpers `f_700088e520` a... | body read (batch main-055) |
| `0x7000b11690` | `0x860` | 2 | rebuilds the ARENA_AUDIO_TEAMS and ARENA_AUDIO_LOCATIONS name arrays with memmove into the screen... | body read (batch main-055) |
| `0x7000b12000` | `0x164` | 1 | formats the MLBColor%d%d texture name and warns when the MLB colour league lookup fails; 64 ops e... | body read (batch main-055) |
| `0x7000b12164` | `0x100` | 1 | returns the help text for colour slot `x1`: a switch over 8 slots picks the main, first accent or s... | body read (batch main-055) |
| `0x7000b12264` | 0xc | 0 | name accessor for the team-edit page: returns `x0` advanced by `0xa32`, the pointer to dd_EditTeam | body read (batch main-055) |
| `0x7000b12860` | `0x1b8` | 1 | slot 340 UI binder: writes the layout constants around +`0x3c0` and tail-calls `f_7000df0950` for the... | body read (batch main-055) |
| `0x7000b12a98` | `0x2a4` | 0 | converts string argument with strlen and memmove into lineup data | body read (batch 091) |
| `0x7000b12d70` | `0x24` | 0 | deleting destructor: calls `f_7000b12d6c` then frees | body read (batch 091) |
| `0x7000b12e28` | 0xc | 0 | name accessor for the events page: returns `x0` advanced by `0x1c2`, the pointer to dd_Events | body read (batch main-055) |
| `0x7000b12fa0` | `0x314` | 1 | slot 341 lineup-tab binder at +`0x670`: wires the active wild card, current tab, slot colour name,... | body read (batch main-055) |
| `0x7000b132b4` | `0xe0` | 0 | reads a 16-bit index with `f_70008bb110` and indexes the arena_cards list of DD_MS_DATA to set up t... | body read (batch main-055) |
| `0x7000b133e4` | `0x58` | 0 | when +`0x274` >= 1 opens the PlayerCard panel | body read (batch 091) |
| `0x7000b1343c` | `0xd4` | 0 | maps the RIGHT and DOWN navigation strings with strcasecmp and applies the resulting selection ch... | body read (batch main-055) |
| `0x7000b13510` | `0xb0` | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| `0x7000b135c0` | `0xc0` | 0 | resolves SELL_CARD and stores the selected position into the DD_LINEUP_DATA player entry at +`0xb8`... | body read (batch main-055) |
| `0x7000b136d0` | `0x5c` | 0 | validates positions through `f_7000b179f8` all_positions, reads +`0xc8` | body read (batch 091) |
| `0x7000b1372c` | `0x94` | 0 | reads and writes the filter_pos_name option inside DD_MS_FILTER and warns when the named option c... | body read (batch main-055) |
| `0x7000b137c0` | `0x350` | 0 | loads the LINEUPS table and sorts the lineup entries by position into starters, bench and relief;... | body read (batch main-055) |
| `0x7000b13b10` | `0x9c` | 0 | applies the DD_MS_FILTER position filter: resolves the filter_pos_name option and pushes it into... | body read (batch main-056) |
| `0x7000b13bcc` | `0x148` | 0 | starts the SELL_CARD flow: queries the DiamondDynasty manager for DD_LINEUP_DATA and the position... | body read (batch main-056) |
| `0x7000b13d14` | `0x1a0` | 0 | when +`0xb4` == 1, rebuilds the DD_LINEUP_DATA entry and refreshes the position field | body read (batch main-056) |
| `0x7000b13eb4` | `0x100` | 0 | when +`0xbc` == 1 and +`0xc4` == 1, writes the refreshed value into the +`0xc0` field of the DD_LINEUP_... | body read (batch main-056) |
| `0x7000b13fb4` | `0x84` | 0 | resets the PLAYER_FILTER ary_moment and CATEGORY_FILTER selections to index 0 | body read (batch main-056) |
| `0x7000b14038` | `0x150` | 0 | parses the FILT_TYPE / FILT_POS / FILT_ROLE filter arguments (atoi on the value) and applies them... | body read (batch main-056) |
| `0x7000b14188` | `0xac` | 0 | sets the +`0x278` byte flag and applies the OVR_LIMIT / VALUE team filter | body read (batch main-056) |
| `0x7000b1424c` | `0x94` | 0 | formats the ACTIVE_WILD_CARD%d key with sprintf and reads the WILD_SWAP_ID value for the active w... | body read (batch main-056) |
| `0x7000b142e0` | `0x44` | 0 | resets the roster at +`0x290` and calls LoadRosterFileFromDisk | body read (batch 091) |
| `0x7000b14324` | `0x5c` | 0 | writes the mini_run_id field (6-byte length) from the +`0xfac` field of the DD data object at `x0` | body read (batch main-056) |
| `0x7000b14380` | `0x448` | 0 | captain-mode setup for the player filter: reads roster_player_id and pushes CAPTAIN_MODE and FILT... | body read (batch main-056) |
| `0x7000b147c8` | `0x118` | 0 | reads the player_filters/search_filter entry and mirrors it into the PLAYER_FILTER and CATEGORY_F... | body read (batch main-056) |
| `0x7000b148e0` | `0x1a0` | 0 | formats the ARENACARD%d key against DD_MS_DATA and reads squad_type / mini_run_id from it | body read (batch main-056) |
| `0x7000b14a80` | `0xa00` | 0 | large arena lineup builder: resolves arena_team_id and squad_type and writes the DD_LINEUP_FILTER... | body read (batch main-056) |
| `0x7000b15480` | `0xd0` | 0 | writes the mini_squad_id / mini_run_id slot and, when the resolved squad type is 6, fills RARITY_... | body read (batch main-056) |
| `0x7000b15550` | `0x12c` | 0 | applies a slot_from to slot_to mini-squad change of type1 through `f_7000a14c98` | body read (batch main-056) |
| `0x7000b1567c` | `0x198` | 0 | assigns item_mlb_player_id to a slot of the team/squad resolved from arena_team_id and mini_squad_id | body read (batch main-056) |
| `0x7000b15814` | `0xf4` | 0 | moves a mini-squad player from slot_from to slot_to when the resolved squad type is 6 | body read (batch main-056) |
| `0x7000b15908` | `0x13c` | 0 | reads the CAPTINFO captains entry and sets the is_pitcher (CaptPitcher) flag for the squad | body read (batch main-056) |
| `0x7000b15a44` | `0x14c` | 0 | writes CAPTAIN_MODE and REPLACEMENT onto the CAPTCARD using item_mlb_player_id | body read (batch main-056) |
| `0x7000b15b90` | `0x310` | 0 | restores the ORIGINAL roster_player_id / item_id and resets FILT_POS, FILT_PAGE and FILT_TYPE in... | body read (batch main-056) |
| `0x7000b15ea0` | `0x368` | 0 | captain-mode filter setup for the raid team: reads raid_team_id and pushes CAPTAIN_MODE and FILT_... | body read (batch main-056) |
| `0x7000b16208` | `0x118` | 0 | raid-team copy of the player_filters/search_filter reader that mirrors the entry into PLAYER_FILT... | body read (batch main-056) |
| `0x7000b16320` | `0xb0` | 0 | formats the ARENACARD%d key for DD_MS_DATA from the raid_team_id entry | body read (batch main-056) |
| `0x7000b163d0` | `0x7c0` | 0 | raid-team lineup builder: fills DD_LINEUP_FILTER and DD_LINEUP_DATA for the current player's raid... | body read (batch main-056) |
| `0x7000b16b90` | `0xe4` | 0 | applies a slot_from to slot_to raid-team lineup change of type1 / type2 through `f_7000a14c98` | body read (batch main-056) |
| `0x7000b16c74` | `0x110` | 0 | places item_mlb_player_id into a raid-team slot of the given type and refreshes PLAYER_FILTER | body read (batch main-056) |
| `0x7000b16d84` | `0xac` | 0 | moves a raid-team player from slot_from to slot_to | body read (batch main-056) |
| `0x7000b16e30` | `0xac` | 0 | sets the raid team's captain-pitcher flag (CaptPitcher / is_pitcher) from the CAPTINFO entry | body read (batch main-056) |
| `0x7000b16edc` | `0xb0` | 0 | writes the CAPTCARD item_mlb_player_id for the raid team's captain card | body read (batch main-056) |
| `0x7000b17098` | `0x24` | 0 | deleting destructor: calls `f_7000b17014` then frees | body read (batch 091) |
| `0x7000b1738c` | `0x518` | 1 | dd_MySquad lineup screen builder: fills the LINEUPS tab rows with STATS.OVR and ARENACARD labels | body read (batch main-056) |
| `0x7000b178a4` | `0x154` | 2 | position test for a DD_LINEUP_DATA entry: needs +`0xb8` == 2 and +`0xc8` <= 3, then calls `f_7000b18040` | body read (batch main-056) |
| `0x7000b179f8` | `0x304` | 2 | enumerates all positions of the DD_LINEUP_DATA lineup (when +`0xc8` == 1) and tests each against SE... | body read (batch main-056) |
| `0x7000b17cfc` | `0x154` | 1 | maps the PLAYER_FILTER position selection to an index using the 0,1,3,4,5,6,7,8,9,10 position list | body read (batch main-056) |
| `0x7000b17e50` | `0x1f0` | 1 | formats a PLAYER_FILTER position label with snprintf, then tail-calls the position test `f_7000b18040` | body read (batch main-056) |
| `0x7000b18040` | `0x108` | 3 | checks an entry's position and role fields and reports whether it matches SELL_CARD | body read (batch main-056) |
| `0x7000b18148` | 0xc | 0 | returns the dd_MySquad class-name pointer at +`0xf94` (vtable slot 4) | body read (batch main-056) |
| `0x7000b18178` | 0x4 | 0 | deleting-destructor thunk: 4 bytes that tail-call free on the object in `x0` | body read (batch main-056) |
| `0x7000b182a8` | 0x4 | 0 | deleting-destructor thunk for the basic_string vtable: tail-calls free | body read (batch main-056) |
| `0x7000b182ac` | `0x248` | 0 | basic_string assign slot: takes strlen and memmoves into the +`0x10` buffer under the +`0x18` capacit... | body read (batch main-056) |
| `0x7000b184f4` | `0x160` | 1 | basic_string slot 3 (insert/replace): strlen plus memmove into the +`0x18`-sized buffer | body read (batch main-056) |
| `0x7000b18654` | 0x8 | 1 | basic_string size getter: returns the length field at +`0x18` | body read (batch main-056) |
| `0x7000b1865c` | 0x8 | 0 | returns the constant 2 (basic_string type tag for this vtable) | body read (batch main-056) |
| `0x7000b18730` | `0x10` | 0 | thunk that tail-calls the TAB_LINEUP_SELECT lineup-tab UI builder `f_7000b18740` | body read (batch main-056) |
| `0x7000b18740` | `0x258` | 1 | builds the lineup-tab UI: writes SLOT_COLORNAME and TAB_ACTIVE_COLOR onto the CARD widget for the... | body read (batch main-056) |
| `0x7000b18998` | `0xe0` | 0 | reads the arena_cards / arena_card entry from DD_MS_DATA and marks it SELL_CARD | body read (batch main-056) |
| `0x7000b18ac8` | `0x58` | 0 | when +`0x104` >= 1 opens the PlayerCard panel | body read (batch 091) |
| `0x7000b18b20` | `0xd0` | 0 | parses the RIGHT / DOWN navigation argument with strcasecmp and returns the resolved direction | body read (batch main-056) |
| `0x7000b18bf0` | `0xb0` | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| `0x7000b18ca0` | `0xbc` | 0 | marks the DiamondDynasty lineup entry SELL_CARD after resolving the filter_pos_name position, sto... | body read (batch main-056) |
| `0x7000b18dac` | `0x64` | 0 | validates positions through `f_7000b1a558` all_positions, reads +`0xc8` | body read (batch 091) |
| `0x7000b18e10` | `0x350` | 0 | maps the lineup page at +`0xc8` to a LINEUPS section (starters, bench, relief) and returns the posi... | body read (batch main-056) |
| `0x7000b19180` | `0x164` | 0 | builds a DD_LINEUP_DATA / SELL_CARD entry starting from the passed struct's +`0x26` field and retur... | body read (batch main-056) |
| `0x7000b192e4` | `0x1a0` | 0 | event-squad copy of the +`0xb4` == 1 branch that rebuilds the DD_LINEUP_DATA entry | body read (batch main-056) |
| `0x7000b19484` | `0x100` | 0 | event-squad copy of the +`0xbc`/+`0xc4` branch that writes the +`0xc0` field of the DD_LINEUP_DATA object | body read (batch main-056) |
| `0x7000b19584` | `0xac` | 0 | sets the +`0x108` flag on the event squad and applies the OVR_LIMIT / VALUE filter | body read (batch main-056) |
| `0x7000b19650` | `0x3d0` | 0 | builds the DD_MS_FILTER record from squad_type and the ARENACARD%d entry when the +`0x108` flag is set | body read (batch main-056) |
| `0x7000b19a20` | `0x110` | 0 | applies the singles_criteria rules (singles_player_ovr_min, singles_team_max) to the arena card | body read (batch main-056) |
| `0x7000b19b30` | `0x158` | 0 | arena_team_id lineup filter setup gated on the +`0x108` flag, writing DD_LINEUP_FILTER | body read (batch main-056) |
| `0x7000b19c88` | `0xf0` | 0 | applies an arena_team_id slot change, choosing type 2 or 4 from the +`0x108` flag | body read (batch main-056) |
| `0x7000b19d78` | `0xc8` | 0 | writes item_mlb_player_id into an arena_team_id slot, with type 2 or 4 selected by the +`0x108` flag | body read (batch main-056) |
| `0x7000b19e40` | `0xb8` | 0 | moves an arena_team_id lineup player from slot_from to slot_to | body read (batch main-056) |
| `0x7000b19fe0` | `0x24` | 0 | deleting destructor: calls `f_7000b19f5c` then frees | body read (batch 091) |
| `0x7000b1a004` | `0x11c` | 0 | dd_EventSquad slot 6 initialiser: zeroes +`0xa8`, writes the -1 mask at +`0x100` and registers via f_... | body read (batch main-056) |
| `0x7000b1a120` | `0x38` | 0 | dd_EventSquad slot 7 reset: zeroes +`0xa8` and fills +`0xb4`/+`0xbc`/+`0xc4` with `0xfffffffe` sentinels | body read (batch main-056) |
| `0x7000b1a158` | `0x2ac` | 0 | dd_EventSquad slot 8 refresh: resolves the ARENACARD%d row and colours it with the ^c52^ / ^c2^ m... | body read (batch main-056) |
| `0x7000b1a404` | `0x154` | 2 | position test for the event-squad lineup (+`0xb8`/+`0xc8`) that resolves the filter_pos_name position | body read (batch main-056) |
| `0x7000b1a558` | `0x304` | 2 | enumerates all_positions of the event-squad lineup and tests each against SELL_CARD | body read (batch main-056) |
| `0x7000b1a85c` | `0x108` | 2 | reads the DD_MS_FILTER filter_pos_name option and reports whether the position matched | body read (batch main-056) |
| `0x7000b1a964` | 0xc | 0 | returns the dd_EventSquad class-name pointer at +`0x7b6` (vtable slot 4) | body read (batch main-056) |
| `0x7000b1a994` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021ac300`: tail-calls free | body read (batch main-056) |
| `0x7000b1aac4` | 0x4 | 0 | deleting-destructor thunk for the basic_string vtable `0x70021ac368`: tail-calls free | body read (batch main-056) |
| `0x7000b1aac8` | `0x248` | 0 | basic_string assign slot for the dd_EventSquad string: strlen and memmove under the +`0x18` capacit... | body read (batch main-056) |
| `0x7000b1ad10` | `0x160` | 1 | basic_string slot 3 insert/replace for the dd_EventSquad string: strlen plus memmove | body read (batch main-056) |
| `0x7000b1ae70` | 0x8 | 1 | basic_string size getter returning the +`0x18` length | body read (batch main-056) |
| `0x7000b1ae78` | 0x8 | 0 | returns the constant 2 as the basic_string type tag | body read (batch main-056) |
| `0x7000b1af44` | `0xa8` | 0 | reads the arena_achievements achievement_catagory value and stores it as ACHIEVEMENT_CATAGORY | body read (batch main-056) |
| `0x7000b1afec` | `0x114` | 0 | atoi's the achievement category argument and copies it into the ACHIEVEMENTS list entry | body read (batch main-056) |
| `0x7000b1b130` | 0x4 | 1 | dd_Achievements slot 0 destructor thunk that tail-calls `f_70007e10f0` | body read (batch main-056) |
| `0x7000b1b134` | `0x24` | 0 | deleting destructor: calls `f_7000b1b130` then frees | body read (batch 091) |
| `0x7000b1b160` | 0xc | 0 | returns the dd_Achievements class-name pointer at +`0xfbb` (vtable slot 4) | body read (batch main-056) |
| `0x7000b1b190` | 0x4 | 0 | deleting-destructor thunk for the basic_string vtable `0x70021ac498`: tail-calls free | body read (batch main-056) |
| `0x7000b1b194` | `0x248` | 0 | basic_string assign slot for the achievement string: strlen and memmove under the +`0x18` capacity... | body read (batch main-056) |
| `0x7000b1b3dc` | `0x160` | 1 | basic_string slot 3 insert/replace for the achievement string: strlen plus memmove | body read (batch main-056) |
| `0x7000b1b53c` | 0x8 | 1 | basic_string size getter returning the +`0x18` length | body read (batch main-056) |
| `0x7000b1b544` | 0x8 | 0 | returns the constant 2 as the basic_string type tag | body read (batch main-056) |
| `0x7000b1b610` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021ac510`: tail-calls free | body read (batch main-056) |
| `0x7000b1b740` | `0x10` | 0 | thunk that tail-calls the HAS_RECORDS profile row builder `f_7000b1b750` | body read (batch main-056) |
| `0x7000b1b750` | `0x22c` | 1 | builds the profile row: binds PROFILE, PLAYER and STASH_NAME fields and the HAS_RECORDS flag on t... | body read (batch main-056) |
| `0x7000b1b97c` | `0x220` | 0 | sets up arena matchup list paging: reads page, per_page and list and the Stick_Left selection fro... | body read (batch main-056) |
| `0x7000b1bb9c` | `0x60` | 0 | reads the current_row and stores its ref_id into the row selection | body read (batch main-056) |
| `0x7000b1bbfc` | `0x94` | 0 | reads the MatchupList total_pages value into the paging state | body read (batch main-056) |
| `0x7000b1bc9c` | `0x9c` | 0 | steps the +`0xb0` page index down by one and re-reads MatchupList total_pages | body read (batch main-056) |
| `0x7000b1bd38` | `0x64` | 0 | reads current_row / ref_id and compares the row value through `f_70008dc780` | body read (batch main-056) |
| `0x7000b1bd9c` | `0x90` | 0 | reads current_row's team_id and feeds it to the team lookup `f_7000ab0188` / `f_7000ab1504` | body read (batch main-056) |
| `0x7000b1bea8` | `0x28` | 0 | deleting destructor: calls `f_7000b1be70` then frees | body read (batch 091) |
| `0x7000b1bed0` | `0x160` | 0 | dd_MatchupRating slot 6: walks the table at +`0x6c0` (count at +`0x38`) and builds the rating rows | body read (batch main-056) |
| `0x7000b1c030` | `0x50` | 0 | dd_MatchupRating slot 7: destroys the +`0xa0` member and clears the list head at +0x8 | body read (batch main-056) |
| `0x7000b1c080` | `0x308` | 0 | dd_MatchupRating slot 8 refresh: iterates the MatchupList items (`x2` = 4) and resolves current_row | body read (batch main-056) |
| `0x7000b1c388` | 0xc | 0 | returns the dd_MatchupRating class-name pointer at +`0xa97` (vtable slot 4) | body read (batch main-056) |
| `0x7000b1c3b8` | 0x4 | 0 | deleting-destructor thunk for the basic_string vtable `0x70021ac688`: tail-calls free | body read (batch main-056) |
| `0x7000b1c3bc` | `0x248` | 0 | basic_string assign slot for the matchup string: strlen and memmove under the +`0x18` capacity check | body read (batch main-056) |
| `0x7000b1c604` | `0x160` | 1 | basic_string slot 3 insert/replace for the matchup string: strlen plus memmove | body read (batch main-056) |
| `0x7000b1c764` | 0x8 | 1 | basic_string size getter returning the +`0x18` length | body read (batch main-056) |
| `0x7000b1c76c` | 0x8 | 0 | returns the constant 2 as the basic_string type tag | body read (batch main-056) |
| `0x7000b1c838` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021ac700`: tail-calls free | body read (batch main-056) |
| `0x7000b1c970` | `0x10` | 0 | thunk that tail-calls the PLAYER row builder `f_7000b1c980` | body read (batch main-056) |
| `0x7000b1c980` | `0x220` | 1 | builds the PLAYER row on the +`0xb40` widget, including its TIMER field | body read (batch main-056) |
| `0x7000b1cba0` | `0x24c` | 0 | fills the AugmentList augments rows, reading each augment's remaining_time | body read (batch main-056) |
| `0x7000b1cdec` | `0x60` | 0 | reads the player_stash value (key at +`0x140`) as an int | body read (batch main-056) |
| `0x7000b1ce4c` | `0x64` | 0 | reads player_stash and passes the value on through `f_70008dc780` | body read (batch main-056) |
| `0x7000b1ceb0` | `0xd0` | 0 | looks up the player_stash AugmentList augments entry and copies it out | body read (batch main-056) |
| `0x7000b1d128` | `0x28` | 0 | deleting destructor: calls `f_7000b1d060` then frees | body read (batch 091) |
| `0x7000b1d150` | `0x160` | 0 | ol_Supercharged slot 6: walks the table at +`0x760` (count at +`0x38`) and rebuilds the rows | body read (batch main-056) |
| `0x7000b1d2b0` | `0xc0` | 0 | ol_Supercharged slot 7: destroys the +`0xa0` member and unlinks the +`0xb0` list entries | body read (batch main-056) |
| `0x7000b1d370` | `0x220` | 0 | fills the supercharged timer row: formats the time with ^c%d^%02ds %03dms and marks expired rows... | body read (batch main-056) |
| `0x7000b1d590` | 0xc | 0 | returns the ol_Supercharged class-name pointer at +`0x67c` (vtable slot 4) | body read (batch main-056) |
| `0x7000b1d5c0` | 0x4 | 0 | deleting-destructor thunk for the basic_string vtable `0x70021ac840`: tail-calls free | body read (batch main-056) |
| `0x7000b1d5c4` | `0x248` | 0 | basic_string assign slot for the supercharged string: strlen and memmove under the +`0x18` capacity... | body read (batch main-056) |
| `0x7000b1d80c` | `0x160` | 1 | basic_string slot 3 insert/replace for the supercharged string: strlen plus memmove | body read (batch main-056) |
| `0x7000b1d96c` | 0x8 | 1 | basic_string size getter returning the +`0x18` length | body read (batch main-056) |
| `0x7000b1d974` | 0x8 | 0 | returns the constant 2 as the basic_string type tag | body read (batch main-056) |
| `0x7000b1da40` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021ac8b8`: tail-calls free | body read (batch main-056) |
| `0x7000b1db70` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021ac920`: tail-calls free | body read (batch main-056) |
| `0x7000b1dd00` | `0x10` | 0 | thunk that tail-calls the NONE menu row builder `f_7000b1dd10` | body read (batch main-056) |
| `0x7000b1dd10` | `0x1e4` | 1 | builds the NONE placeholder row on the +`0xc70` widget of the shared UI object | body read (batch main-056) |
| `0x7000b1def4` | `0x44` | 0 | stores the skill level from `f_7000b1ea0c` into +`0x98` | body read (batch 091) |
| `0x7000b1df38` | `0xb8` | 0 | reads the VS_CPU skill-level count (VSCPU_VALUE.SKILL_LEVEL.VCOUNT) and calls `f_7000b1ea0c` per level | body read (batch main-056) |
| `0x7000b1dff0` | `0x28` | 0 | logs `stats.bin` read failure then refreshes via `f_70008c5560` | body read (batch 091) |
| `0x7000b1e018` | `0x6a8` | 0 | resolves the arena home and away teams: HOME_TEAM / AWAY_TEAM into ARENA_HOME_TEAM / ARENA_AWAY_T... | body read (batch main-056) |
| `0x7000b1e6c0` | `0x6c` | 0 | atoi-parses the option then calls `f_7000a56dd4` | body read (batch 091) |
| `0x7000b1e72c` | `0x48` | 0 | reads the VS_CPU skill-level choice and applies it through `f_7000b1ea0c` | body read (batch main-056) |
| `0x7000b1e7a8` | 0x4 | 1 | dd_PlayNowVsCPU slot 0 destructor thunk that tail-calls `f_70007e10f0` | body read (batch main-056) |
| `0x7000b1e7ac` | `0x24` | 0 | deleting destructor: calls `f_7000b1e7a8` then frees | body read (batch 091) |
| `0x7000b1e7d0` | `0x18c` | 0 | dd_PlayNowVsCPU slot 6: transitions the arena sub mode (logs the from/to ids), builds the roster... | body read (batch main-056) |
| `0x7000b1e95c` | `0xa8` | 0 | checks the live roster load state: logs the CLiveRosterEngine LoadRosterFileFromDisk state and re... | body read (batch main-056) |
| `0x7000b1ea0c` | `0xc4` | 3 | builds the VS_CPU skill-level and team keys (VSCPU_VALUE.SKILL_LEVEL[%d], TEAM[%d], VS_DIFFICULTY) | body read (batch main-056) |
| `0x7000b1ead0` | 0xc | 0 | returns the dd_PlayNowVsCPU class-name pointer at +`0xdc4` (vtable slot 4) | body read (batch main-056) |
| `0x7000b1eb00` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021aca88`: tail-calls free | body read (batch main-056) |
| `0x7000b1ec30` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021acaf0` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b1f0b0` | `0x10` | 0 | thunk that tail-calls `f_7000b1f0c0`, the widget builder that uses `"INVITE_USER_STATUS_TAB"` | body read (batch main-057) |
| `0x7000b1f0c0` | `0x308` | 1 | builds the invite-status panel under +`0xf00`: float constants plus the "NODATA", "MY_COL", "VIS_IN... | body read (batch main-057) |
| `0x7000b1f3c8` | `0x254` | 0 | parses the standings filter request: reads "ENTER_SLOT", "CURRENT_FILTER", "coopseason", "lb_type... | body read (batch main-057) |
| `0x7000b1f61c` | `0x224` | 0 | user-search variant of the filter parse: adds "SEARCHUSER"/"username" to the "ENTER_SLOT"/"lb_typ... | body read (batch main-057) |
| `0x7000b1f840` | `0x2c8` | 0 | fills the player-complaint reason list from "player_complaint_reasons" into "complaint_type", "de... | body read (batch main-057) |
| `0x7000b1fb08` | `0x1e0` | 1 | posts one report: formats `"leaderboard.player[%d].arena_team_id"` and writes `"player_id"`, "reason"... | body read (batch main-057) |
| `0x7000b1fce8` | `0x80` | 1 | looks up the "leaderboard" node under `"ARENA_STATSD"` and runs `f_70007e5188` on it; returns 0 | body read (batch main-057) |
| `0x7000b1fd68` | `0x98` | 0 | reads `"leaderboard.page"` and `"leaderboard.total_pages"` from `"ARENA_STATSD"` and returns 2 on the g... | body read (batch main-057) |
| `0x7000b1fe00` | `0x98` | 0 | same page/total_pages query as `0x7000b1fd68`, a duplicate landing pad with its own 0x2 return path | body read (batch main-057) |
| `0x7000b1fea8` | `0x4c` | 0 | returns 2 when the object's +`0x9c` field equals `0x4d`, after resolving `"ARENA_STATSD"`; otherwise 0 | body read (batch main-057) |
| `0x7000b1fef4` | `0x1ac` | 0 | applies a leaderboard row's "hue", "saturation" and "brightness" colours, reading them through f_... | body read (batch main-057) |
| `0x7000b200a0` | `0x1ac` | 0 | compares a `"leaderboard_columns.column[%d].name"` against `"_primary_saturation"` with memcmp and re... | body read (batch main-057) |
| `0x7000b2024c` | `0x8c` | 0 | reads `"leaderboard.player[%d].arena_team_id"` under `"ARENA_STATSD"` and returns 2 when the value ex... | body read (batch main-057) |
| `0x7000b202d8` | `0x80` | 0 | same +`0x22b` lookup but formats the `"arena_team_id"` value through `f_70007e4b94` and `f_70008dc780` | body read (batch main-057) |
| `0x7000b20358` | `0x148` | 0 | strcmp's a key against `"player_name"` and writes the `"PLAYER_NAME"`, `"team_data"` and "logos" row la... | body read (batch main-057) |
| `0x7000b204a0` | `0x1a4` | 0 | builds a platform account-id string from "leaderboard.player[%d].platform" and "leaderboard.playe... | body read (batch main-057) |
| `0x7000b20644` | `0x230` | 1 | expands the "leaderboard.player" vector: allocates through `f_7000c9e16c` and strcpy's each "arena_... | body read (batch main-057) |
| `0x7000b20a98` | `0x24` | 0 | deleting destructor: calls `f_7000b208d0` then frees | body read (batch 091) |
| `0x7000b20b1c` | `0x494` | 0 | fills the standings table from `"ARENA_STATSD"`/"leaderboard" and shows "No qualifying teams" when... | body read (batch main-057) |
| `0x7000b20fb0` | `0x120` | 2 | walks the "leaderboard" players and copies `"arena_team_id"`, "name" and "location" into the standi... | body read (batch main-057) |
| `0x7000b210d0` | 0xc | 0 | vtable slot 4 of the standings screen: returns the name pointer at `x0 + 0xcf3`, the literal "dd_St... | body read (batch main-057) |
| `0x7000b21100` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021acd50` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b21580` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021acdc8` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b216b0` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ace30` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b217a8` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ace70` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b217d0` | `0x10` | 0 | thunk that tail-calls `f_7000b217e0`, the pager builder that uses `"OPTION_COUNT"` | body read (batch main-057) |
| `0x7000b217e0` | `0x1fc` | 1 | builds the OPTION/OPTION_COUNT pager under +`0x50`: float constants plus one button per "OPTION" entry | body read (batch main-057) |
| `0x7000b21a10` | `0xe0` | 0 | reads `"AG_DETAILS"` `"home_team"`/`"away_team"` and stores the chosen side in `"AG_CURRENT_TEAM"` | body read (batch main-057) |
| `0x7000b21af8` | `0x4c` | 0 | atoi-parses the argument into the int at +`0x98` | body read (batch 091) |
| `0x7000b21b44` | `0x124` | 0 | keys `"arena_game_details"` by the +`0x1ac` id and fills the `"AG_DETAILS"` home and away team fields | body read (batch main-057) |
| `0x7000b21c9c` | `0x24` | 0 | deleting destructor: calls `f_7000b21c98` then frees | body read (batch 091) |
| `0x7000b21d88` | 0xc | 0 | vtable slot 4: returns the name pointer at `x0 + 0xa9e`, the literal `"dd_PostGameDetails"` | body read (batch main-057) |
| `0x7000b21db8` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021acf78` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b21ee8` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021acfe0` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b22370` | `0x10` | 0 | thunk that tail-calls `f_7000b22380`, the panel builder that uses `"COLOR_FIELD_NAME"` | body read (batch main-057) |
| `0x7000b22380` | `0x478` | 1 | builds the logo-editor colour panel under +`0x460` with EDITPANE, LAYER_TEX, SHAPE_TEX, SHAPEPG and... | body read (batch main-057) |
| `0x7000b227f8` | `0xc8` | 0 | increments the colour index +`0x120` and refreshes Color Fields | body read (batch 091) |
| `0x7000b228c0` | `0xd0` | 0 | adds 8 to the colour index +`0x120` and refreshes Color Fields | body read (batch 091) |
| `0x7000b22990` | `0x6e8` | 0 | large colour-editor update driving the AdjustHueIndicator slider | body read (batch 091) |
| `0x7000b23078` | `0x130` | 0 | clipboard paste: sets the +`0x12d` flag, stores `x20` in +`0x128` and copies "Clipboard_IN" into "Clipb... | body read (batch main-057) |
| `0x7000b231b8` | `0x350` | 0 | uploads the recoloured logo: rebuilds the `"LogoTeam%d_%d"` textures from the "Color Fields" entry... | body read (batch main-057) |
| `0x7000b23508` | `0x364` | 0 | second logo-upload path: the same `"LogoTeam%d_%d"` and "Color Fields" rebuild behind the +`0x12f` an... | body read (batch main-057) |
| `0x7000b238d0` | `0x18` | 0 | refreshes the Color Fields panel and returns 0 | body read (batch 091) |
| `0x7000b23a2c` | `0xb8` | 0 | scroll-bar step-up: calls `f_70016b9028` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelect... | body read (batch main-057) |
| `0x7000b23ae4` | `0xb8` | 0 | scroll-bar drag: calls `f_70016b907c` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelectScr... | body read (batch main-057) |
| `0x7000b23b9c` | `0xb8` | 0 | scroll-bar release: calls `f_70016b8df4` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelect... | body read (batch main-057) |
| `0x7000b23c54` | `0xb8` | 0 | scroll-bar auto-repeat: `f_70016b8eac` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelectSc... | body read (batch main-057) |
| `0x7000b23d0c` | `0xb8` | 0 | scroll-bar wheel handler: `f_70016b8f7c` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelect... | body read (batch main-057) |
| `0x7000b23dc4` | `0xb8` | 0 | scroll-bar thumb move: `f_70016b8fd8` on the +`0x750` widget, then `f_70016b916c` for the "ArtSelectScr... | body read (batch main-057) |
| `0x7000b23e7c` | `0x94` | 0 | applies `x20` to the +`0x748` widget, stores +`0x128` | body read (batch 091) |
| `0x7000b23f10` | `0x98` | 0 | applies 1 to the +`0x748` widget, stores +`0x128` | body read (batch 091) |
| `0x7000b23fa8` | `0x30` | 0 | steps the +`0x748` widget then refreshes Color Fields | body read (batch 091) |
| `0x7000b23fd8` | `0x30` | 0 | steps the +`0x748` widget then refreshes Color Fields | body read (batch 091) |
| `0x7000b24008` | `0xe0` | 0 | reads the +`0x748` clipboard widget via `f_70016a3024`, stores its id in +`0x128` and refreshes "Clipbo... | body read (batch main-057) |
| `0x7000b240e8` | `0x8c` | 0 | clipboard availability check: `f_70016a3050` then `f_70016bcf20`, returning the +`0x12d` and +`0x13c` byt... | body read (batch main-057) |
| `0x7000b24174` | `0x98` | 0 | sets the +`0x748` widget to 0, stores +`0x128` | body read (batch 091) |
| `0x7000b2420c` | `0x30` | 0 | steps the +`0x748` widget then refreshes Color Fields | body read (batch 091) |
| `0x7000b2423c` | `0x100` | 0 | toggles the +`0x134` clipboard mode while the +`0x121` tool index is below 3, then re-syncs "Clipboar... | body read (batch main-057) |
| `0x7000b2437c` | `0x318` | 0 | opens the layer colour picker: sets +`0x12f` to 1 and wires the "Color Fields"/`"LogoTeam%d_%d"` widg... | body read (batch main-057) |
| `0x7000b24694` | `0x68` | 0 | switches on layout byte +`0x123` and formats Horz%d | body read (batch 091) |
| `0x7000b246fc` | `0x70` | 0 | switches on +`0x123` and rebuilds the Horz%d widgets | body read (batch 091) |
| `0x7000b2476c` | `0x170` | 0 | builds the team-logo layer buttons, choosing `"Horz%d"` art through `f_7000b29700` for the +`0x123` lay... | body read (batch main-057) |
| `0x7000b248dc` | `0x164` | 0 | same `"LogoTeam%d_%d"` layer-button build as `0x7000b2476c` with a shorter tail (67 elided ops instea... | body read (batch main-057) |
| `0x7000b24a40` | `0x40` | 0 | for +`0x123` < 4 builds FavoriteColorSprite_%d from +`0x758` | body read (batch 091) |
| `0x7000b24a80` | `0x80` | 0 | switches on +`0x123` building PresetColor%d%d and Horz%d | body read (batch 091) |
| `0x7000b24b00` | `0xf8` | 0 | resets the art-selector scroll bar: `f_70016bce20`, then `f_700133fcc0` with 1/`0xff`/1 and an "ArtSele... | body read (batch main-057) |
| `0x7000b24d70` | `0x90` | 0 | strcmp against the name at `x1`+`0x54a` then calls `f_70007accbc` | body read (batch 091) |
| `0x7000b24e00` | `0x1ec` | 0 | gathers the LogoAll asset list and rebuilds logo widgets | body read (batch 091) |
| `0x7000b24fec` | `0xb4` | 0 | matches the tool name against "normal", "mask" and "erase" with strcmp and calls `f_70016a1000` for... | body read (batch main-057) |
| `0x7000b250a0` | `0x8c` | 0 | handles the "FlipX" and "FlipY" commands by strcmp'ing them and calling `f_70016a11d0` | body read (batch main-057) |
| `0x7000b2512c` | `0xa4` | 0 | atoi-parses an 8-way colour index, refreshes Color Fields | body read (batch 091) |
| `0x7000b251d0` | `0x5a0` | 0 | dispatches the "save" logo command: writes "duration_sec"/"uirks" telemetry and touches "Clipboar... | body read (batch main-057) |
| `0x7000b25770` | `0x308` | 0 | parses the scroll-bar value with atoi and applies it to the +`0x750` "ArtSelectScrollBar" through f... | body read (batch main-057) |
| `0x7000b25a78` | `0x104` | 0 | reads the +`0x750` widget value and applies it, then Color Fields | body read (batch 091) |
| `0x7000b25b7c` | `0xe4` | 0 | strcmp on the name at `x1`+`0xd2b`, then applies the preset | body read (batch 091) |
| `0x7000b25c60` | `0x9c` | 0 | sets the favourite-colour index at +`0x758` and refreshes the `"FavoriteColorSprite_%d"` sprite; strc... | body read (batch main-057) |
| `0x7000b25cfc` | `0xc8` | 0 | clears a buffer with memset and commits it via `f_70016aa000` | body read (batch 091) |
| `0x7000b25dc4` | `0x98` | 0 | for tab +`0x120` <= 8 applies logos and refreshes | body read (batch 091) |
| `0x7000b25e5c` | `0x80` | 0 | loads the logo buffer with memset and stores count +`0x7b8` | body read (batch 091) |
| `0x7000b25edc` | `0xf8` | 0 | for tab +`0x120` <= 8 applies logo set then `f_70016a57a0` | body read (batch 091) |
| `0x7000b25fd4` | `0x98` | 0 | for tab +`0x120` <= 8 applies the selected logo | body read (batch 091) |
| `0x7000b2606c` | `0x2b4` | 0 | builds the layer context menu: "Insert New", "Change Color", "Change Color on Selected", "Change... | body read (batch main-057) |
| `0x7000b26320` | `0x1f8` | 0 | builds the layer context menu with "Horizontal Flip", "Vertical Flip", "Mask Previous Layer/Group... | body read (batch main-057) |
| `0x7000b26518` | `0xb8` | 0 | builds the "Load/Save Logo" dialog with "Save", "Load" and "Cancel" buttons; one trap site | body read (batch main-057) |
| `0x7000b265d0` | `0x470` | 0 | serialises the logo into the "data"/"image%d" payload with "logo_version" for the team in "unifor... | body read (batch main-057) |
| `0x7000b26bd4` | `0xe8` | 8 | frees and reinitialises the buffer pointer at +`0x18` | body read (batch 091) |
| `0x7000b26cbc` | `0x24` | 0 | deleting destructor: calls `f_7000b26b8c` then frees | body read (batch 091) |
| `0x7000b26ce0` | `0x364` | 0 | LogoEditor startup: warns about an active logo manager, then builds the "ArtSelectScrollBar"/"Col... | body read (batch main-057) |
| `0x7000b270e0` | `0x1b0` | 4 | creates the `"FavoriteColorSprite_%d"` colour buttons for one row of the favourite-colour palette | body read (batch main-057) |
| `0x7000b27290` | `0x6a0` | 2 | lays out the preset colour grid: `"PresetColor%d%d"` tiles with the 10/25 float spacing stored at +... | body read (batch main-057) |
| `0x7000b27930` | `0x220` | 1 | builds the league colour grid from `"AmericanLeague_Color%d%d"` and `"NL_Color%d%d"` tiles, warning o... | body read (batch main-057) |
| `0x7000b27ea4` | `0x148` | 0 | screen refresh: calls `f_70007df4d0` and `f_70004dde54` to reset the online keyboard state, then re-r... | body read (batch main-057) |
| `0x7000b27fec` | `0x704` | 0 | draws the transform readout with "X: %4.1f", "Y: %4.1f" and "Rot: %4.1f" for the selected layer | body read (batch main-057) |
| `0x7000b286f0` | `0x4d0` | 1 | builds the stamp/gizmo pop-up: "Coarse"/"Fine" step buttons, the "^b2^ Stamp" label and the "Sel.... | body read (batch main-057) |
| `0x7000b28bc0` | `0x260` | 1 | formats the layer geometry line: sprintf of "W: %4.2f", "H: %4.2f" and "Expand: %4.1f" into the +... | body read (batch main-057) |
| `0x7000b28f38` | `0x198` | 23 | populates the "Edit Fields"/"Color Fields" list from the selected object and stores a value at +0... | body read (batch main-057) |
| `0x7000b290d0` | `0x544` | 3 | drives the HSV picker: shows "AdjustHueIndicator", "AdjustSatIndicator" and "AdjustValIndicator"... | body read (batch main-057) |
| `0x7000b29700` | `0xe0` | 8 | names the layer sprite `"Horz%d"` or `"Vert%d"` from the +`0x718` and +`0x719` flags and attaches it to t... | body read (batch main-057) |
| `0x7000b29918` | 0xc | 0 | vtable slot 4 of the LogoEditor screen: returns the name pointer at `x0 + 0xb6d`, the literal "Logo... | body read (batch main-057) |
| `0x7000b29948` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad7b0` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b29a78` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad818` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b29b70` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad858` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b29b90` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad880` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b2a010` | `0x130` | 0 | reads "VSCPU_VALUE.SKILL_LEVEL.VCOUNT" and the "[%d]" entries under "XE_TEAMS", atoi'ing the "VS_... | body read (batch main-057) |
| `0x7000b2a140` | `0x4a8` | 0 | serialises the "XE_TEAMS" block into "blocked_csv": snprintf of "leaderboard_type", "leaderboard_... | body read (batch main-057) |
| `0x7000b2a620` | `0x24` | 0 | deleting destructor: calls `f_7000b2a61c` then frees | body read (batch 091) |
| `0x7000b2a734` | 0xc | 0 | vtable slot 4 of the ExtraEarnings screen: returns the name pointer at `x0 + 0xe3a`, the literal "d... | body read (batch main-057) |
| `0x7000b2a764` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad990` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b2a894` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021ad9f8` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b2ad20` | `0x10` | 0 | thunk that tail-calls `f_7000b2ad30`, the panel builder that uses `"UNIFORM_EQUIPPED"` | body read (batch main-057) |
| `0x7000b2ad30` | `0x2dc` | 1 | builds the UNIFORM_EQUIPPED panel under +`0x6d8` with PROFILE, PROFILE_CARD, PLAYER, PLAYER_CARD, T... | body read (batch main-057) |
| `0x7000b2b00c` | `0xa0` | 0 | atoi-parses the value into byte +`0x98` then applies it | body read (batch 091) |
| `0x7000b2b0ac` | `0x14c` | 0 | reads `"CURRENT_CARD"` `"unlock_id"`/`"unlock_id2"` and hands them to `f_70008d4d70` to equip the item | body read (batch main-057) |
| `0x7000b2b200` | `0x1e4` | 0 | equips the card item: validates through `f_70008bb110` then uses "CURRENT_CARD"/"DATA_CC" "unlock_i... | body read (batch main-057) |
| `0x7000b2b428` | `0xa0` | 0 | atoi-parses a count and clamps +`0xf4` plus it to 30 | body read (batch 091) |
| `0x7000b2b4c8` | `0x8c` | 0 | when +`0xf4` bit31 clear, atoi-parses and updates items | body read (batch 091) |
| `0x7000b2b67c` | `0x18` | 0 | refreshes the items list and returns 0 | body read (batch 091) |
| `0x7000b2b694` | `0x9c` | 0 | swaps the uniform: picks `"home_uniform_id"` or `"away_uniform_id"` from the +`0x98` selector via f_700... | body read (batch main-057) |
| `0x7000b2b730` | `0x3b8` | 0 | builds the uniform filter list: "filter_series", "filter_type" and "filter_special" with "Default... | body read (batch main-057) |
| `0x7000b2bb94` | `0x2c` | 0 | deleting destructor: calls `f_7000b2bb5c` then frees | body read (batch 091) |
| `0x7000b2c0f8` | `0x608` | 0 | opens a uniform category page from `"DATA_CC"`: "Mini Seasons", "Special" or "The Negro Leagues" it... | body read (batch main-057) |
| `0x7000b2c760` | `0x220` | 4 | rebuilds the item list: formats "CARD%d" names up to the count at +`0xf0` and fills the "DATA_CC" "... | body read (batch main-057) |
| `0x7000b2c980` | 0xc | 0 | vtable slot 4 of the UniformManagement screen: returns the name pointer at `x0 + 0x70e`, the litera... | body read (batch main-057) |
| `0x7000b2c9b0` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021adbf8` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b2cae0` | 0x4 | 0 | deleting-destructor thunk at vtable `0x70021adc60` slot 1: frees the object at `x0` | body read (batch main-057) |
| `0x7000b2cfb8` | `0x468` | 0 | fills the "ViewedFeat" event with season_number, click_through_action and duration_secs | body read (batch main-058) |
| `0x7000b2d420` | `0x368` | 0 | writes the viewed_featured_rewards flag and CompleteDDSeasonDetails for a season, with season_num... | body read (batch main-058) |
| `0x7000b2d7c0` | `0x24` | 0 | deleting destructor: calls `f_7000b2d7bc` then frees | body read (batch 091) |
| `0x7000b2d814` | 0xc | 0 | returns `x0`+`0xd33`, the `"ol_SeasonsDetailsFlow"` screen-flow name in the class's string blob | body read (batch main-058) |
| `0x7000b2d844` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) | body read (batch main-058) |
| `0x7000b2d974` | `0x9c` | 0 | writes the "PENALTY" "player" entry's seconds_left into the Diamond Dynasty data and returns 0 | body read (batch main-058) |
| `0x7000b2dbfc` | 0x4 | 1 | vtable slot 0 of the rkd_RankedMain class: tail-calls `f_70007e10f0` | body read (batch main-058) |
| `0x7000b2dc00` | `0x24` | 0 | deleting destructor: calls `f_7000b2dbfc` then frees | body read (batch 091) |
| `0x7000b2dc24` | 0x4 | 0 | rkd_RankedMain slot 6: tail-calls `f_70007df4cc` | body read (batch main-058) |
| `0x7000b2dc28` | 0x4 | 0 | rkd_RankedMain slot 7: tail-calls `f_70007df4d0` | body read (batch main-058) |
| `0x7000b2dc68` | 0xc | 0 | returns `x0`+`0x125`, the `"rkd_RankedMain"` screen name in the class's string blob | body read (batch main-058) |
| `0x7000b2dc98` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ade58` slot 1 | body read (batch main-058) |
| `0x7000b2ddc8` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021adec0` slot 1 | body read (batch main-058) |
| `0x7000b2ddcc` | `0x248` | 0 | `std::string`-style assign: size check, then strlen/memmove into the buffer at +`0x18` | body read (batch main-058) |
| `0x7000b2e014` | `0x160` | 1 | `std::string` helper, 103-line variant: calls `f_70008dc780` then strlen/memmove (basic_string) | body read (batch main-058) |
| `0x7000b2e438` | 0x4 | 1 | vtable slot 0 of rkd_WeekendClassicLeaderboard: tail-calls `f_70007e10f0` | body read (batch main-058) |
| `0x7000b2e43c` | `0x24` | 0 | deleting destructor: calls `f_7000b2e438` then frees | body read (batch 091) |
| `0x7000b2e460` | 0x4 | 0 | rkd_WeekendClassicLeaderboard slot 6: tail-calls `f_70007df4cc` | body read (batch main-058) |
| `0x7000b2e464` | 0x4 | 0 | rkd_WeekendClassicLeaderboard slot 7: tail-calls `f_70007df4d0` | body read (batch main-058) |
| `0x7000b2e4a4` | 0xc | 0 | returns `x0`+`0xe19`, the `"rkd_WeekendClassicLeaderboard"` screen name | body read (batch main-058) |
| `0x7000b2e4d4` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021adfa0` slot 1 | body read (batch main-058) |
| `0x7000b2e604` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae008` slot 1 | body read (batch main-058) |
| `0x7000b2e608` | `0x248` | 0 | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | body read (batch main-058) |
| `0x7000b2e850` | `0x160` | 1 | `std::string` helper, 103-line variant for vtable `0x70021ae008` slot 3 | body read (batch main-058) |
| `0x7000b2ec78` | 0x4 | 1 | vtable slot 0 of rkd_WeekendClassicPreview: tail-calls `f_70007e10f0` | body read (batch main-058) |
| `0x7000b2ec7c` | `0x24` | 0 | deleting destructor: calls `f_7000b2ec78` then frees | body read (batch 091) |
| `0x7000b2eca0` | 0x4 | 0 | rkd_WeekendClassicPreview slot 6: tail-calls `f_70007df4cc` | body read (batch main-058) |
| `0x7000b2eca4` | 0x4 | 0 | rkd_WeekendClassicPreview slot 7: tail-calls `f_70007df4d0` | body read (batch main-058) |
| `0x7000b2ece4` | 0xc | 0 | returns `x0`+`0x5ff`, the `"rkd_WeekendClassicPreview"` screen name | body read (batch main-058) |
| `0x7000b2ed14` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae0e8` slot 1 | body read (batch main-058) |
| `0x7000b2ee44` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae150` slot 1 | body read (batch main-058) |
| `0x7000b2ee48` | `0x248` | 0 | `std::string`-style assign, 163-line variant: strlen/memmove into the buffer at +`0x18` | body read (batch main-058) |
| `0x7000b2f090` | `0x160` | 1 | `std::string` helper, 103 lines: calls `f_70008dc780` then strlen/memmove for vtable `0x70021ae150` slot 3 | body read (batch main-058) |
| `0x7000b2f2fc` | `0x54` | 0 | dd_SelectStarter slot 6: clamps `x1` from 1 up, then calls `f_7000cd56a0` and `f_70009a3ed0` | body read (batch main-058) |
| `0x7000b2f350` | `0xd0` | 0 | dd_SelectStarter slot 7: reads the flag byte at +`0x418` and calls `f_7000cd5e48` then `f_70009a3edc` | body read (batch main-058) |
| `0x7000b2f420` | `0x24` | 0 | deleting destructor: calls `f_7000cbf328` then frees | body read (batch 091) |
| `0x7000b2f444` | 0xc | 0 | returns `x0`+`0x3c6`, the `"dd_SelectStarter"` screen name | body read (batch main-058) |
| `0x7000b2f478` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae3f0` slot 1 | body read (batch main-058) |
| `0x7000b2f5b0` | `0x128` | 0 | walks the list at +`0x730` and reads each `"DATA_EQ"` "item" entry | body read (batch main-058) |
| `0x7000b2f6d8` | `0x30` | 0 | advances the 0..14 player-texture index at +`0xdc0` | body read (batch 091) |
| `0x7000b2f708` | `0x190` | 0 | reads the `"DATA_EQ_CURRENT"`/`"DATA_EQ"` "item" blocks and copies the equipment fields | body read (batch main-058) |
| `0x7000b2f898` | `0x304` | 0 | equipment save: writes slot_type_id/servoy_equipment_id into the `"DATA_EQ"` "item" record | body read (batch main-058) |
| `0x7000b2ff6c` | `0xa0` | 0 | applies the series/type/special filters for equipment and calls the SetEquipmentScroller refresh | body read (batch main-058) |
| `0x7000b3000c` | `0x6c` | 0 | writes the +`0xdc0`/+`0xdc4` slot numbers into the `"item_slot"`/`"item_id"` rows and rebuilds the item list | body read (batch main-058) |
| `0x7000b30078` | `0x28` | 0 | formats item_id_%d for the given slot | body read (batch 091) |
| `0x7000b300b0` | `0x1e8` | 1 | builds the PLAYER_TEXTURE/EQUIPPED_ID record at +`0xb68` with three colour floats, then tail-calls... | body read (batch main-058) |
| `0x7000b3063c` | `0x24` | 0 | deleting destructor: calls `f_7000b30588` then frees | body read (batch 091) |
| `0x7000b30660` | `0x15c` | 0 | dd_Equipment init: clears +`0xdc0` and fills the list at +`0xb58` via `f_70008e0510`/`f_70008cfb64` | body read (batch main-058) |
| `0x7000b307c4` | `0x98` | 0 | dd_Equipment activate: bails when the +`0xf38` list is empty, else tail-calls `f_7000bb3740` | body read (batch main-058) |
| `0x7000b3085c` | `0x134` | 0 | dd_Equipment slot 8: checks the index in `x2` and the item at +`0xb60`, then calls `f_7000df0aa0` and f... | body read (batch main-058) |
| `0x7000b30990` | `0x190` | 1 | loops over the +`0xdc8` cards building `"CARD%d"` rows from "items"/"item" for SetEquipmentScroller | body read (batch main-058) |
| `0x7000b30b20` | `0x624` | 2 | equipment serialiser: formats `"item_id_%d"` keys with snprintf and fills the PE_DATA "items" records | body read (batch main-058) |
| `0x7000b31144` | `0x100` | 2 | sets the "Player Texture3" choice: stores `x1` at +`0xdd8` and `x2` at +`0xddc` when `x1` is 0xf or less | body read (batch main-058) |
| `0x7000b312b0` | `0x1d8` | 1 | checks has_item_equipped per "items" entry and reports its slot_type_id/slot_type_name | body read (batch main-058) |
| `0x7000b31488` | 0xc | 0 | returns `x0`+`0x664`, the `"dd_Equipment"` screen name | body read (batch main-058) |
| `0x7000b314b8` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae5c8` slot 1 | body read (batch main-058) |
| `0x7000b315e8` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae630` slot 1 | body read (batch main-058) |
| `0x7000b315ec` | `0x248` | 0 | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | body read (batch main-058) |
| `0x7000b31834` | `0x160` | 1 | `std::string` helper, 103 lines: strlen/memmove path for vtable `0x70021ae630` slot 3 | body read (batch main-058) |
| `0x7000b31a68` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae6a8` slot 1 | body read (batch main-058) |
| `0x7000b31aa0` | `0x2a4` | 1 | builds the lineup-select tab row at +`0xd98`: CUR_LINEUP_TAB, SLOT_COLORNAME, SLOT_IS_SELECTED, TAB... | body read (batch main-058) |
| `0x7000b31d44` | `0x200` | 0 | reads the arena_cards `"arena_card"` block's roster_player_id/position (SELL_CARD handler) | body read (batch main-058) |
| `0x7000b31fbc` | `0x134` | 0 | arena-card navigation: matches "RIGHT"/"DOWN" with strcasecmp to pick the next arena_card | body read (batch main-058) |
| `0x7000b320f0` | `0xb0` | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| `0x7000b321a0` | `0x7c` | 0 | reads the `"SELL_CARD"` key through `f_70007dbf20`/`f_7000a64520` and returns the 16-bit result | body read (batch main-058) |
| `0x7000b32270` | `0x60` | 0 | validates the position name via `f_7000b339bc`, stores +`0xac` | body read (batch 091) |
| `0x7000b322d0` | `0x354` | 0 | reads the "LINEUPS"/"lineup" block, mapping the +`0xb4` slot to "starters" or "bench" | body read (batch main-058) |
| `0x7000b32644` | `0x16c` | 0 | reads the DD_LINEUP_DATA "position" block for a TABLE_CARD/SELL_CARD check and returns 2 | body read (batch main-058) |
| `0x7000b327b0` | `0x1a0` | 0 | runs only when the mode at +`0xa0` is 1; reads the DD_LINEUP_DATA "position" entry and updates the... | body read (batch main-058) |
| `0x7000b32950` | `0x100` | 0 | guards on +`0xa8` and +`0xb0` both being 1, then writes the DD_LINEUP_DATA "position" field | body read (batch main-058) |
| `0x7000b32b30` | `0xf4` | 0 | fetches `"BR_LINEUP"` asynchronously and reads the 16-bit field at +`0x2a` of the result | body read (batch main-058) |
| `0x7000b32c30` | `0x12c` | 0 | formats `"ARENACARD_BR%d"` keys with sprintf to walk the arena_cards `"arena_card"` list | body read (batch main-058) |
| `0x7000b32d5c` | `0x44` | 0 | writes the +`0xb4` slot number into the `"item_mlb_player_id"` field | body read (batch main-058) |
| `0x7000b32da0` | `0x84` | 0 | reads the "ENTRY" `"br_win_threshold"` value and stores it as BR_WIN_THRESHOLD | body read (batch main-058) |
| `0x7000b32e2c` | `0x54` | 0 | reads the `"gauntlet_price"` value into the local "price" slot at `x29`+`0x18` | body read (batch main-058) |
| `0x7000b32e80` | `0x210` | 0 | builds the `"ARENACARD_BR%d"` reward cards ("rewards"/"card") for the geModuleSetupPartyMatch upcom... | body read (batch main-058) |
| `0x7000b33090` | `0x90` | 0 | formats `"ARENACARD_BR%d"` and writes its `"squad_type"` into the DD_MS_DATA block | body read (batch main-058) |
| `0x7000b33120` | `0x1b0` | 0 | fills DD_LINEUP_FILTER for CURRENT_PLAYER: arena_team_id and squad_type | body read (batch main-058) |
| `0x7000b332d0` | `0xe4` | 0 | writes the arena_team_id slot_from/slot_to pair from +`0xac` with squad_type/type1/type2 | body read (batch main-058) |
| `0x7000b333b4` | `0xbc` | 0 | writes arena_team_id/roster_id/slot from the +`0xb4` slot with squad_type and type | body read (batch main-058) |
| `0x7000b33470` | `0xa8` | 0 | writes the arena_team_id move: slot_from/slot_to pair from +`0xac` with squad_type | body read (batch main-058) |
| `0x7000b33570` | 0x4 | 1 | vtable slot 0 of dd_GauntletDraft: tail-calls `f_70007e10f0` | body read (batch main-058) |
| `0x7000b33598` | `0x140` | 0 | dd_GauntletDraft init: calls `f_70007df4cc`, then sets up the +`0xf40` draft list | body read (batch main-058) |
| `0x7000b336d8` | `0x60` | 0 | dd_GauntletDraft reset: zeroes +`0x98`, fills +`0xa0` and +`0xb0` with `0xfffffffefffffffe` sentinels, th... | body read (batch main-058) |
| `0x7000b33738` | `0x284` | 0 | dd_GauntletDraft slot 8: formats the "^c52^"/`"ARENACARD_BR%d"` label and fills the draw record | body read (batch main-058) |
| `0x7000b339bc` | `0x340` | 2 | builds the position list from DD_LINEUP_DATA "position" and DD_MS_FILTER "filter_pos_name"/"all_p... | body read (batch main-058) |
| `0x7000b33cfc` | `0x154` | 1 | returns whether the DD_LINEUP_DATA "position" filter matched, only when +`0xa4` is 2 and +`0xb4` is i... | body read (batch main-058) |
| `0x7000b33e50` | `0x108` | 1 | looks up the DD_MS_FILTER `"filter_pos_name"` option and returns whether it was found | body read (batch main-058) |
| `0x7000b33f58` | 0xc | 0 | returns `x0`+`0xd83`, the `"dd_GauntletDraft"` screen name | body read (batch main-058) |
| `0x7000b33f88` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021aea50` slot 1 | body read (batch main-058) |
| `0x7000b340b8` | 0x4 | 0 | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021aeab8` slot 1 | body read (batch main-058) |
| `0x7000b340bc` | `0x248` | 0 | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | body read (batch main-058) |
| `0x7000b34304` | `0x160` | 1 | `std::string` helper, 103 lines: strlen/memmove path for vtable `0x70021aeab8` slot 3 | body read (batch main-058) |
| `0x7000b34550` | `0x2c0` | 1 | builds the draft tab row at +`0xfe8` with ACTIVE_TAB/DRAFT_TAB, SLOT_COLORNAME and TAB_ACTIVE_COLOR | body read (batch main-058) |
| `0x7000b34810` | `0x2b0` | 0 | reads the arena_cards `"arena_card"` row's roster_player_id/position; longer 190-line variant of th... | body read (batch main-058) |
| `0x7000b34b38` | `0x138` | 0 | arena-card navigation on the draft screen: "RIGHT"/"DOWN" matched with strcasecmp before reading... | body read (batch main-058) |
| `0x7000b34c70` | `0xb0` | 0 | atoi setter then DD_LINEUP_DATA lookups via `f_7000b36284`/`f_7000911538` | body read (batch 092) |
| `0x7000b34d20` | `0x7c` | 0 | reads the `"SELL_CARD"` key and returns the 16-bit result; draft-screen copy of the sell query | body read (batch main-058) |
| `0x7000b34e10` | `0x1a8` | 0 | builds `"ARENACARD%d"` keys with snprintf and checks SELL_CARD on the DD_LINEUP_DATA "position" row | body read (batch main-058) |
| `0x7000b34fb8` | `0x100` | 0 | guards on +`0xa8`/+`0xb0` being 1 then writes the DD_LINEUP_DATA "position" field (key spelled "posii... | body read (batch main-058) |
| `0x7000b350e4` | `0xf4` | 0 | fetches `"BR_LINEUP"` asynchronously and reads the 16-bit field at +`0x2a` (draft variant) | body read (batch main-058) |
| `0x7000b351d8` | `0x68` | 0 | returns 0 after checking `f_70008a78ac`; reports "Tournament not ready" through `f_70008a7d30` | body read (batch main-058) |
| `0x7000b35240` | `0x170` | 0 | builds `"ARENACARD%d"` arena_cards entries for the `"tournament_team"` of the given squad_type | body read (batch main-058) |
| `0x7000b353b0` | `0x80` | 0 | writes the +`0xb4` slot into the `"item_mlb_player_id"` of the `"tournament_team"` entry | body read (batch main-058) |
| `0x7000b35430` | `0x1d8` | 0 | fills DD_LINEUP_FILTER for the tournament team: arena_team_id and squad_type for CURRENT_PLAYER | body read (batch main-058) |
| `0x7000b35608` | `0x10c` | 0 | writes a `"squad_type"`/`"tournament_team"` squad row from `LD32[x19+0xac]` and returns 0 | body read (batch main-059) |
| `0x7000b35714` | `0xe4` | 0 | writes a `"roster_id"`/"slot" row from `LD32[x19+0xb4]` and returns 0 | body read (batch main-059) |
| `0x7000b357f8` | `0xd0` | 0 | writes the `"slot_from"`/`"slot_to"` pair taken from the value at +`0xac` of `x19`; returns 0 | body read (batch main-059) |
| `0x7000b358c8` | `0xc8` | 0 | writes the "Team Description"/`"squad_description"` text plus a 3-entry field from the bytes at +`0xef8` | body read (batch main-059) |
| `0x7000b35990` | `0x60` | 0 | smaller variant of the squad description writer: 3-entry field at +`0x622` from the bytes at +`0xef8` | body read (batch main-059) |
| `0x7000b35b94` | `0x3b0` | 0 | builds the "^c4^"/"^c2^" coloured `"ARENACARD%d"` label for an arena card; one indirect call | body read (batch main-059) |
| `0x7000b35f44` | `0x340` | 1 | filters the lineup list by `"DD_MS_FILTER"`/`"filter_pos_name"` and "position", skipping when +`0xb4` i... | body read (batch main-059) |
| `0x7000b36284` | `0x154` | 1 | decides whether the lineup row at +`0xa4`/+`0xb4` shows the `"DD_LINEUP_DATA"` position column; returns... | body read (batch main-059) |
| `0x7000b363d8` | `0x108` | 1 | looks up the `"DD_MS_FILTER"` entry named `"filter_pos_name"` and returns whether it was found | body read (batch main-059) |
| `0x7000b364e0` | 0xc | 0 | returns the pointer at `x0`+`0x241`, the `"dd_TournamentDraft"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b37290` | `0xd60` | 0 | walks the "connected" "CONCAP" collection and reports "it+Run Completed"; 952 lines, 789 elided | body read (batch main-059) |
| `0x7000b37ff0` | `0x948` | 0 | loads the "QUESTS"/"CHALLENGES" data and walks the "quest" "phase" entries; 638 lines | body read (batch main-059) |
| `0x7000b38938` | `0xc4` | 0 | reads the `"STORY_RES_ATK"` value via `f_70009dc920` and hands it to `f_7000b3bd70` | body read (batch main-059) |
| `0x7000b389fc` | `0x8c` | 0 | compares the `"STORY_DEF_ID"` value against the object's +`0x5d8` and returns whether they differ | body read (batch main-059) |
| `0x7000b38b10` | `0x51c` | 0 | advances the quest turn counter `"QUESTS.QUEST.TURN"` inside the "QUESTS" data; 349 lines | body read (batch main-059) |
| `0x7000b3902c` | `0xec` | 0 | reads QUESTS.TEAMS.TEAM[%d].team_id via `f_7000b3c0a0`, checks +`0x5d8` | body read (batch 092) |
| `0x7000b394b4` | `0xcc` | 0 | reads `"CONNECTED.OWNED.VCOUNT"` and loops the `"CONNECTED.OWNED[%d].ID"` list through atoi | body read (batch main-059) |
| `0x7000b39580` | `0xa0` | 0 | reads `"CHALLENGE.SKILL_LEVEL[%d].LOCKED"` under `"QUEST_CHAL"` and returns the locked flag | body read (batch main-059) |
| `0x7000b397b0` | `0x40c` | 0 | builds the "QUESTS" "phase" list and resolves `"team_lookup"` entries; 289 lines | body read (batch main-059) |
| `0x7000b39bbc` | `0x110` | 1 | writes the `"hex_id_from"`/`"hex_id_to"` pair from +`0x5e8`/+`0x5ec` and returns 0 | body read (batch main-059) |
| `0x7000b39ccc` | `0xb8` | 0 | writes the `"attacker_id"`/`"defender_id"` rows and their scores from +`0x5e8`/+`0x5ec`; returns 0 | body read (batch main-059) |
| `0x7000b39d84` | `0xcc` | 0 | writes the `"terr_id_from"`/`"terr_id_to"` pair from +`0x5e8`/+`0x5ec`; returns 0 | body read (batch main-059) |
| `0x7000b39f20` | `0x10` | 0 | tail-calls `f_7000b39f30`, the `"SEL_TEAM_IDX"` team-select screen setup | body read (batch main-059) |
| `0x7000b39f30` | `0x5d8` | 1 | lays out the team-select panel: float constants into the +`0x578` window, resets "SEL_TEAM_IDX"/"SE... | body read (batch main-059) |
| `0x7000b3a6e8` | `0xb20` | 0 | builds the quest-map screen from `"STORY_ON"`/`"STORY_ATK_ID"` and shows `"SHOW_CAP_POPS"` popups; 779... | body read (batch main-059) |
| `0x7000b3b208` | `0x128` | 0 | refreshes `"QUESTS.QUEST.CAP_TALLY"`/`"FAN_TALLY"` and drains the list at +`0x5d8`; 1 trap site | body read (batch main-059) |
| `0x7000b3c0a0` | `0x450` | 3 | rebuilds the quest team table from `"QUESTS.TEAMS.TEAM[%d].team_id"` when +`0x5d8` is set; 306 lines | body read (batch main-059) |
| `0x7000b3cb28` | 0xc | 0 | returns the pointer at `x0`+`0xdaa`, the `"dd_QuestMap"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b3d4a0` | `0x10` | 0 | tail-calls `f_7000b3d4b0`, the `"PPROFILE_SELECTED"` player-profile screen setup | body read (batch main-059) |
| `0x7000b3d4b0` | `0x2cc` | 1 | lays out the player-profile panel: `"VIS_INDEX"` and the "BARINFO"/"RIGHTBARINFO" columns at +`0x7c8` | body read (batch main-059) |
| `0x7000b3d830` | `0x98` | 0 | reads `"leaderboard.page"`/`"leaderboard.total_pages"` from `"DD_STATISTICSD"` and returns 2 when missing | body read (batch main-059) |
| `0x7000b3d8c8` | `0x98` | 0 | near-duplicate of the `"leaderboard.total_pages"` reader at `0x7000b3d830`; returns 2 when the key is... | body read (batch main-059) |
| `0x7000b3d960` | `0x3c4` | 0 | fills leaderboard rows from `"leaderboard.player[%d].arena_player_id"` and `".pos"`; 268 lines | body read (batch main-059) |
| `0x7000b3dd58` | `0x88` | 0 | reads `"leaderboard.player[%d].user_id"` and returns 2 when it is absent; 1 trap site | body read (batch main-059) |
| `0x7000b3dde0` | `0x1ac` | 0 | compares each `"leaderboard_columns.column[%d].name"` against "eCheckRosters" with memcmp | body read (batch main-059) |
| `0x7000b3df8c` | `0x60` | 0 | reads the "leaderboard" sub-record and calls `f_70007e5188` with `x2`+`0x3e`; returns 0 | body read (batch main-059) |
| `0x7000b3e040` | `0x78` | 0 | reads `"leaderboard.player[%d].item_id"` and passes it to `f_7000a96738`; returns 0 | body read (batch main-059) |
| `0x7000b3e0b8` | `0x21c` | 0 | loads a leaderboard player row (`"roster_player_id"`/`"mlb_team_id"`) and clears the +`0xd0` member | body read (batch main-059) |
| `0x7000b3e2d4` | `0xcc` | 0 | allocates `0x57` bytes, strcpy's a buffer and reads the `"leaderboard.player.vcount"` count | body read (batch main-059) |
| `0x7000b3e3a0` | `0xd4` | 0 | writes the leaderboard query fields (`"sort_column"`, `"sort_order"`, "page") from +`0xa8` and returns 0 | body read (batch main-059) |
| `0x7000b3e5e0` | `0x254` | 0 | draws the stats leaderboard ("LIFETIME"/"CPU STATS"/"ONLINE STATS") and the "No qualifying player... | body read (batch main-059) |
| `0x7000b3e834` | 0xc | 0 | returns the pointer at `x0`+`0x689`, the `"dd_Statistics"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b3ef30` | `0x10` | 0 | tail-calls `f_7000b3ef40`, the `"PLAYER_TEXTURE"` player-card panel setup | body read (batch main-059) |
| `0x7000b3ef40` | `0x2c0` | 1 | lays out the player-card panel with "NAME"/"POSITION"/"RANK"/"TEAMID" fields at +`0xa18`; 181 lines | body read (batch main-059) |
| `0x7000b3f200` | `0xe0` | 0 | reads the `"arena_cards"`/`"arena_card"` list under `"DD_DEF_DATA"` and returns 0 | body read (batch main-059) |
| `0x7000b3f2e0` | `0xe0` | 0 | reads `"roster_player_id"` under `"SELL_CARD"` and builds a "PlayerCard" via `f_70004d76d0` | body read (batch main-059) |
| `0x7000b3f3c0` | `0x490` | 0 | builds the card-detail rows (`"in_squad"`, "FEDCARD", "rank", `"first_name"`) from `"roster_player_id"`... | body read (batch main-059) |
| `0x7000b3f890` | `0x9c` | 0 | reads the "FEEDCARDS" "pages"/"page" count and returns 0 | body read (batch main-059) |
| `0x7000b3f92c` | `0xb4` | 0 | second "FEEDCARDS" page reader: same keys, 25 more loop ops before returning 0 | body read (batch main-059) |
| `0x7000b3fa40` | `0x3ac` | 0 | builds the `"ARENACARD%d"` filter labels from `"DD_DEF_FILTER"` and handles the `"Stick_Left"` input; 2... | body read (batch main-059) |
| `0x7000b3fdec` | `0xc0` | 0 | reads `"item_id"` then resolves the `"terr_id"` of the `"dd_QuestMap"` table and returns 0 | body read (batch main-059) |

</details>
<details>
<summary><code>0x7000b40000</code> – <code>0x7000b7ffff</code> · 520 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000b40028` | `0x4ec` | 0 | builds the draft-pick card list (`"display_position"`, "rank", `"rarity_id"`, `"ARENACARD%d"`); 347 lines | body read (batch main-059) |
| `0x7000b40514` | 0xc | 0 | returns the pointer at `x0`+`0x336`, the `"dd_PickDef"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b40b00` | `0x10` | 0 | tail-calls `f_7000b40b10`, the `"DEBUG_PLAYERCOUNT"` overlay setup | body read (batch main-059) |
| `0x7000b40b10` | `0x220` | 1 | lays out the debug player-count label (`"DEBUG_PLAYERCOUNT"`, "NODATA") at +`0xb88`; 141 lines | body read (batch main-059) |
| `0x7000b40f68` | `0xc8` | 0 | maps the state at +`0x2c0` (6/4/3) to a `"KOTH_LaunchGame"`/`"Head2Head_MatchFailed"` focus switch; ret... | body read (batch main-059) |
| `0x7000b41030` | `0x40` | 0 | writes the `"KOTH_MAIN"` record into the caller's `x3` buffer via `f_70007dc2bc`; returns 0 | body read (batch main-059) |
| `0x7000b41070` | `0xbc` | 0 | KOTH game prep: reuses the object from `f_70008e0510`, calls `f_70008cc46c` and allocates via operato... | body read (batch main-059) |
| `0x7000b41394` | `0x108` | 0 | formats "DEBUG: Total Players [%u]" with sprintf and pushes it into the label objects | body read (batch main-059) |
| `0x7000b4149c` | 0xc | 0 | returns the pointer at `x0`+`0xc19`, the `"koth_Main"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b41bb0` | `0x10` | 0 | tail-calls `f_7000b41bc0`, the `"DOWNSTAIRS_CHAPTER_PROGRESS"` label setup | body read (batch main-059) |
| `0x7000b41bc0` | `0xe0` | 1 | fills the stair-progress labels (`"UPSTAIRS_CHAPTER_PROGRESS"`, `"STAIRS_STATUS"`) into `x1`+`0x138`; 61... | body read (batch main-059) |
| `0x7000b41ca0` | `0x224` | 0 | loads the "DATA_S" captain cards ("DATA_S_CAPTAIN_CARD", "storylines") for a "storylines_group_id... | body read (batch main-059) |
| `0x7000b41ec4` | `0x4c` | 0 | reads the `"downstairs_unlocked"` flag of `"DATA_S"` and converts it to a 32-bit value | body read (batch main-059) |
| `0x7000b420e0` | `0x100` | 0 | reads `"downstairs_unlocked"` of `"DATA_S"` and feeds the label objects via `f_7000df0e34`/`f_7000df0dd4` | body read (batch main-059) |
| `0x7000b421e0` | 0xc | 0 | returns the pointer at `x0`+`0x94a`, the `"Jeter_ChapterSelect"` name string (vtable slot 4) | body read (batch main-059) |
| `0x7000b427d0` | `0x23c` | 1 | slot 361 widget binder: stores the countdown and episode values at +`0xdc8`+`0x54`/+`0x64` and calls f_... | body read (batch main-060) |
| `0x7000b42a0c` | `0x310` | 0 | registers the storyline progress keys (storyline_id, episode_id, DATA_PG_NEXT_EPISODE/CHAPTER); 2... | body read (batch main-060) |
| `0x7000b42d1c` | `0xc4` | 0 | the DATA_C branch of that storyline registration; 58 lines, one trap site, always returns 0 | body read (batch main-060) |
| `0x7000b42de0` | `0x830` | 0 | builds the SinglesMissionSet criteria tree (GroupId, SetsId, StartDate, moment_ids) and calls f_7... | body read (batch main-060) |
| `0x7000b43610` | `0x394` | 0 | serialises the baseball Situation block (inning, inningIsTop, balls, version) from the object at... | body read (batch main-060) |
| `0x7000b43a80` | `0xb8` | 1 | reads the Games_List array at +`0xfd0` and runs the moment evaluators `f_7000b44590` and `f_7000b44af0`... | body read (batch main-060) |
| `0x7000b43bd8` | `0x1a8` | 0 | reads DATA_PG_NEXT_EPISODE/CHAPTER through the +`0x698` and +`0x7e8` node pointers and publishes epis... | body read (batch main-060) |
| `0x7000b43e00` | `0x1f0` | 0 | writes mission_id under DATA_SL_PROG/Mission for the DATA_PG_CURRENT_EPISODE entry | body read (batch main-060) |
| `0x7000b44418` | `0x178` | 0 | resolves the Storylines Jeter_PostGame asset path and compares names with strcasecmp; 102 lines,... | body read (batch main-060) |
| `0x7000b44590` | `0x380` | 2 | evaluates a moment response: writes response, moment, success, winning_totals and large_texture | body read (batch main-060) |
| `0x7000b44910` | `0x1e0` | 2 | builds the REWARD%d reward rows (type, item_type, display, use_bar) for the moment result; trap=3 | body read (batch main-060) |
| `0x7000b44af0` | `0x22c` | 1 | stores the PG_SINGLES_MOMENT_CRITERIA goals/criteria/status and tail-chains into `f_7000b44d1c` | body read (batch main-060) |
| `0x7000b44d1c` | 0xc | 1 | returns `x0` advanced by `0x2d3`, the Jeter_PostGame label pointer | body read (batch main-060) |
| `0x7000b454a0` | `0xa8` | 1 | slot 362 binder: builds the OUTRO_STATUS label struct at +`0xeb8` and calls `f_7000df0950` | body read (batch main-060) |
| `0x7000b45548` | `0xd4` | 0 | writes the storyline_group and downstairs_unlocked keys into DATA_G/DATA_C, reading the int at +0... | body read (batch main-060) |
| `0x7000b4561c` | `0x4c` | 0 | reads episode_id from the node at +`0x7e8` and writes the int at its +0x8 field | body read (batch main-060) |
| `0x7000b45668` | `0x68` | 0 | reads the group_ids array at +`0xb8` and builds its locked rows through `f_7000b47930` | body read (batch main-060) |
| `0x7000b456d0` | `0x350` | 0 | builds the SinglesMissionGroup list: reads group_ids at +`0xb8` and fills the TEGAMES rows via f_70... | body read (batch main-060) |
| `0x7000b45a20` | `0x90` | 0 | reads set_ids at +`0xd0` and fills the reward rows through `f_7000b47460` and `f_7000b47560` | body read (batch main-060) |
| `0x7000b45ab0` | `0x580` | 0 | writes the SinglesMissionProgress table by snprintf-ing mission_id keys under DATA_SL_PROG/Mission | body read (batch main-060) |
| `0x7000b46030` | `0x394` | 0 | second copy of the Situation serializer at `0x7000b43610`: same inning/balls/inningIsTop fields fro... | body read (batch main-060) |
| `0x7000b463c4` | `0x188` | 0 | reads has_outro and side_quest from DATA_C for the current episode | body read (batch main-060) |
| `0x7000b4654c` | `0x6c` | 0 | parses the value tag with `f_70009dc920` into +`0x9c` | body read (batch 092) |
| `0x7000b465c0` | `0x50` | 0 | clamps the int at +`0x1d4` to at most 10 and stores it as MOMENT_INDEX at +`0x9c` | body read (batch main-060) |
| `0x7000b46610` | `0x4a8` | 0 | builds the episode SINGLES_MOMENT_CRITERIA response from the episode_number and side_quest keys | body read (batch main-060) |
| `0x7000b46ab8` | `0x14c` | 0 | reads has_side_quest for the chapter through the DATA_G/DATA_C pair | body read (batch main-060) |
| `0x7000b46c04` | `0x98` | 0 | registers the reward item as DATA_C_ACCOLADE_CARD | body read (batch main-060) |
| `0x7000b46c9c` | `0xb4` | 0 | registers the side_quest_reward item as DATA_SQ_CARD | body read (batch main-060) |
| `0x7000b46d58` | `0x13c` | 0 | reads outro_locked and the SIDE_QUEST_INDEX status from DATA_C and reports the lock state | body read (batch main-060) |
| `0x7000b46f20` | `0x80` | 0 | consumes the +`0x308` CHAPTER_INDEX flag: clears it and returns 1 when it was set | body read (batch main-060) |
| `0x7000b47058` | `0xa8` | 1 | constructor init: zeroes +`0xac`, +`0xb0`, +`0x98` and +`0x100` and stores the 10051-10054 id list | body read (batch main-060) |
| `0x7000b47288` | `0x90` | 0 | slot 7: reads MOMENT_INDEX, stores it into the mode state, then calls `f_70009b8d18` and `f_70005e6b40` | body read (batch main-060) |
| `0x7000b47318` | `0x148` | 0 | slot 8 row binder: reads the outro_watched and episode status from DATA_C and tests it against 3 | body read (batch main-060) |
| `0x7000b47460` | `0x100` | 3 | REWARD%d row serializer: compares the pair at +`0x100` and writes reward, type and display | body read (batch main-060) |
| `0x7000b47560` | `0x3d0` | 1 | the use_bar variant of that REWARD%d serializer; reads the mode object at +`0xfd0`, 268 lines | body read (batch main-060) |
| `0x7000b47930` | `0x320` | 1 | builds a lock row: reads locked and timed, filling lock_description, time_text and texture_small | body read (batch main-060) |
| `0x7000b47c50` | `0x168` | 1 | allocates a `0x70`-byte moment node and fills large_texture plus SINGLES_MOMENT_DATA | body read (batch main-060) |
| `0x7000b47db8` | `0x118` | 1 | iterates the Games_List at +`0xfd0` and fills the moment criteria rows via `f_7000b47c50` and f_7000b... | body read (batch main-060) |
| `0x7000b47ed0` | 0xc | 0 | returns `x0` advanced by `0x743`, the Jeter_MomentsMap label pointer | body read (batch main-060) |
| `0x7000b484c0` | `0x350` | 1 | slot 363 board-space binder: writes the SPACE_* fields at +`0x128` and calls `f_7000df0950`; one trap | body read (batch main-060) |
| `0x7000b48810` | `0x564` | 0 | loads the coachs_run board from DATA_CR (max_spaces, remaining_moves, peanuts) and applies the st... | body read (batch main-060) |
| `0x7000b48d74` | `0x64` | 0 | writes current_space_id from +`0xe0` and selected_space_id from +`0xf8` | body read (batch main-060) |
| `0x7000b48dd8` | `0x30` | 0 | writes selected_space_id from the int at +`0x2c4` | body read (batch main-060) |
| `0x7000b48e08` | `0xd4` | 0 | writes challenge_id from +`0x1100` plus the in_game_state and sweeper_next_space_type keys | body read (batch main-060) |
| `0x7000b48edc` | `0x70` | 0 | copies remaining_moves from coachs_run into the MOVES_LEFT key | body read (batch main-060) |
| `0x7000b48f4c` | `0x78` | 0 | copies the end_reason value into the END_REASON key, reading it through `f_70007dbf20` | body read (batch main-060) |
| `0x7000b48fcc` | `0x78` | 0 | reads sweeper_peanut_penalty and stores it as peanut_percentage | body read (batch main-060) |
| `0x7000b49044` | `0x48` | 0 | writes the PEANUT_GAIN amount read through `f_70009dc920` into peanut_amount | body read (batch main-060) |
| `0x7000b4908c` | `0x1a4` | 0 | resolves the mystery space type and awards the NEW_PERK item | body read (batch main-060) |
| `0x7000b49230` | `0x98` | 0 | writes perk_id from +`0x2e4` and the TELEM_ITEM_SOURCE source value | body read (batch main-060) |
| `0x7000b492c8` | `0x7c` | 0 | writes treasure_id from +`0x2e8` and the GAMEPLAY_TYPE/gameplay_type pair | body read (batch main-060) |
| `0x7000b49344` | `0x98` | 0 | the yip_id counterpart of the item-source writer: int at +`0x2e0` into TELEM_ITEM_SOURCE | body read (batch main-060) |
| `0x7000b49440` | `0x8a0` | 0 | second SinglesMissionSet criteria builder, this one out of the +`0x318` subtree; 586 lines | body read (batch main-060) |
| `0x7000b49ce0` | `0x1d4` | 0 | parses the AVATAR token: branches on the count being 1, atoi's the id, then calls `f_7000b50410` | body read (batch main-060) |
| `0x7000b49eb4` | `0x108` | 0 | ENEMY twin of the AVATAR parser: atoi's the id and calls `f_7000a8e694` | body read (batch main-060) |
| `0x7000b4a060` | `0x2a0` | 0 | reads the bits string from DATA_CR, atoi's it and writes the bitfield through `f_7001539890` | body read (batch main-060) |
| `0x7000b4a310` | `0x710` | 0 | large AVATAR-path builder: strlen's the input, allocates, memmoves and records DE_INDEX; 505 lines | body read (batch main-060) |
| `0x7000b4aa20` | `0x6a8` | 0 | ENEMY twin of `0x7000b4a310`: same strlen/allocate/memmove path for the enemy id, 478 lines | body read (batch main-060) |
| `0x7000b4c040` | `0x560` | 0 | draws the zone_sweeper_yips reward: picks from possible_yips and appends NEW_YIP into yip_inventory | body read (batch main-060) |
| `0x7000b4c5a0` | `0x560` | 1 | perk twin of `0x7000b4c040`: picks zone_sweeper_perks and appends NEW_PERK into perk_inventory | body read (batch main-060) |
| `0x7000b4cb08` | `0x154` | 0 | loads the zone sweepers challenge node and its stadiums, opponents and mini_bosses lists by ENEMY... | body read (batch main-060) |
| `0x7000b4ceb4` | `0x3b8` | 0 | builds the ZoneSweeperEncounter record (challenge_id, map_id, zone_sweeper_challenged_user) with... | body read (batch main-060) |
| `0x7000b4d26c` | `0x718` | 0 | writes the DiamondQuestChallengeEnd telemetry: challenge_id, challenge_type, map_id, moment_id, i... | body read (batch main-060) |
| `0x7000b4d984` | `0x64` | 1 | adds the PEANUT_GAIN amount into the wallet object at +`0x318` via `f_7000a280fc` | body read (batch main-060) |
| `0x7000b4dc80` | `0x898` | 0 | slot 6 board init: memset's the board state and parses the AVATAR and ENEMY tokens; 610 lines | body read (batch main-060) |
| `0x7000b4e54c` | `0x528` | 0 | slot 8 row binder: formats the reward rows as PERK%d, YIP%d and EXPIRED_YIP%d from type_id | body read (batch main-060) |
| `0x7000b4ea74` | `0x1dc` | 1 | writes the card fields (type_id, series_id, rarity_id, quick_sell_value) and tail-calls `f_7000a63c90` | body read (batch main-060) |
| `0x7000b4ec50` | `0x170` | 1 | serialises perk_inventory and yip_inventory as PERK%d and YIP%d entries | body read (batch main-060) |
| `0x7000b4edc0` | `0xf0` | 1 | serialises expired_yips into EXPIRED_YIPS rows formatted EXPIRED_YIP%d | body read (batch main-060) |
| `0x7000b4eeb0` | `0x810` | 1 | large SINGLES_MOMENT_CRITERIA builder: allocates the MOMENT_DATA node and writes the reward rows... | body read (batch main-060) |
| `0x7000b4f6c0` | `0x200` | 1 | reads the stadiums and teams lists under challenge and awards STADIUM_BASE_CARD or STADIUM_RARE_CARD | body read (batch main-060) |
| `0x7000b4f8c0` | `0x27c` | 1 | fills the numbered ZONE_SWEEPER_REWARD, PERK and YIP rows from the zone_sweepers node | body read (batch main-060) |
| `0x7000b4fe40` | `0x200` | 1 | picks a moment from the moments list for a space_index, using rand | body read (batch main-060) |
| `0x7000b50040` | `0x200` | 1 | team twin of `0x7000b4fe40`: picks a team and stadium_id for the space_index with rand | body read (batch main-060) |
| `0x7000b50240` | `0x1d0` | 1 | walks the challenge opponents and mini_bosses and emits the NEW_REWARD rows for the gameplay type | body read (batch main-060) |
| `0x7000b50730` | `0x148` | 1 | rolls drop_rate against rand() to decide whether a NEW_REWARD is handed out | body read (batch main-060) |
| `0x7000b50878` | 0xc | 0 | returns `x0` advanced by `0x2fd`, the CoachsRun_GameBoard label pointer | body read (batch main-060) |
| `0x7000b50ec0` | `0x26c` | 1 | slot 364 counters binder: writes NUM_BASE_CARDS through NUM_ATTEMPTS at +`0x318` and calls `f_7000df`... | body read (batch main-060) |
| `0x7000b5112c` | `0x124` | 0 | writes filter_team_id from +`0xac` and fills the challenges and team_filters rows | body read (batch main-060) |
| `0x7000b51250` | `0x94` | 0 | writes selected_challenge_id from +`0xa4` and the END_REASON end_reason value | body read (batch main-060) |
| `0x7000b512ec` | `0x1d4` | 0 | loads the CURRENT_CHALLENGE node under DATA_CHALLENGES and its started flag; returns 2 | body read (batch main-060) |
| `0x7000b514c0` | `0x138` | 0 | reads the active challenge id at +`0x1100` and compares it with the CURRENT_CHALLENGE started flag | body read (batch main-060) |
| `0x7000b51820` | `0x1a0` | 0 | slot 8 row binder for squad_type: reads the CURRENT_CHALLENGE record and feeds the row widgets | body read (batch main-060) |
| `0x7000b519c0` | `0x1ec` | 1 | walks the guaranteed_reward rewards and emits BASECARD%d and RARECARD%d rows from base_card and r... | body read (batch main-060) |
| `0x7000b51bac` | 0xc | 0 | returns `x0` advanced by `0xd31`, the CoachsRun_SelectionMenu label pointer | body read (batch main-060) |
| `0x7000b521a0` | `0xc0` | 1 | slot 365 binder: stores the PERKHASH and YIPHASH strings (`0x40` bytes) at +`0x428` and calls f_7000d... | body read (batch main-060) |
| `0x7000b52260` | `0x220` | 0 | initialises the coachs_cart: writes peanuts and the CARD%d concession rows, tagged TELEM_INITIALI... | body read (batch main-060) |
| `0x7000b52480` | `0x13c` | 0 | writes concession_id (+`0x98`) and cost (+`0x9c`) and pushes a new concession entry onto a vector | body read (batch main-060) |
| `0x7000b525bc` | `0x120` | 1 | applies a cart purchase: clears +`0xa0` and the +`0x98` cost and writes the SELECTED_CONCESSION row a... | body read (batch main-060) |
| `0x7000b526dc` | `0x60` | 0 | reads SELECTED_CONCESSION and copies its id into +`0xa4` | body read (batch main-060) |
| `0x7000b52750` | `0x624` | 0 | builds the CoachsCartVisit telemetry: peanut wallet in/out, peanuts_spent and perks_purchased | body read (batch main-060) |
| `0x7000b52e1c` | `0x12c` | 0 | slot 8 binder: formats the owned perks and yips as PERK%d and YIP%d and hands them to `f_7000df0fd0` | body read (batch main-060) |
| `0x7000b52f48` | 0xc | 0 | returns `x0` advanced by `0x3b4`, the CoachsRun_Concessions label pointer | body read (batch main-060) |
| `0x7000b533f8` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b0f60`: a single tail call to free, no body of its own | body read (batch main-061) |
| `0x7000b53540` | `0x2a4` | 1 | fills a HUD block at `x0`+`0x5d8` with encoded float immediates and the PERK_HASH/YIP_HASH/TREASURE_H... | body read (batch main-061) |
| `0x7000b537e4` | `0x17c` | 0 | reads the challenge data drop_rate_mods table (ENEMY_TYPE, moment_id, type keys) into the challen... | body read (batch main-061) |
| `0x7000b53960` | `0x80` | 0 | debug-score path: reads the DEBUG_SCORE_POST flag through `f_70007df6f8`/`f_70007dbf20` and calls f_7... | body read (batch main-061) |
| `0x7000b539e0` | `0x394` | 0 | restores a saved Situation (balls, inning, inningIsTop, version, data) into the live game state t... | body read (batch main-061) |
| `0x7000b53d74` | `0x3e4` | 0 | sets up the Diamond Dynasty game from HOME_TEAM/AWAY_TEAM and ARENA_HOME_TEAM/ARENA_AWAY_TEAM; re... | body read (batch main-061) |
| `0x7000b541cc` | `0x814` | 0 | builds the DiamondQuestChallengeStart payload from challenge_id/challenge_type/map_id/perks_equip... | body read (batch main-061) |
| `0x7000b54a18` | 0x4 | 1 | vtable slot 0 thunk for the CoachsRun_DifficultySelect class: tail-calls the class constructor/de... | body read (batch main-061) |
| `0x7000b54a44` | `0x78` | 0 | virtual setter for the DEBUG_SCORE_POST option: reads the key through `f_70007dbf20` and stores the... | body read (batch main-061) |
| `0x7000b54abc` | `0x284` | 0 | slot 8 data loader: walks ENEMY_TYPE/STADIUM, formats PERK%d, YIP%d and TREASURE%d keys and fills... | body read (batch main-061) |
| `0x7000b54d40` | `0x170` | 1 | reads the perks and yips arrays of the challenge and registers each entry under the PERK%d and YI... | body read (batch main-061) |
| `0x7000b54eb0` | `0x1f0` | 1 | reads the guaranteed_reward block and expands base_card/rare_card into BASECARD%d and RARECARD%d... | body read (batch main-061) |
| `0x7000b550a0` | `0xcc` | 1 | expands the rewards_earned array into TREASURE%d reward entries on the challenge reward list | body read (batch main-061) |
| `0x7000b5516c` | `0x134` | 1 | appends the goal whose criterion text is "Take the lead before running out of outs" to the moment... | body read (batch main-061) |
| `0x7000b552a0` | 0xc | 0 | class-name getter: returns `x0`+`0x62a`, the `"CoachsRun_DifficultySelect"` string | body read (batch main-061) |
| `0x7000b552d0` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b10f0`: one tail call to free | body read (batch main-061) |
| `0x7000b552d4` | `0x248` | 0 | `std::string` table slot 2: bounds-checks `x3` against the +`0x18` length, then rebuilds the string via... | body read (batch main-061) |
| `0x7000b5551c` | `0x160` | 1 | string table slot 3: repeats the +`0x18` length check, then converts/moves the stored string throug... | body read (batch main-061) |
| `0x7000b55750` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1168`: one tail call to free | body read (batch main-061) |
| `0x7000b55890` | `0xd4` | 1 | fills the goal-reward panel slots (GOAL_REWARD_TYPE, GOAL_REWARD_HASH, TREASURE_HASH at +0x0/+0x1... | body read (batch main-061) |
| `0x7000b55964` | `0x88` | 0 | loads the DATA_C challenge entry, then calls `f_7000b55e00` for goal rewards and `f_7000b55f10` for r... | body read (batch main-061) |
| `0x7000b559ec` | `0xec` | 0 | run-end handler: reads end_reason and WIN_SEQUENCE through the DATA_C getters and applies the RET... | body read (batch main-061) |
| `0x7000b55b48` | 0x4 | 1 | vtable slot 0 thunk for the CoachsRun_Rewards class: tail-calls `f_70007e10f0` | body read (batch main-061) |
| `0x7000b55b78` | `0x288` | 0 | slot 8 loader: walks the goals/goal list reading stubs and item_id, emitting GOAL_REWARD%d and TR... | body read (batch main-061) |
| `0x7000b55e00` | `0x110` | 1 | per-goal reader: takes each goal item id and writes the GOAL_REWARD%d reward rows through f_70007... | body read (batch main-061) |
| `0x7000b55f10` | `0xe4` | 1 | reads the rewards_earned array of a challenge and appends one TREASURE%d reward per entry | body read (batch main-061) |
| `0x7000b55ff4` | 0xc | 0 | class-name getter: returns `x0`+`0xb10`, the `"CoachsRun_Rewards"` string | body read (batch main-061) |
| `0x7000b56024` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1280`: one tail call to free | body read (batch main-061) |
| `0x7000b56028` | `0x248` | 0 | `std::string` table slot 2 of vtable `0x70021b1280`: length check against +`0x18`, then strlen/memmove... | body read (batch main-061) |
| `0x7000b56270` | `0x160` | 1 | string table slot 3 of vtable `0x70021b1280`: converts/moves the string at +`0x18` with strlen, memmo... | body read (batch main-061) |
| `0x7000b564a4` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b12f8`: one tail call to free | body read (batch main-061) |
| `0x7000b56da0` | `0x188` | 1 | music-category panel builder: fills NUM_ROWS/CURRENT_ROW/CATEGORY_INX/TITLE_STR/PAGE_STR in the b... | body read (batch main-061) |
| `0x7000b56f28` | `0x4b4` | 0 | AudioUnlockables slot 8: formats each unlock progress with snprintf "%d / %d" and fills the list... | body read (batch main-061) |
| `0x7000b578e0` | `0x3b0` | 0 | AudioUnlockables slot 6 (menu enter): rebuilds the unlockable list via `f_70009b69f8`/`f_70009a6f6c`... | body read (batch main-061) |
| `0x7000b57c90` | `0x7c` | 1 | vtable handler: caches +`0x98` into +`0xa0`, fires AudioUnlockables | body read (batch 092) |
| `0x7000b57e5c` | 0xc | 0 | class-name getter: returns `x0`+`0x337`, the "AudioUnlockables" string | body read (batch main-061) |
| `0x7000b57e8c` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b14d0`: one tail call to free | body read (batch main-061) |
| `0x7000b57fbc` | `0x14` | 2 | vector range helper: passes the element base at +`0x4c0` to `f_700000e650` and then tail-calls f_7000... | body read (batch main-061) |
| `0x7000b58140` | `0x714` | 0 | builds the HList::ScheduledGames list from mini_season SEASON data, reading the stats avg_leader/... | body read (batch main-061) |
| `0x7000b58870` | `0xa0` | 0 | TABLE::NextGame handler: atoi's the argument, resolves the game through the DiamondDynasty table... | body read (batch main-061) |
| `0x7000b58910` | `0x10c` | 0 | button_held handler: checks the pad byte at +`0x11b` and strcmp's the requested button name against... | body read (batch main-061) |
| `0x7000b58a1c` | `0x10c` | 0 | reads mini_season.schedule.game for the current day into the mode state; returns early when the +... | body read (batch main-061) |
| `0x7000b58cb0` | `0x318` | 0 | writes a mini-season challenge result: fills MINI_CHAL_DATA with run_id, challenge, theme_id, res... | body read (batch main-061) |
| `0x7000b58fc8` | `0xe8` | 0 | applies a cpu_sim_day simulation: reads num_games and user_win and stores the USERWIN result into... | body read (batch main-061) |
| `0x7000b590b0` | `0xa0` | 0 | builds the sim-day dialog: snprintf's "Sim %d days of the season" from the +`0x98` count, strcpy's... | body read (batch main-061) |
| `0x7000b59160` | `0x3b8` | 1 | fills the opponent card at +`0xba8` with MY_TEAM_INDEX/OPP_TEAM_ID/OPP_LOGO/OPP_TABLE_LOGO/OPP_INDE... | body read (batch main-061) |
| `0x7000b5954c` | 0x4 | 1 | vtable slot 0 thunk for the dd_MiniSeasonMain class: tail-calls `f_70007e10f0` | body read (batch main-061) |
| `0x7000b59574` | `0xb0` | 0 | dd_MiniSeasonMain slot 6 (menu enter): reinitialises the schedule container at +`0xf60` and clears... | body read (batch main-061) |
| `0x7000b59624` | `0x84` | 0 | dd_MiniSeasonMain slot 7 (menu leave): calls `f_700090bfb0` and `f_70008c5db8`, then tail-calls f_700... | body read (batch main-061) |
| `0x7000b596a8` | `0xad4` | 0 | slot 8 loader: expands the schedule templates (mini_season.schedule.day[%d].game[%d].away_team/ho... | body read (batch main-061) |
| `0x7000b5a1e4` | 0xc | 0 | class-name getter: returns `x0`+`0x96e`, the `"dd_MiniSeasonMain"` string | body read (batch main-061) |
| `0x7000b5a214` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b16d8`: one tail call to free | body read (batch main-061) |
| `0x7000b5a344` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1740`: one tail call to free | body read (batch main-061) |
| `0x7000b5a348` | `0x248` | 0 | `std::string` table slot 2 of vtable `0x70021b1740`: length check against +`0x18`, then strlen/memmove... | body read (batch main-061) |
| `0x7000b5a590` | `0x160` | 1 | string table slot 3 of vtable `0x70021b1740`: converts/moves the string at +`0x18` with strlen, memmo... | body read (batch main-061) |
| `0x7000b5a7c4` | 0x4 | 0 | deleting-destructor thunk of the tree-node vtable `0x70021b17b8`, whose slot 2 compares +`0x18` and a... | body read (batch main-061) |
| `0x7000b5a8bc` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b17f8`: one tail call to free | body read (batch main-061) |
| `0x7000b5a908` | `0xa8` | 0 | second TABLE::NextGame handler: atoi's the argument, calls `f_70009062fc` on the DiamondDynasty tab... | body read (batch main-061) |
| `0x7000b5a9b0` | `0x708` | 1 | loads the mini-season leaderboard: reads avg_leader and era_leader and formats AVG_CARD%d rows fr... | body read (batch main-061) |
| `0x7000b5b0d8` | `0x88` | 0 | reads mini_season.user_advanced into a local and returns whether the user advanced | body read (batch main-061) |
| `0x7000b5b160` | `0x300` | 0 | second MINI_CHAL_DATA writer: walks challenge.vcount and the times array and stores the run_id/ch... | body read (batch main-061) |
| `0x7000b5b470` | `0x2ac` | 1 | fills the team card at +`0xdf8` with MY_TEAM_INDEX/OPP_TEAM_ID/HOME_AWAY/DIFF_NAME/HAS_LOGO/TEAM_LO... | body read (batch main-061) |
| `0x7000b5b74c` | 0x4 | 1 | vtable slot 0 thunk for the dd_MiniSeasonPlayoffs class: tail-calls `f_70007e10f0` | body read (batch main-061) |
| `0x7000b5b774` | `0x24` | 0 | dd_MiniSeasonPlayoffs slot 6: calls `f_70007df4cc` and then tail-calls the leaderboard loader f_700... | body read (batch main-061) |
| `0x7000b5b798` | `0x40` | 0 | dd_MiniSeasonPlayoffs slot 7: releases the schedule container at +`0xf60` through `f_70008d82b0` when... | body read (batch main-061) |
| `0x7000b5b7d8` | `0x488` | 0 | slot 8 loader: walks mini_season.schedule.series/game and emits REWARD_CARD_%d rows for the playo... | body read (batch main-061) |
| `0x7000b5bc60` | 0xc | 1 | class-name getter: returns `x0`+`0xd5c`, the `"dd_MiniSeasonPlayoffs"` string | body read (batch main-061) |
| `0x7000b5bc90` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1918`: one tail call to free | body read (batch main-061) |
| `0x7000b5bdc0` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1980`: one tail call to free; shortest body in the gro... | body read (batch main-061) |
| `0x7000b5bdc4` | `0x248` | 0 | `std::string` table slot 2 of vtable `0x70021b1980`: length check against +`0x18`, then strlen/memmove... | body read (batch main-061) |
| `0x7000b5c00c` | `0x160` | 1 | string table slot 3 of vtable `0x70021b1980`: converts/moves the string at +`0x18` with strlen, memmo... | body read (batch main-061) |
| `0x7000b5c284` | `0x90` | 0 | reads CHAL_DATA challenge[%d].id and challenge[%d].name into the current-challenge slot; bails wh... | body read (batch main-061) |
| `0x7000b5c314` | `0xdc` | 0 | loads the selected challenge mission_id and theme_id and stores the 1/1 default pair at +`0xa0` | body read (batch main-061) |
| `0x7000b5c3f0` | `0x1cc` | 0 | expands each challenge mission item and type_id into REWARD_CARD_%d_%d reward names under CHAL_DATA | body read (batch main-061) |
| `0x7000b5c5bc` | `0x11c` | 0 | GAMES_FOCUSED handler: atoi's the value argument and stores the SEASON_FOCUSED game count | body read (batch main-061) |
| `0x7000b5c850` | `0x2a8` | 0 | compares each challenge[%d].seconds_played against the "Under a min" threshold and updates the ti... | body read (batch main-061) |
| `0x7000b5caf8` | `0x50` | 0 | setter: reads squad_type via `f_7000a14360` and stores the mini_run_id from +`0xfac` into the mode ob... | body read (batch main-061) |
| `0x7000b5cb48` | `0x58` | 0 | mini_run_id setter variant holding two trap sites: same squad_type read via `f_7000a14360` and the... | body read (batch main-061) |
| `0x7000b5cbb0` | `0x218` | 1 | fills the current-challenge panel at +`0xf88` with REWARD_CARD/CUR_CHALLENGE/GAME_LENGTH/SEASON_LEN... | body read (batch main-061) |
| `0x7000b5cf08` | `0x2c` | 0 | dd_MiniSeasonChallenges slot 6 reset: calls `f_70007df4cc`, zeroes the +`0x98` counter and stores the... | body read (batch main-061) |
| `0x7000b5cf34` | `0xb8` | 0 | slot 7 team selection: builds the DD_TEAM_INFO entry for the chosen team (Boston/Red Sox strings)... | body read (batch main-061) |
| `0x7000b5cfec` | `0x138` | 0 | slot 8 row builder: snprintf's REWARD_CARD_%d_%d per row and registers the label with `f_7000df108`... | body read (batch main-061) |
| `0x7000b5d124` | 0xc | 0 | class-name getter: returns `x0`+`0x9fb`, the `"dd_MiniSeasonChallenges"` string | body read (batch main-061) |
| `0x7000b5d154` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1b50`: one tail call to free | body read (batch main-061) |
| `0x7000b5d284` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1bb8`: one tail call to free | body read (batch main-061) |
| `0x7000b5d288` | `0x248` | 0 | `std::string` table slot 2 of vtable `0x70021b1bb8`: length check against +`0x18`, then strlen/memmove... | body read (batch main-061) |
| `0x7000b5d4d0` | `0x160` | 1 | string table slot 3 of vtable `0x70021b1bb8`: converts/moves the string at +`0x18` with strlen, memmo... | body read (batch main-061) |
| `0x7000b5d754` | `0x94` | 0 | builds the `"%s%d"` row key with snprintf and stores it through the DATA_C setter `f_7000a64520` | body read (batch main-061) |
| `0x7000b5d80c` | `0x7c` | 0 | atoi setter then DiamondDynasty lookup via `f_70009062fc` | body read (batch 092) |
| `0x7000b5d888` | `0x58` | 0 | mini_run_id setter variant with two trap sites: squad_type read via `f_7000a14360`, then the +`0xfac`... | body read (batch main-061) |
| `0x7000b5d8f0` | `0x274` | 1 | fills the selected-game panel at +`0x198` with SELECTED_GAME/USER_HOME_ON_DAY/OPP_SQUAD/OPP_RECORD/... | body read (batch main-061) |
| `0x7000b5dc20` | `0x75c` | 0 | dd_MiniSeasonGameDetails slot 6: reads mini_season.theme_id and the series[0].game[%d] home/away... | body read (batch main-061) |
| `0x7000b5e380` | `0x56c` | 0 | slot 8 loader: builds LINECARD%d rows from the series game home/away teams and mini_season.theme_id | body read (batch main-061) |
| `0x7000b5e8ec` | 0xc | 0 | class-name getter: returns `x0`+`0x98e`, the `"dd_MiniSeasonGameDetails"` string | body read (batch main-061) |
| `0x7000b5e91c` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1d10`: one tail call to free | body read (batch main-061) |
| `0x7000b5ea4c` | 0x4 | 0 | deleting-destructor thunk of vtable `0x70021b1d78`: one tail call to free | body read (batch main-061) |
| `0x7000b5ea50` | `0x248` | 0 | `std::vector<std::string>` copy-insert at slot 2: bounds-checks `x3` against the count at +`0x18`, then... | body read (batch main-062) |
| `0x7000b5eee0` | `0xa80` | 0 | builds the awards stats view: reads the int at +`0xfac` and emits the `"avg_leader"` rows with AVG_CA... | body read (batch main-062) |
| `0x7000b5f960` | `0x10` | 0 | one-line wrapper that tail-jumps into the AWARD_WINNER_LEADER_LOGO widget setup at `0x7000b5f970` | body read (batch main-062) |
| `0x7000b5f970` | `0x240` | 1 | slot 373: writes 2.0/32.0 doubles onto the +`0x368` award panel, then binds the AWARD_STAT_* and AW... | body read (batch main-062) |
| `0x7000b5fbe0` | 0x4 | 1 | destructor base of the dd_MiniSeasonAwards widget: tail-calls the shared widget teardown `f_70007e`... | body read (batch main-062) |
| `0x7000b5fc2c` | `0x42c` | 0 | slot 8: takes the int at `x1`+0x0 and composes the awards.stats.%s[%d].team_idx and awards.%s[%d].t... | body read (batch main-062) |
| `0x7000b60128` | 0xc | 0 | type-name accessor: returns `x0 + 0xc7c`, the address of the `"dd_MiniSeasonAwards"` literal | body read (batch main-062) |
| `0x7000b60158` | 0x4 | 0 | slot 1 of 6: frees this through free | body read (batch main-062) |
| `0x7000b60288` | 0x4 | 0 | slot 1 of vtable `0x70021b1ef0`: frees this through free | body read (batch main-062) |
| `0x7000b6028c` | `0x248` | 0 | second string-vector copy-insert (slot 2): +`0x18` size check then element relocation via strlen/me... | body read (batch main-062) |
| `0x7000b60818` | `0xd0` | 0 | parses int arg, reads +`0xc00` object, calls `f_7000b742d0` | body read (batch 093) |
| `0x7000b608e8` | `0x94` | 0 | resolves the "StadiumSelect" option via `f_700088e520` and reports the opponent starters, closers a... | body read (batch main-062) |
| `0x7000b609a0` | `0x10` | 0 | wrapper that tail-jumps into the CAPTAIN_NAME panel builder at `0x7000b609b0` | body read (batch main-062) |
| `0x7000b609b0` | `0x234` | 1 | slot 374: lays out the captain panel at +`0x4f8` with 2.0/32.0 doubles and binds TIME_LEFT, CAPTAIN... | body read (batch main-062) |
| `0x7000b60be4` | `0xbc` | 0 | "TimerDone" handler: zeroes an 8-byte vector, resolves the object at +`0xc00` and raises the event... | body read (batch main-062) |
| `0x7000b60ca0` | `0x90` | 2 | shared lookup of the "ArenaCoOpPitcherSelect" screen (2 callers): clears the handle, then f_70008... | body read (batch main-062) |
| `0x7000b60d30` | `0x1a0` | 0 | slot 8 of the ArenaCoOpPitcherSelect screen: starts the draw with `f_7000df0e34`(0,0), then f_7000d... | body read (batch main-062) |
| `0x7000b60f0c` | `0xd0` | 1 | reads the "DiamondDynasty" setting "PICKEDPITCHER" through `f_70007df6f8`/`f_70007dbf20` and follows... | body read (batch main-062) |
| `0x7000b60fdc` | `0x118` | 0 | slot 6 selection handler: clears +`0xa4`/+`0xa0` and maps the entry read through +`0x678` onto PITCHER1... | body read (batch main-062) |
| `0x7000b61184` | `0xd0` | 1 | pick-done callback: raises "PickDone" and shows FocusCard1/2/3 according to the `0xff`-masked index... | body read (batch main-062) |
| `0x7000b61254` | `0x24` | 0 | destructor: releases members then frees this | body read (batch 093) |
| `0x7000b61278` | 0xc | 0 | type-name accessor: returns `x0 + 0xe63`, where the "ArenaCoOpPitcherSelect" literal sits | body read (batch main-062) |
| `0x7000b612a8` | 0x4 | 0 | slot 1 of vtable `0x70021b2088`: frees this with free | body read (batch main-062) |
| `0x7000b613d8` | 0x4 | 0 | slot 1 of vtable `0x70021b20f0`: tail-call to free | body read (batch main-062) |
| `0x7000b61504` | `0x9c` | 0 | handles the `"ITEM_PICK"` event: reads `"PICK_SLOT"` through `f_70009dc920` and routes the pick through... | body read (batch main-062) |
| `0x7000b615a0` | `0xbc` | 0 | page change for the captain cards: reads `"CAPT_CUR_PAGE"` via `f_70009dc920` and rebuilds the CAPTCA... | body read (batch main-062) |
| `0x7000b61b50` | `0x10` | 0 | wrapper that tail-jumps into the STADIUM_NAME panel builder at `0x7000b61b60` | body read (batch main-062) |
| `0x7000b61b60` | `0x3a0` | 1 | slot 375: fills the stadium-select panel at +`0x828` with STADIUM_NAME/CITY/TEX, SLOT_TYPE, IS_SELE... | body read (batch main-062) |
| `0x7000b61f00` | `0xac4` | 0 | assembles the arena lineup request from the local and two remote card lists plus the pitcher slots | body read (batch main-062) |
| `0x7000b629c4` | `0xc0` | 0 | refreshes the CAPTINFO panel from captain_id and squad_type, including is_pitcher and CAPT_CUR_PA... | body read (batch main-062) |
| `0x7000b62a84` | `0x98` | 0 | fills the CAPTCARD slot: reads item_mlb_player_id for the selected squad_type card | body read (batch main-062) |
| `0x7000b62b1c` | `0x118` | 0 | captain timer handler: on "TimerDoneCapt" tests the +`0xaf` byte and sets up the button hints via f... | body read (batch main-062) |
| `0x7000b62c34` | `0x90` | 2 | shared lookup of the "ArenaCoOpSquadPicks" screen (2 callers): clears the handle then `f_700088e52`... | body read (batch main-062) |
| `0x7000b62cc4` | `0x57c` | 0 | slot 8 of the squad-picks screen: switches the "Ready!"/`"Waiting..."` state and labels the RP%d re... | body read (batch main-062) |
| `0x7000b632f0` | `0x200` | 1 | feeds one lineup entry: reads the "item" for the given position/role out of the DiamondDynasty data | body read (batch main-062) |
| `0x7000b634f0` | `0x98` | 1 | builds and runs the `"arena_coop.coop_picks"` service request through `f_70008dca00` | body read (batch main-062) |
| `0x7000b63588` | `0xb8` | 1 | builds and runs the `"arena_captains.info_coop"` service request, allocating a `0x20`-byte payload | body read (batch main-062) |
| `0x7000b63640` | `0xdc` | 1 | captain timer callback: stores `x2`&1 into +`0xac`+`x1` for slots 0..2 and re-renders the panel | body read (batch main-062) |
| `0x7000b63764` | `0x24` | 0 | destructor: releases members then frees this | body read (batch 093) |
| `0x7000b63788` | 0xc | 0 | type-name accessor: returns `x0 + 0x6b3`, the "ArenaCoOpSquadPicks" literal | body read (batch main-062) |
| `0x7000b637b8` | 0x4 | 0 | slot 1 of vtable `0x70021b23a0`: frees this | body read (batch main-062) |
| `0x7000b638e8` | 0x4 | 0 | slot 1 of vtable `0x70021b2408`: frees this with free | body read (batch main-062) |
| `0x7000b638ec` | `0x248` | 0 | third string-vector copy-insert (slot 2 of vtable `0x70021b2408`): size check at +`0x18`, strlen/memm... | body read (batch main-062) |
| `0x7000b63d68` | 0x4 | 0 | slot 1 of vtable `0x70021b2480`: tail-call to free | body read (batch main-062) |
| `0x7000b6406c` | `0xec` | 0 | reads the PXP_PICK_CURRENT selection and walks the "cards" array to grant the chosen P_PXP card | body read (batch main-062) |
| `0x7000b64158` | `0x394` | 0 | applies the PXP_FILTER (filter_position/filter_level) to the P_PXP card list and rebuilds dynamic... | body read (batch main-062) |
| `0x7000b645b0` | `0x24` | 0 | destructor: releases via `f_7000b6452c` then frees this | body read (batch 093) |
| `0x7000b645d4` | `0xe0` | 0 | slot 6 of dd_PXPModsInventory: toggles the SEARCH_FILTER bytes at +`0xa0` and rebuilds the filtered... | body read (batch main-062) |
| `0x7000b646b4` | `0x1b4` | 0 | slot 7: re-applies CC_FILTER with filter_position/filter_level looked up by name and refreshes th... | body read (batch main-062) |
| `0x7000b64870` | `0xd0` | 1 | expands the "cards" array into one PXPCARD%d row per card for the PXP inventory screen | body read (batch main-062) |
| `0x7000b64940` | 0xc | 0 | type-name accessor: returns `x0 + 0xb42` pointing at the `"dd_PXPModsInventory"` literal | body read (batch main-062) |
| `0x7000b64970` | 0x4 | 0 | slot 1 of vtable `0x70021b2588`: frees this through free | body read (batch main-062) |
| `0x7000b64aa0` | 0x4 | 0 | slot 1 of vtable `0x70021b25f0`: frees this | body read (batch main-062) |
| `0x7000b64aa4` | `0x248` | 0 | fourth string-vector copy-insert: +`0x18` size check and strlen/memmove element relocation (slot 2) | body read (batch main-062) |
| `0x7000b65008` | `0x108` | 0 | parses int argument then calls `f_7000a5aa60` | body read (batch 093) |
| `0x7000b65110` | `0x100` | 0 | parses int argument then calls `f_7000a5aa30` | body read (batch 093) |
| `0x7000b65210` | `0x10` | 0 | wrapper that tail-jumps into the DEF_ROTATION_STATE panel builder at `0x7000b65220` | body read (batch main-062) |
| `0x7000b65220` | `0x250` | 1 | slot 377: fills the rotation panel at +`0xb28` with DEF_ROTATION_STATE, DEF_ROTATION, OFF_ROTATION_... | body read (batch main-062) |
| `0x7000b65470` | `0x20c` | 1 | fills the challenge-goal table at +`0x90` from the Homerun Or Inning / Plate Appearance / Strike Ou... | body read (batch main-062) |
| `0x7000b6567c` | `0x50` | 0 | slot 6 of Co_Op_FindOpponents: clears the +`0x98` flag and rebuilds the list when the index is 1 or... | body read (batch main-062) |
| `0x7000b656d0` | `0x53c` | 0 | slot 8: draws the Fielding & Batting Order screen with FIELDING -/BATTING - rows over the two rot... | body read (batch main-062) |
| `0x7000b65c0c` | `0x90` | 4 | shared lookup (4 callers) of the `"Co_Op_FindOpponents"` screen: clears the handle then `f_700088e52`... | body read (batch main-062) |
| `0x7000b65e5c` | `0x24` | 0 | destructor: releases members then frees this | body read (batch 093) |
| `0x7000b65e80` | 0xc | 0 | type-name accessor: returns `x0 + 0x84f`, the `"Co_Op_FindOpponents"` literal | body read (batch main-062) |
| `0x7000b65eb0` | 0x4 | 0 | slot 1 of vtable `0x70021b2748`: frees this with free | body read (batch main-062) |
| `0x7000b65fe0` | `0x10` | 0 | wrapper that tail-jumps into the NUM_CAN_COLLECT panel builder at `0x7000b65ff0` | body read (batch main-062) |
| `0x7000b65ff0` | `0x110` | 1 | slot 378: writes CARD_TOTAL/CARD_INDEX/NUM_CAN_COLLECT/REWARD_ITEM into the reward panel at +`0x4b0` | body read (batch main-062) |
| `0x7000b66100` | `0x1d0` | 0 | requests a collection page: sends collection_id, page and per_page and stores DATA_C / DATA_C_CUR... | body read (batch main-062) |
| `0x7000b662d0` | `0x1f0` | 0 | walks the collection "items" array and marks each "available" entry while copying the collection_... | body read (batch main-062) |
| `0x7000b664c0` | `0x38c` | 0 | collects item_ids for the current page and runs the "ADVANCE" action on DATA_C_CURRENT | body read (batch main-062) |
| `0x7000b6684c` | `0xc4` | 0 | builds the owned_can_collect filter for the marketplace PLAYER_LIST and keeps the collection_id key | body read (batch main-062) |
| `0x7000b66910` | `0x430` | 0 | posts a marketplace order for listing_ids, walking the items and honouring is_instant, then store... | body read (batch main-062) |
| `0x7000b66d40` | `0xdc` | 0 | selects the DATA_C_CURRENT entry: maps the chosen row to its "item" in the DATA_C items array | body read (batch main-062) |
| `0x7000b66e48` | `0x150` | 0 | reads DATA_C.total_pages with atoi and stores the page count through the pointer at `x3` | body read (batch main-062) |
| `0x7000b67070` | `0x30` | 0 | destructor: releases via `f_7000b67018` then frees this | body read (batch 093) |
| `0x7000b670a0` | `0x2e4` | 0 | slot 6 of Collections_Details: applies the SET_FILTERS card/filter pair taken from the response | body read (batch main-062) |
| `0x7000b673b8` | `0x1f8` | 0 | slot 8: fills the DATA_C_REWARD_ITEM%d reward rows and the `"no_card"` placeholder of Collections_D... | body read (batch main-062) |
| `0x7000b675b0` | `0x100` | 1 | per-reward helper: reads the DATA_C_REWARD_ITEM%d entry and builds its item row | body read (batch main-062) |
| `0x7000b676b0` | `0x2ac` | 2 | handles the MARKETPLACE ORDER_RESULT: strcmp against "purchased"/`"not_purchased"` and updates the... | body read (batch main-062) |
| `0x7000b6795c` | 0xc | 0 | type-name accessor: returns `x0 + 0x549`, the `"Collections_Details"` literal | body read (batch main-062) |
| `0x7000b6798c` | 0x4 | 0 | slot 1 of vtable `0x70021b2908`: frees this through free | body read (batch main-062) |
| `0x7000b67990` | `0x248` | 0 | fifth copy-insert of the string vector (slot 2): +`0x18` size gate then strlen/memmove relocation | body read (batch main-062) |
| `0x7000b67e0c` | 0x4 | 0 | slot 1 of vtable `0x70021b2980`: tail-call to free | body read (batch main-062) |
| `0x7000b67f3c` | 0x4 | 0 | slot 1 of the container vtable `0x70021b29e8`: frees this with free | body read (batch main-062) |
| `0x7000b68034` | 0x4 | 0 | slot 1 of vtable `0x70021b2a28`: tail-call to free | body read (batch main-062) |
| `0x7000b68060` | `0x10` | 0 | wrapper that tail-jumps into the COLLECTED_CARD panel builder at `0x7000b68070` | body read (batch main-062) |
| `0x7000b68070` | `0xf0` | 1 | slot 379: sets the +`0x16` flag and binds COLLECTED_CARD/REWARD_CARD on the reward panel at +`0x528` | body read (batch main-062) |
| `0x7000b68160` | `0x228` | 0 | handles the ENTER_EVENT collection request: reads collection_id/collection_type and dispatches in... | body read (batch main-062) |
| `0x7000b683bc` | 0x4 | 1 | destructor base of Collections_LiveSeries_Celebrations: tail-calls `f_7000c11414` | body read (batch main-062) |
| `0x7000b683c0` | `0x24` | 0 | destructor: releases via `f_7000b683bc` then frees this | body read (batch 093) |
| `0x7000b683ec` | `0xfc` | 0 | slot 8: fills the CARD%d and REWARD_CARD%d rows of the celebrations panel at +`0x528` | body read (batch main-062) |
| `0x7000b684e8` | `0x10c` | 1 | reads GLOBAL_CELEBRATION team_id/division_id/league_id and stores the celebration filter | body read (batch main-062) |
| `0x7000b685f4` | 0xc | 0 | type-name accessor: returns `x0 + 0xb65`, the `"Collections_LiveSeries_Celebrations"` literal | body read (batch main-062) |
| `0x7000b68624` | 0x4 | 0 | slot 1 of vtable `0x70021b2ad0`: frees this through free | body read (batch main-062) |
| `0x7000b68628` | `0x248` | 0 | sixth string-vector copy-insert (slot 2): +`0x18` size check then strlen/memmove relocation | body read (batch main-062) |
| `0x7000b68aa4` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2b48`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b68bd4` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2bb0`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b68ccc` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2bf0`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b68cf0` | `0x10` | 0 | thin wrapper forwarding to `f_7000b68d00`, the function that uses `"AVAILABLE_CARD"` | body read (batch main-063) |
| `0x7000b68d00` | `0xf0` | 1 | UI data slot 380: writes the `"AVAILABLE_CARD"`/`"LOCKED_CARD"` labels and the value 1 into the objec... | body read (batch main-063) |
| `0x7000b68df0` | `0x200` | 0 | request handler that fills "collection_id"/"division_id" and lists the "available" entries of "C_... | body read (batch main-063) |
| `0x7000b68ff0` | `0xd0` | 0 | request handler reading `"item_id"` plus the item's +`0xa8` byte and +`0xb8` pointer before the lookup... | body read (batch main-063) |
| `0x7000b690c0` | `0x534` | 0 | builds the multi-collection answer: collects "collection_ids" and "item_ids" into the "C_ITEMS" "... | body read (batch main-063) |
| `0x7000b69614` | `0x44` | 0 | copies argument string to +`0xa8` using strlen result | body read (batch 093) |
| `0x7000b696f8` | `0x24` | 0 | destructor: releases via `f_7000b6969c` then frees this | body read (batch 093) |
| `0x7000b69780` | `0xfc` | 0 | slot 8: formats the `"C_AVAILABLE%d"`/`"C_LOCKED%d"` label pair for the collection row | body read (batch main-063) |
| `0x7000b6987c` | 0xc | 0 | returns the embedded `"Collections_LiveSeries"` name pointer at `x0`+`0x2cd` | body read (batch main-063) |
| `0x7000b698ac` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2cf8`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b698b0` | `0x248` | 0 | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | body read (batch main-063) |
| `0x7000b69af8` | `0x160` | 1 | string table slot 3 of 6: length-checked string assign using strlen/memmove, called by `0x7000b698b0` | body read (batch main-063) |
| `0x7000b69d2c` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2d70`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b69e5c` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2dd8`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b69f54` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2e18`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6a040` | `0x2a0` | 0 | builds a paged collection answer from `"collection_id"`, "page" and `"per_page"`, with `"CARD%d"` rewar... | body read (batch main-063) |
| `0x7000b6a2e0` | `0x94` | 0 | walks the "leagues"/"divisions"/"teams" tables for a `"C_LIVE"` request and hands each team to f_70... | body read (batch main-063) |
| `0x7000b6a374` | `0x2e0` | 0 | maps a division name (`"al_east"` to `"nl_west"`) to its table entry and builds the AL/NL split | body read (batch main-063) |
| `0x7000b6a654` | `0x5c` | 1 | parses int argument, dispatches to `f_7000b6aba0` | body read (batch 093) |
| `0x7000b6a6b0` | `0x5c` | 0 | parses int argument, calls `f_7000b6acdc` reward item | body read (batch 093) |
| `0x7000b6a70c` | `0x5c` | 0 | parses int, sets +`0xb8` = `0x63`, long body | body read (batch 093) |
| `0x7000b6a768` | `0xac` | 0 | allocates a `0x70`-byte "CELEBRATION" record and fills "team_id", "division_id", "league_id" and "i... | body read (batch main-063) |
| `0x7000b6a814` | `0x14c` | 0 | builds an `"OPTION_CARD"` reward entry out of the `"C_LIVE"` item table | body read (batch main-063) |
| `0x7000b6a99c` | `0x24` | 0 | destructor: releases via `f_7000b6a998` then frees this | body read (batch 093) |
| `0x7000b6aa50` | `0x150` | 1 | builds a team's `"CARD%d"` reward item from `"team_id"`; called by the divisions walker | body read (batch main-063) |
| `0x7000b6aba0` | `0x13c` | 2 | division-name strcmp chain (`"al_east"` to `"nl_west"`) that picks the constant, then tail-calls f_70... | body read (batch main-063) |
| `0x7000b6acdc` | `0xf0` | 2 | looks up `"DATA_C_REWARD_ITEM"` for the `"CARD%d"` key via `f_70007dbf20` and strcmp's the name | body read (batch main-063) |
| `0x7000b6adcc` | 0xc | 0 | returns the `"Collections_LiveSeries"` name pointer at `x0`+`0xf05` | body read (batch main-063) |
| `0x7000b6adfc` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2f68`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6ae00` | `0x248` | 0 | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | body read (batch main-063) |
| `0x7000b6b048` | `0x160` | 1 | string table slot 3 of 6 for vtable `0x70021b2f68`: length-checked assign with strlen/memmove | body read (batch main-063) |
| `0x7000b6b27c` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b2fe0`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6b3ac` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3048`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6b4a4` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3088`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6b4d0` | `0x10` | 0 | thin wrapper forwarding to `f_7000b6b4e0`, the slot that uses `"TOTAL_COLLECTED"` | body read (batch main-063) |
| `0x7000b6b4e0` | `0xfc` | 1 | UI data slot 382: builds the `"TOTAL_COLLECTED"`, `"COLLECTION_CARD"` and `"REWARD_ITEM"` rows | body read (batch main-063) |
| `0x7000b6b5dc` | `0xe8` | 0 | resolves the request's "collection_group_id" through `f_7000a14538` and walks the "DATA_CS"/"collec... | body read (batch main-063) |
| `0x7000b6b6c4` | `0x30` | 0 | reads the +`0x98` field as `"collection_group_id"` and passes it to `f_7000a14538` | body read (batch main-063) |
| `0x7000b6b6f4` | `0xc4` | 0 | collects the `"item_ids"` of one `"DATA_C_CURRENT"` collection using the +`0x9c` index | body read (batch main-063) |
| `0x7000b6b7b8` | `0xf8` | 0 | computes the page count as udiv32 of the +`0x106` count by the +`0x11b` page size for the `"DATA_CS"` list | body read (batch main-063) |
| `0x7000b6b8b0` | `0x100` | 0 | reads the `"SELECTED_CARD"` "value" from `"DATA_C_CURRENT"` and applies it to the selected item | body read (batch main-063) |
| `0x7000b6b9ec` | `0x24` | 0 | destructor: releases via `f_7000b6b9e8` then frees this | body read (batch 093) |
| `0x7000b6ba94` | `0x1cc` | 0 | slot 8: emits the `"DATA_C_REWARD_ITEM%d"` reward rows for `"DATA_C"`, using `"no_card"` when the list... | body read (batch main-063) |
| `0x7000b6bc60` | `0x160` | 2 | fills the `"FIRST_CARD_%d"` preview entries from the "items" list; 100 lines, 3 traps | body read (batch main-063) |
| `0x7000b6bdc0` | `0x100` | 2 | walks the "rewards" list formatting `"DATA_C_REWARD_ITEM%d"` keys for each reward item | body read (batch main-063) |
| `0x7000b6bec0` | 0xc | 0 | returns the `"Collections_Main"` name pointer at `x0`+`0x2ef` | body read (batch main-063) |
| `0x7000b6bef0` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3190`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6bef4` | `0x248` | 0 | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | body read (batch main-063) |
| `0x7000b6c13c` | `0x160` | 1 | string table slot 3 of 6 for vtable `0x70021b3190`: length-checked assign with strlen/memmove | body read (batch main-063) |
| `0x7000b6c370` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3208`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6c4a0` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3270`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6c598` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b32b0`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6c5c0` | `0x10` | 0 | thin wrapper forwarding to `f_7000b6c5d0`, the slot that writes "CARD" | body read (batch main-063) |
| `0x7000b6c5d0` | `0x210` | 1 | UI data slot 383: writes the "CARD" label and the descriptor constants at +`0x54` and +`0x64` of the... | body read (batch main-063) |
| `0x7000b6c7e0` | `0x1c0` | 0 | handles the "Unlock Card (Make Collectable)" request: sets `"is_collectable"` for the `"item_id"` via... | body read (batch main-063) |
| `0x7000b6c9a0` | `0x1e4` | 0 | request handler storing "is_preview", "sale", "items_sold" and "stubs_earned" for the given "item... | body read (batch main-063) |
| `0x7000b6cb84` | `0xf0` | 0 | advances the `"DATA_C_CURRENT_GLOBAL"` entry for the `"collection_id"` using the `"item_ids"` list when... | body read (batch main-063) |
| `0x7000b6cc74` | `0x22c` | 0 | stores `"ENTERED_FROM"`, "page" and `"skip_no_listing_error"` into `"DATA_C_CURRENT_GLOBAL"` and reads... | body read (batch main-063) |
| `0x7000b6cea0` | `0x4f8` | 0 | builds the "collection_detail" answer: strcmp-walks "CARD_OPTIONS" and fills "location" and "quan... | body read (batch main-063) |
| `0x7000b6d398` | `0xac` | 0 | reads the `"CARD_OPTIONS"` entry of the given "type" through `f_70007dbf20` | body read (batch main-063) |
| `0x7000b6d444` | `0x7c` | 0 | compares the option text with "ALLDUPES" and stores the resulting byte at +`0xa0` | body read (batch main-063) |
| `0x7000b6d4c0` | `0x64` | 0 | probes `"DATA_C_CURRENT_GLOBAL"` in the request via `f_70007dbf20` and returns the found value | body read (batch main-063) |
| `0x7000b6d524` | `0x3c` | 0 | parses int argument then long string handler | body read (batch 093) |
| `0x7000b6d568` | `0x344` | 0 | builds the name/quantity list of `"DATA_C_CURRENT_GLOBAL"` entries, one group per `"category_name"` | body read (batch main-063) |
| `0x7000b6d8f4` | `0x24` | 0 | destructor: releases via `f_7000b6d8f0` then frees this | body read (batch 093) |
| `0x7000b6d960` | `0x84` | 0 | slot 8: looks up the `"DATA_C_CURRENT_GLOBAL"` entry at `x1`+`0x708` and formats it into the UI slot | body read (batch main-063) |
| `0x7000b6d9e4` | 0xc | 0 | returns the `"ol_CardOptions"` name pointer at `x0`+`0xc62` | body read (batch main-063) |
| `0x7000b6da14` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3448`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6da18` | `0x248` | 0 | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | body read (batch main-063) |
| `0x7000b6dc60` | `0x160` | 1 | string table slot 3 of 6 for vtable `0x70021b3448`: length-checked assign with strlen/memmove | body read (batch main-063) |
| `0x7000b6de94` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b34c0`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6dfc4` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3528`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6e0bc` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3568`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b6e0dc` | `0xa4` | 0 | parses int, queries `f_70009b69f8`, returns absolute value | body read (batch 093) |
| `0x7000b6e180` | `0x64` | 0 | parses int, returns byte +`0xae` of dword +`0xa4` | body read (batch 093) |
| `0x7000b6e528` | `0x168` | 0 | string buffer edit: strlen and memmove on +`0xb8` storage | body read (batch 093) |
| `0x7000b6e7b0` | `0x9c` | 0 | parses int, forwards object to `f_7000939bac` | body read (batch 093) |
| `0x7000b6e84c` | `0x1ac` | 0 | parses int, updates flags and calls `f_700092bc30` | body read (batch 093) |
| `0x7000b6ed2c` | `0x174` | 0 | party state change: reads +`0xebc`, logs ChangeState | body read (batch 093) |
| `0x7000b6f058` | `0x3c` | 0 | parses int argument then short guarded store | body read (batch 093) |
| `0x7000b6f094` | `0x8c` | 0 | parses int, calls `f_70008dc780` and `f_7000b70efc` | body read (batch 093) |
| `0x7000b6f120` | `0x3c` | 0 | parses int argument, short guarded store | body read (batch 093) |
| `0x7000b6f230` | `0x1b0` | 0 | long string rebuild using strlen and memmove | body read (batch 093) |
| `0x7000b6f3e0` | `0x10` | 1 | thin wrapper forwarding to `f_7000b6f3f0`, the slot that uses `"PLATFORM_PROFILE_PROMPT"` | body read (batch main-063) |
| `0x7000b6f3f0` | `0x2f0` | 1 | UI data slot 384 for the online lobby: fills the "VOTE_TIMER_VAL", "ONLINEUSERNAME", "ADVANCE_BTN... | body read (batch main-063) |
| `0x7000b6f6e0` | `0x4f0` | 0 | lobby message update: rewrites the "TextBox: Messages" body and the "TeamReady" state | body read (batch main-063) |
| `0x7000b6fbd0` | `0x4c0` | 0 | CoOpLobby slot 8: fills the option rows (`"options[hitting_difficulty]"`) and shows "COMING SOON" w... | body read (batch main-063) |
| `0x7000b7034c` | `0x24` | 0 | destructor: releases via `f_7000b70248` then frees this | body read (batch 093) |
| `0x7000b7061c` | `0x144` | 0 | CoOpLobby slot 7: closes the lobby through `f_7000b70760`(1) and releases the lobby UI objects | body read (batch main-063) |
| `0x7000b70760` | `0x138` | 4 | CoOpLobby close/teardown with a flag in `x0`: calls `f_700088e520` then `f_70007de56c` to release the l... | body read (batch main-063) |
| `0x7000b70898` | `0x90` | 114 | shared CoOpLobby helper with 114 callers: zeroes the out pointer, then looks the lobby up via f_7... | body read (batch main-063) |
| `0x7000b70c1c` | `0x238` | 2 | screen router: strcmp's the current screen name against "ol_RankedPlayNow", "StadiumSelect" and "... | body read (batch main-063) |
| `0x7000b70efc` | `0x2b4` | 2 | builds string vector and calls `f_7000b74f50` | body read (batch 093) |
| `0x7000b71214` | `0x320` | 0 | navigates to the "GameModesMain" screen and logs the party state change through `f_7000939a5c` | body read (batch main-063) |
| `0x7000b71534` | `0x690` | 0 | lobby update: branches on the +`0x6c0`/+`0x44` and +`0x48` bytes, handles "CancelTeamReady" and the "XB... | body read (batch main-063) |
| `0x7000b71bc4` | `0x7f8` | 1 | lobby dispatcher with 19 indirect calls: switches between "RemoteShowGameSetup" and the "StadiumS... | body read (batch main-063) |
| `0x7000b72990` | `0xf8` | 4 | handles the "Exit Screen" request: strcmp's the screen name and posts through `f_700089d4e0` | body read (batch main-063) |
| `0x7000b72d80` | `0x240` | 2 | checks player object then appends string using strlen | body read (batch 093) |
| `0x7000b73590` | `0x1a8` | 1 | shows the "RemoteShowGameSetup" screen; the mode byte `x1` (2 or 1) selects the branch | body read (batch main-063) |
| `0x7000b73738` | `0x70` | 1 | copies string from +`0xb8` record using strcpy | body read (batch 093) |
| `0x7000b73c70` | `0x170` | 1 | string append using strlen and `f_7000b73de0` | body read (batch 093) |
| `0x7000b74338` | `0x48` | 1 | cancels team ready: clears byte +`0xae`, stores at +`0x9c` and posts the "CancelTeamReady" message | body read (batch main-063) |
| `0x7000b74380` | `0x4d0` | 1 | large string builder using strlen and memmove | body read (batch 093) |
| `0x7000b74850` | `0x1c4` | 0 | privacy-batch completion handler: logs the `"Member::OnPrivacyBatchComplete"` line and copies the m... | body read (batch main-063) |
| `0x7000b74a6c` | 0xc | 0 | returns the "CoOpLobby" name pointer at `x0`+`0x9df` | body read (batch main-063) |
| `0x7000b74a9c` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b38a8`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b74bcc` | 0x4 | 0 | freeing vtable slot 1 for vtable `0x70021b3910`: tail-calls free on `x0` | body read (batch main-063) |
| `0x7000b74f50` | `0x164` | 1 | grows vector with memcpy, calls `f_7000b74a14` | body read (batch 093) |
| `0x7000b750b4` | `0x14` | 1 | vector bounds-failure path: reports the "vector" length_error against the object at +`0x4c0`, then... | body read (batch main-064) |
| `0x7000b75260` | `0x10` | 0 | wrapper that tail-calls the custom-search element builder `f_7000b75270` without touching its argum... | body read (batch main-064) |
| `0x7000b75270` | `0x2b0` | 1 | builds the custom-search widget at +`0x488`: stores the doubles at +`0x4dc`/+`0x4ec` and the "HACK"/"IS... | body read (batch main-064) |
| `0x7000b75520` | `0x5b8` | 0 | parses the `"DATA_CC"` CC_FILTER block (filter_series/filter_type/filter_special) and resolves each... | body read (batch main-064) |
| `0x7000b75ad8` | `0x1e4` | 0 | reads DATA_CC_CURRENT item_id/is_preview, then updates the sale and items_sold counters and the "... | body read (batch main-064) |
| `0x7000b75cbc` | `0x148` | 0 | SEARCH_FILTER/FILT_PAGE handler: sets byte +`0x98` and applies the page/PICK_TYPE role values into... | body read (batch main-064) |
| `0x7000b75e04` | `0xe4` | 0 | builds the `"search_filters"` list: reads the +`0xc0` status, adds the "unowned" entry and the SEARCH... | body read (batch main-064) |
| `0x7000b75ee8` | `0x78` | 0 | looks up DATA_CC_CURRENT `"item_id"` and passes the resolved item to `f_7000a64ba0` | body read (batch main-064) |
| `0x7000b75f60` | `0x164` | 0 | resolves the "RunPicks" lineups: reads captain_id for CARDS_LOCAL and fills the local/remote1/rem... | body read (batch main-064) |
| `0x7000b760c4` | `0xc0` | 0 | reads the DATA_CC_CURRENT/DATA_CC item fields after the halfword test in `f_70008bb110` and stores... | body read (batch main-064) |
| `0x7000b76198` | `0x7c` | 0 | reads DATA_CC_CURRENT `"type_id"` and forwards it to `f_7000a96738` when the lookup succeeds | body read (batch main-064) |
| `0x7000b76214` | `0x64` | 0 | fetches the DATA_CC_CURRENT object and hands it to `f_70008dc780`, bailing out when the lookup flag... | body read (batch main-064) |
| `0x7000b76278` | `0x7c` | 0 | compares the mode name with strcmp against the embedded "ALLDUPES" string and stores the resultin... | body read (batch main-064) |
| `0x7000b762f4` | `0x78` | 0 | parses arg with atoi and strlen, sets flag +`0x170` | body read (batch 093) |
| `0x7000b76388` | `0x19c` | 0 | reads texture_name, sub_category_name and quantity out of DATA_CC_CURRENT and fills the card's di... | body read (batch main-064) |
| `0x7000b76524` | `0x108` | 0 | marks the card "Unlockable": sets byte +`0x170`, clears the +`0xb8` word and stamps `0x73` into the +0x... | body read (batch main-064) |
| `0x7000b7665c` | `0x84` | 0 | reads DATA_CC_CURRENT "variant" and compares it through `f_70015410b4`, returning the boolean in `x0`... | body read (batch main-064) |
| `0x7000b766e0` | `0x72c` | 0 | quick-sell flow: strcpy's the "location" name and reads quantity/quick_sell_value plus the PROG_L... | body read (batch main-064) |
| `0x7000b76e0c` | `0x344` | 0 | reads DATA_CC_CURRENT name/quantity and the category_name, looping while the +`0xf0` count stays po... | body read (batch main-064) |
| `0x7000b77384` | `0x24` | 0 | destructor: releases via `f_7000b77238` then frees this | body read (batch 093) |
| `0x7000b773a8` | `0x144` | 0 | slot 6 virtual: routes the SEARCH_FILTER argument into the widget's filter state, clearing +`0xb8`... | body read (batch main-064) |
| `0x7000b774ec` | `0x2a8` | 0 | slot 7 virtual: rebuilds the CC_FILTER series/type/special options and the FILT_PAGE entry for th... | body read (batch main-064) |
| `0x7000b77794` | `0x26c` | 0 | slot 8 virtual: builds the `"DD_SD_REWARD"` reward panel from the item index and emits it with f_70... | body read (batch main-064) |
| `0x7000b77a60` | `0x15c` | 2 | fills the card strip: loops over the +`0xac` item count and builds one `"CARD%d"` node per DATA_CC item | body read (batch main-064) |
| `0x7000b77bbc` | `0x90` | 1 | creates the `"ol_CardCollection"` screen through `f_700088e520` and walks the caller's result object | body read (batch main-064) |
| `0x7000b77c4c` | 0xc | 0 | returns the address of the embedded `"ol_CardCollection"` name at +`0x426` (screen-name accessor) | body read (batch main-064) |
| `0x7000b77c7c` | 0x4 | 0 | deleting-destructor tail: frees the object at `x0` with the allocator's free | body read (batch main-064) |
| `0x7000b77c80` | `0x248` | 0 | basic_string element assign (slot 2): bounds-checks the index against the size at +`0x18`, then str... | body read (batch main-064) |
| `0x7000b77ec8` | `0x160` | 1 | basic_string element write (slot 3): same index/size check then memmove of a `0x18`-byte element | body read (batch main-064) |
| `0x7000b780fc` | 0x4 | 0 | frees the object at `x0` through the allocator's free (destructor slot 1 of vtable `0x70021b3db0`) | body read (batch main-064) |
| `0x7000b7822c` | 0x4 | 0 | frees the container object at `x0` via the allocator free | body read (batch main-064) |
| `0x7000b78324` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b3e58`) | body read (batch main-064) |
| `0x7000b78344` | 0x4 | 0 | frees the object at `x0` with free (vtable `0x70021b3e80` slot 1) | body read (batch main-064) |
| `0x7000b78520` | `0x10` | 0 | wrapper that tail-calls the cross-play button-status element builder `f_7000b78530` | body read (batch main-064) |
| `0x7000b78530` | `0xd0` | 1 | builds the cross-play/GDPR status rows at +`0x58`/+`0x78` from the CBP_* labels and tails `f_7000df0950` | body read (batch main-064) |
| `0x7000b78658` | `0x198` | 0 | slot 8 virtual: selects the "Cross Play: On"/"Cross Play: Off" and "Data Collection: On"/"Data Co... | body read (batch main-064) |
| `0x7000b787f0` | `0x228` | 1 | counts the friends on "different platforms" by platform id and builds the platform summary string | body read (batch main-064) |
| `0x7000b78a18` | `0x24` | 1 | destructor: releases members then frees this | body read (batch 093) |
| `0x7000b78a3c` | 0xc | 0 | returns the embedded "ProfileHub" name at +`0xf80` (screen-name accessor) | body read (batch main-064) |
| `0x7000b78a6c` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b3f88`) | body read (batch main-064) |
| `0x7000b78b9c` | `0x54` | 0 | appends cur_program_id (the +`0x1b8` word) to the `"item_ids"` list through `f_7000a14360` | body read (batch main-064) |
| `0x7000b78bf0` | `0x330` | 0 | builds the program progress block from program_id/show_mission_progress and the DATA_P reward list | body read (batch main-064) |
| `0x7000b78f20` | `0x10` | 0 | wrapper that tail-calls the mission-card element builder `f_7000b78f30` | body read (batch main-064) |
| `0x7000b78f30` | `0x1cc` | 1 | lays out the `"MISSION_CARD"` element: stores the double constants at +`0x54`/+`0x64` and emits it via... | body read (batch main-064) |
| `0x7000b79134` | `0x24` | 0 | destructor: releases via `f_7000b79130` then frees this | body read (batch 093) |
| `0x7000b791a0` | `0xf0` | 0 | slot 8: formats `"MISSION_CARD_%d_%d_%d"` for the selected mission and hands it to `f_7000df0fd0` | body read (batch main-064) |
| `0x7000b79290` | 0xc | 0 | returns the embedded `"prog_ProgramDetails"` name at +`0x2ca` (screen-name accessor) | body read (batch main-064) |
| `0x7000b792c0` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4088`) | body read (batch main-064) |
| `0x7000b792c4` | `0x248` | 0 | basic_string element assign (slot 2): index check against the +`0x18` size, then strlen/memmove reb... | body read (batch main-064) |
| `0x7000b7950c` | `0x160` | 1 | basic_string element write (slot 3): bounds check then memmove of a `0x18`-byte element | body read (batch main-064) |
| `0x7000b79740` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4100`) | body read (batch main-064) |
| `0x7000b79870` | `0x200` | 0 | parses the `"featured_rewards"` ids out of G_DATA_P with strlen/atoi and appends them to the reward... | body read (batch main-064) |
| `0x7000b79c60` | `0x24` | 0 | destructor: releases via `f_7000b79c5c` then frees this | body read (batch 093) |
| `0x7000b79c84` | `0x6c` | 0 | slot 6 virtual: after `f_70007df4cc` it looks up the G_DATA_P path and rebuilds the featured_reward... | body read (batch main-064) |
| `0x7000b79cf0` | `0x114` | 1 | iterates `"featured_rewards"` and creates a `"CARD%d"` node for each reward entry | body read (batch main-064) |
| `0x7000b79e50` | `0xd4` | 1 | walks `"exclusive_rewards"` and creates `"CARD_0_%d"` nodes for the exclusive reward list | body read (batch main-064) |
| `0x7000b79f24` | 0xc | 0 | returns the embedded `"prog_FeaturedRewards"` name at +`0xb97` (screen-name accessor) | body read (batch main-064) |
| `0x7000b79f54` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b41e8`) | body read (batch main-064) |
| `0x7000b79f58` | `0x248` | 0 | basic_string element assign (slot 2): index bound against +`0x18`, then strlen/memmove to rebuild t... | body read (batch main-064) |
| `0x7000b7a1a0` | `0x160` | 1 | basic_string element write (slot 3): the same bound check, then memmove of a `0x18`-byte element | body read (batch main-064) |
| `0x7000b7a3d4` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4260`) | body read (batch main-064) |
| `0x7000b7a504` | `0xdc` | 0 | reads program_id and rank (the +`0x98`/+`0x9c` words) into the DATA_PG row through `f_7000a14360` | body read (batch main-064) |
| `0x7000b7a5e0` | `0x23c` | 0 | applies the USE_CAT/COL_FILTER filters: resolves use_category and using_ta as named options, then... | body read (batch main-064) |
| `0x7000b7a81c` | `0x5c` | 1 | opens the "Next Program List" view via `f_7000a8e694` and returns the created object | body read (batch main-064) |
| `0x7000b7a878` | `0xbc` | 0 | iterates the DATA_PG "programs" array and builds one node per "program" entry | body read (batch main-064) |
| `0x7000b7a974` | `0x2c` | 0 | destructor: releases via `f_7000b7a970` then frees this | body read (batch 093) |
| `0x7000b7a9a0` | `0x1c4` | 0 | slot 6 virtual SET_FILTERS handler: reads the filter/value response fields and rebuilds the filte... | body read (batch main-064) |
| `0x7000b7ab64` | `0x8c` | 0 | slot 7 virtual: on a negative index it clears the SEARCH_FILTER_CATEGORY state and calls `f_70008e`... | body read (batch main-064) |
| `0x7000b7abf0` | `0x408` | 1 | rebuilds the filter bar from filterString1..N/categoryString and sets numFilters and numThingsFil... | body read (batch main-064) |
| `0x7000b7aff8` | `0x108` | 2 | counts the DATA_PG "programs" entries into the "numThings" filter-result count | body read (batch main-064) |
| `0x7000b7b100` | `0x170` | 1 | builds the final_reward and next_reward cards (`"CARD_%d_%d"`/`"CARD%d"`) for the current program | body read (batch main-064) |
| `0x7000b7b270` | 0xc | 0 | returns the embedded `"prog_ProgramList"` name at +`0x3c5` (screen-name accessor) | body read (batch main-064) |
| `0x7000b7b2a0` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4390`) | body read (batch main-064) |
| `0x7000b7b2a4` | `0x248` | 0 | basic_string element assign (slot 2): +`0x18` index bound then strlen/memmove rebuild of the contents | body read (batch main-064) |
| `0x7000b7b4ec` | `0x160` | 1 | basic_string element write (slot 3): bound check then memmove of a `0x18`-byte element | body read (batch main-064) |
| `0x7000b7b720` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4408`) | body read (batch main-064) |
| `0x7000b7b850` | `0x288` | 0 | loads the mission_types table and rebuilds the mission-type list keyed by MissionTypeINX and prog... | body read (batch main-064) |
| `0x7000b7bb30` | `0x24` | 0 | destructor: releases via `f_7000b7bb2c` then frees this | body read (batch 093) |
| `0x7000b7bb54` | `0xbc` | 0 | slot 6 virtual: clears +`0x98` and rebuilds the "OnlineQueryView" mission query from G_DATA_P/DATA_P | body read (batch main-064) |
| `0x7000b7bc10` | `0x1f0` | 1 | expands mission_types into the display_sets/display_set and display_cards/display_card lists | body read (batch main-064) |
| `0x7000b7be00` | `0x628` | 1 | builds the ARENA_PANELS mission board: reads mission_types, progress and cl_active for the "Diamo... | body read (batch main-064) |
| `0x7000b7c440` | `0x354` | 2 | fills the eligible_players list from mission_types, building a `"CARD_%d_%d"` entry per MissionIDX | body read (batch main-064) |
| `0x7000b7c794` | 0xc | 0 | returns the embedded `"prog_ProgramMissions"` name at +`0x63b` (screen-name accessor) | body read (batch main-064) |
| `0x7000b7c7c4` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4508`) | body read (batch main-064) |
| `0x7000b7c7c8` | `0x248` | 0 | basic_string element assign (slot 2): bound against +`0x18` then strlen/memmove to rebuild the cont... | body read (batch main-064) |
| `0x7000b7ca10` | `0x160` | 1 | basic_string element write (slot 3): same bound check, memmove of a `0x18`-byte element | body read (batch main-064) |
| `0x7000b7cc44` | 0x4 | 0 | frees the object at `x0` with free (slot 1 of vtable `0x70021b4580`) | body read (batch main-064) |
| `0x7000b7cd74` | `0x5c` | 0 | item lookup: passes key `0xd208` to `f_7000a14360` then reads the `"cur_program_id"` entry's +`0x1b8` word | body read (batch main-065) |
| `0x7000b7cdd0` | `0x9dc` | 0 | builds the Diamond Dynasty lineup payload from `"arena_team_id"`, `"squad_type"` and `"mini_run_id"` un... | body read (batch main-065) |
| `0x7000b7d7e0` | `0x24` | 0 | destructor: releases via `f_7000b7d7dc` then frees this | body read (batch 093) |
| `0x7000b7d80c` | 0xc | 0 | returns the page name `"prog_SquadDetails"` as a constant string pointer (`x0 + 0xea8`) | body read (batch main-065) |
| `0x7000b7ddec` | `0x1c` | 1 | memset `0x203` bytes and sets vtable from +`0xb80` | body read (batch 093) |
| `0x7000b7e3ec` | `0xe0` | 0 | decodes mode id 13: calls `f_7001824b74` and compares the returned byte with 4 among "RETURN_FROM_G... | body read (batch main-065) |
| `0x7000b7e6d0` | `0x110` | 0 | reads record id `0x13`, copies string when type 4 | body read (batch 093) |
| `0x7000b7e888` | `0x50` | 0 | parses int argument, compares result with 0 | body read (batch 093) |
| `0x7000b7e960` | `0x7c` | 0 | string compare result via `f_700187923c` and strcmp | body read (batch 093) |
| `0x7000b7e9dc` | `0x80` | 0 | parses int, copies argument string with strncpy | body read (batch 093) |
| `0x7000b7eba4` | `0x160` | 1 | resolves the presentation steps by name ("EvaluateSitchTree", "IsPresActive", "WaitForPresLoad")... | body read (batch main-065) |
| `0x7000b7ede4` | `0x94` | 0 | show/hide slot: on `f_70006cb5f0`'s flag dispatches the +`0x1b8` virtual, then calls the "Hide" helpe... | body read (batch main-065) |
| `0x7000b7eed0` | `0xcc` | 0 | sets two animation params via `f_7001824c18` (`0x46` and `0x28`) then plays the "Show"/"Hide" helpers | body read (batch main-065) |
| `0x7000b7ef9c` | `0x60` | 0 | gates on the byte at +`0xfa` and the pointer at +`0x7b8`, calls `f_70012f3af4` ("SPFX - Dissolve") and... | body read (batch main-065) |
| `0x7000b7f080` | `0x10` | 0 | 16-byte forwarder that tailcalls `f_7000b7f090`, the script binding that uses `"GET_PLAYER_OLD_RARITY"` | body read (batch main-065) |
| `0x7000b7f090` | `0x260` | 1 | binds the stash page script getters at +`0x970`, writing the double at +`0x64` and the name and old-r... | body read (batch main-065) |
| `0x7000b7f470` | `0x80` | 0 | flips the +`0x99` flag and re-creates the "RosterUpdateScroller" through `f_7000aac4c4` | body read (batch main-065) |
| `0x7000b7f4f0` | `0xdc` | 0 | reads the `"current_attributes"` row for the string at +`0x670` and stores the selected "attributes"/... | body read (batch main-065) |
| `0x7000b7f5cc` | `0x8c` | 0 | page step: when the "PlayerList" lookup at +`0x4a5` succeeds, recomputes the page count and stores... | body read (batch main-065) |
| `0x7000b7f658` | `0x9c` | 0 | unconditional page step over the same `"total_pages"` lookup: no success branch, result stored at +... | body read (batch main-065) |
| `0x7000b7f704` | `0x244` | 0 | writes the list query params from the +`0x98`/+`0xbc` fields: "sort_on", "reverse_sort", "page", "per... | body read (batch main-065) |
| `0x7000b7f9ec` | `0x24` | 0 | deleting destructor: calls `f_7000b7f9b4` then frees object | body read (batch 094) |
| `0x7000b7fc20` | `0x450` | 0 | row filler: formats "player[%d].first_name"/"last_name" into the "PlayerList" row and reads "rari... | body read (batch main-065) |

</details>
<details>
<summary><code>0x7000b80000</code> – <code>0x7000bbffff</code> · 415 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000b80170` | `0x100` | 1 | copies NUL-terminated argument string with strlen and memmove into +`0x10` | body read (batch 094) |
| `0x7000b8037c` | 0xc | 1 | returns the page name `"ol_RosterUpdate"` (`x0 + 0x561`) for the roster-update page | body read (batch main-065) |
| `0x7000b8095c` | `0xb4` | 0 | key parser: strncmp of the 2-byte "down" tag at +`0x1ba`, then a 4-byte tag at +`0x73a` | body read (batch main-065) |
| `0x7000b80a10` | `0x158` | 0 | reads the live calendar's `"current_day"` entry by `"date_id"` and walks the day list | body read (batch main-065) |
| `0x7000b80b68` | `0x88` | 1 | month selector: turns the month index at +`0x98` into the "month" text and reads `"day_list"` | body read (batch main-065) |
| `0x7000b80c28` | `0x24` | 0 | deleting destructor: calls `f_7000b80c24` then frees object | body read (batch 094) |
| `0x7000b80c7c` | 0xc | 0 | returns the page name "ShowLiveCalendar" (`x0 + 0xfd8`) | body read (batch main-065) |
| `0x7000b81260` | `0x78` | 0 | loops `x19` to `0x1e` over player table +`0x6c0`, logs harvested positions | body read (batch 094) |
| `0x7000b812d8` | `0x1c8` | 0 | if `f_7000950890`'s flag is 0 it returns 1 at once, else memsets and fills the "regular_season_tags... | body read (batch main-065) |
| `0x7000b81510` | `0x1f0` | 0 | splits the live entry by the byte at +`0xb0` and reads "game_id" then "team_id" then "roster_player... | body read (batch main-065) |
| `0x7000b81700` | `0x114c` | 0 | builds the whole live-game info block (`"home_team"`, `"away_team"`, "time", `"team_stat_names"`) for a... | body read (batch main-065) |
| `0x7000b82904` | `0x2c` | 0 | deleting destructor: calls `f_7000b828b8` then frees object | body read (batch 094) |
| `0x7000b82930` | `0x1c4` | 0 | initialises the live-download dialog from the +`0x760` sub-widget (`"ol_ShowLiveDownload"`) | body read (batch main-065) |
| `0x7000b82b40` | `0x760` | 1 | loads the `"regular_season_data"` team-leader stats (`"tok_b_avg"`) and hands each player to `f_7000b8`... | body read (batch main-065) |
| `0x7000b832a0` | `0xee0` | 2 | career record breakdown: copies "records"/"record" rows ("career_hr", "career_hits", "p_sv_streak... | body read (batch main-065) |
| `0x7000b84180` | `0x250` | 2 | league schedule builder: walks `"NUM_GAMES"`/`"total_games"` and writes a `"league_game"` "info" row fo... | body read (batch main-065) |
| `0x7000b843d0` | `0x2f0` | 1 | places a player in the lineup: checks "roster_player_id" and reports "Failed to setup player with... | body read (batch main-065) |
| `0x7000b84c30` | `0x5d0` | 1 | zeroes a `0x140`-byte struct with memset then tail-calls `f_7000b86700` | body read (batch 094) |
| `0x7000b86428` | `0x2d8` | 1 | walk of the `"regular_season"` "stats" subtree into the player's stat table, seeded by `f_70018450e8` | body read (batch main-065) |
| `0x7000b86700` | `0x200` | 2 | takes a free player slot, logs out-of-players and invalid-position errors | body read (batch 094) |
| `0x7000b870f0` | `0x1f0` | 1 | stat writer: hashes the key with strlen and matches name/"team_id" with memcmp before storing "va... | body read (batch main-065) |
| `0x7000b872e0` | `0x1ec` | 1 | twin of `f_7000b870f0` for the other stat column: same name/team match, ending in `f_70006ea334` | body read (batch main-065) |
| `0x7000b874d0` | 0xc | 0 | returns the page name `"ol_ShowLiveDownload"` (`x0 + 0xa0a`) | body read (batch main-065) |
| `0x7000b88060` | `0x10` | 0 | 16-byte forwarder tailcalling `f_7000b88070`, the binder that uses `"DUMMY_TAG"` | body read (batch main-065) |
| `0x7000b88070` | `0xc0` | 1 | binds the `"DUMMY_TAG"`/"PROFILE" script constants: clears +`0x28` and fills the `0x40`-byte entry at +... | body read (batch main-065) |
| `0x7000b88130` | `0x58` | 0 | sets the "color" of the row returned by the +`0x670` lookup through `f_700076cb60` | body read (batch main-065) |
| `0x7000b881a8` | `0xf4` | 0 | key-repeat parser: strncmp the 2-byte "down" tag at +`0x1ba`, then the 4-byte "fastup"/"fastdown" tag | body read (batch main-065) |
| `0x7000b8829c` | `0x1b4` | 0 | fills `"status_text"` for the `"current_row"` game row by matching "home"/"away" `"team_id"` with memcmp | body read (batch main-065) |
| `0x7000b88450` | `0x360` | 0 | date pager for the live-games list: reads and writes `"next_date"`, `"prev_date"`, `"prev_week_date"` o... | body read (batch main-065) |
| `0x7000b887b0` | `0x7ec` | 0 | fills the `"team_stat_names"` panel for both "teams" of a `"game_id"` at the `"day_of_season"` | body read (batch main-065) |
| `0x7000b8914c` | `0x24` | 0 | deleting destructor: calls `f_7000b8900c` then frees object | body read (batch 094) |
| `0x7000b89740` | 0xc | 0 | returns the page name "ShowLiveGames" (`x0 + 0x4e7`) | body read (batch main-065) |
| `0x7000b89d20` | `0x10` | 0 | 16-byte forwarder tailcalling `f_7000b89d30`, the binder that uses `"MOMENT_REWARDHASH"` | body read (batch main-065) |
| `0x7000b89d30` | `0x22c` | 1 | binds the moment reward constants at the +`0xb90` object: "SELECTED_MOMENT", "MOMENT_REWARDHASH", "... | body read (batch main-065) |
| `0x7000b8a3e4` | `0xdc` | 0 | moment criteria loader: skips when the +`0xfd0` moment is null, else builds the panel and warns thr... | body read (batch main-065) |
| `0x7000b8a554` | `0xec` | 0 | classifies the selected moment by strcmp against "first", "second" and "third" | body read (batch main-065) |
| `0x7000b8a6ac` | `0x134` | 1 | builds the moment's `"Games_List"` rows: allocates with `f_7000a77fd0` and appends each criteria entry | body read (batch main-065) |
| `0x7000b8a7e0` | `0x60` | 0 | clears the `"Games_List"` panel at +`0xfd0` once its widget lookup succeeds | body read (batch main-065) |
| `0x7000b8a980` | `0x80` | 0 | reads the "TEAMSTATE" "container" "hash" and evaluates the `"has_team"` test | body read (batch main-065) |
| `0x7000b8aa30` | `0x180` | 0 | loads the moment by `"mission_id"` from the +`0x698` table and builds its criteria entry | body read (batch main-065) |
| `0x7000b8ac9c` | `0x24` | 0 | deleting destructor: calls `f_7000b8abf0` then frees object | body read (batch 094) |
| `0x7000b8acc0` | `0xec` | 0 | page-enter slot of the singles-moment page: requires index >= 1, then loads the +`0xfd0` moment and... | body read (batch main-065) |
| `0x7000b8ae0c` | `0x144` | 0 | binds the 4-wide `"REWARD%d"` row grid at +`0x18` of the reward list | body read (batch main-065) |
| `0x7000b8af50` | `0x1e0` | 2 | fills one reward cell (`"item_type"`, "display", "reward", `"use_bar"`) from the +`0x698` moment table | body read (batch main-065) |
| `0x7000b8b130` | `0x168` | 2 | allocates and fills a `0x70`-byte "SINGLES_MOMENT_DATA" record with its "moment" handle and "large_... | body read (batch main-065) |
| `0x7000b8b298` | 0xc | 0 | returns the page name `"singles_Moment"` (`x0 + 0x4f5`) | body read (batch main-065) |
| `0x7000b8b3f8` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5330` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8b3fc` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b5330`: guards on `x3` against the length at +`0x18`, then strle... | body read (batch main-066) |
| `0x7000b8b644` | `0x160` | 1 | string append slot 3 of vtable `0x70021b5330`: `0x18`-sized copy with strlen/memmove after the +`0x18`... | body read (batch main-066) |
| `0x7000b8b880` | `0x10` | 0 | thunk that tail-calls `f_7000b8b890`, the event poster for SELECTED_GROUP | body read (batch main-066) |
| `0x7000b8b890` | `0xd8` | 1 | writes the SELECTED_GROUP event fields out of +`0x77c` and +`0x734` and clears +`0x28` before the f_700... | body read (batch main-066) |
| `0x7000b8b968` | `0x70` | 0 | reads key 'display' via `f_7000b8c280` behind manager +`0xfd0` | body read (batch 094) |
| `0x7000b8b9d8` | `0x54` | 0 | reads 'SinglesChecksum' via `f_7000a68398` from manager +`0xfd0` | body read (batch 094) |
| `0x7000b8ba2c` | `0x80` | 0 | GroupList setup: calls the display filler `f_7000b8c280` and the lock_description filler `f_7000b8c3`... | body read (batch main-066) |
| `0x7000b8baac` | `0x60` | 0 | GroupList lookup: runs `f_700088e520` then `f_700089de28` with the key at `x1`+`0xd25` and returns 0 | body read (batch main-066) |
| `0x7000b8bb0c` | `0x48` | 0 | reads 'lock_description' then 'display' key 2 for object +`0xb8` | body read (batch 094) |
| `0x7000b8bb98` | `0x168` | 0 | checks the Checksum/value pair against the stored singles checksum with memcmp, `f_7000a68770` and... | body read (batch main-066) |
| `0x7000b8bd00` | `0x78` | 0 | reads raid_groups out of the SinglesMissionGroups document into the object at +`0xa0` | body read (batch main-066) |
| `0x7000b8bd78` | `0x68` | 0 | loads the group_ids array into +`0xa0`, then refreshes the lock_description rows with `f_7000b8c380` | body read (batch main-066) |
| `0x7000b8bde0` | `0x90` | 0 | the same group_ids load into +`0xa0` followed by the display filler `f_7000b8c280`; 44 lines with 2 t... | body read (batch main-066) |
| `0x7000b8be70` | `0x108` | 0 | loads a SinglesGroupProgress Group entry: group_ids into +`0xa0`, then the group_id and state fields | body read (batch main-066) |
| `0x7000b8c094` | `0x24` | 0 | deleting destructor: calls `f_7000b8bfc0` then frees object | body read (batch 094) |
| `0x7000b8c0b8` | `0x64` | 0 | reward slot 6 of the singles_Groups class: after `f_70007df4cc` it resolves entry `x1`-1 and stores t... | body read (batch main-066) |
| `0x7000b8c14c` | `0x134` | 0 | builds the REWARD%d label for slot 8: copies the 32-bit id at `x1` to the stack and calls `f_7000df0`... | body read (batch main-066) |
| `0x7000b8c280` | `0x100` | 4 | display filler: walks the +`0xb8` vector and writes reward/type/display per REWARD%d row; 4 callers | body read (batch main-066) |
| `0x7000b8c380` | `0x210` | 3 | lock_description filler: writes locked/timed and the texture_large/texture_small names from the +... | body read (batch main-066) |
| `0x7000b8c590` | 0xc | 0 | accessor slot 4 of vtable `0x70021b54c8`: returns the sub-object at +`0x484` (singles_Groups) | body read (batch main-066) |
| `0x7000b8c5c0` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5530` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8c6f0` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5598` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8c6f4` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b5598`: +`0x18` length guard then strlen/memmove, 163 lines | body read (batch main-066) |
| `0x7000b8c93c` | `0x160` | 1 | string append slot 3 of vtable `0x70021b5598`: `0x18`-sized copy with strlen/memmove, 103 lines | body read (batch main-066) |
| `0x7000b8cb70` | `0x10` | 0 | thunk that tail-calls `f_7000b8cb80`, the event poster for SET_COMPLETED_REWARD_INDEX | body read (batch main-066) |
| `0x7000b8cb80` | `0x120` | 1 | fills the SET_COMPLETED_REWARD_INDEX event with SELECTED_SET, SET_REWARDHASH and SET_REWARDCOUNT... | body read (batch main-066) |
| `0x7000b8cca0` | `0x80` | 0 | reads 'use_bar' and 'throw_hand' fields behind manager +`0xfd0` | body read (batch 094) |
| `0x7000b8cd68` | `0x98` | 0 | Set_List refresh: drops index 3 of the +`0x698` list, then re-fills the successful_moments and use_... | body read (batch main-066) |
| `0x7000b8ce00` | `0x60` | 0 | Set_List lookup by the key at `x1`+`0xfa9` through `f_700088e520`/`f_700089de28`, returns 0 | body read (batch main-066) |
| `0x7000b8ce60` | `0x4c` | 0 | writes index 3 into array at +`0x98` via `f_7000a70440` | body read (batch 094) |
| `0x7000b8cf84` | `0x9c` | 0 | loads the set_ids array from the list at +`0xb0`/+`0xc0` and refreshes the use_bar rows | body read (batch main-066) |
| `0x7000b8d020` | `0x394` | 0 | parses the Situation record (balls, version, inning, inningIsTop, data) into the game state; 256... | body read (batch main-066) |
| `0x7000b8d4ec` | `0x24` | 0 | deleting destructor: calls `f_7000b8d410` then frees object | body read (batch 094) |
| `0x7000b8d510` | `0x60` | 0 | reward slot 6 of the singles_Sets class: after `f_70007df4cc` it refreshes the successful_moments r... | body read (batch main-066) |
| `0x7000b8d570` | `0x2d0` | 2 | successful_moments filler: writes the completed, timed, time_text, throw_hand and bat_hand rows f... | body read (batch main-066) |
| `0x7000b8d850` | `0x250` | 0 | builds the REWARD%d label for slot 8 of the singles_Sets class: id at `x1` copied to the stack, cou... | body read (batch main-066) |
| `0x7000b8daa0` | `0x164` | 4 | use_bar filler: writes earned/total and the display row per REWARD%d entry from the +`0x98` list | body read (batch main-066) |
| `0x7000b8dc04` | `0xdc` | 2 | reads throw_hand and bat_hand from the DATA_ITEM_PLAYER record behind the +`0x698` list head | body read (batch main-066) |
| `0x7000b8dce0` | `0x3c4` | 4 | use_bar builder, 265 lines: walks the +`0xfd0` list writing reward/type/display for each REWARD%d row | body read (batch main-066) |
| `0x7000b8e0a4` | 0xc | 0 | accessor slot 4 of vtable `0x70021b56e8`: returns the sub-object at +`0xa98` (singles_Sets) | body read (batch main-066) |
| `0x7000b8e0d4` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5750` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8e204` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b57b8` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8e208` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b57b8`: +`0x18` length guard then strlen/memmove, 163 lines | body read (batch main-066) |
| `0x7000b8e450` | `0x160` | 1 | string append slot 3 of vtable `0x70021b57b8`: `0x18`-sized copy with strlen/memmove, 103 lines | body read (batch main-066) |
| `0x7000b8e7c0` | `0xe0` | 2 | assigns string: frees +`0x28`, allocates with `f_700086fd0c` | body read (batch 094) |
| `0x7000b8e8a0` | `0x78` | 9 | destroys string: frees pointer +`0x28` via `f_70005b2da0` | body read (batch 094) |
| `0x7000b8e944` | `0x2c` | 1 | destructor-like: frees +`0x28` then zeroes +0x0 pair | body read (batch 094) |
| `0x7000b8e990` | `0xe0` | 5 | assigns string: strlen, strcpy into buffer, frees old +`0x28` | body read (batch 094) |
| `0x7000b8ed30` | `0xdc` | 0 | network role test: gets the session from `f_70009b6a1c` (+`0x168`) and matches Host/Client with f_700... | body read (batch main-066) |
| `0x7000b8ee0c` | `0x1ac` | 0 | online session start: tests the 32-bit pair at +`0x98`, then builds the MLB The Show 2026 node and... | body read (batch main-066) |
| `0x7000b8efc0` | `0xdc` | 0 | second Host/Client network role test, same +`0x168` session lookup as `0x7000b8ed30` with the +`0x3ba` key | body read (batch main-066) |
| `0x7000b8f11c` | `0x24` | 0 | deleting destructor: calls `f_7000b8f8a8` then frees object | body read (batch 094) |
| `0x7000b8f140` | `0x78` | 0 | resets the ol_TournamentStart state: clears +`0x98` and the +`0xa0`/+`0xa1` bytes after `f_70007df4cc` | body read (batch main-066) |
| `0x7000b8f1c0` | `0x2a0` | 1 | fills the Type node from the object `f_70009d5320` returns (+`0x350`), using the fixed count 4; 187 l... | body read (batch main-066) |
| `0x7000b8f460` | `0x414` | 0 | dd_TournamentStart loader: reads eslLeagueId, psnTournamentEventId, eslMatchId, Game Id and Team... | body read (batch main-066) |
| `0x7000b8f97c` | `0x24` | 0 | deleting destructor: calls `f_7000b8f8a8` then frees object | body read (batch 094) |
| `0x7000b8f9a0` | 0xc | 0 | accessor slot 4 of vtable `0x70021b5978`: returns the string at +`0x34e` (dd_TournamentStart) | body read (batch main-066) |
| `0x7000b8f9d0` | 0xc | 0 | accessor slot 4 of vtable `0x70021b5910`: returns the string at +`0x3bf` (ol_TournamentStart) | body read (batch main-066) |
| `0x7000b8fa00` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b59e0` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8fb30` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5a48` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b8fb34` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b5a48`: +`0x18` length guard then strlen/memmove, 163 lines | body read (batch main-066) |
| `0x7000b8fd7c` | `0x160` | 1 | string append slot 3 of vtable `0x70021b5a48`: `0x18`-sized copy with strlen/memmove, 103 lines | body read (batch main-066) |
| `0x7000b8ffb0` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5ac0` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b900e0` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b5b28` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b900e4` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b5b28`: +`0x18` length guard then strlen/memmove, 163 lines | body read (batch main-066) |
| `0x7000b9032c` | `0x160` | 1 | string append slot 3 of vtable `0x70021b5b28`: `0x18`-sized copy with strlen/memmove, 103 lines | body read (batch main-066) |
| `0x7000b90560` | `0x10` | 0 | thunk that tail-calls `f_7000b90570`, the builder of the EXIT_PROMPT dialog event | body read (batch main-066) |
| `0x7000b90570` | `0x98` | 1 | builds the EXIT_PROMPT dialog event with INPUTS, MESSAGE, LAYOUT and TEXTURE fields, then tail f_... | body read (batch main-066) |
| `0x7000b90688` | `0x24` | 0 | deleting destructor: calls `f_7000b90648` then frees object | body read (batch 094) |
| `0x7000b906ac` | `0x24` | 0 | resets the ol_Tutorial widget: clears the +`0xa0` flag byte after `f_70007df4cc` | body read (batch main-066) |
| `0x7000b906d4` | `0x134` | 0 | slot 8 of the ol_Tutorial class: runs `f_7000aa6248` and on success fires the exit_dd_on_quit callb... | body read (batch main-066) |
| `0x7000b90808` | 0xc | 0 | accessor slot 4 of vtable `0x70021b5ba0`: returns the string at +`0xb61` (ol_Tutorial) | body read (batch main-066) |
| `0x7000b90870` | `0x10` | 0 | thunk that tail-calls `f_7000b90880`, the JERSEY_ATTRIBUTE_NAME event builder | body read (batch main-066) |
| `0x7000b90880` | `0x8e0` | 1 | cap/jersey attribute event builder, 573 lines: writes the float constants at +`0x6f0` and the MLB_T... | body read (batch main-066) |
| `0x7000b9119c` | `0x3a8` | 1 | attribute colour editor: picks HueVerticalSelector/HueSelector/SatValHorizontalSelector for the a... | body read (batch main-066) |
| `0x7000b91d9c` | `0xa4` | 0 | parses atoi of argument and adds it to byte +`0xa9b` | body read (batch 094) |
| `0x7000b91f84` | `0xbc` | 0 | home-side attribute setter: strcmp-gates the key and applies the value through `f_70007abbe4`/f_700... | body read (batch main-066) |
| `0x7000b92040` | `0x38c` | 0 | CArenaData colour setter: validates the attribute type and warns through `f_70007adce4` when it is... | body read (batch main-066) |
| `0x7000b923cc` | `0x148` | 1 | parses Color%d keys with atoi and applies each colour to the attribute through `f_7000b96940` | body read (batch main-066) |
| `0x7000b92514` | `0xb0` | 1 | adds the UE_Team%d index into the float at +`0x778` and applies the league colour | body read (batch main-066) |
| `0x7000b925c4` | `0x358` | 0 | uniform part switch: jersey, jerseysleeves, jerseynn, pants, battinghelmet and sockshoes route to... | body read (batch main-066) |
| `0x7000b9291c` | `0x49c` | 0 | parses editor field with atoi then `f_70007ade84` and `f_7000b97c90` | body read (batch 094) |
| `0x7000b92db8` | `0x2f8` | 0 | second uniform part switch (jerseysleeve, pants, battinghelmet) that routes to `f_7000b9869c`; 212... | body read (batch main-066) |
| `0x7000b930b0` | `0xc0` | 0 | parses color id, adds atoi into byte +`0x77c`, handles Color names | body read (batch 094) |
| `0x7000b936a0` | `0x118` | 0 | parses atoi argument then calls `f_7000b93170` and `f_70007adf64` | body read (batch 094) |
| `0x7000b938e0` | `0x20` | 0 | calls uniform_batting_gloves helper `f_7000b97da0` and returns 0 | body read (batch 094) |
| `0x7000b93bac` | `0x24` | 0 | deleting destructor: calls `f_7000b93ae0` then frees object | body read (batch 094) |
| `0x7000b93bd0` | `0x13c4` | 0 | UniformEditor slot 8 command: reads the command word, then the Color op with Home/Away, making 4... | body read (batch main-066) |
| `0x7000b950e0` | `0x950` | 0 | UniformEditor slot 6: builds the HueVerticalSelector/SatValHorizontalSelector/SatValVerticalSelec... | body read (batch main-066) |
| `0x7000b95a30` | `0xf0` | 4 | formats FavoriteColorSpriteUE_%d and resolves that sprite through `f_700088e520`/`f_700089de28`, then... | body read (batch main-066) |
| `0x7000b95b20` | `0xe20` | 1 | writes the m_pCapColor, m_pJerseyColor and m_pSleeveColor HOME/AWAY colour arrays from their form... | body read (batch main-066) |
| `0x7000b96b50` | `0xe0` | 2 | the trap-guarded twin of `f_7000b95a30`: formats FavoriteColorSpriteUE_%d, looks it up and applies... | body read (batch main-066) |
| `0x7000b97b30` | `0x160` | 1 | resolves the UE_MLBColor_%d%d pair to a team colour and warns through `f_70007adb74` when the leagu... | body read (batch main-066) |
| `0x7000b97da0` | `0x6e0` | 2 | uniform JSON writer: emits arena_team_id, uniform_cap, uniform_jersey and uniform_sleeve blocks w... | body read (batch main-066) |
| `0x7000b98480` | `0x21c` | 1 | formats an RGB triple as %d,%d,%d, and appends it, gated on the pointer at +`0xa0` | body read (batch main-066) |
| `0x7000b986e8` | 0xc | 0 | accessor slot 4 of vtable `0x70021b5f88`: returns the string at +`0x745` (UniformEditor) | body read (batch main-066) |
| `0x7000b9871c` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b60a0` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b9884c` | 0x4 | 0 | deleting-destructor thunk for vtable `0x70021b6108` slot 1: tail-calls free | body read (batch main-066) |
| `0x7000b98850` | `0x248` | 0 | string assign slot 2 of vtable `0x70021b6108`: +`0x18` length guard then strlen/memmove, 163 lines | body read (batch main-066) |
| `0x7000b98a98` | `0x160` | 1 | string append slot 3 of vtable `0x70021b6108`: `0x18`-sized copy with strlen/memmove, 103 lines | body read (batch main-066) |
| `0x7000b98cd0` | `0x10` | 0 | thunk that tail-calls `f_7000b98ce0`, the PG_REWARD_UPCOMING_XP_TAB panel filler | body read (batch main-066) |
| `0x7000b98ce0` | `0x384` | 1 | fills the PG_REWARD_UPCOMING_XP_TAB panel: PROGRAM_LEVEL, PROGRAM_NEXT_LEVEL, PROGRAM_BAR_PROGRES... | body read (batch main-066) |
| `0x7000b9906c` | `0xd8` | 0 | loads DATA_PG_CURRENT_MISSION out of the DATA_PG missions array and walks to the mission entry | body read (batch main-066) |
| `0x7000b99144` | `0xc8` | 0 | reads rewards.reward.vcount from DATA_PG and branches on the pointer at +`0xf58` | body read (batch main-066) |
| `0x7000b99260` | `0x2d4` | 0 | reads the OffenseBest%d and DefenseBest%d stat pairs and compares them through `f_7000aa617c`; 208... | body read (batch main-066) |
| `0x7000b9964c` | `0x380` | 0 | QuickAction handler: reads action_type and game_mode from the argument block and routes to the Si... | body read (batch main-066) |
| `0x7000b99a40` | `0xb0` | 0 | consumes items.item.vcount from LEVELUPS: clears the byte at +`0x30d` and rebuilds the reward entry | body read (batch main-066) |
| `0x7000b99af0` | `0x90` | 0 | increments the counter at +`0x150`, then reads items.item.vcount from LEVELUPS and clears the byte... | body read (batch main-066) |
| `0x7000b99b80` | `0x108` | 0 | reads has_unlimited_reward from DATA_PR with `f_70007dbf20` and returns the parsed value | body read (batch main-066) |
| `0x7000b99c88` | `0x124` | 0 | reads is_featured_program from the DATA_PG program node and returns the parsed value | body read (batch main-066) |
| `0x7000b99e14` | `0x124` | 0 | reads just_completed_program from the DATA_PG program node and returns the parsed value | body read (batch main-066) |
| `0x7000b99f38` | `0x128` | 0 | reads unlimited_tickets_earned and max_bonus_tickets from DATA_PR and applies the ticket bonus | body read (batch main-066) |
| `0x7000b9a060` | `0x44` | 0 | calls UnlimitedRewardsBar helper `f_7000b9d42c` and sets +`0xf8` | body read (batch 094) |
| `0x7000b9a0a4` | `0xec` | 0 | shows or hides the UnlimitedRewardsBar from has_unlimited_reward in DATA_PR | body read (batch main-066) |
| `0x7000b9a2bc` | `0x1c0` | 0 | fills the REWARD OPTIONS panel from DATA_PG_CURRENT_REWARD: type_id, quick_sell_price and market_... | body read (batch main-066) |
| `0x7000b9a47c` | `0x154` | 0 | level-up check: tests the result of `f_7000d74ba4` against LEVEL UP/PRESTIGE UP and calls `f_7000b9c`... | body read (batch main-066) |
| `0x7000b9a780` | `0x954` | 0 | post-game reward parse, 644 lines: reads client_mission_ids, popper_item_ids, item_archetype_id a... | body read (batch main-066) |
| `0x7000b9b0dc` | `0xb4` | 0 | settles tickets_consumed against unlimited_tickets_earned and max_bonus_tickets under the DATA_PR... | body read (batch main-066) |
| `0x7000b9b190` | `0x390` | 0 | packs the arena game summary for upload: uuid, up_post_game, mini_run_id and opp_team_idx into AG... | body read (batch main-066) |
| `0x7000b9b520` | `0x46c` | 1 | reads the itemseq_skill_mod_rookie/veteran/allstar entries from the Modes and Skills nodes; 309 l... | body read (batch main-066) |
| `0x7000b9b9a0` | `0x90` | 0 | handles program advance on list +`0x138`, sets Param_Chan9FeedbackInvertPhase | body read (batch 094) |
| `0x7000b9ba30` | `0x58` | 0 | daily reset: clears the DAILY node through `f_70007df44c` and rebuilds it with `f_70007df6f8`/f_70007... | body read (batch main-066) |
| `0x7000b9ba88` | `0x28c` | 0 | builds Missions_Reward_Info from mission_ids and missions_reward_info with snprintf and memcpy; 1... | body read (batch main-066) |
| `0x7000b9bf44` | `0x2c` | 0 | deleting destructor: calls `f_7000b9bdc0` then frees object | body read (batch 094) |
| `0x7000b9bf70` | `0x1a0` | 0 | slot 6 of the ol_UniversalProfile_PostGame widget: zeroes the +`0xfb` byte and the +`0x61` word of th... | body read (batch main-066) |
| `0x7000b9c110` | `0x150` | 0 | slot 7 initialiser: zeroes the counter at +`0x130` and refreshes DATA_PG_CURRENT_MISSION through f_... | body read (batch main-066) |
| `0x7000b9c260` | `0x144` | 2 | picks the CARD_99_%d, CARD_77_%d or CARD_33_%d art for DATA_PG_CURRENT_REWARD from the +`0xfc` index | body read (batch main-066) |
| `0x7000b9c438` | `0x174` | 0 | opens the Online ol_UniversalProfile_PostGame screen: looks the widget up by name with strcasecmp... | body read (batch main-066) |
| `0x7000b9c5ac` | `0x50` | 2 | builds ol_UniversalProfile_PostGame request via `f_7000889b88` | body read (batch 094) |
| `0x7000b9c5fc` | `0x94` | 1 | screen-open helper: strcmp-checks the name ol_UniversalProfile_PostGame and calls `f_700089c840` wi... | body read (batch main-066) |
| `0x7000b9c690` | `0x390` | 0 | slot 8: formats the daily timer text, choosing between the expired and next-daily-ready strings;... | body read (batch main-066) |
| `0x7000b9ca20` | `0x70` | 1 | tears down the UniversalProfileState holder: checks `f_7000aa617c`/`f_7000aa56c0`, then calls f_7000a... | body read (batch main-066) |
| `0x7000b9ca90` | `0x830` | 1 | reads the "program"/"progress"/"goal"/"remaining" progress fields and rebuilds the record, copyin... | body read (batch main-067) |
| `0x7000b9d42c` | `0x120` | 1 | finds the "RadialBarFill" element under "UnlimitedRewardsBar" via `f_700088e520` and passes 1 to f_... | body read (batch main-067) |
| `0x7000b9d54c` | `0x124` | 2 | same bar lookup but for "FlatBarFill" under "UnlimitedRewardsBar", then `f_700089e8c4` with `x2` = 1 | body read (batch main-067) |
| `0x7000b9d670` | `0x124` | 2 | second copy of the "RadialBarFill" setup, reached from the same two reward-bar caller sites | body read (batch main-067) |
| `0x7000b9d794` | 0xc | 0 | returns `x0 + 0x43d`, the `"ol_UniversalProfile_PostGame"` class-name pointer for vtable slot 4 | body read (batch main-067) |
| `0x7000b9d7c4` | 0x4 | 0 | destructor thunk for vtable `0x70021b6628` slot 1: tail-calls free on `x0` | body read (batch main-067) |
| `0x7000b9d8f4` | 0x4 | 0 | destructor thunk for vtable `0x70021b6690` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9d8f8` | `0x94` | 0 | slot 2: operator new plus `f_70008a8948` when +`0x18` fits | body read (batch 094) |
| `0x7000b9d9ec` | 0x4 | 0 | destructor thunk for vtable `0x70021b66d0` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9da0c` | 0x4 | 0 | destructor thunk for vtable `0x70021b66f8` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9db38` | 0x4 | 0 | destructor thunk for vtable `0x70021b6768` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9db3c` | `0x248` | 0 | `std::basic_string` copy-assignment: strlen + memmove into the buffer at +`0x10`, growing it through... | body read (batch main-067) |
| `0x7000b9dd84` | `0x160` | 1 | `std::basic_string` move-assignment counterpart: releases the old buffer with `f_70008dc780` and take... | body read (batch main-067) |
| `0x7000b9dfb8` | `0x18` | 1 | vector length_error path: adds `0x4c0` to `x0` and hands the "vector" string to the throw helper f_70... | body read (batch main-067) |
| `0x7000b9dfe0` | `0x120` | 1 | writes the `"REWARD_COUNT"`/`"HIGHLIGHT_INDEX"`/`"SELECTED_INDEX"`/`"BUTTON_TAB"` entries of the node at... | body read (batch main-067) |
| `0x7000b9e100` | `0x39c` | 0 | fills DATA_RG/DATA_RG_REWARDS/DATA_POSSIBLE_REWARDS from `"program_id"`/`"slot_count"`; sets +`0xa4` =... | body read (batch main-067) |
| `0x7000b9e49c` | `0x64` | 1 | reads the `"program_id"` entry at +`0x7c4` and takes the id from `LD32[x0+0x1b8]` of the object found | body read (batch main-067) |
| `0x7000b9e544` | `0x5c` | 0 | reads `"slot_id"` under DATA_SELECTED_REWARD (table at +`0x2ac`) and returns it as an int, 0 when absent | body read (batch main-067) |
| `0x7000b9e5a0` | `0x2cc` | 0 | walks the DATA_SELECTED_REWARD list by "index" using the count at +`0xb8`, then tail-calls `f_7000b9`... | body read (batch main-067) |
| `0x7000b9e998` | `0x28` | 0 | deleting destructor: calls `f_7000b9e8e4` then frees object | body read (batch 094) |
| `0x7000b9e9c0` | `0x180` | 0 | ol_RewardGame reset: calls `f_70007df4cc`, zeroes +`0xa8` and clears the vector at +`0x110` | body read (batch main-067) |
| `0x7000b9ee60` | `0x174` | 0 | class factory: strcasecmp against `"ol_RewardGame"` then `f_7000898620`/`f_700089e010` build the instance | body read (batch main-067) |
| `0x7000b9efd4` | 0xc | 0 | returns the `"ol_RewardGame"` class-name pointer at `x0 + 0x757` (vtable slot 4) | body read (batch main-067) |
| `0x7000b9f004` | 0x4 | 0 | destructor thunk for vtable `0x70021b68e8` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9f008` | `0x248` | 0 | `std::basic_string` copy-assignment for vtable `0x70021b68e8`: strlen + memmove into the buffer at +`0x10` | body read (batch main-067) |
| `0x7000b9f250` | `0x160` | 1 | `std::basic_string` move-assignment for vtable `0x70021b68e8` (slot 3): releases the old buffer with... | body read (batch main-067) |
| `0x7000b9f484` | 0x4 | 0 | destructor thunk for vtable `0x70021b6960` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9f5b4` | 0x4 | 0 | destructor thunk for vtable `0x70021b69c8` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000b9f6e0` | `0x14` | 1 | vector helper: adds `0x4c0`, calls the throw helper `f_700000e650`, then tail-calls `f_7000b9f6f4` | body read (batch main-067) |
| `0x7000b9f6f4` | `0x1c` | 2 | vector length_error throw helper: `x0 + 0x4c0` and the "vector" string go to `f_700000e650`; two trap... | body read (batch main-067) |
| `0x7000b9f720` | `0x350` | 1 | writes `"CUR_INDEX"`/`"ITEM_PREVIEW"`/`"ITEM_TYPE"`/`"ITEM_FAVOR"`/`"ITEM_STATUS"`/`"HIGHLIGHT_TAB"` plus a f... | body read (batch main-067) |
| `0x7000b9fa70` | `0x450` | 0 | CVaultView::PlayerCreationList setup: writes the "page"/`"per_page"`/`"player_id"` search options int... | body read (batch main-067) |
| `0x7000b9fec0` | `0xa0` | 0 | writes the "uuid" key at +`0xb91` from the id at +`0x560` and the index at +`0x558` | body read (batch main-067) |
| `0x7000b9ff60` | `0x88` | 0 | same "uuid" write as `0x7000b9fec0` but sourced from `x0`'s +`0x560` field, plus the +`0xfdd` table | body read (batch main-067) |
| `0x7000b9ffe8` | `0x9c` | 0 | writes `"player_creation_id"`/"uuid"/"rating" for one creation record via `f_7000a14360`/`f_7000a14e70` | body read (batch main-067) |
| `0x7000ba0084` | `0x260` | 0 | parses the per-record `"player_creation[%d].player_id"` and player_creation[%d].id fields into the... | body read (batch main-067) |
| `0x7000ba02e4` | `0x264` | 1 | face-scan response: reads "uuid"/`"data_bin_url"`/`"logo_bmp_url"`, logs each and sets +`0x21f0` = 1 | body read (batch main-067) |
| `0x7000ba0548` | `0x458` | 0 | upload-complete handler: reads "UUID"/`"UPLOAD_SUCCESS"`/`"np_account_id"`/"PLAYER" and finishes the... | body read (batch main-067) |
| `0x7000ba09a0` | `0x140` | 0 | reads `"face_scans"`/`"face_scan"`/`"data_url"` out of the reply and logs the URL it received | body read (batch main-067) |
| `0x7000ba0ae0` | `0x58` | 0 | looks up the `"VAULT_UPLOAD"` table at +`0x77d` and calls `f_70008be208` when the entry exists | body read (batch main-067) |
| `0x7000ba0b94` | `0x7c` | 0 | frees +`0x21d0` payload buffer, resets via `f_7000d74ba4` | body read (batch 094) |
| `0x7000ba0c40` | `0xb8` | 0 | stores payload size at +`0x21dc` and logs Payload size RAW | body read (batch 094) |
| `0x7000ba0cf8` | `0x80` | 0 | clears +`0x21d0` buffer pointer and a trailing byte | body read (batch 094) |
| `0x7000ba0dc4` | `0x4c` | 0 | stores atoi of argument at +`0x564` | body read (batch 094) |
| `0x7000ba0e10` | `0x80` | 0 | logs preview download error with index +`0x558`, moves focus | body read (batch 094) |
| `0x7000ba103c` | `0x154` | 0 | formats text with snprintf for entry at +`0x2160` | body read (batch 094) |
| `0x7000ba1190` | `0x5ac` | 0 | parses the "VAULT_SEARCH_OPTIONS" block, dispatching on "SLIDER"/"ROSTER"/"PLAYER"/"LOGO"/"STADIU... | body read (batch main-067) |
| `0x7000ba1770` | `0x80` | 0 | writes PLAYER_CREATION[%d].PLAYER_ID from the index at +`0x558` through the VAULTD table helpers | body read (batch main-067) |
| `0x7000ba17f0` | `0x124` | 0 | parses `"total_pages"` with atoi and stores the page count through the VAULTD table | body read (batch main-067) |
| `0x7000ba1914` | `0x2c` | 0 | logs the "Vita Has finished or is not Auto Saving anymore yay!!!!!" message through `f_7001539c80` | body read (batch main-067) |
| `0x7000ba1940` | `0x810` | 0 | loops over PLAYER_CREATION.VCOUNT, reads PLAYER_CREATION[%d].UUID and calls `f_7000ba62b4` per index | body read (batch main-067) |
| `0x7000ba2150` | `0xd0` | 0 | reads the `"VAULT_SEARCH_OPTIONS"` value at +`0xb60` and returns 1 when found, else logs the missing... | body read (batch main-067) |
| `0x7000ba2220` | `0x6c` | 0 | same `"VAULT_SEARCH_OPTIONS"` read at +`0xb60` but returns 0 after reporting the missing option | body read (batch main-067) |
| `0x7000ba228c` | `0xcc` | 0 | reads `"VAULT_SEARCH_OPTIONS"` and copies [`x19`+`0xe0`] into the sub-object at +`0x2148` | body read (batch main-067) |
| `0x7000ba2358` | `0x34` | 0 | stores atoi of argument at +`0x5d0` | body read (batch 094) |
| `0x7000ba2394` | `0x4c` | 0 | parses atoi and adds it to dword +`0x550` | body read (batch 094) |
| `0x7000ba23e0` | `0x70` | 0 | reads the `"VAULT_SEARCH_OPTIONS"` value at +`0xb60` and returns 0, calling `f_70008be280` only on a miss | body read (batch main-067) |
| `0x7000ba2450` | `0x24c` | 3 | sleeps 500 microseconds per pass while advancing paging at +`0x100` | body read (batch 094) |
| `0x7000ba26cc` | `0x754` | 0 | CVaultView::DoUpload: creates the transaction via `f_70009b6ad8`, stores it at +`0x2200` and logs eac... | body read (batch main-067) |
| `0x7000ba2e28` | `0x3c` | 0 | logs the upload result from +`0x21f0` and returns 1 when that field is non-zero | body read (batch main-067) |
| `0x7000ba2e6c` | `0x128` | 0 | debug face scan: sets the byte at +`0x2291`, drives `f_7000ba7d00` and returns 1000 (`0x3e8`) as a delay | body read (batch main-067) |
| `0x7000ba3218` | `0x2d4` | 0 | unpacks the downloaded face_scan zip (csv/jpg/mtl/obj) into the object at +`0x2310` and reports "Zi... | body read (batch main-067) |
| `0x7000ba34ec` | `0x240` | 0 | writes PLAYER_CREATION[%d].platform_id/.platform from the platform string via `f_700153a4d0` (XBLWEB) | body read (batch main-067) |
| `0x7000ba372c` | `0x384` | 1 | formats the PLAYER_CREATION[%d] PLAYER_ID/ID/USERNAME/NAME records with sprintf into the VAULTD save | body read (batch main-067) |
| `0x7000ba3ab0` | `0x3a0` | 0 | loads the "DescriptionText" widget's text into the string at +`0x10`, skipping when the +1 byte is 1 | body read (batch main-067) |
| `0x7000ba3e50` | `0x394` | 0 | same text load for the `"T_SLNameEntry"` widget: strlen/memmove copy after the +1 byte early-out | body read (batch main-067) |
| `0x7000ba41e4` | `0x30` | 1 | stores atoi of argument at +`0x544` and clears +`0x570` | body read (batch 094) |
| `0x7000ba4214` | `0x3b8` | 2 | creation-type dispatch: maps `"CREATION_TYPE"` plus PLAYER_TYPE/LOGO_TYPE/SLIDER_TYPE/ROSTER_TYPE/S... | body read (batch main-067) |
| `0x7000ba4bc0` | `0x24` | 0 | deleting destructor: calls `f_7000ba45cc` then frees object | body read (batch 094) |
| `0x7000ba4be4` | `0x28` | 0 | deleting destructor for -`0x98` subobject: `f_7000ba45cc` then free | body read (batch 094) |
| `0x7000ba4c0c` | `0xf4` | 0 | slot 6 SaveUtil handler: frees +`0x21d0` payload, calls `f_70004dda60` | body read (batch 094) |
| `0x7000ba4d00` | `0x7d4` | 1 | builds the vault filter/sort option tables ("Name, Online ID", the ALL/NONE lists, `"CRAS_STUB2"`)... | body read (batch main-067) |
| `0x7000ba54d4` | `0x518` | 1 | slot 7: resets keyboard state and frees +`0x21d0` buffer | body read (batch 094) |
| `0x7000ba59ec` | `0x80c` | 0 | ol_Vault slot 8: writes player_creation[%d].position/.role/.favor and PLAYER_CREATION[%d].descrip... | body read (batch main-067) |
| `0x7000ba6230` | `0x84` | 1 | compares string lengths with strlen and memcmp, logs mismatch | body read (batch 094) |
| `0x7000ba62b4` | `0x69c` | 3 | downloads one index's preview payload and MD5-checks it, logging "Error downloading preview B at... | body read (batch main-067) |
| `0x7000ba6950` | `0xc8` | 1 | builds StadiumVault payload from +`0x21d0` buffer and +`0x21dc` size | body read (batch 094) |
| `0x7000ba6b20` | `0x71c` | 1 | serialises one vault entry (D_PLAYER_INFO, "PLAYER NAME:%s") into a new[] payload prefixed "Stadi... | body read (batch main-067) |
| `0x7000ba723c` | `0x22c` | 2 | finds text input widget, logs failure when not located | body read (batch 094) |
| `0x7000ba7468` | `0x2c0` | 2 | second text-input handler, logs failed to locate text input | body read (batch 094) |
| `0x7000ba77bc` | `0x180` | 1 | CVaultView::GetDownloadURL: builds the URL from PLAYER_CREATION[%d].player_id/.year and reports t... | body read (batch main-067) |
| `0x7000ba7ac4` | `0x1bc` | 1 | maps the type at +`0x540` (1..5) to the "PlayerVault-"/"RosterVault-"/"SliderVault-"/"LogoVault-"/"... | body read (batch main-067) |
| `0x7000ba7c80` | `0x80` | 1 | compares string with strlen and memcmp then tail `f_7000ba7d00` | body read (batch 094) |
| `0x7000ba7d00` | `0x2c4` | 2 | thread-safe static init with `__cxa_guard`, calls `f_70005485d0` | body read (batch 094) |
| `0x7000ba7fc4` | `0x34` | 1 | computes strlen then tail-calls `f_70000e38a8` string helper | body read (batch 094) |
| `0x7000ba7ff8` | `0x134` | 1 | CVaultView::OnReceive logging: prints the OnReceive banner and the per-field status lines via f_7... | body read (batch main-067) |
| `0x7000ba8134` | 0xc | 0 | returns the `"ol_Vault"` class-name pointer at `x0 + 0xa6f` (vtable slot 4) | body read (batch main-067) |
| `0x7000ba8164` | 0x4 | 0 | destructor thunk for vtable `0x70021b6a38` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8174` | 0xc | 0 | returns the "VaultPoolClient" class-name pointer at `x0 + 0x8c` | body read (batch main-067) |
| `0x7000ba8180` | 0x4 | 0 | destructor thunk for vtable `0x70021b6fe8` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8184` | `0x248` | 0 | `std::basic_string` copy-assignment for vtable `0x70021b6fe8`: strlen + memmove into the buffer at +`0x10` | body read (batch main-067) |
| `0x7000ba83cc` | `0x160` | 1 | `std::basic_string` move-assignment for vtable `0x70021b6fe8` (slot 3): releases the old buffer with... | body read (batch main-067) |
| `0x7000ba8600` | 0x4 | 0 | destructor thunk for vtable `0x70021b7060` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8730` | 0x4 | 0 | destructor thunk for vtable `0x70021b70c8` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8734` | `0x94` | 0 | slot 2: operator new plus `f_70008a8948` when +`0x18` fits | body read (batch 094) |
| `0x7000ba8828` | 0x4 | 0 | destructor thunk for vtable `0x70021b7108` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8848` | 0x4 | 0 | destructor thunk for vtable `0x70021b7130` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba884c` | `0x94` | 0 | slot 2: operator new and `f_70008a8948` with `f_700089c1a0` vtable | body read (batch 094) |
| `0x7000ba8938` | 0x4 | 0 | destructor thunk for vtable `0x70021b7170` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba8b00` | `0xac` | 1 | writes the "ROOMDESC" property into the packet at [`x1`+`0x4e8`] and sets its 16-bit flag at +`0x16` to 1 | body read (batch main-067) |
| `0x7000ba8bac` | `0x64` | 0 | writes "page" under SERVICE_LIST, passing the counter at +`0xa0` incremented by one | body read (batch main-067) |
| `0x7000ba8c10` | `0x110` | 0 | reads SERVICE_LIST lobby_channels and builds the GameRoomTable filter from min_skill/max_skill/pl... | body read (batch main-067) |
| `0x7000ba8d20` | `0xd4` | 0 | resets the lobby-channel list at +`0x98` and parses LOBBY_CHANNELS.LOBBY_CHANNEL[%d] entries | body read (batch main-067) |
| `0x7000ba8df4` | `0xc0` | 0 | reads `"lobby_channels.page"`/`"lobby_channels.total_pages"` and returns 2 when the page entry is absent | body read (batch main-067) |
| `0x7000ba8eb4` | `0x8c` | 0 | reads `"lobby_channels.page"` and stores the parsed page number into the 32-bit field at +`0xa0` | body read (batch main-067) |
| `0x7000ba8f40` | `0x180` | 0 | reads the "name" field of the channel object at +`0x98` and copies it into the string at `x1` | body read (batch main-067) |
| `0x7000ba90f8` | 0x4 | 1 | tail-calls the ol_GameRoomList base destructor `f_70007e10f0` (vtable slot 0) | body read (batch main-067) |
| `0x7000ba90fc` | `0x24` | 0 | deleting destructor: calls `f_7000ba90f8` then frees object | body read (batch 094) |
| `0x7000ba9120` | `0xf4` | 0 | ol_GameRoomList slot 8: parses the "description" field of the packet at [`x1`+`0x4e8`] via `f_7000df0aa0` | body read (batch main-067) |
| `0x7000ba9214` | `0x34` | 0 | on "CHATROOM ACTIVATED": resets +`0x98` and the +`0xa0` counter, then logs the message | body read (batch main-067) |
| `0x7000ba9248` | `0x40` | 0 | on "CHATROOM DEACTIVATED": zeroes +`0x98` and +`0xa0`, logs, then tail-calls `f_70007df4d0` | body read (batch main-067) |
| `0x7000ba9288` | 0xc | 0 | returns the `"ol_GameRoomList"` class-name pointer at `x0 + 0xc16` (vtable slot 4) | body read (batch main-067) |
| `0x7000ba92b8` | 0x4 | 0 | destructor thunk for vtable `0x70021b7328` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba92bc` | `0x248` | 0 | `std::basic_string` copy-assignment for vtable `0x70021b7328`: strlen + memmove into the buffer at +`0x10` | body read (batch main-067) |
| `0x7000ba9504` | `0x160` | 1 | `std::basic_string` move-assignment for vtable `0x70021b7328` (slot 3): releases the old buffer with... | body read (batch main-067) |
| `0x7000ba9738` | 0x4 | 0 | destructor thunk for vtable `0x70021b73a0` slot 1: tail-calls free | body read (batch main-067) |
| `0x7000ba9868` | `0x94` | 0 | widget lookup for "StadiumSelect": `f_700088e520` finds it, then `f_70008a1448`/`f_70007de56c`/`f_7000c8`... | body read (batch main-067) |
| `0x7000ba98fc` | `0x90` | 0 | parses the home/away answer: strcmp against "Away"/"Home", then `f_7000c7de3c` or `f_7000c7e240` | body read (batch main-067) |
| `0x7000ba9ab8` | `0x514` | 0 | builds the `"TS_CONTROLLER_M%d"` and `"P%d_%s_BOT_TO_MID"`/`"P%d_%s_%s_TO_MID"` names with snprintf for... | body read (batch main-067) |
| `0x7000ba9fcc` | `0x41c` | 0 | home/away arrow handler: branches on the byte at +`0xf08` and compares "AWAY"/"HOME" to pick the ar... | body read (batch main-067) |
| `0x7000baa3e8` | `0x108` | 0 | hides the controller arrows: strcasecmp/atoi on "AWAY"/"HOME", then `f_7000bae19c` (Hide_Controller... | body read (batch main-067) |
| `0x7000baa4f0` | `0x2a8` | 0 | finds the `"TS_CONTROLLER_M%d"` widget with snprintf + `f_700088e520` and rebuilds its arrow graphics | body read (batch main-067) |
| `0x7000baa798` | `0x180` | 0 | strcmp's the string at `x1`+`0x804` and formats a `"TS_OptionsScroller%s"` widget name with snprintf | body read (batch main-068) |
| `0x7000baaa10` | `0x154` | 0 | parses atoi then updates widget via `f_7000bae954` and `f_70008e16f0` | body read (batch 094) |
| `0x7000baab64` | `0x5c` | 0 | parses `x3` with atoi, bounds-checks it, returns table entry | body read (batch 095) |
| `0x7000baabc0` | `0x484` | 0 | parses `x3` with atoi then drives five layout helpers, 309 more ops | body read (batch 095) |
| `0x7000bab298` | `0x8c` | 0 | parses `x3` with atoi, bounds-checks 1..N, calls `f_7000bad898` | body read (batch 095) |
| `0x7000bab8e8` | `0x184` | 0 | tests the button/controller ids `0x13` and 0x1 and shows or hides the controller arrows | body read (batch main-068) |
| `0x7000baba6c` | `0x604` | 0 | compares the away/home mode strings and builds the team screen setup; 3 unreachable trap sites | body read (batch main-068) |
| `0x7000bac5f0` | `0xd8` | 0 | reads and advances the int at +`0x5998` of `x0`, then builds the TS_CONTROLLER_TL/TR arrow names | body read (batch main-068) |
| `0x7000baca7c` | `0x48` | 0 | validates `x3` string argument then parses it with atoi | body read (batch 095) |
| `0x7000bacac4` | `0x48` | 0 | strcmp's the string at `x1`+`0x490` against "true" and stores the resulting flag near +`0x59a0` | body read (batch main-068) |
| `0x7000bacb50` | `0x70` | 0 | case-insensitively matches the mode string at `x1`+`0x111` against the batting/pitching practice name... | body read (batch main-068) |
| `0x7000bacc14` | `0x60` | 0 | compares argument with string at `x1`+`0x54a` using strcmp | body read (batch 095) |
| `0x7000bacc74` | `0xac` | 0 | parses `x3` with atoi, checks result above 4, 673 more ops | body read (batch 095) |
| `0x7000bacd30` | `0x2d8` | 1 | vtable slot 400: writes the HOME_TEAM/AWAY_TEAM uniform table at +`0x98` and tails `f_7000df0950` | body read (batch main-068) |
| `0x7000bad008` | `0x828` | 0 | TeamSelect screen update: builds the home/away option scrollers and makes one indirect virtual call | body read (batch main-068) |
| `0x7000bae19c` | `0x514` | 2 | formats the `"P%d_TO_%s_TOP"` home/away label with snprintf and updates the controller arrow names | body read (batch main-068) |
| `0x7000bae6b0` | `0x2a4` | 4 | parses `x3` with atoi, looks up `f_70005398c0`, calls `f_7000bae954` | body read (batch 095) |
| `0x7000baef00` | 0xc | 0 | returns a pointer to the "TeamSelect" name field at `x0`+`0x677` | body read (batch main-068) |
| `0x7000baf248` | 0xc | 3 | looks up the "DiamondDynasty" table key at `x1`+`0xfa5` and tails the object fetch `f_70007e1280` | body read (batch main-068) |
| `0x7000baf364` | `0x24` | 10 | indexes the +`0xb80` pointer table by `x0` (up to `0x4f`), adds `0x30d`, falling back to "EMPTY" | body read (batch main-068) |
| `0x7000baf838` | `0xbc` | 1 | GameModesMain_ForBeta destruction path: tears down the child at +`0x168` and frees the object | body read (batch main-068) |
| `0x7000baf980` | `0x30` | 0 | if the flag check `f_7000ab0188` passes, shows the song callout through `f_7000ab222c` | body read (batch main-068) |
| `0x7000baf9b0` | `0x30` | 0 | same flag check, then runs the other song-callout handler `f_7000ab13b8` | body read (batch main-068) |
| `0x7000baf9e0` | `0xf0` | 1 | pushes the title loading screen: checks `f_70007c8498`, builds it with `f_7000aa617c` and matches nam... | body read (batch main-068) |
| `0x7000bafad0` | `0x4e0` | 0 | builds the title loading screen group name with snprintf and wires the profile-changed and activi... | body read (batch main-068) |
| `0x7000bb0020` | `0x8f8` | 0 | large update: looks up UserSettings then 1253 more ops | body read (batch 095) |
| `0x7000bb0918` | `0x1158` | 0 | large frontend build for the game modes main: creates the HotbarRoot, IconsAndTicker and LoadingS... | body read (batch main-068) |
| `0x7000bb1a70` | `0xbc` | 2 | allocates `0x59a8`-byte object, runs `f_7000bad9d0` and `f_7000bdbad8` | body read (batch 095) |
| `0x7000bb1b2c` | `0x1ac` | 1 | allocates `0x3e20` bytes, constructs `f_7000ca3ba0`, adds PlayListIcon | body read (batch 095) |
| `0x7000bb1df4` | `0xc0` | 1 | allocates a `0x98`-byte FileManagementMain screen and pushes it through `f_70007e21d0` | body read (batch main-068) |
| `0x7000bb1eb4` | `0x484` | 1 | if `f_7000bb2604` passes, allocates a `0xa0`-byte ContractNegotiation_Coaches screen and pushes it | body read (batch main-068) |
| `0x7000bb2490` | `0x174` | 1 | builds the TransactionHandbook screen from two allocations (`0x210` and `0x30a8` bytes) and pushes it | body read (batch main-068) |
| `0x7000bb26dc` | `0x298` | 0 | maps the game-mode index (5 to 8) to ExperienceSelect, TeamSelect_Career or TeamSelect_Playoffs | body read (batch main-068) |
| `0x7000bb2ae8` | `0x198` | 0 | vtable slot 24: thread-local guard, reads [`x21`+`0xe20`], returns 0 | body read (batch 095) |
| `0x7000bb2c80` | `0x234` | 0 | vtable slot 25: thread-local guard on [`x22`+`0xe20`], then 302 ops | body read (batch 095) |
| `0x7000bb36dc` | `0x64` | 1 | if [`x22`+`0xa38`] set, allocates with operator new and calls `f_7000baf388` | body read (batch 095) |
| `0x7000bb3798` | `0x2a0` | 0 | enters the front-end loop and launches the game from the game modes main screen | body read (batch main-068) |
| `0x7000bb3a38` | `0x19c` | 0 | per-frame update: runs the Method_Update helper and refreshes the UniversalProfileState page at +... | body read (batch main-068) |
| `0x7000bb47d8` | `0x1a8` | 1 | logs the demo away/home team pair and starts the demo match through `f_7000baf9e0` | body read (batch main-068) |
| `0x7000bb4980` | `0x5a4` | 0 | exits the front-end loop: unregisters the profile state and online icon children and kicks the ha... | body read (batch main-068) |
| `0x7000bb50d0` | `0x58` | 0 | zeroes a path buffer with memset then snprintf's the frontend screen path, expanding $(PLATFORM) | body read (batch main-068) |
| `0x7000bb512c` | `0x150` | 0 | registers the coach/contract column getters on +`0x148` (acquisitiontype, coachgrade, coachtype, co... | body read (batch main-068) |
| `0x7000bb5320` | `0x100` | 0 | dispatches the selected online mode (home run derby or challenge of the week) and then starts the... | body read (batch main-068) |
| `0x7000bb56e8` | `0x630` | 0 | opens the online tutorial and notification overlay, building the ClosedCaption and PlayerCard chi... | body read (batch main-068) |
| `0x7000bb5ffc` | `0x8d8` | 0 | builds the create-player options screen with Transition, Background and Topbar layers | body read (batch main-068) |
| `0x7000bb68d4` | `0x21c` | 0 | shuts down the online query view: frees its texture and the object at +`0x138` | body read (batch main-068) |
| `0x7000bb6e00` | 0xc | 0 | returns a pointer to the "StateDynamicOption" name field at `x0`+`0xe3f` | body read (batch main-068) |
| `0x7000bb6e54` | 0xc | 0 | returns a pointer to the "PlayoffsHomeMain" name field at `x0`+`0x3c3` | body read (batch main-068) |
| `0x7000bb7090` | `0x170` | 0 | registers the FrontEnd flow entry: writes the timing constants and the +`0x1c` flag, then tails f_7... | body read (batch main-068) |
| `0x7000bb7210` | `0x1a0` | 1 | builds the franchise lock tab descriptor with the CV_ITEM_DESC, CV_ITEM_TIMER and CV_ITEM_STATUS... | body read (batch main-068) |
| `0x7000bb73b0` | `0x370` | 0 | parses the pack store filter block: reads filter and filter_id and branches on RTTS, PACKS and FR... | body read (batch main-068) |
| `0x7000bb7720` | `0x2f0` | 0 | parses the purchase record: product_id, quantity, purchase and uuid into the object at +`0xa0` | body read (batch main-068) |
| `0x7000bb7a10` | `0x5d0` | 0 | walks the products and redeemables arrays, reading platform_product_id, display_price and base_pr... | body read (batch main-068) |
| `0x7000bb7fe0` | `0x32c` | 1 | the platform-data twin of the purchase parser: product_id, quantity, purchase and uuid from the C... | body read (batch main-068) |
| `0x7000bb830c` | `0x34` | 0 | reads the `"purchase_uuid"` field into the purchase record at `x0`+`0xa0` | body read (batch main-068) |
| `0x7000bb8340` | `0x1c0` | 0 | reads flag at +`0xe6` then calls olPlayerCommerce::FetchCatalog | body read (batch 095) |
| `0x7000bb8500` | `0x1c` | 0 | calls `f_70009b7c80` then show_shop_product.redeem_all, returns 0 | body read (batch 095) |
| `0x7000bb851c` | `0x88` | 0 | shows the empty store page: looks up the view and builds the CV_Empty_Store text into +`0xe0` and +... | body read (batch main-068) |
| `0x7000bb85a4` | `0x2a0` | 0 | checks the platform product entitlement once, keyed by the store session id, against the +`0xe8` flag | body read (batch main-068) |
| `0x7000bb8844` | `0x234` | 0 | consumes the platform entitlement once when the +`0xe9` flag is set, then clears that flag | body read (batch main-068) |
| `0x7000bb8aa8` | `0x1b0` | 0 | loads the item_exclusives block and fills the EXCLUSIVE_ITEM and EXCLUSIVE_DATA rows | body read (batch main-068) |
| `0x7000bb8c58` | `0x60` | 0 | strcmp against string at +`0xe16`, then Show/HideStoreIcon | body read (batch 095) |
| `0x7000bb8cc0` | `0x208` | 0 | classifies the store category string (FRANCHISE, RTTS, PACKS, PACKSONLY, ENTITLEMENT, KOTH) into... | body read (batch main-068) |
| `0x7000bb8ec8` | `0x98` | 0 | tests whether the product lookup fails and returns 2 in that case | body read (batch main-068) |
| `0x7000bb8f60` | `0xe8` | 0 | atoi's the item_exclusive id, looks up its EXCLUSIVE_DATA row and returns 2 | body read (batch main-068) |
| `0x7000bb9048` | `0xa4` | 0 | reads the EXCLUSIVE_ITEM type_id and hands it to `f_7000a96738` | body read (batch main-068) |
| `0x7000bb914c` | `0xbc` | 0 | reads the product "uses" count from the CV_PLATFORM_DATA block | body read (batch main-068) |
| `0x7000bb922c` | `0xf8` | 0 | builds the developer shop menu with ONLINE STORE, OFFLINE STORE and CANCEL choices | body read (batch main-068) |
| `0x7000bb9324` | `0x148` | 0 | snprintf's the "Would you like to enter %s?" confirmation prompt for the selected product | body read (batch main-068) |
| `0x7000bb946c` | `0x2e4` | 0 | builds the free-claim confirmation dialog from the product name and cost under The Show Shop | body read (batch main-068) |
| `0x7000bb9750` | `0xe8` | 0 | copies the shop title and the "Would you like to open packs?" question into the dialog request | body read (batch main-068) |
| `0x7000bb9838` | `0x88` | 0 | shows the CV_TopLevel_NPFail dialog when the error flag at `x0`+`0xbf` is set | body read (batch main-068) |
| `0x7000bb9be0` | `0x230` | 0 | fills the EntitlementDescriptionBox text for the selected product from the store session | body read (batch main-068) |
| `0x7000bb9e10` | `0x1e0` | 0 | closes the commerce view: drops the +`0xf0` object and runs the store-icon hide path | body read (batch main-068) |
| `0x7000bb9ff0` | `0x3a0` | 0 | fills the entitlement description text and marks expired entries with "^c2^EXPIRED" | body read (batch main-068) |
| `0x7000bba390` | `0x5e8` | 2 | re-wraps the platform description text into the entitlement text area with memchr, warning when t... | body read (batch main-068) |
| `0x7000bbaa00` | `0x270` | 3 | expands the product_enum_value of a product into the CV_DATA uses list | body read (batch main-068) |
| `0x7000bbac70` | 0xc | 0 | returns a pointer to the `"ol_Commerce"` name field at `x0`+`0x6f4` | body read (batch main-068) |
| `0x7000bbacac` | 0xc | 0 | returns a pointer to the "CommerceView" name field at `x0`+`0x5a8` | body read (batch main-068) |
| `0x7000bbacc4` | 0xc | 0 | returns a pointer to the "CommerceView" name field at `x0`+`0x5a8`, the slot 4 copy | body read (batch main-068) |
| `0x7000bbb284` | `0x94` | 0 | vtable slot 2: compares [`x0`+`0x18`] with `x3`, allocates via operator new | body read (batch 095) |
| `0x7000bbb5a0` | `0x250` | 1 | builds the `0x120`-byte level and most-played stat record with the HRD_POS, LEVEL and MOST_PLAYED l... | body read (batch main-068) |
| `0x7000bbb7f0` | `0x148` | 0 | loads the vanity nameplate and icon plus the DD_TEAM_INFO fields from the universal profile | body read (batch main-068) |
| `0x7000bbb948` | `0x1b4` | 0 | reads global +`0x318`, strlen, builds XBLWEB request string | body read (batch 095) |
| `0x7000bbbb80` | 0x4 | 1 | constructs the universal profile view by tail-calling the generic widget constructor `f_70007e10f0` | body read (batch main-068) |
| `0x7000bbbc84` | `0xdc` | 1 | reads the profile view index at [owner+`0x318`]+`0xa658` and fetches the UNIVERSAL_PROFILE row | body read (batch main-068) |
| `0x7000bbbd60` | `0x740` | 0 | formats the profile summary: level and level_prog, the last five games, and play time shown as "u... | body read (batch main-068) |
| `0x7000bbc4a0` | 0xc | 0 | returns a pointer to the `"ol_UniversalProfile"` name field at `x0`+`0x234` | body read (batch main-068) |
| `0x7000bbc72c` | `0x1b0` | 0 | gets global singleton, allocates `0x58`-byte object, calls `f_70009321b0` | body read (batch 095) |
| `0x7000bbc938` | `0xbc` | 0 | maps the match state at +`0x2c0` (3, 6 or 4) to the CTS_MATCH_FAILED result | body read (batch main-068) |
| `0x7000bbca94` | `0x94` | 0 | opens the StadiumSelect screen by looking up the object and pushing the stadium picker | body read (batch main-068) |
| `0x7000bbce10` | `0x150` | 1 | builds the `0x120`-byte controller/team table (HOME_TEAM, AWAY_TEAM, TEAM_INDEX, CONTROLLER_IS flag... | body read (batch main-068) |
| `0x7000bbcf60` | `0x314` | 0 | CoopTeamSelect update: rebuilds the home/away option scrollers and the team record text | body read (batch main-068) |
| `0x7000bbe070` | `0x64` | 0 | marks the match complete: sets the byte at +`0x5901` and posts the CTS_MATCH_COMPLETE event | body read (batch main-068) |
| `0x7000bbe0d4` | `0x58` | 0 | posts the CTS_MATCH_FAILED event when the event lookup succeeds | body read (batch main-068) |
| `0x7000bbe1a0` | `0x374` | 0 | formats text with snprintf, then `f_7000aac4c4` and `f_700089de28` | body read (batch 095) |
| `0x7000bbe514` | 0xc | 0 | returns a pointer to the "CoopTeamSelect" name field at `x0`+`0x71a` | body read (batch main-068) |
| `0x7000bbe7fc` | `0x14` | 1 | throws the vector length_error from the +`0x4c0` sub-object, then tail-calls `f_7000bbe810` | body read (batch main-069) |
| `0x7000bbe820` | `0xa8` | 1 | writes the `"IS_MLB_NEWS"` name into a `0x20`-byte record at [`x1`+`0x918`] and hands it to `f_7000df0950` | body read (batch main-069) |
| `0x7000bbe8c8` | `0x54c` | 0 | RSS feed loader: reads the "reset"/"skip" arguments and fills the provider list under "RSS_PROVID... | body read (batch main-069) |
| `0x7000bbee14` | `0x17c` | 0 | RSS headline loader: walks `"RSS_HEADLINES"`/`"rss_items"` into `"rss_item"` records, defaulting text t... | body read (batch main-069) |
| `0x7000bbefa4` | `0x100` | 0 | finds an `"rss_item"` by "link" in `"RSS_HEADLINES"` and fills the caller's out struct (one indirect... | body read (batch main-069) |
| `0x7000bbf0a4` | `0x68` | 0 | reads the `"rss_providers"` array under `"RSS_PROVIDERS"` (name at `x1`+`0xae1`) and returns it through f... | body read (batch main-069) |
| `0x7000bbf10c` | `0x154` | 0 | reads the "page"/`"per_page"`/`"max_headlines"` paging fields for the `"rss_provider_id"` feed and vali... | body read (batch main-069) |
| `0x7000bbf260` | `0x200` | 0 | resolves the current story: matches "current_feed", "rss_provider_id" and "rss_item" and writes "... | body read (batch main-069) |
| `0x7000bbf578` | `0x1a0` | 0 | ol_NewsReader slot 6: calls `f_70007df4cc`, then notifies the +`0xe0` sub-object through its vtable | body read (batch main-069) |
| `0x7000bbf718` | `0x60` | 0 | ol_NewsReader slot 7: calls `f_70007df4d0`, dispatches through +`0xe0`'s vtable and stores a 32-bit v... | body read (batch main-069) |
| `0x7000bbf778` | `0x100` | 0 | ol_NewsReader slot 8: reads the `"rss_provider[%d].mlb_team_id"` key out of `"RSS_PROVIDERS"` | body read (batch main-069) |
| `0x7000bbf878` | 0xc | 0 | returns the +`0x26c` sub-object, where the `"ol_NewsReader"` name string lives | body read (batch main-069) |
| `0x7000bbf9d8` | 0x4 | 0 | basic_string-shaped slot 1: tail-calls free, releasing the object's string storage | body read (batch main-069) |
| `0x7000bbf9dc` | `0x248` | 0 | `std::string` assign: checks +`0x18`, copies with strlen/memmove and allocates through `f_70004c8040` | body read (batch main-069) |
| `0x7000bbfc24` | `0x160` | 1 | string copy helper called by slot 2: strlen plus memmove into the destination, growing via f_7000... | body read (batch main-069) |
| `0x7000bbfe58` | `0x10c` | 0 | constructs the "TboxCredits" widget: loads `"Credits.txt"`, expands "$(PLATFORM)" and formats the p... | body read (batch main-069) |
| `0x7000bbff64` | `0x90` | 0 | TboxCredits teardown: same +`0x26` tag test, then releases the widget through `f_700086bef4` and free | body read (batch main-069) |

</details>
<details>
<summary><code>0x7000bc0000</code> – <code>0x7000bfffff</code> · 314 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000bc0130` | `0x374` | 1 | builds a file path with snprintf into an operator new[] buffer, cached behind a `__cxa_guard` static | body read (batch main-069) |
| `0x7000bc04c8` | 0xc | 0 | returns the +`0x60a` string pointer, where the "Credits" widget name lives | body read (batch main-069) |
| `0x7000bc0658` | `0xa0` | 0 | parses `x3` with atoi, then calls `f_700181b000` and `f_700181a850` | body read (batch 095) |
| `0x7000bc0728` | 0x4 | 1 | RosterControlMain slot 0 destructor body: tail-calls `f_70007e10f0`; its slot 1 pair then frees the... | body read (batch main-069) |
| `0x7000bc0750` | 0xc | 0 | returns the +`0xcac` pointer holding the "RosterControlMain" name | body read (batch main-069) |
| `0x7000bc0918` | `0x50` | 0 | parses `x3` with atoi, stores derived 0/1 flag at +`0xa8` | body read (batch 095) |
| `0x7000bc09ec` | `0x54` | 0 | parses `x3` with atoi, compares with 1, calls `f_700041025c` | body read (batch 095) |
| `0x7000bc0a40` | `0x54` | 0 | parses `x3` with atoi, stores derived 0/1 flag at +`0xab` | body read (batch 095) |
| `0x7000bc0a94` | `0xa8` | 0 | parses `x3` with atoi, then calls `f_70004101dc` and `f_700040ff24` | body read (batch 095) |
| `0x7000bc0c7c` | `0xa8` | 0 | parses `x3` with atoi, then calls `f_700181a6fc` and `f_700183b3c0` | body read (batch 095) |
| `0x7000bc0da0` | `0x10` | 0 | forwarder to `f_7000bc0db0`, the routine that fills the `"POSITION_DISABLED_TAB"` UI table | body read (batch main-069) |
| `0x7000bc0db0` | `0xe8` | 1 | fills the position-tab table (`"POSITION_STR"`, `"POSITION_SELECTED_TAB"`, `"POSITION_DISABLED_TAB"`) a... | body read (batch main-069) |
| `0x7000bc0edc` | `0x38` | 0 | BpCreation slot 6: creates the "SaveUtil" helper, inits `f_7000aa56c0` and sets the +`0xa8` field to... | body read (batch main-069) |
| `0x7000bc0f14` | `0x18` | 0 | BpCreation slot 7: calls `f_70007df4d0` then the "ResetOnlineKeyboardState" routine | body read (batch main-069) |
| `0x7000bc0f2c` | `0x1f8` | 0 | BpCreation slot 8 event handler: `f_7000df0e34` setup, then a branch chosen by the `x22` argument | body read (batch main-069) |
| `0x7000bc1148` | 0xc | 0 | returns the +`0x67f` pointer where the "BpCreation" name lives | body read (batch main-069) |
| `0x7000bc12a8` | `0x80` | 0 | reads the "Repertoire" property (name at `x1`+`0x904`) into a stack local and passes it to `f_7000bc3b04` | body read (batch main-069) |
| `0x7000bc1328` | `0x2b0` | 0 | handles "PitchRepertoireUpdated": emits `"pitch_added"`/`"pitch_removed"` with the index formatted by... | body read (batch main-069) |
| `0x7000bc1690` | `0x78` | 0 | reads the "PitchAttUpgrade" property (name at `x1`+`0xcf0`) and forwards it through `f_70008bb110` | body read (batch main-069) |
| `0x7000bc1b64` | `0x1d4` | 0 | on "PitchRepertoireUpdated" removes a pitch: resolves the +`0x6c0` player under key `0xd06` and rewri... | body read (batch main-069) |
| `0x7000bc1d60` | `0x10` | 0 | forwarder to `f_7000bc1d70`, the `"PITCH_ATTR_UPGRADE_COST"` info-table filler | body read (batch main-069) |
| `0x7000bc1d70` | `0x4b4` | 1 | fills the pitch-upgrade info table (`"PITCH_ATTR_STR"`, `"PITCH_ATTR_VAL"`, `"PITCH_ATTR_UPGRADE_COST"`... | body read (batch main-069) |
| `0x7000bc2224` | `0x7c` | 1 | clears `0x1b8` bytes at +`0x120`, sets vtable from +`0xab8` | body read (batch 095) |
| `0x7000bc23f0` | `0x54` | 0 | PitchProgression slot 6: resolves the player under key `0xd06` and rebuilds the pitch list via f_70... | body read (batch main-069) |
| `0x7000bc4310` | `0x310` | 1 | sets attribute by index, reports bad index through `f_700183c0c8` | body read (batch 095) |
| `0x7000bc4620` | `0xacc` | 1 | SCREAM audio (`snd_stream_scream.cpp`) pitch-group upgrade: logs "calendar_date"/"attributes_update... | body read (batch main-069) |
| `0x7000bc53f0` | `0x1e0` | 1 | sets attributes by index, errors via `f_700183c0c8` on bad index | body read (batch 095) |
| `0x7000bc5878` | 0xc | 0 | returns the +`0x4b2` pointer holding the "PitchProgression" name | body read (batch main-069) |
| `0x7000bc59d8` | `0x14` | 5 | throws the vector length_error on the +`0x4c0` container, then tail-calls `f_7000bc59ec` (the "Tools"... | body read (batch main-069) |
| `0x7000bc59ec` | `0x84` | 1 | reads the "Tools" property (name at `x1`+`0xb50`) and calls `f_7000bc7ce0`; body holds 3 unreachable tr... | body read (batch main-069) |
| `0x7000bc5a70` | `0x2c0` | 0 | handles the "Preset" tool click: reads the mode at +`0x98`, calls `f_700040c288`/`f_700040c230` then f_... | body read (batch main-069) |
| `0x7000bc5d30` | `0x304` | 0 | applies a "Preset" index: compares `f_700040c230`'s result with +`0x98` and calls `f_7000bc83a8` | body read (batch main-069) |
| `0x7000bc6034` | `0x70` | 0 | reads the "Attributes" property (name at `x1`+`0xc95`) and forwards it through `f_70008bb110` | body read (batch main-069) |
| `0x7000bc60a4` | `0x3c` | 0 | reads [`x0`+`0x98`], calls preset helper `f_7000bc80b0`, `f_7000bc7ce0`, `f_7000bc6bc0` | body read (batch 095) |
| `0x7000bc60e0` | `0x3c` | 0 | reads [`x0`+`0x98`], calls preset helper `f_7000bc83a8`, `f_7000bc7ce0`, `f_7000bc6bc0` | body read (batch 095) |
| `0x7000bc611c` | `0xa0` | 0 | lookup on +`0x760` then `f_7000bc86d0` upgrades preset_groups | body read (batch 095) |
| `0x7000bc61bc` | `0x9c` | 0 | applies a "Preset" attribute upgrade: reads the `x1`+`0x626` property, calls `f_7000bc6cf0` then the to... | body read (batch main-069) |
| `0x7000bc6274` | `0x38` | 0 | virtual lookup `0xd06` on [`x0`+`0x6c0`], then PlayerCard call | body read (batch 095) |
| `0x7000bc62ac` | `0x44` | 0 | tests RttsStateMode then calls `f_7000aba500` with a null | body read (batch 095) |
| `0x7000bc62f0` | `0x10` | 0 | forwarder to `f_7000bc6300`, the `"CURR_TOOL_ACTIVE_INDEX"` table filler | body read (batch main-069) |
| `0x7000bc6300` | `0x374` | 1 | fills the tool-shop table (`"TOOL_STR"`, `"TOOL_COST"`, `"AVAILABLE_TOKENS"`, `"CURR_TOOL_STR"`) and tail... | body read (batch main-069) |
| `0x7000bc6b50` | `0x70` | 0 | TokenAllocation slot 6: resolves the +`0x6c0` player under key `0xd06` and starts the table via f_700... | body read (batch main-069) |
| `0x7000bc6e00` | `0x9c0` | 0 | TokenAllocation "Custom" mode handler: drives the custom allocator rows (`f_700040c230`, `f_7000bc77`... | body read (batch main-069) |
| `0x7000bc80b0` | `0x2f8` | 2 | preset apply worker: reads `f_700040c230`/`f_700040c288`, calls `f_7000bca0b0` and rewrites the stat table | body read (batch main-069) |
| `0x7000bc83a8` | `0x328` | 2 | second preset worker: compares `f_700040c230`'s low byte against the limit and applies via `f_7000bc`... | body read (batch main-069) |
| `0x7000bc8840` | `0xd50` | 1 | upgrades whole preset groups ("preset_groups_upgraded", "preset_name") and plays the "if_preset_u... | body read (batch main-069) |
| `0x7000bc9590` | `0xb20` | 1 | spends tokens for a preset attribute upgrade: works over the stats at +`0xa0`, writes the "Tokens],... | body read (batch main-069) |
| `0x7000bcaa30` | `0x260` | 1 | calls `f_700040c230` and error helper `f_700183c0c8`, 140 more ops | body read (batch 095) |
| `0x7000bcadb0` | 0xc | 0 | returns the +`0x4ee` pointer with the "TokenAllocation" name | body read (batch main-069) |
| `0x7000bcaf50` | `0x108` | 1 | strcmp on [`x23`+0x8], calls `f_70008b84b0` and `f_7000011b50` | body read (batch 095) |
| `0x7000bcb088` | 0x4 | 1 | FranchiseStateMode slot 0 destructor body: tail-calls `f_7000ab3610` | body read (batch main-069) |
| `0x7000bcb0c8` | 0xc | 0 | returns the +`0x802` pointer with the "FranchiseStateMode" name | body read (batch main-069) |
| `0x7000bcb228` | `0x58` | 0 | validates `x3` string then parses it with atoi, calls `f_700075f804` | body read (batch 095) |
| `0x7000bcb2e0` | `0x68` | 0 | ExperienceSelect slot 8: `f_7000df0e34` with `x1`=`x2`=0, then `f_7000df0aa0` when the argument is non-null | body read (batch main-069) |
| `0x7000bcb378` | `0x38` | 0 | ExperienceSelect slot 6: for index >= 1 calls `f_7001824d40`, then `f_70007df4cc` and tail `f_70006591e4` | body read (batch main-069) |
| `0x7000bcb3d8` | 0xc | 0 | returns the +`0x632` pointer with the "ExperienceSelect" name | body read (batch main-069) |
| `0x7000bcb6f0` | `0x4c` | 0 | calls FORTY_MAN_ROSTER handler with two roster entries | body read (batch 096) |
| `0x7000bcb768` | `0x1c8` | 0 | roster-management dispatcher: strcmp over "LINEUPS", "INJURIES", "SCOUTING", "MANAGEMENT", "FORTY... | body read (batch main-069) |
| `0x7000bcb930` | `0x10` | 0 | forwarder to `f_7000bcb940`, the `"PRESET_CURRENT_INDEX"` option-row filler | body read (batch main-069) |
| `0x7000bcb940` | `0x120` | 1 | fills the preset option row ("OPTION_NAME", "OPTION_DESC", "PRESET_CURRENT_INDEX", "CAN_TOGGLE_MO... | body read (batch main-069) |
| `0x7000bcba60` | `0x2a4` | 0 | Franchise_Responsibilities slot 8: builds the home/away options scroller via `f_7000c7b484` and end... | body read (batch main-069) |
| `0x7000bcbd44` | 0x4 | 0 | 4-byte slot 6: tail-calls `f_7000c7be28`, the "OptionAnimatedSprite" path | body read (batch main-069) |
| `0x7000bcbd48` | `0x38` | 0 | Franchise_Responsibilities slot 7: `f_7000c7c4e0`, then for index >= 1 `f_700079e7f8` and the "Franch... | body read (batch main-069) |
| `0x7000bcbd80` | `0x498` | 1 | sets roster management to "MANUAL"/"AUTO" for "LINEUPS", "INJURIES", "SCOUTING", "MANAGEMENT" usi... | body read (batch main-069) |
| `0x7000bcc23c` | 0xc | 0 | returns the +`0xca0` pointer with the `"Franchise_Responsibilities"` name | body read (batch main-069) |
| `0x7000bcc39c` | `0xac` | 0 | compares the argument with "RIGHT" by strcasecmp and updates the pitcher stat tabs (`f_7000cf3e84`,... | body read (batch main-069) |
| `0x7000bcc460` | `0x10` | 0 | forwarder to `f_7000bcc470`, the `"PITCHER_STATS_TAB"` row filler | body read (batch main-069) |
| `0x7000bcc470` | `0xb8` | 1 | fills the pitcher-stats tab row (`"PITCHER_STATS_TAB"`, "PLAYERS", `"NUM_PLAYERS"`) and tails f_7000d... | body read (batch main-069) |
| `0x7000bcc528` | `0x110` | 0 | RttsMatchupStats slot 8: sets the panel up (`f_7000df0e34`, `f_7000df0dd4`), calls `f_700183a0b0` on `x2`... | body read (batch main-069) |
| `0x7000bcc674` | `0x4c` | 0 | RttsMatchupStats slot 6: resolves player key `0xd06`, stores bit 0 of `f_70006b9da4`'s result at +0x3... | body read (batch main-069) |
| `0x7000bcc79c` | 0xc | 0 | returns the +`0x6b0` pointer with the "RttsMatchupStats" name | body read (batch main-069) |
| `0x7000bcc8fc` | `0x2f0` | 0 | opens the RTTS message: clears +`0x98`, checks the `"calendar_date"` gate and shows "RTTSMessageOpen" | body read (batch main-069) |
| `0x7000bccd00` | `0x10` | 0 | forwarder to `f_7000bccd10`, the `"MESSAGE_MUGSHOT_COACH_INDEX"` row filler | body read (batch main-069) |
| `0x7000bccd10` | `0x3ac` | 1 | fills the RTTS message row ("MESSAGE_NAME", "MESSAGE_TYPE", "MESSAGE_MUGSHOT_TYPE", "MESSAGE_DETA... | body read (batch main-069) |
| `0x7000bcd0bc` | `0x2dc` | 0 | RttsMessages slot 8: fills the message list (`f_70004667fc`, `f_7000467ab0`) and sets whether it is e... | body read (batch main-069) |
| `0x7000bcd3cc` | `0x1c` | 0 | RttsMessages slot 6: calls `f_7000466950` (the "Unknown" label) and tails `f_70004677dc` | body read (batch main-069) |
| `0x7000bcd410` | 0xc | 0 | returns the +`0x717` pointer with the "RttsMessages" name | body read (batch main-069) |
| `0x7000bcd580` | `0x10` | 0 | forwarder to `f_7000bcd590`, the `"FOCUSED_MILESTONE_AT_INDEX"` table filler | body read (batch main-069) |
| `0x7000bcd590` | `0x1cc` | 1 | fills the milestone row ("FOCUSED_MILESTONE_AT_INDEX", "CATEGORY_NAME", "TOTAL_MILESTONE_PROGRESS... | body read (batch main-069) |
| `0x7000bcd798` | `0x2c` | 0 | slot 7 handler: calls `f_70007df4d0`, then tail-calls `f_70007df44c` with the reward-info label at `x1`... | body read (batch main-070) |
| `0x7000bcd868` | 0xc | 0 | tab-name getter: returns the pointer `0x53d` bytes into the widget's string block, the RttsMileston... | body read (batch main-070) |
| `0x7000bcd898` | 0x4 | 0 | slot 1 of the list vtable `0x70021b9828`: frees the object at `x0` by tail-calling free | body read (batch main-070) |
| `0x7000bcd9c8` | 0x4 | 0 | slot 1 of the name-keyed map vtable `0x70021b9890`: destroys the map by tail-calling free | body read (batch main-070) |
| `0x7000bcde5c` | `0xe4` | 0 | looks up a UI item, reads its type_id field and dispatches to `f_70007dbf20`/`f_7000a65a70`; returns... | body read (batch main-070) |
| `0x7000bcdf40` | `0x10` | 0 | thin wrapper that tail-calls `f_7000bcdf50`, the binder that publishes the CAN_SHOW_STANDARD_PACKAG... | body read (batch main-070) |
| `0x7000bcdf50` | `0xa0` | 1 | fills the `0x60`-byte package row at `x0`+`0x968` from the focused-package fields and tail-calls f_7000... | body read (batch main-070) |
| `0x7000bce0f8` | 0xc | 0 | tab-name getter returning the Rtts_Packages_Main label at widget offset +`0x663` | body read (batch main-070) |
| `0x7000bce128` | 0x4 | 0 | slot 1 of list vtable `0x70021b99a0`: releases the object with a tail call to free | body read (batch main-070) |
| `0x7000bce258` | `0xac` | 0 | column-toggle handler: strcasecmp of the argument against the RIGHT label at `x1`+`0x20c`, then appli... | body read (batch main-070) |
| `0x7000bce34c` | `0x8c` | 0 | predicate form of the RIGHT check: strcasecmp against `x1`+`0x20c` and returns 0 when the text differs | body read (batch main-070) |
| `0x7000bce3f0` | `0x10` | 0 | wrapper that tail-calls `f_7000bce400`, the team-rivalry row publisher | body read (batch main-070) |
| `0x7000bce400` | `0x1f4` | 1 | fills the `0x1e0`-byte roster/team-rivalry row at `x0`+`0xb78` from DISPLAYED_TEAM_NAME and zeroes the... | body read (batch main-070) |
| `0x7000bcf040` | 0xc | 0 | tab-name getter returning the Relationships label at widget offset +`0xb63` | body read (batch main-070) |
| `0x7000bcf070` | 0x4 | 0 | slot 1 of list vtable `0x70021b9ae8`: tail-calls free on the object | body read (batch main-070) |
| `0x7000bcf730` | `0x10` | 0 | wrapper that tail-calls `f_7000bcf740`, the equipment-page publisher | body read (batch main-070) |
| `0x7000bcf740` | `0x27c` | 1 | fills the equipment page at `x0`+`0xca8` with slot/item counts, the focused slot and the player textu... | body read (batch main-070) |
| `0x7000bcf9bc` | `0x44` | 0 | triggers SaveUserInventory START then refreshes the inventory | body read (batch 096) |
| `0x7000bcfd4c` | `0x6c` | 0 | BpEquipment on-enter: tests the +`0xf38` list head for an element, builds the anonymised inventory... | body read (batch main-070) |
| `0x7000bd0248` | 0xc | 0 | tab-name getter returning the BpEquipment label at widget offset +`0x977` | body read (batch main-070) |
| `0x7000bd0278` | 0x4 | 0 | slot 1 of list vtable `0x70021b9ca8`: destroys the list by tail-calling free | body read (batch main-070) |
| `0x7000bd03a8` | 0x4 | 0 | slot 1 of the name-keyed map vtable `0x70021b9d10`: tail-calls free | body read (batch main-070) |
| `0x7000bd08b0` | `0x10` | 0 | wrapper that tail-calls `f_7000bd08c0`, the interested-colleges row publisher | body read (batch main-070) |
| `0x7000bd08c0` | `0xe0` | 1 | writes the `0x60`-byte interested-college row at `x0`+`0xdf8` from the +`0xb00`/+`0xb18`/+`0xb20` fields and... | body read (batch main-070) |
| `0x7000bd09a0` | `0x2a0` | 0 | builds the missions_progress table: snprintf per mission entry, sets the is_complete flag and app... | body read (batch main-070) |
| `0x7000bd1264` | 0xc | 0 | tab-name getter returning the Rtts_CollegeCommit label at widget offset +`0x78b` | body read (batch main-070) |
| `0x7000bd1294` | 0x4 | 0 | slot 1 of list vtable `0x70021b9e20`: tail-calls free on the list object | body read (batch main-070) |
| `0x7000bd13c4` | 0x4 | 0 | slot 1 of name-keyed map vtable `0x70021b9e88`: frees the map by tail-calling free | body read (batch main-070) |
| `0x7000bd1a4c` | `0x1b0` | 0 | dispatches on +`0x108` type byte using upgrade helpers | body read (batch 096) |
| `0x7000bd3744` | `0x14c` | 0 | switch on +`0x108` with table at +`0x87`, applies upgrade | body read (batch 096) |
| `0x7000bd3890` | `0x10` | 0 | wrapper that tail-calls `f_7000bd38a0`, the add-effect page publisher | body read (batch main-070) |
| `0x7000bd38a0` | `0x494` | 1 | fills the `0x4a0`-byte perk page at `x0`+`0x2e8` with the list indexes, available tokens and mastery/ad... | body read (batch main-070) |
| `0x7000bd559c` | `0x13e8` | 8 | perk upgrade rule engine: tests each perk's trigger-timing, increased-effect and upgrade flags wi... | body read (batch main-070) |
| `0x7000bd6a74` | 0xc | 0 | tab-name getter returning the PerksProgression label at widget offset +`0x239` | body read (batch main-070) |
| `0x7000bd6aa4` | 0x4 | 0 | slot 1 of list vtable `0x70021ba100`: frees the list object by tail-calling free | body read (batch main-070) |
| `0x7000bd71b0` | `0x20` | 1 | `std::vector` range guard: hands `x0`+`0x4c0` plus the vector length-error message to `f_700000e650` | body read (batch main-070) |
| `0x7000bd8cb0` | `0x10` | 0 | wrapper that tail-calls `f_7000bd8cc0`, the player-record page publisher | body read (batch main-070) |
| `0x7000bd8cc0` | `0x4b4` | 1 | fills the `0x4c0`-byte records page at `x0`+`0x7d8` with the callup indicator, point multiplier and cur... | body read (batch main-070) |
| `0x7000bd9174` | `0xce8` | 0 | renders the RTTSOutlook screen: frame start with `f_7000df0e34`, then 801 elided ops formatting out... | body read (batch main-070) |
| `0x7000bda350` | `0x1c0` | 1 | looks up id `0xd06` and formats a value with %1.2f | body read (batch 096) |
| `0x7000bdb020` | `0x18c` | 1 | grows a vector, strcpy'ing the new element in | body read (batch 096) |
| `0x7000bdb3fc` | 0xc | 0 | tab-name getter returning the RTTSOutlook label at widget offset +`0x149` | body read (batch main-070) |
| `0x7000bdb42c` | 0x4 | 0 | slot 1 of list vtable `0x70021ba1d0`: frees the list object with a tail call to free | body read (batch main-070) |
| `0x7000bdb55c` | `0x14` | 1 | vector range guard: passes `x0`+`0x4c0` to `f_700000e650`, then tail-calls `f_7000bdb570` | body read (batch main-070) |
| `0x7000bdb5d0` | 0xc | 0 | tab-name getter returning the PostseasonStateMode label at widget offset +`0xb7d` | body read (batch main-070) |
| `0x7000bdb600` | 0x4 | 0 | slot 1 of list vtable `0x70021ba2e8`: tail-calls free on the list object | body read (batch main-070) |
| `0x7000bdb8c0` | `0x10` | 0 | wrapper that tail-calls `f_7000bdb8d0`, the league-highlight page publisher | body read (batch main-070) |
| `0x7000bdb8d0` | `0x208` | 1 | fills the league-highlight page at `x0`+`0x8b0` with the org count, stadium texture and team index, t... | body read (batch main-070) |
| `0x7000bdc5b4` | 0xc | 0 | tab-name getter returning the StadiumAssign label at widget offset +`0xcd1` | body read (batch main-070) |
| `0x7000bdc5e4` | 0x4 | 0 | slot 1 of list vtable `0x70021ba448`: frees the list object by tail-calling free | body read (batch main-070) |
| `0x7000bdc778` | `0x58` | 0 | player-card page step: reads the 16-bit index at +`0x98`, calls `f_700181a7e8` on +`0x760` and routes t... | body read (batch main-070) |
| `0x7000bdc7d0` | `0x10` | 0 | wrapper that tail-calls `f_7000bdc7e0`, the player-profile page publisher | body read (batch main-070) |
| `0x7000bdc7e0` | `0xb8` | 1 | fills the `0x80`-byte player-profile row at `x0`+`0xa20` with the PLAYER/PLAYER_INDEX/PLAYER_TEAM point... | body read (batch main-070) |
| `0x7000bdca80` | 0xc | 0 | tab-name getter returning the CommonQueries label at widget offset +`0x959` | body read (batch main-070) |
| `0x7000bdcab0` | 0x4 | 0 | slot 1 of list vtable `0x70021ba548`: tail-calls free on the list object | body read (batch main-070) |
| `0x7000bdd194` | `0x2c` | 0 | calls the PlayerCard helper on the +`0x6db0` object | body read (batch 096) |
| `0x7000bdd410` | `0x10` | 0 | wrapper that tail-calls `f_7000bdd420`, the pitcher-type roster page publisher | body read (batch main-070) |
| `0x7000bdd420` | `0x3c0` | 1 | fills the roster page at `x0`+`0xdb0` with reliever counts, roster colours and the filter, then tail-... | body read (batch main-070) |
| `0x7000bdf7e0` | `0x430` | 1 | builds a two-name label from the record behind `x1` (its +`0xa2` byte) and passes it on through f_700... | body read (batch main-070) |
| `0x7000be1b88` | `0x818` | 0 | virtual formatter printing entry fields with %s, %s | body read (batch 096) |
| `0x7000be23c4` | 0xc | 0 | tab-name getter returning the DepthChart label at widget offset +`0x807` | body read (batch main-070) |
| `0x7000be23f4` | 0x4 | 0 | slot 1 of the 3-slot vtable `0x70021ba8a0`: frees the object by tail-calling free | body read (batch main-070) |
| `0x7000be2414` | 0x4 | 0 | slot 1 of list vtable `0x70021ba8c8`: frees the list object by tail-calling free | body read (batch main-070) |
| `0x7000be2550` | `0x10` | 0 | wrapper that tail-calls `f_7000be2560`, the table-header row publisher | body read (batch main-070) |
| `0x7000be2560` | `0x98` | 1 | fills the `0x40`-byte table-header row at `x0`+`0xe28` with the header-tab label and goal level, then t... | body read (batch main-070) |
| `0x7000be25f8` | `0x1c` | 0 | calls the GM_DATA handler `f_7000be27ec` with null | body read (batch 096) |
| `0x7000be2614` | `0xd8` | 0 | Goals tab handler: atoi's the argument, writes the result into the +`0x98` slot group and refreshes... | body read (batch main-070) |
| `0x7000be26ec` | `0x9c` | 0 | advances the Goals sub-tab: increments the byte at +`0x9c` with wraparound at 2, then rebuilds the... | body read (batch main-070) |
| `0x7000be27e0` | 0xc | 0 | GmGoals slot 6 setter: zeroes the +`0x98` field, then tail-calls `f_7000be27ec` to rebuild the goals... | body read (batch main-071) |
| `0x7000be27ec` | `0xf8` | 2 | builds the GM goals screen from the "GOALS"/`"GM_DATA"` block, adding a progress row through f_7000... | body read (batch main-071) |
| `0x7000be2ab0` | `0x254` | 3 | builds one goal row's text from "level", "description", "progress"/"total"/"count" and the "show_... | body read (batch main-071) |
| `0x7000be2d28` | 0xc | 0 | returns the embedded GmGoals sub-object at `x0`+`0x7cc` (vtable slot 4 accessor) | body read (batch main-071) |
| `0x7000be2d58` | 0x4 | 0 | deleting destructor (vtable `0x70021ba9f8` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be2e88` | `0xa4` | 0 | "HasInventoryData" probe: looks up "PS_DATA" and rebuilds the inventory from "items" and "bonus_p... | body read (batch main-071) |
| `0x7000be2f7c` | `0x130` | 0 | reads the INV_DATA "item" entry's `"brand_id"` and returns 2 when the key is found | body read (batch main-071) |
| `0x7000be30ac` | `0x68` | 0 | reads the bonus_per_game field via `f_7000be39d8` | body read (batch 096) |
| `0x7000be3114` | `0xb0` | 0 | looks up the caller's key in the INV_DATA "item" array, returning 2 when found and 0 otherwise | body read (batch main-071) |
| `0x7000be31c4` | `0x9c` | 0 | "InventoryView" save path: compares the item counts and writes the user inventory through f_7000d... | body read (batch main-071) |
| `0x7000be3260` | `0x10` | 0 | 9-line thunk that tail-calls the "EQUIPPED" menu builder `f_7000be3270` | body read (batch main-071) |
| `0x7000be3270` | `0xac` | 1 | builds the 6-entry "EQUIPPED"/"EARNINGS" text table at +`0xed8` (`0x40`-byte stride) and tail-calls f... | body read (batch main-071) |
| `0x7000be3358` | 0x4 | 1 | Partnerships constructor stub: tail-calls `f_70007e10f0` to set the vtable and the +`0x20` subtree | body read (batch main-071) |
| `0x7000be33ac` | `0x4c` | 0 | Partnerships slot 7 update: runs the "FranchiseSponsorshipUpdate" refresh when the +`0x98` flag is... | body read (batch main-071) |
| `0x7000be33f8` | `0x2dc` | 1 | writes the "sponsorships" table: walks `"num_items"` entries, tests each with the has_item lookup a... | body read (batch main-071) |
| `0x7000be36d4` | `0x110` | 0 | Partnerships slot 8 render: starts the df0e34 layout pass and fills the item rows through f_7000b... | body read (batch main-071) |
| `0x7000be37e4` | `0x10c` | 3 | builds the `"item[%d].id"` key (offset +`0x6b`) and reads that field out of INV_DATA | body read (batch main-071) |
| `0x7000be38f0` | `0xe8` | 2 | allocates a `0x70`-byte "items" record, fills it from INV_DATA and registers it via `f_7000d25404`/f_... | body read (batch main-071) |
| `0x7000be39d8` | `0x278` | 4 | parses the "items" table into PS_DATA, reading each entry's "type" and `"bonus_per_game"` | body read (batch main-071) |
| `0x7000be3c50` | `0x228` | 1 | has_item test: builds key text in a `0x200`-byte memset buffer with sprintf/strcat and searches INV... | body read (batch main-071) |
| `0x7000be3e78` | 0xc | 0 | returns the embedded Partnerships sub-object at `x0`+`0x9cc` | body read (batch main-071) |
| `0x7000be3ea8` | 0x4 | 0 | deleting destructor of the Partnerships helper vtable `0x70021bab70` (slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be3fd8` | 0x4 | 0 | deleting destructor of the basic_string-shaped vtable `0x70021babd8`: tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be3fdc` | `0x248` | 0 | basic_string copy path: bounds-checks the +`0x18` length against `x3`, then rebuilds the buffer with... | body read (batch main-071) |
| `0x7000be4224` | `0x160` | 1 | second basic_string copy step: calls `f_70008dc780` before the same strlen/memmove buffer rebuild | body read (batch main-071) |
| `0x7000be4384` | 0x8 | 1 | returns the +`0x18` data pointer of the basic_string view (slot 4), read by `f_7000be4224` | body read (batch main-071) |
| `0x7000be44ec` | `0x34` | 0 | hands the "PlayerCardPrevPlayer"/"NextPlayer" command to the PlayerCard view `f_70004d76d0` when +0... | body read (batch main-071) |
| `0x7000be45b0` | `0x10` | 0 | 16-byte thunk that tail-calls the `"TOTAL_PLYRSTAFF_PAYROLL_STR"` line builder `f_7000be45c0` | body read (batch main-071) |
| `0x7000be45c0` | `0x294` | 1 | fills the front-office payroll panel (BUDGET_TAB, YEAR, EST_REVENUE, REVENUE_SHARING_STR, LUXURY_... | body read (batch main-071) |
| `0x7000be4854` | `0x85c` | 0 | Budget slot 8 rebuild: runs the df0e34 layout pass and rewrites the `"%d/%d"` progress rows | body read (batch main-071) |
| `0x7000be511c` | `0x34` | 0 | Budget slot 6 init: calls `f_7000be5150` first, then tail-calls `f_70007df4cc` with the saved `x1` | body read (batch main-071) |
| `0x7000be5810` | 0xc | 0 | returns the embedded Budget sub-object at `x0`+`0xe01` | body read (batch main-071) |
| `0x7000be5840` | 0x4 | 0 | deleting destructor (vtable `0x70021bad18` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be5ce4` | `0xd4` | 0 | computes big_board_priority from fields +`0x110` and +`0x138` | body read (batch 096) |
| `0x7000be5f2c` | `0x94` | 0 | builds a PlayerCard when the +`0x11b` flag is set | body read (batch 096) |
| `0x7000be6280` | `0x10` | 0 | 16-byte thunk that tail-calls the `"SELECTED_AMATEUR"` panel builder `f_7000be6290` | body read (batch main-071) |
| `0x7000be6290` | `0x68c` | 1 | fills the amateur draft panel (SELECTED_FA, SELECTED_AMATEUR, FA_RANK, DRAFT_SIGNINGS, ASKING_SAL... | body read (batch main-071) |
| `0x7000be69c0` | `0xf0` | 0 | ContractOffer slot 6 init: fills +`0x110` and +`0x13c` from `f_700076c680`/`f_700071c900`, then calls f_7... | body read (batch main-071) |
| `0x7000be6e38` | `0x1694` | 3 | big-board table copy: per row strcpy/strncpy "franchise_id" and "calendar_date" and read "big_boa... | body read (batch main-071) |
| `0x7000be87b0` | `0x3e8` | 0 | ContractOffer slot 8 render: df0e34 pass, then edits the offer rows through `f_7000769680`/`f_700076`... | body read (batch main-071) |
| `0x7000be8b98` | `0x24` | 0 | deleting destructor: base teardown `f_70007e10f0` then frees object | body read (batch 097) |
| `0x7000be8bbc` | 0xc | 0 | returns the embedded ContractOffer sub-object at `x0`+`0xd68` | body read (batch main-071) |
| `0x7000be8bec` | 0x4 | 0 | deleting destructor (vtable `0x70021baf80` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be8d1c` | `0x120` | 0 | parses the prev/next-player request with `f_70008bb110` and the table lookups, then opens the Playe... | body read (batch main-071) |
| `0x7000be8e3c` | `0x64` | 0 | parses int with atoi then forwards to `f_7000be9110` | body read (batch 097) |
| `0x7000be8ea0` | `0x10` | 0 | 16-byte thunk that tail-calls the `"NUM_SIGNINGS"` panel builder `f_7000be8eb0` | body read (batch main-071) |
| `0x7000be8eb0` | `0x118` | 1 | fills the signings list panel (LIST_PLAYER, FILTER_TAB, ICON_TAB, IS_ALL, NUM_SIGNINGS, SALARY) a... | body read (batch main-071) |
| `0x7000be9008` | `0x108` | 0 | LeagueSignings slot 6 setup: rebuilds the +`0x308` list, memsets the scratch buffer and stores the... | body read (batch main-071) |
| `0x7000be9110` | `0x14c` | 2 | fills record: memsets storage then calls `f_7001865014` and `f_700186518c` | body read (batch 097) |
| `0x7000be925c` | `0x70` | 0 | virtual cleanup: memsets buffer at +`0xa0` then tears down base | body read (batch 097) |
| `0x7000be9388` | `0x2d8` | 0 | LeagueSignings slot 8 render: df0e34 pass, then rebuilds each signing row from `f_700183a0b0`/f_700... | body read (batch main-071) |
| `0x7000be9744` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000be9768` | 0xc | 0 | returns the embedded LeagueSignings sub-object at `x0`+`0xf53` | body read (batch main-071) |
| `0x7000be9798` | 0x4 | 0 | deleting destructor (vtable `0x70021bb080` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000be9c14` | `0x154` | 0 | reads slot byte +`0x358e` then calls RemovedFromFABB handler `f_7000678708` | body read (batch 097) |
| `0x7000bea414` | `0x6c` | 0 | parses int argument with atoi, returns byte result | body read (batch 097) |
| `0x7000bea5f0` | `0xe0` | 0 | clears `0x1a0e` bytes at +`0x13c` then rebuilds lists | body read (batch 097) |
| `0x7000bea6d0` | `0xe0` | 0 | memsets `0x1a0e`-byte block, resets +`0x358d`, rebuilds lists | body read (batch 097) |
| `0x7000bea7b0` | `0xd4` | 0 | clears `0x1a0e` bytes and byte +`0x3590`, rebuilds lists | body read (batch 097) |
| `0x7000bea8a8` | `0x4c` | 0 | parses int argument with atoi | body read (batch 097) |
| `0x7000beaafc` | `0x148` | 0 | parses int and resolves PlayerCard entry via `f_70004d76d0` | body read (batch 097) |
| `0x7000beac44` | `0xec` | 0 | parses int, finds PlayerCard via `f_70004d76d0`, returns 2 | body read (batch 097) |
| `0x7000beaeac` | `0x200` | 0 | parses argument, edits slot +`0x358e`+0xc, calls RemovedFromFABB | body read (batch 097) |
| `0x7000beb200` | `0x110` | 0 | parses int, clears block, rebuilds list tables | body read (batch 097) |
| `0x7000beb310` | `0x124` | 0 | parses int, memsets block, rebuilds list tables | body read (batch 097) |
| `0x7000beb510` | `0x10` | 0 | 16-byte thunk that tail-calls the `"FALIST_PLYR_PTR"` panel builder `f_7000beb520` | body read (batch main-071) |
| `0x7000beb520` | `0x52c` | 1 | fills the free-agent big board (FREE_AGENT, FALIST_PLYR_PTR, REMOVED_FA_PTR, BB_SELECTION, FA_LIS... | body read (batch main-071) |
| `0x7000beba4c` | `0xc4` | 1 | constructor: memsets `0x3427` bytes to `0xff` at +`0x13c` | body read (batch 097) |
| `0x7000beca48` | 0x4 | 0 | FreeAgencyBigBoard slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | body read (batch main-071) |
| `0x7000bed530` | `0x1314` | 1 | team FA write-back: writes "budget_remaining" and "has_swap_occured" next to "franchise_id"/"big_... | body read (batch main-071) |
| `0x7000beeba0` | `0x24c` | 1 | sorts array with qsort and compares id at +`0x3570` | body read (batch 097) |
| `0x7000beef50` | `0x25c` | 7 | rebuilds list at +`0x78`: memset, qsort, `f_7000742b70` | body read (batch 097) |
| `0x7000bf0340` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000bf0364` | 0xc | 0 | returns the embedded FreeAgencyBigBoard sub-object at `x0`+`0x78b` | body read (batch main-071) |
| `0x7000bf0394` | 0x4 | 0 | deleting destructor (vtable `0x70021bb5b8` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000bf062c` | `0xaec` | 0 | parses one offseason-opportunity row: atoi's player_id, copies franchise_id/calendar_date, writes... | body read (batch main-071) |
| `0x7000bf13d0` | `0x130` | 0 | parses id, calls `f_700067eab0`/`f_7000680a20`, then RemovedFromFABB | body read (batch 097) |
| `0x7000bf15d8` | `0x58` | 0 | finds PlayerCard for +`0xc4` entry then tails `f_7000df0950` | body read (batch 097) |
| `0x7000bf1630` | `0x10` | 0 | 16-byte thunk that tail-calls the `"CALLING_AGENT_INX"` panel builder `f_7000bf1640` | body read (batch main-071) |
| `0x7000bf1640` | `0x134` | 1 | fills the free-agency opportunity panel (OPPORTUNITY_TYPE, PLAYER_INDEX, IS_RIVAL_OPP, RIVAL_ORG,... | body read (batch main-071) |
| `0x7000bf17cc` | `0x58` | 0 | FreeAgencyOpportunity slot 6 init: for `x1` >= 1 stores `f_700076c680`'s result at +`0xb4`, zeroes +0xb... | body read (batch main-071) |
| `0x7000bf1824` | `0x244` | 0 | FreeAgencyOpportunity slot 8 render: df0e34 pass, then indexes the opportunity array with (`x20` +... | body read (batch main-071) |
| `0x7000bf1a68` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000bf1a8c` | 0xc | 0 | returns the embedded FreeAgencyOpportunity sub-object at `x0`+`0x78b` | body read (batch main-071) |
| `0x7000bf1abc` | 0x4 | 0 | deleting destructor (vtable `0x70021bb790` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000bf1c84` | `0x74` | 0 | parses argument then calls `f_70004b9dac` with format %s %d | body read (batch 097) |
| `0x7000bf25dc` | `0x90` | 0 | decrements the selected-player index parsed by `f_70008bb110` and reopens the PlayerCard view | body read (batch main-071) |
| `0x7000bf266c` | `0x15c` | 0 | routes the four next/prev their/our player commands, atoi'ing the argument and calling `f_7000bf4970` | body read (batch main-071) |
| `0x7000bf27c8` | `0x8c` | 0 | steps the team-player index from `f_70008bb110` and opens the PlayerCard view for it | body read (batch main-071) |
| `0x7000bf2c40` | `0x10` | 0 | 16-byte thunk that tail-calls the `"FAKE_TWITTER_HNDL"` panel builder `f_7000bf2c50` | body read (batch main-071) |
| `0x7000bf2c50` | `0x5cc` | 1 | fills the trade panel (PENDING_PLYR, SELECTED_PLYR, ACTIVE_TRADE_IDX, ARE_NEUTRAL_MKTS, BUDGET_AF... | body read (batch main-071) |
| `0x7000bf3260` | `0x170` | 1 | sorts list sized by byte +`0x8c` with qsort | body read (batch 097) |
| `0x7000bf33d0` | `0x170` | 1 | sorts second list sized by byte +`0x90` with qsort | body read (batch 097) |
| `0x7000bf3540` | `0x180` | 1 | constructor: memsets `0xc580` bytes, builds nested object at +`0x40` | body read (batch 097) |
| `0x7000bf38e4` | 0x4 | 0 | TradeManagement slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | body read (batch main-071) |
| `0x7000bf38e8` | `0xb18` | 0 | TradeManagement slot 8 render: df0e34 pass, indexes the `0x448`-stride trade entries and formats sa... | body read (batch main-071) |
| `0x7000bf4400` | `0x130` | 1 | builds string with strcat for case byte at most 9 | body read (batch 097) |
| `0x7000bf4530` | `0x120` | 1 | concatenates strings with strlen and strcat for case at most 9 | body read (batch 097) |
| `0x7000bf4650` | `0x124` | 1 | formats and appends text via `f_7000c9ec0c` then strcat | body read (batch 097) |
| `0x7000bf4970` | `0xd0` | 4 | appends a name to buffer with strlen and strcat | body read (batch 097) |
| `0x7000bf4fa0` | `0x8d0` | 2 | large rebuild: memsets `0xc4e0` bytes at +`0xd3fc`, refills | body read (batch 097) |
| `0x7000bf59e0` | `0x264` | 1 | memsets `0x620`-byte record then builds via `f_7001838b6c` | body read (batch 097) |
| `0x7000bf63b0` | `0x188` | 1 | formats two strings with %s %s into caller buffer | body read (batch 097) |
| `0x7000bf6538` | `0x258` | 1 | formats two strings with %s %s and sets color | body read (batch 097) |
| `0x7000bf6790` | `0x15c` | 1 | copies name with strncpy, falls back to EMPTY label | body read (batch 097) |
| `0x7000bf68ec` | `0x154` | 1 | formats two strings with %s %s and applies color | body read (batch 097) |
| `0x7000bf6a40` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000bf6a64` | 0xc | 0 | returns the embedded TradeManagement sub-object at `x0`+`0x370` | body read (batch main-071) |
| `0x7000bf6a94` | 0x4 | 0 | deleting destructor (vtable `0x70021bbb60` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000bf6bc4` | `0x128` | 0 | parses argument and compares name with strcmp | body read (batch 097) |
| `0x7000bf6f00` | `0x480` | 0 | colour-picker command handler: strcmp's the name, then rebuilds the `"FavoriteColorSpriteUE_%d"` `sp`... | body read (batch main-071) |
| `0x7000bf7440` | `0x504` | 0 | rebuilds every `"FavoriteColorSpriteUE_%d"` sprite from the current colour table under +`0x4f000` | body read (batch main-071) |
| `0x7000bf7d20` | `0x430` | 0 | loads team-color object +`0x4f8c0` and warns when missing | body read (batch 097) |
| `0x7000bf8150` | `0x368` | 0 | builds FavoriteColorSpriteUE names and validates league colors | body read (batch 097) |
| `0x7000bf84b8` | `0x38` | 0 | rebuilds team color textures through three helpers | body read (batch 097) |
| `0x7000bf8540` | `0x42c` | 1 | colour-picker setup gated on the +`0xaa` flag: finds the Hue/SatVal selector widgets by name and po... | body read (batch main-071) |
| `0x7000bf896c` | `0x104` | 0 | parses a `"Color%d"` command and adds its index into the float at +`0xd0` | body read (batch main-071) |
| `0x7000bf8a70` | `0x110` | 0 | matches name case-insensitively with strcasecmp on +`0x4f8b8` object | body read (batch 097) |
| `0x7000bf8b80` | `0xe4` | 0 | `"Team%d"` command: adds the parsed team index into the float at +`0xd4` and warns when the MLB colou... | body read (batch main-071) |
| `0x7000bf8c64` | `0x70` | 0 | reads the custom-team record at +`0xf8b8` and pushes its team_name_audio_id into the audio table | body read (batch main-071) |
| `0x7000bf8d1c` | `0x194` | 0 | named color lookup on +`0x4f8b8` with strcasecmp then `f_700088fec0` | body read (batch 097) |
| `0x7000bf8eb0` | `0xe4` | 0 | copies name with strncpy and reads bytes +`0xe0`/+`0xe1` | body read (batch 097) |
| `0x7000bf8f94` | `0x190` | 0 | second named-color lookup on +`0x4f8b8` via strcasecmp | body read (batch 097) |
| `0x7000bf91b0` | `0x18c` | 0 | third named-color lookup on +`0x4f8b8` via strcasecmp | body read (batch 097) |
| `0x7000bf93f4` | `0x74` | 0 | parses int and adds it to byte +`0xc8` color index | body read (batch 097) |
| `0x7000bf9510` | `0x10` | 0 | 16-byte thunk that tail-calls the `"NUM_CATEGORIES"` panel builder `f_7000bf9520` | body read (batch main-071) |
| `0x7000bf9520` | `0x31c` | 1 | fills the attributes colour panel (CATEGORY_TAB, ATTR_TIP, ATTR_VALUE, COLOR_MODE, `MLB_TEAM`) at +... | body read (batch main-071) |
| `0x7000bf9980` | `0x244` | 0 | CustomTeamEdit slot 6 init: caches the "Custom Teams Audio" index at +`0x8b6`+`0xda` and loads the au... | body read (batch main-071) |
| `0x7000bf9bc4` | `0x27c` | 1 | resets the colour picker: zeroes the +`0xd0` colour float and the +`0xc8` flag, then re-inits the Hue... | body read (batch main-071) |
| `0x7000bf9e40` | `0x4b0` | 1 | loads frontend//CustomTeamNames.tdt, atoi's its lines and sorts the name table with qsort | body read (batch main-071) |
| `0x7000bfa2f0` | `0x4b0` | 1 | loads frontend//CustomTeamLocations.tdt, atoi's its lines and sorts the location table with qsort | body read (batch main-071) |
| `0x7000bfa8e4` | `0x4fc` | 0 | CustomTeamEdit slot 8 render: df0e34 pass, formats the "%d / %d" counter and strcpy's the edited... | body read (batch main-071) |
| `0x7000bfade0` | `0x168` | 1 | strcasecmp lookup of named color, special case 6 | body read (batch 097) |
| `0x7000bfb03c` | `0x24` | 0 | three-way strcmp comparison returning -1, 0 or 1 | body read (batch 097) |
| `0x7000bfb060` | `0x270` | 2 | regenerates the HueTexture/SatValTexture pair behind `"m_pTeamColorTex[%d]"` from the current team... | body read (batch main-071) |
| `0x7000bfb960` | `0xe8` | 2 | creates or refreshes one `"FavoriteColorSpriteUE_%d"` sprite for the colour index in `x1` | body read (batch main-071) |
| `0x7000bfbef0` | `0xd0` | 1 | formats the `"FavoriteColorSpriteUE_%d"` name with the byte in `x1` and fetches that sprite | body read (batch main-071) |
| `0x7000bfbfc0` | `0x1bc` | 1 | builds the `"MLBColor%d%d"` name from the league and colour indices and warns when the league is in... | body read (batch main-071) |
| `0x7000bfc17c` | `0x1270` | 3 | sets uniform color and warns if target is not a uniform | body read (batch 097) |
| `0x7000bfd3ec` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000bfd410` | 0xc | 0 | returns the embedded CustomTeamEdit sub-object at `x0`+`0x7c4` | body read (batch main-071) |
| `0x7000bfd440` | 0x4 | 0 | deleting destructor (vtable `0x70021bc038` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000bfd630` | `0x6a0` | 0 | leverage/H2H update: atoi's screen_state, leverage_index_value/inning and phm_enabled/inning and... | body read (batch main-071) |
| `0x7000bfdcd0` | `0x58` | 0 | mirrors setting `0x50` and rebuilds label with %dst | body read (batch 097) |
| `0x7000bfdd28` | `0x90` | 0 | parses int, sets setting `0x50`/`0x52`, rebuilds %dst label | body read (batch 097) |
| `0x7000bfddb8` | `0x90` | 0 | parses int, updates setting, rebuilds %dst label | body read (batch 097) |
| `0x7000bfde48` | `0x148` | 0 | parses int, updates setting and formats %dst message | body read (batch 097) |
| `0x7000bfdf90` | `0x10` | 0 | 16-byte thunk that tail-calls the `"EXAMPLE_SITUATION_TEXT"` panel builder `f_7000bfdfa0` | body read (batch main-071) |
| `0x7000bfdfa0` | `0x150` | 1 | fills the leverage panel (LEVERAGE_INX, LEVERAGE_INX_CAT, IS_LEVERAGE_SET, ENTRY_INNING_LI/PHM) a... | body read (batch main-071) |
| `0x7000bfe138` | `0xe0` | 0 | CustomGameEntry slot 6 setup: builds the OptionAnimatedSprite at +`0x2ae0` and forwards to the "%ds... | body read (batch main-071) |
| `0x7000bfe21c` | `0x184` | 0 | CustomGameEntry slot 8 render: df0e34 pass, then formats the entry's `"%.1f"` value and updates its... | body read (batch main-071) |
| `0x7000bfe3a0` | `0x328` | 5 | formats the `"%dst"` ordinal label for the entry's number and copies it into the label buffer | body read (batch main-071) |
| `0x7000bfe74c` | `0x24` | 0 | deleting destructor: `f_7000c7be24` teardown then frees object | body read (batch 097) |
| `0x7000bfe770` | 0xc | 0 | returns the embedded CustomGameEntry sub-object at `x0`+`0xe16` | body read (batch main-071) |
| `0x7000bfe7a0` | 0x4 | 0 | deleting destructor (vtable `0x70021bc1f8` slot 1): tail-calls free(`x0`) | body read (batch main-071) |
| `0x7000bfe8d0` | `0x70` | 0 | rejects parsed player indices above `0xc7` and otherwise opens the PlayerCard view | body read (batch main-071) |
| `0x7000bfe940` | `0x10` | 0 | 16-byte thunk that tail-calls the `"PLAYER_PROFILE"` panel builder `f_7000bfe950` | body read (batch main-071) |
| `0x7000bfe950` | `0x9c` | 1 | fills the player-profile panel (PLAYER, PLAYER_PROFILE, NUM_PLAYERS) at +`0xa88` | body read (batch main-071) |
| `0x7000bfe9ec` | `0x184` | 0 | PPIEligiblePlayers slot 8 render: df0e34 pass, then rebuilds each eligible-player row via f_70018... | body read (batch main-071) |
| `0x7000bfeb70` | `0x40` | 1 | constructor: memsets `0x640` bytes at +`0xa0`, clears +`0x98` | body read (batch 097) |
| `0x7000bfebb0` | `0x1d8` | 0 | virtual update: reinitializes `0x640`-byte block at +`0xa0` | body read (batch 097) |
| `0x7000bfefe4` | 0x4 | 0 | PPIEligiblePlayers slot 7 forwarder: tail-calls `f_70007df4d0` unchanged | body read (batch main-071) |
| `0x7000bfefe8` | `0x24` | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| `0x7000bff00c` | 0xc | 0 | returns the embedded PPIEligiblePlayers sub-object at `x0`+`0xe26` | body read (batch main-071) |
| `0x7000bff03c` | 0x4 | 0 | deleting-destructor stub for vtable `0x70021bc2e0` (slot 1 of 6): tail-calls free on `x0` | body read (batch main-072) |
| `0x7000bff170` | `0x230` | 0 | scout assignment update reading bytes +`0x58b` and +`0x59b` | body read (batch 097) |
| `0x7000bff93c` | `0x190` | 0 | logs each entry of the +`0x58b` list with `f_7000c02790` | body read (batch 098) |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 12621 | no simple shape; counted with its caller only |
| getter | 735 | reads a field and returns it |
| tailcall | 613 | tail-calls another function |
| thunk | 597 | jumps through a function pointer |
| const | 479 | returns a constant |
| dispatch | 461 | calls through a table |
| empty | 362 | returns immediately; an empty virtual hook |
| setter | 275 | writes a field |
| trap | 32 | unreachable trap (an assert stub) |
