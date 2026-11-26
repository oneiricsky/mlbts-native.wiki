`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 6 of 7: 3,500 functions read from their own code (1,267 confirmed by a string or a named callee, 2,218 inferred from the operations, 15 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000b00000</code> – <code>0x7000b3ffff</code> · 568 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000b23e7c` | applies `x20` to the +`0x748` widget, stores +`0x128` | C |
| `0x7000b23f10` | applies 1 to the +`0x748` widget, stores +`0x128` | C |
| `0x7000b23fa8` | steps the +`0x748` widget then refreshes Color Fields | C |
| `0x7000b23fd8` | steps the +`0x748` widget then refreshes Color Fields | C |
| `0x7000b24008` | reads the +`0x748` clipboard widget via `f_70016a3024`, stores its id in +`0x128` and refreshes "Clipbo... | C |
| `0x7000b240e8` | clipboard availability check: `f_70016a3050` then `f_70016bcf20`, returning the +`0x12d` and +`0x13c` byt... | C |
| `0x7000b24174` | sets the +`0x748` widget to 0, stores +`0x128` | C |
| `0x7000b2420c` | steps the +`0x748` widget then refreshes Color Fields | C |
| `0x7000b2423c` | toggles the +`0x134` clipboard mode while the +`0x121` tool index is below 3, then re-syncs "Clipboar... | C |
| `0x7000b2433c` | for mode +`0x121` == 3 calls `f_70016a4560` and `f_70016a41d0` | I |
| `0x7000b2437c` | opens the layer colour picker: sets +`0x12f` to 1 and wires the "Color Fields"/`"LogoTeam%d_%d"` widg... | C |
| `0x7000b24694` | switches on layout byte +`0x123` and formats Horz%d | C |
| `0x7000b246fc` | switches on +`0x123` and rebuilds the Horz%d widgets | C |
| `0x7000b2476c` | builds the team-logo layer buttons, choosing `"Horz%d"` art through `f_7000b29700` for the +`0x123` lay... | C |
| `0x7000b248dc` | same `"LogoTeam%d_%d"` layer-button build as `0x7000b2476c` with a shorter tail (67 elided ops instea... | C |
| `0x7000b24a40` | for +`0x123` < 4 builds FavoriteColorSprite_%d from +`0x758` | C |
| `0x7000b24a80` | switches on +`0x123` building PresetColor%d%d and Horz%d | C |
| `0x7000b24b00` | resets the art-selector scroll bar: `f_70016bce20`, then `f_700133fcc0` with 1/`0xff`/1 and an "ArtSele... | C |
| `0x7000b24bf8` | returns a bool from the +`0x748` widget via `f_700169fa40` | I |
| `0x7000b24c18` | returns `f_700169fa40` result for the +`0x748` widget | I |
| `0x7000b24c38` | returns `f_700169fa40` result for the +`0x748` widget | I |
| `0x7000b24c58` | returns `f_700169fa40` result for the +`0x748` widget | I |
| `0x7000b24c78` | queries the +`0x748` widget with index 0 | I |
| `0x7000b24c98` | queries the +`0x748` widget with index 1 | I |
| `0x7000b24cb8` | queries the +`0x748` widget with index 2 | I |
| `0x7000b24cd8` | queries the +`0x748` widget with index 3 | I |
| `0x7000b24cf8` | queries the +`0x748` widget with index 4 | I |
| `0x7000b24d18` | tail-forwards +`0x750` to `f_70016b90fc` | I |
| `0x7000b24d20` | returns the +`0x716` flag unless layout +`0x123` is 5 | I |
| `0x7000b24d44` | getter for the byte at +`0x741` | I |
| `0x7000b24d4c` | toggles flag +`0x741` then refreshes via `f_7000b27b50` | I |
| `0x7000b24d70` | strcmp against the name at `x1`+`0x54a` then calls `f_70007accbc` | C |
| `0x7000b24e00` | gathers the LogoAll asset list and rebuilds logo widgets | C |
| `0x7000b24fec` | matches the tool name against "normal", "mask" and "erase" with strcmp and calls `f_70016a1000` for... | C |
| `0x7000b250a0` | handles the "FlipX" and "FlipY" commands by strcmp'ing them and calling `f_70016a11d0` | C |
| `0x7000b2512c` | atoi-parses an 8-way colour index, refreshes Color Fields | C |
| `0x7000b251d0` | dispatches the "save" logo command: writes "duration_sec"/"uirks" telemetry and touches "Clipboar... | C |
| `0x7000b25770` | parses the scroll-bar value with atoi and applies it to the +`0x750` "ArtSelectScrollBar" through f... | C |
| `0x7000b25a78` | reads the +`0x750` widget value and applies it, then Color Fields | C |
| `0x7000b25b7c` | strcmp on the name at `x1`+`0xd2b`, then applies the preset | C |
| `0x7000b25c60` | sets the favourite-colour index at +`0x758` and refreshes the `"FavoriteColorSprite_%d"` sprite; strc... | C |
| `0x7000b25cfc` | clears a buffer with memset and commits it via `f_70016aa000` | C |
| `0x7000b25dc4` | for tab +`0x120` <= 8 applies logos and refreshes | C |
| `0x7000b25e5c` | loads the logo buffer with memset and stores count +`0x7b8` | C |
| `0x7000b25edc` | for tab +`0x120` <= 8 applies logo set then `f_70016a57a0` | C |
| `0x7000b25fd4` | for tab +`0x120` <= 8 applies the selected logo | C |
| `0x7000b2606c` | builds the layer context menu: "Insert New", "Change Color", "Change Color on Selected", "Change... | C |
| `0x7000b26320` | builds the layer context menu with "Horizontal Flip", "Vertical Flip", "Mask Previous Layer/Group... | C |
| `0x7000b26518` | builds the "Load/Save Logo" dialog with "Save", "Load" and "Cancel" buttons; one trap site | C |
| `0x7000b265d0` | serialises the logo into the "data"/"image%d" payload with "logo_version" for the team in "unifor... | C |
| `0x7000b26a40` | constructor: vptr from +`0x240`, zeroes byte +`0x8ba` | I |
| `0x7000b26b8c` | vtable slot 0 destructor: releases the +`0x758` widget | I |
| `0x7000b26bd4` | frees and reinitialises the buffer pointer at +`0x18` | C |
| `0x7000b26cbc` | deleting destructor: calls `f_7000b26b8c` then frees | C |
| `0x7000b26ce0` | LogoEditor startup: warns about an active logo manager, then builds the "ArtSelectScrollBar"/"Col... | C |
| `0x7000b27044` | writes opaque `0xff` colour words around +`0x8b8` | I |
| `0x7000b270e0` | creates the `"FavoriteColorSprite_%d"` colour buttons for one row of the favourite-colour palette | C |
| `0x7000b27290` | lays out the preset colour grid: `"PresetColor%d%d"` tiles with the 10/25 float spacing stored at +... | C |
| `0x7000b27930` | builds the league colour grid from `"AmericanLeague_Color%d%d"` and `"NL_Color%d%d"` tiles, warning o... | C |
| `0x7000b27b50` | rebuilds the editor widget tree: bails when the +`0x7a0` pointer is null, else re-lays out via f_70... | I |
| `0x7000b27ea4` | screen refresh: calls `f_70007df4d0` and `f_70004dde54` to reset the online keyboard state, then re-r... | C |
| `0x7000b27fec` | draws the transform readout with "X: %4.1f", "Y: %4.1f" and "Rot: %4.1f" for the selected layer | C |
| `0x7000b286f0` | builds the stamp/gizmo pop-up: "Coarse"/"Fine" step buttons, the "^b2^ Stamp" label and the "Sel.... | C |
| `0x7000b28bc0` | formats the layer geometry line: sprintf of "W: %4.2f", "H: %4.2f" and "Expand: %4.1f" into the +... | C |
| `0x7000b28e20` | compares `f_70007abca4`(0,1) result to `x19` and updates the logo | I |
| `0x7000b28f38` | populates the "Edit Fields"/"Color Fields" list from the selected object and stores a value at +0... | C |
| `0x7000b290d0` | drives the HSV picker: shows "AdjustHueIndicator", "AdjustSatIndicator" and "AdjustValIndicator"... | C |
| `0x7000b29614` | falls back to id `0x13` when the global is null, applies logo | I |
| `0x7000b29700` | names the layer sprite `"Horz%d"` or `"Vert%d"` from the +`0x718` and +`0x719` flags and attaches it to t... | C |
| `0x7000b297e0` | falls back to id `0x13` then builds the favourite-colour sprite list | I |
| `0x7000b29918` | vtable slot 4 of the LogoEditor screen: returns the name pointer at `x0 + 0xb6d`, the literal "Logo... | C |
| `0x7000b29924` | vtable slot 10 of LogoEditor: fills the caller's 24-byte record from the +`0x280` field and the +0x... | I |
| `0x7000b29948` | deleting-destructor thunk at vtable `0x70021ad7b0` slot 1: frees the object at `x0` | C |
| `0x7000b2994c` | vtable slot 2 of `0x70021ad7b0`: +`0x18` check then tail-call `f_700089b3c0` with the +`0x10` buffer, siz... | I |
| `0x7000b299d8` | vtable slot 3 of `0x70021ad7b0`: null and +`0xc0` guard, then tail-dispatch through `x1` | I |
| `0x7000b29a28` | vtable slot 4 of `0x70021ad7b0`: getter for the field at +`0x18` | I |
| `0x7000b29a30` | vtable slot 5 of `0x70021ad7b0`: returns the constant 1 | I |
| `0x7000b29a38` | vtable slot 1 of `0x70021ad7f0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b29a5c` | virtual-dispatch thunk on +`0x10` and +`0x20`, tail-jumping through the slot in `x4` | I |
| `0x7000b29a78` | deleting-destructor thunk at vtable `0x70021ad818` slot 1: frees the object at `x0` | C |
| `0x7000b29a7c` | vtable slot 2: compares +`0x18` with `x3`, allocates `0x18` bytes | I |
| `0x7000b29b10` | vtable slot 3 of `0x70021ad818`: the same null and +`0xc0` guard, dispatching through `f_700089bee0` | I |
| `0x7000b29b60` | vtable slot 4 of `0x70021ad818`: getter for the field at +`0x18` | I |
| `0x7000b29b68` | vtable slot 5 of `0x70021ad818`: returns the constant 6 | I |
| `0x7000b29b70` | deleting-destructor thunk at vtable `0x70021ad858` slot 1: frees the object at `x0` | C |
| `0x7000b29b74` | virtual-dispatch thunk with the +`0x10` vtable and +`0x20` offset, jumping through `x7` | I |
| `0x7000b29b90` | deleting-destructor thunk at vtable `0x70021ad880` slot 1: frees the object at `x0` | C |
| `0x7000b29b94` | string container slot 2 of `0x70021ad880`: +`0x18` length compared with `x3`, then strlen/memmove rebui... | I |
| `0x7000b29ddc` | string container slot 3 of `0x70021ad880`: copy of the +`0x10` buffer after the capacity check, unwin... | I |
| `0x7000b29f3c` | vtable slot 4 of `0x70021ad880`: getter for the field at +`0x18` | I |
| `0x7000b29f44` | vtable slot 5 of `0x70021ad880`: returns the constant 2 | I |
| `0x7000b29f4c` | vtable slot 1 of `0x70021ad8c0`: stashes `x0` on the stack and forwards to `f_7001541118` | I |
| `0x7000b29f70` | virtual-base adjust thunk on the +0x8 pointer and +`0x18` offset with a tail dispatch through `x4` | I |
| `0x7000b29f8c` | allocates `0x20` bytes for a handle: type pointer from `x8` (+`0x8b0` then +`0x10`) plus two copied fields | I |
| `0x7000b29fd0` | vtable slot 4 of `0x70021ad8c0`: equality on +0x8 and the 16-byte value at +`0x10`; returns 1 on match | I |
| `0x7000b2a010` | reads "VSCPU_VALUE.SKILL_LEVEL.VCOUNT" and the "[%d]" entries under "XE_TEAMS", atoi'ing the "VS_... | C |
| `0x7000b2a140` | serialises the "XE_TEAMS" block into "blocked_csv": snprintf of "leaderboard_type", "leaderboard_... | C |
| `0x7000b2a5e8` | constructor: vptr from table +`0x918`, zeroes int +`0x98` | I |
| `0x7000b2a61c` | vtable slot 0 of the ExtraEarnings screen: tail-calls `f_70007e10f0`, the shared constructor | I |
| `0x7000b2a620` | deleting destructor: calls `f_7000b2a61c` then frees | C |
| `0x7000b2a644` | switches the arena sub-mode: calls `f_7000943f50` and `f_7000ab0188`, then logs the sub-mode transiti... | I |
| `0x7000b2a68c` | vtable slot 7: applies a team id, calling `f_7000943fa0` and storing `x19` into the +`0xf2c` field of t... | I |
| `0x7000b2a734` | vtable slot 4 of the ExtraEarnings screen: returns the name pointer at `x0 + 0xe3a`, the literal "d... | C |
| `0x7000b2a740` | vtable slot 10: fills the caller's 24-byte record from the +`0x650` field and the +`0x718` table entry | I |
| `0x7000b2a764` | deleting-destructor thunk at vtable `0x70021ad990` slot 1: frees the object at `x0` | C |
| `0x7000b2a768` | vtable slot 2 of `0x70021ad990`: +`0x18` check then tail-call `f_700089b3c0` with the +`0x10` buffer, siz... | I |
| `0x7000b2a7f4` | vtable slot 3 of `0x70021ad990`: null and +`0xc0` guard, then tail-dispatch through `x1` | I |
| `0x7000b2a844` | vtable slot 4 of `0x70021ad990`: getter for the field at +`0x18` | I |
| `0x7000b2a84c` | vtable slot 5 of `0x70021ad990`: returns the constant 1 | I |
| `0x7000b2a854` | vtable slot 1 of `0x70021ad9d0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2a878` | virtual-dispatch thunk on +`0x10` and +`0x20` with a tail jump through `x4` | I |
| `0x7000b2a894` | deleting-destructor thunk at vtable `0x70021ad9f8` slot 1: frees the object at `x0` | C |
| `0x7000b2a898` | string container slot 2 of `0x70021ad9f8`: +`0x18` length compared with `x3`, then strlen/memmove rebui... | I |
| `0x7000b2aae0` | string container slot 3 of `0x70021ad9f8`: copy of the +`0x10` buffer after the capacity check, unwin... | I |
| `0x7000b2ac40` | vtable slot 4 of `0x70021ad9f8`: getter for the field at +`0x18` | I |
| `0x7000b2ac48` | vtable slot 5 of `0x70021ad9f8`: returns the constant 2 | I |
| `0x7000b2ac50` | vtable slot 1 of `0x70021ada38`: stashes `x0` on the stack and forwards to `f_7001541118` | I |
| `0x7000b2ac74` | virtual-base adjust thunk on the +0x8 pointer and +`0x18` offset with a tail dispatch through `x4` | I |
| `0x7000b2ac90` | allocates `0x20` bytes for a handle: type pointer from `x8` (+`0xa28` then +`0x10`) plus two copied fields | I |
| `0x7000b2acd4` | vtable slot 4 of `0x70021ada38`: equality on +0x8 and the +`0x10` pair, with three trap sites | I |
| `0x7000b2ad20` | thunk that tail-calls `f_7000b2ad30`, the panel builder that uses `"UNIFORM_EQUIPPED"` | C |
| `0x7000b2ad30` | builds the UNIFORM_EQUIPPED panel under +`0x6d8` with PROFILE, PROFILE_CARD, PLAYER, PLAYER_CARD, T... | C |
| `0x7000b2b00c` | atoi-parses the value into byte +`0x98` then applies it | C |
| `0x7000b2b0ac` | reads `"CURRENT_CARD"` `"unlock_id"`/`"unlock_id2"` and hands them to `f_70008d4d70` to equip the item | C |
| `0x7000b2b1f8` | getter for the byte at +`0x98` | I |
| `0x7000b2b200` | equips the card item: validates through `f_70008bb110` then uses "CURRENT_CARD"/"DATA_CC" "unlock_i... | C |
| `0x7000b2b3e4` | writes a bool into the per-slot flag array at +`0x7c8` | I |
| `0x7000b2b428` | atoi-parses a count and clamps +`0xf4` plus it to 30 | C |
| `0x7000b2b4c8` | when +`0xf4` bit31 clear, atoi-parses and updates items | C |
| `0x7000b2b554` | looks up the item at +`0x9c`, stores result +`0xf8` | I |
| `0x7000b2b5a0` | applies the selection at +`0x98` to the list at +`0x100` | I |
| `0x7000b2b67c` | refreshes the items list and returns 0 | C |
| `0x7000b2b694` | swaps the uniform: picks `"home_uniform_id"` or `"away_uniform_id"` from the +`0x98` selector via f_700... | C |
| `0x7000b2b730` | builds the uniform filter list: "filter_series", "filter_type" and "filter_special" with "Default... | C |
| `0x7000b2bae8` | constructor: vptr +`0x2d8` at +0x0, sets +`0x9c` to -1 | I |
| `0x7000b2bb5c` | vtable slot 0: destroys the +`0xe0` container via `f_7000b2cf60` | I |
| `0x7000b2bb94` | deleting destructor: calls `f_7000b2bb5c` then frees | C |
| `0x7000b2bbc0` | dd_UniformManagement init: calls `f_70007df4cc`, then loads the team's uniform list through f_70008... | I |
| `0x7000b2bf60` | vtable slot 7 refresh: re-reads the uniform list via `f_70007a50c0` and `f_70007a4f3c`, then clears t... | I |
| `0x7000b2c0f8` | opens a uniform category page from `"DATA_CC"`: "Mini Seasons", "Special" or "The Negro Leagues" it... | C |
| `0x7000b2c700` | reads the +`0x7c8` flag for the slot at +`0x9c` | I |
| `0x7000b2c760` | rebuilds the item list: formats "CARD%d" names up to the count at +`0xf0` and fills the "DATA_CC" "... | C |
| `0x7000b2c980` | vtable slot 4 of the UniformManagement screen: returns the name pointer at `x0 + 0x70e`, the litera... | C |
| `0x7000b2c98c` | vtable slot 10: fills the caller's 24-byte record from the +`0x2f0` field and the +`0x718` table entry | I |
| `0x7000b2c9b0` | deleting-destructor thunk at vtable `0x70021adbf8` slot 1: frees the object at `x0` | C |
| `0x7000b2c9b4` | vtable slot 2 of `0x70021adbf8`: +`0x18` check then tail-call `f_700089b3c0` with the +`0x10` buffer, siz... | I |
| `0x7000b2ca40` | vtable slot 3 of `0x70021adbf8`: null and +`0xc0` guard, then tail-dispatch through `x1` | I |
| `0x7000b2ca90` | vtable slot 4 of `0x70021adbf8`: getter for the field at +`0x18` | I |
| `0x7000b2ca98` | vtable slot 5 of `0x70021adbf8`: returns the constant 1 | I |
| `0x7000b2caa0` | vtable slot 1 of `0x70021adc38`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2cac4` | virtual-dispatch thunk on +`0x10` and +`0x20`, tail-jumping through the slot in `x4` | I |
| `0x7000b2cae0` | deleting-destructor thunk at vtable `0x70021adc60` slot 1: frees the object at `x0` | C |
| `0x7000b2cae4` | string container slot 2 of `0x70021adc60`: +`0x18` length compared with `x3`, then strlen/memmove rebui... | I |
| `0x7000b2cd2c` | string container slot 3 of `0x70021adc60`: copy of the +`0x10` buffer after the capacity check, unwin... | I |
| `0x7000b2ce8c` | getter returning `LD64[x0 + 0x18]`, the held string/pointer member of the slot-4 object | I |
| `0x7000b2ce94` | constant stub returning 2 for vtable slot 5 (the class's kind code) | I |
| `0x7000b2ce9c` | constructor-shaped stub: saves `x0` on the stack and calls `f_7001541118`, then returns | I |
| `0x7000b2cec0` | member-function thunk: adds the shifted +`0x18` offset to the +0x8 base and jumps through it | I |
| `0x7000b2cedc` | allocates a `0x20`-byte object, installs the vtable pointer from +`0xc90`+`0x10` and copies three field... | I |
| `0x7000b2cf20` | equality compare of two objects: the +0x8 word then the 16-byte field at +`0x10`; returns 1 when equal | I |
| `0x7000b2cf60` | recursively walks and destroys the two-link tree at `x1` | I |
| `0x7000b2cfb8` | fills the "ViewedFeat" event with season_number, click_through_action and duration_secs | C |
| `0x7000b2d420` | writes the viewed_featured_rewards flag and CompleteDDSeasonDetails for a season, with season_num... | C |
| `0x7000b2d788` | constructor: vptr from table +`0xcf8` at +0x0 | I |
| `0x7000b2d7bc` | vtable slot 0 tail-calls `f_70007e10f0`; the class's shared teardown thunk | I |
| `0x7000b2d7c0` | deleting destructor: calls `f_7000b2d7bc` then frees | C |
| `0x7000b2d7e4` | calls `f_70007df4cc`, then tail-calls `f_700153865c` on the member at +`0x98` | I |
| `0x7000b2d808` | tail-calls `f_70007df4d0`; slot 7 forwarding stub | I |
| `0x7000b2d80c` | empty function, 7 lines: no operations, only the 8-byte body for vtable slot 8 | I |
| `0x7000b2d814` | returns `x0`+`0xd33`, the `"ol_SeasonsDetailsFlow"` screen-flow name in the class's string blob | C |
| `0x7000b2d820` | fills a three-word string result at `x8` from the +`0x2c8` field and the +`0x718` table entry | I |
| `0x7000b2d844` | deleting-destructor stub: tail-calls free(`x0`) | C |
| `0x7000b2d848` | container helper: compares the count at +`0x18` with `x3`, then moves `0x18`-byte elements and tail-cal... | I |
| `0x7000b2d8d4` | guarded indirect dispatch: bails when `x1` or [`x1 + 0xc0`] is null, else jumps through `x1` | I |
| `0x7000b2d924` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021add70` slot 4 | I |
| `0x7000b2d92c` | constant stub returning 1 for vtable slot 5 | I |
| `0x7000b2d934` | slot 1 method: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b2d958` | member-function thunk over the +`0x10` base and +`0x20` offset, dispatching through `x4` | I |
| `0x7000b2d974` | writes the "PENALTY" "player" entry's seconds_left into the Diamond Dynasty data and returns 0 | C |
| `0x7000b2da10` | forwarding stub: tail-calls `f_7000b2da20` | I |
| `0x7000b2da20` | initialises the widget at +`0x7e8` with floats 0.15, 2.0, 3.0 | I |
| `0x7000b2dbcc` | constructor: type table +`0xde0` at +0x0 | I |
| `0x7000b2dbfc` | vtable slot 0 of the rkd_RankedMain class: tail-calls `f_70007e10f0` | C |
| `0x7000b2dc00` | deleting destructor: calls `f_7000b2dbfc` then frees | C |
| `0x7000b2dc24` | rkd_RankedMain slot 6: tail-calls `f_70007df4cc` | C |
| `0x7000b2dc28` | rkd_RankedMain slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000b2dc2c` | slot 8 handler: copies the id at `x1`+0x0 and passes [`x1 + 0x270`] to `f_7000df0aa0` | I |
| `0x7000b2dc68` | returns `x0`+`0x125`, the `"rkd_RankedMain"` screen name in the class's string blob | C |
| `0x7000b2dc74` | fills a three-word string result at `x8` from +`0x278` and the +`0x718` table | I |
| `0x7000b2dc98` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ade58` slot 1 | C |
| `0x7000b2dc9c` | container helper with a `0x18` stride: size check at +`0x18`, then tail-calls `f_700089b3c0` | I |
| `0x7000b2dd28` | guarded indirect dispatch through `x1` when `x1` and [`x1 + 0xc0`] are non-null and the size check passes | I |
| `0x7000b2dd78` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021ade58` slot 4 | I |
| `0x7000b2dd80` | constant stub returning 1 for vtable `0x70021ade58` slot 5 | I |
| `0x7000b2dd88` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2ddac` | member-function thunk: base at +`0x10`, offset at +`0x20`, jumps through `x4` | I |
| `0x7000b2ddc8` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021adec0` slot 1 | C |
| `0x7000b2ddcc` | `std::string`-style assign: size check, then strlen/memmove into the buffer at +`0x18` | C |
| `0x7000b2e014` | `std::string` helper, 103-line variant: calls `f_70008dc780` then strlen/memmove (basic_string) | C |
| `0x7000b2e174` | getter returning `LD64[x0 + 0x18]`; only caller is `0x7000b2e014` | I |
| `0x7000b2e17c` | constant stub returning 2 for vtable `0x70021adec0` slot 5 | I |
| `0x7000b2e184` | constructor-shaped stub: stores `x0` at `sp`+0x8 then calls `f_7001541118` | I |
| `0x7000b2e1a8` | member-function thunk: base at +0x8, offset at +`0x18`, jumps through `x4` | I |
| `0x7000b2e1c4` | allocates a `0x20`-byte object, installs the vtable pointer from +`0xef0`+`0x10` and copies three fields | I |
| `0x7000b2e208` | equality compare: the +0x8 word and the 16-byte field at +`0x10`; returns 1 when equal | I |
| `0x7000b2e250` | forwarding stub: tail-calls `f_7000b2e260` | I |
| `0x7000b2e260` | initialises the widget at +`0x8f8` with floats 0.15, 2.0, 3.0 | I |
| `0x7000b2e408` | constructor: type table +`0xf28` at +0x0 | I |
| `0x7000b2e438` | vtable slot 0 of rkd_WeekendClassicLeaderboard: tail-calls `f_70007e10f0` | C |
| `0x7000b2e43c` | deleting destructor: calls `f_7000b2e438` then frees | C |
| `0x7000b2e460` | rkd_WeekendClassicLeaderboard slot 6: tail-calls `f_70007df4cc` | C |
| `0x7000b2e464` | rkd_WeekendClassicLeaderboard slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000b2e468` | slot 8 handler: copies the id at `x1`+0x0 and passes [`x1 + 0x1c0`] to `f_7000df0aa0` | I |
| `0x7000b2e4a4` | returns `x0`+`0xe19`, the `"rkd_WeekendClassicLeaderboard"` screen name | C |
| `0x7000b2e4b0` | fills a three-word string result at `x8` from +`0x1c8` and the +`0x718` table | I |
| `0x7000b2e4d4` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021adfa0` slot 1 | C |
| `0x7000b2e4d8` | container helper: `0x18`-stride element move after the size check at +`0x18` | I |
| `0x7000b2e564` | guarded indirect dispatch through `x1` with a null check on [`x1 + 0xc0`] | I |
| `0x7000b2e5b4` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021adfa0` slot 4 | I |
| `0x7000b2e5bc` | constant stub returning 1 for vtable `0x70021adfa0` slot 5 | I |
| `0x7000b2e5c4` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2e5e8` | member-function thunk over +`0x10`/+`0x20` dispatching through `x4` | I |
| `0x7000b2e604` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae008` slot 1 | C |
| `0x7000b2e608` | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | C |
| `0x7000b2e850` | `std::string` helper, 103-line variant for vtable `0x70021ae008` slot 3 | C |
| `0x7000b2e9b0` | getter returning `LD64[x0 + 0x18]`; only caller `0x7000b2e850` | I |
| `0x7000b2e9b8` | constant stub returning 2 for vtable `0x70021ae008` slot 5 | I |
| `0x7000b2e9c0` | constructor-shaped stub: stores `x0` at `sp`+0x8 then calls `f_7001541118` | I |
| `0x7000b2e9e4` | member-function thunk: base at +0x8, offset at +`0x18`, dispatch through `x4` | I |
| `0x7000b2ea00` | allocates a `0x20`-byte object and installs the vtable pointer from +`0x38`+`0x10` | I |
| `0x7000b2ea44` | equality compare of the +0x8 word and the 16-byte field at +`0x10`; returns 1 when equal | I |
| `0x7000b2ea90` | forwarding stub: tail-calls `f_7000b2eaa0` | I |
| `0x7000b2eaa0` | initialises the widget at +`0xa08` with floats 0.15, 2.0, 3.0 | I |
| `0x7000b2ec48` | constructor: type table +`0x70` at +0x0 | I |
| `0x7000b2ec78` | vtable slot 0 of rkd_WeekendClassicPreview: tail-calls `f_70007e10f0` | C |
| `0x7000b2ec7c` | deleting destructor: calls `f_7000b2ec78` then frees | C |
| `0x7000b2eca0` | rkd_WeekendClassicPreview slot 6: tail-calls `f_70007df4cc` | C |
| `0x7000b2eca4` | rkd_WeekendClassicPreview slot 7: tail-calls `f_70007df4d0` | C |
| `0x7000b2eca8` | slot 8 handler: copies the id at `x1`+0x0 and passes [`x1 + 0x218`] to `f_7000df0aa0` | I |
| `0x7000b2ece4` | returns `x0`+`0x5ff`, the `"rkd_WeekendClassicPreview"` screen name | C |
| `0x7000b2ecf0` | fills a three-word string result at `x8` from +`0x220` and the +`0x718` table | I |
| `0x7000b2ed14` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae0e8` slot 1 | C |
| `0x7000b2ed18` | container helper: `0x18`-stride element move after the +`0x18` size check | I |
| `0x7000b2eda4` | guarded indirect dispatch through `x1`; bails on null `x1` or null [`x1 + 0xc0`] | I |
| `0x7000b2edf4` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021ae0e8` slot 4 | I |
| `0x7000b2edfc` | constant stub returning 1 for vtable `0x70021ae0e8` slot 5 | I |
| `0x7000b2ee04` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2ee28` | member-function thunk over +`0x10`/+`0x20`, dispatch through `x4` | I |
| `0x7000b2ee44` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae150` slot 1 | C |
| `0x7000b2ee48` | `std::string`-style assign, 163-line variant: strlen/memmove into the buffer at +`0x18` | C |
| `0x7000b2f090` | `std::string` helper, 103 lines: calls `f_70008dc780` then strlen/memmove for vtable `0x70021ae150` slot 3 | C |
| `0x7000b2f1f0` | getter returning `LD64[x0 + 0x18]`; only caller `0x7000b2f090` | I |
| `0x7000b2f1f8` | constant stub returning 2 for vtable `0x70021ae150` slot 5 | I |
| `0x7000b2f200` | constructor-shaped stub: stores `x0` at `sp`+0x8 then calls `f_7001541118` | I |
| `0x7000b2f224` | member-function thunk: base at +0x8, offset at +`0x18`, dispatch through `x4` | I |
| `0x7000b2f240` | allocates a `0x20`-byte object and installs the vtable pointer from +`0x180`+`0x10` | I |
| `0x7000b2f284` | equality compare of the +0x8 word and the 16-byte field at +`0x10` | I |
| `0x7000b2f2c4` | reads the mode via `f_70008c9788` and tests it against 4 | I |
| `0x7000b2f2fc` | dd_SelectStarter slot 6: clamps `x1` from 1 up, then calls `f_7000cd56a0` and `f_70009a3ed0` | C |
| `0x7000b2f350` | dd_SelectStarter slot 7: reads the flag byte at +`0x418` and calls `f_7000cd5e48` then `f_70009a3edc` | C |
| `0x7000b2f420` | deleting destructor: calls `f_7000cbf328` then frees | C |
| `0x7000b2f444` | returns `x0`+`0x3c6`, the `"dd_SelectStarter"` screen name | C |
| `0x7000b2f450` | fills a three-word string result at `x8` from +`0x948` and the +`0x718` table | I |
| `0x7000b2f474` | empty function, 5 lines: no operations, 4-byte body for vtable slot 12 | I |
| `0x7000b2f478` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae3f0` slot 1 | C |
| `0x7000b2f47c` | container helper: `0x18`-stride element move after the +`0x18` size check | I |
| `0x7000b2f508` | guarded indirect dispatch through `x1`; bails on null `x1` or null [`x1 + 0xc0`] | I |
| `0x7000b2f558` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021ae3f0` slot 4 | I |
| `0x7000b2f560` | constant stub returning 1 for vtable `0x70021ae3f0` slot 5 | I |
| `0x7000b2f568` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b2f58c` | member-function thunk over +`0x10`/+`0x20` with two unreachable trap sites | I |
| `0x7000b2f5b0` | walks the list at +`0x730` and reads each `"DATA_EQ"` "item" entry | C |
| `0x7000b2f6d8` | advances the 0..14 player-texture index at +`0xdc0` | C |
| `0x7000b2f708` | reads the `"DATA_EQ_CURRENT"`/`"DATA_EQ"` "item" blocks and copies the equipment fields | C |
| `0x7000b2f898` | equipment save: writes slot_type_id/servoy_equipment_id into the `"DATA_EQ"` "item" record | C |
| `0x7000b2fb9c` | indexes the `0xd0`-stride texture array by +`0xdc0`, base +`0x98` | I |
| `0x7000b2fca8` | iterates the list at +`0x598` in `0x140`-byte steps | I |
| `0x7000b2fd5c` | iterates the +`0xb60` list passing `LD16[+0xdcc]` per entry | I |
| `0x7000b2fe24` | applies the +`0xb58` logo widget through its setters | I |
| `0x7000b2ff6c` | applies the series/type/special filters for equipment and calls the SetEquipmentScroller refresh | C |
| `0x7000b3000c` | writes the +`0xdc0`/+`0xdc4` slot numbers into the `"item_slot"`/`"item_id"` rows and rebuilds the item list | C |
| `0x7000b30078` | formats item_id_%d for the given slot | C |
| `0x7000b300a0` | forwarding stub: tail-calls `f_7000b300b0`, the PLAYER_TEXTURE record builder | I |
| `0x7000b300b0` | builds the PLAYER_TEXTURE/EQUIPPED_ID record at +`0xb68` with three colour floats, then tail-calls... | C |
| `0x7000b30298` | constructor builds the +`0xd98` texture array, vptr from +`0x5b0` | I |
| `0x7000b30588` | vtable slot 0: destroys containers at +`0xcc8` and +`0xbf8` | I |
| `0x7000b3063c` | deleting destructor: calls `f_7000b30588` then frees | C |
| `0x7000b30660` | dd_Equipment init: clears +`0xdc0` and fills the list at +`0xb58` via `f_70008e0510`/`f_70008cfb64` | C |
| `0x7000b307bc` | returns null unless the +`0xf38` list head has entries | I |
| `0x7000b307c4` | dd_Equipment activate: bails when the +`0xf38` list is empty, else tail-calls `f_7000bb3740` | C |
| `0x7000b3085c` | dd_Equipment slot 8: checks the index in `x2` and the item at +`0xb60`, then calls `f_7000df0aa0` and f... | C |
| `0x7000b30990` | loops over the +`0xdc8` cards building `"CARD%d"` rows from "items"/"item" for SetEquipmentScroller | C |
| `0x7000b30b20` | equipment serialiser: formats `"item_id_%d"` keys with snprintf and fills the PE_DATA "items" records | C |
| `0x7000b31144` | sets the "Player Texture3" choice: stores `x1` at +`0xdd8` and `x2` at +`0xddc` when `x1` is 0xf or less | C |
| `0x7000b31244` | indexes the `0x6b8` table by `x1` (0..23), stores byte +`0xafd` | I |
| `0x7000b312b0` | checks has_item_equipped per "items" entry and reports its slot_type_id/slot_type_name | C |
| `0x7000b31488` | returns `x0`+`0x664`, the `"dd_Equipment"` screen name | C |
| `0x7000b31494` | fills a three-word string result at `x8` from +`0x5c8` and the +`0x718` table | I |
| `0x7000b314b8` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae5c8` slot 1 | C |
| `0x7000b314bc` | container helper: `0x18`-stride element move after the +`0x18` size check | I |
| `0x7000b31548` | guarded indirect dispatch through `x1`; bails on null `x1` or null [`x1 + 0xc0`] | I |
| `0x7000b31598` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021ae5c8` slot 4 | I |
| `0x7000b315a0` | constant stub returning 1 for vtable `0x70021ae5c8` slot 5 | I |
| `0x7000b315a8` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b315cc` | member-function thunk over +`0x10`/+`0x20`, dispatch through `x4` | I |
| `0x7000b315e8` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae630` slot 1 | C |
| `0x7000b315ec` | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | C |
| `0x7000b31834` | `std::string` helper, 103 lines: strlen/memmove path for vtable `0x70021ae630` slot 3 | C |
| `0x7000b31994` | getter returning `LD64[x0 + 0x18]`; only caller `0x7000b31834` | I |
| `0x7000b3199c` | constant stub returning 2 for vtable `0x70021ae630` slot 5 | I |
| `0x7000b319a4` | constructor-shaped stub: stores `x0` at `sp`+0x8 then calls `f_7001541118` | I |
| `0x7000b319c8` | member-function thunk: base at +0x8, offset at +`0x18`, dispatch through `x4` | I |
| `0x7000b319e4` | allocates a `0x20`-byte object and installs the vtable pointer from +`0x660`+`0x10` | I |
| `0x7000b31a28` | equality compare of the +0x8 word and the 16-byte field at +`0x10` | I |
| `0x7000b31a68` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021ae6a8` slot 1 | C |
| `0x7000b31a6c` | member-function thunk over +`0x10`/+`0x20` with two unreachable trap sites | I |
| `0x7000b31a90` | forwarding stub: tail-calls the TAB_LINEUP_SELECT row builder `f_7000b31aa0` | I |
| `0x7000b31aa0` | builds the lineup-select tab row at +`0xd98`: CUR_LINEUP_TAB, SLOT_COLORNAME, SLOT_IS_SELECTED, TAB... | C |
| `0x7000b31d44` | reads the arena_cards `"arena_card"` block's roster_player_id/position (SELL_CARD handler) | C |
| `0x7000b31f44` | copies the int at +`0xa8` into +`0xb0` after `f_70008bb110` | I |
| `0x7000b31f94` | when +`0xbc` >= 1 calls `f_7000a96738` | I |
| `0x7000b31fbc` | arena-card navigation: matches "RIGHT"/"DOWN" with strcasecmp to pick the next arena_card | C |
| `0x7000b320f0` | atoi-parses option 1, loads DD_LINEUP_DATA from DiamondDynasty | C |
| `0x7000b321a0` | reads the `"SELL_CARD"` key through `f_70007dbf20`/`f_7000a64520` and returns the 16-bit result | C |
| `0x7000b3221c` | initialises -2 sentinel pairs at +`0xa4`..+`0xb4` | I |
| `0x7000b32238` | validates the -2 sentinels at +`0xa4`..+`0xb4` | I |
| `0x7000b32270` | validates the position name via `f_7000b339bc`, stores +`0xac` | C |
| `0x7000b322d0` | reads the "LINEUPS"/"lineup" block, mapping the +`0xb4` slot to "starters" or "bench" | C |
| `0x7000b32624` | predicate: returns 1 when `LD32[x0 + 0xa0]` equals 1 | I |
| `0x7000b32634` | predicate: returns 1 when `LD32[x0 + 0xa0]` equals 2 | I |
| `0x7000b32644` | reads the DD_LINEUP_DATA "position" block for a TABLE_CARD/SELL_CARD check and returns 2 | C |
| `0x7000b327b0` | runs only when the mode at +`0xa0` is 1; reads the DD_LINEUP_DATA "position" entry and updates the... | C |
| `0x7000b32950` | guards on +`0xa8` and +`0xb0` both being 1, then writes the DD_LINEUP_DATA "position" field | C |
| `0x7000b32a50` | maps +`0xc0` (>= 26, == 26) to 0/1/2 | I |
| `0x7000b32a6c` | allocates a `0x10`-byte element, stores 1 at +0x8, links at +`0x2b8` | I |
| `0x7000b32ae4` | predicate: returns 1 unless `LD32[x0 + 0xc4]` is 0 | I |
| `0x7000b32af4` | compares `f_7000a265d0`(+`0x318`) against the int at +`0xd0` | I |
| `0x7000b32b28` | calls `f_7000a8e694` with a null second argument on +`0x2a1` | I |
| `0x7000b32b30` | fetches `"BR_LINEUP"` asynchronously and reads the 16-bit field at +`0x2a` of the result | C |
| `0x7000b32c24` | returns early when `x3` is null, else parses the string at +`0xbee` | I |
| `0x7000b32c30` | formats `"ARENACARD_BR%d"` keys with sprintf to walk the arena_cards `"arena_card"` list | C |
| `0x7000b32d5c` | writes the +`0xb4` slot number into the `"item_mlb_player_id"` field | C |
| `0x7000b32da0` | reads the "ENTRY" `"br_win_threshold"` value and stores it as BR_WIN_THRESHOLD | C |
| `0x7000b32e24` | calls `f_7000a659c0` with key offset +`0x893` and 64-bit out param | I |
| `0x7000b32e2c` | reads the `"gauntlet_price"` value into the local "price" slot at `x29`+`0x18` | C |
| `0x7000b32e80` | builds the `"ARENACARD_BR%d"` reward cards ("rewards"/"card") for the geModuleSetupPartyMatch upcom... | C |
| `0x7000b33090` | formats `"ARENACARD_BR%d"` and writes its `"squad_type"` into the DD_MS_DATA block | C |
| `0x7000b33120` | fills DD_LINEUP_FILTER for CURRENT_PLAYER: arena_team_id and squad_type | C |
| `0x7000b332d0` | writes the arena_team_id slot_from/slot_to pair from +`0xac` with squad_type/type1/type2 | C |
| `0x7000b333b4` | writes arena_team_id/roster_id/slot from the +`0xb4` slot with squad_type and type | C |
| `0x7000b33470` | writes the arena_team_id move: slot_from/slot_to pair from +`0xac` with squad_type | C |
| `0x7000b33518` | constructor: sets vtable from global+`0x6c8`, clears +`0x98`, stores -2 at +`0xa0` | I |
| `0x7000b33570` | vtable slot 0 of dd_GauntletDraft: tail-calls `f_70007e10f0` | C |
| `0x7000b33574` | deleting destructor: calls `f_7000b33570` then frees | I |
| `0x7000b33598` | dd_GauntletDraft init: calls `f_70007df4cc`, then sets up the +`0xf40` draft list | C |
| `0x7000b336d8` | dd_GauntletDraft reset: zeroes +`0x98`, fills +`0xa0` and +`0xb0` with `0xfffffffefffffffe` sentinels, th... | C |
| `0x7000b33738` | dd_GauntletDraft slot 8: formats the "^c52^"/`"ARENACARD_BR%d"` label and fills the draw record | C |
| `0x7000b339bc` | builds the position list from DD_LINEUP_DATA "position" and DD_MS_FILTER "filter_pos_name"/"all_p... | C |
| `0x7000b33cfc` | returns whether the DD_LINEUP_DATA "position" filter matched, only when +`0xa4` is 2 and +`0xb4` is i... | C |
| `0x7000b33e50` | looks up the DD_MS_FILTER `"filter_pos_name"` option and returns whether it was found | C |
| `0x7000b33f58` | returns `x0`+`0xd83`, the `"dd_GauntletDraft"` screen name | C |
| `0x7000b33f64` | fills a three-word string result at `x8` from +`0x6d8` and the +`0x718` table | I |
| `0x7000b33f88` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021aea50` slot 1 | C |
| `0x7000b33f8c` | container helper: `0x18`-stride element move after the +`0x18` size check | I |
| `0x7000b34018` | guarded indirect dispatch through `x1`; bails on null `x1` or null [`x1 + 0xc0`] | I |
| `0x7000b34068` | getter returning `LD64[x0 + 0x18]` for vtable `0x70021aea50` slot 4 | I |
| `0x7000b34070` | constant stub returning 1 for vtable `0x70021aea50` slot 5 | I |
| `0x7000b34078` | slot 1 method: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b3409c` | member-function thunk over +`0x10`/+`0x20`, dispatch through `x4` | I |
| `0x7000b340b8` | deleting-destructor stub: tail-calls free(`x0`) for vtable `0x70021aeab8` slot 1 | C |
| `0x7000b340bc` | `std::string`-style assign, 163-line variant: length check then strlen/memmove into +`0x18` | C |
| `0x7000b34304` | `std::string` helper, 103 lines: strlen/memmove path for vtable `0x70021aeab8` slot 3 | C |
| `0x7000b34464` | getter returning `LD64[x0 + 0x18]`; only caller `0x7000b34304` | I |
| `0x7000b3446c` | constant stub returning 2 for vtable `0x70021aeab8` slot 5 | I |
| `0x7000b34474` | constructor-shaped stub: stores `x0` at `sp`+0x8 then calls `f_7001541118` | I |
| `0x7000b34498` | member-function thunk: base at +0x8, offset at +`0x18`, dispatch through `x4` | I |
| `0x7000b344b4` | allocates a `0x20`-byte object and installs the vtable pointer from +`0xae8`+`0x10` | I |
| `0x7000b344f8` | equality compare of the +0x8 word and the 16-byte field at +`0x10` | I |
| `0x7000b34540` | forwarding stub: tail-calls the draft TAB_LINEUP_SELECT row builder `f_7000b34550` | I |
| `0x7000b34550` | builds the draft tab row at +`0xfe8` with ACTIVE_TAB/DRAFT_TAB, SLOT_COLORNAME and TAB_ACTIVE_COLOR | C |
| `0x7000b34810` | reads the arena_cards `"arena_card"` row's roster_player_id/position; longer 190-line variant of th... | C |
| `0x7000b34ac0` | polls `f_70008bb110`, copies +`0xa8` into +`0xb0` on success | I |
| `0x7000b34b10` | when +`0xbc` below 1, calls `f_7000a96738` with 0 | I |
| `0x7000b34b38` | arena-card navigation on the draft screen: "RIGHT"/"DOWN" matched with strcasecmp before reading... | C |
| `0x7000b34c70` | atoi setter then DD_LINEUP_DATA lookups via `f_7000b36284`/`f_7000911538` | C |
| `0x7000b34d20` | reads the `"SELL_CARD"` key and returns the 16-bit result; draft-screen copy of the sell query | C |
| `0x7000b34d9c` | stores argument at +`0xb4`, fills +`0xa4`/+`0xac` with -2 words | I |
| `0x7000b34db8` | reads float fields +`0xb4` and +`0xac`, compares sums, stores +`0xac` | I |
| `0x7000b34df0` | predicate: returns 1 when `LD32[x0 + 0xa0]` equals 1; second copy of the lineup-mode test | I |
| `0x7000b34e00` | predicate: returns 1 when `LD32[x0 + 0xa0]` equals 2; second copy of the lineup-mode test | I |
| `0x7000b34e10` | builds `"ARENACARD%d"` keys with snprintf and checks SELL_CARD on the DD_LINEUP_DATA "position" row | C |
| `0x7000b34fb8` | guards on +`0xa8`/+`0xb0` being 1 then writes the DD_LINEUP_DATA "position" field (key spelled "posii... | C |
| `0x7000b350b8` | classifies field +`0xc0` against `0x1a`, returns 0, 1 or 2 | I |
| `0x7000b350d4` | predicate: returns 1 unless `LD32[x0 + 0xc4]` is 0; second copy of the +`0xc4` test | I |
| `0x7000b350e4` | fetches `"BR_LINEUP"` asynchronously and reads the 16-bit field at +`0x2a` (draft variant) | C |
| `0x7000b351d8` | returns 0 after checking `f_70008a78ac`; reports "Tournament not ready" through `f_70008a7d30` | C |
| `0x7000b35240` | builds `"ARENACARD%d"` arena_cards entries for the `"tournament_team"` of the given squad_type | C |
| `0x7000b353b0` | writes the +`0xb4` slot into the `"item_mlb_player_id"` of the `"tournament_team"` entry | C |
| `0x7000b35430` | fills DD_LINEUP_FILTER for the tournament team: arena_team_id and squad_type for CURRENT_PLAYER | C |
| `0x7000b35608` | writes a `"squad_type"`/`"tournament_team"` squad row from `LD32[x19+0xac]` and returns 0 | C |
| `0x7000b35714` | writes a `"roster_id"`/"slot" row from `LD32[x19+0xb4]` and returns 0 | C |
| `0x7000b357f8` | writes the `"slot_from"`/`"slot_to"` pair taken from the value at +`0xac` of `x19`; returns 0 | C |
| `0x7000b358c8` | writes the "Team Description"/`"squad_description"` text plus a 3-entry field from the bytes at +`0xef8` | C |
| `0x7000b35990` | smaller variant of the squad description writer: 3-entry field at +`0x622` from the bytes at +`0xef8` | C |
| `0x7000b359f0` | constructor: sets vtable from global+`0xa58`, clears +`0xa0` | I |
| `0x7000b35a44` | tail-calls `f_70007e10f0` from vtable slot 0; no other work (5 lines) | I |
| `0x7000b35a48` | deleting destructor: calls `f_7000b35a44` then frees the object | I |
| `0x7000b35a6c` | resets the tournament-draft screen fields +`0x98` and +`0xc4` to 0 and re-enters mode 5 | I |
| `0x7000b35b7c` | clears +`0x98` and fills +`0xa0`..+`0xb8` with `0xfffffffe`, then tail-calls `f_70007df4d0` | I |
| `0x7000b35b94` | builds the "^c4^"/"^c2^" coloured `"ARENACARD%d"` label for an arena card; one indirect call | C |
| `0x7000b35f44` | filters the lineup list by `"DD_MS_FILTER"`/`"filter_pos_name"` and "position", skipping when +`0xb4` i... | C |
| `0x7000b36284` | decides whether the lineup row at +`0xa4`/+`0xb4` shows the `"DD_LINEUP_DATA"` position column; returns... | C |
| `0x7000b363d8` | looks up the `"DD_MS_FILTER"` entry named `"filter_pos_name"` and returns whether it was found | C |
| `0x7000b364e0` | returns the pointer at `x0`+`0x241`, the `"dd_TournamentDraft"` name string (vtable slot 4) | C |
| `0x7000b364ec` | fills the `0x18`-byte result with a begin/end pair from `LD64[x9+0xa68]` and `LD64[x10+0x718]`+`0x10` | I |
| `0x7000b36510` | tail-calls `f_70005b19d0` (free): the deleting-destructor slot of its vtable | I |
| `0x7000b36514` | compares the node key at +`0x18` with `x3`, then inserts the node through `f_700089b3c0` | I |
| `0x7000b365a0` | guarded forwarder: checks `x1` and the key check at +`0x18`, then dispatches indirectly through `x1` | I |
| `0x7000b365f0` | returns the 64-bit field at +`0x18` (ordered-container node key) | I |
| `0x7000b365f8` | returns the constant 1 (container node kind tag) | I |
| `0x7000b36600` | calls `f_700088feb8` then tail-calls `f_70008b8530` (container init followed by set) | I |
| `0x7000b36624` | virtual thunk: adds the multiple-inheritance offset from +`0x10`/+`0x20` and dispatches through `x4` | I |
| `0x7000b36640` | tail-calls `f_70005b19d0` (free), the deleting-destructor slot of a `"basic_string"`-holding vtable | I |
| `0x7000b36644` | hash-container slot 2: copies the variable-length key at +`0x18` with strlen/memmove, 163 lines | I |
| `0x7000b3688c` | slot 3 companion of that key-copy path: strlen/memmove on the +`0x18` key, 103 lines, called by slot 2 | I |
| `0x7000b369ec` | returns the 64-bit value at +`0x18` of the hash node (vtable `0x70021aee60` slot 4) | I |
| `0x7000b369f4` | returns the constant 2 (hash-container node kind tag) | I |
| `0x7000b369fc` | spills `x0` to `sp`+0x8 and calls `f_7001541118`; small node teardown wrapper | I |
| `0x7000b36a20` | virtual thunk on the +0x8 base with the flag word at +`0x18`; dispatches indirectly through `x4` | I |
| `0x7000b36a3c` | allocates a `0x20`-byte node and fills it from the +`0xe90` table pointer plus the value at +0x8 | I |
| `0x7000b36a80` | equality predicate: compares the +0x8 pointers and the 16-byte pair at +`0x10`; returns a bool | I |
| `0x7000b36ac0` | parses string with atoi and stores int at +`0x5f0` | I |
| `0x7000b36b44` | parses string with atoi and stores int at +`0x5e8` | I |
| `0x7000b36ba4` | parses string with atoi and stores int at +`0x5ec` | I |
| `0x7000b36c10` | tests list head +`0x578` against index +`0x604` stride `0x26` | I |
| `0x7000b36c80` | atoi setter on element list at +`0x5d8` | I |
| `0x7000b36d10` | bounds-checks element +`0x604`/+`0x608` in array +`0x5d8` stride `0x26` | I |
| `0x7000b36d64` | atoi setter storing +`0x5fc`, then refreshes via `f_700169ead8` | I |
| `0x7000b36e40` | copies string with strlen/memmove into object, calls `f_70009d5320` | I |
| `0x7000b37274` | returns the 32-bit field at +`0x5f8` | I |
| `0x7000b3727c` | reads the 32-bit field at +`0x5fc`; 3 unreachable trap sites follow it | I |
| `0x7000b37290` | walks the "connected" "CONCAP" collection and reports "it+Run Completed"; 952 lines, 789 elided | C |
| `0x7000b37ff0` | loads the "QUESTS"/"CHALLENGES" data and walks the "quest" "phase" entries; 638 lines | C |
| `0x7000b38938` | reads the `"STORY_RES_ATK"` value via `f_70009dc920` and hands it to `f_7000b3bd70` | C |
| `0x7000b389fc` | compares the `"STORY_DEF_ID"` value against the object's +`0x5d8` and returns whether they differ | C |
| `0x7000b38a88` | atoi setter then calls `f_70018c16b0` and `f_7001824c18` | I |
| `0x7000b38b10` | advances the quest turn counter `"QUESTS.QUEST.TURN"` inside the "QUESTS" data; 349 lines | C |
| `0x7000b3902c` | reads QUESTS.TEAMS.TEAM[%d].team_id via `f_7000b3c0a0`, checks +`0x5d8` | C |
| `0x7000b39118` | validates +`0x5e8` against +`0x600`, then calls `f_7000b3bd70` | I |
| `0x7000b391d0` | allocates `0x20` bytes, fills structure at `x0`+`0x2b8` | I |
| `0x7000b394b4` | reads `"CONNECTED.OWNED.VCOUNT"` and loops the `"CONNECTED.OWNED[%d].ID"` list through atoi | C |
| `0x7000b39580` | reads `"CHALLENGE.SKILL_LEVEL[%d].LOCKED"` under `"QUEST_CHAL"` and returns the locked flag | C |
| `0x7000b39620` | atoi setter then calls `f_7000b3c4f0`, tests byte +0x9 | I |
| `0x7000b39764` | returns constant 0; 8-byte stub body | H |
| `0x7000b3976c` | atoi setter, then notifies via `f_70008e0510` | I |
| `0x7000b397b0` | builds the "QUESTS" "phase" list and resolves `"team_lookup"` entries; 289 lines | C |
| `0x7000b39bbc` | writes the `"hex_id_from"`/`"hex_id_to"` pair from +`0x5e8`/+`0x5ec` and returns 0 | C |
| `0x7000b39ccc` | writes the `"attacker_id"`/`"defender_id"` rows and their scores from +`0x5e8`/+`0x5ec`; returns 0 | C |
| `0x7000b39d84` | writes the `"terr_id_from"`/`"terr_id_to"` pair from +`0x5e8`/+`0x5ec`; returns 0 | C |
| `0x7000b39e50` | adds float constant to vector field +`0x5f4`, tail `f_7000df0950` | I |
| `0x7000b39f20` | tail-calls `f_7000b39f30`, the `"SEL_TEAM_IDX"` team-select screen setup | C |
| `0x7000b39f30` | lays out the team-select panel: float constants into the +`0x578` window, resets "SEL_TEAM_IDX"/"SE... | C |
| `0x7000b3a508` | constructor: links node +`0x560` into list at global+`0x8d0` | I |
| `0x7000b3a5c0` | destructor: checks +`0x5d8`, frees nodes with `f_7000b3d234` | I |
| `0x7000b3a6c4` | deleting destructor: calls `f_7000b3a5c0` then frees | I |
| `0x7000b3a6e8` | builds the quest-map screen from `"STORY_ON"`/`"STORY_ATK_ID"` and shows `"SHOW_CAP_POPS"` popups; 779... | C |
| `0x7000b3b208` | refreshes `"QUESTS.QUEST.CAP_TALLY"`/`"FAN_TALLY"` and drains the list at +`0x5d8`; 1 trap site | C |
| `0x7000b3b330` | resets object with memset and rebuilds children via `f_70007df4cc` | I |
| `0x7000b3bd70` | updates element `x1` (stride `0x18`) of array +`0x5d8` | I |
| `0x7000b3c0a0` | rebuilds the quest team table from `"QUESTS.TEAMS.TEAM[%d].team_id"` when +`0x5d8` is set; 306 lines | C |
| `0x7000b3c4f0` | iterates container +`0x590`, builds node with `f_70008d8f78` | I |
| `0x7000b3c690` | walks node at +0x8, compares int [`x21`], copies via `f_7000011b50` | I |
| `0x7000b3c770` | scans entries of array +`0x5d8`, checks 16-bit +`0x98` | I |
| `0x7000b3cb0c` | reads 16-bit +`0x98` of element +`0x604`*`0x26` + +`0x608`*2 | I |
| `0x7000b3cb28` | returns the pointer at `x0`+`0xdaa`, the `"dd_QuestMap"` name string (vtable slot 4) | C |
| `0x7000b3cb34` | fills the `0x18`-byte result with an iterator pair from `LD64[x9+0x8e0]` and `LD64[x10+0x718]`+`0x10` | I |
| `0x7000b3cb58` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021af2a8` | I |
| `0x7000b3cb5c` | compares the key at +`0x18` with `x3`, then inserts the node via `f_700089b3c0` (slot 2 of its own map... | I |
| `0x7000b3cbe8` | guarded indirect forwarder: returns unless `x1` and its +`0x18` key pass, then jumps through `x1` | I |
| `0x7000b3cc38` | returns the 64-bit value at +`0x18` (map node key of vtable `0x70021af2a8`) | I |
| `0x7000b3cc40` | returns the constant 1 (node kind tag) | I |
| `0x7000b3cc48` | calls `f_700088feb8` then tail-calls `f_70008b8530` (container init + set) (vtable `0x70021af2e8` slot 1) | I |
| `0x7000b3cc6c` | multiple-inheritance thunk: offsets `x0` by +`0x10`/+`0x20` and dispatches indirectly through `x4` | I |
| `0x7000b3cc88` | tail-calls `f_70005b19d0` (free); its vtable's near strings mention `"basic_string"` | I |
| `0x7000b3cc8c` | hash-container slot 2: key copy at +`0x18` through strlen/memmove, 163 lines (vtable `0x70021af310` s... | I |
| `0x7000b3ced4` | slot 3 counterpart of the +`0x18` key copy: strlen/memmove, 103 lines, called by the slot 2 method... | I |
| `0x7000b3d034` | returns the 64-bit value at +`0x18` of the node | I |
| `0x7000b3d03c` | returns the constant 2 (node kind tag) | I |
| `0x7000b3d044` | spills `x0` to `sp`+0x8 and calls `f_7001541118`; one-node teardown wrapper | I |
| `0x7000b3d068` | virtual thunk on the +0x8 base with the flag at +`0x18`; dispatches indirectly through `x4` | I |
| `0x7000b3d084` | allocates a `0x20`-byte node and stores the +`0x340` table pointer plus the value at +0x8 | I |
| `0x7000b3d0c8` | equality predicate on the +0x8 pointers and the 16-byte pair at +`0x10`; returns a bool (vtable 0x7... | I |
| `0x7000b3d108` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021af388` | I |
| `0x7000b3d10c` | bound-checked insert: passes `LD64[x1+0xc0]` to `f_700089ae80` with a `0x20`-byte node | I |
| `0x7000b3d174` | slot 3 lookup: indexes the +`0x10` array by `x3`<<4, reads the +`0x8f8` table and calls `f_700089b160` | I |
| `0x7000b3d1c4` | returns the 64-bit value at +`0x18` (set node key) | I |
| `0x7000b3d1cc` | returns the constant 3 (node kind tag) | I |
| `0x7000b3d1d4` | tail-calls `f_70008b8530` (container clear/set) as slot 1 of a 4-slot vtable (vtable `0x70021af3c8` s... | I |
| `0x7000b3d1d8` | virtual thunk with the +0x8/+`0x18` multiple-inheritance adjustment that dispatches through `x1` | I |
| `0x7000b3d1f4` | equality predicate with `x0`/`x1` reversed versus its sibling: compares +0x8 and the +`0x10` pair | I |
| `0x7000b3d234` | recursively frees tree nodes at +0x0 and +0x8 | I |
| `0x7000b3d290` | handles two-argument command, builds pair stored at [`x11`] | I |
| `0x7000b3d4a0` | tail-calls `f_7000b3d4b0`, the `"PPROFILE_SELECTED"` player-profile screen setup | C |
| `0x7000b3d4b0` | lays out the player-profile panel: `"VIS_INDEX"` and the "BARINFO"/"RIGHTBARINFO" columns at +`0x7c8` | C |
| `0x7000b3d77c` | advances +`0xa8` wrapping at 12, sets +`0xa4`=1, clears +`0xc8` | I |
| `0x7000b3d7cc` | decrements +`0xa8`, wrapping from 0 back to 12 | I |
| `0x7000b3d820` | sets the 32-bit flag at +`0xa4` to 1 and returns 0 | I |
| `0x7000b3d830` | reads `"leaderboard.page"`/`"leaderboard.total_pages"` from `"DD_STATISTICSD"` and returns 2 when missing | C |
| `0x7000b3d8c8` | near-duplicate of the `"leaderboard.total_pages"` reader at `0x7000b3d830`; returns 2 when the key is... | C |
| `0x7000b3d960` | fills leaderboard rows from `"leaderboard.player[%d].arena_player_id"` and `".pos"`; 268 lines | C |
| `0x7000b3dd24` | maps +`0x9c` against `0x2f` when +`0xa8` non-zero, returns 0/2 | I |
| `0x7000b3dd58` | reads `"leaderboard.player[%d].user_id"` and returns 2 when it is absent; 1 trap site | C |
| `0x7000b3dde0` | compares each `"leaderboard_columns.column[%d].name"` against "eCheckRosters" with memcmp | C |
| `0x7000b3df8c` | reads the "leaderboard" sub-record and calls `f_70007e5188` with `x2`+`0x3e`; returns 0 | C |
| `0x7000b3dfec` | atoi setter storing byte result at +`0xc9` | I |
| `0x7000b3e02c` | toggles boolean byte at +`0xc9` | I |
| `0x7000b3e040` | reads `"leaderboard.player[%d].item_id"` and passes it to `f_7000a96738`; returns 0 | C |
| `0x7000b3e0b8` | loads a leaderboard player row (`"roster_player_id"`/`"mlb_team_id"`) and clears the +`0xd0` member | C |
| `0x7000b3e2d4` | allocates `0x57` bytes, strcpy's a buffer and reads the `"leaderboard.player.vcount"` count | C |
| `0x7000b3e3a0` | writes the leaderboard query fields (`"sort_column"`, `"sort_order"`, "page") from +`0xa8` and returns 0 | C |
| `0x7000b3e474` | constructor: sets vtable from global+`0x960`, clears +`0x98`/+`0xa8` | I |
| `0x7000b3e4c0` | destructor: restores vtable, releases members when bit +`0xb0` set | I |
| `0x7000b3e51c` | deleting destructor: calls `f_7000b3e4c0` then frees | I |
| `0x7000b3e540` | resets the statistics screen (+`0x98` = 0, +`0xa4` = 1, clears the +`0xb0` flag) and requests mode 3 | I |
| `0x7000b3e5dc` | empty function, 5 lines: prologue and return only, vtable slot 7 stub | I |
| `0x7000b3e5e0` | draws the stats leaderboard ("LIFETIME"/"CPU STATS"/"ONLINE STATS") and the "No qualifying player... | C |
| `0x7000b3e834` | returns the pointer at `x0`+`0x689`, the `"dd_Statistics"` name string (vtable slot 4) | C |
| `0x7000b3e840` | writes a begin/end pair from `LD64[x9+0x978]` and `LD64[x10+0x718]`+`0x10` into the `0x18`-byte result | I |
| `0x7000b3e864` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021af5e0` | I |
| `0x7000b3e868` | compares the key at +`0x18` with `x3` then inserts a node through `f_700089b3c0` (vtable `0x70021af5e0` s... | I |
| `0x7000b3e8f4` | guarded indirect forwarder: checks `x1` and the +`0x18` key, then dispatches through `x1` | I |
| `0x7000b3e944` | returns the 64-bit field at +`0x18` | I |
| `0x7000b3e94c` | returns the constant 1 (vtable `0x70021af5e0` slot 5) | I |
| `0x7000b3e954` | calls `f_700088feb8` then tail-calls `f_70008b8530` (container init + set) (vtable `0x70021af620` slot 1) | I |
| `0x7000b3e978` | multiple-inheritance thunk adding the +`0x10`/+`0x20` offset before dispatching through `x4` (vtable 0x... | I |
| `0x7000b3e994` | tail-calls `f_70005b19d0` (free), the deleting-destructor slot of the set whose slot 2 allocates nodes | I |
| `0x7000b3e998` | compares +`0x18` with key `x3`, allocates node, calls `f_70008a8948` | I |
| `0x7000b3ea2c` | guarded forwarder through `x1` after the +`0x18` key check; its only named callee is `f_700089bee0` | I |
| `0x7000b3ea7c` | returns the value at +`0x18` (node key of its set vtable) | I |
| `0x7000b3ea84` | returns the constant 6 | I |
| `0x7000b3ea8c` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of a 3-slot vtable | I |
| `0x7000b3ea90` | virtual thunk with the +`0x10`/+`0x20` adjustment that dispatches indirectly through `x7` | I |
| `0x7000b3eaac` | tail-calls `f_70005b19d0` (free); vtable near strings mention `"basic_string"` (vtable `0x70021af6b0` s... | I |
| `0x7000b3eab0` | hash-container slot 2: copies the +`0x18` key with strlen/memmove, 163 lines | I |
| `0x7000b3ecf8` | slot 3 companion of the +`0x18` key copy: strlen/memmove, 103 lines, called by the slot 2 method | I |
| `0x7000b3ee58` | returns the 64-bit value at +`0x18` (vtable `0x70021af6b0` slot 4) | I |
| `0x7000b3ee60` | returns the constant 2 (vtable `0x70021af6b0` slot 5) | I |
| `0x7000b3ee68` | spills `x0` to `sp`+0x8 then calls `f_7001541118`; small teardown wrapper (vtable `0x70021af6f0` slot 1) | I |
| `0x7000b3ee8c` | virtual thunk on the +0x8 base with the flag at +`0x18`, dispatching through `x4` (vtable `0x70021af6f`... | I |
| `0x7000b3eea8` | allocates a `0x20`-byte node and fills it from the +`0x6e0` table pointer plus the value at +0x8 | I |
| `0x7000b3eeec` | equality predicate on the +0x8 pointers and the 16-byte pair at +`0x10`; 1 trap site | I |
| `0x7000b3ef30` | tail-calls `f_7000b3ef40`, the `"PLAYER_TEXTURE"` player-card panel setup | C |
| `0x7000b3ef40` | lays out the player-card panel with "NAME"/"POSITION"/"RANK"/"TEAMID" fields at +`0xa18`; 181 lines | C |
| `0x7000b3f200` | reads the `"arena_cards"`/`"arena_card"` list under `"DD_DEF_DATA"` and returns 0 | C |
| `0x7000b3f2e0` | reads `"roster_player_id"` under `"SELL_CARD"` and builds a "PlayerCard" via `f_70004d76d0` | C |
| `0x7000b3f3c0` | builds the card-detail rows (`"in_squad"`, "FEDCARD", "rank", `"first_name"`) from `"roster_player_id"`... | C |
| `0x7000b3f850` | parses roster_player_id string with atoi into the object | I |
| `0x7000b3f890` | reads the "FEEDCARDS" "pages"/"page" count and returns 0 | C |
| `0x7000b3f92c` | second "FEEDCARDS" page reader: same keys, 25 more loop ops before returning 0 | C |
| `0x7000b3f9e0` | iterates intrusive list at +`0xd0`, calls `f_70015411f0` per node | I |
| `0x7000b3fa2c` | tests list at +`0xd0` for empty (begin equals end) | I |
| `0x7000b3fa40` | builds the `"ARENACARD%d"` filter labels from `"DD_DEF_FILTER"` and handles the `"Stick_Left"` input; 2... | C |
| `0x7000b3fdec` | reads `"item_id"` then resolves the `"terr_id"` of the `"dd_QuestMap"` table and returns 0 | C |
| `0x7000b3feac` | constructor: sets vtable, +`0x98`=1, clears +`0xf0`/+`0xd0` | I |
| `0x7000b3ff00` | destructor: frees list at +`0xd0`, tail `f_70007e10f0` | I |
| `0x7000b3ffa8` | deleting destructor: calls `f_7000b3ff00` then frees | I |
| `0x7000b3ffcc` | clears +`0xf0` and sets +`0x98` = 1 (draft-pick screen reset); 1 trap site | I |
| `0x7000b3ffe0` | walks the list at +`0xd0` calling `f_70015411f0` on each node and advances the cursor at +`0xd8` | I |

</details>
<details>
<summary><code>0x7000b40000</code> – <code>0x7000b7ffff</code> · 1,478 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000b40028` | builds the draft-pick card list (`"display_position"`, "rank", `"rarity_id"`, `"ARENACARD%d"`); 347 lines | C |
| `0x7000b40514` | returns the pointer at `x0`+`0x336`, the `"dd_PickDef"` name string (vtable slot 4) | C |
| `0x7000b40520` | writes a begin/end pair from `LD64[x9+0x28]` and `LD64[x10+0x718]`+`0x10` into the `0x18`-byte result | I |
| `0x7000b40544` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021af880` | I |
| `0x7000b40548` | compares the key at +`0x18` with `x3` then inserts a node through `f_700089b3c0` (vtable `0x70021af880` s... | I |
| `0x7000b405d4` | guarded indirect forwarder: checks `x1` and the +`0x18` key before jumping through `x1` (vtable `0x70021`... | I |
| `0x7000b40624` | returns the 64-bit value at +`0x18` (container node key) | I |
| `0x7000b4062c` | returns the constant 1 (vtable `0x70021af880` slot 5) | I |
| `0x7000b40634` | calls `f_700088feb8` then tail-calls `f_70008b8530` (container init + set) (vtable `0x70021af8c0` slot 1) | I |
| `0x7000b40658` | multiple-inheritance thunk adding the +`0x10`/+`0x20` offset before dispatching through `x4` (vtable 0x... | I |
| `0x7000b40674` | tail-calls `f_70005b19d0` (free); vtable near strings mention `"basic_string"` (vtable `0x70021af8e8` s... | I |
| `0x7000b40678` | hash-container slot 2: key copy at +`0x18` through strlen/memmove, 163 lines (vtable `0x70021af8e8` s... | I |
| `0x7000b408c0` | slot 3 counterpart of the +`0x18` key copy: strlen/memmove, 103 lines, called by the slot 2 method... | I |
| `0x7000b40a20` | returns the 64-bit value at +`0x18` (vtable `0x70021af8e8` slot 4) | I |
| `0x7000b40a28` | returns the constant 2 (vtable `0x70021af8e8` slot 5) | I |
| `0x7000b40a30` | spills `x0` to `sp`+0x8 then calls `f_7001541118`; small teardown wrapper (vtable `0x70021af928` slot 1) | I |
| `0x7000b40a54` | virtual thunk on the +0x8 base with the flag at +`0x18`, dispatching through `x4` (vtable `0x70021af92`... | I |
| `0x7000b40a70` | allocates a `0x20`-byte node and fills it from the +`0x918` table pointer plus the value at +0x8 | I |
| `0x7000b40ab4` | equality predicate on the +0x8 pointers and the 16-byte pair at +`0x10`; 3 trap sites | I |
| `0x7000b40b00` | tail-calls `f_7000b40b10`, the `"DEBUG_PLAYERCOUNT"` overlay setup | C |
| `0x7000b40b10` | lays out the debug player-count label (`"DEBUG_PLAYERCOUNT"`, "NODATA") at +`0xb88`; 141 lines | C |
| `0x7000b40d30` | walks singleton child +`0x78`, calls `f_70009eb1a0` | I |
| `0x7000b40e6c` | detaches singleton child +`0x78` via `f_70009ef268` | I |
| `0x7000b40ec0` | gets singleton, builds string at +`0x1b0` via `f_7001525640` | I |
| `0x7000b40f58` | returns the byte at +`0x98` | I |
| `0x7000b40f60` | returns constant 0; 8-byte stub body | H |
| `0x7000b40f68` | maps the state at +`0x2c0` (6/4/3) to a `"KOTH_LaunchGame"`/`"Head2Head_MatchFailed"` focus switch; ret... | C |
| `0x7000b41030` | writes the `"KOTH_MAIN"` record into the caller's `x3` buffer via `f_70007dc2bc`; returns 0 | C |
| `0x7000b41070` | KOTH game prep: reuses the object from `f_70008e0510`, calls `f_70008cc46c` and allocates via operato... | C |
| `0x7000b4112c` | constructor: sets vtable from global+`0xa08`, clears +`0x98`/+`0x9c` | I |
| `0x7000b41164` | destructor: detaches child +`0x78` via `f_70009ef268` | I |
| `0x7000b411cc` | deleting destructor: calls `f_7000b41164` then frees | I |
| `0x7000b411f0` | show handler: attaches the child at +`0x78` of the KOTH object and notifies `f_70008cc47c` | I |
| `0x7000b412f4` | hide handler: on a negative `x1` it calls `f_7001824c18` with 5 and bumps the value in `x19` by 1 | I |
| `0x7000b41394` | formats "DEBUG: Total Players [%u]" with sprintf and pushes it into the label objects | C |
| `0x7000b4149c` | returns the pointer at `x0`+`0xc19`, the `"koth_Main"` name string (vtable slot 4) | C |
| `0x7000b414a8` | writes a begin/end pair from `LD64[x9+0x288]` and `LD64[x10+0x718]`+`0x10` into the `0x18`-byte result | I |
| `0x7000b414cc` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021afa80` | I |
| `0x7000b414d0` | compares the key at +`0x18` with `x3` then inserts a node through `f_700089b3c0` (vtable `0x70021afa80` s... | I |
| `0x7000b4155c` | guarded indirect forwarder: checks `x1` and the +`0x18` key before jumping through `x1` (vtable `0x70021`... | I |
| `0x7000b415ac` | returns the 64-bit value at +`0x18` (vtable `0x70021afa80` slot 4) | I |
| `0x7000b415b4` | returns the constant 1 (vtable `0x70021afa80` slot 5) | I |
| `0x7000b415bc` | calls `f_700088feb8` then tail-calls `f_70008b8530` (container init + set) (vtable `0x70021afac0` slot 1) | I |
| `0x7000b415e0` | multiple-inheritance thunk adding the +`0x10`/+`0x20` offset before dispatching through `x4` (vtable 0x... | I |
| `0x7000b415fc` | tail-calls `f_70005b19d0` (free); vtable near strings mention `"basic_string"` (vtable `0x70021afae8` s... | I |
| `0x7000b41600` | hash-container slot 2: key copy at +`0x18` through strlen/memmove, 163 lines (vtable `0x70021afae8` s... | I |
| `0x7000b41848` | slot 3 counterpart of the +`0x18` key copy: strlen/memmove, 103 lines, called by the slot 2 method... | I |
| `0x7000b419a8` | returns the 64-bit value at +`0x18` (vtable `0x70021afae8` slot 4) | I |
| `0x7000b419b0` | returns the constant 2 (vtable `0x70021afae8` slot 5) | I |
| `0x7000b419b8` | spills `x0` to `sp`+0x8 then calls `f_7001541118`; small teardown wrapper (vtable `0x70021afb28` slot 1) | I |
| `0x7000b419dc` | virtual thunk on the +0x8 base with the flag at +`0x18`, dispatching through `x4` (vtable `0x70021afb2`... | I |
| `0x7000b419f8` | allocates a `0x20`-byte node and fills it from the +`0xb18` table pointer plus the value at +0x8 | I |
| `0x7000b41a3c` | equality predicate comparing the +0x8 pointers and the 16-byte pair at +`0x10` | I |
| `0x7000b41a7c` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021afb60` | I |
| `0x7000b41a80` | inserts a `0x20`-byte node via `f_700089ae80`, passing the object at `x1`+`0xc0`; key check on +`0x18` | I |
| `0x7000b41ae8` | lookup by index `x3`<<4: reads the +`0x2a0` table and calls `f_700089b160` with `LD64[x1+0xc0]` | I |
| `0x7000b41b38` | returns the 64-bit value at +`0x18` (vtable `0x70021afb60` slot 4) | I |
| `0x7000b41b40` | returns the constant 3 | I |
| `0x7000b41b48` | tail-calls `f_70008b8530` (container clear/set) as slot 1 of a 4-slot vtable (vtable `0x70021afba0` s... | I |
| `0x7000b41b4c` | virtual thunk adding the +0x8/+`0x18` adjustment then dispatching indirectly through `x1` | I |
| `0x7000b41b68` | equality predicate with swapped operands comparing the +0x8 and +`0x10` fields; 2 trap sites | I |
| `0x7000b41bb0` | tail-calls `f_7000b41bc0`, the `"DOWNSTAIRS_CHAPTER_PROGRESS"` label setup | C |
| `0x7000b41bc0` | fills the stair-progress labels (`"UPSTAIRS_CHAPTER_PROGRESS"`, `"STAIRS_STATUS"`) into `x1`+`0x138`; 61... | C |
| `0x7000b41ca0` | loads the "DATA_S" captain cards ("DATA_S_CAPTAIN_CARD", "storylines") for a "storylines_group_id... | C |
| `0x7000b41ec4` | reads the `"downstairs_unlocked"` flag of `"DATA_S"` and converts it to a 32-bit value | C |
| `0x7000b41f10` | atoi setter then calls `f_70005e6b40` | I |
| `0x7000b41fa0` | constructor: sets vtable +`0xc08`, clears +`0xb8` and +`0x98` pair | I |
| `0x7000b41fdc` | destructor: restores vtable, releases +`0x98` when flagged | I |
| `0x7000b42038` | deleting destructor: calls `f_7000b41fdc` then frees | I |
| `0x7000b4205c` | tail-calls `f_70007df4cc`, the base screen reset, from vtable slot 6 | I |
| `0x7000b42060` | show handler: calls the base `f_70007df4d0` then the chapter-select chain ending in `f_70005e6b40` | I |
| `0x7000b420e0` | reads `"downstairs_unlocked"` of `"DATA_S"` and feeds the label objects via `f_7000df0e34`/`f_7000df0dd4` | C |
| `0x7000b421e0` | returns the pointer at `x0`+`0x94a`, the `"Jeter_ChapterSelect"` name string (vtable slot 4) | C |
| `0x7000b421ec` | writes a begin/end pair from `LD64[x9+0x140]` and `LD64[x10+0x718]`+`0x10` into the `0x18`-byte result | I |
| `0x7000b42210` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021afc80` | I |
| `0x7000b42214` | hash-container slot 2: key copy at +`0x18` through strlen/memmove, 163 lines (vtable `0x70021afc80` s... | I |
| `0x7000b4245c` | slot 3 counterpart of the +`0x18` key copy: strlen/memmove, 103 lines, called by the slot 2 method... | I |
| `0x7000b425bc` | returns the 64-bit value at +`0x18` (vtable `0x70021afc80` slot 4) | I |
| `0x7000b425c4` | returns the constant 2 (vtable `0x70021afc80` slot 5) | I |
| `0x7000b425cc` | spills `x0` to `sp`+0x8 then calls `f_7001541118`; small teardown wrapper (vtable `0x70021afcc0` slot 1) | I |
| `0x7000b425f0` | virtual thunk on the +0x8 base with the flag at +`0x18`, dispatching through `x4` (vtable `0x70021afcc`... | I |
| `0x7000b4260c` | allocates a `0x20`-byte node and fills it from the +`0xcb0` table pointer plus the value at +0x8 | I |
| `0x7000b42650` | equality predicate on the +0x8 pointers and the 16-byte pair at +`0x10`; returns a bool (vtable 0x7... | I |
| `0x7000b42690` | tail-calls `f_70005b19d0` (free): deleting-destructor slot of vtable `0x70021afcf8` | I |
| `0x7000b42694` | compares the key at +`0x18` with `x3` then inserts a node through `f_700089b3c0` (vtable `0x70021afcf8` s... | I |
| `0x7000b42720` | guarded indirect forwarder: checks `x1` and the +`0x18` key, then jumps through `x1`; named callee f_70... | I |
| `0x7000b42770` | returns the pointer field at +`0x18` of the object; vtable slot 4 accessor | I |
| `0x7000b42778` | returns the constant 1, the type tag of the `0x70021afcf8` class | I |
| `0x7000b42780` | destructor-shaped slot 1: calls `f_700088feb8` on the member, then tail-calls `f_70008b8530` | I |
| `0x7000b427a4` | virtual-call thunk: forms the adjusted this from +`0x10` and +`0x20` and dispatches through slot `x4` | I |
| `0x7000b427c0` | 16-byte tail-call thunk into `f_7000b427d0`, the slot 361 binder that quotes CURRENT_EPISODE_NUMBER | I |
| `0x7000b427d0` | slot 361 widget binder: stores the countdown and episode values at +`0xdc8`+`0x54`/+`0x64` and calls f_... | C |
| `0x7000b42a0c` | registers the storyline progress keys (storyline_id, episode_id, DATA_PG_NEXT_EPISODE/CHAPTER); 2... | C |
| `0x7000b42d1c` | the DATA_C branch of that storyline registration; 58 lines, one trap site, always returns 0 | C |
| `0x7000b42de0` | builds the SinglesMissionSet criteria tree (GroupId, SetsId, StartDate, moment_ids) and calls f_7... | C |
| `0x7000b43610` | serialises the baseball Situation block (inning, inningIsTop, balls, version) from the object at... | C |
| `0x7000b439a4` | sets the byte at +`0x98` to 1 and returns 0; 16-byte setter | I |
| `0x7000b439b4` | returns whether int field +`0xa8` equals 0 | I |
| `0x7000b439d0` | walks list at singleton+`0xfd0`, calls `f_7000a76130` | I |
| `0x7000b43a80` | reads the Games_List array at +`0xfd0` and runs the moment evaluators `f_7000b44590` and `f_7000b44af0`... | C |
| `0x7000b43b38` | combines bytes +`0x9a` and +`0x99` into a boolean | I |
| `0x7000b43b58` | combines bytes +`0xa0` and +`0x9e` into a boolean | I |
| `0x7000b43b88` | returns byte +`0x9d` when flag +`0xa1` is non-zero | I |
| `0x7000b43ba0` | returns the byte field at +`0x9d` | I |
| `0x7000b43ba8` | tests +`0xa8` or byte +`0x9c` non-zero | I |
| `0x7000b43bc0` | tests bytes +`0x9e` and +`0x9d` both non-zero | I |
| `0x7000b43bd8` | reads DATA_PG_NEXT_EPISODE/CHAPTER through the +`0x698` and +`0x7e8` node pointers and publishes epis... | C |
| `0x7000b43d80` | sets flag byte +`0x308` on singleton from `f_70008dc780` | I |
| `0x7000b43da0` | sets flag +`0x30a` and stores int at +`0x1d4` | I |
| `0x7000b43de0` | sets flag byte +`0x309` on singleton | I |
| `0x7000b43e00` | writes mission_id under DATA_SL_PROG/Mission for the DATA_PG_CURRENT_EPISODE entry | C |
| `0x7000b43ff0` | copies float +`0xb4` into +`0xa8` when +`0x98` cleared | I |
| `0x7000b4402c` | constructor: sets vtable +`0xf28`, +`0xa8`=8, clears +`0xa4` | I |
| `0x7000b440a0` | destructor: releases criteria tree via `f_7000b45428` | I |
| `0x7000b4419c` | deleting destructor: calls `f_7000b440a0` then frees | I |
| `0x7000b441c0` | slot 6 activation: writes 8 to +`0xa8` and +`0xb4`, then runs the Games_List evaluator `f_7000b43a80` | I |
| `0x7000b44298` | slot 7 override: calls `f_70007df4d0`, tests the result through `f_70008898c4` and reads the +`0x1f8` p... | I |
| `0x7000b442e8` | slot 8 list binder: copies the id from `x1`+0x0 to the stack and binds the label pointer at `x1`+`0x200` | I |
| `0x7000b443a4` | resolves singleton +`0xed8`, calls `f_70009b6920` | I |
| `0x7000b44418` | resolves the Storylines Jeter_PostGame asset path and compares names with strcasecmp; 102 lines,... | C |
| `0x7000b44590` | evaluates a moment response: writes response, moment, success, winning_totals and large_texture | C |
| `0x7000b44910` | builds the REWARD%d reward rows (type, item_type, display, use_bar) for the moment result; trap=3 | C |
| `0x7000b44af0` | stores the PG_SINGLES_MOMENT_CRITERIA goals/criteria/status and tail-chains into `f_7000b44d1c` | C |
| `0x7000b44d1c` | returns `x0` advanced by `0x2d3`, the Jeter_PostGame label pointer | C |
| `0x7000b44d28` | fills a 24-byte descriptor from the pointer at +`0x210` and the +`0x718` base plus `0x10` | I |
| `0x7000b44d4c` | deleting-destructor thunk, tail-calls free; 4-byte body | I |
| `0x7000b44d50` | string assign: length-checks the field at +`0x18`, then copies with strlen and memmove; 163 lines | I |
| `0x7000b44f98` | sibling assign overload: same strlen/memmove copy path, 103 lines, reached from `0x7000b44d50` | I |
| `0x7000b450f8` | returns the field at +`0x18` of the `0x70021affa0` string container | I |
| `0x7000b45100` | returns the constant 2, the container's element kind tag | I |
| `0x7000b45108` | vtable slot 1 teardown for `0x70021affe0`: forwards `x0` to `f_7001541118` | I |
| `0x7000b4512c` | virtual-call thunk off the +0x8 this and +`0x18` tag that dispatches through slot `x4` | I |
| `0x7000b45148` | allocates `0x20` bytes via `f_7001541064` and seeds a node with the +`0xfd0`+`0x10` base and the +0x8 value | I |
| `0x7000b4518c` | equality test for the map key: compares +0x8 and the 16-byte value at +`0x10`, returns 1 when equal | I |
| `0x7000b451cc` | deleting-destructor thunk for vtable `0x70021b0018` slot 1: tail-calls free | I |
| `0x7000b451d0` | bounds-checked element access with `0x18` stride, tail-calling `f_700089b3c0` | I |
| `0x7000b4525c` | indexed store guard: checks `x1`, the +`0x18` count and the +`0xc0` pointer, then dispatches through `x1` | I |
| `0x7000b452ac` | returns the field at +`0x18` of the `0x70021b0018` collection | I |
| `0x7000b452b4` | returns the constant 1, the `0x70021b0018` element kind | I |
| `0x7000b452bc` | slot 1 destructor of `0x70021b0058`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b452e0` | thunk forming this from +`0x10` and +`0x20` before an indirect dispatch | I |
| `0x7000b452fc` | 4-byte deleting-destructor thunk: tail-calls free; vtable `0x70021b0080` slot 1 | I |
| `0x7000b45300` | bounds-checked accessor that allocates `0x20` bytes and tail-calls `f_700089ae80` with the +`0xc0` pointer | I |
| `0x7000b45368` | indexed lookup at stride `0x10` into the table at +`0x10`, then calls `f_700089b160` with the +`0xc0` poi... | I |
| `0x7000b453b8` | returns the field at +`0x18`; vtable `0x70021b0080` slot 4 getter | I |
| `0x7000b453c0` | returns the constant 3 for vtable `0x70021b0080` slot 5 | I |
| `0x7000b453c8` | 4-byte slot 1 thunk that tail-calls `f_70008b8530` | I |
| `0x7000b453cc` | thunk adjusting this by +0x8/+`0x18` and dispatching through the first slot (`x1`) | I |
| `0x7000b453e8` | equality test comparing +0x8 and the 16-byte value at +`0x10`, operands swapped from `0x7000b4518c` | I |
| `0x7000b45428` | recursively frees unlock-criteria tree nodes through `f_70009da250` | I |
| `0x7000b45490` | 16-byte tail-call thunk into `f_7000b454a0`, the slot 362 binder for OUTRO_STATUS | I |
| `0x7000b454a0` | slot 362 binder: builds the OUTRO_STATUS label struct at +`0xeb8` and calls `f_7000df0950` | C |
| `0x7000b45548` | writes the storyline_group and downstairs_unlocked keys into DATA_G/DATA_C, reading the int at +0... | C |
| `0x7000b4561c` | reads episode_id from the node at +`0x7e8` and writes the int at its +0x8 field | C |
| `0x7000b45668` | reads the group_ids array at +`0xb8` and builds its locked rows through `f_7000b47930` | C |
| `0x7000b456d0` | builds the SinglesMissionGroup list: reads group_ids at +`0xb8` and fills the TEGAMES rows via f_70... | C |
| `0x7000b45a20` | reads set_ids at +`0xd0` and fills the reward rows through `f_7000b47460` and `f_7000b47560` | C |
| `0x7000b45ab0` | writes the SinglesMissionProgress table by snprintf-ing mission_id keys under DATA_SL_PROG/Mission | C |
| `0x7000b46030` | second copy of the Situation serializer at `0x7000b43610`: same inning/balls/inningIsTop fields fro... | C |
| `0x7000b463c4` | reads has_outro and side_quest from DATA_C for the current episode | C |
| `0x7000b4654c` | parses the value tag with `f_70009dc920` into +`0x9c` | C |
| `0x7000b465b8` | returns constant 0; 8-byte stub body | H |
| `0x7000b465c0` | clamps the int at +`0x1d4` to at most 10 and stores it as MOMENT_INDEX at +`0x9c` | C |
| `0x7000b46610` | builds the episode SINGLES_MOMENT_CRITERIA response from the episode_number and side_quest keys | C |
| `0x7000b46ab8` | reads has_side_quest for the chapter through the DATA_G/DATA_C pair | C |
| `0x7000b46c04` | registers the reward item as DATA_C_ACCOLADE_CARD | C |
| `0x7000b46c9c` | registers the side_quest_reward item as DATA_SQ_CARD | C |
| `0x7000b46d50` | returns the byte at +`0xb0` of the storylines object | I |
| `0x7000b46d58` | reads outro_locked and the SIDE_QUEST_INDEX status from DATA_C and reports the lock state | C |
| `0x7000b46e94` | returns the byte at +`0xb1`, the neighbour of the +`0xb0` flag | I |
| `0x7000b46e9c` | reads list head singleton+`0x7e8`, calls `f_7000aa0468` | I |
| `0x7000b46ef8` | tests pointer at singleton+`0xfd0`, then calls `f_70008dc780` | I |
| `0x7000b46f20` | consumes the +`0x308` CHAPTER_INDEX flag: clears it and returns 1 when it was set | C |
| `0x7000b46fa0` | calls `f_7000889b88` with `0xdeaf` key after `f_70008898c4` | I |
| `0x7000b46ff8` | atoi setter clearing pair at +`0x100` | I |
| `0x7000b47058` | constructor init: zeroes +`0xac`, +`0xb0`, +`0x98` and +`0x100` and stores the 10051-10054 id list | C |
| `0x7000b47100` | destructor: frees +`0x128` via `f_70008d8f78` | I |
| `0x7000b4721c` | deleting destructor: calls `f_7000b47100` then frees | I |
| `0x7000b47240` | slot 6 activation: clears the halfword at +`0x908` of the mode object at +`0xfd0` and calls `f_7000a68310` | I |
| `0x7000b47288` | slot 7: reads MOMENT_INDEX, stores it into the mode state, then calls `f_70009b8d18` and `f_70005e6b40` | C |
| `0x7000b47318` | slot 8 row binder: reads the outro_watched and episode status from DATA_C and tests it against 3 | C |
| `0x7000b47460` | REWARD%d row serializer: compares the pair at +`0x100` and writes reward, type and display | C |
| `0x7000b47560` | the use_bar variant of that REWARD%d serializer; reads the mode object at +`0xfd0`, 268 lines | C |
| `0x7000b47930` | builds a lock row: reads locked and timed, filling lock_description, time_text and texture_small | C |
| `0x7000b47c50` | allocates a `0x70`-byte moment node and fills large_texture plus SINGLES_MOMENT_DATA | C |
| `0x7000b47db8` | iterates the Games_List at +`0xfd0` and fills the moment criteria rows via `f_7000b47c50` and f_7000b... | C |
| `0x7000b47ed0` | returns `x0` advanced by `0x743`, the Jeter_MomentsMap label pointer | C |
| `0x7000b47edc` | fills a 24-byte descriptor from the pointer at +`0x1a8` and the +`0x718` base plus `0x10` | I |
| `0x7000b47f00` | deleting-destructor thunk for `0x70021b0380` slot 1: tail-calls free | I |
| `0x7000b47f04` | string assign: +`0x18` length check then strlen and memmove copy, 163 lines | I |
| `0x7000b4814c` | assign overload for the same container, reached only from `0x7000b47f04`; 103 lines | I |
| `0x7000b482ac` | returns the +`0x18` field of the `0x70021b0380` string container | I |
| `0x7000b482b4` | returns the constant 2 for vtable `0x70021b0380` slot 5 | I |
| `0x7000b482bc` | slot 1 teardown of `0x70021b03c0`: forwards `x0` to `f_7001541118` | I |
| `0x7000b482e0` | indirect dispatch thunk using the +0x8 this and the +`0x18` tag | I |
| `0x7000b482fc` | allocates `0x20` bytes and seeds the node with the +`0x3b0`+`0x10` base and the +0x8 value | I |
| `0x7000b48340` | map key equality: +0x8 pointer plus the 16-byte value at +`0x10`, returns 1 on a match | I |
| `0x7000b48380` | deleting-destructor thunk for `0x70021b03f8` slot 1: tail-calls free | I |
| `0x7000b48384` | bounds-checked element access, `0x18` stride, tail-calling `f_700089b3c0` | I |
| `0x7000b48410` | indirect store guarded on `x1` and its +`0xc0` pointer, then a musttail dispatch | I |
| `0x7000b48460` | returns the +`0x18` field for vtable `0x70021b03f8` slot 4 | I |
| `0x7000b48468` | returns the constant 1, the `0x70021b03f8` element tag | I |
| `0x7000b48470` | slot 1 destructor of `0x70021b0438`: `f_700088feb8` on the member then a tail call to `f_70008b8530` | I |
| `0x7000b48494` | +`0x10`/+`0x20` thunk into an indirect slot, 28 bytes | I |
| `0x7000b484b0` | 16-byte tail-call thunk into `f_7000b484c0`, the slot 363 binder that quotes SPACE_STARTING_POINT | I |
| `0x7000b484c0` | slot 363 board-space binder: writes the SPACE_* fields at +`0x128` and calls `f_7000df0950`; one trap | C |
| `0x7000b48810` | loads the coachs_run board from DATA_CR (max_spaces, remaining_moves, peanuts) and applies the st... | C |
| `0x7000b48d74` | writes current_space_id from +`0xe0` and selected_space_id from +`0xf8` | C |
| `0x7000b48dd8` | writes selected_space_id from the int at +`0x2c4` | C |
| `0x7000b48e08` | writes challenge_id from +`0x1100` plus the in_game_state and sweeper_next_space_type keys | C |
| `0x7000b48edc` | copies remaining_moves from coachs_run into the MOVES_LEFT key | C |
| `0x7000b48f4c` | copies the end_reason value into the END_REASON key, reading it through `f_70007dbf20` | C |
| `0x7000b48fc4` | returns constant 0; 8-byte stub body | H |
| `0x7000b48fcc` | reads sweeper_peanut_penalty and stores it as peanut_percentage | C |
| `0x7000b49044` | writes the PEANUT_GAIN amount read through `f_70009dc920` into peanut_amount | C |
| `0x7000b4908c` | resolves the mystery space type and awards the NEW_PERK item | C |
| `0x7000b49230` | writes perk_id from +`0x2e4` and the TELEM_ITEM_SOURCE source value | C |
| `0x7000b492c8` | writes treasure_id from +`0x2e8` and the GAMEPLAY_TYPE/gameplay_type pair | C |
| `0x7000b49344` | the yip_id counterpart of the item-source writer: int at +`0x2e0` into TELEM_ITEM_SOURCE | C |
| `0x7000b493dc` | returns constant 0; 8-byte stub body | H |
| `0x7000b493e4` | returns constant 0; 8-byte stub body | H |
| `0x7000b493ec` | forwards message 0xe to `f_7000e23ca0` with singleton+`0x680` data | I |
| `0x7000b4942c` | returns 0; 20-byte entry with only constant return shown | H |
| `0x7000b49440` | second SinglesMissionSet criteria builder, this one out of the +`0x318` subtree; 586 lines | C |
| `0x7000b49ce0` | parses the AVATAR token: branches on the count being 1, atoi's the id, then calls `f_7000b50410` | C |
| `0x7000b49eb4` | ENEMY twin of the AVATAR parser: atoi's the id and calls `f_7000a8e694` | C |
| `0x7000b49fbc` | returns constant 0; 8-byte stub body | H |
| `0x7000b49fc4` | calls `f_7000b4fb3c`(0), then switches on result minus 1 | I |
| `0x7000b4a060` | reads the bits string from DATA_CR, atoi's it and writes the bitfield through `f_7001539890` | C |
| `0x7000b4a300` | returns 0; 16-byte entry, later ops belong to neighbours | H |
| `0x7000b4a310` | large AVATAR-path builder: strlen's the input, allocates, memmoves and records DE_INDEX; 505 lines | C |
| `0x7000b4aa20` | ENEMY twin of `0x7000b4a310`: same strlen/allocate/memmove path for the enemy id, 478 lines | C |
| `0x7000b4b0c8` | checks list +`0x298` then notifies via `f_70008e0510` | I |
| `0x7000b4b114` | reads int +`0x1118` of singleton from `f_70008e0510` | I |
| `0x7000b4b160` | atoi setter that rebuilds string fields via `f_7000011b50` | I |
| `0x7000b4b3b0` | searches list +`0xd0` for node +`0x1c` equal to +`0xf8` | I |
| `0x7000b4b430` | searches list +`0xa0` for node +`0x1c` equal to +`0xf8` | I |
| `0x7000b4b484` | tests +`0x2c0` equals +`0xf8` with flag +`0x2d9`, zone_sweeper_perks | I |
| `0x7000b4b4bc` | reads dword at list +`0x298` index +`0xf8` stride `0x18` | I |
| `0x7000b4b4e0` | rebuilds string at +`0x2a8` from global+`0x958` | I |
| `0x7000b4b6f0` | atoi setter rebuilding string members via `f_700154104c`/`f_7000011b50` | I |
| `0x7000b4bbd4` | reads byte +0x5 of element +`0xf8`/+`0xfc` in list +`0x298` | I |
| `0x7000b4bc10` | reads byte +0x6 of element +`0xf8` stride `0x18` in list +`0x298` | I |
| `0x7000b4bc40` | atoi setter collecting elements from container +`0x2f8` | I |
| `0x7000b4bda8` | reads byte +0x6 of element +`0xe0` stride `0x18` in list +`0x298` | I |
| `0x7000b4bdcc` | compares +`0x2ec` minus 1 with +`0x2f0` through `f_70008e0510` | I |
| `0x7000b4be10` | iterates list +`0x298`, builds strings via `f_7001539890` | I |
| `0x7000b4bff0` | tests int +`0xe0` equals int +`0x2c0` | I |
| `0x7000b4c004` | tests +`0x2c0` equals +`0xf8` with byte flag +`0x2d9` | I |
| `0x7000b4c020` | tests +`0x2d4` positive-or-zero with byte flag +`0x2d9` | I |
| `0x7000b4c040` | draws the zone_sweeper_yips reward: picks from possible_yips and appends NEW_YIP into yip_inventory | C |
| `0x7000b4c5a0` | perk twin of `0x7000b4c040`: picks zone_sweeper_perks and appends NEW_PERK into perk_inventory | C |
| `0x7000b4cb00` | calls `f_7000a68310` and `f_70007df6f8`, returns 0 | I |
| `0x7000b4cb08` | loads the zone sweepers challenge node and its stadiums, opponents and mini_bosses lists by ENEMY... | C |
| `0x7000b4cc5c` | compares tagged members +`0x318`/+`0x320`, calls `f_7000a68360` | I |
| `0x7000b4ccac` | returns the constant 1; 8-byte accessor | I |
| `0x7000b4ccb4` | reads counter +`0x1114` of singleton and adds one | I |
| `0x7000b4ccf4` | reads +`0x1110` of singleton, calls `f_7000b50240` (zone_sweepers) | I |
| `0x7000b4cd58` | reads then clears byte +`0x1126` on the singleton | I |
| `0x7000b4cd80` | tests +`0x2ec` equals +`0x2f0`, reads bytes +`0x2f4`/+`0x2f5` | I |
| `0x7000b4cd94` | returns the byte at +`0x2f4` of the coachs_run object | I |
| `0x7000b4cd9c` | returns the neighbouring byte at +`0x2f5` | I |
| `0x7000b4cda4` | sets byte +`0x1126` to 1 on the singleton | I |
| `0x7000b4cdcc` | calls `f_70008898c4` then `f_7000889b88` with `0xdead` key | I |
| `0x7000b4ce5c` | calls `f_7000943fa0` then `f_70008d6ed4` on the singleton | I |
| `0x7000b4ce88` | reads and sets byte +`0x1127` on the singleton | I |
| `0x7000b4ceb4` | builds the ZoneSweeperEncounter record (challenge_id, map_id, zone_sweeper_challenged_user) with... | C |
| `0x7000b4d26c` | writes the DiamondQuestChallengeEnd telemetry: challenge_id, challenge_type, map_id, moment_id, i... | C |
| `0x7000b4d984` | adds the PEANUT_GAIN amount into the wallet object at +`0x318` via `f_7000a280fc` | C |
| `0x7000b4d9e8` | returns constant 0; 8-byte stub body | H |
| `0x7000b4d9f0` | constructor: clears +`0xa8` pair and +`0x368` list, sets vtable | I |
| `0x7000b4dae0` | destructor: frees criteria tree, calls `f_7000b50e58`/`f_70008d9520` | I |
| `0x7000b4dc50` | deleting destructor: calls `f_7000b4dae0` then frees | I |
| `0x7000b4dc80` | slot 6 board init: memset's the board state and parses the AVATAR and ENEMY tokens; 610 lines | C |
| `0x7000b4e518` | vtable method forwarding `x1` to `f_70007df4d0`, then `f_7000a68360` | I |
| `0x7000b4e54c` | slot 8 row binder: formats the reward rows as PERK%d, YIP%d and EXPIRED_YIP%d from type_id | C |
| `0x7000b4ea74` | writes the card fields (type_id, series_id, rarity_id, quick_sell_value) and tail-calls `f_7000a63c90` | C |
| `0x7000b4ec50` | serialises perk_inventory and yip_inventory as PERK%d and YIP%d entries | C |
| `0x7000b4edc0` | serialises expired_yips into EXPIRED_YIPS rows formatted EXPIRED_YIP%d | C |
| `0x7000b4eeb0` | large SINGLES_MOMENT_CRITERIA builder: allocates the MOMENT_DATA node and writes the reward rows... | C |
| `0x7000b4f6c0` | reads the stadiums and teams lists under challenge and awards STADIUM_BASE_CARD or STADIUM_RARE_CARD | C |
| `0x7000b4f8c0` | fills the numbered ZONE_SWEEPER_REWARD, PERK and YIP rows from the zone_sweepers node | C |
| `0x7000b4fb3c` | rebuilds index at +`0x2c8` from counts +`0x2b8`/+`0x2bc` | I |
| `0x7000b4fe40` | picks a moment from the moments list for a space_index, using rand | C |
| `0x7000b50040` | team twin of `0x7000b4fe40`: picks a team and stadium_id for the space_index with rand | C |
| `0x7000b50240` | walks the challenge opponents and mini_bosses and emits the NEW_REWARD rows for the gameplay type | C |
| `0x7000b50410` | builds list node then dispatches through vtable | I |
| `0x7000b50730` | rolls drop_rate against rand() to decide whether a NEW_REWARD is handed out | C |
| `0x7000b50878` | returns `x0` advanced by `0x2fd`, the CoachsRun_GameBoard label pointer | C |
| `0x7000b50884` | fills a 24-byte descriptor from the pointer at +`0xa28` and the +`0x718` base plus `0x10` | I |
| `0x7000b508a8` | deleting-destructor thunk for `0x70021b0b38` slot 1: tail-calls free | I |
| `0x7000b508ac` | string assign for the coachs_run board container: +`0x18` length check, strlen and memmove; 163 lines | I |
| `0x7000b50af4` | assign overload of that container, called only from `0x7000b508ac`; 103 lines | I |
| `0x7000b50c54` | returns the +`0x18` field of the `0x70021b0b38` string container | I |
| `0x7000b50c5c` | returns the constant 2 for vtable `0x70021b0b38` slot 5 | I |
| `0x7000b50c64` | slot 1 teardown of `0x70021b0b78`: forwards `x0` to `f_7001541118` | I |
| `0x7000b50c88` | indirect dispatch thunk off the +0x8 this and +`0x18` tag | I |
| `0x7000b50ca4` | allocates `0x20` bytes and seeds the node with the +`0xb68`+`0x10` base and the +0x8 value | I |
| `0x7000b50ce8` | map key equality on +0x8 plus the 16-byte value at +`0x10`; returns 1 when equal | I |
| `0x7000b50d28` | deleting-destructor thunk for `0x70021b0bb0` slot 1: tail-calls free | I |
| `0x7000b50d2c` | bounds-checked element access, `0x18` stride, tail-calling `f_700089b3c0` | I |
| `0x7000b50db8` | indirect store guarded by `x1` and its +`0xc0` pointer, then a musttail dispatch | I |
| `0x7000b50e08` | returns the +`0x18` field for vtable `0x70021b0bb0` slot 4 | I |
| `0x7000b50e10` | returns the constant 1, the `0x70021b0bb0` element tag | I |
| `0x7000b50e18` | slot 1 destructor of `0x70021b0bf0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b50e3c` | +`0x10`/+`0x20` dispatch thunk, 28 bytes | I |
| `0x7000b50e58` | recursively frees tree nodes at +0x0/+0x8 via `f_70015410b4` | I |
| `0x7000b50eb0` | 16-byte tail-call thunk into `f_7000b50ec0`, the slot 364 counter binder | I |
| `0x7000b50ec0` | slot 364 counters binder: writes NUM_BASE_CARDS through NUM_ATTEMPTS at +`0x318` and calls `f_7000df`... | C |
| `0x7000b5112c` | writes filter_team_id from +`0xac` and fills the challenges and team_filters rows | C |
| `0x7000b51250` | writes selected_challenge_id from +`0xa4` and the END_REASON end_reason value | C |
| `0x7000b512e4` | returns constant 0; 8-byte stub body | H |
| `0x7000b512ec` | loads the CURRENT_CHALLENGE node under DATA_CHALLENGES and its started flag; returns 2 | C |
| `0x7000b514c0` | reads the active challenge id at +`0x1100` and compares it with the CURRENT_CHALLENGE started flag | C |
| `0x7000b515f8` | copies string with strlen/memmove, stores int +`0xac` | I |
| `0x7000b51730` | constructor: sets vtable +`0xc98`, clears +`0xa8` and +`0x98` | I |
| `0x7000b51770` | vtable slot 0 tail-call into `f_70007e10f0`, the shared base teardown; 4-byte body | I |
| `0x7000b51774` | deleting destructor: calls `f_7000b51770` then frees | I |
| `0x7000b51798` | slot 6 activation: stores the mode into +`0x1114` and +`0xac` after reaching the game-mode object via... | I |
| `0x7000b517e0` | slot 7 override: tests `x1` with `f_70007df4d0` and tail-calls `f_70008d6ed4` with the game-mode object | I |
| `0x7000b51820` | slot 8 row binder for squad_type: reads the CURRENT_CHALLENGE record and feeds the row widgets | C |
| `0x7000b519c0` | walks the guaranteed_reward rewards and emits BASECARD%d and RARECARD%d rows from base_card and r... | C |
| `0x7000b51bac` | returns `x0` advanced by `0xd31`, the CoachsRun_SelectionMenu label pointer | C |
| `0x7000b51bb8` | fills a 24-byte descriptor from the pointer at +`0xad8` and the +`0x718` base plus `0x10` | I |
| `0x7000b51bdc` | deleting-destructor thunk for `0x70021b0d10` slot 1: tail-calls free | I |
| `0x7000b51be0` | another copy of the string assign: +`0x18` check then strlen and memmove, 163 lines | I |
| `0x7000b51e28` | its assign overload, called only from `0x7000b51be0`; 103 lines | I |
| `0x7000b51f88` | returns the +`0x18` field of the `0x70021b0d10` string container | I |
| `0x7000b51f90` | returns the constant 2 for vtable `0x70021b0d10` slot 5 | I |
| `0x7000b51f98` | slot 1 teardown of `0x70021b0d50`: forwards `x0` to `f_7001541118` | I |
| `0x7000b51fbc` | indirect dispatch thunk using the adjusted this at +0x8 and the tag at +`0x18` | I |
| `0x7000b51fd8` | allocates `0x20` bytes and seeds the node with the +`0xd40`+`0x10` base and the +0x8 value | I |
| `0x7000b5201c` | map key equality on +0x8 plus the 16-byte value at +`0x10`, returns 1 when equal | I |
| `0x7000b5205c` | deleting-destructor thunk for `0x70021b0d88` slot 1: tail-calls free | I |
| `0x7000b52060` | bounds-checked element access, `0x18` stride, tail-calling `f_700089b3c0` | I |
| `0x7000b520ec` | indirect store guarded by `x1`, its +`0x18` count and +`0xc0` pointer, then a musttail dispatch | I |
| `0x7000b5213c` | returns the +`0x18` field for vtable `0x70021b0d88` slot 4 | I |
| `0x7000b52144` | returns the constant 1, the `0x70021b0d88` element tag | I |
| `0x7000b5214c` | slot 1 destructor of `0x70021b0dc8`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b52170` | dispatch thunk like its neighbours, with one unreachable trap site; 32-byte span | I |
| `0x7000b52190` | 16-byte tail-call thunk into `f_7000b521a0`, the slot 365 PERKHASH binder | I |
| `0x7000b521a0` | slot 365 binder: stores the PERKHASH and YIPHASH strings (`0x40` bytes) at +`0x428` and calls f_7000d... | C |
| `0x7000b52260` | initialises the coachs_cart: writes peanuts and the CARD%d concession rows, tagged TELEM_INITIALI... | C |
| `0x7000b52480` | writes concession_id (+`0x98`) and cost (+`0x9c`) and pushes a new concession entry onto a vector | C |
| `0x7000b525bc` | applies a cart purchase: clears +`0xa0` and the +`0x98` cost and writes the SELECTED_CONCESSION row a... | C |
| `0x7000b526dc` | reads SELECTED_CONCESSION and copies its id into +`0xa4` | C |
| `0x7000b5273c` | tests +`0xa4` below `0x33` as unsigned | I |
| `0x7000b52750` | builds the CoachsCartVisit telemetry: peanut wallet in/out, peanuts_spent and perks_purchased | C |
| `0x7000b52d74` | constructor: sets vtable +`0xe70`, clears +`0x98` and +`0xb0` | I |
| `0x7000b52db0` | destructor: frees +`0xb0`, tail `f_70007e10f0` | I |
| `0x7000b52df0` | deleting destructor: calls `f_7000b52db0` then frees | I |
| `0x7000b52e14` | empty function, 5 lines: prologue and return only; vtable `0x70021b0e80` slot 6 | I |
| `0x7000b52e18` | 4-byte slot 7 thunk that tail-calls `f_70007df4d0` | I |
| `0x7000b52e1c` | slot 8 binder: formats the owned perks and yips as PERK%d and YIP%d and hands them to `f_7000df0fd0` | C |
| `0x7000b52f48` | returns `x0` advanced by `0x3b4`, the CoachsRun_Concessions label pointer | C |
| `0x7000b52f54` | fills a 24-byte descriptor from the pointer at +`0x978` and the +`0x718` base plus `0x10` | I |
| `0x7000b52f78` | deleting-destructor thunk for `0x70021b0ee8` slot 1: tail-calls free | I |
| `0x7000b52f7c` | string assign for the concessions container: +`0x18` length check, strlen and memmove, 163 lines | I |
| `0x7000b531c4` | its assign overload, called only from `0x7000b52f7c`; 103 lines | I |
| `0x7000b53324` | returns the +`0x18` field of the `0x70021b0ee8` string container | I |
| `0x7000b5332c` | returns the constant 2 for vtable `0x70021b0ee8` slot 5 | I |
| `0x7000b53334` | slot 1 teardown of `0x70021b0f28`: forwards `x0` to `f_7001541118` | I |
| `0x7000b53358` | adjustor thunk: real this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then tail-dispatches through the vtabl... | I |
| `0x7000b53374` | allocates a `0x20`-byte copy of the object at `x19`: installs the vtable at table+`0xf28` and copies th... | I |
| `0x7000b533b8` | equality comparator: matches the +0x8 word and the 16-byte pair at +`0x10` of two objects, returnin... | I |
| `0x7000b533f8` | deleting-destructor thunk of vtable `0x70021b0f60`: a single tail call to free, no body of its own | C |
| `0x7000b533fc` | hash-bucket step: compares the stored key at +`0x18` with `x3`, then tail-calls `f_700089b3c0` on the n... | I |
| `0x7000b53488` | map-node lookup: rejects null or key-mismatched nodes, loads the value pointer from `x1`+`0xc0` and t... | I |
| `0x7000b534d8` | getter of vtable `0x70021b0f60` slot 4: returns the 64-bit node pointer at +`0x18` | I |
| `0x7000b534e0` | constant stub of vtable `0x70021b0f60` slot 5: returns 1 | I |
| `0x7000b534e8` | first half of a destructor: calls `f_700088feb8` to drop the members, then tail-calls `f_70008b8530`... | I |
| `0x7000b5350c` | adjustor thunk for vtable `0x70021b0fa0`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1) then a vtable dispa... | I |
| `0x7000b53530` | wrapper: tail-calls `f_7000b53540`, the routine annotated as reader of the NUM_GUARANTEED_CARDS key | I |
| `0x7000b53540` | fills a HUD block at `x0`+`0x5d8` with encoded float immediates and the PERK_HASH/YIP_HASH/TREASURE_H... | C |
| `0x7000b537e4` | reads the challenge data drop_rate_mods table (ENEMY_TYPE, moment_id, type keys) into the challen... | C |
| `0x7000b53960` | debug-score path: reads the DEBUG_SCORE_POST flag through `f_70007df6f8`/`f_70007dbf20` and calls f_7... | C |
| `0x7000b539e0` | restores a saved Situation (balls, inning, inningIsTop, version, data) into the live game state t... | C |
| `0x7000b53d74` | sets up the Diamond Dynasty game from HOME_TEAM/AWAY_TEAM and ARENA_HOME_TEAM/ARENA_AWAY_TEAM; re... | C |
| `0x7000b54158` | returns constant 0; 8-byte stub body | H |
| `0x7000b54160` | queries `f_70008bb110` into a 16-bit out parameter | I |
| `0x7000b541a4` | tests pointer at singleton+`0xfd0` for null | I |
| `0x7000b541cc` | builds the DiamondQuestChallengeStart payload from challenge_id/challenge_type/map_id/perks_equip... | C |
| `0x7000b549e0` | constructor: sets vtable from global+`0x78`, sets 5 | I |
| `0x7000b54a18` | vtable slot 0 thunk for the CoachsRun_DifficultySelect class: tail-calls the class constructor/de... | C |
| `0x7000b54a1c` | deleting destructor: calls `f_7000b54a18` then frees | I |
| `0x7000b54a40` | slot 6 stub of vtable `0x70021b1088`: only tail-calls `f_70007df4cc` | I |
| `0x7000b54a44` | virtual setter for the DEBUG_SCORE_POST option: reads the key through `f_70007dbf20` and stores the... | C |
| `0x7000b54abc` | slot 8 data loader: walks ENEMY_TYPE/STADIUM, formats PERK%d, YIP%d and TREASURE%d keys and fills... | C |
| `0x7000b54d40` | reads the perks and yips arrays of the challenge and registers each entry under the PERK%d and YI... | C |
| `0x7000b54eb0` | reads the guaranteed_reward block and expands base_card/rare_card into BASECARD%d and RARECARD%d... | C |
| `0x7000b550a0` | expands the rewards_earned array into TREASURE%d reward entries on the challenge reward list | C |
| `0x7000b5516c` | appends the goal whose criterion text is "Take the lead before running out of outs" to the moment... | C |
| `0x7000b552a0` | class-name getter: returns `x0`+`0x62a`, the `"CoachsRun_DifficultySelect"` string | C |
| `0x7000b552ac` | slot 10 accessor: writes the pointer read at +`0x9d0` and the pair built from +`0x718` into the calle... | I |
| `0x7000b552d0` | deleting-destructor thunk of vtable `0x70021b10f0`: one tail call to free | C |
| `0x7000b552d4` | `std::string` table slot 2: bounds-checks `x3` against the +`0x18` length, then rebuilds the string via... | C |
| `0x7000b5551c` | string table slot 3: repeats the +`0x18` length check, then converts/moves the stored string throug... | C |
| `0x7000b5567c` | getter of vtable `0x70021b10f0` slot 4: returns the string head-word at +`0x18` | I |
| `0x7000b55684` | constant stub of vtable `0x70021b10f0` slot 5: returns 2 | I |
| `0x7000b5568c` | slot 1 allocation hook: spills `x0` to `sp`+0x8 and calls `f_7001541118` with it | I |
| `0x7000b556b0` | adjustor thunk of vtable `0x70021b1130`: this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then dispatch throug... | I |
| `0x7000b556cc` | allocates a `0x20`-byte object, installs table+`0x130` as its vtable, and copies the +0x8 word and +0... | I |
| `0x7000b55710` | equality comparator of vtable `0x70021b1130`: compares the +0x8 word and the +`0x10` pair, returning... | I |
| `0x7000b55750` | deleting-destructor thunk of vtable `0x70021b1168`: one tail call to free | C |
| `0x7000b55754` | hash-bucket step of vtable `0x70021b1168`: compares the key at +`0x18` with `x3`, then tail-calls f_700... | I |
| `0x7000b557e0` | map-node lookup of vtable `0x70021b1168`: skips a null/mismatched node, loads `x1`+`0xc0` and tail-disp... | I |
| `0x7000b55830` | getter of vtable `0x70021b1168` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b55838` | constant stub of vtable `0x70021b1168` slot 5: returns 1 | I |
| `0x7000b55840` | first half of the destructor for vtable `0x70021b11a8`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b55864` | adjustor thunk of vtable `0x70021b11a8`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b55880` | wrapper: tail-calls `f_7000b55890`, the builder annotated with the GOAL_REWARD_TYPE key | I |
| `0x7000b55890` | fills the goal-reward panel slots (GOAL_REWARD_TYPE, GOAL_REWARD_HASH, TREASURE_HASH at +0x0/+0x1... | C |
| `0x7000b55964` | loads the DATA_C challenge entry, then calls `f_7000b55e00` for goal rewards and `f_7000b55f10` for r... | C |
| `0x7000b559ec` | run-end handler: reads end_reason and WIN_SEQUENCE through the DATA_C getters and applies the RET... | C |
| `0x7000b55ad8` | forwards message 0xe to `f_7000e23ca0` with data at +`0x680` | I |
| `0x7000b55b18` | constructor: sets vtable from global+`0x208` | I |
| `0x7000b55b48` | vtable slot 0 thunk for the CoachsRun_Rewards class: tail-calls `f_70007e10f0` | C |
| `0x7000b55b4c` | deleting destructor: calls `f_7000b55b48` then frees | I |
| `0x7000b55b70` | slot 6 stub of vtable `0x70021b1218`: only tail-calls `f_70007df4cc` | I |
| `0x7000b55b74` | slot 7 stub of vtable `0x70021b1218`: only tail-calls `f_70007df4d0` | I |
| `0x7000b55b78` | slot 8 loader: walks the goals/goal list reading stubs and item_id, emitting GOAL_REWARD%d and TR... | C |
| `0x7000b55e00` | per-goal reader: takes each goal item id and writes the GOAL_REWARD%d reward rows through f_70007... | C |
| `0x7000b55f10` | reads the rewards_earned array of a challenge and appends one TREASURE%d reward per entry | C |
| `0x7000b55ff4` | class-name getter: returns `x0`+`0xb10`, the `"CoachsRun_Rewards"` string | C |
| `0x7000b56000` | slot 10 accessor: writes the pointer at +`0xa80` and the pair built from +`0x718` into the caller 24-... | I |
| `0x7000b56024` | deleting-destructor thunk of vtable `0x70021b1280`: one tail call to free | C |
| `0x7000b56028` | `std::string` table slot 2 of vtable `0x70021b1280`: length check against +`0x18`, then strlen/memmove... | C |
| `0x7000b56270` | string table slot 3 of vtable `0x70021b1280`: converts/moves the string at +`0x18` with strlen, memmo... | C |
| `0x7000b563d0` | getter of vtable `0x70021b1280` slot 4: returns the string head-word at +`0x18` | I |
| `0x7000b563d8` | constant stub of vtable `0x70021b1280` slot 5: returns 2 | I |
| `0x7000b563e0` | slot 1 allocation hook of vtable `0x70021b12c0`: spills `x0` to `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b56404` | adjustor thunk of vtable `0x70021b12c0`: this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then dispatch throug... | I |
| `0x7000b56420` | allocates a `0x20`-byte object, installs table+`0x2c0` as its vtable, and copies the +0x8 word and +0... | I |
| `0x7000b56464` | equality comparator of vtable `0x70021b12c0`: compares the +0x8 word and the +`0x10` pair of two objects | I |
| `0x7000b564a4` | deleting-destructor thunk of vtable `0x70021b12f8`: one tail call to free | C |
| `0x7000b564a8` | hash-bucket step of vtable `0x70021b12f8`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b56534` | map-node lookup of vtable `0x70021b12f8`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b56584` | getter of vtable `0x70021b12f8` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b5658c` | constant stub of vtable `0x70021b12f8` slot 5: returns 1 | I |
| `0x7000b56594` | first half of the destructor for vtable `0x70021b1338`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b565b8` | adjustor thunk of vtable `0x70021b1338`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b565d4` | resets +`0xe0`, selects page from table +`0xf0` into +`0xec` | I |
| `0x7000b56688` | queries `f_70008bb110` into 16-bit output, returns 0 | I |
| `0x7000b5670c` | shifts +`0xe0` forward by 10 when +`0xfc` is 10 | I |
| `0x7000b56804` | shifts +`0xe0` back by 10, sets +`0xfc`, calls `f_7000b57d0c` | I |
| `0x7000b568b4` | polls input `f_70008bb110`, calls UI helpers `f_7000d210e4`/`f_7000d256f0` | I |
| `0x7000b56a68` | polls input `f_70008bb110`, returns 2 unless `f_70003eaf38` handles | I |
| `0x7000b56b20` | handles input event `f_70008bb110` against widget +`0xe0` | I |
| `0x7000b56c78` | atoi setter then input calls `f_70003eaf90`/`f_70003eafc0` | I |
| `0x7000b56d2c` | standalone constant stub: returns 2 | I |
| `0x7000b56d34` | polls input `f_70008bb110` then calls `f_7000b57d0c` | I |
| `0x7000b56d80` | byte getter: returns the flag byte at +`0xf8`; body holds two unreachable trap sites | I |
| `0x7000b56d90` | wrapper: tail-calls `f_7000b56da0`, the builder annotated with the CATEGORY_HAS_NEW_SONG key | I |
| `0x7000b56da0` | music-category panel builder: fills NUM_ROWS/CURRENT_ROW/CATEGORY_INX/TITLE_STR/PAGE_STR in the b... | C |
| `0x7000b56f28` | AudioUnlockables slot 8: formats each unlock progress with snprintf "%d / %d" and fills the list... | C |
| `0x7000b573dc` | dispatches on +`0xec` being 2 or 1 to `f_7000d210e4` | I |
| `0x7000b574c8` | checks page +`0xec` is 2 and byte +`0x34` of entry | I |
| `0x7000b57570` | allocates id 0xc via `f_70004b8ae0`, calls `f_7000d210fc` | I |
| `0x7000b576c0` | indexes table +`0x798` by `x1`/8, calls `f_7000b57fd0` | I |
| `0x7000b57810` | constructor: sets vtable +`0x458`, clears +`0xf8`/+`0xfc`/+`0xc8` | I |
| `0x7000b5785c` | destructor: frees +`0xc8`, tail `f_70007e10f0` | I |
| `0x7000b578bc` | deleting destructor: calls `f_7000b5785c` then frees | I |
| `0x7000b578e0` | AudioUnlockables slot 6 (menu enter): rebuilds the unlockable list via `f_70009b69f8`/`f_70009a6f6c`... | C |
| `0x7000b57c90` | vtable handler: caches +`0x98` into +`0xa0`, fires AudioUnlockables | C |
| `0x7000b57d0c` | maps page +`0xec` to a table entry, calls `f_7000b57fd0` | I |
| `0x7000b57e5c` | class-name getter: returns `x0`+`0x337`, the "AudioUnlockables" string | C |
| `0x7000b57e68` | slot 10 accessor of vtable `0x70021b1468`: writes the pointer at +`0x7b0` and the pair from +`0x718` in... | I |
| `0x7000b57e8c` | deleting-destructor thunk of vtable `0x70021b14d0`: one tail call to free | C |
| `0x7000b57e90` | hash-bucket step of vtable `0x70021b14d0`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b57f1c` | map-node lookup of vtable `0x70021b14d0`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b57f6c` | getter of vtable `0x70021b14d0` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b57f74` | constant stub of vtable `0x70021b14d0` slot 5: returns 1 | I |
| `0x7000b57f7c` | first half of the destructor for vtable `0x70021b1510`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b57fa0` | adjustor thunk of vtable `0x70021b1510`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b57fbc` | vector range helper: passes the element base at +`0x4c0` to `f_700000e650` and then tail-calls f_7000... | C |
| `0x7000b57fd0` | vector insert: grows [`x0`..`x0`+`0x10`] buffer and memmoves | I |
| `0x7000b58140` | builds the HList::ScheduledGames list from mini_season SEASON data, reading the stats avg_leader/... | C |
| `0x7000b58854` | reads int +`0xf8c` of singleton from `f_70008e0510` | I |
| `0x7000b58870` | TABLE::NextGame handler: atoi's the argument, resolves the game through the DiamondDynasty table... | C |
| `0x7000b58910` | button_held handler: checks the pad byte at +`0x11b` and strcmp's the requested button name against... | C |
| `0x7000b58a1c` | reads mini_season.schedule.game for the current day into the mode state; returns early when the +... | C |
| `0x7000b58b28` | predicate: returns 1 when the int at +`0x98` is greater than zero | I |
| `0x7000b58b38` | queries +`0x6c0` then calls id helpers `f_700181ac54`/`f_7001838b6c` | I |
| `0x7000b58c3c` | decrements counter at +`0x98` | I |
| `0x7000b58c50` | copies int +`0xf68` into +`0xfb0` on singleton | I |
| `0x7000b58c7c` | compares pointers +`0x1348` and +`0x1350` of object from `f_70009b81f0` | I |
| `0x7000b58cb0` | writes a mini-season challenge result: fills MINI_CHAL_DATA with run_id, challenge, theme_id, res... | C |
| `0x7000b58fc8` | applies a cpu_sim_day simulation: reads num_games and user_win and stores the USERWIN result into... | C |
| `0x7000b590b0` | builds the sim-day dialog: snprintf's "Sim %d days of the season" from the +`0x98` count, strcpy's... | C |
| `0x7000b59150` | wrapper: tail-calls `f_7000b59160`, the panel builder annotated with LOGO_USER_HOME_DAY | I |
| `0x7000b59160` | fills the opponent card at +`0xba8` with MY_TEAM_INDEX/OPP_TEAM_ID/OPP_LOGO/OPP_TABLE_LOGO/OPP_INDE... | C |
| `0x7000b59518` | constructor: sets vtable +`0x660`, clears +`0x98` | I |
| `0x7000b5954c` | vtable slot 0 thunk for the dd_MiniSeasonMain class: tail-calls `f_70007e10f0` | C |
| `0x7000b59550` | deleting destructor: calls `f_7000b5954c` then frees | I |
| `0x7000b59574` | dd_MiniSeasonMain slot 6 (menu enter): reinitialises the schedule container at +`0xf60` and clears... | C |
| `0x7000b59624` | dd_MiniSeasonMain slot 7 (menu leave): calls `f_700090bfb0` and `f_70008c5db8`, then tail-calls f_700... | C |
| `0x7000b596a8` | slot 8 loader: expands the schedule templates (mini_season.schedule.day[%d].game[%d].away_team/ho... | C |
| `0x7000b5a17c` | builds schedule key with snprintf from table +`0x960` | I |
| `0x7000b5a1b0` | builds second schedule key with snprintf from table +`0x980` | I |
| `0x7000b5a1e4` | class-name getter: returns `x0`+`0x96e`, the `"dd_MiniSeasonMain"` string | C |
| `0x7000b5a1f0` | slot 10 accessor of vtable `0x70021b1670`: writes the pointer at +`0xf58` and the pair from +`0x718` in... | I |
| `0x7000b5a214` | deleting-destructor thunk of vtable `0x70021b16d8`: one tail call to free | C |
| `0x7000b5a218` | hash-bucket step of vtable `0x70021b16d8`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b5a2a4` | map-node lookup of vtable `0x70021b16d8`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b5a2f4` | getter of vtable `0x70021b16d8` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b5a2fc` | constant stub of vtable `0x70021b16d8` slot 5: returns 1 | I |
| `0x7000b5a304` | first half of the destructor for vtable `0x70021b1718`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b5a328` | adjustor thunk of vtable `0x70021b1718`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b5a344` | deleting-destructor thunk of vtable `0x70021b1740`: one tail call to free | C |
| `0x7000b5a348` | `std::string` table slot 2 of vtable `0x70021b1740`: length check against +`0x18`, then strlen/memmove... | C |
| `0x7000b5a590` | string table slot 3 of vtable `0x70021b1740`: converts/moves the string at +`0x18` with strlen, memmo... | C |
| `0x7000b5a6f0` | getter of vtable `0x70021b1740` slot 4: returns the string head-word at +`0x18` | I |
| `0x7000b5a6f8` | constant stub of vtable `0x70021b1740` slot 5: returns 2 | I |
| `0x7000b5a700` | slot 1 allocation hook of vtable `0x70021b1780`: spills `x0` to `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b5a724` | adjustor thunk of vtable `0x70021b1780`: this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then dispatch throug... | I |
| `0x7000b5a740` | allocates a `0x20`-byte object, installs table+`0x780` as its vtable, and copies the +0x8 word and +0... | I |
| `0x7000b5a784` | equality comparator of vtable `0x70021b1780`: compares the +0x8 word and the +`0x10` pair of two objects | I |
| `0x7000b5a7c4` | deleting-destructor thunk of the tree-node vtable `0x70021b17b8`, whose slot 2 compares +`0x18` and a... | C |
| `0x7000b5a7c8` | compares +`0x18` with key `x3`, allocates node, dispatches vtable | I |
| `0x7000b5a85c` | map-node lookup of vtable `0x70021b17b8`: skips null/mismatched nodes and tail-dispatches through x... | I |
| `0x7000b5a8ac` | getter of vtable `0x70021b17b8` slot 4: returns the tree node key pointer at +`0x18` | I |
| `0x7000b5a8b4` | constant stub of vtable `0x70021b17b8` slot 5: returns 6 | I |
| `0x7000b5a8bc` | deleting-destructor thunk of vtable `0x70021b17f8`: one tail call to free | C |
| `0x7000b5a8c0` | adjustor thunk of vtable `0x70021b17f8` that dispatches through `x7` rather than `x4`: this = *(`x0`+`0x10`... | I |
| `0x7000b5a8dc` | tests whether +`0xf8c` is 7 or 6 | I |
| `0x7000b5a908` | second TABLE::NextGame handler: atoi's the argument, calls `f_70009062fc` on the DiamondDynasty tab... | C |
| `0x7000b5a9b0` | loads the mini-season leaderboard: reads avg_leader and era_leader and formats AVG_CARD%d rows fr... | C |
| `0x7000b5b0b8` | sets byte +`0xf90` to 2 on the singleton | I |
| `0x7000b5b0d8` | reads mini_season.user_advanced into a local and returns whether the user advanced | C |
| `0x7000b5b160` | second MINI_CHAL_DATA writer: walks challenge.vcount and the times array and stores the run_id/ch... | C |
| `0x7000b5b460` | wrapper: tail-calls `f_7000b5b470`, the team-card builder annotated with USER_TEAM_NAME | I |
| `0x7000b5b470` | fills the team card at +`0xdf8` with MY_TEAM_INDEX/OPP_TEAM_ID/HOME_AWAY/DIFF_NAME/HAS_LOGO/TEAM_LO... | C |
| `0x7000b5b71c` | constructor: sets vtable from global+`0x8a0` | I |
| `0x7000b5b74c` | vtable slot 0 thunk for the dd_MiniSeasonPlayoffs class: tail-calls `f_70007e10f0` | C |
| `0x7000b5b750` | deleting destructor: calls `f_7000b5b74c` then frees | I |
| `0x7000b5b774` | dd_MiniSeasonPlayoffs slot 6: calls `f_70007df4cc` and then tail-calls the leaderboard loader f_700... | C |
| `0x7000b5b798` | dd_MiniSeasonPlayoffs slot 7: releases the schedule container at +`0xf60` through `f_70008d82b0` when... | C |
| `0x7000b5b7d8` | slot 8 loader: walks mini_season.schedule.series/game and emits REWARD_CARD_%d rows for the playo... | C |
| `0x7000b5bc60` | class-name getter: returns `x0`+`0xd5c`, the `"dd_MiniSeasonPlayoffs"` string | C |
| `0x7000b5bc6c` | slot 10 accessor of vtable `0x70021b18b0`: writes the pointer at +`0xfd0` and the pair from +`0x718` in... | I |
| `0x7000b5bc90` | deleting-destructor thunk of vtable `0x70021b1918`: one tail call to free | C |
| `0x7000b5bc94` | hash-bucket step of vtable `0x70021b1918`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b5bd20` | map-node lookup of vtable `0x70021b1918`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b5bd70` | getter of vtable `0x70021b1918` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b5bd78` | constant stub of vtable `0x70021b1918` slot 5: returns 1 | I |
| `0x7000b5bd80` | first half of the destructor for vtable `0x70021b1958`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b5bda4` | adjustor thunk of vtable `0x70021b1958`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b5bdc0` | deleting-destructor thunk of vtable `0x70021b1980`: one tail call to free; shortest body in the gro... | C |
| `0x7000b5bdc4` | `std::string` table slot 2 of vtable `0x70021b1980`: length check against +`0x18`, then strlen/memmove... | C |
| `0x7000b5c00c` | string table slot 3 of vtable `0x70021b1980`: converts/moves the string at +`0x18` with strlen, memmo... | C |
| `0x7000b5c16c` | getter of vtable `0x70021b1980` slot 4: returns the string head-word at +`0x18` | I |
| `0x7000b5c174` | constant stub of vtable `0x70021b1980` slot 5: returns 2 | I |
| `0x7000b5c17c` | slot 1 allocation hook of vtable `0x70021b19c0`: spills `x0` to `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b5c1a0` | adjustor thunk of vtable `0x70021b19c0`: this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then dispatch throug... | I |
| `0x7000b5c1bc` | allocates a `0x20`-byte object, installs table+`0x9c0` as its vtable, and copies the +0x8 word and +0... | I |
| `0x7000b5c200` | equality comparator of vtable `0x70021b19c0`: compares the +0x8 word and the +`0x10` pair of two objects | I |
| `0x7000b5c240` | atoi setter rejecting an empty string | I |
| `0x7000b5c284` | reads CHAL_DATA challenge[%d].id and challenge[%d].name into the current-challenge slot; bails wh... | C |
| `0x7000b5c314` | loads the selected challenge mission_id and theme_id and stores the 1/1 default pair at +`0xa0` | C |
| `0x7000b5c3f0` | expands each challenge mission item and type_id into REWARD_CARD_%d_%d reward names under CHAL_DATA | C |
| `0x7000b5c5bc` | GAMES_FOCUSED handler: atoi's the value argument and stores the SEASON_FOCUSED game count | C |
| `0x7000b5c6d8` | indexes int array at +`0xa8` by counter +`0xa0` | I |
| `0x7000b5c720` | copies string via strlen/memmove and parses int with atoi | I |
| `0x7000b5c850` | compares each challenge[%d].seconds_played against the "Under a min" threshold and updates the ti... | C |
| `0x7000b5caf8` | setter: reads squad_type via `f_7000a14360` and stores the mini_run_id from +`0xfac` into the mode ob... | C |
| `0x7000b5cb48` | mini_run_id setter variant holding two trap sites: same squad_type read via `f_7000a14360` and the... | C |
| `0x7000b5cba0` | wrapper: tail-calls `f_7000b5cbb0`, the panel builder annotated with CUR_CHALLENGE | I |
| `0x7000b5cbb0` | fills the current-challenge panel at +`0xf88` with REWARD_CARD/CUR_CHALLENGE/GAME_LENGTH/SEASON_LEN... | C |
| `0x7000b5cdc8` | constructor: sets vtable +`0xe98`, clears +`0x98`/+`0xb0`, stores +`0xc8` | I |
| `0x7000b5ce68` | destructor: releases members +`0xc0` and global+`0x958` | I |
| `0x7000b5cee4` | deleting destructor: calls `f_7000b5ce68` then frees | I |
| `0x7000b5cf08` | dd_MiniSeasonChallenges slot 6 reset: calls `f_70007df4cc`, zeroes the +`0x98` counter and stores the... | C |
| `0x7000b5cf34` | slot 7 team selection: builds the DD_TEAM_INFO entry for the chosen team (Boston/Red Sox strings)... | C |
| `0x7000b5cfec` | slot 8 row builder: snprintf's REWARD_CARD_%d_%d per row and registers the label with `f_7000df108`... | C |
| `0x7000b5d124` | class-name getter: returns `x0`+`0x9fb`, the `"dd_MiniSeasonChallenges"` string | C |
| `0x7000b5d130` | slot 10 accessor of vtable `0x70021b1ae8`: writes the pointer at +`0xea8` and the pair from +`0x718` in... | I |
| `0x7000b5d154` | deleting-destructor thunk of vtable `0x70021b1b50`: one tail call to free | C |
| `0x7000b5d158` | hash-bucket step of vtable `0x70021b1b50`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b5d1e4` | map-node lookup of vtable `0x70021b1b50`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b5d234` | getter of vtable `0x70021b1b50` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b5d23c` | constant stub of vtable `0x70021b1b50` slot 5: returns 1 | I |
| `0x7000b5d244` | first half of the destructor for vtable `0x70021b1b90`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b5d268` | adjustor thunk of vtable `0x70021b1b90`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b5d284` | deleting-destructor thunk of vtable `0x70021b1bb8`: one tail call to free | C |
| `0x7000b5d288` | `std::string` table slot 2 of vtable `0x70021b1bb8`: length check against +`0x18`, then strlen/memmove... | C |
| `0x7000b5d4d0` | string table slot 3 of vtable `0x70021b1bb8`: converts/moves the string at +`0x18` with strlen, memmo... | C |
| `0x7000b5d630` | getter of vtable `0x70021b1bb8` slot 4: returns the string head-word at +`0x18` | I |
| `0x7000b5d638` | constant stub of vtable `0x70021b1bb8` slot 5: returns 2 | I |
| `0x7000b5d640` | slot 1 allocation hook of vtable `0x70021b1bf8`: spills `x0` to `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b5d664` | adjustor thunk of vtable `0x70021b1bf8`: this = *(`x0`+0x8) + (*(`x0`+`0x18`) >> 1), then dispatch throug... | I |
| `0x7000b5d680` | allocates a `0x20`-byte object, installs table+`0xbf8` as its vtable, and copies the +0x8 word and +0... | I |
| `0x7000b5d6c4` | equality comparator of vtable `0x70021b1bf8`: compares the +0x8 word and the +`0x10` pair of two objects | I |
| `0x7000b5d704` | tests whether int +`0x105c` is positive | I |
| `0x7000b5d754` | builds the `"%s%d"` row key with snprintf and stores it through the DATA_C setter `f_7000a64520` | C |
| `0x7000b5d7e8` | returns low byte from `f_70008d6e1c` on the singleton | I |
| `0x7000b5d80c` | atoi setter then DiamondDynasty lookup via `f_70009062fc` | C |
| `0x7000b5d888` | mini_run_id setter variant with two trap sites: squad_type read via `f_7000a14360`, then the +`0xfac`... | C |
| `0x7000b5d8e0` | wrapper: tail-calls `f_7000b5d8f0`, the panel builder annotated with USER_HOME_ON_DAY | I |
| `0x7000b5d8f0` | fills the selected-game panel at +`0x198` with SELECTED_GAME/USER_HOME_ON_DAY/OPP_SQUAD/OPP_RECORD/... | C |
| `0x7000b5db64` | constructor: sets vtable +`0xc98`, clears +`0xb8` and +`0x98` | I |
| `0x7000b5dba0` | destructor: releases +`0xa8` when flagged, tail `f_70007e10f0` | I |
| `0x7000b5dbfc` | deleting destructor: calls `f_7000b5dba0` then frees | I |
| `0x7000b5dc20` | dd_MiniSeasonGameDetails slot 6: reads mini_season.theme_id and the series[0].game[%d] home/away... | C |
| `0x7000b5e37c` | dd_MiniSeasonGameDetails slot 7 stub: only tail-calls `f_70007df4d0` | I |
| `0x7000b5e380` | slot 8 loader: builds LINECARD%d rows from the series game home/away teams and mini_season.theme_id | C |
| `0x7000b5e8ec` | class-name getter: returns `x0`+`0x98e`, the `"dd_MiniSeasonGameDetails"` string | C |
| `0x7000b5e8f8` | slot 10 accessor of vtable `0x70021b1ca8`: writes the pointer at +`0xf00` and the pair from +`0x718` in... | I |
| `0x7000b5e91c` | deleting-destructor thunk of vtable `0x70021b1d10`: one tail call to free | C |
| `0x7000b5e920` | hash-bucket step of vtable `0x70021b1d10`: key compare at +`0x18` against `x3`, then tail-call `f_700089`... | I |
| `0x7000b5e9ac` | map-node lookup of vtable `0x70021b1d10`: skips null/mismatched nodes, loads `x1`+`0xc0` and tail-dispa... | I |
| `0x7000b5e9fc` | getter of vtable `0x70021b1d10` slot 4: returns the node pointer at +`0x18` | I |
| `0x7000b5ea04` | constant stub of vtable `0x70021b1d10` slot 5: returns 1 | I |
| `0x7000b5ea0c` | first half of the destructor for vtable `0x70021b1d50`: calls `f_700088feb8`, then tail-calls f_70008... | I |
| `0x7000b5ea30` | adjustor thunk of vtable `0x70021b1d50`: this = *(`x0`+`0x10`) + (*(`x0`+`0x20`) >> 1), then dispatch throu... | I |
| `0x7000b5ea4c` | deleting-destructor thunk of vtable `0x70021b1d78`: one tail call to free | C |
| `0x7000b5ea50` | `std::vector<std::string>` copy-insert at slot 2: bounds-checks `x3` against the count at +`0x18`, then... | C |
| `0x7000b5ec98` | slot 3 insert form of the same string vector: tests `x3` against the +`0x18` count, calls `f_70008dc78`... | I |
| `0x7000b5edf8` | vtable `0x70021b1d78` slot 4 getter: returns the pointer held at +`0x18` | I |
| `0x7000b5ee00` | vtable `0x70021b1d78` slot 5: returns the constant discriminator 2 | I |
| `0x7000b5ee08` | vtable `0x70021b1db8` slot 1: hands this to `f_7001541118` (the sized deallocation import) | I |
| `0x7000b5ee2c` | adjustor thunk: adds the +`0x18` half-offset to the pointer at +0x8 and tail-dispatches through the... | I |
| `0x7000b5ee48` | clones the object into a new `0x20`-byte block: operator new, vtable pointer from +`0xda8`+`0x10`, copi... | I |
| `0x7000b5ee8c` | virtual equality: compares the +0x8 pointers and the +`0x10` pointer pair of both objects, returns... | I |
| `0x7000b5eecc` | returns 0; 20-byte entry with only constant return shown | H |
| `0x7000b5eee0` | builds the awards stats view: reads the int at +`0xfac` and emits the `"avg_leader"` rows with AVG_CA... | C |
| `0x7000b5f960` | one-line wrapper that tail-jumps into the AWARD_WINNER_LEADER_LOGO widget setup at `0x7000b5f970` | C |
| `0x7000b5f970` | slot 373: writes 2.0/32.0 doubles onto the +`0x368` award panel, then binds the AWARD_STAT_* and AW... | C |
| `0x7000b5fbb0` | constructor: sets vtable from global+`0xe10` | I |
| `0x7000b5fbe0` | destructor base of the dd_MiniSeasonAwards widget: tail-calls the shared widget teardown `f_70007e`... | C |
| `0x7000b5fbe4` | deleting destructor: calls `f_7000b5fbe0` then frees | I |
| `0x7000b5fc08` | slot 6: runs base `f_70007df4cc`, fetches the manager with `f_70008e0510` and sets the returned objec... | I |
| `0x7000b5fc28` | slot 7 of the awards widget: tail-calls `f_70007df4d0` and does nothing else | I |
| `0x7000b5fc2c` | slot 8: takes the int at `x1`+0x0 and composes the awards.stats.%s[%d].team_idx and awards.%s[%d].t... | C |
| `0x7000b60058` | builds awards.stats key with snprintf from table +`0x9bc` | I |
| `0x7000b6008c` | builds awards.stats key with snprintf from table +`0x9d4` | I |
| `0x7000b600c0` | builds awards.stats key with snprintf from table +`0x9ec` | I |
| `0x7000b600f4` | builds awards.stats key with snprintf from table +`0xa04` | I |
| `0x7000b60128` | type-name accessor: returns `x0 + 0xc7c`, the address of the `"dd_MiniSeasonAwards"` literal | C |
| `0x7000b60134` | slot 10: fills the `0x20`-byte pair at `x8` with a pointer into the +`0x718` object and LD64[LD64[`x9`+0x... | I |
| `0x7000b60158` | slot 1 of 6: frees this through free | C |
| `0x7000b6015c` | slot 2 of 6: bounds-checks `x3` against the count at +`0x18`, then tail-calls `f_700089b3c0` with the a... | I |
| `0x7000b601e8` | slot 3: if `x1` and its +`0xc0` field are non-null and the +`0x18` bound holds, tail-dispatches through `x1` | I |
| `0x7000b60238` | slot 4 of vtable `0x70021b1e88`: getter for the pointer at +`0x18` | I |
| `0x7000b60240` | slot 5 of vtable `0x70021b1e88`: constant discriminator 1 | I |
| `0x7000b60248` | slot 1 of 3: calls `f_700088feb8`, restores `x19`, then tail-calls `f_70008b8530` | I |
| `0x7000b6026c` | adjustor thunk for the +`0x10` base: shifts by `LD64[x0+0x20]`>>1 and tail-dispatches when the tag bi... | I |
| `0x7000b60288` | slot 1 of vtable `0x70021b1ef0`: frees this through free | C |
| `0x7000b6028c` | second string-vector copy-insert (slot 2): +`0x18` size check then element relocation via strlen/me... | C |
| `0x7000b604d4` | slot 3 growth path of that vector: size test, call `f_70008dc780`, 18-byte element step | I |
| `0x7000b60634` | slot 4 getter of vtable `0x70021b1ef0`: returns `LD64[x0+0x18]` | I |
| `0x7000b6063c` | slot 5 of vtable `0x70021b1ef0`: constant discriminator 2 | I |
| `0x7000b60644` | slot 1 of 5: releases the object by calling `f_7001541118` with this | I |
| `0x7000b60668` | adjustor thunk at +0x8: adds the +`0x18` half-offset, tail-dispatches when the tag bit is set | I |
| `0x7000b60684` | clone into a new `0x20`-byte object: operator new, vtable from +`0xf20`+`0x10`, copies +0x8 and +`0x10` | I |
| `0x7000b606c8` | equality test for vtable `0x70021b1f30` slot 4: +0x8 pointer plus the +`0x10` pair, returns 0 or 1 | I |
| `0x7000b60708` | state 3 at +`0xc00` gate, CoOpLobby lookup then `f_7000b733b0` | I |
| `0x7000b60758` | state 3 at +`0xc00` gate, CoOpLobby lookup then `f_7000b73558` | I |
| `0x7000b607a8` | state 3 at +`0xc00` gate, CoOpLobby lookup then `f_70000a7d10` | I |
| `0x7000b60818` | parses int arg, reads +`0xc00` object, calls `f_7000b742d0` | C |
| `0x7000b608e8` | resolves the "StadiumSelect" option via `f_700088e520` and reports the opponent starters, closers a... | C |
| `0x7000b6097c` | sets the ready byte at +`0xa4` to 1 and returns 0 | I |
| `0x7000b6098c` | clears the +`0xa4` flag, writes `x8` into the +`0xa0` dword and returns 0 | I |
| `0x7000b609a0` | wrapper that tail-jumps into the CAPTAIN_NAME panel builder at `0x7000b609b0` | C |
| `0x7000b609b0` | slot 374: lays out the captain panel at +`0x4f8` with 2.0/32.0 doubles and binds TIME_LEFT, CAPTAIN... | C |
| `0x7000b60be4` | "TimerDone" handler: zeroes an 8-byte vector, resolves the object at +`0xc00` and raises the event... | C |
| `0x7000b60ca0` | shared lookup of the "ArenaCoOpPitcherSelect" screen (2 callers): clears the handle, then f_70008... | C |
| `0x7000b60d30` | slot 8 of the ArenaCoOpPitcherSelect screen: starts the draw with `f_7000df0e34`(0,0), then f_7000d... | C |
| `0x7000b60ed0` | constructor: nested vtable, clears byte +`0xa4`, long init | I |
| `0x7000b60f0c` | reads the "DiamondDynasty" setting "PICKEDPITCHER" through `f_70007df6f8`/`f_70007dbf20` and follows... | C |
| `0x7000b60fdc` | slot 6 selection handler: clears +`0xa4`/+`0xa0` and maps the entry read through +`0x678` onto PITCHER1... | C |
| `0x7000b610f4` | matches id `0x156` then +`0xc00` state 3, calls `f_700119c9e0` | I |
| `0x7000b61120` | slot 7: after base `f_70007df4d0`, calls `f_70005e69d0` only when the +`0xc00` object's +0x4 field equa... | I |
| `0x7000b61184` | pick-done callback: raises "PickDone" and shows FocusCard1/2/3 according to the `0xff`-masked index... | C |
| `0x7000b61254` | destructor: releases members then frees this | C |
| `0x7000b61278` | type-name accessor: returns `x0 + 0xe63`, where the "ArenaCoOpPitcherSelect" literal sits | C |
| `0x7000b61284` | slot 10: writes the pair {`LD64[x10+0x718]`+`0x10`, `LD64[LD64[x9+0x358]`]} into `x8` | I |
| `0x7000b612a8` | slot 1 of vtable `0x70021b2088`: frees this with free | C |
| `0x7000b612ac` | slot 2 of vtable `0x70021b2088`: +`0x18` bounds test against `x3`, then tail `f_700089b3c0` on the +`0x10`... | I |
| `0x7000b61338` | slot 3: null and range guards (+`0xc0` field of `x1`, +`0x18` bound) then indirect tail dispatch throug... | I |
| `0x7000b61388` | slot 4 getter of vtable `0x70021b2088`: returns the +`0x18` pointer | I |
| `0x7000b61390` | slot 5 of vtable `0x70021b2088`: returns the tag constant 1 | I |
| `0x7000b61398` | slot 1 of 3: calls `f_700088feb8`, restores `x19`, then tail-calls `f_70008b8530` | I |
| `0x7000b613bc` | adjustor thunk on the +`0x10` subobject: half-offset from +`0x20`, indirect tail dispatch | I |
| `0x7000b613d8` | slot 1 of vtable `0x70021b20f0`: tail-call to free | C |
| `0x7000b613dc` | slot 2 of vtable `0x70021b20f0`: range check then tail `f_700089ae80` with the +`0xc0` pointer of `x1` | I |
| `0x7000b61444` | slot 3: indexes the array at +`0x10` with a 16-byte stride by `x3` and calls `f_700089b160` with the +0... | I |
| `0x7000b61494` | slot 4 getter of vtable `0x70021b20f0`: returns `LD64[x0+0x18]` | I |
| `0x7000b6149c` | slot 5 of vtable `0x70021b20f0`: returns the constant 3 | I |
| `0x7000b614a4` | slot 1 of a 4-slot vtable: plain tail-call to `f_70008b8530` | I |
| `0x7000b614a8` | adjustor thunk passing `x1`: adds `LD64[x0+0x18]`>>1 to the +0x8 base and dispatches through the slot... | I |
| `0x7000b614c4` | equality for vtable `0x70021b2130` slot 3: +0x8 pointer and +`0x10` pair, returns 1 on a match | I |
| `0x7000b61504` | handles the `"ITEM_PICK"` event: reads `"PICK_SLOT"` through `f_70009dc920` and routes the pick through... | C |
| `0x7000b615a0` | page change for the captain cards: reads `"CAPT_CUR_PAGE"` via `f_70009dc920` and rebuilds the CAPTCA... | C |
| `0x7000b6165c` | returns 0 stub, no other work | I |
| `0x7000b61664` | CoOpLobby lookup, forwards found object to `f_7000b72488` | I |
| `0x7000b616a0` | CoOpLobby lookup, forwards object to `f_7000b723bc` | I |
| `0x7000b616d4` | returns 1 unless object exists and `f_7000939d28` flag set | I |
| `0x7000b61704` | reads bit 0 of `f_70009e0110` on object +`0xbd0` | I |
| `0x7000b61724` | guarded CoOpLobby path calling `f_7000b725c0` and `f_7000b7421c` | I |
| `0x7000b61804` | second variant of CoOpLobby guard calling `f_7000b725c0` | I |
| `0x7000b618e0` | CoOpLobby lookup, reads `f_7000b725c0` result byte +`0xac` | I |
| `0x7000b61934` | guarded call to `f_7000b70ec0`, returns its boolean | I |
| `0x7000b61978` | guarded CoOpLobby get, forwards object to `f_7000b7427c` | I |
| `0x7000b619b4` | writes dword +`0x2b8` then builds flag word, calls `f_700076cae0` | I |
| `0x7000b61a44` | when dword at +`0xc00` equals 3, calls `f_7000b733b0` | I |
| `0x7000b61a94` | same +`0xc00` state check for 3, calls `f_7000b73558` | I |
| `0x7000b61ae4` | state 3 at +`0xc00` gate, then long inline body | I |
| `0x7000b61b50` | wrapper that tail-jumps into the STADIUM_NAME panel builder at `0x7000b61b60` | C |
| `0x7000b61b60` | slot 375: fills the stadium-select panel at +`0x828` with STADIUM_NAME/CITY/TEX, SLOT_TYPE, IS_SELE... | C |
| `0x7000b61f00` | assembles the arena lineup request from the local and two remote card lists plus the pitcher slots | C |
| `0x7000b629c4` | refreshes the CAPTINFO panel from captain_id and squad_type, including is_pitcher and CAPT_CUR_PA... | C |
| `0x7000b62a84` | fills the CAPTCARD slot: reads item_mlb_player_id for the selected squad_type card | C |
| `0x7000b62b1c` | captain timer handler: on "TimerDoneCapt" tests the +`0xaf` byte and sets up the button hints via f... | C |
| `0x7000b62c34` | shared lookup of the "ArenaCoOpSquadPicks" screen (2 callers): clears the handle then `f_700088e52`... | C |
| `0x7000b62cc4` | slot 8 of the squad-picks screen: switches the "Ready!"/`"Waiting..."` state and labels the RP%d re... | C |
| `0x7000b63240` | initialises object: clears +`0x98` and +`0xac`, base +`0x328` | I |
| `0x7000b63278` | slot 6: stores the selection at +`0xa8`, calls `f_700076cae0`, then tail-calls the texture loader f_7... | I |
| `0x7000b632d0` | slot 7: runs base `f_70007df4d0` then tail-calls `f_70004a268c`; three unreachable trap sites in the... | I |
| `0x7000b632f0` | feeds one lineup entry: reads the "item" for the given position/role out of the DiamondDynasty data | C |
| `0x7000b634f0` | builds and runs the `"arena_coop.coop_picks"` service request through `f_70008dca00` | C |
| `0x7000b63588` | builds and runs the `"arena_captains.info_coop"` service request, allocating a `0x20`-byte payload | C |
| `0x7000b63640` | captain timer callback: stores `x2`&1 into +`0xac`+`x1` for slots 0..2 and re-renders the panel | C |
| `0x7000b6371c` | calls `f_7000aa56c0`, conditionally `f_7000899ae4` | I |
| `0x7000b63764` | destructor: releases members then frees this | C |
| `0x7000b63788` | type-name accessor: returns `x0 + 0x6b3`, the "ArenaCoOpSquadPicks" literal | C |
| `0x7000b63794` | slot 10: writes {`LD64[x10+0x718]`+`0x10`, `LD64[LD64[x9+0x3b0]`]} as a `0x20`-byte pair at `x8` | I |
| `0x7000b637b8` | slot 1 of vtable `0x70021b23a0`: frees this | C |
| `0x7000b637bc` | slot 2 of vtable `0x70021b23a0`: +`0x18` bound test then tail `f_700089b3c0` over the +`0x10` array | I |
| `0x7000b63848` | slot 3: null/range guards, then indirect tail dispatch through the object's own vtable in `x1` | I |
| `0x7000b63898` | slot 4 getter of vtable `0x70021b23a0`: returns the +`0x18` pointer | I |
| `0x7000b638a0` | slot 5 of vtable `0x70021b23a0`: constant tag 1 | I |
| `0x7000b638a8` | slot 1 of 3: `f_700088feb8` then tail `f_70008b8530` (release then teardown) | I |
| `0x7000b638cc` | adjustor thunk on the +`0x10` subobject with the tag offset at +`0x20` | I |
| `0x7000b638e8` | slot 1 of vtable `0x70021b2408`: frees this with free | C |
| `0x7000b638ec` | third string-vector copy-insert (slot 2 of vtable `0x70021b2408`): size check at +`0x18`, strlen/memm... | C |
| `0x7000b63b34` | slot 3 sibling: +`0x18` size test, call `f_70008dc780`, element move at an `0x18`-byte stride | I |
| `0x7000b63c94` | slot 4 getter of vtable `0x70021b2408`: returns `LD64[x0+0x18]` | I |
| `0x7000b63c9c` | slot 5 of vtable `0x70021b2408`: constant tag 2 | I |
| `0x7000b63ca4` | slot 1 of 5: deallocates the object by calling `f_7001541118` | I |
| `0x7000b63cc8` | adjustor thunk at +0x8 with the offset held in +`0x18` | I |
| `0x7000b63ce4` | clone: operator new `0x20`, vtable from +`0x438`+`0x10`, copies +0x8 and the +`0x10` pair | I |
| `0x7000b63d28` | equality for vtable `0x70021b2448` slot 4: +0x8 pointer and +`0x10` pair compare | I |
| `0x7000b63d68` | slot 1 of vtable `0x70021b2480`: tail-call to free | C |
| `0x7000b63d6c` | slot 2 of vtable `0x70021b2480`: +`0x18` range check then tail `f_700089ae80` with the +`0xc0` pointer | I |
| `0x7000b63dd4` | slot 3: 16-byte-stride index into +`0x10` and a call to `f_700089b160` with the +`0x3c8` field | I |
| `0x7000b63e24` | slot 4 getter of vtable `0x70021b2480`: returns `LD64[x0+0x18]` | I |
| `0x7000b63e2c` | slot 5 of vtable `0x70021b2480`: constant tag 3 | I |
| `0x7000b63e34` | slot 1 of a 4-slot vtable: bare tail-call to `f_70008b8530` | I |
| `0x7000b63e38` | adjustor thunk forwarding `x1`: half-offset from +`0x18`, tail dispatch through the slot in `x1` | I |
| `0x7000b63e54` | slot 3 equality test that also carries three unreachable trap sites | I |
| `0x7000b63ea0` | thin hop: tail-calls `f_7000b63eb0` and does nothing else | I |
| `0x7000b63eb0` | constructor stores float pair at +`0x64`, calls `f_7000df0950` | I |
| `0x7000b6406c` | reads the PXP_PICK_CURRENT selection and walks the "cards" array to grant the chosen P_PXP card | C |
| `0x7000b64158` | applies the PXP_FILTER (filter_position/filter_level) to the P_PXP card list and rebuilds dynamic... | C |
| `0x7000b644ec` | initialises object, zeroes +`0x98`, +`0xb8`, +`0xc8` | I |
| `0x7000b6452c` | sets vtable from +`0x418`, tests byte +`0xb8`, releases | I |
| `0x7000b645b0` | destructor: releases via `f_7000b6452c` then frees this | C |
| `0x7000b645d4` | slot 6 of dd_PXPModsInventory: toggles the SEARCH_FILTER bytes at +`0xa0` and rebuilds the filtered... | C |
| `0x7000b646b4` | slot 7: re-applies CC_FILTER with filter_position/filter_level looked up by name and refreshes th... | C |
| `0x7000b64868` | empty vtable slot 8 stub of dd_PXPModsInventory: 7 lines with no operations at all | I |
| `0x7000b64870` | expands the "cards" array into one PXPCARD%d row per card for the PXP inventory screen | C |
| `0x7000b64940` | type-name accessor: returns `x0 + 0xb42` pointing at the `"dd_PXPModsInventory"` literal | C |
| `0x7000b6494c` | slot 10: returns the {+`0x718` payload pointer, `LD64[LD64[x9+0x420]`]} pair in the `x8` struct | I |
| `0x7000b64970` | slot 1 of vtable `0x70021b2588`: frees this through free | C |
| `0x7000b64974` | slot 2 of vtable `0x70021b2588`: +`0x18` bounds check, then `f_700089b3c0` on the +`0x10` array | I |
| `0x7000b64a00` | slot 3: null and +`0xc0` guards then indirect tail dispatch through `x1` | I |
| `0x7000b64a50` | slot 4 getter of vtable `0x70021b2588`: returns the pointer at +`0x18` | I |
| `0x7000b64a58` | slot 5 of vtable `0x70021b2588`: constant tag 1 | I |
| `0x7000b64a60` | slot 1 of 3: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000b64a84` | adjustor thunk on the +`0x10` subobject using the tag at +`0x20` | I |
| `0x7000b64aa0` | slot 1 of vtable `0x70021b25f0`: frees this | C |
| `0x7000b64aa4` | fourth string-vector copy-insert: +`0x18` size check and strlen/memmove element relocation (slot 2) | C |
| `0x7000b64cec` | slot 3 insert variant of that vector: size test, call `f_70008dc780`, `0x18`-byte element step | I |
| `0x7000b64e4c` | slot 4 getter of vtable `0x70021b25f0`: returns `LD64[x0+0x18]` | I |
| `0x7000b64e54` | slot 5 of vtable `0x70021b25f0`: constant tag 2 | I |
| `0x7000b64e5c` | slot 1 of 5: releases the object via `f_7001541118` | I |
| `0x7000b64e80` | adjustor thunk at +0x8 with the offset stored at +`0x18` | I |
| `0x7000b64e9c` | clone: operator new `0x20`, vtable from +`0x620`+`0x10`, copies +0x8 and the +`0x10` pair | I |
| `0x7000b64ee0` | equality for vtable `0x70021b2630` slot 4: compares +0x8 and the +`0x10` pair, returns a bool | I |
| `0x7000b64f20` | returns 0 stub | I |
| `0x7000b64f28` | sets flag +`0x98`=1 then CoOpLobby work via `f_7000b70ef4` | I |
| `0x7000b64fb0` | clears +`0x98`, compares +`0xc0` with 4, calls `f_7000b73c10` | I |
| `0x7000b65008` | parses int argument then calls `f_7000a5aa60` | C |
| `0x7000b65110` | parses int argument then calls `f_7000a5aa30` | C |
| `0x7000b65210` | wrapper that tail-jumps into the DEF_ROTATION_STATE panel builder at `0x7000b65220` | C |
| `0x7000b65220` | slot 377: fills the rotation panel at +`0xb28` with DEF_ROTATION_STATE, DEF_ROTATION, OFF_ROTATION_... | C |
| `0x7000b65470` | fills the challenge-goal table at +`0x90` from the Homerun Or Inning / Plate Appearance / Strike Ou... | C |
| `0x7000b6567c` | slot 6 of Co_Op_FindOpponents: clears the +`0x98` flag and rebuilds the list when the index is 1 or... | C |
| `0x7000b656cc` | slot 7 of the find-opponents screen: bare tail-call to `f_70007df4d0` | I |
| `0x7000b656d0` | slot 8: draws the Fielding & Batting Order screen with FIELDING -/BATTING - rows over the two rot... | C |
| `0x7000b65c0c` | shared lookup (4 callers) of the `"Co_Op_FindOpponents"` screen: clears the handle then `f_700088e52`... | C |
| `0x7000b65c9c` | large handler calling `f_7000b70928` and `f_7000b70ef4` | I |
| `0x7000b65e5c` | destructor: releases members then frees this | C |
| `0x7000b65e80` | type-name accessor: returns `x0 + 0x84f`, the `"Co_Op_FindOpponents"` literal | C |
| `0x7000b65e8c` | slot 10: writes {`LD64[x10+0x718]`+`0x10`, `LD64[LD64[x9+0x480]`]} into the `x8` pair struct | I |
| `0x7000b65eb0` | slot 1 of vtable `0x70021b2748`: frees this with free | C |
| `0x7000b65eb4` | slot 2 of vtable `0x70021b2748`: +`0x18` bound test then tail `f_700089b3c0` | I |
| `0x7000b65f40` | slot 3: null, +`0xc0` and range guards, then indirect tail dispatch through `x1` | I |
| `0x7000b65f90` | slot 4 getter of vtable `0x70021b2748`: returns `LD64[x0+0x18]` | I |
| `0x7000b65f98` | slot 5 of vtable `0x70021b2748`: constant tag 1 | I |
| `0x7000b65fa0` | slot 1 of 3: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b65fc4` | adjustor thunk for the +`0x10` base with the tag at +`0x20` | I |
| `0x7000b65fe0` | wrapper that tail-jumps into the NUM_CAN_COLLECT panel builder at `0x7000b65ff0` | C |
| `0x7000b65ff0` | slot 378: writes CARD_TOTAL/CARD_INDEX/NUM_CAN_COLLECT/REWARD_ITEM into the reward panel at +`0x4b0` | C |
| `0x7000b66100` | requests a collection page: sends collection_id, page and per_page and stores DATA_C / DATA_C_CUR... | C |
| `0x7000b662d0` | walks the collection "items" array and marks each "available" entry while copying the collection_... | C |
| `0x7000b664c0` | collects item_ids for the current page and runs the "ADVANCE" action on DATA_C_CURRENT | C |
| `0x7000b6684c` | builds the owned_can_collect filter for the marketplace PLAYER_LIST and keeps the collection_id key | C |
| `0x7000b66910` | posts a marketplace order for listing_ids, walking the items and honouring is_instant, then store... | C |
| `0x7000b66d40` | selects the DATA_C_CURRENT entry: maps the chosen row to its "item" in the DATA_C items array | C |
| `0x7000b66e1c` | copies dword +`0x98` into `f_70008dc780` object +`0x1d8` | I |
| `0x7000b66e48` | reads DATA_C.total_pages with atoi and stores the page count through the pointer at `x3` | C |
| `0x7000b66f98` | guarded forward of first argument to `f_7000b676b0` | I |
| `0x7000b66fbc` | copies pointer +`0xb8` to +`0xc0` | I |
| `0x7000b66fcc` | constructor: vtable from +`0x4a8`, clears +`0xa8` | I |
| `0x7000b67018` | sets vtable from +`0x4a8`, releases pointer +`0xb8` | I |
| `0x7000b67070` | destructor: releases via `f_7000b67018` then frees this | C |
| `0x7000b670a0` | slot 6 of Collections_Details: applies the SET_FILTERS card/filter pair taken from the response | C |
| `0x7000b67384` | slot 7 update: tests sign bit, calls `f_70007df4d0` | I |
| `0x7000b673b8` | slot 8: fills the DATA_C_REWARD_ITEM%d reward rows and the `"no_card"` placeholder of Collections_D... | C |
| `0x7000b675b0` | per-reward helper: reads the DATA_C_REWARD_ITEM%d entry and builds its item row | C |
| `0x7000b676b0` | handles the MARKETPLACE ORDER_RESULT: strcmp against "purchased"/`"not_purchased"` and updates the... | C |
| `0x7000b6795c` | type-name accessor: returns `x0 + 0x549`, the `"Collections_Details"` literal | C |
| `0x7000b67968` | slot 10: writes {+`0x718` payload pointer, `LD64[LD64[x9+0x4b8]`]} into the pair struct at `x8` | I |
| `0x7000b6798c` | slot 1 of vtable `0x70021b2908`: frees this through free | C |
| `0x7000b67990` | fifth copy-insert of the string vector (slot 2): +`0x18` size gate then strlen/memmove relocation | C |
| `0x7000b67bd8` | slot 3 fill path of the same vector: size test, call `f_70008dc780`, `0x18`-byte element stride | I |
| `0x7000b67d38` | slot 4 getter of vtable `0x70021b2908`: returns `LD64[x0+0x18]` | I |
| `0x7000b67d40` | slot 5 of vtable `0x70021b2908`: constant tag 2 | I |
| `0x7000b67d48` | slot 1 of 5: hands this to `f_7001541118` for deallocation | I |
| `0x7000b67d6c` | adjustor thunk on the +0x8 base using the half-offset at +`0x18` | I |
| `0x7000b67d88` | clone: operator new `0x20`, vtable from +`0x938`+`0x10`, copies +0x8 and +`0x10` | I |
| `0x7000b67dcc` | equality for vtable `0x70021b2948` slot 4: +0x8 pointer plus +`0x10` pair compare | I |
| `0x7000b67e0c` | slot 1 of vtable `0x70021b2980`: tail-call to free | C |
| `0x7000b67e10` | slot 2 of vtable `0x70021b2980`: +`0x18` range check then `f_700089b3c0` over the +`0x10` array | I |
| `0x7000b67e9c` | slot 3: null, +`0xc0` and range guards, then indirect tail dispatch through `x1` | I |
| `0x7000b67eec` | slot 4 getter of vtable `0x70021b2980`: returns the +`0x18` pointer | I |
| `0x7000b67ef4` | slot 5 of vtable `0x70021b2980`: constant tag 1 | I |
| `0x7000b67efc` | slot 1 of 3: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000b67f20` | adjustor thunk for the +`0x10` subobject using the tag at +`0x20` | I |
| `0x7000b67f3c` | slot 1 of the container vtable `0x70021b29e8`: frees this with free | C |
| `0x7000b67f40` | container slot 2: operator new after size compare | I |
| `0x7000b67fd4` | slot 3 of that container: null/+`0xc0`/range guards, calls `f_700089bee0` and indirect-dispatches thr... | I |
| `0x7000b68024` | slot 4 getter of vtable `0x70021b29e8`: returns `LD64[x0+0x18]` | I |
| `0x7000b6802c` | slot 5 of vtable `0x70021b29e8`: returns the tag constant 6 | I |
| `0x7000b68034` | slot 1 of vtable `0x70021b2a28`: tail-call to free | C |
| `0x7000b68038` | adjustor thunk that forwards the slot in `x7`; three unreachable trap sites | I |
| `0x7000b68060` | wrapper that tail-jumps into the COLLECTED_CARD panel builder at `0x7000b68070` | C |
| `0x7000b68070` | slot 379: sets the +`0x16` flag and binds COLLECTED_CARD/REWARD_CARD on the reward panel at +`0x528` | C |
| `0x7000b68160` | handles the ENTER_EVENT collection request: reads collection_id/collection_type and dispatches in... | C |
| `0x7000b68388` | constructor: vtable from +`0xa58`, clears byte +`0xb8` | I |
| `0x7000b683bc` | destructor base of Collections_LiveSeries_Celebrations: tail-calls `f_7000c11414` | C |
| `0x7000b683c0` | destructor: releases via `f_7000b683bc` then frees this | C |
| `0x7000b683e4` | slot 6 of the celebrations widget: bare tail-call to `f_70007df4cc` | I |
| `0x7000b683e8` | slot 7 of the celebrations widget: bare tail-call to `f_70007df4d0` | I |
| `0x7000b683ec` | slot 8: fills the CARD%d and REWARD_CARD%d rows of the celebrations panel at +`0x528` | C |
| `0x7000b684e8` | reads GLOBAL_CELEBRATION team_id/division_id/league_id and stores the celebration filter | C |
| `0x7000b685f4` | type-name accessor: returns `x0 + 0xb65`, the `"Collections_LiveSeries_Celebrations"` literal | C |
| `0x7000b68600` | slot 10: writes {`LD64[x10+0x718]`+`0x10`, `LD64[LD64[x9+0x530]`]} into the `0x20`-byte struct at `x8` | I |
| `0x7000b68624` | slot 1 of vtable `0x70021b2ad0`: frees this through free | C |
| `0x7000b68628` | sixth string-vector copy-insert (slot 2): +`0x18` size check then strlen/memmove relocation | C |
| `0x7000b68870` | slot 3 insert variant: size test against the +`0x18` count, call `f_70008dc780`, `0x18`-byte element step | I |
| `0x7000b689d0` | slot 4 getter of vtable `0x70021b2ad0`: returns `LD64[x0+0x18]` | I |
| `0x7000b689d8` | slot 5 of vtable `0x70021b2ad0`: constant tag 2 | I |
| `0x7000b689e0` | slot 1 of 5: deallocates this via `f_7001541118` | I |
| `0x7000b68a04` | adjustor thunk on the +0x8 base with the offset at +`0x18` | I |
| `0x7000b68a20` | clone: operator new `0x20`, vtable from +`0xb00`+`0x10`, copies +0x8 and the +`0x10` pair | I |
| `0x7000b68a64` | equality operator: compares the +0x8 field and the +`0x10` pair of two objects, returning 1 only wh... | I |
| `0x7000b68aa4` | freeing vtable slot 1 for vtable `0x70021b2b48`: tail-calls free on `x0` | C |
| `0x7000b68aa8` | container slot 2 for vtable `0x70021b2b48`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b68b34` | container slot 3: returns early unless `x1` and its +`0xc0` pointer are non-null, then dispatches thr... | I |
| `0x7000b68b84` | getter returning the +`0x18` pointer of the string-table object | I |
| `0x7000b68b8c` | constant getter: returns the type tag 1 | I |
| `0x7000b68b94` | vtable slot 1 helper: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b68bb8` | virtual thunk: shifts the this pointer by the +`0x10`/+`0x20` pair and jumps through `x4` in the vtable | I |
| `0x7000b68bd4` | freeing vtable slot 1 for vtable `0x70021b2bb0`: tail-calls free on `x0` | C |
| `0x7000b68bd8` | container slot 2 with operator new, 503 op body | I |
| `0x7000b68c6c` | container slot 3 for vtable `0x70021b2bb0`: `x1` and +`0xc0` null checks, then virtual dispatch (f_7000... | I |
| `0x7000b68cbc` | getter returning the +`0x18` pointer of the vtable `0x70021b2bb0` object | I |
| `0x7000b68cc4` | constant getter: returns 6 | I |
| `0x7000b68ccc` | freeing vtable slot 1 for vtable `0x70021b2bf0`: tail-calls free on `x0` | C |
| `0x7000b68cd0` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x7` in the vtable | I |
| `0x7000b68cf0` | thin wrapper forwarding to `f_7000b68d00`, the function that uses `"AVAILABLE_CARD"` | C |
| `0x7000b68d00` | UI data slot 380: writes the `"AVAILABLE_CARD"`/`"LOCKED_CARD"` labels and the value 1 into the objec... | C |
| `0x7000b68df0` | request handler that fills "collection_id"/"division_id" and lists the "available" entries of "C_... | C |
| `0x7000b68ff0` | request handler reading `"item_id"` plus the item's +`0xa8` byte and +`0xb8` pointer before the lookup... | C |
| `0x7000b690c0` | builds the multi-collection answer: collects "collection_ids" and "item_ids" into the "C_ITEMS" "... | C |
| `0x7000b695f4` | divides word +`0x106` by byte +`0x11b`, stores +`0xa0` | I |
| `0x7000b69614` | copies argument string to +`0xa8` using strlen result | C |
| `0x7000b69658` | constructor: vtable +`0x598`, sets +`0xa0` = `0xffff` | I |
| `0x7000b6969c` | releases byte +`0xa8`, then calls `f_70007e10f0` | I |
| `0x7000b696f8` | destructor: releases via `f_7000b6969c` then frees this | C |
| `0x7000b6971c` | slot 6: copies `LD32[x0+0x1d8]` into the object's +`0x98` int and +`0xa0` halfword | I |
| `0x7000b6977c` | slot 7 passthrough: tail-calls `f_70007df4d0` | I |
| `0x7000b69780` | slot 8: formats the `"C_AVAILABLE%d"`/`"C_LOCKED%d"` label pair for the collection row | C |
| `0x7000b6987c` | returns the embedded `"Collections_LiveSeries"` name pointer at `x0`+`0x2cd` | C |
| `0x7000b69888` | slot 10: builds a name/value pair from the +`0x5a8` table and the +`0x718` constant into the out stru... | I |
| `0x7000b698ac` | freeing vtable slot 1 for vtable `0x70021b2cf8`: tail-calls free on `x0` | C |
| `0x7000b698b0` | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | C |
| `0x7000b69af8` | string table slot 3 of 6: length-checked string assign using strlen/memmove, called by `0x7000b698b0` | C |
| `0x7000b69c58` | getter returning the +`0x18` pointer of the `0x70021b2cf8` string table object | I |
| `0x7000b69c60` | constant getter: returns 2 | I |
| `0x7000b69c68` | vtable slot 1 of 5: calls `f_7001541118` on `x0` and returns | I |
| `0x7000b69c8c` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x4` | I |
| `0x7000b69ca8` | slot 3 of 5: allocates a `0x20`-byte object via `f_7001541064` and points it at the +`0xd28` name entry | I |
| `0x7000b69cec` | comparison operator for the iterator: matches the +0x8 field and the +`0x10` pair of two objects | I |
| `0x7000b69d2c` | freeing vtable slot 1 for vtable `0x70021b2d70`: tail-calls free on `x0` | C |
| `0x7000b69d30` | container slot 2 for vtable `0x70021b2d70`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b69dbc` | container slot 3 for vtable `0x70021b2d70`: `x1`/+`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b69e0c` | getter returning the +`0x18` pointer of the vtable `0x70021b2d70` object | I |
| `0x7000b69e14` | constant getter: returns 1 for the `0x70021b2d70` table | I |
| `0x7000b69e1c` | vtable slot 1 of 3: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b69e40` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x4` | I |
| `0x7000b69e5c` | freeing vtable slot 1 for vtable `0x70021b2dd8`: tail-calls free on `x0` | C |
| `0x7000b69e60` | container slot 2: operator new then `f_70008a8948` | I |
| `0x7000b69ef4` | container slot 3 for vtable `0x70021b2dd8`: `x1` and +`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b69f44` | getter returning the +`0x18` pointer of the vtable `0x70021b2dd8` object | I |
| `0x7000b69f4c` | constant getter: returns 6 for the `0x70021b2dd8` table | I |
| `0x7000b69f54` | freeing vtable slot 1 for vtable `0x70021b2e18`: tail-calls free on `x0` | C |
| `0x7000b69f58` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x7`; holds 3 trap sites | I |
| `0x7000b69f80` | tail-call wrapper forwarding to `f_7000b69f90` | I |
| `0x7000b69f90` | registers callback with `f_7000df0950` using pointer +`0x618` | I |
| `0x7000b6a040` | builds a paged collection answer from `"collection_id"`, "page" and `"per_page"`, with `"CARD%d"` rewar... | C |
| `0x7000b6a2e0` | walks the "leagues"/"divisions"/"teams" tables for a `"C_LIVE"` request and hands each team to f_70... | C |
| `0x7000b6a374` | maps a division name (`"al_east"` to `"nl_west"`) to its table entry and builds the AL/NL split | C |
| `0x7000b6a654` | parses int argument, dispatches to `f_7000b6aba0` | C |
| `0x7000b6a6b0` | parses int argument, calls `f_7000b6acdc` reward item | C |
| `0x7000b6a70c` | parses int, sets +`0xb8` = `0x63`, long body | C |
| `0x7000b6a768` | allocates a `0x70`-byte "CELEBRATION" record and fills "team_id", "division_id", "league_id" and "i... | C |
| `0x7000b6a814` | builds an `"OPTION_CARD"` reward entry out of the `"C_LIVE"` item table | C |
| `0x7000b6a960` | constructor: vtable +`0xef0`, clears +`0xb8` and +`0xc8` | I |
| `0x7000b6a998` | slot 0 release step of the Collections_LiveSeries vtable: tail-calls `f_7000c11414` | I |
| `0x7000b6a99c` | destructor: releases via `f_7000b6a998` then frees this | C |
| `0x7000b6a9c0` | slot 6: tail-calls `f_70007df4cc` and returns its value | I |
| `0x7000b6a9c4` | slot 7: stores the new page index in +`0x1d8` when `x1` is non-negative (bit 31 clear) | I |
| `0x7000b6aa08` | slot 8: passes the entry loaded from `x1`+`0x618` and its index at `sp`+`0x1c` to `f_7000df0aa0` | I |
| `0x7000b6aa50` | builds a team's `"CARD%d"` reward item from `"team_id"`; called by the divisions walker | C |
| `0x7000b6aba0` | division-name strcmp chain (`"al_east"` to `"nl_west"`) that picks the constant, then tail-calls f_70... | C |
| `0x7000b6acdc` | looks up `"DATA_C_REWARD_ITEM"` for the `"CARD%d"` key via `f_70007dbf20` and strcmp's the name | C |
| `0x7000b6adcc` | returns the `"Collections_LiveSeries"` name pointer at `x0`+`0xf05` | C |
| `0x7000b6add8` | slot 10: builds a name/value pair from the +`0x620` table and the +`0x718` constant into `x8` | I |
| `0x7000b6adfc` | freeing vtable slot 1 for vtable `0x70021b2f68`: tail-calls free on `x0` | C |
| `0x7000b6ae00` | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | C |
| `0x7000b6b048` | string table slot 3 of 6 for vtable `0x70021b2f68`: length-checked assign with strlen/memmove | C |
| `0x7000b6b1a8` | getter returning the +`0x18` pointer of the `0x70021b2f68` string table object | I |
| `0x7000b6b1b0` | constant getter: returns 2 for the `0x70021b2f68` table | I |
| `0x7000b6b1b8` | vtable slot 1 of 5: calls `f_7001541118` on `x0` and returns | I |
| `0x7000b6b1dc` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x4` | I |
| `0x7000b6b1f8` | slot 3 of 5: allocates a `0x20`-byte object via `f_7001541064` and points it at the +`0xf98` name entry | I |
| `0x7000b6b23c` | comparison operator for the iterator: matches the +0x8 field and the +`0x10` pair of two objects | I |
| `0x7000b6b27c` | freeing vtable slot 1 for vtable `0x70021b2fe0`: tail-calls free on `x0` | C |
| `0x7000b6b280` | container slot 2 for vtable `0x70021b2fe0`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b6b30c` | container slot 3 for vtable `0x70021b2fe0`: `x1`/+`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b6b35c` | getter returning the +`0x18` pointer of the vtable `0x70021b2fe0` object | I |
| `0x7000b6b364` | constant getter: returns 1 for the `0x70021b2fe0` table | I |
| `0x7000b6b36c` | vtable slot 1 of 3: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b6b390` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x4` | I |
| `0x7000b6b3ac` | freeing vtable slot 1 for vtable `0x70021b3048`: tail-calls free on `x0` | C |
| `0x7000b6b3b0` | container slot 2: operator new, 264 op body | I |
| `0x7000b6b444` | container slot 3 for vtable `0x70021b3048`: `x1` and +`0xc0` null checks, then virtual dispatch | I |
| `0x7000b6b494` | getter returning the +`0x18` pointer of the vtable `0x70021b3048` object | I |
| `0x7000b6b49c` | constant getter: returns 6 for the `0x70021b3048` table | I |
| `0x7000b6b4a4` | freeing vtable slot 1 for vtable `0x70021b3088`: tail-calls free on `x0` | C |
| `0x7000b6b4a8` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x7`; holds 3 trap sites | I |
| `0x7000b6b4d0` | thin wrapper forwarding to `f_7000b6b4e0`, the slot that uses `"TOTAL_COLLECTED"` | C |
| `0x7000b6b4e0` | UI data slot 382: builds the `"TOTAL_COLLECTED"`, `"COLLECTION_CARD"` and `"REWARD_ITEM"` rows | C |
| `0x7000b6b5dc` | resolves the request's "collection_group_id" through `f_7000a14538` and walks the "DATA_CS"/"collec... | C |
| `0x7000b6b6c4` | reads the +`0x98` field as `"collection_group_id"` and passes it to `f_7000a14538` | C |
| `0x7000b6b6f4` | collects the `"item_ids"` of one `"DATA_C_CURRENT"` collection using the +`0x9c` index | C |
| `0x7000b6b7b8` | computes the page count as udiv32 of the +`0x106` count by the +`0x11b` page size for the `"DATA_CS"` list | C |
| `0x7000b6b8b0` | reads the `"SELECTED_CARD"` "value" from `"DATA_C_CURRENT"` and applies it to the selected item | C |
| `0x7000b6b9b0` | constructor: vtable +`0x118`, clears +`0x98` and +`0xa0` | I |
| `0x7000b6b9e8` | slot 0 release step of the Collections_Main vtable: tail-calls `f_70007e10f0` | I |
| `0x7000b6b9ec` | destructor: releases via `f_7000b6b9e8` then frees this | C |
| `0x7000b6ba10` | slot 6: stores `LD32[x0+0x1d8]` into the object's +`0x98` when `x1` is at least 1 | I |
| `0x7000b6ba54` | slot 7: advances the +`0x1d8` page index unless `x1` is -1 | I |
| `0x7000b6ba94` | slot 8: emits the `"DATA_C_REWARD_ITEM%d"` reward rows for `"DATA_C"`, using `"no_card"` when the list... | C |
| `0x7000b6bc60` | fills the `"FIRST_CARD_%d"` preview entries from the "items" list; 100 lines, 3 traps | C |
| `0x7000b6bdc0` | walks the "rewards" list formatting `"DATA_C_REWARD_ITEM%d"` keys for each reward item | C |
| `0x7000b6bec0` | returns the `"Collections_Main"` name pointer at `x0`+`0x2ef` | C |
| `0x7000b6becc` | slot 10: builds a name/value pair from the +`0x698` table and the +`0x718` constant into `x8` | I |
| `0x7000b6bef0` | freeing vtable slot 1 for vtable `0x70021b3190`: tail-calls free on `x0` | C |
| `0x7000b6bef4` | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | C |
| `0x7000b6c13c` | string table slot 3 of 6 for vtable `0x70021b3190`: length-checked assign with strlen/memmove | C |
| `0x7000b6c29c` | getter returning the +`0x18` pointer of the `0x70021b3190` string table object | I |
| `0x7000b6c2a4` | constant getter: returns 2 for the `0x70021b3190` table | I |
| `0x7000b6c2ac` | vtable slot 1 of 5: calls `f_7001541118` on `x0` and returns | I |
| `0x7000b6c2d0` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x4` | I |
| `0x7000b6c2ec` | slot 3 of 5: allocates a `0x20`-byte object via `f_7001541064` and points it at the +`0x1c0` name entry | I |
| `0x7000b6c330` | comparison operator for the iterator: matches the +0x8 field and the +`0x10` pair of two objects | I |
| `0x7000b6c370` | freeing vtable slot 1 for vtable `0x70021b3208`: tail-calls free on `x0` | C |
| `0x7000b6c374` | container slot 2 for vtable `0x70021b3208`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b6c400` | container slot 3 for vtable `0x70021b3208`: `x1`/+`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b6c450` | getter returning the +`0x18` pointer of the vtable `0x70021b3208` object | I |
| `0x7000b6c458` | constant getter: returns 1 for the `0x70021b3208` table | I |
| `0x7000b6c460` | vtable slot 1 of 3: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b6c484` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x4` | I |
| `0x7000b6c4a0` | freeing vtable slot 1 for vtable `0x70021b3270`: tail-calls free on `x0` | C |
| `0x7000b6c4a4` | container slot 2 with operator new, 806 op body | I |
| `0x7000b6c538` | container slot 3 for vtable `0x70021b3270`: `x1` and +`0xc0` null checks, then virtual dispatch | I |
| `0x7000b6c588` | getter returning the +`0x18` pointer of the vtable `0x70021b3270` object | I |
| `0x7000b6c590` | constant getter: returns 6 for the `0x70021b3270` table | I |
| `0x7000b6c598` | freeing vtable slot 1 for vtable `0x70021b32b0`: tail-calls free on `x0` | C |
| `0x7000b6c59c` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x7`; holds 2 trap sites | I |
| `0x7000b6c5c0` | thin wrapper forwarding to `f_7000b6c5d0`, the slot that writes "CARD" | C |
| `0x7000b6c5d0` | UI data slot 383: writes the "CARD" label and the descriptor constants at +`0x54` and +`0x64` of the... | C |
| `0x7000b6c7e0` | handles the "Unlock Card (Make Collectable)" request: sets `"is_collectable"` for the `"item_id"` via... | C |
| `0x7000b6c9a0` | request handler storing "is_preview", "sale", "items_sold" and "stubs_earned" for the given "item... | C |
| `0x7000b6cb84` | advances the `"DATA_C_CURRENT_GLOBAL"` entry for the `"collection_id"` using the `"item_ids"` list when... | C |
| `0x7000b6cc74` | stores `"ENTERED_FROM"`, "page" and `"skip_no_listing_error"` into `"DATA_C_CURRENT_GLOBAL"` and reads... | C |
| `0x7000b6cea0` | builds the "collection_detail" answer: strcmp-walks "CARD_OPTIONS" and fills "location" and "quan... | C |
| `0x7000b6d398` | reads the `"CARD_OPTIONS"` entry of the given "type" through `f_70007dbf20` | C |
| `0x7000b6d444` | compares the option text with "ALLDUPES" and stores the resulting byte at +`0xa0` | C |
| `0x7000b6d4c0` | probes `"DATA_C_CURRENT_GLOBAL"` in the request via `f_70007dbf20` and returns the found value | C |
| `0x7000b6d524` | parses int argument then long string handler | C |
| `0x7000b6d560` | getter returning the int field at +`0x98` | I |
| `0x7000b6d568` | builds the name/quantity list of `"DATA_C_CURRENT_GLOBAL"` entries, one group per `"category_name"` | C |
| `0x7000b6d8ac` | constructor: vtable +`0x700`, sets +`0x98` = -1 | I |
| `0x7000b6d8f0` | slot 0 release step of the ol_CardOptions vtable: tail-calls `f_70007e10f0` | I |
| `0x7000b6d8f4` | destructor: releases via `f_7000b6d8f0` then frees this | C |
| `0x7000b6d918` | slot 6: stores `LD32[x0+0x1d8]` into the object's +`0xb0` when `x1` is at least 1 | I |
| `0x7000b6d95c` | slot 7 passthrough for the ol_CardOptions table: tail-calls `f_70007df4d0` | I |
| `0x7000b6d960` | slot 8: looks up the `"DATA_C_CURRENT_GLOBAL"` entry at `x1`+`0x708` and formats it into the UI slot | C |
| `0x7000b6d9e4` | returns the `"ol_CardOptions"` name pointer at `x0`+`0xc62` | C |
| `0x7000b6d9f0` | slot 10: builds a name/value pair from the +`0x710` table and the +`0x718` constant into `x8` | I |
| `0x7000b6da14` | freeing vtable slot 1 for vtable `0x70021b3448`: tail-calls free on `x0` | C |
| `0x7000b6da18` | `std::string`-style table slot 2 of 6: assigns the string using strlen and memmove | C |
| `0x7000b6dc60` | string table slot 3 of 6 for vtable `0x70021b3448`: length-checked assign with strlen/memmove | C |
| `0x7000b6ddc0` | getter returning the +`0x18` pointer of the `0x70021b3448` string table object | I |
| `0x7000b6ddc8` | constant getter: returns 2 for the `0x70021b3448` table | I |
| `0x7000b6ddd0` | vtable slot 1 of 5: calls `f_7001541118` on `x0` and returns | I |
| `0x7000b6ddf4` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x4` | I |
| `0x7000b6de10` | slot 3 of 5: allocates a `0x20`-byte object via `f_7001541064` and points it at the +`0x478` name entry | I |
| `0x7000b6de54` | comparison operator for the iterator: matches the +0x8 field and the +`0x10` pair of two objects | I |
| `0x7000b6de94` | freeing vtable slot 1 for vtable `0x70021b34c0`: tail-calls free on `x0` | C |
| `0x7000b6de98` | container slot 2 for vtable `0x70021b34c0`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b6df24` | container slot 3 for vtable `0x70021b34c0`: `x1`/+`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b6df74` | getter returning the +`0x18` pointer of the vtable `0x70021b34c0` object | I |
| `0x7000b6df7c` | constant getter: returns 1 for the `0x70021b34c0` table | I |
| `0x7000b6df84` | vtable slot 1 of 3: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b6dfa8` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x4` | I |
| `0x7000b6dfc4` | freeing vtable slot 1 for vtable `0x70021b3528`: tail-calls free on `x0` | C |
| `0x7000b6dfc8` | container slot 2: operator new then virtual dispatch | I |
| `0x7000b6e05c` | container slot 3 for vtable `0x70021b3528`: `x1` and +`0xc0` null checks, then virtual dispatch | I |
| `0x7000b6e0ac` | getter returning the +`0x18` pointer of the vtable `0x70021b3528` object | I |
| `0x7000b6e0b4` | constant getter: returns 6 for the `0x70021b3528` table | I |
| `0x7000b6e0bc` | freeing vtable slot 1 for vtable `0x70021b3568`: tail-calls free on `x0` | C |
| `0x7000b6e0c0` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x7` in the vtable | I |
| `0x7000b6e0dc` | parses int, queries `f_70009b69f8`, returns absolute value | C |
| `0x7000b6e180` | parses int, returns byte +`0xae` of dword +`0xa4` | C |
| `0x7000b6e1e4` | getter returning the int field at +`0xa4` | I |
| `0x7000b6e1ec` | getter returning the byte field at +`0xae` | I |
| `0x7000b6e1f4` | returns dword +`0xcc` of `f_70008dc780` object | I |
| `0x7000b6e220` | scans +`0xb8` list for entry with type 4 | I |
| `0x7000b6e280` | compares two floats from `f_70008dc780` object, returns bool | I |
| `0x7000b6e3c0` | walks +`0xb8` list calling `f_70009b69f8` and `f_70009a6de4` | I |
| `0x7000b6e460` | walks +`0xb8` list after `f_70009b81d0` check | I |
| `0x7000b6e508` | returns `f_7000939d18` flag when `f_70009b81d0` object exists | I |
| `0x7000b6e528` | string buffer edit: strlen and memmove on +`0xb8` storage | C |
| `0x7000b6e690` | counts +`0xb8` entries, compares with dword +`0xa4` | I |
| `0x7000b6e71c` | reads dword +`0x34` of `f_7000473cb4` result | I |
| `0x7000b6e764` | returns whether state +`0x58` differs from 0xf | I |
| `0x7000b6e7b0` | parses int, forwards object to `f_7000939bac` | C |
| `0x7000b6e84c` | parses int, updates flags and calls `f_700092bc30` | C |
| `0x7000b6e9f8` | updates record at +`0xb8`, calls `f_70009b69f8` and `f_70009b81d0` | I |
| `0x7000b6ed2c` | party state change: reads +`0xebc`, logs ChangeState | C |
| `0x7000b6eea0` | returns 0 unless `f_7000939d18` flag set | I |
| `0x7000b6ef00` | returns 0 stub | I |
| `0x7000b6ef10` | reads state +`0x58`, then calls `f_70009b69f8` chain | I |
| `0x7000b6f01c` | resets fields +`0x98` to +`0xb1` and copies +`0xb8` | I |
| `0x7000b6f058` | parses int argument then short guarded store | C |
| `0x7000b6f094` | parses int, calls `f_70008dc780` and `f_7000b70efc` | C |
| `0x7000b6f120` | parses int argument, short guarded store | C |
| `0x7000b6f15c` | reads state +`0xa4` and +`0xb8`, calls `f_7000b72740` | I |
| `0x7000b6f1d4` | guarded `f_7000b72740` then `f_70009b81d0` state check | I |
| `0x7000b6f230` | long string rebuild using strlen and memmove | C |
| `0x7000b6f3e0` | thin wrapper forwarding to `f_7000b6f3f0`, the slot that uses `"PLATFORM_PROFILE_PROMPT"` | C |
| `0x7000b6f3f0` | UI data slot 384 for the online lobby: fills the "VOTE_TIMER_VAL", "ONLINEUSERNAME", "ADVANCE_BTN... | C |
| `0x7000b6f6e0` | lobby message update: rewrites the "TextBox: Messages" body and the "TeamReady" state | C |
| `0x7000b6fbd0` | CoOpLobby slot 8: fills the option rows (`"options[hitting_difficulty]"`) and shows "COMING SOON" w... | C |
| `0x7000b70090` | iterates +`0xb8` list calling `f_70009b69f8` | I |
| `0x7000b70130` | list addition after `f_70009b81d0` check | I |
| `0x7000b701d8` | constructor: base +`0x830`, clears +`0xa8` to +`0xb0` | I |
| `0x7000b70248` | vtable from +`0x7c0`, calls `f_70009b81d0` and `f_70015410b4` | I |
| `0x7000b7034c` | destructor: releases via `f_7000b70248` then frees this | C |
| `0x7000b70370` | slot 6 dispatch on arg 1, calls `f_70009b8158` | I |
| `0x7000b7061c` | CoOpLobby slot 7: closes the lobby through `f_7000b70760`(1) and releases the lobby UI objects | C |
| `0x7000b70760` | CoOpLobby close/teardown with a flag in `x0`: calls `f_700088e520` then `f_70007de56c` to release the l... | C |
| `0x7000b70898` | shared CoOpLobby helper with 114 callers: zeroes the out pointer, then looks the lobby up via f_7... | C |
| `0x7000b70928` | reads global at +`0x7e90` and calls `f_7000889c18` | I |
| `0x7000b70978` | returns 2 or 3 from state dword +`0xcc` | I |
| `0x7000b709b0` | returns state dword +`0xcc` of `f_70008dc780` object | I |
| `0x7000b709dc` | returns 6 or state dword +`0xcc` | I |
| `0x7000b70a20` | large handler calling `f_7000b70c1c` and list updates | I |
| `0x7000b70c04` | tests flag bytes +`0xb1` and +`0xb2`, clears fields | I |
| `0x7000b70c1c` | screen router: strcmp's the current screen name against "ol_RankedPlayNow", "StadiumSelect" and "... | C |
| `0x7000b70e54` | setter: stores byte `x1` at +`0x108` | I |
| `0x7000b70e5c` | reset helper: zeroes the +`0xa8`, +`0xac`, +`0x104` and +`0x108` fields of the object at `x0` | I |
| `0x7000b70e70` | increments counter +0x8 when `f_70009b69f8` succeeds | I |
| `0x7000b70ec0` | returns 1 unless `f_70008e0510` and +`0xc8` both zero | I |
| `0x7000b70ef4` | setter: stores `x1` at +`0x10c` | I |
| `0x7000b70efc` | builds string vector and calls `f_7000b74f50` | C |
| `0x7000b711b0` | calls `f_7000929604` on +`0x350` then `f_70009b81d0` | I |
| `0x7000b71214` | navigates to the "GameModesMain" screen and logs the party state change through `f_7000939a5c` | C |
| `0x7000b71534` | lobby update: branches on the +`0x6c0`/+`0x44` and +`0x48` bytes, handles "CancelTeamReady" and the "XB... | C |
| `0x7000b71bc4` | lobby dispatcher with 19 indirect calls: switches between "RemoteShowGameSetup" and the "StadiumS... | C |
| `0x7000b723bc` | operates on +`0x2b8` container then calls `f_7000939bac` | I |
| `0x7000b72430` | when state +`0x58` is not 0xf, calls `f_7000939bac` | I |
| `0x7000b72488` | allocates `0x10` bytes into +`0x2b8` container | I |
| `0x7000b72510` | sets flag +`0xaf`, returns dword +`0xa0` | I |
| `0x7000b72594` | getter returning the int field at +`0xa0` | I |
| `0x7000b7259c` | bounds-checked index into +`0xb8` vector, `0x100` stride | I |
| `0x7000b725c0` | iterates +`0xb8` records calling `f_70009b69f8` | I |
| `0x7000b72680` | iterates +`0xb8` records with zero initial index | I |
| `0x7000b72740` | widely called +`0xb8` record walker | I |
| `0x7000b72840` | walks `0x18`-byte +`0xb8` records, returns first match | I |
| `0x7000b728b0` | returns first dword of last +`0xb8` record | I |
| `0x7000b72910` | walks +`0xb8` records with `0x18` stride, returns field | I |
| `0x7000b72990` | handles the "Exit Screen" request: strcmp's the screen name and posts through `f_700089d4e0` | C |
| `0x7000b72a88` | reads +`0xb8` vector then calls `f_700092b498` | I |
| `0x7000b72b60` | lobby message-list update: loops over the entries calling `f_70009d5320` and `f_700092b498`, with 4 i... | I |
| `0x7000b72d80` | checks player object then appends string using strlen | C |
| `0x7000b72fc0` | compares vector length +`0xb8` against field +0x8 | I |
| `0x7000b7302c` | sets dword +`0xa0`, rebuilds list via `f_70009b8158` | I |
| `0x7000b730cc` | calls `f_700088e520`, `f_7000aa56c0` and `f_7000898ac0` | I |
| `0x7000b73190` | stores flag byte at +`0xb1`+index, calls `f_7000b732c8` | I |
| `0x7000b732c8` | reads object at +`0xc00`, tails `f_7000df68c0` | I |
| `0x7000b733a0` | indexed getter: returns the byte at `x0` + `x1 + 0xb1` | I |
| `0x7000b733b0` | handler entry calling `f_7000cd2d30` with table | I |
| `0x7000b734d0` | reads +`0xb8` vector and +`0x408` table, calls `f_70018cd48c` | I |
| `0x7000b73558` | reads field +`0x78` then calls `f_70009ec218` | I |
| `0x7000b73590` | shows the "RemoteShowGameSetup" screen; the mode byte `x1` (2 or 1) selects the branch | C |
| `0x7000b73738` | copies string from +`0xb8` record using strcpy | C |
| `0x7000b737a8` | forwards two args to `f_7000939bac` after state check | I |
| `0x7000b73804` | same state-guarded forwarding to `f_7000939bac` | I |
| `0x7000b73860` | guards on state +`0x58` then calls `f_7000b738c8` | I |
| `0x7000b738c8` | loads table when state +`0x58` is 0xf, calls `f_700076c6b0` | I |
| `0x7000b73974` | saves three args then calls `f_7000939bac` | I |
| `0x7000b739e0` | state +`0x58` not 0xf guard then `f_7000939bac` | I |
| `0x7000b73a38` | same state +`0x58` guard around `f_7000939bac` | I |
| `0x7000b73a90` | reads +`0xa88` sub-object, tails `f_7000b71bc4` | I |
| `0x7000b73af4` | wrapper: masks the third argument to 16 bits, then tail-calls `f_7000b71bc4` | I |
| `0x7000b73afc` | returns dword from +`0xa88` sub-object of player | I |
| `0x7000b73b38` | reads player object and calls `f_7000b73190` | I |
| `0x7000b73bc0` | reads field +`0x8c0` and calls `f_70008f5360` | I |
| `0x7000b73c10` | state +`0x58` guarded `f_7000939bac` with two args | I |
| `0x7000b73c70` | string append using strlen and `f_7000b73de0` | C |
| `0x7000b73de0` | adds record through `f_70009b69f8` and `f_70009a6de4` | I |
| `0x7000b74020` | rebuilds list via `f_70008f54b4` and `f_70008f5360` | I |
| `0x7000b7415c` | state +`0x58` guard then `f_7000939bac`, from ITEM_PICK | I |
| `0x7000b741bc` | state +`0x58` guard then `f_7000939bac`, from CAPT_CUR_PAGE | I |
| `0x7000b7421c` | state +`0x58` guard then `f_7000939bac` | I |
| `0x7000b7427c` | when state +`0x58` is 0xf reads +`0x8f0`, calls `f_7000b738c8` | I |
| `0x7000b742d0` | player lookup then `f_70008f54b4` and `f_700089d4e0` | I |
| `0x7000b74338` | cancels team ready: clears byte +`0xae`, stores at +`0x9c` and posts the "CancelTeamReady" message | C |
| `0x7000b74380` | large string builder using strlen and memmove | C |
| `0x7000b74850` | privacy-batch completion handler: logs the `"Member::OnPrivacyBatchComplete"` line and copies the m... | C |
| `0x7000b74a14` | initialises record: clears +`0xf8`, sets +`0x10` = 7 | I |
| `0x7000b74a6c` | returns the "CoOpLobby" name pointer at `x0`+`0x9df` | C |
| `0x7000b74a78` | slot 10: builds a name/value pair from the +`0x910` table and the +`0x718` constant into `x8` | I |
| `0x7000b74a9c` | freeing vtable slot 1 for vtable `0x70021b38a8`: tail-calls free on `x0` | C |
| `0x7000b74aa0` | container slot 2 for vtable `0x70021b38a8`: checks `LD64[x0+0x18]` against `x3`, then tail-calls f_7000... | I |
| `0x7000b74b2c` | container slot 3 for vtable `0x70021b38a8`: `x1`/+`0xc0` null checks, then dispatch through `x1` | I |
| `0x7000b74b7c` | getter returning the +`0x18` pointer of the vtable `0x70021b38a8` object | I |
| `0x7000b74b84` | constant getter: returns 1 for the `0x70021b38a8` table | I |
| `0x7000b74b8c` | vtable slot 1 of 3: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x7000b74bb0` | virtual thunk: shifts this by the +`0x10`/+`0x20` pair and jumps through `x4` | I |
| `0x7000b74bcc` | freeing vtable slot 1 for vtable `0x70021b3910`: tail-calls free on `x0` | C |
| `0x7000b74bd0` | slot 2 for vtable `0x70021b3910`: sets up a `0x20`-byte entry and tail-calls `f_700089ae80` with `x1`'s +... | I |
| `0x7000b74c38` | slot 3: indexes the 16-byte entry at `x3`, takes the +`0x920` value and calls `f_700089b160` with `x1`'s... | I |
| `0x7000b74c88` | getter returning the +`0x18` pointer of the vtable `0x70021b3910` object | I |
| `0x7000b74c90` | constant getter: returns 3 for the `0x70021b3910` table | I |
| `0x7000b74c98` | vtable slot 1 of 4: tail-calls `f_70008b8530` | I |
| `0x7000b74c9c` | virtual thunk over the +0x8/+`0x18` pair, dispatching through `x1` | I |
| `0x7000b74cb8` | equality predicate for a (pointer, 16-byte value) struct: compares +0x8 and the pair at +`0x10`, re... | I |
| `0x7000b74cf8` | slot 1 release half: stores this on the stack and calls `f_7001541118` to free the object's held al... | I |
| `0x7000b74d1c` | virtual dispatch thunk: bases the object on +0x8/+`0x18`, picks the method word and tail-dispatches... | I |
| `0x7000b74d38` | allocates a `0x20`-byte node with `f_7001541064`, writes the type pointer from +`0x970` and copies the... | I |
| `0x7000b74d7c` | slot 4 equality check: matches the +0x8 pointer and the 16-byte payload at +`0x10`, returning 1 whe... | I |
| `0x7000b74dbc` | releases the allocation held via `f_7001541118` for the vtable `0x70021b39b8` object (destructor entry) | I |
| `0x7000b74de0` | dispatch thunk redirecting argument register `x3`: resolves the method from +0x8/+`0x18` and musttail... | I |
| `0x7000b74dfc` | allocates a `0x20`-byte wrapper, stores the type pointer from +`0x9a8` at +0x0 and copies +0x8/+`0x10`... | I |
| `0x7000b74e40` | field-wise comparison of the +0x8 pointer and the +`0x10` 16-byte value; 1 when the two objects are... | I |
| `0x7000b74e80` | destructor half of vtable `0x70021b39f0`: stores this and releases it through `f_7001541118` | I |
| `0x7000b74ea4` | thunk that forwards to the element's virtual method through `x3`, computing the object base from +0... | I |
| `0x7000b74ec0` | creates a `0x20`-byte wrapper with the type pointer from +`0x9e0` at +0x0 and the source's +0x8/+`0x10`... | I |
| `0x7000b74f04` | equality predicate for the (pointer, 16-byte value) struct; same shape as its siblings but with 3... | I |
| `0x7000b74f50` | grows vector with memcpy, calls `f_7000b74a14` | C |
| `0x7000b750b4` | vector bounds-failure path: reports the "vector" length_error against the object at +`0x4c0`, then... | C |
| `0x7000b750c8` | slot 1 releases held allocation via `f_7001541118` | I |
| `0x7000b750ec` | virtual dispatch thunk of vtable `0x70021b3a28` slot 2: resolves via +0x8/+`0x18` and tail-dispatches... | I |
| `0x7000b75108` | allocates a `0x20`-byte node, stores the type pointer from +`0xa18` and copies `LD64[x19+0x8]` plus the... | I |
| `0x7000b7514c` | slot 4 comparison: matches the +0x8 pointer and the two words at +`0x10`, returning 1 when equal | I |
| `0x7000b7518c` | releases the object's held allocation via `f_7001541118` (slot 1 of vtable `0x70021b3a60`) | I |
| `0x7000b751b0` | slot 2: allocates `0x20` bytes with `f_7001541064` and fills the wrapper with the type pointer from +... | I |
| `0x7000b751f4` | slot 3 thunk: masks `x3`/`x4` to single bits and tail-dispatches through `x5`, a two-bool virtual call | I |
| `0x7000b75218` | slot 4 equality predicate on the +0x8 pointer and the +`0x10` pair; carries 2 unreachable trap sites | I |
| `0x7000b75260` | wrapper that tail-calls the custom-search element builder `f_7000b75270` without touching its argum... | C |
| `0x7000b75270` | builds the custom-search widget at +`0x488`: stores the doubles at +`0x4dc`/+`0x4ec` and the "HACK"/"IS... | C |
| `0x7000b75520` | parses the `"DATA_CC"` CC_FILTER block (filter_series/filter_type/filter_special) and resolves each... | C |
| `0x7000b75ad8` | reads DATA_CC_CURRENT item_id/is_preview, then updates the sale and items_sold counters and the "... | C |
| `0x7000b75cbc` | SEARCH_FILTER/FILT_PAGE handler: sets byte +`0x98` and applies the page/PICK_TYPE role values into... | C |
| `0x7000b75e04` | builds the `"search_filters"` list: reads the +`0xc0` status, adds the "unowned" entry and the SEARCH... | C |
| `0x7000b75ee8` | looks up DATA_CC_CURRENT `"item_id"` and passes the resolved item to `f_7000a64ba0` | C |
| `0x7000b75f60` | resolves the "RunPicks" lineups: reads captain_id for CARDS_LOCAL and fills the local/remote1/rem... | C |
| `0x7000b760c4` | reads the DATA_CC_CURRENT/DATA_CC item fields after the halfword test in `f_70008bb110` and stores... | C |
| `0x7000b76184` | toggles flag byte +`0xa8` and returns 0 | I |
| `0x7000b76198` | reads DATA_CC_CURRENT `"type_id"` and forwards it to `f_7000a96738` when the lookup succeeds | C |
| `0x7000b76214` | fetches the DATA_CC_CURRENT object and hands it to `f_70008dc780`, bailing out when the lookup flag... | C |
| `0x7000b76278` | compares the mode name with strcmp against the embedded "ALLDUPES" string and stores the resultin... | C |
| `0x7000b762f4` | parses arg with atoi and strlen, sets flag +`0x170` | C |
| `0x7000b7636c` | getter returning the 32-bit field at +`0xb0` of the object at `x0` | I |
| `0x7000b76374` | getter returning the byte flag at +`0x98` | I |
| `0x7000b7637c` | clears the byte flag at +`0x98` and returns 0 | I |
| `0x7000b76388` | reads texture_name, sub_category_name and quantity out of DATA_CC_CURRENT and fills the card's di... | C |
| `0x7000b76524` | marks the card "Unlockable": sets byte +`0x170`, clears the +`0xb8` word and stamps `0x73` into the +0x... | C |
| `0x7000b7662c` | sets the flag byte at +`0x170` to 1 and returns 0 (sibling of the Unlockable marker) | I |
| `0x7000b7663c` | getter returning the byte at +`0x170` | I |
| `0x7000b76644` | calls `f_7000b9c3a4` then returns 0 | I |
| `0x7000b7665c` | reads DATA_CC_CURRENT "variant" and compares it through `f_70015410b4`, returning the boolean in `x0`... | C |
| `0x7000b766e0` | quick-sell flow: strcpy's the "location" name and reads quantity/quick_sell_value plus the PROG_L... | C |
| `0x7000b76e0c` | reads DATA_CC_CURRENT name/quantity and the category_name, looping while the +`0xf0` count stays po... | C |
| `0x7000b77150` | reads object at +`0xc00` and calls `f_7000a136b0` | I |
| `0x7000b771b4` | constructor: base +`0xcc0`, sets +`0xa8` = 1 | I |
| `0x7000b77238` | vtable from +`0x338`, tests byte +`0x158`, releases | I |
| `0x7000b77384` | destructor: releases via `f_7000b77238` then frees this | C |
| `0x7000b773a8` | slot 6 virtual: routes the SEARCH_FILTER argument into the widget's filter state, clearing +`0xb8`... | C |
| `0x7000b774ec` | slot 7 virtual: rebuilds the CC_FILTER series/type/special options and the FILT_PAGE entry for th... | C |
| `0x7000b77794` | slot 8 virtual: builds the `"DD_SD_REWARD"` reward panel from the item index and emits it with f_70... | C |
| `0x7000b77a00` | reads object at +`0xc00` then long virtual dispatch | I |
| `0x7000b77a60` | fills the card strip: loops over the +`0xac` item count and builds one `"CARD%d"` node per DATA_CC item | C |
| `0x7000b77bbc` | creates the `"ol_CardCollection"` screen through `f_700088e520` and walks the caller's result object | C |
| `0x7000b77c4c` | returns the address of the embedded `"ol_CardCollection"` name at +`0x426` (screen-name accessor) | C |
| `0x7000b77c58` | slot 10: fills the caller's `0x18`-byte result with the string pointer from class+`0x718`+`0x10` and th... | I |
| `0x7000b77c7c` | deleting-destructor tail: frees the object at `x0` with the allocator's free | C |
| `0x7000b77c80` | basic_string element assign (slot 2): bounds-checks the index against the size at +`0x18`, then str... | C |
| `0x7000b77ec8` | basic_string element write (slot 3): same index/size check then memmove of a `0x18`-byte element | C |
| `0x7000b78028` | getter returning the size/count word at +`0x18` of the string-like container | I |
| `0x7000b78030` | returns the constant 2 (the container's element/tag value) | I |
| `0x7000b78038` | slot 1 release: stores this and calls `f_7001541118` to free the held allocation | I |
| `0x7000b7805c` | thunk forwarding to the element's virtual method in `x4`, base taken from +0x8/+`0x18` | I |
| `0x7000b78078` | allocates a `0x20`-byte wrapper, stores the type pointer from +`0xd68` and copies the source's +0x8/+... | I |
| `0x7000b780bc` | equality check on the +0x8 pointer and the 16-byte value at +`0x10`; returns 1 when the two objects... | I |
| `0x7000b780fc` | frees the object at `x0` through the allocator's free (destructor slot 1 of vtable `0x70021b3db0`) | C |
| `0x7000b78100` | vtable `0x70021b3db0` slot 2: bounds-checks the index against the count at +`0x18`, then tail-calls f... | I |
| `0x7000b7818c` | slot 3: after the null, count and +`0xc0` checks it tail-dispatches to the element object's own vir... | I |
| `0x7000b781dc` | getter returning the count word at +`0x18` | I |
| `0x7000b781e4` | returns the constant 1 (type/element tag) | I |
| `0x7000b781ec` | vtable `0x70021b3df0` slot 1: releases the members via `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000b78210` | dispatch thunk over the +`0x10`/+`0x20` pair, forwarding to the method in `x4` | I |
| `0x7000b7822c` | frees the container object at `x0` via the allocator free | C |
| `0x7000b78230` | container slot 2: operator new then `f_70008a8948` | I |
| `0x7000b782c4` | slot 3 of vtable `0x70021b3e18`: null/count/+`0xc0` checks then tail-dispatch through the element's v... | I |
| `0x7000b78314` | getter returning the count word at +`0x18` | I |
| `0x7000b7831c` | returns the constant 6 (container type tag) | I |
| `0x7000b78324` | frees the object at `x0` with free (slot 1 of vtable `0x70021b3e58`) | C |
| `0x7000b78328` | thunk resolving through +`0x10`/+`0x20` and tail-dispatching on `x7` | I |
| `0x7000b78344` | frees the object at `x0` with free (vtable `0x70021b3e80` slot 1) | C |
| `0x7000b78348` | slot 2: bounds-checks the index against +`0x18`, then tail-calls `f_700089ae80` to append a `0x20`-byte... | I |
| `0x7000b783b0` | slot 3: indexes the +`0x10` array at a 16-byte stride, adds the +`0x368` word and calls `f_700089b160` | I |
| `0x7000b78400` | getter returning the count at +`0x18` | I |
| `0x7000b78408` | returns the constant 3 (element/tag value) | I |
| `0x7000b78410` | vtable `0x70021b3ec0` slot 1: tail-calls `f_70008b8530` without touching the arguments | I |
| `0x7000b78414` | thunk dispatching on the method word in `x1`, base from +0x8/+`0x18` | I |
| `0x7000b78430` | comparison of the two container objects: +0x8 pointer and the 16-byte +`0x10` value, 1 when equal | I |
| `0x7000b78470` | reads +`0x970` table byte then calls `f_7001819cd0` | I |
| `0x7000b784fc` | returns `f_70009a5a08` flag when object exists | I |
| `0x7000b78520` | wrapper that tail-calls the cross-play button-status element builder `f_7000b78530` | C |
| `0x7000b78530` | builds the cross-play/GDPR status rows at +`0x58`/+`0x78` from the CBP_* labels and tails `f_7000df0950` | C |
| `0x7000b78600` | constructor: vtable from +`0xf10`, long body | I |
| `0x7000b78630` | slot 6 virtual of the ProfileHub vtable: calls `f_70007df4cc` then tails `f_70004ba0b4` | I |
| `0x7000b78644` | slot 7 virtual: calls `f_70007df4d0` then tails `f_70004ba0f0` (the paired refresh) | I |
| `0x7000b78658` | slot 8 virtual: selects the "Cross Play: On"/"Cross Play: Off" and "Data Collection: On"/"Data Co... | C |
| `0x7000b787f0` | counts the friends on "different platforms" by platform id and builds the platform summary string | C |
| `0x7000b78a18` | destructor: releases members then frees this | C |
| `0x7000b78a3c` | returns the embedded "ProfileHub" name at +`0xf80` (screen-name accessor) | C |
| `0x7000b78a48` | slot 10: fills the caller's `0x18`-byte result with the string pointer from class+`0x718`+`0x10` and th... | I |
| `0x7000b78a6c` | frees the object at `x0` with free (slot 1 of vtable `0x70021b3f88`) | C |
| `0x7000b78a70` | vtable `0x70021b3f88` slot 2: index vs +`0x18` count check, then tail-calls the element accessor f_70... | I |
| `0x7000b78afc` | slot 3: null, count and +`0xc0` checks, then tail-dispatch through the element's own virtual method | I |
| `0x7000b78b4c` | getter returning the count at +`0x18` | I |
| `0x7000b78b54` | returns the constant 1 (container type tag) | I |
| `0x7000b78b5c` | vtable `0x70021b3fc8` slot 1: releases members with `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000b78b80` | thunk over the +`0x10`/+`0x20` pair dispatching on `x4` | I |
| `0x7000b78b9c` | appends cur_program_id (the +`0x1b8` word) to the `"item_ids"` list through `f_7000a14360` | C |
| `0x7000b78bf0` | builds the program progress block from program_id/show_mission_progress and the DATA_P reward list | C |
| `0x7000b78f20` | wrapper that tail-calls the mission-card element builder `f_7000b78f30` | C |
| `0x7000b78f30` | lays out the `"MISSION_CARD"` element: stores the double constants at +`0x54`/+`0x64` and emits it via... | C |
| `0x7000b790fc` | constructor: nested vtable, clears dword +`0x98` | I |
| `0x7000b79130` | constructor thunk: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000b79134` | destructor: releases via `f_7000b79130` then frees this | C |
| `0x7000b79158` | slot 6 virtual: after `f_70007df4cc` copies the program index at +`0x1b8` into the widget's +`0x98` | I |
| `0x7000b7919c` | slot 7 virtual: tail-calls `f_70007df4d0` unchanged | I |
| `0x7000b791a0` | slot 8: formats `"MISSION_CARD_%d_%d_%d"` for the selected mission and hands it to `f_7000df0fd0` | C |
| `0x7000b79290` | returns the embedded `"prog_ProgramDetails"` name at +`0x2ca` (screen-name accessor) | C |
| `0x7000b7929c` | slot 10: builds the caller's `0x18`-byte result from class+`0x718`+`0x10` and the word at +`0x9a0` | I |
| `0x7000b792c0` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4088`) | C |
| `0x7000b792c4` | basic_string element assign (slot 2): index check against the +`0x18` size, then strlen/memmove reb... | C |
| `0x7000b7950c` | basic_string element write (slot 3): bounds check then memmove of a `0x18`-byte element | C |
| `0x7000b7966c` | getter returning the count at +`0x18` | I |
| `0x7000b79674` | returns the constant 2 (container type tag) | I |
| `0x7000b7967c` | slot 1 release of vtable `0x70021b40c8`: calls `f_7001541118` to drop the held allocation | I |
| `0x7000b796a0` | thunk over +0x8/+`0x18` dispatching on the method word in `x4` | I |
| `0x7000b796bc` | allocates a `0x20`-byte wrapper with the type pointer from +`0xb8` at +0x0 and the holder's +0x8/+0x1... | I |
| `0x7000b79700` | slot 4 equality predicate on the +0x8 pointer and the +`0x10` pair | I |
| `0x7000b79740` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4100`) | C |
| `0x7000b79744` | vtable `0x70021b4100` slot 2: bounds check against +`0x18` then tail-call to `f_700089b3c0` | I |
| `0x7000b797d0` | slot 3: null/count/+`0xc0` checks and then a tail-dispatch into the element's virtual method | I |
| `0x7000b79820` | getter returning the count at +`0x18` | I |
| `0x7000b79828` | returns the constant 1 (container type tag) | I |
| `0x7000b79830` | vtable `0x70021b4140` slot 1: `f_700088feb8` release then tail `f_70008b8530` | I |
| `0x7000b79854` | thunk over the +`0x10`/+`0x20` pair dispatching on `x4` | I |
| `0x7000b79870` | parses the `"featured_rewards"` ids out of G_DATA_P with strlen/atoi and appends them to the reward... | C |
| `0x7000b79a70` | wrapper that tail-calls `f_7000b79a80` with the caller's arguments unchanged | I |
| `0x7000b79a80` | sets floats at +`0x64`, registers with `f_7000df0950` | I |
| `0x7000b79c2c` | constructor: base +`0x170` then `f_70007e10f0` | I |
| `0x7000b79c5c` | constructor thunk: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000b79c60` | destructor: releases via `f_7000b79c5c` then frees this | C |
| `0x7000b79c84` | slot 6 virtual: after `f_70007df4cc` it looks up the G_DATA_P path and rebuilds the featured_reward... | C |
| `0x7000b79cf0` | iterates `"featured_rewards"` and creates a `"CARD%d"` node for each reward entry | C |
| `0x7000b79e04` | slot 7 virtual: tail-calls `f_70007df4d0` unchanged | I |
| `0x7000b79e08` | slot 8: copies the incoming index into the stack slot and passes the +`0x9f0` list to `f_7000df0aa0` | I |
| `0x7000b79e50` | walks `"exclusive_rewards"` and creates `"CARD_0_%d"` nodes for the exclusive reward list | C |
| `0x7000b79f24` | returns the embedded `"prog_FeaturedRewards"` name at +`0xb97` (screen-name accessor) | C |
| `0x7000b79f30` | slot 10: builds the caller's `0x18`-byte result from class+`0x718`+`0x10` and the word at +`0x9f8` | I |
| `0x7000b79f54` | frees the object at `x0` with free (slot 1 of vtable `0x70021b41e8`) | C |
| `0x7000b79f58` | basic_string element assign (slot 2): index bound against +`0x18`, then strlen/memmove to rebuild t... | C |
| `0x7000b7a1a0` | basic_string element write (slot 3): the same bound check, then memmove of a `0x18`-byte element | C |
| `0x7000b7a300` | getter returning the count at +`0x18` | I |
| `0x7000b7a308` | returns the constant 2 (container type tag) | I |
| `0x7000b7a310` | slot 1 release of vtable `0x70021b4228`: calls `f_7001541118` on the object at `x0` | I |
| `0x7000b7a334` | thunk over +0x8/+`0x18` dispatching on `x4` | I |
| `0x7000b7a350` | allocates a `0x20`-byte wrapper with the type pointer from +`0x218` and copies the holder's +0x8/+`0x10` | I |
| `0x7000b7a394` | slot 4 equality predicate on the +0x8 pointer and the +`0x10` 16-byte value | I |
| `0x7000b7a3d4` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4260`) | C |
| `0x7000b7a3d8` | vtable `0x70021b4260` slot 2: count check at +`0x18` then tail-call to `f_700089b3c0` | I |
| `0x7000b7a464` | slot 3: bounds, null and +`0xc0` checks, then tail-dispatch into the element's virtual method | I |
| `0x7000b7a4b4` | getter returning the count at +`0x18` | I |
| `0x7000b7a4bc` | returns the constant 1 (container type tag) | I |
| `0x7000b7a4c4` | vtable `0x70021b42a0` slot 1: release through `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000b7a4e8` | thunk over the +`0x10`/+`0x20` pair dispatching on `x4` | I |
| `0x7000b7a504` | reads program_id and rank (the +`0x98`/+`0x9c` words) into the DATA_PG row through `f_7000a14360` | C |
| `0x7000b7a5e0` | applies the USE_CAT/COL_FILTER filters: resolves use_category and using_ta as named options, then... | C |
| `0x7000b7a81c` | opens the "Next Program List" view via `f_7000a8e694` and returns the created object | C |
| `0x7000b7a878` | iterates the DATA_PG "programs" array and builds one node per "program" entry | C |
| `0x7000b7a934` | constructor: base +`0x318`, clears byte +`0xa0` | I |
| `0x7000b7a970` | constructor thunk: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000b7a974` | destructor: releases via `f_7000b7a970` then frees this | C |
| `0x7000b7a9a0` | slot 6 virtual SET_FILTERS handler: reads the filter/value response fields and rebuilds the filte... | C |
| `0x7000b7ab64` | slot 7 virtual: on a negative index it clears the SEARCH_FILTER_CATEGORY state and calls `f_70008e`... | C |
| `0x7000b7abf0` | rebuilds the filter bar from filterString1..N/categoryString and sets numFilters and numThingsFil... | C |
| `0x7000b7aff8` | counts the DATA_PG "programs" entries into the "numThings" filter-result count | C |
| `0x7000b7b100` | builds the final_reward and next_reward cards (`"CARD_%d_%d"`/`"CARD%d"`) for the current program | C |
| `0x7000b7b270` | returns the embedded `"prog_ProgramList"` name at +`0x3c5` (screen-name accessor) | C |
| `0x7000b7b27c` | slot 10: fills the caller's result with the string pointer from class+`0x718`+`0x10` and the word at... | I |
| `0x7000b7b2a0` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4390`) | C |
| `0x7000b7b2a4` | basic_string element assign (slot 2): +`0x18` index bound then strlen/memmove rebuild of the contents | C |
| `0x7000b7b4ec` | basic_string element write (slot 3): bound check then memmove of a `0x18`-byte element | C |
| `0x7000b7b64c` | getter returning the count at +`0x18` | I |
| `0x7000b7b654` | returns the constant 2 (container type tag) | I |
| `0x7000b7b65c` | slot 1 release of vtable `0x70021b43d0`: calls `f_7001541118` to free the held allocation | I |
| `0x7000b7b680` | thunk over +0x8/+`0x18` dispatching on `x4` | I |
| `0x7000b7b69c` | allocates a `0x20`-byte wrapper with the type pointer from +`0x3c0` and copies the holder's +0x8/+`0x10` | I |
| `0x7000b7b6e0` | slot 4 equality predicate on the +0x8 pointer and the 16-byte value at +`0x10` | I |
| `0x7000b7b720` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4408`) | C |
| `0x7000b7b724` | vtable `0x70021b4408` slot 2: count check at +`0x18` then tail-call to `f_700089b3c0` | I |
| `0x7000b7b7b0` | slot 3: null/count/+`0xc0` guards then tail-dispatch into the element's virtual method | I |
| `0x7000b7b800` | getter returning the count at +`0x18` | I |
| `0x7000b7b808` | returns the constant 1 (container type tag) | I |
| `0x7000b7b810` | vtable `0x70021b4448` slot 1: release via `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000b7b834` | thunk over the +`0x10`/+`0x20` pair dispatching on `x4` | I |
| `0x7000b7b850` | loads the mission_types table and rebuilds the mission-type list keyed by MissionTypeINX and prog... | C |
| `0x7000b7bad8` | forwards to `f_7000b7c440` eligible_players then returns 0 | I |
| `0x7000b7baf0` | constructor: base +`0x490`, clears +`0x98` and +`0xa0` | I |
| `0x7000b7bb2c` | constructor thunk: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000b7bb30` | destructor: releases via `f_7000b7bb2c` then frees this | C |
| `0x7000b7bb54` | slot 6 virtual: clears +`0x98` and rebuilds the "OnlineQueryView" mission query from G_DATA_P/DATA_P | C |
| `0x7000b7bc10` | expands mission_types into the display_sets/display_set and display_cards/display_card lists | C |
| `0x7000b7be00` | builds the ARENA_PANELS mission board: reads mission_types, progress and cl_active for the "Diamo... | C |
| `0x7000b7c428` | slot 7 virtual: tail-calls `f_70007df4d0` unchanged | I |
| `0x7000b7c42c` | unreachable trap stub: 10 lines, 3 `rt_udf` sites, no operations survive (vtable slot 8 body) | I |
| `0x7000b7c440` | fills the eligible_players list from mission_types, building a `"CARD_%d_%d"` entry per MissionIDX | C |
| `0x7000b7c794` | returns the embedded `"prog_ProgramMissions"` name at +`0x63b` (screen-name accessor) | C |
| `0x7000b7c7a0` | slot 10: fills the caller's result with the string pointer from class+`0x718`+`0x10` and the word at... | I |
| `0x7000b7c7c4` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4508`) | C |
| `0x7000b7c7c8` | basic_string element assign (slot 2): bound against +`0x18` then strlen/memmove to rebuild the cont... | C |
| `0x7000b7ca10` | basic_string element write (slot 3): same bound check, memmove of a `0x18`-byte element | C |
| `0x7000b7cb70` | getter returning the count at +`0x18` | I |
| `0x7000b7cb78` | returns the constant 2 (container type tag) | I |
| `0x7000b7cb80` | slot 1 release of vtable `0x70021b4548`: calls `f_7001541118` on the object at `x0` | I |
| `0x7000b7cba4` | thunk over +0x8/+`0x18` dispatching on `x4` | I |
| `0x7000b7cbc0` | allocates a `0x20`-byte wrapper with the type pointer from +`0x538` and copies the holder's +0x8/+`0x10` | I |
| `0x7000b7cc04` | slot 4 equality predicate on the +0x8 pointer and the +`0x10` pair | I |
| `0x7000b7cc44` | frees the object at `x0` with free (slot 1 of vtable `0x70021b4580`) | C |
| `0x7000b7cc48` | vtable `0x70021b4580` slot 2: count check at +`0x18` then tail-call to `f_700089b3c0` | I |
| `0x7000b7ccd4` | slot 3: null/count/+`0xc0` guards then tail-dispatch into the element's virtual method | I |
| `0x7000b7cd24` | getter returning the count at +`0x18` | I |
| `0x7000b7cd2c` | returns the constant 1 (container type tag) | I |
| `0x7000b7cd34` | last entry of the batch: vtable `0x70021b45c0` slot 1 releases via `f_700088feb8` then tails `f_70008b`... | I |
| `0x7000b7cd58` | virtual dispatch thunk: adjusts this by the +`0x20` flag and tail-dispatches the method pointer loa... | I |
| `0x7000b7cd74` | item lookup: passes key `0xd208` to `f_7000a14360` then reads the `"cur_program_id"` entry's +`0x1b8` word | C |
| `0x7000b7cdd0` | builds the Diamond Dynasty lineup payload from `"arena_team_id"`, `"squad_type"` and `"mini_run_id"` un... | C |
| `0x7000b7d7ac` | constructor: base +`0x608`, stores vtable | I |
| `0x7000b7d7dc` | release helper for the prog_SquadDetails page: one tailcall to `f_70007e10f0` so the destructor can... | I |
| `0x7000b7d7e0` | destructor: releases via `f_7000b7d7dc` then frees this | C |
| `0x7000b7d804` | vtable slot 6 forwarder of the prog_SquadDetails page: tailcalls the shared base handler `f_70007d`... | I |
| `0x7000b7d808` | vtable slot 7 forwarder: tailcalls `f_70007df4d0`, the sibling of the base handler used in slot 6 | I |
| `0x7000b7d80c` | returns the page name `"prog_SquadDetails"` as a constant string pointer (`x0 + 0xea8`) | C |
| `0x7000b7d818` | fills a `0x18`-byte descriptor at `x8`: pointer into the +`0xa88` array, empty length, then that array'... | I |
| `0x7000b7d83c` | deleting slot: tailcalls free (`f_70005b19d0`) on the object pointer | I |
| `0x7000b7d840` | string assign slot: compares `x3` with the length at +`0x18`, then rebuilds the buffer with strlen/me... | I |
| `0x7000b7da88` | second string assign slot: same +`0x18` length guard on a shorter 62-op path ending in a trap tail | I |
| `0x7000b7dbe8` | getter returning the 64-bit field at +`0x18` of the string object | I |
| `0x7000b7dbf0` | constant vtable slot: returns 2, the object's string-variant discriminant | I |
| `0x7000b7dbf8` | destructor slot: stores this at `sp`+0x8 and calls `f_7001541118` on it | I |
| `0x7000b7dc1c` | virtual dispatch thunk: this from +0x8, method index from +`0x18`, tail-dispatch through the vtable | I |
| `0x7000b7dc38` | allocates a `0x20`-byte box with `f_7001541064`, points it at the +`0x6b0` vtable area and copies +0x8/... | I |
| `0x7000b7dc7c` | compares two objects by the +0x8 pointer and the +`0x10` pair, returning 1 only when both match | I |
| `0x7000b7dcbc` | deleting slot of the second helper vtable: tailcalls free on the object pointer | I |
| `0x7000b7dcc0` | hash-slot probe: bails when `x3` is below the +`0x18` count, else rebuilds via `f_70008b84b0`/`f_700088f`... | I |
| `0x7000b7dd4c` | slot lookup: returns early on a null `x1`, a failing +`0x18` check or a null +`0xc0`, else indirect-dis... | I |
| `0x7000b7dd9c` | getter returning the count field at +`0x18` of the probe object | I |
| `0x7000b7dda4` | constant vtable slot returning 1, the probe object's discriminant | I |
| `0x7000b7ddac` | destructor pair: calls `f_700088feb8` on the subobject then tailcalls `f_70008b8530` | I |
| `0x7000b7ddd0` | virtual dispatch thunk: this from +`0x10`, method index from +`0x20`, tail-dispatch through the vtable | I |
| `0x7000b7ddec` | memset `0x203` bytes and sets vtable from +`0xb80` | C |
| `0x7000b7de08` | long handler: returns 0 on null arg, calls `f_70008b84b0` | I |
| `0x7000b7e3ec` | decodes mode id 13: calls `f_7001824b74` and compares the returned byte with 4 among "RETURN_FROM_G... | C |
| `0x7000b7e4cc` | sets byte +`0x209` = 1 when `f_70006e0bd4` true | I |
| `0x7000b7e4fc` | returns 0 stub | I |
| `0x7000b7e504` | virtual call through +`0xc0` of `f_70006cb5f0` object | I |
| `0x7000b7e550` | combines `f_70006c67e0` and `f_70006c6bdc` results, masks `0xffff` | I |
| `0x7000b7e5ec` | virtual call through +`0xc0` slot after lookup | I |
| `0x7000b7e650` | returns AND-NOT of two `f_70006cb5f0`-derived values | I |
| `0x7000b7e6d0` | reads record id `0x13`, copies string when type 4 | C |
| `0x7000b7e7e0` | returns the show/hide byte flag at +`0x20a` that the setter at `0x7000b7eec0` writes | I |
| `0x7000b7e7e8` | virtual call through +`0x170` slot | I |
| `0x7000b7e824` | virtual call through +`0xc0` slot after lookup | I |
| `0x7000b7e888` | parses int argument, compares result with 0 | C |
| `0x7000b7e8d8` | offset +`0x330` lookup then calls `f_7001878f48` | I |
| `0x7000b7e918` | guarded call `f_7001878f48` with first argument | I |
| `0x7000b7e960` | string compare result via `f_700187923c` and strcmp | C |
| `0x7000b7e9dc` | parses int, copies argument string with strncpy | C |
| `0x7000b7ea5c` | calls `f_70006e0d0c` then `f_70018450e8` and `f_70005e6b40` | I |
| `0x7000b7ead0` | guarded `f_70006e0cbc` then `f_70018450e8` | I |
| `0x7000b7eb38` | guarded `f_70006e0cbc` then tails `f_700089b560` | I |
| `0x7000b7eba4` | resolves the presentation steps by name ("EvaluateSitchTree", "IsPresActive", "WaitForPresLoad")... | C |
| `0x7000b7ed04` | allocates object with operator new, initialises via `f_7000b7ddec` | I |
| `0x7000b7ed7c` | stores global at +`0x860`, returns whether non-null | I |
| `0x7000b7edac` | releases object at +`0x860` via vtable slot 1, tail `f_7000ab6514` | I |
| `0x7000b7ede4` | show/hide slot: on `f_70006cb5f0`'s flag dispatches the +`0x1b8` virtual, then calls the "Hide" helpe... | C |
| `0x7000b7ee78` | hide-completion slot: dispatches the +`0xb8` virtual, then calls `f_7000ab6514` on the returned objec... | I |
| `0x7000b7eec0` | setter: writes 1 to the show/hide byte at +`0x20a` when `x1` is non-null | I |
| `0x7000b7eed0` | sets two animation params via `f_7001824c18` (`0x46` and `0x28`) then plays the "Show"/"Hide" helpers | C |
| `0x7000b7ef9c` | gates on the byte at +`0xfa` and the pointer at +`0x7b8`, calls `f_70012f3af4` ("SPFX - Dissolve") and... | C |
| `0x7000b7effc` | tailcalls `f_7000ab6514` with the object pointer held at +`0x1e8` | I |
| `0x7000b7f00c` | picks pointer by `x1` (stride `0x100`) or +`0xc29` fallback, frees it | I |
| `0x7000b7f02c` | empty function, 5 lines: 4-byte slot 0 with no operations at all | I |
| `0x7000b7f030` | deleting slot of the show/hide widget vtable: tailcalls free | I |
| `0x7000b7f034` | second instance of the destructor pair: calls `f_700088feb8` then tailcalls `f_70008b8530` | I |
| `0x7000b7f058` | virtual dispatch thunk with three unreachable trap sites: this from +`0x10`, method index from +`0x20` | I |
| `0x7000b7f080` | 16-byte forwarder that tailcalls `f_7000b7f090`, the script binding that uses `"GET_PLAYER_OLD_RARITY"` | C |
| `0x7000b7f090` | binds the stash page script getters at +`0x970`, writing the double at +`0x64` and the name and old-r... | C |
| `0x7000b7f2f0` | clears halfword +`0x98` then walks player table +`0x6c0` via `f_700181a6fc` | I |
| `0x7000b7f450` | toggles flag +`0x98`, clears +`0x99`, sets state +`0xb8` to 1 | I |
| `0x7000b7f470` | flips the +`0x99` flag and re-creates the "RosterUpdateScroller" through `f_7000aac4c4` | C |
| `0x7000b7f4f0` | reads the `"current_attributes"` row for the string at +`0x670` and stores the selected "attributes"/... | C |
| `0x7000b7f5cc` | page step: when the "PlayerList" lookup at +`0x4a5` succeeds, recomputes the page count and stores... | C |
| `0x7000b7f658` | unconditional page step over the same `"total_pages"` lookup: no success branch, result stored at +... | C |
| `0x7000b7f6f4` | resets the pager field at +`0xb8` to 1 and returns 0 | I |
| `0x7000b7f704` | writes the list query params from the +`0x98`/+`0xbc` fields: "sort_on", "reverse_sort", "page", "per... | C |
| `0x7000b7f948` | constructor: vtable from base+`0xe28`, stores `x21` at +`0xa0`, clears +`0xa8` | I |
| `0x7000b7f9b4` | destructor: releases +`0xa8` via `f_70008d9090`, tail base dtor | I |
| `0x7000b7f9ec` | deleting destructor: calls `f_7000b7f9b4` then frees object | C |
| `0x7000b7fa10` | vtable slot 6 forwarder of the roster-update page: tailcalls `f_70007df4cc` | I |
| `0x7000b7fa14` | tears down the roster-update page: releases the +`0xa8` string via `f_70008d9090` and zeroes the base... | I |
| `0x7000b7fab0` | copies string-backed object at +`0x1e8` via memmove and basic_string helper | I |
| `0x7000b7fc20` | row filler: formats "player[%d].first_name"/"last_name" into the "PlayerList" row and reads "rari... | C |

</details>
<details>
<summary><code>0x7000b80000</code> – <code>0x7000bbffff</code> · 1,103 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000b80070` | builds object from `std::string` argument, stores pointer at +`0x10` | I |
| `0x7000b80170` | copies NUL-terminated argument string with strlen and memmove into +`0x10` | C |
| `0x7000b80270` | builds roster-update request strings and calls `f_7000b8037c` | I |
| `0x7000b8037c` | returns the page name `"ol_RosterUpdate"` (`x0 + 0x561`) for the roster-update page | C |
| `0x7000b80388` | fills a `0x18`-byte descriptor at `x8` from the +`0xe38` array and the +`0x718` table | I |
| `0x7000b803ac` | deleting slot on the Vault helper vtable: tailcalls free | I |
| `0x7000b803b0` | hash-slot probe variant: +`0x18` count guard then rebuild through `f_70008b84b0`/`f_700088fe80` and a t... | I |
| `0x7000b8043c` | slot lookup variant: early-out on null `x1` or a null +`0xc0`, else indirect dispatch through `x1` | I |
| `0x7000b8048c` | getter returning the 64-bit field at +`0x18` | I |
| `0x7000b80494` | constant vtable slot returning 1 | I |
| `0x7000b8049c` | destructor pair: calls `f_700088feb8` then tailcalls `f_70008b8530` | I |
| `0x7000b804c0` | virtual dispatch thunk: this from +`0x10`, method index from +`0x20` | I |
| `0x7000b804dc` | deleting slot of the string vtable: tailcalls free | I |
| `0x7000b804e0` | string assign slot: +`0x18` length guard, then a strlen/memmove rebuild of the buffer | I |
| `0x7000b80728` | shorter string assign called from `0x7000b804e0`: same guard, 62-op body, ends in a trap tail | I |
| `0x7000b80888` | getter returning the string data pointer at +`0x18` | I |
| `0x7000b80890` | constant vtable slot returning 2 | I |
| `0x7000b80898` | destructor slot: stores this at `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b808bc` | virtual dispatch thunk: this from +0x8, method index from +`0x18` | I |
| `0x7000b808d8` | allocates a `0x20`-byte box pointing at the +`0x998` vtable area and copies the +0x8/+`0x10` fields | I |
| `0x7000b8091c` | equality test on the +0x8 pointer and the +`0x10` pair, returning 1 when equal | I |
| `0x7000b8095c` | key parser: strncmp of the 2-byte "down" tag at +`0x1ba`, then a 4-byte tag at +`0x73a` | C |
| `0x7000b80a10` | reads the live calendar's `"current_day"` entry by `"date_id"` and walks the day list | C |
| `0x7000b80b68` | month selector: turns the month index at +`0x98` into the "month" text and reads `"day_list"` | C |
| `0x7000b80bf0` | constructor: base ctor `f_70007e0f90`, vtable from +`0xa18`, clears +`0x98` | I |
| `0x7000b80c24` | slot 0 of the live-calendar page: tailcalls `f_70007e10f0`, the base teardown | I |
| `0x7000b80c28` | deleting destructor: calls `f_7000b80c24` then frees object | C |
| `0x7000b80c4c` | copies the day index at +`0xab8` into the calendar object's +`0x98` after the base slot runs | I |
| `0x7000b80c78` | slot 7 forwarder of the live-calendar page: tailcalls `f_70007df4d0` | I |
| `0x7000b80c7c` | returns the page name "ShowLiveCalendar" (`x0 + 0xfd8`) | C |
| `0x7000b80c88` | fills the `0x18`-byte descriptor at `x8` from the +`0xe88` array and the +`0x718` table | I |
| `0x7000b80cac` | deleting slot on the live-calendar helper vtable: tailcalls free | I |
| `0x7000b80cb0` | hash-slot probe: +`0x18` guard then `f_70008b84b0`/`f_700088fe80` and a tail `f_700089b3c0` | I |
| `0x7000b80d3c` | slot lookup: null `x1` and +`0xc0` guards, then indirect dispatch through `x1` | I |
| `0x7000b80d8c` | getter returning the 64-bit field at +`0x18` | I |
| `0x7000b80d94` | constant vtable slot returning 1 | I |
| `0x7000b80d9c` | destructor pair: calls `f_700088feb8`, restores `x19`, then tailcalls `f_70008b8530` | I |
| `0x7000b80dc0` | virtual dispatch thunk: this from +`0x10`, method index from +`0x20` | I |
| `0x7000b80ddc` | deleting slot of the string vtable: tailcalls free | I |
| `0x7000b80de0` | string assign slot: +`0x18` guard then a strlen/memmove rebuild of the buffer | I |
| `0x7000b81028` | short string assign called from `0x7000b80de0`: 62-op body ending on a trap tail | I |
| `0x7000b81188` | getter returning the string data pointer at +`0x18` (called by the short assign slot) | I |
| `0x7000b81190` | constant vtable slot returning 2 | I |
| `0x7000b81198` | destructor slot: stores this at `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b811bc` | virtual dispatch thunk: this from +0x8, method index from +`0x18` | I |
| `0x7000b811d8` | allocates a `0x20`-byte box with the +`0xb28` vtable area and copies the +0x8/+`0x10` pair | I |
| `0x7000b8121c` | equality test on the +0x8 pointer and +`0x10` pair, with one unreachable trap site | I |
| `0x7000b81260` | loops `x19` to `0x1e` over player table +`0x6c0`, logs harvested positions | C |
| `0x7000b812d8` | if `f_7000950890`'s flag is 0 it returns 1 at once, else memsets and fills the "regular_season_tags... | C |
| `0x7000b814a0` | toggles bit 0 of byte at +`0xb0` | I |
| `0x7000b814b4` | calls `f_7001824b74` with `0x13`, then again with 2 if result is 8 | I |
| `0x7000b81510` | splits the live entry by the byte at +`0xb0` and reads "game_id" then "team_id" then "roster_player... | C |
| `0x7000b81700` | builds the whole live-game info block (`"home_team"`, `"away_team"`, "time", `"team_stat_names"`) for a... | C |
| `0x7000b8284c` | constructor: vtable from base+`0xeb8`, stores `x21` at +`0x98`, clears +`0xa0` | I |
| `0x7000b828b8` | destructor: frees +`0xb8` via `f_70015411f0`, then base dtor | I |
| `0x7000b82904` | deleting destructor: calls `f_7000b828b8` then frees object | C |
| `0x7000b82930` | initialises the live-download dialog from the +`0x760` sub-widget (`"ol_ShowLiveDownload"`) | C |
| `0x7000b82af4` | releases the +`0xa0` string of the live-download page and clears the +`0xb8` callback pointer | I |
| `0x7000b82b40` | loads the `"regular_season_data"` team-leader stats (`"tok_b_avg"`) and hands each player to `f_7000b8`... | C |
| `0x7000b832a0` | career record breakdown: copies "records"/"record" rows ("career_hr", "career_hits", "p_sv_streak... | C |
| `0x7000b84180` | league schedule builder: walks `"NUM_GAMES"`/`"total_games"` and writes a `"league_game"` "info" row fo... | C |
| `0x7000b843d0` | places a player in the lineup: checks "roster_player_id" and reports "Failed to setup player with... | C |
| `0x7000b846c0` | checks pointers +`0x50` and +`0x58` then tail-calls `f_7000b86700` with 1,4 | I |
| `0x7000b84c30` | zeroes a `0x140`-byte struct with memset then tail-calls `f_7000b86700` | C |
| `0x7000b85200` | looks up player from `LD32[x1]` in +`0x6c0` table, calls `f_70018491d0` with 0xe | I |
| `0x7000b85860` | large roster routine calling five f_700184xxx helpers, tail `f_70008f9b70` | I |
| `0x7000b86160` | looks up player index at +`0x6c0`, calls `f_700181ad34`, reads +`0xb1` | I |
| `0x7000b86260` | sets up player from regular-season roster, logs failure via `f_70008e4230` | I |
| `0x7000b86428` | walk of the `"regular_season"` "stats" subtree into the player's stat table, seeded by `f_70018450e8` | C |
| `0x7000b86700` | takes a free player slot, logs out-of-players and invalid-position errors | C |
| `0x7000b86900` | iterates list at `x0`+`0x78` calling `f_700184e064` and `f_700184baa0` | I |
| `0x7000b86b20` | iterates list at `x0`+`0xf0` calling `f_700184e064` and `f_700184baa0` | I |
| `0x7000b86d40` | walks five-entry table at +`0xf0` copying entries into output at `x8` | I |
| `0x7000b870f0` | stat writer: hashes the key with strlen and matches name/"team_id" with memcmp before storing "va... | C |
| `0x7000b872e0` | twin of `f_7000b870f0` for the other stat column: same name/team match, ending in `f_70006ea334` | C |
| `0x7000b874cc` | empty function, 5 lines: 4-byte slot-0 stub used as a small vtable's default entry | I |
| `0x7000b874d0` | returns the page name `"ol_ShowLiveDownload"` (`x0 + 0xa0a`) | C |
| `0x7000b874dc` | fills the `0x18`-byte descriptor at `x8` from the +`0xee8` array | I |
| `0x7000b87500` | validates player pointer, checks byte +`0xa2`, returns 0 | I |
| `0x7000b87824` | deleting slot on the live-download helper vtable: tailcalls free | I |
| `0x7000b87828` | hash-slot probe: +`0x18` guard, `f_70008b84b0`/`f_700088fe80`, tail `f_700089b3c0` | I |
| `0x7000b878b4` | slot lookup: null `x1` and +`0xc0` guards, then indirect dispatch through `x1` | I |
| `0x7000b87904` | getter returning the 64-bit field at +`0x18` | I |
| `0x7000b8790c` | constant vtable slot returning 1 | I |
| `0x7000b87914` | destructor pair: calls `f_700088feb8` then tailcalls `f_70008b8530` | I |
| `0x7000b87938` | virtual dispatch thunk: this from +`0x10`, method index from +`0x20` | I |
| `0x7000b87954` | deleting slot of the string vtable: tailcalls free | I |
| `0x7000b87958` | string assign slot: +`0x18` guard then strlen/memmove rebuild with 108 elided ops | I |
| `0x7000b87ba0` | short string assign called from `0x7000b87958`: `x9` = `0x18` and a trap tail through `f_70000e3894` | I |
| `0x7000b87d00` | getter returning the string data pointer at +`0x18` | I |
| `0x7000b87d08` | constant vtable slot returning 2 | I |
| `0x7000b87d10` | destructor slot: stores this at `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b87d34` | virtual dispatch thunk: this from +0x8, method index from +`0x18` | I |
| `0x7000b87d50` | allocates a `0x20`-byte box pointing at the +`0xd00` vtable area | I |
| `0x7000b87d94` | equality test on the +0x8 pointer and +`0x10` pair | I |
| `0x7000b87dd4` | deleting slot of the roster-row vtable: tailcalls free | I |
| `0x7000b87dd8` | virtual dispatch thunk over `x3`: this from +`0x10`, method index from +`0x20`, third-pointer slot | I |
| `0x7000b87df4` | index selector: picks the +`0xf38` or +`0xf40` table by the byte at +0x8 and returns its first word | I |
| `0x7000b87e18` | returns the constant field pointer `x0 + 0x6f8` | I |
| `0x7000b87e24` | deleting slot of the second row vtable: tailcalls free | I |
| `0x7000b87e28` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87e44` | index selector: +`0x308` or +`0xf50` table by the +0x8 byte, returns the first word | I |
| `0x7000b87e68` | returns the constant field pointer `x0 + 0xb58` | I |
| `0x7000b87e74` | deleting slot of the third row vtable: tailcalls free | I |
| `0x7000b87e78` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87e94` | index selector: +`0x318` or +`0x9e8` table by the +0x8 byte, returns the first word | I |
| `0x7000b87eb8` | returns the constant field pointer `x0 + 0x620` | I |
| `0x7000b87ec4` | deleting slot of the fourth row vtable: tailcalls free | I |
| `0x7000b87ec8` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87ee4` | index selector: +`0xf58` or +`0xf60` table by the +0x8 byte, returns the first word | I |
| `0x7000b87f08` | getter: loads the pointer at +`0x730` and returns its first word | I |
| `0x7000b87f18` | deleting slot of the fifth row vtable: tailcalls free | I |
| `0x7000b87f1c` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87f38` | index selector: +`0xf70` or +`0xf78` table by the +0x8 byte, returns the first word | I |
| `0x7000b87f5c` | getter: loads the pointer at +`0x810` and returns its first word | I |
| `0x7000b87f6c` | deleting slot of the sixth row vtable: tailcalls free | I |
| `0x7000b87f70` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87f8c` | index selector: +`0x378` or +`0x9e0` table by the +0x8 byte, returns the first word | I |
| `0x7000b87fb0` | returns the constant field pointer `x0 + 0x7a0` | I |
| `0x7000b87fbc` | deleting slot of the seventh row vtable: tailcalls free | I |
| `0x7000b87fc0` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b87fdc` | index selector: +`0xf88` or +`0xf90` table by the +0x8 byte, returns the first word | I |
| `0x7000b88000` | returns the constant field pointer `x0 + 0xbf0` | I |
| `0x7000b8800c` | deleting slot of the eighth row vtable: tailcalls free | I |
| `0x7000b88010` | virtual dispatch thunk over `x3`: this from +`0x10`, index from +`0x20` | I |
| `0x7000b8802c` | index selector: +`0xfa0` or +`0xfa8` table by the +0x8 byte, returns the first word | I |
| `0x7000b88050` | returns the constant field pointer `x0 + 0xb28`, with one unreachable trap site | I |
| `0x7000b88060` | 16-byte forwarder tailcalling `f_7000b88070`, the binder that uses `"DUMMY_TAG"` | C |
| `0x7000b88070` | binds the `"DUMMY_TAG"`/"PROFILE" script constants: clears +`0x28` and fills the `0x40`-byte entry at +... | C |
| `0x7000b88130` | sets the "color" of the row returned by the +`0x670` lookup through `f_700076cb60` | C |
| `0x7000b88188` | calls `f_70008e4230` and returns 0 | I |
| `0x7000b881a0` | compares 2 bytes at `x1`+`0x1ba` then `x1`+`0x73a` via `f_7001c1fc70` | I |
| `0x7000b881a8` | key-repeat parser: strncmp the 2-byte "down" tag at +`0x1ba`, then the 4-byte "fastup"/"fastdown" tag | C |
| `0x7000b8829c` | fills `"status_text"` for the `"current_row"` game row by matching "home"/"away" `"team_id"` with memcmp | C |
| `0x7000b88450` | date pager for the live-games list: reads and writes `"next_date"`, `"prev_date"`, `"prev_week_date"` o... | C |
| `0x7000b887b0` | fills the `"team_stat_names"` panel for both "teams" of a `"game_id"` at the `"day_of_season"` | C |
| `0x7000b88f9c` | constructor: vtable from base+`0xfb8`, sets up string at +`0x128` | I |
| `0x7000b8900c` | destructor: destroys +`0x148` subobject, tail base dtor `f_70007e10f0` | I |
| `0x7000b8914c` | deleting destructor: calls `f_7000b8900c` then frees object | C |
| `0x7000b89170` | vtable slot 6: copies buffer with memmove, calls `f_70007df4cc` | I |
| `0x7000b894a8` | vtable slot 7: calls `f_70007df4d0` then dispatches virtual `x4` | I |
| `0x7000b89620` | show/hide slot of the live-games page: binds `f_7000df0aa0` on the +`0xfc0` widget, then `f_7000df0ed0`... | I |
| `0x7000b89740` | returns the page name "ShowLiveGames" (`x0 + 0x4e7`) | C |
| `0x7000b8974c` | fills the `0x18`-byte descriptor at `x8` from the +`0xfc8` array | I |
| `0x7000b89770` | deleting slot on the live-games helper vtable: tailcalls free | I |
| `0x7000b89774` | hash-slot probe: +`0x18` guard, `f_70008b84b0`/`f_700088fe80`, tail `f_700089b3c0` | I |
| `0x7000b89800` | slot lookup: null `x1` and +`0xc0` guards, then indirect dispatch through `x1` | I |
| `0x7000b89850` | getter returning the 64-bit field at +`0x18` | I |
| `0x7000b89858` | constant vtable slot returning 1 | I |
| `0x7000b89860` | destructor pair: calls `f_700088feb8` then tailcalls `f_70008b8530` | I |
| `0x7000b89884` | virtual dispatch thunk: this from +`0x10`, index from +`0x20` | I |
| `0x7000b898a0` | deleting slot of the string vtable: tailcalls free | I |
| `0x7000b898a4` | string assign slot: +`0x18` guard then a strlen/memmove rebuild, 108 elided ops | I |
| `0x7000b89aec` | short string assign called from `0x7000b898a4`: `x9` = `0x18` and a trap tail | I |
| `0x7000b89c4c` | getter returning the string data pointer at +`0x18` | I |
| `0x7000b89c54` | constant vtable slot returning 2 | I |
| `0x7000b89c5c` | destructor slot: stores this at `sp`+0x8 and calls `f_7001541118` | I |
| `0x7000b89c80` | virtual dispatch thunk: this from +0x8, index from +`0x18` (12-line form) | I |
| `0x7000b89c9c` | allocates a `0x20`-byte box pointing at the +`0xb0` vtable area | I |
| `0x7000b89ce0` | equality test on the +0x8 pointer and +`0x10` pair | I |
| `0x7000b89d20` | 16-byte forwarder tailcalling `f_7000b89d30`, the binder that uses `"MOMENT_REWARDHASH"` | C |
| `0x7000b89d30` | binds the moment reward constants at the +`0xb90` object: "SELECTED_MOMENT", "MOMENT_REWARDHASH", "... | C |
| `0x7000b89f5c` | returns `f_70008e0510` result compared against zero | I |
| `0x7000b89f78` | checks global at +`0xfd0` then calls `f_7000a72c60`, returns 0 | I |
| `0x7000b89fa0` | walks list at +`0x698` calling `f_7000a6d050` and `f_7000011b50` | I |
| `0x7000b8a3b0` | compares field +`0x24` of `f_7000a6d050` result with 1 | I |
| `0x7000b8a3e4` | moment criteria loader: skips when the +`0xfd0` moment is null, else builds the panel and warns thr... | C |
| `0x7000b8a4c0` | looks up entry in +`0xda0` table, returns rotated bit flag | I |
| `0x7000b8a554` | classifies the selected moment by strcmp against "first", "second" and "third" | C |
| `0x7000b8a640` | calls `f_7000a6d050` then `f_7000a6edc0`, reads byte +`0x28` | I |
| `0x7000b8a6ac` | builds the moment's `"Games_List"` rows: allocates with `f_7000a77fd0` and appends each criteria entry | C |
| `0x7000b8a7e0` | clears the `"Games_List"` panel at +`0xfd0` once its widget lookup succeeds | C |
| `0x7000b8a840` | calls `f_7000a6d050`, `f_7000a6c650`, `f_7000a6cb20` on +`0xfd0` manager | I |
| `0x7000b8a8d0` | builds stack arguments, calls `f_7000a6fd10` and `f_7000a76130` | I |
| `0x7000b8a980` | reads the "TEAMSTATE" "container" "hash" and evaluates the `"has_team"` test | C |
| `0x7000b8aa00` | compares `f_70009b6920` of object +`0xa0` with 4 | I |
| `0x7000b8aa30` | loads the moment by `"mission_id"` from the +`0x698` table and builds its criteria entry | C |
| `0x7000b8abb0` | constructor: vtable from base+`0x250`, clears +`0x98`, +`0xa8`, +`0xb0` | I |
| `0x7000b8abf0` | destructor: releases string at +`0x98`, tail base dtor `f_70007e10f0` | I |
| `0x7000b8ac9c` | deleting destructor: calls `f_7000b8abf0` then frees object | C |
| `0x7000b8acc0` | page-enter slot of the singles-moment page: requires index >= 1, then loads the +`0xfd0` moment and... | C |
| `0x7000b8adac` | page-leave slot: writes the mode word into +`0x1dc` and issues event `0xb9d7` when the index is negative | I |
| `0x7000b8ae0c` | binds the 4-wide `"REWARD%d"` row grid at +`0x18` of the reward list | C |
| `0x7000b8af50` | fills one reward cell (`"item_type"`, "display", "reward", `"use_bar"`) from the +`0x698` moment table | C |
| `0x7000b8b130` | allocates and fills a `0x70`-byte "SINGLES_MOMENT_DATA" record with its "moment" handle and "large_... | C |
| `0x7000b8b298` | returns the page name `"singles_Moment"` (`x0 + 0x4f5`) | C |
| `0x7000b8b2a4` | fills the `0x18`-byte descriptor at `x8` from the +`0x20` array | I |
| `0x7000b8b2c8` | deleting slot on the moment-page helper vtable: tailcalls free | I |
| `0x7000b8b2cc` | hash-slot probe: +`0x18` guard, `f_70008b84b0`/`f_700088fe80`, tail `f_700089b3c0` | I |
| `0x7000b8b358` | slot lookup: null `x1` and +`0xc0` guards, then indirect dispatch through `x1` | I |
| `0x7000b8b3a8` | getter returning the 64-bit field at +`0x18` | I |
| `0x7000b8b3b0` | constant vtable slot returning 1 | I |
| `0x7000b8b3b8` | destructor pair on the last helper vtable: calls `f_700088feb8` then tailcalls `f_70008b8530` | I |
| `0x7000b8b3dc` | virtual-call thunk in vtable `0x70021b5308` slot 2: `x0` = `LD64[x0 + 0x10]` biased by `LD64[x0 + 0x20]`... | I |
| `0x7000b8b3f8` | deleting-destructor thunk for vtable `0x70021b5330` slot 1: tail-calls free | C |
| `0x7000b8b3fc` | string assign slot 2 of vtable `0x70021b5330`: guards on `x3` against the length at +`0x18`, then strle... | C |
| `0x7000b8b644` | string append slot 3 of vtable `0x70021b5330`: `0x18`-sized copy with strlen/memmove after the +`0x18`... | C |
| `0x7000b8b7a4` | getter slot 4 of vtable `0x70021b5330`: returns the field at +`0x18` | I |
| `0x7000b8b7ac` | constant virtual slot 5 of vtable `0x70021b5330`: returns 2 | I |
| `0x7000b8b7b4` | destructor slot 1 of vtable `0x70021b5370`: calls `f_7001541118` on the object and returns | I |
| `0x7000b8b7d8` | virtual-call thunk in vtable `0x70021b5370` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]`,... | I |
| `0x7000b8b7f4` | allocates `0x20` bytes and fills them with the table address `x8`+`0x360`+`0x10` plus two words from `x19`... | I |
| `0x7000b8b838` | equality compare slot 4 of vtable `0x70021b5370`: matches the +0x8 pointers and the +`0x10` pair, ret... | I |
| `0x7000b8b880` | thunk that tail-calls `f_7000b8b890`, the event poster for SELECTED_GROUP | C |
| `0x7000b8b890` | writes the SELECTED_GROUP event fields out of +`0x77c` and +`0x734` and clears +`0x28` before the f_700... | C |
| `0x7000b8b968` | reads key 'display' via `f_7000b8c280` behind manager +`0xfd0` | C |
| `0x7000b8b9d8` | reads 'SinglesChecksum' via `f_7000a68398` from manager +`0xfd0` | C |
| `0x7000b8ba2c` | GroupList setup: calls the display filler `f_7000b8c280` and the lock_description filler `f_7000b8c3`... | C |
| `0x7000b8baac` | GroupList lookup: runs `f_700088e520` then `f_700089de28` with the key at `x1`+`0xd25` and returns 0 | C |
| `0x7000b8bb0c` | reads 'lock_description' then 'display' key 2 for object +`0xb8` | C |
| `0x7000b8bb54` | ORs byte +`0x98` with global +`0x5f0` byte, clears the global | I |
| `0x7000b8bb78` | sets byte +`0xb2` to 1 on manager at +`0xfd0` | I |
| `0x7000b8bb98` | checks the Checksum/value pair against the stored singles checksum with memcmp, `f_7000a68770` and... | C |
| `0x7000b8bd00` | reads raid_groups out of the SinglesMissionGroups document into the object at +`0xa0` | C |
| `0x7000b8bd78` | loads the group_ids array into +`0xa0`, then refreshes the lock_description rows with `f_7000b8c380` | C |
| `0x7000b8bde0` | the same group_ids load into +`0xa0` followed by the display filler `f_7000b8c280`; 44 lines with 2 t... | C |
| `0x7000b8be70` | loads a SinglesGroupProgress Group entry: group_ids into +`0xa0`, then the group_id and state fields | C |
| `0x7000b8bf78` | constructor: vtable base+`0x4b8`, clears +`0x98`, +`0xa0`, +`0xc0` | I |
| `0x7000b8bfc0` | destructor: frees vector at +`0xb8`, tail base dtor | I |
| `0x7000b8c094` | deleting destructor: calls `f_7000b8bfc0` then frees object | C |
| `0x7000b8c0b8` | reward slot 6 of the singles_Groups class: after `f_70007df4cc` it resolves entry `x1`-1 and stores t... | C |
| `0x7000b8c11c` | slot 7 of vtable `0x70021b54c8`: calls `f_70007df4d0` and, when `x1` is negative, tail-calls `f_7000a68360` | I |
| `0x7000b8c14c` | builds the REWARD%d label for slot 8: copies the 32-bit id at `x1` to the stack and calls `f_7000df0`... | C |
| `0x7000b8c280` | display filler: walks the +`0xb8` vector and writes reward/type/display per REWARD%d row; 4 callers | C |
| `0x7000b8c380` | lock_description filler: writes locked/timed and the texture_large/texture_small names from the +... | C |
| `0x7000b8c590` | accessor slot 4 of vtable `0x70021b54c8`: returns the sub-object at +`0x484` (singles_Groups) | C |
| `0x7000b8c59c` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0x78` (slot... | I |
| `0x7000b8c5c0` | deleting-destructor thunk for vtable `0x70021b5530` slot 1: tail-calls free | C |
| `0x7000b8c5c4` | slot 2 of vtable `0x70021b5530`: `0x18`-byte copy through `f_70008b84b0`/`f_700088fe80`, ends in tail f_7... | I |
| `0x7000b8c650` | slot 3 of vtable `0x70021b5530`: invokes the callback pointer at `x1`+`0xc0` after the null and size ch... | I |
| `0x7000b8c6a0` | getter slot 4 of vtable `0x70021b5530`: returns the field at +`0x18` | I |
| `0x7000b8c6a8` | constant virtual slot 5 of vtable `0x70021b5530`: returns 1 | I |
| `0x7000b8c6b0` | slot 1 of vtable `0x70021b5570`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b8c6d4` | virtual-call thunk in vtable `0x70021b5570` slot 2: adjusts `x0` by +`0x10` plus the +`0x20` bias, then d... | I |
| `0x7000b8c6f0` | deleting-destructor thunk for vtable `0x70021b5598` slot 1: tail-calls free | C |
| `0x7000b8c6f4` | string assign slot 2 of vtable `0x70021b5598`: +`0x18` length guard then strlen/memmove, 163 lines | C |
| `0x7000b8c93c` | string append slot 3 of vtable `0x70021b5598`: `0x18`-sized copy with strlen/memmove, 103 lines | C |
| `0x7000b8ca9c` | getter slot 4 of vtable `0x70021b5598`: returns the field at +`0x18` | I |
| `0x7000b8caa4` | constant virtual slot 5 of vtable `0x70021b5598`: returns 2 | I |
| `0x7000b8caac` | destructor slot 1 of vtable `0x70021b55d8`: calls `f_7001541118` and returns | I |
| `0x7000b8cad0` | virtual-call thunk in vtable `0x70021b55d8` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]` | I |
| `0x7000b8caec` | allocates `0x20` bytes holding the address `x8`+`0x5c8`+`0x10` and two words from `x19` (slot 3 of vtable 0... | I |
| `0x7000b8cb30` | equality compare slot 4 of vtable `0x70021b55d8`: +0x8 pointers and the +`0x10` pair, returns 1 or 0 | I |
| `0x7000b8cb70` | thunk that tail-calls `f_7000b8cb80`, the event poster for SET_COMPLETED_REWARD_INDEX | C |
| `0x7000b8cb80` | fills the SET_COMPLETED_REWARD_INDEX event with SELECTED_SET, SET_REWARDHASH and SET_REWARDCOUNT... | C |
| `0x7000b8cca0` | reads 'use_bar' and 'throw_hand' fields behind manager +`0xfd0` | C |
| `0x7000b8cd20` | compares +`0x48` of `f_7000a6f894` result with 1 | I |
| `0x7000b8cd68` | Set_List refresh: drops index 3 of the +`0x698` list, then re-fills the successful_moments and use_... | C |
| `0x7000b8ce00` | Set_List lookup by the key at `x1`+`0xfa9` through `f_700088e520`/`f_700089de28`, returns 0 | C |
| `0x7000b8ce60` | writes index 3 into array at +`0x98` via `f_7000a70440` | C |
| `0x7000b8ceac` | tests byte +`0xb0` and copies `x0`+`0xb1` through +`0xc0` | I |
| `0x7000b8cf5c` | returns whether +`0x138` of manager at +`0xfd0` is nonzero | I |
| `0x7000b8cf84` | loads the set_ids array from the list at +`0xb0`/+`0xc0` and refreshes the use_bar rows | C |
| `0x7000b8d020` | parses the Situation record (balls, version, inning, inningIsTop, data) into the game state; 256... | C |
| `0x7000b8d3b4` | constructor: vtable base+`0xc0`, clears +`0x98` through +`0xe0` | I |
| `0x7000b8d410` | destructor: passes +`0xd8` to `f_70008d8f78`, then base dtor | I |
| `0x7000b8d4ec` | deleting destructor: calls `f_7000b8d410` then frees object | C |
| `0x7000b8d510` | reward slot 6 of the singles_Sets class: after `f_70007df4cc` it refreshes the successful_moments r... | C |
| `0x7000b8d570` | successful_moments filler: writes the completed, timed, time_text, throw_hand and bat_hand rows f... | C |
| `0x7000b8d840` | slot 7 of vtable `0x70021b56e8`: reduced to a tail call of `f_70007df4d0` with 3 unreachable trap sites | I |
| `0x7000b8d850` | builds the REWARD%d label for slot 8 of the singles_Sets class: id at `x1` copied to the stack, cou... | C |
| `0x7000b8daa0` | use_bar filler: writes earned/total and the display row per REWARD%d entry from the +`0x98` list | C |
| `0x7000b8dc04` | reads throw_hand and bat_hand from the DATA_ITEM_PLAYER record behind the +`0x698` list head | C |
| `0x7000b8dce0` | use_bar builder, 265 lines: walks the +`0xfd0` list writing reward/type/display for each REWARD%d row | C |
| `0x7000b8e0a4` | accessor slot 4 of vtable `0x70021b56e8`: returns the sub-object at +`0xa98` (singles_Sets) | C |
| `0x7000b8e0b0` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0xd0` (slot... | I |
| `0x7000b8e0d4` | deleting-destructor thunk for vtable `0x70021b5750` slot 1: tail-calls free | C |
| `0x7000b8e0d8` | slot 2 of vtable `0x70021b5750`: guarded `0x18`-byte copy through `f_70008b84b0`/`f_700088fe80`, tail f_7... | I |
| `0x7000b8e164` | slot 3 of vtable `0x70021b5750`: calls the callback at `x1`+`0xc0` once `x1`, its +`0xc0` field and the +0x... | I |
| `0x7000b8e1b4` | getter slot 4 of vtable `0x70021b5750`: returns the field at +`0x18` | I |
| `0x7000b8e1bc` | constant virtual slot 5 of vtable `0x70021b5750`: returns 1 | I |
| `0x7000b8e1c4` | slot 1 of vtable `0x70021b5790`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b8e1e8` | virtual-call thunk in vtable `0x70021b5790` slot 2: `x0` from +`0x10` plus the +`0x20` bias, then dispatches | I |
| `0x7000b8e204` | deleting-destructor thunk for vtable `0x70021b57b8` slot 1: tail-calls free | C |
| `0x7000b8e208` | string assign slot 2 of vtable `0x70021b57b8`: +`0x18` length guard then strlen/memmove, 163 lines | C |
| `0x7000b8e450` | string append slot 3 of vtable `0x70021b57b8`: `0x18`-sized copy with strlen/memmove, 103 lines | C |
| `0x7000b8e5b0` | getter slot 4 of vtable `0x70021b57b8`: returns the field at +`0x18` | I |
| `0x7000b8e5b8` | constant virtual slot 5 of vtable `0x70021b57b8`: returns 2 | I |
| `0x7000b8e5c0` | destructor slot 1 of vtable `0x70021b57f8`: calls `f_7001541118` on the object | I |
| `0x7000b8e5e4` | virtual-call thunk in vtable `0x70021b57f8` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]` | I |
| `0x7000b8e600` | allocates `0x20` bytes holding the address `x8`+`0x7e8`+`0x10` and two words from `x19` (slot 3 of vtable 0... | I |
| `0x7000b8e644` | equality compare slot 4 of vtable `0x70021b57f8`: +0x8 pointers and the +`0x10` pair, returns 1 or 0 | I |
| `0x7000b8e684` | constructor: stores self+0x8 buffer, vtable base+`0x118`, tail `f_700088e520` | I |
| `0x7000b8e6a8` | assigns from another object with `f_7000b8ea70` and size `0x18` | I |
| `0x7000b8e720` | constructs string container: self+0x8 buffer, vtable base+`0x118` | I |
| `0x7000b8e7c0` | assigns string: frees +`0x28`, allocates with `f_700086fd0c` | C |
| `0x7000b8e8a0` | destroys string: frees pointer +`0x28` via `f_70005b2da0` | C |
| `0x7000b8e918` | constructs temporary then calls `f_7001541118` cleanup | I |
| `0x7000b8e944` | destructor-like: frees +`0x28` then zeroes +0x0 pair | C |
| `0x7000b8e970` | forwards string contents past SSO flag to `f_7000b8e990` | I |
| `0x7000b8e990` | assigns string: strlen, strcpy into buffer, frees old +`0x28` | C |
| `0x7000b8ea70` | copy-assigns container at +0x8, compares size, calls `f_70015410b4` | I |
| `0x7000b8ecb0` | compares string pointer +`0x10` against SSO buffer, calls `f_700086f780` | I |
| `0x7000b8ed30` | network role test: gets the session from `f_70009b6a1c` (+`0x168`) and matches Host/Client with f_700... | C |
| `0x7000b8ee0c` | online session start: tests the 32-bit pair at +`0x98`, then builds the MLB The Show 2026 node and... | C |
| `0x7000b8efb8` | calls `f_70009b6a1c` and `f_70015259e0` on object at +`0x168` | I |
| `0x7000b8efc0` | second Host/Client network role test, same +`0x168` session lookup as `0x7000b8ed30` with the +`0x3ba` key | C |
| `0x7000b8f09c` | queries `f_70008c9d68` after `f_70008e0510`, compares result with 4 | I |
| `0x7000b8f0cc` | constant getter: returns 2 | I |
| `0x7000b8f0d4` | constructor: vtable base+`0x900`, clears +`0x98`, +`0xb8`, +`0xf0` | I |
| `0x7000b8f11c` | deleting destructor: calls `f_7000b8f8a8` then frees object | C |
| `0x7000b8f140` | resets the ol_TournamentStart state: clears +`0x98` and the +`0xa0`/+`0xa1` bytes after `f_70007df4cc` | C |
| `0x7000b8f1b8` | slot 7 of vtable `0x70021b5910`: tail-calls `f_70007df4d0`; 1 trap site | I |
| `0x7000b8f1c0` | fills the Type node from the object `f_70009d5320` returns (+`0x350`), using the fixed count 4; 187 l... | C |
| `0x7000b8f460` | dd_TournamentStart loader: reads eslLeagueId, psnTournamentEventId, eslMatchId, Game Id and Team... | C |
| `0x7000b8f874` | releases object at +`0x100` via virtual call, clears pointer | I |
| `0x7000b8f8a8` | destructor: frees +`0xf8` buffer when flag +`0xe8` set, base dtor | I |
| `0x7000b8f97c` | deleting destructor: calls `f_7000b8f8a8` then frees object | C |
| `0x7000b8f9a0` | accessor slot 4 of vtable `0x70021b5978`: returns the string at +`0x34e` (dd_TournamentStart) | C |
| `0x7000b8f9ac` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0x128` (slot... | I |
| `0x7000b8f9d0` | accessor slot 4 of vtable `0x70021b5910`: returns the string at +`0x3bf` (ol_TournamentStart) | C |
| `0x7000b8f9dc` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0x130` (slot... | I |
| `0x7000b8fa00` | deleting-destructor thunk for vtable `0x70021b59e0` slot 1: tail-calls free | C |
| `0x7000b8fa04` | slot 2 of vtable `0x70021b59e0`: guarded `0x18`-byte copy through `f_70008b84b0`/`f_700088fe80`, tail f_7... | I |
| `0x7000b8fa90` | slot 3 of vtable `0x70021b59e0`: dispatches through the callback at `x1`+`0xc0` after the null and size... | I |
| `0x7000b8fae0` | getter slot 4 of vtable `0x70021b59e0`: returns the field at +`0x18` | I |
| `0x7000b8fae8` | constant virtual slot 5 of vtable `0x70021b59e0`: returns 1 | I |
| `0x7000b8faf0` | slot 1 of vtable `0x70021b5a20`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b8fb14` | virtual-call thunk in vtable `0x70021b5a20` slot 2: `x0` from +`0x10` plus the +`0x20` bias, then dispatches | I |
| `0x7000b8fb30` | deleting-destructor thunk for vtable `0x70021b5a48` slot 1: tail-calls free | C |
| `0x7000b8fb34` | string assign slot 2 of vtable `0x70021b5a48`: +`0x18` length guard then strlen/memmove, 163 lines | C |
| `0x7000b8fd7c` | string append slot 3 of vtable `0x70021b5a48`: `0x18`-sized copy with strlen/memmove, 103 lines | C |
| `0x7000b8fedc` | getter slot 4 of vtable `0x70021b5a48`: returns the field at +`0x18` | I |
| `0x7000b8fee4` | constant virtual slot 5 of vtable `0x70021b5a48`: returns 2 | I |
| `0x7000b8feec` | destructor slot 1 of vtable `0x70021b5a88`: calls `f_7001541118` and returns | I |
| `0x7000b8ff10` | virtual-call thunk in vtable `0x70021b5a88` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]` | I |
| `0x7000b8ff2c` | allocates `0x20` bytes holding the address `x8`+`0xa78`+`0x10` and two words from `x19` (slot 3 of vtable 0... | I |
| `0x7000b8ff70` | equality compare slot 4 of vtable `0x70021b5a88`: +0x8 pointers and the +`0x10` pair, returns 1 or 0 | I |
| `0x7000b8ffb0` | deleting-destructor thunk for vtable `0x70021b5ac0` slot 1: tail-calls free | C |
| `0x7000b8ffb4` | slot 2 of vtable `0x70021b5ac0`: guarded `0x18`-byte copy through `f_70008b84b0`/`f_700088fe80`, tail f_7... | I |
| `0x7000b90040` | slot 3 of vtable `0x70021b5ac0`: dispatches through the callback at `x1`+`0xc0` after the null and size... | I |
| `0x7000b90090` | getter slot 4 of vtable `0x70021b5ac0`: returns the field at +`0x18` | I |
| `0x7000b90098` | constant virtual slot 5 of vtable `0x70021b5ac0`: returns 1 | I |
| `0x7000b900a0` | slot 1 of vtable `0x70021b5b00`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b900c4` | virtual-call thunk in vtable `0x70021b5b00` slot 2: `x0` from +`0x10` plus the +`0x20` bias, then dispatches | I |
| `0x7000b900e0` | deleting-destructor thunk for vtable `0x70021b5b28` slot 1: tail-calls free | C |
| `0x7000b900e4` | string assign slot 2 of vtable `0x70021b5b28`: +`0x18` length guard then strlen/memmove, 163 lines | C |
| `0x7000b9032c` | string append slot 3 of vtable `0x70021b5b28`: `0x18`-sized copy with strlen/memmove, 103 lines | C |
| `0x7000b9048c` | getter slot 4 of vtable `0x70021b5b28`: returns the field at +`0x18` | I |
| `0x7000b90494` | constant virtual slot 5 of vtable `0x70021b5b28`: returns 2 | I |
| `0x7000b9049c` | destructor slot 1 of vtable `0x70021b5b68`: calls `f_7001541118` and returns | I |
| `0x7000b904c0` | virtual-call thunk in vtable `0x70021b5b68` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]` | I |
| `0x7000b904dc` | allocates `0x20` bytes holding the address `x8`+`0xb58`+`0x10` and two words from `x19` (slot 3 of vtable 0... | I |
| `0x7000b90520` | equality compare slot 4 of vtable `0x70021b5b68`: +0x8 pointers and the +`0x10` pair, returns 1 or 0 | I |
| `0x7000b90560` | thunk that tail-calls `f_7000b90570`, the builder of the EXIT_PROMPT dialog event | C |
| `0x7000b90570` | builds the EXIT_PROMPT dialog event with INPUTS, MESSAGE, LAYOUT and TEXTURE fields, then tail f_... | C |
| `0x7000b90608` | constructor: vtable base+`0x158`, tail `f_7000aa617c` with 5 | I |
| `0x7000b90648` | destructor: releases +`0x98` via `f_7000898990`, tail base dtor | I |
| `0x7000b90688` | deleting destructor: calls `f_7000b90648` then frees object | C |
| `0x7000b906ac` | resets the ol_Tutorial widget: clears the +`0xa0` flag byte after `f_70007df4cc` | C |
| `0x7000b906d0` | slot 7 of vtable `0x70021b5ba0`: tail-calls `f_70007df4d0` | I |
| `0x7000b906d4` | slot 8 of the ol_Tutorial class: runs `f_7000aa6248` and on success fires the exit_dd_on_quit callb... | C |
| `0x7000b90808` | accessor slot 4 of vtable `0x70021b5ba0`: returns the string at +`0xb61` (ol_Tutorial) | C |
| `0x7000b90814` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0x168` (slot... | I |
| `0x7000b90838` | constructor: vtable from base+`0xbf8`, clears +`0x98` pair | I |
| `0x7000b90870` | thunk that tail-calls `f_7000b90880`, the JERSEY_ATTRIBUTE_NAME event builder | C |
| `0x7000b90880` | cap/jersey attribute event builder, 573 lines: writes the float constants at +`0x6f0` and the MLB_T... | C |
| `0x7000b91160` | returns the flag byte at +`0xa70` | I |
| `0x7000b91168` | sets byte +`0x770`, clears +`0x774`, calls `f_70016c6714` | I |
| `0x7000b9119c` | attribute colour editor: picks HueVerticalSelector/HueSelector/SatValHorizontalSelector for the a... | C |
| `0x7000b91544` | clears the pointer at +`0x774` and returns 0 | I |
| `0x7000b91554` | returns the byte at +`0x77c` | I |
| `0x7000b9155c` | large setup: reads 16-bit key, calls six f_70016xxxx helpers | I |
| `0x7000b91d9c` | parses atoi of argument and adds it to byte +`0xa9b` | C |
| `0x7000b91e40` | returns the byte at +`0xa9b` | I |
| `0x7000b91e48` | computes +`0xa9b` minus 0xa when above 9, gated by +`0xa70` | I |
| `0x7000b91e68` | returns byte +`0x58` of object at +`0x98` when +`0xa68` set | I |
| `0x7000b91e90` | calls `f_70008ca100` with +`0xa0` subobject and +`0x798` argument | I |
| `0x7000b91ed4` | reads 16-bit key via `f_70008bb110` then calls `f_70008bb4d0` | I |
| `0x7000b91f7c` | returns the 32-bit field at +`0xa6c` | I |
| `0x7000b91f84` | home-side attribute setter: strcmp-gates the key and applies the value through `f_70007abbe4`/f_700... | C |
| `0x7000b92040` | CArenaData colour setter: validates the attribute type and warns through `f_70007adce4` when it is... | C |
| `0x7000b923cc` | parses Color%d keys with atoi and applies each colour to the attribute through `f_7000b96940` | C |
| `0x7000b92514` | adds the UE_Team%d index into the float at +`0x778` and applies the league colour | C |
| `0x7000b925c4` | uniform part switch: jersey, jerseysleeves, jerseynn, pants, battinghelmet and sockshoes route to... | C |
| `0x7000b9291c` | parses editor field with atoi then `f_70007ade84` and `f_7000b97c90` | C |
| `0x7000b92db8` | second uniform part switch (jerseysleeve, pants, battinghelmet) that routes to `f_7000b9869c`; 212... | C |
| `0x7000b930b0` | parses color id, adds atoi into byte +`0x77c`, handles Color names | C |
| `0x7000b93170` | compares editor state +`0xa70` with 0, calls `f_70007adf64` with 0xc | I |
| `0x7000b9330c` | branches on editor bytes +`0xa71` to +`0xa73` and +`0xa99` | I |
| `0x7000b93638` | reads 16-bit key via `f_70008bb110` then calls `f_7000b93170` | I |
| `0x7000b9368c` | returns whether byte +`0xa9a` equals zero | I |
| `0x7000b936a0` | parses atoi argument then calls `f_7000b93170` and `f_70007adf64` | C |
| `0x7000b937b8` | returns 1 when the byte at +`0xa9a` is non-zero | I |
| `0x7000b937c8` | calls `f_70016bee00` and `f_70016c23d0` when +`0xaa0` object exists | I |
| `0x7000b9384c` | if `f_70007accbc` true, calls `f_700076c7e0` with byte +`0xa70` | I |
| `0x7000b9389c` | calls `f_70008d4d70` with byte +`0xa70`, `0x2710` and 1 | I |
| `0x7000b938d8` | returns zero; empty stub with no operations | H |
| `0x7000b938e0` | calls uniform_batting_gloves helper `f_7000b97da0` and returns 0 | C |
| `0x7000b93900` | clears byte +`0xa7b` and fills +`0xa75` with `0x01010101` | I |
| `0x7000b93968` | constructor: vtable base+`0xf78`, memset, fills +`0x798`, calls `f_70016aa518` | I |
| `0x7000b93ae0` | destructor: releases list at +`0x780`, tail base dtor | I |
| `0x7000b93bac` | deleting destructor: calls `f_7000b93ae0` then frees object | C |
| `0x7000b93bd0` | UniformEditor slot 8 command: reads the command word, then the Color op with Home/Away, making 4... | C |
| `0x7000b94f94` | switches on `x1` up to `0x13` via table +`0xd60`, stores +`0x708` | I |
| `0x7000b950e0` | UniformEditor slot 6: builds the HueVerticalSelector/SatValHorizontalSelector/SatValVerticalSelec... | C |
| `0x7000b95a30` | formats FavoriteColorSpriteUE_%d and resolves that sprite through `f_700088e520`/`f_700089de28`, then... | C |
| `0x7000b95b20` | writes the m_pCapColor, m_pJerseyColor and m_pSleeveColor HOME/AWAY colour arrays from their form... | C |
| `0x7000b96940` | updates color when +`0xe0` differs, calls `f_70012fbc20` and `f_700169ead8` | I |
| `0x7000b96a98` | initializes color fields at +`0xab0` and +`0xac8` with `0xff` | I |
| `0x7000b96b50` | the trap-guarded twin of `f_7000b95a30`: formats FavoriteColorSpriteUE_%d, looks it up and applies... | C |
| `0x7000b96c30` | validates color editor state at +`0xa0`, calls `f_70012fcae4` | I |
| `0x7000b96f80` | slot 7 of vtable `0x70021b5f88`: rebuilds the editor list by walking the +`0xb8` chain with `f_70005bf`... | I |
| `0x7000b97b30` | resolves the UE_MLBColor_%d%d pair to a team colour and warns through `f_70007adb74` when the leagu... | C |
| `0x7000b97c90` | reads +`0xa0` object and calls `f_70007adf64`, `f_70016bd060` | I |
| `0x7000b97da0` | uniform JSON writer: emits arena_team_id, uniform_cap, uniform_jersey and uniform_sleeve blocks w... | C |
| `0x7000b98480` | formats an RGB triple as %d,%d,%d, and appends it, gated on the pointer at +`0xa0` | C |
| `0x7000b9869c` | looks up equipment entry via `f_70007adf64` then calls `f_7000b96940` | I |
| `0x7000b986e8` | accessor slot 4 of vtable `0x70021b5f88`: returns the string at +`0x745` (UniformEditor) | C |
| `0x7000b986f4` | writes a `0x18`-byte record at `x8` holding `LD64[x10 + 0x718]` + `0x10` and the word from `x9`+`0x288` (slot... | I |
| `0x7000b98718` | unreachable trap stub, 5 lines, vtable `0x70021b5c08` slot 1: 1 `rt_udf` site and no operations | I |
| `0x7000b9871c` | deleting-destructor thunk for vtable `0x70021b60a0` slot 1: tail-calls free | C |
| `0x7000b98720` | slot 2 of vtable `0x70021b60a0`: guarded `0x18`-byte copy through `f_70008b84b0`/`f_700088fe80`, tail f_7... | I |
| `0x7000b987ac` | slot 3 of vtable `0x70021b60a0`: dispatches through the callback at `x1`+`0xc0` after the null and size... | I |
| `0x7000b987fc` | getter slot 4 of vtable `0x70021b60a0`: returns the field at +`0x18` | I |
| `0x7000b98804` | constant virtual slot 5 of vtable `0x70021b60a0`: returns 1 | I |
| `0x7000b9880c` | slot 1 of vtable `0x70021b60e0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b98830` | virtual-call thunk in vtable `0x70021b60e0` slot 2: `x0` from +`0x10` plus the +`0x20` bias, then dispatches | I |
| `0x7000b9884c` | deleting-destructor thunk for vtable `0x70021b6108` slot 1: tail-calls free | C |
| `0x7000b98850` | string assign slot 2 of vtable `0x70021b6108`: +`0x18` length guard then strlen/memmove, 163 lines | C |
| `0x7000b98a98` | string append slot 3 of vtable `0x70021b6108`: `0x18`-sized copy with strlen/memmove, 103 lines | C |
| `0x7000b98bf8` | getter slot 4 of vtable `0x70021b6108`: returns the field at +`0x18` | I |
| `0x7000b98c00` | constant virtual slot 5 of vtable `0x70021b6108`: returns 2 | I |
| `0x7000b98c08` | destructor slot 1 of vtable `0x70021b6148`: calls `f_7001541118` and returns | I |
| `0x7000b98c2c` | virtual-call thunk in vtable `0x70021b6148` slot 2: `x0` = `LD64[x0 + 0x8]` biased by `LD64[x0 + 0x18]` | I |
| `0x7000b98c48` | allocates `0x20` bytes holding the address `x8`+`0x138`+`0x10` and two words from `x19` (slot 3 of vtable 0... | I |
| `0x7000b98c8c` | equality compare slot 4 of vtable `0x70021b6148`: +0x8 pointers and the +`0x10` pair, returns 1 or 0 | I |
| `0x7000b98cd0` | thunk that tail-calls `f_7000b98ce0`, the PG_REWARD_UPCOMING_XP_TAB panel filler | C |
| `0x7000b98ce0` | fills the PG_REWARD_UPCOMING_XP_TAB panel: PROGRAM_LEVEL, PROGRAM_NEXT_LEVEL, PROGRAM_BAR_PROGRES... | C |
| `0x7000b99064` | constant getter: returns 1 | I |
| `0x7000b9906c` | loads DATA_PG_CURRENT_MISSION out of the DATA_PG missions array and walks to the mission entry | C |
| `0x7000b99144` | reads rewards.reward.vcount from DATA_PG and branches on the pointer at +`0xf58` | C |
| `0x7000b9920c` | follows +`0x318` of singleton `f_70008dc780` into +`0x260` | I |
| `0x7000b99260` | reads the OffenseBest%d and DefenseBest%d stat pairs and compares them through `f_7000aa617c`; 208... | C |
| `0x7000b99534` | resets editor: `f_7000b9d2c0` then `f_70008dc780` and `f_70008e2f4c` | I |
| `0x7000b995f4` | returns true when manager +`0xfd0` exists and `f_70008e0510` nonzero | I |
| `0x7000b99628` | compares `f_7001824b74` of `0x13` with 4 | I |
| `0x7000b9964c` | QuickAction handler: reads action_type and game_mode from the argument block and routes to the Si... | C |
| `0x7000b999cc` | returns 1 when the flag byte at +`0xa4` is zero | I |
| `0x7000b999dc` | sets byte +`0xa4` to 1 when `f_70008c9788` result equals 4 | I |
| `0x7000b99a0c` | sets the flag byte at +`0xa4` to 1 and returns 0 | I |
| `0x7000b99a1c` | tests combined flags at +`0xe8`/+`0xec` and +`0xfc` | I |
| `0x7000b99a30` | returns 1 when the 32-bit field at +`0xfc` holds a positive value | I |
| `0x7000b99a40` | consumes items.item.vcount from LEVELUPS: clears the byte at +`0x30d` and rebuilds the reward entry | C |
| `0x7000b99af0` | increments the counter at +`0x150`, then reads items.item.vcount from LEVELUPS and clears the byte... | C |
| `0x7000b99b80` | reads has_unlimited_reward from DATA_PR with `f_70007dbf20` and returns the parsed value | C |
| `0x7000b99c88` | reads is_featured_program from the DATA_PG program node and returns the parsed value | C |
| `0x7000b99dac` | compares +`0xac` with +`0xb8` and checks pointer +`0xd0` | I |
| `0x7000b99e00` | returns whether +`0xac` is less than +`0xb8` | I |
| `0x7000b99e14` | reads just_completed_program from the DATA_PG program node and returns the parsed value | C |
| `0x7000b99f38` | reads unlimited_tickets_earned and max_bonus_tickets from DATA_PR and applies the ticket bonus | C |
| `0x7000b9a060` | calls UnlimitedRewardsBar helper `f_7000b9d42c` and sets +`0xf8` | C |
| `0x7000b9a0a4` | shows or hides the UnlimitedRewardsBar from has_unlimited_reward in DATA_PR | C |
| `0x7000b9a190` | sets the flag byte at +`0xf8` to 1 and returns 0 | I |
| `0x7000b9a1a0` | sets flag +`0xf9` and byte +`0x30d` on singleton `f_70008dc780` | I |
| `0x7000b9a1d4` | returns byte +`0x2a` of object at +`0xf58` when present | I |
| `0x7000b9a210` | clears byte +`0x30d` on singleton `f_70008dc780` | I |
| `0x7000b9a230` | stores `x8` at +`0x15c` then calls `f_700043d2cc` | I |
| `0x7000b9a28c` | reads +`0x15c`, calls `f_700043d2b0`, writes result back | I |
| `0x7000b9a2bc` | fills the REWARD OPTIONS panel from DATA_PG_CURRENT_REWARD: type_id, quick_sell_price and market_... | C |
| `0x7000b9a47c` | level-up check: tests the result of `f_7000d74ba4` against LEVEL UP/PRESTIGE UP and calls `f_7000b9c`... | C |
| `0x7000b9a5d0` | iterates list at +`0x118` with end +`0x110` calling `f_70008c2508` | I |
| `0x7000b9a680` | when +`0xf8` set, converts +`0xc0` to float and calls `f_7000b9dfb8` | I |
| `0x7000b9a780` | post-game reward parse, 644 lines: reads client_mission_ids, popper_item_ids, item_archetype_id a... | C |
| `0x7000b9b0d4` | probes mission id strings at `x1`+`0x986`, +`0x78c` and +`0xefc` | I |
| `0x7000b9b0dc` | settles tickets_consumed against unlimited_tickets_earned and max_bonus_tickets under the DATA_PR... | C |
| `0x7000b9b190` | packs the arena game summary for upload: uuid, up_post_game, mini_run_id and opp_team_idx into AG... | C |
| `0x7000b9b520` | reads the itemseq_skill_mod_rookie/veteran/allstar entries from the Modes and Skills nodes; 309 l... | C |
| `0x7000b9b98c` | returns zero; empty stub with no operations | H |
| `0x7000b9b9a0` | handles program advance on list +`0x138`, sets Param_Chan9FeedbackInvertPhase | C |
| `0x7000b9ba30` | daily reset: clears the DAILY node through `f_70007df44c` and rebuilds it with `f_70007df6f8`/f_70007... | C |
| `0x7000b9ba88` | builds Missions_Reward_Info from mission_ids and missions_reward_info with snprintf and memcpy; 1... | C |
| `0x7000b9bd14` | constructor: vtable base+`0x5b0`, zeroes +`0x98`, +`0xa0`, +`0xa4`, +`0x7d` | I |
| `0x7000b9bdc0` | destructor: frees list at +`0x110`/+`0x118`, calls `f_7000b1dc9c` | I |
| `0x7000b9bf44` | deleting destructor: calls `f_7000b9bdc0` then frees object | C |
| `0x7000b9bf70` | slot 6 of the ol_UniversalProfile_PostGame widget: zeroes the +`0xfb` byte and the +`0x61` word of th... | C |
| `0x7000b9c110` | slot 7 initialiser: zeroes the counter at +`0x130` and refreshes DATA_PG_CURRENT_MISSION through f_... | C |
| `0x7000b9c260` | picks the CARD_99_%d, CARD_77_%d or CARD_33_%d art for DATA_PG_CURRENT_REWARD from the +`0xfc` index | C |
| `0x7000b9c3a4` | queries `f_70008898c4` then +`0xed8` object, calls `f_70009b6920` | I |
| `0x7000b9c438` | opens the Online ol_UniversalProfile_PostGame screen: looks the widget up by name with strcasecmp... | C |
| `0x7000b9c5ac` | builds ol_UniversalProfile_PostGame request via `f_7000889b88` | C |
| `0x7000b9c5fc` | screen-open helper: strcmp-checks the name ol_UniversalProfile_PostGame and calls `f_700089c840` wi... | C |
| `0x7000b9c690` | slot 8: formats the daily timer text, choosing between the expired and next-daily-ready strings;... | C |
| `0x7000b9ca20` | tears down the UniversalProfileState holder: checks `f_7000aa617c`/`f_7000aa56c0`, then calls f_7000a... | C |
| `0x7000b9ca90` | reads the "program"/"progress"/"goal"/"remaining" progress fields and rebuilds the record, copyin... | C |
| `0x7000b9d2c0` | resets bytes +`0x98`/+`0x9a`, copies +`0x240` to +`0xa8`, dispatches | I |
| `0x7000b9d42c` | finds the "RadialBarFill" element under "UnlimitedRewardsBar" via `f_700088e520` and passes 1 to f_... | C |
| `0x7000b9d54c` | same bar lookup but for "FlatBarFill" under "UnlimitedRewardsBar", then `f_700089e8c4` with `x2` = 1 | C |
| `0x7000b9d670` | second copy of the "RadialBarFill" setup, reached from the same two reward-bar caller sites | C |
| `0x7000b9d794` | returns `x0 + 0x43d`, the `"ol_UniversalProfile_PostGame"` class-name pointer for vtable slot 4 | C |
| `0x7000b9d7a0` | builds a 24-byte descriptor in `x8`: [`x10`+`0x718`]+`0x10` as first word, [`x9`+`0x2f0`] as third | I |
| `0x7000b9d7c4` | destructor thunk for vtable `0x70021b6628` slot 1: tail-calls free on `x0` | C |
| `0x7000b9d7c8` | bounds-checks `x3` against the count at +`0x18`, indexes the `0x18`-stride array at +`0x10` of vtable 0x7... | I |
| `0x7000b9d854` | element accessor with three guards (`x1`, +`0x18` count, [`x1`+`0xc0`]) that dispatches through the eleme... | I |
| `0x7000b9d8a4` | getter for vtable `0x70021b6628` slot 4: returns the 64-bit container size at +`0x18` | I |
| `0x7000b9d8ac` | constant for vtable `0x70021b6628` slot 5: returns 1, the container's type tag | I |
| `0x7000b9d8b4` | slot 1 of vtable `0x70021b6668`: calls `f_700088feb8`, then tail-calls `f_70008b8530` (base teardown ch... | I |
| `0x7000b9d8d8` | adjustor thunk: rebases `x0` to [`x0`+`0x10`] + ([`x0`+`0x20`] >> 1) and dispatches to slot `x4` | I |
| `0x7000b9d8f4` | destructor thunk for vtable `0x70021b6690` slot 1: tail-calls free | C |
| `0x7000b9d8f8` | slot 2: operator new plus `f_70008a8948` when +`0x18` fits | C |
| `0x7000b9d98c` | same guarded element accessor as `0x7000b9d854` but for vtable `0x70021b6690`, calling `f_700089bee0` | I |
| `0x7000b9d9dc` | getter for vtable `0x70021b6690` slot 4: returns the value at +`0x18` | I |
| `0x7000b9d9e4` | constant for vtable `0x70021b6690` slot 5: returns 6, this container's type tag | I |
| `0x7000b9d9ec` | destructor thunk for vtable `0x70021b66d0` slot 1: tail-calls free | C |
| `0x7000b9d9f0` | adjustor thunk for vtable `0x70021b66d0`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x7` | I |
| `0x7000b9da0c` | destructor thunk for vtable `0x70021b66f8` slot 1: tail-calls free | C |
| `0x7000b9da10` | bounds-checks `x3` against +`0x18`, sets `x0` = `0x20` and tail-calls `f_700089ae80` with the [`x1`+`0xc0`] poi... | I |
| `0x7000b9da78` | indexes the 16-byte-element array at +`0x10` by `x3`, reads [`x10`+`0x308`] and calls `f_700089b160` with [... | I |
| `0x7000b9dac8` | getter for vtable `0x70021b66f8` slot 4: returns the value at +`0x18` | I |
| `0x7000b9dad0` | constant for vtable `0x70021b66f8` slot 5: returns 3, this container's type tag | I |
| `0x7000b9dad8` | vtable `0x70021b6738` slot 1: tail-calls the base teardown helper `f_70008b8530` | I |
| `0x7000b9dadc` | adjustor thunk for vtable `0x70021b6738`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x1` | I |
| `0x7000b9daf8` | equality operator for vtable `0x70021b6738` slot 3: compares +0x8 and the 16-byte key at +`0x10`, ret... | I |
| `0x7000b9db38` | destructor thunk for vtable `0x70021b6768` slot 1: tail-calls free | C |
| `0x7000b9db3c` | `std::basic_string` copy-assignment: strlen + memmove into the buffer at +`0x10`, growing it through... | C |
| `0x7000b9dd84` | `std::basic_string` move-assignment counterpart: releases the old buffer with `f_70008dc780` and take... | C |
| `0x7000b9dee4` | getter for vtable `0x70021b6768` slot 4: returns the string length/pointer at +`0x18` | I |
| `0x7000b9deec` | constant for vtable `0x70021b6768` slot 5: returns 2, the string container's tag | I |
| `0x7000b9def4` | slot 1 stub: spills `x0` to the stack, calls `f_7001541118` and returns without touching fields | I |
| `0x7000b9df18` | adjustor thunk for vtable `0x70021b67a8`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x4` | I |
| `0x7000b9df34` | allocates a `0x20`-byte node with `f_7001541064`, installs the vtable at +`0x798` and copies the key at... | I |
| `0x7000b9df78` | equality operator for vtable `0x70021b67a8` slot 4: compares the words at +0x8 and the pair at +`0x10` | I |
| `0x7000b9dfb8` | vector length_error path: adds `0x4c0` to `x0` and hands the "vector" string to the throw helper f_70... | C |
| `0x7000b9dfd0` | plain forwarder: one tail call into `f_7000b9dfe0` | I |
| `0x7000b9dfe0` | writes the `"REWARD_COUNT"`/`"HIGHLIGHT_INDEX"`/`"SELECTED_INDEX"`/`"BUTTON_TAB"` entries of the node at... | C |
| `0x7000b9e100` | fills DATA_RG/DATA_RG_REWARDS/DATA_POSSIBLE_REWARDS from `"program_id"`/`"slot_count"`; sets +`0xa4` =... | C |
| `0x7000b9e49c` | reads the `"program_id"` entry at +`0x7c4` and takes the id from `LD32[x0+0x1b8]` of the object found | C |
| `0x7000b9e500` | setter: stores 4 into the 32-bit field at +`0xb8` and returns 0 | I |
| `0x7000b9e510` | state machine: maps +`0xb8` value 1 to 2, tail `f_7000b9ece0` | I |
| `0x7000b9e53c` | getter: returns the 32-bit field at +`0xb8` (the reward slot count) | I |
| `0x7000b9e544` | reads `"slot_id"` under DATA_SELECTED_REWARD (table at +`0x2ac`) and returns it as an int, 0 when absent | C |
| `0x7000b9e5a0` | walks the DATA_SELECTED_REWARD list by "index" using the count at +`0xb8`, then tail-calls `f_7000b9`... | C |
| `0x7000b9e86c` | constructor: vtable base+`0xaa0`, stores double constants at +`0x98` | I |
| `0x7000b9e8e4` | destructor: releases +`0x128` subobject, tail base dtor `f_70007e10f0` | I |
| `0x7000b9e998` | deleting destructor: calls `f_7000b9e8e4` then frees object | C |
| `0x7000b9e9c0` | ol_RewardGame reset: calls `f_70007df4cc`, zeroes +`0xa8` and clears the vector at +`0x110` | C |
| `0x7000b9eb40` | slot 7: `f_70007df4d0` then `f_7000b9c3a4` when `f_70008898c4` true | I |
| `0x7000b9eb94` | fills the reward-game list: for positive `x2` calls `f_7000df0e34` then `f_7000df0aa0`/`f_7000df0df8`/f_7... | I |
| `0x7000b9ece0` | counts (x118-x110)/8 elements, stores count at +`0xb8` | I |
| `0x7000b9edec` | reads +`0xed8` object, calls `f_70009b6920`, rejects results below 4 | I |
| `0x7000b9ee60` | class factory: strcasecmp against `"ol_RewardGame"` then `f_7000898620`/`f_700089e010` build the instance | C |
| `0x7000b9efd4` | returns the `"ol_RewardGame"` class-name pointer at `x0 + 0x757` (vtable slot 4) | C |
| `0x7000b9efe0` | builds a 24-byte descriptor in `x8` from [`x9`+`0xac0`] and [`x10`+`0x718`]+`0x10` (vtable `0x70021b6880` slot 10) | I |
| `0x7000b9f004` | destructor thunk for vtable `0x70021b68e8` slot 1: tail-calls free | C |
| `0x7000b9f008` | `std::basic_string` copy-assignment for vtable `0x70021b68e8`: strlen + memmove into the buffer at +`0x10` | C |
| `0x7000b9f250` | `std::basic_string` move-assignment for vtable `0x70021b68e8` (slot 3): releases the old buffer with... | C |
| `0x7000b9f3b0` | getter for vtable `0x70021b68e8` slot 4: returns the string length/pointer at +`0x18` | I |
| `0x7000b9f3b8` | constant for vtable `0x70021b68e8` slot 5: returns 2, the string container tag | I |
| `0x7000b9f3c0` | slot 1 stub for vtable `0x70021b6928`: spills `x0`, calls `f_7001541118` and returns | I |
| `0x7000b9f3e4` | adjustor thunk for vtable `0x70021b6928`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x4` | I |
| `0x7000b9f400` | allocates a `0x20`-byte node with `f_7001541064`, installs the vtable at +`0x918` and copies the key at... | I |
| `0x7000b9f444` | equality operator for vtable `0x70021b6928` slot 4: compares +0x8 and the 16-byte key at +`0x10` | I |
| `0x7000b9f484` | destructor thunk for vtable `0x70021b6960` slot 1: tail-calls free | C |
| `0x7000b9f488` | bounds-checks `x3` against the +`0x18` count, indexes the `0x18`-stride array at +`0x10` of vtable `0x7002`... | I |
| `0x7000b9f514` | guarded element accessor for vtable `0x70021b6960`: checks `x1`, +`0x18` count and [`x1`+`0xc0`], then disp... | I |
| `0x7000b9f564` | getter for vtable `0x70021b6960` slot 4: returns the value at +`0x18` | I |
| `0x7000b9f56c` | constant for vtable `0x70021b6960` slot 5: returns 1, the container's type tag | I |
| `0x7000b9f574` | vtable `0x70021b69a0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b9f598` | adjustor thunk for vtable `0x70021b69a0`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x4` | I |
| `0x7000b9f5b4` | destructor thunk for vtable `0x70021b69c8` slot 1: tail-calls free | C |
| `0x7000b9f5b8` | bounds-checks `x3` against +`0x18`, sizes `x0` = `0x20` and tail-calls `f_700089ae80` with [`x1`+`0xc0`] | I |
| `0x7000b9f620` | indexes the 16-byte-element array at +`0x10` by `x3`, reads [`x10`+`0xad8`] and calls `f_700089b160` | I |
| `0x7000b9f670` | getter for vtable `0x70021b69c8` slot 4: returns the value at +`0x18` | I |
| `0x7000b9f678` | constant for vtable `0x70021b69c8` slot 5: returns 3, the container's type tag | I |
| `0x7000b9f680` | vtable `0x70021b6a08` slot 1: tail-calls the base teardown helper `f_70008b8530` | I |
| `0x7000b9f684` | adjustor thunk for vtable `0x70021b6a08`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x1` | I |
| `0x7000b9f6a0` | equality operator for vtable `0x70021b6a08` slot 3: compares the words at +0x8 and the +`0x10` pair | I |
| `0x7000b9f6e0` | vector helper: adds `0x4c0`, calls the throw helper `f_700000e650`, then tail-calls `f_7000b9f6f4` | C |
| `0x7000b9f6f4` | vector length_error throw helper: `x0 + 0x4c0` and the "vector" string go to `f_700000e650`; two trap... | C |
| `0x7000b9f710` | plain forwarder: one tail call into `f_7000b9f720` | I |
| `0x7000b9f720` | writes `"CUR_INDEX"`/`"ITEM_PREVIEW"`/`"ITEM_TYPE"`/`"ITEM_FAVOR"`/`"ITEM_STATUS"`/`"HIGHLIGHT_TAB"` plus a f... | C |
| `0x7000b9fa70` | CVaultView::PlayerCreationList setup: writes the "page"/`"per_page"`/`"player_id"` search options int... | C |
| `0x7000b9fec0` | writes the "uuid" key at +`0xb91` from the id at +`0x560` and the index at +`0x558` | C |
| `0x7000b9ff60` | same "uuid" write as `0x7000b9fec0` but sourced from `x0`'s +`0x560` field, plus the +`0xfdd` table | C |
| `0x7000b9ffe8` | writes `"player_creation_id"`/"uuid"/"rating" for one creation record via `f_7000a14360`/`f_7000a14e70` | C |
| `0x7000ba0084` | parses the per-record `"player_creation[%d].player_id"` and player_creation[%d].id fields into the... | C |
| `0x7000ba02e4` | face-scan response: reads "uuid"/`"data_bin_url"`/`"logo_bmp_url"`, logs each and sets +`0x21f0` = 1 | C |
| `0x7000ba0548` | upload-complete handler: reads "UUID"/`"UPLOAD_SUCCESS"`/`"np_account_id"`/"PLAYER" and finishes the... | C |
| `0x7000ba09a0` | reads `"face_scans"`/`"face_scan"`/`"data_url"` out of the reply and logs the URL it received | C |
| `0x7000ba0ae0` | looks up the `"VAULT_UPLOAD"` table at +`0x77d` and calls `f_70008be208` when the entry exists | C |
| `0x7000ba0b38` | reads 16-bit value via `f_70008bb110` and inverts zero test | I |
| `0x7000ba0b74` | calls `f_7000ba6950` and returns 2 or 0 | I |
| `0x7000ba0b94` | frees +`0x21d0` payload buffer, resets via `f_7000d74ba4` | C |
| `0x7000ba0c10` | sets byte on +`0x348` object then returns 2 or 0 | I |
| `0x7000ba0c40` | stores payload size at +`0x21dc` and logs Payload size RAW | C |
| `0x7000ba0cf8` | clears +`0x21d0` buffer pointer and a trailing byte | C |
| `0x7000ba0d78` | reads 16-bit key via `f_70008bb110` and stores it at +`0x558` | I |
| `0x7000ba0db8` | setter: zeroes the 32-bit field at +`0x558` and returns 0 | I |
| `0x7000ba0dc4` | stores atoi of argument at +`0x564` | C |
| `0x7000ba0e10` | logs preview download error with index +`0x558`, moves focus | C |
| `0x7000ba0e90` | drives text-entry state at +`0x2160`, calls `f_7000ba723c` | I |
| `0x7000ba103c` | formats text with snprintf for entry at +`0x2160` | C |
| `0x7000ba1190` | parses the "VAULT_SEARCH_OPTIONS" block, dispatching on "SLIDER"/"ROSTER"/"PLAYER"/"LOGO"/"STADIU... | C |
| `0x7000ba173c` | getter: returns the 32-bit creation type at +`0x540` | I |
| `0x7000ba1744` | compares +`0x548` with +`0x1a0` of `f_70008dc780` singleton | I |
| `0x7000ba1770` | writes PLAYER_CREATION[%d].PLAYER_ID from the index at +`0x558` through the VAULTD table helpers | C |
| `0x7000ba17f0` | parses `"total_pages"` with atoi and stores the page count through the VAULTD table | C |
| `0x7000ba1914` | logs the "Vita Has finished or is not Auto Saving anymore yay!!!!!" message through `f_7001539c80` | C |
| `0x7000ba1940` | loops over PLAYER_CREATION.VCOUNT, reads PLAYER_CREATION[%d].UUID and calls `f_7000ba62b4` per index | C |
| `0x7000ba2150` | reads the `"VAULT_SEARCH_OPTIONS"` value at +`0xb60` and returns 1 when found, else logs the missing... | C |
| `0x7000ba2220` | same `"VAULT_SEARCH_OPTIONS"` read at +`0xb60` but returns 0 after reporting the missing option | C |
| `0x7000ba228c` | reads `"VAULT_SEARCH_OPTIONS"` and copies [`x19`+`0xe0`] into the sub-object at +`0x2148` | C |
| `0x7000ba2358` | stores atoi of argument at +`0x5d0` | C |
| `0x7000ba238c` | getter: returns the 32-bit field at +`0x5d0` | I |
| `0x7000ba2394` | parses atoi and adds it to dword +`0x550` | C |
| `0x7000ba23e0` | reads the `"VAULT_SEARCH_OPTIONS"` value at +`0xb60` and returns 0, calling `f_70008be280` only on a miss | C |
| `0x7000ba2450` | sleeps 500 microseconds per pass while advancing paging at +`0x100` | C |
| `0x7000ba269c` | setter: stores 1 into the flag byte at +`0x5d4` and returns 0 | I |
| `0x7000ba26ac` | getter: returns the flag byte at +`0x21ec` | I |
| `0x7000ba26b8` | setter: stores 1 into the flag byte at +`0x21ec` and returns 0 | I |
| `0x7000ba26cc` | CVaultView::DoUpload: creates the transaction via `f_70009b6ad8`, stores it at +`0x2200` and logs eac... | C |
| `0x7000ba2e20` | returns flag from state +`0x21f0` while passing `x1`+`0xd2f` and 0xd | I |
| `0x7000ba2e28` | logs the upload result from +`0x21f0` and returns 1 when that field is non-zero | C |
| `0x7000ba2e64` | sets flag at +`0x2291` then tests byte +`0x2298` | I |
| `0x7000ba2e6c` | debug face scan: sets the byte at +`0x2291`, drives `f_7000ba7d00` and returns 1000 (`0x3e8`) as a delay | C |
| `0x7000ba2f94` | polls the debug face-scan upload, logging IsComplete/GetStatusCode/GetResultCode from the transac... | I |
| `0x7000ba31e0` | sets flag +`0x2291` then branches on byte +`0x22f8`, clears halfword | I |
| `0x7000ba3218` | unpacks the downloaded face_scan zip (csv/jpg/mtl/obj) into the object at +`0x2310` and reports "Zi... | C |
| `0x7000ba34ec` | writes PLAYER_CREATION[%d].platform_id/.platform from the platform string via `f_700153a4d0` (XBLWEB) | C |
| `0x7000ba372c` | formats the PLAYER_CREATION[%d] PLAYER_ID/ID/USERNAME/NAME records with sprintf into the VAULTD save | C |
| `0x7000ba3ab0` | loads the "DescriptionText" widget's text into the string at +`0x10`, skipping when the +1 byte is 1 | C |
| `0x7000ba3e50` | same text load for the `"T_SLNameEntry"` widget: strlen/memmove copy after the +1 byte early-out | C |
| `0x7000ba41e4` | stores atoi of argument at +`0x544` and clears +`0x570` | C |
| `0x7000ba4214` | creation-type dispatch: maps `"CREATION_TYPE"` plus PLAYER_TYPE/LOGO_TYPE/SLIDER_TYPE/ROSTER_TYPE/S... | C |
| `0x7000ba45cc` | destructor: frees buffers then tail-calls itself on `x0`-`0x98` | I |
| `0x7000ba4bb8` | subobject destructor thunk: adjusts this by -`0x98` and tail-calls the destructor `f_7000ba45cc` | I |
| `0x7000ba4bc0` | deleting destructor: calls `f_7000ba45cc` then frees object | C |
| `0x7000ba4be4` | deleting destructor for -`0x98` subobject: `f_7000ba45cc` then free | C |
| `0x7000ba4c0c` | slot 6 SaveUtil handler: frees +`0x21d0` payload, calls `f_70004dda60` | C |
| `0x7000ba4d00` | builds the vault filter/sort option tables ("Name, Online ID", the ALL/NONE lists, `"CRAS_STUB2"`)... | C |
| `0x7000ba54d4` | slot 7: resets keyboard state and frees +`0x21d0` buffer | C |
| `0x7000ba59ec` | ol_Vault slot 8: writes player_creation[%d].position/.role/.favor and PLAYER_CREATION[%d].descrip... | C |
| `0x7000ba61f8` | calls `f_70018a38a0` then `f_70007df500` with stack temp | I |
| `0x7000ba6230` | compares string lengths with strlen and memcmp, logs mismatch | C |
| `0x7000ba62b4` | downloads one index's preview payload and MD5-checks it, logging "Error downloading preview B at... | C |
| `0x7000ba6950` | builds StadiumVault payload from +`0x21d0` buffer and +`0x21dc` size | C |
| `0x7000ba6a18` | releases +`0x21d0` buffer and rebuilds via `f_70016a9f80` | I |
| `0x7000ba6b20` | serialises one vault entry (D_PLAYER_INFO, "PLAYER NAME:%s") into a new[] payload prefixed "Stadi... | C |
| `0x7000ba723c` | finds text input widget, logs failure when not located | C |
| `0x7000ba7468` | second text-input handler, logs failed to locate text input | C |
| `0x7000ba7728` | stores byte `x1` at +`0x21c6` and sets halfword +`0x21c7` | I |
| `0x7000ba7740` | sets bytes at +`0x21c4`, +`0x21c5` and clears +`0x21c8` | I |
| `0x7000ba775c` | invokes virtual method at vtable+0x8 of object +0x8 | I |
| `0x7000ba77bc` | CVaultView::GetDownloadURL: builds the URL from PLAYER_CREATION[%d].player_id/.year and reports t... | C |
| `0x7000ba793c` | empty function, 5 lines: prologue and return only | I |
| `0x7000ba7940` | frees +`0x21d0` buffer and rebuilds via `f_70016a9f80` | I |
| `0x7000ba7ac4` | maps the type at +`0x540` (1..5) to the "PlayerVault-"/"RosterVault-"/"SliderVault-"/"LogoVault-"/"... | C |
| `0x7000ba7c80` | compares string with strlen and memcmp then tail `f_7000ba7d00` | C |
| `0x7000ba7d00` | thread-safe static init with `__cxa_guard`, calls `f_70005485d0` | C |
| `0x7000ba7fc4` | computes strlen then tail-calls `f_70000e38a8` string helper | C |
| `0x7000ba7ff8` | CVaultView::OnReceive logging: prints the OnReceive banner and the per-field status lines via f_7... | C |
| `0x7000ba812c` | thunk: adjusts this by -`0x98` and tail-calls the OnReceive logger `f_7000ba7ff8` | I |
| `0x7000ba8134` | returns the `"ol_Vault"` class-name pointer at `x0 + 0xa6f` (vtable slot 4) | C |
| `0x7000ba8140` | builds a 24-byte descriptor in `x8` from [`x9`+`0x450`] and [`x10`+`0x718`]+`0x10` (vtable `0x70021b6f50` slot 10) | I |
| `0x7000ba8164` | destructor thunk for vtable `0x70021b6a38` slot 1: tail-calls free | C |
| `0x7000ba8168` | empty function, 5 lines: prologue and return only (vtable `0x70021b6a38` slot 2) | I |
| `0x7000ba816c` | constant: returns `0x17` (23) for vtable `0x70021b6a38` slot 3 | I |
| `0x7000ba8174` | returns the "VaultPoolClient" class-name pointer at `x0 + 0x8c` | C |
| `0x7000ba8180` | destructor thunk for vtable `0x70021b6fe8` slot 1: tail-calls free | C |
| `0x7000ba8184` | `std::basic_string` copy-assignment for vtable `0x70021b6fe8`: strlen + memmove into the buffer at +`0x10` | C |
| `0x7000ba83cc` | `std::basic_string` move-assignment for vtable `0x70021b6fe8` (slot 3): releases the old buffer with... | C |
| `0x7000ba852c` | getter for vtable `0x70021b6fe8` slot 4: returns the string length/pointer at +`0x18` | I |
| `0x7000ba8534` | constant for vtable `0x70021b6fe8` slot 5: returns 2, the string container tag | I |
| `0x7000ba853c` | slot 1 stub for vtable `0x70021b7028`: spills `x0`, calls `f_7001541118` and returns | I |
| `0x7000ba8560` | adjustor thunk for vtable `0x70021b7028`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x4` | I |
| `0x7000ba857c` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable pointer from +`0x18` | I |
| `0x7000ba85c0` | equality operator for vtable `0x70021b7028` slot 4: compares +0x8 and the 16-byte key at +`0x10` | I |
| `0x7000ba8600` | destructor thunk for vtable `0x70021b7060` slot 1: tail-calls free | C |
| `0x7000ba8604` | bounds-checks `x3` against the +`0x18` count, indexes the `0x18`-stride array at +`0x10` of vtable `0x7002`... | I |
| `0x7000ba8690` | guarded element accessor for vtable `0x70021b7060`: checks `x1`, +`0x18` count and [`x1`+`0xc0`], then disp... | I |
| `0x7000ba86e0` | getter for vtable `0x70021b7060` slot 4: returns the value at +`0x18` | I |
| `0x7000ba86e8` | constant for vtable `0x70021b7060` slot 5: returns 1, the container's type tag | I |
| `0x7000ba86f0` | vtable `0x70021b70a0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ba8714` | adjustor thunk for vtable `0x70021b70a0`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x4` | I |
| `0x7000ba8730` | destructor thunk for vtable `0x70021b70c8` slot 1: tail-calls free | C |
| `0x7000ba8734` | slot 2: operator new plus `f_70008a8948` when +`0x18` fits | C |
| `0x7000ba87c8` | same guarded element accessor as `0x7000b9d98c` but for vtable `0x70021b70c8`, calling `f_700089bee0` | I |
| `0x7000ba8818` | getter for vtable `0x70021b70c8` slot 4: returns the value at +`0x18` | I |
| `0x7000ba8820` | constant for vtable `0x70021b70c8` slot 5: returns 6, this container's type tag | I |
| `0x7000ba8828` | destructor thunk for vtable `0x70021b7108` slot 1: tail-calls free | C |
| `0x7000ba882c` | adjustor thunk for vtable `0x70021b7108`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x7` | I |
| `0x7000ba8848` | destructor thunk for vtable `0x70021b7130` slot 1: tail-calls free | C |
| `0x7000ba884c` | slot 2: operator new and `f_70008a8948` with `f_700089c1a0` vtable | C |
| `0x7000ba88e0` | indexes a `0x18`-stride array at +`0x10` with `x3`, calls `f_700089c2a0`, then dispatches through [`x1`+`0xc0`] | I |
| `0x7000ba8928` | getter for vtable `0x70021b7130` slot 4: returns the value at +`0x18` | I |
| `0x7000ba8930` | constant for vtable `0x70021b7130` slot 5: returns 4, this container's type tag | I |
| `0x7000ba8938` | destructor thunk for vtable `0x70021b7170` slot 1: tail-calls free | C |
| `0x7000ba893c` | adjustor thunk for vtable `0x70021b7170`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x2` | I |
| `0x7000ba8958` | slot 1 stub for vtable `0x70021b7198`: spills `x0`, calls `f_7001541118` and returns | I |
| `0x7000ba897c` | adjustor thunk that masks `x1` to a bool before dispatching to slot `x4` of the rebased object | I |
| `0x7000ba899c` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable pointer from +`0x188` | I |
| `0x7000ba89e0` | equality operator for vtable `0x70021b7198` slot 4: compares +0x8 and the 16-byte key at +`0x10` | I |
| `0x7000ba8a20` | slot 1 stub for vtable `0x70021b71d0`: spills `x0`, calls `f_7001541118` and returns | I |
| `0x7000ba8a44` | adjustor thunk for vtable `0x70021b71d0`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x4` | I |
| `0x7000ba8a60` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable pointer from +`0x1c0` | I |
| `0x7000ba8aa4` | equality operator for vtable `0x70021b71d0` slot 4 on +0x8 and the +`0x10` pair; three unreachable tr... | I |
| `0x7000ba8af0` | plain forwarder: one tail call into `f_7000ba8b00` | I |
| `0x7000ba8b00` | writes the "ROOMDESC" property into the packet at [`x1`+`0x4e8`] and sets its 16-bit flag at +`0x16` to 1 | C |
| `0x7000ba8bac` | writes "page" under SERVICE_LIST, passing the counter at +`0xa0` incremented by one | C |
| `0x7000ba8c10` | reads SERVICE_LIST lobby_channels and builds the GameRoomTable filter from min_skill/max_skill/pl... | C |
| `0x7000ba8d20` | resets the lobby-channel list at +`0x98` and parses LOBBY_CHANNELS.LOBBY_CHANNEL[%d] entries | C |
| `0x7000ba8df4` | reads `"lobby_channels.page"`/`"lobby_channels.total_pages"` and returns 2 when the page entry is absent | C |
| `0x7000ba8eb4` | reads `"lobby_channels.page"` and stores the parsed page number into the 32-bit field at +`0xa0` | C |
| `0x7000ba8f40` | reads the "name" field of the channel object at +`0x98` and copies it into the string at `x1` | C |
| `0x7000ba90c0` | constructor: vtable base+`0x2b0`, clears +`0x98` and +`0xa0` | I |
| `0x7000ba90f8` | tail-calls the ol_GameRoomList base destructor `f_70007e10f0` (vtable slot 0) | C |
| `0x7000ba90fc` | deleting destructor: calls `f_7000ba90f8` then frees object | C |
| `0x7000ba9120` | ol_GameRoomList slot 8: parses the "description" field of the packet at [`x1`+`0x4e8`] via `f_7000df0aa0` | C |
| `0x7000ba9214` | on "CHATROOM ACTIVATED": resets +`0x98` and the +`0xa0` counter, then logs the message | C |
| `0x7000ba9248` | on "CHATROOM DEACTIVATED": zeroes +`0x98` and +`0xa0`, logs, then tail-calls `f_70007df4d0` | C |
| `0x7000ba9288` | returns the `"ol_GameRoomList"` class-name pointer at `x0 + 0xc16` (vtable slot 4) | C |
| `0x7000ba9294` | builds a 24-byte descriptor in `x8` from [`x9`+`0x4f0`] and [`x10`+`0x718`]+`0x10` (vtable `0x70021b72c0` slot 10) | I |
| `0x7000ba92b8` | destructor thunk for vtable `0x70021b7328` slot 1: tail-calls free | C |
| `0x7000ba92bc` | `std::basic_string` copy-assignment for vtable `0x70021b7328`: strlen + memmove into the buffer at +`0x10` | C |
| `0x7000ba9504` | `std::basic_string` move-assignment for vtable `0x70021b7328` (slot 3): releases the old buffer with... | C |
| `0x7000ba9664` | getter for vtable `0x70021b7328` slot 4: returns the string length/pointer at +`0x18` | I |
| `0x7000ba966c` | constant for vtable `0x70021b7328` slot 5: returns 2, the string container tag | I |
| `0x7000ba9674` | slot 1 stub for vtable `0x70021b7368`: spills `x0`, calls `f_7001541118` and returns | I |
| `0x7000ba9698` | adjustor thunk for vtable `0x70021b7368`: rebases via [`x0`+0x8]/[`x0`+`0x18`] and dispatches to slot `x4` | I |
| `0x7000ba96b4` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable pointer from +`0x358` | I |
| `0x7000ba96f8` | equality operator for vtable `0x70021b7368` slot 4: compares +0x8 and the 16-byte key at +`0x10` | I |
| `0x7000ba9738` | destructor thunk for vtable `0x70021b73a0` slot 1: tail-calls free | C |
| `0x7000ba973c` | bounds-checks `x3` against the +`0x18` count, indexes the `0x18`-stride array at +`0x10` of vtable `0x7002`... | I |
| `0x7000ba97c8` | guarded element accessor for vtable `0x70021b73a0`: checks `x1`, +`0x18` count and [`x1`+`0xc0`], then disp... | I |
| `0x7000ba9818` | getter for vtable `0x70021b73a0` slot 4: returns the value at +`0x18` | I |
| `0x7000ba9820` | constant for vtable `0x70021b73a0` slot 5: returns 1, the container's type tag | I |
| `0x7000ba9828` | vtable `0x70021b73e0` slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ba984c` | adjustor thunk for vtable `0x70021b73e0`: rebases via [`x0`+`0x10`]/[`x0`+`0x20`] and dispatches to slot `x4` | I |
| `0x7000ba9868` | widget lookup for "StadiumSelect": `f_700088e520` finds it, then `f_70008a1448`/`f_70007de56c`/`f_7000c8`... | C |
| `0x7000ba98fc` | parses the home/away answer: strcmp against "Away"/"Home", then `f_7000c7de3c` or `f_7000c7e240` | C |
| `0x7000ba998c` | reads 16-bit key via `f_70008bb110` then calls `f_7000c7e004` | I |
| `0x7000ba99e8` | same key read path: `f_70008bb110` then `f_7000c7e004` with `x4`=0 | I |
| `0x7000ba9a44` | queries `f_700088e520` then runs large `f_700089aa98` path | I |
| `0x7000ba9ab8` | builds the `"TS_CONTROLLER_M%d"` and `"P%d_%s_BOT_TO_MID"`/`"P%d_%s_%s_TO_MID"` names with snprintf for... | C |
| `0x7000ba9fcc` | home/away arrow handler: branches on the byte at +`0xf08` and compares "AWAY"/"HOME" to pick the ar... | C |
| `0x7000baa3e8` | hides the controller arrows: strcasecmp/atoi on "AWAY"/"HOME", then `f_7000bae19c` (Hide_Controller... | C |
| `0x7000baa4f0` | finds the `"TS_CONTROLLER_M%d"` widget with snprintf + `f_700088e520` and rebuilds its arrow graphics | C |
| `0x7000baa798` | strcmp's the string at `x1`+`0x804` and formats a `"TS_OptionsScroller%s"` widget name with snprintf | C |
| `0x7000baa918` | returns whether +`0xc0` of `f_70008dc780` singleton equals 1 | I |
| `0x7000baa940` | sets config values via `f_7001824c18` for ids `0x15`, `0x37`, `0x38` | I |
| `0x7000baa978` | forwards widget at +`0x8b8` with index 2 to `f_7000bae6b0` | I |
| `0x7000baa99c` | forwards widget at +`0x8c8` with index 2 to `f_7000bae6b0` | I |
| `0x7000baa9c0` | forwards widget at +`0x8d8` with index 2 to `f_7000bae6b0` | I |
| `0x7000baa9e4` | forwards widget at +`0x8e8` with index 2 to `f_7000bae6b0` | I |
| `0x7000baaa10` | parses atoi then updates widget via `f_7000bae954` and `f_70008e16f0` | C |
| `0x7000baab64` | parses `x3` with atoi, bounds-checks it, returns table entry | C |
| `0x7000baabc0` | parses `x3` with atoi then drives five layout helpers, 309 more ops | C |
| `0x7000bab044` | checks manager field +`0x18c` equals 1, calls `f_70008e04b0` and `f_70007ae688` | I |
| `0x7000bab124` | tests manager field +`0x18c`, then property get and set calls | I |
| `0x7000bab1ac` | zeroes a local, tests `f_7000aa60e4`, calls `f_7000bae050` and `f_7000baeb1c` | I |
| `0x7000bab298` | parses `x3` with atoi, bounds-checks 1..N, calls `f_7000bad898` | C |
| `0x7000bab324` | checks manager field +`0x18c`, calls `f_70007c8da0` and `f_7000baed14` | I |
| `0x7000bab4e0` | builds upload record, null-checks `x2`, calls `f_700185bf60` and tests result | I |
| `0x7000bab8ac` | reads property 1, calls `f_70007a50c0`(2,1), returns 2 | I |
| `0x7000bab8e8` | tests the button/controller ids `0x13` and 0x1 and shows or hides the controller arrows | C |
| `0x7000baba6c` | compares the away/home mode strings and builds the team screen setup; 3 unreachable trap sites | C |
| `0x7000bac070` | walks pointer at this+`0xda8`, null-checks it, calls six helpers | I |
| `0x7000bac41c` | reads 32-bit field at +`0xe90`, computes 1<<(value-5) mask | I |
| `0x7000bac5f0` | reads and advances the int at +`0x5998` of `x0`, then builds the TS_CONTROLLER_TL/TR arrow names | C |
| `0x7000bac6c8` | reads global property `0x13`, returns 1 when it equals 1 | I |
| `0x7000bac7c0` | tests byte at this+`0x599c`, calls six helpers, returns 2 on one path | I |
| `0x7000baca74` | constant stub: returns 2 immediately, 8 bytes of code | I |
| `0x7000baca7c` | validates `x3` string argument then parses it with atoi | C |
| `0x7000bacac4` | strcmp's the string at `x1`+`0x490` against "true" and stores the resulting flag near +`0x59a0` | C |
| `0x7000bacb0c` | reads byte at +`0x59a0`, calls `f_70008e04b0`, sets code `0x13` | I |
| `0x7000bacb50` | case-insensitively matches the mode string at `x1`+`0x111` against the batting/pitching practice name... | C |
| `0x7000bacbc0` | reads property 1 then calls `f_70007a50c0` and `f_7000baede8` | I |
| `0x7000bacc14` | compares argument with string at `x1`+`0x54a` using strcmp | C |
| `0x7000bacc74` | parses `x3` with atoi, checks result above 4, 673 more ops | C |
| `0x7000bacd20` | tail-call thunk into `f_7000bacd30`, the uniform-select table builder | I |
| `0x7000bacd30` | vtable slot 400: writes the HOME_TEAM/AWAY_TEAM uniform table at +`0x98` and tails `f_7000df0950` | C |
| `0x7000bad008` | TeamSelect screen update: builds the home/away option scrollers and makes one indirect virtual call | C |
| `0x7000bad830` | indexes 32-bit array at this+`0x5908`, returns error `0x23` | I |
| `0x7000bad898` | bounds-checks `x1` against 1, indexes table, tail-calls `f_700185c580` | I |
| `0x7000bad9d0` | reads this+`0x5998`, calls `f_7000c9b678`, clears [`x19`+`0x5990`] | I |
| `0x7000badabc` | stores `x9` through pointer at `x8`+`0x418` when `x1` is 0..2 | I |
| `0x7000badae0` | vtable slot 0: stores base subobject pointer at `x0`, tail `f_7000c9b6d4` | I |
| `0x7000badaf4` | deleting destructor: calls `f_7000badae0` then frees the object | I |
| `0x7000badb18` | vtable slot 6: base call, argument dispatch, checks 0x1 bound | I |
| `0x7000baddfc` | frees [`x20`+`0x5938`] when set, via `f_70008b8530` then `f_70009a3edc` | I |
| `0x7000badfec` | returns AND of predicates `f_700088e520` and `f_700089aa98` | I |
| `0x7000bae050` | builds controller-arrow UI: calls `f_700185c420` and five layout helpers | I |
| `0x7000bae19c` | formats the `"P%d_TO_%s_TOP"` home/away label with snprintf and updates the controller arrow names | C |
| `0x7000bae6b0` | parses `x3` with atoi, looks up `f_70005398c0`, calls `f_7000bae954` | C |
| `0x7000bae954` | byte-masks `x1`, calls `f_7000bad898` then five UI helpers | I |
| `0x7000baeb1c` | clears this+`0x5908`, stores `x23` at +`0x58e0`, calls six helpers | I |
| `0x7000baed14` | returns `0x25` unless global property `0x13` equals 5 | I |
| `0x7000baed54` | tail-calls `f_7000bae954` with `x0`=2, `x1`=1 | I |
| `0x7000baede8` | zeroes [`x29`+`0x18`], calls `f_700088e520`, extracts byte by ROR32 24 | I |
| `0x7000baeec0` | bounds-checks index, loads table at +`0x588`, tail-dispatches virtual | I |
| `0x7000baef00` | returns a pointer to the "TeamSelect" name field at `x0`+`0x677` | C |
| `0x7000baef0c` | out-param fill: copies a string built from [`x10`+`0x718`]+`0x10` and a pointer from [`x9`+`0x5b0`] into `x8` | I |
| `0x7000baef30` | deleting-destructor stub: tail-calls free on the object | I |
| `0x7000baef34` | bounds-checks the element count at +`0x18` (stride `0x18`) and tails the element routine `f_700089b3c0` | I |
| `0x7000baefc0` | container element accessor: validates the index and element pointer, then dispatches the element'... | I |
| `0x7000baf010` | getter: returns the 64-bit count/size field at `x0`+`0x18` | I |
| `0x7000baf018` | constant stub: returns 1 | I |
| `0x7000baf020` | runs the base teardown `f_700088feb8`, then tails `f_70008b8530` to release the container storage | I |
| `0x7000baf044` | this-adjusting dispatch thunk: pointer at +`0x10` plus half of +`0x20`, jumps the slot held in `x4` | I |
| `0x7000baf060` | deleting-destructor stub in vtable `0x70021b7970`: tail-calls free | I |
| `0x7000baf064` | second copy of the this-adjust dispatch thunk, for vtable `0x70021b7970`, jumping slot `x4` | I |
| `0x7000baf080` | calls `f_70007dd6ac` then copies three fields into `x19`+`0x50` | I |
| `0x7000baf0e4` | builds two iterators from +`0x680` and +`0xcd0`, dispatches virtual at +0x8 | I |
| `0x7000baf1d4` | stores the base vtable at +`0xa18` into `x0`+0, then dispatches the child's +0x8 slot | I |
| `0x7000baf1fc` | same base-vtable store helper using the +`0x9c8` offset, then dispatches the child's +0x8 slot | I |
| `0x7000baf224` | calls `f_7000baf0e4` then tail-calls `f_70008b8514` | I |
| `0x7000baf248` | looks up the "DiamondDynasty" table key at `x1`+`0xfa5` and tails the object fetch `f_70007e1280` | C |
| `0x7000baf254` | destructor helper: stores the base vtable from +`0x6a0`, releases the +0x8 child, then tail-calls free | I |
| `0x7000baf298` | second copy of that destructor helper: same +`0x6a0` vtable store, child release at +0x8, tail free | I |
| `0x7000baf2dc` | destructor helper using the +`0x698` vtable offset: stores the base table, releases the +0x8 child... | I |
| `0x7000baf320` | second +`0x698` destructor copy: base vtable store, +0x8 child release, tail free | I |
| `0x7000baf364` | indexes the +`0xb80` pointer table by `x0` (up to `0x4f`), adds `0x30d`, falling back to "EMPTY" | C |
| `0x7000baf388` | allocates a `0x28`-byte record with operator new, clears its +`0x15c` halfword and tails registration... | I |
| `0x7000baf4d8` | zeroes a local, tests `f_7000d74ba4`, then runs five calls | I |
| `0x7000baf630` | when [`x0`+`0x180`] equals 1, walks list at [`x20`+`0x7d8`] | I |
| `0x7000baf6ac` | requests a `0x2e8`-byte object from `f_70005e6b40`, returns 1 | I |
| `0x7000baf6dc` | switches on the message ids `0x2e6`/`0x2e7`, zeroes a stack block with memset and calls the matching... | I |
| `0x7000baf838` | GameModesMain_ForBeta destruction path: tears down the child at +`0x168` and frees the object | C |
| `0x7000baf8f4` | vtable slot 2: calls `f_7000baf838` then frees the object | I |
| `0x7000baf918` | null-checks `x0`, zeroes [`x0`], walks list at [`x20`+`0x250`] | I |
| `0x7000baf980` | if the flag check `f_7000ab0188` passes, shows the song callout through `f_7000ab222c` | C |
| `0x7000baf9b0` | same flag check, then runs the other song-callout handler `f_7000ab13b8` | C |
| `0x7000baf9e0` | pushes the title loading screen: checks `f_70007c8498`, builds it with `f_7000aa617c` and matches nam... | C |
| `0x7000bafad0` | builds the title loading screen group name with snprintf and wires the profile-changed and activi... | C |
| `0x7000baffb0` | hashes the NUL-terminated string at `x0` byte by byte | I |
| `0x7000bb0020` | large update: looks up UserSettings then 1253 more ops | C |
| `0x7000bb0918` | large frontend build for the game modes main: creates the HotbarRoot, IconsAndTicker and LoadingS... | C |
| `0x7000bb1a70` | allocates `0x59a8`-byte object, runs `f_7000bad9d0` and `f_7000bdbad8` | C |
| `0x7000bb1b2c` | allocates `0x3e20` bytes, constructs `f_7000ca3ba0`, adds PlayListIcon | C |
| `0x7000bb1cd8` | allocates `0xcf0`-byte object and `0x12b0`-byte part, wires `f_7000ce43c8` | I |
| `0x7000bb1df4` | allocates a `0x98`-byte FileManagementMain screen and pushes it through `f_70007e21d0` | C |
| `0x7000bb1eb4` | if `f_7000bb2604` passes, allocates a `0xa0`-byte ContractNegotiation_Coaches screen and pushes it | C |
| `0x7000bb2338` | allocates `0x5b8` and `0x6d0` objects, then calls `f_7000cdd06c` | I |
| `0x7000bb2490` | builds the TransactionHandbook screen from two allocations (`0x210` and `0x30a8` bytes) and pushes it | C |
| `0x7000bb2604` | allocates `0x3a88`-byte object, calls `f_7000cedcb0` and `f_7000bb1a70` | I |
| `0x7000bb26d8` | empty function, 5 lines: prologue and return only (game modes main slot 49) | I |
| `0x7000bb26dc` | maps the game-mode index (5 to 8) to ExperienceSelect, TeamSelect_Career or TeamSelect_Playoffs | C |
| `0x7000bb2974` | posts message `0x2e6` with the handler from `x1`+`0x7e0` and argument 3 through `f_70005e6830` | I |
| `0x7000bb298c` | removes that `0x2e6` handler by tail-calling `f_70005e69d0` with `x0` = `0x2e6` | I |
| `0x7000bb29a0` | tests [`x19`+`0xa38`], then tail-restarts `f_7000bb2eb4` with nulls | I |
| `0x7000bb2a40` | walks the list at +`0xee0` calling a virtual slot per node, then tails the batch routine `f_7000bb2eb4` | I |
| `0x7000bb2ae8` | vtable slot 24: thread-local guard, reads [`x21`+`0xe20`], returns 0 | C |
| `0x7000bb2c80` | vtable slot 25: thread-local guard on [`x22`+`0xe20`], then 302 ops | C |
| `0x7000bb2eb4` | lazily creates the `0x188`-byte object at +`0xe20` under a thread lock, then tails `f_7000573d04` | I |
| `0x7000bb3088` | prepares the +`0xee0` owner with `f_70015246ac`, then adds an entry through `f_7000bb2eb4` | I |
| `0x7000bb313c` | vtable slot 12: thread-local guard, tail-dispatches vtable slot +`0x170` | I |
| `0x7000bb32f0` | clears the +`0x180` counter and, when it was 1, dispatches the virtual slot at +`0x170` | I |
| `0x7000bb3310` | vtable slot 27: thread-local init, compares 64-bit result, returns bool | I |
| `0x7000bb3664` | getter: returns the 64-bit pointer stored at `x8`+`0x160` | I |
| `0x7000bb3674` | duplicate getter for the same +`0x160` pointer, in vtable slot 29 | I |
| `0x7000bb3684` | optional-out getter: writes the +`0x160` pointer through `x1` and returns 1 when it is non-null | I |
| `0x7000bb36b0` | second copy of the optional-out +`0x160` getter, in vtable slot 31 | I |
| `0x7000bb36dc` | if [`x22`+`0xa38`] set, allocates with operator new and calls `f_7000baf388` | C |
| `0x7000bb3740` | zeroes a stack local, calls `f_7000aa60e4`, returns its predicate | I |
| `0x7000bb3798` | enters the front-end loop and launches the game from the game modes main screen | C |
| `0x7000bb3a38` | per-frame update: runs the Method_Update helper and refreshes the UniversalProfileState page at +... | C |
| `0x7000bb3bd4` | reads [`x8`+`0xd58`], calls `f_70009b6a1c` and `f_70009d5320` | I |
| `0x7000bb3e10` | thread-local guard on [`x21`+`0xe20`], calls `f_70009b6ad8` then helpers | I |
| `0x7000bb41f0` | big handler: thread-local guard then `f_70016c66a4` and `f_7000aa6ff4` | I |
| `0x7000bb47d8` | logs the demo away/home team pair and starts the demo match through `f_7000baf9e0` | C |
| `0x7000bb4980` | exits the front-end loop: unregisters the profile state and online icon children and kicks the ha... | C |
| `0x7000bb4f24` | vtable slot 6: walks [`x20`+`0xd98`] list, virtual dispatch, long body | I |
| `0x7000bb50cc` | empty function, 5 lines: prologue and return only (game modes main slot 7) | I |
| `0x7000bb50d0` | zeroes a path buffer with memset then snprintf's the frontend screen path, expanding $(PLATFORM) | C |
| `0x7000bb5128` | pure tail-call thunk to `f_7000aa66b0`, slot 33 of the game modes main vtable | I |
| `0x7000bb512c` | registers the coach/contract column getters on +`0x148` (acquisitiontype, coachgrade, coachtype, co... | C |
| `0x7000bb527c` | runs the whole column callback sequence (`f_7000c9d340` through `f_7000c9ec68`) and tails `f_7000c9e120` | I |
| `0x7000bb5320` | dispatches the selected online mode (home run derby or challenge of the week) and then starts the... | C |
| `0x7000bb5420` | rebuilds the list at +`0xee0` with memmove and per-element virtual calls (5 indirect sites) | I |
| `0x7000bb56e8` | opens the online tutorial and notification overlay, building the ClosedCaption and PlayerCard chi... | C |
| `0x7000bb5d18` | vtable slot 41: checks [this+`0x38`], calls `f_7000aac494` and `f_70008983a0` | I |
| `0x7000bb5ffc` | builds the create-player options screen with Transition, Background and Topbar layers | C |
| `0x7000bb68d4` | shuts down the online query view: frees its texture and the object at +`0x138` | C |
| `0x7000bb6af0` | if either the +`0x118` or +`0x119` flag is set plays the sound via `f_700065f868`, then updates the +0x... | I |
| `0x7000bb6c10` | allocates `0x20` bytes via `f_7001541064`, reads [`x8`+`0x818`], pushes | I |
| `0x7000bb6d40` | empty function, 5 lines: prologue and return only (game modes main slot 47) | I |
| `0x7000bb6d44` | pure tail-call thunk to `f_7000aa6ea8`, slot 55 | I |
| `0x7000bb6d48` | calls `f_7000aa60e4` then stores `x1` at +`0x120` and +`0x124` | I |
| `0x7000bb6da4` | virtual method returning the constant 0 (vtable slot 0) | I |
| `0x7000bb6dac` | getter: returns the byte field at `x0`+`0x151` | I |
| `0x7000bb6db4` | setter: stores the byte argument into `x0`+`0x151` | I |
| `0x7000bb6dbc` | setter: stores the 32-bit argument into `x0`+`0x120` | I |
| `0x7000bb6dc4` | getter: returns the 32-bit field at `x0`+`0x120` | I |
| `0x7000bb6dcc` | getter: returns the 32-bit field at `x0`+`0x124` | I |
| `0x7000bb6dd4` | setter: stores the 32-bit argument into `x0`+`0x124` | I |
| `0x7000bb6ddc` | vtable slot 1: calls `f_70007e10f0` then frees the object | I |
| `0x7000bb6e00` | returns a pointer to the "StateDynamicOption" name field at `x0`+`0xe3f` | C |
| `0x7000bb6e0c` | out-param fill: copies a string built from [`x10`+`0x718`]+`0x10` and a pointer from [`x9`+`0x9a8`] into `x8` | I |
| `0x7000bb6e30` | vtable slot 1: calls `f_7000c86730` then frees the object | I |
| `0x7000bb6e54` | returns a pointer to the "PlayoffsHomeMain" name field at `x0`+`0x3c3` | C |
| `0x7000bb6e60` | same out-param string fill for the PlayoffsHomeMain vtable, using the +`0x840` table entry | I |
| `0x7000bb6e84` | deleting-destructor stub: tail-calls free | I |
| `0x7000bb6e88` | this-adjusting dispatch thunk: pointer at +`0x10` plus half of +`0x20`, jumps the slot in `x4` | I |
| `0x7000bb6ea4` | runs the base teardown `f_700088feb8`, then tails `f_70008b8530` to free the storage | I |
| `0x7000bb6ec8` | this-adjusting dispatch thunk with 3 unreachable trap sites, jumping the slot held in `x4` | I |
| `0x7000bb6ef0` | returns when `x3` is 0, divides by 3, tails `f_7000bb6fc0` | I |
| `0x7000bb6fc0` | vtable slot 1: calls `f_7001541118` and restores the frame | I |
| `0x7000bb6fe4` | this-adjusting dispatch thunk that jumps the virtual slot held in `x3` | I |
| `0x7000bb7000` | allocates a `0x20`-byte functor holding the vtable at base+`0xd38` plus the captured two-word payload | I |
| `0x7000bb7044` | equality comparator: compares the captured pointer at +0x8 and the 16-byte payload at +`0x10` | I |
| `0x7000bb7090` | registers the FrontEnd flow entry: writes the timing constants and the +`0x1c` flag, then tails f_7... | C |
| `0x7000bb7200` | tail-call thunk into the franchise lock tab builder `f_7000bb7210` | I |
| `0x7000bb7210` | builds the franchise lock tab descriptor with the CV_ITEM_DESC, CV_ITEM_TIMER and CV_ITEM_STATUS... | C |
| `0x7000bb73b0` | parses the pack store filter block: reads filter and filter_id and branches on RTTS, PACKS and FR... | C |
| `0x7000bb7720` | parses the purchase record: product_id, quantity, purchase and uuid into the object at +`0xa0` | C |
| `0x7000bb7a10` | walks the products and redeemables arrays, reading platform_product_id, display_price and base_pr... | C |
| `0x7000bb7fe0` | the platform-data twin of the purchase parser: product_id, quantity, purchase and uuid from the C... | C |
| `0x7000bb830c` | reads the `"purchase_uuid"` field into the purchase record at `x0`+`0xa0` | C |
| `0x7000bb8340` | reads flag at +`0xe6` then calls olPlayerCommerce::FetchCatalog | C |
| `0x7000bb8500` | calls `f_70009b7c80` then show_shop_product.redeem_all, returns 0 | C |
| `0x7000bb851c` | shows the empty store page: looks up the view and builds the CV_Empty_Store text into +`0xe0` and +... | C |
| `0x7000bb85a4` | checks the platform product entitlement once, keyed by the store session id, against the +`0xe8` flag | C |
| `0x7000bb8844` | consumes the platform entitlement once when the +`0xe9` flag is set, then clears that flag | C |
| `0x7000bb8a78` | returns 0 | I |
| `0x7000bb8a80` | loads [`x8`+`0xa0`], calls `f_70009b6920`, returns whether result > 3 | I |
| `0x7000bb8aa8` | loads the item_exclusives block and fills the EXCLUSIVE_ITEM and EXCLUSIVE_DATA rows | C |
| `0x7000bb8c58` | strcmp against string at +`0xe16`, then Show/HideStoreIcon | C |
| `0x7000bb8cb8` | returns 0; with `x2` nonzero runs 220 ops then `f_7000a96738` | I |
| `0x7000bb8cc0` | classifies the store category string (FRANCHISE, RTTS, PACKS, PACKSONLY, ENTITLEMENT, KOTH) into... | C |
| `0x7000bb8ec8` | tests whether the product lookup fails and returns 2 in that case | C |
| `0x7000bb8f60` | atoi's the item_exclusive id, looks up its EXCLUSIVE_DATA row and returns 2 | C |
| `0x7000bb9048` | reads the EXCLUSIVE_ITEM type_id and hands it to `f_7000a96738` | C |
| `0x7000bb90ec` | zeroes 16-bit local, calls `f_70008bb110`, reads it back | I |
| `0x7000bb914c` | reads the product "uses" count from the CV_PLATFORM_DATA block | C |
| `0x7000bb9208` | tests byte at +`0xbd`, returns byte at +`0xbc` or +`0x5f5` | I |
| `0x7000bb921c` | getter: returns the byte field at `x0`+`0xbc` | I |
| `0x7000bb9224` | returns 0, then copies struct fields at `x8`+`0xc44` | I |
| `0x7000bb922c` | builds the developer shop menu with ONLINE STORE, OFFLINE STORE and CANCEL choices | C |
| `0x7000bb9324` | snprintf's the "Would you like to enter %s?" confirmation prompt for the selected product | C |
| `0x7000bb946c` | builds the free-claim confirmation dialog from the product name and cost under The Show Shop | C |
| `0x7000bb9750` | copies the shop title and the "Would you like to open packs?" question into the dialog request | C |
| `0x7000bb9838` | shows the CV_TopLevel_NPFail dialog when the error flag at `x0`+`0xbf` is set | C |
| `0x7000bb98c0` | compares [`x0`+`0x118`] with `x0`+`0x120`, calls `f_70008c2508` when equal | I |
| `0x7000bb9948` | base ctor, zeroes +`0xa0`, stores +`0xb8`/+`0xc4`/+`0x110` | I |
| `0x7000bb99c0` | vtable slot 0: stores list head from [`x8`+`0xb40`], tail-recurses at `x0`-`0x98` | I |
| `0x7000bb9b88` | adjusts this by -`0x98` and tail-calls the list destructor `f_7000bb99c0` | I |
| `0x7000bb9b90` | vtable slot 1: calls `f_7000bb99c0` then frees the object | I |
| `0x7000bb9bb4` | destructor at offset -`0x98`: calls `f_7000bb99c0` then frees | I |
| `0x7000bb9be0` | fills the EntitlementDescriptionBox text for the selected product from the store session | C |
| `0x7000bb9e10` | closes the commerce view: drops the +`0xf0` object and runs the store-icon hide path | C |
| `0x7000bb9ff0` | fills the entitlement description text and marks expired entries with "^c2^EXPIRED" | C |
| `0x7000bba390` | re-wraps the platform description text into the entitlement text area with memchr, warning when t... | C |
| `0x7000bba978` | loads [`x0`+0x8], dispatches its virtual slot +0x8, 468 more ops | I |
| `0x7000bba9d8` | setter: sets the byte flag at `x0`+`0xe6` to 1 | I |
| `0x7000bba9e4` | setter: sets the byte flag at `x0`+`0xe8` to 1 | I |
| `0x7000bba9f0` | setter: sets the byte flag at `x0`+`0xe9` to 1 (one trap site) | I |
| `0x7000bbaa00` | expands the product_enum_value of a product into the CV_DATA uses list | C |
| `0x7000bbac70` | returns a pointer to the `"ol_Commerce"` name field at `x0`+`0x6f4` | C |
| `0x7000bbac7c` | out-param fill for the commerce vtable, using the tables at [`x9`+`0xb58`] and [`x10`+`0x718`] | I |
| `0x7000bbaca0` | empty function, 5 lines: prologue and return only (commerce vtable slot 11) | I |
| `0x7000bbaca4` | virtual method returning the constant 0 (commerce vtable slot 12) | I |
| `0x7000bbacac` | returns a pointer to the "CommerceView" name field at `x0`+`0x5a8` | C |
| `0x7000bbacb8` | empty function, 5 lines: prologue and return only (CommerceView vtable slot 2) | I |
| `0x7000bbacbc` | virtual method returning the constant 0 (CommerceView slot 3) | I |
| `0x7000bbacc4` | returns a pointer to the "CommerceView" name field at `x0`+`0x5a8`, the slot 4 copy | C |
| `0x7000bbacd0` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbacd4` | resizes the string container at +`0x10`/+`0x18`: memmoves the payload and copies the new text in | I |
| `0x7000bbaf1c` | insert/append twin of that string container: reallocates, memmoves the payload, then copies the text | I |
| `0x7000bbb07c` | getter: returns the string length at `x0`+`0x18` | I |
| `0x7000bbb084` | constant stub: returns 2 | I |
| `0x7000bbb08c` | runs the base teardown `f_7001541118` and restores the frame | I |
| `0x7000bbb0b0` | this-adjusting dispatch thunk: pointer at +0x8 plus half of +`0x18`, jumps the slot in `x4` | I |
| `0x7000bbb0cc` | allocates a `0x20`-byte functor holding the vtable at base+`0x128` plus the captured payload | I |
| `0x7000bbb110` | equality comparator for that functor: compares +0x8 and the 16-byte payload at +`0x10` | I |
| `0x7000bbb150` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbb154` | bounds-checks the element count at +`0x18` and tails the element routine `f_700089b3c0` | I |
| `0x7000bbb1e0` | container element accessor: validates the index, then dispatches the element's own virtual slot | I |
| `0x7000bbb230` | getter: returns the element count at `x0`+`0x18` | I |
| `0x7000bbb238` | constant stub: returns 1 | I |
| `0x7000bbb240` | runs the base teardown `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000bbb264` | this-adjusting dispatch thunk: pointer at +`0x10` plus half of +`0x20`, jumps the slot in `x4` | I |
| `0x7000bbb280` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbb284` | vtable slot 2: compares [`x0`+`0x18`] with `x3`, allocates via operator new | C |
| `0x7000bbb318` | container accessor: validates the index and tail-dispatches through the element pointer in `x1` | I |
| `0x7000bbb368` | getter: returns the element count at `x0`+`0x18` | I |
| `0x7000bbb370` | constant stub: returns 6 | I |
| `0x7000bbb378` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbb37c` | this-adjusting dispatch thunk that jumps the virtual slot held in `x7` | I |
| `0x7000bbb398` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbb39c` | allocates a `0x20`-byte element through `f_700089ae80` after the +`0x18` size check, using the +`0xc0` owner | I |
| `0x7000bbb404` | compares the element at +`0x10` + index*`0x10` against the +`0xb78` value via `f_700089b160` | I |
| `0x7000bbb454` | getter: returns the element count at `x0`+`0x18` | I |
| `0x7000bbb45c` | constant stub: returns 3 | I |
| `0x7000bbb464` | pure tail-call thunk to `f_70008b8530` | I |
| `0x7000bbb468` | this-adjusting dispatch thunk that jumps the virtual slot held in `x1` | I |
| `0x7000bbb484` | equality comparator with the operands the other way round: +0x8 pointer then the 16-byte payload | I |
| `0x7000bbb4c4` | runs the base teardown `f_7001541118` and restores the frame | I |
| `0x7000bbb4e8` | this-adjusting dispatch thunk that jumps the virtual slot held in `x2` | I |
| `0x7000bbb504` | allocates a `0x20`-byte functor holding the vtable at base+`0x2a0` plus the captured payload | I |
| `0x7000bbb548` | equality comparator on the +0x8 pointer and the +`0x10` payload; two unreachable trap sites | I |
| `0x7000bbb590` | tail-call thunk into the most-played stat table builder `f_7000bbb5a0` | I |
| `0x7000bbb5a0` | builds the `0x120`-byte level and most-played stat record with the HRD_POS, LEVEL and MOST_PLAYED l... | C |
| `0x7000bbb7f0` | loads the vanity nameplate and icon plus the DD_TEAM_INFO fields from the universal profile | C |
| `0x7000bbb938` | clears byte at +`0xad` and returns its previous value | I |
| `0x7000bbb948` | reads global +`0x318`, strlen, builds XBLWEB request string | C |
| `0x7000bbbafc` | reads global +`0x318` pointer and compares it with `0xa658` offset | I |
| `0x7000bbbb3c` | adds `0x350` to the this pointer and tail-calls `f_70019dbf90` | I |
| `0x7000bbbb48` | base ctor, zeroes +`0xa0` and +`0xa6`, sets vtable +`0x338` | I |
| `0x7000bbbb80` | constructs the universal profile view by tail-calling the generic widget constructor `f_70007e10f0` | C |
| `0x7000bbbb84` | vtable slot 1: calls `f_7000bbbb80` then frees the object | I |
| `0x7000bbbba8` | resets the +`0x98` target when the incoming index `x20`+1 is non-zero | I |
| `0x7000bbbbd8` | clears the byte at [owner+`0x318`]+`0xa5e0` and stores the new index at +`0x78` of that block | I |
| `0x7000bbbc84` | reads the profile view index at [owner+`0x318`]+`0xa658` and fetches the UNIVERSAL_PROFILE row | C |
| `0x7000bbbd60` | formats the profile summary: level and level_prog, the last five games, and play time shown as "u... | C |
| `0x7000bbc4a0` | returns a pointer to the `"ol_UniversalProfile"` name field at `x0`+`0x234` | C |
| `0x7000bbc4ac` | out-param fill for the profile vtable, using the tables at [`x9`+`0x388`] and [`x10`+`0x718`] | I |
| `0x7000bbc4d0` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbc4d4` | bounds-checks the count at +`0x18` (element stride `0x18`) and tails the element routine `f_700089b3c0` | I |
| `0x7000bbc560` | container element accessor: validates the index, then dispatches the element's own virtual slot | I |
| `0x7000bbc5b0` | getter: returns the element count at `x0`+`0x18` | I |
| `0x7000bbc5b8` | constant stub: returns 1 | I |
| `0x7000bbc5c0` | runs the base teardown `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000bbc5e4` | this-adjusting dispatch thunk: pointer at +`0x10` plus half of +`0x20`, jumps the slot in `x4` | I |
| `0x7000bbc600` | deleting-destructor stub: tail-calls free | I |
| `0x7000bbc604` | allocates a `0x20`-byte element through `f_700089ae80` after the +`0x18` size check | I |
| `0x7000bbc66c` | compares the indexed element against the +`0x398` value via `f_700089b160` | I |
| `0x7000bbc6bc` | getter: returns the element count at `x0`+`0x18` | I |
| `0x7000bbc6c4` | constant stub: returns 3 | I |
| `0x7000bbc6cc` | pure tail-call thunk to `f_70008b8530` | I |
| `0x7000bbc6d0` | this-adjusting dispatch thunk that jumps the virtual slot held in `x1` | I |
| `0x7000bbc6ec` | equality comparator: compares the +0x8 pointers, then the 16-byte payload at +`0x10` | I |
| `0x7000bbc72c` | gets global singleton, allocates `0x58`-byte object, calls `f_70009321b0` | C |
| `0x7000bbc8dc` | checks [`x0`+`0x2c0`] equals 4, then compares strings at +`0x310` | I |
| `0x7000bbc938` | maps the match state at +`0x2c0` (3, 6 or 4) to the CTS_MATCH_FAILED result | C |
| `0x7000bbc9f4` | calls `f_7000bbe12c` and returns 0 | I |
| `0x7000bbca0c` | tests `f_70007ae688`, calls `f_70007b42a0`, then property setter | I |
| `0x7000bbca58` | reads property 1, calls `f_70007a50c0`(2,1), returns 2 | I |
| `0x7000bbca94` | opens the StadiumSelect screen by looking up the object and pushing the stadium picker | C |
| `0x7000bbcb28` | writes 0 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbcb8c` | writes 1 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbcbf4` | writes 2 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbcc5c` | writes 3 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbccc4` | writes 4 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbcd2c` | writes 5 to stack byte, calls `f_70009322c0` on +`0x2b8` object | I |
| `0x7000bbcd94` | writes 6 to stack byte, calls `f_70009322c0` then 259 more ops | I |
| `0x7000bbce00` | tail-call thunk into the controller captain table builder `f_7000bbce10` | I |
| `0x7000bbce10` | builds the `0x120`-byte controller/team table (HOME_TEAM, AWAY_TEAM, TEAM_INDEX, CONTROLLER_IS flag... | C |
| `0x7000bbcf60` | CoopTeamSelect update: rebuilds the home/away option scrollers and the team record text | C |
| `0x7000bbd274` | calls `f_7000c9b678`, clears +`0x58b8`/+`0x58c0`, tails `f_7000bbd2e0` | I |
| `0x7000bbd2e0` | reads [`x0`+`0x58c8`] and rebuilds the +`0x58b8` list, 785 ops | I |
| `0x7000bbdf40` | vtable slot 0: stores [`x8`+`0x650`] subobject, reads +`0x58e8` and +`0x958` | I |
| `0x7000bbdfd8` | vtable slot 1: calls `f_7000bbdf40` then frees the object | I |
| `0x7000bbdffc` | runs `f_7000c9b6fc` and `f_70004ba0b4`, then sets the 16-bit flag at +`0x5900` to 1 | I |
| `0x7000bbe02c` | refreshes the coop screen: conditional `f_70009a5c74` after `f_70009b69f8`, then tails `f_70004ba0f0` | I |
| `0x7000bbe064` | setter: clears the byte flag at `x0`+`0x5900` | I |
| `0x7000bbe070` | marks the match complete: sets the byte at +`0x5901` and posts the CTS_MATCH_COMPLETE event | C |
| `0x7000bbe0d4` | posts the CTS_MATCH_FAILED event when the event lookup succeeds | C |
| `0x7000bbe12c` | gets singleton, calls `f_70009322c0` on object +`0x2b8` with 1 | I |
| `0x7000bbe1a0` | formats text with snprintf, then `f_7000aac4c4` and `f_700089de28` | C |
| `0x7000bbe514` | returns a pointer to the "CoopTeamSelect" name field at `x0`+`0x71a` | C |
| `0x7000bbe520` | out-param fill for the coop vtable, using the tables at [`x9`+`0x658`] and [`x10`+`0x718`] | I |
| `0x7000bbe544` | vtable slot 1 teardown thunk: a 4-byte body that tail-calls free on the object | I |
| `0x7000bbe548` | vtable slot 2 helper: compares +`0x18` with `x3`, spills `x19`-`x24`, then tail-calls `f_700089b3c0` with t... | I |
| `0x7000bbe5d4` | vtable slot 3: null and range guards on `x1`, +`0x18` vs `x3` and +`0xc0`, then dispatches through the po... | I |
| `0x7000bbe624` | slot 4 getter: reads and returns the 64-bit field at +`0x18` | I |
| `0x7000bbe62c` | slot 5 stub: returns the constant 1, nothing else in the body | I |
| `0x7000bbe634` | slot 1 of vtable `0x70021b86b8`: calls `f_700088feb8` and then tail-calls `f_70008b8530` | I |
| `0x7000bbe658` | adjustor thunk: this = [`x0`+`0x10`] + ([`x0`+`0x20`]>>1), fixes the vtable for the low bit, jumps throug... | I |
| `0x7000bbe674` | slot 1 of vtable `0x70021b86e0`: frames `x0` at `sp`+0x8 and calls `f_7001541118`, returning straight after | I |
| `0x7000bbe698` | adjustor thunk through `x1`: rebases this from +0x8/+`0x18` and tail-dispatches to the method named b... | I |
| `0x7000bbe6b4` | slot 3: allocates `0x20` bytes, installs the vtable at +`0x6d0`+`0x10` and copies the +0x8/+`0x10` fields... | I |
| `0x7000bbe6f8` | equality predicate: compares the +0x8 fields and the 16-byte value at +`0x10` of both objects, retu... | I |
| `0x7000bbe738` | slot 1 of vtable `0x70021b8718`: frames `x0` and calls `f_7001541118` | I |
| `0x7000bbe75c` | adjustor thunk through `x2`: this = [`x0`+0x8] + ([`x0`+`0x18`]>>1), target taken from `x2` | I |
| `0x7000bbe778` | slot 3: allocates `0x20` bytes holding the vtable at +`0x708`+`0x10` plus the +0x8/+`0x10` fields of `x19` | I |
| `0x7000bbe7bc` | second equality predicate: tests the +0x8 fields then the +`0x10` pair, returning 1 for matching ob... | I |
| `0x7000bbe7fc` | throws the vector length_error from the +`0x4c0` sub-object, then tail-calls `f_7000bbe810` | C |
| `0x7000bbe810` | forwarder: a 16-byte body whose only work is the tail call into `f_7000bbe820` | I |
| `0x7000bbe820` | writes the `"IS_MLB_NEWS"` name into a `0x20`-byte record at [`x1`+`0x918`] and hands it to `f_7000df0950` | C |
| `0x7000bbe8c8` | RSS feed loader: reads the "reset"/"skip" arguments and fills the provider list under "RSS_PROVID... | C |
| `0x7000bbee14` | RSS headline loader: walks `"RSS_HEADLINES"`/`"rss_items"` into `"rss_item"` records, defaulting text t... | C |
| `0x7000bbef90` | bool getter: returns bit 0 of the 32-bit word at +`0xe20` | I |
| `0x7000bbefa4` | finds an `"rss_item"` by "link" in `"RSS_HEADLINES"` and fills the caller's out struct (one indirect... | C |
| `0x7000bbf0a4` | reads the `"rss_providers"` array under `"RSS_PROVIDERS"` (name at `x1`+`0xae1`) and returns it through f... | C |
| `0x7000bbf10c` | reads the "page"/`"per_page"`/`"max_headlines"` paging fields for the `"rss_provider_id"` feed and vali... | C |
| `0x7000bbf260` | resolves the current story: matches "current_feed", "rss_provider_id" and "rss_item" and writes "... | C |
| `0x7000bbf460` | base ctor, sets vtable from +`0x7e8`, zeroes +`0x98` and +`0xe8` | I |
| `0x7000bbf4a8` | vtable slot 0: stores [`x8`+`0x910`] subobject, tests bit at +`0xc8` | I |
| `0x7000bbf554` | vtable slot 1: calls `f_7000bbf4a8` then frees the object | I |
| `0x7000bbf578` | ol_NewsReader slot 6: calls `f_70007df4cc`, then notifies the +`0xe0` sub-object through its vtable | C |
| `0x7000bbf718` | ol_NewsReader slot 7: calls `f_70007df4d0`, dispatches through +`0xe0`'s vtable and stores a 32-bit v... | C |
| `0x7000bbf778` | ol_NewsReader slot 8: reads the `"rss_provider[%d].mlb_team_id"` key out of `"RSS_PROVIDERS"` | C |
| `0x7000bbf878` | returns the +`0x26c` sub-object, where the `"ol_NewsReader"` name string lives | C |
| `0x7000bbf884` | slot 10 out-params helper: writes the +`0x718` string (plus `0x10`) and the [.. +`0x920`] value into th... | I |
| `0x7000bbf8a8` | deleting thunk: 4-byte body that tail-calls free | I |
| `0x7000bbf8ac` | slot 2 of vtable `0x70021b8860`: size check against `x3`, register spills and a tail call to `f_700089`... | I |
| `0x7000bbf938` | slot 3 of vtable `0x70021b8860`: `x1` and +`0xc0` guards then an indirect musttail dispatch through `x1` | I |
| `0x7000bbf988` | slot 4 field getter: returns the 64-bit value at +`0x18` | I |
| `0x7000bbf990` | slot 5 stub returning the constant 1 | I |
| `0x7000bbf998` | slot 1 of vtable `0x70021b88a0`: call `f_700088feb8` then tail-call `f_70008b8530` | I |
| `0x7000bbf9bc` | adjustor thunk: rebases this through +`0x10`/+`0x20` and jumps to the entry point held in `x4` | I |
| `0x7000bbf9d8` | basic_string-shaped slot 1: tail-calls free, releasing the object's string storage | C |
| `0x7000bbf9dc` | `std::string` assign: checks +`0x18`, copies with strlen/memmove and allocates through `f_70004c8040` | C |
| `0x7000bbfc24` | string copy helper called by slot 2: strlen plus memmove into the destination, growing via f_7000... | C |
| `0x7000bbfd84` | slot 4 getter for the string data pointer at +`0x18`, read by the copy routine | I |
| `0x7000bbfd8c` | slot 5 stub returning the constant 2 | I |
| `0x7000bbfd94` | slot 1 of vtable `0x70021b8908`: frames `x0` and calls `f_7001541118` | I |
| `0x7000bbfdb8` | adjustor thunk through `x4` over the +0x8/+`0x18` fields | I |
| `0x7000bbfdd4` | slot 3: allocate `0x20` bytes, set the vtable from +`0x8f8`+`0x10` and copy the +0x8/+`0x10` fields | I |
| `0x7000bbfe18` | equality predicate over the +0x8 fields and the +`0x10` pair, returning 1 or 0 | I |
| `0x7000bbfe58` | constructs the "TboxCredits" widget: loads `"Credits.txt"`, expands "$(PLATFORM)" and formats the p... | C |
| `0x7000bbff64` | TboxCredits teardown: same +`0x26` tag test, then releases the widget through `f_700086bef4` and free | C |
| `0x7000bbfff4` | tests bytes +`0xa9` and +`0xa8`, then sets +`0xa9` to 1 | I |

</details>
<details>
<summary><code>0x7000bc0000</code> – <code>0x7000bfffff</code> · 351 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000bc0088` | sets the byte flag at +`0xa9` to 1 and returns 0 | I |
| `0x7000bc0098` | scans entries at [`x0`+`0xa0`] while byte +`0xa8` is set | I |
| `0x7000bc00e0` | returns 2 when byte at +`0xa8` is nonzero, else 0 | I |
| `0x7000bc00f4` | base ctor, zeroes +`0xa8` and +`0x98`, sets vtable +`0x9c0` | I |
| `0x7000bc0130` | builds a file path with snprintf into an operator new[] buffer, cached behind a `__cxa_guard` static | C |
| `0x7000bc04a4` | vtable slot 1: calls `f_70007e10f0` then frees the object | I |
| `0x7000bc04c8` | returns the +`0x60a` string pointer, where the "Credits" widget name lives | C |
| `0x7000bc04d4` | slot 10: packs the +`0x718` string and the [.. +`0xe70`] field into the out struct at `x8` | I |
| `0x7000bc04f8` | 4-byte deleting thunk that tail-calls free | I |
| `0x7000bc04fc` | slot 2 of vtable `0x70021b8a38`: +`0x18` bounds check, callee-saved spills, tail call `f_700089b3c0` | I |
| `0x7000bc0588` | slot 3: guarded indirect dispatch through `x1` (indirect=1), one branch per failed precondition | I |
| `0x7000bc05d8` | slot 4 getter for the +`0x18` field of vtable `0x70021b8a38` objects | I |
| `0x7000bc05e0` | slot 5 stub: returns the constant 1 | I |
| `0x7000bc05e8` | slot 1 init pair: `f_700088feb8` then a tail call to `f_70008b8530` | I |
| `0x7000bc060c` | adjustor thunk over +`0x10`/+`0x20` that dispatches the `x4` entry point | I |
| `0x7000bc0628` | reads [`x0`+`0x6c0`], calls `f_700181b000`, returns result+1 nonzero | I |
| `0x7000bc0650` | returns 0 | I |
| `0x7000bc0658` | parses `x3` with atoi, then calls `f_700181b000` and `f_700181a850` | C |
| `0x7000bc06f8` | base ctor, stores vtable from +`0xad8` at +0x0 | I |
| `0x7000bc0728` | RosterControlMain slot 0 destructor body: tail-calls `f_70007e10f0`; its slot 1 pair then frees the... | C |
| `0x7000bc072c` | vtable slot 1: calls `f_7000bc0728` then frees the object | I |
| `0x7000bc0750` | returns the +`0xcac` pointer holding the "RosterControlMain" name | C |
| `0x7000bc075c` | slot 10: writes the +`0x718` string and the [.. +`0xe18`] field into the out struct | I |
| `0x7000bc0780` | deleting thunk: tail-calls free only | I |
| `0x7000bc0784` | slot 2 of vtable `0x70021b8b50`: +`0x18` vs `x3` test then tail call `f_700089b3c0` | I |
| `0x7000bc0810` | slot 3 of vtable `0x70021b8b50`: three bail-outs then an indirect dispatch on `x1` | I |
| `0x7000bc0860` | slot 4 getter: returns `LD64[x0+0x18]` | I |
| `0x7000bc0868` | slot 5 constant stub returning 1 | I |
| `0x7000bc0870` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000bc0894` | adjustor thunk: rebases through +`0x10`/+`0x20` with the vtable low-bit fixup before the `x4` jump | I |
| `0x7000bc08b0` | if [`x0`+`0x98`] set, calls `f_70008974fc` with [`x8`+`0xa0`] | I |
| `0x7000bc08e0` | if [`x0`+`0x98`] and [`x8`+`0xa0`] set, calls `f_70008a0b00` | I |
| `0x7000bc0918` | parses `x3` with atoi, stores derived 0/1 flag at +`0xa8` | C |
| `0x7000bc0968` | byte getter: returns the 8-bit field at +`0xa8` | I |
| `0x7000bc0970` | reads byte +`0xaa`, calls `f_700040be50` then `f_7000440904` and `f_700181a6fc` | I |
| `0x7000bc09ec` | parses `x3` with atoi, compares with 1, calls `f_700041025c` | C |
| `0x7000bc0a40` | parses `x3` with atoi, stores derived 0/1 flag at +`0xab` | C |
| `0x7000bc0a94` | parses `x3` with atoi, then calls `f_70004101dc` and `f_700040ff24` | C |
| `0x7000bc0b3c` | tests bytes +`0xaa` and +`0xab`, calls `f_70008bb110` and `f_700040ff24` | I |
| `0x7000bc0bc0` | zeroes 16-bit local, calls `f_70008bb110`, compares result with 1 | I |
| `0x7000bc0c50` | zeroes a local then returns the 16-bit value `f_70008bb110` writes | I |
| `0x7000bc0c7c` | parses `x3` with atoi, then calls `f_700181a6fc` and `f_700183b3c0` | C |
| `0x7000bc0d24` | toggles byte at +`0xa9` with exclusive or 1 | I |
| `0x7000bc0d38` | calls `f_70007c474c` and `f_7001824d40`, writes +`0x78` and +`0x98`, tails `f_7000df0950` | I |
| `0x7000bc0da0` | forwarder to `f_7000bc0db0`, the routine that fills the `"POSITION_DISABLED_TAB"` UI table | C |
| `0x7000bc0db0` | fills the position-tab table (`"POSITION_STR"`, `"POSITION_SELECTED_TAB"`, `"POSITION_DISABLED_TAB"`) a... | C |
| `0x7000bc0e98` | base ctor, zeroes byte +`0xa8` and +`0x98`, sets vtable +`0xcf8` | I |
| `0x7000bc0edc` | BpCreation slot 6: creates the "SaveUtil" helper, inits `f_7000aa56c0` and sets the +`0xa8` field to... | C |
| `0x7000bc0f14` | BpCreation slot 7: calls `f_70007df4d0` then the "ResetOnlineKeyboardState" routine | C |
| `0x7000bc0f2c` | BpCreation slot 8 event handler: `f_7000df0e34` setup, then a branch chosen by the `x22` argument | C |
| `0x7000bc1124` | vtable slot 1: calls `f_70007e10f0` then frees the object | I |
| `0x7000bc1148` | returns the +`0x67f` pointer where the "BpCreation" name lives | C |
| `0x7000bc1154` | slot 10: packs the +`0x718` string and the [.. +`0x880`] field into the out struct at `x8` | I |
| `0x7000bc1178` | teardown thunk: tail-calls free on the object | I |
| `0x7000bc117c` | slot 2 of vtable `0x70021b8d70`: +`0x18` size check, callee-saved spills, tail `f_700089b3c0` | I |
| `0x7000bc1208` | slot 3 of vtable `0x70021b8d70`: bounds guards then an indirect dispatch through `x1` | I |
| `0x7000bc1258` | slot 4 getter for the +`0x18` field | I |
| `0x7000bc1260` | slot 5 stub returning 1 | I |
| `0x7000bc1268` | slot 1 pair: `f_700088feb8` then `f_70008b8530` | I |
| `0x7000bc128c` | adjustor thunk: this-adjust with +`0x10`/+`0x20` then an `x4` dispatch | I |
| `0x7000bc12a8` | reads the "Repertoire" property (name at `x1`+`0x904`) into a stack local and passes it to `f_7000bc3b04` | C |
| `0x7000bc1328` | handles "PitchRepertoireUpdated": emits `"pitch_added"`/`"pitch_removed"` with the index formatted by... | C |
| `0x7000bc15d8` | tests bytes +`0x98` and +`0x99`, calls `f_7000443ba4`, `f_7000bc3bc8`, `f_7000bc3b04` | I |
| `0x7000bc1634` | tests bytes +`0x98` and +`0x99`, calls `f_7000443ba4`, `f_7000bc3ddc`, `f_7000bc3b04` | I |
| `0x7000bc1690` | reads the "PitchAttUpgrade" property (name at `x1`+`0xcf0`) and forwards it through `f_70008bb110` | C |
| `0x7000bc1708` | tests `f_7000bc4024` then virtual lookup `0xd06` on this+`0x760` | I |
| `0x7000bc17ac` | byte +`0x98`/+`0x99` dispatch to `f_7000bc3614`, `f_7000bc50ec`, `f_7000bc3bc8` | I |
| `0x7000bc19b8` | byte +`0x98`/+`0x99` dispatch to `f_7000bc3ddc`, `f_7000bc50ec`, `f_7000bc3b04` | I |
| `0x7000bc1b64` | on "PitchRepertoireUpdated" removes a pitch: resolves the +`0x6c0` player under key `0xd06` and rewri... | C |
| `0x7000bc1d38` | calls `f_7000bc2444` with `x1`=1 and returns 0 | I |
| `0x7000bc1d60` | forwarder to `f_7000bc1d70`, the `"PITCH_ATTR_UPGRADE_COST"` info-table filler | C |
| `0x7000bc1d70` | fills the pitch-upgrade info table (`"PITCH_ATTR_STR"`, `"PITCH_ATTR_VAL"`, `"PITCH_ATTR_UPGRADE_COST"`... | C |
| `0x7000bc2224` | clears `0x1b8` bytes at +`0x120`, sets vtable from +`0xab8` | C |
| `0x7000bc22a0` | walks vector with stride `0x18`, calls `f_70008b84b0` and `f_70008b8530` | I |
| `0x7000bc23f0` | PitchProgression slot 6: resolves the player under key `0xd06` and rebuilds the pitch list via f_70... | C |
| `0x7000bc2444` | if `x1` set zeroes 16-bit +`0x98`, calls `f_700044014c` and `f_7000bc52e4` | I |
| `0x7000bc2748` | 4-byte vtable slot 7 stub: tail-calls `f_70007df4d0` and nothing else | I |
| `0x7000bc274c` | vtable slot 8 large updater: 943 more ops over attributes | I |
| `0x7000bc3614` | calls `f_700046eaa0`, `f_7000443ba4`, `f_7000445cc0` and `f_700041d0cc` | I |
| `0x7000bc378c` | calls `f_700046eaa0`, then returns pointer `x19`+`0x2c` | I |
| `0x7000bc37f4` | virtual lookup `0xd06` on this+`0x760`, calls `f_70018450e8` and `f_7001843da0` | I |
| `0x7000bc3924` | calls `f_700043f324`(`x1`,0) and returns half the byte result | I |
| `0x7000bc3964` | calls `f_700046eaa0` then `f_7000bc3614` with the result | I |
| `0x7000bc39e8` | calls `f_700046eaa0`, then `f_7000bc37f4` when it returns true | I |
| `0x7000bc3a5c` | virtual lookup `0xd06` on +`0x760`, calls `f_7001843da0`, `f_700183bacc`, `f_700040f264` | I |
| `0x7000bc3b04` | zeroes 16-bit +`0x2d6`, calls `f_700046eaa0`, `f_7000bc3614`, `f_7000bc37f4` | I |
| `0x7000bc3bc8` | byte `x1` dispatch: calls `f_7000bc3614`, `f_7000443ba4`, `f_7000bc50ec`, `f_7000bc55d0` | I |
| `0x7000bc3ddc` | compares byte `x1` with 4, calls `f_7000443ba4` and `f_7000bc50ec` | I |
| `0x7000bc4024` | virtual lookup `0xd06` on this+`0x760`, then `f_7000443ba4`, 177 ops | I |
| `0x7000bc4310` | sets attribute by index, reports bad index through `f_700183c0c8` | C |
| `0x7000bc4620` | SCREAM audio (`snd_stream_scream.cpp`) pitch-group upgrade: logs "calendar_date"/"attributes_update... | C |
| `0x7000bc50ec` | zeroes +`0xd8`, calls `f_700183c070`, `f_700183b4bc`, `f_7000bc4024`, `f_7000bc53f0` | I |
| `0x7000bc51d0` | compares byte `x1` with 4, builds vector via `f_7000bc59d8` | I |
| `0x7000bc52e4` | calls `f_700046eaa0`, then `f_700181a6fc` and `f_7000443ba4` | I |
| `0x7000bc53f0` | sets attributes by index, errors via `f_700183c0c8` on bad index | C |
| `0x7000bc55d0` | compares byte `x1` with 4, calls `f_7000443ba4`, tails `f_7000bc5704` | I |
| `0x7000bc5704` | vtable slot 0: stores [`x8`+`0xab8`] subobject, frees [`x0`+`0x2b8`] | I |
| `0x7000bc5854` | vtable slot 1: calls `f_7000bc5704` then frees the object | I |
| `0x7000bc5878` | returns the +`0x4b2` pointer holding the "PitchProgression" name | C |
| `0x7000bc5884` | slot 10: writes the +`0x718` string and the [.. +`0xac0`] field into the out struct | I |
| `0x7000bc58a8` | deleting thunk: just a tail call to free | I |
| `0x7000bc58ac` | slot 2 of vtable `0x70021b8f30`: +`0x18` bounds test, spills, tail `f_700089b3c0` | I |
| `0x7000bc5938` | slot 3 of vtable `0x70021b8f30`: return-on-null guards then an `x1` indirect dispatch | I |
| `0x7000bc5988` | slot 4 field getter for +`0x18` | I |
| `0x7000bc5990` | slot 5 stub returning 1 | I |
| `0x7000bc5998` | slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000bc59bc` | adjustor thunk over +`0x10`/+`0x20` dispatching the `x4` entry | I |
| `0x7000bc59d8` | throws the vector length_error on the +`0x4c0` container, then tail-calls `f_7000bc59ec` (the "Tools"... | C |
| `0x7000bc59ec` | reads the "Tools" property (name at `x1`+`0xb50`) and calls `f_7000bc7ce0`; body holds 3 unreachable tr... | C |
| `0x7000bc5a70` | handles the "Preset" tool click: reads the mode at +`0x98`, calls `f_700040c288`/`f_700040c230` then f_... | C |
| `0x7000bc5d30` | applies a "Preset" index: compares `f_700040c230`'s result with +`0x98` and calls `f_7000bc83a8` | C |
| `0x7000bc6034` | reads the "Attributes" property (name at `x1`+`0xc95`) and forwards it through `f_70008bb110` | C |
| `0x7000bc60a4` | reads [`x0`+`0x98`], calls preset helper `f_7000bc80b0`, `f_7000bc7ce0`, `f_7000bc6bc0` | C |
| `0x7000bc60e0` | reads [`x0`+`0x98`], calls preset helper `f_7000bc83a8`, `f_7000bc7ce0`, `f_7000bc6bc0` | C |
| `0x7000bc611c` | lookup on +`0x760` then `f_7000bc86d0` upgrades preset_groups | C |
| `0x7000bc61bc` | applies a "Preset" attribute upgrade: reads the `x1`+`0x626` property, calls `f_7000bc6cf0` then the to... | C |
| `0x7000bc6258` | calls `f_7000bc6cf0` with `x1`=1 and returns 0 | I |
| `0x7000bc6274` | virtual lookup `0xd06` on [`x0`+`0x6c0`], then PlayerCard call | C |
| `0x7000bc62ac` | tests RttsStateMode then calls `f_7000aba500` with a null | C |
| `0x7000bc62f0` | forwarder to `f_7000bc6300`, the `"CURR_TOOL_ACTIVE_INDEX"` table filler | C |
| `0x7000bc6300` | fills the tool-shop table (`"TOOL_STR"`, `"TOOL_COST"`, `"AVAILABLE_TOKENS"`, `"CURR_TOOL_STR"`) and tail... | C |
| `0x7000bc6674` | base ctor, zeroes +`0x28c`/+`0x2c0`, memsets, tails `f_7000bc6730` | I |
| `0x7000bc6730` | walks `0x18`-stride vector, calls `f_70008b84b0`, tails `f_7000bc6cf0`(1) | I |
| `0x7000bc6b50` | TokenAllocation slot 6: resolves the +`0x6c0` player under key `0xd06` and starts the table via f_700... | C |
| `0x7000bc6bc0` | tests `f_70005398c0`, virtual lookup `0xd06`, writes via `f_700183bb94` | I |
| `0x7000bc6cf0` | if `x1` set zeroes [`x19`+`0x98`]; memsets then calls `f_700044014c`, `f_7000bca210` | I |
| `0x7000bc6dfc` | 4-byte vtable slot 7 stub: tail-calls `f_70007df4d0` only | I |
| `0x7000bc6e00` | TokenAllocation "Custom" mode handler: drives the custom allocator rows (`f_700040c230`, `f_7000bc77`... | C |
| `0x7000bc77c0` | calls `f_700040c288` then `f_7000bc7a14` with the arguments | I |
| `0x7000bc7864` | virtual lookup `0xd06` on +`0x760`, calls `f_700040bf0c` and `f_70018450e8` | I |
| `0x7000bc7a14` | calls `f_700040bf0c`, `f_700181a6fc`, `f_7000bc7864`, `f_7000445cc0` | I |
| `0x7000bc7b54` | calls `f_700040c230` then `f_700040c288` with the byte result | I |
| `0x7000bc7bd4` | calls `f_700040c230` then `f_700040c288` with the byte result | I |
| `0x7000bc7c54` | calls `f_700040c230` then `f_700040c288` with the byte result | I |
| `0x7000bc7ce0` | zeroes 16-bit at this+`0xa81`, calls `f_7000bc7a14` and `f_7000bc7864` | I |
| `0x7000bc7de0` | calls `f_700040c230`, pushes to vector `f_7000bc59d8`, `f_70008b84b0` | I |
| `0x7000bc7f10` | virtual lookup `0xd06` on +`0x760`, calls `f_700040c230` and `f_7000bc7864` | I |
| `0x7000bc7fd8` | zeroes +`0x2d0`, calls `f_700183c070`, `f_7000bca30c` and `f_7000bcaa30` | I |
| `0x7000bc80b0` | preset apply worker: reads `f_700040c230`/`f_700040c288`, calls `f_7000bca0b0` and rewrites the stat table | C |
| `0x7000bc83a8` | second preset worker: compares `f_700040c230`'s low byte against the limit and applies via `f_7000bc`... | C |
| `0x7000bc86d0` | guarded preset upgrade loop calling `f_700040c230` and `f_700183c0c8` errors | I |
| `0x7000bc8840` | upgrades whole preset groups ("preset_groups_upgraded", "preset_name") and plays the "if_preset_u... | C |
| `0x7000bc9590` | spends tokens for a preset attribute upgrade: works over the stats at +`0xa0`, writes the "Tokens],... | C |
| `0x7000bca0b0` | calls `f_700040c230` and `f_700040c288`, erases vector via `f_7000bc59d8` | I |
| `0x7000bca210` | virtual lookup `0xd06` on [`x0`+`0x6c0`], calls `f_7001843da0` and `f_700183bb94` | I |
| `0x7000bca30c` | tests `f_700040c230` result, reads 16-bit +`0xa6`, 479 more ops | I |
| `0x7000bcaa30` | calls `f_700040c230` and error helper `f_700183c0c8`, 140 more ops | C |
| `0x7000bcac90` | vtable slot 0: stores [`x8`+`0xd08`] subobject, calls `f_7000bcade0`, `f_70007e10f0` | I |
| `0x7000bcad8c` | vtable slot 1: calls `f_7000bcac90` then frees the object | I |
| `0x7000bcadb0` | returns the +`0x4ee` pointer with the "TokenAllocation" name | C |
| `0x7000bcadbc` | slot 10: string at +`0x718` plus the [.. +`0xd10`] field packed into the out struct at `x8` | I |
| `0x7000bcade0` | recursively frees tree nodes at [`x1`] and [`x1`+0x8] | I |
| `0x7000bcae20` | deleting thunk: tail-calls free | I |
| `0x7000bcae24` | slot 2 of vtable `0x70021b9108`: +`0x18` vs `x3` test, spills and tail `f_700089b3c0` | I |
| `0x7000bcaeb0` | slot 3 of vtable `0x70021b9108`: three bail-outs and an indirect musttail on `x1` | I |
| `0x7000bcaf00` | slot 4 getter for the +`0x18` field | I |
| `0x7000bcaf08` | slot 5 constant stub returning 1 | I |
| `0x7000bcaf10` | slot 1 init pair: `f_700088feb8` then `f_70008b8530` | I |
| `0x7000bcaf34` | adjustor thunk over +`0x10`/+`0x20` with an `x4` tail dispatch | I |
| `0x7000bcaf50` | strcmp on [`x23`+0x8], calls `f_70008b84b0` and `f_7000011b50` | C |
| `0x7000bcb058` | calls `f_7000ab35e0`, stores subobject +`0x1d8`, tails `f_7000ab3610` | I |
| `0x7000bcb088` | FranchiseStateMode slot 0 destructor body: tail-calls `f_7000ab3610` | C |
| `0x7000bcb08c` | vtable slot 1: calls `f_7000bcb088` then frees the object | I |
| `0x7000bcb0b0` | vtable slot 6: calls `f_70007b154c` then tail-calls `f_70007ba1b0`, a fixed two-call sequence | I |
| `0x7000bcb0c4` | empty function, 5 lines and 4 bytes: no operations at all, an unused vtable slot | I |
| `0x7000bcb0c8` | returns the +`0x802` pointer with the "FranchiseStateMode" name | C |
| `0x7000bcb0d4` | slot 10: packs the +`0x718` string and the [.. +`0x40`] field into the struct at `x8` | I |
| `0x7000bcb0f8` | teardown thunk: tail-calls free | I |
| `0x7000bcb0fc` | slot 2 of vtable `0x70021b9250`: +`0x18` bounds test then tail `f_700089b3c0` | I |
| `0x7000bcb188` | slot 3 of vtable `0x70021b9250`: null and range guards then dispatch on `x1` | I |
| `0x7000bcb1d8` | slot 4 getter returning `LD64[x0+0x18]` | I |
| `0x7000bcb1e0` | slot 5 stub returning the constant 1 | I |
| `0x7000bcb1e8` | slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000bcb20c` | adjustor thunk: rebase this from +`0x10`/+`0x20`, then jump through `x4` | I |
| `0x7000bcb228` | validates `x3` string then parses it with atoi, calls `f_700075f804` | C |
| `0x7000bcb280` | forwarder: a 16-byte body that only tail-calls `f_7000bcb290` | I |
| `0x7000bcb290` | slot 409: gathers +`0x10`/+`0x20`/+`0x28` fields, calls `f_7000df0950` | I |
| `0x7000bcb2e0` | ExperienceSelect slot 8: `f_7000df0e34` with `x1`=`x2`=0, then `f_7000df0aa0` when the argument is non-null | C |
| `0x7000bcb348` | base ctor, stores vtable from +`0x2c0`, tails `f_70006591e4` | I |
| `0x7000bcb378` | ExperienceSelect slot 6: for index >= 1 calls `f_7001824d40`, then `f_70007df4cc` and tail `f_70006591e4` | C |
| `0x7000bcb3b0` | 4-byte slot 7 thunk tail-calling `f_70007df4d0` | I |
| `0x7000bcb3b4` | vtable slot 1: calls `f_70007e10f0` then frees the object | I |
| `0x7000bcb3d8` | returns the +`0x632` pointer with the "ExperienceSelect" name | C |
| `0x7000bcb3e4` | slot 10: writes the +`0x718` string plus the [.. +`0x10`] field into the out struct | I |
| `0x7000bcb408` | deleting thunk tail-calling free | I |
| `0x7000bcb40c` | slot 2 of vtable `0x70021b9338`: size check against `x3` then tail `f_700089b3c0` | I |
| `0x7000bcb498` | slot 3 of vtable `0x70021b9338`: guarded indirect dispatch through `x1` | I |
| `0x7000bcb4e8` | slot 4 getter for +`0x18` | I |
| `0x7000bcb4f0` | slot 5 constant 1 stub | I |
| `0x7000bcb4f8` | slot 1: `f_700088feb8` then `f_70008b8530` | I |
| `0x7000bcb51c` | adjustor thunk with 2 unreachable trap sites: +`0x10`/+`0x20` rebase then an `x4` dispatch | I |
| `0x7000bcb540` | zeroes 16-bit local, calls `f_70008bbb90` then `f_7000ab3fd0` and `f_700076bc80` | I |
| `0x7000bcb5cc` | copies byte at +`0x578` to +`0x64f` when value is not 2 | I |
| `0x7000bcb624` | forwards to `f_700079eab4` and returns 0 | I |
| `0x7000bcb63c` | forwards to `f_700065f8e0` and returns 0 | I |
| `0x7000bcb660` | calls `f_70008bbb90` and branches on result bit 0 | I |
| `0x7000bcb6f0` | calls FORTY_MAN_ROSTER handler with two roster entries | C |
| `0x7000bcb73c` | queries id 0xe and passes comparison result to `f_7001824c18` | I |
| `0x7000bcb768` | roster-management dispatcher: strcmp over "LINEUPS", "INJURIES", "SCOUTING", "MANAGEMENT", "FORTY... | C |
| `0x7000bcb930` | forwarder to `f_7000bcb940`, the `"PRESET_CURRENT_INDEX"` option-row filler | C |
| `0x7000bcb940` | fills the preset option row ("OPTION_NAME", "OPTION_DESC", "PRESET_CURRENT_INDEX", "CAN_TOGGLE_MO... | C |
| `0x7000bcba60` | Franchise_Responsibilities slot 8: builds the home/away options scroller via `f_7000c7b484` and end... | C |
| `0x7000bcbd04` | constructs object storing vtable and two fields at +`0x29e0` | I |
| `0x7000bcbd44` | 4-byte slot 6: tail-calls `f_7000c7be28`, the "OptionAnimatedSprite" path | C |
| `0x7000bcbd48` | Franchise_Responsibilities slot 7: `f_7000c7c4e0`, then for index >= 1 `f_700079e7f8` and the "Franch... | C |
| `0x7000bcbd80` | sets roster management to "MANUAL"/"AUTO" for "LINEUPS", "INJURIES", "SCOUTING", "MANAGEMENT" usi... | C |
| `0x7000bcc218` | destructor: calls `f_7000c7be24` then frees the object | I |
| `0x7000bcc23c` | returns the +`0xca0` pointer with the `"Franchise_Responsibilities"` name | C |
| `0x7000bcc248` | slot 10: string at +`0x718` and the [.. +`0x700`] field packed into the out struct | I |
| `0x7000bcc26c` | deleting thunk: tail-calls free | I |
| `0x7000bcc270` | slot 2 of vtable `0x70021b94e0`: +`0x18` bounds check, spills, tail `f_700089b3c0` | I |
| `0x7000bcc2fc` | slot 3 of vtable `0x70021b94e0`: null/range guards then an indirect dispatch on `x1` | I |
| `0x7000bcc34c` | slot 4 getter for +`0x18` | I |
| `0x7000bcc354` | slot 5 stub returning constant 1 | I |
| `0x7000bcc35c` | slot 1: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000bcc380` | adjustor thunk over +`0x10`/+`0x20` carrying an `x4` method pointer | I |
| `0x7000bcc39c` | compares the argument with "RIGHT" by strcasecmp and updates the pitcher stat tabs (`f_7000cf3e84`,... | C |
| `0x7000bcc448` | toggles byte at +`0x3a9` then tails `f_7000bcc470` | I |
| `0x7000bcc460` | forwarder to `f_7000bcc470`, the `"PITCHER_STATS_TAB"` row filler | C |
| `0x7000bcc470` | fills the pitcher-stats tab row (`"PITCHER_STATS_TAB"`, "PLAYERS", `"NUM_PLAYERS"`) and tails f_7000d... | C |
| `0x7000bcc528` | RttsMatchupStats slot 8: sets the panel up (`f_7000df0e34`, `f_7000df0dd4`), calls `f_700183a0b0` on `x2`... | C |
| `0x7000bcc638` | constructor memsets `0x312` bytes and installs vtable at +`0x4f0` | I |
| `0x7000bcc674` | RttsMatchupStats slot 6: resolves player key `0xd06`, stores bit 0 of `f_70006b9da4`'s result at +0x3... | C |
| `0x7000bcc6c0` | clears +`0x3a8` and resolves object named at +`0x760` | I |
| `0x7000bcc774` | 4-byte slot 7 thunk tail-calling `f_70007df4d0` | I |
| `0x7000bcc778` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bcc79c` | returns the +`0x6b0` pointer with the "RttsMatchupStats" name | C |
| `0x7000bcc7a8` | slot 10: string at +`0x718` plus the [.. +`0x4f8`] field written to the struct at `x8` | I |
| `0x7000bcc7cc` | deleting thunk: tail-calls free | I |
| `0x7000bcc7d0` | slot 2 of vtable `0x70021b95e0`: +`0x18` test then tail `f_700089b3c0` | I |
| `0x7000bcc85c` | slot 3 of vtable `0x70021b95e0`: guarded indirect dispatch on `x1` | I |
| `0x7000bcc8ac` | slot 4 getter for the +`0x18` field | I |
| `0x7000bcc8b4` | slot 5 stub returning 1 | I |
| `0x7000bcc8bc` | slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000bcc8e0` | adjustor thunk rebasing through +`0x10`/+`0x20` into the `x4` entry | I |
| `0x7000bcc8fc` | opens the RTTS message: clears +`0x98`, checks the `"calendar_date"` gate and shows "RTTSMessageOpen" | C |
| `0x7000bccbec` | reads a record via `f_700088e520` then dispatches record handlers | I |
| `0x7000bcccd0` | constant stub returning 2 | I |
| `0x7000bcccd8` | passes byte at +`0x98` to `f_7000466850` | I |
| `0x7000bccd00` | forwarder to `f_7000bccd10`, the `"MESSAGE_MUGSHOT_COACH_INDEX"` row filler | C |
| `0x7000bccd10` | fills the RTTS message row ("MESSAGE_NAME", "MESSAGE_TYPE", "MESSAGE_MUGSHOT_TYPE", "MESSAGE_DETA... | C |
| `0x7000bcd0bc` | RttsMessages slot 8: fills the message list (`f_70004667fc`, `f_7000467ab0`) and sets whether it is e... | C |
| `0x7000bcd398` | constructor installing vtable from +`0x698` and clearing +`0x98` | I |
| `0x7000bcd3cc` | RttsMessages slot 6: calls `f_7000466950` (the "Unknown" label) and tails `f_70004677dc` | C |
| `0x7000bcd3e8` | 4-byte slot 7 thunk tail-calling `f_70007df4d0` | I |
| `0x7000bcd3ec` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bcd410` | returns the +`0x717` pointer with the "RttsMessages" name | C |
| `0x7000bcd41c` | slot 10: string at +`0x718` and the [.. +`0xb58`] field into the out struct | I |
| `0x7000bcd440` | deleting thunk tail-calling free | I |
| `0x7000bcd444` | slot 2 of vtable `0x70021b9710`: +`0x18` bounds test, spills, tail `f_700089b3c0` | I |
| `0x7000bcd4d0` | slot 3 of vtable `0x70021b9710`: guards on `x1`, +`0x18` and +`0xc0` then dispatch through `x1` | I |
| `0x7000bcd520` | slot 4 getter for +`0x18` | I |
| `0x7000bcd528` | slot 5 constant stub returning 1 | I |
| `0x7000bcd530` | slot 1: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000bcd554` | adjustor thunk: +`0x10`/+`0x20` rebase then an `x4` dispatch | I |
| `0x7000bcd570` | returns 0 | I |
| `0x7000bcd578` | returns 0 and tails `f_7000bcd590` | I |
| `0x7000bcd580` | forwarder to `f_7000bcd590`, the `"FOCUSED_MILESTONE_AT_INDEX"` table filler | C |
| `0x7000bcd590` | fills the milestone row ("FOCUSED_MILESTONE_AT_INDEX", "CATEGORY_NAME", "TOTAL_MILESTONE_PROGRESS... | C |
| `0x7000bcd75c` | returns 0 | I |
| `0x7000bcd764` | constructor installing vtable loaded from +`0x7b0` | I |
| `0x7000bcd794` | RttsMilestones tab widget, vtable slot 6: a 5-line thunk that tail-calls the shared widget method... | I |
| `0x7000bcd798` | slot 7 handler: calls `f_70007df4d0`, then tail-calls `f_70007df44c` with the reward-info label at `x1`... | C |
| `0x7000bcd7c4` | renders the RttsMilestones tab: zeroes the frame args for `f_7000df0e34`, then walks `x21` rows with... | I |
| `0x7000bcd844` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bcd868` | tab-name getter: returns the pointer `0x53d` bytes into the widget's string block, the RttsMileston... | C |
| `0x7000bcd874` | fills the `0x18`-byte out-struct at `x8` with a pointer to +`0x718`+`0x10` and the first pointer of the t... | I |
| `0x7000bcd898` | slot 1 of the list vtable `0x70021b9828`: frees the object at `x0` by tail-calling free | C |
| `0x7000bcd89c` | checked append for list vtable `0x70021b9828`: gates on the +`0x18` end pointer against `x3`, reallocat... | I |
| `0x7000bcd928` | bounds-checked element accessor of vtable `0x70021b9828`: bails on null `x1`, on the +`0x18` bound vs x... | I |
| `0x7000bcd978` | returns the pointer field at +`0x18` (list end/owner) from vtable slot 4 of `0x70021b9828` | I |
| `0x7000bcd980` | returns the constant 1 from vtable slot 5 of `0x70021b9828` (element size or capability flag) | I |
| `0x7000bcd988` | destructor body of the 3-slot vtable `0x70021b9868`: calls `f_700088feb8`, then tail-calls `f_70008b85`... | I |
| `0x7000bcd9ac` | virtual thunk of vtable `0x70021b9868` slot 2: dispatches the pointer at `x0`+`0x10` biased by (`x0`+`0x20`... | I |
| `0x7000bcd9c8` | slot 1 of the name-keyed map vtable `0x70021b9890`: destroys the map by tail-calling free | C |
| `0x7000bcd9cc` | `std::string`-keyed map insert/find, vtable `0x70021b9890` slot 2: checks the +`0x18` hint, compares ke... | I |
| `0x7000bcdc14` | name-keyed map slot 3: same strlen/memmove key compare as slot 2, reaching `f_70000e3894` when the... | I |
| `0x7000bcdd74` | returns the node's key/size field at +`0x18` for the `0x70021b9890` map (slot 4) | I |
| `0x7000bcdd7c` | returns constant 2 from vtable slot 5 of the `0x70021b9890` map (node kind marker) | I |
| `0x7000bcdd84` | constructor stub of vtable `0x70021b98d0`: spills `x0` to the stack and calls `f_7001541118` | I |
| `0x7000bcdda8` | virtual thunk of vtable `0x70021b98d0` slot 2: dispatches the pointer at `x0`+0x8 biased by (`x0`+`0x18`)>>1 | I |
| `0x7000bcddc4` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at +`0x8c0`+`0x10`, the +0x8 pay... | I |
| `0x7000bcde08` | equality predicate: compares the +0x8 pointer and then the +`0x10` pair of `x0` and `x1`, returning 1 o... | I |
| `0x7000bcde48` | clears byte behind the pointer at +`0x820` | I |
| `0x7000bcde5c` | looks up a UI item, reads its type_id field and dispatches to `f_70007dbf20`/`f_7000a65a70`; returns... | C |
| `0x7000bcdf40` | thin wrapper that tail-calls `f_7000bcdf50`, the binder that publishes the CAN_SHOW_STANDARD_PACKAG... | C |
| `0x7000bcdf50` | fills the `0x60`-byte package row at `x0`+`0x968` from the focused-package fields and tail-calls f_7000... | C |
| `0x7000bcdff0` | constructor installing vtable loaded from +`0x928` | I |
| `0x7000bce020` | Rtts_Packages_Main widget, vtable `0x70021b9938` slot 6: 4-byte thunk to the shared widget method f... | I |
| `0x7000bce024` | Rtts_Packages_Main vtable slot 7: 4-byte thunk to the shared widget method `f_70007df4d0` | I |
| `0x7000bce028` | renders the Rtts_Packages_Main tab: zeroed frame args into `f_7000df0e34`, then row work through f_... | I |
| `0x7000bce0d4` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bce0f8` | tab-name getter returning the Rtts_Packages_Main label at widget offset +`0x663` | C |
| `0x7000bce104` | writes a `0x18`-byte descriptor at `x8`: the +`0x718`+`0x10` pointer plus the first pointer of the entry... | I |
| `0x7000bce128` | slot 1 of list vtable `0x70021b99a0`: releases the object with a tail call to free | C |
| `0x7000bce12c` | checked append for list vtable `0x70021b99a0`: compares the +`0x18` end pointer with `x3`, grows via f_... | I |
| `0x7000bce1b8` | bounds-checked accessor of vtable `0x70021b99a0`: rejects null `x1`, the +`0x18` bound over `x3` and a nu... | I |
| `0x7000bce208` | getter for the +`0x18` field of the `0x70021b99a0` list (slot 4) | I |
| `0x7000bce210` | vtable slot 5 of `0x70021b99a0` returns the constant 1 | I |
| `0x7000bce218` | destructor body of 3-slot vtable `0x70021b99e0`: calls `f_700088feb8`, then tail-calls `f_70008b8530` t... | I |
| `0x7000bce23c` | virtual thunk of vtable `0x70021b99e0` slot 2: dispatches the `x0`+`0x10` pointer biased by (`x0`+`0x20`)>>1 | I |
| `0x7000bce258` | column-toggle handler: strcasecmp of the argument against the RIGHT label at `x1`+`0x20c`, then appli... | C |
| `0x7000bce304` | reads byte into +`0x3a9` then calls `f_7000bcecb0` | I |
| `0x7000bce34c` | predicate form of the RIGHT check: strcasecmp against `x1`+`0x20c` and returns 0 when the text differs | C |
| `0x7000bce3d8` | returns 0 | I |
| `0x7000bce3e0` | returns 0 and tails `f_7000bce400` | I |
| `0x7000bce3f0` | wrapper that tail-calls `f_7000bce400`, the team-rivalry row publisher | C |
| `0x7000bce400` | fills the `0x1e0`-byte roster/team-rivalry row at `x0`+`0xb78` from DISPLAYED_TEAM_NAME and zeroes the... | C |
| `0x7000bce5f4` | renders the Relationships tab: opens the frame with `f_7000df0e34`, then over 172 elided ops reads... | I |
| `0x7000bce8e0` | constructor clearing +`0x3a8`/+`0x3aa` and installing vtable from +`0xc70` | I |
| `0x7000bce954` | Relationships on-enter: calls `f_70007df4cc`, reloads the table via `f_700042dd60`/`f_700042df70` and w... | I |
| `0x7000bcea10` | looks up object id `0xd06` via table at +`0x760` | I |
| `0x7000bcec68` | Relationships on-exit: clears the byte at +`0x3a9` and the stack slot, then calls `f_7000ab0188`/f_70... | I |
| `0x7000bcecb0` | looks up id `0xd06` and walks its entries | I |
| `0x7000bcf01c` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bcf040` | tab-name getter returning the Relationships label at widget offset +`0xb63` | C |
| `0x7000bcf04c` | writes a `0x18`-byte descriptor at `x8` from the +`0x718`+`0x10` pointer and the first pointer of the ent... | I |
| `0x7000bcf070` | slot 1 of list vtable `0x70021b9ae8`: tail-calls free on the object | C |
| `0x7000bcf074` | checked append for list vtable `0x70021b9ae8`: +`0x18` end-pointer test against `x3`, realloc through f... | I |
| `0x7000bcf100` | bounds-checked accessor of vtable `0x70021b9ae8`: three early exits (null `x1`, +`0x18` vs `x3`, null +0x... | I |
| `0x7000bcf150` | slot 4 getter of vtable `0x70021b9ae8`: returns the +`0x18` field | I |
| `0x7000bcf158` | slot 5 of vtable `0x70021b9ae8` returns the constant 1 | I |
| `0x7000bcf160` | destructor body of 3-slot vtable `0x70021b9b28`: `f_700088feb8` first, then a tail call to `f_70008b8530` | I |
| `0x7000bcf184` | virtual thunk of vtable `0x70021b9b28` slot 2: dispatch the `x0`+`0x10` pointer biased by (`x0`+`0x20`)>>1 | I |
| `0x7000bcf1a0` | memsets and clears +`0x996`, walks pointer at +`0x730` | I |
| `0x7000bcf348` | reads byte into +`0x998` then calls `f_7000bcfa00` | I |
| `0x7000bcf390` | reads halfword into +`0x994` through `f_70008bb110` | I |
| `0x7000bcf3d0` | reads halfword, compares with `0x1fe`, calls `f_7000bcfaf0` | I |
| `0x7000bcf47c` | range-checks +`0x994`/+`0x996` against `0x1fe` and returns boolean | I |
| `0x7000bcf594` | indexes table at +`0x198` by halfword +`0x994` after range check | I |
| `0x7000bcf5d8` | range-checks +`0x994`/+`0x996` then walks the entry list | I |
| `0x7000bcf6f8` | forwards to `f_7000bcfa00` and returns 0 | I |
| `0x7000bcf710` | calls `f_7000412680` and returns 0 | I |
| `0x7000bcf730` | wrapper that tail-calls `f_7000bcf740`, the equipment-page publisher | C |
| `0x7000bcf740` | fills the equipment page at `x0`+`0xca8` with slot/item counts, the focused slot and the player textu... | C |
| `0x7000bcf9bc` | triggers SaveUserInventory START then refreshes the inventory | C |
| `0x7000bcfa00` | switches on the byte at +`0x998` (0..0xf) and forwards the object at +`0x190` to the matching f_70016... | I |
| `0x7000bcfaf0` | clears 16 bytes at +`0x999` and walks the +`0x730` pointer | I |
| `0x7000bcfbdc` | constructor clearing +`0x994`, memset, vtable from +`0x908` | I |
| `0x7000bcfd4c` | BpEquipment on-enter: tests the +`0xf38` list head for an element, builds the anonymised inventory... | C |
| `0x7000bcfdb8` | looks up id `0xd06` then queries helpers on +`0x188` | I |
| `0x7000bcff2c` | BpEquipment on-exit: guards on the sign of `x1`, drops the +`0x730` handle, runs the four UI teardown... | I |
| `0x7000bcffdc` | vtable slot 8 thunk of BpEquipment: loads the function pointer at [*`x0`+`0x48`], dispatches it, then... | I |
| `0x7000bd0008` | renders the BpEquipment tab body: frame start via `f_7000df0e34`, then item rows through `f_7000df0a`... | I |
| `0x7000bd0224` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000bd0248` | tab-name getter returning the BpEquipment label at widget offset +`0x977` | C |
| `0x7000bd0254` | writes the `0x18`-byte descriptor at `x8` from the +`0x718`+`0x10` pointer and the entry at +`0x910` | I |
| `0x7000bd0278` | slot 1 of list vtable `0x70021b9ca8`: destroys the list by tail-calling free | C |
| `0x7000bd027c` | checked append for list vtable `0x70021b9ca8`: +`0x18` end pointer vs `x3`, grow via `f_70008b84b0`/f_700... | I |
| `0x7000bd0308` | bounds-checked accessor of vtable `0x70021b9ca8`: null `x1`, +`0x18` over `x3` and null +`0xc0` all skip th... | I |
| `0x7000bd0358` | slot 4 getter of vtable `0x70021b9ca8`: returns the +`0x18` field | I |

</details>
