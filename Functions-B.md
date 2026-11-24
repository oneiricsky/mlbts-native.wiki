_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

Region B holds 21,726 functions from `0x7000600000` to `0x7000bfffff`. 4,665 carry their own evidence: 1 is named by a symbol or an import, and the rest quote a string, a file name or a library. The other 17,061 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

4,665 functions, in address order, folded in 256 KB bands. Open the band you need.

<details>
<summary>0x7000600000 – 0x700063ffff · 307 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000600dc0 | 0x90 | 14 | uses "FluxHandle<>" | string in the body |
| 0x7000601a6c | 0x188 | 3 | uses "!!(%s deleted object) RC:%d  <&Handle0x%10x>" | string in the body |
| 0x7000601bf4 | 0x1c4 | 1 | builds a Describe debug dump through f_7000607000 and f_70005e9c30 | body read (batch 042) |
| 0x7000601f40 | 0x70 | 0 | uses "Null Handle" | string in the body |
| 0x70006031ac | 0x254 | 1 | uses "Tell patrick, we have a single block of Handles, setup once. You need " | string in the body |
| 0x7000603400 | 0x558 | 1 | uses "FHEM:%d Entries allocated in Single Block " | string in the body |
| 0x7000603bcc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000606a30 | 0x2e0 | 2 | writes a JSON array using snprintf-formatted keys and f_70005dd430 | body read (batch 042) |
| 0x7000606ecc | 0xb4 | 1 | uses "FluxPool" | string in the body |
| 0x7000607000 | 0x90 | 15 | uses "Method_Describe" | string in the body |
| 0x7000607090 | 0x90 | 3 | uses "Method_OnDestroyNode" | string in the body |
| 0x7000607120 | 0x90 | 4 | uses "Method_FluxNodeGroup" | string in the body |
| 0x70006071b0 | 0x90 | 38 | uses "Method_Update" | string in the body |
| 0x7000607240 | 0x90 | 6 | uses "Method_SetupShaders" | string in the body |
| 0x70006072d0 | 0x90 | 50 | uses "Method_Render" | string in the body |
| 0x7000607360 | 0x90 | 5 | uses "Method_RenderDeferred" | string in the body |
| 0x70006073f0 | 0x90 | 1 | uses "Method_PreRender" | string in the body |
| 0x7000607480 | 0x90 | 23 | uses "Method_RenderTool" | string in the body |
| 0x7000607510 | 0x90 | 13 | uses "Method_PostLoadNotify" | string in the body |
| 0x70006075a0 | 0x90 | 53 | uses "Method_NLjson" | string in the body |
| 0x7000607630 | 0x90 | 4 | uses "Method_Residency" | string in the body |
| 0x70006076c0 | 0x90 | 5 | uses "Method_Broadcaster" | string in the body |
| 0x7000607778 | 0x168 | 2 | formats a message with vsnprintf then calls f_700055a490 for archive load | body read (batch 042) |
| 0x70006078e4 | 0x19c | 2 | uses "	FluxMemory(Persistent): %d bytes (%d kb) (%d mb) " | string in the body |
| 0x7000607a80 | 0x90 | 6 | uses "Method_SceneAssociation" | string in the body |
| 0x7000607b10 | 0x90 | 8 | uses "FluxNodeArchive" | string in the body |
| 0x7000607ba0 | 0x270 | 5 | uses "Members" | string in the body |
| 0x70006082b0 | 0x76c | 0 | uses ".json" | string in the body |
| 0x7000608e58 | 0x16c | 1 | calls FluxNodeArchive::Load on the archive held at +0x2f8 | body read (batch 042) |
| 0x7000608fc4 | 0x1cc | 3 | uses "FluxNodeArchive::Load (%s)" | string in the body |
| 0x7000609e30 | 0x260 | 9 | loads the FluxNodeArchive and posts Method_SceneAssociation | body read (batch 042) |
| 0x700060a090 | 0x100 | 3 | uses "FluxNodeArchive" | string in the body |
| 0x700060a190 | 0x210 | 3 | uses "Method_SceneAssociation" | string in the body |
| 0x700060a3a0 | 0x214 | 4 | second archive load path posting Method_SceneAssociation after f_70005f7220 | body read (batch 042) |
| 0x700060a5b4 | 0x1f4 | 0 | uses "ClassRestrictions" | string in the body |
| 0x700060a7a8 | 0x1d0 | 1 | parses JSON text into an object, logging pool address and destruction | body read (batch 042) |
| 0x700060a978 | 0x198 | 2 | parses a JSON document into the node tree via f_700060ab10 | body read (batch 042) |
| 0x700060ab10 | 0xc60 | 2 | nlohmann JSON code | strings name the library |
| 0x700060b770 | 0x210 | 1 | applies loaded values and fires Method_PostLoadNotify | body read (batch 042) |
| 0x700060bb6c | 0x1c4 | 1 | runs Method_NLjson on the node then calls f_7000600fbc | body read (batch 042) |
| 0x700060bd30 | 0x1f0 | 4 | tears down the archive: frees nodes and FluxNodeArchive handles | body read (batch 042) |
| 0x700060bf20 | 0xb0 | 0 | guards a recursive traversal, logging RECURSION DETECTED on repeats | body read (batch 042) |
| 0x700060c320 | 0x140 | 2 | swaps and applies an environment changer via f_7001a50ff0 | body read (batch 042) |
| 0x700060c460 | 0x12c | 1 | uses "FluxNodeArchive" | string in the body |
| 0x700060c58c | 0x254 | 0 | uses "Scene" | string in the body |
| 0x700060c7e0 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060c9f0 | 0x310 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060cd00 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060cf10 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060d120 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060d330 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060d540 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060d750 | 0x204 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700060e550 | 0x15c | 2 | allocates aligned storage, reporting MemAlign failure, then f_700060e6ac | body read (batch 042) |
| 0x700060e6ac | 0x14 | 1 | uses "vector" | string in the body |
| 0x700060eb20 | 0x90 | 0 | uses "FluxNodeArchive" | string in the body |
| 0x700060ebb0 | 0xf4 | 0 | uses "FluxNodeArchive" | string in the body |
| 0x700060eecc | 0x114 | 2 | uses "FluxNodeArchive" | string in the body |
| 0x700060efe0 | 0x1b8 | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x700060f1f0 | 0x170 | 2 | string-keyed lookup in the +0x8 tree using strcmp and operator new | body read (batch 042) |
| 0x700060f3f0 | 0x1d0 | 3 | nlohmann JSON code | strings name the library |
| 0x700060fa30 | 0x1c0 | 1 | nlohmann JSON code | strings name the library |
| 0x7000610248 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70006104f0 | 0x90 | 70 | uses "Method_Attribute" | string in the body |
| 0x70006105f4 | 0x33c | 1 | uses "Labels" | string in the body |
| 0x7000610b10 | 0x210 | 2 | uses "Method_Attribute" | string in the body |
| 0x7000610d20 | 0x610 | 8 | property walker over float, int32, bool, Vec2, Vec3 and Vec4 attributes | body read (batch 042) |
| 0x7000611330 | 0x6c | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x700061139c | 0x1f4 | 1 | visits an int32 property, reading the class at +0xd08 | body read (batch 042) |
| 0x7000611590 | 0x5f0 | 10 | walks all six attribute types and snaps values via f_70005f43e0 | body read (batch 042) |
| 0x7000611b80 | 0x1f0 | 2 | visits a float property through f_7000601320 | body read (batch 042) |
| 0x7000611d70 | 0x5e0 | 16 | editor property walker over the six attribute types | body read (batch 042) |
| 0x7000612350 | 0x6c | 2 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x70006123bc | 0x1f4 | 1 | visits a bool property, reading the class at +0xd08 | body read (batch 042) |
| 0x70006125b0 | 0x600 | 2 | walks all attribute types when the +0x60 pointer is set | body read (batch 042) |
| 0x7000612bb0 | 0x6c | 2 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000612c1c | 0x1f4 | 2 | visits a Vec2 property, reading the class at +0xd08 | body read (batch 042) |
| 0x7000612e10 | 0x780 | 6 | largest walker, 528 lines over the six attribute types | body read (batch 042) |
| 0x7000613590 | 0x6c | 2 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x70006135fc | 0x1f4 | 3 | visits a Vec3 property, reading the class at +0xd08 | body read (batch 042) |
| 0x70006137f0 | 0x770 | 4 | property walker used by texture and asset loads, six types | body read (batch 042) |
| 0x7000613f60 | 0x6c | 2 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000613fcc | 0x1f4 | 2 | visits a Vec4 property with 136 inline ops | body read (batch 042) |
| 0x70006141c0 | 0x70 | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000614230 | 0x70 | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x70006142a0 | 0x870 | 12 | largest walker: 585 lines over the six attribute types | body read (batch 042) |
| 0x7000614b10 | 0x6c | 3 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000614b7c | 0x1f4 | 15 | visits a Mat44 property through f_700061ad00 | body read (batch 042) |
| 0x7000614e80 | 0x6f0 | 1 | property walker that exits early when +0x60 is null | body read (batch 042) |
| 0x7000615570 | 0x6c | 2 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x70006155dc | 0x1f4 | 1 | visits a YOBB property through f_700061b1a0 | body read (batch 042) |
| 0x70006157d0 | 0x70 | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000615840 | 0x654 | 15 | walks properties then writes back through f_70005f4380 | body read (batch 042) |
| 0x7000615e94 | 0x1ec | 2 | visits a FluxHandle property through f_7000600dc0 | body read (batch 042) |
| 0x7000616080 | 0x7e0 | 20 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x7000616860 | 0x70 | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x70006168d0 | 0x6c | 1 | uses "no FluxAttributeConversion for type %s" | string in the body |
| 0x700061693c | 0x1f4 | 2 | visits a FluxLabel property via f_7000549e00 | body read (batch 042) |
| 0x7000616b30 | 0x82c | 1 | switches on the type at +0x4 then walks six attribute kinds | body read (batch 042) |
| 0x7000617460 | 0x110 | 2 | string-keyed label lookup using strcmp, inserting a new entry | body read (batch 042) |
| 0x7000617680 | 0x288 | 0 | attribute getter for an int32 member via f_700061ca00 | body read (batch 042) |
| 0x7000617a20 | 0x288 | 0 | attribute getter for a float member via f_700061ca00 | body read (batch 042) |
| 0x7000617dc0 | 0x288 | 0 | attribute getter for a bool member via f_700061ca00 | body read (batch 042) |
| 0x7000618160 | 0x288 | 0 | attribute getter for a Vec2 member via f_700061ca00 | body read (batch 042) |
| 0x7000618500 | 0x290 | 0 | attribute getter for a Vec3 member via f_700061ca00 | body read (batch 042) |
| 0x70006188b0 | 0x298 | 0 | attribute getter for a Vec4 member via f_700061ca00 | body read (batch 042) |
| 0x7000618c60 | 0x2c8 | 0 | attribute getter for a Mat44 member via f_700061ca00 | body read (batch 042) |
| 0x7000619040 | 0x290 | 0 | attribute getter for a YOBB member via f_700061ca00 | body read (batch 042) |
| 0x7000619450 | 0x2d4 | 0 | attribute getter for a FluxHandle member via f_700061ca00 | body read (batch 042) |
| 0x7000619860 | 0x294 | 0 | attribute getter for a FluxLabel member via f_7000549e00 | body read (batch 042) |
| 0x7000619b00 | 0x90 | 13 | guarded one-time initialisation of the static table at +0x410 | body read (batch 042) |
| 0x7000619b90 | 0x90 | 15 | uses "Vec2" | string in the body |
| 0x7000619f20 | 0x90 | 16 | uses "Vec3" | string in the body |
| 0x700061a2f0 | 0x90 | 15 | uses "Vec4" | string in the body |
| 0x700061aa20 | 0x90 | 12 | uses "Mat33" | string in the body |
| 0x700061aab0 | 0x90 | 12 | uses "Mat34" | string in the body |
| 0x700061ad00 | 0x90 | 15 | uses "Mat44" | string in the body |
| 0x700061b110 | 0x90 | 12 | uses "BSphere" | string in the body |
| 0x700061b1a0 | 0x90 | 14 | uses "YOBB" | string in the body |
| 0x700061b870 | 0x220 | 14 | nlohmann JSON code | strings name the library |
| 0x700061ba90 | 0x1c4 | 15 | numeric conversion using pow, then f_700061bc54 | body read (batch 042) |
| 0x700061bc54 | 0x14c | 1 | nlohmann JSON code | strings name the library |
| 0x700061bda0 | 0x1c0 | 8 | nlohmann JSON code | strings name the library |
| 0x700061c0d0 | 0xe0 | 2 | nlohmann JSON code | strings name the library |
| 0x700061c1b0 | 0x1c0 | 12 | nlohmann JSON code | strings name the library |
| 0x700061c4e0 | 0xe0 | 1 | nlohmann JSON code | strings name the library |
| 0x700061c5c0 | 0x1c0 | 3 | nlohmann JSON code | strings name the library |
| 0x700061c8f0 | 0xe0 | 1 | nlohmann JSON code | strings name the library |
| 0x700061ca00 | 0x160 | 10 | builds a single-value attribute descriptor through Method_Attribute | body read (batch 042) |
| 0x700061cb60 | 0x160 | 10 | builds a two-value attribute descriptor through Method_Attribute | body read (batch 042) |
| 0x700061ccc0 | 0x90 | 75 | Dear ImGui code | strings name the library |
| 0x700061cd50 | 0x90 | 40 | Dear ImGui code | strings name the library |
| 0x700061cde0 | 0x52c | 1 | uses "DELETED %s" | string in the body |
| 0x700061d30c | 0x208 | 1 | Dear ImGui code | strings name the library |
| 0x700061d514 | 0x1c4 | 1 | draws an ImGui editor row for a DELETED object | body read (batch 042) |
| 0x700061d6d8 | 0x278 | 1 | uses "%s (%d members)###%s" | string in the body |
| 0x700061d950 | 0x66c | 2 | uses "RECURSION DETECTED (%s 0x%p has already been traversed!)" | string in the body |
| 0x700061ea88 | 0x90 | 0 | uses "UndoManager" | string in the body |
| 0x700061eb18 | 0xf4 | 0 | uses "UndoManager" | string in the body |
| 0x700061efe0 | 0x1c0 | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x700061f1a0 | 0x520 | 1 | grows and reorders a buffer using memmove plus operator new | body read (batch 042) |
| 0x700061f6c0 | 0x190 | 1 | inserts an element: memmove tail then operator new | body read (batch 042) |
| 0x700061f850 | 0x190 | 1 | shift-and-insert using memmove and operator new | body read (batch 042) |
| 0x700061fca4 | 0x1ac | 1 | starts a coroutine via f_70006406f0 and resets +0x98 | body read (batch 042) |
| 0x7000621918 | 0x178 | 1 | uses "FindFirstObject" | string in the body |
| 0x7000621a90 | 0x2f4 | 1 | finds the timer object with FindFirstObject and advances it | body read (batch 042) |
| 0x7000622134 | 0x1fc | 2 | Vec2 attribute conversion via f_7000619b90, reads slot +0xd08 | body read (batch 043) |
| 0x7000622330 | 0x1fc | 4 | Vec3 attribute conversion via f_7000619f20, reads slot +0xd08 | body read (batch 043) |
| 0x700062252c | 0x1fc | 3 | Vec4 attribute conversion via f_700061a2f0, reads slot +0xd08 | body read (batch 043) |
| 0x7000622728 | 0x1fc | 2 | Mat44 attribute conversion via f_700061ad00, reads slot +0xd08 | body read (batch 043) |
| 0x7000622924 | 0x1fc | 6 | FluxLabel attribute conversion via f_7000549e00, slot +0xd08 | body read (batch 043) |
| 0x7000622b20 | 0x200 | 5 | bool attribute conversion via f_7000549fb0, reads slot +0xd08 | body read (batch 043) |
| 0x7000622e60 | 0x3a0 | 1 | inserts map entry: operator new, __next_prime, f_7000623200 | body read (batch 043) |
| 0x7000623200 | 0x260 | 1 | allocates bucket array; bad_array_new_length on bad size | body read (batch 043) |
| 0x70006235a0 | 0x3a0 | 1 | second map insert: operator new, __next_prime, f_7000623940 | body read (batch 043) |
| 0x7000623940 | 0x260 | 1 | second bucket allocation with operator new and size guard | body read (batch 043) |
| 0x7000623ba0 | 0x310 | 2 | uses "stack traceback:" | string in the body |
| 0x7000623eb0 | 0x60 | 9 | uses "stack overflow (%s)" | string in the body |
| 0x7000623f10 | 0x120 | 41 | uses "calling '%s' on bad self (%s)" | string in the body |
| 0x7000624030 | 0x100 | 55 | uses "%s:%d: " | string in the body |
| 0x7000624130 | 0x100 | 2 | uses "_LOADED" | string in the body |
| 0x7000624230 | 0x90 | 2 | uses "%s:%d: " | string in the body |
| 0x70006242c0 | 0xb0 | 9 | uses "%s: %s" | string in the body |
| 0x7000624370 | 0x90 | 1 | uses "exit" | string in the body |
| 0x7000624400 | 0xb0 | 2 | uses "__name" | string in the body |
| 0x7000624650 | 0x110 | 9 | uses "light userdata" | string in the body |
| 0x7000624760 | 0x110 | 3 | uses "invalid option '%s'" | string in the body |
| 0x7000624a10 | 0x50 | 17 | uses "value expected" | string in the body |
| 0x7000624b60 | 0xb0 | 29 | uses "number has no integer representation" | string in the body |
| 0x7000624c10 | 0xc0 | 17 | uses "number has no integer representation" | string in the body |
| 0x7000624cd0 | 0x130 | 10 | uses "buffer too large" | string in the body |
| 0x7000624e00 | 0xc0 | 1 | uses "not enough memory for buffer allocation" | string in the body |
| 0x7000624ec0 | 0x50 | 4 | bounds a copy with f_7000624cd0 then memcpy | body read (batch 043) |
| 0x7000624f10 | 0x60 | 1 | strlen, bounds check, then memcpy into buffer | body read (batch 043) |
| 0x7000625120 | 0x280 | 3 | uses "cannot %s %s: %s" | string in the body |
| 0x70006253a0 | 0x120 | 1 | reads stream +0x8 with getc, resets loader fields | body read (batch 043) |
| 0x70006254c0 | 0x80 | 0 | reads count from +0, fread into buffer, checks feof | body read (batch 043) |
| 0x7000625590 | 0x50 | 1 | measures string with strlen then calls f_70006290e0 | body read (batch 043) |
| 0x7000625760 | 0x70 | 6 | uses "object length is not an integer" | string in the body |
| 0x70006257d0 | 0x230 | 3 | uses "'__tostring' must return a string" | string in the body |
| 0x7000625a00 | 0x110 | 9 | uses "stack overflow (%s)" | string in the body |
| 0x7000625bb0 | 0x170 | 1 | uses "_LOADED" | string in the body |
| 0x7000625d20 | 0x1d0 | 2 | builds lookup name: strlen, strstr, memcpy, f_70006277d0 | body read (batch 043) |
| 0x7000625f70 | 0x50 | 0 | uses "PANIC: unprotected error in call to Lua API (%s) " | string in the body |
| 0x7000625fc0 | 0xc0 | 8 | uses "version mismatch: app. needs %f, Lua core provides %f" | string in the body |
| 0x7000626310 | 0x10 | 0 | loads 32-bit value and tails f_700062a030 (stack overflow) | body read (batch 043) |
| 0x7000626f60 | 0x40 | 2 | parses string with f_7000633800 (luaO_str2num), pushes result | body read (batch 043) |
| 0x70006278e0 | 0x60 | 1 | forwards six arguments then calls f_7000633c60 and f_700062cd80 | body read (batch 043) |
| 0x7000627940 | 0xa0 | 16 | spills arguments to stack, calls f_7000633c60 and f_700062cd80 | body read (batch 043) |
| 0x70006293d0 | 0xe0 | 3 | index2value then f_700062e630 (invalid key to next) | body read (batch 043) |
| 0x70006294b0 | 0xb0 | 5 | checks two arguments, guards length with f_7000630ab0 | body read (batch 043) |
| 0x7000629560 | 0xd0 | 1 | index2value then length via f_7000630db0 (get length of) | body read (batch 043) |
| 0x70006296b0 | 0x150 | 3 | SCREAM audio code | strings name the library |
| 0x7000629800 | 0x1f0 | 3 | uses "(*no name)" | string in the body |
| 0x7000629d50 | 0x110 | 16 | uses "error in error handling" | string in the body |
| 0x7000629e60 | 0x80 | 5 | protected execution: setjmp, swaps errorJmp at +0x58 | body read (batch 043) |
| 0x700062a030 | 0x90 | 3 | uses "stack overflow" | string in the body |
| 0x700062a190 | 0xb0 | 3 | uses "stack overflow" | string in the body |
| 0x700062a240 | 0x130 | 3 | uses "stack overflow" | string in the body |
| 0x700062a5f0 | 0x520 | 4 | uses "stack overflow" | string in the body |
| 0x700062ab10 | 0xa0 | 5 | uses "C stack overflow" | string in the body |
| 0x700062abb0 | 0xa0 | 6 | uses "C stack overflow" | string in the body |
| 0x700062ac50 | 0x340 | 1 | uses "cannot resume non-suspended coroutine" | string in the body |
| 0x700062b1d0 | 0x90 | 1 | uses "attempt to yield from outside a coroutine" | string in the body |
| 0x700062b260 | 0x190 | 3 | uses "error in error handling" | string in the body |
| 0x700062b4e0 | 0x140 | 0 | uses "attempt to load a %s chunk (mode is '%s')" | string in the body |
| 0x700062b620 | 0x50 | 1 | compares string objects: lengths at +0x10 then memcmp | body read (batch 043) |
| 0x700062b910 | 0x1f0 | 1 | uses "not enough memory" | string in the body |
| 0x700062bb00 | 0x1d0 | 15 | allocates small block; memcpy/memcmp; f_700062c050 on failure | body read (batch 043) |
| 0x700062bd70 | 0xd0 | 12 | interns string: strcmp/strlen then f_700062bb00 | body read (batch 043) |
| 0x700062be40 | 0x60 | 1 | allocates x1+0x28 bytes via f_700062c270/c050 | body read (batch 043) |
| 0x700062bea0 | 0x110 | 8 | uses "too many %s (limit is %d)" | string in the body |
| 0x700062c050 | 0x20 | 2 | uses "memory allocation error: block too big" | string in the body |
| 0x700062d080 | 0x190 | 3 | uses "error in __gc metamethod (%s)" | string in the body |
| 0x700062d210 | 0x10 | 1 | loads top-0x20, tails f_700062abb0 (C stack overflow) | body read (batch 043) |
| 0x700062d220 | 0x720 | 2 | barrier pass: flags +0x9, strchr scan, recurses | body read (batch 043) |
| 0x700062e190 | 0xb0 | 2 | uses "__name" | string in the body |
| 0x700062e4c0 | 0x100 | 3 | uses "perform bitwise operation on" | string in the body |
| 0x700062e630 | 0x1f0 | 1 | uses "invalid key to 'next'" | string in the body |
| 0x700062eba0 | 0x100 | 0 | uses "table overflow" | string in the body |
| 0x700062eeb0 | 0x470 | 4 | uses "table index is nil" | string in the body |
| 0x700062f320 | 0x1a0 | 4 | metamethod slot: tag&0x3f, index x8*0x20, uses frexp | body read (batch 043) |
| 0x700062fb30 | 0xe0 | 5 | numeric conversion via f_7000633800, tag 0x13 path | body read (batch 043) |
| 0x700062fc10 | 0x1b0 | 8 | string/number conversion: tag 3 path, f_7000633800 | body read (batch 043) |
| 0x700062fdc0 | 0x150 | 5 | uses "'__index' chain too long; possible loop" | string in the body |
| 0x700062ff10 | 0x220 | 4 | uses "'__newindex' chain too long; possible loop" | string in the body |
| 0x7000630130 | 0x350 | 2 | string less-than: strcoll/strlen, f_700062e5c0 fallback | body read (batch 043) |
| 0x7000630480 | 0x380 | 2 | string less-equal: strcoll/strlen, f_700062e5c0 fallback | body read (batch 043) |
| 0x7000630ab0 | 0x300 | 4 | uses "string length overflow" | string in the body |
| 0x7000630db0 | 0x110 | 2 | uses "get length of" | string in the body |
| 0x7000630ec0 | 0x50 | 2 | uses "attempt to divide by zero" | string in the body |
| 0x7000630f10 | 0x50 | 2 | uses "attempt to perform 'n%%0'" | string in the body |
| 0x7000630f90 | 0x1a0 | 1 | concatenation: reads +0x20/+0x28, f_7000630ab0 length guard | body read (batch 043) |
| 0x7000631130 | 0x2230 | 4 | uses "'for' initial value must be a number" | string in the body |
| 0x7000633450 | 0x2d0 | 1 | arithmetic dispatch on tag 0xd using pow and fmod | body read (batch 043) |
| 0x7000633800 | 0x300 | 5 | uses ".xXnN" | string in the body |
| 0x7000633b80 | 0xe0 | 3 | uses "-0123456789" | string in the body |
| 0x7000633c60 | 0x470 | 4 | Lua code | strings name the library |
| 0x70006340d0 | 0x70 | 20 | spills four args then calls f_7000633c60 (Lua) | body read (batch 043) |
| 0x7000634140 | 0x170 | 3 | uses "[string "" | string in the body |
| 0x7000634380 | 0x1d0 | 1 | uses "(*temporary)" | string in the body |
| 0x7000634550 | 0x1a0 | 1 | uses "(*temporary)" | string in the body |
| 0x70006346f0 | 0x4b0 | 6 | uses "for iterator" | string in the body |
| 0x7000634ba0 | 0x50 | 6 | uses "attempt to %s a %s value%s" | string in the body |
| 0x7000634bf0 | 0x120 | 22 | uses "%s:%d: %s" | string in the body |
| 0x7000634d10 | 0x140 | 2 | uses " (%s '%s')" | string in the body |
| 0x7000634e50 | 0x30 | 1 | uses "concatenate" | string in the body |
| 0x7000634e80 | 0x70 | 1 | converts tag 3 value and calls f_7000634ba0 | body read (batch 043) |
| 0x7000634ef0 | 0x70 | 1 | uses "number%s has no integer representation" | string in the body |
| 0x7000634f60 | 0x70 | 2 | uses "attempt to compare two %s values" | string in the body |
| 0x7000634fd0 | 0x70 | 1 | uses "%s:%d: %s" | string in the body |
| 0x7000635220 | 0x390 | 2 | uses "constant" | string in the body |
| 0x70006355f0 | 0x60 | 3 | allocates stack object with memset, type 6 | body read (batch 043) |
| 0x7000635e60 | 0x170 | 1 | seeds from time(), locks via f_700062b670, f_7000629e60 | body read (batch 043) |
| 0x7000636180 | 0x3b0 | 1 | uses "function" | string in the body |
| 0x7000636530 | 0x50 | 6 | uses "'%c'" | string in the body |
| 0x7000636580 | 0x10 | 28 | reads +0x10 and tails f_7000636590 (lexical element too long) | body read (batch 043) |
| 0x7000636590 | 0x140 | 8 | uses "lexical element too long" | string in the body |
| 0x7000636780 | 0x80 | 1 | uses "_ENV" | string in the body |
| 0x7000636860 | 0x1cd0 | 2 | SCREAM audio code | strings name the library |
| 0x7000638560 | 0xa0 | 1 | uses "lexical element too long" | string in the body |
| 0x7000638600 | 0xf0 | 1 | uses "chunk has too many lines" | string in the body |
| 0x70006386f0 | 0x1b0 | 1 | uses "lexical element too long" | string in the body |
| 0x7000638920 | 0x3d0 | 1 | uses "lexical element too long" | string in the body |
| 0x7000638cf0 | 0x1a0 | 1 | uses "hexadecimal digit expected" | string in the body |
| 0x7000638e90 | 0x110 | 1 | uses "lexical element too long" | string in the body |
| 0x7000639010 | 0xb0 | 3 | copies text block with memcpy | body read (batch 043) |
| 0x70006390c0 | 0x330 | 1 | Lua code | strings name the library |
| 0x70006393f0 | 0x640 | 1 | uses "truncated" | string in the body |
| 0x7000639a30 | 0x40 | 3 | uses "%s: %s precompiled chunk" | string in the body |
| 0x7000639a70 | 0xf0 | 1 | uses "truncated" | string in the body |
| 0x7000639d70 | 0x130 | 2 | uses "upvalues" | string in the body |
| 0x700063a000 | 0x80 | 5 | uses "too many %s (limit is %d) in %s" | string in the body |
| 0x700063a080 | 0x1100 | 3 | uses "label '%s' already defined on line %d" | string in the body |
| 0x700063b180 | 0x1a0 | 1 | uses "labels/gotos" | string in the body |
| 0x700063b320 | 0x340 | 3 | uses "labels/gotos" | string in the body |
| 0x700063b660 | 0x410 | 8 | uses "cannot use '...' outside a vararg function" | string in the body |
| 0x700063ba70 | 0x2d0 | 2 | uses "%s expected (to close %s at line %d)" | string in the body |
| 0x700063bd40 | 0x430 | 2 | uses "<name> or '...' expected" | string in the body |
| 0x700063c170 | 0x250 | 4 | uses "unexpected symbol" | string in the body |
| 0x700063c500 | 0x160 | 2 | uses "local variables" | string in the body |
| 0x700063c730 | 0x200 | 1 | uses "function arguments expected" | string in the body |
| 0x700063ca00 | 0x170 | 1 | closes upvalue list via f_7000639d70 (upvalues) | body read (batch 043) |
| 0x700063cbf0 | 0x60 | 1 | uses "no visible label '%s' for <goto> at line %d" | string in the body |
| 0x700063cc50 | 0x100 | 3 | uses "<goto %s> at line %d jumps into the scope of local '%s'" | string in the body |
| 0x700063cd60 | 0x40 | 13 | uses "%s expected" | string in the body |
| 0x700063d150 | 0x250 | 1 | uses "syntax error" | string in the body |
| 0x700063d450 | 0xa0 | 1 | uses "control structure too long" | string in the body |
| 0x700063d4f0 | 0xd0 | 3 | uses "control structure too long" | string in the body |
| 0x700063d600 | 0xa0 | 3 | uses "control structure too long" | string in the body |
| 0x700063d6a0 | 0xc0 | 3 | uses "control structure too long" | string in the body |
| 0x700063d760 | 0x120 | 3 | uses "control structure too long" | string in the body |
| 0x700063d8e0 | 0x100 | 16 | uses "opcodes" | string in the body |
| 0x700063da60 | 0x40 | 1 | uses "function or expression needs too many registers" | string in the body |
| 0x700063daa0 | 0x50 | 6 | uses "function or expression needs too many registers" | string in the body |
| 0x700063db30 | 0x170 | 4 | uses "constants" | string in the body |
| 0x700063dce0 | 0xc0 | 4 | uses "function or expression needs too many registers" | string in the body |
| 0x700063df50 | 0xa0 | 8 | uses "function or expression needs too many registers" | string in the body |
| 0x700063dff0 | 0x370 | 5 | uses "control structure too long" | string in the body |
| 0x700063e360 | 0x110 | 9 | uses "function or expression needs too many registers" | string in the body |
| 0x700063e710 | 0x110 | 1 | uses "function or expression needs too many registers" | string in the body |
| 0x700063e820 | 0x1e0 | 2 | uses "control structure too long" | string in the body |
| 0x700063ea00 | 0x230 | 2 | uses "function or expression needs too many registers" | string in the body |
| 0x700063ec30 | 0x190 | 3 | uses "control structure too long" | string in the body |
| 0x700063ee10 | 0x390 | 1 | uses "function or expression needs too many registers" | string in the body |
| 0x700063f390 | 0x130 | 1 | uses "function or expression needs too many registers" | string in the body |
| 0x700063f4c0 | 0x5a0 | 1 | uses "function or expression needs too many registers" | string in the body |

</details>
<details>
<summary>0x7000640000 – 0x700067ffff · 203 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70006406f0 | 0x180 | 1 | uses "coroutine" | string in the body |
| 0x7000640870 | 0x90 | 0 | Lua code | strings name the library |
| 0x7000640900 | 0x80 | 0 | uses "assertion failed!" | string in the body |
| 0x7000640980 | 0x100 | 0 | uses "collect" | string in the body |
| 0x7000640b90 | 0x70 | 0 | uses "__metatable" | string in the body |
| 0x7000640d60 | 0x180 | 0 | uses "=(load)" | string in the body |
| 0x7000640f50 | 0xa0 | 0 | uses "__pairs" | string in the body |
| 0x7000641090 | 0x1a0 | 0 | uses "'tostring' must return a string to 'print'" | string in the body |
| 0x7000641280 | 0x60 | 0 | uses "table or string expected" | string in the body |
| 0x7000641390 | 0xe0 | 0 | uses "index out of range" | string in the body |
| 0x7000641470 | 0xb0 | 0 | uses "cannot change a protected metatable" | string in the body |
| 0x7000641520 | 0x200 | 0 | uses "base out of range" | string in the body |
| 0x7000641720 | 0x40 | 0 | converts arg 1 to a string with luaL_tolstring (f_70006257d0) | body read (batch 044) |
| 0x7000641760 | 0x60 | 0 | uses "value expected" | string in the body |
| 0x7000641900 | 0xe0 | 0 | uses "reader function must return a string" | string in the body |
| 0x7000641a40 | 0x310 | 0 | Lua code | strings name the library |
| 0x7000641d50 | 0x80 | 0 | gets object length via luaL_len (f_7000625760), compares with 1 | body read (batch 044) |
| 0x7000641dd0 | 0xa0 | 0 | uses "absent" | string in the body |
| 0x7000641f50 | 0xe0 | 2 | uses "dynamic libraries not enabled; check your Lua installation" | string in the body |
| 0x7000642030 | 0x1c0 | 4 | builds a package path string with strlen, strchr and f_7000627240 | body read (batch 044) |
| 0x70006421f0 | 0x80 | 0 | uses "_PRELOAD" | string in the body |
| 0x7000642270 | 0x150 | 0 | uses "'package.%s' must be a string" | string in the body |
| 0x70006423c0 | 0x150 | 0 | uses "'package.%s' must be a string" | string in the body |
| 0x7000642510 | 0x1c0 | 0 | uses "'package.%s' must be a string" | string in the body |
| 0x70006426d0 | 0xd0 | 2 | uses "luaopen_%s" | string in the body |
| 0x70006427a0 | 0x270 | 0 | uses "'package.searchers' must be a table" | string in the body |
| 0x7000642a10 | 0x60 | 0 | validates Lua 5.4 core via luaL_checkversion_(127.0, 0x88) | body read (batch 044) |
| 0x7000642ad0 | 0xb0 | 0 | uses "thread expected" | string in the body |
| 0x7000642bb0 | 0xe0 | 0 | uses "thread expected" | string in the body |
| 0x7000642d00 | 0x30 | 0 | coroutine.yield: tails lua_yield (f_700062b1d0) with arg count | body read (batch 044) |
| 0x7000642d60 | 0x120 | 2 | uses "too many arguments to resume" | string in the body |
| 0x7000642f80 | 0x1b0 | 0 | uses "invalid value (%s) at index %d in table for 'concat'" | string in the body |
| 0x7000643130 | 0x110 | 0 | uses "wrong number of arguments to 'insert'" | string in the body |
| 0x70006432e0 | 0x110 | 0 | uses "too many results to unpack" | string in the body |
| 0x70006433f0 | 0xf0 | 0 | uses "position out of bounds" | string in the body |
| 0x70006434e0 | 0x290 | 0 | uses "too many elements to move" | string in the body |
| 0x7000643770 | 0xb0 | 0 | uses "array too big" | string in the body |
| 0x7000643820 | 0x120 | 4 | uses "__newindex" | string in the body |
| 0x7000643940 | 0x520 | 1 | uses "invalid order function for sorting" | string in the body |
| 0x7000643f20 | 0x1f0 | 0 | uses "stdout" | string in the body |
| 0x7000644110 | 0xa0 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x70006441b0 | 0x80 | 0 | uses "standard %s file is closed" | string in the body |
| 0x7000644230 | 0x30 | 0 | uses "_IO_input" | string in the body |
| 0x7000644260 | 0x1f0 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000644450 | 0x130 | 0 | uses "invalid mode" | string in the body |
| 0x7000644580 | 0x30 | 0 | uses "_IO_output" | string in the body |
| 0x70006445b0 | 0xa0 | 0 | uses "'popen' not supported" | string in the body |
| 0x7000644650 | 0x90 | 0 | uses "standard %s file is closed" | string in the body |
| 0x70006446e0 | 0x90 | 0 | uses "closed file" | string in the body |
| 0x7000644770 | 0x90 | 0 | uses "standard %s file is closed" | string in the body |
| 0x7000644800 | 0x70 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000644870 | 0x130 | 2 | uses "attempt to use a closed file" | string in the body |
| 0x70006449a0 | 0x50 | 0 | uses "FILE*" | string in the body |
| 0x70006449f0 | 0x1a0 | 0 | uses "file is already closed" | string in the body |
| 0x7000644b90 | 0x560 | 3 | uses "too many arguments" | string in the body |
| 0x70006450f0 | 0x140 | 1 | scans a decimal number with getc into a size-checked buffer | body read (batch 044) |
| 0x7000645230 | 0x100 | 1 | scans a hex numeral with isxdigit and getc | body read (batch 044) |
| 0x7000645330 | 0x40 | 0 | uses "FILE*" | string in the body |
| 0x7000645370 | 0x150 | 2 | uses "%.14g" | string in the body |
| 0x70006454c0 | 0x60 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000645520 | 0xd0 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x70006455f0 | 0x70 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000645660 | 0xe0 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000645740 | 0xb0 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x70006457f0 | 0x70 | 0 | uses "attempt to use a closed file" | string in the body |
| 0x7000645860 | 0x70 | 0 | uses "FILE*" | string in the body |
| 0x70006458d0 | 0x70 | 0 | uses "file (closed)" | string in the body |
| 0x7000645940 | 0x60 | 0 | uses "cannot close standard file" | string in the body |
| 0x70006459a0 | 0xd0 | 0 | uses "__index" | string in the body |
| 0x7000645a70 | 0x130 | 0 | uses "string slice too long" | string in the body |
| 0x7000645ba0 | 0xf0 | 0 | uses "value out of range" | string in the body |
| 0x7000645c90 | 0xc0 | 0 | uses "unable to dump given function" | string in the body |
| 0x7000645d60 | 0x740 | 0 | uses "invalid format (width or precision too long)" | string in the body |
| 0x7000646550 | 0x510 | 0 | uses "invalid use of '%c' in replacement string" | string in the body |
| 0x7000646aa0 | 0xa0 | 0 | lowercases a string through tolower and f_7000625010 | body read (batch 044) |
| 0x7000646b50 | 0x160 | 0 | uses "resulting string too large" | string in the body |
| 0x7000646e30 | 0xa0 | 0 | uppercases a string through toupper and f_7000625010 | body read (batch 044) |
| 0x7000646ed0 | 0x9a0 | 0 | uses "string length does not fit in given size" | string in the body |
| 0x7000647870 | 0x110 | 0 | uses "format result too large" | string in the body |
| 0x7000647980 | 0x4c0 | 0 | uses "initial position out of string" | string in the body |
| 0x7000647e60 | 0x320 | 2 | uses "too many captures" | string in the body |
| 0x7000648180 | 0xb40 | 3 | uses "malformed pattern (missing arguments to '%%b')" | string in the body |
| 0x7000648cc0 | 0x110 | 1 | classifies a pattern char with tolower, isalnum, ispunct, iscntrl | body read (batch 044) |
| 0x7000648dd0 | 0xd0 | 2 | uses "invalid capture index %%%d" | string in the body |
| 0x7000648ea0 | 0x200 | 0 | uses "invalid capture index %%%d" | string in the body |
| 0x70006490a0 | 0x100 | 3 | uses "format asks for alignment not power of 2" | string in the body |
| 0x70006491a0 | 0x4b0 | 1 | uses "integral size (%d) out of limits [1,%d]" | string in the body |
| 0x7000649650 | 0x190 | 1 | uses "%d-byte integer does not fit into Lua Integer" | string in the body |
| 0x70006497e0 | 0xf0 | 0 | uses "maxinteger" | string in the body |
| 0x7000649950 | 0x40 | 0 | math.acos: acos(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x7000649990 | 0x40 | 0 | math.asin: asin(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x70006499d0 | 0x60 | 0 | math.atan: atan2(arg1, arg2 defaulting to 1.0) | body read (batch 044) |
| 0x7000649ad0 | 0x40 | 0 | math.cos: cos(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x7000649b10 | 0x50 | 0 | math.deg: multiplies arg 1 by 57.29577951308232 (180/pi) | body read (batch 044) |
| 0x7000649b60 | 0x40 | 0 | math.exp: exp(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x7000649cb0 | 0x100 | 0 | uses "zero" | string in the body |
| 0x7000649e00 | 0xc0 | 0 | math.log: chooses log2, log or log10 from the base argument | body read (batch 044) |
| 0x7000649ec0 | 0xb0 | 0 | uses "value expected" | string in the body |
| 0x7000649f70 | 0xb0 | 0 | uses "value expected" | string in the body |
| 0x700064a0e0 | 0x50 | 0 | math.rad: multiplies arg 1 by 0.017453292519943295 (pi/180) | body read (batch 044) |
| 0x700064a130 | 0x130 | 0 | uses "wrong number of arguments" | string in the body |
| 0x700064a260 | 0x30 | 0 | math.randomseed: converts arg 1 and calls srand then rand | body read (batch 044) |
| 0x700064a290 | 0x40 | 0 | math.sin: sin(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x700064a2d0 | 0x60 | 0 | math.sqrt: fp_op_d SQRT on arg 1 then push | body read (batch 044) |
| 0x700064a330 | 0x40 | 0 | math.tan: tan(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x700064a370 | 0xa0 | 0 | uses "integer" | string in the body |
| 0x700064a410 | 0x40 | 0 | math.cosh: cosh(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x700064a450 | 0x40 | 0 | math.sinh: sinh(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x700064a490 | 0x40 | 0 | math.tanh: tanh(arg 1) pushed by f_7000627790 | body read (batch 044) |
| 0x700064a4d0 | 0x60 | 0 | pow: computes pow(arg1, arg2) and pushes it | body read (batch 044) |
| 0x700064a530 | 0x50 | 0 | frexp: returns mantissa and exponent from frexp | body read (batch 044) |
| 0x700064a580 | 0x50 | 0 | ldexp: ldexp(arg1, checked integer arg2) | body read (batch 044) |
| 0x700064a5d0 | 0x40 | 0 | log10: computes log10(arg 1) and pushes it | body read (batch 044) |
| 0x700064a610 | 0x80 | 0 | uses "charpattern" | string in the body |
| 0x700064a690 | 0x200 | 0 | uses "initial position is a continuation byte" | string in the body |
| 0x700064a890 | 0x200 | 0 | uses "string slice too long" | string in the body |
| 0x700064aa90 | 0x120 | 0 | uses "value out of range" | string in the body |
| 0x700064abb0 | 0x1e0 | 0 | uses "initial position out of string" | string in the body |
| 0x700064adf0 | 0x190 | 0 | uses "invalid UTF-8 code" | string in the body |
| 0x700064afe0 | 0x180 | 0 | Lua code | strings name the library |
| 0x700064b1c0 | 0x1a0 | 0 | uses "stack overflow" | string in the body |
| 0x700064b360 | 0x440 | 0 | uses "stack overflow" | string in the body |
| 0x700064b7a0 | 0x1b0 | 0 | uses "level out of range" | string in the body |
| 0x700064ba30 | 0x130 | 0 | uses "invalid upvalue index" | string in the body |
| 0x700064bb60 | 0x80 | 0 | uses "invalid upvalue index" | string in the body |
| 0x700064bc30 | 0x250 | 0 | uses "stack overflow" | string in the body |
| 0x700064be80 | 0x150 | 0 | uses "level out of range" | string in the body |
| 0x700064bfd0 | 0x60 | 0 | uses "nil or table expected" | string in the body |
| 0x700064c0c0 | 0xe0 | 0 | debug traceback: type check then f_7000623ba0 'stack traceback:' | body read (batch 044) |
| 0x700064c250 | 0x1c0 | 1 | uses "AutoUpdate" | string in the body |
| 0x700064c590 | 0x90 | 1 | uses "LookatTool" | string in the body |
| 0x700064c760 | 0x240 | 3 | uses "LookAt" | string in the body |
| 0x700064c9a0 | 0x760 | 0 | uses "Execute (Apply Now)" | string in the body |
| 0x700064d314 | 0x1dc | 0 | registers four Method_Broadcaster callbacks and builds object at +0xe0 | body read (batch 044) |
| 0x700064d4f0 | 0x310 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700064d800 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700064da10 | 0x210 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700064dc20 | 0x204 | 1 | uses "Method_Broadcaster" | string in the body |
| 0x700064e6b8 | 0x90 | 0 | uses "LookatTool" | string in the body |
| 0x700064e748 | 0xf4 | 0 | uses "LookatTool" | string in the body |
| 0x700064ea60 | 0x1c0 | 1 | uses "FluxClassBroker_T<YourClassName> s_YourClassName_ClassBroker([](FluxCl" | string in the body |
| 0x700064ec20 | 0x110 | 3 | strcmp lookup that allocates and returns the object at +0x7d0 | body read (batch 044) |
| 0x700064ee60 | 0x90 | 4 | uses "Method_Context" | string in the body |
| 0x700064eef0 | 0x90 | 2 | uses "Method_Manipulator" | string in the body |
| 0x700064f120 | 0x14 | 5 | uses "bad_optional_access was thrown in -fno-exceptions mode" | string in the body |
| 0x7000650010 | 0x3c0 | 2 | copies a block with memcpy while growing the f_7000651b30 vector | body read (batch 044) |
| 0x70006503d0 | 0x9a0 | 1 | uses " U+0015 (NAK) must be escaped to \u0015" | string in the body |
| 0x7000651b30 | 0x198 | 1 | vector reallocation: operator new, memset, bad_array_new_length guard | body read (batch 044) |
| 0x7000651cc8 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000651f2c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000651fe0 | 0x374 | 4 | uses "GetAllStarVotePlayerRank looping over %d players " | string in the body |
| 0x700065236c | 0x3c | 1 | clears structs at +0x0, +0x4b4 and +0x968, zeroes +0x12d0 | body read (batch 044) |
| 0x7000652a90 | 0x398 | 1 | uses "AmateurProgression_%d.txt" | string in the body |
| 0x7000652e28 | 0x4e8 | 1 | uses "*** 2-way Player *** " | string in the body |
| 0x7000653310 | 0x8d0 | 1 | uses "*** 2-way Player *** " | string in the body |
| 0x7000653be0 | 0x734 | 1 | uses "*** 2-way Player *** " | string in the body |
| 0x7000654360 | 0x450 | 1 | uses "%s - %d -> %d " | string in the body |
| 0x70006547b0 | 0xa60 | 1 | uses "%s - %d -> %d " | string in the body |
| 0x7000655334 | 0xfc | 1 | validates a player position, calls f_7000655210 and f_7000655430 | body read (batch 044) |
| 0x7000655670 | 0xc0 | 1 | sets the attribute at +0x200 with bounds 0x0a..0x63 | body read (batch 044) |
| 0x7000655730 | 0x140 | 1 | uses "KAAFF<2<FcFFKKA7Ac" | string in the body |
| 0x700065951c | 0x420 | 2 | uses "1l1l11" | string in the body |
| 0x700065f9a0 | 0x8c | 1 | compares byte x1 with x2, memcpy copies matching record | body read (batch 045) |
| 0x700065ffe0 | 0xf0 | 1 | scans a container via f_7000deb60c comparing strings with strcmp | body read (batch 045) |
| 0x70006600d0 | 0x3c8 | 4 | uses "Franchise_Options" | string in the body |
| 0x7000662770 | 0xc0 | 3 | memsets a buffer sized from x1, then calls f_700181ae6c | body read (batch 045) |
| 0x7000662bac | 0x1a0 | 5 | initialises output to 0xffff then fills via f_7000742c70 | body read (batch 045) |
| 0x7000662da0 | 0x1d0 | 4 | sorts records with qsort then rebuilds via f_7000662a64 | body read (batch 045) |
| 0x7000662f70 | 0x220 | 1 | memsets then qsorts 0x10-byte records, calling f_7000742c70 | body read (batch 045) |
| 0x7000663230 | 0x240 | 2 | qsorts records then calls f_700181ac8c and f_7000742c70 | body read (batch 045) |
| 0x7000663620 | 0x11c | 1 | memsets and qsorts a table, calling f_7000742b70 | body read (batch 045) |
| 0x70006651f0 | 0x40 | 1 | zeroes a 0x18-stride array at +0x1380 then memsets 0x1384 | body read (batch 045) |
| 0x7000665a50 | 0x18c | 1 | uses "-68:<>@BD" | string in the body |
| 0x7000665d70 | 0x250 | 1 | memsets the table at +0xe148 then fills it via f_70017d4034 | body read (batch 045) |
| 0x7000666aa0 | 0x1b0 | 1 | qsorts a table at +0x1c000 via f_7001824b74 | body read (batch 045) |
| 0x7000668090 | 0x3f0 | 5 | compares name strings at +0x1d8 using strcmp and f_70018bace8 | body read (batch 045) |
| 0x70006693e0 | 0x3a4 | 1 | uses "FranchiseDraftSummary" | string in the body |
| 0x700066995c | 0xc64 | 1 | uses "big_board_priority" | string in the body |
| 0x700066a5c0 | 0x5fc | 1 | uses "*** 2-way Player *** " | string in the body |
| 0x700066abbc | 0x334 | 1 | uses "%s - %d -> %d " | string in the body |
| 0x700066aef0 | 0x274 | 1 | uses "%s - %d -> %d " | string in the body |
| 0x700066b164 | 0xe48 | 1 | uses "%s - %d -> %d " | string in the body |
| 0x700066d338 | 0x65c | 1 | uses "CGE_PromptResponse" | string in the body |
| 0x700066d994 | 0x7c8 | 2 | SCREAM audio code | strings name the library |
| 0x700066e400 | 0xda0 | 1 | uses "Bagwell" | string in the body |
| 0x700066f770 | 0x594 | 1 | SCREAM audio code | strings name the library |
| 0x7000670490 | 0x5c0 | 4 | uses "ERROR: Invalid training mode type: %d " | string in the body |
| 0x70006714b0 | 0xec | 1 | compares name strings with strcmp while scanning entries | body read (batch 046) |
| 0x700067159c | 0x84 | 1 | uses "Robinson" | string in the body |
| 0x7000672140 | 0xd90 | 4 | uses "Robinson" | string in the body |
| 0x7000673e70 | 0x768 | 1 | zeroes 0x1900 bytes then sorts the table with qsort | body read (batch 046) |
| 0x7000677950 | 0x860 | 3 | uses "scout_assignment_type" | string in the body |
| 0x70006781b0 | 0x558 | 1 | uses "budget_remaining" | string in the body |
| 0x7000678708 | 0x634 | 6 | uses "RemovedFromFABB" | string in the body |
| 0x700067a1b0 | 0xfb8 | 1 | uses "attrib" | string in the body |
| 0x700067b180 | 0x620 | 1 | copies keys with operator new, strncpy and memcpy | body read (batch 046) |
| 0x700067bee0 | 0x404 | 1 | scans tree comparing keys with memcmp from +0x8 | body read (batch 046) |
| 0x700067c2e4 | 0x50 | 1 | recursively frees both tree children then the node | body read (batch 046) |
| 0x700067c460 | 0x404 | 1 | scans tree comparing keys with memcmp from +0x8 | body read (batch 046) |
| 0x700067c864 | 0x5c | 1 | recursively frees both tree children then the node | body read (batch 046) |
| 0x700067c8c0 | 0x110 | 1 | looks up a key in the tree with memcmp | body read (batch 046) |
| 0x700067c9d0 | 0x7d0 | 0 | Dear ImGui code | strings name the library |
| 0x700067d3a0 | 0x560 | 1 | uses "FNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNAMEGC" | string in the body |

</details>
<details>
<summary>0x7000680000 – 0x70006bffff · 41 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000683f54 | 0x30c | 1 | computes expf ratio between two looked-up values | body read (batch 046) |
| 0x7000685aa0 | 0x359c | 1 | uses "frontend//personality_table.xml" | string in the body |
| 0x700068b7a8 | 0x728 | 3 | sorts collected entries with qsort comparator f_700077a414 | body read (batch 046) |
| 0x700068f3e0 | 0xfc | 0 | null-checks both arguments then compares strings with strncmp | body read (batch 047) |
| 0x700068fc40 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000690f90 | 0x4fc | 1 | sorts an array with qsort and logs duplicate assignments | body read (batch 047) |
| 0x7000692500 | 0x24 | 0 | deleting destructor: calls f_700069245c then frees the object | body read (batch 047) |
| 0x7000699ec4 | 0x18c | 1 | picks a random attribute and reports an unknown index | body read (batch 047) |
| 0x700069a3f0 | 0xa8 | 1 | sets an attribute by index, error path through f_700183c0c8 | body read (batch 047) |
| 0x700069a498 | 0x68 | 1 | sets an attribute when index is at most 0x63, else logs error | body read (batch 047) |
| 0x700069ac00 | 0x290 | 2 | uses "Style %d" | string in the body |
| 0x700069ba30 | 0x118c | 1 | uses "FRONTEND\CreatePlayer\CreatePlayerAnimDefns.xml" | string in the body |
| 0x700069cbbc | 0x124 | 2 | allocates from the UI Engine Mem Pool and copies two fields | body read (batch 047) |
| 0x700069cce0 | 0x254 | 1 | builds an INV_ANON inventory entry and registers it | body read (batch 047) |
| 0x700069e180 | 0x3ac | 1 | uses "Use " | string in the body |
| 0x700069f1b0 | 0x224 | 3 | formats text with snprintf after strlen and strncpy | body read (batch 047) |
| 0x70006a0480 | 0x24e0 | 0 | uses "[NONE]" | string in the body |
| 0x70006a2da8 | 0x54 | 1 | uses "%d MPH" | string in the body |
| 0x70006a9e64 | 0x26c | 1 | clears the 0x20-byte list header at +0x820 then sorts it | body read (batch 047) |
| 0x70006aa26c | 0x5c | 0 | compares two objects by strcmp on the strings at +0x40 | body read (batch 047) |
| 0x70006aae80 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70006aae94 | 0x14 | 3 | uses "vector" | string in the body |
| 0x70006ab0a0 | 0x840 | 1 | uses "FRONTEND\CreatePlayer\PersonalizedAnims.xml" | string in the body |
| 0x70006ac344 | 0x2f4 | 8 | uses "ERROR! Invalid position for player in GeneratePlayer!" | string in the body |
| 0x70006b3164 | 0x1fc | 1 | formats player string with snprintf, calls f_70018bae60 | body read (batch 048) |
| 0x70006b3360 | 0x1a0 | 1 | byte range check then strcmp name lookup | body read (batch 048) |
| 0x70006b3500 | 0x184 | 1 | builds key with snprintf then strcmp matches entry | body read (batch 048) |
| 0x70006b3f64 | 0x29c | 3 | zeroes buffer with memset then fills via f_7001844d48 | body read (batch 048) |
| 0x70006b4200 | 0xd0 | 2 | uses "GetPlayerIndexFromName looping over %d players " | string in the body |
| 0x70006b4a50 | 0x494 | 2 | uses "Random" | string in the body |
| 0x70006b4ee4 | 0x448 | 2 | copies player data with memcpy after null checks | body read (batch 048) |
| 0x70006b56c0 | 0x19c | 21 | strcmp-matching a name and writing count to x3 | body read (batch 048) |
| 0x70006b65e0 | 0x23c | 1 | uses "Z.147:=@CFILORUX" | string in the body |
| 0x70006b682c | 0xd4 | 4 | memset buffer then fills via f_70006b6900 and f_70006b6c10 | body read (batch 048) |
| 0x70006b6900 | 0x310 | 3 | collects entries, memcpy copies then qsort sorts | body read (batch 048) |
| 0x70006b6f9c | 0xd4 | 2 | memset then fill via f_70006b7070 and f_70006b6c10 | body read (batch 048) |
| 0x70006b7070 | 0x300 | 2 | builds record list with f_70006b5bb4 and memcpy | body read (batch 048) |
| 0x70006b7370 | 0x1f0 | 1 | memset then qsort with f_70006b65e0 comparator | body read (batch 048) |
| 0x70006b7a30 | 0x2c0 | 2 | collects via f_70006b5bb4 then qsort sorts | body read (batch 048) |
| 0x70006b7cf0 | 0x170 | 1 | computes totals via f_70006b6330 then qsort | body read (batch 048) |
| 0x70006ba860 | 0xb0 | 0 | uses "$(PLATFORM)/PRESENTATION/FESitchTree.sit" | string in the body |

</details>
<details>
<summary>0x70006c0000 – 0x70006fffff · 96 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70006c37f4 | 0xb8 | 0 | hash lookup at +0xda0, parses result text with atof | body read (batch 049) |
| 0x70006c6810 | 0x68 | 0 | uses "$(PLATFORM)/PRESENTATION/DialogSceneFE.dsd" | string in the body |
| 0x70006c6990 | 0x24c | 0 | formats bytes at +0x34c..+0x34e with std::to_string | body read (batch 050) |
| 0x70006c9420 | 0xf8 | 1 | rebuilds vector at +0x8 with f_70006c9518 team-league objects | body read (batch 050) |
| 0x70006c9518 | 0x3ec | 2 | uses "RTTSTeamLeague" | string in the body |
| 0x70006c9b68 | 0x100 | 0 | compares key at +0x6c8 then parses value with atoi | body read (batch 050) |
| 0x70006c9d7c | 0xcc | 0 | uses "Camera Playlist %d : View %d" | string in the body |
| 0x70006c9fe4 | 0x1c | 3 | uses "vector" | string in the body |
| 0x70006ca000 | 0x190 | 0 | uses "MiniGame" | string in the body |
| 0x70006cb618 | 0x29c | 0 | uses "$(PLATFORM)/PRESENTATION/PresOsdEventData.oeb" | string in the body |
| 0x70006cc0f8 | 0x608 | 0 | uses "AUTHOR: Greg Bata - DATE: %02d/%02d/%02d " | string in the body |
| 0x70006cc700 | 0xc | 0 | uses "PresEngineBase" | string in the body |
| 0x70006cca04 | 0xc | 0 | uses "PresEngineBase" | string in the body |
| 0x70006cce6c | 0x344 | 0 | uses "FemaleReporter/BodyMeta_FemaleReporter_LowLod" | string in the body |
| 0x70006cd834 | 0xc | 0 | uses "SceneBase" | string in the body |
| 0x70006cd910 | 0xc | 0 | uses "SceneBase" | string in the body |
| 0x70006cd94c | 0xc | 0 | uses "SceneBase" | string in the body |
| 0x70006cda2c | 0x74 | 1 | initializes score and reward record at +0xad8 | body read (batch 050) |
| 0x70006cdaa0 | 0x860 | 1 | uses "score: %s, reward: %s " | string in the body |
| 0x70006ce7f0 | 0x9c | 1 | handles Complete Alt path, reads flag +0x1c, calls f_70006cfb54 | body read (batch 050) |
| 0x70006ce88c | 0x870 | 2 | uses "Complete Alt" | string in the body |
| 0x70006d03a8 | 0x4a4 | 0 | uses "DOWN_IDLE" | string in the body |
| 0x70006d084c | 0x158 | 0 | uses "RTTSMG_REP_COMPLETE" | string in the body |
| 0x70006d0cd8 | 0x88 | 3 | copies a string with strncpy and calls f_70005e6b40 | body read (batch 050) |
| 0x70006d1710 | 0x80 | 0 | uses "IDLE" | string in the body |
| 0x70006d1790 | 0x144 | 0 | uses "ACTION" | string in the body |
| 0x70006d18d4 | 0x14c | 0 | uses "RESULT" | string in the body |
| 0x70006d1e6c | 0x110 | 0 | uses "IDLE" | string in the body |
| 0x70006d2440 | 0x1a8 | 0 | uses "RESULT" | string in the body |
| 0x70006d25e8 | 0x1d0 | 0 | uses "RESULT" | string in the body |
| 0x70006d2828 | 0x15c | 0 | uses "TRANS" | string in the body |
| 0x70006d2984 | 0xf4 | 0 | uses "RESULT" | string in the body |
| 0x70006d5050 | 0x3ac | 0 | uses "RTTSMG_P_CHANGE" | string in the body |
| 0x70006d6100 | 0x560 | 0 | formats state with snprintf and calls f_7000ab9a3c | body read (batch 050) |
| 0x70006d6c50 | 0x284 | 2 | uses "who is a picher. Resetting all matchups to 0's " | string in the body |
| 0x70006d6ed4 | 0xe0 | 1 | uses "iddenFluxNode" | string in the body |
| 0x70006d90b0 | 0x270 | 1 | memsets block from +0x2a0 and compares 64-bit values | body read (batch 051) |
| 0x70006da4e0 | 0x360 | 1 | loads a named asset through f_70007703f0 and caches it | body read (batch 051) |
| 0x70006dbc60 | 0x630 | 1 | clears 0x40 bytes at +0x426 and loads an asset | body read (batch 051) |
| 0x70006ddc00 | 0x480 | 1 | memsets a 0x1d8-byte block and rebuilds records | body read (batch 051) |
| 0x70006de080 | 0x690 | 1 | memsets a block then parses text numbers with atof | body read (batch 051) |
| 0x70006e072c | 0x44 | 0 | sets the show flag then calls f_70006fe6b4 ShowPresentation | body read (batch 051) |
| 0x70006e0dd8 | 0xa8 | 2 | loads a Texture resource into +0x768 then calls f_70006e0e80 | body read (batch 051) |
| 0x70006e8a10 | 0xa0 | 2 | copies 0x410 bytes into +0x250 and registers the record | body read (batch 051) |
| 0x70006e8ab0 | 0x3dc | 1 | matches a record by name with strcmp and byte +0x26 | body read (batch 051) |
| 0x70006e8edc | 0xe0 | 6 | looks up a record by name and compares halfword at +0x4 | body read (batch 051) |
| 0x70006ea334 | 0xf0 | 1 | looks up a record keyed by roster_player_id | body read (batch 051) |
| 0x70006ea424 | 0x13c | 1 | looks up a player record keyed by roster_player_id | body read (batch 051) |
| 0x70006ea560 | 0x25c | 1 | matches table entries by name against the list at +0x6c0 | body read (batch 051) |
| 0x70006eacc8 | 0x50 | 2 | forwards attribute set to f_700183c0c8 after f_7001843d80 | body read (batch 051) |
| 0x70006eaea0 | 0x314 | 1 | uses "Frontend\Schedule\tripleA.bin" | string in the body |
| 0x70006eb1f4 | 0x30 | 1 | applies schedule_constants.bin to the looked-up object | body read (batch 051) |
| 0x70006eb224 | 0x7c | 1 | loads schedule_constants.bin and tripleA.bin, builds the schedule | body read (batch 051) |
| 0x70006eb2a0 | 0xe40 | 1 | builds the schedule table with memset and per-entry builders | body read (batch 051) |
| 0x70006ef568 | 0xbcc | 3 | uses "ScheduleGoToRttsAmateurCelebration" | string in the body |
| 0x70006f0648 | 0xa88 | 1 | uses "%s (%s)" | string in the body |
| 0x70006f3644 | 0x1a8 | 1 | uses "%d.%dM" | string in the body |
| 0x70006f38d4 | 0x338 | 1 | uses "%s %s^n^^n^%s" | string in the body |
| 0x70006f3c0c | 0x3ec | 1 | uses "%d/%d" | string in the body |
| 0x70006f4054 | 0x430 | 1 | uses "%d/%d" | string in the body |
| 0x70006f4c3c | 0x38 | 2 | schedules RTTS amateur celebration 0x2d when the state check passes | body read (batch 052) |
| 0x70006f4c74 | 0x38 | 1 | schedules RTTS amateur celebration 0x2e when the state check passes | body read (batch 052) |
| 0x70006f4cac | 0x38 | 1 | schedules RTTS amateur celebration 0x2f when the state check passes | body read (batch 052) |
| 0x70006f51c0 | 0x360 | 1 | uses " %s " | string in the body |
| 0x70006f5730 | 0x4e0 | 1 | uses " %s " | string in the body |
| 0x70006f5c10 | 0x508 | 1 | uses "%s %s" | string in the body |
| 0x70006f6118 | 0x188 | 1 | uses "%s %s" | string in the body |
| 0x70006f6464 | 0x180 | 1 | uses "%s %s" | string in the body |
| 0x70006f65e4 | 0x178 | 1 | uses "%s %s" | string in the body |
| 0x70006f675c | 0x29c | 1 | uses "%.2fM" | string in the body |
| 0x70006f69f8 | 0x198 | 1 | uses "%s %s" | string in the body |
| 0x70006f6b90 | 0x1a0 | 2 | uses "%s %s" | string in the body |
| 0x70006f6d30 | 0x128 | 1 | uses "%s %s" | string in the body |
| 0x70006f6e58 | 0x250 | 1 | uses "%s %s" | string in the body |
| 0x70006f70a8 | 0x250 | 1 | uses "%s %s" | string in the body |
| 0x70006f8f34 | 0x274 | 1 | uses "%s %s" | string in the body |
| 0x70006f91a8 | 0x230 | 1 | uses "%s %s" | string in the body |
| 0x70006f93d8 | 0x230 | 1 | uses "%s %s" | string in the body |
| 0x70006f9608 | 0x22c | 1 | uses "%s %s" | string in the body |
| 0x70006f9834 | 0x22c | 1 | uses "%s %s" | string in the body |
| 0x70006f9a60 | 0x18c | 1 | uses "%s %s" | string in the body |
| 0x70006fa040 | 0x498 | 1 | uses "%s %s" | string in the body |
| 0x70006fa4d8 | 0x244 | 2 | uses "%s %s" | string in the body |
| 0x70006fa860 | 0xcac | 1 | uses "%s (%s)" | string in the body |
| 0x70006fb50c | 0x2c0 | 1 | uses "%d.%dM" | string in the body |
| 0x70006fb8bc | 0x154 | 1 | uses "%s %s" | string in the body |
| 0x70006fba10 | 0xc8 | 1 | uses "%s %s" | string in the body |
| 0x70006fbad8 | 0xc8 | 1 | uses "%s %s" | string in the body |
| 0x70006fbba0 | 0xc8 | 1 | uses "%s %s" | string in the body |
| 0x70006fbc68 | 0x1bc | 1 | uses "%s %s" | string in the body |
| 0x70006fbe24 | 0x180 | 1 | uses "%s %s" | string in the body |
| 0x70006fc09c | 0x168 | 1 | schedules ManuallySimmedAmateurDraft when the state check passes | body read (batch 052) |
| 0x70006fdb78 | 0x60 | 1 | uses "ScheduleToContractReveal" | string in the body |
| 0x70006fdbd8 | 0x60 | 1 | ASTC codec code | strings name the library |
| 0x70006fe2a0 | 0x414 | 1 | uses "%s %s" | string in the body |
| 0x70006fe6b4 | 0xcc | 2 | uses "ShowPresentation" | string in the body |

</details>
<details>
<summary>0x7000700000 – 0x700073ffff · 51 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000703cb0 | 0x2f0 | 1 | uses "{ %s : %s }" | string in the body |
| 0x7000707ad0 | 0x394 | 1 | uses "ERROR!  Could not find player %s %s on team %d! " | string in the body |
| 0x7000711ef8 | 0x120 | 4 | uses "f5MF" | string in the body |
| 0x7000713450 | 0x2c4 | 5 | removes a player, logging through f_700073c700 on failure | body read (batch 053) |
| 0x7000713d5c | 0xc0 | 1 | removes a player keyed at +0x98, error-logs via f_700073c700 | body read (batch 053) |
| 0x700071ccc8 | 0x364 | 3 | uses "ManuallySimmedAmateurDraft" | string in the body |
| 0x700071d02c | 0x14 | 1 | uses "vector" | string in the body |
| 0x700071e5ac | 0x184 | 3 | uses "ERROR: Unable to remove player from team when attempting to designate " | string in the body |
| 0x700071fad0 | 0x420 | 1 | uses "FNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNAMEGC" | string in the body |
| 0x7000720980 | 0x600 | 11 | uses "ERROR: %s %s was assigned to more than one team " | string in the body |
| 0x7000721c30 | 0x180 | 2 | validates the player position, error-logging through f_70006ac344 | body read (batch 053) |
| 0x7000724190 | 0xf8 | 1 | builds a player name string with strncpy and strncat | body read (batch 053) |
| 0x7000724290 | 0x5e0 | 1 | SCREAM audio code | strings name the library |
| 0x7000724990 | 0x200 | 3 | allocates a stats view with operator new then calls f_7000724878 | body read (batch 053) |
| 0x7000724bb4 | 0x23c | 1 | uses "ui\stats" | string in the body |
| 0x7000725070 | 0x20 | 4 | tail memcpy of 0xbe0 bytes from the [+0x9a0] buffer | body read (batch 054) |
| 0x7000725090 | 0x234 | 6 | uses "Y057" | string in the body |
| 0x70007252c4 | 0xbc | 3 | formats a date through f_70004d274c with %.2d pattern | body read (batch 054) |
| 0x7000725810 | 0x3484 | 1 | uses "optional and outright periods" | string in the body |
| 0x7000728c94 | 0x4c | 1 | gets the id 0xc label and appends it with strcat | body read (batch 054) |
| 0x7000728ce0 | 0x1b0 | 1 | iterates entries appending their text into a buffer with strcat | body read (batch 054) |
| 0x7000728e90 | 0x3c | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| 0x7000728ecc | 0xd4 | 1 | appends a sub-object string or empty fallback via strcat | body read (batch 054) |
| 0x7000728fa0 | 0x44 | 1 | gets the id 0xe label and appends it with strcat | body read (batch 054) |
| 0x7000728fe4 | 0x38 | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| 0x700072901c | 0x38 | 1 | appends the 'EMPTY' placeholder text via strcat | body read (batch 054) |
| 0x7000729054 | 0x4c | 1 | gets the id 0x10 label and appends it with strcat | body read (batch 054) |
| 0x70007290a0 | 0x4b4 | 1 | uses "%s %s (tied for %s)" | string in the body |
| 0x700072b0e0 | 0x254 | 1 | loads the 'Y057' row and updates through the setters | body read (batch 054) |
| 0x700072b520 | 0x170 | 1 | checks argument <= 0x21 then loads the 'Y057' row | body read (batch 054) |
| 0x700072d1bc | 0x44 | 1 | manager 0x13 query then tails the delete-message handler | body read (batch 054) |
| 0x700072d200 | 0x44 | 1 | manager 0x13 query then tails the delete-all handler | body read (batch 054) |
| 0x700072d25c | 0xa4 | 1 | creates a 'New Message' notification under Notification System | body read (batch 054) |
| 0x700072d300 | 0x3a4 | 2 | uses "Notification System" | string in the body |
| 0x700072d7a0 | 0x138 | 1 | uses "Notification System" | string in the body |
| 0x700072dbc8 | 0x48 | 2 | recursively frees tree nodes, clears links, tails the deallocator | body read (batch 054) |
| 0x700072fce0 | 0x680 | 1 | uses "Error: Unable to add player to organization!" | string in the body |
| 0x7000732050 | 0x4c8 | 2 | collects entries into an array and sorts them with qsort | body read (batch 054) |
| 0x70007325c0 | 0x1490 | 4 | uses "FNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNAMEGC" | string in the body |
| 0x7000733a50 | 0x1a0 | 1 | collects records and sorts them with qsort | body read (batch 054) |
| 0x7000733bf0 | 0x1a50 | 3 | uses "WH3A-" | string in the body |
| 0x700073568c | 0x2f4 | 1 | uses "r!B!B" | string in the body |
| 0x7000735d00 | 0x1f0 | 1 | collects records into an array, sorts, then fetches by key | body read (batch 054) |
| 0x7000736aac | 0x34 | 1 | frees the +0x780 object and clears the pointer | body read (batch 054) |
| 0x7000736ae0 | 0x100 | 1 | fills 0x341c bytes with 0xff and reports duplicate assignment | body read (batch 054) |
| 0x7000738ef0 | 0x590 | 1 | uses "_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNAMEGCVTGCINGC" | string in the body |
| 0x7000739de0 | 0x7d0 | 1 | record tree walk keyed on the _XMLLODSLRIGLMAPUDTA field | body read (batch 054) |
| 0x700073b1e0 | 0x16c | 1 | clears the 0xd070-byte table and sorts it with qsort | body read (batch 054) |
| 0x700073c1f8 | 0x28 | 1 | removes a player then reports the failing removal | body read (batch 054) |
| 0x700073c220 | 0x4e0 | 4 | uses "Error: Unable to remove player when trying to promote him to CP." | string in the body |
| 0x700073c700 | 0xb04 | 6 | uses "Error: Unable to remove player when trying to bench him from CP." | string in the body |

</details>
<details>
<summary>0x7000740000 – 0x700077ffff · 56 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000743840 | 0xbfc | 1 | uses "OPFILEFNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAP" | string in the body |
| 0x700074443c | 0xb4 | 2 | sets an attribute by index or logs a no-attribute error | body read (batch 054) |
| 0x70007444f0 | 0x214 | 1 | loads the player file via f_7000743840 then deserialises it | body read (batch 054) |
| 0x7000744d00 | 0xa4 | 2 | uses "cFranchiseLogic::InitPlayers looping over %d players " | string in the body |
| 0x70007467b0 | 0x280 | 5 | uses "6666" | string in the body |
| 0x7000747fe0 | 0x450 | 1 | uses "oooo" | string in the body |
| 0x700074894c | 0x518 | 1 | sorts entries with qsort then calls f_7000748e64 | body read (batch 055) |
| 0x70007490c0 | 0x948 | 1 | collects and sorts records with qsort, then walks them | body read (batch 055) |
| 0x7000749a08 | 0x134 | 1 | builds a 6-entry list, sorts it, calls f_7000748690 | body read (batch 055) |
| 0x7000749b3c | 0x134 | 1 | builds an 8-entry list, sorts it, calls f_7000748690 | body read (batch 055) |
| 0x700074a08c | 0xd28 | 1 | large sorted record builder calling f_7000767898 and f_700185bcf0 | body read (batch 055) |
| 0x700074b080 | 0x6d0 | 1 | sorts a list with qsort then walks it via f_700185bcf0 | body read (batch 055) |
| 0x700074d290 | 0x1910 | 1 | 1640-op memset-and-fill routine calling f_700074d178 | body read (batch 055) |
| 0x700074eba0 | 0xc44 | 1 | 801-op memset builder calling f_700184a540/f_7001849974 | body read (batch 055) |
| 0x700074f8a0 | 0x1910 | 1 | 1660-op builder storing pointers into array [x9+(x8<<3)] | body read (batch 055) |
| 0x7000753f10 | 0x238 | 6 | clears output pointer, memsets, then calls f_700074f8a0 | body read (batch 055) |
| 0x70007541d0 | 0x25c | 11 | memsets output then tail-calls f_700075442c after f_700074d290 | body read (batch 055) |
| 0x7000757380 | 0x290 | 6 | memsets 0xe00 bytes then initialises via f_700184e4bc | body read (batch 055) |
| 0x7000758a70 | 0x3e0 | 1 | memsets then reports duplicate assignment via f_7000720980 | body read (batch 055) |
| 0x7000759650 | 0x578 | 2 | uses "FEMALE_ROSTERS game option is enabled" | string in the body |
| 0x700075a960 | 0x80 | 1 | initialises 0x398-byte block and pointers +0x398/+0x3a0/+0x400 | body read (batch 055) |
| 0x700075d200 | 0x6d0 | 1 | tests sign bit of +0x398 then memsets and rebuilds | body read (batch 055) |
| 0x700075e514 | 0x48 | 3 | allocates object with operator new and stores at +0x7d8 | body read (batch 055) |
| 0x700075e55c | 0x30 | 3 | frees object at +0x7d8 and clears the pointer | body read (batch 055) |
| 0x700075e64c | 0x9b4 | 2 | uses "end_date_selected" | string in the body |
| 0x7000761320 | 0x62c | 1 | builds and sorts a table with qsort, calls f_700079ed40 | body read (batch 055) |
| 0x70007626c8 | 0x178 | 1 | computes power-based formula using pow and f_7000761d60 | body read (batch 056) |
| 0x7000763388 | 0x188 | 1 | guards x0 <= 0x1d, then sorts array with qsort | body read (batch 056) |
| 0x7000765360 | 0xf84 | 1 | uses "Home notable player was %s %s " | string in the body |
| 0x700076b434 | 0x388 | 1 | uses "%s: %d for %d" | string in the body |
| 0x700076b7bc | 0xc0 | 1 | uses "%s: %s IP, %d BB, %d K" | string in the body |
| 0x700076cd4c | 0xdc | 1 | copies string with strncpy, sets +0x40 zero and +0x44 = 6 | body read (batch 056) |
| 0x700076ce28 | 0x1c | 1 | zeroes 0x28 bytes at x0 then strncpy of 0x27 | body read (batch 056) |
| 0x700076ce44 | 0x1c | 1 | zeroes +0x8, +0x10, +0x28 then strncpy 0x13 bytes | body read (batch 057) |
| 0x70007700ec | 0xd4 | 0 | compares +0x4 ints then strcmp, zero when null | body read (batch 057) |
| 0x70007703f0 | 0x450 | 38 | uses "FILEFNAMJSON_XMLLODSLRIGLMAPUDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNA" | string in the body |
| 0x7000770900 | 0x190 | 6 | uses "Looping over all teams to find a player" | string in the body |
| 0x7000770a90 | 0x19c | 13 | builds array with f_7000771b10 then sorts with qsort | body read (batch 057) |
| 0x7000771890 | 0x168 | 3 | loads list at +0x6c0 and sorts it with qsort | body read (batch 057) |
| 0x7000771b10 | 0x544 | 20 | memsets a buffer, fills it, then qsorts | body read (batch 057) |
| 0x7000772250 | 0x2c0 | 1 | fills candidate list from f_700181c8f8 and qsorts | body read (batch 057) |
| 0x70007727f0 | 0x2d4 | 1 | guarded list build then qsort | body read (batch 057) |
| 0x7000772b00 | 0x260 | 5 | guards x0-0x1d then qsorts built table | body read (batch 057) |
| 0x7000772d60 | 0x324 | 1 | two loaders, builds table via f_7000771b10, qsorts | body read (batch 057) |
| 0x7000773800 | 0x2e0 | 1 | loads count at +0 then sorts list with qsort | body read (batch 057) |
| 0x7000773ae0 | 0x2c0 | 3 | qsorts 0x4368-byte table using f_7000def868 | body read (batch 057) |
| 0x7000774820 | 0x260 | 1 | memsets a record then fills it via five helpers | body read (batch 057) |
| 0x7000774c30 | 0x4b0 | 3 | memsets and allocates then calls f_70007750e0 | body read (batch 057) |
| 0x700077aa60 | 0x30 | 2 | opens via f_7001863710 then memsets via f_70018639e4 | body read (batch 057) |
| 0x700077aca0 | 0x70 | 0 | compares +0x8 values then strcmp, zero when null | body read (batch 057) |
| 0x700077ad10 | 0x230 | 7 | memsets, fills via f_7000771b10, then qsorts | body read (batch 057) |
| 0x700077b2f0 | 0xd0 | 4 | stores x8 into +0xd80 object then memsets 0x320 bytes | body read (batch 057) |
| 0x700077b3c0 | 0x2e0 | 15 | if non-null sorts records with qsort and five helpers | body read (batch 057) |
| 0x700077f200 | 0x268 | 1 | collects entries then qsorts with comparator f_700077ee6c | body read (batch 058) |
| 0x700077f468 | 0x14 | 1 | tail qsorts entries of size 0x18 using comparator at +0xd98 | body read (batch 058) |
| 0x700077f8dc | 0x424 | 1 | collects entries via f_700079b240 then qsorts them | body read (batch 058) |

</details>
<details>
<summary>0x7000780000 – 0x70007bffff · 60 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000781110 | 0x278 | 3 | builds array via f_700181ac54 then qsorts it | body read (batch 058) |
| 0x7000782750 | 0x224 | 2 | clears record then qsorts via f_7000782974 | body read (batch 058) |
| 0x70007852e4 | 0x6cc | 5 | builds a list in stack slots then qsorts it | body read (batch 058) |
| 0x70007882a0 | 0x274 | 1 | builds candidate array, qsorts it, calls f_700079ae2c | body read (batch 058) |
| 0x7000789970 | 0x1ef0 | 1 | uses "*** CPU Trade Logic for %s *** " | string in the body |
| 0x700078b860 | 0x3a8 | 1 | uses "User team (%s) randomly added to list of teams with matching players. " | string in the body |
| 0x700078bcf4 | 0x4c | 1 | formats two strings through f_7001844144 after null check | body read (batch 058) |
| 0x700078d6bc | 0x34 | 1 | clears record then calls CPU trade logic f_7000789970 | body read (batch 058) |
| 0x700079255c | 0x430 | 1 | uses "sKFF" | string in the body |
| 0x7000793538 | 0x38 | 1 | tail qsorts 0x12c entries of 0x68 bytes | body read (batch 058) |
| 0x7000795a10 | 0x1c20 | 1 | uses "Org Strategy: %d, Non-RivalStrategy: %d, Pct Modifier: %s " | string in the body |
| 0x700079cf60 | 0xc40 | 1 | uses "UDTA_MIDBVHPBVHRLAYRFSCNMETAMESHMTRLCMAPNAMEGCVTGCINGCRVGCSTGCXCGCDBLS" | string in the body |
| 0x70007a1a5c | 0x14 | 5 | calls nlohmann JSON f_70007a1a70 then tail-calls f_70007a2420 | body read (batch 059) |
| 0x70007a1a70 | 0x9b0 | 6 | nlohmann JSON code | strings name the library |
| 0x70007a2420 | 0x9cc | 1 | nlohmann JSON code | strings name the library |
| 0x70007a2e24 | 0xf8 | 4 | reads JSON-backed field at +0xe70, returns it when positive | body read (batch 059) |
| 0x70007a2f1c | 0x114 | 8 | returns LD16[field+0x1c] from the JSON object | body read (batch 059) |
| 0x70007a3330 | 0x328 | 3 | builds the uniform JSON structure via f_70007a1a70 | body read (batch 059) |
| 0x70007a3658 | 0x110 | 5 | calls nlohmann JSON f_70007a1a70 then returns 0 | body read (batch 059) |
| 0x70007a381c | 0x74 | 2 | fetches a JSON field then tail-calls f_70007a3890 | body read (batch 059) |
| 0x70007a3cd0 | 0xdc | 1 | copies and compares helmet decal name strings | body read (batch 059) |
| 0x70007a3dac | 0x744 | 1 | uses "helmetDecal3D" | string in the body |
| 0x70007a44f0 | 0x450 | 2 | uses "dayOfWeekMask" | string in the body |
| 0x70007a4940 | 0x170 | 4 | reads a JSON value via f_7000013788 then frees it | body read (batch 059) |
| 0x70007a4ab0 | 0x11c | 2 | copies name vector with strcpy and reallocates via f_700055b040 | body read (batch 059) |
| 0x70007a4bcc | 0x14 | 1 | uses "vector" | string in the body |
| 0x70007a77a0 | 0x350 | 14 | uses "ERROR: Unable to remove player from team when attempting to place him " | string in the body |
| 0x70007a80f4 | 0xec | 1 | uses "ERROR: Unable to remove player from team when attempting to withdraw w" | string in the body |
| 0x70007a8fa0 | 0x1c4 | 2 | computes a sinf-based angle then calls f_70018c1360 | body read (batch 059) |
| 0x70007abd0c | 0x4e4 | 3 | uses "LogoAll" | string in the body |
| 0x70007ac374 | 0x5c | 1 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac554 | 0xf8 | 4 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac64c | 0x9c | 3 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac6e8 | 0xd0 | 2 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac7b8 | 0x74 | 1 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac82c | 0x88 | 1 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac8b4 | 0xd0 | 1 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ac984 | 0xa8 | 1 | uses "CUSTOMTD_%d_%d" | string in the body |
| 0x70007ad984 | 0x6c | 2 | walks the colour list, warning on an invalid MLB colour index | body read (batch 059) |
| 0x70007ad9f0 | 0x154 | 1 | uses "WARNING: Invalid MLB Color index. Color not set." | string in the body |
| 0x70007adb74 | 0xc0 | 14 | uses "WARNING: Invalid MLB Color league. Color not retrieved." | string in the body |
| 0x70007adc34 | 0x44 | 1 | uses "WARNING: Attempting to set a team color with an invalid index: %d " | string in the body |
| 0x70007adc78 | 0x6c | 3 | uses "WARNING: Attempting to get a team color with an invalid index: %d " | string in the body |
| 0x70007adce4 | 0x1a0 | 6 | uses "Trying to set uniform color on a non uniform attribute!!" | string in the body |
| 0x70007af740 | 0x468 | 0 | uses "game_options" | string in the body |
| 0x70007afbf0 | 0x18 | 0 | forwards to the FEMALE_ROSTERS option query f_7000759650 | body read (batch 060) |
| 0x70007b0368 | 0x38 | 0 | when f_700075aaac true, calls end_date_selected handler f_700075e64c | body read (batch 060) |
| 0x70007b15b0 | 0x2c | 3 | six-call franchise init ending in tail f_7000744d00 (InitPlayers) | body read (batch 060) |
| 0x70007b15dc | 0x44 | 2 | franchise reset sequence ending in tail f_70007b02a0 | body read (batch 060) |
| 0x70007b1ba8 | 0x208 | 1 | uses "Retiring %s %s db index = %d " | string in the body |
| 0x70007b1db0 | 0x580 | 2 | uses "Retired player: %s %s " | string in the body |
| 0x70007b3668 | 0x18 | 0 | forwards to error reporter f_7000707ad0 (player not found) | body read (batch 060) |
| 0x70007b3680 | 0x150 | 0 | uses "First arbitration date is %d and current year + 1 is %d " | string in the body |
| 0x70007b3b20 | 0x33c | 0 | uses "Error adding Rule 5 draft pick to his new organization!" | string in the body |
| 0x70007b3f6c | 0x18 | 0 | forwards to f_700071fad0 with its string table | body read (batch 060) |
| 0x70007b9b7c | 0x18 | 0 | forwards to f_7000765360 logging home notable player | body read (batch 060) |
| 0x70007ba1b0 | 0x340 | 3 | builds INV_ANON string list at +0x730 using strlen | body read (batch 060) |
| 0x70007ba4f0 | 0x238 | 1 | parses upper-case numeric strings with snprintf, toupper, atof | body read (batch 060) |
| 0x70007beee0 | 0x4c0 | 1 | clears struct via f_70007be284 then strncpy a name | body read (batch 061) |
| 0x70007bfaa0 | 0x110 | 1 | type-0xd handler formatting %s (%s) via f_70006fa860 | body read (batch 061) |

</details>
<details>
<summary>0x70007c0000 – 0x70007fffff · 95 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70007c0d90 | 0x100 | 0 | uses "EventEndOfSeason::UpdateROYServiceTimes Looping over %d players " | string in the body |
| 0x70007c2180 | 0x10 | 0 | uses "cEventExitGameModeClient" | string in the body |
| 0x70007c22a0 | 0x130 | 0 | writes AmateurProgression_%d.txt via f_7000652a90 | body read (batch 061) |
| 0x70007c2490 | 0x130 | 0 | calls pow then scales values | body read (batch 061) |
| 0x70007c2700 | 0x294 | 0 | uses "UpdateContracts looping over %d players " | string in the body |
| 0x70007c2af0 | 0x188 | 0 | memsets 0xd070 bytes then qsorts the table | body read (batch 061) |
| 0x70007c2c90 | 0x40 | 0 | formats %d.%dM via f_70006fb50c after query | body read (batch 061) |
| 0x70007c3544 | 0x250 | 0 | logs *** 2-way Player *** via f_700066a5c0 | body read (batch 061) |
| 0x70007c3934 | 0xec | 0 | uses "replaced with: %s %s " | string in the body |
| 0x70007c477c | 0x50 | 1 | allocates with operator new then copies [x19+0xa30] | body read (batch 061) |
| 0x70007c4804 | 0x70 | 0 | RTTS player-data init: memset and Initializing RttsPlayerData log | body read (batch 061) |
| 0x70007c6fd0 | 0x50 | 1 | allocates with operator new then copies [x19+0xa38] | body read (batch 061) |
| 0x70007c84e8 | 0x18c | 3 | lazy singleton init with __cxa_guard acquire/release | body read (batch 061) |
| 0x70007c8674 | 0xec | 2 | thread-safe lazy construction of object at +0xc80 | body read (batch 061) |
| 0x70007cb284 | 0x2c40 | 1 | huge team-colour setter warning on invalid assignment | body read (batch 061) |
| 0x70007cdec4 | 0x5c | 1 | allocates then tail-calls f_70005e6830 for object at +0xac0 | body read (batch 061) |
| 0x70007ce014 | 0x4c | 1 | tears down object at +0xac0 via f_70005e69d0 and free | body read (batch 061) |
| 0x70007ce760 | 0x720 | 2 | uses "D_PLYR_CONTRACT" | string in the body |
| 0x70007cee90 | 0x40 | 1 | uses "PARTNERSHIPS" | string in the body |
| 0x70007ceed0 | 0x254 | 1 | tree routine calling f_7000df1d30 and puts | body read (batch 061) |
| 0x70007cf1d0 | 0x130 | 1 | uses "YEAR_START_RATE" | string in the body |
| 0x70007cf300 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x70007cf640 | 0x30 | 0 | destructor: calls f_70007cf63c then frees object | body read (batch 061) |
| 0x70007cf670 | 0x2d0 | 1 | uses "D_GM_EXPECTATION" | string in the body |
| 0x70007cfae0 | 0x80 | 1 | uses "COMPLETED_GOAL" | string in the body |
| 0x70007cfb60 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x70007cfe20 | 0x70 | 1 | uses "EXPECTATION_RES" | string in the body |
| 0x70007cfe90 | 0x1c0 | 1 | uses "s9Amp" | string in the body |
| 0x70007d0870 | 0xf0 | 1 | logs ERROR over-assignment message via f_7000720980 | body read (batch 061) |
| 0x70007d0a50 | 0xb4 | 0 | when setting 0x14 is 4 handles budget_remaining field | body read (batch 061) |
| 0x70007d1bc0 | 0x1cf8 | 0 | uses "up/EndPopup or BeginMenu/EndMenu Mismatch!"" | string in the body |
| 0x70007d3bb8 | 0x1f8 | 0 | handles INV_ANON inventory object at +0x730 | body read (batch 061) |
| 0x70007d4150 | 0x98 | 0 | formats hex digits via f_7001538a18, reads table +0x350 | body read (batch 062) |
| 0x70007d4c8c | 0xc | 6 | uses "UIScreen" | string in the body |
| 0x70007d4c98 | 0xc | 6 | uses "UITemplate" | string in the body |
| 0x70007d5310 | 0x3c | 0 | uses "UITemplate" | string in the body |
| 0x70007d6fec | 0xac | 3 | lazily initialises a static guard then per-type value | body read (batch 062) |
| 0x70007d71a8 | 0x9c | 2 | lazily initialises a static guard then per-type value | body read (batch 062) |
| 0x70007d7564 | 0x60 | 1 | calls cosf on member float when type bits are 0x200 | body read (batch 062) |
| 0x70007d75c4 | 0xd8 | 1 | computes angle with atan2f then sinf and cosf | body read (batch 062) |
| 0x70007d769c | 0x60 | 1 | calls sinf on member float when type bits are 0x200 | body read (batch 062) |
| 0x70007d76fc | 0xd8 | 1 | computes angle with atan2f then sinf and cosf | body read (batch 062) |
| 0x70007daaf0 | 0x30 | 0 | deleting destructor: calls f_70007daa74 then frees | body read (batch 063) |
| 0x70007dad20 | 0xa14 | 1 | uses "SEMIDRKGRY" | string in the body |
| 0x70007db7b0 | 0x44 | 1 | folds a string to a lowercase hash via tolower | body read (batch 063) |
| 0x70007dc550 | 0x110 | 3 | compares a string key with memcmp over its bytes | body read (batch 063) |
| 0x70007dc660 | 0x184 | 1 | key compare by memcmp then insert via f_70007dc7e4 | body read (batch 063) |
| 0x70007dc7e4 | 0xfc | 1 | shifts string bytes with memmove, then f_70007dc8e0 basic_string | body read (batch 063) |
| 0x70007dc8e0 | 0x20 | 14 | uses "basic_string" | string in the body |
| 0x70007dd1e8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x70007dd7fc | 0x144 | 2 | allocates a 0x98-byte object with operator new and initialises | body read (batch 063) |
| 0x70007ddba4 | 0x24 | 0 | deleting destructor: f_70007dd940 then frees | body read (batch 063) |
| 0x70007ddbc8 | 0x28 | 0 | deleting destructor for subobject at -0x20 | body read (batch 063) |
| 0x70007df734 | 0x24 | 0 | deleting destructor: f_70007e10f0 then frees | body read (batch 063) |
| 0x70007dff10 | 0x404 | 1 | walks the tree comparing strings with memcmp | body read (batch 064) |
| 0x70007e0314 | 0xec | 1 | stores a memmove-copied string key, throwing on overflow | body read (batch 064) |
| 0x70007e05e4 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70007e0880 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70007e0978 | 0x24 | 0 | destructor: calls f_70007e08c0 then frees the object | body read (batch 064) |
| 0x70007e0fe4 | 0x10c | 11 | resets the node and copies a string in | body read (batch 064) |
| 0x70007e125c | 0x24 | 0 | destructor: calls f_70007e10f0 then frees the object | body read (batch 064) |
| 0x70007e1620 | 0x170 | 3 | lowercases a string and compares it with stored keys | body read (batch 064) |
| 0x70007e1790 | 0x3a4 | 2 | walks the tree comparing keys case-insensitively | body read (batch 064) |
| 0x70007e1b34 | 0x1a0 | 3 | compares string keys then inserts via f_70007e32d0 | body read (batch 064) |
| 0x70007e1cd4 | 0x10c | 4 | allocates strlen+0x10 bytes and builds the key string | body read (batch 064) |
| 0x70007e1de0 | 0x100 | 1 | lowercases the key then calls f_70007e1b34 | body read (batch 064) |
| 0x70007e1fe8 | 0x1e8 | 1 | inserts a string entry and grows the table via f_70007e21d0 | body read (batch 064) |
| 0x70007e2550 | 0x1e0 | 7 | updates the entry from f_70007e21d0 with a copied string | body read (batch 064) |
| 0x70007e32d0 | 0x170 | 11 | assigns a string key with memmove and a length check | body read (batch 064) |
| 0x70007e3830 | 0x6c0 | 3 | uses "content" | string in the body |
| 0x70007e3ef0 | 0xd0 | 1 | validates a non-empty string and compares its length | body read (batch 064) |
| 0x70007e40b0 | 0x4d0 | 1 | compares records by the 32-bit field at +0x1c | body read (batch 064) |
| 0x70007e4740 | 0x1d4 | 8 | parses a key string with strchr, strncpy and atoi | body read (batch 064) |
| 0x70007e4970 | 0x128 | 35 | formats the key with vsprintf then parses via f_70007e4740 | body read (batch 064) |
| 0x70007e4a98 | 0xfc | 74 | formats a key with vsprintf and parses it with atoi | body read (batch 064) |
| 0x70007e4b94 | 0xfc | 20 | formats a key with vsprintf and parses it with atoi | body read (batch 064) |
| 0x70007e4c90 | 0x108 | 2 | formats a key with vsprintf and parses it with atof | body read (batch 064) |
| 0x70007e4d98 | 0x2f8 | 1 | formats and appends a named entry to the string buffer | body read (batch 064) |
| 0x70007e5188 | 0xf0 | 12 | formats a key with vsprintf then parses via f_70007e4740 | body read (batch 064) |
| 0x70007e5688 | 0xfc | 5 | formats and parses an integer key | body read (batch 064) |
| 0x70007e5784 | 0x10c | 1 | formats and parses a float key with atof | body read (batch 064) |
| 0x70007e5be0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70007e5e00 | 0x4c | 0 | uses "str_len" | string in the body |
| 0x70007e5e4c | 0x124 | 1 | inserts a string entry, memmove then f_70007db7f4 | body read (batch 064) |
| 0x70007e6058 | 0xe0 | 1 | appends a string and stores the new length at +0x30 | body read (batch 064) |
| 0x70007e6138 | 0xe8 | 1 | appends a string and stores the 32-bit length at +0x30 | body read (batch 064) |
| 0x70007eb3cc | 0x14 | 2 | uses "vector" | string in the body |
| 0x70007ee6e0 | 0x20 | 3 | uses "vector" | string in the body |
| 0x70007ee9e0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70007eeda0 | 0xbc | 1 | uses "ORIENTATION" | string in the body |
| 0x70007f0f7c | 0x2dc | 1 | computes a distance between two records with sqrtf | body read (batch 064) |
| 0x70007f4940 | 0x1ec | 1 | uses "CURRENT_TEMPLATE_INDEX_NZ" | string in the body |
| 0x70007fba8c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70007fbd14 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70007fcc40 | 0x448 | 1 | uses "CURRENT_ROW_TEMPLATE_INSTANCE_NZ" | string in the body |

</details>
<details>
<summary>0x7000800000 – 0x700083ffff · 32 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000806160 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000806174 | 0x1c | 4 | uses "vector" | string in the body |
| 0x700080d214 | 0xec | 1 | uses "UIDropShadowBlurColumn" | string in the body |
| 0x700080e398 | 0x4f0 | 1 | creates a temporary blur render target via f_70008102dc | body read (batch 065) |
| 0x700080f6ac | 0x1b0 | 1 | uses "UIOffscreenRT_%d_%d" | string in the body |
| 0x700080f89c | 0x4a8 | 1 | uses "uiElementEffect::s_pEffectCamera" | string in the body |
| 0x700080ffa8 | 0x114 | 1 | builds offscreen render target through f_700080f6ac | body read (batch 066) |
| 0x70008102dc | 0x75c | 1 | uses "UITempBlurRT_%d_%d" | string in the body |
| 0x7000810eec | 0x38 | 0 | frees the pointer at +0x8 when it is non-zero | body read (batch 066) |
| 0x7000810f24 | 0xd4 | 1 | uses "UIEffectSpriteRT" | string in the body |
| 0x7000810ff8 | 0xbc | 1 | reads flag byte +0x3b, binds texture via f_70008a2370 | body read (batch 066) |
| 0x7000811248 | 0x4d4 | 1 | uses "UIColorDodge" | string in the body |
| 0x700081171c | 0x514 | 1 | uses "UIGlowBlurColumn" | string in the body |
| 0x7000811c30 | 0x4b4 | 1 | uses "Camera" | string in the body |
| 0x70008121c0 | 0x70 | 1 | uses "NUM_DATAPOINTS" | string in the body |
| 0x7000812230 | 0x3c0 | 1 | large texture-bind build using f_70008a2370 and f_7000875370 | body read (batch 066) |
| 0x7000816170 | 0xdc0 | 1 | 3520-byte layout pass that rotates using cosf | body read (batch 066) |
| 0x7000817f38 | 0xd8 | 30 | shared 30-caller texture setter using f_70008a2370 | body read (batch 066) |
| 0x7000818c48 | 0x80 | 1 | zeroes 0xa80 bytes at +0xb78 and links +0xb80 | body read (batch 066) |
| 0x700081a9b0 | 0x2c8 | 1 | uses "CURRENT_INDEX_NZ" | string in the body |
| 0x70008227b4 | 0x6c | 1 | logs the element mask then calls f_700081cae0 | body read (batch 066) |
| 0x7000822820 | 0x770 | 2 | uses "uiElementDataHorizontalList Mask 0x%lx" | string in the body |
| 0x7000828f24 | 0x14 | 5 | uses "vector" | string in the body |
| 0x700082a528 | 0x128 | 1 | computes a distance with sqrtf when flag words differ | body read (batch 066) |
| 0x700082a85c | 0x80 | 1 | zeroes 0xa80 bytes at +0xba0 and links +0xba8 | body read (batch 066) |
| 0x700082c590 | 0x2c8 | 1 | uses "CURRENT_INDEX_NZ" | string in the body |
| 0x7000834484 | 0x6c | 1 | applies uiElementDataList mask and dispatches to f_70008a1820 | body read (batch 067) |
| 0x70008344f0 | 0x7a0 | 2 | uses "uiElementDataList Mask 0x%lx" | string in the body |
| 0x700083ac94 | 0x148 | 1 | gets texture via f_70008a2370 when bit0 of +0x41 set | body read (batch 067) |
| 0x700083b710 | 0x1f8 | 1 | sorts entries with qsort then calls f_700083c380 and f_700083c920 | body read (batch 067) |
| 0x700083d904 | 0x110 | 4 | reads texture via f_70008a2370 when x3 bit0 set | body read (batch 067) |
| 0x700083f450 | 0x98 | 1 | uses "CAN_SCROLL_RIGHT" | string in the body |

</details>
<details>
<summary>0x7000840000 – 0x700087ffff · 29 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70008420a0 | 0xf4 | 1 | uses "MIN_STR" | string in the body |
| 0x7000844918 | 0x2c | 1 | formats a float with the %.1f callee f_7000844968 | body read (batch 067) |
| 0x7000844944 | 0x24 | 1 | forwards stack argument to the %.1f formatter f_7000844968 | body read (batch 067) |
| 0x7000844968 | 0x2a8 | 2 | uses "%.1f" | string in the body |
| 0x7000844c20 | 0x58 | 1 | uses "VALUE_STR" | string in the body |
| 0x7000845834 | 0x2c | 1 | formats a float via the %.1f callee f_7000845884 | body read (batch 067) |
| 0x7000845860 | 0x24 | 2 | forwards to the %.1f formatter f_7000845884 | body read (batch 067) |
| 0x7000845884 | 0x158 | 2 | uses "%.1f" | string in the body |
| 0x7000845a80 | 0x148 | 4 | reads texture entry via f_70008a2370 gated on +0x49 flags | body read (batch 067) |
| 0x7000846a40 | 0x148 | 1 | reads texture entry via f_70008a2370 gated on +0x10 flags | body read (batch 067) |
| 0x70008487c4 | 0x1a0 | 1 | updates text lighting params via f_70008aabe0 | body read (batch 067) |
| 0x70008498a0 | 0x80 | 1 | uses "ACTIVE_TAB_TEXT" | string in the body |
| 0x700084b164 | 0x80 | 1 | zeros a 0x1800-byte buffer at +0xc00 with memset | body read (batch 067) |
| 0x700084d070 | 0x400 | 1 | uses "CURRENT_INDEX_NZ" | string in the body |
| 0x700085cb60 | 0x9a0 | 2 | uses "uiElementDataTable Mask 0x%lx" | string in the body |
| 0x7000869090 | 0x40 | 1 | uses "ELEMENT" | string in the body |
| 0x7000869330 | 0x15c | 4 | parses equipment attribute text, calls f_7000874130 | body read (batch 068) |
| 0x700086a644 | 0x1a8 | 1 | handles NEW_UILightingPararms callback via f_70008b22d0 | body read (batch 068) |
| 0x700086ba90 | 0xb8 | 1 | uses "CAN_SCROLL_RIGHT" | string in the body |
| 0x700086f8f0 | 0x41c | 1 | uses "uiElementDataTextBox Mask 0x%lx" | string in the body |
| 0x7000870998 | 0xf8 | 1 | uses "Enter Text" | string in the body |
| 0x700087121c | 0x80 | 3 | copies a text string with strncpy into +0x8c buffer | body read (batch 068) |
| 0x70008747c0 | 0x170 | 7 | uses "%s.lang_%s" | string in the body |
| 0x7000874a08 | 0x38 | 4 | frees the buffer at +0x0 and nulls the pointer | body read (batch 069) |
| 0x7000874db0 | 0x58c | 1 | normalises a name in place with toupper, strlen and memmove | body read (batch 069) |
| 0x700087550c | 0x14 | 1 | uses "basic_string" | string in the body |
| 0x7000875520 | 0x20 | 2 | uses "basic_string" | string in the body |
| 0x7000875588 | 0x38 | 2 | allocates a 1000-entry 0x3e80-byte array and zeroes the count | body read (batch 069) |
| 0x700087c0d0 | 0x974 | 1 | computes a transform with powf, sinf, cosf, sqrtf, exp2f | body read (batch 069) |

</details>
<details>
<summary>0x7000880000 – 0x70008bffff · 176 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000880104 | 0xa4 | 1 | copies a name with strncpy into a node and reinserts it | body read (batch 069) |
| 0x70008844b0 | 0x2dc | 1 | uses "<VALUE>" | string in the body |
| 0x7000886ca0 | 0x70 | 1 | creates the +0x7b0 object with operator new when absent | body read (batch 070) |
| 0x7000886d40 | 0x100 | 1 | uses "$(PLATFORM)\UI\ART\ActionShots\ActionGeneric" | string in the body |
| 0x7000886e40 | 0xa4 | 2 | uses "$(PLATFORM)\UI\ART\ActionShots\ActionGeneric" | string in the body |
| 0x7000887f68 | 0x418 | 6 | evaluates a power curve with powf and stores the float | body read (batch 070) |
| 0x70008884ec | 0x38 | 1 | uses "GameColors" | string in the body |
| 0x7000888524 | 0x1f0 | 1 | uses "GameColors" | string in the body |
| 0x70008889d0 | 0x40 | 8 | uses "UI Engine Mem Pool" | string in the body |
| 0x7000888ad0 | 0xd0 | 3 | uses "kUIEventEnter%d" | string in the body |
| 0x7000888bc0 | 0xc8 | 1 | uses "ALT_SELECTION_STR" | string in the body |
| 0x7000888cb4 | 0x21c | 0 | uses "^b2^ %s" | string in the body |
| 0x7000888ed0 | 0x84 | 1 | formats a message with vsnprintf and clears byte +0x43 | body read (batch 070) |
| 0x7000888fa8 | 0x74 | 0 | uses "SelectionBoxTable" | string in the body |
| 0x7000889060 | 0x68 | 0 | uses "SelBoxComplete" | string in the body |
| 0x7000889190 | 0x1f8 | 0 | uses "SelBoxComplete" | string in the body |
| 0x7000889388 | 0x58 | 11 | zeroes the 0x790-byte region and clears +0x798 through +0x7a8 | body read (batch 070) |
| 0x70008893e0 | 0x240 | 2 | copies a string into the +0x790 buffer and stores length +0x7b4 | body read (batch 070) |
| 0x7000889620 | 0x168 | 7 | copies the string at +0x68 into the widget buffer, then f_70008893e0 | body read (batch 070) |
| 0x7000889788 | 0x20 | 1 | zeroes 0x40 bytes then copies x1 into the buffer with strncpy | body read (batch 070) |
| 0x70008897a8 | 0x8c | 2 | copies 0x40 bytes into the buffer and sets the +0x7b0 header | body read (batch 070) |
| 0x7000889868 | 0x5c | 2 | replaces the entry at +0xce8, allocating with operator new | body read (batch 070) |
| 0x70008898e8 | 0x5c | 2 | releases the object at +0x9d8, decrementing its +0x8 count | body read (batch 070) |
| 0x7000889944 | 0x2c | 1 | initialises a 0x7e84-byte object with memset | body read (batch 070) |
| 0x7000889a00 | 0x60 | 19 | advances the +0x7e90 ring index and zeroes 0x7d8 bytes | body read (batch 070) |
| 0x7000889a60 | 0x128 | 9 | copies ring slots at +0x7e90 and keeps their count | body read (batch 070) |
| 0x7000889bbc | 0x5c | 10 | clears the +0x7e91 key with memset | body read (batch 070) |
| 0x7000889c18 | 0xb8 | 11 | copies the +0x7e90 record and forwards to f_70018b7cf0 and f_70018b8590 | body read (batch 070) |
| 0x7000889cd0 | 0x20 | 1 | uses "UI_DOWNLOAD" | string in the body |
| 0x7000889e9c | 0xb0 | 3 | zeroes the +0x4200 stat block and stores x1 at +0x4200 | body read (batch 070) |
| 0x7000889f4c | 0x148 | 69 | copies the +0x4200 through +0x4298 stat fields from x1 | body read (batch 070) |
| 0x700088a1e4 | 0x14 | 3 | clears the 0x4200-byte table and the count byte at +0x42a1 | body read (batch 070) |
| 0x700088a310 | 0xd8 | 1 | copies the 0x100-byte record at +0x200 selected by x1 | body read (batch 070) |
| 0x700088c0c8 | 0x5c | 2 | recursively frees the binary tree at x1 | body read (batch 070) |
| 0x700088c124 | 0x1c | 4 | uses "vector" | string in the body |
| 0x700088e540 | 0x60 | 0 | uses "uiExecutor" | string in the body |
| 0x700088e5a0 | 0x28 | 19 | uses "$(PLATFORM)" | string in the body |
| 0x700088e5c8 | 0x5c | 14 | uses "$(PLATFORM)" | string in the body |
| 0x700088e624 | 0x8c | 17 | uses "$(PLATFORM)" | string in the body |
| 0x700088e8c0 | 0x960 | 2 | uses "ontrol character U+0015 (NAK) must be escaped to \u0015" | string in the body |
| 0x700088fe28 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000890a10 | 0x168 | 3 | uses "ui\art\textures\LogoNormalMap" | string in the body |
| 0x7000890b78 | 0x13c | 1 | uses "ui\art\textures\ChalkLogos" | string in the body |
| 0x7000890cb4 | 0x430 | 1 | uses ".$(EXT_TEX)" | string in the body |
| 0x70008910e4 | 0x368 | 1 | uses "ArenaUniforms\HOME\LogoNormalMap" | string in the body |
| 0x700089164c | 0xb4 | 2 | uses "ui\art\textures\LogoNormalMap" | string in the body |
| 0x7000891700 | 0x200 | 1 | uses ".$(EXT_TEX)" | string in the body |
| 0x7000891904 | 0xb0 | 15 | looks up a CUSTOMTD_%d_%d custom-team asset, then calls f_70008919b4 | body read (batch 071) |
| 0x7000891d80 | 0x15c | 1 | formats the CUSTOMTD key and looks up custom-team data | body read (batch 071) |
| 0x7000891f20 | 0x2e4 | 1 | uses ".$(EXT_TEX)" | string in the body |
| 0x7000892ae0 | 0x3b4 | 11 | uses "CROSS\Movies\%s.%s" | string in the body |
| 0x7000892e94 | 0x2fc | 1 | replaces a byte buffer with free/operator new[]/memset and logs a time range | body read (batch 071) |
| 0x7000893978 | 0x18 | 0 | uses "uiUtilsPoolClient" | string in the body |
| 0x7000893990 | 0x49c | 1 | uses "%u:%u:%u,%u --> %u:%u:%u,%u" | string in the body |
| 0x7000893e2c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008949ac | 0x50 | 1 | clears global +0xde0 and calls the NetworkBranding texture loader | body read (batch 071) |
| 0x70008949fc | 0x154 | 1 | uses "ui\art\textures\NetworkBranding_" | string in the body |
| 0x7000894cc0 | 0x98 | 1 | uses "IS_MARKETPLACE_SELL" | string in the body |
| 0x7000894d84 | 0x21c | 0 | uses "is_marketplace_sell" | string in the body |
| 0x70008953c0 | 0x100 | 8 | builds a New Message notification and appends it to the queue | body read (batch 071) |
| 0x700089c9e0 | 0x524 | 5 | uses "uiEngine: Entering screen: [%s->%s (%d)] " | string in the body |
| 0x700089e150 | 0x338 | 3 | lock, builds UI record and posts kUIEventEnter event | body read (batch 072) |
| 0x700089fb40 | 0x1b0 | 1 | lock, finds entry by name using strcasecmp | body read (batch 072) |
| 0x700089fcf0 | 0xcc | 2 | lock, compares names with strcasecmp, returns match | body read (batch 072) |
| 0x700089fe60 | 0x128 | 1 | lock, finds named entry with strcasecmp, copies string | body read (batch 072) |
| 0x70008a1590 | 0x1b0 | 18 | lock, memcpy element into container then rebalances | body read (batch 072) |
| 0x70008a1e40 | 0x100 | 1 | copies name string with strlen and memcpy into +0x90 map | body read (batch 072) |
| 0x70008a2370 | 0x6c | 11 | uses "Texture" | string in the body |
| 0x70008a2584 | 0xb4 | 4 | memcpy element into container, then calls f_7000896c90 | body read (batch 072) |
| 0x70008a2710 | 0x200 | 1 | lock, builds record from string arg and stores element | body read (batch 072) |
| 0x70008a2c00 | 0x20 | 2 | uses "vector" | string in the body |
| 0x70008a42d0 | 0x70 | 2 | recursively frees tree nodes with free | body read (batch 072) |
| 0x70008a464c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008a4660 | 0xb0 | 4 | finds list tail at +0x8 and frees nodes | body read (batch 072) |
| 0x70008a5440 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70008a56e0 | 0xb0 | 1 | walks list at +0x8 and frees nodes recursively | body read (batch 072) |
| 0x70008a5790 | 0x1c0 | 2 | copies vector elements with memcpy, calls f_70008a5950 | body read (batch 072) |
| 0x70008a5950 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70008a5a80 | 0x110 | 1 | walks list at +0x8, frees each node | body read (batch 072) |
| 0x70008a5d38 | 0x18 | 3 | uses "vector" | string in the body |
| 0x70008a6580 | 0xb0 | 1 | walks list at +0x8, frees nodes then recursion | body read (batch 072) |
| 0x70008a682c | 0x140 | 16 | reads current thread and fills two-qword handle | body read (batch 072) |
| 0x70008a696c | 0x108 | 16 | stores 16 bytes into +0xe68 owner, tail f_7000573d04 | body read (batch 072) |
| 0x70008a6a74 | 0x1ac | 1 | builds thread record from +0xe20, calls f_7000573b00 | body read (batch 072) |
| 0x70008a6c20 | 0x1a8 | 1 | builds thread record from +0xe20, calls f_700089aa98 | body read (batch 072) |
| 0x70008a7850 | 0x5c | 2 | replaces singleton at +0xe70 with newly allocated object | body read (batch 072) |
| 0x70008a78d0 | 0x5c | 2 | releases singleton at +0xdd8 when refcount drops | body read (batch 072) |
| 0x70008a7998 | 0xec | 0 | uses "SelBoxComplete" | string in the body |
| 0x70008a8608 | 0xc | 0 | uses "UI_SEL_BOX" | string in the body |
| 0x70008a87ec | 0xc | 0 | uses "Selection Box 2" | string in the body |
| 0x70008a87f8 | 0xc | 0 | uses "SelectionBox2" | string in the body |
| 0x70008a8954 | 0x5c | 104 | lazy-initialises global at +0xeb8 under cxa guard | body read (batch 072) |
| 0x70008a89b0 | 0x5c | 2 | allocates and installs singleton at +0xec0 | body read (batch 072) |
| 0x70008a8a30 | 0x5c | 2 | releases singleton at +0xec8 when refcount drops | body read (batch 072) |
| 0x70008a8a8c | 0x1b4 | 0 | uses "SelectionBoxLayout" | string in the body |
| 0x70008a8c40 | 0x580 | 0 | uses "Warning Box" | string in the body |
| 0x70008a94fc | 0x2c | 0 | virtual copy: fields +0x7c0..+0x7d0 then memcpy | body read (batch 072) |
| 0x70008a9528 | 0xc | 0 | uses "UI_SUBMENU_SEL_BOX" | string in the body |
| 0x70008a9620 | 0xc | 0 | uses "SubMenu Selection Box 2" | string in the body |
| 0x70008a962c | 0xc | 0 | uses "SubMenuSelectionBox2" | string in the body |
| 0x70008a9774 | 0xcc | 3 | lock, clears +0x30/+0x40 and loads TeamBranding texture | body read (batch 072) |
| 0x70008a9840 | 0x160 | 1 | uses "ui\art\textures\TeamBranding_" | string in the body |
| 0x70008aa018 | 0x16c | 3 | lock, releases resources and clears byte flag +0xfa8 | body read (batch 072) |
| 0x70008aa370 | 0x590 | 3 | formats text with sprintf, memsets and lays out runs | body read (batch 072) |
| 0x70008aa900 | 0x130 | 7 | walks C string bytes, calls strlen, returns length | body read (batch 072) |
| 0x70008aabe0 | 0xd40 | 1 | uses "UITextHandler_UILightingPararms_CB" | string in the body |
| 0x70008ab9d0 | 0x1200 | 1 | glyph geometry pass using cosf, sinf and memcpy | body read (batch 072) |
| 0x70008acc70 | 0x540 | 4 | uses "[vvvvvvvvvvvvvvvvvvvvvvvvvv" | string in the body |
| 0x70008ad8c0 | 0x4d0 | 3 | converts UTF-8 string to codepoints via f_70008ad698 | body read (batch 072) |
| 0x70008add90 | 0xe0 | 1 | measures and converts UTF-8 string to wide characters | body read (batch 072) |
| 0x70008af7c0 | 0x2f0 | 1 | copies token text with memcpy and computes width | body read (batch 072) |
| 0x70008b010c | 0x2e8 | 1 | guarded lazy init copying object at +0xbf0 via f_70008b0694 | body read (batch 073) |
| 0x70008b0930 | 0xd0 | 7 | zeroes 32-byte struct, stores string pointer x1 and calls strlen | body read (batch 073) |
| 0x70008b0c80 | 0x1fc | 2 | builds or compares text using f_70013035b0 empty-string helper | body read (batch 073) |
| 0x70008b1270 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008b1310 | 0x818 | 6 | formats text with sprintf and memset, sets flag dword +0x8 | body read (batch 073) |
| 0x70008b22d0 | 0xd10 | 2 | uses "UITextHandler_NEW_UILightingPararms_CB" | string in the body |
| 0x70008b51e4 | 0x2e8 | 1 | guarded lazy init copying object at +0xbf0 via f_70008b0694 | body read (batch 073) |
| 0x70008b5530 | 0x8b0 | 5 | uses "QUIPMENT_ATTRIBUTE_VALUE" | string in the body |
| 0x70008b7590 | 0x310 | 1 | copies a string into field +0x10, checks +0x66 flag | body read (batch 073) |
| 0x70008b7f30 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008b7f44 | 0x14 | 2 | uses "basic_string" | string in the body |
| 0x70008b7f80 | 0x400 | 1 | uses "UI Clone Screen Mem pool" | string in the body |
| 0x70008b844c | 0x64 | 9 | frees pointer through UI Engine Mem Pool via f_700055afd0 | body read (batch 073) |
| 0x70008b84b0 | 0x64 | 725 | frees object through UI Engine Mem Pool singleton +0xf78 | body read (batch 073) |
| 0x70008b8514 | 0x1c | 6 | tails pool free f_700055b040 with arguments 0 and 1 | body read (batch 073) |
| 0x70008b8530 | 0x20 | 793 | tails UI Engine Mem Pool free f_700055b040 with 0, 1 | body read (batch 073) |
| 0x70008b85b0 | 0x6c | 2 | aligned allocation wrapper calling f_700055a820 with size x1 | body read (batch 073) |
| 0x70008b8628 | 0x48 | 1 | allocates via operator new and links node at +0x100 | body read (batch 073) |
| 0x70008b8670 | 0x3c | 1 | unlinks and frees the list head stored at +0x100 | body read (batch 073) |
| 0x70008b86ac | 0x11c | 2 | thread-scoped setup using nn::os::GetCurrentThread and timeout 0x270f | body read (batch 073) |
| 0x70008b87c8 | 0x150 | 92 | per-thread lock init using g_ThreadId and f_7000888a54 | body read (batch 073) |
| 0x70008b9590 | 0xe0 | 1 | uses "ui\art\textures\gradienteffect" | string in the body |
| 0x70008b9670 | 0xf0 | 1 | uses "osd_reflectivegrad" | string in the body |
| 0x70008b9b20 | 0x1d0 | 2 | builds heap string copy with strlen, operator new, memmove | body read (batch 073) |
| 0x70008ba570 | 0x70 | 1 | creates element for slot +0x140 with operator new, f_70008b8a24 | body read (batch 073) |
| 0x70008ba6c0 | 0x120 | 3 | keys map entry by string: strlen, operator new, memcpy, f_70008bab70 | body read (batch 073) |
| 0x70008ba7e0 | 0x250 | 3 | string-keyed lookup: allocates copy, memcmp, frees on miss | body read (batch 073) |
| 0x70008baa30 | 0xf0 | 1 | uses "map::at:  key not found" | string in the body |
| 0x70008bab20 | 0x50 | 1 | recursively frees tree children at +0x0 and +0x8, then node | body read (batch 073) |
| 0x70008bab70 | 0x1e0 | 1 | inserts string key into tree using memcmp and operator new | body read (batch 073) |
| 0x70008bad60 | 0x190 | 1 | uses "ui\art\textures\SpecialtyLogos" | string in the body |
| 0x70008baef0 | 0x60 | 1 | releases object at +0x158 via f_70012e7ed0 and free | body read (batch 073) |
| 0x70008bb040 | 0xd0 | 1 | copies chars with strncpy then trims whitespace using isspace | body read (batch 073) |
| 0x70008bc2a0 | 0x180 | 1 | allocates 0x9d0-byte object, zeroes +0x9c0 and +0x9c8 | body read (batch 073) |
| 0x70008bc600 | 0x30 | 1 | uses "UNKNOWN" | string in the body |
| 0x70008bc9c0 | 0x1e0 | 1 | uses "MIN_VALUE_NUM" | string in the body |
| 0x70008bcde8 | 0x648 | 5 | uses "display_values" | string in the body |
| 0x70008bde14 | 0x21c | 4 | formats %s%d%s string, allocating and moving bytes | body read (batch 073) |
| 0x70008be218 | 0x68 | 23 | uses "option index out of range " | string in the body |
| 0x70008be280 | 0xa0 | 36 | uses "named option '%s' could not be found " | string in the body |
| 0x70008be320 | 0xa0 | 9 | uses "named option '%s' could not be found " | string in the body |
| 0x70008be3c0 | 0x44 | 1 | uses "option index out of range " | string in the body |
| 0x70008be404 | 0x44 | 1 | uses "option index out of range " | string in the body |
| 0x70008be448 | 0x44 | 2 | uses "option index out of range " | string in the body |
| 0x70008be48c | 0x70 | 2 | uses "option index out of range " | string in the body |
| 0x70008be4fc | 0xa0 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008be59c | 0x98 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008be634 | 0xa4 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008be6d8 | 0x98 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008be770 | 0xa0 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008be810 | 0x9c | 4 | uses "named option '%s' could not be found " | string in the body |
| 0x70008be8ac | 0xf4 | 6 | looks up named option, warns via f_70008be9a0 when missing | body read (batch 073) |
| 0x70008be9a0 | 0x380 | 2 | uses "named option '%s' could not be found " | string in the body |
| 0x70008bed20 | 0x260 | 1 | removes option from vector, shifting entries with memmove | body read (batch 073) |
| 0x70008bf160 | 0x48 | 4 | uses "option index out of range " | string in the body |
| 0x70008bf1a8 | 0x48 | 1 | uses "option index out of range " | string in the body |
| 0x70008bf1f0 | 0x50 | 1 | uses "option index out of range " | string in the body |
| 0x70008bf240 | 0x70 | 9 | uses "option index out of range " | string in the body |
| 0x70008bf380 | 0x4c8 | 1 | parses dynamic option index with atoi, errors on out of range | body read (batch 073) |
| 0x70008bf848 | 0x98 | 1 | uses "dynamic option index is out of range " | string in the body |
| 0x70008bf968 | 0x18 | 4 | uses "vector" | string in the body |
| 0x70008bfc38 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70008bfc60 | 0x80 | 1 | uses "TOTAL_PAGES" | string in the body |
| 0x70008bfe70 | 0x134 | 2 | allocates 0x40 bytes, fills vector, deletes via f_70008bffa4 | body read (batch 073) |
| 0x70008bffb0 | 0x240 | 7 | string compare with memcmp against key from f_7001539890 | body read (batch 073) |

</details>
<details>
<summary>0x70008c0000 – 0x70008fffff · 234 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70008c01f0 | 0x200 | 6 | second memcmp-based key lookup over larger object | body read (batch 073) |
| 0x70008c03f0 | 0xf0 | 0 | vtable slot 3: memcmp comparison of list at +0x88 | body read (batch 073) |
| 0x70008c04e0 | 0xf0 | 0 | vtable slot 21: memcmp comparison of list at +0x88 | body read (batch 073) |
| 0x70008c05d0 | 0xec | 0 | vtable slot 22: memcmp compare, also loads dword +0x68 | body read (batch 073) |
| 0x70008c0954 | 0x48 | 0 | uses "EMPTY OPTIONS" | string in the body |
| 0x70008c099c | 0x3c | 0 | uses "EMPTY OPTIONS" | string in the body |
| 0x70008c0a18 | 0x90 | 0 | uses "EnumDynamicFocus" | string in the body |
| 0x70008c0bb4 | 0x1f0 | 0 | vtable slot 18: copies name with strncpy, returns ordering bool | body read (batch 073) |
| 0x70008c1064 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008c1078 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70008c13e0 | 0xb8 | 3 | compares short or long string representation with memcmp | body read (batch 073) |
| 0x70008c1498 | 0x88 | 5 | string lookup: strlen and memcmp, then f_70008c1520 | body read (batch 073) |
| 0x70008c1538 | 0x34 | 3 | constructs string at this+0x40 from strlen input, tails f_70000e38a8 | body read (batch 073) |
| 0x70008c1638 | 0x340 | 0 | uses "Invalid characters have been filtered out." | string in the body |
| 0x70008c1b50 | 0xec | 1 | uses "%s%d%s" | string in the body |
| 0x70008c1c3c | 0x44 | 2 | uses "%s%d%s" | string in the body |
| 0x70008c1c80 | 0xec | 1 | uses "%s%d%s" | string in the body |
| 0x70008c1e40 | 0x40 | 0 | vtable slot 3: atoi parse then stores +0x78 and +0x98 | body read (batch 073) |
| 0x70008c1e80 | 0x5c | 0 | uses "%s%d%s" | string in the body |
| 0x70008c1edc | 0x48 | 0 | uses "%s%d%s" | string in the body |
| 0x70008c1f24 | 0x8c | 0 | uses "%s%d%s" | string in the body |
| 0x70008c1fb0 | 0x1d0 | 0 | uses "%s%d%s" | string in the body |
| 0x70008c2180 | 0x1d0 | 0 | uses "%s%d%s" | string in the body |
| 0x70008c23c0 | 0xb0 | 1 | uses "MINUTES" | string in the body |
| 0x70008c2470 | 0x54 | 13 | zeroes 0x110 bytes at this+0x10 with memset | body read (batch 073) |
| 0x70008c2588 | 0x2c4 | 10 | uses "^c%d^%02ds %03dms" | string in the body |
| 0x70008c2914 | 0x5c | 2 | allocates and constructs object for slot +0x4e8 when empty | body read (batch 073) |
| 0x70008c29a8 | 0x28 | 5 | bool test on singleton +0xc98, with cleanup path freeing memory | body read (batch 073) |
| 0x70008c2d60 | 0xc | 2 | uses "ScreenFlow" | string in the body |
| 0x70008c2d90 | 0x14 | 0 | uses "ScreenFlow" | string in the body |
| 0x70008c2e50 | 0x30 | 0 | deleting destructor: f_70008c2dc0 then tail free | body read (batch 073) |
| 0x70008c3170 | 0xa0 | 1 | destroys container: f_70008c2f40 then free and f_7000899b60 | body read (batch 073) |
| 0x70008c3660 | 0xf8 | 1 | uses "NUM_INLINE_CHARS" | string in the body |
| 0x70008c3784 | 0x1dc | 0 | uses "^c%d^" | string in the body |
| 0x70008c39d8 | 0x5c | 2 | allocates 0x1078-byte object with operator new and constructs it | body read (batch 073) |
| 0x70008c3a78 | 0xd8 | 1 | compares names with strcmp then virtual-dispatches | body read (batch 073) |
| 0x70008c3b50 | 0x188 | 1 | uses "NSW_KEYBOARD_%dx%d" | string in the body |
| 0x70008c3e04 | 0x1f0 | 0 | parses option text with atoi and applies via f_7000aa617c | body read (batch 073) |
| 0x70008c422c | 0xa8 | 1 | index range guard then resolves via f_70018a38a0 | body read (batch 073) |
| 0x70008c42d4 | 0xb0 | 0 | same option-index guard variant calling f_70018a38a0 | body read (batch 073) |
| 0x70008c4384 | 0xdc | 0 | parses two-part option with atoi, range-guarded | body read (batch 073) |
| 0x70008c47a4 | 0xcc | 0 | atoi parse with different range-error path f_70008be448 | body read (batch 073) |
| 0x70008c49c8 | 0x98 | 0 | atoi parses and advances index via f_70008c0ae8 | body read (batch 073) |
| 0x70008c4c28 | 0x38 | 0 | uses "NOTIFICATION DISPLAYING " | string in the body |
| 0x70008c4c60 | 0xf0 | 0 | uses "NOTIFICATION PRESSED " | string in the body |
| 0x70008c4d50 | 0xe0 | 0 | uses "NOTIFICATION CLOSED " | string in the body |
| 0x70008c652c | 0x8c4 | 1 | uses "secondary_saturation" | string in the body |
| 0x70008c6df0 | 0x2988 | 3 | uses "uniform_favorite_colors" | string in the body |
| 0x70008c97e0 | 0x560 | 4 | uses "m_vFreePlayers.size() is now %zd " | string in the body |
| 0x70008c9d70 | 0x3c | 27 | uses "Arena Sub Mode Transitioning from [%u] to [%u] " | string in the body |
| 0x70008caac8 | 0x2f8 | 2 | uses "Uniform colour attribute out of bounds " | string in the body |
| 0x70008caeb0 | 0x2c8 | 2 | uses "Uniform colour attribute out of bounds " | string in the body |
| 0x70008cb178 | 0x1270 | 5 | sets uniform colour at +0x8a8, warns via f_70007adce4 | body read (batch 074) |
| 0x70008cc3e8 | 0x54 | 1 | uses "arena_team" | string in the body |
| 0x70008cc510 | 0x288 | 1 | rebuilds player table +0xcf8, logs team player count | body read (batch 074) |
| 0x70008cc798 | 0x198 | 2 | uses "BEFORE My Total Players on team:%u " | string in the body |
| 0x70008cc930 | 0x8a0 | 1 | uses "Found Created Player! " | string in the body |
| 0x70008cd1d0 | 0x7e0 | 1 | uses "Total Players on team at the start of madness:%d " | string in the body |
| 0x70008cd9b0 | 0xa00 | 1 | uses "Found Created Player! " | string in the body |
| 0x70008ce730 | 0x1b0 | 4 | uses "face_scan_guid" | string in the body |
| 0x70008ce8e0 | 0x580 | 2 | uses "player_attributes" | string in the body |
| 0x70008cee60 | 0x620 | 2 | uses "player_stats" | string in the body |
| 0x70008cf4d0 | 0x2f0 | 2 | uses "Invalid player found in lineup (lineup %d, pos %d) " | string in the body |
| 0x70008cfb6c | 0x378 | 2 | uses "DD_DefaultLogo.bin" | string in the body |
| 0x70008cfee4 | 0x74 | 2 | loads DD_DefaultLogo.bin when +0xc80 buffer empty | body read (batch 074) |
| 0x70008cff58 | 0x78 | 2 | copies default logo bytes with memcpy f_7001c1fba0 | body read (batch 074) |
| 0x70008d0178 | 0x114 | 1 | uses "%s%d/team.xml" | string in the body |
| 0x70008d028c | 0x114 | 4 | uses "%s%d/logo.bin" | string in the body |
| 0x70008d03a0 | 0x2890 | 3 | uses "secondary_brightness" | string in the body |
| 0x70008d2d90 | 0x5f0 | 1 | uses "appearance_names" | string in the body |
| 0x70008d3380 | 0x7f4 | 1 | uses "appearance_names" | string in the body |
| 0x70008d3b74 | 0x58 | 2 | queries LogoAll at +0x848 via f_70007abd0c | body read (batch 074) |
| 0x70008d3df0 | 0x174 | 1 | uses "secondary_saturation" | string in the body |
| 0x70008d4808 | 0x2a4 | 1 | uses "Championship Series" | string in the body |
| 0x70008d4aac | 0x2a4 | 1 | uses "Championship Series" | string in the body |
| 0x70008d4d90 | 0x90 | 2 | uses "home_uniform_id" | string in the body |
| 0x70008d4e20 | 0xaa0 | 1 | uses "checking if its time for %d On the team, area is %s " | string in the body |
| 0x70008d5910 | 0x374 | 1 | moves schedule entries with memmove and rebuilds tree | body read (batch 074) |
| 0x70008d5f10 | 0x200 | 1 | uses "home_team" | string in the body |
| 0x70008d6110 | 0x2f0 | 1 | uses "Param_Chan9FeedbackInvertPhase" | string in the body |
| 0x70008d6400 | 0x4c8 | 2 | uses "Param_Chan9FeedbackInvertPhase" | string in the body |
| 0x70008d68c8 | 0x100 | 2 | branches on +0x105c calling DiamondDynasty helper f_70009062fc | body read (batch 074) |
| 0x70008d69c8 | 0x454 | 1 | uses "New Orleans" | string in the body |
| 0x70008d6ef0 | 0x6d0 | 1 | uses "MiniSeasonGameEnter" | string in the body |
| 0x70008d75c0 | 0x720 | 1 | uses "Selected Team is empty. " | string in the body |
| 0x70008d7ce0 | 0x180 | 5 | erases vector range at +0x558 with memmove, calls f_70008d8c20 | body read (batch 074) |
| 0x70008d80b0 | 0x110 | 1 | guarded one-time init at +0xe48 with __cxa_guard_acquire | body read (batch 074) |
| 0x70008d8c0c | 0x14 | 3 | uses "vector" | string in the body |
| 0x70008d8c20 | 0x260 | 8 | erases elements at +0x560 with memmove and f_70000e3894 | body read (batch 074) |
| 0x70008d93a0 | 0x20 | 8 | uses "vector" | string in the body |
| 0x70008d93c0 | 0x14c | 5 | vector insert at +0x4c0 using memmove and f_70000e3894 | body read (batch 074) |
| 0x70008d950c | 0x14 | 6 | uses "vector" | string in the body |
| 0x70008d9578 | 0x18 | 1 | uses "vector" | string in the body |
| 0x70008d98b0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x70008d9a2c | 0x134 | 3 | inserts element with memmove, destroying old strings | body read (batch 074) |
| 0x70008d9b60 | 0x20 | 3 | uses "vector" | string in the body |
| 0x70008d9cfc | 0x144 | 5 | copies element into new buffer with memmove | body read (batch 074) |
| 0x70008d9e40 | 0x20 | 5 | uses "vector" | string in the body |
| 0x70008da1ec | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008da200 | 0x438 | 2 | constructs object using universalProfile helper f_7000a23bcc | body read (batch 074) |
| 0x70008da660 | 0x1ec | 4 | vector rebuild with memmove and f_70008d950c | body read (batch 074) |
| 0x70008dbf40 | 0xf8 | 11 | builds string at +0x400 with strlen and memmove | body read (batch 074) |
| 0x70008dc118 | 0xa8 | 2 | uses "arena_teams" | string in the body |
| 0x70008dc1c0 | 0xa8 | 1 | uses "cloud_saves" | string in the body |
| 0x70008dc268 | 0xa4 | 1 | uses "league_players" | string in the body |
| 0x70008dc30c | 0xa4 | 1 | uses "league_coaches" | string in the body |
| 0x70008dc7bc | 0x34 | 2 | uses "Mode logic deactivate should be here! " | string in the body |
| 0x70008dc7f0 | 0x40 | 2 | uses "Mode logic activate should be here! " | string in the body |
| 0x70008dce7c | 0x178 | 13 | uses "There are [%u] tokens per [%s] " | string in the body |
| 0x70008dcff4 | 0x9c | 5 | uses "use_online_db" | string in the body |
| 0x70008dd090 | 0x13c | 1 | uses "WARNING PROFILE ATTRIBUTES NOT FOUND!!!! " | string in the body |
| 0x70008dd1cc | 0xba4 | 1 | uses "secondary_pos_sp" | string in the body |
| 0x70008ddd70 | 0x58c | 3 | uses "roster_player_id" | string in the body |
| 0x70008de2fc | 0xe44 | 2 | uses "drag_bunting_ability" | string in the body |
| 0x70008df140 | 0x2e0 | 5 | type-dispatch on 0x7c02, reports STRING/VOID error f_70008df420 | body read (batch 074) |
| 0x70008df420 | 0x420 | 6 | uses "-----------------ERROR: STRING/VOID TYPE USED-------------- " | string in the body |
| 0x70008df840 | 0x2a0 | 10 | uses "player_appearances" | string in the body |
| 0x70008dfae0 | 0x300 | 9 | uses "player_appearances" | string in the body |
| 0x70008dfde0 | 0x6d0 | 4 | uses "player_attributes" | string in the body |
| 0x70008e0570 | 0x354 | 1 | uses "player_stats" | string in the body |
| 0x70008e08c4 | 0x868 | 1 | uses "years_experience" | string in the body |
| 0x70008e112c | 0x16c | 1 | uses "general" | string in the body |
| 0x70008e1298 | 0x138 | 1 | uses "accessories" | string in the body |
| 0x70008e13d0 | 0x80 | 1 | uses "player_attributes" | string in the body |
| 0x70008e1450 | 0x90 | 1 | uses "player_career_stats" | string in the body |
| 0x70008e14e0 | 0x94 | 1 | uses "player_last_year_stats" | string in the body |
| 0x70008e1574 | 0x17c | 14 | inserts string element with memmove, tails f_70008e16f0 | body read (batch 074) |
| 0x70008e1ed0 | 0x204 | 4 | copies +0xfd0 settings struct and frees old strings | body read (batch 074) |
| 0x70008e2a14 | 0xa8 | 2 | guarded lazy init of global at +0x970 | body read (batch 074) |
| 0x70008e2abc | 0xa8 | 2 | guarded lazy init of global at +0x978 | body read (batch 074) |
| 0x70008e2b88 | 0x40 | 2 | forwards buffer +0x458 to f_7000a65bd8 XML size cap | body read (batch 074) |
| 0x70008e2bc8 | 0xb8 | 1 | appends string at +0x458 using memmove | body read (batch 074) |
| 0x70008e2db0 | 0x190 | 3 | formats string with snprintf then appends via memmove | body read (batch 074) |
| 0x70008e3070 | 0x5e0 | 2 | uses "Param_Chan9FeedbackInvertPhase" | string in the body |
| 0x70008e3a80 | 0x150 | 1 | allocates 0x2000-byte buffer, strcpy and strcat, frees | body read (batch 074) |
| 0x70008e3bd0 | 0x1f0 | 4 | copies string with memcpy and calls f_70008e5100 | body read (batch 074) |
| 0x70008e3dc0 | 0x2a8 | 1 | concatenates strings with strncpy/strcat then f_70008e3a80 | body read (batch 074) |
| 0x70008e4068 | 0x30 | 2 | stores 24-byte struct at +0x488, calls player.set_player_settings | body read (batch 074) |
| 0x70008e42f0 | 0x250 | 18 | uses "Online mode switch, %d -> %d " | string in the body |
| 0x70008e5100 | 0x1b0 | 15 | grows string buffer with operator new[], strcpy, free | body read (batch 074) |
| 0x70008e52b0 | 0x1f0 | 16 | lookup by memcmp over string keys, erases with memmove | body read (batch 074) |
| 0x70008e54a0 | 0x178 | 7 | resizes vector with memset then calls f_70008e5618 | body read (batch 074) |
| 0x70008e5618 | 0x18 | 10 | uses "vector" | string in the body |
| 0x70008e5630 | 0x130 | 4 | resizes vector counted by shift of 2, calls f_70008e5760 | body read (batch 074) |
| 0x70008e5760 | 0x20 | 26 | uses "vector" | string in the body |
| 0x70008e5780 | 0x18c | 6 | shrinks vector using memmove then destroys emptied slots | body read (batch 074) |
| 0x70008e5d50 | 0x110 | 1 | compares keys with memcmp then frees nodes f_7000011b50 | body read (batch 074) |
| 0x70008e6624 | 0x14 | 27 | uses "vector" | string in the body |
| 0x70008e6638 | 0x18 | 3 | uses "vector" | string in the body |
| 0x70008e6944 | 0x1c | 3 | uses "vector" | string in the body |
| 0x70008e6ff0 | 0x160 | 1 | uses "COWLiveLeaderboard" | string in the body |
| 0x70008e79e0 | 0xfbc | 1 | uses "matchup_info_texture" | string in the body |
| 0x70008e8b3c | 0x1f8 | 1 | uses "Line Drive" | string in the body |
| 0x70008e8d34 | 0x50 | 1 | uses "is_accepted" | string in the body |
| 0x70008e9380 | 0x20 | 2 | uses "vector" | string in the body |
| 0x70008e9764 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70008e99f0 | 0x20 | 2 | uses "vector" | string in the body |
| 0x70008e9e9c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70008ea180 | 0x3d0 | 6 | uses "%d Coaches have been harvested for mug usage in leagues " | string in the body |
| 0x70008ea550 | 0x120 | 4 | uses "LG_NEWS_CHAT_DATA" | string in the body |
| 0x70008eaab4 | 0x114 | 1 | uses "%s%d/player.xml" | string in the body |
| 0x70008eabc8 | 0x114 | 2 | uses "%s%d/player.xml" | string in the body |
| 0x70008eacdc | 0x178 | 2 | uses "%s%s/draft_list_%d.xml" | string in the body |
| 0x70008eae54 | 0x194 | 4 | uses "league_team_stats" | string in the body |
| 0x70008eafe8 | 0x668 | 1 | uses "last_ten_wins" | string in the body |
| 0x70008eb650 | 0x6f0 | 1 | uses "appearance_names" | string in the body |
| 0x70008ebd40 | 0x670 | 1 | uses "Total Players on team at the start of madness:%d " | string in the body |
| 0x70008ec3b0 | 0x3c4 | 1 | uses "WARNING online player id NOT FOUND!!!! " | string in the body |
| 0x70008ec774 | 0x19c | 2 | uses "WARNING PROFILE ATTRIBUTES NOT FOUND!!!! " | string in the body |
| 0x70008ec97c | 0x538 | 1 | uses "current_free_agent_round" | string in the body |
| 0x70008eceb4 | 0x424 | 2 | uses "UNKNOWN LEAGUE STATE PASSED IN [%s]. Current State is [%d] " | string in the body |
| 0x70008ed310 | 0x3f0 | 2 | uses "appearance_names" | string in the body |
| 0x70008ed7e0 | 0x390 | 1 | uses "appearance_names" | string in the body |
| 0x70008edc50 | 0x360 | 1 | uses "CDataLeague::HandleNewsChatPushNotification : ignoring message %s beca" | string in the body |
| 0x70008ee16c | 0x198 | 3 | uses "league %s added new news/chat %s message type %s " | string in the body |
| 0x70008eec90 | 0x218 | 3 | uses "CDataLeague::ProcessPendingNewChatMessages : ignoring message %s becau" | string in the body |
| 0x70008eefc0 | 0x440 | 1 | uses "first_entry_index" | string in the body |
| 0x70008ef400 | 0x4b8 | 1 | uses "]:^n^^c4^" | string in the body |
| 0x70008ef8b8 | 0x138 | 4 | uses "CDataLeague::GetFormattedDateTime : localtime %lu failed " | string in the body |
| 0x70008ef9f0 | 0x588 | 2 | uses "]:^c4^^n^" | string in the body |
| 0x70008f0600 | 0x484 | 1 | uses "CDataLeague::UpdateLeagueNewsStash : latest new chat entry index: %d, " | string in the body |
| 0x70008f0a90 | 0x314 | 0 | uses "CDataLeague::OnPrivacyBatchComplete : chat not restricted with user %l" | string in the body |
| 0x70008f1334 | 0x1c | 1 | uses "vector" | string in the body |
| 0x70008f2318 | 0x178 | 1 | uses "hrd.post_stats" | string in the body |
| 0x70008f2490 | 0xd4 | 0 | uses "roster_player_id" | string in the body |
| 0x70008f2a60 | 0x2a8 | 1 | uses "%d Position  Players have been harvested for leagues " | string in the body |
| 0x70008f2d08 | 0x2e0 | 2 | uses "roster_player_id" | string in the body |
| 0x70008f2fe8 | 0x6c | 1 | uses "GAME OVER MAN WE ARE OUT OF FREE PLAYERS SOMEHOW!!!!!!!!!!!!!!!! " | string in the body |
| 0x70008f3cd0 | 0x3e0 | 1 | uses "CGameSession: Failed to fetch roster player %d from cache " | string in the body |
| 0x70008f4158 | 0xbc | 0 | uses "[CGameSession] Setting as disconnected due to olClient failure %d " | string in the body |
| 0x70008f4214 | 0x2b8 | 0 | uses "[CGameSession] Setting as disconnected because the game session was de" | string in the body |
| 0x70008f44cc | 0x410 | 1 | uses "[CGameSession] Sent game session request " | string in the body |
| 0x70008f4b30 | 0xec | 1 | uses "[CGameSession] Received game session details " | string in the body |
| 0x70008f4c1c | 0x334 | 1 | uses "[CGameSession] Player %s: index = %d  acctid = %ld  username = %s " | string in the body |
| 0x70008f5034 | 0x15c | 1 | htons/ntohs port conversion building a socket address | body read (batch 075) |
| 0x70008f5190 | 0x15c | 2 | uses "[CGameSession] Setting as disconnected because we didn't get a session" | string in the body |
| 0x70008f536c | 0x120 | 7 | htons port then sends via socket helpers | body read (batch 075) |
| 0x70008f6404 | 0x14 | 6 | uses "vector" | string in the body |
| 0x70008f6474 | 0x90 | 0 | uses "[CGameSession] Setting as disconnected because our RDP connection fail" | string in the body |
| 0x70008f8b6c | 0x14 | 5 | uses "vector" | string in the body |
| 0x70008f97e4 | 0x14 | 3 | uses "vector" | string in the body |
| 0x70008f9b70 | 0x20 | 20 | uses "vector" | string in the body |
| 0x70008f9e10 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70008fa260 | 0x4b4 | 1 | uses "HOME_TEAM_TOURNCHECK" | string in the body |
| 0x70008fa8e0 | 0x32c | 0 | uses "roster_player_id" | string in the body |
| 0x70008fadc0 | 0x778 | 0 | uses "arena_team_id" | string in the body |
| 0x70008fb538 | 0x1d0 | 0 | uses "pitching_positions" | string in the body |
| 0x70008fb708 | 0x4a8 | 0 | uses "program_recently_progressed" | string in the body |
| 0x70008fbbb0 | 0x430 | 0 | uses "tournament_team" | string in the body |
| 0x70008fbfe0 | 0x150 | 0 | uses "game[remote_player_id]" | string in the body |
| 0x70008fc130 | 0x100 | 0 | uses "player_id" | string in the body |
| 0x70008fc230 | 0x1fc | 0 | uses "actionshot_handle" | string in the body |
| 0x70008fc42c | 0x100 | 1 | uses "Arena_Matchup_Info" | string in the body |
| 0x70008fc52c | 0x60 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x70008fc58c | 0x230 | 0 | uses "post_game_summary_moment" | string in the body |
| 0x70008fc7bc | 0x80 | 0 | uses "y2y_tutorial" | string in the body |
| 0x70008fc83c | 0x98 | 0 | uses "group_ids" | string in the body |
| 0x70008fc8d4 | 0x8c | 0 | uses "group_ids" | string in the body |
| 0x70008fc960 | 0x80 | 0 | uses "set_ids" | string in the body |
| 0x70008fc9e0 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x70008fcd74 | 0x98 | 0 | uses "DD Tutorial Progress set to: %d" | string in the body |
| 0x70008fce0c | 0x98 | 0 | uses "DD Tutorial Progress set to: %d" | string in the body |
| 0x70008fcea4 | 0x9c | 0 | uses "DD Tutorial Progress set to: %d" | string in the body |
| 0x70008fcf40 | 0xaf0 | 0 | uses "StrideMatchingChangedRing" | string in the body |
| 0x70008fda30 | 0x148 | 1 | uses "SinglesSetProgress" | string in the body |
| 0x70008fdb78 | 0x5c | 0 | uses "player_id" | string in the body |
| 0x70008fdbd4 | 0x7c | 0 | uses "team_id" | string in the body |
| 0x70008fdc50 | 0x1720 | 0 | uses "team_replace_index" | string in the body |
| 0x70008ff370 | 0x27c | 0 | uses "away_squad_type" | string in the body |
| 0x70008ff5ec | 0x318 | 0 | uses "cpu_sim_day" | string in the body |
| 0x70008ff904 | 0x1bc | 0 | uses "away_squad" | string in the body |
| 0x70008ffac0 | 0x70 | 0 | uses "mini_run_id" | string in the body |
| 0x70008ffb30 | 0x424 | 0 | uses "sManPlayAudioState" | string in the body |
| 0x70008fff9c | 0xb0 | 0 | uses "OnlineQueryView" | string in the body |

</details>
<details>
<summary>0x7000900000 – 0x700093ffff · 301 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x700090004c | 0xa8 | 0 | uses "sale_time_left" | string in the body |
| 0x70009000f4 | 0xb0 | 0 | uses "NOTIFICATION_ITEM" | string in the body |
| 0x70009001a4 | 0x6c | 0 | uses "NUM_PACKS_OWNED" | string in the body |
| 0x7000900210 | 0x210 | 0 | uses "appearance_names" | string in the body |
| 0x7000900420 | 0xcb0 | 0 | uses "first_name_id" | string in the body |
| 0x70009010d0 | 0x7d0 | 0 | uses "LOGOLOGOLOGOLOGO" | string in the body |
| 0x70009018a0 | 0x200 | 0 | uses "arena_player.view" | string in the body |
| 0x7000901ee0 | 0x54 | 0 | uses "SALE_INFO" | string in the body |
| 0x7000901fb8 | 0x44 | 0 | cycles index +0x100 upward on right-stick input | body read (batch 075) |
| 0x7000901ffc | 0x48 | 0 | cycles index +0x100 downward on left-stick input | body read (batch 075) |
| 0x70009021cc | 0x378 | 0 | uses "DiamondDynasty" | string in the body |
| 0x70009028ac | 0x240 | 1 | uses "time_capsules" | string in the body |
| 0x7000902bc0 | 0x41c | 0 | uses "DiamondDynasty" | string in the body |
| 0x70009030b0 | 0x1b0 | 0 | uses "NORMAL_UNRANKED" | string in the body |
| 0x7000903274 | 0x214 | 0 | uses "Decompression Complete. Before[%d] After[%d] " | string in the body |
| 0x70009034dc | 0x5ac | 0 | uses "moment_group" | string in the body |
| 0x7000903c68 | 0x188 | 0 | uses "NORMAL_UNRANKED" | string in the body |
| 0x7000903e48 | 0xc8 | 0 | uses "goals" | string in the body |
| 0x7000903f38 | 0x150 | 0 | uses "DiamondDynasty" | string in the body |
| 0x7000904118 | 0xec | 0 | uses "second" | string in the body |
| 0x7000904318 | 0x174 | 0 | uses "Head2Head_MatchFailed" | string in the body |
| 0x70009045f4 | 0x64 | 0 | uses "reset" | string in the body |
| 0x70009050d0 | 0x50 | 1 | uses "AsyncH2H_WaitForController is returning %d " | string in the body |
| 0x7000905558 | 0x19c | 0 | uses "Head2Head_MatchFailed" | string in the body |
| 0x7000905750 | 0x360 | 0 | uses "Opponent AccountId %lu / Username %s" | string in the body |
| 0x7000905b58 | 0x18 | 0 | forwards to the pool_refresh_time updater and returns 0 | body read (batch 076) |
| 0x7000905b70 | 0x18 | 0 | forwards to the No Opponent check and returns 0 | body read (batch 076) |
| 0x7000905d74 | 0x130 | 0 | stores a string under onboarding_phase using strlen and memmove | body read (batch 076) |
| 0x7000905ea4 | 0x90 | 1 | uses "DIFFMOD_OUT" | string in the body |
| 0x7000905f64 | 0x128 | 0 | uses "PLAY_TYPE_VS_COOP" | string in the body |
| 0x70009062fc | 0xac | 72 | uses "DiamondDynasty" | string in the body |
| 0x70009063a8 | 0x4a8 | 1 | uses ",%zd" | string in the body |
| 0x7000906850 | 0x4cc | 1 | uses ",%zu" | string in the body |
| 0x7000907238 | 0xb88 | 0 | uses "y Kelsey - DATE: %02d/%02d/%02d " | string in the body |
| 0x70009082f0 | 0x290 | 6 | uses "My Total Players After Update[%u] " | string in the body |
| 0x7000908580 | 0x100 | 1 | uses "mini_season" | string in the body |
| 0x7000908680 | 0x100 | 1 | uses "mini_season" | string in the body |
| 0x7000908780 | 0x100 | 1 | uses "teamPlayerId" | string in the body |
| 0x7000908880 | 0x6c0 | 1 | uses "special_logo_id" | string in the body |
| 0x7000908f40 | 0x304 | 1 | uses "Record: ^f7^%d-%d ^f6^ Games Back: ^f7^%s" | string in the body |
| 0x7000909244 | 0x22c | 5 | uses "mini_season.schedule.day[%d].game[%d].away_team" | string in the body |
| 0x7000909470 | 0x29b4 | 2 | uses "false" | string in the body |
| 0x700090c5e0 | 0x1e0 | 1 | uses "mini_season" | string in the body |
| 0x700090c8fc | 0x78 | 2 | uses "energy" | string in the body |
| 0x700090d000 | 0x5ac | 1 | uses "DiamondDynasty" | string in the body |
| 0x700090d5ac | 0x274 | 2 | uses "LOGOLOGOLOGOLOGO" | string in the body |
| 0x700090d820 | 0x438 | 3 | uses "pool_refresh_time" | string in the body |
| 0x700090de60 | 0x280 | 5 | uses "DiamondDynasty" | string in the body |
| 0x700090e0e0 | 0x1e4 | 2 | uses "dd_NavDiamondDynasty_BETA" | string in the body |
| 0x700090e2c4 | 0x13c | 1 | uses "DiamondDynasty" | string in the body |
| 0x700090e5c4 | 0xa8 | 1 | validates lineup players and logs the invalid-player message | body read (batch 076) |
| 0x700090efc0 | 0xb74 | 2 | uses "HIGHEST RATINGS! Set to goat (back to legend)! " | string in the body |
| 0x700090fbe0 | 0x160 | 2 | uses "%d h %2d m" | string in the body |
| 0x700090fd40 | 0x950 | 2 | uses "OPPONENT_ACCTID" | string in the body |
| 0x7000910690 | 0x190 | 3 | uses "No Opponent" | string in the body |
| 0x7000910820 | 0xd18 | 2 | uses "item_exclusive" | string in the body |
| 0x7000911538 | 0x164 | 18 | uses "DD_LINEUP_DATA" | string in the body |
| 0x700091169c | 0x23c | 1 | uses "pool_refresh_secs" | string in the body |
| 0x70009118d8 | 0x418 | 2 | uses "ASYNCSERIES" | string in the body |
| 0x7000911cf0 | 0x750 | 8 | uses "reaction_time_forward" | string in the body |
| 0x7000912440 | 0x5e0 | 1 | uses "br_will_reward" | string in the body |
| 0x7000912c68 | 0xc | 0 | uses "DiamondDynasty" | string in the body |
| 0x7000912c98 | 0xc | 0 | uses "DiamondDynasty" | string in the body |
| 0x7000913018 | 0x19c | 1 | uses "DIFFMOD_OUT" | string in the body |
| 0x700091468c | 0x14 | 15 | uses "vector" | string in the body |
| 0x700091482c | 0x14 | 6 | uses "vector" | string in the body |
| 0x7000914840 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000914940 | 0x490 | 0 | hex-encodes state with the 0123456789abcdef table | body read (batch 076) |
| 0x7000914de8 | 0xc | 0 | uses "CChallengeModuleSetupVsCpuArena" | string in the body |
| 0x7000914e3c | 0xc | 0 | uses "CChallengeStateInfoVsCPUArenaSetup" | string in the body |
| 0x7000914e48 | 0x38 | 1 | sets vtable +0xc8 then logs the arena sub-mode transition | body read (batch 076) |
| 0x700091558c | 0x3a0 | 0 | uses "ARENAGAUNT" | string in the body |
| 0x700091592c | 0x3a0 | 0 | uses "ARENAEVENT" | string in the body |
| 0x7000916030 | 0x38 | 1 | sets vtable +0xf0 then logs the casual-coop sub-mode transition | body read (batch 076) |
| 0x7000916220 | 0x28 | 1 | sets vtable +0xd60 then logs the sub-mode 3 transition | body read (batch 076) |
| 0x7000916590 | 0x170 | 3 | uses "item_archetype" | string in the body |
| 0x7000916700 | 0x200 | 4 | uses "item_equips" | string in the body |
| 0x7000916900 | 0x260 | 3 | uses "item_perks" | string in the body |
| 0x7000916b60 | 0x144 | 3 | uses "position" | string in the body |
| 0x7000916d5c | 0x224 | 0 | uses "arena_team.view_by_team" | string in the body |
| 0x7000916f80 | 0x120 | 0 | uses "custom_team_id" | string in the body |
| 0x70009170a0 | 0x31c | 0 | uses "tournament_team" | string in the body |
| 0x70009174e0 | 0x9c0 | 1 | uses "secondary_saturation" | string in the body |
| 0x7000917ea0 | 0x3dc | 1 | uses "WARNING id NOT FOUND!!!! " | string in the body |
| 0x7000918294 | 0xfc | 0 | uses "arena_mini_season.view_stats" | string in the body |
| 0x7000918390 | 0x33c | 0 | uses "away_squad" | string in the body |
| 0x7000918760 | 0x9c0 | 1 | uses "b_double" | string in the body |
| 0x7000919134 | 0xf4 | 0 | uses "arena_squad.get_loading_screen" | string in the body |
| 0x7000919228 | 0x358 | 0 | uses "away_team_is_custom" | string in the body |
| 0x7000919614 | 0xec | 0 | uses "arena_team.view_uniform" | string in the body |
| 0x7000919700 | 0x1e4 | 0 | uses "secondary_saturation" | string in the body |
| 0x70009199fc | 0x304 | 1 | uses "Decompression Complete. Before[%d] After[%d] " | string in the body |
| 0x7000919d00 | 0x94 | 1 | drives the DiamondDynasty sequence: transition then f_7000907f10 | body read (batch 076) |
| 0x7000919f0c | 0x114 | 0 | uses "arena_buy_stadiums.unlocked_stadiums" | string in the body |
| 0x700091a020 | 0x14c | 0 | uses "player_id" | string in the body |
| 0x700091aee8 | 0x17c | 0 | uses "singles_mission.view_teams" | string in the body |
| 0x700091b064 | 0x17c | 0 | uses "raid_team_id" | string in the body |
| 0x700091b1e0 | 0x4ec | 2 | uses "audio_comm_location" | string in the body |
| 0x700091ba40 | 0xc | 0 | uses "CChallengeModuleSetupArenaFriend" | string in the body |
| 0x700091ba50 | 0xc | 0 | uses "CChallengeModuleSetupArenaGauntlet" | string in the body |
| 0x700091ba60 | 0xc | 0 | uses "CChallengeModuleSetupArenaEvent" | string in the body |
| 0x700091ba70 | 0xc | 0 | uses "CChallengeModuleSetupRegular" | string in the body |
| 0x700091ba80 | 0xc | 0 | uses "CChallengeModuleArenaClear" | string in the body |
| 0x700091ba90 | 0xc | 0 | uses "CChallengeModuleArenaOppUniform" | string in the body |
| 0x700091baa0 | 0xc | 0 | uses "CChallengeModuleArenaLogosSaveOpp" | string in the body |
| 0x700091bab8 | 0xc | 0 | uses "CChallengeModuleArenaLogosSaveMine" | string in the body |
| 0x700091bad0 | 0xc | 0 | uses "CChallengeModuleArenaLogosSerialize" | string in the body |
| 0x700091baec | 0xc | 0 | uses "CChallengeModuleArenaSetupGameDB" | string in the body |
| 0x700091bb00 | 0xc | 0 | uses "CChallengeModuleArenaSetupGameDBSingles" | string in the body |
| 0x700091bb14 | 0xc | 0 | uses "CChallengeModuleArenaSetupDefender" | string in the body |
| 0x700091bb28 | 0xc | 0 | uses "CChallengeModuleArenaSetupControllers" | string in the body |
| 0x700091bb3c | 0xc | 0 | uses "CChallengeModuleArenaChooseStarter" | string in the body |
| 0x700091bb50 | 0xc | 0 | uses "CChallengeModuleCheckRosters" | string in the body |
| 0x700091bb64 | 0xc | 0 | uses "CChallengeModuleCheckTeam" | string in the body |
| 0x700091bb74 | 0xc | 0 | uses "CChallengeModuleSetupArena" | string in the body |
| 0x700091bb84 | 0xc | 0 | uses "CChallengeModuleSetupArenaCoop" | string in the body |
| 0x700091bb94 | 0xc | 0 | uses "CChallengeModuleSetupArenaKoth" | string in the body |
| 0x700091bba0 | 0xc | 0 | uses "CChallengeModuleArenaTeamView" | string in the body |
| 0x700091bbb8 | 0xc | 0 | uses "CChallengeModuleArenaMiniSeasonStatsView" | string in the body |
| 0x700091bbc8 | 0xc | 0 | uses "CChallengeModuleArenaLoadingScreen" | string in the body |
| 0x700091bc1c | 0xc | 0 | uses "CChallengeModuleArenaLogos" | string in the body |
| 0x700091bc3c | 0xc | 0 | uses "CChallengeModuleArenaStadiums" | string in the body |
| 0x700091bc4c | 0xc | 0 | uses "CChallengeModuleSinglesTeamView" | string in the body |
| 0x700091cc14 | 0x25c | 0 | uses "EXHIBITION" | string in the body |
| 0x700091ce84 | 0x214 | 0 | uses "EXHIBITION" | string in the body |
| 0x700091d2f8 | 0xdc | 0 | uses "playnow_game_options" | string in the body |
| 0x700091d470 | 0x6c4 | 0 | uses "playnow_game_options" | string in the body |
| 0x700091db34 | 0x22c | 0 | uses "CHALLENGESYSTEM: THEY ARE THE HOST " | string in the body |
| 0x700091e19c | 0x2ac | 0 | uses "playnow_game_options" | string in the body |
| 0x700091f1c0 | 0xc4 | 0 | uses "game_option.view" | string in the body |
| 0x700091f284 | 0x1e4 | 0 | uses "pitching_difficulty" | string in the body |
| 0x700091f51c | 0xd4 | 0 | uses "mission.view_client" | string in the body |
| 0x700091f5f0 | 0xb0 | 0 | uses "missions" | string in the body |
| 0x7000920e00 | 0x13c | 9 | copies the game_option.view string into the +0x320 object | body read (batch 076) |
| 0x7000920f3c | 0x2d4 | 1 | uses "game_option.view" | string in the body |
| 0x7000921210 | 0x1154 | 0 | uses "pitching_difficulty" | string in the body |
| 0x7000922400 | 0x210 | 1 | uses "o \u0018" | string in the body |
| 0x7000922a10 | 0x510 | 2 | uses "Sending sync up ready message to peer " | string in the body |
| 0x7000922f20 | 0x150 | 0 | uses "CChallengeModuleSyncUp::Update : peer is ready " | string in the body |
| 0x7000923474 | 0x18c | 0 | uses "CHALLENGESYSTEM: Searching for casual co-op matchmaking session " | string in the body |
| 0x7000923600 | 0x3a4 | 0 | uses "CHALLENGESYSTEM: Challenge failed due to null match session. " | string in the body |
| 0x70009239a4 | 0x218 | 1 | uses "CHALLENGESYSTEM: Connecting to co-op matchmaking session %s at %s " | string in the body |
| 0x7000923bbc | 0x6c | 7 | counts the +0x70 list and logs the co-op matchmaking session | body read (batch 076) |
| 0x7000923c28 | 0x2f4 | 2 | uses "CHALLENGESYSTEM: Co-op matchmaking session %s! " | string in the body |
| 0x7000923f1c | 0xec | 0 | uses "CHALLENGESYSTEM: Co-op matchmaking session connection established! " | string in the body |
| 0x7000924008 | 0x38 | 0 | uses "CHALLENGESYSTEM: Co-op matchmaking session connection failed! " | string in the body |
| 0x7000924040 | 0x2c0 | 0 | uses "********* Performance Mode change detected: Normal -> Boost" | string in the body |
| 0x7000924650 | 0x440 | 1 | uses "CHALLENGESYSTEM: Processing match player %u input event %u! " | string in the body |
| 0x7000924a90 | 0x124 | 1 | uses "CHALLENGESYSTEM: Match player %u is not valid! " | string in the body |
| 0x7000924bb4 | 0x334 | 0 | uses "EXHIBITION" | string in the body |
| 0x70009250a4 | 0x164 | 0 | uses "CHALLENGESYSTEM: MATCH IS READY " | string in the body |
| 0x700092533c | 0x1dc | 0 | spawns work on a new nn::os thread | body read (batch 076) |
| 0x70009262d8 | 0x2e8 | 0 | uses "CASUAL_COOP" | string in the body |
| 0x70009265c4 | 0xc | 0 | uses "CChallengeModuleSetupRegular" | string in the body |
| 0x70009265d4 | 0xc | 0 | uses "CChallengeModuleSetupPlayNow" | string in the body |
| 0x70009265e4 | 0xc | 0 | uses "CChallengeModuleSetupRegular" | string in the body |
| 0x70009265f8 | 0xc | 0 | uses "CChallengeModuleWaitFaceScans" | string in the body |
| 0x700092661c | 0xc | 0 | uses "CChallengeModuleUserSettings" | string in the body |
| 0x700092662c | 0xc | 0 | uses "CChallengeModuleAudioUnlockables" | string in the body |
| 0x7000926640 | 0xc | 0 | uses "CChallengeModuleDefaultOrFavoriteTeamSet" | string in the body |
| 0x7000926654 | 0xc | 0 | uses "CChallengeModuleSetupGameDB" | string in the body |
| 0x7000926664 | 0xc | 0 | uses "CChallengeModuleStart" | string in the body |
| 0x7000926674 | 0xc | 0 | uses "CChallengeModuleStartCoop" | string in the body |
| 0x7000926684 | 0xc | 0 | uses "CChallengeModuleStartSharedSpace" | string in the body |
| 0x7000926698 | 0xc | 0 | uses "CChallengeModuleDownloadRoster" | string in the body |
| 0x70009266a8 | 0xc | 0 | uses "CChallengeModuleMaintanenceWarning" | string in the body |
| 0x7000926854 | 0xc | 0 | uses "CChallengeModuleSetupCasualCoop" | string in the body |
| 0x7000926864 | 0xc | 0 | uses "CChallengeModuleRequestSharedSpace" | string in the body |
| 0x7000926874 | 0xc | 0 | uses "CChallengeModuleCrossPlayWarning" | string in the body |
| 0x7000926884 | 0xc | 0 | uses "CChallengeModulePartyMatchFinished" | string in the body |
| 0x7000926894 | 0xc | 0 | uses "CChallengeModuleSetupPartyMatch" | string in the body |
| 0x70009268a4 | 0xc | 0 | uses "CChallengeModuleSetupPlayNowRanked" | string in the body |
| 0x70009268c0 | 0xc | 0 | uses "CChallengeModuleDiscoverMatch" | string in the body |
| 0x70009268cc | 0xc | 0 | uses "CChallengeModuleDiscoverSoloMatch" | string in the body |
| 0x7000926900 | 0xc | 0 | uses "CChallengeModuleJoinMatch" | string in the body |
| 0x7000926914 | 0xc | 0 | uses "CChallengeModuleJoinSoloMatch" | string in the body |
| 0x7000926920 | 0xc | 0 | uses "CChallengeModuleInitStadium" | string in the body |
| 0x7000926944 | 0xc | 0 | uses "CChallengeModuleNegotiateSettings" | string in the body |
| 0x7000926954 | 0xc | 0 | uses "CChallengeModuleFetchMissions" | string in the body |
| 0x7000926964 | 0xc | 0 | uses "CChallengeModulePlayType" | string in the body |
| 0x7000926a1c | 0xc | 0 | uses "CChallengeModuleFetchUserSettings" | string in the body |
| 0x7000926a28 | 0xc | 0 | uses "CChallengeModuleSyncUp" | string in the body |
| 0x7000926a54 | 0xc | 0 | uses "CChallengeModuleDiscoverCoopMatch" | string in the body |
| 0x7000926a7c | 0xc | 0 | uses "CChallengeModuleDiscoverSharedSpaceMatch" | string in the body |
| 0x7000926a88 | 0xc | 0 | uses "CChallengeModulePartySync" | string in the body |
| 0x700092703c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000927050 | 0x20 | 3 | uses "vector" | string in the body |
| 0x7000927fd0 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009287e8 | 0x87c | 1 | uses "CHALLENGESYSTEM: Adding %s to challenge list " | string in the body |
| 0x700092a5fc | 0x824 | 1 | uses "CHALLENGESYSTEM: New Challenge Received [ID:%u] [NAME:%s] " | string in the body |
| 0x700092b004 | 0x58 | 1 | chat send: sets +0x41 and sends message type 6 | body read (batch 076) |
| 0x700092b05c | 0x120 | 1 | sends the queued chat message, comparing +0x10 and +0x38 | body read (batch 076) |
| 0x700092b17c | 0x44 | 1 | chat send type 2: clears +0x41 and sends via +0x38 | body read (batch 076) |
| 0x700092b3fc | 0x9c | 1 | chat send type 3 with the argument from +0x38 | body read (batch 076) |
| 0x700092b624 | 0x43c | 2 | uses "CHALLENGESYSTEM: MLBNET SET MYID[%d] OPPID[%d] " | string in the body |
| 0x700092bc30 | 0x5c | 6 | chat send type 1 through the +0x38 object | body read (batch 076) |
| 0x700092c268 | 0x1e8 | 7 | uses "RAID INVITE" | string in the body |
| 0x700092c450 | 0x170 | 3 | uses "Ranked Diamond Dynasty Co-op Invite" | string in the body |
| 0x700092c5c0 | 0x560 | 3 | uses " would like to play a Diamond Dynasty co-op game with you." | string in the body |
| 0x700092d7c0 | 0x8f8 | 3 | uses "Invalid Profile Quick Counts, using ANY for matchmaking " | string in the body |
| 0x700092e470 | 0x9c0 | 0 | uses "Presentation Mode" | string in the body |
| 0x700092ee30 | 0x350 | 1 | uses "display_name" | string in the body |
| 0x700092f180 | 0xd0 | 4 | uses "We have a Option that's not an Enum or Int" | string in the body |
| 0x7000930444 | 0xaa8 | 0 | uses "client_team_id" | string in the body |
| 0x70009311a8 | 0xcc | 2 | uses "raid_" | string in the body |
| 0x7000931db0 | 0x27c | 1 | uses "ChallengeSystem, nothing in the list to do, finishing " | string in the body |
| 0x7000932354 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000932a58 | 0xd8 | 0 | uses "league.game_details" | string in the body |
| 0x7000932b30 | 0x334 | 0 | uses "CHALLENGESYSTEM: SETTING MODE UP FOR PLAYOFFS " | string in the body |
| 0x7000932f94 | 0xcc | 0 | uses "league.team_view" | string in the body |
| 0x7000933060 | 0x164 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000933388 | 0xd8 | 0 | uses "league.sliders_view" | string in the body |
| 0x7000933460 | 0x168 | 0 | uses "league_slider" | string in the body |
| 0x70009337a8 | 0xc | 0 | uses "CChallengeModuleSetupLeague" | string in the body |
| 0x70009337b8 | 0xc | 0 | uses "CChallengeModuleSetupLeagueAI" | string in the body |
| 0x70009337cc | 0xc | 0 | uses "CChallengeModuleLeagueTeamSetup" | string in the body |
| 0x70009337dc | 0xc | 0 | uses "CChallengeModuleLeagueClear" | string in the body |
| 0x70009337f0 | 0xc | 0 | uses "CChallengeModuleLeagueSetupGameDB" | string in the body |
| 0x7000933800 | 0xc | 0 | uses "CChallengeModuleLeagueGameDetails" | string in the body |
| 0x7000933810 | 0xc | 0 | uses "CChallengeModuleLeagueTeam" | string in the body |
| 0x7000933820 | 0xc | 0 | uses "CChallengeModuleLeagueSlider" | string in the body |
| 0x7000933aa0 | 0xc | 0 | uses "CChallengeModuleWaitForInvite" | string in the body |
| 0x7000933aec | 0xd0 | 0 | uses "league.settings_view" | string in the body |
| 0x7000933bbc | 0x120 | 0 | uses "league_settings" | string in the body |
| 0x7000933cdc | 0xf4 | 0 | uses "CHALLENGESYSTEM: THE GAME IS NOT RANKED " | string in the body |
| 0x7000933dd0 | 0x504 | 1 | uses "pitching_difficulty" | string in the body |
| 0x70009342d8 | 0xc | 0 | uses "CLeagueOptionsModule" | string in the body |
| 0x70009343c0 | 0x30 | 0 | virtual destructor: calls f_70009343bc then free | body read (batch 077) |
| 0x70009343f0 | 0x190 | 1 | uses "CHALLENGESYSTEM[EXHIBITION-GAMEROOM]: SETTING OPTION [%d] Type Index: " | string in the body |
| 0x70009346e4 | 0xc | 0 | uses "CExhibitionOptionsModule" | string in the body |
| 0x70009358dc | 0xc | 0 | uses "Head2Head_MatchFailed" | string in the body |
| 0x70009358e8 | 0x98 | 0 | uses "Head2Head_MatchFailed" | string in the body |
| 0x7000935980 | 0x104 | 1 | uses "Async matchmaking completed with match %s - %s " | string in the body |
| 0x7000935a8c | 0x30 | 0 | uses "Async match progress update (%d, %d) - %s " | string in the body |
| 0x7000935abc | 0x30 | 0 | uses "Async match progress update (%d, %d) - %s " | string in the body |
| 0x7000935cac | 0x220 | 1 | uses "Failed to join async match %s - %s " | string in the body |
| 0x7000935ee0 | 0x174 | 1 | logs 'Joining solo game session' and builds join request | body read (batch 077) |
| 0x7000936054 | 0x138 | 1 | uses "Joining solo game session %s " | string in the body |
| 0x70009361ec | 0xc | 0 | uses "CChallengeModuleSetupAsyncMatch" | string in the body |
| 0x70009361fc | 0xc | 0 | uses "CChallengeModuleSetupAsyncOnboardingMatch" | string in the body |
| 0x700093620c | 0xc | 0 | uses "CChallengeModuleSetupAsyncOnboardingCardgameMatch" | string in the body |
| 0x700093621c | 0xc | 0 | uses "CChallengeModuleSetupAsyncUnrankedMatch" | string in the body |
| 0x700093622c | 0xc | 0 | uses "CChallengeModuleSetupAsyncRankedCardgameMatch" | string in the body |
| 0x700093623c | 0xc | 0 | uses "CChallengeModuleSetupAsyncUnrankedCardgameMatch" | string in the body |
| 0x700093624c | 0xc | 0 | uses "CChallengeModuleSetupAsyncDebugMatch" | string in the body |
| 0x7000936270 | 0xc | 0 | uses "CChallengeModuleSetupAsyncJoin" | string in the body |
| 0x70009362e0 | 0x6c | 0 | virtual destructor: calls f_70008f5de8 then free | body read (batch 077) |
| 0x700093634c | 0xc | 0 | uses "CChallengeModuleSetupSoloGameJoin" | string in the body |
| 0x7000936358 | 0xc | 0 | uses "CChallengeModuleDiscoverAsyncMatch" | string in the body |
| 0x7000936370 | 0xc | 0 | uses "CChallengeModuleJoinAsyncMatch" | string in the body |
| 0x70009363e8 | 0x6c | 0 | virtual destructor: clears +0xff0 pointer, frees object | body read (batch 077) |
| 0x7000936454 | 0xc | 0 | uses "CChallengeModuleJoinSoloGame" | string in the body |
| 0x7000936470 | 0x134 | 1 | uses "RSTICK_TEAM_NAME" | string in the body |
| 0x70009365a4 | 0xa0 | 0 | checks x2, calls free-agent round helper f_70008ec97c | body read (batch 077) |
| 0x7000936644 | 0x68 | 0 | uses "league_player_id" | string in the body |
| 0x70009366ac | 0x48 | 0 | uses "Exiting League Office and resetting ID " | string in the body |
| 0x70009367e4 | 0x3c | 0 | loads stats.bin via f_70009a34ac then runs league reset | body read (batch 077) |
| 0x7000936820 | 0x390 | 0 | iterates players, builds '%s%d/player.xml' paths | body read (batch 077) |
| 0x7000936c4c | 0x24 | 0 | virtual destructor: calls f_7000936bec then free | body read (batch 077) |
| 0x7000936f70 | 0x190 | 1 | uses "League Mug Download list is too large. Removing last player ID[%d]. " | string in the body |
| 0x7000937100 | 0x190 | 1 | uses "League Mug Download list is too large. Removing last Coach ID[%d]. " | string in the body |
| 0x70009373a8 | 0x68 | 23 | uses "Leagues" | string in the body |
| 0x70009376e0 | 0x6b0 | 2 | uses "oop_fielding_ability" | string in the body |
| 0x7000937d90 | 0x6a4 | 2 | uses "commissioner_platform_id" | string in the body |
| 0x7000938434 | 0xd0 | 1 | compares range +0x8, memmoves, builds 'Leagues' string | body read (batch 077) |
| 0x7000938504 | 0xc | 1 | uses "Leagues" | string in the body |
| 0x70009392d8 | 0x60 | 1 | handles platform session left: f_7000939338, f_700093d7ec | body read (batch 077) |
| 0x7000939338 | 0x424 | 1 | uses "CPartyManager::OnPlatformSessionLeft : Migrate not initiated " | string in the body |
| 0x70009397ac | 0x84 | 1 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x7000939830 | 0x74 | 1 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x70009398a4 | 0xa8 | 1 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x7000939a5c | 0x150 | 4 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x7000939e10 | 0x148 | 1 | uses "CPartyManager::ConnectConductor : connecting to conductor server %s:%d" | string in the body |
| 0x7000939f58 | 0x184 | 1 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093a0dc | 0x2ac | 1 | uses "CPartyManager::StartCreate : Parameters event call failed. " | string in the body |
| 0x700093a388 | 0x2b0 | 1 | id +0x48 lookup then hex-format via f_7001538a18 | body read (batch 077) |
| 0x700093a638 | 0x1fc | 1 | id +0x48 lookup, hex-format via f_7001538a18 | body read (batch 077) |
| 0x700093a834 | 0x30c | 1 | uses "CPartyManager::StartJoin : Parameters event call failed. " | string in the body |
| 0x700093ac10 | 0x48c | 1 | uses "CPartyManager::StartMigrate : Parameters event call failed. " | string in the body |
| 0x700093b09c | 0xe4 | 0 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093b1a8 | 0x190 | 0 | uses "CPartyManager::OnPartyConnect : Successfully joined party. " | string in the body |
| 0x700093b338 | 0x74 | 0 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093b498 | 0x8c | 0 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093b54c | 0xc8 | 0 | frees list at +0x60 after clearing vtable pointer | body read (batch 077) |
| 0x700093b614 | 0x8c | 0 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093b6a0 | 0x84 | 0 | uses "CPartyManager::ChangeState %s => %s " | string in the body |
| 0x700093b8fc | 0x58 | 3 | recursively frees binary tree nodes and their payloads | body read (batch 077) |
| 0x700093ca70 | 0xb4 | 0 | uses "[CPartySession] Setting as disconnected due to olClient failure %d " | string in the body |
| 0x700093cb24 | 0x2e4 | 0 | uses "[CPartySession] Party is now %s " | string in the body |
| 0x700093ce08 | 0x238 | 1 | uses "[CPartySession] Sent party session request " | string in the body |
| 0x700093d1ac | 0x144 | 1 | uses "[CPartySession] Party creation succeeded. Party Id: %s " | string in the body |
| 0x700093d2f0 | 0x1b0 | 1 | uses "[CPartySession] Party join succeeded. Party Id: %s " | string in the body |
| 0x700093d4a0 | 0x284 | 1 | party member change: removes voice chat member via f_70018cc528 | body read (batch 077) |
| 0x700093d7ec | 0x130 | 1 | uses "[CPartySession] Setting as disconnected because we didn't get a sessio" | string in the body |
| 0x700093df94 | 0x1c | 1 | uses "vector" | string in the body |
| 0x700093e488 | 0x14 | 4 | uses "vector" | string in the body |
| 0x700093eae4 | 0x158 | 1 | uses "RANDOM POOL SEEDS %lx %lx " | string in the body |
| 0x700093ed1c | 0xe4 | 1 | uses "RANDOM POOL SEEDS %lx %lx " | string in the body |
| 0x700093f730 | 0x100 | 2 | locks +0x10 and lazily initializes statics via guarded init | body read (batch 077) |
| 0x700093f830 | 0xf8 | 2 | locks +0x10, guarded static init, fills array +0x238 | body read (batch 077) |
| 0x700093f928 | 0x60 | 0 | uses "CNetSoloGame : Async match join progress - (%d) %s " | string in the body |

</details>
<details>
<summary>0x7000940000 – 0x700097ffff · 161 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70009401f0 | 0xd14 | 1 | uses "CNetSoloGame : Failed to fetch roster player %d from cache " | string in the body |
| 0x70009419bc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000941dcc | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000942fa0 | 0xf4 | 4 | destroys table at +0x410 via f_70008f59ac then frees | body read (batch 077) |
| 0x70009439bc | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000943c64 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000943cd8 | 0x58 | 1 | uses "^^^^^ CPerkManager ctor " | string in the body |
| 0x7000943e60 | 0xc4 | 2 | uses "^^^^^ CPerkManager ~tor " | string in the body |
| 0x7000943f24 | 0x2c | 0 | destroys perk manager via f_7000943e60 then f_7001541118 | body read (batch 077) |
| 0x7000943f50 | 0x50 | 10 | creates singleton perk manager at +0xf40 via f_7000943cd8 | body read (batch 077) |
| 0x70009440d0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000944c34 | 0x10 | 0 | uses "Koth session connection established! " | string in the body |
| 0x7000944c44 | 0x10 | 0 | uses "Koth session connection failed! " | string in the body |
| 0x7000944c54 | 0x48 | 0 | uses "Koth player %s(%u-%llx) %s! " | string in the body |
| 0x70009454a0 | 0x228 | 1 | uses "%s Disconnected." | string in the body |
| 0x70009456c8 | 0x138 | 1 | handles disconnect: logs '%s Disconnected.', calls f_7000945800 | body read (batch 077) |
| 0x7000945800 | 0x24c | 1 | copies profile name string, references 'XBLWEB' | body read (batch 077) |
| 0x7000946b60 | 0xd0 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000946ca0 | 0xa8 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000946dd8 | 0x48 | 1 | guards profile +0x318, calls f_7000a355a8 (invalid time played) | body read (batch 077) |
| 0x7000946e68 | 0xe8 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000948f70 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000949280 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000949578 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70009498b0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000949a08 | 0xc | 0 | uses "AsyncChallenge" | string in the body |
| 0x7000949b94 | 0xbc | 2 | counts 0x18-byte records at +0x68, lazy static init | body read (batch 077) |
| 0x700094a328 | 0x14 | 2 | uses "vector" | string in the body |
| 0x700094a480 | 0xc | 0 | uses "AsyncController" | string in the body |
| 0x700094a494 | 0x38 | 4 | uses "ASYNC: ForceRefresh was called! " | string in the body |
| 0x700094bd74 | 0x7c | 0 | uses "ASYNC: Gave up waiting for match list. " | string in the body |
| 0x700094bdf0 | 0x270 | 0 | uses "ASYNC: Forfeit response: %s " | string in the body |
| 0x700094c580 | 0x190 | 1 | uses "ASYNC: Viewed score response indicates that the match %s complete " | string in the body |
| 0x700094c710 | 0x120 | 1 | uses "ASYNC: Is valid response indicates that the match %s valid " | string in the body |
| 0x700094c830 | 0x120 | 1 | uses "ASYNC: Received match nudge response " | string in the body |
| 0x700094ece4 | 0x1c | 4 | uses "vector" | string in the body |
| 0x700094f668 | 0x14 | 2 | uses "vector" | string in the body |
| 0x700094fe00 | 0x434 | 0 | uses "ASYNC: Received status with %d points and %d total points " | string in the body |
| 0x7000950238 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000950450 | 0x40 | 1 | lock wrapper calling expiry pass f_7000950490 for +0x28 | body read (batch 078) |
| 0x7000950490 | 0x180 | 1 | uses "CRosterCache: Expiring entry %d. %d entries remain. " | string in the body |
| 0x70009508a0 | 0x2c0 | 1 | uses "dummy" | string in the body |
| 0x7000951068 | 0x58 | 4 | registers roster completion via f_70009510c0, stores result at +0x10 | body read (batch 078) |
| 0x70009510c0 | 0x318 | 1 | uses "CRosterCache: Adding completion for roster player id %d " | string in the body |
| 0x7000951890 | 0x500 | 2 | uses "nMultisampleStateSetAlphaToCoverageEnable" | string in the body |
| 0x7000952460 | 0x500 | 1 | uses "nMultisampleStateSetAlphaToCoverageEnable" | string in the body |
| 0x7000952960 | 0x230 | 1 | uses "CRosterCache: processing add of roster player %d " | string in the body |
| 0x7000952b90 | 0xf0 | 0 | uses "CRosterCache: Received roster player id %d " | string in the body |
| 0x7000952c80 | 0x2c0 | 2 | uses "CRosterCache: Waiting for %d entries. Pending IDs: %s " | string in the body |
| 0x7000952f40 | 0xf0 | 0 | uses "CRosterCache: Received roster player id %d " | string in the body |
| 0x7000953220 | 0x1e8 | 0 | uses "CRosterCache: processed %u / %u results, %u not found. " | string in the body |
| 0x7000953aec | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000953b58 | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000953bd0 | 0xc | 0 | uses "Rosters" | string in the body |
| 0x7000954c00 | 0x630 | 3 | uses "AWAY %d " | string in the body |
| 0x7000955330 | 0x240 | 0 | uses "[%d] num( %d )  id( %d ) " | string in the body |
| 0x7000955570 | 0x1f0 | 1 | uses "orID=%d (0x%x) Line number=%d" | string in the body |
| 0x7000956090 | 0xc4 | 2 | loads career stat totals via f_700183a360 into entry | body read (batch 078) |
| 0x7000956318 | 0x98 | 0 | uses "m_pProfile" | string in the body |
| 0x70009563b0 | 0x13c | 0 | uses "m_pStatsTripleA" | string in the body |
| 0x700095654c | 0x98 | 0 | uses "m_pOffseasonData" | string in the body |
| 0x70009565ec | 0xa0 | 0 | uses "m_pCareerStats" | string in the body |
| 0x700095668c | 0x98 | 0 | uses "m_pCareerStatTotals" | string in the body |
| 0x700095672c | 0x98 | 0 | uses "m_pRecentGames" | string in the body |
| 0x70009567c4 | 0x98 | 0 | uses "m_pMatchupStats" | string in the body |
| 0x700095686c | 0x1b0 | 0 | uses "m_nPlayerNum" | string in the body |
| 0x7000956ab0 | 0x98 | 0 | uses "m_pAccessories" | string in the body |
| 0x7000956b48 | 0x98 | 0 | uses "m_pAppearance" | string in the body |
| 0x7000956be0 | 0x98 | 0 | uses "m_pAttr" | string in the body |
| 0x7000956c78 | 0x98 | 0 | uses "m_anims" | string in the body |
| 0x7000956d10 | 0x98 | 0 | uses "m_audio" | string in the body |
| 0x7000956da8 | 0x98 | 0 | uses "m_contract" | string in the body |
| 0x7000956e40 | 0x98 | 0 | uses "m_playerFlags" | string in the body |
| 0x7000956ed8 | 0x98 | 0 | uses "m_quirks" | string in the body |
| 0x7000956f70 | 0x98 | 0 | uses "m_stanceData" | string in the body |
| 0x7000957008 | 0xc4 | 0 | uses "m_nPosition" | string in the body |
| 0x70009570cc | 0x81c | 1 | uses "m_nMLBServiceDaysThisSeason" | string in the body |
| 0x70009578e8 | 0x5f4 | 1 | uses "m_nDatabaseIndex" | string in the body |
| 0x7000957edc | 0x1e8 | 1 | uses "m_nInjuryDate" | string in the body |
| 0x70009580c4 | 0x688 | 1 | uses "m_nPrevRule5Org" | string in the body |
| 0x700095874c | 0x2c24 | 1 | uses "s, id: %d num: %d player team: %d my team: %d " | string in the body |
| 0x700095b370 | 0xc0 | 0 | uses "m_firstName" | string in the body |
| 0x700095b434 | 0xc90 | 0 | uses "m_nCatcherShinGuard" | string in the body |
| 0x700095c0c4 | 0x1e4 | 1 | uses "m_nBat" | string in the body |
| 0x700095c2a8 | 0x23f0 | 1 | uses "m_nWristBracesPattern" | string in the body |
| 0x700095e698 | 0x135c | 0 | uses "m_nAccessoryColors" | string in the body |
| 0x700095fe24 | 0x1e8 | 0 | uses "m_nCurrentSkinEffect" | string in the body |
| 0x700096000c | 0x1a38 | 1 | uses "m_nCollarboneScale" | string in the body |
| 0x7000961a44 | 0xeb8 | 0 | uses "m_nFacialHairLength_0" | string in the body |
| 0x70009628fc | 0x21d0 | 1 | uses "m_appearanceValues" | string in the body |
| 0x7000964acc | 0x19a8 | 0 | uses "m_nFacialHairStyle" | string in the body |
| 0x7000966544 | 0x3c | 0 | uses "m_pPitcherAttr" | string in the body |
| 0x7000966580 | 0x510 | 0 | uses "m_nBattingPercentFlyGroundBall" | string in the body |
| 0x7000966a90 | 0x1514 | 1 | uses "m_nDragBuntingAbility" | string in the body |
| 0x7000967fa4 | 0x1170 | 0 | uses "m_nHitZoneRight0" | string in the body |
| 0x7000969114 | 0x180 | 1 | uses "m_nPitchTypes" | string in the body |
| 0x7000969294 | 0x4ec | 0 | uses "m_nPitcherAttributes" | string in the body |
| 0x700096985c | 0x318 | 0 | uses "m_nHomeRunRight" | string in the body |
| 0x7000969b74 | 0x7a0 | 1 | uses "m_nCloserEntrance" | string in the body |
| 0x700096a468 | 0xe8 | 0 | uses "m_nBatterWalkupMusicStartIndex" | string in the body |
| 0x700096a550 | 0xec | 1 | uses "m_nBatterWalkupMusicIndex" | string in the body |
| 0x700096a640 | 0x1e8 | 0 | uses "m_nType" | string in the body |
| 0x700096a828 | 0x408 | 1 | uses "m_nContractLength" | string in the body |
| 0x700096ac30 | 0x394 | 1 | uses "m_nTotalSalary" | string in the body |
| 0x700096b00c | 0xbdc | 0 | uses "m_bWorldBaseballClassic" | string in the body |
| 0x700096bc68 | 0x1350 | 0 | uses "m_nBreakingBallHitter" | string in the body |
| 0x700096d030 | 0x31c | 0 | uses "m_nForwardFootOffsetX" | string in the body |
| 0x700096d680 | 0xa0 | 0 | uses "m_pPitchingStats" | string in the body |
| 0x700096d720 | 0x1f64 | 0 | uses "m_atBatsThisMonthRHP" | string in the body |
| 0x700096f684 | 0xdc4 | 0 | uses "m_runsBattedIn" | string in the body |
| 0x700097044c | 0x2a28 | 0 | uses "ng as disconnected because we didn't get a session response " | string in the body |
| 0x7000972e74 | 0x1010 | 0 | uses "m_earnedRunsHome" | string in the body |
| 0x7000973f88 | 0x98 | 0 | uses "m_offers" | string in the body |
| 0x7000974020 | 0x318 | 0 | uses "m_nRetirementReason" | string in the body |
| 0x7000974338 | 0x23c | 1 | uses "m_bProvidesDraftCompensation" | string in the body |
| 0x7000974574 | 0x1b0 | 1 | uses "m_nArbitrationDate" | string in the body |
| 0x7000974724 | 0x1b0 | 1 | uses "m_nPrevSalary" | string in the body |
| 0x70009748d4 | 0x1b0 | 1 | uses "m_nArbitrationOffer" | string in the body |
| 0x7000974a84 | 0x78 | 1 | uses "m_nAttributeProgression" | string in the body |
| 0x7000974b00 | 0x98 | 0 | uses "m_contract" | string in the body |
| 0x7000974b98 | 0x1b0 | 0 | uses "m_nOrg" | string in the body |
| 0x7000974d48 | 0x1b0 | 1 | uses "m_nAge" | string in the body |
| 0x7000974ef8 | 0x1b0 | 1 | uses "m_fInterest" | string in the body |
| 0x70009750ac | 0x98 | 0 | uses "m_awards" | string in the body |
| 0x7000975144 | 0x720 | 0 | uses "m_nIntentionalWalks" | string in the body |
| 0x7000975864 | 0x438 | 0 | uses "m_nPitchingStrikeouts" | string in the body |
| 0x7000975ca0 | 0x1020 | 0 | uses "m_nALRelieverOfTheYear" | string in the body |
| 0x7000976dd0 | 0x18a0 | 0 | uses "m_nIntentionalWalks" | string in the body |
| 0x7000978670 | 0x2d4 | 0 | uses "m_nInningsPitched" | string in the body |
| 0x7000978948 | 0x98 | 0 | uses "m_singleGameData" | string in the body |
| 0x70009789e4 | 0x5a8 | 0 | uses "m_nPitchingStrikeouts" | string in the body |
| 0x7000978f90 | 0x29c | 0 | uses "m_nDatabaseIndex" | string in the body |
| 0x7000979278 | 0x248 | 1 | uses "league.enter_game" | string in the body |
| 0x70009794c0 | 0x740 | 0 | uses "SinglesMissionProgress" | string in the body |
| 0x7000979c00 | 0x278 | 19 | uses "zjp=========================STARTING SERVICE [%s]=====================" | string in the body |
| 0x7000979e78 | 0x200 | 2 | uses "raids.start_node" | string in the body |
| 0x700097a078 | 0x124 | 1 | uses "coachs_run.enter_stadium_game" | string in the body |
| 0x700097a19c | 0x2e4 | 2 | uses "challenge.post_stats" | string in the body |
| 0x700097a480 | 0x200 | 1 | uses "challenge.view_leaderboard" | string in the body |
| 0x700097a680 | 0x420 | 0 | uses "perfect_perfects" | string in the body |
| 0x700097aaa0 | 0xa98 | 1 | uses "is_coachs_run_moment" | string in the body |
| 0x700097b538 | 0x12c | 2 | uses "textures.texture" | string in the body |
| 0x700097b664 | 0x8c | 0 | uses "textures" | string in the body |
| 0x700097b6f0 | 0x224 | 1 | uses "telemetry.get_params" | string in the body |
| 0x700097b914 | 0x78 | 0 | uses "response" | string in the body |
| 0x700097b98c | 0x24c | 1 | uses "telemetry.get_survey" | string in the body |
| 0x700097bbd8 | 0x35c | 1 | uses "foundSurvey" | string in the body |
| 0x700097bf34 | 0x10c | 2 | uses "player.get_player_settings" | string in the body |
| 0x700097c040 | 0xe4 | 0 | uses "CGameServicesMLB::OnGetPlayerSettings " | string in the body |
| 0x700097c124 | 0x158 | 1 | uses "player.set_player_settings" | string in the body |
| 0x700097c27c | 0x10 | 0 | uses "CGameServicesMLB::OnSetPlayerSettings " | string in the body |
| 0x700097c28c | 0x138 | 1 | uses "program.all_progress" | string in the body |
| 0x700097c3c4 | 0x9c | 0 | uses "debug service response %s " | string in the body |
| 0x700097c460 | 0x14c | 1 | uses "msstore.update_user_purchase_service_id" | string in the body |
| 0x700097c5ac | 0x134 | 2 | uses "show_shop_product.redeem_all" | string in the body |
| 0x700097c6e4 | 0x124 | 1 | uses "arena_mini_season.start_game" | string in the body |
| 0x700097c808 | 0x3bc | 1 | uses "arena_mini_season.score_cpu_game" | string in the body |
| 0x700097cbc4 | 0x16c | 1 | uses "async.view_item_cards" | string in the body |
| 0x700097d4d0 | 0x250 | 1 | uses "Server roster is outdated, canceling auto load. " | string in the body |
| 0x700097ea20 | 0x70 | 2 | registers player fields: jersey number, flags, contract length | body read (batch 078) |
| 0x700097ea90 | 0x30a0 | 1 | uses "original_jersey_number" | string in the body |

</details>
<details>
<summary>0x7000980000 – 0x70009bffff · 158 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000981b30 | 0x2a0 | 1 | uses "player_flags" | string in the body |
| 0x7000981dd0 | 0x5d0 | 1 | uses "anim_home_run_celeb" | string in the body |
| 0x70009823a0 | 0x4b0 | 2 | uses "contract_length" | string in the body |
| 0x70009829c0 | 0xd00 | 2 | uses "bs_forward_foot_offset_x" | string in the body |
| 0x70009836c0 | 0x1fe0 | 1 | uses "FACE_HAIR_STYLE" | string in the body |
| 0x70009856a0 | 0x4290 | 2 | uses "BaserunningWristGuardHands" | string in the body |
| 0x7000989930 | 0x2c00 | 1 | uses "BAT_PRC_L_FIELD" | string in the body |
| 0x700098c530 | 0xaa40 | 2 | uses "AT_BATS_TMON_RHP" | string in the body |
| 0x7000996f70 | 0x2c80 | 1 | uses "CAUGHT_STEALING" | string in the body |
| 0x700099a030 | 0x148 | 12 | uses "Failed to read %s from transform source!" | string in the body |
| 0x700099b548 | 0x14 | 11 | uses "vector" | string in the body |
| 0x70009a2dc0 | 0x58 | 0 | clears +0xc then calls CLiveRosterEngine FetchLatestRosterInfo | body read (batch 079) |
| 0x70009a2e18 | 0xf4 | 0 | uses "DEFAULT_ROSTERS" | string in the body |
| 0x70009a2f24 | 0x48 | 1 | uses "LRE_FetchLatestRosterAndSaveArgs" | string in the body |
| 0x70009a2f74 | 0x538 | 6 | uses "CLiveRosterEngine::FetchLatestRosterInfo completed " | string in the body |
| 0x70009a34ac | 0x2b0 | 23 | uses "Problem reading stats.bin! " | string in the body |
| 0x70009a375c | 0x100 | 2 | uses "[0]CLiveRosterEngine::CheckRoster returning 0 " | string in the body |
| 0x70009a385c | 0x140 | 8 | uses "CLiveRosterEngine::LoadRosterFileFromDisk roster %s state is %d... try" | string in the body |
| 0x70009a399c | 0xe0 | 1 | uses "CLiveRosterEngine::PumpRosterDownload completed " | string in the body |
| 0x70009a3a7c | 0x260 | 3 | uses "CLiveRosterEngine::ActivateRosterFile executing (%s) " | string in the body |
| 0x70009a3cdc | 0xe0 | 1 | uses "LIVE_ROSTERS" | string in the body |
| 0x70009a3dfc | 0x64 | 1 | uses "ForceAdvance" | string in the body |
| 0x70009a3ee4 | 0x1e0 | 1 | when +0x30 nonzero, uses GetCurrentThread then f_7000aa617c | body read (batch 079) |
| 0x70009a46bc | 0x158 | 0 | uses "FRIEND LIST: %s friend list changed request. " | string in the body |
| 0x70009a4910 | 0x198 | 0 | uses "seasons.get_season_teams_info" | string in the body |
| 0x70009a4aa8 | 0x174 | 0 | uses "CNetPlayer::OnAuthEvent: valid account token retrived. " | string in the body |
| 0x70009a52fc | 0x1b8 | 1 | uses "CNetPlayer::UpdateIdle : Bypassing authentication due to valid token. " | string in the body |
| 0x70009a55a8 | 0x354 | 1 | uses "Time since last input %f" | string in the body |
| 0x70009a5954 | 0xa0 | 3 | uses "CNetPlayer::ForceDisconnect was called! " | string in the body |
| 0x70009a5f0c | 0x1b4 | 2 | uses "FRIEND LIST: %s friend list request. " | string in the body |
| 0x70009a60c0 | 0x4e0 | 0 | uses "FRIEND LIST: START PROCESSING " | string in the body |
| 0x70009a6960 | 0x30c | 3 | uses "BLOCK LIST: %s block list request. " | string in the body |
| 0x70009a6e58 | 0x68 | 3 | on +0xc0 subobject calls f_70009b2a54, f_70009b8cd8, CrossPlay check | body read (batch 079) |
| 0x70009a6ec0 | 0xac | 12 | one-time init guarded by __cxa_guard_acquire around +0xf98 | body read (batch 079) |
| 0x70009a71ec | 0x154 | 1 | uses "CNetPlayer::ConnectConductorSession : connecting to conductor server %" | string in the body |
| 0x70009a7340 | 0x114 | 1 | uses "CNetPlayer::UpdateWaitConductorConnect : timed out waiting for conduct" | string in the body |
| 0x70009a7454 | 0x300 | 1 | uses "CNetPlayer::ConnectServiceSession : connecting to service server %s:%d" | string in the body |
| 0x70009a7754 | 0xac | 1 | uses "CNetPlayer::UpdateWaitServiceConnect : timed out waiting for service c" | string in the body |
| 0x70009a7800 | 0x9c | 0 | uses "CNetPlayer::OnConductorAnswer : A null endpoint or plugin id was speci" | string in the body |
| 0x70009a78e0 | 0x170 | 0 | uses "BLOCK LIST: START PROCESSING " | string in the body |
| 0x70009a7a50 | 0x110 | 1 | walks block list vector, calls CNetPlayer CreateAccount f_70009a7b60 | body read (batch 079) |
| 0x70009a7b60 | 0x20 | 2 | uses "CNetPlayer::CreateAccount : Null parameters event encountered. " | string in the body |
| 0x70009a7ba0 | 0x5fc | 0 | uses "esRTTSOutroRecap" | string in the body |
| 0x70009a89b8 | 0x14 | 4 | uses "vector" | string in the body |
| 0x70009a922c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70009a9aa4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70009a9c8c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009a9d00 | 0x490 | 0 | uses "FDI Proxy: Not calling callback due to server error response: %s " | string in the body |
| 0x70009aa190 | 0x4c0 | 1 | uses "h_user_id=%d&env=%s&is_online=%d&item_id=%s&game_year=%s" | string in the body |
| 0x70009aa650 | 0x4c0 | 1 | uses "h_user_id=%d&env=%s&is_online=%d&item_id=%s&game_year=%s" | string in the body |
| 0x70009aab10 | 0x540 | 1 | uses "slugging_percentage_percentile" | string in the body |
| 0x70009ab050 | 0x3d0 | 1 | uses "innings_pitched_percentile" | string in the body |
| 0x70009ab420 | 0x1a0 | 3 | uses "get_LiveGameStats" | string in the body |
| 0x70009ab5c0 | 0x3b0 | 1 | uses "away_pitcher_num" | string in the body |
| 0x70009ab970 | 0x180 | 2 | uses "Trigger120MinuteSurvey" | string in the body |
| 0x70009abb00 | 0x240 | 1 | uses "h_user_id=%d&survey_type=%s" | string in the body |
| 0x70009abd40 | 0x13c | 1 | telemetry survey: checks f_70009ac428 then calls f_70009ac46c | body read (batch 079) |
| 0x70009abf50 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009abf64 | 0x14 | 2 | uses "vector" | string in the body |
| 0x70009abf78 | 0x18 | 2 | uses "vector" | string in the body |
| 0x70009ac138 | 0x2f0 | 0 | uses "Got user survey selection: %d " | string in the body |
| 0x70009acdec | 0xc | 0 | uses "SeasonController" | string in the body |
| 0x70009acfc0 | 0x730 | 0 | uses "Abandon of season %u completed with result %d " | string in the body |
| 0x70009adb10 | 0x110 | 1 | uses "Scout of season %u area %u completed with result %d " | string in the body |
| 0x70009adc20 | 0x1a0 | 1 | uses "Scout of season %u area %u location %u idx %u completed with result %d" | string in the body |
| 0x70009af5f0 | 0x20 | 5 | uses "vector" | string in the body |
| 0x70009af8a4 | 0x1c | 4 | uses "vector" | string in the body |
| 0x70009affa4 | 0x14 | 3 | uses "vector" | string in the body |
| 0x70009affb8 | 0x14 | 6 | uses "vector" | string in the body |
| 0x70009affcc | 0x14 | 4 | uses "vector" | string in the body |
| 0x70009affe0 | 0x20 | 5 | uses "vector" | string in the body |
| 0x70009b1c7c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009b24ac | 0x24 | 1 | calls f_70009b24d0 then tail-calls auth SetState f_70009b25b8 | body read (batch 079) |
| 0x70009b24d0 | 0xe8 | 1 | uses "CNetPlayerAuth::SetState : %s => %s. " | string in the body |
| 0x70009b25b8 | 0x230 | 1 | uses "CNetPlayerAuth::SetState : %s => %s. " | string in the body |
| 0x70009b27f8 | 0x11c | 1 | uses "unhandled state" | string in the body |
| 0x70009b2914 | 0x9c | 7 | uses "CNetPlayerAuth::SetState : %s => %s. " | string in the body |
| 0x70009b2a9c | 0x188 | 1 | uses "CNetPlayerAuth::UpdateIdle : connecting to authentication server %s:%d" | string in the body |
| 0x70009b2c24 | 0x274 | 1 | uses "CNetPlayerAuth::SetState : %s => %s. " | string in the body |
| 0x70009b2e98 | 0x464 | 1 | uses "CNetPlayerAuth::OnAuthComplete : mode: %d, auth state: %d " | string in the body |
| 0x70009b333c | 0x1cc | 1 | uses "unhandled state" | string in the body |
| 0x70009b3508 | 0x1c4 | 1 | uses "unhandled state" | string in the body |
| 0x70009b36d4 | 0x80 | 1 | uses "CNetPlayerAuth::SetState : %s => %s. " | string in the body |
| 0x70009b3760 | 0xb4 | 4 | reads user name at +0x228, calls RecoverMLBTSUsername f_70009b3814 | body read (batch 079) |
| 0x70009b3814 | 0x10c | 2 | uses "RecoverMLBTSUsername" | string in the body |
| 0x70009b3920 | 0x10c | 1 | uses "ResetMLBTSPassword" | string in the body |
| 0x70009b3a2c | 0x120 | 1 | uses "ChangePassword" | string in the body |
| 0x70009b4f7c | 0x74 | 1 | calls f_70009b7c80, virtual +0x100, then msstore update f_700097c460 | body read (batch 079) |
| 0x70009b5194 | 0x14 | 7 | uses "vector" | string in the body |
| 0x70009b526c | 0x14 | 3 | uses "vector" | string in the body |
| 0x70009b59b8 | 0x324 | 14 | uses "CNETDOWNLOAD: Buffer External Size: [%u] [Pointer:%p] " | string in the body |
| 0x70009b5cdc | 0x20 | 10 | uses "CNETDOWNLOAD: External Buffer Set[Buffer:%p][Size:%d] " | string in the body |
| 0x70009b5cfc | 0x20 | 4 | uses "CNETDOWNLOAD: Internal Buffer Set[Buffer:%p][Size:%d] " | string in the body |
| 0x70009b5dfc | 0x294 | 1 | uses "CNETDOWNLOAD: Downloaded File[Size:%u] " | string in the body |
| 0x70009b60f8 | 0x78 | 1 | initialises platform layer with nn::nifm handles, calls f_700151eb2c | body read (batch 079) |
| 0x70009b61c0 | 0x30 | 0 | tail-calls aligned allocator f_700055a820 (MemAlign) | body read (batch 079) |
| 0x70009b620c | 0x74 | 1 | allocates 0x110-byte object, calls server.select parser f_70009b6520 | body read (batch 079) |
| 0x70009b628c | 0x184 | 1 | uses "COnline" | string in the body |
| 0x70009b643c | 0xe4 | 2 | constructor: vtable from +0x418, calls server.select parser f_70009b6520 | body read (batch 079) |
| 0x70009b6520 | 0x3d4 | 2 | uses "server.select" | string in the body |
| 0x70009b6a54 | 0x84 | 2 | uses "COMMENCING NETWORK BURNDOWN! RESETTING TO SC_SERVER_DNS_STABLE " | string in the body |
| 0x70009b74d4 | 0x10c | 1 | resolves session then calls CNetPlayer CreateAccount f_70009a7b60 | body read (batch 079) |
| 0x70009b7640 | 0x434 | 1 | uses "server=" | string in the body |
| 0x70009b7a74 | 0xdc | 1 | one-time guarded comparison of value at +0xed0/+0x88 | body read (batch 079) |
| 0x70009b8a9c | 0x23c | 1 | uses "build_version" | string in the body |
| 0x70009b9140 | 0xfc | 2 | uses "COMMENCING NETWORK BURNDOWN! RESETTING TO SC_SERVER_DNS_STABLE " | string in the body |
| 0x70009b92b0 | 0xb4 | 25 | uses "CNetHeap pool buddy 1." | string in the body |
| 0x70009ba200 | 0xa0 | 3 | copies the string at +0xcc into the caller buffer with strncpy | body read (batch 080) |
| 0x70009ba2a0 | 0xa0 | 3 | copies the string at +0xcc into the caller buffer with strncpy | body read (batch 080) |
| 0x70009ba340 | 0x1e0 | 1 | decodes a buffer using key helper f_70009ba520 and alphabet f_7001539cf0 | body read (batch 080) |
| 0x70009ba520 | 0x120 | 2 | uses "S2&*K!9G&UaxuK8n&p@Dec6resYu%A823CcwG$Mv$zpQXc7@nqavSc$z^^x6*7%@" | string in the body |
| 0x70009ba640 | 0x1e0 | 3 | decodes a buffer using key helper f_70009ba520 and alphabet f_7001539e10 | body read (batch 080) |
| 0x70009bad58 | 0x178 | 1 | uses "UpdateConnectingProgress" | string in the body |
| 0x70009baed0 | 0x4e0 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bb3b0 | 0x11c | 1 | uses "kInitiateForceExitNetDlg" | string in the body |
| 0x70009bb4cc | 0xf8 | 1 | reads +0x348, builds NetDialogs, transitions state via f_70009bd880 | body read (batch 080) |
| 0x70009bb5c4 | 0x16c | 1 | uses "[CNetSessionManager] : Invalid platform pointer encountered! " | string in the body |
| 0x70009bb730 | 0x10c | 1 | uses "[CNetSessionManager] : auth mode: %d " | string in the body |
| 0x70009bb83c | 0x308 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bbb44 | 0x218 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bbd5c | 0x210 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bbf6c | 0x1e4 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bc150 | 0x4b0 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bc600 | 0x1c0 | 2 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bc7c0 | 0xf0 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bc8b0 | 0x88 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bc938 | 0x1c0 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bcaf8 | 0xf0 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bcbe8 | 0xf4 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bccdc | 0x204 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bcee0 | 0x17c | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bd05c | 0x134 | 1 | uses "[CNetSessionManager] : Invalid COnline pointer encountered! " | string in the body |
| 0x70009bd190 | 0x204 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bd394 | 0x434 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bd7c8 | 0xb8 | 1 | uses "[CNetSessionManager] %s: ForceExit fire success " | string in the body |
| 0x70009bd880 | 0x2cc | 35 | uses "[CNetSessionManager] : Transitioning from state %s to %s " | string in the body |
| 0x70009bdb4c | 0x2d8 | 1 | uses "deeplink" | string in the body |
| 0x70009bde24 | 0x4c | 1 | uses "[CNetSessionManager] : Encountered invalid request to complete mismatc" | string in the body |
| 0x70009bde70 | 0x110 | 0 | uses "ProcessDeferredContexts" | string in the body |
| 0x70009bdf80 | 0xd4 | 1 | uses "ProcessDeferredContexts" | string in the body |
| 0x70009be054 | 0x4c | 0 | uses "OnExitNetDlg" | string in the body |
| 0x70009be180 | 0x10c | 1 | reads +0xed0, calls f_70009c019c, tails state transition 0x15/0x1c | body read (batch 080) |
| 0x70009be28c | 0x88 | 0 | uses "[CNetSessionManager] : %s " | string in the body |
| 0x70009be324 | 0xc | 0 | clears byte +0x79 and transitions to state 0x20 | body read (batch 080) |
| 0x70009be350 | 0x10 | 0 | sets byte +0x79 to 1 and transitions to state 0x20 | body read (batch 080) |
| 0x70009be360 | 0x5b4 | 0 | uses "[CNetSessionManager] : %s called in invalid state %s! " | string in the body |
| 0x70009be918 | 0xd8 | 0 | uses "[CNetSessionManager] : %s " | string in the body |
| 0x70009be9f0 | 0x17c | 0 | uses "QueuePendingEntitlementsCheck" | string in the body |
| 0x70009bebac | 0xfc | 1 | uses "[CNetSessionManager] %s: ShowNetworkErrorDialog success " | string in the body |
| 0x70009bef7c | 0x14 | 2 | uses "vector" | string in the body |
| 0x70009bf010 | 0x40 | 1 | uses "frontend/servers_local.xml" | string in the body |
| 0x70009bf050 | 0x3dc | 2 | uses "maintenance_loc" | string in the body |
| 0x70009bf514 | 0xdc | 1 | uses "config.mlb.mlbtheshow.net" | string in the body |
| 0x70009bf5f0 | 0x178 | 1 | uses "Selected Server: %s " | string in the body |
| 0x70009bf768 | 0xc0 | 2 | uses "Selected Server: %s " | string in the body |
| 0x70009bf828 | 0x5c | 1 | uses "bypass" | string in the body |
| 0x70009bf884 | 0xa8 | 2 | uses "prod" | string in the body |
| 0x70009bfe70 | 0x1b8 | 0 | uses "development" | string in the body |

</details>
<details>
<summary>0x70009c0000 – 0x70009fffff · 276 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x70009c0040 | 0x15c | 0 | uses "frontend/servers_local.xml" | string in the body |
| 0x70009c0710 | 0x20 | 4 | uses "vector" | string in the body |
| 0x70009c0cb4 | 0xfc | 1 | uses "client_trust.txt" | string in the body |
| 0x70009c0f10 | 0x3ec | 1 | uses "CCertDownloader: Attempting to download %s " | string in the body |
| 0x70009c1324 | 0x1b8 | 0 | uses "CCertDownloader: Got NULL or zero length response " | string in the body |
| 0x70009c1508 | 0x128 | 1 | lazy singleton init guarded by __cxa_guard_acquire, reads +0xc80/+0xc88 | body read (batch 080) |
| 0x70009c1ad0 | 0x4c | 2 | destructor: installs vtable from +0x5a0 and frees the +0x10 pointer | body read (batch 080) |
| 0x70009c1d50 | 0xd0 | 1 | uses "ARENALOGIC" | string in the body |
| 0x70009c1e20 | 0x6c0 | 0 | uses "CURRENT_LIST_IDX" | string in the body |
| 0x70009c2514 | 0x24 | 0 | deleting destructor: calls f_70009c2510 then frees | body read (batch 080) |
| 0x70009c2538 | 0x264 | 1 | uses "DiamondDynasty" | string in the body |
| 0x70009c279c | 0x3e4 | 0 | parses key/value text with strcmp and atof into a container | body read (batch 080) |
| 0x70009c2c80 | 0xc0 | 2 | compares two small-string objects with memcmp | body read (batch 080) |
| 0x70009c2d40 | 0xacc | 0 | uses "utliff" | string in the body |
| 0x70009c380c | 0xc | 1 | uses "OnlineQueryView" | string in the body |
| 0x70009c396c | 0x50 | 1 | allocates a 0x1360-byte online pool view via f_70009d3c20 | body read (batch 080) |
| 0x70009c39bc | 0x64 | 1 | uses "SHUTTING DOWN ONLINEQUERYVIEW " | string in the body |
| 0x70009c3a30 | 0xf64 | 1 | uses "BESTUSERNAME_HAS_INVALID_CHARS" | string in the body |
| 0x70009c4994 | 0x108 | 0 | uses "ATT_SCREEN: New roster popup. " | string in the body |
| 0x70009c4ad0 | 0x2c4 | 2 | uses "OnlineQueryView::ClearOnlineControllers m_eHostCancel = kCancelCancel " | string in the body |
| 0x70009c4d94 | 0x74 | 0 | uses "Network Reboot Complete " | string in the body |
| 0x70009c4e40 | 0x8c | 0 | checks the roster through f_70009a375c after f_70009d5390/f_70008dc780 | body read (batch 080) |
| 0x70009c4ecc | 0x50 | 0 | sets byte +0xcf1 and dispatches event 0x23 on stats.bin read | body read (batch 080) |
| 0x70009c4f1c | 0x6c | 0 | uses "Live Roster" | string in the body |
| 0x70009c4fdc | 0x58 | 0 | uses "lock" | string in the body |
| 0x70009c50b0 | 0xb8c | 0 | uses "continue" | string in the body |
| 0x70009c5d74 | 0x128 | 0 | compares a name with two string tables via strcmp, returns 6 | body read (batch 080) |
| 0x70009c6014 | 0x5c | 0 | uses "has_payout" | string in the body |
| 0x70009c6070 | 0x20 | 0 | runs f_70009b7c80 then the redeem_all script command | body read (batch 080) |
| 0x70009c6090 | 0x174 | 0 | uses "entitlements_array" | string in the body |
| 0x70009c6204 | 0x180 | 0 | uses "OnlineQueryView::WaitSync COMPLETE2 %d " | string in the body |
| 0x70009c6384 | 0x24 | 0 | uses "OnlineQueryView::Flush " | string in the body |
| 0x70009c63a8 | 0x3b0 | 0 | uses "OnlineQueryView::CancelReady m_ePeerCancel = kCancelling " | string in the body |
| 0x70009c6854 | 0xcc | 0 | converts the first argument with atoi and strlen into a saved value | body read (batch 080) |
| 0x70009c6920 | 0x1c4 | 0 | parses a name/value pair with strcmp and atoi into the config object | body read (batch 080) |
| 0x70009c6ae4 | 0x24 | 1 | calls LoadRosterFileFromDisk on the +0x290 object with NULL | body read (batch 080) |
| 0x70009c6b28 | 0x38 | 0 | uses "StartCertDownload was called " | string in the body |
| 0x70009c6cd0 | 0xb4 | 0 | stores atoi(argument) at +0xd50 and reads +0xd60 | body read (batch 080) |
| 0x70009c6e18 | 0x15c | 0 | parses an unsigned 64-bit value with strtoull into the config | body read (batch 080) |
| 0x70009c7230 | 0x328 | 1 | uses ". Redirecting to standard master voice. " | string in the body |
| 0x70009c75f8 | 0x1c8 | 0 | uses "entry" | string in the body |
| 0x70009c77c0 | 0x430 | 1 | uses "entry" | string in the body |
| 0x70009c7bf0 | 0x2b0 | 0 | uses "entry" | string in the body |
| 0x70009c7ea0 | 0x258 | 0 | uses "utliff" | string in the body |
| 0x70009c80f8 | 0x268 | 1 | uses "entry[%d]" | string in the body |
| 0x70009c8360 | 0x218 | 1 | uses "entry" | string in the body |
| 0x70009c8578 | 0x1dc | 1 | uses "value" | string in the body |
| 0x70009c8754 | 0x1e0 | 1 | uses "value" | string in the body |
| 0x70009c8934 | 0x21c | 1 | uses "value" | string in the body |
| 0x70009c8b50 | 0x21c | 1 | uses "value" | string in the body |
| 0x70009c8d6c | 0x21c | 1 | uses "value" | string in the body |
| 0x70009c8f88 | 0x234 | 1 | uses "value" | string in the body |
| 0x70009c91bc | 0x224 | 1 | uses "value" | string in the body |
| 0x70009c978c | 0x2b4 | 0 | uses "OnlineQueryView" | string in the body |
| 0x70009c9e40 | 0x2a0 | 0 | converts a script argument with atoi then applies f_70007df6f8/f_70007dbe00 | body read (batch 080) |
| 0x70009cb84c | 0x174 | 1 | atoi plus basic_string handling: parses an integer string field | body read (batch 080) |
| 0x70009cb9c0 | 0x298 | 0 | parses an integer and a basic_string into the config | body read (batch 080) |
| 0x70009cbd28 | 0x68 | 0 | invokes a slot on the +0xd70 object and logs a focus failure | body read (batch 080) |
| 0x70009cbe2c | 0xb0 | 0 | parses an integer argument and applies f_7000aa6248 and f_70004c79c0 | body read (batch 080) |
| 0x70009cbedc | 0xb8 | 0 | uses "normal" | string in the body |
| 0x70009cbf94 | 0x64 | 0 | converts an argument with atoi and passes it to f_7000a31784 | body read (batch 080) |
| 0x70009cbff8 | 0x70 | 0 | atoi argument into f_7000a31798 and clears byte +0x69e | body read (batch 080) |
| 0x70009cc068 | 0xb8 | 0 | uses "clear" | string in the body |
| 0x70009cc120 | 0x2d8 | 0 | parses a string argument with atoi then calls f_70008e0510 | body read (batch 080) |
| 0x70009cc3f8 | 0x33c | 0 | uses "sec_positions" | string in the body |
| 0x70009cc734 | 0x138 | 0 | uses "value" | string in the body |
| 0x70009cc86c | 0xf4 | 0 | uses "value" | string in the body |
| 0x70009cc960 | 0xf4 | 0 | uses "value" | string in the body |
| 0x70009cca54 | 0xd4 | 0 | uses "value" | string in the body |
| 0x70009ccbcc | 0xac | 0 | uses "value" | string in the body |
| 0x70009ccc78 | 0x384 | 0 | large argument parser: atoi and basic_string into a container | body read (batch 080) |
| 0x70009ccffc | 0xb24 | 1 | uses ".secondary_saturation]" | string in the body |
| 0x70009cdb20 | 0x560 | 0 | uses "No matching value for %s, not sending telemetry " | string in the body |
| 0x70009ce080 | 0x994 | 0 | uses "Your entry must be between %d and %d characters long." | string in the body |
| 0x70009cea14 | 0x90 | 1 | validates a string entry via f_700088fec0/f_700089067c and changes focus | body read (batch 080) |
| 0x70009ceae0 | 0xc8 | 0 | validates an option index (out-of-range message) then sets the option | body read (batch 080) |
| 0x70009cebc8 | 0xb4 | 0 | converts one argument with atoi then calls f_70008bbd80 | body read (batch 080) |
| 0x70009cec7c | 0xb4 | 0 | converts one argument with atoi then calls f_70008bbd80 (second variant) | body read (batch 080) |
| 0x70009ced30 | 0x144 | 0 | uses "RIGHT" | string in the body |
| 0x70009cee74 | 0x174 | 0 | uses "RIGHT" | string in the body |
| 0x70009cefe8 | 0x48 | 0 | optional argument through atoi into f_70005e6b40 | body read (batch 080) |
| 0x70009cf060 | 0x58 | 0 | reads the singleton via f_70008dc780 and stores atoi(argument) | body read (batch 080) |
| 0x70009cf0b8 | 0x11c | 0 | parses an argument string into the f_70008dc780 object via atoi | body read (batch 080) |
| 0x70009cf1d4 | 0x11c | 1 | parses an argument string into the f_70008dc780 object via atoi | body read (batch 080) |
| 0x70009cf948 | 0x364 | 0 | uses "Current dynamic panel index %d and destination %d " | string in the body |
| 0x70009cfcac | 0x34 | 0 | stores atoi(argument) at +0xe60 | body read (batch 080) |
| 0x70009cfce0 | 0x67c | 0 | uses "destination_index" | string in the body |
| 0x70009d0570 | 0xe4 | 1 | uses "Trying to update invalid profile type[%d]" | string in the body |
| 0x70009d066c | 0x3b4 | 0 | uses "FileLoadAndStash Complete. sFileType[%s] sFileSystem[%s] sFilePathAndN" | string in the body |
| 0x70009d0a28 | 0x1f0 | 0 | uses "SessionId" | string in the body |
| 0x70009d0c50 | 0x1f0 | 0 | uses "Challenge_Failed" | string in the body |
| 0x70009d0ef8 | 0x94 | 0 | uses "MatchId" | string in the body |
| 0x70009d10e4 | 0x80 | 0 | uses "false" | string in the body |
| 0x70009d1164 | 0x64 | 0 | case-insensitive compare with a literal table, result stored at +0xee8 | body read (batch 080) |
| 0x70009d1228 | 0x90 | 0 | when the co-op lobby is in state 4, calls the CoOpLobby methods | body read (batch 080) |
| 0x70009d12b8 | 0x60 | 0 | CoOpLobby state-4 check then f_7000b72594 and f_7000b7302c | body read (batch 080) |
| 0x70009d1318 | 0xcc | 0 | atoi argument into the CoOpLobby via f_7000b70a20 | body read (batch 080) |
| 0x70009d13e4 | 0x5c | 0 | CoOpLobby state-4 check then f_7000b70e5c | body read (batch 080) |
| 0x70009d1440 | 0x6c | 0 | CoOpLobby state-4 check then f_7000b70e54 and f_7000b74020 | body read (batch 080) |
| 0x70009d14ac | 0x50 | 0 | returns whether the CoOpLobby field +0x104 equals 5.0 | body read (batch 080) |
| 0x70009d15c0 | 0x7c | 0 | CoOpLobby helper passing two arguments to f_7000b6e1f4 | body read (batch 080) |
| 0x70009d163c | 0x58 | 0 | CoOpLobby state-4 gate then reads one of its fields | body read (batch 080) |
| 0x70009d1694 | 0x80 | 0 | on CoOpLobby state 4, exits the screen via f_7000b7302c/f_70009d9234 | body read (batch 080) |
| 0x70009d1748 | 0xc4 | 0 | starts the Co-Op find-opponents flow when the lobby is state 4 | body read (batch 080) |
| 0x70009d1974 | 0x1bc | 0 | uses "ScreenSet is null for %d to call CallGroup %s " | string in the body |
| 0x70009d1b30 | 0x1d8 | 0 | uses "GenerateRandomNum" | string in the body |
| 0x70009d1d08 | 0x220 | 0 | uses "OnlineQueryView" | string in the body |
| 0x70009d1fb0 | 0x1f0 | 0 | uses "json parse failed for %s " | string in the body |
| 0x70009d21a0 | 0x54 | 0 | uses "content_update_type" | string in the body |
| 0x70009d21f4 | 0x24c | 0 | uses "playnow_settings" | string in the body |
| 0x70009d2440 | 0xe8 | 0 | uses "news_items.item[%d].screen_duration" | string in the body |
| 0x70009d2528 | 0x358 | 0 | uses "pitcher_rotation" | string in the body |
| 0x70009d2880 | 0x3c | 0 | uses "team_id" | string in the body |
| 0x70009d28bc | 0xb8 | 0 | uses "platform" | string in the body |
| 0x70009d2974 | 0x1e0 | 0 | uses "event_type_string" | string in the body |
| 0x70009d2b60 | 0x108 | 0 | uses "mission_id" | string in the body |
| 0x70009d2c68 | 0x94 | 0 | uses "InventoryView START" | string in the body |
| 0x70009d2cfc | 0x158 | 0 | uses "InventoryClient START" | string in the body |
| 0x70009d2e54 | 0xa0 | 0 | uses "league_game_id" | string in the body |
| 0x70009d2ef4 | 0x9c | 0 | uses "SCREEN_TEX" | string in the body |
| 0x70009d2f90 | 0x360 | 0 | uses "platform_product_id" | string in the body |
| 0x70009d32f0 | 0x124 | 0 | uses "new_tile_ids" | string in the body |
| 0x70009d3430 | 0x200 | 0 | uses "grp_luid" | string in the body |
| 0x70009d3630 | 0x2c8 | 0 | uses "item_ids" | string in the body |
| 0x70009d38f8 | 0x90 | 1 | uses "valid_seconds" | string in the body |
| 0x70009d3988 | 0x90 | 0 | uses "valid_seconds" | string in the body |
| 0x70009d3a18 | 0xa8 | 0 | uses "DD_TEAM_INFO" | string in the body |
| 0x70009d3ac0 | 0x5c | 0 | uses "OnlineQueryView" | string in the body |
| 0x70009d3b1c | 0x104 | 0 | uses "Program_Group_Name" | string in the body |
| 0x70009d3c20 | 0x388 | 1 | uses "ONLINE POOL[%d] - %s " | string in the body |
| 0x70009d3ff0 | 0x570 | 2 | uses "ONLINE POOL[%d] - %s " | string in the body |
| 0x70009d46a0 | 0x4cc | 1 | uses "About to result object this text length of %u: %s" | string in the body |
| 0x70009d4b6c | 0x58 | 4 | uses "OnlineQueryView::SetHostReadyState[%d] ==> Old: %s New: %s Peer: %s " | string in the body |
| 0x70009d4bc4 | 0x58 | 3 | uses "OnlineQueryView::SetPeerReadyState[%d] ==> Old: %s New: %s Host: %s " | string in the body |
| 0x70009d4c1c | 0x8c | 11 | uses "value" | string in the body |
| 0x70009d4d04 | 0xcc | 6 | uses "last call mem delta  : %d " | string in the body |
| 0x70009d4dd0 | 0x550 | 1 | uses "ArchetypeItems" | string in the body |
| 0x70009d57c0 | 0x58 | 3 | uses "Network Reboot Complete " | string in the body |
| 0x70009d5824 | 0x1f44 | 2 | uses "s: In front end: %s, bail reconnect: %s " | string in the body |
| 0x70009d7940 | 0x8e4 | 1 | uses "OnlineQueryView::SetHostReadyState[%d] ==> Old: %s New: %s Peer: %s " | string in the body |
| 0x70009d83a4 | 0x358 | 2 | uses "news_items.item[%d].screen_duration" | string in the body |
| 0x70009d86fc | 0x2d4 | 1 | uses "dynamic_tiles.view_mobile" | string in the body |
| 0x70009d89d0 | 0x3ac | 1 | uses "CONNECTION WITH OPPONENT LOST! " | string in the body |
| 0x70009d8d7c | 0x468 | 2 | uses "OnlineQueryView::ProcessUIEvent Changed from screen %x to %x " | string in the body |
| 0x70009d9670 | 0x1fc | 0 | uses "Service" | string in the body |
| 0x70009d986c | 0x158 | 2 | checks flag +0xcf0 then builds the dd_NavDimaondDynasty_BETA path | body read (batch 081) |
| 0x70009d99c4 | 0x390 | 1 | uses "dd_NavDimaondDynasty_BETA" | string in the body |
| 0x70009d9d5c | 0x4f4 | 1 | uses "Online\Leagues\lg_Events" | string in the body |
| 0x70009da680 | 0xf0 | 1 | uses "ol_ChallengeInviteRequest" | string in the body |
| 0x70009da770 | 0x3ec | 0 | uses "OnlineQueryView::OnScreenEnter m_eHostCancel = kCancelCancel " | string in the body |
| 0x70009dab5c | 0x24c | 2 | uses "GameBoot" | string in the body |
| 0x70009dada8 | 0x100 | 1 | uses "Keyboard" | string in the body |
| 0x70009daea8 | 0x14c | 0 | uses "In RTTS, %s %s %s" | string in the body |
| 0x70009daff4 | 0x2c | 0 | uses "In PostSeason" | string in the body |
| 0x70009db020 | 0x2b0 | 0 | uses "In Franchise, %s, %s, %d-%d, %s in %s." | string in the body |
| 0x70009db7f8 | 0x108 | 3 | uses "bail_screen" | string in the body |
| 0x70009db900 | 0x710 | 0 | uses " with the organization" | string in the body |
| 0x70009dc608 | 0xcc | 0 | uses "OnlineQueryView::ReceiveUIEvent Event %d Controller %d Screen %x " | string in the body |
| 0x70009dc6d4 | 0x1f0 | 0 | uses "OnlineQueryView::OnEvent[%d] Event %d Controller %d Screen %x " | string in the body |
| 0x70009dc920 | 0x90 | 41 | uses "value" | string in the body |
| 0x70009dcad0 | 0x70 | 4 | uses "value" | string in the body |
| 0x70009dcb40 | 0x230 | 1 | uses "%s_%s%d" | string in the body |
| 0x70009dd5d8 | 0xc | 0 | uses "OnlineQueryView" | string in the body |
| 0x70009dd5e4 | 0xc | 0 | uses "OnlineQueryView" | string in the body |
| 0x70009ded50 | 0x1b4 | 3 | __1::uniform_int_distribution | exported symbol |
| 0x70009df600 | 0x7b8 | 2 | uses "captain_id" | string in the body |
| 0x70009e0110 | 0x4c0 | 1 | builds a CoOpLobby request once f_70008dc780 returns an object | body read (batch 081) |
| 0x70009e071c | 0xe6c | 1 | uses "CompletedTransactions" | string in the body |
| 0x70009e1680 | 0x290 | 0 | uses "Friend Request" | string in the body |
| 0x70009e1910 | 0x330 | 1 | uses "ASYNC: Received match update notification, forcing refresh. " | string in the body |
| 0x70009e1c40 | 0x670 | 1 | uses "Friend Request" | string in the body |
| 0x70009e22b0 | 0x220 | 1 | uses "OnlinePlatform" | string in the body |
| 0x70009e24d0 | 0x40c | 1 | uses "sender_platform_id" | string in the body |
| 0x70009e28dc | 0x140 | 1 | uses "stubs_platform" | string in the body |
| 0x70009e2a1c | 0x178 | 1 | uses "system_error_category" | string in the body |
| 0x70009e2f10 | 0x20 | 5 | uses "vector" | string in the body |
| 0x70009e3154 | 0x48 | 2 | uses "Iconbar:Online icons are shown " | string in the body |
| 0x70009e319c | 0x38 | 1 | uses "Iconbar:Regular screen sets are now set to shown " | string in the body |
| 0x70009e31d4 | 0xa4 | 1 | uses "Iconbar:Online icons are unselected " | string in the body |
| 0x70009e33d8 | 0x1e4 | 1 | uses "ONLINE SIMULATION: kSimCheckedInAway " | string in the body |
| 0x70009e35bc | 0xc | 0 | uses "COnlineSimulator" | string in the body |
| 0x70009e36f0 | 0xcc | 0 | uses "arena_quests.fight" | string in the body |
| 0x70009e37bc | 0x150 | 0 | uses "skill_level" | string in the body |
| 0x70009e390c | 0x94 | 1 | vtable slot 3: checks +0x24 mode 4 and runs the service | body read (batch 081) |
| 0x70009e39a4 | 0xc | 0 | uses "CChallengeModuleConquestFight" | string in the body |
| 0x70009e39b0 | 0xc | 0 | uses "CChallengeModuleSimulate" | string in the body |
| 0x70009e39bc | 0xc | 0 | uses "CChallengeModuleSync" | string in the body |
| 0x70009e3a90 | 0x300 | 1 | uses "retractableRoof" | string in the body |
| 0x70009e3d90 | 0x188 | 2 | uses "retractableRoof" | string in the body |
| 0x70009e4164 | 0x128 | 1 | guards on the +0x20 flag then parses the CNETDOWNLOAD buffer | body read (batch 081) |
| 0x70009e428c | 0x25c | 1 | uses "currently_under_maintenance" | string in the body |
| 0x70009e4650 | 0x174 | 3 | hex-encodes and sends the mobile auto-login request via f_70009e47c4 | body read (batch 081) |
| 0x70009e47c4 | 0x15c | 5 | once-guarded init running string escaping and reading +0xc80/+0xc88 | body read (batch 081) |
| 0x70009e4a30 | 0x240 | 1 | hex-encodes the request built from the +0x8 vector | body read (batch 081) |
| 0x70009e504c | 0x318 | 1 | parses a device-info JSON document with atomic refcounts at +0xc80/+0xc88 | body read (batch 081) |
| 0x70009e53f0 | 0x3f0 | 1 | uses "CDeviceInfo::ParseJsonData : json parse failed for %s " | string in the body |
| 0x70009e57e0 | 0x310 | 2 | uses "nvalid escape sequence" | string in the body |
| 0x70009e5fe8 | 0x18 | 3 | uses "vector" | string in the body |
| 0x70009e6458 | 0x1b8 | 2 | uses "CPluginAuth::RegisterAccount: session not connected " | string in the body |
| 0x70009e6610 | 0x7c | 2 | uses "CPluginAuth::SetState %s => %s " | string in the body |
| 0x70009e668c | 0x15c | 2 | uses "CPluginAuth::Login: session not connected " | string in the body |
| 0x70009e67e8 | 0x170 | 1 | uses "CPluginAuth::RecoverMLBTSUsername: session not connected " | string in the body |
| 0x70009e6958 | 0x170 | 1 | uses "CPluginAuth::RecoverMLBTSUsername: session not connected " | string in the body |
| 0x70009e6ac8 | 0x18c | 1 | uses "CPluginAuth::RecoverMLBTSUsername: session not connected " | string in the body |
| 0x70009e6cf0 | 0x54 | 0 | uses "CPluginAuth::SetState %s => %s " | string in the body |
| 0x70009e6d44 | 0x5c | 0 | uses "CPluginAuth::SetState %s => %s " | string in the body |
| 0x70009e6da0 | 0xc5c | 0 | uses "unhandled state" | string in the body |
| 0x70009e79fc | 0x44 | 1 | uses "CPluginAuth::NotifyComplete : invoking OnComplete " | string in the body |
| 0x70009e7c18 | 0x2c8 | 0 | uses "unhandled state" | string in the body |
| 0x70009e7fb4 | 0xe5c | 0 | uses "unhandled state" | string in the body |
| 0x70009e8e10 | 0x374 | 1 | uses "AttemptLinkDevice2Mlbts" | string in the body |
| 0x70009e92c0 | 0x424 | 1 | uses "CPluginAuth::SaveCredentialsToDevice: CDeviceInfo is null " | string in the body |
| 0x70009e9790 | 0x390 | 2 | uses "CPluginAuth::SendMobileAutoLogin : RSAEncrypt failed " | string in the body |
| 0x70009e9b20 | 0x490 | 2 | uses "unhandled state" | string in the body |
| 0x70009e9fd8 | 0xc8 | 1 | selects the com.playstation.pc_as_mobile plugin using the id at +0x58 | body read (batch 081) |
| 0x70009ea208 | 0x3a8 | 0 | uses "unhandled state" | string in the body |
| 0x70009ea5b0 | 0x64c | 3 | uses "com.playstation.pc_as_mobile" | string in the body |
| 0x70009ec328 | 0x2a4 | 0 | uses "Failed to send the challenge request to the server." | string in the body |
| 0x70009ec5d0 | 0x1f0 | 1 | hex-encodes the challenge message from +0xa38 and sends it | body read (batch 081) |
| 0x70009ecd58 | 0x27c | 1 | formats the challenge request text with snprintf before sending | body read (batch 081) |
| 0x70009ecfd4 | 0x200 | 1 | formats a request with snprintf and appends it via f_70009ef660 | body read (batch 081) |
| 0x70009ed5f0 | 0x74 | 0 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009ed664 | 0x84 | 0 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009ed6e8 | 0x308 | 0 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009edd2c | 0x10c | 2 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009ee2d0 | 0x420 | 1 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009eea48 | 0x68 | 1 | uses "[CPluginChallenge] State changed to %s " | string in the body |
| 0x70009efda4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70009f00c4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x70009f00e0 | 0x1d0 | 4 | uses "[CHAT] Sending %u byte message to type %u target %lu " | string in the body |
| 0x70009f02b0 | 0x118 | 10 | uses "[CHAT] Sending %u byte message to type %u target %lu " | string in the body |
| 0x70009f100c | 0x288 | 2 | uses "Failed to send Conductor Query to Server. Try checking message/buffer " | string in the body |
| 0x70009f2410 | 0xa90 | 4 | collects entries and sorts them with qsort | body read (batch 081) |
| 0x70009f33c8 | 0xd0 | 2 | sends a chat message: stores the type at +0x68 then transmits | body read (batch 081) |
| 0x70009f3498 | 0x68 | 1 | builds the 8-byte chat header from +0x68 and logs it | body read (batch 081) |
| 0x70009f3550 | 0x118 | 1 | parses the string with strlen and atoi, returning the buffer | body read (batch 081) |
| 0x70009f4014 | 0x10 | 0 | uses "HRD session connection established! " | string in the body |
| 0x70009f4024 | 0x10 | 0 | uses "HRD session connection failed! " | string in the body |
| 0x70009f4034 | 0x48 | 0 | uses "HRD player %s(%u-%llx) %s! " | string in the body |
| 0x70009f5b90 | 0x230 | 1 | uses "%s Disconnected." | string in the body |
| 0x70009f5efc | 0x1a4 | 1 | logs the %s Disconnected. message and tears down the connection | body read (batch 081) |
| 0x70009f60a0 | 0x258 | 1 | builds XBLWEB auth string via strlen and memmove | body read (batch 082) |
| 0x70009f65b0 | 0x1c4 | 1 | builds XBLWEB string using flags +0x62 and +0x63 | body read (batch 082) |
| 0x70009f8128 | 0x78 | 2 | auth event handler reading object +0x10 via f_70014f4a70 | body read (batch 082) |
| 0x70009f847c | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009f858c | 0xc | 0 | uses "Service" | string in the body |
| 0x70009f85c0 | 0x330 | 6 | uses "Failed to send Service Request to Server. Try checking message/buffer " | string in the body |
| 0x70009f88f0 | 0x180 | 4 | uses "Failed to send Service Request to Server. Try checking message/buffer " | string in the body |
| 0x70009f9eb4 | 0x68 | 1 | uses "^^^^^ CRaidManager ctor " | string in the body |
| 0x70009f9f1c | 0x70 | 1 | uses "^^^^^ CRaidManager ~tor " | string in the body |
| 0x70009f9f8c | 0x84 | 3 | uses "^^^^^ CRaidManager::ExitCurrentRaid : not in game session, no need to " | string in the body |
| 0x70009fa010 | 0x2a0 | 2 | CRaidManager teardown walking +0x8..+0x10 list | body read (batch 082) |
| 0x70009fa2b0 | 0x2c | 0 | calls CRaidManager destructor then operator delete f_7001541118 | body read (batch 082) |
| 0x70009fa2dc | 0x50 | 4 | replaces pointer at +0x70 with new CRaidManager | body read (batch 082) |
| 0x70009fa364 | 0x8c | 1 | uses "InProgressRaids" | string in the body |
| 0x70009fa3f0 | 0x3e0 | 1 | uses "CoverTexture" | string in the body |
| 0x70009fac10 | 0x5d8 | 2 | uses "boss_score_player_pre" | string in the body |
| 0x70009fb1e8 | 0x218 | 2 | uses "RAID_PLAYERS" | string in the body |
| 0x70009fb400 | 0x860 | 2 | uses "player_reward" | string in the body |
| 0x70009fbc60 | 0x10a0 | 3 | uses "quick_sell_value" | string in the body |
| 0x70009fcd00 | 0x258 | 1 | uses "RaidProgress" | string in the body |
| 0x70009fcfc4 | 0x3cc | 1 | uses ",%lu" | string in the body |
| 0x70009fd3b0 | 0x850 | 1 | uses "score_modifier" | string in the body |
| 0x70009fdc00 | 0x160 | 1 | uses "MomentId" | string in the body |
| 0x70009fddac | 0x158 | 0 | RemovePlayer: finds player via f_70009b69f8, then f_7000a000b0 | body read (batch 082) |
| 0x70009fdf04 | 0x17c | 1 | uses "^^^^^ RaidGameSession::AddPlayer : player joined: %lu %s! " | string in the body |
| 0x70009fe080 | 0x18c | 2 | uses "^^^^^ RaidGameSession::RemovePlayer : player missing from session play" | string in the body |
| 0x70009fe20c | 0x4c | 1 | uses "^^^^^ RaidGameSession::OnConnect : connected to game session " | string in the body |
| 0x70009fe258 | 0x38 | 0 | OnDisconnect: clears state, tail-calls f_7000944024 | body read (batch 082) |
| 0x70009fe290 | 0xd0 | 2 | uses "^^^^^ RaidGameSession::OnDisconnect : disconnected from game session " | string in the body |
| 0x70009fe360 | 0x278 | 2 | uses "Perk Id[%d] was not found " | string in the body |
| 0x70009fedf4 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009ff178 | 0x18 | 1 | uses "vector" | string in the body |
| 0x70009ff190 | 0x2a4 | 1 | AddPlayer: copies player record with memmove, grows vector | body read (batch 082) |
| 0x70009ff434 | 0x14 | 1 | uses "vector" | string in the body |
| 0x70009ff4ec | 0x54 | 1 | uses "Raid Moment has user starting score higher than CPU, which is a proble" | string in the body |

</details>
<details>
<summary>0x7000a00000 – 0x7000a3ffff · 127 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000a00308 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000a07d2c | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000a07f40 | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000a082ac | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000a08600 | 0x14 | 4 | uses "vector" | string in the body |
| 0x7000a088d0 | 0x7b0 | 1 | formats names into game-log text via f_7001844100 | body read (batch 082) |
| 0x7000a0a630 | 0x17b0 | 1 | uses "%d,%d,%d" | string in the body |
| 0x7000a0bf30 | 0x240 | 1 | builds score-poster request with INV_ANON and posts it | body read (batch 082) |
| 0x7000a0c620 | 0x718 | 1 | uses "%s%s, PH-%s" | string in the body |
| 0x7000a0ce20 | 0x300 | 1 | uses "%c - Batted for %s in the %s." | string in the body |
| 0x7000a0d120 | 0x300 | 1 | uses "%d - Ran for %s in the %s." | string in the body |
| 0x7000a0d420 | 0x920 | 1 | uses " (W, %d-%d)" | string in the body |
| 0x7000a0dd40 | 0x180 | 2 | uses "%d.%d" | string in the body |
| 0x7000a0dec0 | 0xd20 | 1 | uses "%s %d (%d)%s " | string in the body |
| 0x7000a0f08c | 0x290 | 3 | uses "SCORE POSTER FAILED TO POST! FAILED TRANSACTIONS[%d] NP[%s] " | string in the body |
| 0x7000a0f390 | 0xc20 | 5 | uses "No game log for simulated games." | string in the body |
| 0x7000a12970 | 0x6f4 | 30 | uses "Could not run service[%s] due to an invalid service plugin " | string in the body |
| 0x7000a13064 | 0x234 | 1 | uses "LoadPrototypeResponse()%s" | string in the body |
| 0x7000a13298 | 0x418 | 0 | uses "ONLINE POOL[%d] - %s " | string in the body |
| 0x7000a136ec | 0x38 | 3 | CContentDownloader::Cancel looks up then calls f_70009f8ba0 | body read (batch 082) |
| 0x7000a166f0 | 0x1050 | 2 | uses "reward_item_id" | string in the body |
| 0x7000a17e10 | 0x6e8 | 3 | uses "On Base" | string in the body |
| 0x7000a1b27c | 0x5e4 | 2 | uses "USER WIN" | string in the body |
| 0x7000a1bba0 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a1d3d4 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a1d7a4 | 0x8c | 1 | texture download start: calls f_7000a1dd40 ReadTexturesDiskOnline | body read (batch 083) |
| 0x7000a1d830 | 0x510 | 1 | libwebp code | strings name the library |
| 0x7000a1dd40 | 0x4f0 | 1 | uses "ReadTexturesDiskOnline Start2 Texture Loader has [%u] Files! " | string in the body |
| 0x7000a1e404 | 0x3c | 2 | MD5-check state step: f_7000a1e440 then f_7000a1e700 | body read (batch 083) |
| 0x7000a1e440 | 0x2c0 | 1 | uses "kStateInit MD5 PASSED. State changed to kStateDisc " | string in the body |
| 0x7000a1e700 | 0x164 | 2 | download state machine error/advance via f_7000a210c0 | body read (batch 083) |
| 0x7000a1e864 | 0xe0 | 2 | texture compress path guarded by +0x60, calls f_700129da3c | body read (batch 083) |
| 0x7000a1ea20 | 0xc0 | 13 | decodes the downloaded image with libwebp then advances state | body read (batch 083) |
| 0x7000a1eae0 | 0x200 | 2 | uses "content_url" | string in the body |
| 0x7000a1f270 | 0x2d0 | 1 | uses "texture_cache.xml" | string in the body |
| 0x7000a1f7c0 | 0x350 | 2 | uses "==PRUNED! NAME[%s] SIZE[%u] NEW Total[%u] Size[%u] " | string in the body |
| 0x7000a1fb10 | 0xbb0 | 1 | libwebp code | strings name the library |
| 0x7000a206c0 | 0x6a0 | 1 | libwebp code | strings name the library |
| 0x7000a20d60 | 0x68 | 2 | thread-local init for TextureSet::s_bEnableAddToGlobalList, walks +0xeb8 | body read (batch 083) |
| 0x7000a20dc8 | 0x2f8 | 2 | uses "MD5 GENERATION FILE[%s] SIZE[%d] MD5[%s] VS TARGET[%s] " | string in the body |
| 0x7000a210c0 | 0x38c | 1 | uses "DOWNLOAD kStateError FOR [%s]. MARKING ENTRY AS ERROR. " | string in the body |
| 0x7000a216f8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000a22b80 | 0xe8 | 3 | uses "CFaceScanCache : Added scan %s. " | string in the body |
| 0x7000a22d20 | 0x284 | 1 | uses "CFaceScanCache : Loaded %u bytes for scan %s. " | string in the body |
| 0x7000a22fa4 | 0x11c | 3 | uses ".dat" | string in the body |
| 0x7000a23140 | 0x128 | 2 | queues a face-scan download through the CFaceScanCache helpers | body read (batch 083) |
| 0x7000a23268 | 0x10c | 1 | uses "CFaceScanCache : Queueing scan %s for download. " | string in the body |
| 0x7000a23374 | 0x184 | 1 | uses "CFaceScanCache : Unable to start download for scan %s. " | string in the body |
| 0x7000a234f8 | 0x280 | 1 | uses "CFaceScanCache : Failed to add scan %s to cache. " | string in the body |
| 0x7000a23778 | 0x26c | 1 | uses "player_creations" | string in the body |
| 0x7000a23bcc | 0x360 | 2 | uses "universalProfile" | string in the body |
| 0x7000a23f2c | 0x5f4 | 1 | uses "xp_grant_offensive_plate_appearance" | string in the body |
| 0x7000a24520 | 0x990 | 3 | uses "Any,Rookie,Veteran,All-Star,Hall of Fame,Legend,G.O.A.T." | string in the body |
| 0x7000a259a0 | 0xaf4 | 0 | uses "xp_grant_baserun_plate_appearance" | string in the body |
| 0x7000a26774 | 0xe4 | 1 | uses "UNIVERSAL PROFILE: VALUE[%d] " | string in the body |
| 0x7000a26c20 | 0x478 | 1 | uses "xp_grant_offensive_plate_appearance" | string in the body |
| 0x7000a27098 | 0x1e4 | 2 | uses "Attempting to add a grant(%s) that does not exist" | string in the body |
| 0x7000a27390 | 0x80c | 1 | uses "universal_profile" | string in the body |
| 0x7000a27b9c | 0x544 | 2 | uses "game_best_value" | string in the body |
| 0x7000a28118 | 0x108 | 3 | uses "response" | string in the body |
| 0x7000a28220 | 0x1880 | 1 | uses "universal_profile" | string in the body |
| 0x7000a29c74 | 0x250 | 2 | uses "client_currency_wallet_purchased" | string in the body |
| 0x7000a29ec4 | 0x8c | 1 | formats two ints into the text field at +0xa5b8 | body read (batch 083) |
| 0x7000a29f50 | 0x280 | 1 | uses "%d-%d" | string in the body |
| 0x7000a2f4c0 | 0x470 | 1 | uses "UNIVERSAL PROFILE: TRAININGMODE_INVALID " | string in the body |
| 0x7000a2ffb0 | 0x378 | 1 | profile banner update via f_7000a3a9c8, f_7000a3a7bc, f_7000a38b40 | body read (batch 083) |
| 0x7000a30390 | 0xa34 | 2 | uses "universal_profile" | string in the body |
| 0x7000a30dc4 | 0xec | 2 | uses "client_currency_wallet_purchased" | string in the body |
| 0x7000a310d0 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write COMPLETE " | string in the body |
| 0x7000a31100 | 0x130 | 6 | uses "UNIVERSAL PROFILE: ENDING ASYNC FILE NUM QUEUED {0} " | string in the body |
| 0x7000a31230 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write COMPLETE " | string in the body |
| 0x7000a31260 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write STOPPED " | string in the body |
| 0x7000a31290 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write STOPPED " | string in the body |
| 0x7000a312c0 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write FAILED " | string in the body |
| 0x7000a312f0 | 0x30 | 0 | uses "UNIVERSAL PROFILE async file write FAILED " | string in the body |
| 0x7000a314f0 | 0x258 | 3 | uses "category_name" | string in the body |
| 0x7000a317ec | 0x44 | 3 | uses "UNIVERSAL PROFILE: Client trigger mission vector is maxed out at 175 " | string in the body |
| 0x7000a319b0 | 0x2e0 | 2 | adds an entry to vector +0xa750, warns on empty name | body read (batch 083) |
| 0x7000a31e50 | 0x3b0 | 1 | uses "challenge_options" | string in the body |
| 0x7000a326d0 | 0x4b4 | 1 | uses "tendency_games" | string in the body |
| 0x7000a32b84 | 0x204 | 3 | uses "universal_profile.franchise_time" | string in the body |
| 0x7000a3357c | 0x284 | 2 | adds a tutorial entry, warns on empty via f_7000a3a844 | body read (batch 083) |
| 0x7000a33b78 | 0x178 | 2 | uses "Daily earned XP cap hit.  No more XP can be earned through gameplay fo" | string in the body |
| 0x7000a33cf0 | 0x660 | 1 | uses "Missing Value" | string in the body |
| 0x7000a355a8 | 0x12c | 1 | uses "UNIVERSAL PROFILE: Invalid Time played response from server " | string in the body |
| 0x7000a35700 | 0x61c | 1 | uses "No XP grants because the team was changed in game " | string in the body |
| 0x7000a36f84 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000a36f98 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000a37234 | 0x1c | 1 | uses "vector" | string in the body |
| 0x7000a37994 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000a37c7c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000a38390 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000a38608 | 0x18 | 3 | uses "vector" | string in the body |
| 0x7000a3a818 | 0x2c | 1 | stores the argument and the current time() at +0x8 | body read (batch 083) |
| 0x7000a3a844 | 0x80 | 2 | uses "UNIVERSAL PROFILE: Trying to add empty tutorial screen" | string in the body |
| 0x7000a3a8c4 | 0x80 | 2 | uses "UNIVERSAL PROFILE: Trying to add empty new tag" | string in the body |
| 0x7000a3a944 | 0x84 | 1 | uses "profilebanner_theshow_logo" | string in the body |
| 0x7000a3a9c8 | 0xb4 | 1 | uses "profilebanner_theshow_logo" | string in the body |
| 0x7000a3add0 | 0x310 | 1 | logs the universal_profile.view_vanity action then walks the list | body read (batch 083) |
| 0x7000a3b0e0 | 0x340 | 1 | uses "universal_profile.view_vanity" | string in the body |
| 0x7000a3b420 | 0x17c | 0 | uses "nameplate" | string in the body |
| 0x7000a3b7e0 | 0xe0 | 32 | uses "event_type" | string in the body |
| 0x7000a3b8c0 | 0x3ac | 1 | uses "autosave_directory" | string in the body |
| 0x7000a3bfd8 | 0x78 | 21 | guards on f_70009b69f8 then tails telemetry AllowEvent f_7000a3c050 | body read (batch 084) |
| 0x7000a3c050 | 0x140 | 13 | uses "Telemetry::AllowEvent [%s] : [%s] " | string in the body |
| 0x7000a3c390 | 0x358 | 1 | uses "events" | string in the body |
| 0x7000a3c7cc | 0x2b0 | 1 | uses "time_on_screen" | string in the body |
| 0x7000a3ca7c | 0x170 | 2 | uses "store_session_id" | string in the body |
| 0x7000a3cbec | 0x228 | 2 | uses "store_session_id" | string in the body |
| 0x7000a3ce14 | 0x248 | 2 | uses "store_session_id" | string in the body |
| 0x7000a3d05c | 0x1ac | 2 | uses "store_session_id" | string in the body |
| 0x7000a3d208 | 0x1a8 | 2 | uses "target_np_account_name" | string in the body |
| 0x7000a3d3b0 | 0x3c0 | 3 | uses "CommercePurchaseProduct" | string in the body |
| 0x7000a3d770 | 0x248 | 2 | uses "CommerceConsumeEntitlement" | string in the body |
| 0x7000a3d9bc | 0xc4 | 1 | uses "CrossPlay" | string in the body |
| 0x7000a3da80 | 0x118 | 1 | uses "ResumeFromSuspend" | string in the body |
| 0x7000a3db9c | 0x1f4 | 1 | uses "time_capsule_id" | string in the body |
| 0x7000a3dd90 | 0x38 | 4 | tests f_70000a7fa0 then tail-calls telemetry AllowEvent f_7000a3c050 | body read (batch 084) |
| 0x7000a3ddc8 | 0x12c | 1 | uses "all_events" | string in the body |
| 0x7000a3def4 | 0x4c | 2 | operator new[] for x0+0x20 and zeroes size field +0x14 | body read (batch 084) |
| 0x7000a3e374 | 0x44 | 1 | clears +0x34 then tails sync-catch logger f_7000a44550 | body read (batch 084) |
| 0x7000a3e3bc | 0x24 | 0 | deleting destructor: operator delete[] then free | body read (batch 084) |
| 0x7000a3e3e0 | 0xd0 | 10 | resumable body: switch on pc, memcpy, f_7000a3df40 | body read (batch 084) |
| 0x7000a3e4b0 | 0x29c | 0 | uses "0((((((((((((((((((((((((((((((((((0((((((((((((((((0(((0(((((((((((((" | string in the body |
| 0x7000a3e74c | 0x58 | 1 | allocates 0x88-byte object and registers it through f_7000a53070 | body read (batch 084) |
| 0x7000a3ee10 | 0xbd0 | 1 | uses "<<CS>> SYNC CANCEL CATCH for %s " | string in the body |
| 0x7000a3f9e0 | 0x5b0 | 1 | uses "<<TS>> SYNC CANCEL THROW for %s " | string in the body |

</details>
<details>
<summary>0x7000a40000 – 0x7000a7ffff · 186 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000a40070 | 0x40 | 0 | vtable slot 7: frees object at +0xac0 via f_7000a5391c | body read (batch 084) |
| 0x7000a400b0 | 0xf9c | 0 | uses "<<CS>> SYNC CATCH for %s " | string in the body |
| 0x7000a44550 | 0x2a8 | 1 | uses "<<CS>> SYNC CATCH for %s " | string in the body |
| 0x7000a456c0 | 0x48 | 2 | frees pointer at +0x0 then returns field +0x8 | body read (batch 084) |
| 0x7000a45a04 | 0x178 | 4 | sets state 7 at +0x8 and copies payload with memcpy | body read (batch 084) |
| 0x7000a45d4c | 0x88 | 3 | stores 7 tag then tail memcpy of 0x130 bytes | body read (batch 084) |
| 0x7000a4689c | 0x60 | 26 | htons a 16-bit value, stores it, sets type 7 | body read (batch 084) |
| 0x7000a468fc | 0xfc | 3 | uses "Bad Packet" | string in the body |
| 0x7000a4768c | 0x44 | 2 | uses "Network gameload keepalive" | string in the body |
| 0x7000a47914 | 0x11c | 1 | resets +0xf8, +0x164 then logs connect via f_7000a47a30 | body read (batch 084) |
| 0x7000a47a30 | 0xf0 | 1 | uses "olConnect=" | string in the body |
| 0x7000a47ca0 | 0x30 | 1 | uses "ERROR" | string in the body |
| 0x7000a47cd0 | 0x40 | 1 | uses "error" | string in the body |
| 0x7000a47d10 | 0x300 | 0 | uses "received chat message from peer: msg: %s " | string in the body |
| 0x7000a48010 | 0x164 | 1 | builds message with htons length then calls f_7000a487b0 | body read (batch 084) |
| 0x7000a48174 | 0x9c | 1 | resolves peer via f_70008e04b0 and sends a packet | body read (batch 084) |
| 0x7000a48210 | 0x5a0 | 1 | uses "received sync up ready message from peer " | string in the body |
| 0x7000a489c0 | 0x550 | 3 | uses "USERSETTINGS (AWAY): INDEX[%u] SERVER[%u] CLIENT[%u] " | string in the body |
| 0x7000a48f10 | 0x514 | 1 | uses "pitching_difficulty" | string in the body |
| 0x7000a494d0 | 0x210 | 1 | uses "o \u0018" | string in the body |
| 0x7000a496e0 | 0xc4 | 5 | htons/htonl header then memcpy payload and f_70015427b0 | body read (batch 084) |
| 0x7000a497a4 | 0x7c | 4 | builds four-argument message with htons length and sends | body read (batch 084) |
| 0x7000a49820 | 0x84 | 2 | uses "USERSETTING SENDING: INDEX[%u] VALUE [%u] " | string in the body |
| 0x7000a498a4 | 0x47c | 2 | uses "AUDIOUNLOCK SENDING: INDEX[%u] VALUE [%d][%d] " | string in the body |
| 0x7000a49e88 | 0x114 | 1 | inserts bytes into buffer at +0x10 using memmove | body read (batch 084) |
| 0x7000a49f9c | 0x48 | 5 | uses "****()()()****()()()****()()()  Setting Online to ONLINE_NOT" | string in the body |
| 0x7000a49fe4 | 0x1b4 | 7 | uses "****()()()****()()()****()()()  Setting Online to ONLINE_NOT" | string in the body |
| 0x7000a4a1f0 | 0xd8 | 4 | uses "****()()()****()()()****()()()  Setting Online to ONLINE_INGAME" | string in the body |
| 0x7000a4a2c8 | 0x7c | 2 | uses "############## * * *   SOLO ONLINE GAME!  %d " | string in the body |
| 0x7000a4a344 | 0x40 | 1 | uses "############## * * *   HRD ONLINE GAME!  %d " | string in the body |
| 0x7000a4a384 | 0x40 | 1 | uses "############## * * *   KING OF THE HILL ONLINE GAME!  %d " | string in the body |
| 0x7000a4a668 | 0x148 | 6 | uses "****()()()****()()()****()()()  Setting Online to ONLINE_AFTERGAME" | string in the body |
| 0x7000a4a7b0 | 0x10 | 1 | forwards field +0x1a8 to TheShowNation helper f_7000a557e4 | body read (batch 084) |
| 0x7000a4a81c | 0x239c | 0 | uses "training_mode" | string in the body |
| 0x7000a4cbb8 | 0x1738 | 1 | uses "local_player_count" | string in the body |
| 0x7000a4e340 | 0xd90 | 1 | uses "franchise_options" | string in the body |
| 0x7000a4f0d0 | 0x4cc | 1 | uses "MyArenaTeamComposition" | string in the body |
| 0x7000a4f59c | 0x78 | 5 | builds a std::string from an integer via to_string | body read (batch 084) |
| 0x7000a4f614 | 0x560 | 17 | uses "Single Player Mission" | string in the body |
| 0x7000a4fb74 | 0x7c | 2 | builds a std::string from a number via to_string | body read (batch 084) |
| 0x7000a4fbf0 | 0x2860 | 1 | uses "unused_perk_list" | string in the body |
| 0x7000a525f0 | 0xf0 | 1 | uses "In RttS Base Running Training: %s." | string in the body |
| 0x7000a526e0 | 0x90 | 1 | dump helper calling TOTAL/MAX reporter f_7000a61860 | body read (batch 084) |
| 0x7000a52770 | 0x2e4 | 1 | allocates array with operator new[], memsets, indexes at +0x28 | body read (batch 084) |
| 0x7000a52a60 | 0x1c | 1 | clears buffer with memset using size from +0x8 | body read (batch 084) |
| 0x7000a52b50 | 0x68 | 1 | destructor freeing +0x0 and +0x10 via delete[] and free | body read (batch 084) |
| 0x7000a52bb8 | 0x34 | 3 | allocates 0x38-byte object and stores it at +0xab8 | body read (batch 084) |
| 0x7000a52bec | 0x3c | 3 | frees object at +0xab8 and clears the pointer | body read (batch 084) |
| 0x7000a53070 | 0x178 | 1 | lazy singleton init: operator new[], SCREAM ctor f_7000a53278 | body read (batch 084) |
| 0x7000a53278 | 0x6a4 | 1 | SCREAM audio code | strings name the library |
| 0x7000a5391c | 0x64 | 1 | frees pointers at +0x18 and +0x10 | body read (batch 084) |
| 0x7000a53a60 | 0x5b0 | 1 | uses "Throttle" | string in the body |
| 0x7000a54010 | 0x64c | 1 | uses "Sync Puppet Ring" | string in the body |
| 0x7000a5465c | 0x194 | 1 | checks message type 0x7d then memcpy and f_7000a547f0 | body read (batch 084) |
| 0x7000a547f0 | 0x1e0 | 1 | copies payload from +0x41b8 ring with memcpy, advances cursor | body read (batch 084) |
| 0x7000a55240 | 0xc8 | 3 | frees an entry found through pointer at +0x8 | body read (batch 084) |
| 0x7000a55320 | 0x3f0 | 2 | sync puppet ring update writing 0xff at +0x1c and +0x24 | body read (batch 084) |
| 0x7000a5576c | 0x78 | 1 | resets fields at +0x90/+0x294 then memsets 0x200 bytes | body read (batch 084) |
| 0x7000a557e4 | 0x11c | 1 | uses "www.theshownation.com" | string in the body |
| 0x7000a55b10 | 0x2c0 | 1 | uses "home" | string in the body |
| 0x7000a55dd0 | 0x330 | 2 | uses "RANDOM POOL SEEDS %lx %lx " | string in the body |
| 0x7000a56100 | 0x244 | 1 | switches online mode, logging via f_70008e42f0 | body read (batch 084) |
| 0x7000a56344 | 0x26c | 2 | uses "44.224.210.176" | string in the body |
| 0x7000a565b0 | 0x34 | 1 | strncpy 0x80 bytes into +0x10 and terminate at +0x8f | body read (batch 084) |
| 0x7000a565f0 | 0x3e0 | 1 | uses "quick game <%d>" | string in the body |
| 0x7000a56dd4 | 0xce8 | 19 | large session setup serialising into +0x154 with memcpy | body read (batch 084) |
| 0x7000a57abc | 0x2b0 | 2 | serialises a peer record with strncpy and memcpy, then f_7000a487b0 | body read (batch 084) |
| 0x7000a58890 | 0x38 | 1 | allocates 0xa40-byte session and stores at global +0x678 | body read (batch 084) |
| 0x7000a588c8 | 0x38 | 1 | frees pointer at +0xc00 and clears it | body read (batch 084) |
| 0x7000a58c8c | 0xa4 | 2 | guarded one-time init then tail f_7000a58d40 | body read (batch 084) |
| 0x7000a5ad10 | 0x38 | 2 | copies a 0x130-byte record from array at +0x988 | body read (batch 084) |
| 0x7000a5b260 | 0x100 | 1 | uses "condition" | string in the body |
| 0x7000a5b360 | 0x6d0 | 1 | uses "has_secondary_position" | string in the body |
| 0x7000a5ba30 | 0xe8 | 2 | compares strings with strcasecmp and returns code 4 | body read (batch 084) |
| 0x7000a5bb94 | 0x184 | 1 | uses "progress_current" | string in the body |
| 0x7000a5bd18 | 0x688 | 1 | uses "CAUGHT_STEALING" | string in the body |
| 0x7000a5c420 | 0x6f0 | 1 | uses "criteria_conditions" | string in the body |
| 0x7000a5cb10 | 0x124 | 3 | stream extraction into a std::string with istream helpers | body read (batch 084) |
| 0x7000a5cc34 | 0xac | 0 | destroys iostream members using basic_streambuf/basic_iostream | body read (batch 084) |
| 0x7000a5ce60 | 0x320 | 1 | condition-check result logger via f_7000a5d2a0 | body read (batch 084) |
| 0x7000a5d180 | 0x120 | 1 | uses "Criteria and Progress " | string in the body |
| 0x7000a5d2a0 | 0x160 | 1 | uses "ConditionCheck Results [%d] [%d] [%s] [%s] " | string in the body |
| 0x7000a5da00 | 0xabc | 1 | SCREAM audio code | strings name the library |
| 0x7000a5e5ec | 0xd4 | 1 | atoi on stored string, compares result via switch on operator code x2 | body read (batch 085) |
| 0x7000a5ec80 | 0x2a0 | 1 | uses "criteria_id" | string in the body |
| 0x7000a5ef20 | 0x1cc | 1 | parses criteria_id with stoi and builds a criteria object | body read (batch 085) |
| 0x7000a5f244 | 0xa8 | 0 | ostream inserter writing members, tests flag at +0x48 | body read (batch 085) |
| 0x7000a5f2ec | 0xb0 | 0 | ostream inserter, adjusts virtual base through vtable[-0x18] | body read (batch 085) |
| 0x7000a5f39c | 0xb0 | 0 | ostream inserter freeing a temporary buffer via free | body read (batch 085) |
| 0x7000a5f44c | 0xb0 | 0 | ostream inserter with flag +0x48, frees temporary via free | body read (batch 085) |
| 0x7000a5f4fc | 0xb8 | 0 | ostream inserter on virtual base, frees temporary via free | body read (batch 085) |
| 0x7000a5f5b4 | 0x5c | 0 | destructor: resets vtable from +0xf38, destroys streambuf at +0x40 | body read (batch 085) |
| 0x7000a5f610 | 0x64 | 0 | deleting destructor: resets vtable +0xf38, frees buffer via free | body read (batch 085) |
| 0x7000a5fd50 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000a60044 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a60220 | 0x230 | 3 | inserts element with memmove, rebalances via f_7000a60450 | body read (batch 085) |
| 0x7000a60450 | 0x180 | 1 | copies string elements with memmove and f_70000e3894 | body read (batch 085) |
| 0x7000a608c8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000a608e0 | 0xac | 1 | allocates 0x1400 bytes with operator new[] and initialises 0x80 entries | body read (batch 085) |
| 0x7000a6098c | 0x3c | 1 | frees buffer at +0x0 and zeroes the pair | body read (batch 085) |
| 0x7000a609c8 | 0x34 | 2 | allocates 0x68-byte object, stores it at global+0xc50 | body read (batch 085) |
| 0x7000a609fc | 0x3c | 2 | destroys object at global+0xc50 and clears the pointer | body read (batch 085) |
| 0x7000a60a70 | 0x320 | 1 | uses "BAD COMPRESS" | string in the body |
| 0x7000a60d90 | 0x300 | 1 | clears a buffer with memset then calls f_7000a45844 | body read (batch 085) |
| 0x7000a61090 | 0x170 | 1 | copies a block with memcpy, source chosen by compare | body read (batch 085) |
| 0x7000a61340 | 0x50c | 1 | allocates a buffer with operator new[] and fills it | body read (batch 085) |
| 0x7000a61860 | 0x780 | 2 | uses "TOTAL %d MAX %d " | string in the body |
| 0x7000a61fe0 | 0x3c0 | 1 | allocates a 0x4b8-byte block with operator new[] and fills it | body read (batch 085) |
| 0x7000a623a0 | 0x110 | 1 | builds stats block, logs TOTAL/MAX, frees the temporary | body read (batch 085) |
| 0x7000a62974 | 0xdc | 134 | stores a string into map entry via strlen/memmove, tail f_7000a62a50 | body read (batch 085) |
| 0x7000a62db4 | 0x124 | 32 | uses "ResultObject FAILED TO PARSE " | string in the body |
| 0x7000a62ed8 | 0xe8 | 20 | lazily builds the global name-hash map, returns interned entry | body read (batch 085) |
| 0x7000a62fc0 | 0x2e8 | 4 | uses "StringToHashAdd Collision detected between new[%s] and existing[%s] ha" | string in the body |
| 0x7000a633a0 | 0x190 | 1 | uses "total dedupe keys       : %d " | string in the body |
| 0x7000a63530 | 0x370 | 1 | parses serialized object text and feeds f_7000a638a0 | body read (batch 085) |
| 0x7000a63c90 | 0x1a0 | 279 | reads a string attribute by name using strlen | body read (batch 085) |
| 0x7000a63e30 | 0x150 | 25 | reads a float attribute by name via atof | body read (batch 085) |
| 0x7000a63f80 | 0x150 | 1 | reads a float attribute via atof then stores extra fields | body read (batch 085) |
| 0x7000a640d0 | 0x170 | 74 | uses "true" | string in the body |
| 0x7000a64240 | 0x170 | 24 | reads an int attribute by name via atoi | body read (batch 085) |
| 0x7000a643b0 | 0x170 | 1 | reads an int attribute by name via atoi | body read (batch 085) |
| 0x7000a64520 | 0x170 | 502 | reads a long attribute by name via strtol | body read (batch 085) |
| 0x7000a64690 | 0x170 | 8 | reads an attribute by name via sscanf | body read (batch 085) |
| 0x7000a64800 | 0x1d0 | 6 | reads an int attribute by name via atoi, third variant | body read (batch 085) |
| 0x7000a649d0 | 0x1d0 | 5 | reads an int attribute by name via atoi, fourth variant | body read (batch 085) |
| 0x7000a64ba0 | 0x1f0 | 153 | reads an unsigned attribute by name via strtoul | body read (batch 085) |
| 0x7000a64d90 | 0x160 | 41 | reads an attribute by name via sscanf into two values | body read (batch 085) |
| 0x7000a65030 | 0x60 | 2 | formats into a 0x40-byte buffer with snprintf then stores | body read (batch 085) |
| 0x7000a65090 | 0x60 | 106 | formats with snprintf and stores a named attribute | body read (batch 085) |
| 0x7000a650f0 | 0x60 | 12 | formats with snprintf and stores a named attribute | body read (batch 085) |
| 0x7000a65150 | 0x60 | 4 | formats with snprintf and stores a named attribute | body read (batch 085) |
| 0x7000a65210 | 0x40 | 2 | parses string member +0x58 with atoi into *x19 | body read (batch 085) |
| 0x7000a65760 | 0x260 | 1 | copies key/value pairs into a map bucket with memmove | body read (batch 085) |
| 0x7000a65bd8 | 0x288 | 13 | uses "Final XML Size [%d] Cap [%u] ICap [%u] Est [%u] Depth [%d] " | string in the body |
| 0x7000a65e60 | 0x270 | 1 | serializes an object to XML text, sanitizing strings | body read (batch 085) |
| 0x7000a67160 | 0x370 | 3 | uses "Trying to sanitize a null string" | string in the body |
| 0x7000a674d0 | 0x41c | 1 | walks XML text, sanitizing and escaping strings | body read (batch 085) |
| 0x7000a67a10 | 0x44 | 20 | constructor: sets vtable +0x840, memsets 0x1d4 bytes at +0x4c | body read (batch 085) |
| 0x7000a67bf4 | 0x48 | 3 | uses "SinglesRewardData(): Type not set " | string in the body |
| 0x7000a67c94 | 0x1ac | 1 | uses "singlesManager" | string in the body |
| 0x7000a68398 | 0x3d8 | 4 | uses "SinglesChecksum" | string in the body |
| 0x7000a68770 | 0x2e0 | 2 | uses "SINGLES CHECKSUM FILE XML " | string in the body |
| 0x7000a68a50 | 0x580 | 1 | uses "d new %s messages. Please select ^b17^ to view the messages." | string in the body |
| 0x7000a68fd0 | 0x740 | 1 | uses "SINGLES SETS FILE XML " | string in the body |
| 0x7000a69710 | 0xca0 | 1 | uses "ld you like to save and apply it?" | string in the body |
| 0x7000a6a3b0 | 0x3e0 | 1 | serializes a moment object into XML elements | body read (batch 085) |
| 0x7000a6a8d0 | 0xe24 | 1 | uses "MLElement name=%s" | string in the body |
| 0x7000a6bc10 | 0x350 | 1 | builds an array member with memmove from f_7000a80d10 | body read (batch 085) |
| 0x7000a6bf60 | 0x694 | 1 | parses result object fields including USER WIN into structure | body read (batch 085) |
| 0x7000a6d050 | 0x490 | 150 | returns the global game-state singleton, thread-guarded | body read (batch 085) |
| 0x7000a6dbf0 | 0x580 | 7 | parses a numeric list from text with atoi into a vector | body read (batch 085) |
| 0x7000a6e170 | 0x580 | 3 | parses a numeric list from text with atoi, second variant | body read (batch 085) |
| 0x7000a6e6f0 | 0x4e0 | 7 | parses a string list into a vector via strlen and memmove | body read (batch 085) |
| 0x7000a6f910 | 0x320 | 3 | formats criteria progress into a text line via snprintf | body read (batch 085) |
| 0x7000a70c64 | 0x19c | 1 | uses "rarity_id" | string in the body |
| 0x7000a70e00 | 0x1080 | 1 | uses "M) must be escaped to \u0019" | string in the body |
| 0x7000a72aa0 | 0x1c0 | 1 | uses "outs_remaining" | string in the body |
| 0x7000a73580 | 0x6a0 | 6 | uses "he proposal because he is on the trading block. " | string in the body |
| 0x7000a73c20 | 0xbb0 | 7 | uses "StartingSituationData" | string in the body |
| 0x7000a75080 | 0x6c0 | 14 | uses "StashCriteriaData(): Missing Selected Moment" | string in the body |
| 0x7000a758a8 | 0x548 | 1 | uses "status" | string in the body |
| 0x7000a75f60 | 0x1d0 | 1 | uses "winning_totals" | string in the body |
| 0x7000a76b00 | 0x420 | 2 | SCREAM audio code | strings name the library |
| 0x7000a76f20 | 0xec0 | 1 | uses "second_bonus" | string in the body |
| 0x7000a77de0 | 0x1f0 | 1 | uses "series_lock" | string in the body |
| 0x7000a781d0 | 0x6e0 | 1 | uses "No Feedback" | string in the body |
| 0x7000a788b0 | 0x130 | 2 | uses "custom_team" | string in the body |
| 0x7000a789e0 | 0x358 | 1 | uses "CriteriaDescription" | string in the body |
| 0x7000a78d38 | 0x28c | 1 | uses "userCurrentPitcherIsStarter" | string in the body |
| 0x7000a78fc4 | 0x25c | 1 | uses "Value" | string in the body |
| 0x7000a79220 | 0x550 | 1 | uses "BaserunnerOverride" | string in the body |
| 0x7000a79cd0 | 0xd90 | 6 | uses "short_description" | string in the body |
| 0x7000a7aa60 | 0xeec | 8 | uses "This moment requires a Diamond Dynasty team." | string in the body |
| 0x7000a7b94c | 0x54 | 13 | computes SinglesChecksum through f_7000a68398 with flag 1 | body read (batch 085) |
| 0x7000a7bcf0 | 0x2e0 | 1 | uses "onboarding_phase" | string in the body |
| 0x7000a7c2d0 | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000a7c2e4 | 0x30c | 6 | assigns string members from another object via memmove | body read (batch 085) |
| 0x7000a7c5f0 | 0x174 | 1 | copies string vector elements, tail f_7000a7c778 | body read (batch 085) |
| 0x7000a7c764 | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000a7c778 | 0x18 | 4 | uses "vector" | string in the body |
| 0x7000a7d828 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000a7dd88 | 0x18 | 2 | uses "vector" | string in the body |
| 0x7000a7e7d0 | 0x20 | 5 | uses "vector" | string in the body |
| 0x7000a7ea68 | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000a7ea7c | 0x14 | 3 | uses "vector" | string in the body |
| 0x7000a7fea4 | 0x1c | 2 | uses "vector" | string in the body |

</details>
<details>
<summary>0x7000a80000 – 0x7000abffff · 372 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000a80190 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000a805cc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a816ec | 0x32c | 0 | formats hex text into buffer at +0x2b8 | body read (batch 086) |
| 0x7000a81a1c | 0xc | 0 | uses "CChallengeModuleSetupVsMLBArena" | string in the body |
| 0x7000a81a54 | 0xc | 0 | uses "CChallengeStateInfoVsMLBArenaSetup" | string in the body |
| 0x7000a81e08 | 0xc | 0 | uses "CChallengeModuleSingles" | string in the body |
| 0x7000a81f50 | 0x2d4 | 1 | uses "SOLO SETUP PLAY: Batter(%s)  1B(%s)  2B(%s)  3B(%s) " | string in the body |
| 0x7000a82224 | 0x4c | 0 | uses "PROGRESS ON: check sitch" | string in the body |
| 0x7000a82420 | 0x70c | 0 | uses "$$&(" | string in the body |
| 0x7000a82f04 | 0x68 | 0 | uses "PROGRESS OFF: on progress" | string in the body |
| 0x7000a82f6c | 0x68 | 0 | uses "PROGRESS OFF: on progress" | string in the body |
| 0x7000a82fd4 | 0x34 | 0 | uses "PROGRESS OFF: game over" | string in the body |
| 0x7000a83008 | 0x34 | 0 | uses "PROGRESS OFF: game over" | string in the body |
| 0x7000a84728 | 0x58 | 0 | uses "UNIVERSAL_PROFILE" | string in the body |
| 0x7000a84780 | 0x1d0 | 0 | uses "UNIVERSAL PROFILE: View profile request has timed out " | string in the body |
| 0x7000a84a60 | 0xbc | 0 | uses "Stubs Earning Cap hit! You can still purchase Stubs in the PlayStation" | string in the body |
| 0x7000a84b1c | 0x4c | 0 | sets client_currency_wallet_purchased in UNIVERSAL_PROFILE | body read (batch 086) |
| 0x7000a84b68 | 0x324 | 0 | uses "nameplate_equipped_lg" | string in the body |
| 0x7000a84f0c | 0xe0 | 9 | uses "UNIVERSAL_PROFILE" | string in the body |
| 0x7000a84ff0 | 0x284 | 2 | uses "nameplate_equipped_lg" | string in the body |
| 0x7000a85274 | 0xc | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000a85b58 | 0x1b4 | 2 | uses "CContentDownloader::Cancel Failed to gain a service context, so it die" | string in the body |
| 0x7000a86968 | 0x254 | 4 | uses "CContentDownloader::LoadDiskContent can't load %s because m_state is %" | string in the body |
| 0x7000a86bbc | 0x36c | 3 | uses "CContentDownloader::LoadDiskFile Loaded %s with MD5 %s " | string in the body |
| 0x7000a87280 | 0x318 | 1 | uses "CContentDownloader::UpdateFetching Downloading %s from [%s] " | string in the body |
| 0x7000a87598 | 0x1bc | 1 | uses "CContentDownloader::DequeueNextPending Failed due to invalid state %d!" | string in the body |
| 0x7000a87754 | 0x188 | 2 | uses "CContentDownloader::FetchUrl service context is not idle! " | string in the body |
| 0x7000a878dc | 0xbc | 1 | uses "CContentDownloader::UpdateFetching FAILED " | string in the body |
| 0x7000a87998 | 0x20c | 1 | uses "CContentDownloader::SaveDownload unable to save online roster automati" | string in the body |
| 0x7000a87ba4 | 0x410 | 0 | uses "Latest %s ID:  [%d] " | string in the body |
| 0x7000a881c0 | 0x24c | 2 | uses "s_array() // ref_stack.back()->is_object()" | string in the body |
| 0x7000a884ac | 0xd4 | 2 | formats a 0x21-byte hash as hex text | body read (batch 086) |
| 0x7000a88580 | 0xdc | 2 | uses "CContentDownloader::StartDownload Failed due to content size " | string in the body |
| 0x7000a88720 | 0x180 | 1 | uses "User" | string in the body |
| 0x7000a89ed0 | 0x100 | 1 | uses "Stadium is MLB25 -> convert to MLB24 " | string in the body |
| 0x7000a89fd0 | 0x20 | 1 | tests type field +0x60 against RIFF tag | body read (batch 086) |
| 0x7000a89ff0 | 0x64 | 1 | copies payload when +0x60 equals the RIFF tag | body read (batch 086) |
| 0x7000a8a0c0 | 0x784 | 1 | uses "CURRENCY_TRUNC" | string in the body |
| 0x7000a8a870 | 0x18d0 | 1 | uses "actionshot_handle" | string in the body |
| 0x7000a8c140 | 0x110 | 1 | uses ",%03d%s" | string in the body |
| 0x7000a8c250 | 0xc0 | 1 | uses "^b40^%1.2fM" | string in the body |
| 0x7000a8c310 | 0x318 | 4 | uses "%s  %s" | string in the body |
| 0x7000a8c628 | 0x2c | 4 | uses "TEAMIDERROR" | string in the body |
| 0x7000a8c654 | 0x28 | 2 | uses "TEAMIDERROR" | string in the body |
| 0x7000a8c67c | 0x24 | 1 | uses "CARD_%d_%d" | string in the body |
| 0x7000a8c6a0 | 0xa4 | 1 | uses "CARD_%02X_%02X_%02X_%02X" | string in the body |
| 0x7000a8c744 | 0x15c | 1 | uses "%s%d%s%d" | string in the body |
| 0x7000a8cbbc | 0x5c8 | 7 | uses "%dmin " | string in the body |
| 0x7000a8d9a0 | 0x7b8 | 2 | uses "The while loop below will pop beyond %s! " | string in the body |
| 0x7000a8e158 | 0x78 | 22 | uses "current screen set is NULL " | string in the body |
| 0x7000a8e1d0 | 0x94 | 1 | uses "firing icon animation '%s' " | string in the body |
| 0x7000a8e264 | 0xc4 | 5 | uses "Focus FAILED to Change to '%s' " | string in the body |
| 0x7000a8e328 | 0xc4 | 1 | uses "Focus FAILED to Change to '%s' " | string in the body |
| 0x7000a8e3ec | 0x1d0 | 30 | uses "Focus FAILED to Change to '%s' " | string in the body |
| 0x7000a8e5bc | 0x8c | 1 | uses "Focus FAILED to Change to '%s' " | string in the body |
| 0x7000a8e7a0 | 0x64 | 1 | uses "failed to locate text input '%s' " | string in the body |
| 0x7000a8e804 | 0x8c | 3 | uses "failed to locate text input '%s' " | string in the body |
| 0x7000a8ef40 | 0x118 | 1 | formats time text with f_70004bb1ec %d%s | body read (batch 086) |
| 0x7000a8f8c0 | 0xb0 | 4 | uses "CZIPFILE: Pak opened with %u files " | string in the body |
| 0x7000a8f970 | 0x1ac | 4 | uses "CZIPFILE: file '%s' doesn't exist in this pack " | string in the body |
| 0x7000a8fb1c | 0x198 | 1 | uses "CZIPFILE: Failed to initialize the decompressor (%d) " | string in the body |
| 0x7000a8fcb4 | 0xe8 | 0 | uses "CURRENT_REWARD" | string in the body |
| 0x7000a8fde0 | 0x170 | 0 | uses "client_mission_ids" | string in the body |
| 0x7000a8ff60 | 0x94 | 1 | uses "TEAM_INX" | string in the body |
| 0x7000a900fc | 0x7c | 0 | uses "CURRENT_REWARD" | string in the body |
| 0x7000a901ec | 0x17c | 0 | uses "Online\ol_RewardPopup" | string in the body |
| 0x7000a90368 | 0x50 | 2 | opens ol_RewardPopup from object at +0x1f8 | body read (batch 086) |
| 0x7000a903b8 | 0x8c | 1 | uses "ol_RewardPopup" | string in the body |
| 0x7000a90444 | 0xc | 0 | uses "ol_RewardPopup" | string in the body |
| 0x7000a90adc | 0xc | 0 | uses "OnlineHRD" | string in the body |
| 0x7000a90b64 | 0x8c | 0 | uses "In Play Now Live" | string in the body |
| 0x7000a90c40 | 0xc | 0 | uses "ShowLive" | string in the body |
| 0x7000a90c70 | 0x50 | 0 | uses "challenge" | string in the body |
| 0x7000a90cc0 | 0x634 | 0 | uses "sort_column" | string in the body |
| 0x7000a9138c | 0xc | 0 | uses "COTW" | string in the body |
| 0x7000a9183c | 0x98 | 1 | uses "CHATTEXT_%d_%d" | string in the body |
| 0x7000a919b0 | 0x42c | 1 | sends a chat message via f_70009f00e0 | body read (batch 086) |
| 0x7000a91f7c | 0x98 | 1 | uses "CHATOOB_%d_%d" | string in the body |
| 0x7000a920d0 | 0x42c | 1 | sends a chat message via f_70009f00e0 on another channel | body read (batch 086) |
| 0x7000a92614 | 0x2c | 0 | uses "HitZone" | string in the body |
| 0x7000a9289c | 0xd0 | 0 | uses "DATA_STATS_ONLINE" | string in the body |
| 0x7000a92acc | 0x134 | 1 | loads DATA_ITEM_PLAYER records, 2133 ops | body read (batch 086) |
| 0x7000a92c00 | 0x70 | 1 | uses "DATA_ITEM_PLAYER" | string in the body |
| 0x7000a92c70 | 0x8a8 | 0 | uses "DiscardReroll: No valid item id found for selected card index %d. Tele" | string in the body |
| 0x7000a93518 | 0x5d8 | 0 | uses "DATA_ITEM_PLAYER" | string in the body |
| 0x7000a93af0 | 0x1018 | 0 | uses "player_appearances" | string in the body |
| 0x7000a94b08 | 0xa8 | 1 | uses "captain_id" | string in the body |
| 0x7000a94bb0 | 0x1c0 | 0 | uses "tutorial" | string in the body |
| 0x7000a94d70 | 0x260 | 0 | uses "cur_reroll_upgrade_id" | string in the body |
| 0x7000a94fd0 | 0x254 | 0 | uses "swap_in_upgrade_id" | string in the body |
| 0x7000a95250 | 0x578 | 1 | uses "ATTRIBUTE_CATEGORY" | string in the body |
| 0x7000a95ce8 | 0x828 | 0 | uses "pitches.pitch.vcount" | string in the body |
| 0x7000a96980 | 0x210 | 3 | uses "BASERUNNING" | string in the body |
| 0x7000a96b90 | 0x5a0 | 1 | uses "market_history" | string in the body |
| 0x7000a97130 | 0x510 | 1 | uses "upgrade_btn_state" | string in the body |
| 0x7000a9776c | 0x1d4 | 3 | copies ItemPlayerCard fields and stores at +0x4c0 | body read (batch 086) |
| 0x7000a97940 | 0xc | 1 | uses "ItemPlayerCard" | string in the body |
| 0x7000a97970 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000a97adc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a989a0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000a98b74 | 0x2c | 0 | uses "HitZone" | string in the body |
| 0x7000a98dfc | 0x13c | 0 | uses "DATA_STATS_ADV_ONLINE" | string in the body |
| 0x7000a98f38 | 0x168 | 0 | parses atoi and loads DATA_ITEM_PLAYER records, 1186 ops | body read (batch 086) |
| 0x7000a990a0 | 0xdd4 | 0 | uses "player_appearances" | string in the body |
| 0x7000a99e74 | 0xac | 1 | uses "captain_id" | string in the body |
| 0x7000a99f20 | 0x1b0 | 0 | uses "game_mode_id" | string in the body |
| 0x7000a9a0d0 | 0x230 | 0 | uses "cur_reroll_upgrade_id" | string in the body |
| 0x7000a9a300 | 0x254 | 0 | uses "swap_in_upgrade_id" | string in the body |
| 0x7000a9a580 | 0x4b8 | 1 | uses "ATTRIBUTE_CATEGORY" | string in the body |
| 0x7000a9ae44 | 0x79c | 0 | uses "pitches.pitch.vcount" | string in the body |
| 0x7000a9b9a0 | 0x210 | 3 | uses "BASERUNNING" | string in the body |
| 0x7000a9bbb0 | 0x5a0 | 1 | uses "market_history" | string in the body |
| 0x7000a9c150 | 0x510 | 1 | uses "upgrade_btn_state" | string in the body |
| 0x7000a9c78c | 0x1d4 | 3 | copies ItemPlayerCard_Old fields and stores at +0x4c0 | body read (batch 086) |
| 0x7000a9c960 | 0xc | 1 | uses "ItemPlayerCard_Old" | string in the body |
| 0x7000a9c990 | 0x20 | 2 | uses "vector" | string in the body |
| 0x7000a9cafc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000a9d9c0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000a9db94 | 0x188 | 0 | uses "^^^^^ CChallengeModuleSetupRaids::Start : setting up raid challenge fo" | string in the body |
| 0x7000a9dd1c | 0x40 | 0 | uses "Raids CChallengeModuleRaidsSendInvite: sent invites " | string in the body |
| 0x7000a9ddb0 | 0x16c | 0 | uses "^^^^^ Raids CChallengeModuleRaidsJoinMatch: created challenge " | string in the body |
| 0x7000a9df1c | 0x1a0 | 0 | uses "^^^^^ CChallengeModuleRaidsJoinMatch: match ready. " | string in the body |
| 0x7000a9e0bc | 0x274 | 0 | uses "^^^^^ Raids CChallengeModuleRaidsJoinGameSession::Start: game session:" | string in the body |
| 0x7000a9e380 | 0x114 | 0 | uses "^^^^^ Raids CChallengeModuleRaidsJoinGameSession::Update: local ready " | string in the body |
| 0x7000a9e498 | 0x84 | 0 | builds Hello text then htons and f_7000a49d68 | body read (batch 086) |
| 0x7000a9e568 | 0xc | 0 | uses "CChallengeModuleSetupRaids" | string in the body |
| 0x7000a9e580 | 0xc | 0 | uses "CChallengeModuleRaidsSendInvite" | string in the body |
| 0x7000a9e594 | 0xc | 0 | uses "CChallengeModuleRaidsJoinMatch" | string in the body |
| 0x7000a9e5ac | 0xc | 0 | uses "CChallengeModuleRaidsJoinGameSession" | string in the body |
| 0x7000a9e5c0 | 0xc | 0 | uses "CChallengeModuleRaidsMatchDone" | string in the body |
| 0x7000a9eed8 | 0x70 | 2 | loads NLB and JETER storyline XML via f_7000a9ef48 | body read (batch 086) |
| 0x7000a9ef48 | 0x308 | 1 | parses NLB and JETER storyline XML, logs final size | body read (batch 086) |
| 0x7000a9f250 | 0x680 | 2 | uses "NLB STORYLINES FILE XML " | string in the body |
| 0x7000a9f8d0 | 0x8d0 | 2 | uses "JETER STORYLINE FILE XML " | string in the body |
| 0x7000aa0470 | 0xac | 1 | copies string via memmove and basic_string then tails f_7000aa051c | body read (batch 087) |
| 0x7000aa0630 | 0x370 | 3 | rebuilds vector at +0x10 with memmove then tails f_7000aa09a0 | body read (batch 087) |
| 0x7000aa0f78 | 0x18 | 4 | uses "vector" | string in the body |
| 0x7000aa1270 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000aa17c8 | 0x48 | 0 | parses first argument with atoi and logs selected server | body read (batch 087) |
| 0x7000aa19d4 | 0x48 | 0 | parses text with strtol and stores it at +0xb8 | body read (batch 087) |
| 0x7000aa1b40 | 0x274 | 0 | uses "%04d-%02d-%02d 00:00:00" | string in the body |
| 0x7000aa1fe0 | 0x914 | 0 | uses "granted_mlbts_1st_login_rewards" | string in the body |
| 0x7000aa28f4 | 0x74 | 1 | uses "platform" | string in the body |
| 0x7000aa2968 | 0x64 | 0 | uses "AccountLink" | string in the body |
| 0x7000aa29cc | 0x68 | 0 | uses "Purchase service token: %s " | string in the body |
| 0x7000aa2a34 | 0xd4 | 0 | uses "policy_type" | string in the body |
| 0x7000aa2b08 | 0x60 | 0 | uses "AccountSettings" | string in the body |
| 0x7000aa2ba8 | 0x3c | 0 | assigns string argument to member string at +0xc0 | body read (batch 087) |
| 0x7000aa2be4 | 0x3c | 0 | assigns string argument to member string at +0xd8 | body read (batch 087) |
| 0x7000aa2c20 | 0x3c | 0 | assigns string argument to member string at +0xf0 | body read (batch 087) |
| 0x7000aa2c5c | 0x3c | 0 | assigns string argument to member string at +0x108 | body read (batch 087) |
| 0x7000aa2c98 | 0x3c | 0 | assigns string argument to member string at +0x120 | body read (batch 087) |
| 0x7000aa2cd4 | 0x3c | 0 | assigns string argument to member string at +0x138 then tails f_7000df0950 | body read (batch 087) |
| 0x7000aa2d20 | 0x1b0 | 1 | uses "BIRTH_MONTH" | string in the body |
| 0x7000aa3088 | 0x24 | 0 | destructor: calls f_7000aa2f64 then frees this | body read (batch 087) |
| 0x7000aa31e4 | 0xfc | 0 | uses "********" | string in the body |
| 0x7000aa32e0 | 0xc | 0 | uses "ol_OnlineEntry" | string in the body |
| 0x7000aa3444 | 0x94 | 0 | compares field +0x18 with argument then allocates via operator new | body read (batch 087) |
| 0x7000aa3d34 | 0x18c | 1 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa3ec0 | 0xd0 | 0 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa3f90 | 0x16c | 1 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa4120 | 0xb0 | 1 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa41d0 | 0xcc | 1 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa42ac | 0x44 | 2 | uses "CNetPlayerAuthRegister::SetState : state is now %d. " | string in the body |
| 0x7000aa42f0 | 0xb8 | 1 | uses "CNetPlayerAuthRegister::SetRegisterState : state is now %d. " | string in the body |
| 0x7000aa4480 | 0xc0 | 1 | uses "ANNC_DLG_TITLE" | string in the body |
| 0x7000aa4540 | 0x98 | 0 | uses "EULA Show Accept" | string in the body |
| 0x7000aa4644 | 0x44 | 0 | assigns optional string argument to member string at +0xb8 | body read (batch 087) |
| 0x7000aa4688 | 0x44 | 0 | assigns optional string argument to member string at +0xd0 | body read (batch 087) |
| 0x7000aa46cc | 0x44 | 0 | assigns optional string argument to member string at +0xe8 | body read (batch 087) |
| 0x7000aa4710 | 0x5c | 0 | uses "PRIVACY" | string in the body |
| 0x7000aa476c | 0x44 | 0 | parses decimal argument text with strtol base 10 | body read (batch 087) |
| 0x7000aa47b0 | 0x44 | 0 | parses decimal argument text with strtol and applies it | body read (batch 087) |
| 0x7000aa47f4 | 0x7c | 0 | uses "current_announcement" | string in the body |
| 0x7000aa4870 | 0x224 | 0 | uses "policy_type" | string in the body |
| 0x7000aa4a94 | 0xc0 | 1 | uses "was_accepted" | string in the body |
| 0x7000aa4b54 | 0x74 | 0 | uses "announcement_list" | string in the body |
| 0x7000aa4d18 | 0x24 | 0 | destructor calling f_7000aa4c18 then frees this | body read (batch 087) |
| 0x7000aa4d3c | 0x100 | 0 | uses "AnnouncementText" | string in the body |
| 0x7000aa4f5c | 0xc | 0 | uses "ol_Announcements" | string in the body |
| 0x7000aa5570 | 0x24 | 0 | destructor calling f_7000aa556c then frees this | body read (batch 087) |
| 0x7000aa559c | 0xc | 0 | uses "ol_LoginMisc" | string in the body |
| 0x7000aa55d0 | 0xf0 | 5 | looks up entry in map at +0xa38 and compares names with strcmp | body read (batch 087) |
| 0x7000aa594c | 0x588 | 0 | uses "UI\DisplayText" | string in the body |
| 0x7000aa6394 | 0x1f8 | 0 | initialises per-thread object via nn::os::GetCurrentThread | body read (batch 087) |
| 0x7000aa698c | 0x44 | 1 | uses "**********************************ENTERING FRONTEND." | string in the body |
| 0x7000aa69d0 | 0x194 | 0 | requests input 0x16 state 4 and creates object via operator new | body read (batch 087) |
| 0x7000aa6d78 | 0xa8 | 0 | uses "FE EXIT %2.2f" | string in the body |
| 0x7000aa6e20 | 0x84 | 0 | uses "Time to exit frontend: %5.2f " | string in the body |
| 0x7000aa708c | 0x24 | 0 | destructor calling f_7000aa7088 then frees this | body read (batch 087) |
| 0x7000aa74a0 | 0x78 | 0 | uses "RTTS_START_GAME" | string in the body |
| 0x7000aa7544 | 0x114 | 0 | uses "MENU_SFX_VOLUME" | string in the body |
| 0x7000aa76c8 | 0x23c | 0 | uses "MG_STRAIN_EFFORT" | string in the body |
| 0x7000aa7904 | 0xa0 | 0 | uses "STOP_ALL_SCENE_SOUNDS" | string in the body |
| 0x7000aa79a4 | 0x18 | 0 | uses "DRAFT_ENTER" | string in the body |
| 0x7000aa7d1c | 0x5c4 | 1 | uses "TROPHY_ROOM_ENTER" | string in the body |
| 0x7000aa84c0 | 0x740 | 1 | uses "UNIVERSAL_PROFILE_CURRENCY_PLATFORM" | string in the body |
| 0x7000aa8d80 | 0x98 | 0 | uses "plus" | string in the body |
| 0x7000aa8e18 | 0x130 | 0 | parses float argument with atof for parameter index | body read (batch 087) |
| 0x7000aa8f48 | 0x1ac | 0 | uses "Practice Modes" | string in the body |
| 0x7000aa90f4 | 0x4c | 0 | parses int with atoi and calls f_70005e6b40 | body read (batch 087) |
| 0x7000aa91d4 | 0x184 | 0 | uses "false" | string in the body |
| 0x7000aa93f8 | 0xf8 | 0 | parses movie argument and calls f_7000892ae0 for CROSS Movies | body read (batch 087) |
| 0x7000aa9590 | 0x10c | 1 | parses movie id and starts playback via f_7000892ae0 | body read (batch 087) |
| 0x7000aa969c | 0x3d0 | 1 | uses "animation_skipped" | string in the body |
| 0x7000aa9b30 | 0x30 | 0 | stores atoi result into field at +0xae8 | body read (batch 087) |
| 0x7000aa9c34 | 0x64 | 0 | parses int, adds one and calls f_70008dc780 | body read (batch 087) |
| 0x7000aa9ec0 | 0x644 | 0 | uses "SetScreenMark called with arguments: "%s" - "%s" / MARK: %s / CHAL: %s" | string in the body |
| 0x7000aaa504 | 0x3c | 1 | parses int and applies it twice via f_7001340450 | body read (batch 087) |
| 0x7000aaa540 | 0x34 | 0 | sets controller style set from atoi argument | body read (batch 087) |
| 0x7000aaa60c | 0x740 | 0 | uses "connection_type" | string in the body |
| 0x7000aaad94 | 0xa0 | 0 | parses int and applies it via f_70004ba12c and f_70007a4c40 | body read (batch 087) |
| 0x7000aaae34 | 0x18c | 0 | parses int and applies it via f_70004ba284 and f_70004ba15c | body read (batch 087) |
| 0x7000aab170 | 0x1f4 | 0 | parses int and applies it via f_70007a62d0 | body read (batch 087) |
| 0x7000aab364 | 0x234 | 0 | builds handler via f_70018a38a0 and applies an integer parameter | body read (batch 087) |
| 0x7000aab610 | 0x50 | 0 | uses "true" | string in the body |
| 0x7000aab6d0 | 0x14c | 0 | copies text with strncpy then calls f_7000aa9590 | body read (batch 087) |
| 0x7000aab870 | 0x88 | 1 | allocates new node for list at +0x520 and calls f_7000aa8c30 | body read (batch 087) |
| 0x7000aab8f8 | 0x88 | 0 | uses "TopLevel_ToOnline" | string in the body |
| 0x7000aabae4 | 0x59c | 1 | uses "_BKG" | string in the body |
| 0x7000aac080 | 0xf4 | 5 | resizes string with strlen and memmove | body read (batch 087) |
| 0x7000aac44c | 0x48 | 1 | allocates object with operator new and stores it at +0x200 | body read (batch 087) |
| 0x7000aac494 | 0x30 | 1 | frees object at +0x200 and clears the pointer | body read (batch 087) |
| 0x7000aac590 | 0x90 | 1 | copies string into buffer at +0x550 with strncpy | body read (batch 087) |
| 0x7000aac620 | 0xa0 | 6 | iterates string at +0x550 with virtual calls and strncpy | body read (batch 087) |
| 0x7000aac734 | 0x9c | 0 | uses "false" | string in the body |
| 0x7000aaca2c | 0x168 | 0 | uses "true" | string in the body |
| 0x7000aacb94 | 0x50 | 0 | parses int from text then dispatches a virtual call | body read (batch 087) |
| 0x7000aacbec | 0x3e0 | 0 | uses "Help" | string in the body |
| 0x7000aad0e0 | 0xf0 | 0 | parses int and applies it via f_70008a6ea4 and f_70007d4d00 | body read (batch 087) |
| 0x7000aad670 | 0x604 | 1 | uses "UNIVERSAL_PROFILE_LEVEL" | string in the body |
| 0x7000aae6a8 | 0xbc | 1 | zeroes struct at +0x98 with memset and installs vtable from +0x5e0 | body read (batch 087) |
| 0x7000aaea38 | 0xac | 0 | uses "BoldText" | string in the body |
| 0x7000aaeb1c | 0x40 | 0 | parses unsigned with strtoul and stores at +0x151c | body read (batch 087) |
| 0x7000aaf7a8 | 0x218 | 5 | uses "NONE" | string in the body |
| 0x7000aafb00 | 0x250 | 2 | uses "PLAYER_INFO" | string in the body |
| 0x7000aafe98 | 0xc | 0 | uses "HotBar" | string in the body |
| 0x7000ab012c | 0x5c | 1 | allocates node with operator new and stores it at +0x668 | body read (batch 087) |
| 0x7000ab01ac | 0x5c | 1 | destroys object at +0xa28 and frees it | body read (batch 087) |
| 0x7000ab0208 | 0xfc | 0 | uses "false" | string in the body |
| 0x7000ab0304 | 0xc0 | 0 | uses "TopBar Dimmer OFF" | string in the body |
| 0x7000ab03c4 | 0x70 | 0 | uses "TopBar Show" | string in the body |
| 0x7000ab0434 | 0x64 | 0 | uses "TopBar Hide" | string in the body |
| 0x7000ab04e8 | 0x4c | 0 | uses "Logo Show" | string in the body |
| 0x7000ab0534 | 0x40 | 0 | uses "Logo Hide" | string in the body |
| 0x7000ab05c8 | 0xbc | 0 | formats with snprintf and zeroes fields +0x288 through +0x300 | body read (batch 087) |
| 0x7000ab0684 | 0x48 | 0 | atoi's option, stores boolean at +0x35a, tails f_7000df0950 | body read (batch 088) |
| 0x7000ab06cc | 0xfc | 0 | uses "true" | string in the body |
| 0x7000ab07c8 | 0x338 | 1 | uses "TeamSelect_Franchise" | string in the body |
| 0x7000ab0b10 | 0x560 | 1 | uses "UNIVERSAL_PROFILE_CURRENCY_EARNED_GAME" | string in the body |
| 0x7000ab1070 | 0x150 | 1 | constructs help view (vtable +0xd48), tails f_70005e6830 | body read (batch 088) |
| 0x7000ab12e0 | 0x68 | 3 | uses "TopBar Show" | string in the body |
| 0x7000ab1348 | 0x60 | 2 | uses "TopBar Hide" | string in the body |
| 0x7000ab13b8 | 0x9c | 2 | uses "ShowSongCallout" | string in the body |
| 0x7000ab14c4 | 0x40 | 2 | uses "TopBar Dimmer OFF" | string in the body |
| 0x7000ab1b8c | 0x1c | 3 | uses "RStick_Left" | string in the body |
| 0x7000ab1ba8 | 0x1c | 3 | uses "RStick_Right" | string in the body |
| 0x7000ab1bc4 | 0x1c | 8 | uses "RStick_Up" | string in the body |
| 0x7000ab1be0 | 0x1c | 8 | uses "RStick_Down" | string in the body |
| 0x7000ab1bfc | 0x94 | 1 | uses "ShowNetworkTraffic" | string in the body |
| 0x7000ab1c90 | 0x90 | 5 | uses "HideNetworkTraffic" | string in the body |
| 0x7000ab1d24 | 0x48 | 2 | uses "ShowTopNews" | string in the body |
| 0x7000ab1d6c | 0x40 | 2 | uses "HideTopNews" | string in the body |
| 0x7000ab1dac | 0x1c | 1 | uses "ShowConnectedProfile" | string in the body |
| 0x7000ab1dc8 | 0x1c | 1 | uses "HideConnectedProfile" | string in the body |
| 0x7000ab1de4 | 0x50 | 1 | uses "PRESTIGE_UP" | string in the body |
| 0x7000ab1e34 | 0x2c | 11 | uses "HideExtraInfo" | string in the body |
| 0x7000ab222c | 0x5c | 1 | uses "ShowSongCallout" | string in the body |
| 0x7000ab2340 | 0xc | 0 | uses "NAV_BAR" | string in the body |
| 0x7000ab2784 | 0x84 | 1 | uses "item" | string in the body |
| 0x7000ab2808 | 0x54 | 0 | atoi's x3[0], passes number to f_7000aa60e4 | body read (batch 088) |
| 0x7000ab2964 | 0x7c | 0 | uses "Goto_GameInProgress" | string in the body |
| 0x7000ab2b18 | 0xa0 | 0 | uses "ModeEntry" | string in the body |
| 0x7000ab2bcc | 0x198 | 0 | uses "Loading %s roster, use cache is %d " | string in the body |
| 0x7000ab2ff8 | 0x10c | 0 | formats text with sprintf then tails f_7000ab264c | body read (batch 088) |
| 0x7000ab339c | 0x34 | 0 | shows connected profile via f_7000ab1dac after f_7000ab0188 | body read (batch 088) |
| 0x7000ab33d0 | 0x34 | 0 | hides connected profile via f_7000ab1dc8 after f_7000ab0188 | body read (batch 088) |
| 0x7000ab3404 | 0x104 | 0 | uses "care_packages_only" | string in the body |
| 0x7000ab37f0 | 0x188 | 0 | uses "ignoreCPURosterControl" | string in the body |
| 0x7000ab3a38 | 0x188 | 0 | atoi's option string x3[0], calls f_70006ef4a0 | body read (batch 088) |
| 0x7000ab3c10 | 0xe0 | 1 | uses "ORG_INDEX_ALPHA_SORT" | string in the body |
| 0x7000ab40f4 | 0x104 | 6 | sorts a 4-byte element array with qsort | body read (batch 088) |
| 0x7000ab4800 | 0x150 | 0 | atoi's argument then calls f_700088e520 and f_700065efb0 | body read (batch 088) |
| 0x7000ab4950 | 0x1f0 | 0 | parses option with atoi, calls f_700076ca50 | body read (batch 088) |
| 0x7000ab4bac | 0xbc | 0 | atoi's x3[0] then calls f_700065fad0 | body read (batch 088) |
| 0x7000ab4ce0 | 0x5c | 1 | allocates node with operator new into list +0x560 | body read (batch 088) |
| 0x7000ab4d60 | 0x5c | 1 | drops refcount +0x8, frees object at global+0xd8 | body read (batch 088) |
| 0x7000ab4dbc | 0x64 | 0 | walks list at +0x20 matching atoi'd value | body read (batch 088) |
| 0x7000ab4e20 | 0x84 | 0 | uses "Show" | string in the body |
| 0x7000ab4ea4 | 0x4c | 0 | uses "Hide" | string in the body |
| 0x7000ab4f2c | 0x5c | 2 | uses "Show" | string in the body |
| 0x7000ab4f88 | 0x48 | 2 | uses "Hide" | string in the body |
| 0x7000ab52bc | 0x7c | 1 | uses "FESystem" | string in the body |
| 0x7000ab5340 | 0xb4 | 0 | lazy singleton init guarded by __cxa_guard_acquire | body read (batch 088) |
| 0x7000ab5414 | 0xf8 | 0 | uses "Bad Packet" | string in the body |
| 0x7000ab550c | 0x4c | 0 | uses "FRONTEND_%i" | string in the body |
| 0x7000ab5558 | 0x2e8 | 0 | uses "Problem reading rosters.bin!" | string in the body |
| 0x7000ab5840 | 0x13c | 0 | allocates 0x10 bytes and strcpy's a name | body read (batch 088) |
| 0x7000ab597c | 0xb0 | 0 | copies a string, builds request with float 10.0 | body read (batch 088) |
| 0x7000ab5a2c | 0x1e4 | 0 | slot 30: strcpy then CreatePlayer request | body read (batch 088) |
| 0x7000ab5c9c | 0x224 | 0 | slot 15: copies jukebox song name, builds request | body read (batch 088) |
| 0x7000ab5ec0 | 0x1a0 | 0 | slot 17: builds FrameRateSummary request | body read (batch 088) |
| 0x7000ab6060 | 0x228 | 0 | uses "Not loading common crowd assets in a thread." | string in the body |
| 0x7000ab6288 | 0x28c | 0 | uses "Load Player Assets Thread" | string in the body |
| 0x7000ab6514 | 0x8c | 2 | calls SetView on object at +0x18 | body read (batch 088) |
| 0x7000ab65b8 | 0x3a8 | 0 | uses "main" | string in the body |
| 0x7000ab6960 | 0x1e4 | 1 | large init: memset then f_70017651d0 and f_7000ab6ff0 | body read (batch 088) |
| 0x7000ab6df4 | 0x138 | 0 | slot 44: virtual call via vtable+0x20, GraphicsContext TLS | body read (batch 088) |
| 0x7000ab6f34 | 0xc | 0 | uses "FRONTEND" | string in the body |
| 0x7000ab6f80 | 0x34 | 0 | slot 1 destructor: installs vtable, calls f_70003af07c and free | body read (batch 088) |
| 0x7000ab71e8 | 0x5c | 2 | uses "FEPlayByPlay" | string in the body |
| 0x7000ab7254 | 0x60 | 1 | constructs FEPlayByPlay view, vtable from +0x7c0 | body read (batch 088) |
| 0x7000ab732c | 0x204 | 0 | uses "FEPXP" | string in the body |
| 0x7000ab7554 | 0x50 | 0 | uses "FEPXP" | string in the body |
| 0x7000ab7874 | 0x40 | 0 | uses "[Cleared Event Buffer] " | string in the body |
| 0x7000ab7b18 | 0x98 | 0 | uses "MLBAudio_FE No Music" | string in the body |
| 0x7000ab7fa8 | 0x140 | 0 | uses "Audio\PXP.MRK" | string in the body |
| 0x7000ab80e8 | 0x3c | 1 | memsets 0x2e4 bytes to 0xff, stores 0x11c at +0x2e0 | body read (batch 088) |
| 0x7000ab8124 | 0x168 | 0 | fade state machine testing table bit, logs f_70003df4b8 | body read (batch 088) |
| 0x7000ab828c | 0x5c | 0 | uses "MLBAudio_FE No Music" | string in the body |
| 0x7000ab82e8 | 0x5c | 1 | allocates node with operator new into list +0x958 | body read (batch 088) |
| 0x7000ab8368 | 0x5c | 1 | releases object at global+0x168 with free | body read (batch 088) |
| 0x7000ab8698 | 0xbc | 0 | uses "UpdateState" | string in the body |
| 0x7000ab8840 | 0x44 | 0 | stores +0x20/+0x1c then calls f_7000462570 | body read (batch 088) |
| 0x7000ab88cc | 0x64 | 0 | atoi's x3[0] and compares with 0xff | body read (batch 088) |
| 0x7000ab8968 | 0x64 | 0 | atoi's x3[0], then compares +0x344 | body read (batch 088) |
| 0x7000ab89dc | 0x5c | 0 | atoi's x3[0] and compares with 8 | body read (batch 088) |
| 0x7000ab8a38 | 0x64 | 0 | atoi's x3[0] then reads bytes at +0x138/+0x128 | body read (batch 088) |
| 0x7000ab8ab4 | 0x7c | 0 | atoi's x3[0] then long dispatch over many fields | body read (batch 088) |
| 0x7000ab8b40 | 0x5d8 | 1 | uses "ATTEMPTS_CURRENT" | string in the body |
| 0x7000ab9118 | 0x4a4 | 0 | uses ":%02d" | string in the body |
| 0x7000ab95bc | 0x11c | 1 | constructor: memset at +0x104, refcount 1, tails f_700089d4e0 | body read (batch 088) |
| 0x7000ab96d8 | 0x60 | 6 | uses "UpdateState" | string in the body |
| 0x7000ab9738 | 0x38 | 7 | uses "UpdateState" | string in the body |
| 0x7000ab98c0 | 0x38 | 1 | uses "ShowInput" | string in the body |
| 0x7000ab98f8 | 0x34 | 2 | uses "HideInput" | string in the body |
| 0x7000ab9934 | 0x2c | 3 | uses "Reset Balls" | string in the body |
| 0x7000ab99ac | 0x84 | 7 | uses "RTTSMG_10_SEC" | string in the body |
| 0x7000aba100 | 0xc4 | 1 | uses "IS_AMATEUR_EXPERIENCE" | string in the body |
| 0x7000aba204 | 0x24 | 0 | destructor: calls f_7000aba200 then free | body read (batch 088) |
| 0x7000aba228 | 0x94 | 0 | allocs and rebuilds object list at +0xc0 | body read (batch 088) |
| 0x7000aba470 | 0x90 | 6 | uses "RttsStateMode" | string in the body |
| 0x7000aba54c | 0xc | 0 | uses "RttsStateMode" | string in the body |
| 0x7000aba7f0 | 0x50 | 1 | uses "NUM_UNLOCKED_PERKS" | string in the body |
| 0x7000abaa4c | 0x18c | 0 | uses "Career\PerkUnlock" | string in the body |
| 0x7000ababd8 | 0x24 | 0 | destructor: calls f_70007e10f0 then free | body read (batch 088) |
| 0x7000ababfc | 0xc | 0 | uses "PerkUnlock" | string in the body |
| 0x7000abac40 | 0x1e4 | 1 | uses "CARD" | string in the body |
| 0x7000abae40 | 0x164 | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000abafb0 | 0x1dc | 0 | uses "winning_index" | string in the body |
| 0x7000abb1c8 | 0x24 | 0 | destructor: calls f_7000abb1c4 then free | body read (batch 088) |
| 0x7000abb2cc | 0x198 | 2 | uses "REWARD_DATA" | string in the body |
| 0x7000abb4b4 | 0x8c | 1 | uses "dd_GameRewards" | string in the body |
| 0x7000abb540 | 0xd8 | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000abb618 | 0xc | 0 | uses "dd_GameRewards" | string in the body |
| 0x7000abbbf8 | 0x11c | 0 | uses "AG_SUMMARY" | string in the body |
| 0x7000abbd1c | 0x758 | 0 | uses "mini_cpu_team_index" | string in the body |
| 0x7000abc4a8 | 0x24 | 0 | destructor: calls f_7000abc4a4 then free | body read (batch 088) |
| 0x7000abc550 | 0xd8 | 0 | uses "AG_SUMMARY" | string in the body |
| 0x7000abc69c | 0x180 | 0 | uses "Online\dd\dd_PostGameSummary" | string in the body |
| 0x7000abc86c | 0x8c | 1 | uses "dd_PostGameSummary" | string in the body |
| 0x7000abc8f8 | 0xc | 0 | uses "dd_PostGameSummary" | string in the body |
| 0x7000abcee0 | 0x4ac | 1 | Diamond Dynasty setup calling f_7000a8a870 and f_7000df0c00 | body read (batch 088) |
| 0x7000abd38c | 0x2d0 | 58 | appends text: strlen plus memmove into buffer | body read (batch 088) |
| 0x7000abd65c | 0x74 | 4 | searches or appends string with strlen, calls f_7000c9e16c | body read (batch 088) |
| 0x7000abd6d0 | 0x17c | 0 | uses " ***** cCreatePlayerView. Got id[%s] " | string in the body |
| 0x7000abe4b4 | 0x88 | 0 | clears +0x132, atoi's x3[0], calls f_7000abdb00 | body read (batch 088) |
| 0x7000abea50 | 0x3c | 0 | parses x3[0] with strtoul | body read (batch 088) |
| 0x7000abea8c | 0x104 | 0 | atoi's option then calls f_700069da08 and f_700069f444 | body read (batch 088) |
| 0x7000abec3c | 0x120 | 0 | atoi's option then calls f_700069b4e0 and f_700069b320 | body read (batch 088) |
| 0x7000abf620 | 0x31c | 0 | guards +0xdf4, builds PLR_FE area via f_7000ac8ed0 | body read (batch 088) |
| 0x7000abfdcc | 0x68 | 0 | atoi's option, compares +0x284 with 0x225 | body read (batch 088) |

</details>
<details>
<summary>0x7000ac0000 – 0x7000afffff · 315 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000ac05b0 | 0x4f0 | 0 | uses "MUSIC" | string in the body |
| 0x7000ac0aa0 | 0x4d4 | 0 | builds PLR_FE card entry via f_7000ac8ed0 | body read (batch 088) |
| 0x7000ac16ac | 0x70 | 0 | atoi's option then calls f_7000acad8c ClosePopup | body read (batch 088) |
| 0x7000ac2264 | 0x26c | 0 | formats timestamp via snprintf and copies with strncpy | body read (batch 089) |
| 0x7000ac24e0 | 0x8c0 | 1 | uses "TRIMMED_OPTION_NAME_STR" | string in the body |
| 0x7000ac33c0 | 0x290 | 0 | uses "1/%s" | string in the body |
| 0x7000ac3650 | 0x288 | 0 | uses "0/%s" | string in the body |
| 0x7000ac3aec | 0x13d8 | 1 | uses "front_elbow_offset_Y" | string in the body |
| 0x7000ac4ef0 | 0x1200 | 0 | uses "OVERALL: %d" | string in the body |
| 0x7000ac6558 | 0x250 | 1 | uses "^c%d^" | string in the body |
| 0x7000ac71f0 | 0xc10 | 5 | builds Use-menu entries, allocates via operator new | body read (batch 089) |
| 0x7000ac84ac | 0x1f8 | 3 | uses "CreatePlayerColorAnalogArea" | string in the body |
| 0x7000ac8ed0 | 0x414 | 5 | uses "PLR_FE" | string in the body |
| 0x7000ac9ce8 | 0xb8 | 1 | uses "1/%s" | string in the body |
| 0x7000aca4e4 | 0xf8 | 1 | resolves player by name via f_70006b4200 and f_700181a6bc | body read (batch 089) |
| 0x7000aca7a4 | 0x168 | 1 | player lookup through f_70006b4200, f_7001844768, f_700181b000 | body read (batch 089) |
| 0x7000aca930 | 0x45c | 5 | uses "YYIUD" | string in the body |
| 0x7000acad8c | 0x4d8 | 3 | uses "ClosePopup" | string in the body |
| 0x7000ace020 | 0xc | 0 | uses "CreatePlayer" | string in the body |
| 0x7000ace8a4 | 0xd8 | 3 | uses "^^^^^ Warning box: %s. " | string in the body |
| 0x7000ace984 | 0x24 | 0 | warning-box destructor: calls f_7000ace8a4 then frees | body read (batch 089) |
| 0x7000ace9a8 | 0x28 | 0 | warning-box destructor at this-8: f_7000ace8a4 then free | body read (batch 089) |
| 0x7000aceb94 | 0x1984 | 0 | uses "ol_RankedPlayNowLineup" | string in the body |
| 0x7000ad06a4 | 0xa4 | 0 | uses "StartDisconnectWarningBox!! %s(%s) " | string in the body |
| 0x7000ad0748 | 0x98 | 0 | uses "^^^^^ Warning box: %s. " | string in the body |
| 0x7000ad07e0 | 0x780 | 0 | uses "ChallengeRecieved_ClearAll" | string in the body |
| 0x7000ad0fdc | 0x170 | 1 | CoOpLobby handler: f_7000df0e34 then f_7000b72910 | body read (batch 089) |
| 0x7000ad1154 | 0x210 | 0 | sets host and peer ready state from arguments | body read (batch 089) |
| 0x7000ad1364 | 0xdc | 1 | uses "parentalblock" | string in the body |
| 0x7000ad1440 | 0x550 | 0 | uses "equence" | string in the body |
| 0x7000ad1990 | 0x2b0 | 0 | uses "chat" | string in the body |
| 0x7000ad1c40 | 0xe4 | 0 | uses "chat" | string in the body |
| 0x7000ad262c | 0xc | 0 | uses "ol_ChallengeRequest" | string in the body |
| 0x7000ad2ff0 | 0x37c | 0 | uses "StatusMessage" | string in the body |
| 0x7000ad35fc | 0xc | 0 | uses "CChallengeSystemState" | string in the body |
| 0x7000ad3854 | 0xb0 | 0 | CoOpLobby query: f_70008e16f0, f_7000b72740, f_7000b737a8 | body read (batch 089) |
| 0x7000ad390c | 0x5c | 0 | checks lobby state +0xc0==4, calls f_7000b72430 | body read (batch 089) |
| 0x7000ad3968 | 0x5c | 0 | checks lobby state +0xc0==4, calls f_7000b72430 | body read (batch 089) |
| 0x7000ad39c4 | 0x5c | 0 | checks lobby state +0xc0==4, calls f_7000b72430 | body read (batch 089) |
| 0x7000ad3a20 | 0x5c | 0 | checks lobby state +0xc0==4, calls f_7000b72430 | body read (batch 089) |
| 0x7000ad3a7c | 0x3c | 0 | CoOpLobby query via f_7000b723bc | body read (batch 089) |
| 0x7000ad3ab8 | 0x34 | 0 | CoOpLobby query via f_7000b72488 | body read (batch 089) |
| 0x7000ad3d70 | 0x114 | 1 | uses "TEAM_RANK_INV" | string in the body |
| 0x7000ad422c | 0x90 | 3 | uses "ol_RankedPlayNow" | string in the body |
| 0x7000ad42bc | 0x16c | 2 | uses "ScrollPitcherDown" | string in the body |
| 0x7000ad4428 | 0xc0 | 1 | uses "PlayerCard" | string in the body |
| 0x7000ad45d0 | 0x430 | 1 | formats %d%s and stores result at +0x1cc | body read (batch 089) |
| 0x7000ad4ec8 | 0xc | 0 | uses "ol_RankedPlayNow" | string in the body |
| 0x7000ad51e0 | 0x3c | 0 | logs Focus FAILED message via f_7000a8e3ec | body read (batch 089) |
| 0x7000ad521c | 0x34 | 0 | resets state and reports stats.bin read problem | body read (batch 089) |
| 0x7000ad52b0 | 0xc | 0 | uses "TeamSelect" | string in the body |
| 0x7000ad547c | 0xc | 0 | uses "PlayNowPassThrough" | string in the body |
| 0x7000ad54c0 | 0xe0 | 1 | uses "ROOM_TEXTURE_SLOT" | string in the body |
| 0x7000ad56d4 | 0xc | 0 | uses "ol_GameRoom" | string in the body |
| 0x7000ad5f78 | 0x44 | 0 | uses "CHATROOM ACTIVATED " | string in the body |
| 0x7000ad5fbc | 0x24 | 0 | uses "CHATROOM DEACTIVATED " | string in the body |
| 0x7000ad5fe0 | 0x164 | 0 | uses "game_options" | string in the body |
| 0x7000ad6368 | 0xe0 | 1 | uses "lobby_channel_players" | string in the body |
| 0x7000ad6448 | 0x15c | 0 | uses "ProcessLists GetChannelPlayers! " | string in the body |
| 0x7000ad65a4 | 0xc4 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000ad6b04 | 0xe0 | 1 | allocates and copies a basic_string node at +0x8 | body read (batch 089) |
| 0x7000ad6c1c | 0x20 | 1 | uses "PlayerList ACTIVATED " | string in the body |
| 0x7000ad6c3c | 0x20 | 1 | uses "PlayerList DEACTIVATED " | string in the body |
| 0x7000ad6c5c | 0xec | 0 | uses "current_player" | string in the body |
| 0x7000ad6d48 | 0x50 | 3 | uses "current_player" | string in the body |
| 0x7000ad6d98 | 0x100 | 0 | uses "IconBar_ShowChallengeOptions" | string in the body |
| 0x7000ad6e98 | 0x100 | 0 | uses "IconBar_ShowChallengeOptions" | string in the body |
| 0x7000ad6f98 | 0x184 | 0 | uses "IconBar_ShowChallengeOptions" | string in the body |
| 0x7000ad711c | 0x108 | 0 | uses "current_player" | string in the body |
| 0x7000ad7224 | 0xe8 | 0 | uses "IconBar_ShowChallengeOptions" | string in the body |
| 0x7000ad730c | 0x110 | 0 | uses "IconBar_ShowChallengeOptions" | string in the body |
| 0x7000ad741c | 0xac | 1 | uses "current_player" | string in the body |
| 0x7000ad74d0 | 0xb8 | 0 | uses "FAILED TO SET CURRENT PLAYER ID " | string in the body |
| 0x7000ad7588 | 0xe8 | 0 | uses "current_player" | string in the body |
| 0x7000ad7d5c | 0x160 | 1 | uses "WARNING Invalid skill has been passed into the CMLBPlayer " | string in the body |
| 0x7000ad7ecc | 0x198 | 1 | uses "WARNING Invalid state [%s] has been passed into the CMLBPlayer Default" | string in the body |
| 0x7000ad8074 | 0x54c | 12 | uses "WARNING player id PARAM WAS NOT FOUND IN copyFromResult " | string in the body |
| 0x7000ad85c0 | 0x228 | 3 | uses "platform_id" | string in the body |
| 0x7000ad8a5c | 0x11c | 2 | builds chat text elements from CHATTEXT and CHATOOB ids | body read (batch 089) |
| 0x7000ad8b78 | 0x2d4 | 0 | uses "^c%d^%s^c%d^: " | string in the body |
| 0x7000ad8f6c | 0x104 | 0 | uses "Please wait a while before sending another message." | string in the body |
| 0x7000ad9070 | 0x134 | 2 | uses "^c%d^%s^c%d^: " | string in the body |
| 0x7000ad91a4 | 0x50 | 1 | uses "lobby_channel_id" | string in the body |
| 0x7000ad9a74 | 0xdc | 0 | uses "player_profile.username" | string in the body |
| 0x7000ad9b60 | 0xb4 | 1 | uses "PLAYER_TEXTURE" | string in the body |
| 0x7000ad9cb8 | 0x2dc | 0 | uses "player_profile.skill_level_name" | string in the body |
| 0x7000ad9f94 | 0x1a4 | 1 | uses "OnlineRank-Veteran" | string in the body |
| 0x7000ada138 | 0xc | 0 | uses "ol_GamerCard" | string in the body |
| 0x7000ada5e8 | 0x180 | 0 | uses "ActionToUse" | string in the body |
| 0x7000ada768 | 0x90 | 0 | uses "UccIdListing" | string in the body |
| 0x7000ada7f8 | 0xd8 | 0 | uses "GameBootInvite" | string in the body |
| 0x7000ada98c | 0xc | 0 | uses "ol_HandleSystemMessage" | string in the body |
| 0x7000adaaf0 | 0x30c | 0 | uses "has_newly_completed_orders" | string in the body |
| 0x7000adadfc | 0xdc | 0 | uses "items_to_sell" | string in the body |
| 0x7000adaed8 | 0xd4 | 0 | uses "listing_id" | string in the body |
| 0x7000adb00c | 0xc | 0 | uses "ol_MarketplaceTutorial" | string in the body |
| 0x7000adb720 | 0x120 | 1 | uses "AUGMENT_TIMER" | string in the body |
| 0x7000adb840 | 0x64c | 0 | uses "start_filter" | string in the body |
| 0x7000adbe8c | 0xdc | 0 | uses "items_to_sell" | string in the body |
| 0x7000adbf68 | 0xe8 | 0 | uses "is_quacktion" | string in the body |
| 0x7000adc050 | 0x40 | 0 | uses "MY_ORDERS_DATA" | string in the body |
| 0x7000adc090 | 0x60 | 0 | uses "COMPLETED_ORDERS_DATA" | string in the body |
| 0x7000adc0f0 | 0x50 | 0 | uses "item_id" | string in the body |
| 0x7000adc140 | 0x230 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000adc370 | 0xc8 | 0 | uses "items.total_pages" | string in the body |
| 0x7000adc438 | 0xc8 | 0 | uses "orders.total_pages" | string in the body |
| 0x7000adc500 | 0x5c | 0 | uses "SEARCH_FILTER" | string in the body |
| 0x7000adc55c | 0x6c | 0 | uses "SEARCH_FILTER" | string in the body |
| 0x7000adc5c8 | 0x1cc | 0 | uses "SELLINSTANT" | string in the body |
| 0x7000adc794 | 0x7c | 0 | uses "Enter Price" | string in the body |
| 0x7000adc810 | 0x114 | 0 | uses "marketplace.sales_tax" | string in the body |
| 0x7000adc924 | 0x168 | 0 | uses "Search" | string in the body |
| 0x7000adcac8 | 0x7c | 0 | uses "MARKET_DATA_ITEM" | string in the body |
| 0x7000adcb44 | 0x58 | 0 | uses "MarketplaceFilter" | string in the body |
| 0x7000adcb9c | 0xd0 | 0 | uses "Buy/Sell Options" | string in the body |
| 0x7000adcc6c | 0x2fc | 0 | uses "Create Sell Order" | string in the body |
| 0x7000adcf68 | 0x260 | 1 | uses "Create Buy Order" | string in the body |
| 0x7000add1c8 | 0x148 | 1 | uses "Are you sure you wish to cancel this order?" | string in the body |
| 0x7000add604 | 0xfc | 0 | uses "^c2^EXPIRED" | string in the body |
| 0x7000add730 | 0xc | 0 | uses "ol_Marketplace" | string in the body |
| 0x7000addfb0 | 0xc | 0 | uses "ol_OpenPacksTutorial" | string in the body |
| 0x7000ade5a0 | 0x260 | 1 | uses "TOTAL_ITEMS_VISIBLE" | string in the body |
| 0x7000ade800 | 0x190 | 0 | uses "PM_DATA_REWARDS" | string in the body |
| 0x7000ade990 | 0xd0 | 0 | uses "item_draft_pack_id" | string in the body |
| 0x7000adea60 | 0xd8 | 0 | uses "item" | string in the body |
| 0x7000adeb38 | 0x8c | 0 | uses "PM_DATA_REWARDS" | string in the body |
| 0x7000adebe0 | 0x36c | 0 | uses "roster_player_id" | string in the body |
| 0x7000adef4c | 0x70 | 0 | uses "CHECK" | string in the body |
| 0x7000adefbc | 0xb4 | 0 | uses "type_id" | string in the body |
| 0x7000adf090 | 0x1b0 | 0 | uses "PM_DATA_REWARDS" | string in the body |
| 0x7000adf2a0 | 0xf4 | 0 | uses "RTTS_FOCUSED_PACKAGE_TYPE" | string in the body |
| 0x7000adf394 | 0x80 | 0 | uses "is_care_package" | string in the body |
| 0x7000adf414 | 0x154 | 0 | uses "type_id" | string in the body |
| 0x7000adf65c | 0x1cc | 0 | uses "PM_DATA_REWARDS" | string in the body |
| 0x7000adf828 | 0xc | 0 | uses "ol_OpenPacks" | string in the body |
| 0x7000adff30 | 0xc0 | 1 | uses "HOLD_FILL" | string in the body |
| 0x7000adfff0 | 0xa0 | 0 | uses "is_first_login" | string in the body |
| 0x7000ae0090 | 0x6c | 0 | uses "has_unlimited_reward" | string in the body |
| 0x7000ae00fc | 0x84 | 0 | uses "INFO" | string in the body |
| 0x7000ae0180 | 0xa4 | 0 | uses "CheckWSNotify.not" | string in the body |
| 0x7000ae0224 | 0x174 | 0 | uses "CheckWSNotify.not" | string in the body |
| 0x7000ae0470 | 0x2a0 | 0 | uses "login_data" | string in the body |
| 0x7000ae0710 | 0x1c4 | 0 | uses "policy_type" | string in the body |
| 0x7000ae08d4 | 0x30 | 1 | uses "survey_info" | string in the body |
| 0x7000ae0ad8 | 0xc | 0 | uses "ol_DailyLogin" | string in the body |
| 0x7000ae10d0 | 0xa8 | 1 | uses "PLACEHOLDER" | string in the body |
| 0x7000ae1178 | 0xc4 | 0 | uses "document_category" | string in the body |
| 0x7000ae123c | 0xc0 | 0 | uses "document_category" | string in the body |
| 0x7000ae131c | 0x118 | 0 | uses "document" | string in the body |
| 0x7000ae1680 | 0x88 | 0 | uses "Handbook_Content" | string in the body |
| 0x7000ae17dc | 0xc | 0 | uses "ol_Handbook" | string in the body |
| 0x7000ae1dd0 | 0xa4 | 1 | uses "CUR_ROW" | string in the body |
| 0x7000ae1e74 | 0xb8 | 0 | atoi-parses x3[0] and branches into CoOpLobby helpers | body read (batch 090) |
| 0x7000ae1f2c | 0x1d0 | 0 | uses "gameroom_game_options" | string in the body |
| 0x7000ae23ec | 0x64 | 2 | uses "playnow_game_options" | string in the body |
| 0x7000ae24d0 | 0x90 | 2 | uses "ol_ChallengeSettings" | string in the body |
| 0x7000ae258c | 0x90 | 0 | uses "CHALLENGE_OPTIONS" | string in the body |
| 0x7000ae268c | 0xe0 | 2 | switches on a byte argument, rejecting out-of-range option index | body read (batch 090) |
| 0x7000ae276c | 0x74 | 1 | uses "SettingsTable" | string in the body |
| 0x7000ae27e0 | 0xc | 0 | uses "ol_ChallengeSettings" | string in the body |
| 0x7000ae2dd0 | 0x2ac | 1 | uses "PITCHER_STAT_VALUE" | string in the body |
| 0x7000ae3140 | 0x54 | 0 | uses "Challenge EULA Show Accept" | string in the body |
| 0x7000ae31a8 | 0x50 | 0 | loads stats.bin resources 5 and 0x13, reports failure | body read (batch 090) |
| 0x7000ae3234 | 0x6c | 0 | uses "policy_type" | string in the body |
| 0x7000ae3338 | 0xa0 | 0 | uses "ChallengeInfoAndEULA" | string in the body |
| 0x7000ae3410 | 0x548 | 0 | uses "COTW ERROR: Missing Pitcher Info " | string in the body |
| 0x7000ae3958 | 0xc | 0 | uses "cotw_NavMain" | string in the body |
| 0x7000ae3f50 | 0x690 | 1 | uses "PITCHER_PROFILE" | string in the body |
| 0x7000ae4be8 | 0x1468 | 1 | uses "hader3" | string in the body |
| 0x7000ae6050 | 0xc | 1 | uses "cotw_Info" | string in the body |
| 0x7000ae62a0 | 0xc | 0 | uses "hrd_BatterSelect" | string in the body |
| 0x7000ae6400 | 0xe4 | 0 | uses "my_stats" | string in the body |
| 0x7000ae64e4 | 0x2c0 | 0 | uses "friend" | string in the body |
| 0x7000ae6b18 | 0x1c8 | 0 | uses "Challenge_Failed" | string in the body |
| 0x7000ae6ea8 | 0x134 | 0 | uses "LeaveHRDLobbyScreen" | string in the body |
| 0x7000ae7010 | 0x280 | 1 | uses "STADIUM_SURFACE_TYPE" | string in the body |
| 0x7000ae751c | 0x5f0 | 0 | uses "Please Wait..." | string in the body |
| 0x7000ae8010 | 0x304 | 1 | uses "m_iNumPlayersInLineup == %d " | string in the body |
| 0x7000ae8338 | 0xc | 0 | uses "hrd_Lobby" | string in the body |
| 0x7000ae8b10 | 0x280 | 0 | uses "league_player_id" | string in the body |
| 0x7000ae8f30 | 0xb8 | 1 | uses "PAGE" | string in the body |
| 0x7000ae90d4 | 0xc | 0 | uses "lgPlayerCardInfo" | string in the body |
| 0x7000ae9104 | 0xc | 0 | uses "lg_PlayerCard" | string in the body |
| 0x7000ae97c0 | 0xac | 1 | uses "SETTAB" | string in the body |
| 0x7000ae986c | 0x368 | 0 | uses "dynamic_league_filters" | string in the body |
| 0x7000ae9bd4 | 0x134 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000ae9d08 | 0x84 | 0 | uses "LG_AWARD_CP_DATA" | string in the body |
| 0x7000ae9e44 | 0x88 | 0 | uses "AwardDescTextArea" | string in the body |
| 0x7000ae9eec | 0x8c | 0 | uses "LG_AWARD_CP_DATA" | string in the body |
| 0x7000ae9fbc | 0xc | 0 | uses "lg_Awards" | string in the body |
| 0x7000aea59c | 0x7c | 0 | uses "LG_INJURY_DATA" | string in the body |
| 0x7000aea618 | 0x9c | 0 | uses "players.player[%d].id" | string in the body |
| 0x7000aea71c | 0xc | 0 | uses "lg_DisabledList" | string in the body |
| 0x7000aead10 | 0x80 | 1 | uses "CURRENT_YEAR" | string in the body |
| 0x7000aead90 | 0x104 | 0 | uses "source element is not a table or list" | string in the body |
| 0x7000aeae94 | 0x1dc | 0 | uses "LG_DH_DATA" | string in the body |
| 0x7000aeb238 | 0xc | 0 | uses "lg_DraftHistory" | string in the body |
| 0x7000aeb3b0 | 0x1b8 | 1 | uses "CURRENT_PLAYER_INDEX" | string in the body |
| 0x7000aeb568 | 0x170 | 0 | uses "position_counts" | string in the body |
| 0x7000aeb6d8 | 0x218 | 0 | uses "event_timer_in_seconds" | string in the body |
| 0x7000aeb8f0 | 0x140 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000aeba30 | 0x150 | 0 | uses "potential_players" | string in the body |
| 0x7000aebb80 | 0xa4 | 0 | uses "I have deactivated auto draft mode" | string in the body |
| 0x7000aebc24 | 0x64 | 0 | uses "league_player_id" | string in the body |
| 0x7000aebc88 | 0x64 | 0 | uses "league_player_id" | string in the body |
| 0x7000aebcec | 0x90 | 0 | uses "league_player_id1" | string in the body |
| 0x7000aebd7c | 0x88 | 0 | uses "league_player_id" | string in the body |
| 0x7000aebe04 | 0x104 | 0 | uses "league_scout_report_id" | string in the body |
| 0x7000aebf08 | 0xc8 | 0 | uses "LD_PLAYER_DATA_CURRENT_PLAYER" | string in the body |
| 0x7000aec034 | 0xe8 | 0 | uses "LD_PLAYER_DATA" | string in the body |
| 0x7000aec11c | 0xbc | 0 | uses "existing_players" | string in the body |
| 0x7000aec1d8 | 0x150 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000aec440 | 0x248 | 0 | uses "Custom Leagues Draft" | string in the body |
| 0x7000aec688 | 0x1b4 | 0 | uses "View Selected Team's Drafted Players" | string in the body |
| 0x7000aec83c | 0x32c | 0 | uses "league_draft.check_status" | string in the body |
| 0x7000aed168 | 0x474 | 0 | uses "Server starting draft" | string in the body |
| 0x7000aed5dc | 0xc | 1 | uses "lg_Draft" | string in the body |
| 0x7000aee800 | 0x118 | 1 | uses "CURRENT_FA_INDEX" | string in the body |
| 0x7000aee918 | 0x35c | 0 | uses "tart Texture Loader has [%u] Files! " | string in the body |
| 0x7000aeec74 | 0x30 | 0 | uses "league_player_id" | string in the body |
| 0x7000aeeca4 | 0x30 | 0 | uses "league_player_id" | string in the body |
| 0x7000aeecd4 | 0x104 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000aeedd8 | 0x104 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000aeefcc | 0xc8 | 0 | uses "Sign Player" | string in the body |
| 0x7000aef094 | 0xc8 | 0 | uses "Release Player" | string in the body |
| 0x7000aef290 | 0xc | 0 | uses "lg_FreeAgents" | string in the body |
| 0x7000aef9a0 | 0xac | 1 | uses "SETTAB" | string in the body |
| 0x7000aefa4c | 0x2b8 | 0 | uses "dynamic_filters" | string in the body |
| 0x7000aefd04 | 0x138 | 0 | uses "mlb_team_id" | string in the body |
| 0x7000aefe3c | 0x84 | 0 | uses "LG_LEADER_CP_DATA" | string in the body |
| 0x7000aeff78 | 0x9c | 0 | uses "LeaderDescTextArea" | string in the body |
| 0x7000af0074 | 0x8c | 0 | uses "LG_LEADER_CP_DATA" | string in the body |
| 0x7000af0100 | 0xc | 0 | uses "lg_LeagueLeaders" | string in the body |
| 0x7000af06f0 | 0x1b4 | 1 | uses "TRADING_TGT_BUDGET" | string in the body |
| 0x7000af08a4 | 0x47c | 0 | uses "league_team_id_override" | string in the body |
| 0x7000af0d20 | 0x448 | 0 | uses "target_league_player_ids" | string in the body |
| 0x7000af1184 | 0x250 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000af13d4 | 0x16c | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000af1540 | 0xc8 | 0 | uses "player[%d].id" | string in the body |
| 0x7000af1608 | 0x248 | 0 | uses "Hello, I have offered you a trade from: " | string in the body |
| 0x7000af18c0 | 0x74 | 0 | uses "LG_TRADE_FILTER" | string in the body |
| 0x7000af1934 | 0x7c | 0 | uses "LG_TRADE_FILTER" | string in the body |
| 0x7000af19b0 | 0x1f0 | 0 | uses "%.2fm" | string in the body |
| 0x7000af1ba0 | 0x180 | 1 | uses "LGT_TARGET_DATA" | string in the body |
| 0x7000af1d20 | 0x620 | 3 | uses "available_budget" | string in the body |
| 0x7000af2340 | 0xc | 0 | uses "lg_MakeTrade" | string in the body |
| 0x7000af2a38 | 0xd0 | 0 | uses "league_players" | string in the body |
| 0x7000af2b08 | 0x100 | 0 | uses "league_player" | string in the body |
| 0x7000af2c08 | 0xa4 | 0 | uses "total_pages" | string in the body |
| 0x7000af2cac | 0x70 | 0 | uses "HOF_DATA_CURRENT_PLAYER" | string in the body |
| 0x7000af2e30 | 0xc | 0 | uses "lg_HallOfFameInductees" | string in the body |
| 0x7000af3434 | 0x1d8 | 0 | uses "CHALLENGES" | string in the body |
| 0x7000af360c | 0x18 | 0 | calls the PLAYER_INFO lookup and returns 0 | body read (batch 090) |
| 0x7000af3624 | 0x38 | 0 | clears engine flag +0x390 after the PLAYER_INFO refresh | body read (batch 090) |
| 0x7000af3750 | 0x244 | 2 | uses "PLAYER_INFO" | string in the body |
| 0x7000af3e10 | 0xc | 0 | uses "ol_ChallengeList" | string in the body |
| 0x7000af4670 | 0x370 | 1 | uses "BUDDY_PLATFORM_NAMES" | string in the body |
| 0x7000af5234 | 0xac | 0 | uses "REPLACE_WITH_PROFILE_STRING" | string in the body |
| 0x7000af53d0 | 0x338 | 0 | uses "unfriend" | string in the body |
| 0x7000af5dc4 | 0x384 | 1 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000af631c | 0x2f0 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000af660c | 0x2f4 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000af6900 | 0x578 | 0 | uses "include_friends" | string in the body |
| 0x7000af6e78 | 0x68 | 0 | uses "target_accept" | string in the body |
| 0x7000af6ee0 | 0x6a0 | 0 | uses "PlatformUsername" | string in the body |
| 0x7000af7580 | 0x90 | 1 | uses "acct_id" | string in the body |
| 0x7000af7d18 | 0xc44 | 0 | uses "icon_theshow_logo" | string in the body |
| 0x7000af9790 | 0xc | 0 | uses "ol_FriendList" | string in the body |
| 0x7000af9f4c | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000af9f60 | 0x2e0 | 7 | copy-constructs a record: word copy, memmove, vector insert | body read (batch 090) |
| 0x7000afa240 | 0x168 | 5 | appends a record to the vector at this+0 | body read (batch 090) |
| 0x7000afa410 | 0x130 | 1 | uses "CURRENT_TRADE_INDEX" | string in the body |
| 0x7000afa540 | 0x158 | 0 | uses "league_trades" | string in the body |
| 0x7000afa698 | 0x94 | 0 | uses "league_trade_id" | string in the body |
| 0x7000afa72c | 0x94 | 0 | uses "league_trade_id" | string in the body |
| 0x7000afa7c0 | 0x94 | 0 | uses "league_trade_id" | string in the body |
| 0x7000afa854 | 0xac | 0 | uses "league_trade_id" | string in the body |
| 0x7000afa900 | 0x94 | 0 | uses "PROPOSED" | string in the body |
| 0x7000afaa68 | 0xf8 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000afab60 | 0x68 | 0 | uses "approve" | string in the body |
| 0x7000afabc8 | 0x1e4 | 0 | uses "Cancel Trade" | string in the body |
| 0x7000afae58 | 0x228 | 0 | uses "Trades Completed" | string in the body |
| 0x7000afb080 | 0xc | 0 | uses "lg_Transactions" | string in the body |
| 0x7000afb778 | 0x148 | 0 | uses "league_settings" | string in the body |
| 0x7000afb8c0 | 0x74 | 0 | uses "LG_SETTINGS_LIST" | string in the body |
| 0x7000afb9cc | 0xc | 0 | uses "lg_TeamSettings" | string in the body |
| 0x7000afc080 | 0xc0 | 1 | uses "CURRENT_PAGE" | string in the body |
| 0x7000afc140 | 0x90 | 0 | uses "league_id" | string in the body |
| 0x7000afc1d0 | 0xf8 | 0 | uses "events.total_pages" | string in the body |
| 0x7000afc338 | 0xc8 | 0 | uses "events.total_pages" | string in the body |
| 0x7000afc400 | 0xc | 0 | uses "lg_Events" | string in the body |
| 0x7000afc9e0 | 0x7c | 0 | uses "LG_AS_DATA" | string in the body |
| 0x7000afca5c | 0x7c | 0 | uses "league_id" | string in the body |
| 0x7000afcba0 | 0xc | 0 | uses "lg_AdvancementStatus" | string in the body |
| 0x7000afd180 | 0x1d0 | 0 | uses "PlayerCardShowFielder" | string in the body |
| 0x7000afd4f0 | 0x214 | 1 | uses "PAGE" | string in the body |
| 0x7000afd704 | 0x144 | 0 | uses "player.is_pitcher" | string in the body |
| 0x7000afd848 | 0x160 | 0 | uses "statbars.statpage.vcount" | string in the body |
| 0x7000afd9a8 | 0x78 | 0 | uses "ddPlayerCardInfo" | string in the body |
| 0x7000afdaf8 | 0xc | 0 | uses "ddPlayerCardInfo" | string in the body |
| 0x7000afdb28 | 0xc | 0 | uses "dd_PlayerCard" | string in the body |
| 0x7000afe2fc | 0x1fc | 0 | uses "DD_LINEUP_DATA_CURRENT_PLAYER" | string in the body |
| 0x7000afe4f8 | 0x78 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000afe570 | 0x1bc | 0 | uses "display_position" | string in the body |
| 0x7000afe72c | 0x1c8 | 0 | uses "lineup_position" | string in the body |
| 0x7000afe8f4 | 0x314 | 0 | uses "he organization" | string in the body |
| 0x7000afec08 | 0x14c | 0 | uses "he organization" | string in the body |
| 0x7000afed54 | 0x1ec | 0 | uses "he organization" | string in the body |
| 0x7000afefa0 | 0xc | 0 | uses "dd_Lineups" | string in the body |
| 0x7000aff580 | 0x184 | 0 | uses "DD_ROTATION_DATA" | string in the body |
| 0x7000aff704 | 0x70 | 0 | uses "CURRENT_PLAYER" | string in the body |
| 0x7000aff774 | 0x19c | 0 | uses "display_name" | string in the body |
| 0x7000aff910 | 0x12c | 0 | uses "arena_pitching_rotation" | string in the body |
| 0x7000affa3c | 0x184 | 0 | uses "player1[pitching_position]" | string in the body |
| 0x7000affc20 | 0xc | 0 | uses "dd_PitchingRotation" | string in the body |

</details>
<details>
<summary>0x7000b00000 – 0x7000b3ffff · 440 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000b003a8 | 0x108 | 0 | uses "description" | string in the body |
| 0x7000b004c0 | 0x220 | 1 | uses "MOST_PLAYED_HAS_RECORD" | string in the body |
| 0x7000b0075c | 0x134 | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000b00918 | 0x3e8 | 0 | uses "player_history.year.vcount" | string in the body |
| 0x7000b00d00 | 0xc | 1 | uses "ol_ChallengeReview" | string in the body |
| 0x7000b00ea0 | 0xf8 | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000b01098 | 0x9c | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000b01134 | 0x134 | 0 | uses "ChallengeOptions" | string in the body |
| 0x7000b012c0 | 0x220 | 1 | uses "ChallengeOptions" | string in the body |
| 0x7000b01510 | 0x248 | 1 | uses "CHALLENGE_OPTION" | string in the body |
| 0x7000b019d0 | 0xac | 1 | uses "SELECTED_OPTION_IDX" | string in the body |
| 0x7000b01bc4 | 0x74 | 0 | uses "SEARCH_FILTER" | string in the body |
| 0x7000b01ce0 | 0x1dc | 0 | uses "category_filters" | string in the body |
| 0x7000b01ebc | 0xf4 | 1 | uses "search_filter" | string in the body |
| 0x7000b02114 | 0xc | 0 | uses "FilteringOverlay" | string in the body |
| 0x7000b0280c | 0x18 | 0 | triggers the position_player_duty action and returns 0 | body read (batch 090) |
| 0x7000b02824 | 0xcc | 0 | builds command 0x5c85 and dispatches position_player_duty | body read (batch 090) |
| 0x7000b02900 | 0x238 | 1 | uses "SELECTED_MENU_INDEX" | string in the body |
| 0x7000b02b38 | 0x48 | 0 | starts SaveUserInventory when the +0xf38 object is ready | body read (batch 090) |
| 0x7000b02b80 | 0x2a0 | 0 | uses "missions_progress" | string in the body |
| 0x7000b03180 | 0xc | 0 | uses "BpCustomize" | string in the body |
| 0x7000b03790 | 0x1c | 0 | logs the free-player list size via f_70008c97e0 | body read (batch 090) |
| 0x7000b037cc | 0x84 | 0 | uses "ARENA_PANELS" | string in the body |
| 0x7000b0389c | 0x3c | 0 | uses "ARENA_PANELS" | string in the body |
| 0x7000b038f0 | 0x20 | 0 | clears the DiamondDynasty field +0x268 | body read (batch 090) |
| 0x7000b03918 | 0x68 | 0 | uses "ARENA_NOTIF" | string in the body |
| 0x7000b03980 | 0x170 | 0 | uses "program_id" | string in the body |
| 0x7000b03b00 | 0x374 | 1 | uses "OP_PLAYER_TOTAL_CARDS" | string in the body |
| 0x7000b03f98 | 0x4d0 | 0 | uses "BADGE%d" | string in the body |
| 0x7000b04468 | 0x10c | 1 | uses "PopupTab" | string in the body |
| 0x7000b045c0 | 0x34 | 0 | uses "dd_NavDiamondDynasty_BETA" | string in the body |
| 0x7000b04bc8 | 0x38 | 0 | rebuilds DYNAMIC_PANELS from the items list | body read (batch 090) |
| 0x7000b04c00 | 0x110 | 0 | uses "items" | string in the body |
| 0x7000b04f00 | 0x24 | 0 | deleting destructor: calls f_7000b04efc then frees | body read (batch 091) |
| 0x7000b04f80 | 0x160 | 1 | uses "DYNAMIC_PANELS" | string in the body |
| 0x7000b050e0 | 0xf8 | 1 | uses "items" | string in the body |
| 0x7000b051d8 | 0xc | 0 | uses "dd_Home" | string in the body |
| 0x7000b057c0 | 0x8a0 | 0 | uses "upcoming_reward" | string in the body |
| 0x7000b06060 | 0x20 | 0 | clears the int at +0x268 on the DiamondDynasty global | body read (batch 091) |
| 0x7000b06080 | 0x1d4 | 0 | parses the string option with strlen and memmove, tail f_7000b06254 | body read (batch 091) |
| 0x7000b0627c | 0x48 | 0 | uses "SINGLE_PLAYER" | string in the body |
| 0x7000b062c4 | 0xbc | 0 | uses "upcoming_reward" | string in the body |
| 0x7000b06380 | 0x140 | 0 | uses "only_packs" | string in the body |
| 0x7000b064c0 | 0x220 | 0 | uses "rating_coop" | string in the body |
| 0x7000b066f0 | 0x1cc | 1 | uses "TEXTURE_NAME" | string in the body |
| 0x7000b068f0 | 0x24 | 0 | deleting destructor: calls f_7000b068ec then frees | body read (batch 091) |
| 0x7000b06974 | 0x64 | 0 | uses "Achievement_WS_L" | string in the body |
| 0x7000b069d8 | 0x244 | 1 | uses "percent_complete" | string in the body |
| 0x7000b06c1c | 0xc | 1 | uses "dd_Play" | string in the body |
| 0x7000b0938c | 0x13c | 1 | copy-constructs a string vector into x0 using memmove | body read (batch 091) |
| 0x7000b094c8 | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000b094dc | 0x48 | 1 | uses "P_OVERVIEW" | string in the body |
| 0x7000b09524 | 0x48 | 0 | uses "DATA_PROG" | string in the body |
| 0x7000b0956c | 0x48 | 0 | uses "P_STATS" | string in the body |
| 0x7000b095b4 | 0x48 | 0 | uses "P_PXP" | string in the body |
| 0x7000b0963c | 0xc0 | 0 | uses "programs" | string in the body |
| 0x7000b096fc | 0x60 | 0 | uses "P_OVERVIEW" | string in the body |
| 0x7000b0975c | 0x48 | 0 | uses "LASTFIVE" | string in the body |
| 0x7000b097a4 | 0x98 | 0 | uses "filter_position" | string in the body |
| 0x7000b0983c | 0x48 | 0 | uses "DATA_PROG" | string in the body |
| 0x7000b09884 | 0x48 | 0 | uses "P_STATS" | string in the body |
| 0x7000b098cc | 0x40 | 0 | uses "DASHBOARD" | string in the body |
| 0x7000b0990c | 0x44 | 0 | uses "ScrollStats" | string in the body |
| 0x7000b09960 | 0x238 | 1 | uses "PLAYER_INFO" | string in the body |
| 0x7000b09c2c | 0x24 | 0 | deleting destructor: calls f_7000b09bd0 then frees | body read (batch 091) |
| 0x7000b09c80 | 0x230 | 0 | uses "online_stats" | string in the body |
| 0x7000b09eb0 | 0x140 | 2 | uses "CARD_%d_%d" | string in the body |
| 0x7000b09ff0 | 0xd0 | 2 | uses "cards" | string in the body |
| 0x7000b0a0c0 | 0x170 | 1 | uses "final_reward" | string in the body |
| 0x7000b0a230 | 0x11c | 1 | uses "next_reward" | string in the body |
| 0x7000b0a34c | 0xc | 0 | uses "dd_Progress" | string in the body |
| 0x7000b0ade0 | 0x40c | 0 | uses "super_charges" | string in the body |
| 0x7000b0b1ec | 0x110 | 0 | uses "audio_view" | string in the body |
| 0x7000b0b2fc | 0x1b4 | 0 | uses "No Doubt Home Run Call" | string in the body |
| 0x7000b0b4b0 | 0x100 | 0 | uses "card_data" | string in the body |
| 0x7000b0b5b0 | 0x280 | 0 | uses "super_charges" | string in the body |
| 0x7000b0b840 | 0x1e8 | 1 | uses "AWAY_PLAYER" | string in the body |
| 0x7000b0ba70 | 0x24 | 0 | deleting destructor: calls f_7000b0ba6c then frees | body read (batch 091) |
| 0x7000b0bb3c | 0xc | 0 | uses "dd_Build" | string in the body |
| 0x7000b0c11c | 0x74 | 0 | uses "collection_groups" | string in the body |
| 0x7000b0c380 | 0x24 | 0 | deleting destructor: calls f_7000b0c37c then frees | body read (batch 091) |
| 0x7000b0c40c | 0xc | 0 | uses "dd_Collect" | string in the body |
| 0x7000b0ca00 | 0x308 | 1 | uses "AUDIO_SELECT_MESSAGE" | string in the body |
| 0x7000b0cd6c | 0x3bc | 0 | uses "Invalid characters have been filtered out." | string in the body |
| 0x7000b0d128 | 0xe8 | 0 | atoi-parses option string, drives f_7000b0d210 SatValHorizontalSelector | body read (batch 091) |
| 0x7000b0d210 | 0x318 | 1 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000b0d528 | 0x44 | 0 | atoi-parses the option and checks (value/2) equals 6 | body read (batch 091) |
| 0x7000b0d658 | 0x184 | 0 | uses "location.vcount" | string in the body |
| 0x7000b0d7dc | 0x128 | 0 | uses "location[%d].index" | string in the body |
| 0x7000b0d904 | 0x180 | 0 | uses "Unable to preview audio at this time." | string in the body |
| 0x7000b0da84 | 0x4c | 0 | resets both locations through f_70008cb178 (location[%d].name) | body read (batch 091) |
| 0x7000b0dad0 | 0xdf8 | 0 | uses "he organization" | string in the body |
| 0x7000b0ea18 | 0x48 | 0 | atoi-parses option, applies accent colour via f_7000b12164 | body read (batch 091) |
| 0x7000b0ea60 | 0x39c | 0 | uses "confirm" | string in the body |
| 0x7000b0edfc | 0xac | 0 | uses "Color%d" | string in the body |
| 0x7000b0eea8 | 0xec | 0 | uses "Color%d" | string in the body |
| 0x7000b0ef94 | 0xc0 | 0 | uses "Team%d" | string in the body |
| 0x7000b0f054 | 0x7c | 0 | atoi delta added into byte +0x218, builds MLBColor%d%d | body read (batch 091) |
| 0x7000b0f0d0 | 0x2e0 | 0 | ASTC codec code | strings name the library |
| 0x7000b0f3b0 | 0xd8 | 1 | uses "psnMatchEventId" | string in the body |
| 0x7000b0f488 | 0x21c | 0 | uses "secondary_saturation" | string in the body |
| 0x7000b0f6b0 | 0x1e0 | 0 | uses "secondary_saturation" | string in the body |
| 0x7000b0f890 | 0x27c | 0 | uses "ARENA_AUDIO_LOCATIONS" | string in the body |
| 0x7000b0fefc | 0x24 | 0 | deleting destructor: calls f_7000b0fc50 then frees | body read (batch 091) |
| 0x7000b0ff20 | 0x640 | 0 | uses "Team Color 2" | string in the body |
| 0x7000b10560 | 0x790 | 0 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000b10cf0 | 0x470 | 1 | uses "m_pTeamColorTex[%d]" | string in the body |
| 0x7000b11450 | 0x170 | 1 | sanitises input string, builds FavoriteColorSpriteUE_%d via f_7000b115c0 | body read (batch 091) |
| 0x7000b115c0 | 0xd0 | 2 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000b11690 | 0x860 | 2 | uses "location[%d].name" | string in the body |
| 0x7000b12000 | 0x164 | 1 | uses "MLBColor%d%d" | string in the body |
| 0x7000b12164 | 0x100 | 1 | uses "Your team's second accent color." | string in the body |
| 0x7000b12264 | 0xc | 0 | uses "dd_EditTeam" | string in the body |
| 0x7000b12860 | 0x1b8 | 1 | uses "CARD" | string in the body |
| 0x7000b12a98 | 0x2a4 | 0 | converts string argument with strlen and memmove into lineup data | body read (batch 091) |
| 0x7000b12d70 | 0x24 | 0 | deleting destructor: calls f_7000b12d6c then frees | body read (batch 091) |
| 0x7000b12e28 | 0xc | 0 | uses "dd_Events" | string in the body |
| 0x7000b12fa0 | 0x314 | 1 | uses "TAB_LINEUP_SELECT" | string in the body |
| 0x7000b132b4 | 0xe0 | 0 | uses "arena_cards" | string in the body |
| 0x7000b133e4 | 0x58 | 0 | when +0x274 >= 1 opens the PlayerCard panel | body read (batch 091) |
| 0x7000b1343c | 0xd4 | 0 | uses "RIGHT" | string in the body |
| 0x7000b13510 | 0xb0 | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| 0x7000b135c0 | 0xc0 | 0 | uses "SELL_CARD" | string in the body |
| 0x7000b136d0 | 0x5c | 0 | validates positions through f_7000b179f8 all_positions, reads +0xc8 | body read (batch 091) |
| 0x7000b1372c | 0x94 | 0 | uses "filter_pos_name" | string in the body |
| 0x7000b137c0 | 0x350 | 0 | uses "position" | string in the body |
| 0x7000b13b10 | 0x9c | 0 | uses "filter_pos_name" | string in the body |
| 0x7000b13bcc | 0x148 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b13d14 | 0x1a0 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b13eb4 | 0x100 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b13fb4 | 0x84 | 0 | uses "ary_moment" | string in the body |
| 0x7000b14038 | 0x150 | 0 | uses "FILT_TYPE" | string in the body |
| 0x7000b14188 | 0xac | 0 | uses "OVR_LIMIT" | string in the body |
| 0x7000b1424c | 0x94 | 0 | uses "ACTIVE_WILD_CARD%d" | string in the body |
| 0x7000b142e0 | 0x44 | 0 | resets the roster at +0x290 and calls LoadRosterFileFromDisk | body read (batch 091) |
| 0x7000b14324 | 0x5c | 0 | uses "mini_run_id" | string in the body |
| 0x7000b14380 | 0x448 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b147c8 | 0x118 | 0 | uses "category_filters" | string in the body |
| 0x7000b148e0 | 0x1a0 | 0 | uses "return_index" | string in the body |
| 0x7000b14a80 | 0xa00 | 0 | uses "he organization" | string in the body |
| 0x7000b15480 | 0xd0 | 0 | uses "mini_squad_id" | string in the body |
| 0x7000b15550 | 0x12c | 0 | uses "mini_squad_id" | string in the body |
| 0x7000b1567c | 0x198 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b15814 | 0xf4 | 0 | uses "mini_squad_id" | string in the body |
| 0x7000b15908 | 0x13c | 0 | uses "mini_run_id" | string in the body |
| 0x7000b15a44 | 0x14c | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b15b90 | 0x310 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b15ea0 | 0x368 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b16208 | 0x118 | 0 | uses "category_filters" | string in the body |
| 0x7000b16320 | 0xb0 | 0 | uses "raid_team_id" | string in the body |
| 0x7000b163d0 | 0x7c0 | 0 | uses "he organization" | string in the body |
| 0x7000b16b90 | 0xe4 | 0 | uses "raid_team_id" | string in the body |
| 0x7000b16c74 | 0x110 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b16d84 | 0xac | 0 | uses "raid_team_id" | string in the body |
| 0x7000b16e30 | 0xac | 0 | uses "raid_team_id" | string in the body |
| 0x7000b16edc | 0xb0 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b17098 | 0x24 | 0 | deleting destructor: calls f_7000b17014 then frees | body read (batch 091) |
| 0x7000b1738c | 0x518 | 1 | uses "ACTIVE_WILD_CARD%d" | string in the body |
| 0x7000b178a4 | 0x154 | 2 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b179f8 | 0x304 | 2 | uses "all_positions" | string in the body |
| 0x7000b17cfc | 0x154 | 1 | uses "0,1,3,4,5,6,7,8,9,10" | string in the body |
| 0x7000b17e50 | 0x1f0 | 1 | uses "PLAYER_FILTER" | string in the body |
| 0x7000b18040 | 0x108 | 3 | uses "position" | string in the body |
| 0x7000b18148 | 0xc | 0 | uses "dd_MySquad" | string in the body |
| 0x7000b18740 | 0x258 | 1 | uses "TAB_LINEUP_SELECT" | string in the body |
| 0x7000b18998 | 0xe0 | 0 | uses "arena_cards" | string in the body |
| 0x7000b18ac8 | 0x58 | 0 | when +0x104 >= 1 opens the PlayerCard panel | body read (batch 091) |
| 0x7000b18b20 | 0xd0 | 0 | uses "RIGHT" | string in the body |
| 0x7000b18bf0 | 0xb0 | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| 0x7000b18ca0 | 0xbc | 0 | uses "SELL_CARD" | string in the body |
| 0x7000b18dac | 0x64 | 0 | validates positions through f_7000b1a558 all_positions, reads +0xc8 | body read (batch 091) |
| 0x7000b18e10 | 0x350 | 0 | uses "position" | string in the body |
| 0x7000b19180 | 0x164 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b192e4 | 0x1a0 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b19484 | 0x100 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b19584 | 0xac | 0 | uses "OVR_LIMIT" | string in the body |
| 0x7000b19650 | 0x3d0 | 0 | uses "he organization" | string in the body |
| 0x7000b19a20 | 0x110 | 0 | uses "singles_player_ovr_min" | string in the body |
| 0x7000b19b30 | 0x158 | 0 | uses "he organization" | string in the body |
| 0x7000b19c88 | 0xf0 | 0 | uses "arena_team_id" | string in the body |
| 0x7000b19d78 | 0xc8 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b19e40 | 0xb8 | 0 | uses "arena_team_id" | string in the body |
| 0x7000b19fe0 | 0x24 | 0 | deleting destructor: calls f_7000b19f5c then frees | body read (batch 091) |
| 0x7000b1a158 | 0x2ac | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000b1a404 | 0x154 | 2 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b1a558 | 0x304 | 2 | uses "all_positions" | string in the body |
| 0x7000b1a85c | 0x108 | 2 | uses "filter_pos_name" | string in the body |
| 0x7000b1a964 | 0xc | 0 | uses "dd_EventSquad" | string in the body |
| 0x7000b1af44 | 0xa8 | 0 | uses "achievement_catagory" | string in the body |
| 0x7000b1afec | 0x114 | 0 | uses "achievement_catagory" | string in the body |
| 0x7000b1b134 | 0x24 | 0 | deleting destructor: calls f_7000b1b130 then frees | body read (batch 091) |
| 0x7000b1b160 | 0xc | 0 | uses "dd_Achievements" | string in the body |
| 0x7000b1b750 | 0x22c | 1 | uses "HAS_RECORDS" | string in the body |
| 0x7000b1b97c | 0x220 | 0 | uses "MatchupList" | string in the body |
| 0x7000b1bb9c | 0x60 | 0 | uses "current_row" | string in the body |
| 0x7000b1bbfc | 0x94 | 0 | uses "MatchupList" | string in the body |
| 0x7000b1bc9c | 0x9c | 0 | uses "MatchupList" | string in the body |
| 0x7000b1bd38 | 0x64 | 0 | uses "current_row" | string in the body |
| 0x7000b1bd9c | 0x90 | 0 | uses "current_row" | string in the body |
| 0x7000b1bea8 | 0x28 | 0 | deleting destructor: calls f_7000b1be70 then frees | body read (batch 091) |
| 0x7000b1c080 | 0x308 | 0 | uses "current_row" | string in the body |
| 0x7000b1c388 | 0xc | 0 | uses "dd_MatchupRating" | string in the body |
| 0x7000b1c980 | 0x220 | 1 | uses "PLAYER" | string in the body |
| 0x7000b1cba0 | 0x24c | 0 | uses "remaining_time" | string in the body |
| 0x7000b1cdec | 0x60 | 0 | uses "player_stash" | string in the body |
| 0x7000b1ce4c | 0x64 | 0 | uses "player_stash" | string in the body |
| 0x7000b1ceb0 | 0xd0 | 0 | uses "player_stash" | string in the body |
| 0x7000b1d128 | 0x28 | 0 | deleting destructor: calls f_7000b1d060 then frees | body read (batch 091) |
| 0x7000b1d370 | 0x220 | 0 | uses "^c2^EXPIRED" | string in the body |
| 0x7000b1d590 | 0xc | 0 | uses "ol_Supercharged" | string in the body |
| 0x7000b1dd10 | 0x1e4 | 1 | uses "NONE" | string in the body |
| 0x7000b1def4 | 0x44 | 0 | stores the skill level from f_7000b1ea0c into +0x98 | body read (batch 091) |
| 0x7000b1df38 | 0xb8 | 0 | uses "VSCPU_VALUE.SKILL_LEVEL.VCOUNT" | string in the body |
| 0x7000b1dff0 | 0x28 | 0 | logs stats.bin read failure then refreshes via f_70008c5560 | body read (batch 091) |
| 0x7000b1e018 | 0x6a8 | 0 | uses "DiamondDynasty" | string in the body |
| 0x7000b1e6c0 | 0x6c | 0 | atoi-parses the option then calls f_7000a56dd4 | body read (batch 091) |
| 0x7000b1e72c | 0x48 | 0 | uses "VS_CPU" | string in the body |
| 0x7000b1e7ac | 0x24 | 0 | deleting destructor: calls f_7000b1e7a8 then frees | body read (batch 091) |
| 0x7000b1ea0c | 0xc4 | 3 | uses "VSCPU_VALUE.SKILL_LEVEL[%d]" | string in the body |
| 0x7000b1ead0 | 0xc | 0 | uses "dd_PlayNowVsCPU" | string in the body |
| 0x7000b1f0c0 | 0x308 | 1 | uses "INVITE_USER_STATUS_TAB" | string in the body |
| 0x7000b1f3c8 | 0x254 | 0 | uses "sort_column" | string in the body |
| 0x7000b1f61c | 0x224 | 0 | uses "coopseason" | string in the body |
| 0x7000b1f840 | 0x2c8 | 0 | uses "player_complaint_reasons" | string in the body |
| 0x7000b1fb08 | 0x1e0 | 1 | uses "leaderboard.player[%d].arena_team_id" | string in the body |
| 0x7000b1fce8 | 0x80 | 1 | uses "leaderboard" | string in the body |
| 0x7000b1fd68 | 0x98 | 0 | uses "leaderboard.total_pages" | string in the body |
| 0x7000b1fe00 | 0x98 | 0 | uses "leaderboard.total_pages" | string in the body |
| 0x7000b1fea8 | 0x4c | 0 | uses "ARENA_STATSD" | string in the body |
| 0x7000b1fef4 | 0x1ac | 0 | uses "leaderboard.player[%d].saturation" | string in the body |
| 0x7000b200a0 | 0x1ac | 0 | uses "leaderboard_columns.column[%d].name" | string in the body |
| 0x7000b2024c | 0x8c | 0 | uses "leaderboard.player[%d].arena_team_id" | string in the body |
| 0x7000b202d8 | 0x80 | 0 | uses "leaderboard.player[%d].arena_team_id" | string in the body |
| 0x7000b20358 | 0x148 | 0 | uses "player_name" | string in the body |
| 0x7000b204a0 | 0x1a4 | 0 | uses "leaderboard.player[%d].platform_acct_id" | string in the body |
| 0x7000b20644 | 0x230 | 1 | uses "leaderboard.player[%d].arena_team_id" | string in the body |
| 0x7000b20a98 | 0x24 | 0 | deleting destructor: calls f_7000b208d0 then frees | body read (batch 091) |
| 0x7000b20b1c | 0x494 | 0 | uses "No qualifying teams" | string in the body |
| 0x7000b20fb0 | 0x120 | 2 | uses "arena_team_id" | string in the body |
| 0x7000b210d0 | 0xc | 0 | uses "dd_Standings" | string in the body |
| 0x7000b217e0 | 0x1fc | 1 | uses "OPTION_COUNT" | string in the body |
| 0x7000b21a10 | 0xe0 | 0 | uses "AG_CURRENT_TEAM" | string in the body |
| 0x7000b21af8 | 0x4c | 0 | atoi-parses the argument into the int at +0x98 | body read (batch 091) |
| 0x7000b21b44 | 0x124 | 0 | uses "arena_game_details" | string in the body |
| 0x7000b21c9c | 0x24 | 0 | deleting destructor: calls f_7000b21c98 then frees | body read (batch 091) |
| 0x7000b21d88 | 0xc | 0 | uses "dd_PostGameDetails" | string in the body |
| 0x7000b22380 | 0x478 | 1 | uses "COLOR_FIELD_NAME" | string in the body |
| 0x7000b227f8 | 0xc8 | 0 | increments the colour index +0x120 and refreshes Color Fields | body read (batch 091) |
| 0x7000b228c0 | 0xd0 | 0 | adds 8 to the colour index +0x120 and refreshes Color Fields | body read (batch 091) |
| 0x7000b22990 | 0x6e8 | 0 | large colour-editor update driving the AdjustHueIndicator slider | body read (batch 091) |
| 0x7000b23078 | 0x130 | 0 | uses "Clipboard_OUT" | string in the body |
| 0x7000b231b8 | 0x350 | 0 | uses "Color Fields" | string in the body |
| 0x7000b23508 | 0x364 | 0 | uses "Color Fields" | string in the body |
| 0x7000b238d0 | 0x18 | 0 | refreshes the Color Fields panel and returns 0 | body read (batch 091) |
| 0x7000b23a2c | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23ae4 | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23b9c | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23c54 | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23d0c | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23dc4 | 0xb8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b23e7c | 0x94 | 0 | applies x20 to the +0x748 widget, stores +0x128 | body read (batch 091) |
| 0x7000b23f10 | 0x98 | 0 | applies 1 to the +0x748 widget, stores +0x128 | body read (batch 091) |
| 0x7000b23fa8 | 0x30 | 0 | steps the +0x748 widget then refreshes Color Fields | body read (batch 091) |
| 0x7000b23fd8 | 0x30 | 0 | steps the +0x748 widget then refreshes Color Fields | body read (batch 091) |
| 0x7000b24008 | 0xe0 | 0 | uses "Clipboard_OUT" | string in the body |
| 0x7000b240e8 | 0x8c | 0 | uses "Clipboard_OUT" | string in the body |
| 0x7000b24174 | 0x98 | 0 | sets the +0x748 widget to 0, stores +0x128 | body read (batch 091) |
| 0x7000b2420c | 0x30 | 0 | steps the +0x748 widget then refreshes Color Fields | body read (batch 091) |
| 0x7000b2423c | 0x100 | 0 | uses "Clipboard_OUT" | string in the body |
| 0x7000b2437c | 0x318 | 0 | uses "Color Fields" | string in the body |
| 0x7000b24694 | 0x68 | 0 | switches on layout byte +0x123 and formats Horz%d | body read (batch 091) |
| 0x7000b246fc | 0x70 | 0 | switches on +0x123 and rebuilds the Horz%d widgets | body read (batch 091) |
| 0x7000b2476c | 0x170 | 0 | uses "LogoTeam%d_%d" | string in the body |
| 0x7000b248dc | 0x164 | 0 | uses "LogoTeam%d_%d" | string in the body |
| 0x7000b24a40 | 0x40 | 0 | for +0x123 < 4 builds FavoriteColorSprite_%d from +0x758 | body read (batch 091) |
| 0x7000b24a80 | 0x80 | 0 | switches on +0x123 building PresetColor%d%d and Horz%d | body read (batch 091) |
| 0x7000b24b00 | 0xf8 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b24d70 | 0x90 | 0 | strcmp against the name at x1+0x54a then calls f_70007accbc | body read (batch 091) |
| 0x7000b24e00 | 0x1ec | 0 | gathers the LogoAll asset list and rebuilds logo widgets | body read (batch 091) |
| 0x7000b24fec | 0xb4 | 0 | uses "normal" | string in the body |
| 0x7000b250a0 | 0x8c | 0 | uses "FlipX" | string in the body |
| 0x7000b2512c | 0xa4 | 0 | atoi-parses an 8-way colour index, refreshes Color Fields | body read (batch 091) |
| 0x7000b251d0 | 0x5a0 | 0 | uses "DDLogoCreated" | string in the body |
| 0x7000b25770 | 0x308 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b25a78 | 0x104 | 0 | reads the +0x750 widget value and applies it, then Color Fields | body read (batch 091) |
| 0x7000b25b7c | 0xe4 | 0 | strcmp on the name at x1+0xd2b, then applies the preset | body read (batch 091) |
| 0x7000b25c60 | 0x9c | 0 | uses "save" | string in the body |
| 0x7000b25cfc | 0xc8 | 0 | clears a buffer with memset and commits it via f_70016aa000 | body read (batch 091) |
| 0x7000b25dc4 | 0x98 | 0 | for tab +0x120 <= 8 applies logos and refreshes | body read (batch 091) |
| 0x7000b25e5c | 0x80 | 0 | loads the logo buffer with memset and stores count +0x7b8 | body read (batch 091) |
| 0x7000b25edc | 0xf8 | 0 | for tab +0x120 <= 8 applies logo set then f_70016a57a0 | body read (batch 091) |
| 0x7000b25fd4 | 0x98 | 0 | for tab +0x120 <= 8 applies the selected logo | body read (batch 091) |
| 0x7000b2606c | 0x2b4 | 0 | uses "Change Color on Selected" | string in the body |
| 0x7000b26320 | 0x1f8 | 0 | uses "Erase Layers Under This One" | string in the body |
| 0x7000b26518 | 0xb8 | 0 | uses "Load/Save Logo" | string in the body |
| 0x7000b265d0 | 0x470 | 0 | uses "uniform_favorite_colors" | string in the body |
| 0x7000b26bd4 | 0xe8 | 8 | frees and reinitialises the buffer pointer at +0x18 | body read (batch 091) |
| 0x7000b26cbc | 0x24 | 0 | deleting destructor: calls f_7000b26b8c then frees | body read (batch 091) |
| 0x7000b26ce0 | 0x364 | 0 | uses "Color Fields" | string in the body |
| 0x7000b270e0 | 0x1b0 | 4 | uses "FavoriteColorSprite_%d" | string in the body |
| 0x7000b27290 | 0x6a0 | 2 | uses "PresetColor%d%d" | string in the body |
| 0x7000b27930 | 0x220 | 1 | uses "AmericanLeague_Color%d%d" | string in the body |
| 0x7000b27ea4 | 0x148 | 0 | uses "ArtSelectScrollBar" | string in the body |
| 0x7000b27fec | 0x704 | 0 | uses "Rot: %4.1f" | string in the body |
| 0x7000b286f0 | 0x4d0 | 1 | uses "^b2^ Stamp " | string in the body |
| 0x7000b28bc0 | 0x260 | 1 | uses "Expand: %4.1f" | string in the body |
| 0x7000b28f38 | 0x198 | 23 | uses "Color Fields" | string in the body |
| 0x7000b290d0 | 0x544 | 3 | uses "AdjustHueIndicator" | string in the body |
| 0x7000b29700 | 0xe0 | 8 | uses "Horz%d" | string in the body |
| 0x7000b29918 | 0xc | 0 | uses "LogoEditor" | string in the body |
| 0x7000b2a010 | 0x130 | 0 | uses "VSCPU_VALUE.SKILL_LEVEL.VCOUNT" | string in the body |
| 0x7000b2a140 | 0x4a8 | 0 | uses "leaderboard_type" | string in the body |
| 0x7000b2a620 | 0x24 | 0 | deleting destructor: calls f_7000b2a61c then frees | body read (batch 091) |
| 0x7000b2a734 | 0xc | 0 | uses "dd_ExtraEarningsTeamList" | string in the body |
| 0x7000b2ad30 | 0x2dc | 1 | uses "UNIFORM_EQUIPPED" | string in the body |
| 0x7000b2b00c | 0xa0 | 0 | atoi-parses the value into byte +0x98 then applies it | body read (batch 091) |
| 0x7000b2b0ac | 0x14c | 0 | uses "unlock_id2" | string in the body |
| 0x7000b2b200 | 0x1e4 | 0 | uses "unlock_id2" | string in the body |
| 0x7000b2b428 | 0xa0 | 0 | atoi-parses a count and clamps +0xf4 plus it to 30 | body read (batch 091) |
| 0x7000b2b4c8 | 0x8c | 0 | when +0xf4 bit31 clear, atoi-parses and updates items | body read (batch 091) |
| 0x7000b2b67c | 0x18 | 0 | refreshes the items list and returns 0 | body read (batch 091) |
| 0x7000b2b694 | 0x9c | 0 | uses "home_uniform_id" | string in the body |
| 0x7000b2b730 | 0x3b8 | 0 | uses "filter_special" | string in the body |
| 0x7000b2bb94 | 0x2c | 0 | deleting destructor: calls f_7000b2bb5c then frees | body read (batch 091) |
| 0x7000b2c0f8 | 0x608 | 0 | uses "The Negro Leagues" | string in the body |
| 0x7000b2c760 | 0x220 | 4 | uses "items" | string in the body |
| 0x7000b2c980 | 0xc | 0 | uses "dd_UniformManagement" | string in the body |
| 0x7000b2cfb8 | 0x468 | 0 | uses "viewed_featured_rewards" | string in the body |
| 0x7000b2d420 | 0x368 | 0 | uses "viewed_featured_rewards" | string in the body |
| 0x7000b2d7c0 | 0x24 | 0 | deleting destructor: calls f_7000b2d7bc then frees | body read (batch 091) |
| 0x7000b2d814 | 0xc | 0 | uses "ol_SeasonsDetailsFlow" | string in the body |
| 0x7000b2d974 | 0x9c | 0 | uses "seconds_left" | string in the body |
| 0x7000b2dc00 | 0x24 | 0 | deleting destructor: calls f_7000b2dbfc then frees | body read (batch 091) |
| 0x7000b2dc68 | 0xc | 0 | uses "rkd_RankedMain" | string in the body |
| 0x7000b2e43c | 0x24 | 0 | deleting destructor: calls f_7000b2e438 then frees | body read (batch 091) |
| 0x7000b2e4a4 | 0xc | 0 | uses "rkd_WeekendClassicLeaderboard" | string in the body |
| 0x7000b2ec7c | 0x24 | 0 | deleting destructor: calls f_7000b2ec78 then frees | body read (batch 091) |
| 0x7000b2ece4 | 0xc | 0 | uses "rkd_WeekendClassicPreview" | string in the body |
| 0x7000b2f420 | 0x24 | 0 | deleting destructor: calls f_7000cbf328 then frees | body read (batch 091) |
| 0x7000b2f444 | 0xc | 0 | uses "dd_SelectStarter" | string in the body |
| 0x7000b2f5b0 | 0x128 | 0 | uses "DATA_EQ" | string in the body |
| 0x7000b2f6d8 | 0x30 | 0 | advances the 0..14 player-texture index at +0xdc0 | body read (batch 091) |
| 0x7000b2f708 | 0x190 | 0 | uses "DATA_EQ_CURRENT" | string in the body |
| 0x7000b2f898 | 0x304 | 0 | uses "Equipping this Bat Skin overrides all bat visuals for every player on " | string in the body |
| 0x7000b2ff6c | 0xa0 | 0 | uses "filter_special" | string in the body |
| 0x7000b3000c | 0x6c | 0 | uses "item_slot" | string in the body |
| 0x7000b30078 | 0x28 | 0 | formats item_id_%d for the given slot | body read (batch 091) |
| 0x7000b300b0 | 0x1e8 | 1 | uses "PLAYER_TEXTURE" | string in the body |
| 0x7000b3063c | 0x24 | 0 | deleting destructor: calls f_7000b30588 then frees | body read (batch 091) |
| 0x7000b30990 | 0x190 | 1 | uses "SetEquipmentScroller" | string in the body |
| 0x7000b30b20 | 0x624 | 2 | uses "item_id_%d" | string in the body |
| 0x7000b31144 | 0x100 | 2 | uses "Player Texture3" | string in the body |
| 0x7000b312b0 | 0x1d8 | 1 | uses "has_item_equipped" | string in the body |
| 0x7000b31488 | 0xc | 0 | uses "dd_Equipment" | string in the body |
| 0x7000b31aa0 | 0x2a4 | 1 | uses "TAB_LINEUP_SELECT" | string in the body |
| 0x7000b31d44 | 0x200 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b31fbc | 0x134 | 0 | uses "arena_cards" | string in the body |
| 0x7000b320f0 | 0xb0 | 0 | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | body read (batch 091) |
| 0x7000b321a0 | 0x7c | 0 | uses "SELL_CARD" | string in the body |
| 0x7000b32270 | 0x60 | 0 | validates the position name via f_7000b339bc, stores +0xac | body read (batch 091) |
| 0x7000b322d0 | 0x354 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b32644 | 0x16c | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b327b0 | 0x1a0 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b32950 | 0x100 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b32b30 | 0xf4 | 0 | uses "BR_LINEUP" | string in the body |
| 0x7000b32c30 | 0x12c | 0 | uses "arena_cards" | string in the body |
| 0x7000b32d5c | 0x44 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b32da0 | 0x84 | 0 | uses "br_win_threshold" | string in the body |
| 0x7000b32e2c | 0x54 | 0 | uses "gauntlet_price" | string in the body |
| 0x7000b32e80 | 0x210 | 0 | uses "geModuleSetupPartyMatch" | string in the body |
| 0x7000b33090 | 0x90 | 0 | uses "squad_type" | string in the body |
| 0x7000b33120 | 0x1b0 | 0 | uses "he organization" | string in the body |
| 0x7000b332d0 | 0xe4 | 0 | uses "arena_team_id" | string in the body |
| 0x7000b333b4 | 0xbc | 0 | uses "arena_team_id" | string in the body |
| 0x7000b33470 | 0xa8 | 0 | uses "arena_team_id" | string in the body |
| 0x7000b33738 | 0x284 | 0 | uses "ARENACARD_BR%d" | string in the body |
| 0x7000b339bc | 0x340 | 2 | uses "filter_pos_name" | string in the body |
| 0x7000b33cfc | 0x154 | 1 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b33e50 | 0x108 | 1 | uses "filter_pos_name" | string in the body |
| 0x7000b33f58 | 0xc | 0 | uses "dd_GauntletDraft" | string in the body |
| 0x7000b34550 | 0x2c0 | 1 | uses "TAB_LINEUP_SELECT" | string in the body |
| 0x7000b34810 | 0x2b0 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b34b38 | 0x138 | 0 | uses "arena_cards" | string in the body |
| 0x7000b34c70 | 0xb0 | 0 | atoi setter then DD_LINEUP_DATA lookups via f_7000b36284/f_7000911538 | body read (batch 092) |
| 0x7000b34d20 | 0x7c | 0 | uses "SELL_CARD" | string in the body |
| 0x7000b34e10 | 0x1a8 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b34fb8 | 0x100 | 0 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b350e4 | 0xf4 | 0 | uses "BR_LINEUP" | string in the body |
| 0x7000b351d8 | 0x68 | 0 | uses "Tournament not ready" | string in the body |
| 0x7000b35240 | 0x170 | 0 | uses "tournament_team" | string in the body |
| 0x7000b353b0 | 0x80 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b35430 | 0x1d8 | 0 | uses "he organization" | string in the body |
| 0x7000b35608 | 0x10c | 0 | uses "tournament_team" | string in the body |
| 0x7000b35714 | 0xe4 | 0 | uses "tournament_team" | string in the body |
| 0x7000b357f8 | 0xd0 | 0 | uses "tournament_team" | string in the body |
| 0x7000b358c8 | 0xc8 | 0 | uses "Team Description" | string in the body |
| 0x7000b35990 | 0x60 | 0 | uses "tournament_team" | string in the body |
| 0x7000b35b94 | 0x3b0 | 0 | uses "ARENACARD%d" | string in the body |
| 0x7000b35f44 | 0x340 | 1 | uses "filter_pos_name" | string in the body |
| 0x7000b36284 | 0x154 | 1 | uses "DD_LINEUP_DATA" | string in the body |
| 0x7000b363d8 | 0x108 | 1 | uses "filter_pos_name" | string in the body |
| 0x7000b364e0 | 0xc | 0 | uses "dd_TournamentDraft" | string in the body |
| 0x7000b37290 | 0xd60 | 0 | uses "it+Run Completed" | string in the body |
| 0x7000b37ff0 | 0x948 | 0 | uses "challenges" | string in the body |
| 0x7000b38938 | 0xc4 | 0 | uses "STORY_RES_ATK" | string in the body |
| 0x7000b389fc | 0x8c | 0 | uses "STORY_DEF_ID" | string in the body |
| 0x7000b38b10 | 0x51c | 0 | uses "QUESTS.QUEST.TURN" | string in the body |
| 0x7000b3902c | 0xec | 0 | reads QUESTS.TEAMS.TEAM[%d].team_id via f_7000b3c0a0, checks +0x5d8 | body read (batch 092) |
| 0x7000b394b4 | 0xcc | 0 | uses "CONNECTED.OWNED.VCOUNT" | string in the body |
| 0x7000b39580 | 0xa0 | 0 | uses "CHALLENGE.SKILL_LEVEL[%d].LOCKED" | string in the body |
| 0x7000b397b0 | 0x40c | 0 | uses "team_lookup" | string in the body |
| 0x7000b39bbc | 0x110 | 1 | uses "hex_id_from" | string in the body |
| 0x7000b39ccc | 0xb8 | 0 | uses "attacker_score" | string in the body |
| 0x7000b39d84 | 0xcc | 0 | uses "terr_id_from" | string in the body |
| 0x7000b39f30 | 0x5d8 | 1 | uses "SEL_TEAM_IDX" | string in the body |
| 0x7000b3a6e8 | 0xb20 | 0 | uses "SHOW_CAP_POPS" | string in the body |
| 0x7000b3b208 | 0x128 | 0 | uses "QUESTS.QUEST.CAP_TALLY" | string in the body |
| 0x7000b3c0a0 | 0x450 | 3 | uses "QUESTS.TEAMS.TEAM[%d].team_id" | string in the body |
| 0x7000b3cb28 | 0xc | 0 | uses "dd_QuestMap" | string in the body |
| 0x7000b3d4b0 | 0x2cc | 1 | uses "PPROFILE_SELECTED" | string in the body |
| 0x7000b3d830 | 0x98 | 0 | uses "leaderboard.total_pages" | string in the body |
| 0x7000b3d8c8 | 0x98 | 0 | uses "leaderboard.total_pages" | string in the body |
| 0x7000b3d960 | 0x3c4 | 0 | uses "leaderboard.player[%d].arena_player_id" | string in the body |
| 0x7000b3dd58 | 0x88 | 0 | uses "leaderboard.player[%d].user_id" | string in the body |
| 0x7000b3dde0 | 0x1ac | 0 | uses "leaderboard_columns.column[%d].name" | string in the body |
| 0x7000b3df8c | 0x60 | 0 | uses "leaderboard" | string in the body |
| 0x7000b3e040 | 0x78 | 0 | uses "leaderboard.player[%d].item_id" | string in the body |
| 0x7000b3e0b8 | 0x21c | 0 | uses "roster_player_id" | string in the body |
| 0x7000b3e2d4 | 0xcc | 0 | uses "leaderboard.player.vcount" | string in the body |
| 0x7000b3e3a0 | 0xd4 | 0 | uses "arena_team_id" | string in the body |
| 0x7000b3e5e0 | 0x254 | 0 | uses "No qualifying players" | string in the body |
| 0x7000b3e834 | 0xc | 0 | uses "dd_Statistics" | string in the body |
| 0x7000b3ef40 | 0x2c0 | 1 | uses "PLAYER_TEXTURE" | string in the body |
| 0x7000b3f200 | 0xe0 | 0 | uses "arena_cards" | string in the body |
| 0x7000b3f2e0 | 0xe0 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b3f3c0 | 0x490 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b3f890 | 0x9c | 0 | uses "pages" | string in the body |
| 0x7000b3f92c | 0xb4 | 0 | uses "pages" | string in the body |
| 0x7000b3fa40 | 0x3ac | 0 | uses "TTS, %s %s %s" | string in the body |
| 0x7000b3fdec | 0xc0 | 0 | uses "dd_QuestMap" | string in the body |

</details>
<details>
<summary>0x7000b40000 – 0x7000b7ffff · 385 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000b40028 | 0x4ec | 0 | uses "display_position" | string in the body |
| 0x7000b40514 | 0xc | 0 | uses "dd_PickDef" | string in the body |
| 0x7000b40b10 | 0x220 | 1 | uses "DEBUG_PLAYERCOUNT" | string in the body |
| 0x7000b40f68 | 0xc8 | 0 | uses "Head2Head_MatchFailed" | string in the body |
| 0x7000b41030 | 0x40 | 0 | uses "KOTH_MAIN" | string in the body |
| 0x7000b41070 | 0xbc | 0 | uses "KOTH_PrepForGame" | string in the body |
| 0x7000b41394 | 0x108 | 0 | uses "DEBUG: Total Players [%u]" | string in the body |
| 0x7000b4149c | 0xc | 0 | uses "koth_Main" | string in the body |
| 0x7000b41bc0 | 0xe0 | 1 | uses "DOWNSTAIRS_CHAPTER_PROGRESS" | string in the body |
| 0x7000b41ca0 | 0x224 | 0 | uses "completed_downstairs_chapters" | string in the body |
| 0x7000b41ec4 | 0x4c | 0 | uses "downstairs_unlocked" | string in the body |
| 0x7000b420e0 | 0x100 | 0 | uses "downstairs_unlocked" | string in the body |
| 0x7000b421e0 | 0xc | 0 | uses "Jeter_ChapterSelect" | string in the body |
| 0x7000b427d0 | 0x23c | 1 | uses "CURRENT_EPISODE_NUMBER" | string in the body |
| 0x7000b42a0c | 0x310 | 0 | uses "storyline_complete" | string in the body |
| 0x7000b42d1c | 0xc4 | 0 | uses "storyline_id" | string in the body |
| 0x7000b42de0 | 0x830 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000b43610 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000b43a80 | 0xb8 | 1 | uses "Games_List" | string in the body |
| 0x7000b43bd8 | 0x1a8 | 0 | uses "episode_number" | string in the body |
| 0x7000b43e00 | 0x1f0 | 0 | uses "mission_id" | string in the body |
| 0x7000b44418 | 0x178 | 0 | uses "Online\Storylines\Jeter_PostGame" | string in the body |
| 0x7000b44590 | 0x380 | 2 | uses "dex %d. Telemetry event MblPxpReRoll not sent! " | string in the body |
| 0x7000b44910 | 0x1e0 | 2 | uses "item_type" | string in the body |
| 0x7000b44af0 | 0x22c | 1 | uses "PG_SINGLES_MOMENT_CRITERIA" | string in the body |
| 0x7000b44d1c | 0xc | 1 | uses "Jeter_PostGame" | string in the body |
| 0x7000b454a0 | 0xa8 | 1 | uses "OUTRO_STATUS" | string in the body |
| 0x7000b45548 | 0xd4 | 0 | uses "downstairs_unlocked" | string in the body |
| 0x7000b4561c | 0x4c | 0 | uses "episode_id" | string in the body |
| 0x7000b45668 | 0x68 | 0 | uses "group_ids" | string in the body |
| 0x7000b456d0 | 0x350 | 0 | uses "SinglesMissionGroup" | string in the body |
| 0x7000b45a20 | 0x90 | 0 | uses "set_ids" | string in the body |
| 0x7000b45ab0 | 0x580 | 0 | uses "SinglesMissionProgress" | string in the body |
| 0x7000b46030 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000b463c4 | 0x188 | 0 | uses "side_quest" | string in the body |
| 0x7000b4654c | 0x6c | 0 | parses the value tag with f_70009dc920 into +0x9c | body read (batch 092) |
| 0x7000b465c0 | 0x50 | 0 | uses "MOMENT_INDEX" | string in the body |
| 0x7000b46610 | 0x4a8 | 0 | uses "episode_number" | string in the body |
| 0x7000b46ab8 | 0x14c | 0 | uses "has_side_quest" | string in the body |
| 0x7000b46c04 | 0x98 | 0 | uses "DATA_C_ACCOLADE_CARD" | string in the body |
| 0x7000b46c9c | 0xb4 | 0 | uses "side_quest_reward" | string in the body |
| 0x7000b46d58 | 0x13c | 0 | uses "outro_locked" | string in the body |
| 0x7000b46f20 | 0x80 | 0 | uses "CHAPTER_INDEX" | string in the body |
| 0x7000b47058 | 0xa8 | 1 | uses "10051,10052,10053,10054" | string in the body |
| 0x7000b47288 | 0x90 | 0 | uses "MOMENT_INDEX" | string in the body |
| 0x7000b47318 | 0x148 | 0 | uses "outro_watched" | string in the body |
| 0x7000b47460 | 0x100 | 3 | uses "display" | string in the body |
| 0x7000b47560 | 0x3d0 | 1 | uses "use_bar" | string in the body |
| 0x7000b47930 | 0x320 | 1 | uses "lock_description" | string in the body |
| 0x7000b47c50 | 0x168 | 1 | uses "large_texture" | string in the body |
| 0x7000b47db8 | 0x118 | 1 | uses "Games_List" | string in the body |
| 0x7000b47ed0 | 0xc | 0 | uses "Jeter_MomentsMap" | string in the body |
| 0x7000b484c0 | 0x350 | 1 | uses "SPACE_STARTING_POINT" | string in the body |
| 0x7000b48810 | 0x564 | 0 | uses "num_stadiums_defeated" | string in the body |
| 0x7000b48d74 | 0x64 | 0 | uses "selected_space_id" | string in the body |
| 0x7000b48dd8 | 0x30 | 0 | uses "selected_space_id" | string in the body |
| 0x7000b48e08 | 0xd4 | 0 | uses "sweeper_next_space_type" | string in the body |
| 0x7000b48edc | 0x70 | 0 | uses "remaining_moves" | string in the body |
| 0x7000b48f4c | 0x78 | 0 | uses "end_reason" | string in the body |
| 0x7000b48fcc | 0x78 | 0 | uses "sweeper_peanut_penalty" | string in the body |
| 0x7000b49044 | 0x48 | 0 | uses "peanut_amount" | string in the body |
| 0x7000b4908c | 0x1a4 | 0 | uses "peanut_gain" | string in the body |
| 0x7000b49230 | 0x98 | 0 | uses "TELEM_ITEM_SOURCE" | string in the body |
| 0x7000b492c8 | 0x7c | 0 | uses "gameplay_type" | string in the body |
| 0x7000b49344 | 0x98 | 0 | uses "TELEM_ITEM_SOURCE" | string in the body |
| 0x7000b49440 | 0x8a0 | 0 | uses "UnlockCriteriaInitialState" | string in the body |
| 0x7000b49ce0 | 0x1d4 | 0 | uses "AVATAR" | string in the body |
| 0x7000b49eb4 | 0x108 | 0 | uses "ENEMY" | string in the body |
| 0x7000b4a060 | 0x2a0 | 0 | uses "DATA_CR" | string in the body |
| 0x7000b4a310 | 0x710 | 0 | uses "DE_INDEX" | string in the body |
| 0x7000b4aa20 | 0x6a8 | 0 | uses "ENEMY" | string in the body |
| 0x7000b4c040 | 0x560 | 0 | uses "zone_sweeper_yips" | string in the body |
| 0x7000b4c5a0 | 0x560 | 1 | uses "zone_sweeper_perks" | string in the body |
| 0x7000b4cb08 | 0x154 | 0 | uses "zone_sweepers" | string in the body |
| 0x7000b4ceb4 | 0x3b8 | 0 | uses "zone_sweeper_challenged_user" | string in the body |
| 0x7000b4d26c | 0x718 | 0 | uses "DiamondQuestChallengeEnd" | string in the body |
| 0x7000b4d984 | 0x64 | 1 | uses "PEANUT_GAIN" | string in the body |
| 0x7000b4dc80 | 0x898 | 0 | uses "AVATAR" | string in the body |
| 0x7000b4e54c | 0x528 | 0 | uses "EXPIRED_YIP%d" | string in the body |
| 0x7000b4ea74 | 0x1dc | 1 | uses "active_runner_situation" | string in the body |
| 0x7000b4ec50 | 0x170 | 1 | uses "perk_inventory" | string in the body |
| 0x7000b4edc0 | 0xf0 | 1 | uses "expired_yips" | string in the body |
| 0x7000b4eeb0 | 0x810 | 1 | uses "SINGLES_MOMENT_CRITERIA" | string in the body |
| 0x7000b4f6c0 | 0x200 | 1 | uses "space_index" | string in the body |
| 0x7000b4f8c0 | 0x27c | 1 | uses "zone_sweeper_perks" | string in the body |
| 0x7000b4fe40 | 0x200 | 1 | uses "space_index" | string in the body |
| 0x7000b50040 | 0x200 | 1 | uses "space_index" | string in the body |
| 0x7000b50240 | 0x1d0 | 1 | uses "zone_sweepers" | string in the body |
| 0x7000b50730 | 0x148 | 1 | uses "NEW_REWARD" | string in the body |
| 0x7000b50878 | 0xc | 0 | uses "CoachsRun_GameBoard" | string in the body |
| 0x7000b50ec0 | 0x26c | 1 | uses "NUM_GUARANTEED_CARDS" | string in the body |
| 0x7000b5112c | 0x124 | 0 | uses "filter_team_id" | string in the body |
| 0x7000b51250 | 0x94 | 0 | uses "selected_challenge_id" | string in the body |
| 0x7000b512ec | 0x1d4 | 0 | uses "CURRENT_CHALLENGE" | string in the body |
| 0x7000b514c0 | 0x138 | 0 | uses "CURRENT_CHALLENGE" | string in the body |
| 0x7000b51820 | 0x1a0 | 0 | uses "squad_type" | string in the body |
| 0x7000b519c0 | 0x1ec | 1 | uses "guaranteed_reward" | string in the body |
| 0x7000b51bac | 0xc | 0 | uses "CoachsRun_SelectionMenu" | string in the body |
| 0x7000b521a0 | 0xc0 | 1 | uses "PERKHASH" | string in the body |
| 0x7000b52260 | 0x220 | 0 | uses "sManPlayAudioState" | string in the body |
| 0x7000b52480 | 0x13c | 0 | uses "concession_id" | string in the body |
| 0x7000b525bc | 0x120 | 1 | uses "concession" | string in the body |
| 0x7000b526dc | 0x60 | 0 | uses "SELECTED_CONCESSION" | string in the body |
| 0x7000b52750 | 0x624 | 0 | uses "init_peanuts_wallet" | string in the body |
| 0x7000b52e1c | 0x12c | 0 | uses "PERK%d" | string in the body |
| 0x7000b52f48 | 0xc | 0 | uses "CoachsRun_Concessions" | string in the body |
| 0x7000b53540 | 0x2a4 | 1 | uses "NUM_GUARANTEED_CARDS" | string in the body |
| 0x7000b537e4 | 0x17c | 0 | uses "drop_rate_mods" | string in the body |
| 0x7000b53960 | 0x80 | 0 | uses "enable_debug" | string in the body |
| 0x7000b539e0 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000b53d74 | 0x3e4 | 0 | uses "DiamondDynasty" | string in the body |
| 0x7000b541cc | 0x814 | 0 | uses "DiamondQuestChallengeStart" | string in the body |
| 0x7000b54a44 | 0x78 | 0 | uses "DEBUG_SCORE_POST" | string in the body |
| 0x7000b54abc | 0x284 | 0 | uses "ZONE SWEEPER" | string in the body |
| 0x7000b54d40 | 0x170 | 1 | uses "perks" | string in the body |
| 0x7000b54eb0 | 0x1f0 | 1 | uses "guaranteed_reward" | string in the body |
| 0x7000b550a0 | 0xcc | 1 | uses "rewards_earned" | string in the body |
| 0x7000b5516c | 0x134 | 1 | uses "Take the lead before running out of outs" | string in the body |
| 0x7000b552a0 | 0xc | 0 | uses "CoachsRun_DifficultySelect" | string in the body |
| 0x7000b55890 | 0xd4 | 1 | uses "GOAL_REWARD_TYPE" | string in the body |
| 0x7000b55964 | 0x88 | 0 | uses "challenge" | string in the body |
| 0x7000b559ec | 0xec | 0 | uses "end_reason" | string in the body |
| 0x7000b55b78 | 0x288 | 0 | uses "GOAL_REWARD%d" | string in the body |
| 0x7000b55e00 | 0x110 | 1 | uses "GOAL_REWARD%d" | string in the body |
| 0x7000b55f10 | 0xe4 | 1 | uses "rewards_earned" | string in the body |
| 0x7000b55ff4 | 0xc | 0 | uses "CoachsRun_Rewards" | string in the body |
| 0x7000b56da0 | 0x188 | 1 | uses "CATEGORY_HAS_NEW_SONG" | string in the body |
| 0x7000b56f28 | 0x4b4 | 0 | uses "%d / %d" | string in the body |
| 0x7000b57c90 | 0x7c | 1 | vtable handler: caches +0x98 into +0xa0, fires AudioUnlockables | body read (batch 092) |
| 0x7000b57e5c | 0xc | 0 | uses "AudioUnlockables" | string in the body |
| 0x7000b57fbc | 0x14 | 2 | uses "vector" | string in the body |
| 0x7000b58140 | 0x714 | 0 | uses "HList::ScheduledGames" | string in the body |
| 0x7000b58870 | 0xa0 | 0 | uses "TABLE::NextGame" | string in the body |
| 0x7000b58910 | 0x10c | 0 | uses "button_held" | string in the body |
| 0x7000b58a1c | 0x10c | 0 | uses "mini_season" | string in the body |
| 0x7000b58cb0 | 0x318 | 0 | uses "Under a min" | string in the body |
| 0x7000b58fc8 | 0xe8 | 0 | uses "cpu_sim_game" | string in the body |
| 0x7000b590b0 | 0xa0 | 0 | uses "Sim %d days of the season" | string in the body |
| 0x7000b59160 | 0x3b8 | 1 | uses "LOGO_USER_HOME_DAY" | string in the body |
| 0x7000b596a8 | 0xad4 | 0 | uses "mini_season.schedule.day[%d].game[%d].away_team" | string in the body |
| 0x7000b5a1e4 | 0xc | 0 | uses "dd_MiniSeasonMain" | string in the body |
| 0x7000b5a908 | 0xa8 | 0 | uses "TABLE::NextGame" | string in the body |
| 0x7000b5a9b0 | 0x708 | 1 | uses "mini_season" | string in the body |
| 0x7000b5b0d8 | 0x88 | 0 | uses "user_advanced" | string in the body |
| 0x7000b5b160 | 0x300 | 0 | uses "Under a min" | string in the body |
| 0x7000b5b470 | 0x2ac | 1 | uses "USER_TEAM_NAME" | string in the body |
| 0x7000b5b7d8 | 0x488 | 0 | uses "mini_season" | string in the body |
| 0x7000b5bc60 | 0xc | 1 | uses "dd_MiniSeasonPlayoffs" | string in the body |
| 0x7000b5c284 | 0x90 | 0 | uses "challenge[%d].name" | string in the body |
| 0x7000b5c314 | 0xdc | 0 | uses "mission_id" | string in the body |
| 0x7000b5c3f0 | 0x1cc | 0 | uses "REWARD_CARD_%d_%d" | string in the body |
| 0x7000b5c5bc | 0x11c | 0 | uses "SEASON_FOCUSED" | string in the body |
| 0x7000b5c850 | 0x2a8 | 0 | uses "Under a min" | string in the body |
| 0x7000b5caf8 | 0x50 | 0 | uses "mini_run_id" | string in the body |
| 0x7000b5cb48 | 0x58 | 0 | uses "mini_run_id" | string in the body |
| 0x7000b5cbb0 | 0x218 | 1 | uses "CUR_CHALLENGE" | string in the body |
| 0x7000b5cf34 | 0xb8 | 0 | uses "Red Sox" | string in the body |
| 0x7000b5cfec | 0x138 | 0 | uses "REWARD_CARD_%d_%d" | string in the body |
| 0x7000b5d124 | 0xc | 0 | uses "dd_MiniSeasonChallenges" | string in the body |
| 0x7000b5d754 | 0x94 | 0 | uses "%s%d" | string in the body |
| 0x7000b5d80c | 0x7c | 0 | atoi setter then DiamondDynasty lookup via f_70009062fc | body read (batch 092) |
| 0x7000b5d888 | 0x58 | 0 | uses "mini_run_id" | string in the body |
| 0x7000b5d8f0 | 0x274 | 1 | uses "USER_HOME_ON_DAY" | string in the body |
| 0x7000b5dc20 | 0x75c | 0 | uses "mini_season.schedule.series[%d].game[%d].home_team" | string in the body |
| 0x7000b5e380 | 0x56c | 0 | uses "mini_season.schedule.series[%d].game[%d].home_team" | string in the body |
| 0x7000b5e8ec | 0xc | 0 | uses "dd_MiniSeasonGameDetails" | string in the body |
| 0x7000b5eee0 | 0xa80 | 0 | uses "avg_leader" | string in the body |
| 0x7000b5f970 | 0x240 | 1 | uses "AWARD_WINNER_LEADER_LOGO" | string in the body |
| 0x7000b5fc2c | 0x42c | 0 | uses "awards.stats.%s[%d].team_idx" | string in the body |
| 0x7000b60128 | 0xc | 0 | uses "dd_MiniSeasonAwards" | string in the body |
| 0x7000b60818 | 0xd0 | 0 | parses int arg, reads +0xc00 object, calls f_7000b742d0 | body read (batch 093) |
| 0x7000b608e8 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000b609b0 | 0x234 | 1 | uses "CAPTAIN_NAME" | string in the body |
| 0x7000b60be4 | 0xbc | 0 | uses "TimerDone" | string in the body |
| 0x7000b60ca0 | 0x90 | 2 | uses "ArenaCoOpPitcherSelect" | string in the body |
| 0x7000b60f0c | 0xd0 | 1 | uses "DiamondDynasty" | string in the body |
| 0x7000b60fdc | 0x118 | 0 | uses "PITCHER1" | string in the body |
| 0x7000b61184 | 0xd0 | 1 | uses "FocusCard1" | string in the body |
| 0x7000b61254 | 0x24 | 0 | destructor: releases members then frees this | body read (batch 093) |
| 0x7000b61278 | 0xc | 0 | uses "ArenaCoOpPitcherSelect" | string in the body |
| 0x7000b61504 | 0x9c | 0 | uses "ITEM_PICK" | string in the body |
| 0x7000b615a0 | 0xbc | 0 | uses "CAPT_CUR_PAGE" | string in the body |
| 0x7000b61b60 | 0x3a0 | 1 | uses "STADIUM_NAME" | string in the body |
| 0x7000b61f00 | 0xac4 | 0 | uses "arena_lineups" | string in the body |
| 0x7000b629c4 | 0xc0 | 0 | uses "squad_type" | string in the body |
| 0x7000b62a84 | 0x98 | 0 | uses "item_mlb_player_id" | string in the body |
| 0x7000b62b1c | 0x118 | 0 | uses "CaptButtonHintSetup" | string in the body |
| 0x7000b62c34 | 0x90 | 2 | uses "ArenaCoOpSquadPicks" | string in the body |
| 0x7000b62cc4 | 0x57c | 0 | uses "Waiting..." | string in the body |
| 0x7000b632f0 | 0x200 | 1 | uses "DiamondDynasty" | string in the body |
| 0x7000b634f0 | 0x98 | 1 | uses "arena_coop.coop_picks" | string in the body |
| 0x7000b63588 | 0xb8 | 1 | uses "arena_captains.info_coop" | string in the body |
| 0x7000b63640 | 0xdc | 1 | uses "TimerDone" | string in the body |
| 0x7000b63764 | 0x24 | 0 | destructor: releases members then frees this | body read (batch 093) |
| 0x7000b63788 | 0xc | 0 | uses "ArenaCoOpSquadPicks" | string in the body |
| 0x7000b6406c | 0xec | 0 | uses "PXP_PICK_CURRENT" | string in the body |
| 0x7000b64158 | 0x394 | 0 | uses "filter_position" | string in the body |
| 0x7000b645b0 | 0x24 | 0 | destructor: releases via f_7000b6452c then frees this | body read (batch 093) |
| 0x7000b645d4 | 0xe0 | 0 | uses "SEARCH_FILTER" | string in the body |
| 0x7000b646b4 | 0x1b4 | 0 | uses "filter_position" | string in the body |
| 0x7000b64870 | 0xd0 | 1 | uses "cards" | string in the body |
| 0x7000b64940 | 0xc | 0 | uses "dd_PXPModsInventory" | string in the body |
| 0x7000b65008 | 0x108 | 0 | parses int argument then calls f_7000a5aa60 | body read (batch 093) |
| 0x7000b65110 | 0x100 | 0 | parses int argument then calls f_7000a5aa30 | body read (batch 093) |
| 0x7000b65220 | 0x250 | 1 | uses "DEF_ROTATION_STATE" | string in the body |
| 0x7000b65470 | 0x20c | 1 | uses "Strike Out Or Inning" | string in the body |
| 0x7000b656d0 | 0x53c | 0 | uses " Fielding & Batting Order" | string in the body |
| 0x7000b65c0c | 0x90 | 4 | uses "Co_Op_FindOpponents" | string in the body |
| 0x7000b65e5c | 0x24 | 0 | destructor: releases members then frees this | body read (batch 093) |
| 0x7000b65e80 | 0xc | 0 | uses "Co_Op_FindOpponents" | string in the body |
| 0x7000b65ff0 | 0x110 | 1 | uses "NUM_CAN_COLLECT" | string in the body |
| 0x7000b66100 | 0x1d0 | 0 | uses "collection_id" | string in the body |
| 0x7000b662d0 | 0x1f0 | 0 | uses "collection_id" | string in the body |
| 0x7000b664c0 | 0x38c | 0 | uses "collection_id" | string in the body |
| 0x7000b6684c | 0xc4 | 0 | uses "owned_can_collect" | string in the body |
| 0x7000b66910 | 0x430 | 0 | uses "listing_ids" | string in the body |
| 0x7000b66d40 | 0xdc | 0 | uses "DATA_C_CURRENT" | string in the body |
| 0x7000b66e48 | 0x150 | 0 | uses "total_pages" | string in the body |
| 0x7000b67070 | 0x30 | 0 | destructor: releases via f_7000b67018 then frees this | body read (batch 093) |
| 0x7000b670a0 | 0x2e4 | 0 | uses "SET_FILTERS" | string in the body |
| 0x7000b673b8 | 0x1f8 | 0 | uses "CollectionList" | string in the body |
| 0x7000b675b0 | 0x100 | 1 | uses "DATA_C_REWARD_ITEM%d" | string in the body |
| 0x7000b676b0 | 0x2ac | 2 | uses "not_purchased" | string in the body |
| 0x7000b6795c | 0xc | 0 | uses "Collections_Details" | string in the body |
| 0x7000b68070 | 0xf0 | 1 | uses "COLLECTED_CARD" | string in the body |
| 0x7000b68160 | 0x228 | 0 | uses "collection_type" | string in the body |
| 0x7000b683c0 | 0x24 | 0 | destructor: releases via f_7000b683bc then frees this | body read (batch 093) |
| 0x7000b683ec | 0xfc | 0 | uses "REWARD_CARD%d" | string in the body |
| 0x7000b684e8 | 0x10c | 1 | uses "division_id" | string in the body |
| 0x7000b685f4 | 0xc | 0 | uses "Collections_LiveSeries_Celebrations" | string in the body |
| 0x7000b68d00 | 0xf0 | 1 | uses "AVAILABLE_CARD" | string in the body |
| 0x7000b68df0 | 0x200 | 0 | uses "collection_id" | string in the body |
| 0x7000b68ff0 | 0xd0 | 0 | uses "item_id" | string in the body |
| 0x7000b690c0 | 0x534 | 0 | uses "collection_ids" | string in the body |
| 0x7000b69614 | 0x44 | 0 | copies argument string to +0xa8 using strlen result | body read (batch 093) |
| 0x7000b696f8 | 0x24 | 0 | destructor: releases via f_7000b6969c then frees this | body read (batch 093) |
| 0x7000b69780 | 0xfc | 0 | uses "C_AVAILABLE%d" | string in the body |
| 0x7000b6987c | 0xc | 0 | uses "Collections_LiveSeries_CollectAll" | string in the body |
| 0x7000b6a040 | 0x2a0 | 0 | uses "progress_current" | string in the body |
| 0x7000b6a2e0 | 0x94 | 0 | uses "divisions" | string in the body |
| 0x7000b6a374 | 0x2e0 | 0 | uses "al_central" | string in the body |
| 0x7000b6a654 | 0x5c | 1 | parses int argument, dispatches to f_7000b6aba0 | body read (batch 093) |
| 0x7000b6a6b0 | 0x5c | 0 | parses int argument, calls f_7000b6acdc reward item | body read (batch 093) |
| 0x7000b6a70c | 0x5c | 0 | parses int, sets +0xb8 = 0x63, long body | body read (batch 093) |
| 0x7000b6a768 | 0xac | 0 | uses "celebration" | string in the body |
| 0x7000b6a814 | 0x14c | 0 | uses "OPTION_CARD" | string in the body |
| 0x7000b6a99c | 0x24 | 0 | destructor: releases via f_7000b6a998 then frees this | body read (batch 093) |
| 0x7000b6aa50 | 0x150 | 1 | uses "team_id" | string in the body |
| 0x7000b6aba0 | 0x13c | 2 | uses "al_central" | string in the body |
| 0x7000b6acdc | 0xf0 | 2 | uses "DATA_C_REWARD_ITEM" | string in the body |
| 0x7000b6adcc | 0xc | 0 | uses "Collections_LiveSeries" | string in the body |
| 0x7000b6b4e0 | 0xfc | 1 | uses "TOTAL_COLLECTED" | string in the body |
| 0x7000b6b5dc | 0xe8 | 0 | uses "collection_group_id" | string in the body |
| 0x7000b6b6c4 | 0x30 | 0 | uses "collection_group_id" | string in the body |
| 0x7000b6b6f4 | 0xc4 | 0 | uses "collection_id" | string in the body |
| 0x7000b6b7b8 | 0xf8 | 0 | uses "collection" | string in the body |
| 0x7000b6b8b0 | 0x100 | 0 | uses "DATA_C_CURRENT" | string in the body |
| 0x7000b6b9ec | 0x24 | 0 | destructor: releases via f_7000b6b9e8 then frees this | body read (batch 093) |
| 0x7000b6ba94 | 0x1cc | 0 | uses "DATA_C_REWARD_ITEM%d" | string in the body |
| 0x7000b6bc60 | 0x160 | 2 | uses "FIRST_CARD_%d" | string in the body |
| 0x7000b6bdc0 | 0x100 | 2 | uses "DATA_C_REWARD_ITEM%d" | string in the body |
| 0x7000b6bec0 | 0xc | 0 | uses "Collections_Main" | string in the body |
| 0x7000b6c5d0 | 0x210 | 1 | uses "CARD" | string in the body |
| 0x7000b6c7e0 | 0x1c0 | 0 | uses "Unlock Card (Make Collectable)" | string in the body |
| 0x7000b6c9a0 | 0x1e4 | 0 | uses "stubs_earned" | string in the body |
| 0x7000b6cb84 | 0xf0 | 0 | uses "collection_id" | string in the body |
| 0x7000b6cc74 | 0x22c | 0 | uses "skip_no_listing_error" | string in the body |
| 0x7000b6cea0 | 0x4f8 | 0 | uses "collection_detail" | string in the body |
| 0x7000b6d398 | 0xac | 0 | uses "CARD_OPTIONS" | string in the body |
| 0x7000b6d444 | 0x7c | 0 | uses "ALLDUPES" | string in the body |
| 0x7000b6d4c0 | 0x64 | 0 | uses "DATA_C_CURRENT_GLOBAL" | string in the body |
| 0x7000b6d524 | 0x3c | 0 | parses int argument then long string handler | body read (batch 093) |
| 0x7000b6d568 | 0x344 | 0 | uses "DATA_C_CURRENT_GLOBAL" | string in the body |
| 0x7000b6d8f4 | 0x24 | 0 | destructor: releases via f_7000b6d8f0 then frees this | body read (batch 093) |
| 0x7000b6d960 | 0x84 | 0 | uses "DATA_C_CURRENT_GLOBAL" | string in the body |
| 0x7000b6d9e4 | 0xc | 0 | uses "ol_CardOptions" | string in the body |
| 0x7000b6e0dc | 0xa4 | 0 | parses int, queries f_70009b69f8, returns absolute value | body read (batch 093) |
| 0x7000b6e180 | 0x64 | 0 | parses int, returns byte +0xae of dword +0xa4 | body read (batch 093) |
| 0x7000b6e528 | 0x168 | 0 | string buffer edit: strlen and memmove on +0xb8 storage | body read (batch 093) |
| 0x7000b6e7b0 | 0x9c | 0 | parses int, forwards object to f_7000939bac | body read (batch 093) |
| 0x7000b6e84c | 0x1ac | 0 | parses int, updates flags and calls f_700092bc30 | body read (batch 093) |
| 0x7000b6ed2c | 0x174 | 0 | party state change: reads +0xebc, logs ChangeState | body read (batch 093) |
| 0x7000b6f058 | 0x3c | 0 | parses int argument then short guarded store | body read (batch 093) |
| 0x7000b6f094 | 0x8c | 0 | parses int, calls f_70008dc780 and f_7000b70efc | body read (batch 093) |
| 0x7000b6f120 | 0x3c | 0 | parses int argument, short guarded store | body read (batch 093) |
| 0x7000b6f230 | 0x1b0 | 0 | long string rebuild using strlen and memmove | body read (batch 093) |
| 0x7000b6f3f0 | 0x2f0 | 1 | uses "PLATFORM_PROFILE_PROMPT" | string in the body |
| 0x7000b6f6e0 | 0x4f0 | 0 | uses "TextBox: Messages" | string in the body |
| 0x7000b6fbd0 | 0x4c0 | 0 | uses "COMING SOON" | string in the body |
| 0x7000b7034c | 0x24 | 0 | destructor: releases via f_7000b70248 then frees this | body read (batch 093) |
| 0x7000b70760 | 0x138 | 4 | uses "CoOpLobby" | string in the body |
| 0x7000b70898 | 0x90 | 114 | uses "CoOpLobby" | string in the body |
| 0x7000b70c1c | 0x238 | 2 | uses "ol_RankedPlayNowLineup" | string in the body |
| 0x7000b70efc | 0x2b4 | 2 | builds string vector and calls f_7000b74f50 | body read (batch 093) |
| 0x7000b71214 | 0x320 | 0 | uses "GameModesMain" | string in the body |
| 0x7000b71534 | 0x690 | 0 | uses "CancelTeamReady" | string in the body |
| 0x7000b72990 | 0xf8 | 4 | uses "Exit Screen" | string in the body |
| 0x7000b72d80 | 0x240 | 2 | checks player object then appends string using strlen | body read (batch 093) |
| 0x7000b73590 | 0x1a8 | 1 | uses "RemoteShowGameSetup" | string in the body |
| 0x7000b73738 | 0x70 | 1 | copies string from +0xb8 record using strcpy | body read (batch 093) |
| 0x7000b73c70 | 0x170 | 1 | string append using strlen and f_7000b73de0 | body read (batch 093) |
| 0x7000b74338 | 0x48 | 1 | uses "CancelTeamReady" | string in the body |
| 0x7000b74380 | 0x4d0 | 1 | large string builder using strlen and memmove | body read (batch 093) |
| 0x7000b74850 | 0x1c4 | 0 | uses "Member::OnPrivacyBatchComplete : chat not restricted with user %llu " | string in the body |
| 0x7000b74a6c | 0xc | 0 | uses "CoOpLobby" | string in the body |
| 0x7000b74f50 | 0x164 | 1 | grows vector with memcpy, calls f_7000b74a14 | body read (batch 093) |
| 0x7000b750b4 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000b75270 | 0x2b0 | 1 | uses "IS_CUSTOM_SEARCH" | string in the body |
| 0x7000b75520 | 0x5b8 | 0 | uses "dynamic_filters" | string in the body |
| 0x7000b75ad8 | 0x1e4 | 0 | uses "stubs_earned" | string in the body |
| 0x7000b75cbc | 0x148 | 0 | uses "page_stats" | string in the body |
| 0x7000b75e04 | 0xe4 | 0 | uses "search_filters" | string in the body |
| 0x7000b75ee8 | 0x78 | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b75f60 | 0x164 | 0 | uses "CARDS_REMOTE1" | string in the body |
| 0x7000b760c4 | 0xc0 | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b76198 | 0x7c | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b76214 | 0x64 | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b76278 | 0x7c | 0 | uses "ALLDUPES" | string in the body |
| 0x7000b762f4 | 0x78 | 0 | parses arg with atoi and strlen, sets flag +0x170 | body read (batch 093) |
| 0x7000b76388 | 0x19c | 0 | uses "sub_category_name" | string in the body |
| 0x7000b76524 | 0x108 | 0 | uses "Unlockable" | string in the body |
| 0x7000b7665c | 0x84 | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b766e0 | 0x72c | 0 | uses "quick_sell_value" | string in the body |
| 0x7000b76e0c | 0x344 | 0 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b77384 | 0x24 | 0 | destructor: releases via f_7000b77238 then frees this | body read (batch 093) |
| 0x7000b773a8 | 0x144 | 0 | uses "SEARCH_FILTER" | string in the body |
| 0x7000b774ec | 0x2a8 | 0 | uses "filter_special" | string in the body |
| 0x7000b77794 | 0x26c | 0 | uses "DD_SD_REWARD" | string in the body |
| 0x7000b77a60 | 0x15c | 2 | uses "DATA_CC_CURRENT" | string in the body |
| 0x7000b77bbc | 0x90 | 1 | uses "ol_CardCollection" | string in the body |
| 0x7000b77c4c | 0xc | 0 | uses "ol_CardCollection" | string in the body |
| 0x7000b78530 | 0xd0 | 1 | uses "CBP_CROSSPLAY_BTNSTATUS" | string in the body |
| 0x7000b78658 | 0x198 | 0 | uses "Data Collection: Off" | string in the body |
| 0x7000b787f0 | 0x228 | 1 | uses "different platforms" | string in the body |
| 0x7000b78a18 | 0x24 | 1 | destructor: releases members then frees this | body read (batch 093) |
| 0x7000b78a3c | 0xc | 0 | uses "ProfileHub" | string in the body |
| 0x7000b78b9c | 0x54 | 0 | uses "cur_program_id" | string in the body |
| 0x7000b78bf0 | 0x330 | 0 | uses "show_mission_progress" | string in the body |
| 0x7000b78f30 | 0x1cc | 1 | uses "MISSION_CARD" | string in the body |
| 0x7000b79134 | 0x24 | 0 | destructor: releases via f_7000b79130 then frees this | body read (batch 093) |
| 0x7000b791a0 | 0xf0 | 0 | uses "MISSION_CARD_%d_%d_%d" | string in the body |
| 0x7000b79290 | 0xc | 0 | uses "prog_ProgramDetails" | string in the body |
| 0x7000b79870 | 0x200 | 0 | uses "featured_rewards" | string in the body |
| 0x7000b79c60 | 0x24 | 0 | destructor: releases via f_7000b79c5c then frees this | body read (batch 093) |
| 0x7000b79c84 | 0x6c | 0 | uses "G_DATA_P" | string in the body |
| 0x7000b79cf0 | 0x114 | 1 | uses "featured_rewards" | string in the body |
| 0x7000b79e50 | 0xd4 | 1 | uses "exclusive_rewards" | string in the body |
| 0x7000b79f24 | 0xc | 0 | uses "prog_FeaturedRewards" | string in the body |
| 0x7000b7a504 | 0xdc | 0 | uses "program_id" | string in the body |
| 0x7000b7a5e0 | 0x23c | 0 | uses "use_category" | string in the body |
| 0x7000b7a81c | 0x5c | 1 | uses "Next Program List" | string in the body |
| 0x7000b7a878 | 0xbc | 0 | uses "programs" | string in the body |
| 0x7000b7a974 | 0x2c | 0 | destructor: releases via f_7000b7a970 then frees this | body read (batch 093) |
| 0x7000b7a9a0 | 0x1c4 | 0 | uses "SET_FILTERS" | string in the body |
| 0x7000b7ab64 | 0x8c | 0 | uses "SEARCH_FILTER_CATEGORY" | string in the body |
| 0x7000b7abf0 | 0x408 | 1 | uses "numThingsFiltered" | string in the body |
| 0x7000b7aff8 | 0x108 | 2 | uses "numThingsFiltered" | string in the body |
| 0x7000b7b100 | 0x170 | 1 | uses "final_reward" | string in the body |
| 0x7000b7b270 | 0xc | 0 | uses "prog_ProgramList" | string in the body |
| 0x7000b7b850 | 0x288 | 0 | uses "MissionTypeINX" | string in the body |
| 0x7000b7bb30 | 0x24 | 0 | destructor: releases via f_7000b7bb2c then frees this | body read (batch 093) |
| 0x7000b7bb54 | 0xbc | 0 | uses "OnlineQueryView" | string in the body |
| 0x7000b7bc10 | 0x1f0 | 1 | uses "mission_types" | string in the body |
| 0x7000b7be00 | 0x628 | 1 | uses "Diamond Quest" | string in the body |
| 0x7000b7c440 | 0x354 | 2 | uses "eligible_players" | string in the body |
| 0x7000b7c794 | 0xc | 0 | uses "prog_ProgramMissions" | string in the body |
| 0x7000b7cd74 | 0x5c | 0 | uses "cur_program_id" | string in the body |
| 0x7000b7cdd0 | 0x9dc | 0 | uses "he organization" | string in the body |
| 0x7000b7d7e0 | 0x24 | 0 | destructor: releases via f_7000b7d7dc then frees this | body read (batch 093) |
| 0x7000b7d80c | 0xc | 0 | uses "prog_SquadDetails" | string in the body |
| 0x7000b7ddec | 0x1c | 1 | memset 0x203 bytes and sets vtable from +0xb80 | body read (batch 093) |
| 0x7000b7e3ec | 0xe0 | 0 | uses "RETURN_FROM_GAME" | string in the body |
| 0x7000b7e6d0 | 0x110 | 0 | reads record id 0x13, copies string when type 4 | body read (batch 093) |
| 0x7000b7e888 | 0x50 | 0 | parses int argument, compares result with 0 | body read (batch 093) |
| 0x7000b7e960 | 0x7c | 0 | string compare result via f_700187923c and strcmp | body read (batch 093) |
| 0x7000b7e9dc | 0x80 | 0 | parses int, copies argument string with strncpy | body read (batch 093) |
| 0x7000b7eba4 | 0x160 | 1 | uses "WaitForPresPlaying" | string in the body |
| 0x7000b7f090 | 0x260 | 1 | uses "GET_PLAYER_OLD_RARITY" | string in the body |
| 0x7000b7f470 | 0x80 | 0 | uses "RosterUpdateScroller" | string in the body |
| 0x7000b7f4f0 | 0xdc | 0 | uses "current_attributes" | string in the body |
| 0x7000b7f5cc | 0x8c | 0 | uses "total_pages" | string in the body |
| 0x7000b7f658 | 0x9c | 0 | uses "total_pages" | string in the body |
| 0x7000b7f704 | 0x244 | 0 | uses "reverse_sort" | string in the body |
| 0x7000b7f9ec | 0x24 | 0 | deleting destructor: calls f_7000b7f9b4 then frees object | body read (batch 094) |
| 0x7000b7fc20 | 0x450 | 0 | uses "player[%d].first_name" | string in the body |

</details>
<details>
<summary>0x7000b80000 – 0x7000bbffff · 338 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000b80170 | 0x100 | 1 | copies NUL-terminated argument string with strlen and memmove into +0x10 | body read (batch 094) |
| 0x7000b8037c | 0xc | 1 | uses "ol_RosterUpdate" | string in the body |
| 0x7000b8095c | 0xb4 | 0 | uses "down" | string in the body |
| 0x7000b80a10 | 0x158 | 0 | uses "current_day" | string in the body |
| 0x7000b80b68 | 0x88 | 1 | uses "month_index" | string in the body |
| 0x7000b80c28 | 0x24 | 0 | deleting destructor: calls f_7000b80c24 then frees object | body read (batch 094) |
| 0x7000b80c7c | 0xc | 0 | uses "ShowLiveCalendar" | string in the body |
| 0x7000b81260 | 0x78 | 0 | loops x19 to 0x1e over player table +0x6c0, logs harvested positions | body read (batch 094) |
| 0x7000b812d8 | 0x1c8 | 0 | uses "regular_season_tags" | string in the body |
| 0x7000b81510 | 0x1f0 | 0 | uses "roster_player_id" | string in the body |
| 0x7000b81700 | 0x114c | 0 | uses "team_stat_names" | string in the body |
| 0x7000b82904 | 0x2c | 0 | deleting destructor: calls f_7000b828b8 then frees object | body read (batch 094) |
| 0x7000b82b40 | 0x760 | 1 | uses "regular_season_data" | string in the body |
| 0x7000b832a0 | 0xee0 | 2 | uses "hit_strk_games" | string in the body |
| 0x7000b84180 | 0x250 | 2 | uses "league_games" | string in the body |
| 0x7000b843d0 | 0x2f0 | 1 | uses "Failed to setup player with negative roster_player_id %d " | string in the body |
| 0x7000b84c30 | 0x5d0 | 1 | zeroes a 0x140-byte struct with memset then tail-calls f_7000b86700 | body read (batch 094) |
| 0x7000b86428 | 0x2d8 | 1 | uses "regular_season" | string in the body |
| 0x7000b86700 | 0x200 | 2 | takes a free player slot, logs out-of-players and invalid-position errors | body read (batch 094) |
| 0x7000b870f0 | 0x1f0 | 1 | uses "roster_player_id" | string in the body |
| 0x7000b872e0 | 0x1ec | 1 | uses "roster_player_id" | string in the body |
| 0x7000b874d0 | 0xc | 0 | uses "ol_ShowLiveDownload" | string in the body |
| 0x7000b88070 | 0xc0 | 1 | uses "DUMMY_TAG" | string in the body |
| 0x7000b88130 | 0x58 | 0 | uses "current_row" | string in the body |
| 0x7000b881a8 | 0xf4 | 0 | uses "fastdown" | string in the body |
| 0x7000b8829c | 0x1b4 | 0 | uses "Custom Game" | string in the body |
| 0x7000b88450 | 0x360 | 0 | uses "prev_week_date" | string in the body |
| 0x7000b887b0 | 0x7ec | 0 | uses "team_stat_names" | string in the body |
| 0x7000b8914c | 0x24 | 0 | deleting destructor: calls f_7000b8900c then frees object | body read (batch 094) |
| 0x7000b89740 | 0xc | 0 | uses "ShowLiveGames" | string in the body |
| 0x7000b89d30 | 0x22c | 1 | uses "MOMENT_REWARDHASH" | string in the body |
| 0x7000b8a3e4 | 0xdc | 0 | uses "SINGLES_MOMENT_CRITERIA" | string in the body |
| 0x7000b8a554 | 0xec | 0 | uses "second" | string in the body |
| 0x7000b8a6ac | 0x134 | 1 | uses "Games_List" | string in the body |
| 0x7000b8a7e0 | 0x60 | 0 | uses "Games_List" | string in the body |
| 0x7000b8a980 | 0x80 | 0 | uses "has_team" | string in the body |
| 0x7000b8aa30 | 0x180 | 0 | uses "mission_id" | string in the body |
| 0x7000b8ac9c | 0x24 | 0 | deleting destructor: calls f_7000b8abf0 then frees object | body read (batch 094) |
| 0x7000b8ae0c | 0x144 | 0 | uses "REWARD%d" | string in the body |
| 0x7000b8af50 | 0x1e0 | 2 | uses "item_type" | string in the body |
| 0x7000b8b130 | 0x168 | 2 | uses "large_texture" | string in the body |
| 0x7000b8b298 | 0xc | 0 | uses "singles_Moment" | string in the body |
| 0x7000b8b890 | 0xd8 | 1 | uses "SELECTED_GROUP" | string in the body |
| 0x7000b8b968 | 0x70 | 0 | reads key 'display' via f_7000b8c280 behind manager +0xfd0 | body read (batch 094) |
| 0x7000b8b9d8 | 0x54 | 0 | reads 'SinglesChecksum' via f_7000a68398 from manager +0xfd0 | body read (batch 094) |
| 0x7000b8ba2c | 0x80 | 0 | uses "GroupList" | string in the body |
| 0x7000b8baac | 0x60 | 0 | uses "GroupList" | string in the body |
| 0x7000b8bb0c | 0x48 | 0 | reads 'lock_description' then 'display' key 2 for object +0xb8 | body read (batch 094) |
| 0x7000b8bb98 | 0x168 | 0 | uses "Checksum" | string in the body |
| 0x7000b8bd00 | 0x78 | 0 | uses "SinglesMissionGroups" | string in the body |
| 0x7000b8bd78 | 0x68 | 0 | uses "group_ids" | string in the body |
| 0x7000b8bde0 | 0x90 | 0 | uses "group_ids" | string in the body |
| 0x7000b8be70 | 0x108 | 0 | uses "SinglesGroupProgress" | string in the body |
| 0x7000b8c094 | 0x24 | 0 | deleting destructor: calls f_7000b8bfc0 then frees object | body read (batch 094) |
| 0x7000b8c14c | 0x134 | 0 | uses "REWARD%d" | string in the body |
| 0x7000b8c280 | 0x100 | 4 | uses "display" | string in the body |
| 0x7000b8c380 | 0x210 | 3 | uses "lock_description" | string in the body |
| 0x7000b8c590 | 0xc | 0 | uses "singles_Groups" | string in the body |
| 0x7000b8cb80 | 0x120 | 1 | uses "SET_COMPLETED_REWARD_INDEX" | string in the body |
| 0x7000b8cca0 | 0x80 | 0 | reads 'use_bar' and 'throw_hand' fields behind manager +0xfd0 | body read (batch 094) |
| 0x7000b8cd68 | 0x98 | 0 | uses "Set_List" | string in the body |
| 0x7000b8ce00 | 0x60 | 0 | uses "Set_List" | string in the body |
| 0x7000b8ce60 | 0x4c | 0 | writes index 3 into array at +0x98 via f_7000a70440 | body read (batch 094) |
| 0x7000b8cf84 | 0x9c | 0 | uses "set_ids" | string in the body |
| 0x7000b8d020 | 0x394 | 0 | uses "runnerOnSecond" | string in the body |
| 0x7000b8d4ec | 0x24 | 0 | deleting destructor: calls f_7000b8d410 then frees object | body read (batch 094) |
| 0x7000b8d570 | 0x2d0 | 2 | uses "successful_moments" | string in the body |
| 0x7000b8d850 | 0x250 | 0 | uses "REWARD%d" | string in the body |
| 0x7000b8daa0 | 0x164 | 4 | uses "use_bar" | string in the body |
| 0x7000b8dc04 | 0xdc | 2 | uses "throw_hand" | string in the body |
| 0x7000b8dce0 | 0x3c4 | 4 | uses "use_bar" | string in the body |
| 0x7000b8e0a4 | 0xc | 0 | uses "singles_Sets" | string in the body |
| 0x7000b8e7c0 | 0xe0 | 2 | assigns string: frees +0x28, allocates with f_700086fd0c | body read (batch 094) |
| 0x7000b8e8a0 | 0x78 | 9 | destroys string: frees pointer +0x28 via f_70005b2da0 | body read (batch 094) |
| 0x7000b8e944 | 0x2c | 1 | destructor-like: frees +0x28 then zeroes +0x0 pair | body read (batch 094) |
| 0x7000b8e990 | 0xe0 | 5 | assigns string: strlen, strcpy into buffer, frees old +0x28 | body read (batch 094) |
| 0x7000b8ed30 | 0xdc | 0 | uses "Client" | string in the body |
| 0x7000b8ee0c | 0x1ac | 0 | uses "MLB The Show 2026" | string in the body |
| 0x7000b8efc0 | 0xdc | 0 | uses "Client" | string in the body |
| 0x7000b8f11c | 0x24 | 0 | deleting destructor: calls f_7000b8f8a8 then frees object | body read (batch 094) |
| 0x7000b8f1c0 | 0x2a0 | 1 | uses "Type" | string in the body |
| 0x7000b8f460 | 0x414 | 0 | uses "Team Name" | string in the body |
| 0x7000b8f97c | 0x24 | 0 | deleting destructor: calls f_7000b8f8a8 then frees object | body read (batch 094) |
| 0x7000b8f9a0 | 0xc | 0 | uses "dd_TournamentStart" | string in the body |
| 0x7000b8f9d0 | 0xc | 0 | uses "ol_TournamentStart" | string in the body |
| 0x7000b90570 | 0x98 | 1 | uses "EXIT_PROMPT" | string in the body |
| 0x7000b90688 | 0x24 | 0 | deleting destructor: calls f_7000b90648 then frees object | body read (batch 094) |
| 0x7000b90808 | 0xc | 0 | uses "ol_Tutorial" | string in the body |
| 0x7000b90880 | 0x8e0 | 1 | uses "JERSEY_ATTRIBUTE_NAME" | string in the body |
| 0x7000b9119c | 0x3a8 | 1 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000b91d9c | 0xa4 | 0 | parses atoi of argument and adds it to byte +0xa9b | body read (batch 094) |
| 0x7000b91f84 | 0xbc | 0 | uses "home" | string in the body |
| 0x7000b92040 | 0x38c | 0 | uses "Could not update CArenaData color, invalid type or att " | string in the body |
| 0x7000b923cc | 0x148 | 1 | uses "Color%d" | string in the body |
| 0x7000b92514 | 0xb0 | 1 | uses "UE_Team%d" | string in the body |
| 0x7000b925c4 | 0x358 | 0 | uses "jerseysleeves" | string in the body |
| 0x7000b9291c | 0x49c | 0 | parses editor field with atoi then f_70007ade84 and f_7000b97c90 | body read (batch 094) |
| 0x7000b92db8 | 0x2f8 | 0 | uses "battinghelmet" | string in the body |
| 0x7000b930b0 | 0xc0 | 0 | parses color id, adds atoi into byte +0x77c, handles Color names | body read (batch 094) |
| 0x7000b936a0 | 0x118 | 0 | parses atoi argument then calls f_7000b93170 and f_70007adf64 | body read (batch 094) |
| 0x7000b938e0 | 0x20 | 0 | calls uniform_batting_gloves helper f_7000b97da0 and returns 0 | body read (batch 094) |
| 0x7000b93bac | 0x24 | 0 | deleting destructor: calls f_7000b93ae0 then frees object | body read (batch 094) |
| 0x7000b93bd0 | 0x13c4 | 0 | uses "Color" | string in the body |
| 0x7000b950e0 | 0x950 | 0 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000b95a30 | 0xf0 | 4 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000b95b20 | 0xe20 | 1 | uses "m_pBattingHelmetColorHOME[%d]" | string in the body |
| 0x7000b96b50 | 0xe0 | 2 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000b97b30 | 0x160 | 1 | uses "UE_MLBColor_%d%d" | string in the body |
| 0x7000b97da0 | 0x6e0 | 2 | uses "uniform_batting_gloves" | string in the body |
| 0x7000b98480 | 0x21c | 1 | uses "%d,%d,%d," | string in the body |
| 0x7000b986e8 | 0xc | 0 | uses "UniformEditor" | string in the body |
| 0x7000b98ce0 | 0x384 | 1 | uses "PG_REWARD_UPCOMING_XP_TAB" | string in the body |
| 0x7000b9906c | 0xd8 | 0 | uses "DATA_PG_CURRENT_MISSION" | string in the body |
| 0x7000b99144 | 0xc8 | 0 | uses "rewards.reward.vcount" | string in the body |
| 0x7000b99260 | 0x2d4 | 0 | uses "OffenseBest%d" | string in the body |
| 0x7000b9964c | 0x380 | 0 | uses "action_type" | string in the body |
| 0x7000b99a40 | 0xb0 | 0 | uses "items.item.vcount" | string in the body |
| 0x7000b99af0 | 0x90 | 0 | uses "items.item.vcount" | string in the body |
| 0x7000b99b80 | 0x108 | 0 | uses "has_unlimited_reward" | string in the body |
| 0x7000b99c88 | 0x124 | 0 | uses "is_featured_program" | string in the body |
| 0x7000b99e14 | 0x124 | 0 | uses "just_completed_program" | string in the body |
| 0x7000b99f38 | 0x128 | 0 | uses "unlimited_tickets_earned" | string in the body |
| 0x7000b9a060 | 0x44 | 0 | calls UnlimitedRewardsBar helper f_7000b9d42c and sets +0xf8 | body read (batch 094) |
| 0x7000b9a0a4 | 0xec | 0 | uses "has_unlimited_reward" | string in the body |
| 0x7000b9a2bc | 0x1c0 | 0 | uses "REWARD OPTIONS" | string in the body |
| 0x7000b9a47c | 0x154 | 0 | uses "PRESTIGE UP" | string in the body |
| 0x7000b9a780 | 0x954 | 0 | uses "client_mission_ids" | string in the body |
| 0x7000b9b0dc | 0xb4 | 0 | uses "unlimited_tickets_earned" | string in the body |
| 0x7000b9b190 | 0x390 | 0 | uses "away_primary_saturation" | string in the body |
| 0x7000b9b520 | 0x46c | 1 | uses "itemseq_skill_mod_veteran" | string in the body |
| 0x7000b9b9a0 | 0x90 | 0 | handles program advance on list +0x138, sets Param_Chan9FeedbackInvertPhase | body read (batch 094) |
| 0x7000b9ba30 | 0x58 | 0 | uses "DAILY" | string in the body |
| 0x7000b9ba88 | 0x28c | 0 | uses "missions_reward_info" | string in the body |
| 0x7000b9bf44 | 0x2c | 0 | deleting destructor: calls f_7000b9bdc0 then frees object | body read (batch 094) |
| 0x7000b9c260 | 0x144 | 2 | uses "DATA_PG_CURRENT_MISSION" | string in the body |
| 0x7000b9c438 | 0x174 | 0 | uses "Online\ol_UniversalProfile_PostGame" | string in the body |
| 0x7000b9c5ac | 0x50 | 2 | builds ol_UniversalProfile_PostGame request via f_7000889b88 | body read (batch 094) |
| 0x7000b9c5fc | 0x94 | 1 | uses "ol_UniversalProfile_PostGame" | string in the body |
| 0x7000b9c690 | 0x390 | 0 | uses "^c2^NEXT DAILY READY!" | string in the body |
| 0x7000b9ca20 | 0x70 | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000b9ca90 | 0x830 | 1 | uses "Program has advanced to the next stage, so no program update this time" | string in the body |
| 0x7000b9d42c | 0x120 | 1 | uses "UnlimitedRewardsBar" | string in the body |
| 0x7000b9d54c | 0x124 | 2 | uses "UnlimitedRewardsBar" | string in the body |
| 0x7000b9d670 | 0x124 | 2 | uses "UnlimitedRewardsBar" | string in the body |
| 0x7000b9d794 | 0xc | 0 | uses "ol_UniversalProfile_PostGame" | string in the body |
| 0x7000b9d8f8 | 0x94 | 0 | slot 2: operator new plus f_70008a8948 when +0x18 fits | body read (batch 094) |
| 0x7000b9dfb8 | 0x18 | 1 | uses "vector" | string in the body |
| 0x7000b9dfe0 | 0x120 | 1 | uses "HIGHLIGHT_INDEX" | string in the body |
| 0x7000b9e100 | 0x39c | 0 | uses "unlimited_reward_possibility" | string in the body |
| 0x7000b9e49c | 0x64 | 1 | uses "program_id" | string in the body |
| 0x7000b9e544 | 0x5c | 0 | uses "DATA_SELECTED_REWARD" | string in the body |
| 0x7000b9e5a0 | 0x2cc | 0 | uses "DATA_SELECTED_REWARD" | string in the body |
| 0x7000b9e998 | 0x28 | 0 | deleting destructor: calls f_7000b9e8e4 then frees object | body read (batch 094) |
| 0x7000b9ee60 | 0x174 | 0 | uses "Online\ol_RewardGame" | string in the body |
| 0x7000b9efd4 | 0xc | 0 | uses "ol_RewardGame" | string in the body |
| 0x7000b9f6e0 | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000b9f6f4 | 0x1c | 2 | uses "vector" | string in the body |
| 0x7000b9f720 | 0x350 | 1 | uses "SHOW_DESCRIPTION" | string in the body |
| 0x7000b9fa70 | 0x450 | 0 | uses " CVaultView::PlayerCreationList - setup pRequest " | string in the body |
| 0x7000b9fec0 | 0xa0 | 0 | uses "uuid" | string in the body |
| 0x7000b9ff60 | 0x88 | 0 | uses "uuid" | string in the body |
| 0x7000b9ffe8 | 0x9c | 0 | uses "player_creation_id" | string in the body |
| 0x7000ba0084 | 0x260 | 0 | uses "player_creation[%d].player_id" | string in the body |
| 0x7000ba02e4 | 0x264 | 1 | uses " ***** CVaultView. Got logoImage.bmp url: [%s] " | string in the body |
| 0x7000ba0548 | 0x458 | 0 | uses " ***** CVaultView::PlayerCreationUploadComplete -- Upload Complete Req" | string in the body |
| 0x7000ba09a0 | 0x140 | 0 | uses " ***** CVaultView. Got url: [%s] " | string in the body |
| 0x7000ba0ae0 | 0x58 | 0 | uses "VAULT_UPLOAD" | string in the body |
| 0x7000ba0b94 | 0x7c | 0 | frees +0x21d0 payload buffer, resets via f_7000d74ba4 | body read (batch 094) |
| 0x7000ba0c40 | 0xb8 | 0 | stores payload size at +0x21dc and logs Payload size RAW | body read (batch 094) |
| 0x7000ba0cf8 | 0x80 | 0 | clears +0x21d0 buffer pointer and a trailing byte | body read (batch 094) |
| 0x7000ba0dc4 | 0x4c | 0 | stores atoi of argument at +0x564 | body read (batch 094) |
| 0x7000ba0e10 | 0x80 | 0 | logs preview download error with index +0x558, moves focus | body read (batch 094) |
| 0x7000ba103c | 0x154 | 0 | formats text with snprintf for entry at +0x2160 | body read (batch 094) |
| 0x7000ba1190 | 0x5ac | 0 | uses "NONE, BALANCED, SIMULATION, ARCADE" | string in the body |
| 0x7000ba1770 | 0x80 | 0 | uses "PLAYER_CREATION[%d].PLAYER_ID" | string in the body |
| 0x7000ba17f0 | 0x124 | 0 | uses "total_pages" | string in the body |
| 0x7000ba1914 | 0x2c | 0 | uses "Vita Has finished or is not Auto Saving anymore yay!!!!! " | string in the body |
| 0x7000ba1940 | 0x810 | 0 | uses "PLAYER_CREATION[%d].UUID" | string in the body |
| 0x7000ba2150 | 0xd0 | 0 | uses "VAULT_SEARCH_OPTIONS" | string in the body |
| 0x7000ba2220 | 0x6c | 0 | uses "VAULT_SEARCH_OPTIONS" | string in the body |
| 0x7000ba228c | 0xcc | 0 | uses "VAULT_SEARCH_OPTIONS" | string in the body |
| 0x7000ba2358 | 0x34 | 0 | stores atoi of argument at +0x5d0 | body read (batch 094) |
| 0x7000ba2394 | 0x4c | 0 | parses atoi and adds it to dword +0x550 | body read (batch 094) |
| 0x7000ba23e0 | 0x70 | 0 | uses "VAULT_SEARCH_OPTIONS" | string in the body |
| 0x7000ba2450 | 0x24c | 3 | sleeps 500 microseconds per pass while advancing paging at +0x100 | body read (batch 094) |
| 0x7000ba26cc | 0x754 | 0 | uses " ***** CVaultView::DoUpload: creating transaction ***** " | string in the body |
| 0x7000ba2e28 | 0x3c | 0 | uses " ***** CVaultView::GetUploadStatus: result: [%d] ***** " | string in the body |
| 0x7000ba2e6c | 0x128 | 0 | uses "DEBUG_FACESCAN//face_intrinsic.xml" | string in the body |
| 0x7000ba2f94 | 0x24c | 0 | uses "DebugFaceScanUpload: IsComplete[%d] GetStatusCode[%d] GetResultCode[%d" | string in the body |
| 0x7000ba3218 | 0x2d4 | 0 | uses "face_scan unpack complete! " | string in the body |
| 0x7000ba34ec | 0x240 | 0 | uses "PLAYER_CREATION[%d].platform_id" | string in the body |
| 0x7000ba372c | 0x384 | 1 | uses "PLAYER_CREATION[%d].platform" | string in the body |
| 0x7000ba3ab0 | 0x3a0 | 0 | uses "DescriptionText" | string in the body |
| 0x7000ba3e50 | 0x394 | 0 | uses "T_SLNameEntry" | string in the body |
| 0x7000ba41e4 | 0x30 | 1 | stores atoi of argument at +0x544 and clears +0x570 | body read (batch 094) |
| 0x7000ba4214 | 0x3b8 | 2 | uses "CREATION_TYPE" | string in the body |
| 0x7000ba4bc0 | 0x24 | 0 | deleting destructor: calls f_7000ba45cc then frees object | body read (batch 094) |
| 0x7000ba4be4 | 0x28 | 0 | deleting destructor for -0x98 subobject: f_7000ba45cc then free | body read (batch 094) |
| 0x7000ba4c0c | 0xf4 | 0 | slot 6 SaveUtil handler: frees +0x21d0 payload, calls f_70004dda60 | body read (batch 094) |
| 0x7000ba4d00 | 0x7d4 | 1 | uses "Date, Name, Rating, Downloads" | string in the body |
| 0x7000ba54d4 | 0x518 | 1 | slot 7: resets keyboard state and frees +0x21d0 buffer | body read (batch 094) |
| 0x7000ba59ec | 0x80c | 0 | uses "player_creation[%d].position" | string in the body |
| 0x7000ba6230 | 0x84 | 1 | compares string lengths with strlen and memcmp, logs mismatch | body read (batch 094) |
| 0x7000ba62b4 | 0x69c | 3 | uses " Error downloading preview B at index %d " | string in the body |
| 0x7000ba6950 | 0xc8 | 1 | builds StadiumVault payload from +0x21d0 buffer and +0x21dc size | body read (batch 094) |
| 0x7000ba6b20 | 0x71c | 1 | uses "Payload size RAW: %d " | string in the body |
| 0x7000ba723c | 0x22c | 2 | finds text input widget, logs failure when not located | body read (batch 094) |
| 0x7000ba7468 | 0x2c0 | 2 | second text-input handler, logs failed to locate text input | body read (batch 094) |
| 0x7000ba77bc | 0x180 | 1 | uses "  [%s] found playerId [%d] year [%d] data_url [%s] " | string in the body |
| 0x7000ba7ac4 | 0x1bc | 1 | uses "StadiumVault-" | string in the body |
| 0x7000ba7c80 | 0x80 | 1 | compares string with strlen and memcmp then tail f_7000ba7d00 | body read (batch 094) |
| 0x7000ba7d00 | 0x2c4 | 2 | thread-safe static init with __cxa_guard, calls f_70005485d0 | body read (batch 094) |
| 0x7000ba7fc4 | 0x34 | 1 | computes strlen then tail-calls f_70000e38a8 string helper | body read (batch 094) |
| 0x7000ba7ff8 | 0x134 | 1 | uses " ***** CVaultView. OnReceive: SendBuffer == NULL ***** " | string in the body |
| 0x7000ba8134 | 0xc | 0 | uses "ol_Vault" | string in the body |
| 0x7000ba8174 | 0xc | 0 | uses "VaultPoolClient" | string in the body |
| 0x7000ba8734 | 0x94 | 0 | slot 2: operator new plus f_70008a8948 when +0x18 fits | body read (batch 094) |
| 0x7000ba884c | 0x94 | 0 | slot 2: operator new and f_70008a8948 with f_700089c1a0 vtable | body read (batch 094) |
| 0x7000ba8b00 | 0xac | 1 | uses "ROOMDESC" | string in the body |
| 0x7000ba8bac | 0x64 | 0 | uses "SERVICE_LIST" | string in the body |
| 0x7000ba8c10 | 0x110 | 0 | uses "player_skill_level" | string in the body |
| 0x7000ba8d20 | 0xd4 | 0 | uses "source element is not a table or list " | string in the body |
| 0x7000ba8df4 | 0xc0 | 0 | uses "lobby_channels.total_pages" | string in the body |
| 0x7000ba8eb4 | 0x8c | 0 | uses "lobby_channels.page" | string in the body |
| 0x7000ba8f40 | 0x180 | 0 | uses "name" | string in the body |
| 0x7000ba90fc | 0x24 | 0 | deleting destructor: calls f_7000ba90f8 then frees object | body read (batch 094) |
| 0x7000ba9120 | 0xf4 | 0 | uses "description" | string in the body |
| 0x7000ba9214 | 0x34 | 0 | uses "CHATROOM ACTIVATED " | string in the body |
| 0x7000ba9248 | 0x40 | 0 | uses "CHATROOM DEACTIVATED " | string in the body |
| 0x7000ba9288 | 0xc | 0 | uses "ol_GameRoomList" | string in the body |
| 0x7000ba9868 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000ba98fc | 0x90 | 0 | uses "Away" | string in the body |
| 0x7000ba9ab8 | 0x514 | 0 | uses "Show_Controller_Arrows" | string in the body |
| 0x7000ba9fcc | 0x41c | 0 | uses "AWAY" | string in the body |
| 0x7000baa3e8 | 0x108 | 0 | uses "AWAY" | string in the body |
| 0x7000baa4f0 | 0x2a8 | 0 | uses "TS_CONTROLLER_M%d" | string in the body |
| 0x7000baa798 | 0x180 | 0 | uses "TS_OptionsScroller%s" | string in the body |
| 0x7000baaa10 | 0x154 | 0 | parses atoi then updates widget via f_7000bae954 and f_70008e16f0 | body read (batch 094) |
| 0x7000baab64 | 0x5c | 0 | parses x3 with atoi, bounds-checks it, returns table entry | body read (batch 095) |
| 0x7000baabc0 | 0x484 | 0 | parses x3 with atoi then drives five layout helpers, 309 more ops | body read (batch 095) |
| 0x7000bab298 | 0x8c | 0 | parses x3 with atoi, bounds-checks 1..N, calls f_7000bad898 | body read (batch 095) |
| 0x7000bab8e8 | 0x184 | 0 | uses "Hide_Controller_Arrows" | string in the body |
| 0x7000baba6c | 0x604 | 0 | uses "AWAY" | string in the body |
| 0x7000bac5f0 | 0xd8 | 0 | uses "TS_CONTROLLER_TR" | string in the body |
| 0x7000baca7c | 0x48 | 0 | validates x3 string argument then parses it with atoi | body read (batch 095) |
| 0x7000bacac4 | 0x48 | 0 | uses "true" | string in the body |
| 0x7000bacb50 | 0x70 | 0 | uses "PITCHING_PRACTICE" | string in the body |
| 0x7000bacc14 | 0x60 | 0 | compares argument with string at x1+0x54a using strcmp | body read (batch 095) |
| 0x7000bacc74 | 0xac | 0 | parses x3 with atoi, checks result above 4, 673 more ops | body read (batch 095) |
| 0x7000bacd30 | 0x2d8 | 1 | uses "UNIFORM_SELECT_PLAYER" | string in the body |
| 0x7000bae19c | 0x514 | 2 | uses "Hide_Controller_Arrows" | string in the body |
| 0x7000bae6b0 | 0x2a4 | 4 | parses x3 with atoi, looks up f_70005398c0, calls f_7000bae954 | body read (batch 095) |
| 0x7000baef00 | 0xc | 0 | uses "TeamSelect" | string in the body |
| 0x7000baf248 | 0xc | 3 | uses "DiamondDynasty" | string in the body |
| 0x7000baf364 | 0x24 | 10 | uses "EMPTY" | string in the body |
| 0x7000baf9e0 | 0xf0 | 1 | uses "TitleLoadingScreen" | string in the body |
| 0x7000bafad0 | 0x4e0 | 0 | uses "TopGroup\TitleLoadingScreen" | string in the body |
| 0x7000bb0020 | 0x8f8 | 0 | large update: looks up UserSettings then 1253 more ops | body read (batch 095) |
| 0x7000bb0918 | 0x1158 | 0 | uses "Online Icons" | string in the body |
| 0x7000bb1a70 | 0xbc | 2 | allocates 0x59a8-byte object, runs f_7000bad9d0 and f_7000bdbad8 | body read (batch 095) |
| 0x7000bb1b2c | 0x1ac | 1 | allocates 0x3e20 bytes, constructs f_7000ca3ba0, adds PlayListIcon | body read (batch 095) |
| 0x7000bb1df4 | 0xc0 | 1 | uses "FileManagementMain" | string in the body |
| 0x7000bb1eb4 | 0x484 | 1 | uses "ContractNegotiation_Coaches" | string in the body |
| 0x7000bb2490 | 0x174 | 1 | uses "TransactionHandbook" | string in the body |
| 0x7000bb26dc | 0x298 | 0 | uses "GameModesMain_ForBeta" | string in the body |
| 0x7000bb2ae8 | 0x198 | 0 | vtable slot 24: thread-local guard, reads [x21+0xe20], returns 0 | body read (batch 095) |
| 0x7000bb2c80 | 0x234 | 0 | vtable slot 25: thread-local guard on [x22+0xe20], then 302 ops | body read (batch 095) |
| 0x7000bb36dc | 0x64 | 1 | if [x22+0xa38] set, allocates with operator new and calls f_7000baf388 | body read (batch 095) |
| 0x7000bb3798 | 0x2a0 | 0 | uses "Enter FrontEnd Loop" | string in the body |
| 0x7000bb3a38 | 0x19c | 0 | uses "UniversalProfileState" | string in the body |
| 0x7000bb47d8 | 0x1a8 | 1 | uses "Entering demo.  Away team = %s, Home team = %s " | string in the body |
| 0x7000bb4980 | 0x5a4 | 0 | uses "Exit FrontEnd Loop" | string in the body |
| 0x7000bb50d0 | 0x58 | 0 | uses "ui\frontend" | string in the body |
| 0x7000bb5320 | 0x100 | 0 | uses "Playing Challenge of the Week" | string in the body |
| 0x7000bb56e8 | 0x630 | 0 | uses "Miscellaneous\BlockbusterTrade" | string in the body |
| 0x7000bb5ffc | 0x8d8 | 0 | uses "SubMenu Selection Box 2" | string in the body |
| 0x7000bb68d4 | 0x21c | 0 | uses "Texture" | string in the body |
| 0x7000bb6e00 | 0xc | 0 | uses "StateDynamicOption" | string in the body |
| 0x7000bb6e54 | 0xc | 0 | uses "PlayoffsHomeMain" | string in the body |
| 0x7000bb7090 | 0x170 | 0 | uses "FrontEnd" | string in the body |
| 0x7000bb7210 | 0x1a0 | 1 | uses "CV_FRANCHISE_LOCK_TAB" | string in the body |
| 0x7000bb73b0 | 0x370 | 0 | uses "time_remaining" | string in the body |
| 0x7000bb7720 | 0x2f0 | 0 | uses "item_type_id" | string in the body |
| 0x7000bb7a10 | 0x5d0 | 0 | uses "platform_product_id" | string in the body |
| 0x7000bb7fe0 | 0x32c | 1 | uses "platform_product_id" | string in the body |
| 0x7000bb830c | 0x34 | 0 | uses "purchase_uuid" | string in the body |
| 0x7000bb8340 | 0x1c0 | 0 | reads flag at +0xe6 then calls olPlayerCommerce::FetchCatalog | body read (batch 095) |
| 0x7000bb8500 | 0x1c | 0 | calls f_70009b7c80 then show_shop_product.redeem_all, returns 0 | body read (batch 095) |
| 0x7000bb851c | 0x88 | 0 | uses "CV_Empty_Store" | string in the body |
| 0x7000bb85a4 | 0x2a0 | 0 | uses "platform_product_id" | string in the body |
| 0x7000bb8844 | 0x234 | 0 | uses "platform_product_id" | string in the body |
| 0x7000bb8aa8 | 0x1b0 | 0 | uses "item_exclusives" | string in the body |
| 0x7000bb8c58 | 0x60 | 0 | strcmp against string at +0xe16, then Show/HideStoreIcon | body read (batch 095) |
| 0x7000bb8cc0 | 0x208 | 0 | uses "CV_PLATFORM_DATA" | string in the body |
| 0x7000bb8ec8 | 0x98 | 0 | uses "CV_Empty_Store" | string in the body |
| 0x7000bb8f60 | 0xe8 | 0 | uses "item_exclusive" | string in the body |
| 0x7000bb9048 | 0xa4 | 0 | uses "EXCLUSIVE_ITEM" | string in the body |
| 0x7000bb914c | 0xbc | 0 | uses "CV_PLATFORM_DATA" | string in the body |
| 0x7000bb922c | 0xf8 | 0 | uses "The Show Shop Tester Entry for non final burns" | string in the body |
| 0x7000bb9324 | 0x148 | 0 | uses "Would you like to enter %s?" | string in the body |
| 0x7000bb946c | 0x2e4 | 0 | uses "Are you sure you want to claim free %s?" | string in the body |
| 0x7000bb9750 | 0xe8 | 0 | uses "Would you like to open packs?" | string in the body |
| 0x7000bb9838 | 0x88 | 0 | uses "CV_TopLevel_NPFail" | string in the body |
| 0x7000bb9be0 | 0x230 | 0 | uses "EntitlementDescriptionBox" | string in the body |
| 0x7000bb9ff0 | 0x3a0 | 0 | uses "description" | string in the body |
| 0x7000bba390 | 0x5e8 | 2 | uses "UpdateEntitlementText : m_pPlatEntitlementDescTextArea is NULL " | string in the body |
| 0x7000bbaa00 | 0x270 | 3 | uses "product_enum_value" | string in the body |
| 0x7000bbac70 | 0xc | 0 | uses "ol_Commerce" | string in the body |
| 0x7000bbacac | 0xc | 0 | uses "CommerceView" | string in the body |
| 0x7000bbacc4 | 0xc | 0 | uses "CommerceView" | string in the body |
| 0x7000bbb284 | 0x94 | 0 | vtable slot 2: compares [x0+0x18] with x3, allocates via operator new | body read (batch 095) |
| 0x7000bbb5a0 | 0x250 | 1 | uses "MOST_PLAYED_HAS_TIME" | string in the body |
| 0x7000bbb7f0 | 0x148 | 0 | uses "vanity.nameplate_equipped" | string in the body |
| 0x7000bbb948 | 0x1b4 | 0 | reads global +0x318, strlen, builds XBLWEB request string | body read (batch 095) |
| 0x7000bbbc84 | 0xdc | 1 | uses "UniversalProfileState" | string in the body |
| 0x7000bbbd60 | 0x740 | 0 | uses "under a min" | string in the body |
| 0x7000bbc4a0 | 0xc | 0 | uses "ol_UniversalProfile" | string in the body |
| 0x7000bbc72c | 0x1b0 | 0 | gets global singleton, allocates 0x58-byte object, calls f_70009321b0 | body read (batch 095) |
| 0x7000bbc938 | 0xbc | 0 | uses "CTS_MATCH_FAILED" | string in the body |
| 0x7000bbca94 | 0x94 | 0 | uses "StadiumSelect" | string in the body |
| 0x7000bbce10 | 0x150 | 1 | uses "CONTROLLER_IS_CAPTAIN" | string in the body |
| 0x7000bbe070 | 0x64 | 0 | uses "CTS_MATCH_COMPLETE" | string in the body |
| 0x7000bbe0d4 | 0x58 | 0 | uses "CTS_MATCH_FAILED" | string in the body |
| 0x7000bbe1a0 | 0x374 | 0 | formats text with snprintf, then f_7000aac4c4 and f_700089de28 | body read (batch 095) |
| 0x7000bbe514 | 0xc | 0 | uses "CoopTeamSelect" | string in the body |
| 0x7000bbe7fc | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000bbe820 | 0xa8 | 1 | uses "IS_MLB_NEWS" | string in the body |
| 0x7000bbe8c8 | 0x54c | 0 | uses "FeedSelector_SelectedDescription%d" | string in the body |
| 0x7000bbee14 | 0x17c | 0 | uses "(No Description)" | string in the body |
| 0x7000bbefa4 | 0x100 | 0 | uses "RSS_HEADLINES" | string in the body |
| 0x7000bbf0a4 | 0x68 | 0 | uses "rss_providers" | string in the body |
| 0x7000bbf10c | 0x154 | 0 | uses "rss_provider_id" | string in the body |
| 0x7000bbf260 | 0x200 | 0 | uses "rss_provider_id" | string in the body |
| 0x7000bbf578 | 0x1a0 | 0 | uses "FeedSelector_SelectedDescription1" | string in the body |
| 0x7000bbf778 | 0x100 | 0 | uses "rss_provider[%d].mlb_team_id" | string in the body |
| 0x7000bbf878 | 0xc | 0 | uses "ol_NewsReader" | string in the body |
| 0x7000bbfe58 | 0x10c | 0 | uses "TboxCredits" | string in the body |
| 0x7000bbff64 | 0x90 | 0 | uses "TboxCredits" | string in the body |

</details>
<details>
<summary>0x7000bc0000 – 0x7000bfffff · 226 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| 0x7000bc0130 | 0x374 | 1 | uses "%s\%s" | string in the body |
| 0x7000bc04c8 | 0xc | 0 | uses "Credits" | string in the body |
| 0x7000bc0658 | 0xa0 | 0 | parses x3 with atoi, then calls f_700181b000 and f_700181a850 | body read (batch 095) |
| 0x7000bc0750 | 0xc | 0 | uses "RosterControlMain" | string in the body |
| 0x7000bc0918 | 0x50 | 0 | parses x3 with atoi, stores derived 0/1 flag at +0xa8 | body read (batch 095) |
| 0x7000bc09ec | 0x54 | 0 | parses x3 with atoi, compares with 1, calls f_700041025c | body read (batch 095) |
| 0x7000bc0a40 | 0x54 | 0 | parses x3 with atoi, stores derived 0/1 flag at +0xab | body read (batch 095) |
| 0x7000bc0a94 | 0xa8 | 0 | parses x3 with atoi, then calls f_70004101dc and f_700040ff24 | body read (batch 095) |
| 0x7000bc0c7c | 0xa8 | 0 | parses x3 with atoi, then calls f_700181a6fc and f_700183b3c0 | body read (batch 095) |
| 0x7000bc0db0 | 0xe8 | 1 | uses "POSITION_DISABLED_TAB" | string in the body |
| 0x7000bc1148 | 0xc | 0 | uses "BpCreation" | string in the body |
| 0x7000bc12a8 | 0x80 | 0 | uses "Repertoire" | string in the body |
| 0x7000bc1328 | 0x2b0 | 0 | uses "PitchRepertoireUpdated" | string in the body |
| 0x7000bc1690 | 0x78 | 0 | uses "PitchAttUpgrade" | string in the body |
| 0x7000bc1b64 | 0x1d4 | 0 | uses "PitchRepertoireUpdated" | string in the body |
| 0x7000bc1d70 | 0x4b4 | 1 | uses "PITCH_ATTR_UPGRADE_COST" | string in the body |
| 0x7000bc2224 | 0x7c | 1 | clears 0x1b8 bytes at +0x120, sets vtable from +0xab8 | body read (batch 095) |
| 0x7000bc4310 | 0x310 | 1 | sets attribute by index, reports bad index through f_700183c0c8 | body read (batch 095) |
| 0x7000bc4620 | 0xacc | 1 | SCREAM audio code | strings name the library |
| 0x7000bc53f0 | 0x1e0 | 1 | sets attributes by index, errors via f_700183c0c8 on bad index | body read (batch 095) |
| 0x7000bc5878 | 0xc | 0 | uses "PitchProgression" | string in the body |
| 0x7000bc59d8 | 0x14 | 5 | uses "vector" | string in the body |
| 0x7000bc59ec | 0x84 | 1 | uses "Tools" | string in the body |
| 0x7000bc5a70 | 0x2c0 | 0 | uses "Preset" | string in the body |
| 0x7000bc5d30 | 0x304 | 0 | uses "Preset" | string in the body |
| 0x7000bc6034 | 0x70 | 0 | uses "Attributes" | string in the body |
| 0x7000bc60a4 | 0x3c | 0 | reads [x0+0x98], calls preset helper f_7000bc80b0, f_7000bc7ce0, f_7000bc6bc0 | body read (batch 095) |
| 0x7000bc60e0 | 0x3c | 0 | reads [x0+0x98], calls preset helper f_7000bc83a8, f_7000bc7ce0, f_7000bc6bc0 | body read (batch 095) |
| 0x7000bc611c | 0xa0 | 0 | lookup on +0x760 then f_7000bc86d0 upgrades preset_groups | body read (batch 095) |
| 0x7000bc61bc | 0x9c | 0 | uses "Preset" | string in the body |
| 0x7000bc6274 | 0x38 | 0 | virtual lookup 0xd06 on [x0+0x6c0], then PlayerCard call | body read (batch 095) |
| 0x7000bc62ac | 0x44 | 0 | tests RttsStateMode then calls f_7000aba500 with a null | body read (batch 095) |
| 0x7000bc6300 | 0x374 | 1 | uses "CURR_TOOL_ACTIVE_INDEX" | string in the body |
| 0x7000bc6e00 | 0x9c0 | 0 | uses "Custom" | string in the body |
| 0x7000bc80b0 | 0x2f8 | 2 | uses "Preset" | string in the body |
| 0x7000bc83a8 | 0x328 | 2 | uses "Preset" | string in the body |
| 0x7000bc8840 | 0xd50 | 1 | uses "preset_groups_upgraded" | string in the body |
| 0x7000bc9590 | 0xb20 | 1 | uses "Not enough Tokens for Preset Individual Attribute level upgrade - Play" | string in the body |
| 0x7000bcaa30 | 0x260 | 1 | calls f_700040c230 and error helper f_700183c0c8, 140 more ops | body read (batch 095) |
| 0x7000bcadb0 | 0xc | 0 | uses "TokenAllocation" | string in the body |
| 0x7000bcaf50 | 0x108 | 1 | strcmp on [x23+0x8], calls f_70008b84b0 and f_7000011b50 | body read (batch 095) |
| 0x7000bcb0c8 | 0xc | 0 | uses "FranchiseStateMode" | string in the body |
| 0x7000bcb228 | 0x58 | 0 | validates x3 string then parses it with atoi, calls f_700075f804 | body read (batch 095) |
| 0x7000bcb3d8 | 0xc | 0 | uses "ExperienceSelect" | string in the body |
| 0x7000bcb6f0 | 0x4c | 0 | calls FORTY_MAN_ROSTER handler with two roster entries | body read (batch 096) |
| 0x7000bcb768 | 0x1c8 | 0 | uses "FORTY_MAN_ROSTER" | string in the body |
| 0x7000bcb940 | 0x120 | 1 | uses "PRESET_CURRENT_INDEX" | string in the body |
| 0x7000bcbd80 | 0x498 | 1 | uses "FORTY_MAN_ROSTER" | string in the body |
| 0x7000bcc23c | 0xc | 0 | uses "Franchise_Responsibilities" | string in the body |
| 0x7000bcc39c | 0xac | 0 | uses "RIGHT" | string in the body |
| 0x7000bcc470 | 0xb8 | 1 | uses "PITCHER_STATS_TAB" | string in the body |
| 0x7000bcc79c | 0xc | 0 | uses "RttsMatchupStats" | string in the body |
| 0x7000bcc8fc | 0x2f0 | 0 | uses "RTTSMessageOpen" | string in the body |
| 0x7000bccd10 | 0x3ac | 1 | uses "MESSAGE_MUGSHOT_COACH_INDEX" | string in the body |
| 0x7000bcd410 | 0xc | 0 | uses "RttsMessages" | string in the body |
| 0x7000bcd590 | 0x1cc | 1 | uses "FOCUSED_MILESTONE_AT_INDEX" | string in the body |
| 0x7000bcd798 | 0x2c | 0 | uses "Missions_Reward_Info" | string in the body |
| 0x7000bcd868 | 0xc | 0 | uses "RttsMilestones" | string in the body |
| 0x7000bcde5c | 0xe4 | 0 | uses "type_id" | string in the body |
| 0x7000bcdf50 | 0xa0 | 1 | uses "CAN_SHOW_STANDARD_PACKAGE" | string in the body |
| 0x7000bce0f8 | 0xc | 0 | uses "Rtts_Packages_Main" | string in the body |
| 0x7000bce258 | 0xac | 0 | uses "RIGHT" | string in the body |
| 0x7000bce34c | 0x8c | 0 | uses "RIGHT" | string in the body |
| 0x7000bce400 | 0x1f4 | 1 | uses "DISPLAYED_TEAM_RIVALRY" | string in the body |
| 0x7000bce5f4 | 0x2ec | 0 | uses "D^`b$$dy" | string in the body |
| 0x7000bcf040 | 0xc | 0 | uses "Relationships" | string in the body |
| 0x7000bcf740 | 0x27c | 1 | uses "EQUIPMENT_PLAYER_TEXTURE" | string in the body |
| 0x7000bcf9bc | 0x44 | 0 | triggers SaveUserInventory START then refreshes the inventory | body read (batch 096) |
| 0x7000bd0248 | 0xc | 0 | uses "BpEquipment" | string in the body |
| 0x7000bd08c0 | 0xe0 | 1 | uses "NUM_INTERESTED_COLLEGES" | string in the body |
| 0x7000bd09a0 | 0x2a0 | 0 | uses "missions_progress" | string in the body |
| 0x7000bd1264 | 0xc | 0 | uses "Rtts_CollegeCommit" | string in the body |
| 0x7000bd1a4c | 0x1b0 | 0 | dispatches on +0x108 type byte using upgrade helpers | body read (batch 096) |
| 0x7000bd3744 | 0x14c | 0 | switch on +0x108 with table at +0x87, applies upgrade | body read (batch 096) |
| 0x7000bd38a0 | 0x494 | 1 | uses "ADD_EFFECT_LIST_ACTIVE_INDEX" | string in the body |
| 0x7000bd559c | 0x13e8 | 8 | uses "is_trigger_or_effect_upgrade" | string in the body |
| 0x7000bd6a74 | 0xc | 0 | uses "PerksProgression" | string in the body |
| 0x7000bd71b0 | 0x20 | 1 | uses "vector" | string in the body |
| 0x7000bd8cc0 | 0x4b4 | 1 | uses "IS_PLAYER_STAT_BETTER" | string in the body |
| 0x7000bd9174 | 0xce8 | 0 | uses "%.1f" | string in the body |
| 0x7000bda350 | 0x1c0 | 1 | looks up id 0xd06 and formats a value with %1.2f | body read (batch 096) |
| 0x7000bdb020 | 0x18c | 1 | grows a vector, strcpy'ing the new element in | body read (batch 096) |
| 0x7000bdb3fc | 0xc | 0 | uses "RTTSOutlook" | string in the body |
| 0x7000bdb55c | 0x14 | 1 | uses "vector" | string in the body |
| 0x7000bdb5d0 | 0xc | 0 | uses "PostseasonStateMode" | string in the body |
| 0x7000bdb8d0 | 0x208 | 1 | uses "LEAGUE_HILITE" | string in the body |
| 0x7000bdc5b4 | 0xc | 0 | uses "StadiumAssign" | string in the body |
| 0x7000bdc778 | 0x58 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000bdc7e0 | 0xb8 | 1 | uses "PLAYER_PROFILE" | string in the body |
| 0x7000bdca80 | 0xc | 0 | uses "CommonQueries" | string in the body |
| 0x7000bdd194 | 0x2c | 0 | calls the PlayerCard helper on the +0x6db0 object | body read (batch 096) |
| 0x7000bdd420 | 0x3c0 | 1 | uses "SEL_PIT_TYPE_ROSTER" | string in the body |
| 0x7000bdf7e0 | 0x430 | 1 | uses "%s, %s" | string in the body |
| 0x7000be1b88 | 0x818 | 0 | virtual formatter printing entry fields with %s, %s | body read (batch 096) |
| 0x7000be23c4 | 0xc | 0 | uses "DepthChart" | string in the body |
| 0x7000be2560 | 0x98 | 1 | uses "TABLE_HEADER_TAB" | string in the body |
| 0x7000be25f8 | 0x1c | 0 | calls the GM_DATA handler f_7000be27ec with null | body read (batch 096) |
| 0x7000be2614 | 0xd8 | 0 | uses "GOALS" | string in the body |
| 0x7000be26ec | 0x9c | 0 | uses "GOALS" | string in the body |
| 0x7000be27ec | 0xf8 | 2 | uses "GM_DATA" | string in the body |
| 0x7000be2ab0 | 0x254 | 3 | uses "show_progress" | string in the body |
| 0x7000be2d28 | 0xc | 0 | uses "GmGoals" | string in the body |
| 0x7000be2e88 | 0xa4 | 0 | uses "HasInventoryData 1" | string in the body |
| 0x7000be2f7c | 0x130 | 0 | uses "brand_id" | string in the body |
| 0x7000be30ac | 0x68 | 0 | reads the bonus_per_game field via f_7000be39d8 | body read (batch 096) |
| 0x7000be3114 | 0xb0 | 0 | uses "INV_DATA" | string in the body |
| 0x7000be31c4 | 0x9c | 0 | uses "InventoryView 1" | string in the body |
| 0x7000be3270 | 0xac | 1 | uses "EQUIPPED" | string in the body |
| 0x7000be33f8 | 0x2dc | 1 | uses "FranchiseSponsorshipUpdate" | string in the body |
| 0x7000be37e4 | 0x10c | 3 | uses "item[%d].id" | string in the body |
| 0x7000be38f0 | 0xe8 | 2 | uses "items" | string in the body |
| 0x7000be39d8 | 0x278 | 4 | uses "bonus_per_game" | string in the body |
| 0x7000be3c50 | 0x228 | 1 | uses "has_item" | string in the body |
| 0x7000be3e78 | 0xc | 0 | uses "Partnerships" | string in the body |
| 0x7000be44ec | 0x34 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000be45c0 | 0x294 | 1 | uses "TOTAL_PLYRSTAFF_PAYROLL_STR" | string in the body |
| 0x7000be4854 | 0x85c | 0 | uses "%d/%d" | string in the body |
| 0x7000be5810 | 0xc | 0 | uses "Budget" | string in the body |
| 0x7000be5ce4 | 0xd4 | 0 | computes big_board_priority from fields +0x110 and +0x138 | body read (batch 096) |
| 0x7000be5f2c | 0x94 | 0 | builds a PlayerCard when the +0x11b flag is set | body read (batch 096) |
| 0x7000be6290 | 0x68c | 1 | uses "SELECTED_AMATEUR" | string in the body |
| 0x7000be6e38 | 0x1694 | 3 | uses "big_board_priority" | string in the body |
| 0x7000be8b98 | 0x24 | 0 | deleting destructor: base teardown f_70007e10f0 then frees object | body read (batch 097) |
| 0x7000be8bbc | 0xc | 0 | uses "ContractOffer" | string in the body |
| 0x7000be8d1c | 0x120 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000be8e3c | 0x64 | 0 | parses int with atoi then forwards to f_7000be9110 | body read (batch 097) |
| 0x7000be8eb0 | 0x118 | 1 | uses "NUM_SIGNINGS" | string in the body |
| 0x7000be9008 | 0x108 | 0 | uses "MTO FA Signings" | string in the body |
| 0x7000be9110 | 0x14c | 2 | fills record: memsets storage then calls f_7001865014 and f_700186518c | body read (batch 097) |
| 0x7000be925c | 0x70 | 0 | virtual cleanup: memsets buffer at +0xa0 then tears down base | body read (batch 097) |
| 0x7000be9744 | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000be9768 | 0xc | 0 | uses "LeagueSignings" | string in the body |
| 0x7000be9c14 | 0x154 | 0 | reads slot byte +0x358e then calls RemovedFromFABB handler f_7000678708 | body read (batch 097) |
| 0x7000bea414 | 0x6c | 0 | parses int argument with atoi, returns byte result | body read (batch 097) |
| 0x7000bea5f0 | 0xe0 | 0 | clears 0x1a0e bytes at +0x13c then rebuilds lists | body read (batch 097) |
| 0x7000bea6d0 | 0xe0 | 0 | memsets 0x1a0e-byte block, resets +0x358d, rebuilds lists | body read (batch 097) |
| 0x7000bea7b0 | 0xd4 | 0 | clears 0x1a0e bytes and byte +0x3590, rebuilds lists | body read (batch 097) |
| 0x7000bea8a8 | 0x4c | 0 | parses int argument with atoi | body read (batch 097) |
| 0x7000beaafc | 0x148 | 0 | parses int and resolves PlayerCard entry via f_70004d76d0 | body read (batch 097) |
| 0x7000beac44 | 0xec | 0 | parses int, finds PlayerCard via f_70004d76d0, returns 2 | body read (batch 097) |
| 0x7000beaeac | 0x200 | 0 | parses argument, edits slot +0x358e+0xc, calls RemovedFromFABB | body read (batch 097) |
| 0x7000beb200 | 0x110 | 0 | parses int, clears block, rebuilds list tables | body read (batch 097) |
| 0x7000beb310 | 0x124 | 0 | parses int, memsets block, rebuilds list tables | body read (batch 097) |
| 0x7000beb520 | 0x52c | 1 | uses "FALIST_PLYR_PTR" | string in the body |
| 0x7000beba4c | 0xc4 | 1 | constructor: memsets 0x3427 bytes to 0xff at +0x13c | body read (batch 097) |
| 0x7000bed530 | 0x1314 | 1 | uses "slot%d_motivation_cap" | string in the body |
| 0x7000beeba0 | 0x24c | 1 | sorts array with qsort and compares id at +0x3570 | body read (batch 097) |
| 0x7000beef50 | 0x25c | 7 | rebuilds list at +0x78: memset, qsort, f_7000742b70 | body read (batch 097) |
| 0x7000bf0340 | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000bf0364 | 0xc | 0 | uses "FreeAgencyBigBoard" | string in the body |
| 0x7000bf062c | 0xaec | 0 | uses "FranchiseOffseasonOpportunity" | string in the body |
| 0x7000bf13d0 | 0x130 | 0 | parses id, calls f_700067eab0/f_7000680a20, then RemovedFromFABB | body read (batch 097) |
| 0x7000bf15d8 | 0x58 | 0 | finds PlayerCard for +0xc4 entry then tails f_7000df0950 | body read (batch 097) |
| 0x7000bf1640 | 0x134 | 1 | uses "CALLING_AGENT_INX" | string in the body |
| 0x7000bf1a68 | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000bf1a8c | 0xc | 0 | uses "FreeAgencyOpportunity" | string in the body |
| 0x7000bf1c84 | 0x74 | 0 | parses argument then calls f_70004b9dac with format %s %d | body read (batch 097) |
| 0x7000bf25dc | 0x90 | 0 | uses "PlayerCardPrevSelPlayer" | string in the body |
| 0x7000bf266c | 0x15c | 0 | uses "PlayerCardNextTheirPlayer" | string in the body |
| 0x7000bf27c8 | 0x8c | 0 | uses "PlayerCardPrevTeamPlayer" | string in the body |
| 0x7000bf2c50 | 0x5cc | 1 | uses "FAKE_TWITTER_HNDL" | string in the body |
| 0x7000bf3260 | 0x170 | 1 | sorts list sized by byte +0x8c with qsort | body read (batch 097) |
| 0x7000bf33d0 | 0x170 | 1 | sorts second list sized by byte +0x90 with qsort | body read (batch 097) |
| 0x7000bf3540 | 0x180 | 1 | constructor: memsets 0xc580 bytes, builds nested object at +0x40 | body read (batch 097) |
| 0x7000bf4400 | 0x130 | 1 | builds string with strcat for case byte at most 9 | body read (batch 097) |
| 0x7000bf4530 | 0x120 | 1 | concatenates strings with strlen and strcat for case at most 9 | body read (batch 097) |
| 0x7000bf4650 | 0x124 | 1 | formats and appends text via f_7000c9ec0c then strcat | body read (batch 097) |
| 0x7000bf4970 | 0xd0 | 4 | appends a name to buffer with strlen and strcat | body read (batch 097) |
| 0x7000bf4fa0 | 0x8d0 | 2 | large rebuild: memsets 0xc4e0 bytes at +0xd3fc, refills | body read (batch 097) |
| 0x7000bf59e0 | 0x264 | 1 | memsets 0x620-byte record then builds via f_7001838b6c | body read (batch 097) |
| 0x7000bf63b0 | 0x188 | 1 | formats two strings with %s %s into caller buffer | body read (batch 097) |
| 0x7000bf6538 | 0x258 | 1 | formats two strings with %s %s and sets color | body read (batch 097) |
| 0x7000bf6790 | 0x15c | 1 | copies name with strncpy, falls back to EMPTY label | body read (batch 097) |
| 0x7000bf68ec | 0x154 | 1 | formats two strings with %s %s and applies color | body read (batch 097) |
| 0x7000bf6a40 | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000bf6a64 | 0xc | 0 | uses "TradeManagement" | string in the body |
| 0x7000bf6bc4 | 0x128 | 0 | parses argument and compares name with strcmp | body read (batch 097) |
| 0x7000bf6f00 | 0x480 | 0 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000bf7440 | 0x504 | 0 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000bf7d20 | 0x430 | 0 | loads team-color object +0x4f8c0 and warns when missing | body read (batch 097) |
| 0x7000bf8150 | 0x368 | 0 | builds FavoriteColorSpriteUE names and validates league colors | body read (batch 097) |
| 0x7000bf84b8 | 0x38 | 0 | rebuilds team color textures through three helpers | body read (batch 097) |
| 0x7000bf8540 | 0x42c | 1 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000bf896c | 0x104 | 0 | uses "Color%d" | string in the body |
| 0x7000bf8a70 | 0x110 | 0 | matches name case-insensitively with strcasecmp on +0x4f8b8 object | body read (batch 097) |
| 0x7000bf8b80 | 0xe4 | 0 | uses "Team%d" | string in the body |
| 0x7000bf8c64 | 0x70 | 0 | uses "FranTeamCustomized" | string in the body |
| 0x7000bf8d1c | 0x194 | 0 | named color lookup on +0x4f8b8 with strcasecmp then f_700088fec0 | body read (batch 097) |
| 0x7000bf8eb0 | 0xe4 | 0 | copies name with strncpy and reads bytes +0xe0/+0xe1 | body read (batch 097) |
| 0x7000bf8f94 | 0x190 | 0 | second named-color lookup on +0x4f8b8 via strcasecmp | body read (batch 097) |
| 0x7000bf91b0 | 0x18c | 0 | third named-color lookup on +0x4f8b8 via strcasecmp | body read (batch 097) |
| 0x7000bf93f4 | 0x74 | 0 | parses int and adds it to byte +0xc8 color index | body read (batch 097) |
| 0x7000bf9520 | 0x31c | 1 | uses "NUM_CATEGORIES" | string in the body |
| 0x7000bf9980 | 0x244 | 0 | uses "Custom Teams Audio" | string in the body |
| 0x7000bf9bc4 | 0x27c | 1 | uses "SatValHorizontalSelector" | string in the body |
| 0x7000bf9e40 | 0x4b0 | 1 | uses "frontend//CustomTeamNames.tdt" | string in the body |
| 0x7000bfa2f0 | 0x4b0 | 1 | uses "frontend//CustomTeamLocations.tdt" | string in the body |
| 0x7000bfa8e4 | 0x4fc | 0 | uses "%d / %d" | string in the body |
| 0x7000bfade0 | 0x168 | 1 | strcasecmp lookup of named color, special case 6 | body read (batch 097) |
| 0x7000bfb03c | 0x24 | 0 | three-way strcmp comparison returning -1, 0 or 1 | body read (batch 097) |
| 0x7000bfb060 | 0x270 | 2 | uses "m_pTeamColorTex[%d]" | string in the body |
| 0x7000bfb960 | 0xe8 | 2 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000bfbef0 | 0xd0 | 1 | uses "FavoriteColorSpriteUE_%d" | string in the body |
| 0x7000bfbfc0 | 0x1bc | 1 | uses "MLBColor%d%d" | string in the body |
| 0x7000bfc17c | 0x1270 | 3 | sets uniform color and warns if target is not a uniform | body read (batch 097) |
| 0x7000bfd3ec | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000bfd410 | 0xc | 0 | uses "CustomTeamEdit" | string in the body |
| 0x7000bfd630 | 0x6a0 | 0 | uses "Program has advanced to the next stage, so no program update this time" | string in the body |
| 0x7000bfdcd0 | 0x58 | 0 | mirrors setting 0x50 and rebuilds label with %dst | body read (batch 097) |
| 0x7000bfdd28 | 0x90 | 0 | parses int, sets setting 0x50/0x52, rebuilds %dst label | body read (batch 097) |
| 0x7000bfddb8 | 0x90 | 0 | parses int, updates setting, rebuilds %dst label | body read (batch 097) |
| 0x7000bfde48 | 0x148 | 0 | parses int, updates setting and formats %dst message | body read (batch 097) |
| 0x7000bfdfa0 | 0x150 | 1 | uses "EXAMPLE_SITUATION_TEXT" | string in the body |
| 0x7000bfe21c | 0x184 | 0 | uses "%.1f" | string in the body |
| 0x7000bfe3a0 | 0x328 | 5 | uses "%dst" | string in the body |
| 0x7000bfe6c8 | 0x84 | 10 | uses "%dst" | string in the body |
| 0x7000bfe74c | 0x24 | 0 | deleting destructor: f_7000c7be24 teardown then frees object | body read (batch 097) |
| 0x7000bfe770 | 0xc | 0 | uses "CustomGameEntry" | string in the body |
| 0x7000bfe8d0 | 0x70 | 0 | uses "PlayerCardPrevPlayer" | string in the body |
| 0x7000bfe950 | 0x9c | 1 | uses "PLAYER_PROFILE" | string in the body |
| 0x7000bfeb70 | 0x40 | 1 | constructor: memsets 0x640 bytes at +0xa0, clears +0x98 | body read (batch 097) |
| 0x7000bfebb0 | 0x1d8 | 0 | virtual update: reinitializes 0x640-byte block at +0xa0 | body read (batch 097) |
| 0x7000bfefe8 | 0x24 | 0 | deleting destructor: base teardown then frees object | body read (batch 097) |
| 0x7000bff00c | 0xc | 0 | uses "PPIEligiblePlayers" | string in the body |
| 0x7000bff170 | 0x230 | 0 | scout assignment update reading bytes +0x58b and +0x59b | body read (batch 097) |
| 0x7000bff93c | 0x190 | 0 | logs each entry of the +0x58b list with f_7000c02790 | body read (batch 098) |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here rather than listed one by one.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 12748 | no simple shape; counted with its caller only |
| tailcall | 1194 | tail-calls another function |
| getter | 745 | reads a field and returns it |
| dispatch | 619 | calls through a table |
| thunk | 601 | jumps through a function pointer |
| const | 484 | returns a constant |
| empty | 362 | returns immediately; an empty virtual hook |
| setter | 276 | writes a field |
| trap | 32 | unreachable trap (an assert stub) |
