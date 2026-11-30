_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region F, part 2 of 2: 2,422 functions read from their own code (360 confirmed by a string or a named callee, 2,055 inferred from the operations, 7 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x70019c0000</code> to <code>0x70019fffff</code> · 280 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70019c8b9c` | vtable slot 4: allocates a `0x30`-byte node, long native tail | I |
| `0x70019c91e0` | vector insert: count+1 elements with operator new and `f_70019c91c8` | I |
| `0x70019c97e0` | computes three floats and stores 1,2,0 into `x3` | I |
| `0x70019c9b28` | builds values from `+0x30` then calls `f_70019c97e0` | I |
| `0x70019ca02c` | dispatches on the `+0x8` tag bits `0x30000000` and logs | I |
| `0x70019ca61c` | destructor wrapper: calls `f_70019ca02c` then frees the object | I |
| `0x70019ca640` | compares `x1` with -1 and indexes the vector at `+0x178` | I |
| `0x70019ccb58` | returns small-string pointer at `+0x59` or heap pointer at `+0x68` | I |
| `0x70019ccb70` | returns the three floats at the `+0x160` object's `+0xa48` | I |
| `0x70019ccce0` | appends to the `+0x108` list sized from the `+0x178` array | I |
| `0x70019cdd30` | builds the snap-point list via `f_70019d2ac0` and `f_700192b0c8` | I |
| `0x70019ce9d0` | copies records with memcpy/memmove and a basic_string assignment | I |
| `0x70019cee50` | copies the node range via operator new then `f_70019d5490` | I |
| `0x70019ceff0` | frees the tree at `+0x30` via `f_70019d0264` and `MemAlign` | I |
| `0x70019cf270` | index-map lookup on the masked `+0x8` bits, copies via `f_70019d57c0` | I |
| `0x70019cf800` | zeroes five out-params then fills them via `f_70019cfb70`(`POSITION`) | C |
| `0x70019d0180` | guarded on `+0x3c`, calls `f_70019cf270` and compares `+0x24` | I |
| `0x70019d0250` | frees the `+0x10` buffer and the object | I |
| `0x70019d0264` | recursively releases the tree at `x1` through `+0x0` and `+0x8` | I |
| `0x70019d1e50` | sorts a range with `f_70019d2710` using a `0x4ec5` divisor | I |
| `0x70019d2710` | three-way comparator on the `+0x30` floats returning -1/0/1 | I |
| `0x70019d4650` | sorts a range with `f_70019d4f10` and the `0x4ec5` divisor | I |
| `0x70019d4f10` | three-way comparator on `+0x30` floats, writes `+0x10` | I |
| `0x70019d52b8` | recursively frees the tree at `x1` and the object | I |
| `0x70019d5310` | compares keys with memcmp while allocating a node | I |
| `0x70019d5490` | walks the `+0x10` chain releasing nodes until `x1` | I |
| `0x70019d5540` | vector rebuild: operator new, `f_70019d5490`, `f_700192b9c0` | I |
| `0x70019d5740` | recursively frees the tree at `x1` | I |
| `0x70019d5780` | second recursive tree free over the same node layout | I |
| `0x70019d57c0` | reserves `x1` slots of `0x80` bytes: operator new, memset, `f_700192b528` | I |
| `0x70019d5960` | reserves slots: operator new, memset, then `f_700192b514` | I |
| `0x70019d5d10` | JSON serialise path: `f_70005695a8` then nlohmann `f_700001331c` | C |
| `0x70019d6060` | writes a value into a JSON object via nlohmann `f_700061c0d0` | C |
| `0x70019d6280` | switches on the JSON type byte at `+0x0` then `f_70019d6410` | C |
| `0x70019d65c0` | copies a JSON array range: operator new, memmove, `f_70019d6810` | I |
| `0x70019d6810` | inserts into a container: memmove, operator new, `f_70019d69f0` | I |
| `0x70019d69f0` | checks the count at `+0xe00` of the `+0xed0` object | I |
| `0x70019d6a64` | float comparator on the first word returning -1/0/1 | I |
| `0x70019d6a80` | returns min(`x1`, count at `+0x1178+0xa8`) and copies that many | I |
| `0x70019d6b0c` | tail-calls memset on the `+0xf38` buffer sized from `+0xf40` | I |
| `0x70019d6b24` | tests the 2-bit field of element `x1` in the `+0xf38` bitset | I |
| `0x70019d6b44` | reads two-bit field from array at `+0xf38` by shifted index | I |
| `0x70019d6b60` | maps `x1` values 1 and 3 to 4, 5 or 3 | I |
| `0x70019d6b78` | memsets buffer at `+0xf58` and clears counter `+0xf78` | I |
| `0x70019d6bac` | hashes `x1` into table at `+0xf80` then tail-calls `f_70019713d0` | I |
| `0x70019d6bc4` | optionally calls `f_70019a9d3c` then hashes `x1` into `+0xf80` | I |
| `0x70019d6c10` | stores sign of float into -1/0/1 array at `+0x8e8` | I |
| `0x70019d6c40` | iterates list at `+0xe98` calling `f_700130d570` per element | I |
| `0x70019d6d20` | iterates list at `+0xe78` calling `f_700130d470` per element | I |
| `0x70019d6ddc` | increments reference count for object stored at `+0xdd8` | I |
| `0x70019d6e50` | walks list at `+0xde0` for `x1` and decrements its count | I |
| `0x70019d6ee0` | hashes key in `x1` and looks up table at `+0xdf0` | I |
| `0x70019d6f30` | hashed lookup in table at `+0xdf0` returning a slot | I |
| `0x70019d6f88` | returns pointer stored at `+0xd8` or null | I |
| `0x70019d6fa0` | scales 2D point by values at `+0xbe0`, stores three vec2 | I |
| `0x70019d70f0` | builds packed constant and tail-calls `f_70005c1610` | I |
| `0x70019d7348` | constructs `FluxClassBroker` registration object, clearing `+0xc8` | C |
| `0x70019d73e4` | assigns string at `+0x48` and stores id at `+0xd0` | I |
| `0x70019d7440` | constructor: installs vtable, calls `f_70019d8a04` and `f_70019d75e0` | I |
| `0x70019d82a0` | copies prop list with memmove, updating container at `+0xd08` | I |
| `0x70019d8510` | moves prop list elements with memmove into new storage | I |
| `0x70019d87a0` | allocates storage for list at `+0xb0` and copies elements | C |
| `0x70019d8a04` | destroys or grows container list at `+0xb0`, freeing old | I |
| `0x70019d8ba0` | counts elements at `+0x80` and rebuilds container storage | I |
| `0x70019d8e6c` | asks prop sub-scene count and initialises the sub-scenes | C |
| `0x70019d8eb4` | creates prop-instance JSON object through virtual method `+0xa8` | C |
| `0x70019d8fd0` | builds prop sub-scene, resetting state field at `+0x70` | I |
| `0x70019d93e0` | grows `FluxGroup` container, appending group entries | C |
| `0x70019d95f0` | inserts entry into `FluxGroup` list and returns it | C |
| `0x70019d9700` | iterates prop instances at `+0xb0` calling `f_70019f0f30` | C |
| `0x70019d97a4` | subscribes two Method_Broadcaster listeners from `+0xd50` and `+0xd58` | C |
| `0x70019d9c04` | destroys two owned members and frees the object | I |
| `0x70019d9c68` | allocates `0x30`-byte clone and copies member fields | I |
| `0x70019d9d18` | destroys two owned members and frees the object | I |
| `0x70019d9d7c` | clone operator: allocates `0x30`-byte copy with deep-copied members | I |
| `0x70019da3c0` | grows vector by one element, reallocating and swapping buffers | I |
| `0x70019da650` | frees member at `+0x18` and clears parent field `+0x20` | I |
| `0x70019da670` | builds vector of prop records at `+0x48` | I |
| `0x70019dac5c` | sets flag `+0x30` and resets timer fields `+0xa0` and `+0xa4` | I |
| `0x70019daca8` | checks pointer `+0x28` and flag `+0x30` then advances animation | I |
| `0x70019dae88` | zeroes `+0x88` and forwards to `f_70019db74c` | I |
| `0x70019daea0` | large update: rebuilds prop render parameters from inputs | I |
| `0x70019db68c` | copies four object fields to stack and calls `f_70005e6b40` | I |
| `0x70019db6f0` | computes normalised animation time from `+0xa0`, `+0xa4`, `+0xac` | I |
| `0x70019db74c` | advances keyframe time by one and evaluates the animation | I |
| `0x70019db994` | walks keyframe track at `+0x108` calling `f_70019db74c` | I |
| `0x70019dbc14` | per-frame prop update dispatching tracks keyed on `+0x34` | I |
| `0x70019dbef0` | interpolates value from fraction `+0xa0`/`+0xa4` and field `+0xb0` | I |
| `0x70019dbf5c` | initialises record to zero: `+0x18`, `+0x3c`, `+0x40` fields | I |
| `0x70019dbf78` | frees buffer pointed at by `x0` and returns | I |
| `0x70019dbf90` | renders prop: builds transform, runs five sub-updates, submits | I |
| `0x70019dc57c` | computes screen-space quad corners from prop transform floats | I |
| `0x70019dc73c` | fills render params from transform floats at `+0xf0` and `+0x110` | I |
| `0x70019dca60` | branches on mode `+0xbc` and calls `f_70019dcef0` to batch | I |
| `0x70019dcb88` | computes perspective-corrected coordinate from four floats in `x1` | I |
| `0x70019dcdd8` | projects point into 2D and stores pair at `x4` | I |
| `0x70019dcef0` | projects 3D point through matrix, writing clip coordinates | I |
| `0x70019dd3a4` | loads stadium prop assets under ps5/stadiums/props | C |
| `0x70019dda2c` | initialises prop set: broker, Null string, lists at `+0x108` | C |
| `0x70019ddb14` | sets high bit of `+0xd0` and forwards to `f_70019d73e4` | I |
| `0x70019ddb24` | destructor: frees `+0xd68` and calls `f_70012b8300` | I |
| `0x70019ddb84` | deleting destructor: calls `f_70019ddb24` then frees memory | I |
| `0x70019de1b0` | queries virtual `+0x20` and iterates props with `f_70012b60ec` | I |
| `0x70019de340` | reads flag `+0x68` and runs six prop callbacks | I |
| `0x70019de460` | destructor gated on state `+0x10` equal 2, releasing resources | I |
| `0x70019de6b0` | resets container using counts at `+0x2b0` and `+0x3c0` | I |
| `0x70019df1d4` | per-frame prop instance update: visibility check then `f_70019df5c0` | C |
| `0x70019df5c0` | evaluates animation track at `+0x108` when enable bit set | I |
| `0x70019df7b0` | draws prop when dirty bit 4 of `+0xd0` is set | I |
| `0x70019dfb50` | main prop render pass submitting draw lists with skinning matrices | C |
| `0x70019e0c98` | frees buffer at `+0xd0` and releases container at `+0x90` | I |
| `0x70019e1a68` | sets or clears flag bit for slot `x0` and 1 in `+0x5f8` | I |
| `0x70019e1aa0` | name lookup using strlen and strncmp over prop paths | C |
| `0x70019e1c08` | subscribes Method_Broadcaster listeners from `+0xdf8` and `+0xe00` | C |
| `0x70019e2074` | destroys two owned members and frees the object | I |
| `0x70019e20d8` | allocates `0x30`-byte clone and copies member fields | I |
| `0x70019e2188` | destroys two owned members and frees the object | I |
| `0x70019e21ec` | clone operator: allocates `0x30`-byte copy with deep-copied members | I |
| `0x70019e2660` | allocates `0x10`-byte pair holding pointer at `+0x5e0` | I |
| `0x70019e26c0` | builds `std::string` from C string into node at `+0xd00` | I |
| `0x70019e2c10` | copies vector of prop records, freeing replaced storage | I |
| `0x70019e3070` | parses JSON key snappedSides into prop configuration | C |
| `0x70019e3610` | parses JSON into prop record then tail `f_70019e48e0` | C |
| `0x70019e3d00` | reads JSON key groupName and builds a prop record | C |
| `0x70019e4164` | frees buffer pointed at by `x0` and returns | I |
| `0x70019e417c` | creates `PropPiece` via `f_7000587110` and forwards | C |
| `0x70019e43b0` | copies 3-float record from `x1` and calls `f_70019e43f4` | I |
| `0x70019e43f4` | stores two-point bounds at `+0xc` and `+0x14` then `f_70019f01f0` | I |
| `0x70019e4470` | resizes vector at `+0x70` reallocating with operator new | I |
| `0x70019e4650` | gathers bounds and calls `f_70019c9a64`, returning flags | I |
| `0x70019e48e0` | grows vector at `+0x88` with memmove then `f_70019e4b10` | I |
| `0x70019e4b10` | indexes 64-byte record array and reserves element space | I |
| `0x70019e4c30` | when list at `+0x70` non-empty calls `f_70019eea88` | I |
| `0x70019e4e90` | builds empty_prop record and calls `f_70019ccce0` | C |
| `0x70019e5080` | iterates `0x350`-stride records calling `f_70019e43f4` | I |
| `0x70019e5190` | iterates `OutfieldWall` list at `+0x540` and formats strings | C |
| `0x70019e5670` | parses prop JSON configuration then tail-calls `f_70019e58c0` | I |
| `0x70019e58c0` | allocates `0xc0`-byte node of 1.0f values linked at `+0x450` | I |
| `0x70019e59cc` | tail-calls `f_70019eb72c` on child at `+0x8` | I |
| `0x70019e59d4` | tail-calls `f_70019eb6c8` on child at `+0x10` | I |
| `0x70019e59f0` | bulk-inserts prop entries at `+0xd08` with new storage | I |
| `0x70019e6468` | walks prop tree removing entries when flag byte `+0x0` set | I |
| `0x70019e6888` | initialises state struct: zeroes `+0x10`..`+0x50`, clears `+0x58` | I |
| `0x70019e68ac` | releases prop node at `+0x28` and its `+0xd0` buffer | I |
| `0x70019e6950` | allocates prop instance storage, defaulting names to empty | C |
| `0x70019e6ff0` | submits prop batches: render state per chunk via `f_70019e7a00` | I |
| `0x70019e7530` | copies prop instances via memcpy into list at `+0xd08` | I |
| `0x70019e78e0` | grows vector at `+0xd0` copying elements and freeing old | I |
| `0x70019e7a00` | issues prop draw calls with `GraphicsContext` render state | I |
| `0x70019e7f50` | indexes 16-byte entries at `+0x628` by `+0x1428` and frees | I |
| `0x70019e8058` | creates Camera and PRC_Main selection objects for rendering | C |
| `0x70019e86f8` | iterates entry table calling `f_70019e7f50`, freeing stale ones | I |
| `0x70019e8860` | checks flag at `+0x1bfc` and updates the prop set | I |
| `0x70019e89d0` | updates transforms for prop list at `+0xd08` via `f_700130d470` | I |
| `0x70019e8f30` | prop update worker: locks mutex and broadcasts condition variable | C |
| `0x70019e9970` | appends element to vector at `+0x18`, reallocating storage | I |
| `0x70019e9a9c` | prop set maintenance dispatching per entry to e8f30, e9e50, e89d0 | I |
| `0x70019e9e50` | registers or updates prop entries with `f_7000568e40` | I |
| `0x70019ea220` | main prop-set update entry: initialises context and syncs instances | I |
| `0x70019ea650` | kicks GPU work, reporting hang in kick when context missing | C |
| `0x70019ea8a0` | kick variant: reports hang in kick then submits the draw | C |
| `0x70019ea9b0` | per-frame prop submission gated on the flag at `+0xea0` | I |
| `0x70019eb120` | returns flag `+0x1420` AND mismatch of `+0x1424` against `+0x814` | I |
| `0x70019eb148` | builds string-keyed prop record and compares with `f_70019ed400` | I |
| `0x70019eb410` | reconciles prop set using `f_70019e8860` and `f_70019e5e10` | I |
| `0x70019eb6c8` | recursively frees list nodes at `+0x0`, `+0x8` and `+0x28` | I |
| `0x70019eb72c` | recursively frees tree nodes when flag `+0x20` is set | I |
| `0x70019eb790` | linear search of linked list for a matching 32-bit key | I |
| `0x70019eb880` | tree insert at degree 2, rebalancing via `f_70019ebbc0` | I |
| `0x70019ebbc0` | tree insert helper recursing into `f_70019eb880` on split | I |
| `0x70019ebeb0` | shifts node entries with memmove, moving keys from `x5` | I |
| `0x70019ec590` | container insert at degree 2 splitting via `f_70019ec8c0` | I |
| `0x70019ec8c0` | recursive insert helper recursing into `f_70019ec590` | I |
| `0x70019ecbc0` | shifts elements with memmove keeping extra key from `x6` | I |
| `0x70019ed254` | recursively frees binary tree nodes then the node itself | I |
| `0x70019ed2a0` | reserves space for `x1` elements allocating with `MemAlign` | I |
| `0x70019ed400` | compares key against node using memcmp and returns match | I |
| `0x70019ed510` | creates copy of key record, comparing bytes with memcmp | I |
| `0x70019ed824` | initialises render cache: sets `+0x8` to 1 and allocates array | I |
| `0x70019edc28` | queries virtual `+0x20` on `+0x1f0`, returns low bit | I |
| `0x70019edcd0` | copies five transform blocks from `x1` to `+0x160`..`+0x198` | I |
| `0x70019edd1c` | computes orientation matrix from angles at `+0x160` and `+0x164` | I |
| `0x70019edee8` | invokes virtual `+0x38` on `+0x1e8` and processes the result | I |
| `0x70019ee2dc` | loads Scoreboard scene and logs a franchise status string | C |
| `0x70019ee494` | virtual query on `+0x1f0` then tail `f_70005c1610` | I |
| `0x70019ee620` | compares identity at `+0x678` then refreshes the prop instance | I |
| `0x70019ee974` | serialises prop transform at `+0xf0` to JSON | C |
| `0x70019eea88` | compares four-word bounds in `x1` with `+0xf0` and `+0x10` | I |
| `0x70019eec90` | sets render state and draws when `+0x90` matches `+0x3b0` | I |
| `0x70019eefc0` | queries virtual `+0x20` on `+0x78`, reads field `+0x178` | I |
| `0x70019ef2b0` | virtual query on `+0x78`, returns float 0.0 | I |
| `0x70019ef3a0` | virtual query on `+0x78`, returns float 24.0 | I |
| `0x70019ef494` | initialises four `0x80`-sized ranges then tail `f_7001271f60` | I |
| `0x70019ef5d0` | rebuilds node archive: virtual `+0xb8`, memmove, `f_70019ef9f0` | I |
| `0x70019ef9f0` | assigns `FluxNodeArchive` from `x1`, releasing the previous | C |
| `0x70019efb20` | tail-calls `f_70019d82a0` on the object at `+0x78` | I |
| `0x70019efb2c` | compares owner pointer then registers a `FluxClassBroker` observer | C |
| `0x70019efd48` | returns dirty bit 4 of `+0xd0` for object at `+0x78` | I |
| `0x70019efdd8` | draws object when `+0x208` is set, binding render state | I |
| `0x70019effd0` | tests bit 11 of word at `+0x5c` and releases node | I |
| `0x70019f00cc` | increments reference count at `+0x200` then calls `f_70019ed824` | I |
| `0x70019f016c` | sorts array with qsort once using integer comparator | C |
| `0x70019f01f0` | validates record magic at `+0x8` and `+0x10` then dispatches | I |
| `0x70019f03c0` | rebuilds vector of records, allocating and freeing storage | I |
| `0x70019f0710` | loops children via virtual `+0x20` on object at `+0x78` | I |
| `0x70019f07b4` | updates prop entries at `+0xd08` through `f_70019ef0b8` | I |
| `0x70019f0da0` | resolves materials and meshes for the loaded prop list | I |
| `0x70019f1510` | formats and parses floats with snprintf and atof | C |
| `0x70019f1b30` | blends fields `+0xf0` and `+0xf8`, writes `+0x28`/`+0x2c` flags | I |
| `0x70019f1d8c` | reads flag bit 1 of `+0xd3` and stores it at `+0xc3c` | I |
| `0x70019f1de0` | loads prop textures under $(`WORLD_PLATFORM`)/stadiums/props/textures | C |
| `0x70019f2204` | allocates `0x24d` record when mode field equals 7 | I |
| `0x70019f2244` | allocates `0x24d` record carrying size 0xd | I |
| `0x70019f2280` | branches on mode index into `+0xb0` array, updates animator | I |
| `0x70019f2350` | reallocates buffer at `+0x18` with operator new[] and memsets | I |
| `0x70019f24f0` | reallocates array at `+0x18`, fills `+0x28` with 1.0f | I |
| `0x70019f2758` | resets child object at `+0xa8` then forwards to `f_70017685e0` | I |
| `0x70019f2af8` | creates prop render node via `f_70019ef494` and `f_70019ed824` | I |
| `0x70019f2fa0` | assigns `FluxNodeArchive` handles, releasing the previous one | C |
| `0x70019f3270` | appends prop instance to vector at `+0xb0`, reallocating | I |
| `0x70019f33e0` | creates prop instance copying its name with strncpy | I |
| `0x70019f3900` | copies `0x100`-byte name with strncpy and builds record | I |
| `0x70019f3b50` | loads named prop: strncpy path, `f_70019f3900`, registers set | I |
| `0x70019f4480` | loads prop variant and attaches it to set at `+0xd08` | I |
| `0x70019f4830` | loads prop variant via `f_70019f3900` and `f_7001a1d0fc` | I |
| `0x70019f4fd0` | parses prop configuration text with atoi and atof | C |
| `0x70019f8890` | lazily initialises static table at `+0x860` under guard | I |
| `0x70019f8990` | lazily initialises static table at `+0x858` with `f_70019fb720` | I |
| `0x70019f8aa0` | loads prop instance by name via `f_70019f3900` and `f_70019f4480` | I |
| `0x70019f8da8` | returns whether list at `+0x80` holds at least 31 entries | I |
| `0x70019f8dc0` | serialises prop instance to XML with name, locator and layer | C |
| `0x70019fa2b0` | resolves object at `+0xd0` and returns a field by flag | I |
| `0x70019fa400` | inserts string key into map, allocating node after strlen | I |
| `0x70019fa5e0` | binary search tree lookup by 32-bit key at node field `+0x1c` | I |
| `0x70019fa630` | builds string key node and inserts it into the map | I |
| `0x70019fa714` | creates instance entry with string key then `f_70019ef494` | I |
| `0x70019fabd0` | rebuilds record vector at `+0x20` with memmove and reallocation | I |
| `0x70019fae10` | releases list elements when bit 3 of `+0x70` is set | I |
| `0x70019faf0c` | tail-calls `f_70019d82a0` on the object at `+0x78` | I |
| `0x70019faf14` | tests bits 5 and 7 of `+0xd3` then dispatches virtual | I |
| `0x70019fb0dc` | when count at `+0x118` is at least 1 rebuilds list at `+0x128` | I |
| `0x70019fb1a0` | stub that returns immediately; trailing traps unreachable | H |
| `0x70019fb1b0` | frees nodes of list at `+0xd08`, calls `f_70019d8510` | I |
| `0x70019fb430` | scans list at `+0xd08` comparing doubles, calls `f_70019d87a0` | I |
| `0x70019fb600` | iterator step descends `+0x8` child chain, climbs via `+0x10` parent | I |
| `0x70019fb678` | registers class labels `0x14d` and `0x14e` via `f_70005e6830` | I |
| `0x70019fb720` | constructs vector: zeroes `+0x0`/`+0x10`, allocates 8-byte elements | I |
| `0x70019fb7f8` | loads handle from `+0x8` and tail-calls `f_7001273640` | I |
| `0x70019fb800` | computes float ratio of (6 - `x1`) divided by 6.0 or -2.5 | I |
| `0x70019fb880` | guarded by byte `+0x1`, rebuilds contents with memmove and `f_70019e1a68` | I |
| `0x70019fbbb0` | guarded by byte `+0x1`, allocates and rebuilds via `f_7001a40f84` | I |
| `0x70019fc040` | constructs vector of 16-byte elements, calls `f_70019fed20` | I |
| `0x70019fc118` | loads member `+0x8` and tail-calls `f_70019feee8` | I |
| `0x70019fc174` | dispatches one event to five Method_Broadcaster handlers | C |
| `0x70019fcf04` | clone: allocates `0x50` bytes, copy-constructs from source `+0x40` | I |
| `0x70019fd0c4` | swap helper exchanging `+0x20` member between objects via virtual calls | I |
| `0x70019fd208` | allocates `0x10` bytes holding class-label object at `0x70022576b8` | I |
| `0x70019fd25c` | destructor: sets vptr from static table, destroys `+0x10` members | I |
| `0x70019fd2c0` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x70019fd370` | destructor: resets vptr, destroys `+0x10` members, tail `f_7000607480` | I |
| `0x70019fd3d4` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x70019fd484` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x70019fd4e8` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x70019fd598` | destructor: resets vptr, destroys `+0x10` members, tail `f_700064ee60` | I |
| `0x70019fd5fc` | clone: allocates `0x30` bytes and copies the `+0x20` member pair | I |
| `0x70019fda80` | reserves vector of 16-byte elements by reallocating and moving | I |
| `0x70019fdc88` | grows vector of 32-byte elements with memcpy and memmove | I |
| `0x70019fddd0` | allocates `0x40`-byte set node, zeroes key, memcmp compare | I |
| `0x70019fdf00` | hashes key pointer and reduces it modulo capacity at `+0x8` | I |
| `0x70019fe040` | allocates `0x40`-byte node and moves key in, memcmp compare | I |
| `0x70019fe180` | finds map entry for byte key using memcmp, null on miss | I |
| `0x70019fe3c0` | finds map entry for key via memcmp, returns null | I |
| `0x70019fe5b0` | looks up entry keyed by (bool,u64) pair with memcmp | I |
| `0x70019fe6c0` | allocates node and inserts entry keyed by (bool,u64) | I |
| `0x70019fe840` | looks up entry keyed by (bool,u64) pair with memcmp | I |
| `0x70019fe950` | searches map by key with memcmp, returns null on miss | I |
| `0x70019feb50` | finds tree insertion point comparing `+0x20` keys | I |
| `0x70019fed20` | finds tree insertion point comparing `+0x20` keys | I |
| `0x70019feee8` | recursively destroys left and right subtree nodes then frees | I |
| `0x70019ff2c8` | large engine update reading `+0x188` object and `+0xb8` count | I |

</details>
<details>
<summary><code>0x7001a00000</code> to <code>0x7001a3ffff</code> · 328 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001a00a90` | registers class labels `0x2da` and `0x29c` | I |
| `0x7001a00ae0` | handles message ids 8 and 7, decrements counter at `+0x150` | I |
| `0x7001a00b90` | on label `0x29c` stores value at `+0x3f0` and byte `+0x3f8` | I |
| `0x7001a00edc` | resets fields `+0x1b0`/`+0x1c0`/`+0x118` and stores flags at `+0xd0` | I |
| `0x7001a00f48` | deleting destructor: calls `f_7001a00f44` then frees | I |
| `0x7001a01470` | virtual step runs only when state at `+0x10` equals 2 | I |
| `0x7001a01738` | clears `+0xc8` then queries handle `+0x18` with path `+0x110` | I |
| `0x7001a01a28` | releases handle at `+0x18` and clears bits 1-2 of `+0xd0` | I |
| `0x7001a01a6c` | virtual load: checks count at `+0x20` then calls `f_7001a01738` | I |
| `0x7001a01d20` | virtual render setup reading graphics context at `+0xd90` | I |
| `0x7001a02228` | initializes broker: clears `+0x40`, `+0x28`, calls `f_7001a16f00` | I |
| `0x7001a02280` | releases `+0x68` and decrements reference count at `+0x58` | I |
| `0x7001a02430` | walks list at `+0xd10` freeing nodes, reads `+0x80` | I |
| `0x7001a02680` | walks list at `+0xd10`, reads `+0x80`, tail `f_70005c1610` | I |
| `0x7001a02904` | constructor zeroes `+0x18`, builds `+0x20`, calls `f_7001a17100` | I |
| `0x7001a02940` | releases `+0x18` member, checks byte `+0xc`, frees buffers | I |
| `0x7001a02c40` | builds flare object via `FlareNSW` path helper `f_70011e9ec4` | C |
| `0x7001a02cd0` | resets equal `+0x410` and `+0x418` pointers, releases vector | I |
| `0x7001a02e00` | type-checks `+0x10` against global then builds lookup key record | I |
| `0x7001a02ec8` | rebuilds light rig from data at `+0x4a8` via `f_70011a6688` | C |
| `0x7001a02fb0` | constructor zeroing `+0x10`, `+0x68`, `+0x74` and calling `f_7001a17480` | I |
| `0x7001a03010` | tears down object at `+0x28`, checks byte `+0x80` | I |
| `0x7001a031f4` | destructor: releases member at `+0x9b0`, calls `f_7000612e10` | I |
| `0x7001a032d4` | stub that returns immediately; trailing traps unreachable | H |
| `0x7001a032e0` | allocates atlas node and logs the Allocate format line | C |
| `0x7001a03f30` | clears environment changer at `+0x0` via `f_7001a50ff0` | C |
| `0x7001a04060` | tears down baker child list at `+0x0`, calls `f_7001a04390` | I |
| `0x7001a04390` | deep teardown of prop-baker object, calls `f_7001a02cd0` | I |
| `0x7001a056e8` | constructs members at `+0xa0` and `+0xb8`, calls `f_7001a16df0` | I |
| `0x7001a05740` | destructor: sets `+0x0` from `+0x18` then tail-calls `f_7001a04060` | I |
| `0x7001a05a14` | tears down list at `+0x10` via `f_7001a194a0` and `f_7001a04390` | I |
| `0x7001a05be8` | deleting destructor: calls `f_7001a05740` then frees | I |
| `0x7001a05c0c` | builds a string with vsnprintf and stores it | I |
| `0x7001a05f18` | destructor: releases member at `+0x1d0` via `f_7000611d70` | I |
| `0x7001a05fe4` | teardown walk of `+0x10` object, ends in `f_7001223838` | I |
| `0x7001a06c50` | builds instance list: allocates nodes and calls `f_7001a032e0` | I |
| `0x7001a06f34` | ray-trace rig setup: calls `f_700131c170` then walks list `+0x0` | C |
| `0x7001a070f8` | frees tree children at `+0x38` and `+0x20` via `f_7001a153ec` | I |
| `0x7001a07c9c` | picks subobject at `+0xd0` or `+0x4c0`, looks up `+0xa0` | I |
| `0x7001a07cf0` | searches name list at `+0xa8` with strcmp | I |
| `0x7001a07d90` | schedules bake: stores callback at `+0x20`, calls `f_7001a07de0` | C |
| `0x7001a0844c` | teardown loop over `+0x10` object using `f_700060163c` | I |
| `0x7001a085c0` | bake pass driver: calls `f_7001a06f34` then frees via `f_7001a153ec` | I |
| `0x7001a08818` | copies a C string into aligned storage using strlen and memmove | I |
| `0x7001a08a04` | teardown loop over `+0x10` object using `f_700060163c` | I |
| `0x7001a08b78` | destroys `+0x0` object, calls `f_7001a03f30` and `f_700060163c` | I |
| `0x7001a08cf0` | tree search by 32-bit key at `+0x20` | I |
| `0x7001a0a0a8` | looks up `+0xb0` entry, bakes then calls save `f_7001a09108` | C |
| `0x7001a0a190` | prop-baker pass reading child at `+0x0` then calling `f_7001a06f34` | I |
| `0x7001a0a5c8` | allocates a `0x60`-byte render object, clears `+0x24` and `+0x30` | I |
| `0x7001a0a610` | computes powf falloff curve with clamp near 0.003125 | I |
| `0x7001a0ab10` | builds a `DepNodeForPropBaker`, allocating and calling `f_7001a02c40` | C |
| `0x7001a0b060` | destructor: sets `+0x0` from `+0xc8` then calls `f_7001a04060` | I |
| `0x7001a0b24c` | tears down `+0x10` list then calls `f_7001a04390` and `f_7001a46ebc` | I |
| `0x7001a0b42c` | deleting destructor: calls `f_7001a0b060` then frees | I |
| `0x7001a0b450` | huge prop-baker teardown ending in `f_7001223838` and `f_7001a17d78` | I |
| `0x7001a0c490` | clears `+0x0` then compares it with global `+0x48` field | I |
| `0x7001a0c534` | tests bit 11 of `+0x5c` field, returns pointer or null | I |
| `0x7001a0c5d0` | releases two pointers, calls `LightRig` helper `f_70011e28b0` | C |
| `0x7001a0c700` | teardown calling `f_7001a0bb60` then `f_7001a0b24c` | I |
| `0x7001a0c8c4` | teardown loop over `+0x10` object calling `f_7001a0bb60` | I |
| `0x7001a0ca60` | large atlas teardown, calls allocator `f_7001a0cdb0` | I |
| `0x7001a0f120` | frees array at `+0x28` after calling `f_7001a0f220` | I |
| `0x7001a0f220` | releases buffer at `+0x28`, tests flag mask `0x1ff` | I |
| `0x7001a0f3ac` | dispatches to three Method_Broadcaster handlers, table at `+0x188` | C |
| `0x7001a0fad8` | allocates `0x10` bytes holding class-label pointer at `+0x188` | I |
| `0x7001a0fb14` | virtual factory: kind 0 allocates `0x88` bytes via `f_7001a02228` | I |
| `0x7001a0fb84` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006071b0` | I |
| `0x7001a0fbe8` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a0fc98` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006072d0` | I |
| `0x7001a0fcfc` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a0fdac` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a0fe10` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a1027c` | attaches handlers from `+0xfa0` and `+0xfa8` | I |
| `0x7001a106e4` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a10748` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a107f8` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061cd50` | I |
| `0x7001a1085c` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a10ccc` | registers three handlers read from `+0xfd0` and `+0xfc8` | I |
| `0x7001a11364` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a113c8` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a11478` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061cd50` | I |
| `0x7001a114dc` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a1158c` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006104f0` | I |
| `0x7001a115f0` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a11a5c` | registers handlers read from `+0xff0` and `+0xff8` | I |
| `0x7001a12104` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a12168` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a12218` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061cd50` | I |
| `0x7001a1227c` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a1232c` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006104f0` | I |
| `0x7001a12390` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a12bc0` | destroys container: calls `f_7001a12cf0` then frees buffer `+0x28` | I |
| `0x7001a12cf0` | recursively frees map buckets at `+0x28` using sentinel `0xc0c1` | I |
| `0x7001a14288` | allocates `0x10` bytes holding class-label pointer at `+0x5a0` | I |
| `0x7001a14330` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a14394` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a14444` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061cd50` | I |
| `0x7001a144a8` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a14558` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006075a0` | I |
| `0x7001a145bc` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a1466c` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006071b0` | I |
| `0x7001a146d0` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a14780` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006072d0` | I |
| `0x7001a147e4` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a14894` | destructor: resets vptr, destroys `+0x10` members, tail `f_7000607630` | I |
| `0x7001a148f8` | clone: allocates `0x30` bytes, ends in tail `f_700131c200` | I |
| `0x7001a14ae8` | clone: allocates `0x50` bytes, copy-constructs from source `+0x40` | I |
| `0x7001a14ca8` | swap helper exchanging `+0x20` member between objects then frees | I |
| `0x7001a14dec` | allocates `0x10` bytes holding class-label pointer at `+0x770` | I |
| `0x7001a14f20` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006104f0` | I |
| `0x7001a14f84` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a153ec` | recursively frees tree nodes; frees node when `+0x20` bit0 set | I |
| `0x7001a1543c` | dispatches to five Method_Broadcaster handlers, table at `+0x838` | C |
| `0x7001a16318` | allocates `0x10` bytes holding class-label pointer at `+0x838` | I |
| `0x7001a163c0` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061ccc0` | I |
| `0x7001a16424` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a164d4` | destructor: resets vptr, destroys `+0x10` members, tail `f_700061cd50` | I |
| `0x7001a16538` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a165e8` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006071b0` | I |
| `0x7001a1664c` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a166fc` | destructor: resets vptr, destroys `+0x10` members, tail `f_70005ded00` | I |
| `0x7001a16760` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a16810` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006072d0` | I |
| `0x7001a16874` | clone: allocates `0x30` bytes, copies members `+0x8`/`+0x10`/`+0x18` | I |
| `0x7001a16924` | destructor: resets vptr, destroys `+0x10` members, tail `f_70006104f0` | I |
| `0x7001a16988` | clone: allocates `0x30` bytes, copies members then calls `f_7000012630` | I |
| `0x7001a16df0` | looks up map node by name with strcmp, allocates new | I |
| `0x7001a170b8` | recursively frees tree nodes and their `+0x20` string | I |
| `0x7001a17638` | recursively frees tree nodes with `f_70005b19d0` | I |
| `0x7001a17a1c` | recursively frees tree nodes with `f_70005b19d0` | I |
| `0x7001a17a5c` | recursively frees tree nodes with `f_70005b19d0` | I |
| `0x7001a17aa0` | inserts a range into tree at `+0x8`, allocating nodes | I |
| `0x7001a17bb0` | tree insertion helper comparing 32-bit keys at `+0x20` | I |
| `0x7001a189d0` | allocates `0x20`-byte node storing two 32-bit keys | I |
| `0x7001a18a20` | allocates map node for 32-bit key, frees replaced node | I |
| `0x7001a18c20` | frees a chain of nodes linked at `+0x10` | I |
| `0x7001a18c64` | clears fields `+0x8` through `+0x68` of the object | I |
| `0x7001a18c90` | frees the array between `+0x40` and `+0x48` | I |
| `0x7001a18d00` | initializes object with 64-bit constant, calls `f_7000559cd0` | I |
| `0x7001a18db0` | walks hash table at `+0x38` using five `f_70019f` helpers | I |
| `0x7001a18ff0` | builds hash table at `+0x38`, allocating buckets | I |
| `0x7001a191d0` | iterates table at `+0x38`, returns next bucket | I |
| `0x7001a19324` | zeroes fields `+0x0`, `+0x8` and `+0x18` | I |
| `0x7001a19340` | frees container: calls `f_7001a193b0` then `f_7001a18c90` | I |
| `0x7001a193b0` | clears flag `+0x1a` over `0x78`-stride array, calls `f_7001a18c90` | I |
| `0x7001a194a0` | iterates `0x78`-stride array reading flags `+0x1a` and `+0x1b` | I |
| `0x7001a19510` | tests flags `+0x19`/`+0x1b` then calls `f_70005bf9c4` | I |
| `0x7001a19590` | looks up two 32-bit keys in table at `+0x38` | I |
| `0x7001a19610` | atlas packer: huge routine calling `f_7001a193b0` and `f_70011cdb50` | C |
| `0x7001a1b650` | reserves vector of 8-byte elements via `f_700055b040` | I |
| `0x7001a1b730` | inserts key pair into hash map, allocating nodes | I |
| `0x7001a1c040` | iterates entries while flag `+0x1a` set, calls `f_7001a18ff0` | I |
| `0x7001a1c0d0` | copies hash table calling `f_700058e2ac` and `f_70019f1510` | I |
| `0x7001a1c280` | iterates all entries calling `f_7001a18db0`, sets flag `+0x1a` | I |
| `0x7001a1c2d0` | computes log2f of table size to pick bucket count | I |
| `0x7001a1c3a0` | copies a vector range with operator new and `f_7001a1c380` | I |
| `0x7001a1c4e0` | copy-constructs node from `+0x0` and `+0x18` fields | I |
| `0x7001a1c5f0` | recursively frees node children then calls `f_700055b040` | I |
| `0x7001a1c660` | deep-copies hash table, allocating nodes via `f_7001a1c4e0` | I |
| `0x7001a1c7c8` | copy-constructs node and calls `f_7001a1c8d8` | I |
| `0x7001a1c8ec` | vector insert helper: computes element count then tail-calls `f_7001a1ca60` | I |
| `0x7001a1ca60` | grows a container: allocates via `MemAlign`, fills `0xee`, tail-calls `f_7001a1cbec` | I |
| `0x7001a1cbec` | copies element fields from `x2` into `x1` then tail-calls `f_7001a1ccfc` | I |
| `0x7001a1cd10` | copies element fields then advances `x0` by `0x4c0`, tail-calls `f_7001a1ce20` | I |
| `0x7001a1ce40` | reallocates element storage: frees old, allocates new, tail-calls `f_7001a1d0fc` | I |
| `0x7001a1d0fc` | zeroes the `0xd90-0xe60` field block and stores a pointer at `+0xe60` | I |
| `0x7001a1d1f0` | sub-object destructor: destroys `+0xde0` and `+0xda0`, tail-calls base `f_70019ddb24` | I |
| `0x7001a1d230` | deleting destructor: calls `f_7001a1d1f0` then frees the object | I |
| `0x7001a1d290` | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocates | I |
| `0x7001a1df10` | rebuilds the `+0xd08` string list with new[] and `f_7001a1e880` | I |
| `0x7001a1e210` | copies the `+0xd08` list with memcpy and `f_70019e6600` | I |
| `0x7001a1ee10` | vector insert helper: size/16 count then tail-calls `f_7001a1eef8` | I |
| `0x7001a1ef10` | looks up a name in the `+0x8e8` table using strcasecmp | I |
| `0x7001a1ef80` | builds a concatenated name from the `+0x240` list with strncat | I |
| `0x7001a1f090` | render-state helper: reads `+0x208`, returns sub-object at `+0xab8` | I |
| `0x7001a1f430` | allocates a `0x98`-byte smdNode and constructs it | C |
| `0x7001a1f930` | allocates a `0x100`-byte object and calls `f_7001a20100` | I |
| `0x7001a1f974` | destructor: restores vtable, frees the `+0x20` buffer | I |
| `0x7001a1f998` | deleting destructor: calls `f_7001a1f974` then frees the object | I |
| `0x7001a1f9c0` | computes a float from `+0x2c`/`+0x38`/`+0x44` and compares it | I |
| `0x7001a1fb00` | float helper: reads `+0x44`, calls `f_70013ed028`, writes a clamped value | I |
| `0x7001a1fcb0` | walks the linked list at `+0x80`/`+0x88` looking for a node | I |
| `0x7001a1fd20` | searches the node list for an entry whose `+0x94` id matches | I |
| `0x7001a1fe90` | compares three strings at `+0x260`..`+0x278` and returns the match | I |
| `0x7001a20050` | sets a flag bit in `+0x94` from a name lookup result | I |
| `0x7001a20100` | initialises the object: zeroes fields, size `0x200`, tail-calls `f_7001a20180` | I |
| `0x7001a20180` | rebuilds smdNode children from `+0xd0` and frees the old ones | I |
| `0x7001a206b0` | deleting destructor: calls `f_7001a20440` then frees the object | I |
| `0x7001a206e0` | adds an smdNode child to the list at `+0xd8` | C |
| `0x7001a20840` | adds an smdNode built from `x1`'s `+0x10`/`+0x20` fields | I |
| `0x7001a209b0` | finds a node under `+0xd8` and stores it at `x20` | I |
| `0x7001a20a30` | calls `f_7001a1fb00` on `+0xd8` and tests result vs 6 | I |
| `0x7001a20af4` | computes a sample from `+0xd8` using a 3-entry index array | I |
| `0x7001a20ba0` | looks up a node under `+0xd8` then iterates matching `+0xc80` entries | I |
| `0x7001a21178` | debug dump of scene near planes, iterating `+0xc80`/`+0xc88` lists | C |
| `0x7001a21bd8` | guarded dispatch: if `x1+0x38` is set, tail-calls `f_7001a21bec` | I |
| `0x7001a21bec` | copies a path into `+0x38` and rebuilds the node via `f_7001a20180` | I |
| `0x7001a21d40` | looks up a named child of `+0xd8` with strcasecmp | I |
| `0x7001a21df0` | copies the child list at `+0xd8` into a new vector | I |
| `0x7001a21f50` | forwards to `f_7001243580` on sub-object `+0xf0`, returns 0 | I |
| `0x7001a21f6c` | returns 0 and decrements a counter at `+0xb80` plus 8 | I |
| `0x7001a2212c` | destructor stub: installs vtable from `+0x280`/`+0x290` then frees | I |
| `0x7001a22154` | allocates a `0x20`-byte object copying fields from `x19` | I |
| `0x7001a221e8` | writes the vtable pair from `+0x288`/`+0x290` into an object | I |
| `0x7001a22210` | reallocates the `+0x18` array with new[] and memsets it | I |
| `0x7001a228e0` | updates a scene object: stores `+0xb0`, tests `+0x6c` and `+0xb80` | I |
| `0x7001a22cf8` | sets the `+0x6c` flag and clears `+0x70` and `+0x80` | I |
| `0x7001a22d18` | resets fields `+0x18`..`+0x98` after calling `f_70014783d8` | I |
| `0x7001a22da0` | destructor: vtable from `+0x318`, frees, tail-calls `f_7001478584` | I |
| `0x7001a22eb4` | clears `+0x70`/`+0x80` and sets `+0x6c` when code is not 7 | I |
| `0x7001a22ee4` | sets the flag at `+0x2e8` and clears the `+0xb80` bool | I |
| `0x7001a22f08` | deleting destructor: calls `f_7001a22da0` then frees the object | I |
| `0x7001a237d0` | builds a flag texture name and tests it with strstr | C |
| `0x7001a23954` | registers a delegate from `+0x180` then tail-calls `f_700147a2f0` | I |
| `0x7001a23b2c` | deleting destructor restoring vtable from `+0x338` then freeing | I |
| `0x7001a247cc` | sets the `+0x370` flag and clamps the counter at `+0xc48` | I |
| `0x7001a251d8` | dispatch: on arg 1 runs clockanalog setup `f_7001a27140` then `f_7001a27f98` | C |
| `0x7001a2520c` | frees the `+0x8` buffer and clears the pointer pair | I |
| `0x7001a25244` | frees the `+0x8` buffer and clears the pointer pair | I |
| `0x7001a2527c` | frees the `+0x8` buffer and clears the pointer pair | I |
| `0x7001a252b4` | initialises a `0x360`-byte structure, writing `x8` across `+0x0`..`+0x110` | I |
| `0x7001a25310` | loads named config from `+0x6b0` and resets `+0x360` | I |
| `0x7001a25500` | state machine step on `+0x360` gated by two flag arguments | I |
| `0x7001a25678` | updates the counters at `+0x390`/`+0x388` from `+0x380`/`+0x3a8` | I |
| `0x7001a25770` | gates a call on the `+0x490` bool and `+0x6a0` equal 1 | I |
| `0x7001a25854` | constructor: sets vtable from `+0x448` and calls `f_7001a252b4` | I |
| `0x7001a25d50` | deleting destructor: calls `f_7001a25970` then frees the object | I |
| `0x7001a26390` | renders a UI element by name via `f_7001a2a134` | I |
| `0x7001a26600` | UI render pass building output from `+0x10` and drawing | I |
| `0x7001a26b7c` | UI draw helper using minus 1.0f when the `+0x461` flag is set | I |
| `0x7001a26c50` | lazily allocates the sub-object at `+0xec8` via `f_70019c644c` | I |
| `0x7001a274c0` | builds a `SCOREBOARD` path and allocates a `0x238`-byte object | C |
| `0x7001a27f98` | registers the object under `+0x180` and returns 0 | I |
| `0x7001a28208` | clears a `0x204`-byte buffer and sets handles at `+0x2c0`/`+0x420` | I |
| `0x7001a29a58` | deleting destructor: calls sizzle cleanup `f_7001a282f4` then frees | C |
| `0x7001a2a060` | vtable slot 5: tests `+0x10` via `f_70008a0140` and frees | I |
| `0x7001a2a134` | UI update reading `+0x728` and the `+0x28`/`+0x30` children | I |
| `0x7001a2a2c8` | parses an argument with atoi and applies it to the UI | I |
| `0x7001a2a4b0` | resizes a buffer when the count at `+0x0` changes | I |
| `0x7001a2a600` | constructor: installs vtable and zeroes `+0x30` through `+0x40` | I |
| `0x7001a2a650` | iterates the `+0x40` entries comparing names with strcmp | I |
| `0x7001a2aa00` | rebuilds a `0x18c`-entry name table using strcpy and memset | I |
| `0x7001a2b63c` | deleting destructor restoring vtable from `+0x338` then freeing | I |
| `0x7001a2be80` | computes an orbit with cosf gated by the `+0x358` flag | I |
| `0x7001a2c1e4` | on arg 1 builds the `+0xd08` list via `f_7001a2c4f0` | I |
| `0x7001a2c3cc` | constructor: installs vtable from `+0x520`, zeroes `+0x18`..`+0x6e` | I |
| `0x7001a2c434` | destructor: vtable from `+0x520`, reports `0x245`, tail-calls `f_7001478584` | I |
| `0x7001a2c4a4` | sets the flag at `+0x510` and clears the `+0x358` bool | I |
| `0x7001a2c4c8` | deleting destructor: calls `f_7001a2c434` then frees the object | I |
| `0x7001a2c4f0` | builds the `+0xd08` string list, filtering candidates with strstr | I |
| `0x7001a2c918` | registers under the `+0x180` delegate map, returns sub-object `+0x340` | I |
| `0x7001a2cad8` | deleting destructor restoring vtable from `+0x338` then freeing | I |
| `0x7001a2d0c0` | releases the `+0x150`..`+0x160` sub-objects of the `OfficeWindows1` scene | C |
| `0x7001a2dc2c` | writes a 16-byte header with `0x9c40` and `0xc2f1` at `x0` | I |
| `0x7001a2dfa0` | destructor: restores vtable from `+0x580` and frees children | I |
| `0x7001a2e38c` | deleting destructor: calls `f_7001a2dfa0` then frees the object | I |
| `0x7001a2e784` | returns the `+0x7708` or `+0x7710` sub-object selected by a bool | I |
| `0x7001a2e850` | loads a practice-field scene: builds env path, calls `f_7001a39910` | C |
| `0x7001a2ebfc` | dispatches on `+0xbc` value 3, 2 or 1 to load env geometry | I |
| `0x7001a309b4` | rebuilds the `+0xef8` selection, freeing old `+0xed0` data | I |
| `0x7001a30d10` | frees the `+0xd10` entry list through `f_7001a3cfc0` | I |
| `0x7001a30e70` | large slot-10 update rebuilding `+0xd08` and `+0xd10` entries | I |
| `0x7001a31674` | frees the `+0xd08` tree via recursive `f_7001a3cef0` | I |
| `0x7001a317f0` | gathers `+0xdc8`/`+0xd18` lighting objects then tail-calls `f_7001a357a8` | I |
| `0x7001a31c70` | resolves the `LightRig` at `+0x7740` and caches it at `+0x7730` | C |
| `0x7001a32090` | allocates and fills a vector from the `+0x6b0` state | I |
| `0x7001a32930` | compares the current `+0x7b8` name with strcmp and updates | I |
| `0x7001a32b70` | walks the `+0xd08` material list, freeing via `f_7001a3d2c0` | I |
| `0x7001a32f40` | scene populator branching on arg not `0x10`, calls `f_70012d8510` | I |
| `0x7001a337a0` | rebuilds the `+0xd08` hash map via `f_7001a3d3c0` | I |
| `0x7001a341cc` | builds `+0xd08` entries and checks the `+0x1000` pointer | I |
| `0x7001a357a8` | allocates a light-rig entry and calls `f_7001a35fc8` | I |
| `0x7001a35a38` | returns whether `+0x7d0` matches, then reads `+0x75f8` | I |
| `0x7001a35c70` | loads model dependencies with tag `0x10001` into `+0xc0` | I |
| `0x7001a35eb0` | loads a texture set with tag `0x20002` and copies a name | I |
| `0x7001a35fc8` | initialises three light sub-objects at `+0x0`, `+0x4`, `+0x5` | I |
| `0x7001a3600c` | virtual dispatch on `+0x40` and allocates light proxy objects | I |
| `0x7001a36394` | loads the default scene with tag `0x10000`, calls `f_7001a4e15c` | I |
| `0x7001a366b4` | loads props and logs elapsed time with `f_70019f62c0` | C |
| `0x7001a38714` | maps a ratio to 0-255: divide then add 0.5f | I |
| `0x7001a38784` | same 0-255 colour mapping on the `+0x7750` buffer | I |
| `0x7001a38834` | memcpy into the `+0x7750` buffer clamped to its `+0x7758` size | I |
| `0x7001a38858` | sets the byte flag at `+0x7720` object `+0x13` | I |
| `0x7001a3886c` | calls virtual method at `+0x70` then sets state `+0xbc`=1 | I |
| `0x7001a39850` | looks up a render object via `+0xe08` and calls `f_70019d75e0` | I |
| `0x7001a398b0` | forwards `+0xe08`/`+0xf30` objects and `+0xc8` to `f_70019f3b50` | I |
| `0x7001a39910` | sets up a scene: loads props and textures for `+0xd08` | I |
| `0x7001a39ddc` | tests a condition with `f_700074554c` then calls `f_70019559ec` | I |
| `0x7001a39e40` | very large scene build using `f_70011d9d70` and the Null texture | C |
| `0x7001a3ab50` | expands the `+0xd10` list into a new array | I |
| `0x7001a3aeb8` | slot-15 hook running `f_7001a3af30` when the `+0x400` bool is set | I |
| `0x7001a3af30` | on state `+0xbc` equal 4 rebuilds geometry via `f_7001a32090` | I |
| `0x7001a3b35c` | checks `+0x71` bit 5 then calls `f_7001934428` | I |
| `0x7001a3b4c0` | copies lighting data from `+0xdc8`/`+0xd18` into new objects | I |
| `0x7001a3b9f0` | line primitive: begin, draw and end via `f_700057ca24`/cc00/ca48 | I |
| `0x7001a3baf0` | draws a named line primitive filtered with strncmp | I |
| `0x7001a3bc00` | creates a named instance and tail-calls `f_7001a337a0` | C |
| `0x7001a3be10` | creates a Light object and registers it | C |
| `0x7001a3c1ec` | checks `+0x71` bit 7 then queries the `+0x1010` object | I |
| `0x7001a3c278` | writes flag `+0x5d3` and returns whether it changed | I |
| `0x7001a3c2f0` | invokes `f_7001a3c370` with a Method_Broadcaster tag | C |
| `0x7001a3c7b8` | allocates a `0x50`-byte child of `+0x40` and registers it | I |
| `0x7001a3c978` | compares two nodes' `+0x20` keys and frees the loser | I |
| `0x7001a3cabc` | allocates a `0x10`-byte wrapper holding the `+0xee0` vtable | I |
| `0x7001a3cb24` | lazy singleton: guard once then returns the `+0x748` object | I |
| `0x7001a3cbb4` | guarded init then calls `f_700054a348` on the `+0xa8` member | I |
| `0x7001a3cef0` | recursively frees the tree at `+0x0`, `+0x8` and `+0x28` | I |
| `0x7001a3cfc0` | frees the `+0xd10` entry list and its `+0x10` nodes | I |
| `0x7001a3d134` | frees the `+0xd10` entry list and its `+0x10` nodes | I |
| `0x7001a3d2c0` | walks the `+0x8` chain, unregistering and freeing nodes | I |
| `0x7001a3d3c0` | hash table rehash using `std::__1::__next_prime` | C |
| `0x7001a3d770` | allocates the hash bucket array, throwing bad_array_new_length | C |
| `0x7001a3d9d0` | inserts a keyed hash node, comparing keys with strcmp | I |
| `0x7001a3daf0` | grows a 16-byte-entry hash table by one slot | I |
| `0x7001a3dc40` | looks up a key by its 64-bit hash in the table | I |
| `0x7001a3dd80` | hash insert: mixes the key and marks the node occupied | I |
| `0x7001a3ded4` | updates a scene node when the `+0x5e` flag is set | I |
| `0x7001a3e0d0` | gets the thread-local slot for the `+0x6400` sub-object | I |
| `0x7001a3e210` | destroys the sub-object array ending at `+0x6280` | I |
| `0x7001a3e310` | tests the `+0x5c`/`+0x5e` visibility bits then updates | I |
| `0x7001a3eef0` | loads the `MasterPropsJIT` JSON into the property map | C |
| `0x7001a3f0a0` | looks up a property by name and allocates a value object | I |
| `0x7001a3f180` | resolves the named CRAS audio asset and binds it | C |
| `0x7001a3f670` | builds a `std::string` via memmove and a length check | C |
| `0x7001a3f7c4` | resolves a set by name and logs it being made visible | C |
| `0x7001a3fa58` | loads CRAS audio for the `+0xd08` set via `f_7001a3fd64` | I |
| `0x7001a3fd64` | loads a CRAS sound bank and returns its handle | I |

</details>
<details>
<summary><code>0x7001a40000</code> to <code>0x7001a7ffff</code> · 397 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001a40030` | reads a float property at `+0x20`, defaulting to 1.0f | I |
| `0x7001a40078` | rebuilds the `+0x448` object graph with `f_70019c644c` | I |
| `0x7001a40210` | lookup helper comparing against the `+0x68` table, returns bit 7 | I |
| `0x7001a402b0` | resolves an entry from `+0x7e8`/`+0x5f8` and returns a flag | I |
| `0x7001a4046c` | maps a type code to a flag using the `+0x68` table | I |
| `0x7001a40510` | returns the `+0x7e8` object unless its `+0x70` bit is set | I |
| `0x7001a407a8` | returns the `+0x7e8` object when the mode is 6 | I |
| `0x7001a408fc` | handles state `0xd9` kicking a set, logging hang in kick | C |
| `0x7001a40c50` | debug set toggle: makes the named set visible or not | C |
| `0x7001a40d80` | hides the named debug set when `+0xbc` is 4 | C |
| `0x7001a40e50` | virtual call slot `+0x68` on the object from `+0x180` | I |
| `0x7001a40ea0` | loads a set and yields the thread while waiting | C |
| `0x7001a40f84` | returns 0 | I |
| `0x7001a40f8c` | lazy global init at `+0xa38` then loads the main set | I |
| `0x7001a41468` | loads the set at `+0x7d8` unless `+0x70`/`+0x77f0` flags set | I |
| `0x7001a415b0` | resolves a descriptor from `+0xc58`/`+0xc60` and calls `f_70019c4890` | I |
| `0x7001a416e8` | large draw routine: sets graphics state, submits via `f_70012a4bf0` | I |
| `0x7001a41dd8` | large render pass: batches instances then calls `f_7001a416e8` | I |
| `0x7001a4265c` | sets up `GraphicsContext` and tail-calls `f_7001a416e8` with `0x1760` | I |
| `0x7001a426c4` | per-pass setup calling `f_7001a41dd8` with the `+0xdc8` state | I |
| `0x7001a42940` | rebuilds the scene and marks the set visible | C |
| `0x7001a42dd0` | selects the active set among `0x7780`-byte entries at `+0x7e8` | I |
| `0x7001a42f10` | reads the thread-local `0x1760` graphics slot, calls `f_70019fb1a0` | I |
| `0x7001a42fa8` | returns 0 | I |
| `0x7001a42fb0` | returns 0 | I |
| `0x7001a42fb8` | returns 0 | I |
| `0x7001a42fc0` | returns 0 | I |
| `0x7001a431b0` | iterates the `+0x888` hash map and returns its count | I |
| `0x7001a43840` | case-insensitive key lookup in the `+0xd98` property map | I |
| `0x7001a43f50` | hash map rehash using `std::__1::__next_prime` | C |
| `0x7001a44610` | slot-981 helper returning a thread-local `0x18`-sized value | I |
| `0x7001a44690` | destructor freeing the `+0x30` array and the node itself | I |
| `0x7001a447c8` | builds a vector of 12-byte entries with operator new[] | I |
| `0x7001a44b80` | reads the child pointer at `+0x30` and tail-forwards to `f_7001a46b10` | I |
| `0x7001a44c50` | compares float pairs and rebuilds nodes via empty_prop lookups | I |
| `0x7001a44f50` | recursively destroys members at `+0x38` and `+0x70` when `+0x30` set | I |
| `0x7001a44f94` | constructor: stores self at `+0x30`, seeds constants at `+0x10`, zeros `+0x20` | I |
| `0x7001a44ff0` | parses property pairs into a vector, allocating and freeing nodes | I |
| `0x7001a453a0` | copies a container with memcpy and builds sub-lists via `f_7001a45660` | C |
| `0x7001a45660` | builds a vector from the 32-bit field pair at `+0x8` | I |
| `0x7001a45900` | grows an array: allocates, memmoves elements, frees old storage | C |
| `0x7001a45af0` | grows an array with memmove then re-adds via `f_7001a44ff0` | C |
| `0x7001a45c9c` | frees the child at `+0x38` and resets fields `+0x40` and `+0x20` | I |
| `0x7001a45d20` | rebuilds field values, then clears the `+0xb0c` counter | I |
| `0x7001a465c0` | walks the `+0x358` list, calling `f_7001a45af0` per entry | I |
| `0x7001a46b10` | reallocates: computes count from the pointers, memmoves, frees | C |
| `0x7001a46d98` | recursively frees tree children then the node itself | I |
| `0x7001a46e00` | subtracts float pairs and forwards to `f_700000e2f0` at `+0xb28` | I |
| `0x7001a46ed0` | initialises stadium bases state, zeroing field `+0xa1e0+0x68` | C |
| `0x7001a46ff4` | destructor: resets the vtable, clears state, tail `f_7001a2dfa0` | I |
| `0x7001a4706c` | deleting destructor: calls `f_7001a46ff4` then frees the object | I |
| `0x7001a47180` | updates the phbase set at `+0xa230`, reading flag byte `+0x159` | C |
| `0x7001a47430` | one-time init under `__cxa_guard`; checks `+0xb8` == `0x1d` | C |
| `0x7001a474d0` | on type 7 reads the `+0xb0` bounds and tail-calls `f_7001a3b35c` | I |
| `0x7001a47530` | walks the container at `+0x328` and submits slot 8 via `f_70014bd880` | I |
| `0x7001a47748` | updates SDFChalkline geometry when flag bit 3 at `+0x70` is set | C |
| `0x7001a4792c` | draws a Texture when the `+0x70` flag bit 3 is set | C |
| `0x7001a4a0d4` | tests base occlusion and looks up Schutt_Sports_BaseOcclusion at `+0xa250` | C |
| `0x7001a4b090` | constructs four Null sub-objects at +8, `+0x210`, `+0x418`, `+0x620` | C |
| `0x7001a4b150` | destroys sub-objects at `+0x1e80` and `+0x1c78` via `f_700131a500` | I |
| `0x7001a4b210` | iterates the count at +0 over elements at +8 via `f_700131ab20` | I |
| `0x7001a4b280` | iterates elements at +8 calling `f_700131b250` while the count is nonzero | I |
| `0x7001a4b2d0` | loops over the count at `x2`, calling `f_700131ab14` with `0x822` | I |
| `0x7001a4b330` | iterates elements at `x2`+8 calling `f_700131a7ac` | I |
| `0x7001a4b380` | looks up ids `0x14d` and `0x264` from `+0xd28`/`+0xd30` then tail-forwards | I |
| `0x7001a4b75c` | returns whether the two halves of the `+0xb0` pointer differ | I |
| `0x7001a4bf10` | dispatches on type 7 or 2 to `BaseLayerMask` at `+0xe08` | C |
| `0x7001a4c4fc` | reads fields `+0x680`/`+0x688`/`+0xa80`/`+0xa88` and clears a byte | I |
| `0x7001a4c640` | checks pointers `+0x7c0`/`+0x7c8`/`+0x7b8` then calls `f_700076cf18` | I |
| `0x7001a4c698` | sets the byte at `+0xaad` and returns whether it changed | I |
| `0x7001a4c6b8` | returns `0x35` when `f_700185bc90` is true, else clamps via `f_70008dc780` | I |
| `0x7001a4c738` | returns 1 if `f_7000660b10`, else runs `f_70008e0510` and `f_70008c9ec8` | I |
| `0x7001a4c80c` | returns the int truncation of `f_7001a4c824`'s float result | I |
| `0x7001a4c824` | sets mode 5 via `f_7001824b74` and queries `f_70007a9284` | I |
| `0x7001a4cae8` | reads floats `+0xb2c` and `+0xc44`, returning a state code | I |
| `0x7001a4cb4c` | clears `+0x23c` and accumulates the float at `+0xe20` | I |
| `0x7001a4dc7c` | returns 10.0 and 7.0 floats and sets a bool for `x0`==2 | I |
| `0x7001a4dca0` | walks 12-byte records adding 1.0 and 7.5 constants | I |
| `0x7001a4df20` | computes per-record angles with atan2f, cosf and sinf | C |
| `0x7001a4e15c` | drives per-record interpolation via `f_7001a4dca0` and `f_7001a4df20` | I |
| `0x7001a4eb38` | looks up key `0x2da` at `+0x728`, clears a byte, frees | I |
| `0x7001a4ec50` | queries render state at `+0x208` then tail-calls `f_70005bd170` | C |
| `0x7001a4ece8` | reads pointers `+0x5b0`/`+0xce8`/`+0xcf0` and calls `f_70014a50f0` | I |
| `0x7001a4edc4` | builds and submits a render state block via `f_70011ac780` | I |
| `0x7001a500bc` | when flag `+0xe28`==1, reads `+0x668` and calls the phroofclosedalpha path | C |
| `0x7001a50134` | returns `0xff` when `f_7001a40510` is null, else tail `f_7001a38714` | I |
| `0x7001a5016c` | guards on `f_7001a40510` then tail-calls `f_7001a38784` | I |
| `0x7001a501a4` | guards on `f_7001a40510` then tail-calls `f_7001a3870c` | I |
| `0x7001a501d0` | clears `+0xe3c` and rebuilds entries via `f_7001a50320` | I |
| `0x7001a50320` | walks the `+0xe3c` table in `0x11c`-byte steps while index < 1 | I |
| `0x7001a50470` | reads the flag bit at `+0x78c0` selected through `f_7001a40510` | I |
| `0x7001a504d0` | allocates vector storage via `MemAlign` and stores it at `+0x748` | C |
| `0x7001a509d0` | mode 13 path: sets mode 1 then calls `f_700181c83c` | I |
| `0x7001a50c50` | mode 28 path calling `f_7001812590` and `f_70018450e8` | I |
| `0x7001a50d4c` | returns 0 unless the two mode fields differ from `0x1c` | I |
| `0x7001a50dc0` | destroys two members of the `+0x750` Grass object | C |
| `0x7001a51520` | copies a strlen-measured string into a new buffer at `+0x28` | C |
| `0x7001a517a0` | type 7 or 8 dispatch on the `+0x58` object field `+0xb8` | I |
| `0x7001a51800` | tears down the `+0x28` sub-object list and forwards `f_70005c1610` | I |
| `0x7001a51d3c` | looks up `FluxAttributeConversion` by type, logging unknown types | C |
| `0x7001a521c0` | rebuilds a vector of atlas entries via `f_700060163c` | I |
| `0x7001a52820` | parses a `LightmapBindingsHeader` v1 and zeroes `+0x10` | C |
| `0x7001a54904` | reads the component desc at `+0x58` and forwards `+0x150` to `f_7001a32930` | C |
| `0x7001a54950` | resolves and binds textures for the object at `+0x28` | C |
| `0x7001a558a0` | builds entries with `f_7000597060` and allocates new nodes | I |
| `0x7001a55f70` | walks a light group with Method_RecurseGroup and Method_Light | C |
| `0x7001a560e8` | broadcasts methods to listeners via `f_7001a56400`, `f_7001a56610`, `f_7001a56820` | C |
| `0x7001a5715c` | allocates a `0x10`-byte node pointing at `+0x948` | I |
| `0x7001a57198` | creates a `0x430`-byte Flux texture object when type is 0 | C |
| `0x7001a57208` | destructor freeing two members at `+0x10` then tail `f_70006104f0` | I |
| `0x7001a5726c` | clone: allocates `0x30` bytes and duplicates members from `+0x20` | I |
| `0x7001a5731c` | destructor freeing two members at `+0x10` then tail `f_70006071b0` | I |
| `0x7001a57380` | clone: allocates `0x30` bytes and copies the source object's members | I |
| `0x7001a57430` | destructor freeing two members at `+0x10` then tail `f_70012c55b0` | I |
| `0x7001a57494` | clone: allocates `0x30` bytes and copies members from `+0x20` | I |
| `0x7001a57544` | destructor freeing two members at `+0x10` then tail `f_700061ccc0` | I |
| `0x7001a575a8` | clone: allocates `0x30` bytes and copies the source object's members | I |
| `0x7001a57658` | destructor freeing two members at `+0x10` then tail `f_700061cd50` | I |
| `0x7001a576bc` | clone of a `0x30`-byte object ending in tail `f_70006075a0` | I |
| `0x7001a578ac` | clone: allocates `0x50` bytes, copying the element at `+0x40` | I |
| `0x7001a57a6c` | compares two nodes' `+0x20` links and frees the loser | I |
| `0x7001a57bb0` | allocates a `0x10`-byte node pointing at `+0xae0` | I |
| `0x7001a58180` | recursively frees tree children and their `+0x28` payload | I |
| `0x7001a58220` | resizes a 32-byte-element vector, memsetting the new storage | C |
| `0x7001a58580` | parses JSON configuration into the object's `+0xd98` fields | C |
| `0x7001a588d0` | reads the JSON node at `+0xd08` and builds a value from it | C |
| `0x7001a58af0` | dispatches on the JSON type byte 0/1/2, allocating a vector | C |
| `0x7001a58e10` | inserts one 8-byte element at (`x1`-base)&~7 into the vector | I |
| `0x7001a59090` | grows the vector at `+0x10` when its end pointers differ | I |
| `0x7001a59400` | walks a JSON array accumulating a count and forwarding nodes | C |
| `0x7001a59650` | resizes a 32-byte-element vector, allocating and freeing storage | I |
| `0x7001a59820` | finds and erases the node whose `+0x20` key matches | I |
| `0x7001a59d70` | validates the stream handle fields `+0x38`/`+0x40`/`+0x48` and status `0x2a` | I |
| `0x7001a59ea0` | allocates via `f_7001a5a350` and clears the result with memset | C |
| `0x7001a59f70` | sets window bits from `+0x50` and rebuilds tables via `f_7001a5d610` | I |
| `0x7001a5a350` | validates stream pointers and calls `f_7001a5d610` then `f_7001a60ac0` | I |
| `0x7001a5a460` | inflate entry: pointer checks then block decoders including `f_7001a5ba70` | I |
| `0x7001a5b2d0` | copies the smaller of lengths `+0x28` and `+0x20` with memcpy | C |
| `0x7001a5b370` | decodes a block, memcpy-ing into the window described at `+0x18` | C |
| `0x7001a5ba70` | block loop over table entries at `+0x20` with memcpy copies | C |
| `0x7001a5bdd0` | block loop bounded by `+0x800`/`+0x808`, copying with memcpy | C |
| `0x7001a5c330` | block loop using the `f_7001a5cff0` symbol lookup and memcpy copies | I |
| `0x7001a5c8d0` | block loop over `+0x800`/`+0x808` ranges with memcpy copies | C |
| `0x7001a5cff0` | computes a huffman window range from fields `+0x50`/`+0xac`/`+0xb8` | I |
| `0x7001a5d250` | recursively builds a table pairing the high and low 16-bit halves | I |
| `0x7001a5d620` | computes CRC32 over a byte buffer with the CRC32 instruction | C |
| `0x7001a5da50` | initialises stream state, storing `0xffffffff` and 1 at `+0x1be8` | I |
| `0x7001a5db30` | validates a `0x70`-byte record starting `0x31` then dispatches | I |
| `0x7001a5fbb0` | fills a stream's `+0x50` and `+0x58` fields from its pointers | I |
| `0x7001a60400` | decodes a block, writing element counts and codes to the outputs | I |
| `0x7001a60ac0` | resets the bit buffer at `+0x1730` and installs pointers `+0xb68`..`+0xb98` | I |
| `0x7001a60b10` | zeroes the `0x478`-byte table block at `+0xd4` | I |
| `0x7001a60c10` | adds bits to the buffer at `+0x1730` once the count reaches 14 | I |
| `0x7001a60d90` | drops 8 bits from the bit buffer at `+0x1734` | I |
| `0x7001a60e20` | inserts a two-bit code into the bit buffer at `+0x1730` | I |
| `0x7001a60f90` | block decoder dispatch on the field at `+0xc4` | I |
| `0x7001a618a0` | reads a header at `x1` and stores decoded data at `+0x14b4` | I |
| `0x7001a62140` | decodes a code into the bit buffer using the `+0x800`/`+0x808` tables | I |
| `0x7001a62540` | sign-extends a value with the limits `0x8a` and 7 | I |
| `0x7001a62c00` | patches a size computation multiplying `x2` by `x1` before redispatch | C |
| `0x7001a62c60` | initialises a window capped at `0x20000` bytes | I |
| `0x7001a62e90` | inflate entry: dispatches block type via `f_7001a63700` with state at `+0x708c` | I |
| `0x7001a63570` | inflateInit wrapper setting window `0x20000` then calling `f_7001a62e90` | I |
| `0x7001a63700` | dispatches block decoding on type below 9 to `f_7001a66510` | I |
| `0x7001a63950` | clamps a result against `0x77` and redispatches through `x1`'s pointer | I |
| `0x7001a639b0` | decodes codes while the length stays under `0x140` | I |
| `0x7001a63c00` | decodes a block in 8-byte chunks, checking the `0x40` limit | I |
| `0x7001a63e30` | long block decoder writing bytes, checking the `0x41` limit | I |
| `0x7001a649a0` | decodes into 4-byte words while the total stays under `0x5dc` | I |
| `0x7001a64f20` | block decoder variant using `0x78` and `0x40` bounds | I |
| `0x7001a65260` | large block decoder delegating setup to `f_7001a66400` | I |
| `0x7001a66200` | selects the block decoder by the flag byte at `x4`+1 | I |
| `0x7001a66210` | runs `f_7001a639b0` then `f_7001a63c00` with a bounds check | I |
| `0x7001a662a0` | selects the decoder variant by the flag byte at `x4`+1 | I |
| `0x7001a662b0` | chooses a decoder by alignment and remaining length | I |
| `0x7001a66400` | sets up a range descriptor over `x1` to `x1`+`x2` | I |
| `0x7001a66510` | copies or memsets short buffers of length at most 3 | C |
| `0x7001a66850` | splits a huffman code at the byte length and zeroes node fields | I |
| `0x7001a66a40` | validates code and length limits `0xff` and 0xc while stepping 4 bytes | I |
| `0x7001a66be0` | decodes a block writing bytes with 8-byte chunk comparisons | I |
| `0x7001a67410` | dispatches huffman decoding with a default code of `0xff` | I |
| `0x7001a674d0` | decodes the 3-bit header at `x0` into type and flag bits | I |
| `0x7001a67520` | chooses among four decode paths by length and alignment | I |
| `0x7001a678d0` | builds a table entry with bit width `x5` and a 4-byte symbol | I |
| `0x7001a67a50` | decodes a symbol with sign extension via `f_7001a67c50` | I |
| `0x7001a67c50` | decodes up to 3 bytes then builds the table entries | I |
| `0x7001a67dd0` | main table decode loop copying with memcpy and memmove | C |
| `0x7001a68e40` | shifts the window buffer with memmove when space runs low | C |
| `0x7001a696e0` | rebases the window pointers `+0x7048`..`+0x7060` after a shift | I |
| `0x7001a69710` | memmoves the output window and updates its length | C |
| `0x7001a69ac0` | copies stream fields into `+0x7050` and `+0x92c` | I |
| `0x7001a69b60` | reads window pointers `+0x6848`/`+0x6850`/`+0x6858` and calls `f_7001a63980` | I |
| `0x7001a69bdc` | initialises libcurl globals, incrementing the `+0x290` refcount | C |
| `0x7001a69c5c` | checks five pointers then forwards to the libcurl init at `+0x290` | C |
| `0x7001a69cd4` | decrements the `+0x290` refcount and tears down libcurl globals | C |
| `0x7001a69d0c` | ensures the curl globals are initialised and returns the `+0x290` handle | C |
| `0x7001a69d6c` | allocates a `0x16f8`-byte easy handle stamped `0xc0de`/`0xdbad` | I |
| `0x7001a69fb0` | returns zero | I |
| `0x7001a69fbc` | allocates a `0x10`-byte handle; returns `0x1b` on failure | I |
| `0x7001a69ff8` | allocates a `0x10`-byte handle; returns `0x1b` on failure | I |
| `0x7001a6a030` | sets a socket resolver option, retrying after nnosSleepThread | C |
| `0x7001a6a0c0` | locks a mutex, tears down the resolver entry, then unlocks | C |
| `0x7001a6a148` | closes the connection's resolver and socket state at `+0x530` | I |
| `0x7001a6a3d8` | removes the splay-tree node at `+0x1288`, logging failures | C |
| `0x7001a6a450` | parses a decimal string and allocates a resolver entry | C |
| `0x7001a6a69c` | finalises the mutex and memsets `0x78` bytes of the entry | C |
| `0x7001a6a6ec` | copies a `0x48`-byte address and closes the socket under a mutex | C |
| `0x7001a6a870` | copies `0x2e` bytes from `+0x1a2` into handle`+0x1648` | C |
| `0x7001a6ab1c` | formats an IPv4 address as `%d`.%d.%d.%d and converts the port | C |
| `0x7001a6af54` | tracks the connection slot at `+0x260`+(`x2`<<2) and connects | C |
| `0x7001a6b034` | reads socket option `0x1007` into a 4-byte local | C |
| `0x7001a6b098` | closes the socket when the connection id at `+0x25c` matches | C |
| `0x7001a6b878` | receives one byte with nnsocketRecv unless the transfer is paused | C |
| `0x7001a6b8d4` | builds a `0x110`-byte socket address and creates a socket | C |
| `0x7001a6ba4c` | checks two predicates then calls `f_7001a809d4` | I |
| `0x7001a6bb2c` | stores the curl handle at `+0x50` and starts the transfer | I |
| `0x7001a6bc88` | formats a `%ld`%s string into a `0x80`-byte buffer | C |
| `0x7001a6bd50` | builds a host string from field `+0x1100` and allocates a buffer | C |
| `0x7001a6be74` | frees the list at `+0x10` then the object itself | I |
| `0x7001a6bea8` | drains the connection's request queue at `+0x660` | I |
| `0x7001a6bf94` | searches the list at `+0x10` for a matching key | I |
| `0x7001a6bfec` | queues a request on the connection and starts it | I |
| `0x7001a6c370` | closes the connection and logs the closing connection message | C |
| `0x7001a6c3ec` | peeks the head of the request queue at `+0x660` | I |
| `0x7001a6c438` | frees a linked list's `+0x20`, `+0x18` and `+0x28` members | I |
| `0x7001a6c47c` | creates an address node, converting the port with nnsocketInetHtons | C |
| `0x7001a6c594` | allocates a `0x38`-byte address entry and fills it in | I |
| `0x7001a6c658` | parses a port string and builds the address entry | C |
| `0x7001a6d52c` | frees five cookie string fields at `+0x38`, `+0x28`, `+0x18`, `+0x20` | I |
| `0x7001a6d58c` | copies a quoted string using strlen and memmove | C |
| `0x7001a6d64c` | compares two string lengths then calls `f_7001a85ee8` | C |
| `0x7001a6d6cc` | walks the cookie list from `f_7001a93558`, freeing each entry | I |
| `0x7001a6d764` | parses a number with `f_7001a70f00` then calls `f_7001a6e1b0` | C |
| `0x7001a6d834` | loops calling fgets over a file until it returns null | I |
| `0x7001a6d8c4` | frees the buffer at `+0x800` then each pointer in `x19` | I |
| `0x7001a6d924` | scans a string with the digit helper `f_7001a70f00` and stores fields | I |
| `0x7001a6dcac` | compares two cookie name strings, returning -1 or 1 | I |
| `0x7001a6dd80` | walks and frees a linked list following the `+0x0` next pointer | I |
| `0x7001a6ddac` | frees each non-null pointer in the array `x19` indexed by `x20` | I |
| `0x7001a6de04` | iterates an array of pointers, then calls `f_7001a73f40` | I |
| `0x7001a6e190` | compares the 32-bit field at `+0x5c` of two objects | I |
| `0x7001a6e1b0` | scans `x2` bytes backwards for byte `x1` | I |
| `0x7001a6e1e8` | clears handle fields at `+0xfb0`, `+0xfc8` and `+0xfd0` | I |
| `0x7001a6e2a4` | rejects null `x1`..`x4` with 1, else allocates and fills an entry | I |
| `0x7001a6e380` | calls through the `+0x0` vtable, indexes `0x20`-byte records, copies | I |
| `0x7001a6e470` | dispatches a vtable call, then looks up the `0x20`-byte record | I |
| `0x7001a6e514` | dispatches a vtable call then masks the `0x20`-strided index | I |
| `0x7001a6e5a0` | walks entries while the count at `+0x20` is at least 1 | I |
| `0x7001a6e61c` | if count `+0x20` is at least 1, frees entries via `f_7001a710a8` | I |
| `0x7001a6e6cc` | hashes `x1` bytes with djb2 seed `0x1505`, modulo `x2` | I |
| `0x7001a6e704` | compares two byte strings by length then memcmp | I |
| `0x7001a6e74c` | unlinks the node at `+0x10` and updates the count at `+0x8` | I |
| `0x7001a6e7bc` | stores `x1` at `+0x528` and shuffles the DNS address list | C |
| `0x7001a6e880` | parses a port number then resolves the host by name | C |
| `0x7001a6e908` | when flag `+0x294` is clear, builds an entry with 7 | I |
| `0x7001a6e970` | decrements the reference count at `+0x10` then frees | I |
| `0x7001a6e9ac` | when flag `+0x294` equals 1, clears the list and flag | I |
| `0x7001a6e9e4` | counts nodes linked through `+0x28`, then calls `f_7001a70e60` | I |
| `0x7001a6ea2c` | when `+0xc08` is not -1, tears down the connection state | I |
| `0x7001a6eabc` | prunes stale entries from the DNS cache | C |
| `0x7001a6ee48` | lowercases up to 255 bytes of a host name with tolower | C |
| `0x7001a6f09c` | forwards to DOH resolve or classic resolve by flag `+0xf47` | C |
| `0x7001a6f0b0` | zeroes the out pointer, then looks up the DNS cache | C |
| `0x7001a6f134` | forwards to `f_7001a6e2a4` with 7 and fields `+0x818`/`+0x820` | I |
| `0x7001a6f154` | checks the `+0xe8` handler then calls it with 3, 2 | I |
| `0x7001a6f614` | skips name resolution when DOH flag `+0xf47` is set | I |
| `0x7001a6f62c` | moves the `+0x520` handle to `+0x68` and closes the connection | C |
| `0x7001a701bc` | decodes a DNS reply, dispatching on type ranges via `f_7001a70680` | I |
| `0x7001a70510` | checks the new length against `0xbb8` then copies `x1`*`x2` bytes | I |
| `0x7001a7060c` | scans a DNS label until a byte with high bits, then bswaps | I |
| `0x7001a70680` | dispatches on the 16-bit type in `x3`, `0x1c` special-cased | I |
| `0x7001a7083c` | grows the buffer at `+0x8` and copies `x19`+`x8`+1 bytes | I |
| `0x7001a70cf4` | calls `f_7001a8f950` on sub-objects at `+0x11c8` and `+0x1208` | I |
| `0x7001a70d24` | returns bit 3 of the character class table at `+0xe11` | I |
| `0x7001a70d48` | returns bit 2 of the character class table at `+0xe11` | I |
| `0x7001a70d6c` | combines two character class lookups, masking with `0x44444444` | I |
| `0x7001a70db4` | rejects space and bytes above `0x7f`, else returns low 2 bits | I |
| `0x7001a70e08` | tests bit 0 of the character class byte at `+0xe11` | I |
| `0x7001a70e2c` | tests bit 5 of the character class byte at `+0xe11` | I |
| `0x7001a70e50` | returns 0 | I |
| `0x7001a70e58` | zeroes `+0x0` and `+0x10` of a struct, stores a 32-bit result | I |
| `0x7001a71038` | inserts a node, linking it at `+0x10` and bumping the `+0x18` count | I |
| `0x7001a710a8` | unlinks node `x1` and returns the updated count from `+0x18` | I |
| `0x7001a71180` | unlinks a node then memsets a `0x1b8`-byte block | I |
| `0x7001a712bc` | zeroes `0x1b8` bytes at `+0x8` and clears `+0x90`/`+0x98` | I |
| `0x7001a712f4` | walks nodes at `+0x10`, unlinking and freeing each | I |
| `0x7001a71344` | clears the `+0x38` back-pointer chain of the node at `+0x8` | I |
| `0x7001a713a4` | switch on the field `+0x18`, dispatching setup and cleanup helpers | I |
| `0x7001a71574` | invokes the `+0x38` callback then copies a string | I |
| `0x7001a71660` | stats the path and stores the file name found by strrchr | C |
| `0x7001a717fc` | invokes the `+0x38` callback on the `+0x40` handle | I |
| `0x7001a71890` | allocates `0x68` bytes, fills `0x2d2d` markers, calls `f_7001a71cf8` | I |
| `0x7001a71914` | allocates `0x1c0` bytes and memsets the new object | I |
| `0x7001a71988` | checks flag bit 0 at `+0x80`, then compares `+0x58` | I |
| `0x7001a71a00` | frees and replaces the string at `+0x60` | I |
| `0x7001a71a58` | frees and replaces the string at `+0x70` | I |
| `0x7001a71ab0` | frees and replaces the string at `+0x68` | I |
| `0x7001a71b08` | copies min(available, `x2`) bytes and advances the `+0x98` cursor | I |
| `0x7001a71b5c` | selects the buffer at `+0x78` or `+0x98` by `x2` | I |
| `0x7001a71ba8` | frees the pointer at `+0x20` and clears it | I |
| `0x7001a71bd0` | opens the file at `+0x48` and seeks to a position | C |
| `0x7001a71c4c` | opens and caches the file handle at `+0x48`, then freads | C |
| `0x7001a71cc0` | closes the file at `+0x48` and frees the `+0x20` string | C |
| `0x7001a71e28` | processes the `+0x58` header via the Content-Type helper `f_7001a72110` | C |
| `0x7001a7202c` | checks the `+0x50` state then rewinds via `f_7001a724d4` | I |
| `0x7001a724b4` | forwards to `f_7001a724d4`, mapping failure to code `0x41` | I |
| `0x7001a724d4` | resets stream state at `+0xa8`/`+0xb8` and derives a mode from `+0x80` | I |
| `0x7001a72698` | assembles a stack argument block and calls `f_7001a740c8` | I |
| `0x7001a72750` | matches a header name via `f_7001a85ee8`, dispatching on type 4 | I |
| `0x7001a72ba0` | walks header nodes, comparing each through `f_7001a72c9c` | I |
| `0x7001a72bfc` | counts quote and backslash bytes, allocating room for escapes | I |
| `0x7001a72c9c` | matches a header name then checks the following colon | I |
| `0x7001a72cf0` | builds a formatted argument block then calls `f_7001a72d58` | I |
| `0x7001a73ea4` | appends one byte to the buffer tracked in `x1` | I |
| `0x7001a74020` | grows the buffer for one more byte, then copies the string | I |
| `0x7001a740c8` | formats a string through `f_7001a72d58` then calls `f_7001a93598` | I |
| `0x7001a741c0` | parses a decimal number, testing each byte with the class table | I |
| `0x7001a74238` | allocates a `0x1e8`-byte object then initialises sub-structures | I |
| `0x7001a74354` | validates the `0xb1e` magic tag then runs a handle operation | I |
| `0x7001a74524` | stores a new state at `+0x60` and reacts when it is 17 | I |
| `0x7001a7473c` | runs the `+0x1c0` shutdown path via `f_7001a7532c` | I |
| `0x7001a747dc` | validates the `0xb1e` tag, then runs connection bookkeeping and splay cleanup | C |
| `0x7001a74cc4` | allocates a connection entry and inserts it into the splay tree | I |
| `0x7001a7508c` | validates the handle, translates the socket fd, calls `f_7001a91a00` | C |
| `0x7001a7532c` | destroys the hash structure at `+0xb0`, timing the work | I |
| `0x7001a753cc` | calls `f_7001a74354` then `f_7001a8c180` on the connection | I |
| `0x7001a75438` | runs the connection state machine, timing out and closing | C |
| `0x7001a76558` | removes entries from the `+0x12d8` splay tree, timing removal | I |
| `0x7001a76628` | validates the handle then runs the connect and cleanup sequence | I |
| `0x7001a76740` | zeroes the out parameter then detaches the handle from the cache | I |
| `0x7001a767c4` | forwards `x1` to `f_7001a6e514`/`f_7001a6e470` when `+0xd8` is set | I |
| `0x7001a76858` | validates the handle, runs the `+0xb0` cleanup, returns 0 | I |
| `0x7001a7689c` | walks the `+0x12d8` tree by key at `+0x28`, then `+0x178` | I |
| `0x7001a76908` | returns a pointer to the sub-object at `+0x180` | I |
| `0x7001a76910` | returns a pointer to the sub-object at `+0x1a0` | I |
| `0x7001a76918` | sets the `+0x1e0` flag, then returns `+0x0` modulo `x2` | I |
| `0x7001a76948` | compares the 32-bit keys at `+0x0`, returning 1 when equal | I |
| `0x7001a76960` | clears `+0x10` then clears the splay node | C |
| `0x7001a76968` | checks the `+0x60` state of the `+0x40` handler, then removes it | I |
| `0x7001a769e0` | builds and sends the `CONNECT` request for an HTTP proxy tunnel | C |
| `0x7001a7760c` | tests the `+0x4020` field of the `+0x658` object against 2 | I |
| `0x7001a77630` | returns 1 only when the `+0x4020` field is not 2 | I |
| `0x7001a77654` | frees the `+0x658` object held by the context at `+0x10` | I |
| `0x7001a77680` | allocates a `0x2a0`-byte transfer object and wires its callbacks | I |
| `0x7001a78ee4` | runs the proxy `CONNECT` handshake and reports the result | I |
| `0x7001a79048` | copies the 32-bit field at `+0x258` to the out pointer | I |
| `0x7001a79058` | tests `f_7001a91864` then aborts through `f_7001a6ba00` | I |
| `0x7001a79098` | tails `f_7001a91a00` when bit 0 of `+0x84` is set | I |
| `0x7001a790b0` | computes a header length, consulting bits in `+0x3fc` and `+0xf40` | I |
| `0x7001a79140` | splits a header line at the colon, copying name and value | I |
| `0x7001a7942c` | and-combines the `+0x10` and `+0x0` masks, testing bits 2,6,1,3 | I |
| `0x7001a794a8` | decides whether the body must be rewound and reports it | C |
| `0x7001a7958c` | classifies the status at `+0x180` as `0x190`..`0x197` | I |
| `0x7001a795e0` | builds proxy authorization headers and allocates a `0x18`-byte node | C |
| `0x7001a79bcc` | frees a two-level header allocation and clears the pointer | I |
| `0x7001a79c04` | indexes a 4-byte-strided table and processes the header entries | I |
| `0x7001a79e00` | copies a body chunk out of the `+0x1e8` buffer | I |
| `0x7001a79ed0` | formats a trailing header string and stores it via `f_7001a79fa0` | I |
| `0x7001a79fa0` | appends `x2` bytes to the buffer at `+0x0`/`+0x10`, reallocating | I |
| `0x7001a7a088` | parses a transfer-encoding header, setting `0x10` at `+0x440` and `+0x888` | I |
| `0x7001a7b844` | resets the HTTP/2 stream fields at `+0x228` through `+0x250` | I |
| `0x7001a7baf8` | drives pending HTTP/2 input through nghttp2 | C |
| `0x7001a7c9f4` | compares counters at `+0xef0` and `+0x1540` then sends frames | I |
| `0x7001a7ca84` | looks up the object at `+0x0` in the table at `+0x90` | I |
| `0x7001a7cad4` | allocates a `0x10`-byte node when the argument is non-null | I |
| `0x7001a7cba8` | unlinks an entry from the `+0xef8` list and stores `+0xf40` | I |
| `0x7001a7cc14` | walks the `+0xef8` list removing entries, testing `+0x610` against 13 | I |
| `0x7001a7cc8c` | stores `+0x258` and returns 1 when flags & `0x22` equals 2 | I |
| `0x7001a7ccd4` | stores `+0x258` and returns 1 when flags & `0x22` equals 2 | I |
| `0x7001a7cd1c` | releases the `+0x550` and `+0x5c0` resources, returning 0 | I |
| `0x7001a7d324` | looks up via `f_7001a99a04` and copies `x2` bytes | I |
| `0x7001a7d4f0` | resolves a stream by the id at `+0x8` and checks flag `+0xc` | I |
| `0x7001a7d8e4` | frees the two header lists at `+0x220` and `+0x230` | I |
| `0x7001a7dc74` | sums the stream count at `+0x218` into `+0x1538` | I |
| `0x7001a7dcf0` | resolves a stream, copies its data, sets the out flag | I |
| `0x7001a7ddc0` | builds a new object: `0x68` and `0x1c0` allocations plus a string copy | I |
| `0x7001a7e060` | duplicates `x2` bytes into a new buffer through the `+0x18` callback | I |
| `0x7001a7e1fc` | frees the singly linked list at `+0x1a0` | I |
| `0x7001a7e3f0` | allocates a copy of the string at `+0x28` and stores it | I |
| `0x7001a7e45c` | maps an empty `+0x8` to error `0x17` and reports it | I |
| `0x7001a7e584` | computes the min and max slice of a stream buffer | I |
| `0x7001a7e7f4` | decodes a content-encoding chain, reporting decoding errors | C |
| `0x7001a7eb44` | parses a gzip header: checks the `0x1f` magic, clears `+0x34` | I |
| `0x7001a7ecf4` | writes a received body chunk through the write callback | C |
| `0x7001a7f0a8` | maps codes 1..6 through the jump table at `+0xf70` | I |
| `0x7001a7f688` | converts a time value with gmtime and copies `0x38` bytes | C |
| `0x7001a7f784` | inserts the `+0x4a8` node into the `+0x30` hash keyed by `x0` | I |
| `0x7001a7f800` | clears bit 2 of the flag byte at `+0x66c` | I |
| `0x7001a7f810` | searches the `+0x4a8` hash for key `x0` and removes it | I |
| `0x7001a7f918` | duplicates a string, splitting it at a character with strchr | C |
| `0x7001a7faa0` | duplicates a string then inserts it into the hash | I |
| `0x7001a7fb5c` | tests whether the `+0x4c8` entry key equals `x0` | I |
| `0x7001a7fb7c` | tests whether the `+0x4a8` entry key equals `x0` | I |
| `0x7001a7fb9c` | sets bit 2 of `+0x66c` when the `+0x4a8` entry matches | I |
| `0x7001a7fbd8` | sets bit 1 of `+0x66c` when the `+0x4c8` entry matches | I |
| `0x7001a7fc14` | clears bit 1 of the flag byte at `+0x66c` | I |
| `0x7001a7fc24` | resumes an interrupted transfer from the stored byte offset | C |

</details>
<details>
<summary><code>0x7001a80000</code> to <code>0x7001abffff</code> · 401 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001a801e0` | clears offsets `+0xf80`/`+0xf88` and flag bits `0x60` | I |
| `0x7001a801f8` | stores `x1` at `+0xf80` and sets bit 6, or clears on negative | I |
| `0x7001a80220` | stores `x1` at `+0xf88` and sets bit 5, or clears on negative | I |
| `0x7001a80248` | maps event codes 1..10 through a table and stores timing | I |
| `0x7001a80338` | resets progress fields `+0x1038`..`+0x1050` then calls `f_7001a803a4` | I |
| `0x7001a803a4` | computes elapsed time from `+0x1050`/`+0x1058` when `+0x7f8` set | I |
| `0x7001a80440` | returns 0 when the time difference or `x2` is zero, else continues | I |
| `0x7001a8091c` | polls the socket set and translates the resulting errno | C |
| `0x7001a809d4` | polls sockets for the requested event mask until ready | C |
| `0x7001a80c20` | returns 0 | I |
| `0x7001a80c28` | formats a varargs message and passes it to `f_7001a80d48` | I |
| `0x7001a80d48` | when `+0x738` exists, copies it via `f_7001a76918` with 1 | I |
| `0x7001a80df0` | formats a varargs string with strcpy into the message buffer | C |
| `0x7001a80efc` | indexes the pointer array at `+0x280` by the `+0x25c` comparison | I |
| `0x7001a81460` | receives into the buffer and maps -1 to errno handling | C |
| `0x7001a814b4` | caps the chunk at `0x4000` bytes and passes it to `f_7001a7506c` | I |
| `0x7001a81610` | copies `x1` bytes into the `+0x1170` area when `+0x1168` is set | I |
| `0x7001a816f8` | checks the `+0xe8` handler flag bit `x1` and returns 3 | I |
| `0x7001a81740` | invokes the `+0xe8` handler callback when bit `x1` is set | I |
| `0x7001a817e0` | option setter wrapper that forwards varargs to `f_7001a81854` | C |
| `0x7001a85920` | allocates a `0x10`-byte wrapper node around `x20` | I |
| `0x7001a8597c` | duplicates the string then wraps it in a `0x10`-byte node | I |
| `0x7001a859ec` | duplicates every string in the list at `x19`, freeing originals | I |
| `0x7001a85a3c` | frees every string in a linked list and clears the head | I |
| `0x7001a85b34` | searches the tree at `x2` for the node keyed by `x0` | I |
| `0x7001a85c4c` | finds the node for key `x21` and rebalances via `f_7001a85b34` | I |
| `0x7001a85d18` | calls `f_7001a85b34` with null keys, then compares `+0x20` | I |
| `0x7001a85dd4` | returns 1 when the search key is null, else walks the tree | I |
| `0x7001a85ed0` | case-insensitive comparison of two strings, uppercasing lowercase letters | I |
| `0x7001a86070` | duplicates a buffer: allocates then copies | I |
| `0x7001a860bc` | reallocates the buffer, freeing the old block on failure | I |
| `0x7001a86200` | walks a string, splitting it at a character with strchr | C |
| `0x7001a8628c` | parses a number with strtol after clearing errno | C |
| `0x7001a8635c` | returns the current time from gettimeofday as two words | C |
| `0x7001a8638c` | subtracts two gettimeofday values into a scaled time | I |
| `0x7001a863e8` | computes a timeval difference in fractional units | I |
| `0x7001a86418` | walks linked list at `+0x808` calling strlen on each node | I |
| `0x7001a8648c` | lazily allocates buffer at `+0x1138` from size at `+0xc18` | I |
| `0x7001a86880` | copies bytes between offsets `+0x1590` and `+0x1598` with memcpy | I |
| `0x7001a877b0` | dispatches interface at `+0x420` slot `+0x58`, else builds mask | I |
| `0x7001a87854` | copies fields `+0x720` and `+0x690` to `+0x1528` and `+0x1530` | I |
| `0x7001a87a34` | compares mode argument with 3 then reads context `+0x6d8` | H |
| `0x7001a87f80` | clears bit 1 of `+0xd0` then rewinds or reports failure | I |
| `0x7001a87fc4` | allocates a `0x58`-byte struct and lowercases characters in loop | I |
| `0x7001a88098` | frees a struct's fields then frees the struct itself | I |
| `0x7001a880c4` | frees pointer fields at `+0x0` through `+0x48` | I |
| `0x7001a8812c` | allocates a `0x58`-byte struct and duplicates its string fields | I |
| `0x7001a895d8` | measures a prefix with strlen and strcspn | I |
| `0x7001a89624` | locates substring then measures the remainder with strlen and strchr | I |
| `0x7001a896b0` | classifies one byte through three character-class helpers | I |
| `0x7001a896fc` | classifies a byte through the `0x52`-entry table at `+0x927` | I |
| `0x7001a897b0` | parses a file URL, using strtoul for numbers and malloc | I |
| `0x7001a89b24` | frees the pointer array at `+0xc80` and zeroes each slot | I |
| `0x7001a89ba8` | tears down connection caches: splay tree, hash and `+0xd8`/`+0xe0` | I |
| `0x7001a89d38` | frees strings at `+0x1e8` and `+0x1d0` and clears `+0x1548` | I |
| `0x7001a89e00` | resets `+0x6f0`, `+0x778`, `+0x780` then copies connection settings | I |
| `0x7001a89fc8` | callocates a `0x16f8`-byte session struct and stamps magic `0xc0de` | I |
| `0x7001a8a390` | searches a hash chain for key `x0` and returns hit | I |
| `0x7001a8a3e4` | tests connection state at `+0x660` then dispatches a handler | I |
| `0x7001a8a668` | invokes slot `+0x30` of interface at `+0x420`, else sets flag | I |
| `0x7001a8a698` | invokes slot `+0x38` of interface at `+0x420`, else sets flag | I |
| `0x7001a8a6c8` | sets bit `0x1000` of `+0x3fc` after testing `+0x3fa` | I |
| `0x7001a8a7a4` | walks list at `+0x830` calling `f_7001a85ee8` on each entry | I |
| `0x7001a8a7f4` | maps code `x0`-5 through the 4-entry table at `0xa40` | I |
| `0x7001a8a818` | splits a string at colon into allocated user and password | I |
| `0x7001a8d3f8` | returns whether the string at `+0x10` ends in a character | I |
| `0x7001a8d910` | tests connection liveness once and caches the result at `+0x8` | I |
| `0x7001a8da00` | maps `x0` through range compares to a return code | I |
| `0x7001a8dba8` | compares two structs at `+0x20`/`+0x28` then calls `f_7001a85f70` | I |
| `0x7001a8e8e8` | reads an environment variable and duplicates its value | C |
| `0x7001a8ed3c` | seeks the FILE to end and back with ftell and fseek | C |
| `0x7001a8edb4` | callocates a `0x18`-byte struct and stores it at `+0x1e8` | I |
| `0x7001a8f140` | frees the file struct at `+0x1e8` and closes the FILE | C |
| `0x7001a8f2e4` | releases the file struct at `+0x1e8` and closes the FILE | C |
| `0x7001a8f328` | handles bit 9 of `+0x15a4` and stores the offset at `+0x14f8` | I |
| `0x7001a8f458` | scans an auth algorithm name and initialises the MD5 state | I |
| `0x7001a8f950` | frees three pointers of a digest struct and zeroes it | I |
| `0x7001a8f9c8` | builds a digest Authorization header from the challenge fields | C |
| `0x7001a8ffd8` | copies request bytes into a ring buffer with `0x1fffffff` wrap | I |
| `0x7001a900a8` | appends the `0x80` padding at the digest offset then zero-fills | I |
| `0x7001a9027c` | initialises an MD5 context and hashes the given buffer | I |
| `0x7001a90308` | allocates a `0x10`-byte node and a buffer of size `+0x18` | I |
| `0x7001a90384` | calls vtable slot `+0x10` then frees the object's buffer | I |
| `0x7001a903c8` | MD5 block transform over the sixteen words of the input block | I |
| `0x7001a90e08` | initialises a SHA-256 context and hashes the data | I |
| `0x7001a91030` | expands a 64-byte block into the SHA-256 message schedule | I |
| `0x7001a9121c` | initialises the TLS layer then forwards to `f_7001a912fc` | I |
| `0x7001a912fc` | fills the TLS version fields, formatting 1.2.12 at `+0x39e` | C |
| `0x7001a91380` | compares two 64-bit fields then calls `f_7001a85f70` | I |
| `0x7001a9158c` | frees pointer fields `+0x10` to `+0x20` and clears them | I |
| `0x7001a915fc` | returns the SSL backend id reached through `+0x2c8` | I |
| `0x7001a916f4` | sets flag `+0x3ee` then dispatches vtable slot `+0x20` | I |
| `0x7001a91724` | reads backend field `+0x28` when flag `+0x3ee` is set | I |
| `0x7001a91764` | looks up a `0x18`-byte entry at `+0x290` and clears its state | I |
| `0x7001a91864` | validates option index via `+0x3f8` else logs unrecognized value | C |
| `0x7001a91914` | destroys object at `+0x18` through slot `+0x88` and frees fields | I |
| `0x7001a91974` | dispatches SSL session slot `+0x80` for object at `+0x1158` | I |
| `0x7001a91a00` | forwards to SSL backend slots `+0x78` and `+0x90` | I |
| `0x7001a91a30` | callocates a `0xb8`-byte object when `+0x1158` is null | I |
| `0x7001a91acc` | frees the array at `+0x16d0` counted by `+0x16c8` | I |
| `0x7001a91b6c` | reads feature bit 5 at `+0x10` and dispatches slot `+0x20` | I |
| `0x7001a91c80` | copies request bytes then dispatches SSL slot `+0x78` | I |
| `0x7001a91f44` | masks the sign bit from its 32-bit argument | I |
| `0x7001a91f50` | masks the sign bit from its 32-bit argument | I |
| `0x7001a91f60` | releases the sub-object at `+0x18` then frees the wrapper | I |
| `0x7001a91fa0` | invokes the callback at `+0x40` and clears the pair at `+0x38` | I |
| `0x7001a92004` | frees the field at `+0x68` then the whole object | I |
| `0x7001a92038` | copies socket fields `+0x1b0`/`+0x1b8`/`+0x1c8`/`+0x620` into `+0x888` | I |
| `0x7001a9207c` | validates five pointers then dispatches the `+0x4c8` slot | I |
| `0x7001a92104` | forwards argument plus 7 and returns a socket error string | I |
| `0x7001a9218c` | initialises `nn::ssl` and reports a failure code | C |
| `0x7001a92200` | peeks pending SSL bytes through nnsslConnectionPeek | C |
| `0x7001a9228c` | queries nnsslConnectionPending and tears down the connection | C |
| `0x7001a9238c` | formats an `nn::ssl` result into a message buffer | C |
| `0x7001a923f8` | runs the TLS handshake after loading the certificate files | C |
| `0x7001a92b28` | reads decrypted bytes from an `nn::ssl` connection | C |
| `0x7001a92bc8` | writes plaintext through nnsslConnectionWrite | C |
| `0x7001a92c68` | tests whether a result code came from module `0x7b` | C |
| `0x7001a92cb0` | destroys the recorded `nn::ssl` connection | C |
| `0x7001a92d08` | destroys the `nn::ssl` context recorded at `+0x100` | C |
| `0x7001a92d64` | imports one certificate file into an `nn::ssl` context | C |
| `0x7001a92e24` | reads a whole file into a new[] buffer via `nn::fs` | C |
| `0x7001a92f04` | imports a certificate file as an `nn::ssl` certificate | C |
| `0x7001a92f94` | imports every file of a certificate directory | C |
| `0x7001a93170` | imports a CA bundle file into the ssl context | C |
| `0x7001a93484` | copies the console proxy setting into a `0xaa`-byte struct | C |
| `0x7001a93558` | converts the system tick into milliseconds and stores it | C |
| `0x7001a93598` | forwards a saved va_list to vfprintf | C |
| `0x7001a935e0` | callocates a `0xb8`-byte buffer and initialises its pointers | I |
| `0x7001a93654` | converts a port to network byte order and stores 16 bits | C |
| `0x7001a9367c` | converts a 32-bit address to network byte order | C |
| `0x7001a936a4` | converts a 16-bit network value to host order | C |
| `0x7001a936ac` | converts a 32-bit network value to host order | C |
| `0x7001a936b4` | translates `x1` bytes through the byte table at `+0xc10` | I |
| `0x7001a936d8` | clamps a flow-control counter against the limit at `+0x0` | I |
| `0x7001a937c8` | adds a window increment clamped with `0x7fffffff` | I |
| `0x7001a93824` | clamps two arguments then selects the matching error code | I |
| `0x7001a93a78` | skips bytes up to a colon within `x1` bytes | I |
| `0x7001a93ac4` | scans bytes whose table entry at `+0xd10` is nonzero | I |
| `0x7001a93af8` | copies `x2` bytes with memcpy and advances the pointer | C |
| `0x7001a93b54` | stores two 32-bit ids and a flag in a 12-byte record | I |
| `0x7001a93b78` | checks a 12-byte frame descriptor for type `0x10` | I |
| `0x7001a93ba4` | clamps the field at `+0x4` to the range 1 to `0x100` | I |
| `0x7001a93bcc` | returns 1 when `x0` plus `0x384` is negative | I |
| `0x7001a93bd8` | queues a 0xf-byte frame and calls `f_7001a995ac` | I |
| `0x7001a93c60` | looks up a stream and rejects ones already closed | I |
| `0x7001a93c94` | submits a frame through `f_7001a93cdc` with zero callbacks | I |
| `0x7001a93cdc` | sends a frame: copies payload and updates session counters | I |
| `0x7001a9411c` | frees the stream list at `+0x8e0` and resets the map | I |
| `0x7001a941f0` | frees the two nodes hanging off the map at `+0x8` | I |
| `0x7001a9422c` | drops the scheduled stream entry at `+0xa8` | I |
| `0x7001a942a0` | walks a list via `+0x88` freeing each entry | I |
| `0x7001a942f0` | resets a priority queue node and its `+0x48` field | I |
| `0x7001a94334` | dispatches on frame type at `+0x1ac` via an 8-entry table | I |
| `0x7001a944c8` | flushes buffered `HEADERS` or DATA through `f_7001a94640` | I |
| `0x7001a94640` | submits a `HEADERS` frame into the outbound queue | I |
| `0x7001a94a7c` | starts a stream, storing id at `+0x78` and flag at `+0x7c` | I |
| `0x7001a94b98` | closes a stream and records its id at `+0x908` | I |
| `0x7001a94d34` | returns the next queued frame or emits a `WINDOW_UPDATE` | I |
| `0x7001a94d9c` | increments the outstanding-frame count then submits a frame | I |
| `0x7001a94e2c` | sends at most `0x64` frames, bounded by both counters | I |
| `0x7001a94ec8` | flushes the pending stream bookkeeping unless `+0x9ab` is set | I |
| `0x7001a94f10` | finds a queued item at `+0x108` or `+0x120` and unlinks it | I |
| `0x7001a94f94` | packs and flushes all queued frames into the write buffer | I |
| `0x7001a95a1c` | handles a `HEADERS` frame for an existing stream | I |
| `0x7001a95e00` | drains the outbound queue until it is empty | I |
| `0x7001a965a0` | applies a `SETTINGS` payload entry by entry | I |
| `0x7001a96aa0` | creates or resets a stream entry after PING or `GOAWAY` | I |
| `0x7001a96f6c` | handles a PING ack and updates the timer at `+0x920` | I |
| `0x7001a97100` | applies a `GOAWAY` to all open streams | I |
| `0x7001a97330` | applies a `RST_STREAM`-style reset to one stream | I |
| `0x7001a973f8` | handles a `HEADERS` frame, creating or reusing the stream | I |
| `0x7001a98de4` | sums `+0x908` and `+0x910` unless the `+0x9ab` bit is set | I |
| `0x7001a98e3c` | formats an error via vsnprintf and records code at `+0x1d8` | C |
| `0x7001a99204` | decodes a `HEADERS` payload then processes it | I |
| `0x7001a99238` | decodes `RST_STREAM` and `PUSH_PROMISE` payloads | I |
| `0x7001a992c4` | decodes a PING frame and validates its stream id | I |
| `0x7001a992f8` | decodes a `WINDOW_UPDATE` frame and applies it | I |
| `0x7001a9932c` | queues a `WINDOW_UPDATE` when the window at `+0x950` runs out | I |
| `0x7001a993c4` | handles a `WINDOW_UPDATE` for a single stream | I |
| `0x7001a99488` | adds a stream window increment clamped at `0x7fffffff` | I |
| `0x7001a99524` | decides whether a pending DATA frame may be sent | I |
| `0x7001a995ac` | copies header name and value pairs into a stream buffer | I |
| `0x7001a996dc` | allocates a `0x98`-byte map node and links it | I |
| `0x7001a99778` | looks up a header field in the table at `+0x850` | I |
| `0x7001a999a0` | matches a range at `+0x0` against a `0x100`-byte slot | I |
| `0x7001a99a04` | returns the stream field `+0xa0` when the stream is open | I |
| `0x7001a99a3c` | validates a stream id and returns its state block | I |
| `0x7001a99aec` | cancels a stream with an error and reports the result | I |
| `0x7001a99bb8` | submits a `SETTINGS` change then verifies the stream | I |
| `0x7001a99c08` | builds a `SETTINGS` frame carrying the new window sizes | I |
| `0x7001a99dc0` | closes the stream at `+0x150` and releases its entry | I |
| `0x7001a99e9c` | tests flag `+0xe5` after flushing via `f_7001a94ec8` | I |
| `0x7001a99f40` | tests flag `+0xe5` after flushing via `f_7001a94ec8` | I |
| `0x7001a99fb8` | sends a `WINDOW_UPDATE` capped at `0x4000` bytes | I |
| `0x7001a9a020` | maps a frame type then starts the matching stream | I |
| `0x7001a9a098` | maps values `0x215` to `0x220` to a category code | I |
| `0x7001a9a104` | drops a stream and zeroes its window at `+0xc0` | I |
| `0x7001a9a194` | cancels a stream with error code 3 | I |
| `0x7001a9a20c` | compares the session flag `+0x9aa` with `+0xb8` | I |
| `0x7001a9a278` | consumes a DATA frame and updates the receive window | I |
| `0x7001a9a34c` | initialises a hash map with `0x100` buckets | I |
| `0x7001a9a39c` | frees the map's first bucket list | I |
| `0x7001a9a3a8` | iterates all buckets of the map freeing entries | I |
| `0x7001a9a420` | clears the map and stores the new bucket count | I |
| `0x7001a9a4ac` | inserts an entry into the hash map, resizing if needed | I |
| `0x7001a9a598` | stores a node at the bucket index from its hash | I |
| `0x7001a9a5f4` | looks up a stream by id in the hash map | I |
| `0x7001a9a638` | looks up a bucket then forwards to its callback | I |
| `0x7001a9a6d8` | forwards to the callback held in `x3` | I |
| `0x7001a9a728` | copies a node then links it with `f_7001a9ce48` | I |
| `0x7001a9a7a0` | initialises a `0x400`-byte buffer at `+0x40` | I |
| `0x7001a9a810` | sets up a `0x400`-byte buffer with a `0x1000` limit | I |
| `0x7001a9a870` | initialises the output buffer at `+0x48` with limit `0x1000` | I |
| `0x7001a9a8dc` | walks the chunk list at `+0x18` freeing each chunk | I |
| `0x7001a9a954` | frees three header buffers then the chunk list | I |
| `0x7001a9a998` | clamps the buffer size at `+0x30` to `+0x440` and `+0x448` | I |
| `0x7001a9a9dc` | frees chunks between the `+0x20` and `+0x28` cursors | I |
| `0x7001a9aac0` | resets the buffer state and stores the new offset | I |
| `0x7001a9ab0c` | packs header name and value pairs into the output buffer | I |
| `0x7001a9b0bc` | writes a header prefix handling the `0x1e` length case | I |
| `0x7001a9b178` | sums the sizes of `x2` entries with a `0x18` stride | I |
| `0x7001a9b1a8` | unpacks an incoming header frame from the read buffer | I |
| `0x7001a9b7d8` | unpacks one header block using the table at `+0xd8` | I |
| `0x7001a9b850` | copies a clamped range out of the buffer at `+0x40` | I |
| `0x7001a9b8a0` | writes one header pair into the frame buffer | I |
| `0x7001a9b944` | tracks the write cursor at `+0xc0` and emits a field | I |
| `0x7001a9ba28` | finalises the header buffer and sets the done flag | I |
| `0x7001a9ba64` | encodes an integer prefix using the 0xf and `0x3f` cases | I |
| `0x7001a9bb78` | writes the Huffman bit mask for the given index | I |
| `0x7001a9bbe4` | decodes a five-bit-prefixed integer and stores the cursor | I |
| `0x7001a9bcdc` | dispatches Huffman table lookups by symbol through a `0x19` table | I |
| `0x7001a9c9e4` | converts a header field to its Huffman-coded form | I |
| `0x7001a9cc34` | writes a string length prefix handling the `0x7e` boundary | I |
| `0x7001a9cd64` | allocates a copy of `x1` plus `0x28` bytes | I |
| `0x7001a9cde4` | allocates and copies a header name and value pair | I |
| `0x7001a9ce48` | increments the counter at `+0x20`, skipping the store on overflow | I |
| `0x7001a9ce60` | decrements the `+0x20` refcount and calls `f_7001a9a6d8` when zero | I |
| `0x7001a9ce9c` | grows a buffer to max(half, `x1`) and allocates it via `f_7001a9a700` | I |
| `0x7001a9cf34` | frees the buffer at `+0x0` and clears the owner pointer | I |
| `0x7001a9cf68` | initialises a base/size range struct from `x1` and `x1`+`x2` | I |
| `0x7001a9cf8c` | bounds-checks `x2`/`x3` and `x1`/`x4`, then calls `f_7001a9d03c` | I |
| `0x7001a9d03c` | allocates a `0x30`-byte node, stores it at `+0x0` and inserts it | I |
| `0x7001a9d0b0` | compares `+0x38` with `x1` then rehashes via `f_7001a9d03c` and `f_7001a9d144` | I |
| `0x7001a9d144` | walks the bucket list at `+0x0` freeing each node with `f_7001a9a6c4` | I |
| `0x7001a9d1a0` | sums (`+0x20` minus `+0x18`) across the node list and returns the total | I |
| `0x7001a9d1cc` | iterates nodes at `+0x8` calling `f_7001a9d258` and `f_7001a93af8` | I |
| `0x7001a9d258` | finds the first non-empty bucket at `+0x8` and allocates via `f_7001a9d03c` | I |
| `0x7001a9d2f4` | scans buckets until `+0x10` differs from `+0x20`, calling `f_7001a9d258` | I |
| `0x7001a9d350` | scans buckets comparing `+0x10` with `+0x20` and calls `f_7001a9d258` | I |
| `0x7001a9d3a4` | walks nodes freeing each with `f_7001a9a6c4`, bounded by the `+0x30` count | I |
| `0x7001a9d448` | reports whether the first node's `+0x18` range is non-empty | I |
| `0x7001a9d46c` | decodes bytes against the table at `+0x890`, consuming 7 bits each | I |
| `0x7001a9d4a8` | large byte decoder using the `+0x890` table, writing `0x100` at `+0x0` | I |
| `0x7001a9d7dc` | indexes `0x30`-byte records at `+0x898` then tail-calls `f_7001a9dc20` | I |
| `0x7001a9d940` | pushes `x1` onto the list at `+0x8` or `+0x90` and increments `+0x10` | I |
| `0x7001a9d964` | pops the head node via its `+0x88` link and decrements `+0x10` | I |
| `0x7001a9d994` | packs the frame length big-endian then type and flags via `f_7001a9367c` | I |
| `0x7001a9d9d8` | unpacks a frame header: 24-bit length, type, flags and stream id | I |
| `0x7001a9da2c` | initialises a frame header: length, stream id, type, flags, reserved | I |
| `0x7001a9da44` | initialises a `HEADERS` frame (type 1) with flags `x1` and stream `x2` | I |
| `0x7001a9da8c` | frees the buffer at `+0x28` via `f_7001a9a6c4` | I |
| `0x7001a9daac` | initialises a `PRIORITY` frame (type 2) copying `x2` into `+0x10` | I |
| `0x7001a9dadc` | initialises a `RST_STREAM` frame (type 3) with error code `x2` | I |
| `0x7001a9db00` | initialises a `SETTINGS` frame (type 4) of length 3*`x3` | I |
| `0x7001a9db28` | frees the payload buffer at `+0x18` via `f_7001a9a6c4` | I |
| `0x7001a9db38` | frees the buffer at `+0x18` through `f_7001a9a6c4` | I |
| `0x7001a9db48` | initialises a PING frame (type 6, length 8) with data pointer `x2` | I |
| `0x7001a9db80` | initialises a `GOAWAY` frame (type 7) with id and error code | I |
| `0x7001a9dba8` | frees the `+0x18` buffer of a frame via `f_7001a9a6c4` | I |
| `0x7001a9dbb8` | initialises a `WINDOW_UPDATE` frame (type 8) with increment `x3` | I |
| `0x7001a9dbe4` | subtracts 1 from `x1` when the `PADDED` bit at `+0xd` is set | I |
| `0x7001a9dc00` | initialises a type 0 frame header with flags `x1` and stream `x2` | I |
| `0x7001a9dc24` | frees the pointer at `+0x10` first slot via `f_7001a9a6c4` | I |
| `0x7001a9dc40` | frees the pointer at `+0x10` second slot via `f_7001a9a6c4` | I |
| `0x7001a9dc5c` | returns 5 when bit 5 of `x0` is set, otherwise 0 | I |
| `0x7001a9dc6c` | chooses the frame type from flags bit `0x20` and dispatches to helpers | I |
| `0x7001a9dd24` | writes the frame flags byte, OR-ing `0x80` when `x20+0x8` is set | I |
| `0x7001a9dd6c` | packs a frame header using the `+0xd` flags and `+0x20` length | I |
| `0x7001a9de78` | decodes a frame length and type byte then tail-calls `f_7001a93b54` | I |
| `0x7001a9deb8` | dispatches to `f_7001a9de78` or `f_7001a93b68` on bit 5 of `+0xd` | I |
| `0x7001a9def4` | consumes 9 header bytes from `+0x18` then unpacks via `f_7001a9de78` | I |
| `0x7001a9df48` | consumes 9 header bytes then stores the payload length at `+0x20` | I |
| `0x7001a9df94` | reads a 32-bit value with `f_7001a936ac` into `+0x10` | I |
| `0x7001a9dfbc` | pads a frame to its remaining length via `f_7001a9e02c` | I |
| `0x7001a9e02c` | writes 32-bit values in a loop through `f_7001a93654` | I |
| `0x7001a9e094` | reads a 16-bit then a 32-bit field into `+0x0` and `+0x4` | I |
| `0x7001a9e0d0` | allocates a buffer sized by `x3`/3 and fills it via `f_7001a936a4` | I |
| `0x7001a9e198` | advances `+0x18` by 4 then packs a frame via `f_7001a9dd6c` | I |
| `0x7001a9e228` | reads a stream id into `+0x28` and clears the `+0x18` range | I |
| `0x7001a9e25c` | consumes 9 header bytes then unpacks the payload via `f_7001a93af8` | I |
| `0x7001a9e2a4` | copies `x1`'s first 8 bytes into `+0x10` | I |
| `0x7001a9e2b0` | consumes 9 header bytes then packs via `f_7001a9d1cc` | I |
| `0x7001a9e330` | reads two 32-bit fields into `+0x10` and `+0x14` | I |
| `0x7001a9e380` | consumes 9 header bytes and stores the frame length at `+0x20` | I |
| `0x7001a9e3cc` | reads a stream id with `f_7001a936ac` into `+0x10` | I |
| `0x7001a9e3f8` | consumes 9 bytes then packs header fields with `f_7001a9d1cc` | I |
| `0x7001a9e468` | writes a 16-byte pair and a derived range at `+0x10` | I |
| `0x7001a9e484` | pads a frame to its remaining length with `f_7001a93af8` | I |
| `0x7001a9e538` | unpacks a settings array from `+0x10`, allocating via `f_7001a9a6b4` | I |
| `0x7001a9e65c` | allocates `x1`*8 bytes and copies the block with memcpy | I |
| `0x7001a9e6b8` | allocates and copies `x2` entries using memcpy and `f_7001a936b4` | I |
| `0x7001a9e824` | validates that `x1` opcode entries all fall in the range 2..8 | I |
| `0x7001a9e8b0` | large unpack routine: memsets state then fills up to `0x200` bytes | I |
| `0x7001a9f08c` | tests bits of `+0xe2` and returns whether mask 0xb equals 1 | I |
| `0x7001a9f13c` | checks flag bit 5 at `+0xe2` and the window size at `+0xe0` | I |
| `0x7001a9f1f8` | returns 0 when the `+0x40`/`+0x48` sequence check holds | I |
| `0x7001a9f228` | adds `x1` to `+0x48` and reports whether it passed `+0x40` | I |
| `0x7001a9f25c` | sets shut flags at `+0xe2` based on the frame type at `x1+0xc` | I |
| `0x7001a9f350` | sets the `+0xe2` mask `x2` and returns 1 | I |
| `0x7001a9f3a0` | scans `x1` string bytes, then zeroes and sizes the result struct | I |
| `0x7001a9f418` | frees the buffer at `+0x8` and clears the caller's pointer | I |
| `0x7001a9f444` | grows the array at `+0x0` when `+0x10` and `+0x18` are full | I |
| `0x7001a9f4d8` | sift-down from index `x20`-1 with parent index (`x20`-1)>>1 | I |
| `0x7001a9f550` | returns the first array element when the `+0x10` count is non-zero | I |
| `0x7001a9f56c` | pops the last array entry into slot 0 and reheapifies via `f_7001a9f5a8` | I |
| `0x7001a9f5a8` | sift-down loop with child index 2*`x20`+1, tail-calling `f_7001a9f4d8` | I |
| `0x7001a9f710` | calls `f_7001a9a4a0` and `f_7001a9f404` with six arguments | I |
| `0x7001a9f7d4` | orders two entries by `+0x48` and `+0x58` then tail-calls `f_7001a9f418` | I |
| `0x7001a9f810` | ORs `x1` into the flag byte at `+0xe5` | I |
| `0x7001a9f820` | walks the sibling list at `+0x70` calling `f_7001a9f64c` on each node | I |
| `0x7001a9f8b8` | stores `x1` at `+0xd0` and re-walks the `+0x70` list via `f_7001a9f64c` | I |
| `0x7001a9f9a4` | stores `x1` at `+0xa8` then runs `f_7001a9fc48` on the `+0x70` list | I |
| `0x7001a9f9d8` | clears flag bits 0xc at `+0xe4` and calls `f_7001a9fe74` | I |
| `0x7001a9fa1c` | ORs `x1` into `+0xe4` then calls `f_7001a9fe74` | I |
| `0x7001a9fa5c` | clears bits `x1` at `+0xe4` and tail-calls `f_7001a9fc48` | I |
| `0x7001a9fa88` | tests `+0xa8` together with the 0xc flags at `+0xe4` | I |
| `0x7001a9faa8` | returns bit 2 of `+0xe4` when `+0xa8` is non-zero | I |
| `0x7001a9fac4` | adds `x1` and subtracts `x2` from the counter at `+0xbc` | I |
| `0x7001a9faf0` | adds `x1` and subtracts `x2` from the counter at `+0xcc` | I |
| `0x7001a9fb1c` | sets `+0xdc` to 2 and clears bit 0 of `+0xe4` | I |
| `0x7001a9fb34` | walks the `+0x70` parent chain looking for `x1` | I |
| `0x7001a9fb54` | swaps `+0xd8` weights between two nodes and re-attaches the `+0x78` list | I |
| `0x7001a9fc00` | fires the pending `+0xe6` callback with `f_7001a9f64c` then `f_7001a9fc48` | I |
| `0x7001a9fc48` | walks the `+0x78` list clearing `+0xe6` and calling `f_7001a9f444` | I |
| `0x7001a9fcdc` | adds `x1`'s weight to `+0xd8` and appends `x1` to the `+0x78` list | I |
| `0x7001a9fd08` | unlinks all children at `+0x78`, subtracting their `+0xd0` weights | I |
| `0x7001a9fe74` | walks the `+0x70` parents clearing closed-stream state via `f_7001a9f64c` | I |
| `0x7001a9feec` | adds the `+0xd8` weights of two nodes then calls `f_7001a9fc48` | I |
| `0x7001a9ffc0` | adds `x1`'s `+0xd0` weight then relinks and calls `f_7001a9fc48` | I |
| `0x7001aa003c` | unlinks a node from its `+0x80`/`+0x88` neighbours then calls `f_7001a9fe74` | I |
| `0x7001aa00b4` | tests the `+0x70`/`+0x78`/`+0x80`/`+0x88` links for emptiness | I |
| `0x7001aa00e4` | advances through entries while `+0xa8` and the 0xc flags stay clear | I |
| `0x7001aa0148` | allocates and packs a frame using `f_7001a9e6b8` and `f_7001a9da44` | I |
| `0x7001aa02dc` | validates `x3` against `x2` then builds a `PRIORITY` frame via `f_7001a9daac` | I |
| `0x7001aa03c4` | rejects a negative `x3` then submits via `f_7001a93c60` and `f_7001a996dc` | I |
| `0x7001aa048c` | checks the `+0x9aa` flag then tail-calls `f_7001aa0148` | I |
| `0x7001aa055c` | allocates a `0x98`-byte outbound item and initialises a frame header | I |
| `0x7001aa0614` | validates `SETTINGS` entries with `f_7001a9e824` then packs via `f_7001a9e02c` | I |
| `0x7001aa068c` | returns `x8+0x310` when `x0` is at most `0x12600` | I |
| `0x7001aa06a8` | locks the mutex at `+0x528` and reads the `+0x548` field | C |
| `0x7001aa0710` | allocates a `0x1f0`-byte thread object and creates the thread | C |
| `0x7001aa0878` | destroys the thread, frees `+0x1d0` and the `0x1f0`-byte object | C |
| `0x7001aa09e4` | sets state 2, signals an event and waits for the thread | C |
| `0x7001aa0ad4` | locks the mutex and aborts when the object is uninitialised | C |
| `0x7001aa0b38` | searches the hash list at `+0x0` for the key in `x9` | I |
| `0x7001aa0b8c` | locks, looks up via `f_7001aa0b38`, signals the event and unlocks | C |
| `0x7001aa0c08` | decrements the `+0x4f4` refcount, signals and waits for the thread | C |
| `0x7001aa0d48` | checks `x0`'s first field then runs a long body calling `f_7001b1ced0` | I |
| `0x7001aa1d10` | copies the 4-byte and pointer fields at `+0xf98` into `x0` | I |
| `0x7001aa1d30` | copies the fields at `+0xf80` into `x0` (`+0x4`, `+0x8`, `+0x10`) | I |
| `0x7001aa2c30` | calls `f_7001adddf0`(1,1) when `f_7001ad9590` returns non-null | C |
| `0x7001aa2c90` | returns 0 when `f_7001ad9590` yields null, else the result | C |
| `0x7001aa2cd0` | calls `f_7001addc80`(1,1) when `f_7001ad9590` returns non-null | C |
| `0x7001aa3470` | compares the MIDI status byte (`x20`>>24)&`0x1f` with 6 | C |
| `0x7001aa34e0` | reads `LD64[x0]`&`0x1f000000` then calls `f_7001aad110` | C |
| `0x7001aa4370` | walks the substream list at `+0xc0` calling `f_7001aa4180` | I |
| `0x7001aa4470` | clamps a float, calls log2f and tail-calls `f_7001ae45b0` | I |
| `0x7001aa6430` | loops over the `+0x1d8` count calling `f_7001aa6210` with 0 | I |
| `0x7001aa6480` | loops over the `+0x1d8` count calling `f_7001aa64d0` with 0 | I |
| `0x7001aa75c0` | zeroes the `+0xda8`..`+0xdc8` block and sets default float constants | I |
| `0x7001aa82f0` | reads a float at `x1+0x8` and calls `f_7001aad500` | I |
| `0x7001aa8460` | compares the floats at `x1+0x0` and `x1+0x4` against zero | I |
| `0x7001aa8610` | applies expf and calls `f_7001aad500` and `f_7001acdba0` | I |
| `0x7001aa8c70` | advances the counter at `x19+0xc` and calls `f_7001adfab0` | I |
| `0x7001aa9d30` | memsets `0x200` bytes at `+0x828` then calls `f_7001aa9f90` | I |
| `0x7001aaa450` | copies the `+0x50` field into the caller's out pointer `x23` | I |
| `0x7001aabce0` | computes modulo of the `+0x7d8` period and dispatches to `f_7001aad9d0` | I |
| `0x7001aabda0` | checks the `+0x1868` table count and calls `f_7001aa31d0` | I |
| `0x7001aac0b0` | sets flag `0x100000` at `+0x10` when `x1` is non-zero | I |
| `0x7001aac1f0` | sets flag `0x80000` at `+0x10` when `x1` is non-zero | I |
| `0x7001aac410` | stops a voice via `f_7001adb980` after the `f_7001ad96d0` guard | C |
| `0x7001aad110` | checks the `+0x1868` table count then calls `f_7001addf40` | I |
| `0x7001aad1b0` | checks the `+0x1868` count and calls `f_7001addfe0` | I |
| `0x7001aad9d0` | iterates the `+0xbb0` list calling `f_7001aadf60` | I |
| `0x7001aadbc0` | checks the `+0x1868` count then calls `f_7001addbf0` | I |
| `0x7001aadc70` | guards on the `+0x1868` table then runs `f_7001ada4a0` | I |
| `0x7001ab09a0` | copies the block at `x1+0xae0` with memcpy and processes it | I |
| `0x7001ab3390` | memsets 6 entries at `+0x888` and calls `f_7001adf880` | I |
| `0x7001ab3470` | branches on `+0x880`==1 and dispatches through `f_7001ab34e0` | I |
| `0x7001ab36b0` | calls `f_7001aa1e70`(1) and tail-calls `f_7001ab36e0` when `+0x880` | I |
| `0x7001ab3900` | calls `f_7001aa1e70`(1) then `f_7001ab3940` when `+0x880` is set | I |
| `0x7001ab3a60` | guards on `+0x880` then calls `f_7001aa1e70` and runs a long body | I |
| `0x7001ab4db0` | reads the flag at `x1+0x4` then calls `f_7001ad3f50` | I |
| `0x7001ab5270` | queries parameter `0x35` via `f_7001aa7f20` and clamps to 1.0f | I |
| `0x7001ab55e0` | reads parameter 9 via `f_7001aa7f20` and applies powf(20.0) | I |
| `0x7001ab5880` | reads parameter 3 via `f_7001aa7f20` and applies powf | I |
| `0x7001ab5a40` | one-time initialiser guarded by `__cxa_guard_acquire` calling `f_7001ab5de0` | I |
| `0x7001ab5dc4` | fills `0x30` bytes with the `0x0001000100010001` pattern | I |
| `0x7001ab5de0` | initialises default state: zeroes fields and stores float constants | I |
| `0x7001ab5e70` | long routine calling `f_7001addf40`/`f_7001addfe0` and `f_7001b32a60` | I |

</details>
<details>
<summary><code>0x7001ac0000</code> to <code>0x7001afffff</code> · 118 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001ac5dc0` | frees the `+0x890` object then checks the `+0x880` flag | I |
| `0x7001ac6fd0` | synthesises a waveform with cosf and powf over the `+0x880` state | I |
| `0x7001ac7d50` | clears `0x10`-byte hash slots keyed by bytes of `x1` | I |
| `0x7001ac7d9c` | returns the `+0x10` object, freeing it via `f_7001adf960` | I |
| `0x7001ac7de0` | frees the object returned by `f_7001ac7d9c` | I |
| `0x7001ac7e10` | iterates the `+0x10` entries checking characters against `0x0a` | I |
| `0x7001ac7f80` | parses the token at index `x2`, comparing a byte with `0x5b` | I |
| `0x7001ac82e8` | calls six sub-initialisers then `f_7001ac95cc`, storing `+0xa708` | I |
| `0x7001ac862c` | zeroes the `+0x8298`/`+0x83d8`/`+0x84f8` blocks taken from `+0xc10`/`+0xc18` | I |
| `0x7001ac8b30` | walks the tables at `+0xa708` and `+0xb790` calling `f_7001ac8c54` | I |
| `0x7001ac8c54` | applies expf to the `+0x30` block through an indirect call | I |
| `0x7001ac8f70` | walks the `+0xb210` table calling `f_7001ac99b0` | I |
| `0x7001ac91fc` | initialises a vtable object with a 1.0f pair at `+0x30` | I |
| `0x7001ac9238` | computes powf on the float at `+0x20`, clamped at 20.0 | I |
| `0x7001ac9300` | initialises the object from the vtable pointer at `+0xc38` | I |
| `0x7001ac93e4` | initialises the object from the vtable pointer at `+0xc40` | I |
| `0x7001ac94c0` | initialises the object from the vtable pointer at `+0xc48` then dispatches | I |
| `0x7001ac99b0` | walks the `+0x1a18` linked list calling `f_7001ac99e0` | I |
| `0x7001ac99e0` | memsets a `0x150`-byte struct and rebuilds it via `f_7001ad3f7c` | I |
| `0x7001aca430` | indexes `0x50`-byte slots by `x1`&3 then tail-calls `f_7001aca5e0` | I |
| `0x7001aca5e0` | renders a slot between `f_7001b1ced0` and `f_7001b1cee0` using `f_7001aca770` | I |
| `0x7001acab50` | resets a voice: clears `+0xad` flags and zeroes `+0x19a`..`+0x1d8` | I |
| `0x7001acad20` | recurses over the `+0xd38` children then tail-calls `f_7001ae44a0` | I |
| `0x7001acad70` | recurses over `+0xd38` children passing `x1` then tail-calls `f_7001ae45f0` | I |
| `0x7001acadc0` | recurses over `+0xd38` children then forwards to `f_7001ae45f0` | I |
| `0x7001acae10` | recurses over the `+0xd38` children then tail-calls `f_7001ae4700` | I |
| `0x7001acae60` | recurses over `+0xd38` children passing `x1` to `f_7001ae4700` | I |
| `0x7001acaeb0` | visits children through `f_7001acad20`/`f_7001acae10` and `f_7001ae44a0` | I |
| `0x7001acb1f0` | stores `x0` into `+0xc70` and clears 3*`x19` entries | I |
| `0x7001acb280` | zeroes the `+0xb08`/`+0xa60` roots and frees `+0x918` | I |
| `0x7001acc3b0` | seeks a bank start via `f_7001b1dfb0`, logging through `f_7001acc1f0` | I |
| `0x7001acc450` | returns 1 when `x0`+`x1` is at least `x2` | I |
| `0x7001acc470` | compares a name with strcmp between `f_7001b1ced0` and `f_7001b1cee0` | I |
| `0x7001acc5c0` | formats a numeric string via `f_7001ac7d50` then `f_7001acc640` | I |
| `0x7001accab0` | splits a path with strrchr then calls `f_7001aa1e70` | I |
| `0x7001acce20` | tail-calls qsort over `LD32[x0]` entries of 8 bytes | I |
| `0x7001acce40` | three-way compare of two 32-bit keys, returns -1/0/1 | I |
| `0x7001acd150` | walks audio handles calling `f_7001adcf10`, `f_7001add0a0`, `f_7001ad96d0` | I |
| `0x7001ace760` | accumulates audio over `0x2400` elements with `f_7001b1cf40` conversion | H |
| `0x7001acec90` | processes sample blocks: `f_7001ace760` then `f_7001acdf00`, `0x2400` stride | I |
| `0x7001acf0b0` | parses signed numeric text, stores scaled value at `+0xdb0` | I |
| `0x7001acf1c4` | indexes `0x228`-byte record table and clears field `+0xc` | H |
| `0x7001ad19e4` | tests flag bytes at `+0x88`/`+0xd8`/`+0x128`/`+0x178`, returns 0xd/0xe | I |
| `0x7001ad1af0` | rebuilds the modulation mapping array with memmove | I |
| `0x7001ad1e10` | moves mapping records with memmove using count at `+0xc` | I |
| `0x7001ad5588` | checks two name strings then calls `f_7001ad9350` for `+0x218` | I |
| `0x7001ad5f10` | parses playlist spec string via strchr/strcmp and mode byte `+0x5` | C |
| `0x7001ad6050` | resets stream state: memset, stores 1 at `+0xcf0`, tail `f_7001ad63fc` | C |
| `0x7001ad62d0` | clears `+0x14` and `+0xc`, calls `f_7001ad7e90` on `+0x38` | I |
| `0x7001ad6300` | stores vtable pointer at +0 then tests `LD32[x1+0x60]` | I |
| `0x7001ad63d8` | destructor: calls `f_7001ad6300` then frees the object | C |
| `0x7001ad6ae0` | copies name with `f_7001ad9350` then splits at backslash | C |
| `0x7001ad6bc0` | parses backslash-separated path parts with strchr and strcmp | C |
| `0x7001ad71d0` | installs vtable then tail-dispatches callback at `+0x628` | I |
| `0x7001ad7208` | destructor: calls `f_7001ad71d0` then frees the object | C |
| `0x7001ad7754` | installs vtable then tail-dispatches callback at `+0x628` | I |
| `0x7001ad7788` | destructor: calls `f_7001ad7754` then frees the object | C |
| `0x7001ad828c` | advances buffer pointer at `+0x10` by arg, clears `+0xf64` | I |
| `0x7001ad8360` | computes an angle with atan2f over the `+0x984` table | C |
| `0x7001ad8550` | converts a level with log10f using the `+0x984` table | C |
| `0x7001ad8d20` | computes magnitude: log2f, fused multiply-add, square root | C |
| `0x7001ad8fb0` | looks up `0x8c`-stride record and stores value at `+0xd18` | I |
| `0x7001ad9090` | formats a message with vsnprintf into a stack buffer | C |
| `0x7001ad9180` | formats a log message with vsnprintf via sink `+0x928` | C |
| `0x7001ad9270` | formats a log message with vsnprintf from varargs | C |
| `0x7001ad9350` | bounded string copy: strncpy then NUL at length-1 | C |
| `0x7001ad9380` | copies a string only when strlen fits the limit | C |
| `0x7001ad93f0` | formats a message from a built va_list with vsnprintf | C |
| `0x7001ad9490` | returns text after the last backslash using strrchr | C |
| `0x7001ad9560` | validates handle then reports stop of an inactive handle | I |
| `0x7001ad9af0` | returns `LD32[x0+0x4]` masked by `0x240` from `f_7001aa5d60` | I |
| `0x7001ad9b10` | dispatches on object type bits 24..28 to two tail handlers | I |
| `0x7001ad9b50` | range-checks `LD16[x8+0x1d8]` then calls `f_7001aa5d60` | I |
| `0x7001ada4a0` | tests type bits `0x1f000000` then calls `f_7001aadc70` recursively | I |
| `0x7001adc2c0` | handle equality test: returns 1 only when `x0` equals `x1` | I |
| `0x7001adc620` | dispatches on object type bits 24..28 to concrete handlers | I |
| `0x7001adcf10` | dictionary lookup by name with 1.0f default, six helpers | I |
| `0x7001addf40` | tests type bits and `+0xd71` flag then calls `f_7001aad110` | I |
| `0x7001ade600` | computes a value from table entries via `f_7001ad8fb0` and `f_7001ad8350` | I |
| `0x7001adf270` | walks the `+0xd40` linked list calling `f_7001ae3c80` per node | I |
| `0x7001adf2d0` | walks the `+0xd40` list calling `f_7001ae4250`, returns 1 on match | I |
| `0x7001adf370` | finds the list node whose type bits match `x9` | I |
| `0x7001adfc60` | lowercases a NUL-terminated string in place with tolower | C |
| `0x7001adfdb0` | copies at most `x2` chars, lowercasing each with tolower | C |
| `0x7001ae0340` | reads four global accessors and stores the result at `+0x304` | I |
| `0x7001ae0750` | resets stream: memset `0x218` bytes at `+0xdb8`, clears flags | C |
| `0x7001ae0808` | queries name via `f_7001ad5930` and compares, returns boolean | I |
| `0x7001ae11d0` | same name query path then clears flag byte `+0x408` | I |
| `0x7001ae1248` | issues an `f_7001aa1e70` command on object `+0x290` with three args | I |
| `0x7001ae13f4` | starts playlist at `+0x78`, clears a flag when it succeeds | I |
| `0x7001ae1424` | matches name at `+0x3f0` with strncmp when `+0x400` is 1 | C |
| `0x7001ae148c` | follows `+0x68`, `+0xdd8`, `+0x1190` and adds `0x59e0` | I |
| `0x7001ae15ec` | calls `f_7001ac7d20` with FNV seed `0x811c9dc5` then logs | I |
| `0x7001ae1fd0` | increments a counter indexed by `x0` in the array at `+0xe28` | I |
| `0x7001ae29d0` | frees and clears the pointer at `+0xd28`, tail `f_7001b1cee0` | I |
| `0x7001ae45b0` | memsets a `0xff` bitmap at `+0xdf8` sized from `+0xd20` | C |
| `0x7001ae7020` | fills a 1.0f constant block then dispatches virtually | I |
| `0x7001ae92b0` | reads `LD64[x0+0x8]` then calls `f_7001b1dcd0` and `f_7001b1cfe0` | I |
| `0x7001ae9928` | runs `StandardAllocator` teardown when the flag byte +0 is set | C |
| `0x7001ae9940` | gets the current thread id and scales it by `0x3e8` | C |
| `0x7001ae9970` | allocates `0x20` bytes and initializes a recursive mutex | C |
| `0x7001ae99c0` | try-locks the mutex, returns 0 when the lock was taken | C |
| `0x7001ae99e0` | locks the mutex and returns whether this thread holds it | C |
| `0x7001ae9a10` | unlocks the mutex and returns 1 | C |
| `0x7001ae9a30` | vtable slot 986: allocates `0x4000` bytes then tail `f_70000001d0` | I |
| `0x7001ae9b00` | sets six render parameters then tail-calls `f_7001af89c0` | I |
| `0x7001ae9ef0` | fills a parameter block with `0x3dcc0000` and calls `f_7001af9110` | I |
| `0x7001ae9f80` | reads the pointer at `+0x1f0` and remaps its bits, returns 0/1 | I |
| `0x7001ae9fd0` | checks `x19`/`x1`/`x6` then calls `f_7001b0b090` and `f_7001aa2b80` | I |
| `0x7001aeab7c` | table lookup: index x-1 into byte table `+0x836`, scale 4 | I |
| `0x7001aeb8f0` | large voice update under lock `f_7001b10184` with `f_7001b43750` | I |
| `0x7001af19d0` | large helper over the `x1` struct; only calls `f_7001b43338` | I |
| `0x7001af3d40` | adds the `+0x124` table offset to `x1` then calls `f_7001b43338` | I |
| `0x7001af43e0` | adds the `+0x124` table offset to `x1` then calls `f_7001b43338` | I |
| `0x7001af4a80` | walks the `+0x124` table under lock 2, calls `f_7001b43338` | I |
| `0x7001af5ab0` | tail-dispatches the callback at `+0x620` with selector `0x13` | I |
| `0x7001af5d2c` | locks mutex 2, zeroes a `0x18`-byte struct, then unlocks | I |
| `0x7001af69a0` | under mutex 2 runs a huge dispatch on the `x19` sign bit | I |

</details>
<details>
<summary><code>0x7001b00000</code> to <code>0x7001b3ffff</code> · 106 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001b09a70` | writes three 32-bit zeros at `x1` then walks `0x40`-byte records | I |
| `0x7001b09e00` | forwards to `f_7001b09e24` and returns its result | I |
| `0x7001b0a160` | counts set bits of `+0x18` when `+0x39` is set, calls `f_7001b0a840` | I |
| `0x7001b0a270` | population count of `+0x18` added to a base, calls `f_7001b0acd0` | I |
| `0x7001b0a380` | divides (`x1` - count - `+0x28`) by the element size `+0x18` | I |
| `0x7001b0a3b0` | returns `LD32[x1-4]` only when the flag `+0x39` is set | I |
| `0x7001b0f330` | voice update under lock ending in tail `f_7001b0fdc0` | I |
| `0x7001b0fdc0` | vtable slot 987: fills a `0x30`-byte block, memset | I |
| `0x7001b100e0` | copies `+0x28` to `+0x20` and sets state `+0x38` to 1 | I |
| `0x7001b10100` | signals and waits on the event pair at `+0xfe8` | C |
| `0x7001b10184` | acquires the synth lock for current thread id, checks `+0x998` | C |
| `0x7001b102a0` | computes half the ring gap (`+0x30` minus `+0x28`) then resets | I |
| `0x7001b103cc` | checks state +0 is 2 then updates under the lock | I |
| `0x7001b104fc` | same state-2 gate then lock and update sequence | I |
| `0x7001b1c2a0` | voice conversion under lock 0 calling `f_7001b43338` | I |
| `0x7001b1cef0` | loads the float at `+0xfd4`/`+0xfdc` and converts to integer | I |
| `0x7001b1cf10` | loads the float at `+0xfe0`/`+0xfe4` and converts to integer | I |
| `0x7001b1cf70` | range-checks bytes `+0x27`/`+0x29`, returns `x1` or -1 | I |
| `0x7001b1df90` | returns constant 1 | I |
| `0x7001b1dfb0` | returns constant 1 | I |
| `0x7001b201b0` | iterates `0x50`-byte voice slots under lock, calls `f_7001b43338` | I |
| `0x7001b21620` | returns constant 3 | I |
| `0x7001b24af0` | resolves slot `+0x12c` then updates the voice under lock | I |
| `0x7001b25360` | voice parameter update under lock, stores at `+0x994` | I |
| `0x7001b271a0` | returns 1 when bytes `+0x150` and `+0x151` are both zero | I |
| `0x7001b27bc0` | fills a 16-byte entry tagged `0x3167` with arg and flags | I |
| `0x7001b27f80` | guarded static init writing 0xb into the object at `+0x360` | C |
| `0x7001b283a0` | guarded static init of the object at `+0x368` with tag `0x14` | C |
| `0x7001b28b60` | guarded static init of the object at `+0x370` with tag `0x14` | C |
| `0x7001b29320` | guarded static init of the object at `+0x348`, clears `+0xd8` | C |
| `0x7001b29430` | guarded static init writing 0xf, stores at `+0x5c0` | C |
| `0x7001b29610` | builds a type`-0x18` object and stores the argument at `+0x100` | I |
| `0x7001b2a360` | guarded static init of the object at `+0x400`, clears `+0x228` | C |
| `0x7001b2a4e0` | guarded static init of the object at `+0x410`, clears `+0x2d0` | C |
| `0x7001b2a660` | guarded static init of the object at `+0x418`, clears `+0x378` | C |
| `0x7001b2a7e0` | guarded static init of the object at `+0x340`, clears `+0x560` | C |
| `0x7001b2a9d0` | guarded static init of the object at `+0x350`, clears `+0x28` | C |
| `0x7001b2aa80` | guarded static init of the object at `+0x358` with tag 2 | C |
| `0x7001b2ab40` | builds a type-9 effect instance with `0x3167` table refs | I |
| `0x7001b2ada0` | builds a type-6 effect object, stores the argument at `+0x50` | I |
| `0x7001b2b050` | builds a type-7 effect object, stores the argument at `+0x60` | I |
| `0x7001b2b190` | builds a type-4 object, sets flags `+0x2c`/`+0x3c` | I |
| `0x7001b2b200` | builds a type-4 object from the table entry at `+0x1b8` | I |
| `0x7001b2b270` | builds a type-4 object from `+0x1c0`, arg at `+0x30` | I |
| `0x7001b2b340` | memsets `0x280` bytes and clears the mp3 waveform header | C |
| `0x7001b2b380` | opens an external waveform: `f_7001b2d200` then `f_7001b2b3e0` | I |
| `0x7001b2b870` | walks the `+0xa38` list setting flag bit 2 at `+0x18` | I |
| `0x7001b2b8c0` | parses an MP3 frame header: `x2` `0x28`, bytes `0xff` `0xfb` | C |
| `0x7001b2bf90` | finds the entry at `+0x440` by id, stores result at `+0x4c8` | I |
| `0x7001b2cf30` | scans five 16-byte slots at `+0x948` for handle `x0` | I |
| `0x7001b2cf70` | validates the handle with `f_7001aa1d00` then scans `+0x948` slots | I |
| `0x7001b2d0c0` | registers callback `x0` in the slot table at `+0xd00` by index | I |
| `0x7001b2d150` | matches an event code against fields `+0x20`/`+0x24` of table `+0xcc0` | I |
| `0x7001b2d820` | parses text into a scaled 32-bit value stored at `+0x78` | I |
| `0x7001b2d920` | parses text into an integer then divides it as float | I |
| `0x7001b2df60` | advances the MIDI byte cursor, handles `0xf0`/`0xff` via `f_7001b2da20` | C |
| `0x7001b2e240` | decodes a MIDI variable-length delta, stores it at `+0x10` | I |
| `0x7001b2e2a0` | drives the MIDI event loop by calling `f_7001b2df60` | I |
| `0x7001b2e3e0` | reads the MIDI buffer window then calls `f_7001b2e2a0` and `f_7001b2b870` | I |
| `0x7001b2e840` | loads three fields from `x1`, advances `+0x18`, tail `f_7001b2e3e0` | I |
| `0x7001b2e8e0` | indexes `0x18`-byte records with `x0` clamped to at least `0x10` | I |
| `0x7001b2ec40` | frees the pointer at `+0xf30` then formats into buffer `+0xa3e` | C |
| `0x7001b2f3d0` | detaches stream, clears `+0xd68`/`+0xd71`, bumps refcount `+0x4c` | I |
| `0x7001b2f400` | frees a stream: resets `+0x8`, `+0x55e8`, `+0x5770` then frees | I |
| `0x7001b2f540` | initializes the stream node at `+0x7d0` with memset and list helpers | I |
| `0x7001b2f950` | initializes stream buffers at `+0x55e8` and `+0x5770` | I |
| `0x7001b2fb10` | dispatches a stream chunk: `f_7001b2fc20` plus two voice helpers | I |
| `0x7001b2fc20` | checks the per-channel flag bit 2 then resets stream state `+0xd00` | I |
| `0x7001b2fdb0` | validates stream params `+0xd9c`/`+0xda0`/`+0xda4` then `f_7001b2fb10` | I |
| `0x7001b301a0` | copies stream data with memcpy over the `+0xaf0` buffer | C |
| `0x7001b30a60` | registers the active stream at `+0x4dc0` and `+0x4dd0` | I |
| `0x7001b314f0` | releases the voice handle at `+0x5610` via `f_7001aa31d0` | I |
| `0x7001b33360` | releases a stream channel: voice calls and memset | I |
| `0x7001b336b0` | copies a `0x30`-byte struct from `+0xd28` to `x0` | I |
| `0x7001b338b0` | resets counters `+0xd74`/`+0xd78` and links the node at `+0xd38` | I |
| `0x7001b33c80` | initializes a node: `f_7001b33f00` then sets five list heads equal | I |
| `0x7001b33cf0` | divides `x0` by `x1` and rounds down to a multiple of 64 | I |
| `0x7001b33d00` | clears a `0x7a8`-byte buffer and sets field `+0x2b8` | C |
| `0x7001b33f00` | zeroes eight slot pairs from `+0x20` to `+0x214` | I |
| `0x7001b34010` | memsets `0x218` bytes, resets slots, stores `x19` at +0 | C |
| `0x7001b34050` | marks a 16-byte ring slot using the head/tail indices | I |
| `0x7001b34100` | tests ring occupancy and returns a head/tail flag | I |
| `0x7001b34170` | advances index `x1`+1 when it fits the ring at +0/+4 | I |
| `0x7001b342d0` | clears the first byte of a 16-byte slot when `+0x24` is set | I |
| `0x7001b342f0` | advances ring counters and stores `x2` into slot field `+0x20` | I |
| `0x7001b34380` | fills an MP3 OFL record and clears `+0x2c8`..`+0x2d8` | I |
| `0x7001b34550` | initializes codec state from header bytes `+0x2f`/`+0x31` and `+0xe8` | I |
| `0x7001b34b80` | returns sample rate `+0xc4` when codec type `+0x2e` is 0xd..0xf | I |
| `0x7001b34ba0` | returns the sample rate `+0xc4` multiplied by `x2` | I |
| `0x7001b34bd0` | converts a sample count to time: `x1` divided by `+0xc4` | I |
| `0x7001b37d80` | checks MP3 sync bytes `0xff`/`0xfb` then sets the cursor `+0x10` | C |
| `0x7001b38950` | virtual read: memcpy min(`x2`, remaining) bytes from `+0x10` | C |
| `0x7001b38a10` | virtual write: memcpy `x3` bytes bounded by capacity at +0 | C |
| `0x7001b38aa0` | initializes a stream window record from `x1`, `x2` and `x3` | I |
| `0x7001b38af0` | parses a file chunk header then calls `f_7001b34380` | I |
| `0x7001b38d30` | returns buffer start plus read offset `+0x20`, clearing `+0x10` | I |
| `0x7001b38d70` | sets up an mp3/midi stream: parses header, registers handlers | I |
| `0x7001b3bbf0` | virtual destructor: checks `+0x119c` then releases stream resources | I |
| `0x7001b3c100` | resolves the stream handle then applies an exp2f gain ramp | C |
| `0x7001b3d070` | dispatches on state bits `+0x47c` (8, 6 or 2) | I |
| `0x7001b3d460` | clears `+0x298`, calls `f_7001ae44a0`, walks the `+0xd38` list | I |
| `0x7001b3d520` | detaches stream: stores `x19` at `+0x5768` then calls `f_7001ada5c0` | I |
| `0x7001b3d5b0` | stream method: validates handle, starts or updates stream, logs | I |
| `0x7001b3eed0` | links a callback node at `+0x508` into the list at `+0x548` | I |
| `0x7001b3ef60` | reports zero-latency stream state then logs via `f_7001ad9090` | I |
| `0x7001b3f700` | advances the stream pointer `+0x8` and calls `f_7001b34540` | I |

</details>
<details>
<summary><code>0x7001b40000</code> to <code>0x7001b7ffff</code> · 431 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001b40370` | applies a stream parameter using the object at `+0x4ab0` | I |
| `0x7001b414a0` | converts cue positions using `+0x46c` and sets flag `+0x11a2` | I |
| `0x7001b417b0` | advances stream state at `+0x4de4` from 0xa to 0xb | I |
| `0x7001b42220` | looks up a voice handle then tail-calls `f_7001addc80`(1,8) | I |
| `0x7001b42250` | looks up a voice handle then tail-calls `f_7001adddf0`(1,8) | I |
| `0x7001b42550` | fopen wrapper: stores the FILE pointer or -1 | C |
| `0x7001b425e0` | virtual read with fread, returns `0x81000604` on bad arguments | C |
| `0x7001b42640` | virtual close with fclose, maps a -1 result to 0 | C |
| `0x7001b42670` | virtual open with fopen, returns `0x81000602` on failure | C |
| `0x7001b426b0` | returns constant 1 | I |
| `0x7001b426c0` | returns constant 0 | I |
| `0x7001b42ad0` | lock wrapper: takes mutex, calls `f_7001b33e90`, unlocks | I |
| `0x7001b42c20` | adds 1.0 to the float argument, selects 0 on zero result | I |
| `0x7001b42c50` | resets sub-object: zeroes its `+0x8` and `+0x10` fields | I |
| `0x7001b42cd0` | locks a mutex: `TryLockMutex`, else blocking `LockMutex` | C |
| `0x7001b42d10` | unlocks a mutex only when the current thread owns it | C |
| `0x7001b42d60` | stop signal: sets `+0x1e0`=1, locks `+0x1e8`, signals condvar | I |
| `0x7001b43170` | converts a system tick count to milliseconds by multiply-shift | C |
| `0x7001b431b0` | maps code 1..14 to flags in table `+0xf50`, ORs bits | I |
| `0x7001b43260` | builds a sub-object at `+0x20`..`+0x38` from allocator hooks | I |
| `0x7001b432c4` | appends bytes with memmove after checking `+0x20` buffer space | I |
| `0x7001b433c0` | walks the list at `+0x20` calling each node vtable | I |
| `0x7001b43410` | decodes channel-layout bits into a count using `0x12345678` mask | I |
| `0x7001b434fc` | returns the `+0x48` table pointer plus index from `+0x2a` | I |
| `0x7001b4351c` | tails `f_7001b49100` with the `+0x8` object and flag `+0x2a` | I |
| `0x7001b43530` | constructor: stores args at `+0x8`, `+0x20`, `+0x24`..`+0x2c` | I |
| `0x7001b43634` | marks `+0x2d`=1 then dispatches work through the object vtable | I |
| `0x7001b436f0` | tails `f_7001b491cc` with the `+0x8` object and channel `+0x2a` | I |
| `0x7001b43700` | maps speaker code `+0x24` to a channel bitmask | I |
| `0x7001b43728` | maps speaker code `+0x25` to a channel bitmask | I |
| `0x7001b4383c` | indexes a `0x18`-stride table at `+0x30` by byte `+0x11` | I |
| `0x7001b438a8` | stores a 32-bit value into table `+0x18` indexed from `+0x10` | I |
| `0x7001b438d0` | counts entries in the `+0x14` array and sets `+0x2d` | I |
| `0x7001b43924` | stores byte `+0x10` into field `+0x2b` and returns 0 | I |
| `0x7001b4395c` | clears the `0x200`-byte table at `+0x201` and sets `+0x200` | I |
| `0x7001b43980` | walks the slot table at `+0x200` under a mutex | I |
| `0x7001b43a00` | polls four mutexes; when all free tails `f_7001b43980` | I |
| `0x7001b43e70` | expands id 1..8 into a packed byte-mask constant | I |
| `0x7001b43ea0` | looks up an 8-entry pointer table at `+0xb60` | I |
| `0x7001b43ed0` | expands id 1..8 into the mirrored packed byte-mask constant | I |
| `0x7001b43f00` | returns the address of a string-table entry at `+0x494` | I |
| `0x7001b43f20` | selects a 12-byte or 8-byte record by index and code | I |
| `0x7001b43f80` | fills a descriptor with constants `0x17` and `0x117` from tables | I |
| `0x7001b44174` | constructs four-voice state; calls `f_7001b4395c` and `f_7001b43f80` | I |
| `0x7001b447f0` | sets a voice parameter gated by enable byte `+0x518` | I |
| `0x7001b44950` | converts dB gain to linear with powf and applies it | I |
| `0x7001b44b30` | starts the stream when `+0x568` is set, then calls `f_7001b495a0` | I |
| `0x7001b44d90` | iterates the `0x5b8` rack array, updating entries and calling `f_7001b4a880` | I |
| `0x7001b451cc` | allocates two pffft setups at `+0x28` and `+0x30` | I |
| `0x7001b455d0` | releases the two pffft transform buffers at `+0x28`/`+0x30` | I |
| `0x7001b45860` | copies an effect name with strncpy into the effect slot | I |
| `0x7001b45a70` | advances a stream read cursor from `+0x50`, calls `f_7001b49da0` | I |
| `0x7001b45ba4` | moves an entry between intrusive lists at `+0x4c0` and `+0x4d0` | I |
| `0x7001b45c50` | pushes the entry onto list `+0x4e0` then calls its vtable | I |
| `0x7001b45c90` | sums 16-bit counts over the `+0x4c8` list | I |
| `0x7001b45cc0` | sums `+0x2a2` sizes of list `+0x4c8` against limit `+0x140` | I |
| `0x7001b45d20` | detaches a stream: marks `+0x38`=2 and relinks `+0x508` | I |
| `0x7001b45da0` | ticks the `+0x4e0` stream list, timing it with `GetSystemTickOrdered` | C |
| `0x7001b45eb0` | walks the `+0x4c0` list and moves entries to another list | I |
| `0x7001b46020` | runs the stream tick loop then the output feed `f_7001b483b0` | I |
| `0x7001b46144` | starts the audio work loop when `+0x568` and `+0x140` are set | I |
| `0x7001b462e4` | calls the virtual allocator at `+0x280`, null on refusal | I |
| `0x7001b46324` | aligns the bump pointer `+0x10` up to `x4` and records size | I |
| `0x7001b46378` | aligns the `+0x10` cursor and stores `x2` as the size | I |
| `0x7001b463b4` | destroys the system event when flag `+0x28` is set | C |
| `0x7001b463d0` | opens `nn::audio` audout, sets buffer info, appends output buffers | C |
| `0x7001b464e0` | recycles released audout buffers and re-appends them | C |
| `0x7001b46614` | queries active audio device name and channel count into strings | C |
| `0x7001b467bc` | initialises the audout buffer ring at `+0x2f8` from table `+0xa58` | I |
| `0x7001b46c10` | destructor: resets buffer ring `+0x2f8` and destroys the event | I |
| `0x7001b46c5c` | deleting destructor: resets ring, destroys event, frees self | I |
| `0x7001b46ca8` | returns audout buffer count minus pending byte `+0x2c1` | C |
| `0x7001b46d80` | zero-initialises the audout buffer ring state at `+0x1e8` | I |
| `0x7001b46f90` | formats a log message with vsnprintf then emits it | I |
| `0x7001b47048` | initialises the `+0x28` list head and clears `+0x8`, `+0x20` | I |
| `0x7001b470c0` | finds the first list node with byte `+0x35` clear | I |
| `0x7001b47130` | rewrites list node field `+0x10` from `x1` to `x2` | I |
| `0x7001b4715c` | accumulates a 64-bit pair at `+0x94` and updates lists | I |
| `0x7001b4728c` | probes an object vtable flag then detaches `+0x8` | I |
| `0x7001b47450` | always returns 0 | I |
| `0x7001b47464` | appends node `x1` to the doubly linked list at `x0` | I |
| `0x7001b4748c` | unlinks node `x1` from the doubly linked list at `x0` | I |
| `0x7001b474f4` | retries two list operations, testing bit 7 of the flags | I |
| `0x7001b475a8` | clears list head `+0x0` and unlinks its `+0x8` node | I |
| `0x7001b47650` | aligns the allocation cursor and probes the object before allocating | I |
| `0x7001b478dc` | sets up a `0x2000`-byte voice buffer with a powf gain | I |
| `0x7001b47bb8` | advances the `0x2140`-flagged ring and updates length `+0x2078` | I |
| `0x7001b47c80` | main output mixer pass: tick-timed mixing into `+0x20c0` | C |
| `0x7001b48300` | toggles double-buffer index `+0x20` and copies an audio block | I |
| `0x7001b483b0` | runs the mixer under lock then calls `f_7001b48584` | I |
| `0x7001b484b0` | opens the stream file with fopen, keeps FILE* at `+0x0` | C |
| `0x7001b484f0` | closes the FILE* at `+0x0` with fclose | C |
| `0x7001b48530` | writes a one-element block with fwrite | C |
| `0x7001b48550` | seeks the stream file with fseek for modes 0..2 | C |
| `0x7001b48570` | returns ftell of the stream file, 0 when closed | C |
| `0x7001b48740` | computes a resample ratio at `+0x180` and runs a conversion loop | I |
| `0x7001b48f7c` | advances a `0x28`-byte slot pointer at `+0x20` under limit `+0x30` | I |
| `0x7001b48fd8` | stores a 16-byte record indexed by `+0x20` then dispatches `+0x50` | I |
| `0x7001b49100` | stream state machine: switches on `+0x39` and event `x1` | I |
| `0x7001b491cc` | sets stream state 2 and reloads `+0x20` from table `+0xb00` | I |
| `0x7001b491f8` | resets stream fields `+0x34`..`+0x3d` and stores the table pointer | I |
| `0x7001b49220` | stops the stream: clears `+0x39` and the `+0x2c` counter | I |
| `0x7001b49310` | resets stream and clears the `+0x120` array of `+0x2a6` entries | I |
| `0x7001b49378` | restarts the stream when byte `+0x10` differs from `+0x3c` | I |
| `0x7001b493c0` | state machine: checks `+0x39`, `+0x3a` against count `+0x2a6` | I |
| `0x7001b494c4` | wraps voice index `+0x3a` and stores float 16.0 at `+0x20` | I |
| `0x7001b49524` | advances the voice index `+0x3a` and reloads the `+0x20` float | I |
| `0x7001b495a0` | runs `f_7001b43634` for every voice up to count `+0x2a6` | I |
| `0x7001b495f0` | clamps a voice index to count `+0x2a6` and iterates voices | I |
| `0x7001b49700` | handles command `0x17` then calls `f_7001b43e70` | I |
| `0x7001b49840` | dispatches 24-byte commands, calling `f_7001b49700` per record | I |
| `0x7001b49ba0` | mixes every voice, calling `f_7001b43728` per voice | I |
| `0x7001b4a730` | applies a signed voice range then calls `f_7001b456a8` | I |
| `0x7001b4a980` | finds and unlinks the `+0x2b0` node keyed by `+0x10` | I |
| `0x7001b4aa40` | unlinks a `+0x2b0` list node and clears flag `+0x519` | I |
| `0x7001b4aad0` | tests a 64-bit mask at `+0x18` for bits `x1` and `x2` | I |
| `0x7001b4ab40` | voice render: copies block, decodes via `f_7001b4c740`, accumulates | I |
| `0x7001b4b0d4` | destructor: unlinks the object then frees it | I |
| `0x7001b4b31c` | small vtable destructor: unlinks the object then frees it | I |
| `0x7001b4b340` | finalises the hardware Opus decoder chosen by byte `+0xa4` | C |
| `0x7001b4b390` | Opus decode entry: resets decoder, reads sample rate, converts output | C |
| `0x7001b4b7ac` | decodes a packet with the hardware Opus decoder, copies PCM out | C |
| `0x7001b4b914` | creates the hardware Opus decoder and allocates its work buffer | C |
| `0x7001b4ba78` | allocates the Opus work buffer from the size query | C |
| `0x7001b4bb98` | destructor: unlinks the decoder object then frees it | I |
| `0x7001b4bdd8` | destructor: unlinks the decoder object then frees it | I |
| `0x7001b4c018` | destructor: unlinks the object then frees it | I |
| `0x7001b4c040` | unpacks a sample block with `0x7f` and `0xf0f0f0f0` masks | I |
| `0x7001b4c270` | decode entry: converts with `f_7001b4c040` and memcpy, gated by `+0xa4` | I |
| `0x7001b4c678` | destructor: unlinks the object then frees it | I |
| `0x7001b4c69c` | allocates `x0`*`0x450` bytes aligned to `0x20` | I |
| `0x7001b4c6fc` | allocates `x0`*`0x450` bytes with `0x10` alignment | I |
| `0x7001b4c744` | parses a big-endian 32-bit packet header with `0xfe` marker | I |
| `0x7001b4c8d0` | clamps channel count `+0x1e` then calls `f_7001b4cae0` | I |
| `0x7001b4ca10` | validates code `x5`<=3 and writes `0x204` into `+0x16` | I |
| `0x7001b4cac0` | stores a packet byte into `+0x1c` then tails `f_7001b4cfa0` | I |
| `0x7001b4cae0` | per-stream frame dispatcher over `0x450`-byte records | I |
| `0x7001b4cfa0` | clears a `0x450`-byte stream record and re-decodes it | I |
| `0x7001b4d1e0` | looks up a 10-byte descriptor at `+0xb70` then calls `f_7001b4d4f0` | I |
| `0x7001b4d250` | runs the `0x450`-byte stream decoder `f_7001b51b50` | I |
| `0x7001b4d4f0` | dispatches a stream record to four block handlers | I |
| `0x7001b4d620` | runs the `0x800`-sample block loop when `+0x14` is set | I |
| `0x7001b4d720` | maps codes 13..20 to a 3-byte table entry at `+0x9bb` | I |
| `0x7001b4d780` | renders a `0x800`-sample block with an exp2 gain ramp | I |
| `0x7001b4e160` | tests one bit of constant `0x01010201` for `x0` under 4 | I |
| `0x7001b4e180` | builds a twiddle table using sin and cos | I |
| `0x7001b4e640` | advances a `0x800`-sample cursor and runs transform `f_7001b4e180` | I |
| `0x7001b4f490` | indexes a `0xa70`-byte channel block at `+0x30` and `+0xaa0` | I |
| `0x7001b4f600` | reads per-stream fields `+0x430` and `+0x448` of the `0x450` table | I |
| `0x7001b4f7c0` | per-frame decoder: parses the block header, calls the transform set | I |
| `0x7001b4fb58` | marks a record started with byte 2 and clears `+0x56` | I |
| `0x7001b4fc78` | sets the `+0xa90` enable flag from a pointer test | I |
| `0x7001b4fe80` | block decoder: maps the code via `f_7001b4d720` and processes samples | I |
| `0x7001b5024c` | pops a 4-bit flag from the bit reader at `x3` | I |
| `0x7001b50390` | pops two 2-bit codes from the bit reader, clears a table | I |
| `0x7001b505d0` | dispatches per-channel sub-block decoders over `0x450` records | I |
| `0x7001b50af0` | consumes `+0x441` bytes from the block cursor `+0x18` | I |
| `0x7001b50cd0` | interleaves two sample streams into the `+0xa50` buffer | I |
| `0x7001b50f40` | consumes block bytes matching the code at `+0x441` | I |
| `0x7001b51170` | consumes `+0x447` bytes from the `+0x18` cursor | I |
| `0x7001b512d4` | initialises a decode context from table `+0xbe0` | I |
| `0x7001b51b50` | large per-stream decode: reads `+0x430`/`+0x448`, writes cursor `+0x18` | I |
| `0x7001b52ee0` | clears a `0x200`-byte tail block at `+0x800` | I |
| `0x7001b53060` | clears a `0x60`-stride channel block before decoding | I |
| `0x7001b53290` | applies an fma gain read from table `+0xba8` | I |
| `0x7001b53370` | thread-safe static init guarded at `+0xbd0` | C |
| `0x7001b53490` | thread-safe static init guarded at `+0xbd8` | C |
| `0x7001b53630` | scales samples by 32768.0 into a vector output buffer | I |
| `0x7001b53680` | copies 16-byte blocks to a `+0x20` output offset | I |
| `0x7001b536e0` | large PCM conversion: `0x18` modes scaled by 1/32768 | I |
| `0x7001b55340` | scales and interleaves `x0`*3 float samples | I |
| `0x7001b55560` | switch dispatch on command 1..11 via table `+0x289` | I |
| `0x7001b55ed0` | applies a per-block scale loaded from `+0xf80` and `+0xf90` | I |
| `0x7001b55fd0` | fills `x0` samples with the float value `x1` | I |
| `0x7001b56010` | copies `x0` bytes in `0x20`-byte vector chunks | I |
| `0x7001b560f0` | copies 16-byte blocks to a `+0x20` output offset | I |
| `0x7001b56150` | scales blocks with coefficients from `+0xf80`, `+0x490`, `+0x350` | I |
| `0x7001b56200` | copies 12-byte-strided vectors into the `x3` buffer | I |
| `0x7001b56280` | copies `0x3f0` bytes of two float arrays | I |
| `0x7001b562d0` | adds 4.0 to float4 samples and stores them | I |
| `0x7001b56350` | negates float samples with a sign-bit XOR and copies | I |
| `0x7001b56440` | always returns 4 | I |
| `0x7001b56450` | builds twiddle factors with cosf and sinf | I |
| `0x7001b56ac0` | FFT driver dispatching the butterfly stages `f_7001b573b0`..`f_7001b56c40` | I |
| `0x7001b56c40` | radix-2 butterfly pass over `x1` elements when `x0`>=2 | I |
| `0x7001b56f70` | radix-2 length-2 FFT pass over `x1`*`x0` points | I |
| `0x7001b57250` | small odd-length FFT pass for `x0` under 3 | I |
| `0x7001b573b0` | general FFT pass over `x1`*`x0` points | I |
| `0x7001b57e70` | reorders transform output into interleaved order | I |
| `0x7001b58210` | transform entry: chooses the pass set and calls the butterflies | I |
| `0x7001b58780` | complex block pass pairing `f_7001b5a150` and `f_7001b59d70` | I |
| `0x7001b58fb0` | gathers eight complex values per iteration from `x1` | I |
| `0x7001b59270` | butterfly add and subtract of float4 pairs | I |
| `0x7001b59530` | second transform half, then recurses into `f_7001b58210` | I |
| `0x7001b59d70` | scales `x1`*`x0` complex elements through the `x8` index | I |
| `0x7001b5a150` | iterates `x1`*`x0` complex elements indexed from `x2` | I |
| `0x7001b5a310` | iterates `x1`*`x0` complex elements reading the `x3` buffer | I |
| `0x7001b5a6d0` | writes `x1`*`x0` complex elements at `x3`+(n<<4) | I |
| `0x7001b5a880` | stores four float4 lanes per element, mode `x1` selects layout | I |
| `0x7001b5a9e0` | clears `x0` elements packed, then memsets the remainder | I |
| `0x7001b5aaf0` | interleaves three float arrays into `x3` in `0x40`-byte steps | I |
| `0x7001b5ab50` | stores four lanes per element, mode `x1` selects layout | I |
| `0x7001b5ac80` | writes three strided arrays into the `x2` buffer | I |
| `0x7001b5ace0` | reverses the element order of `x0` items from `x1` | I |
| `0x7001b5adf0` | pairs samples from `x1` and `x2` into interleaved output | I |
| `0x7001b5ae80` | copies four strided arrays into a `0x40`-step output | I |
| `0x7001b5aed0` | gathers 8-element groups from three arrays into `x10` | I |
| `0x7001b5af80` | block copy of `x0` elements with `0x80`-byte output stride | I |
| `0x7001b5afd0` | copies `x0` elements from `x1` with `0x80`-byte stride | I |
| `0x7001b5b070` | copies four float4 lanes per element from `x1` to `x2` | I |
| `0x7001b5b1a0` | copies four float4 lanes per element with `+0x10` offsets | I |
| `0x7001b5b330` | null-guards `x0` then 162-op vector body, saves V8-V15 | H |
| `0x7001b5b5f0` | 246-op vector body, null-guards `x0`, tail-called from `f_7001b65b30` | H |
| `0x7001b5ba00` | converts level to dB: epsilon 9.7e-9, 1.0 then log10f | I |
| `0x7001b5bb70` | times `f_7001aeab7c` and compares elapsed against `x1` | I |
| `0x7001b5bbec` | validates `x1` low 7 bits, stores params at `[x25+0x1c20]` | I |
| `0x7001b5be2c` | stores `x1` at `+0x1b84` and divided rate at `+0x1b88` | I |
| `0x7001b5beb8` | compares `f_7001aeab7c` elapsed time and `[x19+0x8]` with 2 | I |
| `0x7001b5c000` | null-checks `x1`, reads `[x1+0x40]`, calls `f_7001b5beb8` | I |
| `0x7001b5c250` | powf gain ramp over `x1` channels, calls `f_7001b5c770` | I |
| `0x7001b5c770` | raises `[x0+0x44]` to 0.1 via powf | I |
| `0x7001b5c9b0` | copies channel buffers, `f_7001b60480` max scan, `f_7001b53630` | I |
| `0x7001b5cc00` | sizes buffer from `[x3+0x70]+0xf` then memcpy | I |
| `0x7001b5d058` | dispatches to `f_7001b5bbec`, `f_7001b5c000`, `f_7001b5c250` | I |
| `0x7001b5d214` | divides `[x0+0x3c]` by 10, powf, writes to `+0x1bd0` | I |
| `0x7001b5d410` | fills `0x2160`-byte table via `f_7001b60510`, reads `[x0+0x30]` | I |
| `0x7001b5d6bc` | forwards to `f_7001b5d410` with `x1`=0, returns 0 | I |
| `0x7001b5d900` | vtable slot 4 reset: zeroes state, tests `[x0+0x1b98]`, powf | I |
| `0x7001b5e000` | memsets a block sized from `[x19+0x1b8c]` | I |
| `0x7001b5e460` | tail-calls memset, block chosen from byte args `x1` and `x2` | I |
| `0x7001b5e790` | vtable slot 7: reads `[x0+0x26]`, memsets, calls `f_7001b5e000` | I |
| `0x7001b5ef60` | stream update: memcpy/memset buffers, `f_7001b5d214` and `f_7001b5c9b0` | I |
| `0x7001b60480` | null-guards `x0` then running max over `x1` float samples | I |
| `0x7001b60510` | writes size `0x10`/`x0`<<5, count 4, byte `x0` at `+0xc` | I |
| `0x7001b60530` | indexes 16-byte ring slot from `x2` and copies to `x3` | I |
| `0x7001b60740` | picks min of `x0`/`x1` then writes two words at `x6` | I |
| `0x7001b60b30` | loops multiplying float4 vectors by themselves (sum squares) | I |
| `0x7001b60b80` | returns `x0 + 0x578` (member address helper) | I |
| `0x7001b60b90` | offset helper: adds `0x598` then `0x5b8` to `x0` | I |
| `0x7001b60bac` | scales `x2` by `0x510` stride and calls `f_7001b46324` | I |
| `0x7001b60ca0` | clears `[x0+0x6c]`, calls `f_7001b43728`, returns index | I |
| `0x7001b60da0` | computes exp2f gain, writes `[x19+0xdc]`, `f_7001b77510`/775f0 | I |
| `0x7001b61520` | maps `x0` in 1..4 through table at `+0x780`, else 0 | I |
| `0x7001b61560` | biquad design: sinf/cosf/sinhf/sqrtf, stores `x0` at `[x2+0x2c]` | I |
| `0x7001b618c0` | calls `f_7001b61560` then sets flags `+0x8`/`+0xc` and `+0x58` | I |
| `0x7001b61940` | reorders args into `f_7001b61560` then copies coefficients | I |
| `0x7001b619e0` | allocates `0x10` bytes via `f_7001b5a880` then `f_7001b61a70` | I |
| `0x7001b61a70` | null-guards `x0` then memcpy of `x2` float block | I |
| `0x7001b61da0` | frees and reallocates `0x10`-byte block, copies via `f_7001b61a70` | I |
| `0x7001b61e30` | converts ints, divides 3.14 by `x0`, calls sinf and doubles | I |
| `0x7001b61e70` | resonator design with 6.28 phase, mode 5 at `[x19+0x40]` | I |
| `0x7001b61fc0` | checks `[x3+0x18]` gap against `0x1000` then copies `f_7001b61a70` | I |
| `0x7001b62100` | clamps [`x0+0x20`..`0x28`] with plus/minus 1, stores float4 at `x1` | I |
| `0x7001b621dc` | reports descriptor `0x1e0`/16 and stride from `[x0+0x50]` | I |
| `0x7001b62260` | stores pointer `x8+0x298` at `[x0]` (initialiser stub) | I |
| `0x7001b62280` | vtable slot 2: expf level smooth via `f_7001b75ff0`, reads `[x0+0x8]` | I |
| `0x7001b62470` | iterates `[x0+0x15c]` entries at `+0x160` calling virtual `+0x20` | I |
| `0x7001b624e0` | voice render: `f_7001b76290`/`f_7001b76360`/`f_7001b76b80`, clears `[x20+0x95c]` | I |
| `0x7001b63494` | descriptor `0x88`/8, stores pointer `0x4f0` and `x0+0x30` | I |
| `0x7001b634d0` | reads `[x0+0x2008]`, clears `+0x2d`, copies `+0x30` to `+0x5c` | I |
| `0x7001b635a0` | computes float4 from `x0` fields, stores at `x9` when `x1` nonzero | I |
| `0x7001b63684` | descriptor `0x6420`, maps `[x3]` byte minus `0x19` via `f_7001b43410` | I |
| `0x7001b63714` | installs pointer, zeroes `+0x30`..`0x44`, calls `f_7001b7cf00` | I |
| `0x7001b637ec` | vtable slot 4: memsets `0x900` bytes at `+0x120`, `f_7001b7cf60` | I |
| `0x7001b638e0` | filter bank build: expf, memset, `f_7001b65450`, `f_7001b7cff0` | I |
| `0x7001b64cd0` | stores two float4 coefficient blocks (0.204, -1.047) at `x8` | I |
| `0x7001b64e00` | builds float4 coefficients 0.078/0.226 from -0.5 baseline | I |
| `0x7001b64f50` | mixes `x3` float4 with 0.166/0.333 weights into output | I |
| `0x7001b650f0` | float4 weighted mix with 0.166/0.333 constants, byte flag `sp+0x140` | I |
| `0x7001b65400` | max-accumulates float4 over `0x3f0` bytes with sign XOR of `x1` | I |
| `0x7001b65450` | deinterleaves floats stride 4 into float4 stride 16 | I |
| `0x7001b65530` | blends float4 pairs from `x2`/`x3` into `x6` when nonzero | I |
| `0x7001b65610` | mixes `x2`/`x3` float4 with -16/6 constants keyed on `x4` bit 0 | I |
| `0x7001b65710` | copies `x5`/`x4` float4 arrays over `x0`/4 samples into `x10` | I |
| `0x7001b657b0` | float4 minimum of `x0` and `x1` into `x2` and `x2+0x3e0` | I |
| `0x7001b65a40` | loops `x0` bytes over `x1` 16-byte blocks into `+0x20` output | I |
| `0x7001b65aa0` | returns `x0 + 0x758` (member address helper) | I |
| `0x7001b65ab0` | offset helper: adds `0x778` then `0x798` to `x0` | I |
| `0x7001b65acc` | descriptor `0xe0`/8, stores pointer `0xf40`, sets `[x0+0xd8]`=1 | I |
| `0x7001b65b30` | reads flag `[x0+0x2008]+0x37`, runs ramp helpers, tails `f_7001b5b5f0` | I |
| `0x7001b65e4c` | writes size `0x60`, scales `x2` by `[x0+0x50]`, reads `[x0+0x288]` | I |
| `0x7001b66390` | parameter update: powf, memcpy, `f_7001b65c50`, `[x0+0x2008]` | I |
| `0x7001b66a10` | loops `x0`/4 samples mixing two float4 sources with `x7` stride `0x60` | I |
| `0x7001b66a90` | returns `x0 + 0x878` (member address helper) | I |
| `0x7001b66aa0` | offset helper: adds `0x898` then `0x8b8` to `x0` | I |
| `0x7001b66abc` | maps `x2` via `f_7001b61520` (size `0x50`) then `f_7001b46324` | I |
| `0x7001b66b98` | vtable slot 4: reads byte `[x0+0x29]` through `f_7001b61520` | I |
| `0x7001b66c00` | event handler: reads `[x0+0x2000]`/`[x0+0x2008]`, rebuilds filters | I |
| `0x7001b66fa4` | maps index via `f_7001b61520` (size `0xf8`), calls `f_7001b46324` | I |
| `0x7001b67080` | vtable slot 4: byte `[x0+0x29]` via `f_7001b61520`, uses `[x0+0xf0]` | I |
| `0x7001b67100` | large event handler rebuilding filter state via `f_7001b61940` | I |
| `0x7001b67b64` | validates `x2` at most 3 then `f_7001b46324` with size `0x48` | I |
| `0x7001b67c9c` | vtable slot 4: maps `[x8+0x29]` range 1..3, reads `[x0+0x40]` | I |
| `0x7001b67d30` | builds filter: `f_7001b68310`/68380/68540, stores `[x19+0x5c]` | I |
| `0x7001b68040` | sets `[x1+0x14]`=`x0`, type 2 at `+0x18`, computes tanf | I |
| `0x7001b68310` | `f_7001b68040` type 2, sets `+0x30`/`+0x34` to 8, zeroes `+0x10` | I |
| `0x7001b68380` | calls `f_7001b68040` with swapped args and vector constant | I |
| `0x7001b68410` | allocates 8 bytes via `f_7001b5a880` then memcpy history | I |
| `0x7001b68540` | null-guards `x0` then memcpy `x2` floats | I |
| `0x7001b686d0` | reallocates 8-byte block via `f_7001b5a9e0` then memcpy | I |
| `0x7001b68800` | null-guards `x0` then memcpy of `x2`-float buffer | I |
| `0x7001b689fc` | descriptor `0x38`/8, stores pointer `0xbf8`, pointer `x0+0x30` | I |
| `0x7001b68a50` | reads `[x0+0x2000]`/`[x0+0x2008]`, tails `f_70005b19d0` | I |
| `0x7001b68b00` | loops `0x18`-stride entries at `+0x348` scaling float4s | I |
| `0x7001b69020` | computes two indices scaled by `[x0+0x50]` with `0x350` base | I |
| `0x7001b69074` | stores pointer `x8+0xf30` at `[x0]` then reads `[x0+0x8]` | I |
| `0x7001b69250` | vtable slot 4: format at `[x0+0x8]`->`+0x50`, returns `[x0+0xf0]` | I |
| `0x7001b693b0` | per-frame effect: memcpy, `f_7001b69a80` dispatch, `f_7001b68b00` | I |
| `0x7001b69900` | maps `x0` 1..4 through tables `+0x86c`/`+0x880` into `[x2+0x60]` | I |
| `0x7001b69a80` | jump-table dispatch on `[x0+0x64]` via table at `+0x864` | I |
| `0x7001b69c58` | computes aligned size from `x1` bit fields, writes `[x5]` | I |
| `0x7001b69c9c` | vtable slot 2: returns `x0+0x30` pointer, calls `f_7001b43700` | I |
| `0x7001b69d14` | vtable slot 4: zeroes block at `x19+0x70` sized by `f_7001b43700` | I |
| `0x7001b69e70` | reads `[x0+0x2008]+0x30`, expf envelope, stores `[x8+0x20]` | I |
| `0x7001b6a38c` | reports block size `0x100` with element count 16 | I |
| `0x7001b6a3a4` | zeroes `[x0+0x50]`/`[x0+0x60]`, stores pointer `x8+0x58` | I |
| `0x7001b6a480` | creates effect: `f_7001b61e70`, memset, `f_7001b61fc0`, stores `[x9+0x20]` | I |
| `0x7001b6a894` | derives `0x80`-granular offset from `x1` (`+0x180`) into `[x19+0xc8]` | I |
| `0x7001b6aa60` | vtable slot 4: `f_7001b61940` then virtual `+0x20` on `[x19+0x90]` | I |
| `0x7001b6ac20` | parameter setter: log10f dB conversion, `f_7001b61a70` copy, `f_7001b776d0` | I |
| `0x7001b6b4ac` | descriptor `0xe0`/16, indexes `[x8+0xdb0]` via `[x0+0x50]` | I |
| `0x7001b6b528` | stores pointer `x8+0x208` at `[x0]` (initialiser stub) | I |
| `0x7001b6b540` | vtable slot 2: reads `[x0+0x8]`, expf, calls `f_7001b75ff0` | I |
| `0x7001b6b720` | vtable slot 4: reads `[x0+0x58]`, float*count to int, `f_7001b77a64` | I |
| `0x7001b6ba80` | voice update: `f_7001b77ae4`/`f_7001b77c14`/`f_7001b781b4` plus `f_7001b76360` | I |
| `0x7001b6c00c` | expf smoothing of level, sets `[x8+0x20e0]`=0 | I |
| `0x7001b6c1c0` | descriptor `0xb6b0`, maps `[x3+0x4]` through `f_7001b43410`/`f_7001b7ced4` | I |
| `0x7001b6c2bc` | zeroes `+0x30`..`0x44`, installs pointer, calls `f_7001b7cf00` | I |
| `0x7001b6c474` | vtable slot 4: memsets `0x8820` bytes at `+0x2e60`, `f_7001b7cf60` | I |
| `0x7001b6cc60` | largest voice update: expf, `f_7001b6c00c`, `f_7001b7cff0`, clears `[x19+0x7fc]` | I |
| `0x7001b6e500` | sets biquad via `f_7001b68380` then tails `f_7001b61940` | I |
| `0x7001b6e690` | checks `[x1+0x784]`==2 then copies history via `f_7001b68540` | I |
| `0x7001b6e7ec` | descriptor `0xf0`/16 with addressing from `[x0+0x50]` | I |
| `0x7001b6e864` | stores pointer `x8+0x338` at `[x0]` (initialiser stub) | I |
| `0x7001b6e880` | vtable slot 2: expf envelope, calls `f_7001b75ff0`, reads `[x0+0x8]` | I |
| `0x7001b6ea70` | iterates `[x0+0x6c]` voices at `+0x70`, float*scale to int | I |
| `0x7001b6eee0` | voice process: `f_7001b76290`/76360/76b80, stores `[x21+0x1c0]` | I |
| `0x7001b6f728` | descriptor `0x38`/8, pointer stored at `[x19+0x34]` | I |
| `0x7001b6f788` | gathers `[x0+0x2000]`/`[x0+0x2008]`/`[x0+0x2028]` fields into a call | I |
| `0x7001b6f86c` | returns table address `0x130` + `x1`*`0x90`, stride 16 | I |
| `0x7001b6f88c` | zeroes [`x0+0x70`..`0x80`], stores pointer `x8+0x648` | I |
| `0x7001b6f8a8` | vtable slot 2: sets `[x0+0x11f]` from `[x0+0x54]` vs `0x24` | I |
| `0x7001b6f980` | vtable slot 6: sets `[x19+0x2d]`=1, indexes `[x19+0x26]`-1 | I |
| `0x7001b6fddc` | vtable slot 7: memsets table at `+0x130` sized from `[x0+0x11f]` | I |
| `0x7001b6fe54` | vtable slot 8: same `+0x130` table clear as slot 7 | I |
| `0x7001b6fed0` | resampler build: memcpy, `f_7001b78a70`, `f_7001b7b640`, `f_7001b79a60` | I |
| `0x7001b707d0` | locks mutex, calls `f_7001b6fed0`, writes `[x8+0x20]`/`[x8+0x34]` | I |
| `0x7001b70bb4` | descriptor `0x58`/8, stores pointer `0x7b0`, tails `f_70005b19d0` | I |
| `0x7001b70c08` | returns table address `0x80` + `x1`*`0x90`, stride 16 | I |
| `0x7001b70c28` | zeroes [`x0+0x58`..`0x68`], stores pointer `x8+0x7e0` | I |
| `0x7001b70c44` | vtable slot 2: hashes `[x0+0x26]` into `+0x78`/`+0x7a`, tails `f_7001b7ce8c` | I |
| `0x7001b70cf4` | vtable slot 6: passes 64-bit `[x2+0x10]` value to `f_7001b7cd98` | I |
| `0x7001b70da4` | vtable slot 7: clears table at `+0x80` keyed by `[x0+0x78]` | I |
| `0x7001b70e14` | vtable slot 8: same `+0x80` table clear as slot 7 | I |
| `0x7001b70e90` | reads `[x0+0x2008]+0x68`, calls `f_7001b78a70`/`f_7001b79a60` | I |
| `0x7001b71320` | reads and clears flag `[x0+0x2008]+0x2d` then memcpy | I |
| `0x7001b714e0` | calls `f_7001b70e90`/`f_7001b71320`, writes `[x8+0x20]`/`[x8+0x34]` | I |
| `0x7001b7180c` | returns `[x0+0xe8]`+`[x0+0x458]`+`[x0+0xd8]` clamped to zero | I |
| `0x7001b71850` | builds window with sinf/cosf then tails memcpy | I |
| `0x7001b71c40` | powf/sqrtf coefficient shaping over `x1` samples, guards `x1`==0 | I |
| `0x7001b72320` | sets mode `[x0+0xdc]`=`x1` and zeroes array at `+0x50` | I |
| `0x7001b724f0` | resets `[x0+0x458]`/`+0x460`/`+0x469` and `[x0+0xd8]` | I |
| `0x7001b72720` | effect init: window `f_7001b71850`, memcpy, `f_7001b60b30`, stores `[x19+0x80]` | I |
| `0x7001b73b80` | returns `x0 + 0xf38` (member address helper) | I |
| `0x7001b73b90` | returns `x0 + 0xf58` (member address helper) | I |
| `0x7001b73ba0` | second tap: builds sinf/cosf window then tails memcpy | I |
| `0x7001b73f90` | powf/sqrtf coefficient shaping over `x1` samples, guards `x1`==0 | I |
| `0x7001b74664` | computes 2<<(`[x3]`+9) size for descriptor `0x7a0` | I |
| `0x7001b746c0` | installs pointer, calls `f_7001b434fc`, clears `[x19+0xd4]` | I |
| `0x7001b748b0` | vtable slot 4: compares `[x0+0x30]` with `[x0+0xd0]`, returns diff`-0x100` | I |
| `0x7001b74bd0` | filter table build: exp2f, memcpy, `f_7001b69a80`, stores `[x19+0x40]` | I |
| `0x7001b757f4` | updates state bits `[x0+0x1c]`, writes `[x0+0x7c]`=8 | I |
| `0x7001b75a3c` | tests `[x0+0x1c]` bits, writes [`x0` + idx*`0x20` + `0x48`] | I |
| `0x7001b75c30` | copies envelope buffers with memset/memcpy and `f_7001b55ed0` | I |
| `0x7001b75ff0` | builds sin/cos table, zeroes `[x20+0x28]` | I |
| `0x7001b76218` | converts `x2` to float, reads `[x0+0x6c]`/`[x0+0x28]`, `f_7001b757f4` | I |
| `0x7001b76290` | null-checks `[x0]`, memcpy via `f_7001b55ed0` with `[x0+0x50]`/`+0x68` | I |
| `0x7001b76360` | skips if `[x0+0x6c]` bit 6 set, else `f_7001b75a3c`/`f_7001b75c30` | I |
| `0x7001b76884` | zeroes `[x8+0x20]` and calls `f_7001b75a3c` with node `[x0+0x78]` | I |
| `0x7001b769e8` | copies node at `x3` into `[x0+0x78]` table, sets `[x0+0x6c]` bit 6 | I |
| `0x7001b76a50` | guards `[x0+0x68]`+1, memcpy via `f_7001b55ed0` | I |
| `0x7001b76b80` | null-checks `[x0]`, reads `[x0+0x24]`, calls `f_7001b757f4` | I |
| `0x7001b76d60` | blends two float4 quads from `x4`/`x5`, stores `+0x30` of each | I |
| `0x7001b77020` | initialises ramp: clears `[x0]`, stores `x1` at `+0x21`, sets `+0x1c` | I |
| `0x7001b77270` | advances byte counter `[x0+0x20]` toward `[x0+0x1f]`, sets `+0x1c` | I |
| `0x7001b77370` | if `[x0+0x1c]` set writes zeros to `x1`/`x2`, else ramp body | I |
| `0x7001b77510` | computes offset from `[x0+0xc]`, allocates `0x100` via `f_7001b5a880` | I |
| `0x7001b775f0` | frees `0x100`-byte region offset by `[x1+0xc]` via `f_7001b5ab50` | I |
| `0x7001b776d0` | null-guards `x0`, allocates ring sized from `[x1+0xc]` | I |
| `0x7001b77870` | frees ring buffer built from `x0` via `f_7001b5ab50` | I |
| `0x7001b77a64` | reads `[x0+0x28]`, calls `f_7001b77ae4`/`f_7001b77c14` to build curve | I |
| `0x7001b77ae4` | clamps `[x0+0x28]` to min(`x1`,4), rebuilds via `f_7001b77c14` | I |
| `0x7001b77c14` | sinc window generation with sinf/cosf, tap count `[x0+0x28]` | I |
| `0x7001b781b4` | normalises `x1` samples with 1.0/0.5 weights and -6.28 phase | I |
| `0x7001b783a0` | sets mode 3 at `[x4]` when byte `x2` <= 1, writes float4 | I |
| `0x7001b78680` | zeroes `0x40` bytes at `x4`, mode 3 when byte `x2` <= 1 | I |
| `0x7001b78a70` | tails `f_7001b78680` or `f_7001b783a0` depending on `[x3+0x360]`==2 | I |
| `0x7001b798d0` | computes 10^(`[x0+0x100]`/20) via powf then tails `f_7001b78a90` | I |
| `0x7001b79a60` | one-time static table init guarded by `__cxa_guard_acquire`/release | C |
| `0x7001b7b640` | builds sin/cos waveform from bytes `x0`/`x1`, memsets output | I |
| `0x7001b7b890` | HRTF setup: `f_7001b7bf40`, `f_7001b7c110`, `f_7001b79a60`, `f_7001b7c950` | I |
| `0x7001b7bf40` | sin/cos coefficient pass over float4 buffers from `x4`/`x5` | I |
| `0x7001b7c110` | sin/cos transform over many float4 blocks | I |
| `0x7001b7c660` | sinf/cosf/sqrtf magnitude pass over coefficients at `x20` | I |
| `0x7001b7c950` | sinf/cosf/sqrtf normalisation pass writing to `x20` | I |
| `0x7001b7cd98` | list node unlink: compares `[x22+0x18]` with `x2`, `f_7001b4aa40` | I |
| `0x7001b7ce8c` | frees node when [`+0x20`] non-null via `f_7001b4aa40` | I |
| `0x7001b7cee4` | stores `x1`,`x4`,`x3`,`x2` at `+0x18`,`+0x20`,`+0x2a`,`+0x29` | I |
| `0x7001b7cf00` | walks list at `[x0]` freeing nodes via `f_7001b4aa40` | I |
| `0x7001b7cf60` | resolves [`[x0+0x18]`+8]->`+0x20` via `f_7001b43e70`, stores `+0x28` | I |
| `0x7001b7cff0` | allocates via `f_7001b5a880` only when `[x0+0x28]` nonzero | I |
| `0x7001b7d190` | returns this`+0x758` sub-object (parameter slot accessor) | I |
| `0x7001b7d1a0` | computes table index from two byte ids at `+0x77c` | I |
| `0x7001b7d1d4` | writes size `0x38` and stride 8, builds vtable-tagged pair | I |
| `0x7001b7d210` | large initialiser reads object at `+0x2008`, returns this`+0x38` | I |
| `0x7001b7d5cc` | sums floats at `+0x30` and `+0x50` over a `0x2f8` range | I |
| `0x7001b7d788` | stores vtable pointer (offset `0xaa0`) at this`+0x0` | I |
| `0x7001b7d7a0` | virtual method computes exponential gain via expf, calls `f_7001b75ff0` | C |
| `0x7001b7da80` | clears buffer at `+0x78` using count at `+0x94`, scales float | C |
| `0x7001b7db20` | large update calling six block helpers `f_7001b76218`..`f_7001b5ae80` | I |
| `0x7001b7e4c8` | destructor clears 32-byte entries, tail-calls `f_70005b19d0` | I |
| `0x7001b7e880` | if `+0x648` nonzero computes cos/pow/exp filter response | I |
| `0x7001b7ea10` | builds range descriptor size `0x790` with floats 0.008/0.034 | I |
| `0x7001b7ecb4` | stores vtable pointer (offset `0xc80`) at this`+0x0` | I |
| `0x7001b7ecd0` | virtual method computes exponential gain via expf, calls `f_7001b75ff0` | C |
| `0x7001b7ee90` | loops entries at `+0x230` re-indexing via `f_7001b7d1a0` when `+0x648` set | I |
| `0x7001b7f060` | large filter design using powf, cosf, tanf, `f_7001b7e880` | C |
| `0x7001b7faac` | computes remaining fraction then tail-calls `f_7001b7fd10` | I |
| `0x7001b7fbcc` | initialises six audio subsystems and zeroes `+0xa0` | I |
| `0x7001b7fd10` | sets flag bit at `+0x2c` and calls three sequencer helpers | I |
| `0x7001b7fea4` | tests flags at `+0x18`/`+0x3c`/`+0x80` then stores pointer at `+0x20` | I |

</details>
<details>
<summary><code>0x7001b80000</code> to <code>0x7001bbffff</code> · 74 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001b805e0` | returns this`+0x3d0` sub-object | I |
| `0x7001b805fc` | writes out-param size `0x68` and stride 8 | I |
| `0x7001b80614` | sets vtable, zeroes `+0x50`..`+0x60`, tail-calls `f_7001b7cd98` | I |
| `0x7001b80680` | locks mutex, decrements 64-bit counter over objects at `+0x2008` | I |
| `0x7001b80a20` | branches on two float flags, tail-calling `f_7001b56150` or `f_7001b560f0` | I |
| `0x7001b80a44` | indexes `0xf8`-byte entries at `+0x1d0` by a count | I |
| `0x7001b80ad8` | constructor stores vtable and zeroes fields `+0x38`..`+0xc0` | I |
| `0x7001b81180` | clears list at `+0x38` and stores tagged pointer at `+0x20` | C |
| `0x7001b819e0` | returns this`+0x2d8` sub-object | I |
| `0x7001b819f0` | writes element offsets 1x/3x/4x of size `x0`*`x2` | I |
| `0x7001b81a40` | validates count <= `0x14` then copies bytes `+0x2e`/`+0x2f` | I |
| `0x7001b81c10` | wraps index modulo count at `+0x2`, copies bytes `+0x12`/`+0x13` | I |
| `0x7001b81c90` | validates member count then stores a byte at `+0x14` | I |
| `0x7001b81e60` | wraps index modulo count and copies fields at `+0x10`/`+0x14` | I |
| `0x7001b81ee0` | computed-index virtual dispatch through `LD64[table+0x8]` | I |
| `0x7001b81f54` | computes out-param size `0x80` + `x1`*`0x90`, stride `0x10` | I |
| `0x7001b81f74` | constructor stores vtable and end pointer, calls `f_7001b81fb0` | I |
| `0x7001b81fb0` | clears `0x90`-byte array at `+0x80` and recurses into itself | I |
| `0x7001b82250` | powf gain from table at `+0xa48`, then calls `f_7001b79a60` | I |
| `0x7001b82380` | locks mutex and stores fields `+0x34`/`+0x20` on object `+0x2008` | I |
| `0x7001b82788` | computes aligned allocation size `x2`*`0x18` + `x2`*`0x400` + `0x250` | I |
| `0x7001b827c4` | constructor stores vtable and zeroes `+0x78`..`+0x88` | I |
| `0x7001b827e4` | virtual constructor/parser with assertions calling helper `f_7001b82920` | I |
| `0x7001b83540` | clears flag `+0x2d` then runs huge wwsDsp processing block | I |
| `0x7001b893f0` | loops channels at `+0x18` with virtual dispatch, early-out on nulls | I |
| `0x7001b89730` | large per-channel processing opening with memset, skips null `x2` | I |
| `0x7001b8c7a0` | type-tag `0x68` check then dispatch through a large body | I |
| `0x7001b8cd90` | validates pointers and alignment then writes out-flag 1 | I |
| `0x7001b8d1c0` | validated 64-bit block kernel with alignment and length checks | I |
| `0x7001b8db80` | per-element block wrapper calling `f_7001b8fe80` | I |
| `0x7001b8e3a0` | validates pointers then writes out-flag 1 for second kernel | I |
| `0x7001b8e7b0` | validates alignment then delegates to `f_7001b8f190` | I |
| `0x7001b8f190` | loop wrapper calling `f_7001b90330` per element | I |
| `0x7001b8f9a0` | dispatches channels to `f_7001b8db80`/`f_7001b8f190`, indexes table `+0xae8` | I |
| `0x7001b8fe80` | asserts then calls three block kernels and stores `+0x1c` | I |
| `0x7001b8ffd0` | rejects 0.0/1.0 arguments then runs block kernel, sets flag | I |
| `0x7001b90330` | asserts then calls `f_7001b8e7b0`, `f_7001b8e3a0`, `f_7001b90480` | I |
| `0x7001b90480` | validated 720-op block kernel with virtual tail dispatch | I |
| `0x7001b91040` | type-tag `0x68` check then a very large routine | I |
| `0x7001b92fa0` | tests pointer `+0x80` and sign of `+0x88`, clears `+0x30` | I |
| `0x7001b931c0` | sinf/cosf/sqrtf pan-gain computation with 14 callers | C |
| `0x7001b93620` | double-precision sin/cos/sqrt attenuation computation | C |
| `0x7001b93fd0` | copies blocks with memcpy using counts at `+0x28`/`+0x14` | C |
| `0x7001b96794` | selects table entry 1 or 3 from flags, stores at `+0x468` | I |
| `0x7001b967e0` | reads pointer `+0x468` and runs a 400-op routine | I |
| `0x7001b96f60` | indexes table at `+0x8a8` by type code, returns 0 for null | I |
| `0x7001b97620` | returns 1 unless parameter is nonzero, then runs 2300 ops | I |
| `0x7001b99cec` | selects 1 or 3 from flags then runs long routine | I |
| `0x7001b9b730` | bounds-checks counts at `+0x20`/`+0x24` before dispatch | I |
| `0x7001b9bf20` | ORs four 128-bit fields to test emptiness, then long routine | I |
| `0x7001b9da20` | computes filter coefficients with powf/exp2f/atanf for type `x1` | C |
| `0x7001b9dde0` | very large atanf-based mixing core of 5104 bytes | C |
| `0x7001b9f900` | exponential/power curve computation used by `f_7001ba2e80` | C |
| `0x7001ba1564` | selects table row by flags then dispatches via `LD64[row+0x8]` | I |
| `0x7001ba1f50` | clears 16-byte entries after `+0x60`, count from `+0x58` | C |
| `0x7001ba2d50` | clears 32-byte entries after `+0x128`, count from `+0x120` | C |
| `0x7001ba4ef4` | selects 1 or 3 from flags at `+0x8`/`+0x10` | I |
| `0x7001ba4f20` | copies sample blocks from `+0x48` with memcpy | C |
| `0x7001ba5ef0` | masks positive length from `+0x18` and clears a block | I |
| `0x7001ba663c` | returns 0 or 3 from byte flag at `+0xa` | I |
| `0x7001babc70` | clears state then fma-interpolates into `+0x44`/`+0x64` | I |
| `0x7001bac250` | loads vectors from `+0x18`..`+0x58` for interpolation | I |
| `0x7001bac3d0` | loads vectors and stores pointer/count at `+0x0`/`+0x10`/`+0x18` | I |
| `0x7001bac650` | negates float at `+0x18` and runs long interpolation loop | I |
| `0x7001bafa80` | masks reference count at `+0x8` with `0x7fffffff` | I |
| `0x7001bb25b0` | splits work by 4-way count at `+0x11c` | I |
| `0x7001bb2d80` | large sqrtf block processor guarded on nonzero pointers | C |
| `0x7001bb8b10` | mixes component vectors from `+0x38`/`+0x48` by scalar splats | I |
| `0x7001bb8f30` | clamps length to (`+0x20` - `+0x18`) then calls `f_7001bb8b10` | I |
| `0x7001bb999c` | tests flag at `+0x8` then runs a 1000-op routine | I |
| `0x7001bbaaa8` | tests flag at `+0x8` then short virtual dispatch | I |
| `0x7001bbac10` | checks frame range `+0x18`..`+0x20` then processes | I |
| `0x7001bbb83c` | flag test at `+0x8` then long per-element loop | I |
| `0x7001bbd9b0` | vector math with sign masks and 1.4375 scale | I |

</details>
<details>
<summary><code>0x7001bc0000</code> to <code>0x7001bfffff</code> · 146 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001bc0480` | type-tag 0xc check then large dispatch | I |
| `0x7001bc1c30` | type-tag `0x68` check then dispatch | I |
| `0x7001bc25d0` | clears 33-dword entries after `+0x80`, zeroes `+0x6c` | C |
| `0x7001bc3ef4` | selects 1 or 3 from flags, uses table `+0xcd0` | I |
| `0x7001bc4aa0` | clears `0x12c` bytes and copies three header fields | C |
| `0x7001bc4b80` | big state clear/copy then calls `f_7001bc5340` | I |
| `0x7001bc5340` | initialises accumulator buffer and fills it in a loop | I |
| `0x7001bc70e0` | atan2f/cosf phase offset when mode >= 2 | C |
| `0x7001bc72d0` | large effect routine guarded on byte flags, tail-calls `f_7001bcba80` | I |
| `0x7001bcba80` | sqrt normalisation with mode from `x1` (max 3) | C |
| `0x7001bcbdd0` | sets two filters via `f_7001bb60b0` with params at `+0x18` | I |
| `0x7001bd01a0` | calls `f_7001b967c0` and stores status float at `+0x3c` | I |
| `0x7001bd0370` | cosine-based update delegating to `f_7001bd01a0` | I |
| `0x7001bd15e0` | clears counters `+0x32c`/`+0x340` then long routine using `+0x348` | I |
| `0x7001bd4020` | log/sqrt attenuation with distance vector, zeroes `+0x18` | C |
| `0x7001bd6020` | selects 1 or 3 from flags at `+0x8`/`+0x10` | I |
| `0x7001bd6040` | log/sqrt attenuation with a scaled two-float input | C |
| `0x7001bd7340` | picks 1 or 3 from flags then a very long routine | I |
| `0x7001bd9380` | marshals count at `+0x1c` and calls `f_7001bdc8d0` | I |
| `0x7001bd9e40` | forwards pointer at `+0x0` to `f_7001bdc2f0` and returns 0 | I |
| `0x7001bd9e60` | type-tag `0x14` check then dispatch | I |
| `0x7001bda0bc` | reads an int through `f_7001bdc8c0` and returns it | I |
| `0x7001bda0f0` | indexes 64-byte records at table`+0xf10`, scales by 0.001 | I |
| `0x7001bda2c0` | log10/pow fader curve scaled by field `+0xb8` | C |
| `0x7001bda540` | clears state and computes fader curve via `f_7001bda2c0` | I |
| `0x7001bda7f0` | interpolates curve breakpoints at `+0xc4`/`+0xd0`/`+0xd4` | I |
| `0x7001bdab20` | interpolates up to four segments via `f_7001bda7f0` | I |
| `0x7001bdc0c0` | sets bit 1 of `+0xe88`, stores param at `+0xec0`, powf curve | I |
| `0x7001bdc8c0` | reads field `+0xe8c` and stores it through `x1` | I |
| `0x7001bdf340` | selects 1 or 3 from flags at `+0x8`/`+0x10` | I |
| `0x7001bdf360` | clamped interpolation with -1/1/0.5 limits from `+0x3c` | I |
| `0x7001bdf500` | same clamped interpolation, longer variant with 1319 ops | I |
| `0x7001be0c60` | combines two nodes via `f_7001be0510`/`f_7001be0910` using flags `+0x10` | I |
| `0x7001be1720` | clears 8-byte entries from `+0x4c`, count from `+0x8` | C |
| `0x7001be2560` | clears two `0x400`-byte buffers at `+0xc0` and `+0x588` | C |
| `0x7001be49f0` | clears 32-byte records after `+0x14e8`, count from `+0x14e0` | C |
| `0x7001be6d60` | masks reference count at `+0x8` with `0x7fffffff` | I |
| `0x7001be7200` | iterates parameter blocks at `+0x58` calling `f_7001b974c0`/`f_7001b97380` | I |
| `0x7001be852c` | flag test at `+0x8` then a 420-op routine | I |
| `0x7001be8c70` | type-tag `0x68` check then dispatch | I |
| `0x7001be9610` | writes 0, -1, 0 to `+0x0`/`+0x4`/`+0x8` | I |
| `0x7001bea384` | flag test at `+0x8` then long per-channel loop | I |
| `0x7001bec2f0` | clears a `0x6e0`-byte object | C |
| `0x7001bf12d8` | selects 1 or 3 from flags then 947-op body | I |
| `0x7001bf22bc` | selects 1 or 3 from flags then dispatches via `LD64[row+0x8]` | I |
| `0x7001bf40a0` | masks reference count and zeroes `+0xc`/`+0x18`/`+0x1c` | I |
| `0x7001bf4388` | copies a run via memcpy sized from `+0x18`/`+0x1c` | C |
| `0x7001bf4460` | memcpy block using count at `+0x18` with type constants | C |
| `0x7001bf47c4` | reads an int out-parameter via `f_7001b8aad0` | I |
| `0x7001bf47f4` | plugin reset: clears `+0x188` and rebuilds buffer at `+0x58` | I |
| `0x7001bf4d38` | computes aligned size (`LD32[x3]+0xf`) & ~0xf plus `0x220` | I |
| `0x7001bf4d5c` | constructor sets vtable`+0x570`, zeroes `+0x78`, tail-calls `f_7001bf47c4` | I |
| `0x7001bf5290` | clears global flag `+0x2d` then rebuilds via `f_7001bf4830` | I |
| `0x7001bf5864` | computes allocation size from shift by (count+9) plus `0x220` | I |
| `0x7001bf58c4` | constructor sets vtable`+0x610` then calls `f_7001b434fc` | I |
| `0x7001bf5a20` | builds per-entry table at `+0x214` with 16-byte stride | I |
| `0x7001bf5c80` | big setup: log10f conversion, memcpy, ends calling `f_7001b7cf00` | I |
| `0x7001bf6544` | calls `f_7001b7cf60` then virtual tail dispatch with size <<10 | I |
| `0x7001bf6590` | copies channels, count at `+0x29`, clearing each via memset | I |
| `0x7001bf6610` | exponential decay with constant `0x37270000` | C |
| `0x7001bf6770` | reads `+0x180` and stores derived value into `x19` | I |
| `0x7001bf685c` | clears `+0x30`, sets flag `+0x40`, calls `f_7001b7cf00`, returns 1 | I |
| `0x7001bf69b0` | clears `0x240` bytes at `+0x90` and clamps against `0x100` | C |
| `0x7001bf6ad0` | large effect update: zeroes state, calls `f_7001bf6610`/`f_7001b7cff0` | I |
| `0x7001bf7430` | randomised sine modulation writing at `+0x60` | C |
| `0x7001bf7970` | returns this`+0x650`, the channel frequency multiplier | C |
| `0x7001bf7980` | constructor initialising four sub-objects around offset `+0x1004` | I |
| `0x7001bf7bc0` | binds source from `+0x114` and tail-calls `f_7001bfc448` | I |
| `0x7001bf7c68` | sets up six playhead helpers when `x2` equals -1 | I |
| `0x7001bf7e88` | when `+0xbc` equals 1 computes positions, stores `+0x157c` | I |
| `0x7001bf7fdc` | fmods a position, copies `+0x0`/`+0x10` header, clears `+0x1550` | I |
| `0x7001bf8070` | advances playhead: fmod position then selects next frame | I |
| `0x7001bf82b0` | wraps a position with fmodf over the rate at `+0x8` | C |
| `0x7001bf8610` | wraps the second (stereo) position with fmodf | C |
| `0x7001bf8994` | converts time to sample index then tail-calls `f_7001bf8fc0` | I |
| `0x7001bf89e0` | sample-accurate sequencer step calling six playhead helpers | I |
| `0x7001bf8fc0` | mix/advance loop wrapping positions and mixing via `f_7001bfca60` | I |
| `0x7001bf96a8` | reads a float from array at `+0x30` indexed by `+0xc` stride | I |
| `0x7001bf96c0` | accumulates up to `x5` samples from `+0x30`, returns 1.0 fallback | I |
| `0x7001bf96f8` | initialises state: null pointer, count 1, flag 1 | I |
| `0x7001bf9710` | steps a state machine on flag `+0x11c`, advancing `+0x110` | I |
| `0x7001bf98d4` | sets status 1 and tail-calls `f_7001bfcb90` with `+0x190` | I |
| `0x7001bf9a14` | clears four sub-objects via `f_7001bfcb80` then builds list | I |
| `0x7001bf9df0` | clears two sub-objects at `+0x0`/`+0x1c` and zeroes `+0x30` | I |
| `0x7001bf9e20` | switches on state at `+0x30` (0 or 1) calling list helpers | I |
| `0x7001bf9f58` | per-frame update: copies flags to `+0x138` and steps `f_7001bf9710` | I |
| `0x7001bfa0b8` | constructor initialising sub-lists at `+0x18` and `+0xa8` | I |
| `0x7001bfa1e4` | copies a `0x40`-byte parameter block to `+0x13c` | I |
| `0x7001bfa220` | resets a small struct's fields `+0x0`..`+0x34` | I |
| `0x7001bfa244` | initialises a curve struct from header counts at `+0x0`/`+0x2`/`+0x4` | I |
| `0x7001bfa288` | steps index back one and computes a float delta | I |
| `0x7001bfa2d0` | advances index +1 and reloads the 0xc-byte record at `+0x7c` | I |
| `0x7001bfa304` | writes constant `0x46ab0000` and interpolated value into a record | I |
| `0x7001bfa394` | same interpolation, stores count at `+0x10` | I |
| `0x7001bfa430` | binds source table and base pointer from index at `+0x18` | I |
| `0x7001bfa454` | stores a signed step and clamps against `+0x14` minus 2 | I |
| `0x7001bfa4c0` | randomised step bounded by the count at `+0x14` | I |
| `0x7001bfa630` | random/cos jitter, stores a wrapped value into `+0x11c` | I |
| `0x7001bfa840` | fills a `0x120`-byte table with the mask `0xffff` | I |
| `0x7001bfa890` | resets two `0x120`-byte tables and clears `+0x240` | I |
| `0x7001bfa8c0` | clears `+0x240` then randomises entries when count `+0x10` set | I |
| `0x7001bfaa60` | wraps an index within `+0x14` and returns the 0xc-byte record | I |
| `0x7001bfab10` | wraps an index backwards past `+0x14`, returns record pointer | I |
| `0x7001bfabb8` | stores a 12-byte pitch param at `+0x6b4`, tail-calls `f_7001bfb4a0` | I |
| `0x7001bfb100` | converts an int parameter to float then runs a 230-op block | I |
| `0x7001bfb4a0` | renders voice buffers at `+0x518` via `f_7001bfb680` and `f_7001bfb950` | I |
| `0x7001bfb680` | calls fmodf inside large routine that spills v8-v15 and callee registers | I |
| `0x7001bfb950` | second fmodf variant with same vector spills and 800-byte body | I |
| `0x7001bfbc70` | writes vtable to +0, resets fields, initialises five `0x44`-byte blocks | I |
| `0x7001bfbf48` | destructor: stores vtable, releases sub-objects at `+0x62c` and `+0x670`, frees | I |
| `0x7001bfbfac` | resets object fields and writes float constants at `+0xc` and `+0x34` | I |
| `0x7001bfc010` | copies a `0x24`-byte parameter block from `x1` into this`+0x8` | I |
| `0x7001bfc034` | adds 1.0 to `+0x2c` and forwards to `f_7001bfc06c` after copying `x1` | I |
| `0x7001bfc06c` | weights the float array at `+0x4` by index `+0x38`, sets state `+0x30` | I |
| `0x7001bfc1a0` | initialises channel: stores `x1` at `+0x120`, clears `+0x138`, calls `f_7001bfc5ac` | I |
| `0x7001bfc208` | copies 12 bytes to `+0x128` and marks state `+0x144` as 1 | I |
| `0x7001bfc228` | scales int `x1` by float `+0x130` and sets state `+0x138` = 4 | I |
| `0x7001bfc2a0` | tests counter `+0x140` then returns table entry indexed by `x1` and `0x3f` | I |
| `0x7001bfc550` | zeroes sixteen 16-byte slots from `+0x10` through `+0xf0` | I |
| `0x7001bfc5ac` | clears fields from `+0x8`, stores `x8` at `+0x108`, leaves 1.0 | I |
| `0x7001bfc7ec` | fills `+0x10` and `+0x20` with eight float constants | I |
| `0x7001bfc86c` | calls tanf when `+0x3c` or `+0x34` differs from zero | I |
| `0x7001bfc990` | calls `f_7001bfc7ec` five times to init blocks at +4 to `+0x158` | I |
| `0x7001bfc9e0` | stores `x1` at +0, builds float setup when `x1` is at least 1 | I |
| `0x7001bfca60` | runs `f_7001bfc86c` when the count at +0 is at least 1 | I |
| `0x7001bfcacc` | selects sin or cos by mode `x0` with double constants | I |
| `0x7001bfcb5c` | classifies the float at +0 into index 0, 1 or 2 | I |
| `0x7001bfcb90` | writes state words 0, 1, 2 and stores `x1` at `+0xc` | I |
| `0x7001bfcba4` | advances phase at `+0x10` and evaluates cos for the envelope | I |
| `0x7001bfcc50` | advances a second phase at `+0x10` and evaluates cos | I |
| `0x7001bfcd04` | returns 1 when `+0x10` exceeds `+0x8`, else 0 | I |
| `0x7001bfcd24` | computes cosf of the phase at `+0x10` with constant `0x40490000` | I |
| `0x7001bfcdcc` | returns 1 when `+0x10` is not less than `+0x0` | I |
| `0x7001bfcddc` | writes state words 0,1,3,4 and picks 0 or 2 by sign | I |
| `0x7001bfce10` | returns on null, calls `f_7001bfcef0`, locks `+0x7d8`, copies data | I |
| `0x7001bfd090` | Bink helper: clears `+0x14`, calls `f_7001c1c360`, copies via memcpy | I |
| `0x7001bfd440` | compares two Bink contexts `+0x6b0` pointers and stores timing at `+0x6e0` | I |
| `0x7001bfecf0` | checks flag `+0x6ec`, calls `f_7001c03110`, updates `+0x1c8` and `+0x73c` | I |
| `0x7001bfee20` | large Bink update: gates on `+0x1c` and `+0x4c`, calls six helpers | I |
| `0x7001bff350` | decodes a frame when `+0x758` set and `+0x268` empty, clears `+0x388` | I |
| `0x7001bff540` | acquires `+0x1d8` then forwards to `f_7001bfee20` with flag `0x300` | I |
| `0x7001bff590` | returns early if `+0x1c` or `+0x1c4` set, else calls `f_7001bfecf0` | I |
| `0x7001bff5f0` | gates on `+0xf0` and `+0x1d4` then calls `f_7001bff790` and `f_7001bffc70` | I |
| `0x7001bff790` | rebuilds the queue under the `+0x1d8` mutex using memset | I |
| `0x7001bffa00` | pops the buffer at `+0x260`, decrements `+0x1d4`, memmove shifts queue | I |
| `0x7001bffe30` | walks the `+0x270` table by index `x1` and frees via `f_7001c1d0b0` | I |

</details>
<details>
<summary><code>0x7001c00000</code> to <code>0x7001c3ffff</code> · 141 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001c005d0` | switches track when `+0x1c4` differs, locking queue and signalling waiters | I |
| `0x7001c007a0` | seek path: tests `+0x6d8` and `+0x1c4` then calls `f_7001bffa00` | I |
| `0x7001c00b20` | frees queued nodes while `+0x1d4` exceeds 0, walking list at `+0x298` | I |
| `0x7001c00fb0` | appends bytes to a buffer and sets the NUL terminator with ST8 | I |
| `0x7001c015c0` | calls `f_7001c01420` twice around a stack store of `x1` | I |
| `0x7001c01600` | when `+0xf0` is set waits on condvar then calls `f_7001bff350` | I |
| `0x7001c016e0` | atomic add at `+0x8d8`, then sleeps or yields via `nn::os` | I |
| `0x7001c01790` | memcpy of `x2` items choosing source `x19` or `x23` | I |
| `0x7001c01800` | tests flag byte at `-0x295` then waits on the mutex at `+0x508` | I |
| `0x7001c01830` | turns a count at `-0x10` into milliseconds, sleeps, unlocks `+0x758` | I |
| `0x7001c01940` | loops thirteen times: locks `+0x758`, calls `f_7001bffa00`, waits condvar | I |
| `0x7001c01b20` | locks the mutex at this`-0x2b8+0x508` when the flag is clear | I |
| `0x7001c01b40` | unlocks the same mutex, no-op when the flag byte is set | I |
| `0x7001c01b60` | waits on the mutex at `+0x508` then unlocks it | I |
| `0x7001c01bb0` | worker loop locking `+0x758`, waiting, polling `f_7001c01f50` and `f_7001c02050` | I |
| `0x7001c01f50` | sets `+0x1c` to 1 when the `+0x380` flag is nonzero | I |
| `0x7001c01fe0` | makes the virtual call at `+0x2e8` when flags `+0x380` and `+0x4c` are clear | I |
| `0x7001c02050` | returns `0x80` or a value from the `+0x370` and `+0x378` fields | I |
| `0x7001c020c0` | locks `+0x7d8` when `+0x750` set and reads the `+0x970` field | I |
| `0x7001c02180` | second teardown helper using lock `+0x858` and flag `+0x8dc` | I |
| `0x7001c02240` | locks `+0x758` and polls `f_7001c1c900` until it reports free | I |
| `0x7001c02300` | calls `f_7001c010f0` and returns 1 | I |
| `0x7001c023d0` | virtual call at `+0x110`, skipped when bit 23 of `x2` is set | I |
| `0x7001c024a0` | iterates, dispatching the function pointer at `+0x40` and incrementing `x22` | I |
| `0x7001c025d0` | timing loop calling `f_7001c02d90` and subtracting from the `+0x120` counter | I |
| `0x7001c02b10` | rounds a size up to a page and clamps it to `0x41000` | I |
| `0x7001c02b40` | page-aligns `x22+0xfff` then forwards to `f_7001c02d90` | I |
| `0x7001c02c00` | calls the `+0x40` pointer then clears the `+0xe38` field | I |
| `0x7001c02c80` | handles flag bits, clears `+0xe4` when it equals 1, calls `f_7001c02d90` | I |
| `0x7001c02d90` | state step: reads `+0xd0` and `+0xe4`, stores `+0xdc` | I |
| `0x7001c03110` | returns elapsed milliseconds from `nn::os` ticks divided by the tick frequency | C |
| `0x7001c03150` | destroys the system event at `+0x150` when flag `+0x178` is set | C |
| `0x7001c03170` | audio teardown: stops and closes the renderer, destroys event, marks `+0x14c` | C |
| `0x7001c03360` | zeroes the `0x1c0`-byte voice struct then calls `f_7001c039e0` | I |
| `0x7001c03490` | requests renderer update, collects released wave buffers, updates `+0x40` | C |
| `0x7001c035d0` | returns 1 and computes a sample offset from `+0x54` times `+0x40` | I |
| `0x7001c03610` | starts the voice with `SetVoicePlayState` then updates the renderer | C |
| `0x7001c03750` | stores the wave offset at `+0x30` clamped to `0xffff`, then `f_7001c03c80` | I |
| `0x7001c03790` | stores a second offset at `+0x34` clamped to `0x10000` | I |
| `0x7001c037d0` | updates the voice under lock `+0xc8` and returns `x19` | I |
| `0x7001c03870` | checks voice flag `+0x44` then calls `f_7001c039e0` and `f_7001c03de0` | I |
| `0x7001c038e0` | releases the voice via `f_7001c03de0` and frees the `+0x20` buffer | I |
| `0x7001c03930` | clamps `x2` to 6 channels, memsets state, calls `f_7001c03c80` | I |
| `0x7001c039e0` | acquires a memory pool and voice slot, attaches the pool, sets destination | C |
| `0x7001c03bc0` | appends a wave buffer at index `x1` using a `0x40` stride | C |
| `0x7001c03c80` | applies voice and mix volumes then requests a renderer update | C |
| `0x7001c03de0` | stops the voice, detaches its pool, releases the slot, waits | C |
| `0x7001c04000` | packs samples when the format field at `+0x4` equals 1 | I |
| `0x7001c04250` | packs samples: shifts indices, converts with `SQXTUN`, stores 128 bits | I |
| `0x7001c04360` | dispatches to `f_7001c08210` or `f_7001c043c0` and returns nonzero status | I |
| `0x7001c043c0` | large bitstream decode: reads bits and builds coefficient blocks | I |
| `0x7001c08210` | second large decode path using `f_7001c0af30` and `f_7001c16440` | I |
| `0x7001c0a500` | bit reader: consumes bits, decrementing count `+0x10` and shifting `+0x0` | I |
| `0x7001c0a920` | bit reader helper extracting up to two bits using the `+0x10` count | I |
| `0x7001c0aa10` | sign-extends the decoded value when count `+0x10` is at most 8 | I |
| `0x7001c0ab90` | decodes one coefficient block through four Huffman and transform stages | I |
| `0x7001c0ad60` | second block decode path via `f_7001c15560` and `f_7001c15650` | I |
| `0x7001c0af30` | applies mode flags `0x88` and `0x20` to coefficients and clamps output | I |
| `0x7001c0b230` | coefficient scan branching on the count stored at `+0x10` | I |
| `0x7001c0b7c0` | prefetches with `f_7001c15b80` and reads stack arguments `+0x20` and `+0x28` | I |
| `0x7001c0bb00` | large block decode reusing `f_7001c14030`, `f_7001c14220` and both tail stages | I |
| `0x7001c0c570` | large second-path block decode via `f_7001c15560` and `f_7001c15650` | I |
| `0x7001c0cc50` | largest decoder: reconstructs a plane via `f_7001c15bd0` and `f_7001c04250` | I |
| `0x7001c14030` | counts set bits of `x1` and stores the block width at `+0x10` | I |
| `0x7001c14220` | transform stage calling `f_7001c153f0` then butterflies over the block | I |
| `0x7001c14c00` | processes coefficient groups only when `x0` and 0xf is nonzero | I |
| `0x7001c14f40` | scales coefficients via a table and shifts right by 6 into 16-bit | I |
| `0x7001c153f0` | inits a bit reader: clamps count to 8, clears `+0x20` and `+0x30` | I |
| `0x7001c15560` | looks up a nibble in the table at `+0x170` and merges the bits | I |
| `0x7001c15650` | second transform stage forwarding to `f_7001c15a20` | I |
| `0x7001c15a20` | second bit-reader init: clamps to 8 and clears the `+0x0` field | I |
| `0x7001c15b80` | prefetch-only helper touching `x0` to `x1` with no result stored | I |
| `0x7001c15bd0` | packs output rows of 16-bit samples through `f_7001c04250` | I |
| `0x7001c16440` | wrapper: count bits, init reader, call `f_7001c16720` | I |
| `0x7001c164e0` | second wrapper: nibble lookup, reader init, call `f_7001c16720` | I |
| `0x7001c16580` | third wrapper: popcount, transform, call `f_7001c16720` | I |
| `0x7001c16650` | fourth wrapper: lookup, transform, call `f_7001c16720` | I |
| `0x7001c16720` | runs the block copy only when the pointer at `+0x0` is set | I |
| `0x7001c16d10` | checks the `x1` range `+0x0` versus `+0x10` then calls `f_7001c16da0` | I |
| `0x7001c16da0` | top-level decode calling five stages, returns the count at `+0x10` | I |
| `0x7001c170f0` | reconstructs `0x40`-wide rows advancing in 8-byte steps from `x2` | I |
| `0x7001c188d0` | checks field `+0x10` against `0x1c` and reconstructs from `+0x0` | I |
| `0x7001c18d40` | sizes a buffer from `+0x10` minus `+0x0` then calls two copy helpers | I |
| `0x7001c18de0` | computes an aligned size then calls `f_7001c1d6c0` and `f_7001c190d0` | I |
| `0x7001c18ee0` | second aligned-size helper calling `f_7001c1d800`, `f_7001c190d0`, `f_7001c19000` | I |
| `0x7001c19000` | advances the position: adds `x2` into `+0x20` and reports overflow | I |
| `0x7001c190d0` | copies (`x2`>>6) 64-byte blocks from `x1` to `x0` | I |
| `0x7001c191a0` | aligns the size in `[x4]` to 16 bytes then calls `f_7001c19520` | I |
| `0x7001c19520` | zeroes a buffer then runs five block-copy helpers over it | I |
| `0x7001c1adc0` | fills when the `+0x0` range differs, comparing the `+0x38` field | I |
| `0x7001c1b050` | second compare-and-fill copy helper with the same range checks | I |
| `0x7001c1b2d0` | copies a block matching `+0x10` against `+0x38`, zero fill on mismatch | I |
| `0x7001c1b500` | second variant of the `+0x10` versus `+0x38` block copy | I |
| `0x7001c1b730` | copies an image block writing 16-bit values via `f_7001c1c150` | I |
| `0x7001c1b9c0` | scans the block by type `+0x10` and calls `f_7001c1c0a0` | I |
| `0x7001c1c0a0` | byte-scan loop copying from `x2` until the `x8` bound | I |
| `0x7001c1c150` | stores 16-bit pixels with `ST16[x0]`=`x1` for `x2` items | I |
| `0x7001c1c1f0` | returns a thread index from the table at `+0xd20` indexed by `+0x4` | I |
| `0x7001c1c310` | maps `x0` against constants `0x6832` and `0x96cd` into a table | I |
| `0x7001c1c470` | load-acquire of the 64-bit value at `x0`, returned | I |
| `0x7001c1c480` | compare-and-swap loop updating the 64-bit word at `x1` | I |
| `0x7001c1c4c0` | atomic 32-bit add of `x1` at `x0` | I |
| `0x7001c1c500` | atomic 64-bit add of `x1` at `x0` | I |
| `0x7001c1c610` | maps a 5-bit index through the byte table at `+0xd3e` | I |
| `0x7001c1c680` | creates and starts a thread with a core mask via `nn::os` | C |
| `0x7001c1c790` | virtual call through `+0x1f8` storing the result at `+0x1d8` | I |
| `0x7001c1c7c0` | waits for and destroys the thread at `+0x1f8`, returns `+0x1d8` | C |
| `0x7001c1c800` | sets the core mask of the thread object at `+0x1f8` | C |
| `0x7001c1c820` | initialises the internal mutex and condition variable at `+0x28` | C |
| `0x7001c1c870` | finalises the mutex and condition variable behind `+0x78` | C |
| `0x7001c1c8a0` | unlocks and decrements `+0x30`, broadcasting when the count hits zero | C |
| `0x7001c1c900` | locks the `+0x28` mutex or waits, using the current thread | I |
| `0x7001c1c9a0` | waits on the condvar with optional timeout while holding the mutex | C |
| `0x7001c1cb20` | claims the mutex or waits on the condition variable | I |
| `0x7001c1cba0` | initialises mutex at `+0x28` seeded with `x1` plus a condvar | C |
| `0x7001c1cbf0` | finalises mutex and condvar only when the `+0x2e` marker is 2 | C |
| `0x7001c1cc30` | waits on the condvar with an optional timeout after locking | C |
| `0x7001c1cd10` | wakes waiters with signal or broadcast after locking | C |
| `0x7001c1ced0` | vtable open: `nn::fs::OpenFile` read-only, returns the file size | C |
| `0x7001c1cf30` | vtable read: loops `nn::fs::ReadFile` until `x20` bytes are consumed | C |
| `0x7001c1cfe0` | vtable close: `nn::fs::CloseFile` and clears the handle field | C |
| `0x7001c1d010` | frees a heap block through its arena pointer at `+0x160` | I |
| `0x7001c1d0e0` | sets the flag byte at `+0x170` to 1 once | I |
| `0x7001c1d100` | dispatches row conversion when `x2` is at most `0x800` to three helpers | I |
| `0x7001c1d350` | converts a row up to `0x101` samples in 4-element groups | I |
| `0x7001c1d540` | clamps row length to `0x800` then calls `f_7001c1dbf0` and `f_7001c1d100` | I |
| `0x7001c1d6c0` | second clamp calling `f_7001c1dac0` then `f_7001c1d540` | I |
| `0x7001c1d800` | third clamp using `x4` calling `f_7001c1dac0` then `f_7001c1d540` | I |
| `0x7001c1d950` | runs `f_7001c1dc90` when `x5` and `x6` differ | I |
| `0x7001c1dac0` | runs `f_7001c1de20` when the count `x2` exceeds 0xf | I |
| `0x7001c1dbf0` | averages 16-byte blocks with weights from the table at `+0x560` | I |
| `0x7001c1dc90` | mixes four planes in 8-byte groups, storing the result at `+0x18` | I |
| `0x7001c1dd50` | second four-plane mixture writing its result at `+0x1c` | I |
| `0x7001c1de20` | doubles the float at `x1` and multiplies by constant `0x3fb50000` | I |
| `0x7001c1deb0` | recursive per-row resampling loop indexing tables at `+0xe0` | I |
| `0x7001c1e1e0` | per-row filter indexing table `0x620` by (`x3`<<8), writes `+0x8` | I |
| `0x7001c1e510` | second per-row filter variant writing into its output plane | I |
| `0x7001c1e860` | multi-tap filter using three zeroed stack vectors | I |
| `0x7001c1f030` | bit reader consuming up to two bits and updating `x1` fields | I |
| `0x7001c1f410` | wrapper decoding values with `f_7001c1f030` and zeroed stack state | I |
| `0x7001c1f8b0` | startup: initialises `nn::mem` `StandardAllocator` and the `+0x178` block | C |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
