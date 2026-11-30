_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 5 of 7: 3,500 functions read from their own code (1,150 confirmed by a string or a named callee, 2,339 inferred from the operations, 11 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000a80000</code> to <code>0x7000abffff</code> · 1,157 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000a8f0f8` | gets text id `0x32` and calls four `f_7000de` helpers | I |
| `0x7000a8f180` | resolves `SatValHorizontalSelector` widget via `f_7000aa60e4` and applies value | I |
| `0x7000a8f270` | resolves `SatValHorizontalSelector` widget via `f_7000aa60e4` and applies value | I |
| `0x7000a8f360` | iterates entries from byte flag and calls `f_70004aa610` | I |
| `0x7000a8f4b8` | formats text with snprintf and calls `f_70008bf980` | I |
| `0x7000a8f700` | looks up object, compares names, resets field at `+0x28` | I |
| `0x7000a8f854` | zip signature test: compares the first 32-bit word of the buffer with the local-file-header magic... | I |
| `0x7000a8f86c` | initializes the zip-file object: stores `x1` at `+0x8`, zeroes `+0x10`/`+0x20`/`+0x28` and sets the vtable... | I |
| `0x7000a8f890` | empty function, 5 lines: prologue and return only; no operations and no body | I |
| `0x7000a8f894` | deleting destructor: `f_7000a8f890` then free | I |
| `0x7000a8f8c0` | opens a zip pak: checks the `0x4b50` PK header, clears the `+0x28` count and logs the pak's file count | C |
| `0x7000a8f970` | looks a file up by name in the open pak and unpacks it, comparing names with strcasecmp/strcmp | C |
| `0x7000a8fb1c` | zlib `1.2.12` inflate wrapper for one pak entry: reads the `+0x8` method word, reports init failure... | C |
| `0x7000a8fcb4` | reads the `DATA_REWARDS` `CURRENT_REWARD` entry for the current `team_id` and returns the `item`... | C |
| `0x7000a8fd9c` | reads count at `+0xa0` and compares with 4 | I |
| `0x7000a8fde0` | builds the reward list from `DATA_REWARDS`: walks `items`/`item_archetype_id` and collects... | C |
| `0x7000a8ff50` | thin tail thunk into `f_7000a8ff60`, the `TEAM_INX` table fill; forwards `x0` unchanged | I |
| `0x7000a8ff60` | vtable slot 289: writes the `0x20`-byte `TEAM_INX` entry at `+0xe18` plus a descriptor at `x1`, then ta... | C |
| `0x7000a8fff4` | ol_RewardPopup virtual slot 8: resets the popup through `f_7000df0dd4` and reloads the reward index... | C |
| `0x7000a90078` | installs vtable `+0x2b8` and initialises a 64-bit value | I |
| `0x7000a900b0` | ol_RewardPopup destructor slot: 4-byte tail thunk to `f_70007e10f0` | C |
| `0x7000a900b4` | deleting destructor: `f_7000a900b0` then free | I |
| `0x7000a900d8` | ol_RewardPopup slot 6: calls `f_70007df4cc` then clears the `+0x98` dword | C |
| `0x7000a900fc` | ol_RewardPopup slot 7: fetches the `CURRENT_REWARD` record at `+0x1f8` and pushes it into the popup | C |
| `0x7000a90178` | reads object at `+0xed8` and calls `f_70009b6920` | I |
| `0x7000a901ec` | screen registration for `ol_RewardPopup`: builds the path, matches names with strcasecmp, one ind... | C |
| `0x7000a90368` | opens ol_RewardPopup from object at `+0x1f8` | C |
| `0x7000a903b8` | finds the loaded `ol_RewardPopup` object by name (strcmp) and re-binds it with the `+0xff` argument | C |
| `0x7000a90444` | ol_RewardPopup slot 4: returns the object's name pointer at `+0x80e` | C |
| `0x7000a90450` | ol_RewardPopup slot 10: fills an `0x18`-byte triple in `x8` from the `+0x718` word (`+0x10`) and the `+0x2`... | I |
| `0x7000a90474` | vector vtable `0x70021a1330` slot 1: tail-calls free() on the container storage | C |
| `0x7000a90478` | bounds-checked element fetch for the vector: returns early when `x3` >= `LD64[x0+0x18]`, else tails f... | I |
| `0x7000a90504` | guarded virtual call: dispatches through `LD64[x1+0xc0]` only when `x1` and the `+0x18` bound allow it | I |
| `0x7000a90554` | getter: returns the count/size word at `+0x18` of the container | I |
| `0x7000a9055c` | constant accessor: returns 1 as this container's kind tag | I |
| `0x7000a90564` | destructor: calls `f_700088feb8` then tails to `f_70008b8530` | I |
| `0x7000a90588` | adjustor thunk: `x0` = `LD64[x0+0x10]` + (`LD64[x0+0x20]` >> 1), then virtual dispatch through `x4` | I |
| `0x7000a905a4` | `std::string` vtable `0x70021a1398` slot 1: tail-calls free() on the string buffer | C |
| `0x7000a905a8` | `std::string` virtual `0x70021a1398` slot 2: bounds check at `+0x18`, then strlen+memmove to rewrite th... | C |
| `0x7000a907f0` | `std::string` virtual `0x70021a1398` slot 3: second mutator using strlen/memmove with a length_error... | C |
| `0x7000a90950` | string vtable slot 4: returns the length word at `+0x18` | I |
| `0x7000a90958` | string vtable slot 5: constant 2 | I |
| `0x7000a90960` | vtable `0x70021a13d8` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a90984` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x4` | I |
| `0x7000a909a0` | allocates an `0x20`-byte node and fills it with the `+0x3c8`-derived vtable word plus two words from `x19` | I |
| `0x7000a909e4` | equality comparator for a key: compares the `+0x8` pointers then the `+0x10` pair, returns 1 when equal | I |
| `0x7000a90a24` | installs vtable `+0x400`, tail `f_7000ab3610` | I |
| `0x7000a90a54` | `OnlineHRD` vtable slot 0 destructor thunk: tails to `f_7000ab3610` | C |
| `0x7000a90a58` | deleting destructor: `f_7000a90a54` then free | I |
| `0x7000a90a7c` | `OnlineHRD` slot 6: switches the online mode to 4 and logs the transition | C |
| `0x7000a90a94` | `OnlineHRD` slot 7: on teardown, skips a negative mode, resets with `f_70009d5320` and restores the mode | C |
| `0x7000a90adc` | `OnlineHRD` slot 4: returns the object's name pointer at `+0xe75` | C |
| `0x7000a90ae8` | `OnlineHRD` slot 10: writes the `0x18`-byte typeinfo triple in `x8` from the `+0x9c0` word and the `+0x718`... | I |
| `0x7000a90b0c` | installs vtable `+0x468`, tail `f_7000ab3610` | I |
| `0x7000a90b3c` | `ShowLive` vtable slot 0 destructor thunk: tails to `f_7000ab3610` | C |
| `0x7000a90b40` | deleting destructor: `f_7000a90b3c` then free | I |
| `0x7000a90b64` | `ShowLive` slot 6: enters the `In Play Now Live` mode (to 5) and starts its setup flow | C |
| `0x7000a90bf0` | `ShowLive` slot 7: tears down the In Play Now Live state via `f_70007ae5bc` and restores the mode | C |
| `0x7000a90c40` | `ShowLive` slot 4: returns the name pointer at `+0x82` | C |
| `0x7000a90c4c` | `ShowLive` slot 10: fills the `0x18`-byte output at `x8` from the `+0xa50` word and the `+0x718` global | I |
| `0x7000a90c70` | matches the "`challenge`" name at `+0xd87` and, when `x3` is given, sets the matchup_info_texture; re... | C |
| `0x7000a90cc0` | builds a paged, sorted result request: reads `offset`, `page`, `per_page` and `sort_column` and f... | C |
| `0x7000a912f4` | installs vtable `+0x500`, tail `f_7000ab3610` | I |
| `0x7000a91324` | COTW vtable slot 0 destructor thunk: tails to `f_7000ab3610` | C |
| `0x7000a91328` | deleting destructor: `f_7000a91324` then free | I |
| `0x7000a9134c` | COTW slot 6: switches the online mode to 1 and logs the transition | C |
| `0x7000a91364` | COTW slot 7: calls `f_70009d5320` and, when it returns non-null, switches the mode to 0 | C |
| `0x7000a9138c` | COTW slot 4: returns the name pointer at `+0xe8b` | C |
| `0x7000a91398` | COTW slot 10: writes the `0x18`-byte typeinfo triple in `x8` from the `+0x9a8` word | I |
| `0x7000a913bc` | `std::string` vtable `0x70021a1578` slot 1: tail-calls free() on the buffer | C |
| `0x7000a913c0` | `std::string` virtual `0x70021a1578` slot 2: bounds check at `+0x18` then strlen+memmove rewrite | C |
| `0x7000a91608` | `std::string` virtual `0x70021a1578` slot 3: reuses the `+0x18` storage with strlen+memmove and a throw... | C |
| `0x7000a91768` | string vtable slot 4: returns the length word at `+0x18` | I |
| `0x7000a91770` | string vtable slot 5: constant 2 | I |
| `0x7000a91778` | vtable `0x70021a15b8` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9179c` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x4` | I |
| `0x7000a917b8` | allocates an `0x20`-byte node holding the `+0x5a8`-derived vtable word and two words from `x19` | I |
| `0x7000a917fc` | equality comparator for a key: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a9183c` | formats a chat key with snprintf("`CHATTEXT_%d_%d`", ...) and posts it to the chat widget at `+0xb30` | C |
| `0x7000a918d4` | installs vtable `+0xb30`, calls `f_70009b8d60` then `f_70009f0720` | I |
| `0x7000a9195c` | teardown thunk: installs the `+0x630` vtable word, then virtual-deletes the inner object | I |
| `0x7000a91984` | vtable `0x70021a15f0` slot 1: runs the class installer `f_7000a918d4` then `f_7001541118` on `x29+0x18` | I |
| `0x7000a919b0` | sends a chat message via `f_70009f00e0` | C |
| `0x7000a91ddc` | reads length `+0x34` and buffer `+0x38`, calls `f_700092ae20` | I |
| `0x7000a91edc` | returns the string data pointer: `+0x11` for the SSO form, else the heap pointer at `+0x20` | I |
| `0x7000a91ef4` | destroys the inner object through its vtable (`+0x8`) and frees it | I |
| `0x7000a91f38` | destructor: installs the `+0xb40` vtable word, virtual-deletes the inner object, then tail-calls free | I |
| `0x7000a91f7c` | formats a chat key with snprintf("`CHATOOB_%d_%d`", ...) and posts it to the widget at `+0xb90` | C |
| `0x7000a92014` | installs vtable `+0xb90`, calls `f_70009b8d60` then `f_70009f0720` | I |
| `0x7000a9209c` | vtable `0x70021a1660` slot 1: runs `f_7000a92014` then `f_7001541118` on the `+0x18` tail; two trap sites | I |
| `0x7000a920d0` | sends a chat message via `f_70009f00e0` on another channel | C |
| `0x7000a924fc` | reads message `+0x38`, calls `f_700092ae20` then `f_70004811d4` | I |
| `0x7000a925fc` | string data-pointer getter (SSO `+0x11` or heap `+0x20`) for the `0x70021a1660` object | I |
| `0x7000a92614` | registers the `HitZone` widget: calls `f_70004811d4` with `x1`=1 on the `+0xe48` object and returns 0 | C |
| `0x7000a92640` | reads flag `+0x59c` then pitch field `+0x26`, defaults 2 | I |
| `0x7000a92700` | reads flag `+0x59c` then pitch field `+0x26`, defaults 2 | I |
| `0x7000a927b8` | returns signed byte `+0x71` chosen by bit 1 of `+0x72` | I |
| `0x7000a927cc` | checks pitch type `0x1c` in `BASERUNNING` and flag `+0x72` | I |
| `0x7000a92860` | returns whether byte [`0xa0`]`+0xa2` is non-zero | I |
| `0x7000a9289c` | flips the `+0x5c0` flag and reloads either the `DATA_STATS_ONLINE` or the plain `DATA_STATS` row | C |
| `0x7000a9296c` | parses atoi value and stores it via `f_70009c2b80` | I |
| `0x7000a92acc` | loads `DATA_ITEM_PLAYER` records, 2133 ops | C |
| `0x7000a92c00` | resolves the `DATA_ITEM_PLAYER` record (key at `+0xdc4`, sub-key `+0xb91`) and returns 0; three trap... | C |
| `0x7000a92c70` | discards a PXP reroll: validates the item id at `+0x470` and rewrites `pxp_level_replaced` and the... | C |
| `0x7000a93518` | parses an `ITEM_MODS` entry (`category`, `rarity`, `item` via atoi) into the `item`'s mod group list | C |
| `0x7000a93af0` | walks the `item_ids` table for the running game mode, advancing `cur_idx` and rebuilding the toke... | C |
| `0x7000a94b08` | attaches the `captain` entry (`captain_id` from `+0x454`) to the lineup under the `CAPT` key | C |
| `0x7000a94bb0` | emits the `tutorial` entry: reads `item_id` (`+0x454`) and the `+0x470` flag and writes the item id back | C |
| `0x7000a94d70` | writes `cur_reroll_upgrade_id` and the `reroll_upgrade` block for the selected item id at `+0x454` | C |
| `0x7000a94fd0` | swaps a reroll upgrade: copies `swap_in_upgrade_id` and `upgrade_level` into the item when `+0x470`... | C |
| `0x7000a95224` | forwards object at `+0x5c8` to `f_70008c2508` | I |
| `0x7000a95240` | tail thunk into `f_7000a95250`, the `ATTRIBUTE_CATEGORY` table fill | I |
| `0x7000a95250` | vtable slot 290: builds the `PLAYER` attribute table (`NUM_ATTRIBS`/`ATTRNAME`/`ATTRVAL`) at `+0x2`... | C |
| `0x7000a957c8` | resolves `+0x5e0` vtable, zeroes `+0xb0` and `+0xc0`, render calls | I |
| `0x7000a95950` | installs vtable `+0x5e0`, uses `+0x628`, calls `f_7000a981d0` | I |
| `0x7000a95ac4` | deleting destructor: `f_7000a95950` then free | I |
| `0x7000a95ae8` | `ItemPlayerCard` slot 6 (reset): zeroes `+0x5a0`/`+0x59c`/`+0x608`/`+0x640` and fills `+0x5c8` with `0x09` bytes | C |
| `0x7000a95b70` | `ItemPlayerCard` slot 7: allocates a `0x20`-byte node for the card's `+0xc50` widget and links it | C |
| `0x7000a95c58` | copies baserunning state at `+0xa0` with memcpy | I |
| `0x7000a95ce8` | `ItemPlayerCard` slot 8 (draw): reads `DATA_ITEM_PLAYER` and lays out the card text, incl.... | C |
| `0x7000a96510` | builds pitch vector and strings, calls `f_7000a9776c` | I |
| `0x7000a96660` | compares `+0x30` with other's `+0x38`, stores at `+0x2a0` | I |
| `0x7000a9670c` | setter: stores `x0` into the `+0x2a0` field of the object at `x8` | I |
| `0x7000a9671c` | clears object at `+0x2a0` via `f_7000898990` | I |
| `0x7000a96738` | allocates a card object and builds it via `f_7000a957c8` | I |
| `0x7000a96838` | memsets card struct at `+0x474` and sets render fields | I |
| `0x7000a96980` | formats the four skill labels (`PITCHING`, `FIELDING`, `BATTING`, `BASERUNNING`) with snprintf in... | C |
| `0x7000a96b90` | rebuilds the `market_history` list on the item card: clears `+0x5a0` and appends the rows keyed at... | C |
| `0x7000a97130` | computes the PXP upgrade-button state from `cur_level`, `my_seq`, `next_pxp_at` and `seq_total` | C |
| `0x7000a97640` | compares pointer `+0x60` with the other object's `+0x68` | I |
| `0x7000a9776c` | copies `ItemPlayerCard` fields and stores at `+0x4c0` | C |
| `0x7000a97940` | `ItemPlayerCard` slot 4: returns the name pointer at `+0x841` | C |
| `0x7000a9794c` | `ItemPlayerCard` slot 10: writes the `0x18`-byte typeinfo triple in `x8` from the `+0x608` word | I |
| `0x7000a97970` | `std::vector` bounds check on the container at `+0x4c0`; throws length_error through `f_700000e650` | C |
| `0x7000a97990` | rebuilds vector via `f_7000a97adc` after memmove | I |
| `0x7000a97adc` | vector bounds throw on `+0x4c0` followed by operator delete of the container | C |
| `0x7000a97af0` | vtable `0x70021a18a0` slot 1: tail-calls free() on the container storage | C |
| `0x7000a97af4` | bounds-checked element fetch for vtable `0x70021a18a0`: early return when `x3` >= `+0x18`, else tails f... | I |
| `0x7000a97b80` | guarded virtual call through `LD64[x1+0xc0]` when `x1` and the `+0x18` bound allow it | I |
| `0x7000a97bd0` | getter: returns the count/size word at `+0x18` | I |
| `0x7000a97bd8` | constant accessor: returns 1 | I |
| `0x7000a97be0` | destructor: calls `f_700088feb8` then tails to the base destructor `f_70008b8530` | I |
| `0x7000a97c04` | adjustor thunk: `x0` = `LD64[x0+0x10]` + (`LD64[x0+0x20]` >> 1), then dispatch through `x4` | I |
| `0x7000a97c20` | `std::string` vtable `0x70021a1908` slot 1: tail-calls free() on the buffer | C |
| `0x7000a97c24` | `std::string` virtual `0x70021a1908` slot 2: bounds check at `+0x18` then strlen+memmove rewrite | C |
| `0x7000a97e6c` | `std::string` virtual `0x70021a1908` slot 3: writes the result string through strlen+memmove with a t... | C |
| `0x7000a97fcc` | string vtable slot 4: returns the length word at `+0x18` | I |
| `0x7000a97fd4` | string vtable slot 5: constant 2 | I |
| `0x7000a97fdc` | vtable `0x70021a1948` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a98000` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x4` | I |
| `0x7000a9801c` | allocates an `0x20`-byte node holding the `+0x938`-derived vtable word and two words from `x19` | I |
| `0x7000a98060` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a980a0` | vtable `0x70021a1980` slot 1: tail-calls free() on the container storage | C |
| `0x7000a980a4` | element replace/insert: bounds check, allocates `0x20` bytes and tails `f_700089ae80` with the `+0xc0`... | I |
| `0x7000a9810c` | indexed element access at `+0x10` + (`x3` << 4), forwarding to `f_700089b160` with the `+0x620` field | I |
| `0x7000a9815c` | getter: returns the size word at `+0x18` | I |
| `0x7000a98164` | constant accessor: returns 3 | I |
| `0x7000a9816c` | vtable `0x70021a19c0` slot 1: tail thunk to `f_70008b8530` | I |
| `0x7000a98170` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x1` | I |
| `0x7000a9818c` | equality comparator with reversed operands: `x1`'s `+0x8` pointer and `+0x10` pair against `x0`'s | I |
| `0x7000a981d0` | linear search in vector at `+0x8` for pointer `x1` | I |
| `0x7000a9838c` | vtable `0x70021a19f0` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a983b0` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x2` | I |
| `0x7000a983cc` | allocates an `0x20`-byte node holding the `+0x9e0`-derived vtable word and two words from `x19` | I |
| `0x7000a98410` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a98450` | iterates vector at `+0x0` and rebuilds via `f_7000a97adc` | I |
| `0x7000a986e0` | walks `0x18`-byte elements calling `f_7000a9776c` | I |
| `0x7000a98830` | builds card row from `f_7000a96510` and `f_7000a989c0` | I |
| `0x7000a989a0` | `std::vector` bounds check on the `+0x4c0` container, throwing through `f_700000e650` | C |
| `0x7000a989c0` | iterates list at `+0x10` calling `f_70004811d4` | I |
| `0x7000a98b74` | second `HitZone` registration: calls `f_70004811d4` on `+0xe48` with `x1`=1 and returns 0 | C |
| `0x7000a98ba0` | reads flag `+0x5a0` then pitch field `+0x26`, defaults 2 | I |
| `0x7000a98c60` | reads flag `+0x5a0` then pitch field `+0x26`, defaults 2 | I |
| `0x7000a98d18` | returns signed byte `+0x71` chosen by bit 1 of `+0x72` | I |
| `0x7000a98d2c` | checks pitch type `0x1c` in `BASERUNNING` via `f_7000a9b9a0` | I |
| `0x7000a98dc0` | returns whether byte [`0xa0`]`+0xa2` is non-zero | I |
| `0x7000a98dfc` | flips the `+0x5c0` flag and reloads the advanced (`DATA_STATS_ADV_ONLINE`) stats row | C |
| `0x7000a98f38` | parses atoi and loads `DATA_ITEM_PLAYER` records, 1186 ops | C |
| `0x7000a990a0` | walks the `appearance_names` token list for `item_ids`/`cur_idx` and rebuilds the `player` appear... | C |
| `0x7000a99e74` | appearance-panel copy of the `captain` setup: writes `captain_id`/`CAPT` from the `+0x454` slot | C |
| `0x7000a99f20` | advances the `item_id`/`game_mode_id` pair, checking `+0x454`+1 and `+0x470`+1 before writing | C |
| `0x7000a9a0d0` | writes `cur_reroll_upgrade_id` into the reroll `Upgrade` block of the selected item (`+0x454`) | C |
| `0x7000a9a300` | swap-in upgrade copy on the appearance card: validates `+0x470` and writes `swap_in_upgrade_id` and... | C |
| `0x7000a9a554` | forwards object at `+0x5c8` to `f_70008c2508` | I |
| `0x7000a9a570` | tail thunk into `f_7000a9a580`, the second `ATTRIBUTE_CATEGORY` table fill | I |
| `0x7000a9a580` | vtable slot 291: builds the second `PLAYER` attribute table at `+0x720` (`NUM_ATTRIBS`/`ATTRNAME`/... | C |
| `0x7000a9aa38` | resolves `+0x698` vtable, zeroes fields, render calls | I |
| `0x7000a9ab84` | installs vtable `+0x698`, uses `+0x5e8`, calls `f_7000a9d1f0` | I |
| `0x7000a9ac50` | deleting destructor: `f_7000a9ab84` then free | I |
| `0x7000a9ac74` | ItemPlayerCard_Old slot 6 (reset): zeroes `+0x5a0`/`+0x5a4` and fills `+0x578`..`+0x590` with `0x0a` bytes | C |
| `0x7000a9acd0` | ItemPlayerCard_Old slot 7: allocates a `0x20`-byte node for the `+0xc50` widget and links it | C |
| `0x7000a9adb4` | copies baserunning state at `+0xa0`, calls `f_7000a9b730` | I |
| `0x7000a9ae44` | ItemPlayerCard_Old slot 8 (draw): lays out the old card from `DATA_ITEM_PLAYER` and... | C |
| `0x7000a9b5e0` | builds pitch vector and strings, calls `f_7000a9c78c` | I |
| `0x7000a9b730` | compares `+0x30` with `+0x38` and stores at `+0x718` | I |
| `0x7000a9b7dc` | setter: stores `x0` into the `+0x718` field of the object at `x8` | I |
| `0x7000a9b7ec` | resolves widget via `f_7000aa60e4` then `f_70007ddf00` | I |
| `0x7000a9b85c` | memsets card struct at `+0x474` and initialises render fields | I |
| `0x7000a9b9a0` | old-card copy of the four skill label formatter (`PITCHING`, `FIELDING`, `BATTING`, `BASERUNNING`) | C |
| `0x7000a9bbb0` | old-card `market_history` builder: clears the `+0x5a4` count and reads the `+0x5ce` key | C |
| `0x7000a9c150` | old-card PXP upgrade-button state from `cur_level`, `my_seq`, `next_pxp_at` and `seq_total` | C |
| `0x7000a9c660` | compares pointer `+0x60` with the other object's `+0x68` | I |
| `0x7000a9c78c` | copies ItemPlayerCard_Old fields and stores at `+0x4c0` | C |
| `0x7000a9c960` | ItemPlayerCard_Old slot 4: returns the name pointer at `+0x372` | C |
| `0x7000a9c96c` | old-card slot 10: writes the `0x18`-byte typeinfo triple in `x8` from the `+0x6b8` word | I |
| `0x7000a9c990` | old-card `vector` bounds check on the `+0x4c0` container, throwing through `f_700000e650` | C |
| `0x7000a9c9b0` | rebuilds vector via `f_7000a9cafc` after memmove | I |
| `0x7000a9cafc` | old-card `vector` bounds throw followed by operator delete of the container | C |
| `0x7000a9cb10` | vtable `0x70021a1bd8` slot 1: tail-calls free() on the container storage | C |
| `0x7000a9cb14` | old-card bounds-checked element fetch: early return when `x3` >= `+0x18`, else tails `f_700089b3c0` | I |
| `0x7000a9cba0` | guarded virtual call through `LD64[x1+0xc0]` when `x1` and the `+0x18` bound allow it | I |
| `0x7000a9cbf0` | old-card getter: returns the size word at `+0x18` | I |
| `0x7000a9cbf8` | old-card constant accessor: returns 1 | I |
| `0x7000a9cc00` | old-card destructor: calls `f_700088feb8` then tails to `f_70008b8530` | I |
| `0x7000a9cc24` | old-card adjustor thunk: `x0` = `+0x10` + (`+0x20` >> 1), then dispatch through `x4` | I |
| `0x7000a9cc40` | old-card `std::string` vtable `0x70021a1c40` slot 1: tail-calls free() on the buffer | C |
| `0x7000a9cc44` | old-card `std::string` virtual slot 2: bounds check at `+0x18` then strlen+memmove rewrite | C |
| `0x7000a9ce8c` | old-card `std::string` virtual slot 3: strlen+memmove result writer with a length_error path | C |
| `0x7000a9cfec` | old-card string getter: returns the length word at `+0x18` | I |
| `0x7000a9cff4` | old-card string constant accessor: returns 2 | I |
| `0x7000a9cffc` | vtable `0x70021a1c80` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9d020` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x4` | I |
| `0x7000a9d03c` | allocates an `0x20`-byte node holding the `+0xc70`-derived vtable word and two words from `x19` | I |
| `0x7000a9d080` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a9d0c0` | vtable `0x70021a1cb8` slot 1: tail-calls free() on the container storage | C |
| `0x7000a9d0c4` | element replace/insert: bounds check, allocates `0x20` bytes and tails `f_700089ae80` with the `+0xc0`... | I |
| `0x7000a9d12c` | indexed element access at `+0x10` + (`x3` << 4), forwarding to `f_700089b160` with the `+0x6d0` field | I |
| `0x7000a9d17c` | getter: returns the size word at `+0x18` | I |
| `0x7000a9d184` | constant accessor: returns 3 | I |
| `0x7000a9d18c` | vtable `0x70021a1cf8` slot 1: tail thunk to `f_70008b8530` | I |
| `0x7000a9d190` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x1` | I |
| `0x7000a9d1ac` | equality comparator with reversed operands: `x1`'s `+0x8` pointer and `+0x10` pair against `x0`'s | I |
| `0x7000a9d1f0` | linear search in vector at `+0x8` for pointer `x1` | I |
| `0x7000a9d3ac` | vtable `0x70021a1d28` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9d3d0` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x2` | I |
| `0x7000a9d3ec` | allocates an `0x20`-byte node holding the `+0xd18`-derived vtable word and two words from `x19` | I |
| `0x7000a9d430` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a9d470` | iterates vector at `+0x0` and rebuilds via `f_7000a9cafc` | I |
| `0x7000a9d700` | walks `0x18`-byte elements calling `f_7000a9c78c` | I |
| `0x7000a9d850` | builds card row from `f_7000a9b5e0` and `f_7000a9d9e0` | I |
| `0x7000a9d9c0` | vector bounds check on the `+0x4c0` container, throwing through `f_700000e650` | C |
| `0x7000a9d9e0` | tails `f_7001539c80` with text at `+0x4d5` and code 0xe | I |
| `0x7000a9db94` | CChallengeModuleSetupRaids::Start: allocates and wires the raid challenge object at `+0x2b8` | C |
| `0x7000a9dd1c` | CChallengeModuleRaidsSendInvite::Start: sends the queued invites and logs the sent count | C |
| `0x7000a9dd5c` | installs vtable `+0xd50`, forwards object to `f_70009a5c74` | I |
| `0x7000a9dd8c` | deleting destructor: `f_7000a9dd5c` then free | I |
| `0x7000a9ddb0` | CChallengeModuleRaidsJoinMatch::Start: creates the challenge and logs its creation | C |
| `0x7000a9df1c` | CChallengeModuleRaidsJoinMatch::Update: polls the match and logs when it is ready | C |
| `0x7000a9e0bc` | CChallengeModuleRaidsJoinGameSession::Start: builds the session id at `+0x164` and starts the join | C |
| `0x7000a9e330` | closes the pending session callback: clears `+0xa48` and reports `RaidGameSession`::`OnConnect` | C |
| `0x7000a9e380` | CChallengeModuleRaidsJoinGameSession::Update: state machine on `+0x8` (3/2/1) reporting local ready | C |
| `0x7000a9e494` | empty function, 5 lines: prologue and return only (CChallengeModuleRaidsMatchDone slot 2) | I |
| `0x7000a9e498` | builds Hello text then htons and `f_7000a49d68` | C |
| `0x7000a9e51c` | installs vtable `+0x90` and clears byte `+0xc9` of `+0xf08` object | I |
| `0x7000a9e540` | deleting destructor: `f_7000a9e51c` then free | I |
| `0x7000a9e564` | CChallengeModuleSetupRaids vtable slot 1: tail-calls free() | C |
| `0x7000a9e568` | returns the class name pointer at `+0xcb9` ("`CChallengeModuleSetupRaids`") | C |
| `0x7000a9e574` | virtual slot 8 of CChallengeModuleSetupRaids: constant 1 | I |
| `0x7000a9e57c` | CChallengeModuleRaidsSendInvite vtable slot 1: tail-calls free() | C |
| `0x7000a9e580` | returns the class name pointer at `+0xcc6` ("`CChallengeModuleRaidsSendInvite`") | C |
| `0x7000a9e58c` | virtual slot 8 of CChallengeModuleRaidsSendInvite: constant 1 | I |
| `0x7000a9e594` | returns the class name pointer at `+0xe99` ("`CChallengeModuleRaidsJoinMatch`") | C |
| `0x7000a9e5a0` | virtual slot 8 of CChallengeModuleRaidsJoinMatch: constant 1 | I |
| `0x7000a9e5a8` | CChallengeModuleRaidsJoinGameSession vtable slot 1: tail-calls free() | C |
| `0x7000a9e5ac` | returns the class name pointer at `+0xb6` ("`CChallengeModuleRaidsJoinGameSession`") | C |
| `0x7000a9e5b8` | virtual slot 8 of CChallengeModuleRaidsJoinGameSession: constant 1 | I |
| `0x7000a9e5c0` | returns the class name pointer at `+0xeb8` ("`CChallengeModuleRaidsMatchDone`") | C |
| `0x7000a9e5cc` | virtual slot 8 of CChallengeModuleRaidsMatchDone: constant 1 | I |
| `0x7000a9e5d4` | vtable `0x70021a1f90` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9e5f8` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x1` | I |
| `0x7000a9e614` | allocates an `0x20`-byte node holding the `+0xf80`-derived vtable word and two words from `x19` | I |
| `0x7000a9e658` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a9e698` | vtable `0x70021a1fc8` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9e6bc` | allocates an `0x20`-byte node holding the `+0xfb8`-derived vtable word and two words from `x19` | I |
| `0x7000a9e700` | adjustor thunk taking a bool: masks `x4` to one bit, then dispatches through `x5` | I |
| `0x7000a9e720` | equality comparator: `+0x8` pointers then the `+0x10` pair, 1 when equal | I |
| `0x7000a9e760` | vtable `0x70021a2000` slot 1: initialises the object through `f_7001541118` | I |
| `0x7000a9e784` | adjustor thunk: `x0` = `LD64[x0+0x8]` + (`LD64[x0+0x18]` >> 1), then dispatch through `x1` | I |
| `0x7000a9e7a0` | allocates an `0x20`-byte node holding the `+0xff0`-derived vtable word and two words from `x19` | I |
| `0x7000a9e7e4` | vtable slot 4: compares the double at `+0x8` and the 16-byte pair at `+0x10` of two objects; returns... | I |
| `0x7000a9e824` | initialises object: vtable `+0x28` at `+0x0`, zeroes `+0x8`..`+0x20` | I |
| `0x7000a9e844` | zeroes fields `+0x10`..`+0xa0`, vtable `+0x48` | I |
| `0x7000a9e888` | zeroes fields `+0x10`..`+0x50`, vtable `+0x68` | I |
| `0x7000a9e8b4` | constructs three sub-objects via `f_7000a9e824`, `f_7000a9e844`, `f_7000a9e888` | I |
| `0x7000a9e940` | builds storyline list object and calls `f_7000a9eca0` | I |
| `0x7000a9ebf8` | installs vtable `+0x588` and tests flag byte `+0x40` | I |
| `0x7000a9eca0` | installs vtable `+0x580` and walks list at `+0x90` | I |
| `0x7000a9ee0c` | installs vtable `+0x38`, frees list when flag `+0x10` set | I |
| `0x7000a9ee5c` | constructs `f_7000a9e940` then registers destructor `f_7001541118` | I |
| `0x7000a9ee88` | singleton accessor: allocates at `+0x7e8`, constructs `f_7000a9e8b4` | I |
| `0x7000a9eed8` | loads NLB and `JETER` storyline XML via `f_7000a9ef48` | C |
| `0x7000a9ef48` | parses NLB and `JETER` storyline XML, logs final size | C |
| `0x7000a9f250` | parses the NLB `storylines` XML file into `storyline` records (`name`, `description`,... | C |
| `0x7000a9f8d0` | parses the Jeter storyline XML into `chapter` records (`storyline_group`, `chapter`,... | C |
| `0x7000aa01a0` | returns this pointer plus `0x18` | I |
| `0x7000aa01a8` | indexes `0xa8`-byte record array at `+0x160` | I |
| `0x7000aa01e0` | sets index `+0x8` after bounds check, tail `f_7000aa0220` | I |
| `0x7000aa0220` | uses index `+0x8` and calls `f_7000aa0ae0` on record | I |
| `0x7000aa0320` | advances index `+0x8` through the `0xa8`-byte array at `+0x160` | I |
| `0x7000aa03dc` | sets index `+0x8` clamped to `+0x178` size, tail `f_7000aa0220` | I |
| `0x7000aa041c` | computes element pointer from `+0x160` and stores `LD32[x0+0x8]` at `+0x88` | I |
| `0x7000aa0468` | returns this pointer advanced by `0xe8` | I |
| `0x7000aa0470` | copies string via memmove and basic_string then tails `f_7000aa051c` | C |
| `0x7000aa051c` | stores int at `+0x10` and scans vector at `+0xd0` | I |
| `0x7000aa05a0` | computes index by dividing vector at `+0xd0` by twelve | I |
| `0x7000aa0630` | rebuilds vector at `+0x10` with memmove then tails `f_7000aa09a0` | C |
| `0x7000aa09a0` | installs vtable from `+0x578` and destroys member list | I |
| `0x7000aa0a00` | calls base destructor `f_7000a9eca0` then `f_7001541118` | I |
| `0x7000aa0a2c` | installs vtable from `+0x588` and clears vector members | I |
| `0x7000aa0ae0` | vector-growth helper for the storyline container at `x0`: reads begin/end, moves elements, then the... | I |
| `0x7000aa0da4` | rebuilds vector at `+0x10`, converts object at `+0x4c0`, tails `f_7000aa1284` | I |
| `0x7000aa0f78` | length_error path for the `vector` at `x0+0x4c0`: formats the "`vector`" message and calls the exce... | C |
| `0x7000aa0f90` | reallocates and moves the elements of the storyline vector used by the two XML parsers, with a le... | I |
| `0x7000aa10f0` | second vector-growth variant: copies elements into a new buffer and chains into `f_7000aa1270` for... | I |
| `0x7000aa1270` | length_error reporter for the second `vector` at `x0+0x4c0`, then tail into `f_7000aa1284` | C |
| `0x7000aa1284` | walks linked list at `+0x4f8` calling `f_70009b8d18` and `f_70009b9ed0` | I |
| `0x7000aa1398` | allocates and links list nodes via `f_70009b8d18` and `f_70009b9db4` | I |
| `0x7000aa1730` | returns singleton from `f_70009b6a1c` or fallback when lookup fails | I |
| `0x7000aa17c8` | parses first argument with atoi and logs selected server | C |
| `0x7000aa1810` | guards on object at `+0xa0` then calls `f_70009b7480` | I |
| `0x7000aa18cc` | returns `f_70009db6a4` result when singleton `f_70009d5320` is non-null | I |
| `0x7000aa1948` | returns 0 only when singleton byte `+0x21` is set | I |
| `0x7000aa197c` | sends event `0x1b` via `f_70004b9754` and tests flag `+0x28` | I |
| `0x7000aa19d4` | parses text with strtol and stores it at `+0xb8` | C |
| `0x7000aa1a1c` | branches on `LD32[x0+0x150]` then builds text via `f_70000e3b50` | I |
| `0x7000aa1afc` | assigns string at `+0x138` into object`+0x210` then tails `f_7000aa1db4` | I |
| `0x7000aa1b40` | formats a "`%04d-%02d-%02d 00:00:00`" timestamp buffer from strtol-parsed fields; reads the objec... | C |
| `0x7000aa1db4` | returns low bit of `f_70009b75e0` on object at `+0xa0` | I |
| `0x7000aa1ddc` | advances register state object at `+0x158` through `f_7000aa3f90` | I |
| `0x7000aa1f58` | returns state at `+0x10` after logging via `f_7000aa42ac` | I |
| `0x7000aa1fb4` | forwards object at `+0xa0` to `f_70009b760c` and returns 0 | I |
| `0x7000aa1fd8` | returns zero with no observable work in its 8-byte body | I |
| `0x7000aa1fe0` | serialises the account settings (`timezone`, `is_dst`, `favorite_team_id`, `content_restricted`,... | C |
| `0x7000aa28f4` | reads the "`platform`" value from the "`console`" params and writes it into the caller's object a... | C |
| `0x7000aa2968` | reads the "`is_linked`" field of the "`AccountLink`" JSON object and stores the parsed boolean | C |
| `0x7000aa29cc` | fetches the "`Token`" field and logs "`Purchase service token: %s`" | C |
| `0x7000aa2a34` | parses the `EULA` policy (`policy_type` / `is_accepted`) and records `EULA_ACCEPTED` | C |
| `0x7000aa2b08` | reads "`fav_team`" from the "`AccountSettings`" JSON and writes it to the caller's out param | C |
| `0x7000aa2b68` | returns zero | I |
| `0x7000aa2b70` | resets state object at `+0x158` via `f_7000aa40fc` and `f_7000aa429c` | I |
| `0x7000aa2ba8` | assigns string argument to member string at `+0xc0` | C |
| `0x7000aa2be4` | assigns string argument to member string at `+0xd8` | C |
| `0x7000aa2c20` | assigns string argument to member string at `+0xf0` | C |
| `0x7000aa2c5c` | assigns string argument to member string at `+0x108` | C |
| `0x7000aa2c98` | assigns string argument to member string at `+0x120` | C |
| `0x7000aa2cd4` | assigns string argument to member string at `+0x138` then tails `f_7000df0950` | C |
| `0x7000aa2d10` | thunk: tail into `f_7000aa2d20`, which fills the login-form field set that begins at `BIRTH_MONTH` | I |
| `0x7000aa2d20` | vtable slot 292: fills the login tab's six field entries (`EMAIL`, `PASSWORD`, `BIRTH_MONTH`/DAY/... | C |
| `0x7000aa2ed0` | zeroes fields `+0x98`, `+0xa0`, `+0xa8` and installs vtable | I |
| `0x7000aa2f64` | installs vtable from `+0xc0` and tests flag at `+0x138` | I |
| `0x7000aa3088` | destructor: calls `f_7000aa2f64` then frees this | C |
| `0x7000aa30ac` | vtable slot 6 of ol_OnlineEntry: refreshes the entry and hides its extra info | I |
| `0x7000aa316c` | vtable slot 7: drops the object at `+0x158`, logs the new state and stores it at `+0xb0` | I |
| `0x7000aa31e4` | vtable slot 8: renders the entry's value field as "`********`" via the text helpers | C |
| `0x7000aa32e0` | vtable slot 4: returns the "`ol_OnlineEntry`" label pointer at this`+0x959` | C |
| `0x7000aa32ec` | vtable slot 10: fills a {ptr,0,len} descriptor from `+0x718+0x10` and the `+0xd0` list head | I |
| `0x7000aa3310` | deleting-destructor thunk: tail into free | I |
| `0x7000aa3314` | bounds-checked construct of an `0x18`-byte element at `x0+0x10` for index `x3` | I |
| `0x7000aa33a0` | element accessor: returns the `0x18`-stride slot at `+0x10` for index `x3`, or nothing when out of range | I |
| `0x7000aa33f0` | returns the element count stored at `+0x18` | I |
| `0x7000aa33f8` | returns the constant 1 (container type tag) | I |
| `0x7000aa3400` | vtable slot 1: releases the container through `f_700088feb8` and then tail-calls `f_70008b8530` | I |
| `0x7000aa3424` | virtual thunk: base at `+0x10` adjusted by (`LD64[x0+0x20]`>>1), then dispatch through slot `x4` | I |
| `0x7000aa3440` | deleting-destructor thunk of the adjacent vtable: tail into free | I |
| `0x7000aa3444` | compares field `+0x18` with argument then allocates via operator new | C |
| `0x7000aa34d8` | bounds-checked lookup of the `0x18`-byte element, dispatching through `f_700089bee0` | I |
| `0x7000aa3528` | returns the count field at `+0x18` of the second container | I |
| `0x7000aa3530` | returns the constant 6 (second container's type tag) | I |
| `0x7000aa3538` | vtable slot 1 of a 3-slot class: deleting destructor, tail into free | I |
| `0x7000aa353c` | virtual thunk: adds (`LD64[x0+0x20]`>>1) to the `+0x10` member and forwards through slot `x7` | I |
| `0x7000aa3558` | deleting destructor for the basic_string vector vtable: tail into free | I |
| `0x7000aa355c` | constructs an `0x18`-byte basic_string element (strlen then memmove) after an index check against +... | I |
| `0x7000aa37a4` | assigns the basic_string element at index `x3` through `f_70008dc780` with a memmove tail, bounds-che... | I |
| `0x7000aa3904` | returns the string-vector element count at `+0x18` | I |
| `0x7000aa390c` | returns the constant 2 (string-vector type tag) | I |
| `0x7000aa3914` | vtable slot 1: destroys the container by calling `f_7001541118` with this spilled to `sp+0x8` | I |
| `0x7000aa3938` | virtual thunk: base at `+0x8` shifted by (`LD64[x0+0x18]`>>1), then dispatch through slot `x4` | I |
| `0x7000aa3954` | allocates a `0x20`-byte node whose first word points at `+0x500+0x10` and copies the value from `+0x8` | I |
| `0x7000aa3998` | vtable slot 4 equality: compares the `+0x8` word and the 16-byte `+0x10` pair of both arguments | I |
| `0x7000aa39d8` | vtable slot 1 of the next class: deleting destructor, tail into free | I |
| `0x7000aa39dc` | allocates `0x20` bytes and pushes a copy of the element whose `+0xc0` pointer is set, via `f_700089ae80` | I |
| `0x7000aa3a44` | reads the `0x10`-stride element at `+0x10` for index `x3` and calls `f_700089b160` with the `+0xf0` handler | I |
| `0x7000aa3a94` | returns the element count at `+0x18` of the `0x10`-stride container | I |
| `0x7000aa3a9c` | returns the constant 3 (third container's type tag) | I |
| `0x7000aa3aa4` | vtable slot 1: tail into `f_70008b8530`, the container teardown | I |
| `0x7000aa3aa8` | virtual thunk: base at `+0x8` shifted by (`LD64[x0+0x18]`>>1), dispatch through slot `x1` | I |
| `0x7000aa3ac4` | equality test with the arguments swapped: the `+0x8` word plus the 16 bytes at `+0x10` | I |
| `0x7000aa3b04` | vtable slot 1: deleting destructor thunk, tail into free | I |
| `0x7000aa3b08` | compares field `+0x18` then dispatches a vtable call | I |
| `0x7000aa3b9c` | bounds-checked element pointer (`0x18` stride) handed to `f_700089c2a0` together with the `+0xc0` object | I |
| `0x7000aa3be4` | returns the element count at `+0x18` of this container | I |
| `0x7000aa3bec` | returns the constant 4 (this container's type tag) | I |
| `0x7000aa3bf4` | vtable slot 1 of a 3-slot class: deleting destructor thunk, tail into free | I |
| `0x7000aa3bf8` | virtual thunk: base at `+0x10` shifted by (`LD64[x0+0x20]`>>1), dispatch through slot `x2` | I |
| `0x7000aa3c14` | stores int at `+0x8`, zeroes `+0xc`/`+0x18`/`+0x30`, tails `f_700153865c` | I |
| `0x7000aa3c60` | installs vtable from `+0x610` then tails `f_7000aa3c74` | I |
| `0x7000aa3c74` | frees buffer at `+0x38` and clears pointer at `+0x30` | I |
| `0x7000aa3d08` | destructor calling `f_7000aa3c60` then `f_7001541118` | I |
| `0x7000aa3d34` | advances the register state machine at `+0xc` and logs "... | C |
| `0x7000aa3ec0` | logs "`CNetPlayerAuthRegister::OnAuthComplete : %s complete.`" or the failed variant, chosen by L... | C |
| `0x7000aa3f90` | register-state setter: reads the state at `+0xc`, guards on the `+0x408` session and logs the state c... | C |
| `0x7000aa40fc` | calls `f_7000aa4120` then tails register-state reset `f_7000aa41d0` | I |
| `0x7000aa4120` | closes the object at `+0x18` through its virtual slot `+0x10`, then logs the resulting register state | I |
| `0x7000aa41d0` | dispatches on the register state at `+0xc` (0, 1, 2) to the matching handler and then logs | I |
| `0x7000aa429c` | releases object at `+0x18` via tail `f_7001536304` | I |
| `0x7000aa42ac` | sets the state at `+0xc` to 3 and clears `+0x30`, logging "... | C |
| `0x7000aa42f0` | compares the elapsed ticks (now - [`+0x30`]) with `0x7531` and logs a timeout when it exceeds it | I |
| `0x7000aa43a8` | vtable slot 1 of the following container: destroys it by calling `f_7001541118` | I |
| `0x7000aa43cc` | virtual thunk of the next vtable: base at `+0x8` shifted by (`LD64[x0+0x18]`>>1), slot `x1` | I |
| `0x7000aa43e8` | allocates a `0x20`-byte node pointing at `+0x630+0x10` and copies the value from `+0x8` | I |
| `0x7000aa442c` | equality comparison of the `+0x8` word and the 16 bytes at `+0x10` (one trap in the body) | I |
| `0x7000aa4470` | thunk: tail into `f_7000aa4480`, which builds the announcement dialog widgets | I |
| `0x7000aa4480` | vtable slot 293: fills the announcement dialog at this`+0x9e8` from `ANNC_DLG_TITLE` / `ANNC_DLG_INFO` | C |
| `0x7000aa4540` | tests the EULA flags at `+0xb0`/`+0xb1`/`+0xb6` and runs the "`EULA Show Accept`" path | C |
| `0x7000aa45d8` | returns the byte flag stored at `+0xb1` | I |
| `0x7000aa45e0` | returns true when bytes at `+0xb0` and `+0xb6` are both set | I |
| `0x7000aa45f8` | fires event 0xe through `f_70004b9754` and `f_70008e4580` | I |
| `0x7000aa4644` | assigns optional string argument to member string at `+0xb8` | C |
| `0x7000aa4688` | assigns optional string argument to member string at `+0xd0` | C |
| `0x7000aa46cc` | assigns optional string argument to member string at `+0xe8` | C |
| `0x7000aa4710` | returns the stored policy text (inline at `+0xb9` or heap pointer at `+0xc0`) after comparing it with... | C |
| `0x7000aa476c` | parses decimal argument text with strtol base 10 | C |
| `0x7000aa47b0` | parses decimal argument text with strtol and applies it | C |
| `0x7000aa47f4` | reads the "`current_announcement`" property and stores it into the `+0x98` slot | C |
| `0x7000aa4870` | builds the `policy` JSON (`policy_type` / `policy` / `is_accepted`) from the text at `+0xb9`/`+0xc8` | C |
| `0x7000aa4a94` | parses "`was_accepted`" for the `PRIVACY` policy and updates the stored flag | C |
| `0x7000aa4b54` | sets the `announcements`-loaded flag at `+0xb3` and reads the "`announcement_list`" array | C |
| `0x7000aa4bc8` | zeroes fields `+0x98`..`+0xe8` and installs vtable from `+0x7b8` | I |
| `0x7000aa4c18` | releases member at `+0x98` and installs vtable from `+0x180` | I |
| `0x7000aa4d18` | destructor calling `f_7000aa4c18` then frees this | C |
| `0x7000aa4d3c` | vtable slot 6 (ol_Announcements): resets the announcement state at `+0xa8`/`+0xb0`..`+0xb6` and refresh... | C |
| `0x7000aa4e3c` | vtable slot 7: releases the `+0x98` announcement widget and clears the `+0xb2` flag | I |
| `0x7000aa4ea8` | vtable slot 8: maps the input id at `x1`+0 to the announcement widget via `f_7000df0aa0` | I |
| `0x7000aa4f5c` | vtable slot 4: returns the "`ol_Announcements`" label pointer at this`+0xca4` | C |
| `0x7000aa4f68` | vtable slot 10: fills the {ptr,0,len} descriptor from `+0x718+0x10` and the `+0x190` list head | I |
| `0x7000aa4f8c` | vtable slot 1: deleting destructor thunk, tail into free | I |
| `0x7000aa4f90` | bounds-checked construct of the `0x18`-byte element at `+0x10` for index `x3`, tail into `f_700089b3c0` | I |
| `0x7000aa501c` | bounds-checked element lookup through `f_700089b6b0` for the `0x18`-stride container | I |
| `0x7000aa506c` | returns the element count at `+0x18` (announcement container) | I |
| `0x7000aa5074` | returns the constant 1 (announcement container's type tag) | I |
| `0x7000aa507c` | vtable slot 1: releases the container via `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000aa50a0` | virtual thunk: base at `+0x10` shifted by (`LD64[x0+0x20]`>>1), dispatch through slot `x4` | I |
| `0x7000aa50bc` | deleting destructor thunk of the second basic_string vector: tail into free | I |
| `0x7000aa50c0` | constructs the `0x18`-byte basic_string element (strlen + memmove) after checking the index against... | I |
| `0x7000aa5308` | assign path for the basic_string element: `f_70008dc780` then strlen/memmove, bounds-checked agains... | I |
| `0x7000aa5468` | returns the count of the second basic_string vector at `+0x18` | I |
| `0x7000aa5470` | returns the constant 2 (second string vector's type tag) | I |
| `0x7000aa5478` | vtable slot 1: destroys the container with `f_7001541118` | I |
| `0x7000aa549c` | virtual thunk: base at `+0x8` shifted by (`LD64[x0+0x18]`>>1), dispatch through slot `x4` | I |
| `0x7000aa54b8` | allocates a `0x20`-byte node pointing at `+0x8c8+0x10` and copies the value from `+0x8` | I |
| `0x7000aa54fc` | equality comparison of the `+0x8` word and the 16 bytes at `+0x10` of both objects | I |
| `0x7000aa553c` | installs vtable from `+0x900` on this object | I |
| `0x7000aa556c` | vtable slot 0 of ol_LoginMisc: base teardown body, tail into `f_70007e10f0` | I |
| `0x7000aa5570` | destructor calling `f_7000aa556c` then frees this | C |
| `0x7000aa5594` | vtable slot 6: tail into `f_70007df4cc`, the screen refresh hook | I |
| `0x7000aa5598` | vtable slot 7: tail into `f_70007df4d0`, the screen teardown hook | I |
| `0x7000aa559c` | vtable slot 4: returns the "`ol_LoginMisc`" label pointer at this`+0xfb0` | C |
| `0x7000aa55a8` | vtable slot 10: fills the {ptr,0,len} descriptor from `+0x718+0x10` and the `+0x1e0` list (one trap) | I |
| `0x7000aa55d0` | looks up entry in map at `+0xa38` and compares names with strcmp | C |
| `0x7000aa56c0` | clears output then fetches object at `+0x250` and its field `+0x140` | I |
| `0x7000aa56fc` | zero-initialises fields `+0x10` through `+0x140` and installs vtable | I |
| `0x7000aa577c` | installs vtable from `+0x258` and frees member at `+0x140` | I |
| `0x7000aa57c0` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021a2980` slot 1) | I |
| `0x7000aa57c4` | lazily creates the per-thread object at `+0xe20` using tpidr, the g_ThreadId init routine and `nn::o`... | C |
| `0x7000aa594c` | vtable slot 2: builds the `CareerData`/`options`/`quirks` screen, binding its textures through th... | C |
| `0x7000aa5ed4` | vtable slot 3: dispatches through vtable `+0x130` and `+0x140`, then returns code `0x181` and clears a... | I |
| `0x7000aa5f94` | compares selector with `0x181` and `0x16a` then tails vtable`+0x78` | I |
| `0x7000aa5fcc` | empty function, 5 lines: prologue and return only (vtable slot 4) | I |
| `0x7000aa5fd0` | vtable slot 11: calls vtable`+0x1a0` then vtable`+0x1a8` and frees | I |
| `0x7000aa60e4` | writes object found at `+0xa38` into out pointer and reports present | I |
| `0x7000aa6114` | same `+0xa38` lookup, writes object into out pointer | I |
| `0x7000aa6144` | copies name of object at `+0x250`/`+0x140` via `f_7000aac590` | I |
| `0x7000aa617c` | maps an id 0..`0x1b` through the table at `+0xa38` and stores the name pointer into *`x1` (0 when out o... | I |
| `0x7000aa61c8` | validates byte value `0x1b` and writes object to out param | I |
| `0x7000aa6214` | reports field `+0x110` of entry in map at `+0xa38` | I |
| `0x7000aa6248` | forwards virtual call to object at `+0xa38`/`+0x140` slot `+0x1c0` | I |
| `0x7000aa627c` | returns the current table entry at `+0xa38` (or 1) and dispatches its virtual method at `+0x1c0` | I |
| `0x7000aa62a0` | returns 1 and calls `f_70011f7040` when `f_7000592b30` is true | I |
| `0x7000aa62d4` | tails `f_70011f7090` when `f_7000592b30` reports true | I |
| `0x7000aa6300` | reads counter at `+0xf90` and tails `f_70011f7090` | I |
| `0x7000aa634c` | returns field `+0x8` of entry in map at `+0xa38` | I |
| `0x7000aa6380` | tests whether field at `+0x124` with bit 0 cleared equals 2 | I |
| `0x7000aa6394` | initialises per-thread object via `nn::os::GetCurrentThread` | C |
| `0x7000aa658c` | stores flag byte at `+0x11b` when the value changes | I |
| `0x7000aa65a4` | clears out param and fetches object at `+0x250` field `+0x140` | I |
| `0x7000aa661c` | builds object via `f_70018a38a0` then compares with `f_7001c1fb40` | I |
| `0x7000aa66b0` | builds and frees a string copy for the frontend-entry banner (operator new + memcpy) while pollin... | I |
| `0x7000aa698c` | prints the "`**********************************ENTERING FRONTEND.`" banner with five puts calls | C |
| `0x7000aa69d0` | requests input `0x16` state 4 and creates object via operator new | C |
| `0x7000aa6b64` | returns name at `+0xa38`/`+0x140` through `f_7000aac4c4` | I |
| `0x7000aa6ba0` | resets buffer at `+0x108` to `0xff` and rebuilds entries | I |
| `0x7000aa6d38` | vtable slot 45: deletes the object at `+0x110` and calls its virtual slot `+0x8` | I |
| `0x7000aa6d78` | vtable slot 0: records the frontend exit time and logs "`FE EXIT %2.2f`" | C |
| `0x7000aa6e20` | vtable slot 1: prints "`Time to exit frontend: %5.2f`" and the leaving-frontend banner | C |
| `0x7000aa6ea4` | empty function, 5 lines: prologue and return only (vtable slot 2) | I |
| `0x7000aa6ea8` | reads state at `+0xcd0` then calls `f_70008a2700` and `f_7000894c2c` | I |
| `0x7000aa6f1c` | empty function, 5 lines: no callers and no operations at all | I |
| `0x7000aa6f20` | empty stub, 5 lines: only the generated prologue and return, no callers | I |
| `0x7000aa6f24` | empty stub, 5 lines: body holds nothing besides the return, no callers | I |
| `0x7000aa6f28` | returns the constant 1 (vtable slot 4 flag) | I |
| `0x7000aa6f30` | vtable slot 1: destroys the container through `f_7001541118` | I |
| `0x7000aa6f54` | virtual thunk: base at `+0x8` shifted by (`LD64[x0+0x18]`>>1), dispatch through slot `x2` | I |
| `0x7000aa6f70` | allocates a `0x20`-byte node pointing at `+0xb40+0x10` and copies the value from `+0x8` | I |
| `0x7000aa6fb4` | equality comparison of the `+0x8` word and the 16 bytes at `+0x10` of both objects | I |
| `0x7000aa6ff4` | copies field at `+0xa48` to out param then tails `f_7000aa7040` | I |
| `0x7000aa7030` | thunk: single tail into `f_7000aa7040` | I |
| `0x7000aa7040` | forwards this`+0xa50` to `f_7000df0950` with vtable`+0x2c0` | I |
| `0x7000aa7058` | installs vtable from `+0xb78` then tails `f_700048a4fc` | I |
| `0x7000aa7088` | vtable slot 0: base-object teardown, tail into `f_700048a4fc` | I |
| `0x7000aa708c` | destructor calling `f_7000aa7088` then frees this | C |
| `0x7000aa70b0` | virtual thunk: forwards through slot `+0x20` of *`x0`, passing `x2`->[`+0x2c0`] with `x3` = `x4` = 0 | I |
| `0x7000aa70cc` | formats label text via `f_700048a500` and stores at `sp+0x1c` | I |
| `0x7000aa71a8` | vtable slot 4: sets the `"NAME="` label by tail-calling `f_7000def9b0` | I |
| `0x7000aa71ac` | installs vtable from `+0xbb8` and zeroes `+0x8` and `+0xc` | I |
| `0x7000aa71c8` | empty function, 5 lines: one caller (`0x7000c0b568`) and no operations | I |
| `0x7000aa71cc` | prints allocation table via `f_70003e2c90` then tails `f_70003e4ff0` | I |
| `0x7000aa7208` | vtable slot 2: when the `+0x46` flag is set, starts the Music/`GameMusic` and crowd `SCREAM` emitters | I |
| `0x7000aa72dc` | forwards a vtable `+0x50` call, then posts audio event `0x10e` with argument 3 | I |
| `0x7000aa7430` | stores clamped byte from `+0x108` into object at `+0x9d0` | I |
| `0x7000aa74a0` | handles event `0x298`: when its payload is 1, plays the `PLAY_BALL` / `RTTS_START_GAME` sound at vo... | C |
| `0x7000aa7518` | thunk: forwards to `x2`->[`+0x20`] only when the id at `x1`+0 is zero | I |
| `0x7000aa753c` | vtable slot 16: returns 0 | I |
| `0x7000aa7544` | routes the SFX/crowd/menu volume settings (events `0x10e` and `0x170`, kind 4) to the mixer | C |
| `0x7000aa7658` | handles command `0x24` then dispatches vtable`+0x70` | I |
| `0x7000aa76c8` | switches on mining-game sound ids `0x244`..`0x2db` and starts the matching MG_* effect | C |
| `0x7000aa7904` | handles "`STOP_ALL_SCENE_SOUNDS`": stops the scene emitters and resets the scene-sound state | C |
| `0x7000aa79a4` | plays the "`DRAFT_ENTER`" scene sound: event 3 with volume `0x400` | C |
| `0x7000aa79bc` | virtual thunk: forwards to `x2`->[`+0x60`] with `x0` as the first argument | I |
| `0x7000aa79d8` | virtual thunk: forwards to `x2`->[`+0x68`] with `x0` as the first argument | I |
| `0x7000aa79f4` | virtual thunk: forwards to `x2`->[`+0x70`] with `x0` as the first argument | I |
| `0x7000aa7a10` | checks index against 8 then dispatches vtable`+0x78` | I |
| `0x7000aa7a88` | vtable slot 3: reads flag `+0x8` and frees via `f_70003eced8` | I |
| `0x7000aa7c48` | vtable slot 4: tears the PA Music Boost emitter down and recreates it when the `+0x8` flag is set | I |
| `0x7000aa7cd8` | vtable slot 5: forwards through vtable`+0x20` then vtable`+0x80` | I |
| `0x7000aa7d1c` | switches on scene-sound ids `0x78`..`0x99` and starts the matching close/enter sound | C |
| `0x7000aa82e0` | thunk: forwards to the object at `+0x9b0` through its virtual slot `+0x80` | I |
| `0x7000aa8304` | checks flag at `+0x30` then calls `f_70003d33e0` and `f_70003d33a0` | I |
| `0x7000aa8358` | switches on argument 0xb and clears pointer at `+0x2b8` | I |
| `0x7000aa8468` | empty function, 5 lines: called from `0x7000ab6df4` and does nothing | I |
| `0x7000aa846c` | empty vtable slot 0, 5 lines: prologue and return only (audio manager vtable) | I |
| `0x7000aa8470` | vtable slot 1: tail into the `SCREAM` audio helper `f_70003e5cfc` | I |
| `0x7000aa8474` | empty vtable slot 6, 5 lines: no operations | I |
| `0x7000aa8478` | empty vtable slot 7, 5 lines: no operations | I |
| `0x7000aa847c` | vtable slot 8: returns 0 | I |
| `0x7000aa8484` | vtable slot 9: returns 0, same as slot 8 | I |
| `0x7000aa848c` | empty vtable slot 10, 5 lines: no operations | I |
| `0x7000aa8490` | empty vtable slot 11, 5 lines: no operations | I |
| `0x7000aa8494` | empty vtable slot 12, 5 lines: no operations | I |
| `0x7000aa8498` | empty vtable slot 13, 5 lines: no operations | I |
| `0x7000aa849c` | empty vtable slot 14, 5 lines: no operations | I |
| `0x7000aa84a0` | unreachable trap stub, 3 `rt_udf` sites (vtable slot 15 of the audio manager) | I |
| `0x7000aa84b0` | thunk: tail into `f_7000aa84c0`, the currency/profile card builder | I |
| `0x7000aa84c0` | vtable slot 295: builds the profile card widgets (name plate and icon textures, movies) and submi... | C |
| `0x7000aa8c00` | forwards to `f_7000aabae4` which resolves the `_BKG` resource | I |
| `0x7000aa8c30` | compares `LD32[[+0x358]`] with argument and calls `f_70008b84b0` or `f_70008b8530` | I |
| `0x7000aa8d04` | reads byte at `+0xa5` and returns it plus one | I |
| `0x7000aa8d80` | searches the list at `+0xf04` for the entry whose name matches "`plus`" with strcasecmp | C |
| `0x7000aa8e18` | parses float argument with atof for parameter index | C |
| `0x7000aa8f48` | parses the practice-mode argument and returns the `Batting`/`Pitching` practice entry (... | C |
| `0x7000aa90f4` | parses int with atoi and calls `f_70005e6b40` | C |
| `0x7000aa9140` | builds object via `f_70018a38a0` and `f_700089dea0`, stores boolean result | I |
| `0x7000aa91d4` | parses a one-argument config value and writes the resulting boolean to *`x21`, defaulting to "`false`" | C |
| `0x7000aa9358` | clears fields at `+0x3b0` and `+0x3b8` | I |
| `0x7000aa93f8` | parses movie argument and calls `f_7000892ae0` for `CROSS` Movies | C |
| `0x7000aa94f0` | builds object via `f_70018a38a0` then calls `f_70008936a0` | I |
| `0x7000aa9590` | parses movie id and starts playback via `f_7000892ae0` | C |
| `0x7000aa969c` | parses the tutorial FMV record (`animation_skipped`, `duration_sec`) into the `TutorialFMV` object | C |
| `0x7000aa9a6c` | builds UI element id `0xc4` from object at `+0x680` | I |
| `0x7000aa9b30` | stores atoi result into field at `+0xae8` | C |
| `0x7000aa9b60` | returns the 32-bit field at `+0xae8` | I |
| `0x7000aa9b70` | returns constant 10000 | I |
| `0x7000aa9b80` | measures distance between pointers at `+0x178` of `f_70009b6a1c` object | I |
| `0x7000aa9c34` | parses int, adds one and calls `f_70008dc780` | C |
| `0x7000aa9c98` | toggles via byte at `+0x418` of object from `f_70008dc780` | I |
| `0x7000aa9de4` | passes string argument to `f_7000a319b0` on the UI object | I |
| `0x7000aa9e30` | handles text argument then tails `f_7000aaa504` | I |
| `0x7000aa9ec0` | records a screen mark: classifies it against `NULL`/`PREV`/`CHAL`/`SAFE`/`OFFLINE` and logs it wi... | C |
| `0x7000aaa504` | parses int and applies it twice via `f_7001340450` | C |
| `0x7000aaa540` | sets controller style set from atoi argument | C |
| `0x7000aaa574` | returns bit 4 of byte at [[`+0xf28`]+1] when `+0xf30` set | I |
| `0x7000aaa5a8` | handles string argument via `f_700089fcf0` on the UI object | I |
| `0x7000aaa60c` | serialises the display settings (`video_width`, `video_height`, `video_mode`, `connection_type`)... | C |
| `0x7000aaad4c` | calls `f_70004ba0b4` when flag at `+0x290` is set | I |
| `0x7000aaad7c` | calls `f_70004ba0f0` then returns 0 | I |
| `0x7000aaad94` | parses int and applies it via `f_70004ba12c` and `f_70007a4c40` | C |
| `0x7000aaae34` | parses int and applies it via `f_70004ba284` and `f_70004ba15c` | C |
| `0x7000aaafc0` | reads string argument via `f_70004ba12c` and sets `f_70004ba62c` | I |
| `0x7000aab050` | reads string argument via `f_70004ba12c` and sets `f_70004ba62c` | I |
| `0x7000aab0e0` | reads string argument via `f_70004ba12c` and sets `f_70004ba62c` | I |
| `0x7000aab170` | parses int and applies it via `f_70007a62d0` | C |
| `0x7000aab364` | builds handler via `f_70018a38a0` and applies an integer parameter | C |
| `0x7000aab598` | clears byte behind pointer at `+0xa8` and returns 0 | I |
| `0x7000aab5ac` | clears global flag at `+0x1168` of the `f_70008e0510` object | I |
| `0x7000aab5e4` | sets global flag at `+0x1168` of the `f_70008e0510` object | I |
| `0x7000aab610` | returns whether the config value at *`x2` is "`true`" (strcmp) and applies it via `f_70008e0510` | C |
| `0x7000aab660` | loads stats after checking state at `+0x290` via `f_700076cb20` | I |
| `0x7000aab6d0` | copies text with strncpy then calls `f_7000aa9590` | C |
| `0x7000aab81c` | zeroes four quadwords at `+0x500` then calls `f_7000aa969c` | I |
| `0x7000aab870` | allocates new node for list at `+0x520` and calls `f_7000aa8c30` | C |
| `0x7000aab8f8` | resolves id `0x1a` through the name table and runs the "`TopLevel_ToOnline`" transition when `x1` == 3 | C |
| `0x7000aab980` | erases and frees the entry whose id at `[x8+0x358]` matches `x21`, then re-syncs the list | I |
| `0x7000aaba34` | zeroes four quadwords at `+0x3a8` and `+0x3b0` | I |
| `0x7000aabab0` | empty function, 5 lines: erase helper called from `0x7000aab980`, no operations | I |
| `0x7000aabab4` | copies pointer field at `+0xe40` into out param | I |
| `0x7000aabae4` | applies the "`_BKG`" background variant of the widget texture through `f_7000df0dd4` and `f_7000df0ed0` | C |
| `0x7000aac080` | resizes string with strlen and memmove | C |
| `0x7000aac174` | clears out param then dispatches a virtual call on new object | I |
| `0x7000aac210` | virtual thunk: base at `+0x10` shifted by (`LD64[x0+0x20]`>>1), dispatch through slot `x4` | I |
| `0x7000aac22c` | checks flag at `+0xde8` then builds object with id `0x1b` | I |
| `0x7000aac2d8` | compares `+0x508` byte with `+0x510` dword then calls `f_7000892620` | I |
| `0x7000aac384` | compares `+0x508` byte with `+0x510` dword then calls `f_7000892ae0` | I |
| `0x7000aac438` | vtable slot 1: deleting destructor thunk, tail into free | I |
| `0x7000aac43c` | zeroes the pointer words at `+0x0`, `+0x8` and `+0x18` of the object at `x0` | I |
| `0x7000aac44c` | allocates object with operator new and stores it at `+0x200` | C |
| `0x7000aac494` | frees object at `+0x200` and clears the pointer | C |
| `0x7000aac4c4` | hands back the live singleton behind the `+0x200` global slot into *`x0` and reports whether one exists | I |
| `0x7000aac4f8` | returns first element of the list at `+0x200` | I |
| `0x7000aac52c` | returns field `+0x10` of the object stored at `+0x200` | I |
| `0x7000aac560` | reports whether object at `+0x200` exists | I |
| `0x7000aac590` | copies string into buffer at `+0x550` with strncpy | C |
| `0x7000aac620` | iterates string at `+0x550` with virtual calls and strncpy | C |
| `0x7000aac6c0` | vtable slot 296: fills a descriptor pointing at this`+0xcb0+0x10` with a zero length | I |
| `0x7000aac6e8` | stores the address of its own `+0xc78+0x10` member into *`x0` | I |
| `0x7000aac6fc` | empty function, 5 lines: vtable slot 0 called from `0x7000c56cfc`, no operations | I |
| `0x7000aac700` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021a2c88` slot 1) | I |
| `0x7000aac704` | vtable slot 5: looks a named entry up with `f_7000aaec30` and applies it through `f_7000aaf1ac` | I |
| `0x7000aac734` | parses a "`true`"/"`false`" (or numeric) config value into the out value behind `x3` | C |
| `0x7000aac7d0` | looks up name via `f_7000aaf7a8` and returns index plus one | I |
| `0x7000aac850` | resolves entry with `f_70008bb110` then looks it up via `f_7000aaf7a8` | I |
| `0x7000aac910` | builds entry via `f_70008bb200` and `f_70008bb940` | I |
| `0x7000aac9e4` | calls `f_7000aafd50` with mode 1 | I |
| `0x7000aaca08` | calls `f_7000aafd50` with mode 2 | I |
| `0x7000aaca2c` | parses an argument list into ids, resolving each item through `f_7000aaf7a8` and falling back to atoi | C |
| `0x7000aacb94` | parses int from text then dispatches a virtual call | C |
| `0x7000aacbe4` | returns the 32-bit field at `+0x146c` | I |
| `0x7000aacbec` | builds the "`Help`" screen text: resolves id `0x1a` through the name table and appends the help ent... | C |
| `0x7000aacfcc` | thunk: calls `x0`->[`+0x60`] and returns 0 | I |
| `0x7000aacfec` | resolves entry via `f_70008bb110` then calls `f_7000aaf9c0` | I |
| `0x7000aad048` | resolves entry via `f_70008bb110` then dispatches vtable`+0x98` | I |
| `0x7000aad0bc` | virtual thunk: forwards to slot `+0x88` of *`x0` | I |
| `0x7000aad0c8` | virtual thunk: forwards to slot `+0x90` of *`x0` | I |
| `0x7000aad0d4` | virtual thunk: forwards to slot `+0x98` of *`x0` | I |
| `0x7000aad0e0` | parses int and applies it via `f_70008a6ea4` and `f_70007d4d00` | C |
| `0x7000aad1d0` | builds UI object id `0x1a` via `f_700089a3dc` and `f_70007d4ca4` | I |
| `0x7000aad430` | queries `f_7000725020` then calls `f_7001825c20` and `f_700072d0b0` | I |
| `0x7000aad4a4` | reads word at `+0x150c` and returns 2 | I |
| `0x7000aad548` | returns 1 when the 16-bit count at `+0x150c` is greater than zero | I |
| `0x7000aad558` | returns the constant 2 | I |
| `0x7000aad560` | forwards to `f_7000aafb00` which handles `PLAYER_INFO` | I |
| `0x7000aad578` | queries state `0x13` and returns 2 for `PlayerCard` | I |
| `0x7000aad5e4` | calls `f_70004102c0` then returns 0 | I |
| `0x7000aad5fc` | virtual thunk: forwards to slot `+0xa0` of *`x0` | I |
| `0x7000aad608` | checks flag at `+0x390` then calls `f_7000aafb00` | I |
| `0x7000aad650` | tails into `f_7000aad670` from a 16-byte entry stub | I |
| `0x7000aad660` | thunk: tail into `f_7000aad670`, the level/notification panel builder | I |
| `0x7000aad670` | vtable slot 297: builds the level/notification entries (`NUM_NOTIFICATIONS`, `CROSSPLAY_STATE`) a... | C |
| `0x7000aadc74` | vtable slot 8: forwards to virtual slot `+0x48` of *`x0` | I |
| `0x7000aadca0` | large vtable slot 9 update run through `f_70009b69f8` and `f_70008dc780` | I |
| `0x7000aae6a8` | zeroes struct at `+0x98` with memset and installs vtable from `+0x5e0` | C |
| `0x7000aae764` | installs vtable from `+0xf68` then tails `f_70007e10f0` | I |
| `0x7000aae778` | unreachable trap stub, 1 `rt_udf` site (vtable `0x70021a2f78` slot 1) | I |
| `0x7000aae77c` | rebuilds list at `+0x368` via `f_70008b84b0` and `f_70008a1ae0` | I |
| `0x7000aae9e4` | sets byte at `+0x1518` and refreshes via `f_7000ab0188` | I |
| `0x7000aaea38` | parses the "`BoldText`" attribute, stores the flag at `+0x1518` and refreshes via `f_7000ab0188` | C |
| `0x7000aaeae4` | calls `f_7000899ae4` with -1.0f on object at `+0x370` | I |
| `0x7000aaeb1c` | parses unsigned with strtoul and stores at `+0x151c` | C |
| `0x7000aaeb5c` | stores `x8` into the 32-bit field at `+0x151c` and returns 0 | I |
| `0x7000aaeb6c` | updates list at `+0x368` via `f_70008a1be0` | I |
| `0x7000aaec30` | returns non-null pointer stored at `+0x5b0` | I |
| `0x7000aaec58` | stores index into `+0x618` of the object fetched from `+0xb8` | I |
| `0x7000aaecb4` | stores index into `+0x618` of the object fetched from `+0xb8` | I |
| `0x7000aaed10` | calls `f_7000898620` when list at `+0x370` has rows | I |
| `0x7000aaed3c` | sets byte at `+0x1518` on the object at `+0x368` | I |
| `0x7000aaed9c` | clears byte at `+0x1518` on the object at `+0x368` | I |
| `0x7000aaedf8` | tests byte at `+0x1518` of the object at `+0x368` | I |
| `0x7000aaee24` | stores flag at `+0x378` then dispatches vtable`+0x78` | I |
| `0x7000aaee54` | thunk: passes a boolean (`x0` & 1) to the object at `+0x368` through its slot `+0x80` | I |
| `0x7000aaee7c` | thunk: passes a boolean (`x0` & 1) to the object at `+0x368` through its slot `+0x78` | I |
| `0x7000aaeea4` | returns table entry at `+0x2f0` indexed by argument minus 13 | I |
| `0x7000aaef24` | writes argument into table at `+0x2f0` when index is 12 or less | I |
| `0x7000aaef9c` | takes maximum of pair at `+0x324` and clears the field | I |
| `0x7000aaf050` | virtual thunk: loads [this`+0x5b0`], then tail-dispatches slot `+0x68` of the object it points to | I |
| `0x7000aaf074` | virtual thunk: loads [this`+0x5b0`] and tail-dispatches slot `+0x70` of that object | I |
| `0x7000aaf098` | vtable slot 6: zeroes the `0x40`..`0x70` half-pairs of the block at this`+0x147c`, then calls `f_7000497130` | I |
| `0x7000aaf18c` | vtable slot 7: zeroes the 32-bit field at `+0x37c` of the object returned by `f_70007df4d0` | I |
| `0x7000aaf1ac` | stores a 32-bit value into the `+0x151c` field of the object at `x0` | I |
| `0x7000aaf1b8` | tails `f_7000aaf1f0` on object at `+0x5b0` else returns 2 | I |
| `0x7000aaf1f0` | large UI update driving `f_700089a3dc` with id `0x1a`, returns 0xb | I |
| `0x7000aaf7a8` | parses a text argument against the "`NONE`" keyword with strcasecmp/atoi and returns the enum 0xb... | C |
| `0x7000aaf9c0` | stores id at `+0x1508`, resets `+0x150c`, calls `f_700072b334` | I |
| `0x7000aafb00` | builds a challenge record: allocates `0x70` bytes and fills the `CHALLENGES`/`players` `username`,... | C |
| `0x7000aafd50` | resolves entry with `f_70008bb110` and `f_70008bb4d0`, applies `f_70008bb200` | I |
| `0x7000aafe98` | vtable slot 4: returns the address of the "`HotBar`" name string at this`+0x33` | C |
| `0x7000aafea4` | vtable slot 10: fills an out struct with [`+0x718`]`+0x10` and the pointer loaded through [`+0x620`] | I |
| `0x7000aafec8` | vtable slot 11 stub: returns the constant 0, 8-byte body | I |
| `0x7000aafed0` | deleting destructor: tails operator delete (`f_70005b19d0`) on this | C |
| `0x7000aafed4` | vtable slot 2: range-checks [this`+0x18`] against `x3`, allocates `0x18` and inserts an element via f_7... | I |
| `0x7000aaff60` | vtable slot 3: validates `x1` and its `+0xc0` callback, then tail-dispatches that callback with the e... | I |
| `0x7000aaffb0` | getter: returns the pointer stored at `+0x18` (vtable slot 4) | I |
| `0x7000aaffb8` | vtable slot 5 stub: returns the constant 1 | I |
| `0x7000aaffc0` | deleting destructor: frees this through `f_70005b19d0` (operator delete) | C |
| `0x7000aaffc4` | vtable slot 2: range check, then copies a `0x20`-byte element from `[x1+0xc0]` and tails `f_700089ae80` | I |
| `0x7000ab002c` | vtable slot 3: bounds-checks `x3`, indexes the 16-byte array at [this`+0x10`], then calls `f_700089b160` | I |
| `0x7000ab007c` | getter: returns the pointer at `+0x18` (vtable slot 4 of vtable `0x70021a3070`) | I |
| `0x7000ab0084` | vtable slot 5 stub: returns the constant 3 | I |
| `0x7000ab008c` | forwarding stub: tails `f_70008b8530` (container teardown) from vtable slot 1 | I |
| `0x7000ab0090` | thunk: builds the inner object from [`+0x8`] plus the tagged `+0x18` offset, then dispatches slot `x1` | I |
| `0x7000ab00ac` | iterator equality: compares the `+0x8` and `+0x10` pairs of two objects and returns 1 when both match | I |
| `0x7000ab00ec` | vtable slot 1: resets the container with `f_700088feb8`, then tails `f_70008b8530` | I |
| `0x7000ab0110` | thunk: inner object from [`+0x10`] plus the tagged offset at `+0x20`, then dispatches slot `x4` | I |
| `0x7000ab012c` | allocates node with operator new and stores it at `+0x668` | C |
| `0x7000ab0188` | reports object at `+0xa28` into the out param | I |
| `0x7000ab01ac` | destroys object at `+0xa28` and frees it | C |
| `0x7000ab0208` | parses a "`true`"/"`false`" text setting with strcasecmp and atoi and stores the resulting flag | C |
| `0x7000ab0304` | parses a bool and applies it to the top bar: picks the "`TopBar Dimmer ON`"/"`TopBar Dimmer OFF`"... | C |
| `0x7000ab03c4` | shows the `TopBar` element at `+0x308` through `f_700089dba8` only when the `+0x32d` hidden flag is set;... | C |
| `0x7000ab0434` | hides the `TopBar` element at `+0x308` when the `+0x32d` flag is set, then returns 0 | C |
| `0x7000ab0498` | calls the virtual at [`+0x20`]->`+0x28` with the `+0x2e8` argument and mode 1, then returns 0 | I |
| `0x7000ab04c0` | calls the virtual at [`+0x20`]->`+0x28` with the `+0x2e8` argument and mode 0, then returns 0 | I |
| `0x7000ab04e8` | shows the Logo element at `+0x308` ("`Logo Show`") when the `+0x32e` flag is set | C |
| `0x7000ab0534` | hides the Logo element ("`Logo Hide`") and clears the `+0x32e` shown flag | C |
| `0x7000ab0574` | guards on `+0x328`/`+0x32c`, stores `+0x354`, clears `+0x35b` | I |
| `0x7000ab05a8` | setter: stores `x8` at `+0x354` and clears the `+0x358` byte flag; returns 0 | I |
| `0x7000ab05bc` | clears the byte flag at `+0x35b` and returns 0 | I |
| `0x7000ab05c8` | formats with snprintf and zeroes fields `+0x288` through `+0x300` | C |
| `0x7000ab0684` | atoi's option, stores boolean at `+0x35a`, tails `f_7000df0950` | C |
| `0x7000ab06cc` | parses the "`true`" argument with strcasecmp/atoi and forwards the result to `f_7000aaf1b8` | C |
| `0x7000ab07c8` | builds the team-select screen: picks among `TeamSelect_Franchise`/Playoffs/Career and drives f_70... | C |
| `0x7000ab0b00` | tail entry that forwards to the widget builder `f_7000ab0b10` | I |
| `0x7000ab0b10` | vtable slot 298: builds the online profile screen widgets (`SCREEN_NAME`, `LOGO_TAB`,... | C |
| `0x7000ab1070` | constructs help view (vtable `+0xd48`), tails `f_70005e6830` | C |
| `0x7000ab11c0` | copies `LD32[x1]` into global's `+0x35c` and `+0x360` | I |
| `0x7000ab11f0` | stores `x10` and `LD32[x1]` at `+0x35c`/`+0x360` | I |
| `0x7000ab1214` | slot 0 constructor: vtable `+0x6e8`, calls `f_70004dcfc0` | I |
| `0x7000ab1280` | secondary-base adjuster: subtracts `0x20` from this and tails `f_7000ab1214` | I |
| `0x7000ab1288` | forwarding stub for slot 1: tails the class constructor `f_7000ab1214` | I |
| `0x7000ab128c` | secondary-base adjuster for slot 1: this`-0x20` then tail `f_7000ab1214` | I |
| `0x7000ab1294` | stores buffer `+0x308`/`+0x320` then memsets via `f_700089c720` | I |
| `0x7000ab12e0` | shows the `TopBar` and stores the resulting `+0x32d` shown flag; called from the currency update path | C |
| `0x7000ab1348` | hides the `TopBar` when the `+0x32d` flag is set and updates that flag | C |
| `0x7000ab13a8` | setter: writes `x8` at `+0x354` and clears the `+0x358` flag; 11 call sites | I |
| `0x7000ab13b8` | song callout driver: when `+0x35b` is set, shows or kills the "`ShowSongCallout`"/"... | C |
| `0x7000ab1454` | clamps `+0x328`, updates flags `+0x334`/`+0x338`/`+0x358` | I |
| `0x7000ab14c4` | sets the top-bar dimmer: stores `x1`&1 at `+0x32c` and swaps the two "TopBar Dimmer" strings | C |
| `0x7000ab1504` | setter: writes `x1` at `+0x354` and sets the `+0x358` flag to 1; 11 call sites | I |
| `0x7000ab1514` | setter: writes `x1` at `+0x334` and sets the `+0x338` flag to 1 | I |
| `0x7000ab1524` | returns sub-object at `+0x168` after `f_70009e3144` null check | I |
| `0x7000ab15f0` | reads flag `+0x358`, returns `+0x354` or global `+0x6c8` | I |
| `0x7000ab169c` | updates float `+0x320`, tails `f_7000887d88` with 4 | I |
| `0x7000ab1b14` | stores `x2` at `+0x344` when flag `+0x348` set | I |
| `0x7000ab1b8c` | shows the "`RStick_Left`" hint on the element at `+0x308` | C |
| `0x7000ab1ba8` | shows the "`RStick_Right`" hint on the element at `+0x308` | C |
| `0x7000ab1bc4` | shows the "`RStick_Up`" hint on the element at `+0x308`; 8 call sites | C |
| `0x7000ab1be0` | shows the "`RStick_Down`" hint on the element at `+0x308`; 8 call sites | C |
| `0x7000ab1bfc` | turns on the network traffic readout: starts the traffic updater, shows "`ShowNetworkTraffic`" an... | C |
| `0x7000ab1c90` | turns off the network traffic readout: stops the traffic updater and clears the `+0x364` flag | C |
| `0x7000ab1d20` | empty function, 4 bytes: prologue and return only, no operations | I |
| `0x7000ab1d24` | shows the top news ticker ("`ShowTopNews`") and sets the `+0x351` flag | C |
| `0x7000ab1d6c` | hides the top news ticker ("`HideTopNews`") when the `+0x351` flag is set | C |
| `0x7000ab1dac` | shows the connected-profile panel ("`ShowConnectedProfile`") on the `+0x308` element | C |
| `0x7000ab1dc8` | hides the connected-profile panel ("`HideConnectedProfile`") on the `+0x308` element | C |
| `0x7000ab1de4` | shows the "`PRESTIGE_UP`" notification when `f_700089dab0` reports the element exists | C |
| `0x7000ab1e34` | shows or hides the extra info line by picking "`ShowExtraInfo`"/"`HideExtraInfo`" from the `x1` bool | C |
| `0x7000ab1e60` | virtual thunk: tail-dispatches vtable slot `+0x60` of this and returns its result | I |
| `0x7000ab1e8c` | virtual slot 12 entry calling `f_7000df0dd4` and `f_7000ab1524` | I |
| `0x7000ab222c` | shows the "`ShowSongCallout`" text when `+0x35a` is set and `+0x35b` clear, timed by `+0x35c`/`+0x360` | C |
| `0x7000ab2288` | vtable slot 4: hands the `+0xa28` sub-object to `f_7000ab07c8` then tails `f_70004aa23c` | I |
| `0x7000ab22bc` | vtable slot 5: resets the `+0xa28` menu object, clearing `+0x288`..`+0x300` and the `+0x338` flag | I |
| `0x7000ab2324` | deleting destructor: frees this via `f_70005b19d0` (operator delete) | C |
| `0x7000ab2328` | vtable slot 4 stub: returns the constant 0, 8-byte body | I |
| `0x7000ab2330` | predicate: returns 1 when the 32-bit field at `+0x328` is zero | I |
| `0x7000ab2340` | returns the address of the "`NAV_BAR`" label at this`+0xe58` | C |
| `0x7000ab234c` | indexes the `0x18`-byte array at `+0x6f8` by `x1` and returns the element address | I |
| `0x7000ab2360` | vtable slot 14: allocates `0x28` and copies the `0x18`-byte entry at `+0x6f8`+`x1`*`0x18` into it | I |
| `0x7000ab2400` | vtable slot 15: forwards `x2` through its first virtual, then tails `f_70008b8530` | I |
| `0x7000ab2438` | predicate: tests the 16-byte entry at `+0xaf0`+`x1`*`0x10` for a non-null pair | I |
| `0x7000ab2464` | vtable slot 32: allocates `0x20` and fills a node from the `+0x708`+`x1`*`0x10` entry plus `+0x2e8` | I |
| `0x7000ab24b4` | vtable slot 33: same shape as slot 15 — forwards `x2`'s first virtual, then tails `f_70008b8530` | I |
| `0x7000ab24ec` | vtable slot 1: resets the container via `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000ab2510` | thunk: inner object from [`+0x10`] plus the tagged offset at `+0x20`, then dispatches slot `x4` | I |
| `0x7000ab252c` | 4-byte forwarding stub: tails the container teardown `f_70008b8530` | I |
| `0x7000ab2530` | thunk: inner object from [`+0x8`] plus the tagged offset at `+0x18`, then dispatches slot `x1` | I |
| `0x7000ab254c` | iterator equality: compares the `+0x8` and `+0x10` pairs of two objects and returns 1 when equal | I |
| `0x7000ab258c` | links `x19` into list at global`+0x730`/`+0x738` | I |
| `0x7000ab2610` | stores 2 or 3 at `+0x98`, returns 0 | I |
| `0x7000ab2628` | getter: returns the byte field at `+0x9c` | I |
| `0x7000ab2630` | increments counter `+0xa0`, tail `f_70007e10f0` | I |
| `0x7000ab2648` | 4-byte stub that tails the base-class update `f_70007e10f0` | I |
| `0x7000ab264c` | branches on state `+0x98` (1, 2, 3), calls `f_70009d5320` | I |
| `0x7000ab2784` | looks up the "`item`" node under `+0xb10` and hands it to `f_7000a65a70` | C |
| `0x7000ab2808` | atoi's `x3`[0], passes number to `f_7000aa60e4` | C |
| `0x7000ab285c` | calls `f_70007ae5bc` then returns 0 | I |
| `0x7000ab2874` | compares `f_7001824b74`(`0x13`) byte with 4 | I |
| `0x7000ab289c` | queries `f_7001824b74`(`0x13`) twice, returns 0 | I |
| `0x7000ab28e0` | tests `f_7001824b74`(`0x13`) byte against 3 | I |
| `0x7000ab2908` | returns 1 or 2 from `f_70018260f0` low bit | I |
| `0x7000ab2928` | returns 1 or 2 from `f_7001824b74`(`0x13`) zero test | I |
| `0x7000ab294c` | calls `f_700076c060` and returns its low bit | I |
| `0x7000ab2964` | if a game is already in progress, jumps to the "`Goto_GameInProgress`" screen and pushes UI event... | C |
| `0x7000ab29e0` | empty stub returning 0 | H |
| `0x7000ab29e8` | zeros stack slot, calls `f_700088fec0` then `f_7000c9e044` | I |
| `0x7000ab2af0` | guards on byte at global`+0xed8`, calls `f_7000de7ca8` | I |
| `0x7000ab2b18` | script handler for "`ModeEntry`": compares the action with "`Pending`"/"`Reset`" using strcmp and... | C |
| `0x7000ab2bb8` | reads and clears byte flag at `+0x1f4` | I |
| `0x7000ab2bcc` | loads a named roster (`Default`/`Injury`) and logs "`Loading %s roster, use cache is %d`" | C |
| `0x7000ab2d64` | tests field `+0x48` for zero | I |
| `0x7000ab2d7c` | gets object via `f_70008898c4` and adds `0x7e90` | I |
| `0x7000ab2ddc` | clears `+0x9c`, calls `f_70008a78ac`, sets flag on success | I |
| `0x7000ab2e60` | sets the byte flag at `+0x9c` to 1 and returns 0 | I |
| `0x7000ab2e70` | compares two globals' bytes, tails `f_7000ab264c` | I |
| `0x7000ab2ed8` | calls `f_7000c9e044`(0xb,0) then tails `f_7000ab264c` | I |
| `0x7000ab2fb8` | calls `f_70004ba010`(2), `f_7000c9e044`(0xc,0), tails `f_7000ab264c` | I |
| `0x7000ab2ff8` | formats text with sprintf then tails `f_7000ab264c` | C |
| `0x7000ab3104` | clears counter `+0xa0` then calls `f_70008a78ac` | I |
| `0x7000ab3194` | compares global`+0xc0` with 1 after `f_70008dc780` | I |
| `0x7000ab3210` | tests `+0x18c` of object at global`+0xa98` | I |
| `0x7000ab3270` | reads global`+0xa98` object and compares `+0x18c` | I |
| `0x7000ab32e8` | same `+0xa98`/`+0x18c` test, calls `f_70008dc780` | I |
| `0x7000ab3358` | tests global`+0xa98` object's `+0x18c` field | I |
| `0x7000ab339c` | shows connected profile via `f_7000ab1dac` after `f_7000ab0188` | C |
| `0x7000ab33d0` | hides connected profile via `f_7000ab1dc8` after `f_7000ab0188` | C |
| `0x7000ab3404` | reads the "`view_mode`"/"`care_packages_only`" script args and switches to `CARE_PACKAGES_ONLY` f... | C |
| `0x7000ab3508` | deleting destructor: frees this through `f_70005b19d0` (operator delete) | C |
| `0x7000ab350c` | thunk: inner object from [`+0x10`] plus the tagged offset at `+0x20`, then dispatches slot `x4`; 2 trap... | I |
| `0x7000ab3530` | vtable slot 299: builds an out pair from [`+0xa80`]`+0x10` and the node at `+0x730` | I |
| `0x7000ab35e0` | stores vtable pointer global`+0x3a8+0x10` into object | I |
| `0x7000ab3610` | 4-byte shared entry that tails `f_70007e10f0`; 9 call sites | I |
| `0x7000ab3614` | vtable slot 2 of the `DiamondDynasty` screen: tails `f_70007dee00` | C |
| `0x7000ab3618` | vtable slot 3 of the `DiamondDynasty` screen: tails `f_70007df180` | C |
| `0x7000ab361c` | checks `f_70007695f8` then queries `f_7001824b74` and `f_70018260f0` | I |
| `0x7000ab37c0` | computes 3 minus `f_7001824b74`(`0x1c`) | I |
| `0x7000ab37f0` | script handler for "`ignoreCPURosterControl`": reads the "`CPURosterControl`" switch and applies it | C |
| `0x7000ab3978` | returns 3 when `f_70018260f0` bit set, else option value | I |
| `0x7000ab39e8` | returns 2 when `f_70018199e4` returns false | I |
| `0x7000ab3a08` | tests `f_7001824b74`(`0x25`) byte for nonzero | I |
| `0x7000ab3a28` | getter: returns the 32-bit field at `+0x5ac` | I |
| `0x7000ab3a38` | atoi's option string `x3`[0], calls `f_70006ef4a0` | C |
| `0x7000ab3bc0` | toggles byte flag at global`+0x78` | I |
| `0x7000ab3bdc` | returns low bit of `f_7000432d3c` | I |
| `0x7000ab3c00` | tail entry that forwards to the org-index widget builder `f_7000ab3c10` | I |
| `0x7000ab3c10` | vtable slot 300: fills the org-index list widgets (`ORG_INDEX`, `NAME`, `NUM_USER_TEAMS`) then co... | C |
| `0x7000ab3cf0` | virtual thunk: dispatches vtable slot `+0x48` with `x3` and returns the result | I |
| `0x7000ab3d1c` | virtual slot 7 handler calling `f_7000df0e34` then `f_7000ab3fd0` | I |
| `0x7000ab3fd0` | builds option text calling `f_70018263f8` in a loop | I |
| `0x7000ab40f4` | sorts a 4-byte element array with qsort | C |
| `0x7000ab41f8` | 4-byte stub that tails `f_70007e10f0`; 4 call sites | I |
| `0x7000ab41fc` | reads list at `+0x728` and calls `f_700076bc80` | I |
| `0x7000ab44b4` | stores bytes at global`+0xfb0` and `+0x1d` | I |
| `0x7000ab463c` | reads two bytes at `+0x728`, tails `f_700076ca50`(`0x1d`) | I |
| `0x7000ab47c0` | guards on `+0xc0`, tails `f_700065fa4c` with byte `+0x578` | I |
| `0x7000ab4800` | atoi's argument then calls `f_700088e520` and `f_700065efb0` | C |
| `0x7000ab4950` | parses option with atoi, calls `f_700076ca50` | C |
| `0x7000ab4b40` | guards on `+0xc0` then calls `f_700065fa4c` | I |
| `0x7000ab4b84` | zeros stack slot and returns `f_700065ec00` low bit | I |
| `0x7000ab4bac` | atoi's `x3`[0] then calls `f_700065fad0` | C |
| `0x7000ab4c68` | writes 16-bit `0xffff` at `sp+0x1c`, calls `f_70008bbb90` | I |
| `0x7000ab4cbc` | forwards byte from `f_700076bc80` to `f_700065fa4c` | I |
| `0x7000ab4ce0` | allocates node with operator new into list `+0x560` | C |
| `0x7000ab4d3c` | gets pointer at global`+0xd8` into out-parameter | I |
| `0x7000ab4d60` | drops refcount `+0x8`, frees object at global`+0xd8` | C |
| `0x7000ab4dbc` | walks list at `+0x20` matching atoi'd value | C |
| `0x7000ab4e20` | script handler for "`Show`": parses the argument with atoi and shows or hides (0) the widget | C |
| `0x7000ab4ea4` | script handler for "`Hide`": hides the widget at `+0x20` when the `+0x28` flag is set | C |
| `0x7000ab4ef0` | node constructor: refcount 1 at `+0x8`, clears `+0x18` | I |
| `0x7000ab4f24` | forwarding stub: tails `f_70008a6f34` from vtable slot 0 | I |
| `0x7000ab4f28` | slot 1 stub that tails slot 0's `f_7000ab4f24` | I |
| `0x7000ab4f2c` | shows the widget at `+0x20` with the "`Show`" text when the `+0x28` flag is set | C |
| `0x7000ab4f88` | hides the widget at `+0x20` with the "`Hide`" text when the `+0x28` flag is set | C |
| `0x7000ab4fd0` | vtable slot 7: decrements the `+0x2c` countdown and drives the next step through `f_70006cb5f0`/f_700... | I |
| `0x7000ab5114` | indexes the `0x18`-byte array at `+0x588` by `x1` and returns the element address | I |
| `0x7000ab5128` | vtable slot 14: allocates `0x28` and copies the `0x18`-byte entry at `+0x588`+`x1`*`0x18` into it | I |
| `0x7000ab51c8` | vtable slot 15: forwards `x2` through its first virtual, then tails `f_70008b8530` | I |
| `0x7000ab5200` | vtable slot 1: resets the container via `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000ab5224` | thunk: inner object from [`+0x10`] plus the tagged offset at `+0x20`, then dispatches slot `x4` | I |
| `0x7000ab5240` | vtable slot 301: seeds the `+0x588` block with two float constants and clears `+0x50` onwards | I |
| `0x7000ab52bc` | creates the "`FESystem`" object: builds its name and registers it via `f_700054aab8`/`f_700054b114` | C |
| `0x7000ab5338` | forwarding stub that tails `f_7000005bdc` from vtable slot 0 | I |
| `0x7000ab533c` | unreachable trap stub, 1 `rt_udf` site, no operations | I |
| `0x7000ab5340` | lazy singleton init guarded by `__cxa_guard_acquire` | C |
| `0x7000ab53f4` | vtable slot 19: touches the `+0xfe8` field through `f_70018c8ec4` and tails `f_7000a1d37c` | I |
| `0x7000ab5414` | vtable slot 20: reads the `+0x74`/`+0x75` flags and routes to the "`Com Crowd`"/"`Bad Packet`" handlers | C |
| `0x7000ab550c` | formats "`FRONTEND_%i`" from the `+0x15c` counter with snprintf and increments that counter | C |
| `0x7000ab5558` | frontend data loader: reads `rosters.bin/stats.bin` and warns "`Problem reading rosters.bin!`" thro... | C |
| `0x7000ab5840` | allocates `0x10` bytes and strcpy's a name | C |
| `0x7000ab597c` | copies a string, builds request with float 10.0 | C |
| `0x7000ab5a2c` | slot 30: strcpy then `CreatePlayer` request | C |
| `0x7000ab5c10` | vtable slot 23: with the `+0x46` flag set, queries the presentation state and applies the rain/song... | I |
| `0x7000ab5c9c` | slot 15: copies jukebox song name, builds request | C |
| `0x7000ab5ec0` | slot 17: builds `FrameRateSummary` request | C |
| `0x7000ab6060` | loads the common crowd assets, logging whether it runs on a worker thread | C |
| `0x7000ab6288` | vtable slot 12: the "`Load Player Assets Thread`" body — loads assets and logs "Full load time %3... | C |
| `0x7000ab6514` | calls `SetView` on object at `+0x18` | C |
| `0x7000ab65a0` | vtable slot 46: chains three teardown calls (`f_700130506c`, `f_70005eea48`, `f_70005eea90`) | I |
| `0x7000ab65b8` | vtable slot 13: the frontend "`main`" update tick, calling Method_Update plus 11 virtual dispatches | C |
| `0x7000ab6960` | large init: memset then `f_70017651d0` and `f_7000ab6ff0` | C |
| `0x7000ab6b44` | vtable slot 14: resolves the current menu with `f_7000aa60e4` and calls its `+0x50` virtual | I |
| `0x7000ab6b9c` | vtable slot 32: calls `f_7000007ec8` and returns 1 | I |
| `0x7000ab6bb4` | vtable slot 33: resolves the menu and calls its `+0x38` virtual (the `f_700000a968` wrapper) | I |
| `0x7000ab6bf8` | vtable slot 42: switches on the `x1` stage (4 or 6) and drives the `GraphicsContext` setup | I |
| `0x7000ab6df4` | slot 44: virtual call via vtable`+0x20`, `GraphicsContext` TLS | C |
| `0x7000ab6f2c` | empty function, 4 bytes: prologue and return only (vtable slot 31) | I |
| `0x7000ab6f30` | vtable slot 11: tail-forwards to `f_700000b770` (the argv handler) | I |
| `0x7000ab6f34` | returns the address of the "`FRONTEND`" name string at this`+0x7cc` | C |
| `0x7000ab6f40` | getter: returns the 64-bit field at `+0x50` | I |
| `0x7000ab6f48` | getter: returns the byte field at `+0x140` | I |
| `0x7000ab6f58` | getter: returns the byte field at `+0x76` | I |
| `0x7000ab6f60` | empty function, 4 bytes: prologue and return only (vtable slot 25) | I |
| `0x7000ab6f64` | empty function, 4 bytes: prologue and return only (vtable slot 47) | I |
| `0x7000ab6f68` | empty function, 4 bytes: prologue and return only (vtable slot 48) | I |
| `0x7000ab6f6c` | constructor step: stores this`+0x7a8` into `[x0]` then tails `f_70003af07c` | I |
| `0x7000ab6f80` | slot 1 destructor: installs vtable, calls `f_70003af07c` and free | C |
| `0x7000ab6fb4` | looks up a per-row byte at `x0+0x3e20`+row*33 (row from `+0x258`/`+0x25c`) and returns `x8+0x13e6c` or 0 | I |
| `0x7000ab6ff0` | builds model data via `f_7001356190` then `f_700138603c` | I |
| `0x7000ab71e8` | lazy getter: creates and caches the "`FEPlayByPlay`" object pointer at `+0x160` | C |
| `0x7000ab7244` | getter: returns the cached FEPlayByPlay pointer at `+0x160`; 25 call sites | I |
| `0x7000ab7254` | constructs FEPlayByPlay view, vtable from `+0x7c0` | C |
| `0x7000ab72b4` | vtable slot 0 stub: tails the audio subsystem entry `f_70003e5418` | I |
| `0x7000ab72b8` | destructor: runs the slot 0 teardown then tails `f_70003d3d70` | I |
| `0x7000ab72dc` | vtable slot 2: with the `+0x46` flag set, clears `+0x310`/`+0x21` and starts a 3-voice `SCREAM` play | I |
| `0x7000ab732c` | `FEPXP` audio update: checks the init flag, touches the marker/track tables and starts playback | C |
| `0x7000ab7530` | calls `f_70003e5c44` then tails `f_70003d4c90` | I |
| `0x7000ab754c` | constant stub: returns 1, 8-byte body | I |
| `0x7000ab7554` | validates a SKAT event id (`0x421`) and logs the "`FEPXP`" uninitialized-parameter warning; returns... | C |
| `0x7000ab75a4` | empty function, 4 bytes: prologue and return only | I |
| `0x7000ab75a8` | audio event handler: on event `0x170` posts event `0x93` to the `SCREAM` mixer | I |
| `0x7000ab7668` | tails `f_70003d94e0` with object at `x2+0x18` | I |
| `0x7000ab7674` | audio event handler for events `0x35`/`0x36`: starts the manual fade towards the waiting-to-stop state | I |
| `0x7000ab7724` | sets the byte flag at `+0x20` of the object at `x2` | I |
| `0x7000ab7730` | clears the byte flag at `+0x20` of the object at `x2` | I |
| `0x7000ab7738` | compares `LD32[x1]` with 5, calls `f_7000dcfcd4` | I |
| `0x7000ab7858` | copies two words from `x1` into `+0x308`/`+0x30c` | I |
| `0x7000ab7874` | manual audio stop: clears the event buffer, logs "`[Cleared Event Buffer]`" and issues the stop r... | C |
| `0x7000ab78b4` | vtable slot 3: when the `+0x8` flag is set, marks `+0x21` and starts the `0x16` audio event via `SCREAM` | I |
| `0x7000ab7af0` | reads flag `+0x21` then loads dword from `+0xcd0` | I |
| `0x7000ab7b18` | vtable slot 5: applies the "`MLBAudio_FE No Music`" mix state to the `SCREAM` backend | C |
| `0x7000ab7bb0` | builds event `0xce` and calls `f_70003d556c` | I |
| `0x7000ab7cf0` | sets the byte flag at `[x1]` to 1 and returns 0 | I |
| `0x7000ab7d00` | builds event `0x105` and calls `f_70003d556c` | I |
| `0x7000ab7e04` | audio state step: unless the state at `+0xc` is 2, resets `+0x8` and re-issues the `SCREAM` play | I |
| `0x7000ab7fa8` | loads the `FEPXP` audio bank: opens the PXP marker/track/control tables and builds the marker pool | C |
| `0x7000ab80e8` | memsets `0x2e4` bytes to `0xff`, stores `0x11c` at `+0x2e0` | C |
| `0x7000ab8124` | fade state machine testing table bit, logs `f_70003df4b8` | C |
| `0x7000ab828c` | checks whether the "`MLBAudio_FE No Music`" mix is active and, if not, moves the fade to the stop... | C |
| `0x7000ab82e8` | allocates node with operator new into list `+0x958` | C |
| `0x7000ab8344` | reads pointer at global`+0x168` into out-parameter | I |
| `0x7000ab8368` | releases object at global`+0x168` with free | C |
| `0x7000ab83c4` | larger update reading `+0x20` object, calls `f_700089de28` | I |
| `0x7000ab8698` | `UpdateState` handler: maps the `+0xf8` state through the `+0xfcc` table into `+0xf4` and refreshes the l... | C |
| `0x7000ab8754` | zeroes fields `+0x144`/`+0x328`/`+0x36c` with `x8` | I |
| `0x7000ab8794` | sets byte `+0x1c` on `f_70006cda04` object, calls `f_7001386044` | I |
| `0x7000ab87f4` | clears byte `+0x1c`, calls `f_7001386058` | I |
| `0x7000ab8840` | stores `+0x20`/`+0x1c` then calls `f_7000462570` | C |
| `0x7000ab8884` | copies `+0x114` into `+0x110` and returns 0 | I |
| `0x7000ab8894` | getter: returns the 32-bit state field at `+0xf8` | I |
| `0x7000ab889c` | getter: returns the 32-bit field at `+0xf4` | I |
| `0x7000ab88a4` | getter: returns the 32-bit field at `+0xfc` | I |
| `0x7000ab88ac` | compares `+0x110` with `+0x114`, returns ordering | I |
| `0x7000ab88cc` | atoi's `x3`[0] and compares with `0xff` | C |
| `0x7000ab8930` | clamps `+0x2dc`+1 to 4 and reads table `+0x308` | I |
| `0x7000ab8944` | getter: returns the 32-bit field at `+0x308` | I |
| `0x7000ab894c` | clamps `+0x300`+1 to 3 and reads `+0x304` | I |
| `0x7000ab8960` | getter: returns the 32-bit field at `+0x304` | I |
| `0x7000ab8968` | atoi's `x3`[0], then compares `+0x344` | C |
| `0x7000ab89cc` | returns the counter at `+0x344`, substituting 1 when it is zero | I |
| `0x7000ab89dc` | atoi's `x3`[0] and compares with 8 | C |
| `0x7000ab8a38` | atoi's `x3`[0] then reads bytes at `+0x138`/`+0x128` | C |
| `0x7000ab8a9c` | getter: returns the 32-bit field at `+0x138` | I |
| `0x7000ab8aa4` | getter: returns the byte field at `+0x128` | I |
| `0x7000ab8aac` | getter: returns the byte field at `+0x100` | I |
| `0x7000ab8ab4` | atoi's `x3`[0] then long dispatch over many fields | C |
| `0x7000ab8b30` | tail entry that forwards to the attempts/timer widget builder `f_7000ab8b40` | I |
| `0x7000ab8b40` | vtable slot 302: builds the scoreboard widgets (`GAME_INDEX`, `SCORE`, `TIME`, `TIMER_BAR`,... | C |
| `0x7000ab9118` | vtable slot 11: formats the clock text with "`:%02d`" and pushes it into the widget | C |
| `0x7000ab95bc` | constructor: memset at `+0x104`, refcount 1, tails `f_700089d4e0` | C |
| `0x7000ab96d8` | writes the RTTS minigame state: `x1`/`x2` at `+0xf8`/`+0xfc`, the `+0x100` flag from `x3`, then refreshes the... | C |
| `0x7000ab9738` | resets the `+0xf0`/`+0xf4` state and shows the "`UpdateState`" label when the `+0x218`/`+0x220` queue is... | C |
| `0x7000ab9770` | tests whether `+0x20` object `0x218`/`0x220` differ | I |
| `0x7000ab9794` | compares `+0x218`/`+0x220` then calls `f_70006cda04` | I |
| `0x7000ab9840` | compares `+0x218`/`+0x220` then tails `f_7000899ae4` | I |
| `0x7000ab9870` | bounds `x1` by `0x18` then tails `f_700089dba8` | I |
| `0x7000ab98c0` | shows the input prompt: stores `x1`&1 at `+0x128` and shows the "`ShowInput`" label | C |
| `0x7000ab98f8` | hides the input prompt: stores `x1` at `+0x138` and shows the "`HideInput`" label | C |
| `0x7000ab992c` | setter: stores `x1` into the 32-bit field at `+0x138` | I |
| `0x7000ab9934` | shows the "`Reset Balls`" label when the RTTS queue at `+0x218`/`+0x220` is non-empty | C |
| `0x7000ab9960` | clamps float `+0x108` and stores `+0x120`/`+0x124` | I |
| `0x7000ab99ac` | chooses the `RTTSMG_5_SEC`/`RTTSMG_10_SEC` countdown text from the time left and copies it with s... | C |
| `0x7000ab9a30` | setter: stores `x1` at `+0x120` and `x2` at `+0x124` | I |
| `0x7000ab9a3c` | bounds `x1` to 8 and stores `x2` in table `+0x348` | I |
| `0x7000ab9a50` | stores at `+0x36c` then copies `0x100` bytes to `+0x410` | I |
| `0x7000ab9a64` | copies a `0x20`-byte name into the `+0x3b0` slot selected by `x1` (0..2) | I |
| `0x7000ab9a88` | copies up to `0x100` bytes into the text buffer at `+0x410` | I |
| `0x7000ab9a94` | maps bits 12..15, stores value at `+0x13c` | I |
| `0x7000ab9b20` | bounds `x1` to 1 and stores `x2` at `+0x144` | I |
| `0x7000ab9b34` | maps bits 12..15 into a value stored at `+0x14c` | I |
| `0x7000ab9bc0` | setter: stores `x1` into the 32-bit field at `+0x2dc` | I |
| `0x7000ab9bc8` | maps bits 12..15, stores at `+0x2e0` for index <= 7 | I |
| `0x7000ab9c54` | clamps `x1` to 8 and stores it at `+0x308` | I |
| `0x7000ab9c6c` | stores `x2` at `+0x300` and clamps `x1` to 7 | I |
| `0x7000ab9c88` | bounds `x1` to 6 and stores `x2` at table `+0x30c` | I |
| `0x7000ab9c9c` | stores into table `+0x328` and keeps index at `+0x344` | I |
| `0x7000ab9cb0` | setter: stores `x1` into the 32-bit field at `+0x344` | I |
| `0x7000ab9cb8` | bounds `x1` to 7 and stores `x2` at `+0x390` | I |
| `0x7000ab9ccc` | sets bit `0x40000` in object from table `+0x28` | I |
| `0x7000ab9d4c` | for index below `0x19` calls `f_700089e010` on entry `+0x28` | I |
| `0x7000ab9dfc` | sets flag `0x40000` on table entry `+0x28` | I |
| `0x7000ab9e5c` | sets flag `0x40000` on entry `+0x28` for index <= `0x18` | I |
| `0x7000ab9ed4` | writes 1 and 0 to out-parameter for entry `+0x28` | I |
| `0x7000ab9f14` | clears out-parameter then dispatches through vtable | I |
| `0x7000ab9f44` | forwarding stub for vtable slot 1: tails `f_70008a6f34` | I |
| `0x7000ab9f48` | indexes the `0x18`-byte array at `+0xa38` by `x1` and returns the element address | I |
| `0x7000ab9f5c` | vtable slot 17: allocates `0x28` and copies the `0x18`-byte entry at `+0xa38`+`x1`*`0x18` into it | I |
| `0x7000ab9ffc` | vtable slot 18: forwards `x2` through its first virtual, then tails `f_70008b8530` | I |
| `0x7000aba034` | vtable slot 1: resets the container via `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000aba058` | thunk: inner object from [`+0x10`] plus the tagged offset at `+0x20`, then dispatches slot `x4` | I |
| `0x7000aba074` | clears slot, checks list `+0x6f0`, tails `f_7000df0950` | I |
| `0x7000aba0f0` | tail entry that forwards to the messages widget builder `f_7000aba100` | I |
| `0x7000aba100` | vtable slot 303: fills the inbox badge widgets (`NUM_MESSAGES`, `HAS_UNSEEN_MESSAGES`,... | C |
| `0x7000aba1c4` | calls `f_7000ab35e0`, clears `+0x6f0`, tails `f_7000ab3610` | I |
| `0x7000aba200` | vtable slot 0: tails `f_7000ab3610`, the shared teardown entry | I |
| `0x7000aba204` | destructor: calls `f_7000aba200` then free | C |
| `0x7000aba228` | allocs and rebuilds object list at `+0xc0` | C |
| `0x7000aba2bc` | reads list at `+0xc0`, calls `f_7000469098`, clears entry | I |
| `0x7000aba314` | vtable slot 7: dispatches the first virtual of the object at `+0xe78` and clears that slot afterwards | I |
| `0x7000aba390` | disables two flags via `f_7001824c18`(`0x4b`/`0x4a`, 0) | I |
| `0x7000aba3b4` | vtable slot 8: rebuilds the `RttsStateMode` panel — resets it, then re-adds the child widgets | I |
| `0x7000aba470` | pushes the "`RttsStateMode`" screen: with the `+0x160` object set, calls `f_70018a38a0` and `f_70007e12c0` | C |
| `0x7000aba500` | builds record via `f_7000aba9f0`, tails `f_7000df0950` | I |
| `0x7000aba54c` | returns the "`RttsStateMode`" name string at this`+0x53d` | C |
| `0x7000aba558` | vtable slot 10: fills an out struct with [`+0x718`]`+0x10` and the pointer loaded through [`+0xcb8`] | I |
| `0x7000aba57c` | deleting-destructor thunk: tail-calls free on this, nothing else | C |
| `0x7000aba580` | container slot 2: range-checks `x3` against the `+0x18` size, then tail-calls `f_700089b3c0` on the 0x1... | I |
| `0x7000aba60c` | virtual slot 3: resolves element `x3` (`0x18` bytes) and tail-dispatches through it when `x1+0xc0` is set | I |
| `0x7000aba65c` | getter: returns the 64-bit field at `+0x18` | I |
| `0x7000aba664` | constant getter: returns 1 | I |
| `0x7000aba66c` | slot 1 destructor path: calls `f_700088feb8`, reloads `x19` and tail-calls `f_70008b8530` | I |
| `0x7000aba690` | virtual-call thunk: rebases this by `+0x10` (tag from `+0x20`) before dispatching through `x4` | I |
| `0x7000aba6ac` | free() thunk for this object: vtable slot 1 of the second table | C |
| `0x7000aba6b0` | slot 2: range-checks `x3`, then passes `0x20` and the peer's `+0xc0` pointer to `f_700089ae80` | I |
| `0x7000aba718` | slot 3: indexes the 16-byte-stride array at `+0x10` by `x3` and hands the entry plus the `+0xcc8` value... | I |
| `0x7000aba768` | getter: reads and returns the pointer at `+0x18` | I |
| `0x7000aba770` | returns the constant 3 | I |
| `0x7000aba778` | slot 1 of a 4-slot table: pure tail-call to `f_70008b8530`, no other work | I |
| `0x7000aba77c` | thunk: derives this from the `+0x8` base and `+0x18` tag, then jumps through the vtable slot selected... | I |
| `0x7000aba798` | equality predicate: matches `+0x8` and the 128-bit pair at `+0x10`, returns 0 or 1 | I |
| `0x7000aba7e0` | trampoline into `f_7000aba7f0`, the widget builder for the perk-unlock counters | C |
| `0x7000aba7f0` | writes the "`NUM_UNLOCKED_PERKS`"/"`UNLOCK_PERK_ID`" descriptor at `+0x7f0` (`0x40` bytes) and tail-c... | C |
| `0x7000aba840` | sets vtable from global`+0xb80` and clears `+0x98` | I |
| `0x7000aba874` | `PerkUnlock` widget slot 8: rebuilds its rows through `f_7000df0e34`, `f_7000df0aa0` and `f_7000df0dd4` | C |
| `0x7000aba954` | slot 6: copies the byte at `+0xc55` (fetched by `f_70007df4cc`) into the widget flag at `+0x98` | I |
| `0x7000aba984` | slot 7: clears the local at `x29+0x18`, queries `f_70008898c4` and takes the early exit when it fails | I |
| `0x7000aba9f0` | obtains object via `f_70008898c4` then calls `f_7000889b88` | I |
| `0x7000abaa4c` | loads the `PerkUnlock` Career view by name (`f_7000aa617c` + strcasecmp) and attaches it through f_... | C |
| `0x7000ababd8` | destructor: calls `f_70007e10f0` then free | C |
| `0x7000ababfc` | returns this`+0x60`, the `PerkUnlock` sub-object pointer | C |
| `0x7000abac08` | fills the `0x18`-byte value at `x8` from the `+0xaa8` object and the `+0x718` table (two pointers plus tag) | I |
| `0x7000abac30` | trampoline into `f_7000abac40`, the widget builder that fills the "CARD" layout | C |
| `0x7000abac40` | fills the "`CARD`" widget descriptor at `+0x860`: zeroed fields plus a small float and a double def... | C |
| `0x7000abae24` | tests `+0xa0` counter against 7 | I |
| `0x7000abae40` | formats the "`ARENACARD%d`" name and updates arena card slots while the `+0xa0` index stays 7 or less | C |
| `0x7000abafa4` | getter: returns the byte at `+0xa4` | I |
| `0x7000abafb0` | reads the "`REWARD_DATA`" `items` block into the arena slots and zeroes the `+0xa0` index | C |
| `0x7000abb18c` | initialiser: vtable from `+0xc48`, zeroes `+0x98`/`+0x9d` | I |
| `0x7000abb1c4` | vtable slot 0: tail-calls the widget constructor `f_70007e10f0` | I |
| `0x7000abb1c8` | destructor: calls `f_7000abb1c4` then free | C |
| `0x7000abb1ec` | slot 6: zeroes `+0x98`/`+0x9d`, looks up key `0x1a` with `f_7000aa617c` and calls `f_700089b850` on success | I |
| `0x7000abb23c` | slot 7: after the `0x1a` lookup and `f_700089b850` it pulls the reward rows via `f_7000abb2cc` | I |
| `0x7000abb2cc` | builds reward rows with repeated `f_70007df44c` lookups of "`REWARD_DATA`"/"`DD_GR_DATA`" plus an "... | C |
| `0x7000abb464` | walks container at global`+0x670`, calls `f_7000889b88` | I |
| `0x7000abb4b4` | resolves the "`dd_GameRewards`" entry by name (strcmp) and commits it through `f_700089c840` | C |
| `0x7000abb540` | slot 8: formats "`ARENACARD%d`" into a local then builds the row via `f_7000df0aa0` and `f_7000df1080` | C |
| `0x7000abb618` | returns this`+0x760`, the "`dd_GameRewards`" sub-object | C |
| `0x7000abb624` | fills the `0x18`-byte result at `x8` from the `+0x680` object and the `+0x718` table | I |
| `0x7000abb648` | third vtable's free thunk: deleting-destructor tail-call, no other work | C |
| `0x7000abb64c` | slot 2 of the next table: same `0x18`-stride range check, tail-calls `f_700089b3c0` | I |
| `0x7000abb6d8` | virtual slot 3 of the next table: `+0xc0` guard, then indirect dispatch plus a direct call `f_700089`... | I |
| `0x7000abb728` | getter for the `+0x18` field of this element type | I |
| `0x7000abb730` | constant accessor: returns 1 | I |
| `0x7000abb738` | slot 1 pair: `f_700088feb8` then tail `f_70008b8530`, the same destructor shape as its neighbours | I |
| `0x7000abb75c` | thunk forwarding `x4` through the vtable reached from this`+0x10` | I |
| `0x7000abb778` | free thunk for the string-owning element; the class cites basic_string | C |
| `0x7000abb77c` | string assign: size check at `+0x18`, then strlen and memmove into the element buffer | C |
| `0x7000abb9c4` | string append variant: `f_70008dc780` then strlen/memmove into the same buffer | C |
| `0x7000abbb24` | getter: returns the string element's `+0x18` pointer | I |
| `0x7000abbb2c` | constant accessor: returns 2 | I |
| `0x7000abbb34` | slot 1 of a 5-slot table: passes this in `x0` to `f_7001541118` | I |
| `0x7000abbb58` | thunk: vtable dispatch on this`+0x8` with the `+0x18` tag selecting `x4` | I |
| `0x7000abbb74` | node factory: `0x20` bytes via `f_7001541064`, vptr from `+0xd58`, copies the `+0x8` value and `+0x10` pair | I |
| `0x7000abbbb8` | equality predicate over `+0x8` plus the `+0x10` pair, returns 1 when equal | I |
| `0x7000abbbf8` | parses the "`AG_SUMMARY`" block ("`home_team`", "`away_team`", "`sub_mode`") and returns whether... | C |
| `0x7000abbd14` | large builder calling `f_70008dc780`, tails `f_7000abc474` | I |
| `0x7000abbd1c` | handles the arena `game` summary record: "`uuid`", "`mini_run_id`", "`opp_team_idx`", "... | C |
| `0x7000abc474` | sets vtable from global`+0xdd8` and returns | I |
| `0x7000abc4a4` | dd_PostGameSummary constructor thunk: tail-calls `f_70007e10f0` | C |
| `0x7000abc4a8` | destructor: calls `f_7000abc4a4` then free | C |
| `0x7000abc4cc` | slot 6: refreshes via `f_70007df4cc`, then the `0x1a` lookup feeds `f_70008c9788` | I |
| `0x7000abc550` | slot 7: `f_70007df4d0` then loads the "`AG_SUMMARY`" record for the view update | C |
| `0x7000abc628` | gets object at `+0xed8`, calls `f_70009b6920` | I |
| `0x7000abc69c` | loads the Online `dd_PostGameSummary` view: key 6 lookup, strcasecmp match, then binds it | C |
| `0x7000abc81c` | iterates container at global`+0x8a8` | I |
| `0x7000abc86c` | finds the "`dd_PostGameSummary`" entry by strcmp and writes it with `f_700089c840` | C |
| `0x7000abc8f8` | returns this`+0x15`, the "`dd_PostGameSummary`" node offset | C |
| `0x7000abc904` | fills the `0x18`-byte result at `x8` from the `+0x8b8` object and the `+0x718` table | I |
| `0x7000abc928` | free thunk for the post-game-summary table: tail-calls free | C |
| `0x7000abc92c` | slot 2: range check against `+0x18` for a `0x18`-byte element, tail-calls `f_700089b3c0` | I |
| `0x7000abc9b8` | slot 3: tail-dispatches to the element once `x1` is set and its `+0xc0` is non-zero | I |
| `0x7000abca08` | getter: loads the `+0x18` pointer of the element | I |
| `0x7000abca10` | constant accessor: returns 1 | I |
| `0x7000abca18` | slot 1 destructor pair: call `f_700088feb8`, then tail `f_70008b8530` | I |
| `0x7000abca3c` | thunk: rebases this by `+0x10` and dispatches through the vtable entry named in `x4` | I |
| `0x7000abca58` | free thunk for a third string element table | C |
| `0x7000abca5c` | string assign, 163 lines: strlen/memmove into the element at `x3` after a `+0x18` bounds check | C |
| `0x7000abcca4` | string append, 103 lines: `f_70008dc780` first, then memmove at the end of the buffer | C |
| `0x7000abce04` | getter: returns the `+0x18` field of the string element | I |
| `0x7000abce0c` | constant accessor: returns 2 | I |
| `0x7000abce14` | slot 1 of a 5-slot table: forwards this to `f_7001541118` | I |
| `0x7000abce38` | thunk on this`+0x8` dispatching with the `+0x18` tag | I |
| `0x7000abce54` | node factory: `0x20` bytes from `f_7001541064`, vptr from `+0xee8`, copies `+0x8` and the `+0x10` pair | I |
| `0x7000abce98` | equality predicate over `+0x8` and the `+0x10` pair; the tail carries two trap sites | I |
| `0x7000abcee0` | Diamond Dynasty setup calling `f_7000a8a870` and `f_7000df0c00` | C |
| `0x7000abd38c` | appends text: strlen plus memmove into buffer | C |
| `0x7000abd65c` | searches or appends string with strlen, calls `f_7000c9e16c` | C |
| `0x7000abd6d0` | reads the "`face_scans`" entry for "`face_id`" and logs "`***** cCreatePlayerView. Got id[%s]`" | C |
| `0x7000abd84c` | empty stub returning 0 | H |
| `0x7000abd854` | resets `+0x135`, sets `+0x132`, calls `f_7000692524` | I |
| `0x7000abd988` | clears `+0x135` then calls `f_7000692524` and `f_7000699b8c` | I |
| `0x7000abdb00` | clears `+0x135`, calls `f_7000692524`, then `f_70006b3748` | I |
| `0x7000abdc30` | checks list at `+0x7e8` then calls `f_7000abdb00` | I |
| `0x7000abdcd4` | checks list at `+0x7e8`, calls `f_7000abdb00` and `f_700069b550` | I |
| `0x7000abdd7c` | checks list at `+0x7e8`, calls `f_7000abdb00` and `f_7000ac87a0` | I |
| `0x7000abde20` | clears `+0x132`/`+0x135` on object from list `+0x7e8` | I |
| `0x7000abdf44` | clears `+0x132`/`+0x135`, calls `f_7000692524` | I |
| `0x7000abe068` | clears `+0x132`/`+0x135` then calls `f_7000699b8c` | I |
| `0x7000abe18c` | large sequence: `f_7000692524` then `f_700181b000` | I |
| `0x7000abe44c` | calls `f_7000abe18c` then sets bit `0x10000000` at `+0xd68` | I |
| `0x7000abe4b4` | clears `+0x132`, atoi's `x3`[0], calls `f_7000abdb00` | C |
| `0x7000abe53c` | calls `f_7001824c18`(5,`0x46`) then long update sequence | I |
| `0x7000abe940` | guards on `+0x2b8` then calls `f_70008b84b0` and `f_70018443e8` | I |
| `0x7000abea50` | parses `x3`[0] with strtoul | C |
| `0x7000abea8c` | atoi's option then calls `f_700069da08` and `f_700069f444` | C |
| `0x7000abeb90` | loops over count `+0x138` calling `f_700069d730` | I |
| `0x7000abec3c` | atoi's option then calls `f_700069b4e0` and `f_700069b320` | C |
| `0x7000abed5c` | calls `f_7000692524` then `f_700069d0d0`, returns 1 | I |
| `0x7000abedd8` | tests `+0x9b` flag then calls `f_700069b2e0` | I |
| `0x7000abef10` | clears 16-bit slot, calls `f_70008bb110` then `f_700069d644` | I |
| `0x7000abefe0` | large option-list builder using `f_700069b318`, `f_700069b2b4` | I |
| `0x7000abf470` | calls `f_7000692524` then `f_7000aa60e4` | I |
| `0x7000abf620` | guards `+0xdf4`, builds `PLR_FE` area via `f_7000ac8ed0` | C |
| `0x7000abf93c` | builds a menu list, compares result with 0xe | I |
| `0x7000abfc3c` | zeroes `+0xf0`/`+0xf8` and stores `+0x98` at `+0x100` | I |
| `0x7000abfca0` | sets flags `+0x9a`/`+0xfc` from two globals | I |
| `0x7000abfcf0` | guarded by `+0x9b`, calls `f_7000ac8c08` then sets `+0x9b` | I |
| `0x7000abfdb4` | setter: writes 1 to the flag byte at `+0x9b` and returns 0 | I |
| `0x7000abfdc4` | getter: reads the flag byte at `+0x9b` | I |
| `0x7000abfdcc` | atoi's option, compares `+0x284` with `0x225` | C |
| `0x7000abfe34` | calls `f_7000ac62c0` then indexes table `+0xa08` | I |
| `0x7000abfee8` | calls `f_7000ac62c0`, reads `+0xa08` count, compares with 1 | I |
| `0x7000abffb0` | large handler: `f_7000ac62c0` then flags `0x5f50000` | I |

</details>
<details>
<summary><code>0x7000ac0000</code> to <code>0x7000afffff</code> · 1,540 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000ac04d0` | walks list at `+0xd80` with `f_7000ac62c0` | I |
| `0x7000ac05b0` | walks the "`GENRE`"/"`MUSIC`" tables with `f_70008bb110` and ends in three indirect calls | C |
| `0x7000ac0aa0` | builds `PLR_FE` card entry via `f_7000ac8ed0` | C |
| `0x7000ac0f74` | gets list `+0x9b0` head and calls `f_7000aa8304` | I |
| `0x7000ac1014` | reads 16-bit selection then calls `f_7000ac6e10` | I |
| `0x7000ac1330` | calls `f_7000692524` then `f_7000ac1014` over `+0xa08` list | I |
| `0x7000ac1530` | reads selection then calls `f_7000aa8358` and `f_70018bb1e0` | I |
| `0x7000ac16a4` | constant accessor returning 2 | I |
| `0x7000ac16ac` | atoi's option then calls `f_7000acad8c` `ClosePopup` | C |
| `0x7000ac171c` | increments counter `+0x80` while object `+0x120` exists | I |
| `0x7000ac175c` | empty stub returning 0 | H |
| `0x7000ac1764` | empty stub returning 0 | H |
| `0x7000ac176c` | getter: reads the flag byte at `+0x9b` (trap-padded body) | I |
| `0x7000ac1780` | resets `+0x1f9`/`+0x1f4` and rebuilds list at `+0x15c` | I |
| `0x7000ac1934` | clears 16-bit slot then calls `f_7000692524` | I |
| `0x7000ac19cc` | guarded rebuild via `f_7000ac1780` when `+0x1f8` set | I |
| `0x7000ac1a00` | checks flags `+0x1f8`/`+0x1f9` and state `+0x158`==2 | I |
| `0x7000ac1bf8` | queries `f_7000692524` then calls `f_700069b2c8` with `0x4000` | I |
| `0x7000ac1c4c` | reads `+0xee0` handle, calls `f_700088fec0`, returns byte `+0xe0` | I |
| `0x7000ac1ce4` | maps state at `+0xf4c` to 3 or 4, calls `f_7000abd38c` | I |
| `0x7000ac1df8` | atoi `x3` argument, clamps result to `0xff` | I |
| `0x7000ac1e3c` | checks `f_7000692524` and byte `+0x9b`, calls `f_700069b2e0` | I |
| `0x7000ac1eb8` | checks `f_7000692524` then calls `f_70006a9d44` | I |
| `0x7000ac1eec` | getter: reads the byte field at `+0x133` | I |
| `0x7000ac1ef4` | converts `x3` string with atoi and decrements it | I |
| `0x7000ac1fa8` | reads `+0x540` field of object returned by `f_70008dc780` | I |
| `0x7000ac2094` | reads flags `+0xf48` and `+0x7e8`, clears `+0x126c` | I |
| `0x7000ac2264` | formats timestamp via snprintf and copies with strncpy | C |
| `0x7000ac24d0` | trampoline into `f_7000ac24e0`, the option-name tab builder | C |
| `0x7000ac24e0` | builds the category tab strip from "`NUM_HIGHLEVEL_CATS`"/"`HIGHLEVEL_CAT_NAME_TAB`" and tail-cal... | C |
| `0x7000ac2da0` | initialises object at `+0x1058`, writes three bytes at `+0x1fc` | I |
| `0x7000ac322c` | destructor: stores vtable, releases `+0xe20`, frees | I |
| `0x7000ac32c0` | destructor: calls `f_7000ac322c` then frees this | I |
| `0x7000ac32e4` | `CreatePlayer` screen enter: resets state, calls `SaveUtil`, loads the player anim-definition XML and... | C |
| `0x7000ac33c0` | writes the selected "`1/%s`" entry: strncpy of the name at `+0x7e8` then `f_70008ad8c0` | C |
| `0x7000ac3650` | writes the unselected "`0/%s`" entry; same strncpy path as its 1/`%s` twin | C |
| `0x7000ac38d8` | calls `f_700181a6fc` with `0xd06` then `f_7001824b74`(`0x13`) | I |
| `0x7000ac392c` | clears the `+0x9b` flag, resets the online keyboard and calls `f_7000ac3a40` to build the player list | C |
| `0x7000ac3a40` | clears flag `+0xf48` after call `f_70013f36d0` | I |
| `0x7000ac3aec` | serialises the created player's appearance: hand offsets, "`region_code`", "`was_randomized`",... | C |
| `0x7000ac4ec4` | virtual trampoline: dispatches through vtable entry `+0x48` and restores `x19` | I |
| `0x7000ac4ef0` | `CreatePlayer` slot 9: rebuilds the attribute widgets and writes the "`OVERALL: %d`" line | C |
| `0x7000ac60f0` | computes strlen of string at `x0`, early exit on empty | I |
| `0x7000ac61b8` | queries `f_7000692524` and returns a flag bit | I |
| `0x7000ac62c0` | scans a list calling `f_700069aa74` and `f_70006a75bc` | I |
| `0x7000ac6558` | wraps a style name in the "`^c%d^`" colour markup with strcat | C |
| `0x7000ac67a8` | calls `f_7000ac62c0` and stores byte at `+0x26` | I |
| `0x7000ac6a58` | calls `f_7000ac62c0` then `f_700069ef30`, returns pair | I |
| `0x7000ac6b40` | calls `f_7000ac62c0` then `f_700069dc40`, returns bool | I |
| `0x7000ac6bcc` | calls `f_7000ac62c0` then `f_700069dd90`, returns bool | I |
| `0x7000ac6c58` | reads handle at `+0x148`, calls `f_70016c8ae0`..`f_70016c8afc` | I |
| `0x7000ac6cf4` | resolves entry via `f_700069e10c` and `f_7000de9be0` | I |
| `0x7000ac6e10` | checks `f_7000692524` then forwards to `f_7000ac6cf4` | I |
| `0x7000ac6edc` | compares id `+0xd80` with 2, branches on strcmp | I |
| `0x7000ac6fd0` | clears `+0x220`, memsets, initialises via `f_70018bace8` | I |
| `0x7000ac71f0` | builds Use-menu entries, allocates via operator new | C |
| `0x7000ac7e00` | clears `+0x220`, memsets, calls `f_70018bae2c` | I |
| `0x7000ac8020` | copies string with strncpy into object at `+0xa08` | I |
| `0x7000ac83c0` | queries UI state via `f_700069d644` and `f_700069ae90` | I |
| `0x7000ac84ac` | creates the analog-stick widgets: "`CreatePlayerAnalogArea`" and "`CreatePlayerColorAnalogArea`"... | C |
| `0x7000ac86a4` | resets `+0xd80` field and `+0x22c`, calls `f_7000ac8a80` | I |
| `0x7000ac87a0` | initialises `+0x138`/`+0x150`/`+0x1f8`, sets `+0x140` to 5 | I |
| `0x7000ac8a80` | reads `+0x158`, clears `+0xe00`, calls `f_7000acbd5c` | I |
| `0x7000ac8c08` | calls `f_7000abe53c` then `f_700045f3ac` and `f_700168d234` | I |
| `0x7000ac8cc0` | clears `+0x130`, fills `+0x131` from `f_7000671620` | I |
| `0x7000ac8d94` | clears `+0x10c0`, calls `f_70018450e8` and `f_7000aa8358` | I |
| `0x7000ac8ed0` | loads "`PLR_FE`" and fills the player-editor slots through `f_7000ac9da0` | C |
| `0x7000ac92e4` | clears `+0x210`, calls `f_7000ac71f0` and `f_7000ac940c` | I |
| `0x7000ac940c` | rebuilds list from `+0x7e8` via `f_70008add90` | I |
| `0x7000ac97b8` | checks `f_7000692524` then `f_70006a03c4`, returns bool | I |
| `0x7000ac9828` | popup close handler: `f_7000699b8c`, `f_7001843ca8`, `f_70006a8134` | I |
| `0x7000ac9a18` | compares `f_7000de9b70` results for values 0 and 1 | I |
| `0x7000ac9a58` | checks `f_7000692524` then compares id to `0x1b1` | I |
| `0x7000ac9b54` | reads object at `+0xa00`, calls `f_70006b3c70`, `f_700181ab84` | I |
| `0x7000ac9c60` | returns low bit of `f_700069b2b4` result | I |
| `0x7000ac9ca4` | returns low bit of `f_700069b2e0` result | I |
| `0x7000ac9ce8` | applies the selected/unselected label pair ("`1/%s`" / "`0/%s`") through `f_7000aca930` | C |
| `0x7000ac9da0` | walks the editor node list: node type from `LD16[x1+0x4]`, then `f_70016c23d0`/`f_70016c4484` per node | I |
| `0x7000aca0f0` | second list walk that also drives the `f_7001368e34`/`f_700136b638` renderer calls | I |
| `0x7000aca290` | if `f_70016c3d58` non-null, calls `f_7001843d70` and `f_70016c23d0` | I |
| `0x7000aca300` | if `f_70016c3d58` non-null, applies `f_7001843d70` and `f_70016c23d0` | I |
| `0x7000aca390` | calls three setters then tail `f_70016c23d0` | I |
| `0x7000aca4e4` | resolves player by name via `f_70006b4200` and `f_700181a6bc` | C |
| `0x7000aca5dc` | checks `+0x200`, calls `f_70016c3f08` and `f_7000ac9da0` | I |
| `0x7000aca7a4` | player lookup through `f_70006b4200`, `f_7001844768`, `f_700181b000` | C |
| `0x7000aca90c` | forwards (this`+0x760`, `x2+0xa00`) to `f_700181a7e8` for the roster edit-player sound path | I |
| `0x7000aca930` | main editor action: `f_7000692524` gate, then `f_7000aca7a4` and `f_70016c3990` under the "`YYIUD`" tag | C |
| `0x7000acad8c` | closes the popup (`f_7000aa8358`) and applies the "`MUSIC`" option through `f_7000acd6c4` | C |
| `0x7000acb264` | tests object at `+0xa00` then calls `f_70018440ec` | I |
| `0x7000acb2b8` | tests object at `+0xa00` then calls `f_70018443fc` | I |
| `0x7000acb30c` | runs `f_700069d5bc` then `f_7000acb430` with args | I |
| `0x7000acb430` | fills three 8-byte fields at `+0x64`, `+0x6c`, `+0x74` | I |
| `0x7000acbd5c` | state handler: `f_7000699b8c`, `f_700069d644`, `f_700069b2b4` | I |
| `0x7000acc098` | runs `f_700069b2b4`, `f_700069b2c8` then `f_7000abf93c` | I |
| `0x7000acc1bc` | slot `+0x1fc`==2: fills `+0x64`, `+0x6c`, `+0x74` | I |
| `0x7000acc460` | slot `+0x1fc`==3: fills `+0x64`, `+0x6c`, `+0x74` | I |
| `0x7000acc608` | slot `+0x1fc`==4: tail `f_70016c3990` | I |
| `0x7000acc6e0` | slot `+0x1fc`==5: checks `+0x120` pointer | I |
| `0x7000acc850` | slot `+0x1fc`==6 via `f_7000ac8a80` | I |
| `0x7000acc98c` | slot `+0x1fc`==7: stores `+0x64`, `+0x6c`, `+0x74` | I |
| `0x7000accaf4` | slot `+0x1fc`==8 via `f_7000ac8a80` | I |
| `0x7000accc24` | slot `+0x1fc`==9: checks `+0x120` pointer | I |
| `0x7000accd94` | slot `+0x1fc`==10 via `f_7000ac8a80` | I |
| `0x7000acced0` | slot `+0x1fc`==9 alternate path via `f_7000ac8a80` | I |
| `0x7000acd000` | slot `+0x1fc`==11: checks `+0x120`, longer body | I |
| `0x7000acd208` | slot `+0x1fc`==12 via `f_7000ac8a80` | I |
| `0x7000acd35c` | slot `+0x1fc`==13, tail `f_70016c3990` | I |
| `0x7000acd430` | slot `+0x1fc`==4, tail `f_70016c3990` | I |
| `0x7000acd508` | forwards to `f_7000acb430` with `f_700069d5bc` state | I |
| `0x7000acd6c4` | popup handler: `f_7000699b8c`, `f_700069abb4`, `f_70016c3f08` | I |
| `0x7000acdc54` | slot `+0x1fc`==`0x1c`: checks `+0x120` then `f_70016c23d0` | I |
| `0x7000acdd0c` | slot `+0x1fc`==`0x1d`: checks `+0x120` then `f_70016c23d0` | I |
| `0x7000acddc8` | calls `f_7000ac9da0` with `x4`=0, `x5`=1 | I |
| `0x7000acdf74` | compares asset handles via `f_70017c6390` and `f_70017c617c` | I |
| `0x7000ace020` | returns this`+0x605`, the "`CreatePlayer`" text slot | C |
| `0x7000ace02c` | writes the `+0xdd0` object and its `+0x718` table into the `0x18`-byte result at `x8` | I |
| `0x7000ace050` | free thunk (deleting destructor) on a 3-slot helper table | C |
| `0x7000ace054` | thunk: vtable dispatch with `x2` as the slot index, this rebased by `+0x10` | I |
| `0x7000ace070` | free thunk for the string element table | C |
| `0x7000ace074` | string assign: bounds check at `+0x18` then strlen/memmove into the buffer | C |
| `0x7000ace2bc` | string append: `f_70008dc780` then memmove of the tail | C |
| `0x7000ace41c` | getter: `+0x18` of the string element | I |
| `0x7000ace424` | constant accessor returning 2 | I |
| `0x7000ace42c` | slot 1: passes this to `f_7001541118` | I |
| `0x7000ace450` | thunk on this`+0x8` with the `+0x18` tag selecting `x4` | I |
| `0x7000ace46c` | `0x20`-byte node from `f_7001541064`: vptr from `+0x5e8`, copies the `+0x8` value and `+0x10` pair | I |
| `0x7000ace4b0` | equality predicate: `+0x8` pointer plus the 128-bit `+0x10` pair | I |
| `0x7000ace4f0` | free thunk for the next element table | C |
| `0x7000ace4f4` | slot 2: `0x18`-byte element range check, tail-call `f_700089b3c0` | I |
| `0x7000ace580` | slot 3: tail-dispatches through the element once its `+0xc0` is set | I |
| `0x7000ace5d0` | getter: element pointer at `+0x18` | I |
| `0x7000ace5d8` | constant accessor returning 1 | I |
| `0x7000ace5e0` | slot 1 of a 3-slot table: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ace604` | thunk rebasing this by `+0x10` before the `x4` virtual call | I |
| `0x7000ace620` | free thunk: no work besides the tail-call to free | C |
| `0x7000ace624` | slot 2: range check, then passes `0x20` and the peer's `+0xc0` to `f_700089ae80` | I |
| `0x7000ace68c` | slot 3: 16-byte-stride index into `+0x10`, entry plus `+0xde8` passed to `f_700089b160` | I |
| `0x7000ace6dc` | getter for the element's `+0x18` field | I |
| `0x7000ace6e4` | constant accessor returning 3 | I |
| `0x7000ace6ec` | slot 1 of a 4-slot table: pure tail-call to `f_70008b8530` | I |
| `0x7000ace6f0` | thunk dispatching into `x1` through the vtable from this`+0x8` | I |
| `0x7000ace70c` | equality predicate over the `+0x8` pointer and `+0x10` pair | I |
| `0x7000ace74c` | free thunk whose sibling slot allocates a map node with operator new | C |
| `0x7000ace750` | allocates a node via operator new after comparing `+0x18` with `x3` | I |
| `0x7000ace7e4` | slot 3: `+0xc0` guard then indirect dispatch, direct call `f_700089bee0` | I |
| `0x7000ace834` | getter: `+0x18` of the map node | I |
| `0x7000ace83c` | constant accessor returning 6 | I |
| `0x7000ace844` | free thunk on a 3-slot table | C |
| `0x7000ace848` | thunk that dispatches through `x7` with this rebased by `+0x10` | I |
| `0x7000ace864` | recursively frees tree nodes at `+0x0` and `+0x8` | I |
| `0x7000ace8a4` | `OnlineQueryView` warning box: stores the two pointer fields and raises "`^^^^^ Warning box: %s.`" | C |
| `0x7000ace97c` | thunk at this-8 into the warning-box constructor `f_7000ace8a4` | I |
| `0x7000ace984` | warning-box destructor: calls `f_7000ace8a4` then frees | C |
| `0x7000ace9a8` | warning-box destructor at this-8: `f_7000ace8a4` then free | C |
| `0x7000ace9d0` | slot 22: guards the `+0xa0` entry list, then updates it through `f_70009b8ffc`/`f_70009b90c8` | I |
| `0x7000aceb94` | request dispatcher: allocates handlers for "`ol_ChallengeStatus`", "`dd_MySquad`", "... | C |
| `0x7000ad0518` | slot 21 update: TLS init, `f_7000abc81c`, `f_7000abb464` | I |
| `0x7000ad06a4` | logs "`StartDisconnectWarningBox!! %s(%s)`" and raises the warning box with `f_7001539c80` | C |
| `0x7000ad0748` | tears the warning box down: clears `+0x98`/`+0x99` and the `+0xf5a` flag, then calls `f_70009b8d18` | C |
| `0x7000ad07e0` | clears every notification widget ("`IconBar_ClearAll`", "`ChallengeRecieved_ClearAll`", "... | C |
| `0x7000ad0f60` | slot 23: checks the `+0x18c` state of the object at `+0xa98` and forwards to `f_7000baeec0` | I |
| `0x7000ad0fdc` | `CoOpLobby` handler: `f_7000df0e34` then `f_7000b72910` | C |
| `0x7000ad114c` | thunk at this-8 into `f_7000ad0fdc` | I |
| `0x7000ad1154` | sets host and peer ready state from arguments | C |
| `0x7000ad1364` | maps the block reason against "`parentalblock`", "`chatdisabled`" and "`needpremium`" | C |
| `0x7000ad1440` | handles the `chat` action list ("`plus`", "`plusplus`") and reports "`action. %d != %d`" mismatches | C |
| `0x7000ad1990` | slot 27: walks the `+0x240` list against the `+0x238` hash and feeds `f_70009a6df0` | C |
| `0x7000ad1c40` | slot 28: compares the `chat` names with strcasecmp and routes to `f_70009a6df0`/`f_70009a7030` | C |
| `0x7000ad1d24` | constant accessor returning 1 (slot 30) | I |
| `0x7000ad1d2c` | slot 31: when `+0x260` and `+0x268` are set, refreshes the cached string via `f_7001536304` | I |
| `0x7000ad1f54` | setter: writes 1 to the byte at `+0x270` | I |
| `0x7000ad1f60` | slot 38: returns 0 unconditionally | I |
| `0x7000ad1f68` | slot 29: queries `f_700088e520` then calls vtable entry `+0x60` (2 virtual calls) | I |
| `0x7000ad21b4` | parses argument with atoi, memmove, calls `f_70009c2b80` | I |
| `0x7000ad2600` | returns 0, empty virtual stub | H |
| `0x7000ad2608` | calls `f_7000b00e90` then frees this | I |
| `0x7000ad262c` | returns this`+0xd1c`, the "`ol_ChallengeRequest`" node | C |
| `0x7000ad2638` | empty function, 5 lines: slot 6 override does nothing | I |
| `0x7000ad263c` | empty function, 5 lines: slot 7 override is a no-op | I |
| `0x7000ad2640` | slot 8: tail-call into the "ChallengeOptions" view builder `f_7000b012c0` | C |
| `0x7000ad2644` | stores the `+0xc60` object and `+0x718` table into the `0x18`-byte value at `x8` | I |
| `0x7000ad2670` | chat vector: memmove, calls `f_7000ad2c00` and `f_7000ad2d90` | I |
| `0x7000ad2c00` | grows string buffer with memmove and frees old | I |
| `0x7000ad2d90` | reallocates storage with memmove, freeing old buffer | I |
| `0x7000ad2f2c` | slot 1 of a 5-slot table: passes this to `f_7001541118` | I |
| `0x7000ad2f50` | thunk into `x1` through the vtable from this`+0x8` | I |
| `0x7000ad2f6c` | `0x20`-byte node from `f_7001541064` with vptr taken from `+0x9d0` | I |
| `0x7000ad2fb0` | equality predicate over `+0x8` and the `+0x10` pair | I |
| `0x7000ad2ff0` | reads the "`STATUS`" block ("`title`", "`status`") and pushes a "`StatusMessage`" through f_70009... | C |
| `0x7000ad336c` | checks state `+0x2c0`==4 and byte `+0x310` | I |
| `0x7000ad3498` | checks `f_7000931b78` at `+0x2b8`, clears `+0xc0` | I |
| `0x7000ad3564` | stores `+0x2b8` then calls `f_70009318a0` | I |
| `0x7000ad359c` | constructor stores vtable pointer from `+0xa68` at `[x19]` | I |
| `0x7000ad35cc` | CChallengeSystemState constructor thunk: tail-calls `f_70007e10f0` | C |
| `0x7000ad35d0` | calls `f_7000ad35cc` then frees this | I |
| `0x7000ad35f4` | slot 6: bare tail-call to `f_70007df4cc` | I |
| `0x7000ad35f8` | slot 7: bare tail-call to `f_70007df4d0` | I |
| `0x7000ad35fc` | returns this`+0x796`, the "`CChallengeSystemState`" node | C |
| `0x7000ad3608` | stores the `+0xd48` object and `+0x718` table into the result at `x8` | I |
| `0x7000ad362c` | free thunk on the challenge-state table | C |
| `0x7000ad3630` | slot 2: `0x18`-byte element range check then tail `f_700089b3c0` | I |
| `0x7000ad36bc` | slot 3: `+0xc0`-guarded indirect dispatch plus direct call `f_700089b6b0` | I |
| `0x7000ad370c` | getter: element pointer at `+0x18` | I |
| `0x7000ad3714` | constant accessor returning 1 | I |
| `0x7000ad371c` | slot 1 of a 3-slot table: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ad3740` | thunk: rebases this by `+0x10` and dispatches through `x4` | I |
| `0x7000ad375c` | atoi argument, operator new, `f_700091ce70`, `f_70009321b0` | I |
| `0x7000ad37fc` | atoi argument then `f_70009d5320` and `f_70009322c0` | I |
| `0x7000ad3854` | `CoOpLobby` query: `f_70008e16f0`, `f_7000b72740`, `f_7000b737a8` | C |
| `0x7000ad3904` | returns 0, empty stub | H |
| `0x7000ad390c` | checks lobby state `+0xc0`==4, calls `f_7000b72430` | C |
| `0x7000ad3968` | checks lobby state `+0xc0`==4, calls `f_7000b72430` | C |
| `0x7000ad39c4` | checks lobby state `+0xc0`==4, calls `f_7000b72430` | C |
| `0x7000ad3a20` | checks lobby state `+0xc0`==4, calls `f_7000b72430` | C |
| `0x7000ad3a7c` | `CoOpLobby` query via `f_7000b723bc` | C |
| `0x7000ad3ab8` | `CoOpLobby` query via `f_7000b72488` | C |
| `0x7000ad3aec` | calls `f_70009b7c94` then `f_70008f3b58`(0) | I |
| `0x7000ad3b14` | creates object via `f_7001824b74`(1), stores at `+0x1d0` | I |
| `0x7000ad3b40` | releases `+0x1d0` object via `f_700076cb60`, zeroes it | I |
| `0x7000ad3b6c` | calls `f_7000ad4af0` with table `+0xef0` and 2 | I |
| `0x7000ad3b90` | calls `f_7000ad4af0` with table `+0xf00` and 2 | I |
| `0x7000ad3bb4` | calls `f_700076cb20`(`0x1b`) and `f_700076caa0`(4) | I |
| `0x7000ad3cb8` | branches on state `+0x2c0` being 3 or 6 | I |
| `0x7000ad3d60` | trampoline into `f_7000ad3d70`, the team-rank row builder | C |
| `0x7000ad3d70` | writes the "`HOME_TEAM`"/"`TEAM_RANK`"/"`TEAM_RANK_INV`" row from `+0xd18` and `+0xd30`, then tail-ca... | C |
| `0x7000ad3e84` | thin trampoline: tail-calls `f_7000cd48f4`, nothing else | I |
| `0x7000ad3e88` | ol_RankedPlayNow slot 8: builds the ranked-play widgets via `f_7000df0dd4`/`f_7000df0aa0` and the rat... | C |
| `0x7000ad4118` | indexes array by `x1`, calls `f_700185c580` and `f_7001824b74` | I |
| `0x7000ad422c` | resolves the "`ol_RankedPlayNow`" object (`f_700088e520`) and stores it via `f_7000aac52c`/`f_70007de56c` | C |
| `0x7000ad42bc` | pitcher scroll: checks the `+0xc00` lobby pointer then runs "`ScrollPitcherUp`"/"`ScrollPitcherDown`" | C |
| `0x7000ad4428` | stores the pair at `+0xc8` and resolves the "`PlayerCard`" object for it | C |
| `0x7000ad44e8` | clamps two values to `0x99`, stores at `+0x170` | I |
| `0x7000ad4510` | memsets `0x1a0e` bytes at `+0x1c0` after `f_7000cd55dc` | I |
| `0x7000ad454c` | slot 6: zeroes `+0x1d0` then calls `f_7000ad45d0` and `f_70009a3ed0` depending on `x20` | I |
| `0x7000ad45d0` | formats `%d`%s and stores result at `+0x1cc` | C |
| `0x7000ad4a00` | slot 7: forwards into the `CoOpLobby` path via `f_7000b70760` and reads the `+0x418` flag | C |
| `0x7000ad4a88` | slot 12: asks for bucket 2 (`f_7001824b74`) and stores the answers at `+0x1c0` and `+0x1cc` | I |
| `0x7000ad4af0` | atoi argument, lobby lookups, calls `f_7000ad4dbc` | I |
| `0x7000ad4dbc` | calls `f_7000ad4118` then tails `f_7000cbf328` | I |
| `0x7000ad4ea0` | slot 0 of the ranked-play table: bare tail-call to `f_7000cbf328` | I |
| `0x7000ad4ea4` | calls `f_7000cbf328` then frees this | I |
| `0x7000ad4ec8` | returns this`+0x110`, the "`ol_RankedPlayNow`" data start | C |
| `0x7000ad4ed4` | stores the `+0xd18` object and `+0x718` table into the result at `x8` | I |
| `0x7000ad4ef8` | constant accessor returning 1 (slot 11) | I |
| `0x7000ad4f00` | free thunk for the ranked-play table | C |
| `0x7000ad4f04` | slot 2: range check then tail-call into `f_700089b3c0` | I |
| `0x7000ad4f90` | slot 3: `+0xc0` guard, indirect dispatch, direct call `f_700089b6b0` | I |
| `0x7000ad4fe0` | getter for the element's `+0x18` pointer | I |
| `0x7000ad4fe8` | constant accessor returning 1 | I |
| `0x7000ad4ff0` | slot 1 of a 3-slot table: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ad5014` | thunk into `x4` after rebasing this by `+0x10` | I |
| `0x7000ad5030` | free thunk on the last helper table of the batch | C |
| `0x7000ad5034` | slot 2: `0x20`-byte element path, peer's `+0xc0` passed to `f_700089ae80` | I |
| `0x7000ad509c` | slot 3: 16-byte-stride index plus the `+0xd28` value, entry passed to `f_700089b160` | I |
| `0x7000ad50ec` | returns the pointer stored at `+0x18` of the object at `x0`; trivial field accessor | I |
| `0x7000ad50f4` | returns the constant 3; virtual slot reporting a fixed kind id | I |
| `0x7000ad50fc` | forwards its arguments unchanged to `f_70008b8530`; tail-call thunk | I |
| `0x7000ad5100` | adjusts this from the `+0x8`/`+0x18` pair and tail-dispatches the vtable method held in `x1`; multiple-... | I |
| `0x7000ad511c` | equality test between two objects: compares the `+0x8` key and the qword pair at `+0x10`, returns 1 w... | I |
| `0x7000ad515c` | allocates `0x10`-byte node for list at `+0x2b8` | I |
| `0x7000ad51e0` | logs Focus `FAILED` message via `f_7000a8e3ec` | C |
| `0x7000ad521c` | resets state and reports `stats.bin` read problem | C |
| `0x7000ad5250` | constructor stores vtable `+0x3a8`, tails `f_7000badae0` | I |
| `0x7000ad5280` | destructor body of the `TeamSelect` screen object: tail-calls `f_7000badae0` | C |
| `0x7000ad5284` | calls `f_7000ad5280` then frees this | I |
| `0x7000ad52a8` | vtable slot 6 of the `TeamSelect` object: forwards to `f_7000badb18` | I |
| `0x7000ad52ac` | vtable slot 7 body: a bare tail call to `f_7000baddfc` | I |
| `0x7000ad52b0` | returns `x0 + 0x677`, the address of the "`TeamSelect`" screen-name literal | C |
| `0x7000ad52bc` | fills a 3-qword return buffer: string data from `+0x718+0x10` plus the pointer at `+0xb10` | I |
| `0x7000ad52e0` | returns the byte at `+0x29e2` of `x0`; flag accessor of the `TeamSelect` screen | I |
| `0x7000ad52ec` | virtual deleting destructor: tail-calls free (`f_70005b19d0`) on `x0` | C |
| `0x7000ad52f0` | map slot 2: bounds-checks `+0x18` against `x3`, then tail-calls `f_700089b3c0` with the `0x18`-byte store... | I |
| `0x7000ad537c` | map slot 3: null, `+0x18` bound and `+0xc0` guards, then an indirect dispatch through `x1` | I |
| `0x7000ad53cc` | field accessor returning the qword at `+0x18` | I |
| `0x7000ad53d4` | returns constant 1; the slot-5 kind tag of vtable `0x70021a5428` | I |
| `0x7000ad53dc` | destructor pair: releases the container via `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ad5400` | thunk: derives this from the `+0x10`/`+0x20` tag pair and tail-dispatches the method held in `x4` | I |
| `0x7000ad541c` | constructor stores vtable `+0x490`, tails `f_70007e10f0` | I |
| `0x7000ad544c` | destructor body of the `PlayNowPassThrough` screen object: tail-calls `f_70007e10f0` | C |
| `0x7000ad5450` | calls `f_7000ad544c` then frees this | I |
| `0x7000ad5474` | empty function, 5 lines / 4 bytes: prologue and return only, an unused slot-6 override | I |
| `0x7000ad5478` | empty override in slot 7: 4-byte body with no operations (unused virtual hook) | I |
| `0x7000ad547c` | returns `x0 + 0x23e`, the address of the "`PlayNowPassThrough`" name literal | C |
| `0x7000ad5488` | string return buffer filled from `+0x718+0x10` and `+0xd00`; holds one unreachable trap site | I |
| `0x7000ad54b0` | forwarder to `f_7000ad54c0`, the routine that sets up the `ROOM_TEXTURE_SLOT` widget | I |
| `0x7000ad54c0` | builds a `0x20`-byte "`ROOM_TEXTURE_SLOT`" UI element at `+0x3c8` from the `+0xfb0`/`+0xfd8`..`+0xff0` fiel... | C |
| `0x7000ad55a0` | constructor stores two vtable pointers at `+0x678` | I |
| `0x7000ad55d8` | destructor body of the ol_GameRoom screen object: tail-calls `f_7000ad5f40` | C |
| `0x7000ad55dc` | subtracts `0x98` from this and tail-calls `f_7000ad55d8`; base-subobject destructor thunk | I |
| `0x7000ad55e4` | calls `f_7000ad55d8` then frees this | I |
| `0x7000ad5608` | destructor for this`-0x98`, frees the object | I |
| `0x7000ad5630` | copies the 4-byte id at `x1` into a stack temp and looks the entry up in the table at `+0xfa8` | I |
| `0x7000ad56d4` | returns `x0 + 0xdc5`, the address of the "`ol_GameRoom`" class-name string | C |
| `0x7000ad56e0` | slot-10 string return: pointer from `+0xfb0` plus the `+0x718+0x10` data pointer | I |
| `0x7000ad5704` | deleting destructor slot that tail-calls free (`f_70005b19d0`) | C |
| `0x7000ad5708` | map slot 2 again: `+0x18` bound check then `f_700089b3c0` with the `0x18`-stride element | I |
| `0x7000ad5794` | map slot 3: guards `x1`, the `+0x18` bound and `+0xc0`, then dispatches through `x1` | I |
| `0x7000ad57e4` | returns the qword at `+0x18` (getter of the second map-object vtable) | I |
| `0x7000ad57ec` | returns constant 1 from vtable slot 5 | I |
| `0x7000ad57f4` | releases the container (`f_700088feb8`) then tail-calls `f_70008b8530`; slot-1 destructor pair | I |
| `0x7000ad5818` | this-adjusting thunk using `+0x10`/`+0x20` and the method pointer in `x4` | I |
| `0x7000ad5834` | deleting destructor of a basic_string-holding node: tail-calls free | C |
| `0x7000ad5838` | string-node clone: strlen measures, `f_700154104c`/`f_70004c8040` size the storage, memmove copies, t... | C |
| `0x7000ad5a80` | second clone variant: `f_70008dc780` first, then the strlen/memmove copy of the stored payload | C |
| `0x7000ad5be0` | returns the qword at `+0x18`; the third map vtable's field getter | I |
| `0x7000ad5be8` | returns the constant 2; slot-5 tag of vtable `0x70021a5778` | I |
| `0x7000ad5bf0` | saves this in a stack slot then calls `f_7001541118`; slot-1 cleanup of vtable `0x70021a57b8` | I |
| `0x7000ad5c14` | this-adjusting thunk: base from the `+0x8`/`+0x18` pair, dispatch through `x4` | I |
| `0x7000ad5c30` | allocates a `0x20`-byte tree node (`f_7001541064`), installs the `+0x7a8+0x10` vtable and copies the +0... | I |
| `0x7000ad5c74` | equality predicate for the tree node: `+0x8` key plus the qword pair at `+0x10`, 1 on match | I |
| `0x7000ad5cb4` | deleting destructor: tail-calls free; its vtable's slot 2 allocates tree nodes | C |
| `0x7000ad5cb8` | allocates a node via operator new after comparing `+0x18` with `x3` | I |
| `0x7000ad5d4c` | slot 3 lookup: `x1`, `+0x18` bound and `+0xc0` checked, then indirect dispatch through `x1` | I |
| `0x7000ad5d9c` | returns the `+0x18` qword; getter in slot 4 of vtable `0x70021a57f0` | I |
| `0x7000ad5da4` | returns the constant 6 (this node's kind tag) | I |
| `0x7000ad5dac` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000ad5db0` | thunk: `+0x10`/`+0x20` based this adjustment with the method pointer in `x7` | I |
| `0x7000ad5dcc` | tail-calls free on `x0`; the slot-1 destructor of vtable `0x70021a5858` | C |
| `0x7000ad5dd0` | slot-2 insert: allocates a `0x20`-byte entry keyed by the `+0xc0` pointer and tails `f_700089ae80` | I |
| `0x7000ad5e38` | slot 3: indexes the table at `+0x10` by `x3` x `0x10` and calls `f_700089b160` with the `+0xc0` pointer | I |
| `0x7000ad5e88` | returns `LD64[x0 + 0x18]`; the `0x70021a5858` vtable's field getter | I |
| `0x7000ad5e90` | returns constant 3 from slot 5 | I |
| `0x7000ad5e98` | bare tail call to `f_70008b8530`; slot 1 of the `0x70021a5898` vtable | I |
| `0x7000ad5e9c` | thunk resolving this from the `+0x8`/`+0x18` pair and dispatching the method in `x1` | I |
| `0x7000ad5eb8` | 1/0 equality operator on the `+0x8` key and the `+0x10` pair of two nodes | I |
| `0x7000ad5ef8` | initialises subobject at `+0x98` with vtable `+0x8b8` | I |
| `0x7000ad5f40` | destroys subobject at `+0x98`, tails `f_7000ad6c14` | I |
| `0x7000ad5f68` | adjusts this down by `0x98` and tail-calls `f_7000ad5f40` | I |
| `0x7000ad5f70` | unreachable trap stub, 1 `rt_udf` site, 5 lines; slot 1 of vtable `0x70021a58c8` | I |
| `0x7000ad5f74` | unreachable trap stub, 1 `rt_udf` site; 5-line body with no operations and no vtable | I |
| `0x7000ad5f78` | slot-6 handler: on "`CHATROOM ACTIVATED`" logs message 0xd and copies the `+0x1a8` id into `+0xd8` | C |
| `0x7000ad5fbc` | slot-7 handler: deactivates the `+0x98` chatroom then logs "`CHATROOM DEACTIVATED`" as message 0xd | C |
| `0x7000ad5fe0` | builds the "`CHATROOM_DATA`" request: `channel` and `name` fields plus "`game_options`" and "... | C |
| `0x7000ad6144` | allocates `0x18`-byte string node, memmove, `f_7000ad6870` | I |
| `0x7000ad6368` | requests the "`lobby_channel_players`" `page` for the channel id at `+0xd8` with `page`/`per_page`/... | C |
| `0x7000ad6448` | runs the "`lobby_channel_player.list`" response handler, logging "`ProcessLists GetChannelPlayers!`" | C |
| `0x7000ad65a4` | reads "`CURRENT_PLAYER`" and copies the result into a CMLBPlayer with `f_7000ad8074` | C |
| `0x7000ad6668` | atoi argument, calls `f_70008bbb90`..`f_70008bbd00` | I |
| `0x7000ad67a8` | destructor body: installs the vtable at `+0xd60+0x10`, releases the `+0x10` pointer and zeroes it | I |
| `0x7000ad67e4` | slot-1 cleanup: same `+0xd60` vtable store and `+0x10` release, finished with `f_7001541118` | I |
| `0x7000ad682c` | passes the pointer at `+0x10` through `f_70007df6f8` into the JSON setter `f_70007dc2bc` | I |
| `0x7000ad686c` | unreachable trap stub, 1 `rt_udf` site, 5 lines, no vtable | I |
| `0x7000ad6870` | compares node strings with memcmp at `+0x8` | I |
| `0x7000ad6980` | searches tree with memcmp, calls `f_7000ad6b04` | I |
| `0x7000ad6b04` | allocates and copies a basic_string node at `+0x8` | C |
| `0x7000ad6be4` | constructor stores vtable at `+0x990+0x10` | I |
| `0x7000ad6c14` | destructor body shared by three callers: tail-calls `f_70007e10f0` | I |
| `0x7000ad6c18` | unreachable trap stub in slot 1 (1 `rt_udf` site), 5 lines | I |
| `0x7000ad6c1c` | fires the activation callback then logs "`PlayerList ACTIVATED`" as message 0xd | C |
| `0x7000ad6c3c` | fires the deactivation callback then logs "`PlayerList DEACTIVATED`" as message 0xd | C |
| `0x7000ad6c5c` | resolves "`current_player`", validates the id with `f_7000ad8074`, then runs `f_70009d5320` and f_700... | C |
| `0x7000ad6d48` | boolean test that the "`current_player`" entry exists; on failure calls the copyFromResult warnin... | C |
| `0x7000ad6d98` | shows the challenge options in the icon bar for the "`current_player`" id in the `+0x18` stack slot | C |
| `0x7000ad6e98` | second `IconBar_ShowChallengeOptions` variant (71 lines) with the same `+0x18` id slot and a shorte... | C |
| `0x7000ad6f98` | longest challenge-options variant (104 lines): id from the `-0x8` stack slot, then the icon-bar update | C |
| `0x7000ad711c` | resolves "`current_player`" and passes the `-0x8` stack slot as the player id to the two trailing h... | C |
| `0x7000ad7224` | 66-line challenge-options variant using the `+0x18` player-id slot | C |
| `0x7000ad730c` | 76-line challenge-options variant with the id in the `-0x8` slot and both `x22` and `x21` saved | C |
| `0x7000ad741c` | 50-line "`current_player`" helper that ends in `f_70015246ac`/`f_70015277b0` and returns 0 | C |
| `0x7000ad74c8` | returns 0, empty stub | H |
| `0x7000ad74d0` | writes the player/buddy/account id fields and logs "`FAILED TO SET CURRENT PLAYER ID`" when the l... | C |
| `0x7000ad7588` | current_player helper that finishes in the invite routines `f_70009b69f8` / `f_700153b110` | C |
| `0x7000ad7670` | rebuilds current-player list with memmove and `f_7000ad806c` | I |
| `0x7000ad7c18` | clears `+0x80`..`+0xbc`, calls `f_7000ad87e8` | I |
| `0x7000ad7cac` | stores vtable `+0x8a8`, destroys subobject if `+0x98` flag | I |
| `0x7000ad7d30` | deleting-destructor variant: runs the base destructor `f_7000ad7cac`, then destroys the `+0x18` subob... | I |
| `0x7000ad7d5c` | maps a decoded value to a CMLBPlayer skill id; the out-of-range path logs the invalid-skill warning | C |
| `0x7000ad7ebc` | setter: stores `x1` into the 32-bit field at `+0x60` of the object at `x0` | I |
| `0x7000ad7ec4` | setter for the 32-bit field at `+0x64` | I |
| `0x7000ad7ecc` | maps a decoded value (minus 3) to the player state enum and zeroes `+0x64`; unknown values hit the... | C |
| `0x7000ad8064` | setter for the 32-bit field at `+0xb8` | I |
| `0x7000ad806c` | returns this`+0x64` | I |
| `0x7000ad8074` | copyFromResult for a CMLBPlayer: copies `username`, `platform`, `platform_id`, `player_id` and... | C |
| `0x7000ad85c0` | snprintf's a player record (`acct_id`, `username`, `platform`, `platform_id`, `skill`, `presence`... | C |
| `0x7000ad87e8` | initialises fields `+0x8`..`+0x5c`, stores vtable at `[x0]` | I |
| `0x7000ad8830` | stores vtable `+0xb20`, releases when flag `+0x48` set | I |
| `0x7000ad88d4` | deleting destructor: runs `f_7000ad8830` then destroys the `+0x18` subobject | I |
| `0x7000ad8900` | compares name with strcasecmp against `+0x1a0` | I |
| `0x7000ad8988` | hands the subobjects at `+0x18` and `+0x30` to `f_700153ac00` | I |
| `0x7000ad8998` | initialises `+0x10`..`+0x28`, stores vtable `+0xa48` | I |
| `0x7000ad89c4` | stores vtable `+0xa8+0x10`, clears `+0x8` and `+0x18` | I |
| `0x7000ad8a38` | calls `f_7000ad89c4` then frees this | I |
| `0x7000ad8a5c` | builds chat text elements from `CHATTEXT` and `CHATOOB` ids | C |
| `0x7000ad8b78` | builds a chat line with the "`^c%d^%s^c%d^:`" colour prefix (strlen, memmove) and sends it via f_... | C |
| `0x7000ad8e4c` | virtual dispatch at vtable`+0x8` when `+0x8` non-null | I |
| `0x7000ad8eb0` | clears `+0x24`, calls `f_70009b69f8` and `f_7000a8e694` | I |
| `0x7000ad8f4c` | tests `f_70009b69f8` then `f_70009a7030`, returns bool | I |
| `0x7000ad8f6c` | rejects a too-fast chat send by posting the `SYSTEM` line "... | C |
| `0x7000ad9070` | chat poster: formats the "`^c%d^%s^c%d^:`" prefix and hands the line to `f_7000a919b0` | C |
| `0x7000ad91a4` | adds the "`lobby_channel_id`" from `+0x1a8` and a "`ping`" field to the request; returns 0 | C |
| `0x7000ad91f4` | clears `+0x1a8` when `x3` is non-zero | I |
| `0x7000ad9214` | increments counter `+0x24`, resets byte `+0x20` at `0x140` | I |
| `0x7000ad9234` | tails `f_7000a920d0` on member `+0x10` | I |
| `0x7000ad923c` | saves this in a stack slot and calls `f_7001541118`; slot-1 cleanup of vtable `0x70021a5a78` | I |
| `0x7000ad9260` | thunk over the `+0x8`/`+0x18` tag pair dispatching the method in `x4` | I |
| `0x7000ad927c` | allocates a `0x20`-byte node and installs the `+0xa68+0x10` vtable, copying the `+0x8` key | I |
| `0x7000ad92c0` | node equality: the `+0x8` key and `+0x10` pair compared, 1 when identical | I |
| `0x7000ad9300` | stores vtable `+0xe90+0x10`, initialises list at `+0x50` | I |
| `0x7000ad9340` | stores vtable, releases list at `+0x50` via `f_7000b8e7c0` | I |
| `0x7000ad93f0` | walks list `+0x50` matching `+0x958` member | I |
| `0x7000ad9484` | calls `f_7000ad9340` then `f_7001541118` | I |
| `0x7000ad94b0` | stores `x1` at `+0x58`, compares with list `+0x50` | I |
| `0x7000ad9550` | queues chat message: strlen, allocation, `f_7000ad96a0` | I |
| `0x7000ad96a0` | inserts chat line with memmove and `f_7000b8e970` | I |
| `0x7000ad9970` | stores vtable `+0xe98+0x10`, checks flag `+0x20` | I |
| `0x7000ad99ec` | stores vtable `+0xe98`, releases via `f_7001541118` | I |
| `0x7000ad9a74` | builds the "`PLAYER_PROFILE_VIEW`" request from `player_id` and `player_profile.username`; two tr... | C |
| `0x7000ad9b50` | forwarder to `f_7000ad9b60`, the `PLAYER_TEXTURE` widget setup | I |
| `0x7000ad9b60` | gamer-card widgets: "`PLAYER_TEXTURE`", "`PSN_AVATAR`", "`RANK_TEXTURE`" and "`LAST_LOGIN`" from... | C |
| `0x7000ad9c14` | constructor stores vtable `+0xaf8`, clears `+0x98` | I |
| `0x7000ad9c48` | destructor body of the ol_GamerCard screen object: tail-calls `f_70007e10f0` | C |
| `0x7000ad9c4c` | calls `f_7000ad9c48` then frees this | I |
| `0x7000ad9c70` | clears the `+0x98` flag and tail-calls the deactivate routine `f_70007df4d0` | I |
| `0x7000ad9c78` | activation slot: stores the callback result in `+0x98` only while that field is still zero | I |
| `0x7000ad9cb8` | renders the gamer card: reads `player_profile.last_login`, team_id and skill_level_name and compo... | C |
| `0x7000ad9f94` | picks the rank artwork (`OnlineRank-Rookie` through `OnlineRank-Legend`) and applies it via f_700... | C |
| `0x7000ada138` | returns `x0 + 0x9c6`, the address of the "`ol_GamerCard`" class-name string | C |
| `0x7000ada144` | string return buffer: data pointer taken from the `+0xc70` object via `+0x718+0x10` | I |
| `0x7000ada168` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000ada16c` | string-node clone: strlen to measure, `f_700154104c`/`f_70004c8040` to size, memmove to copy | C |
| `0x7000ada3b4` | second clone variant of that string node: `f_70008dc780` first, then the measure/copy path | C |
| `0x7000ada514` | returns the qword at `+0x18` (the string node's pointer field) | I |
| `0x7000ada51c` | returns the constant 2 (this node's kind tag) | I |
| `0x7000ada524` | saves this on the stack then calls `f_7001541118`; slot-1 cleanup | I |
| `0x7000ada548` | thunk: resolves this from the `+0x8`/`+0x18` pair and jumps through the method pointer in `x4` | I |
| `0x7000ada564` | allocates a `0x20`-byte node, installs the `+0xba0` vtable (`+0x10`) and copies the `+0x8` key | I |
| `0x7000ada5a8` | node equality predicate: `+0x8` key and `+0x10` pair, returns 1 on a match | I |
| `0x7000ada5e8` | copies the session id from `+0x98` to `+0x8` and posts the "`ActionToUse`" command through `f_70009b6a1c` | C |
| `0x7000ada768` | snprintf's the UCC `value` at `+0x4` into a `0x10`-byte buffer and stores a "`UccIdListing`" record a... | C |
| `0x7000ada7f8` | handles a "`GameBootInvite`": checks the session, then sends the "`Target`" invite via `f_7000a3bfd8` | C |
| `0x7000ada8d0` | constructor stores vtable `+0xc20`, clears `+0x98` and `+0xa8` | I |
| `0x7000ada908` | stores vtable `+0x90+0x10`, releases `+0x98` | I |
| `0x7000ada960` | calls `f_7000ada908` then frees this | I |
| `0x7000ada984` | activation hook in slot 6: a bare tail call to `f_70007df4cc` | I |
| `0x7000ada988` | deactivation hook in slot 7: a bare tail call to `f_70007df4d0` | I |
| `0x7000ada98c` | returns `x0 + 0xf66`, the address of the "`ol_HandleSystemMessage`" class-name string | C |
| `0x7000ada998` | string return buffer reading the pointer at `+0x98` of the message object | I |
| `0x7000ada9bc` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000ada9c0` | map slot 2: `+0x18` bound check then `f_700089b3c0` with the `0x18`-byte element | I |
| `0x7000adaa4c` | map slot 3: three guards (`x1`, `+0x18` bound, `+0xc0`) before the indirect dispatch | I |
| `0x7000adaa9c` | returns `LD64[x0 + 0x18]`; field getter in slot 4 | I |
| `0x7000adaaa4` | returns the constant 1 from slot 5 | I |
| `0x7000adaaac` | releases the container (`f_700088feb8`) then tail-calls `f_70008b8530` | I |
| `0x7000adaad0` | thunk over the `+0x10`/`+0x20` tag pair dispatching through `x4`; one unreachable trap site | I |
| `0x7000adaaf0` | parses the "`MARKET_DATA`" item list: sets "`has_newly_completed_orders`" and the... | C |
| `0x7000adadfc` | fills "`ITEM_ORDERS_DATA`": `items_to_sell`/`SELL_ORDERS_DATA` and `items_to_buy`/... | C |
| `0x7000adaed8` | copies one market order (`listing_id`, `is_instant`, `is_sell`, `quantity`, `price`) into the fie... | C |
| `0x7000adafac` | constructor stores vtable `+0xf18`, tails `f_7000add390` | I |
| `0x7000adafdc` | destructor body of the ol_MarketplaceTutorial screen object: tail-calls `f_7000add390` | C |
| `0x7000adafe0` | calls `f_7000adafdc` then frees this | I |
| `0x7000adb004` | slot 6 of the tutorial vtable: a bare tail call to `f_7000add488` | I |
| `0x7000adb008` | slot 7: bare tail call to `f_7000add544` | I |
| `0x7000adb00c` | returns `x0 + 0xf3c`, the address of the "`ol_MarketplaceTutorial`" class-name string | C |
| `0x7000adb018` | string return buffer reading the pointer at `+0x888` of the tutorial object | I |
| `0x7000adb03c` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000adb040` | string-node clone: strlen, then `f_700154104c`/`f_70004c8040` sizing and a memmove copy | C |
| `0x7000adb288` | clone variant: `f_70008dc780` first, then the measure/copy of the stored string payload | C |
| `0x7000adb3e8` | returns the qword at `+0x18` (the node's data pointer) | I |
| `0x7000adb3f0` | returns the constant 2 from slot 5 | I |
| `0x7000adb3f8` | saves this on the stack and calls `f_7001541118`; slot-1 cleanup | I |
| `0x7000adb41c` | thunk: `+0x8`/`+0x18` based this adjustment, jumps to the method in `x4` | I |
| `0x7000adb438` | allocates a `0x20`-byte node, installs the `+0xfc0` vtable (`+0x10`) and copies the `+0x8` key | I |
| `0x7000adb47c` | node equality: the `+0x8` key plus the `+0x10` pair, returning 1 when equal | I |
| `0x7000adb4bc` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000adb4c0` | map slot 2: bounds-checks `+0x18` and tail-calls `f_700089b3c0` with the stored element | I |
| `0x7000adb54c` | map slot 3: `x1`, the `+0x18` bound and `+0xc0` guarded, then an indirect call through `x1` | I |
| `0x7000adb59c` | returns `LD64[x0 + 0x18]`; the field getter of vtable `0x70021a6008` | I |
| `0x7000adb5a4` | returns the constant 1; slot-5 kind tag | I |
| `0x7000adb5ac` | releases via `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000adb5d0` | thunk: derives this from `+0x10`/`+0x20` and dispatches the method in `x4` | I |
| `0x7000adb5ec` | deleting destructor that tail-calls free; its vtable's slot 2 allocates tree nodes | C |
| `0x7000adb5f0` | allocates a node via operator new after comparing `+0x18` with `x3` | I |
| `0x7000adb684` | slot-3 lookup with the `x1`/`+0x18`/`+0xc0` guards and an indirect dispatch through `x1` | I |
| `0x7000adb6d4` | returns `LD64[x0 + 0x18]`; getter in slot 4 of vtable `0x70021a6070` | I |
| `0x7000adb6dc` | returns the constant 6 from slot 5 | I |
| `0x7000adb6e4` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000adb6e8` | thunk over `+0x10`/`+0x20` dispatching the method in `x7`; three trap sites in the body | I |
| `0x7000adb710` | forwarder to `f_7000adb720`, the `AUGMENT_TIMER` widget setup | I |
| `0x7000adb720` | sets up the "`AUGMENT_TIMER`"/"`ORDER_PAYOUT`" widgets at `+0x4c8` from the `+0x7f0` timer object; th... | C |
| `0x7000adb840` | builds the "`MARKET_FILTER`" search request (`page`, `item_ref_id`, `search_text`, `main_filter`,... | C |
| `0x7000adbe8c` | second `ITEM_ORDERS_DATA` filler: writes `items_to_sell` and `items_to_buy` from the `listing_id`... | C |
| `0x7000adbf68` | order-copy variant that also writes `is_quacktion` beside `listing_id`, `is_instant`, `is_sell`,... | C |
| `0x7000adc050` | copies the parsed response into the "`MY_ORDERS_DATA`" node; returns 0 | C |
| `0x7000adc090` | stores the `page` number from `+0x9c` and writes the "`COMPLETED_ORDERS_DATA`" node | C |
| `0x7000adc0f0` | writes the `item_id` from `+0xb8` and the `+0xa0` listing id into the request | C |
| `0x7000adc140` | walks the "`MARKET_DATA`" `items` array into `item` records, reporting "... | C |
| `0x7000adc370` | reads "`items.total_pages`" with atoi into the `+0x98` page count of the market view | C |
| `0x7000adc438` | reads "`orders.total_pages`" with atoi into the `+0x9c` page count of the completed-orders view | C |
| `0x7000adc500` | applies the "`SEARCH_FILTER`" node: sets the text at `+0x8` and copies it via `f_70018a38a0`/`f_70007d`... | C |
| `0x7000adc55c` | marks the "`SEARCH_FILTER`" engaged: sets `+0x98` to 1, clears `+0xf0` and writes `+0x1b0` | C |
| `0x7000adc5c8` | dispatches the marketplace action string (`SELLINSTANT`, `BUYINSTANT`, `GETPRICE`, `SETPRICE`,... | C |
| `0x7000adc794` | opens the "`Enter Price`" text input and parses the entered value (base 0xa) when accepted | C |
| `0x7000adc810` | computes the sale payout from "`marketplace.sales_tax`" for the entered price on `ITEM_ORDERS_DATA` | C |
| `0x7000adc924` | handles the "`Search`" text box: reads the input, runs atoi/strlen on it and forwards to `f_700153`... | C |
| `0x7000adca8c` | tests string at `+0xf0`/`+0xf8` for emptiness | I |
| `0x7000adcaac` | returns 1 and clears byte `+0x108` when set | I |
| `0x7000adcac8` | resolves `MARKET_DATA_ITEM` and copies `ref_id`/`type_id` into the item selection with `f_7000a64520` | C |
| `0x7000adcb44` | instantiates the "`MarketplaceFilter`" UI with a 17-value argument block on the stack, then calls... | C |
| `0x7000adcb9c` | builds the "`Market Options`" menu (`Buy/Sell Options`, `My Active Orders`, `Completed Orders`,... | C |
| `0x7000adcc6c` | builds a sell-order dialog from `BUY_ORDERS_DATA` (`item`, `price`) after copying the "... | C |
| `0x7000adcf68` | builds the "`Create Buy Order`" dialog: `SELL_ORDERS_DATA` `item` and `price` plus a `Cancel` entry | C |
| `0x7000add1c8` | order options dialog: asks "`Are you sure you wish to cancel this order?`" and looks up the... | C |
| `0x7000add310` | tails `f_70008c2508` on `+0x128` if non-null | I |
| `0x7000add320` | constructs list at `+0x98` with vtable from `+0x7e8` | I |
| `0x7000add390` | stores vtable `+0x7e8+0x10`, releases when `+0x110` flag | I |
| `0x7000add464` | calls `f_7000add390` then frees this | I |
| `0x7000add488` | resets `+0x98`/`+0xa4`/`+0xa8` to `0x100000001` pair | I |
| `0x7000add544` | stores `+0x1b0` from `f_70008dc780`, calls `f_7000df0f50` | I |
| `0x7000add604` | updates the marketplace timer text, switching to "`^c2^EXPIRED`" when the remaining time reaches... | C |
| `0x7000add700` | allocates `0x148` bytes via `f_70008b84b0`, `f_70008c2470` | I |
| `0x7000add730` | returns `x0 + 0xb0e`, the address of the "`ol_Marketplace`" class-name string | C |
| `0x7000add73c` | string return buffer reading the pointer at `+0x7f8` of the marketplace object | I |
| `0x7000add760` | slot-1 deleting destructor that tail-calls free | C |
| `0x7000add764` | string-node clone: strlen measure, `f_70004c8040` sizing, memmove copy, then the tail dispatch | C |
| `0x7000add9ac` | clone variant of that string node, starting with `f_70008dc780` before the measure/copy path | C |
| `0x7000addb0c` | returns the qword at `+0x18` (the string node's pointer field) | I |
| `0x7000addb14` | returns the constant 2; slot-5 kind tag of the string node | I |
| `0x7000addb1c` | base-class installer: stores `x0` and calls `f_7001541118`, then returns | I |
| `0x7000addb40` | virtual thunk: adds the `+0x18` offset to the pointer at `+0x8` and jumps to the slot held in `x4` | I |
| `0x7000addb5c` | allocates a `0x20`-byte node with `f_7001541064` and fills it with a vtable pointer taken from the +0... | I |
| `0x7000addba0` | equality predicate: compares the `+0x8` words and then the 16-byte fields at `+0x10`, returning 1 or 0 | I |
| `0x7000addbe0` | deleting destructor of the `0x70021a63f0` interface: tail-calls free on `x0` | I |
| `0x7000addbe4` | container probe: returns when the `+0x18` count is below `x3`, else saves `x19`-`x24` and tail-calls f_70... | I |
| `0x7000addc70` | guarded virtual dispatch: three checks on `x1` and `+0x18`, then jumps into `x1` | I |
| `0x7000addcc0` | getter returning the 64-bit field at `+0x18` | I |
| `0x7000addcc8` | constant getter returning 1, this class's kind tag | I |
| `0x7000addcd0` | two-stage destructor: calls `f_700088feb8` on `x0` then tail-calls `f_70008b8530` | I |
| `0x7000addcf4` | virtual thunk: adds the `+0x20` offset to the pointer at `+0x10` and jumps through `x4` | I |
| `0x7000addd10` | deleting destructor for the `0x70021a6458` vtable: tail-calls free | I |
| `0x7000addd14` | allocates a node via operator new after comparing `+0x18` with `x3` | I |
| `0x7000addda8` | guarded dispatch: rejects null `x1`, an undersized `+0x18` and a null `+0xc0`, else jumps into `x1` | I |
| `0x7000adddf8` | accessor for the 8-byte value at `+0x18` | I |
| `0x7000adde00` | constant getter returning 6, the kind tag of the `0x70021a6458` interface | I |
| `0x7000adde08` | deleting destructor of the `0x70021a6498` interface: tail-calls free | I |
| `0x7000adde0c` | virtual thunk: offsets the pointer at `+0x10` by `+0x20` and dispatches to the slot in `x7` | I |
| `0x7000adde28` | deleting destructor of the `0x70021a64c0` interface: tail-calls free | I |
| `0x7000adde2c` | node insert: checks the `+0x18` count against `x3`, allocates `0x20` bytes and tail-calls `f_700089ae80` | I |
| `0x7000adde94` | indexes the 16-byte element array at `+0x10` with `x3` and calls `f_700089b160` with the `+0xc0` owner | I |
| `0x7000addee4` | getter returning the `+0x18` doubleword | I |
| `0x7000addeec` | constant getter returning 3 | I |
| `0x7000addef4` | tail-calls `f_70008b8530` with `x0` unchanged, the base-class cleanup step | I |
| `0x7000addef8` | virtual thunk: offsets the pointer at `+0x8` by `+0x18` and dispatches through `x1` | I |
| `0x7000addf14` | equality test over two objects: the `+0x8` words then the `+0x10` 16-byte fields | I |
| `0x7000addf54` | constructor stores vtable `+0x5c8`, tails `f_7000adf5a0` | I |
| `0x7000addf84` | constructor entry for the `OpenPacksTutorial` screen object: tail-calls `f_7000adf5a0` | C |
| `0x7000addf88` | calls `f_7000addf84` then frees this | I |
| `0x7000addfac` | tail-calls `f_7000adf5c8` from vtable slot 6 of the `OpenPacksTutorial` object | I |
| `0x7000addfb0` | returns a pointer `0x6c8` bytes into `x0`, the tutorial screen's own name field | C |
| `0x7000addfbc` | fills a 24-byte out-struct at `x8` with the `+0x718+0x10` pointer and the `+0x4a0` field of `x9` | I |
| `0x7000addfe0` | deleting destructor of the `0x70021a6640` interface: tail-calls free | I |
| `0x7000addfe4` | `std::string`-keyed map accessor: copies the key with strlen/memmove after the `+0x18` size check, th... | C |
| `0x7000ade22c` | string-key lookup that complements its slot-2 sibling: rebuilds the key with strlen/memmove and c... | C |
| `0x7000ade38c` | getter returning the `+0x18` field of a string-keyed container | I |
| `0x7000ade394` | constant getter returning 2, the kind tag of the `0x70021a6640` interface | I |
| `0x7000ade39c` | base-class installer: stores `x0` then calls `f_7001541118` | I |
| `0x7000ade3c0` | virtual thunk: `+0x18` offset on the `+0x8` pointer, jump through `x4` | I |
| `0x7000ade3dc` | allocates a `0x20`-byte node via `f_7001541064`, points its first word at the `+0x670` block plus `0x10`... | I |
| `0x7000ade420` | compares two objects' `+0x8` words and `+0x10` pairs and returns whether they match | I |
| `0x7000ade460` | deleting destructor of the `0x70021a66b8` interface: tail-calls free | I |
| `0x7000ade464` | container probe for the `0x70021a66b8` vtable: size check on `+0x18` then tail-call `f_700089b3c0` | I |
| `0x7000ade4f0` | guarded dispatch through `x1` after null, size and `+0xc0` checks | I |
| `0x7000ade540` | returns the `+0x18` member of the node unchanged | I |
| `0x7000ade548` | constant getter returning 1 | I |
| `0x7000ade550` | destructor pair for the `0x70021a66f8` interface: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ade574` | virtual thunk: adds the `+0x20` offset to the `+0x10` pointer and dispatches via `x4` | I |
| `0x7000ade590` | forwarding stub to `f_7000ade5a0`, the method that lays out the `TOTAL_ITEMS_VISIBLE` row | C |
| `0x7000ade5a0` | item-browser layout: writes the `+0x638` block fields for `TOTAL_ITEMS_VISIBLE`,... | C |
| `0x7000ade800` | parses a `PM_DATA_REWARDS` packet: formats "`CARD%d`" `item` keys from `item_id` and appends them... | C |
| `0x7000ade990` | reads `item_draft_pack_id` out of a reward packet and branches on the lookup result | C |
| `0x7000adea60` | numeric field parser: zeroes a 16-bit slot and lets `f_70008bb110` fill it before the "`item`" lookup | C |
| `0x7000adeb38` | checks the `PM_DATA_REWARDS` `item` entry and returns 2 when the lookup hits | C |
| `0x7000adebc4` | increments counter at `+0x98` | I |
| `0x7000adebe0` | builds a player card from a reward packet: atoi on `roster_player_id` plus `team_id`, `rarity_id`... | C |
| `0x7000adef4c` | matches the "`CHECK`" field name with two strcmp calls at `+0x721` and `+0xfd3` and returns a byte at... | C |
| `0x7000adefbc` | resolves a `type_id` field from the `+0x768` sub-object into a reward type code | C |
| `0x7000adf070` | returns 0, empty stub | H |
| `0x7000adf078` | returns 0, empty stub | H |
| `0x7000adf080` | returns 0, empty stub | H |
| `0x7000adf090` | walks the `REVEAL_ARRAY` of a `PM_DATA_REWARDS` packet, matching `entry` `value` and `type_id` | C |
| `0x7000adf240` | returns `f_70006e0d8c` result if <=`0x23` else -1 | I |
| `0x7000adf25c` | plain forwarding tail-call to `f_70006e0d0c` with the arguments untouched | I |
| `0x7000adf260` | maps code from `f_70006e0d4c` to 2, 3, 4 | I |
| `0x7000adf2a0` | applies the RTTS focused package read from the `+0x768` data: `RTTS_FOCUSED_PACKAGE_TYPE` and `_ID` | C |
| `0x7000adf394` | parses the `is_care_package` boolean of a reward entry and returns it | C |
| `0x7000adf414` | turns a `type_id` into a text label: allocates `0x61` bytes and strcpy's the resolved name | C |
| `0x7000adf568` | constructor stores vtable `+0x8d8`, clears `+0x98`/`+0x9c` | I |
| `0x7000adf5a0` | constructor entry for the `OpenPacks` screen object: tail-calls `f_70007e10f0` | C |
| `0x7000adf5a4` | calls `f_7000adf5a0` then frees this | I |
| `0x7000adf5c8` | resets `+0x98`/`+0x9c` after `f_70007df4cc` | I |
| `0x7000adf5f0` | activates the tutorial screen: calls `f_70007df4d0`, builds the UI via `f_70006cb5f0` and shows it | C |
| `0x7000adf65c` | handles a `PM_DATA_REWARDS` `item` input event: copies the event id and the `+0x1c8` pointer, then... | C |
| `0x7000adf828` | returns a pointer `0xfc1` bytes into `x0`, the `OpenPacks` screen's name field | C |
| `0x7000adf834` | writes a 24-byte snapshot at `x8` from the `+0x718+0x10` pointer and the `+0x1d0` field | I |
| `0x7000adf858` | deleting destructor of the `0x70021a6950` interface: tail-calls free | I |
| `0x7000adf85c` | string-keyed accessor: builds the key with strlen/memmove inside the `+0x18` check, then calls f_70... | C |
| `0x7000adfaa4` | key-lookup sibling of slot 2: copies the string key and re-enters `f_70008dc780` | C |
| `0x7000adfc04` | getter for the string key stored at `+0x18` | I |
| `0x7000adfc0c` | constant getter returning 2 | I |
| `0x7000adfc14` | base-class installer: saves `x0` and calls `f_7001541118` | I |
| `0x7000adfc38` | virtual thunk: `+0x18` offset on the `+0x8` pointer, jump via `x4` | I |
| `0x7000adfc54` | allocates a `0x20`-byte node with `f_7001541064` and points its first word at the `+0x980` block plus `0x10` | I |
| `0x7000adfc98` | member-wise equality: `+0x8` words first, then the 16-byte `+0x10` pairs | I |
| `0x7000adfcd8` | deleting destructor for vtable `0x70021a69c8`: tail-calls free | I |
| `0x7000adfcdc` | size-checked tail-call into `f_700089b3c0` for the `0x70021a69c8` container | I |
| `0x7000adfd68` | guarded dispatch into `x1`: null `x1`, `+0x18` vs `x3` and `x1+0xc0` all short-circuit | I |
| `0x7000adfdb8` | getter returning the `+0x18` value | I |
| `0x7000adfdc0` | constant getter returning 1 | I |
| `0x7000adfdc8` | destructor pair: `f_700088feb8` on `x0` then tail `f_70008b8530` | I |
| `0x7000adfdec` | virtual thunk: `+0x20` offset on the `+0x10` pointer, jump through `x4` | I |
| `0x7000adfe08` | deleting destructor of the `0x70021a6a30` interface: tail-calls free | I |
| `0x7000adfe0c` | allocates a node via operator new after comparing `+0x18` with `x3` | I |
| `0x7000adfea0` | guarded dispatch that ends by jumping to the `+0xc0` handler of `x1` | I |
| `0x7000adfef0` | accessor for the node's `+0x18` field | I |
| `0x7000adfef8` | constant getter returning 6 | I |
| `0x7000adff00` | deleting destructor for vtable `0x70021a6a70`: tail-calls free | I |
| `0x7000adff04` | virtual thunk: offsets the `+0x10` pointer by `+0x20` and dispatches through `x7` | I |
| `0x7000adff20` | forwarding stub to `f_7000adff30`, the `HOLD_FILL` / `HOLD_MAX` meter builder | C |
| `0x7000adff30` | hold-meter layout: stores the `+0x8f8` string at `x1+0x0`, zeroes `x1+0x28`, then `f_7000df0950` on the +... | C |
| `0x7000adfff0` | reads the `DL_DATA` `is_first_login` and `is_daily_login` flags and combines them into one answer | C |
| `0x7000ae0090` | reads the `DL_DATA` `has_unlimited_reward` flag and returns it | C |
| `0x7000ae00fc` | matches the "`INFO`" tag with strcmp when the field count is 2 and extracts the payload | C |
| `0x7000ae0180` | one-time registration of the "`CheckWSNotify.not`" handler behind a `__cxa_guard` latch | C |
| `0x7000ae0224` | walks the `+0xc80`/`+0xc88` notify list and installs the `CheckWSNotify` handler once | C |
| `0x7000ae0398` | tests `f_700088e520` then `f_700089aa98`, `f_70013417d0` | I |
| `0x7000ae0470` | parses a `DL_DATA_REWARDS` login packet: snprintf'd "`CARD%d`" keys plus `login_data` fields feed... | C |
| `0x7000ae0710` | fills the `policy` record: passes `policy_type` and the `policy` text to `f_7000a14c98`, then copie... | C |
| `0x7000ae08d4` | forwards the `survey_info` byte at `+0x98` into `f_7000a14188` | C |
| `0x7000ae0904` | constructor stores vtable `+0xb60`, clears `+0x98`/`+0xa0` | I |
| `0x7000ae0944` | constructor entry for the `DailyLogin` screen object: tail-calls `f_70007e10f0` | C |
| `0x7000ae0948` | calls `f_7000ae0944` then frees this | I |
| `0x7000ae096c` | tail-calls `f_70007df4cc` from slot 6 of the `DailyLogin` object | I |
| `0x7000ae0970` | activates the `DailyLogin` screen: `f_70007df4d0`, then the `+0xa0` member through `f_7000b8e8a0` and its... | I |
| `0x7000ae09b4` | `DailyLogin` input handler: zeroes `x1`/`x2`, calls `f_7000df0e34` and branches on the event id against 1 | I |
| `0x7000ae0ad8` | returns a pointer `0x498` bytes into `x0`, the `DailyLogin` screen's name field | C |
| `0x7000ae0ae4` | fills a 24-byte out-struct at `x8` with the `+0x718+0x10` pointer and the `+0xdf0` field | I |
| `0x7000ae0b08` | deleting destructor of the `0x70021a6bd8` interface: tail-calls free | I |
| `0x7000ae0b0c` | size-gated container probe: compares `+0x18` with `x3`, saves `x19`-`x24`, then tail-calls `f_700089b3c0` | I |
| `0x7000ae0b98` | guarded virtual dispatch: rejects null `x1` and the null `+0xc0` handler before jumping into `x1` | I |
| `0x7000ae0be8` | getter returning the `+0x18` field of the node | I |
| `0x7000ae0bf0` | constant getter returning 1 | I |
| `0x7000ae0bf8` | destructor pair for the `0x70021a6c18` interface: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ae0c1c` | virtual thunk: adds the `+0x20` offset to the pointer at `+0x10` and dispatches through `x4` | I |
| `0x7000ae0c38` | deleting destructor for vtable `0x70021a6c40`: tail-calls free | I |
| `0x7000ae0c3c` | string-keyed container operation: copies the key with strlen/memmove after the `+0x18` check, then... | C |
| `0x7000ae0e84` | second half of the string-key lookup: rebuilds the key copy and calls `f_70008dc780` from slot 3 | C |
| `0x7000ae0fe4` | returns the 8-byte key pointer held at `+0x18` | I |
| `0x7000ae0fec` | constant getter returning 2 | I |
| `0x7000ae0ff4` | base-class installer: stores `x0` and calls `f_7001541118` | I |
| `0x7000ae1018` | virtual thunk: shifts the `+0x8` pointer by the `+0x18` offset, jumps via `x4` | I |
| `0x7000ae1034` | allocates a `0x20`-byte node via `f_7001541064` and points its first word at the `+0xc70` block plus `0x10` | I |
| `0x7000ae1078` | equality predicate over `+0x8` words and `+0x10` pairs; two unreachable trap sites sit in its tail | I |
| `0x7000ae10c0` | forwarding stub to `f_7000ae10d0`, the method that writes the `PLACEHOLDER` row | C |
| `0x7000ae10d0` | placeholder row: writes the `+0x90d` string at the pointer held in `x1+0x40` with size `0x20`, then f_7... | C |
| `0x7000ae1178` | builds a `DOCLIST` `page` record: `page` count from `+0xd0` plus the `document_category` and... | C |
| `0x7000ae123c` | writes a `DOCTEXT` entry: `document_category` and `title`, then the `document` body at `+0xb8` | C |
| `0x7000ae12fc` | picks `+0xc0` or the sign-shifted byte `+0xb8` by its low bit | I |
| `0x7000ae131c` | parses the `DOCLIST` "`document`" ordinal into a 16-bit slot and fetches that `DOCTEXT` `content` | C |
| `0x7000ae1434` | steps the `+0xd0` counter within bounds and posts message `0x27` | I |
| `0x7000ae1484` | decrements the `+0xd0` counter and posts message `0x28` | I |
| `0x7000ae14d0` | copies a strlen-length string when the selector argument equals 1 | I |
| `0x7000ae1540` | copies a strlen-length string into object`+0xa0` | I |
| `0x7000ae157c` | constructor: vtable `+0xd68`, clears `+0x98`, `+0xa0`, `+0xb8` | I |
| `0x7000ae15c0` | destructor: vtable from `+0x38`, releases the `+0x98` member | I |
| `0x7000ae165c` | deleting destructor: calls `f_7000ae15c0` then frees this | I |
| `0x7000ae1680` | loads the Handbook content page: sets the `+0xd0` flag once the `+0x98` content object exists | C |
| `0x7000ae1708` | switches the Handbook content: releases the `+0x98` object through `f_7000b8e8a0` then tail-calls f_7... | I |
| `0x7000ae17a0` | Handbook input handler: copies the 32-bit event id and passes the `+0x40` pointer to `f_7000df0aa0` w... | I |
| `0x7000ae17dc` | returns a pointer `0xff1` bytes into `x0`, the Handbook screen's name field | C |
| `0x7000ae17e8` | 24-byte snapshot at `x8` from the `+0x718+0x10` pointer and the `+0x48` field | I |
| `0x7000ae180c` | deleting destructor of the `0x70021a6de0` interface: tail-calls free | I |
| `0x7000ae1810` | string-keyed container accessor: key copy through strlen/memmove then `f_70008dc780` | C |
| `0x7000ae1a58` | key-lookup companion of slot 2 in the same vtable: copies the key and calls `f_70008dc780` | C |
| `0x7000ae1bb8` | getter returning the `+0x18` key pointer | I |
| `0x7000ae1bc0` | constant getter returning 2 | I |
| `0x7000ae1bc8` | base-class installer for the `0x70021a6e20` interface: stores `x0` and calls `f_7001541118` | I |
| `0x7000ae1bec` | virtual thunk: adds the `+0x18` offset to the `+0x8` pointer and jumps through `x4` | I |
| `0x7000ae1c08` | allocates a `0x20`-byte node with `f_7001541064` and points its first word at the `+0xe10` block plus `0x10` | I |
| `0x7000ae1c4c` | compares the `+0x8` words and the 16-byte `+0x10` pairs of two nodes for equality | I |
| `0x7000ae1c8c` | deleting destructor for vtable `0x70021a6e58`: tail-calls free | I |
| `0x7000ae1c90` | container probe on the `0x70021a6e58` vtable: `+0x18` size check, then tail-call `f_700089b3c0` | I |
| `0x7000ae1d1c` | guarded dispatch ending in a jump to `x1` after the null and `+0xc0` checks | I |
| `0x7000ae1d6c` | getter returning the `+0x18` member | I |
| `0x7000ae1d74` | constant getter returning 1 | I |
| `0x7000ae1d7c` | destructor pair: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ae1da0` | virtual thunk with a 1-site trap in its body: `+0x20` offset then dispatch via `x4` | I |
| `0x7000ae1dc0` | forwarding stub to `f_7000ae1dd0`, the method that writes the `CUR_ROW` field | C |
| `0x7000ae1dd0` | `CUR_ROW` row: writes the `+0x4ec` string at the pointer held in `x1+0xcf0` with size `0x20`, then f_7000... | C |
| `0x7000ae1e74` | atoi-parses `x3`[0] and branches into `CoOpLobby` helpers | C |
| `0x7000ae1f2c` | parses the `gameroom` game options: strcmp against `playnow` and the `Coop_NonDD_Casual` /... | C |
| `0x7000ae20fc` | reads `+0xc0` and compares it against 4 | I |
| `0x7000ae2158` | near-copy of `0x7000ae20fc`: tests `+0xc0` against 4 | I |
| `0x7000ae21b4` | reads a u16 via `f_70008bb110` and stores it at `+0xa0` | I |
| `0x7000ae2240` | bounds-checks an option index and raises the "option index out of range" error through `f_70008be218` | C |
| `0x7000ae23ec` | writes the `playnow_game_options` record: byte `0x28` at `+0xa8` and the `+0xa74` pointer at `+0xb1` | C |
| `0x7000ae2450` | install vtable from `+0xce8`; release when byte `+0xa8` set | I |
| `0x7000ae24ac` | deleting destructor wrapper around `f_7000ae2450` | I |
| `0x7000ae24d0` | resolves the `ol_ChallengeSettings` object: clears the out pointer, calls `f_700088e520` and return... | C |
| `0x7000ae2560` | challenge settings teardown: clears the byte at `+0x224` of the `+0x318` object | I |
| `0x7000ae258c` | applies a `CHALLENGE_OPTIONS` selection: parses the option text at `+0xb1d` and rebuilds the settin... | C |
| `0x7000ae261c` | challenge settings input handler: copies the 32-bit event id and passes the `+0xcf0` pointer to f_7... | I |
| `0x7000ae268c` | switches on a byte argument, rejecting out-of-range option index | C |
| `0x7000ae276c` | writes the `SettingsTable` selection: stores `x1` at `+0xa0` then resolves the table row | C |
| `0x7000ae27e0` | returns a pointer `0x8a7` bytes into `x0`, the `ChallengeSettings` screen's name field | C |
| `0x7000ae27ec` | 24-byte snapshot at `x8` from the `+0x718+0x10` pointer and the `+0xcf8` field | I |
| `0x7000ae2810` | deleting destructor of the `0x70021a6fb8` interface: tail-calls free | I |
| `0x7000ae2814` | string-keyed accessor in vtable `0x70021a6fb8`: key copy with strlen/memmove then `f_70008dc780` | C |
| `0x7000ae2a5c` | slot-3 companion of the string-key lookup: rebuilds the key and calls `f_70008dc780` | C |
| `0x7000ae2bbc` | getter returning the `+0x18` key pointer | I |
| `0x7000ae2bc4` | constant getter returning 2 | I |
| `0x7000ae2bcc` | base-class installer: saves `x0` and calls `f_7001541118` | I |
| `0x7000ae2bf0` | virtual thunk: `+0x18` offset applied to the `+0x8` pointer, jump through `x4` | I |
| `0x7000ae2c0c` | allocates a `0x20`-byte node via `f_7001541064` and points its first word at the `+0xfe8` block plus `0x10` | I |
| `0x7000ae2c50` | equality test on the `+0x8` words and the `+0x10` 16-byte pairs | I |
| `0x7000ae2c90` | deleting destructor for vtable `0x70021a7030`: tail-calls free | I |
| `0x7000ae2c94` | size-gated probe: if the `+0x18` count is under `x3` it returns, else tail-calls `f_700089b3c0` | I |
| `0x7000ae2d20` | guarded dispatch into `x1` with null, size and `+0xc0` preconditions | I |
| `0x7000ae2d70` | getter returning the `+0x18` field | I |
| `0x7000ae2d78` | constant getter returning 1 | I |
| `0x7000ae2d80` | destructor pair: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ae2da4` | virtual thunk: adds the `+0x20` offset to the `+0x10` pointer and dispatches via `x4` | I |
| `0x7000ae2dc0` | forwarding stub to `f_7000ae2dd0`, the method that builds the `PITCHER_STAT_VALUE` row | C |
| `0x7000ae2dd0` | pitcher stat row: fills the `PITCHER_FIRST`/LAST/POS/`NUMBER`/TEAM label entries from the `+0xbb8`... | C |
| `0x7000ae307c` | zeroes `+0xc` on the `+0x290` object and tests status 2 | I |
| `0x7000ae30b0` | returns 1 when the sign bit of `+0x6c4` is clear | I |
| `0x7000ae30e0` | returns 1 if byte `+0x65c` set, else calls `f_7000b8e990` | I |
| `0x7000ae3140` | shows the Challenge EULA accept prompt: reads the `+0x128` flag and the `+0x120` screen object | C |
| `0x7000ae3194` | tests byte `+0x128` and returns 0 or 1 | I |
| `0x7000ae31a8` | loads `stats.bin` resources 5 and `0x13`, reports failure | C |
| `0x7000ae31f8` | passes text at `x1+0xb91` with count `+0x658` to `f_7000a14360` | I |
| `0x7000ae3234` | submits `COWEULA` acceptance: `policy_type` plus the `policy` text, then the accepted result thro... | C |
| `0x7000ae32a0` | constructs object: vtable from `+0xbb0`, clears byte `+0x128` | I |
| `0x7000ae32e0` | destructor: vtable `+0xbb0`, call `f_70009b55d0`, release | I |
| `0x7000ae3314` | deleting destructor wrapper around `f_7000ae32e0` | I |
| `0x7000ae3338` | loads the `ChallengeInfoAndEULA` page and hides UI widgets `0x4b` and `0x4a` | C |
| `0x7000ae33d8` | releases the EULA overlay: destroys the `+0x120` object through its vtable slot 8 and clears the field | I |
| `0x7000ae3410` | challenge info input handler: dispatches on the event id and logs the missing-pitcher or missing-... | C |
| `0x7000ae3958` | returns a pointer `0x8c9` bytes into `x0`, the `cotw_NavMain` screen's name field | C |
| `0x7000ae3964` | 24-byte snapshot at `x8` from the `+0x718+0x10` pointer and the `+0xbc0` field | I |
| `0x7000ae3988` | deleting destructor of the `0x70021a71c0` interface: tail-calls free | I |
| `0x7000ae398c` | container probe: size compare on `+0x18`, register saves, then tail `f_700089b3c0` | I |
| `0x7000ae3a18` | guarded dispatch into `x1` after the null, `+0x18` and `+0xc0` checks | I |
| `0x7000ae3a68` | getter returning the `+0x18` doubleword | I |
| `0x7000ae3a70` | constant getter returning 1 | I |
| `0x7000ae3a78` | destructor pair for the `0x70021a7200` interface: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ae3a9c` | virtual thunk: applies the `+0x20` offset to the `+0x10` pointer, jumps through `x4` | I |
| `0x7000ae3ab8` | deleting destructor for vtable `0x70021a7228`: tail-calls free | I |
| `0x7000ae3abc` | string-keyed container accessor: key built with strlen/memmove under the `+0x18` check, then f_7000... | C |
| `0x7000ae3d04` | slot-3 companion of the string-key lookup: copies the key and re-enters `f_70008dc780` | C |
| `0x7000ae3e64` | getter returning the `+0x18` key pointer | I |
| `0x7000ae3e6c` | constant getter returning 2 | I |
| `0x7000ae3e74` | base-class installer: stores `x0` and calls `f_7001541118` | I |
| `0x7000ae3e98` | virtual thunk: adds the `+0x18` offset to the `+0x8` pointer and dispatches through `x4` | I |
| `0x7000ae3eb4` | allocates a `0x20`-byte node with `f_7001541064` and points its first word at the `+0x258` block plus `0x10` | I |
| `0x7000ae3ef8` | equality predicate over `+0x8` words and `+0x10` pairs, with two trap sites in the body | I |
| `0x7000ae3f40` | forwarding stub to `f_7000ae3f50`, the `PITCHER_PROFILE` panel builder | C |
| `0x7000ae3f50` | pitcher profile panel: fills the six `PITCHER_` label entries starting from the `+0xc10` record | C |
| `0x7000ae45e0` | walks the `+0x350` sub-object, calling six helpers | I |
| `0x7000ae4a2c` | atoi-parses `x3`[0] then looks the object up via `f_70008e4170` | I |
| `0x7000ae4af0` | queries `+0x290` via `f_70009a2f74` and maps result 2 to 0 | I |
| `0x7000ae4b18` | constructs object: vtable from `+0xc08`, clears `+0x128` | I |
| `0x7000ae4b58` | destructor: vtable `+0xc08`, call `f_70009b55d0`, release | I |
| `0x7000ae4b8c` | deleting destructor wrapper around `f_7000ae4b58` | I |
| `0x7000ae4bb0` | resets the cotw_Info page: zeroes `+0x120` and writes `0x423f` with `0xf0000` merged in to `+0x128` | I |
| `0x7000ae4be0` | zeroes the 32-bit field at `+0x124` of the object, then tails `f_70007df4d0`; slot 7 of vtable `0x7002`... | I |
| `0x7000ae4be8` | builds the hrd roster/player widget whose label prints the "`X %d`" count with snprintf; slot 8 r... | C |
| `0x7000ae6050` | returns `x0 + 0xc67`, the address of the "`cotw_Info`" name string | C |
| `0x7000ae605c` | slot 10 type query: returns a 24-byte pair holding the `+0x718` string at offset `0x10` and the `+0xc1`... | I |
| `0x7000ae6080` | freeing destructor slot: tail-calls free on the object; slot 1 of vtable `0x70021a7350` | C |
| `0x7000ae6084` | hash-map find for vtable `0x70021a7350`: compares the `+0x18` key against `x3` and tails the lookup cha... | I |
| `0x7000ae6110` | guarded indirect dispatch: bails when `x1`, `x1`'s `+0xc0` child or the `+0x18` key test fail, else jumps... | I |
| `0x7000ae6160` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7350` | I |
| `0x7000ae6168` | returns the constant 1; slot 5 of vtable `0x70021a7350` | I |
| `0x7000ae6170` | iterator step pair: calls `f_700088feb8` then tails `f_70008b8530`; slot 1 of vtable `0x70021a7390` | I |
| `0x7000ae6194` | adjustor thunk: rebases `x0` to `+0x10` plus half of `+0x20` and forwards the virtual call held in `x4` | I |
| `0x7000ae61b0` | sets the byte flag at `+0x21d` to 1 and returns 0 | I |
| `0x7000ae61c0` | reads back the byte flag at `+0x21d` | I |
| `0x7000ae61c8` | constructor: vtable from `+0x480`, clears byte `+0x21d` | I |
| `0x7000ae61fc` | slot 0 destructor-path thunk of vtable `0x70021a7490` that tails `f_7000c72834` | I |
| `0x7000ae6200` | deleting destructor wrapper around `f_7000ae61fc` | I |
| `0x7000ae6224` | resets the batter-select object: calls `f_7000c74464`, `f_7000c729c0`, `f_7000c73a80`, then copies `+0xa`... | I |
| `0x7000ae6268` | calls `f_7000c744f4`, and when `x1`'s sign bit is set reports through `f_70009a34ac` with the `+0x290` ha... | I |
| `0x7000ae62a0` | returns `x0 + 0x425`, the address of the "`hrd_BatterSelect`" screen name | C |
| `0x7000ae62ac` | slot 10 type query: pairs the `+0x718` string at offset `0x10` with the value read from the `+0xc28` table | I |
| `0x7000ae62d0` | freeing destructor slot of vtable `0x70021a74f8`: tail-calls free | C |
| `0x7000ae62d4` | hash-map find for vtable `0x70021a74f8`: key compare at `+0x18` against `x3`, else tails `f_700089b3c0` | I |
| `0x7000ae6360` | guarded indirect dispatch for vtable `0x70021a74f8`: needs `x1`, its `+0xc0` child and the `+0x18` key be... | I |
| `0x7000ae63b0` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a74f8` | I |
| `0x7000ae63b8` | returns the constant 1; slot 5 of vtable `0x70021a74f8` | I |
| `0x7000ae63c0` | iterator step pair: calls `f_700088feb8` then tails `f_70008b8530`; slot 1 of vtable `0x70021a7538` | I |
| `0x7000ae63e4` | adjustor thunk in vtable `0x70021a7538`: rebases `x0` and forwards the virtual call held in `x4` | I |
| `0x7000ae6400` | reads the "`my_stats`" section ("`hrds`", "`most_hr`", "`longest`") through `f_7000a659c0`/`f_7000a6`... | C |
| `0x7000ae64e4` | builds the "`friend`" tag string with strlen/memmove and hands it to the XBL service routine f_70... | C |
| `0x7000ae67a4` | null-checks `f_70009b8d9c` and `f_70009b69f8`, then returns status | I |
| `0x7000ae6838` | returns 2 after a null check on `f_70009ef050` | I |
| `0x7000ae68e4` | tests float field `+0xa4` against zero | I |
| `0x7000ae68f4` | bails unless session and `f_70009ef138` exist, then resets | I |
| `0x7000ae6970` | copies fields from the `f_70009ef138` result, reading `+0x20` | I |
| `0x7000ae6a20` | walks `f_70009ef138`/`f_70009ef0b8` sub-objects and returns 2 | I |
| `0x7000ae6b08` | tests the byte at `+0xb5` and returns 1 when it is non-zero, else 0 | I |
| `0x7000ae6b18` | challenge check: reads `f_70009b6a1c` and the `+0x1b0` sub-object, shows the "`Challenge_Failed`" mes... | C |
| `0x7000ae6ce0` | bails unless the session exists and `f_70009ef050` result >= 1 | I |
| `0x7000ae6df0` | builds a temporary from object`+0x1b0` for `f_7001525640` | I |
| `0x7000ae6e88` | getter for the byte flag at `+0xa0` | I |
| `0x7000ae6e90` | forwards to `f_7000ab47c0` and returns 0 | I |
| `0x7000ae6ea8` | HRD lobby button handler: acts on "`LeaveHRDLobbyScreen`", "`FailJoinFriendLobby`" and "... | C |
| `0x7000ae6fdc` | decrements the float counter at `+0xa4`, clamping at zero | I |
| `0x7000ae7000` | tail-call trampoline into `f_7000ae7010`, the stadium-surface-type user-data setter | C |
| `0x7000ae7010` | user-data setter: fills the "`NUM_PLAYERS`"/"`PLAYER_NAME`" text slots at `+0x498` and tails f_7000... | C |
| `0x7000ae7290` | constructor: vtable `+0x6c0`, clears `+0x98` and `+0xa0` | I |
| `0x7000ae72d4` | destructor: vtable `+0xc0`, clears `+0x98`/`+0xb5`, releases | I |
| `0x7000ae732c` | deleting destructor wrapper around `f_7000ae72d4` | I |
| `0x7000ae7350` | hrd_Lobby refresh: reads the session at `+0x78` via `f_70009b69f8` and calls the `HideExtraInfo` helper... | C |
| `0x7000ae7464` | advances the lobby countdown value by one, then refreshes the panel through `f_7000ab1e34` and f_70... | I |
| `0x7000ae751c` | draws the HRD lobby panel: picks the "`Turf`"/"`Grass`" surface text and the "`Launching...`"/"... | C |
| `0x7000ae7b0c` | checks session then queries `f_70009ef11c` and `f_70009ef138` | I |
| `0x7000ae7d54` | large flow over the `+0x350` engine, branching on byte 5 | I |
| `0x7000ae8010` | dumps the HRD lobby state as debug lines such as "`m_iNumPlayersInLineup == %d`" and "... | C |
| `0x7000ae8314` | clears `+0xa0` and sets flag `+0x890` on the config | I |
| `0x7000ae8338` | returns `x0 + 0x920`, the address of the "`hrd_Lobby`" name string | C |
| `0x7000ae8344` | slot 10 type query for vtable `0x70021a76d0`: pairs the `+0x718` string with the `+0xe0` table entry | I |
| `0x7000ae8368` | freeing destructor slot of vtable `0x70021a7738`: tail-calls free | C |
| `0x7000ae836c` | string assign (slot 2 of `0x70021a7738`): key-checks `+0x18` against `x3`, then rebuilds the buffer wit... | I |
| `0x7000ae85b4` | string rebuild (slot 3 of `0x70021a7738`): reallocates through `f_70008dc780` and copies with strlen/... | I |
| `0x7000ae8714` | getter for the string object pointer at `+0x18`; slot 4 of vtable `0x70021a7738` | I |
| `0x7000ae871c` | returns the constant 2; slot 5 of vtable `0x70021a7738` | I |
| `0x7000ae8724` | slot 1 destroy helper of vtable `0x70021a7778`: spills `x0` to the stack and calls `f_7001541118`, noth... | I |
| `0x7000ae8748` | adjustor thunk in vtable `0x70021a7778`: rebases by `+0x8` plus half of `+0x18` and forwards the call h... | I |
| `0x7000ae8764` | allocates a `0x20`-byte node via `f_7001541064` and seeds it with a pointer into the `+0x768` table and... | I |
| `0x7000ae87a8` | key equality for the map: compares the `+0x8` handles, then the 16-byte value at `+0x10`, returns 1 w... | I |
| `0x7000ae87e8` | freeing destructor slot of vtable `0x70021a77b0`: tail-calls free | C |
| `0x7000ae87ec` | hash-map find for vtable `0x70021a77b0`: compares the `+0x18` key, else tails `f_700089b3c0` | I |
| `0x7000ae8878` | guarded indirect dispatch for vtable `0x70021a77b0`: checks `x1`, its `+0xc0` child and the `+0x18` key f... | I |
| `0x7000ae88c8` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a77b0` | I |
| `0x7000ae88d0` | returns the constant 1; slot 5 of vtable `0x70021a77b0` | I |
| `0x7000ae88d8` | iterator step pair for vtable `0x70021a77f0`: calls `f_700088feb8` then tails `f_70008b8530` | I |
| `0x7000ae88fc` | adjustor thunk in vtable `0x70021a77f0`: rebases `x0` to `+0x10` plus half of `+0x20` and forwards the ca... | I |
| `0x7000ae8918` | freeing destructor slot of vtable `0x70021a7818`: tail-calls free | C |
| `0x7000ae891c` | allocates a `0x20`-byte node and tails `f_700089ae80` after reading `x1`'s `+0xc0` sub-object | I |
| `0x7000ae8984` | indexes the 16-byte records at `+0x10` by (`x3` << 4) and calls `f_700089b160` with the `+0xf8` table | I |
| `0x7000ae89d4` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7818` | I |
| `0x7000ae89dc` | returns the constant 3; slot 5 of vtable `0x70021a7818` | I |
| `0x7000ae89e4` | tail-call forward straight into `f_70008b8530`; slot 1 of vtable `0x70021a7858` | I |
| `0x7000ae89e8` | adjustor thunk in vtable `0x70021a7858`: rebases by `+0x8` plus half of `+0x18` and forwards the call h... | I |
| `0x7000ae8a04` | key equality compare on the `+0x8` handles and the 16-byte `+0x10` value; returns 1 when the pair mat... | I |
| `0x7000ae8a44` | slot 1 destroy helper of vtable `0x70021a7888`: saves `x0` and calls `f_7001541118` | I |
| `0x7000ae8a68` | adjustor thunk: rebases `x0` by `+0x8` plus half of `+0x18` and forwards the virtual call held in `x2` | I |
| `0x7000ae8a84` | allocates a `0x20`-byte node via `f_7001541064` and points it into the `+0x878` table, copying the `+0x8`... | I |
| `0x7000ae8ac8` | key equality compare like `0x7000ae8a04` on the `+0x8` handle and 16-byte `+0x10` value, with 2 unreach... | I |
| `0x7000ae8b10` | league `player`-card loader: reads the "`league_player_id`" at `+0x98` and fills "`hit_zones`"/"... | C |
| `0x7000ae8d90` | constructor: vtable `+0x8c8`, zeroes `+0x98` and `+0x18` | I |
| `0x7000ae8dc4` | teardown for the player-card widget: clears the `+0xf8` child's `+0x18` and releases through `f_70007e`... | I |
| `0x7000ae8e50` | deleting destructor wrapper around `f_7000ae8dc4` | I |
| `0x7000ae8e74` | releases the `+0xf8` child's `+0x18` object through its own vtable and clears the `+0x98` field | I |
| `0x7000ae8ed8` | conditional release: only when `+0x90`, its `+0xf8` child and the child's `+0x18` are all non-null, the... | I |
| `0x7000ae8f20` | tail-call trampoline into `f_7000ae8f30`, the PAGE user-data setter | C |
| `0x7000ae8f30` | PAGE text setter: writes the `+0x678` label at `+0x4e8`, sets its `+0x16` flag and tails `f_7000df0950` | C |
| `0x7000ae8fe8` | returns `+0x71` of `x1`, negated when bit 1 of `+0x72` set | I |
| `0x7000ae8ffc` | constructor: vtable `+0x948`, clears `+0x98` | I |
| `0x7000ae9030` | slot 0 thunk of vtable `0x70021a7958` that tails `f_70007e10f0` (widget construct/destruct path) | I |
| `0x7000ae9034` | deleting destructor wrapper around `f_7000ae9030` | I |
| `0x7000ae9058` | clears the 32-bit field at `+0x98` of the player-card object; slot 6 of vtable `0x70021a7958` | I |
| `0x7000ae9060` | empty function, 5 lines: prologue and return only; slot 7 of vtable `0x70021a7958` | I |
| `0x7000ae9064` | lookup in the `+0x670` table keyed by the 32-bit value at `x1`, then pushes the result via `f_7000df0df8` | I |
| `0x7000ae90d4` | returns `x0 + 0xf07`, the address of the "`lgPlayerCardInfo`" name string | C |
| `0x7000ae90e0` | slot 10 type query for vtable `0x70021a78d8`: pairs the `+0x718` string with the `+0x678` entry | I |
| `0x7000ae9104` | returns `x0 + 0xa8c`, the address of the "`lg_PlayerCard`" name string | C |
| `0x7000ae9110` | slot 10 type query for vtable `0x70021a7958`: pairs the `+0x718` string with the `+0x680` entry | I |
| `0x7000ae9134` | freeing destructor slot of vtable `0x70021a79c0`: tail-calls free | C |
| `0x7000ae9138` | string assign for vtable `0x70021a79c0`: key check at `+0x18` against `x3`, then strlen/memmove rebuild... | I |
| `0x7000ae9380` | string rebuild sibling called by `0x7000ae9138`: copies through `f_70008dc780` with strlen and memmove | I |
| `0x7000ae94e0` | getter for the string pointer at `+0x18`; slot 4 of vtable `0x70021a79c0` | I |
| `0x7000ae94e8` | returns the constant 2; slot 5 of vtable `0x70021a79c0` | I |
| `0x7000ae94f0` | slot 1 destroy helper of vtable `0x70021a7a00`: spills `x0` and calls `f_7001541118` | I |
| `0x7000ae9514` | adjustor thunk in vtable `0x70021a7a00`: rebases `x0` and forwards the virtual call held in `x4` | I |
| `0x7000ae9530` | allocates a `0x20`-byte node via `f_7001541064` and points it at the `+0x9f0` table, copying the key at... | I |
| `0x7000ae9574` | key equality compare on the `+0x8` handles and the 16-byte `+0x10` value for vtable `0x70021a7a00` | I |
| `0x7000ae95b4` | slot 1 destroy helper of vtable `0x70021a7a38`: saves `x0` and calls `f_7001541118` | I |
| `0x7000ae95d8` | adjustor thunk in vtable `0x70021a7a38`: rebases `x0` by `+0x8` plus half of `+0x18` and forwards the cal... | I |
| `0x7000ae95f4` | allocates a `0x20`-byte node via `f_7001541064` and points it at the `+0xa28` table | I |
| `0x7000ae9638` | key equality compare on `+0x8` handles then the 16-byte `+0x10` value; 1 when equal, 0 otherwise | I |
| `0x7000ae9678` | freeing destructor slot of vtable `0x70021a7a70`: tail-calls free | C |
| `0x7000ae967c` | hash-map find for vtable `0x70021a7a70`: compares the `+0x18` key and tails `f_700089b3c0` | I |
| `0x7000ae9708` | guarded indirect dispatch for vtable `0x70021a7a70`: requires `x1`, its `+0xc0` child and the `+0x18` key | I |
| `0x7000ae9758` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7a70` | I |
| `0x7000ae9760` | returns the constant 1; slot 5 of vtable `0x70021a7a70` | I |
| `0x7000ae9768` | iterator step pair for vtable `0x70021a7ab0`: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000ae978c` | adjustor thunk in vtable `0x70021a7ab0` with 2 unreachable trap sites; rebases `x0` and forwards the... | I |
| `0x7000ae97b0` | tail-call trampoline into `f_7000ae97c0`, the `SETTAB` user-data setter | C |
| `0x7000ae97c0` | `SETTAB` text setter: labels the `+0x3b8` control from the `+0x746` string, sets its `+0x16` flag, tails... | C |
| `0x7000ae986c` | league `awards` query: writes "`league_id`" and the "`LG_AWARD_FILTER`"/"`awards`" filter values... | C |
| `0x7000ae9bd4` | parses the "`LG_AWARD_PLAYER_DATA`" rows and logs "`source element is not a table or list`" when... | C |
| `0x7000ae9d08` | reads the "`LG_AWARD_CP_DATA`" section through `f_70007df6f8` and `f_70007dbe00` and returns 2 when t... | C |
| `0x7000ae9d8c` | constructor: vtable `+0xb10`, zeroes `+0x98` through `+0xa8` | I |
| `0x7000ae9dc4` | destructor: vtable `+0x3b0`, frees when bit `+0x98` set | I |
| `0x7000ae9e20` | deleting destructor wrapper around `f_7000ae9dc4` | I |
| `0x7000ae9e44` | refreshes the `AwardDescTextArea` widget at `+0x5c` via `f_7000a8e694` and clears the `+0xa0` text pointer | C |
| `0x7000ae9ecc` | clears the `+0x98` flag word and the `+0xa0`/`+0xa8` text buffer, then tails `f_70007df4d0` | I |
| `0x7000ae9eec` | award-card update: looks the key at `x1` up in the `+0x3b8` map and refreshes the text via `f_7000df0dd4` | I |
| `0x7000ae9f78` | builds a temporary at `sp`-4 and forwards it to `f_70007df5a0` | I |
| `0x7000ae9fbc` | returns `x0 + 0x6dd`, the address of the "`lg_Awards`" name string | C |
| `0x7000ae9fc8` | slot 10 type query for vtable `0x70021a7b20`: pairs the `+0x718` string with the `+0x3c0` entry | I |
| `0x7000ae9fec` | freeing destructor slot of vtable `0x70021a7b88`: tail-calls free | C |
| `0x7000ae9ff0` | string assign for vtable `0x70021a7b88`: key check at `+0x18` then strlen/memmove rebuild of the char... | I |
| `0x7000aea238` | string rebuild sibling called by `0x7000ae9ff0`: reallocates and copies via strlen and memmove | I |
| `0x7000aea398` | getter for the string pointer at `+0x18`; slot 4 of vtable `0x70021a7b88` | I |
| `0x7000aea3a0` | returns the constant 2; slot 5 of vtable `0x70021a7b88` | I |
| `0x7000aea3a8` | slot 1 destroy helper of vtable `0x70021a7bc8`: spills `x0` then calls `f_7001541118` | I |
| `0x7000aea3cc` | adjustor thunk in vtable `0x70021a7bc8`: rebases `x0` and forwards the virtual call held in `x4` | I |
| `0x7000aea3e8` | allocates a `0x20`-byte node via `f_7001541064` and points it at the `+0xbb8` table | I |
| `0x7000aea42c` | key equality compare on the `+0x8` handles and the 16-byte `+0x10` value; 1 when equal, 0 otherwise | I |
| `0x7000aea46c` | freeing destructor slot of vtable `0x70021a7c00`: tail-calls free | C |
| `0x7000aea470` | hash-map find for vtable `0x70021a7c00`: key compare at `+0x18` then tail `f_700089b3c0` | I |
| `0x7000aea4fc` | guarded indirect dispatch for vtable `0x70021a7c00`: bails on null `x1`, null `+0xc0` child or a key mi... | I |
| `0x7000aea54c` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7c00` | I |
| `0x7000aea554` | returns the constant 1; slot 5 of vtable `0x70021a7c00` | I |
| `0x7000aea55c` | iterator step pair for vtable `0x70021a7c40`: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000aea580` | adjustor thunk in vtable `0x70021a7c40`: rebases by `+0x10` plus half of `+0x20` and forwards the call... | I |
| `0x7000aea59c` | injury query: writes "`league_id`" and reads the "`LG_INJURY_DATA`" table for the current league | C |
| `0x7000aea618` | walks the "`players.player[%d].id`" entries out of the "`LG_INJURY_DATA`" table and returns 0 | C |
| `0x7000aea6b4` | constructor: vtable from `+0xc88`, returns this | I |
| `0x7000aea6e4` | slot 0 thunk of vtable `0x70021a7c98` that tails `f_70007e10f0` for the disabled-list widget | I |
| `0x7000aea6e8` | deleting destructor wrapper around `f_7000aea6e4` | I |
| `0x7000aea70c` | tail-call forward into `f_70007df4d0`; slot 7 of vtable `0x70021a7c98` | I |
| `0x7000aea710` | tail-call forward into `f_70007df4cc`; slot 6 of vtable `0x70021a7c98` | I |
| `0x7000aea714` | empty function, 7 lines: prologue and return only; slot 8 of vtable `0x70021a7c98` | I |
| `0x7000aea71c` | returns `x0 + 0xb3b`, the address of the "`lg_DisabledList`" name string | C |
| `0x7000aea728` | slot 10 type query for vtable `0x70021a7c98`: pairs the `+0x718` string with the `+0x410` entry | I |
| `0x7000aea74c` | freeing destructor slot of vtable `0x70021a7d00`: tail-calls free | C |
| `0x7000aea750` | string assign for vtable `0x70021a7d00`: key check at `+0x18` against `x3` then strlen/memmove rebuild... | I |
| `0x7000aea998` | string rebuild sibling called by `0x7000aea750`: frees and recopies with strlen and memmove | I |
| `0x7000aeaaf8` | getter for the string pointer at `+0x18`; slot 4 of vtable `0x70021a7d00` | I |
| `0x7000aeab00` | returns the constant 2; slot 5 of vtable `0x70021a7d00` | I |
| `0x7000aeab08` | slot 1 destroy helper of vtable `0x70021a7d40`: spills `x0` and calls `f_7001541118` | I |
| `0x7000aeab2c` | adjustor thunk in vtable `0x70021a7d40`: rebases `x0` and forwards the virtual call held in `x4` | I |
| `0x7000aeab48` | allocates a `0x20`-byte node via `f_7001541064` and points it at the `+0xd30` table | I |
| `0x7000aeab8c` | key equality compare on the `+0x8` handles and 16-byte `+0x10` value for vtable `0x70021a7d40` | I |
| `0x7000aeabcc` | freeing destructor slot of vtable `0x70021a7d78`: tail-calls free | C |
| `0x7000aeabd0` | hash-map find for vtable `0x70021a7d78`: compares the `+0x18` key against `x3`, else tails `f_700089b3c0` | I |
| `0x7000aeac5c` | guarded indirect dispatch for vtable `0x70021a7d78`: null and key checks on `+0xc0` and `+0x18` before... | I |
| `0x7000aeacac` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7d78` | I |
| `0x7000aeacb4` | returns the constant 1; slot 5 of vtable `0x70021a7d78` | I |
| `0x7000aeacbc` | iterator step pair for vtable `0x70021a7db8`: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000aeace0` | adjustor thunk in vtable `0x70021a7db8` with 1 trap site; rebases `x0` and forwards the call held in `x4` | I |
| `0x7000aead00` | tail-call trampoline into `f_7000aead10`, the `CURRENT_YEAR` user-data setter | C |
| `0x7000aead10` | `CURRENT_YEAR` text setter: points the `+0x430` control at the `+0xf18` string, sets the `+0x16` flag, ta... | C |
| `0x7000aead90` | parses the "`LG_DH_DATA`" "`picks`" array into the DH `pick` list and returns 2 for a bad node ("... | C |
| `0x7000aeae94` | sends the "`LG_DH_DATA`" draft request for the `+0x98` index and stores the "`response`" buffer thr... | C |
| `0x7000aeb070` | atoi-parses `x3`[0] and compares it with `+0x98` | I |
| `0x7000aeb104` | constructor: vtable `+0x428`, then `f_70009b5590` on `+0xa0` | I |
| `0x7000aeb140` | destructor: vtable `+0x428`, `f_70009b55d0`, release | I |
| `0x7000aeb174` | deleting destructor wrapper around `f_7000aeb140` | I |
| `0x7000aeb198` | copies the league state's `+0x6b8` value into the object's `+0x98` when the draft-history screen refr... | I |
| `0x7000aeb1c4` | tail-call forward into `f_70007df4d0`; slot 7 of vtable `0x70021a7e28` | I |
| `0x7000aeb1c8` | lookup in the `+0x430` table keyed by the 32-bit value at `x1`, then refreshes the text via `f_7000df0dd4` | I |
| `0x7000aeb238` | returns `x0 + 0x672`, the address of the "`lg_DraftHistory`" name string | C |
| `0x7000aeb244` | slot 10 type query for vtable `0x70021a7e28`: pairs the `+0x718` string with the `+0x438` entry | I |
| `0x7000aeb268` | freeing destructor slot of vtable `0x70021a7e90`: tail-calls free | C |
| `0x7000aeb26c` | hash-map find for vtable `0x70021a7e90`: `+0x18` key compare against `x3` then tail `f_700089b3c0` | I |
| `0x7000aeb2f8` | guarded indirect dispatch for vtable `0x70021a7e90`: bails unless `x1`, its `+0xc0` child and the `+0x18`... | I |
| `0x7000aeb348` | getter for the pointer at `+0x18`; slot 4 of vtable `0x70021a7e90` | I |
| `0x7000aeb350` | returns the constant 1; slot 5 of vtable `0x70021a7e90` | I |
| `0x7000aeb358` | iterator step pair for vtable `0x70021a7ed0`: call `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000aeb37c` | adjustor thunk in vtable `0x70021a7ed0` with 2 trap sites; rebases `x0` and forwards the call held in `x4` | I |
| `0x7000aeb3a0` | tail-call trampoline into `f_7000aeb3b0`, the `CURRENT_PLAYER_INDEX` user-data setter | C |
| `0x7000aeb3b0` | draft HUD text setter: fills the "`DRAFTER`", "`TIMER`" and "`ROUND_NUMBER`" labels behind the +0... | C |
| `0x7000aeb568` | draft queue query: writes "`round`"/"`league_draft`" and reads "`queued_players`" and "... | C |
| `0x7000aeb6d8` | draft status query: writes "`league_draft_status`"/"`league_status`", reads "... | C |
| `0x7000aeb8f0` | paged draft list request: writes "`page`", "`mlb_team_id`" and "`filter`", then reads "... | C |
| `0x7000aeba30` | draft list request that also reads "`total_pages`" from the `"potential_players"` result to size th... | C |
| `0x7000aebb80` | toggles the byte at `+0x138` and posts "`I have activated auto draft mode`" or "... | C |
| `0x7000aebc24` | sends the "`league_player_id`" of the player at `+0xf4` into the `f_7000a14538` request at `x1+0x896` | C |
| `0x7000aebc88` | duplicate body of `0x7000aebc24`: again sends the `+0xf4` index with "`league_player_id`" to `f_7000a1`... | C |
| `0x7000aebcec` | sends both "`league_player_id1`" and "`league_player_id2`" for the player at `+0xf4` in one request | C |
| `0x7000aebd7c` | marks the player at `+0xf4` as "`DRAFTED`" by writing "`league_player_id`" and calling `f_7000ad9234` | C |
| `0x7000aebe04` | scout report loader: reads "`league_scout_report_id`" and fills "`PROSPECT_DATA`" for the... | C |
| `0x7000aebf08` | reads "`LD_PLAYER_DATA_CURRENT_PLAYER`" and stores the 16-bit value at `+0x100`, then processes "... | C |
| `0x7000aebfd0` | reads a u16 through `f_70008bb110` into a stack slot | I |
| `0x7000aec014` | stores `x8` into the 32-bit field at `+0xfc` and returns 0 | I |
| `0x7000aec024` | copies field `+0x100` into `+0xfc` | I |
| `0x7000aec034` | reads "`LD_PLAYER_DATA`"/"`player`" only when the league mode at `+0x690` equals 8 | C |
| `0x7000aec11c` | collects the "`existing_players`" entries of "`LD_AMP_DATA`" into the `+0xb74` table | C |
| `0x7000aec1d8` | resolves which draft view is active by strcmp against the view names, then loads "`LD_ROUND_DATA`... | C |
| `0x7000aec328` | atoi-parses `x3`[0] only when byte `+0x10c` is clear | I |
| `0x7000aec3b4` | atoi-parses `x3`[0], defaulting the result to 2 | I |
| `0x7000aec420` | returns 1 when config `+0x690` equals 8 | I |
| `0x7000aec440` | builds the "`Custom Leagues Draft`" `player` menu with "`Queue Player`", "`Draft Player`" and "... | C |
| `0x7000aec688` | builds the drafted-players view menu ("`View Selected Team's Drafted Players`", "`My Draft Queue`... | C |
| `0x7000aec83c` | drives the draft countdown: sends "`league_draft.check_status`"/"`league_draft.view`" and updates... | C |
| `0x7000aecb68` | constructor: vtable `+0x460`, zeroes four words at `+0x98` | I |
| `0x7000aecc10` | destructor: vtable `+0x468`, frees members via `f_7000ad89c4` | I |
| `0x7000aecd14` | this-pointer fixup: subtracts `0x98` from `x0` and tails `f_7000aecc10` | I |
| `0x7000aecd1c` | deleting destructor wrapper around `f_7000aecc10` | I |
| `0x7000aecd40` | adjusted deleting destructor: subtracts `0x98` from this then frees | I |
| `0x7000aecd70` | formats the draft clock into the timer label with `"%02d:%02d:%02d"`, or `"---:--:--"` before the fir... | C |
| `0x7000aed02c` | clears the 32-bit field at `+0x13c`; 3 unreachable trap sites sit after the store | I |
| `0x7000aed040` | rebuilds the draft list through `f_7000a136ec` and `f_7000a136b0` when the `+0xc8` vector changed | I |
| `0x7000aed168` | draws the draft board: renders "`Awaiting activation`" status and the "`^c%d^%s`" player rows | C |
| `0x7000aed5dc` | returns `x0 + 0xa4a`, the address of the "`lg_Draft`" name string | C |
| `0x7000aed5e8` | slot 10 type query for vtable `0x70021a8158`: pairs the `+0x718` string with the `+0x488` entry | I |
| `0x7000aed60c` | unreachable trap stub, 1 `rt_udf` site, 5 lines; slot 1 of vtable `0x70021a81e0` | I |
| `0x7000aed610` | freeing destructor slot of vtable `0x70021a8248`: tail-calls free | C |
| `0x7000aed614` | string assign for vtable `0x70021a8248`: key check at `+0x18` then strlen/memmove rebuild of the buffer | I |
| `0x7000aed85c` | string rebuild sibling called by `0x7000aed614`: copies with `f_70008dc780`, strlen and memmove | I |
| `0x7000aed9bc` | getter for the string pointer at `+0x18`; slot 4 of vtable `0x70021a8248` | I |
| `0x7000aed9c4` | returns the constant 2; slot 5 of vtable `0x70021a8248` | I |
| `0x7000aed9cc` | vtable slot 1: hands `x0` to `f_7001541118` and returns; no other work | I |
| `0x7000aed9f0` | virtual-base adjustor thunk: adds half of `+0x18` to the `+0x8` pointer, then dispatches through `x4` | I |
| `0x7000aeda0c` | allocates `0x20` bytes, points the wrapper at the `+0x288` class and copies `+0x8` and the `+0x10` pair f... | I |
| `0x7000aeda50` | equality test for the wrapper: compares `+0x8` as doubles then the `+0x10` pair, returns 0 or 1 | I |
| `0x7000aeda90` | deleting-destructor tail: passes `x0` straight to free | I |
| `0x7000aeda94` | key compare against `+0x18`, then builds a `0x18`-byte node and tail-calls `f_700089b3c0` | I |
| `0x7000aedb20` | container functor: rejects null `x1` or a low `+0x18` key, then dispatches into the `+0xc0` object of `x1` | I |
| `0x7000aedb70` | 8-byte getter: returns the `+0x18` field of `x0` | I |
| `0x7000aedb78` | constant vtable method: returns 1 | I |
| `0x7000aedb80` | two-stage teardown: calls `f_700088feb8` on `x0`, then tail-calls `f_70008b8530` | I |
| `0x7000aedba4` | virtual-base adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000aedbc0` | deleting-destructor tail for vtable `0x70021a8328` slot 1: tail-calls free | I |
| `0x7000aedbc4` | compares `+0x18` with `x3` then builds a `0x18`-byte node | I |
| `0x7000aedc58` | second container vtable's copy of the `+0xc0` functor: null/key checks then dispatch into the `+0xc0`... | I |
| `0x7000aedca8` | 8-byte getter for the `+0x18` key in the `0x70021a8328` container vtable | I |
| `0x7000aedcb0` | constant vtable method: returns 6 | I |
| `0x7000aedcb8` | thunk vtable slot 1: tail-calls free with `x0` | I |
| `0x7000aedcbc` | adjustor thunk that dispatches through `x7` after adding half of `+0x20` to the `+0x10` pointer | I |
| `0x7000aedcd8` | free tail for vtable `0x70021a8390` slot 1 | I |
| `0x7000aedcdc` | compares `+0x18` with `x3`, takes the `+0xc0` member of `x1`, allocates `0x20` and tail-calls `f_700089ae80` | I |
| `0x7000aedd44` | indexes the `+0x10` table by `x3`<<4, loads `+0x4a8` from another object and calls `f_700089b160` | I |
| `0x7000aedd94` | 8-byte getter for `+0x18` in the `0x70021a8390` container vtable | I |
| `0x7000aedd9c` | constant vtable method: returns 3 | I |
| `0x7000aedda4` | bare teardown tail: tail-calls `f_70008b8530` with no other work | I |
| `0x7000aedda8` | adjustor thunk using `x1` as target after the `+0x8`/`+0x18` virtual-base fix-up | I |
| `0x7000aeddc4` | equality test with the operands reversed: `x1`'s `+0x8` then the `+0x10` pairs, returns 0 or 1 | I |
| `0x7000aede04` | vtable `0x70021a8400` slot 1: passes `x0` to `f_7001541118` and returns | I |
| `0x7000aede28` | adjustor thunk: `+0x8` pointer plus half of `+0x18`, dispatch through `x4` | I |
| `0x7000aede44` | allocates `0x20` bytes and initialises the wrapper with the `+0x400` class pointer and the `+0x8`/`+0x10`... | I |
| `0x7000aede88` | the same `+0x8`/`+0x10` equality test as its siblings, carrying 2 unreachable trap sites | I |
| `0x7000aeded0` | large string rebuild over object`+0x788` with strlen/memmove | I |
| `0x7000aee7f0` | one-line forwarder to `f_7000aee800`, the paging setter that writes the free-agent index | C |
| `0x7000aee800` | fills the pager text slots ("`TOTAL_PAGES`", "`CURRENT_PAGE`", "`CURRENT_FA_INDEX`") on the `+0x57`... | C |
| `0x7000aee918` | loads a free-agent `page`: reads "`league_id`"/"`page`"/"`per_page`", applies "`LG_FA_FILTER`" an... | C |
| `0x7000aeec74` | writes "`league_player_id`" from the 32-bit `+0xa0` field through `f_7000a14538`, then returns 0 | C |
| `0x7000aeeca4` | duplicate of `0x7000aeec74`: writes "`league_player_id`" from `+0xa0` via `f_7000a14538` | C |
| `0x7000aeecd4` | stores a 16-bit count at `+0x98` and builds the "`FAP_FA_DATA`" / "`FAP_FA_DATA_CURRENT_PLAYER`"... | C |
| `0x7000aeedd8` | same table build for the second pool: count to `+0x9c` and "`FAP_TP_DATA`" / "... | C |
| `0x7000aeeedc` | returns 2 when `+0xa0` is zero, else calls `f_70007df6bc` | I |
| `0x7000aeef08` | atoi-parses `x3`[0] and rejects a zero result | I |
| `0x7000aeefa0` | copies `+0xa0` into config field `+0x6cc` | I |
| `0x7000aeefcc` | raises the "`Sign Player`" / "`Cancel`" confirmation dialog over "`FREE AGENT POOL`" from "... | C |
| `0x7000aef094` | raises the "`Release Player`" / "`Cancel`" dialog over "`FREE AGENT POOL`" from the "... | C |
| `0x7000aef15c` | constructor: vtable `+0x518`, clears `+0x98` | I |
| `0x7000aef19c` | vtable slot 0 of the `"lg_FreeAgents"` screen class: tail-calls `f_70007e10f0` (its teardown) | C |
| `0x7000aef1a0` | deleting destructor wrapper around `f_7000aef19c` | I |
| `0x7000aef1c4` | screen reset: calls `f_70007df4cc`, clears the `+0x98` pair and sets the `+0xa8` flag to 1 | I |
| `0x7000aef1f4` | slot 7 forwarder: tail-calls `f_70007df4d0` | I |
| `0x7000aef1f8` | resolves the 4-byte action code through `f_7000df0aa0` on the `+0x570` table and branches on the resu... | I |
| `0x7000aef290` | returns the pointer at `+0xe31`, the "`lg_FreeAgents`" screen-name literal | C |
| `0x7000aef29c` | fills the `0x18`-byte output at `x8` with the `+0x718` object pointer and the `+0x578` member | I |
| `0x7000aef2c0` | free tail for vtable `0x70021a8590` slot 1 | I |
| `0x7000aef2c4` | 163-line keyed dispatcher: after the `+0x18` key test it runs 108 elided pointer ops and hands off... | I |
| `0x7000aef50c` | slot 3 half of the keyed dispatcher: calls `f_70008dc780` then copies the `+0x18` string with strlen/... | I |
| `0x7000aef66c` | 8-byte getter for `+0x18` in the `0x70021a8590` string-keyed vtable | I |
| `0x7000aef674` | constant vtable method: returns 2 | I |
| `0x7000aef67c` | vtable `0x70021a85d0` slot 1: passes `x0` to `f_7001541118` and returns | I |
| `0x7000aef6a0` | adjustor thunk over `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000aef6bc` | allocates `0x20` bytes, points the wrapper at `+0x5d0` and copies `+0x8` and the `+0x10` pair | I |
| `0x7000aef700` | equality test for the `+0x8` wrapper in vtable `0x70021a85d0`: `+0x8` then the `+0x10` pair | I |
| `0x7000aef740` | free tail for vtable `0x70021a8608` slot 1 | I |
| `0x7000aef744` | key compare against `+0x18` then a `0x18`-byte node build and tail-call to `f_700089b3c0` | I |
| `0x7000aef7d0` | `+0xc0` functor for vtable `0x70021a8608`: null/key guards then dispatch into the `+0xc0` object | I |
| `0x7000aef820` | 8-byte getter for `+0x18` in vtable `0x70021a8608` | I |
| `0x7000aef828` | constant vtable method: returns 1 | I |
| `0x7000aef830` | calls `f_700088feb8` then tail-calls `f_70008b8530` (two-stage teardown for vtable `0x70021a8648`) | I |
| `0x7000aef854` | adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000aef870` | free tail for vtable `0x70021a8670` slot 1 | I |
| `0x7000aef874` | same shape: compares `+0x18` with `x3`, allocates, returns 2 | I |
| `0x7000aef908` | `+0xc0` functor in vtable `0x70021a8670`: null/key guards then dispatch through the `+0xc0` object of `x1` | I |
| `0x7000aef958` | 8-byte getter for `+0x18` in vtable `0x70021a8670` | I |
| `0x7000aef960` | constant vtable method: returns 6 | I |
| `0x7000aef968` | free tail for vtable `0x70021a86b0` slot 1 | I |
| `0x7000aef96c` | adjustor thunk through `x7` over `+0x10`/`+0x20`, with 2 unreachable trap sites | I |
| `0x7000aef990` | forwards to `f_7000aef9a0`, the routine that sets the free-agent screen's tab | C |
| `0x7000aef9a0` | sets "`SETTAB`": writes the halfword at `+0x16` = 1 and the label pointer on the `+0x608` object, the... | C |
| `0x7000aefa4c` | loads a league leaders page: applies "`LG_LEADER_FILTER`" and fills "`LG_LEADER_DATA`" plus the p... | C |
| `0x7000aefd04` | parses one leader `player` row into "`LG_LEADER_CP_DATA`", reading "`mlb_team_id`" from the "... | C |
| `0x7000aefe3c` | opens the "`LG_LEADER_CP_DATA`" record with `f_70007df6f8`, probes it via `f_70007dbe00` and clears t... | C |
| `0x7000aefec0` | constructor: vtable `+0x710`, zeroes `+0x98` and `+0xa8` | I |
| `0x7000aefef8` | destructor: vtable `+0x600`, frees when bit `+0x98` set | I |
| `0x7000aeff54` | deleting destructor wrapper around `f_7000aefef8` | I |
| `0x7000aeff78` | sets the "`LeaderDescTextArea`" body text with `f_7000a8e694` and records the screen object at `+0xac` | C |
| `0x7000af0014` | branches on the `+0x98` flag: clears the `+0x98` halfword or copies `+0xa8`, then tail-calls `f_70007df4d0` | I |
| `0x7000af0074` | handles a leaders-screen action: looks the code up with `f_7000df0aa0` on the `+0x608` table and rout... | C |
| `0x7000af0100` | returns the pointer at `+0x1c2`, the "`lg_LeagueLeaders`" screen-name literal | C |
| `0x7000af010c` | fills the `0x18`-byte output at `x8` from the `+0x610` member and the `+0x718`/`+0x10` object | I |
| `0x7000af0130` | free tail for vtable `0x70021a8788` slot 1 (string-keyed container) | I |
| `0x7000af0134` | 163-line keyed dispatcher of the `0x70021a8788` vtable: `+0x18` key test then 108 elided ops before h... | I |
| `0x7000af037c` | slot 3 of that dispatcher: calls `f_70008dc780` and copies the `+0x18` string with strlen/memmove | I |
| `0x7000af04dc` | 8-byte getter for `+0x18` in vtable `0x70021a8788` | I |
| `0x7000af04e4` | constant vtable method: returns 2 | I |
| `0x7000af04ec` | vtable `0x70021a87c8` slot 1: hands `x0` to `f_7001541118` | I |
| `0x7000af0510` | adjustor thunk over `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000af052c` | allocates `0x20` bytes, points the wrapper at `+0x7c8` and copies `+0x8` and the `+0x10` pair | I |
| `0x7000af0570` | wrapper equality test in vtable `0x70021a87c8`: `+0x8` then the `+0x10` pair, returns 0 or 1 | I |
| `0x7000af05b0` | free tail for vtable `0x70021a8800` slot 1 | I |
| `0x7000af05b4` | key compare against `+0x18` then a `0x18`-byte node build and tail-call to `f_700089b3c0` | I |
| `0x7000af0640` | `+0xc0` functor for vtable `0x70021a8800`: null/key guards then dispatch into `x1`'s `+0xc0` object | I |
| `0x7000af0690` | 8-byte getter for `+0x18` in vtable `0x70021a8800` | I |
| `0x7000af0698` | constant vtable method: returns 1 | I |
| `0x7000af06a0` | calls `f_700088feb8` then tail-calls `f_70008b8530` (two-stage teardown) | I |
| `0x7000af06c4` | adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000af06e0` | forwards to `f_7000af06f0`, which fills the trade screen's index and budget labels | C |
| `0x7000af06f0` | fills the trade screen labels ("`TRADING_MY_INDEX`", "`TRADING_TGT_INDEX`", "`VALUE_LEFT`"/"... | C |
| `0x7000af08a4` | loads the league trade page: applies "`LG_TRADE_FILTER`" and fills the my-side and target current... | C |
| `0x7000af0d20` | builds the trade `player` lists: "`LGT_MY_DATA`"/"`LGT_TARGET_DATA`"/"`LGT_TARGET_TEAM_DATA`" wit... | C |
| `0x7000af1168` | clears four fields `+0x98` to `+0xc8` on a new object | I |
| `0x7000af1184` | picks the target team's players by strcmp against "`MYTEAM`" and writes "... | C |
| `0x7000af13d4` | compares "`MYTEAM`" against "`TARGETTEAM`" and calls `f_7000af1d20` to compare both sides' budget | C |
| `0x7000af1540` | matches "`my_team`" with strcmp and builds "`player[%d].id`" keys for the "`LGT_MY_DATA`" list | C |
| `0x7000af1608` | builds the trade-offer message "`Hello, I have offered you a trade from:`" with the "`username`"... | C |
| `0x7000af1850` | returns 0 | I |
| `0x7000af1858` | constructor: vtable `+0x918`, zeroes `+0x98` and `+0xc8` | I |
| `0x7000af1898` | vtable slot 0 of the `"lg_MakeTrade"` screen class: tail-calls `f_70007e10f0` (its teardown) | C |
| `0x7000af189c` | deleting destructor wrapper around `f_7000af1898` | I |
| `0x7000af18c0` | resets the make-trade screen fields (`+0x98`, `+0xa8`, `+0xb8`, `+0xc8`) and re-installs the "... | C |
| `0x7000af1934` | re-reads the trade filter through `f_70009d5320` twice and refreshes the list before tail-calling f... | C |
| `0x7000af19b0` | formats a trade value with snprintf "`%.2fm`" and pushes it through `f_7000df0ed0` to the label tab... | C |
| `0x7000af1ba0` | walks the "`LGT_TARGET_DATA`" `player` list and calls `f_7000af1d20` to recompute the budget; 3 tra... | C |
| `0x7000af1d20` | recomputes the trade budget from the `salary` of both rosters ("`LGT_My_TEAM_DATA`" vs "... | C |
| `0x7000af2340` | returns the pointer at `+0x7a2`, the "`lg_MakeTrade`" screen-name literal | C |
| `0x7000af234c` | fills the `0x18`-byte output at `x8` from the `+0x708` member and the `+0x718`/`+0x10` object | I |
| `0x7000af2370` | free tail for vtable `0x70021a8990` slot 1 (string-keyed container) | I |
| `0x7000af2374` | 163-line keyed dispatcher of the `0x70021a8990` vtable: `+0x18` key test, 108 elided ops, hand-off to... | I |
| `0x7000af25bc` | slot 3 of that dispatcher: calls `f_70008dc780` then copies the `+0x18` string via strlen/memmove | I |
| `0x7000af271c` | 8-byte getter for `+0x18` in vtable `0x70021a8990` | I |
| `0x7000af2724` | constant vtable method: returns 2 | I |
| `0x7000af272c` | vtable `0x70021a89d0` slot 1: hands `x0` to `f_7001541118` | I |
| `0x7000af2750` | adjustor thunk over `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000af276c` | allocates `0x20` bytes, points the wrapper at `+0x9d0` and copies `+0x8` and the `+0x10` pair | I |
| `0x7000af27b0` | wrapper equality test in vtable `0x70021a89d0`: `+0x8` then the `+0x10` pair, returns 0 or 1 | I |
| `0x7000af27f0` | free tail for vtable `0x70021a8a08` slot 1 | I |
| `0x7000af27f4` | key compare against `+0x18` then a `0x18`-byte node build and tail-call to `f_700089b3c0` | I |
| `0x7000af2880` | `+0xc0` functor for vtable `0x70021a8a08`: null/key guards then dispatch into `x1`'s `+0xc0` object | I |
| `0x7000af28d0` | 8-byte getter for `+0x18` in vtable `0x70021a8a08` | I |
| `0x7000af28d8` | constant vtable method: returns 1 | I |
| `0x7000af28e0` | calls `f_700088feb8` then tail-calls `f_70008b8530` (two-stage teardown) | I |
| `0x7000af2904` | adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000af2920` | free tail for vtable `0x70021a8a70` slot 1 | I |
| `0x7000af2924` | same shape: compares `+0x18` with `x3`, allocates, returns 0 | I |
| `0x7000af29b8` | `+0xc0` functor in vtable `0x70021a8a70`: null/key guards then dispatch through `x1`'s `+0xc0` object | I |
| `0x7000af2a08` | 8-byte getter for `+0x18` in vtable `0x70021a8a70` | I |
| `0x7000af2a10` | constant vtable method: returns 6 | I |
| `0x7000af2a18` | free tail for vtable `0x70021a8ab0` slot 1 | I |
| `0x7000af2a1c` | adjustor thunk through `x7` over `+0x10`/`+0x20` | I |
| `0x7000af2a38` | loads the Hall of Fame `page` for a league: reads "`league_id`"/"`page`" and fills "`HOF_DATA`" a... | C |
| `0x7000af2b08` | parses one "`HOF_DATA`" row ("`league_player`", "`mlb_team_id`") into the "... | C |
| `0x7000af2c08` | converts the "`total_pages`" field of "`HOF_DATA`" with atoi and returns the page count | C |
| `0x7000af2cac` | opens the "`HOF_DATA_CURRENT_PLAYER`" record via `f_70007df6f8`/`f_70007dbf20` and updates the select... | C |
| `0x7000af2d1c` | constructor: vtable `+0xb28`, sets flag to 1 | I |
| `0x7000af2d54` | vtable slot 0 of the `"lg_HallOfFameInductees"` screen class: tail-calls `f_70007e10f0` | C |
| `0x7000af2d58` | deleting destructor wrapper around `f_7000af2d54` | I |
| `0x7000af2d7c` | activates the Hall of Fame screen: sets `+0x98` = 1 and builds the one-argument list via `f_7000886f2c` | I |
| `0x7000af2dec` | refreshes the selected inductee through `f_70009373a8` using the `+0xf18` member, then tail-calls f_7... | I |
| `0x7000af2e30` | returns the pointer at `+0xe4a`, the "`lg_HallOfFameInductees`" screen-name literal | C |
| `0x7000af2e3c` | fills the `0x18`-byte output at `x8` from the `+0x5e8` member and the `+0x718`/`+0x10` object | I |
| `0x7000af2e60` | free tail for vtable `0x70021a8ba0` slot 1 (string-keyed container) | I |
| `0x7000af2e64` | 163-line keyed dispatcher of the `0x70021a8ba0` vtable: `+0x18` key test, 108 elided ops, hand-off to... | I |
| `0x7000af30ac` | slot 3 of that dispatcher: calls `f_70008dc780` then copies the `+0x18` string via strlen/memmove | I |
| `0x7000af320c` | 8-byte getter for `+0x18` in vtable `0x70021a8ba0` | I |
| `0x7000af3214` | constant vtable method: returns 2 | I |
| `0x7000af321c` | vtable `0x70021a8be0` slot 1: hands `x0` to `f_7001541118` | I |
| `0x7000af3240` | adjustor thunk over `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000af325c` | allocates `0x20` bytes, points the wrapper at `+0xbe0` and copies `+0x8` and the `+0x10` pair | I |
| `0x7000af32a0` | wrapper equality test in vtable `0x70021a8be0`: `+0x8` then the `+0x10` pair, returns 0 or 1 | I |
| `0x7000af32e0` | free tail for vtable `0x70021a8c18` slot 1 | I |
| `0x7000af32e4` | key compare against `+0x18` then a `0x18`-byte node build and tail-call to `f_700089b3c0` | I |
| `0x7000af3370` | `+0xc0` functor for vtable `0x70021a8c18`: null/key guards then dispatch into `x1`'s `+0xc0` object | I |
| `0x7000af33c0` | 8-byte getter for `+0x18` in vtable `0x70021a8c18` | I |
| `0x7000af33c8` | constant vtable method: returns 1 | I |
| `0x7000af33d0` | calls `f_700088feb8` then tail-calls `f_70008b8530` (two-stage teardown) | I |
| `0x7000af33f4` | adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000af3410` | tests engine`+0x350` via `f_70009287b0` against zero | I |
| `0x7000af3434` | loads a challenge record for the list: probes with `f_70009d986c` against "`CHALLENGES`" and return... | C |
| `0x7000af360c` | calls the `PLAYER_INFO` lookup and returns 0 | C |
| `0x7000af3624` | clears engine flag `+0x390` after the `PLAYER_INFO` refresh | C |
| `0x7000af365c` | constructor: vtable from `+0xcc8`, returns this | I |
| `0x7000af368c` | vtable slot 0 of the `"ol_ChallengeList"` screen class: tail-calls `f_70007e10f0` | C |
| `0x7000af3690` | deleting destructor wrapper around `f_7000af368c` | I |
| `0x7000af36b4` | creates the challenge list widget: calls `f_70007df4cc`, then `f_7000aa617c` with id `0x1a` and f_70008... | I |
| `0x7000af3700` | same widget creation after `f_70007df4d0`, using the `0x6b02` constant; carries 1 unreachable trap | I |
| `0x7000af3750` | allocates a `0x70`-byte "`CHALLENGE`" entry from the "`CHALLENGES`"/"`players`" record and fills... | C |
| `0x7000af3994` | challenge query building on engine`+0x350` via `f_700092b580` | I |
| `0x7000af3a20` | challenge lookup with selector `0x16` over engine`+0x350` | I |
| `0x7000af3b48` | challenge variant querying `f_70008eaa84` and engine`+0x350` | I |
| `0x7000af3be4` | returns `0x539` after querying engine`+0x350` | I |
| `0x7000af3c5c` | builds a challenge entry from `+0x350` using four library calls | I |
| `0x7000af3dd8` | stores sign-extended `x2` into engine`+0x350` via `f_700092960c` | I |
| `0x7000af3e10` | returns the pointer at `+0x5da`, the "`ol_ChallengeList`" screen-name literal | C |
| `0x7000af3e1c` | fills the `0x18`-byte output at `x8` from the `+0xb90` member and the `+0x718`/`+0x10` object | I |
| `0x7000af3e40` | destructor: vtable `+0xb88`, releases members via `f_70008f5de8` | I |
| `0x7000af3f50` | slot 1: runs the destructor `f_7000af3e40`, stores `x19` at `sp+0x18`, then calls `f_7001541118` | I |
| `0x7000af3f7c` | constant vtable method: returns 9 | I |
| `0x7000af3f84` | free tail for vtable `0x70021a8d68` slot 1 | I |
| `0x7000af3f88` | key compare against `+0x18` then a `0x18`-byte node build and tail-call to `f_700089b3c0` | I |
| `0x7000af4014` | `+0xc0` functor for vtable `0x70021a8d68`: null/key guards then dispatch into `x1`'s `+0xc0` object | I |
| `0x7000af4064` | 8-byte getter for `+0x18` in vtable `0x70021a8d68` | I |
| `0x7000af406c` | constant vtable method: returns 1 | I |
| `0x7000af4074` | calls `f_700088feb8` then tail-calls `f_70008b8530` (two-stage teardown) | I |
| `0x7000af4098` | adjustor thunk over the `+0x10`/`+0x20` pair, dispatching through `x4` | I |
| `0x7000af40b4` | free tail for vtable `0x70021a8dd0` slot 1 | I |
| `0x7000af40b8` | compares `+0x18` with `x3`, takes `x1`'s `+0xc0` member, allocates `0x20` bytes and tail-calls `f_700089ae80` | I |
| `0x7000af4120` | indexes the `+0x10` table by `x3`<<4, loads `+0xba0` from the other object and calls `f_700089b160` | I |
| `0x7000af4170` | 8-byte getter for `+0x18` in vtable `0x70021a8dd0` | I |
| `0x7000af4178` | constant vtable method: returns 3 | I |
| `0x7000af4180` | bare teardown tail: tail-calls `f_70008b8530` | I |
| `0x7000af4184` | adjustor thunk using `x1` as the dispatch target after the `+0x8`/`+0x18` fix-up | I |
| `0x7000af41a0` | equality test with the operands reversed: `x1`'s `+0x8` then the `+0x10` pairs, returns 0 or 1 | I |
| `0x7000af41e0` | free tail for vtable `0x70021a8e40` slot 1 (string-keyed container) | I |
| `0x7000af41e4` | 163-line keyed dispatcher of the `0x70021a8e40` vtable: `+0x18` key test, 108 elided ops, hand-off to... | I |
| `0x7000af442c` | slot 3 of that dispatcher: calls `f_70008dc780` then copies the `+0x18` string via strlen/memmove | I |
| `0x7000af458c` | 8-byte getter for `+0x18` in vtable `0x70021a8e40` | I |
| `0x7000af4594` | constant vtable method: returns 2 | I |
| `0x7000af459c` | vtable `0x70021a8e80` slot 1: hands `x0` to `f_7001541118` | I |
| `0x7000af45c0` | adjustor thunk over `+0x8`/`+0x18`, dispatching through `x4` | I |
| `0x7000af45dc` | allocates `0x20` bytes, points the wrapper at `+0xe80` and copies `+0x8` and the `+0x10` pair | I |
| `0x7000af4620` | wrapper equality test in vtable `0x70021a8e80`: `+0x8` then the `+0x10` pair, returns 0 or 1 | I |
| `0x7000af4660` | forwards to `f_7000af4670`, the buddy-list refresh | C |
| `0x7000af4670` | fills the buddy list labels ("`BUDDY_NAME`", "`BUDDY_TOTAL`", "`BUDDY_IS_EMPTY`") on the `+0xeb8` o... | C |
| `0x7000af49e0` | builds a string from `+0x98` and hands it to `f_700089067c` | I |
| `0x7000af4b60` | assembles a request from `f_70009b6a1c` and reads via `f_70008bb110` | I |
| `0x7000af4d80` | builds a temporary via `f_7000ad7c18` then compares text with memcmp | I |
| `0x7000af5090` | copies a strlen-length string into object`+0x100` | I |
| `0x7000af50d4` | strtol base 10 into field `+0x130`, checked for range | I |
| `0x7000af5138` | returns 1 when the two halves of the `+0x140` field are equal, else 0 | I |
| `0x7000af5148` | returns 1 when the two halves of the `+0x158` field are equal, else 0 | I |
| `0x7000af5158` | strtol base 10 parse that ignores failures | I |
| `0x7000af5194` | returns early unless the `+0x134` sign bit is set, then does work | I |
| `0x7000af5234` | validates the profile placeholder literal with strtol/strcmp/strlen and bails on short or empty i... | C |
| `0x7000af52e0` | compares the `+0x140` pair and updates via `f_7000af93a0` | I |
| `0x7000af5330` | compares the `+0x158` pair and updates via `f_7000af93a0` | I |
| `0x7000af5380` | compares the `+0x170` pair, clearing byte `+0x13c` first | I |
| `0x7000af53d0` | friend-action dispatcher: strcmp against "`invite`"/"`accept`"/"`cancel`"/"`unfriend`"/"`ignore`"... | C |
| `0x7000af5708` | allocates strlen`+0x10` bytes and memmoves the old text | I |
| `0x7000af57f4` | passes this`+0xd0` and this`+0xe8` to the `f_70009b6a1c` object | I |
| `0x7000af5830` | same as `0x7000af57f4`: forwards `+0xd0` and `+0xe8` | I |
| `0x7000af586c` | strtol-validates `x3`[0] then calls `f_7000af8cf4` | I |
| `0x7000af5960` | strtol-parses and negates negative results, comparing count 3 | I |
| `0x7000af5a70` | second strtol parse with sign negation (copy) | I |
| `0x7000af5b80` | third strtol parse with sign negation (copy) | I |
| `0x7000af5c90` | returns 0 | I |
| `0x7000af5c98` | returns 0 | I |
| `0x7000af5ca0` | returns 0 | I |
| `0x7000af5ca8` | builds a player string after the `f_7000ad6d48` current-player check | I |
| `0x7000af5dc4` | builds the friend request for "`CURRENT_PLAYER`": keeps `x2`/`x5` across `f_7000ad7c18` and then calls... | C |
| `0x7000af6148` | large request builder using `f_7000aac4c4` and `f_7000c9e1a0` | I |
| `0x7000af631c` | loads the "`CURRENT_PLAYER`" friend record and returns early unless `f_7000aac4c4` reports the play... | C |
| `0x7000af660c` | the same "`CURRENT_PLAYER`" load as `0x7000af631c` with extra frame state and 3 unreachable trap sites | C |
| `0x7000af6900` | builds the friends screen data: honours "`include_friends`"/"`include_invites`"/"... | C |
| `0x7000af6e78` | writes the friend answer: "`target_accept`" from the `+0xa0` byte, "`target_acctid`" from `+0xa8`, th... | C |
| `0x7000af6ee0` | builds the player-search request ("`search_text`", "`include_vanity`", "`result_limit`") and coll... | C |
| `0x7000af7580` | posts a request keyed "`acct_id`" and "`PENALTY`" after a current_player check; returns 0 | C |
| `0x7000af7610` | allocates a string buffer and memmoves asset path text | I |
| `0x7000af7844` | constructor: vtable `+0xea0`, clears `+0x98`/`+0xa0`, size `0x20` | I |
| `0x7000af79a4` | sets the byte at `+0x1e5` of the object at `x0` to 1 | I |
| `0x7000af79b0` | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14` | I |
| `0x7000af7cf4` | deleting destructor wrapper around `f_7000af79b0` | I |
| `0x7000af7d18` | large virtual method (vtable `0x70021a92c0` slot 8) that lays out the friend/player list screen aro... | C |
| `0x7000af895c` | player-list `ACTIVATED` handler: clears the `+0x138`, `+0x130`, `+0x13c`, `+0x1e0` and `+0x1c8` fields | C |
| `0x7000af8a10` | player-list `DEACTIVATED` handler: calls `f_7000af93a0` and skips the rest when bit 31 of `x20` is set | C |
| `0x7000af8a9c` | copies a strlen-length string to this`+0x18` | I |
| `0x7000af8ad0` | copies a strlen-length string to this`+0x30` | I |
| `0x7000af8b04` | copies a strlen-length string to this`+0x48` | I |
| `0x7000af8b40` | allocates a string buffer and memmoves the unfriend text | I |
| `0x7000af8cf4` | zeroes two u16 outputs then builds the request via `f_7000aac4c4` | I |
| `0x7000af8dd0` | formats a friend-list entry with snprintf over the `+0x140` range | I |
| `0x7000af9230` | grows the vector at `+0x10`, capacity sentinel `0x8e39` | I |
| `0x7000af9358` | appends the `0x90`-byte element at `+0x8` and rebalances | I |
| `0x7000af93a0` | finds the node whose `+0x78` key matches this`+0x80` | I |
| `0x7000af94e0` | formats another friend entry keyed on `+0x158` with snprintf | I |
| `0x7000af9790` | returns the pointer at `x0+0xc7d`, the "`ol_FriendList`" member | C |
| `0x7000af979c` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0xec0` field | I |
| `0x7000af97c0` | deleting-destructor slot of vtable `0x70021a9328`: tail-calls free | C |
| `0x7000af97c4` | type-checked container accessor: compares the `+0x18` code with `x3`, then tail-calls `f_700089b3c0` | I |
| `0x7000af9850` | virtual dispatch behind three guards (`x1` non-null, `+0x18` type, `+0xc0` field), then jumps through `x1` | I |
| `0x7000af98a0` | getter: returns the `+0x18` field of the object at `x0` | I |
| `0x7000af98a8` | constant getter returning 1 (vtable `0x70021a9328` slot 5) | I |
| `0x7000af98b0` | destroy helper: calls `f_700088feb8` and then tail-calls `f_70008b8530` to release the storage | I |
| `0x7000af98d4` | thunk: forms `x0` from `+0x10` plus half of `+0x20`, then tail-dispatches through slot `x4` | I |
| `0x7000af98f0` | deleting-destructor slot of vtable `0x70021a9390`: tail-calls free | C |
| `0x7000af98f4` | allocates through operator new at `+0x4c0`, tail-calls `f_7000af9f60` | I |
| `0x7000af9988` | dispatch through `x1` after null, `+0x18` type and `+0xc0` checks; same shape as `f_7000af9850` but calls... | I |
| `0x7000af99d8` | getter for the `+0x18` pointer (vtable `0x70021a9390` slot 4) | I |
| `0x7000af99e0` | constant getter returning 6, the class's kind code | I |
| `0x7000af99e8` | deleting-destructor slot of vtable `0x70021a93d0`: tail-calls free | C |
| `0x7000af99ec` | thunk over `+0x10`/`+0x20` that tail-jumps through the `x7` slot | I |
| `0x7000af9a08` | free() slot of the basic_string-shaped vtable `0x70021a93f8` | C |
| `0x7000af9a0c` | string assign dispatch: type-checks `+0x18` against `x3`, then copies characters with strlen and memmove | I |
| `0x7000af9c54` | the second string copy path (slot 3): calls `f_70008dc780` then strlen/memmove on the buffer | I |
| `0x7000af9db4` | getter returning `LD64[x0 + 0x18]`, the string's type/allocator tag | I |
| `0x7000af9dbc` | constant getter returning 2 (basic_string kind code) | I |
| `0x7000af9dc4` | slot 1 of vtable `0x70021a9438`: stores `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000af9de8` | thunk: base from `+0x8` and half of `+0x18`, tail-dispatch through slot `x4` | I |
| `0x7000af9e04` | allocates a `0x20`-byte node, sets its vtable pointer to `+0x428` and copies the `+0x8` key and `+0x10` pair | I |
| `0x7000af9e48` | equality predicate: compares the `+0x8` field and then the `+0x10` pair of two nodes, returning 0 or 1 | I |
| `0x7000af9e88` | prologue slot of vtable `0x70021a9470`: saves `x0` then calls `f_7001541118` | I |
| `0x7000af9eac` | thunk that tail-dispatches the `x2` slot over `+0x8`/`+0x18` | I |
| `0x7000af9ec8` | allocates a `0x20`-byte node with vtable pointer `+0x460`, copying the `+0x8` and `+0x10` fields | I |
| `0x7000af9f0c` | equality predicate for vtable `0x70021a9470`: `+0x8` compare, then the `+0x10` pair | I |
| `0x7000af9f4c` | `std::vector` range check: reports the length_error message owner at `+0x4c0` and tail-calls `f_7000af`... | C |
| `0x7000af9f60` | copy-constructs a record: word copy, memmove, vector insert | C |
| `0x7000afa240` | appends a record to the vector at this+0 | C |
| `0x7000afa3a8` | recursively destroys a binary tree through +0 and `+0x8` children | I |
| `0x7000afa400` | wrapper that tail-calls the `CURRENT_TRADE_INDEX` page method `f_7000afa410` | C |
| `0x7000afa410` | fills the trade-list labels `TRANSACTION_STATE`, `TRADE_DATE`, `CURRENT_TRADE_INDEX`,... | C |
| `0x7000afa540` | requests a league trades `page` (`league_id`, `trade_status`, `page`, `per_page`) and stores... | C |
| `0x7000afa698` | posts a `league_trade_id` request for the `CURRENT_TRADE` record | C |
| `0x7000afa72c` | second copy of the `league_trade_id` request path: same call sequence as `f_7000afa698` | I |
| `0x7000afa7c0` | third copy of the `league_trade_id` request path, identical to `f_7000afa698` and `f_7000afa72c` | I |
| `0x7000afa854` | league_trade_id request that also carries "`is_approved`", the trade approve POST | C |
| `0x7000afa900` | decodes a trade status: strcmp against "`PROPOSED`", "`ACCEPTED`" and "`COMPLETE`" | C |
| `0x7000afa994` | atoi-parses `x3`[0] into field `+0x98` | I |
| `0x7000afa9e8` | adds the atoi result to field `+0x9c` and stores it | I |
| `0x7000afaa68` | parses the `league_trade` reply into `CURRENT_TRADE`; returns 2 when the... | C |
| `0x7000afab60` | decodes the trade action argument: strcmp against "`approve`" then "`veto`" | C |
| `0x7000afabc8` | builds the `league_trade` request from `mlb_team_id`, `home_team_id` and `away_team_id` and write... | C |
| `0x7000afadac` | constructor: vtable `+0x5a0`, writes `0x100000001` at `+0x98` | I |
| `0x7000afadf4` | slot 0 of the lg_Transactions screen vtable: tail-calls `f_70007e10f0` | I |
| `0x7000afadf8` | deleting destructor wrapper around `f_7000afadf4` | I |
| `0x7000afae1c` | resets the trade-list state: `+0x98` = `0x100000001`, `+0xa0` = 1, `+0xa4`/`+0xa8` cleared | I |
| `0x7000afae54` | slot 7 of the lg_Transactions vtable: tail-calls `f_70007df4d0` | I |
| `0x7000afae58` | fills the trade rows: reads `expiration_date` and groups them as `Trades Proposed`, Accepted and... | C |
| `0x7000afb080` | returns the `+0xe96` pointer, the "`lg_Transactions`" screen name | C |
| `0x7000afb08c` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x780` field | I |
| `0x7000afb0b0` | free() slot of the second basic_string-shaped vtable, `0x70021a9618` | C |
| `0x7000afb0b4` | string assign dispatch for vtable `0x70021a9618`: `+0x18` type check, then strlen and memmove | I |
| `0x7000afb2fc` | string copy path (slot 3 of `0x70021a9618`): `f_70008dc780` then strlen/memmove | I |
| `0x7000afb45c` | getter for the `+0x18` string tag (vtable `0x70021a9618` slot 4) | I |
| `0x7000afb464` | constant getter returning 2 (vtable `0x70021a9618` slot 5) | I |
| `0x7000afb46c` | slot 1 of vtable `0x70021a9658`: stores `x0` at `sp+0x8` and calls `f_7001541118` | I |
| `0x7000afb490` | `x4`-slot thunk over `+0x8`/`+0x18` for vtable `0x70021a9658` | I |
| `0x7000afb4ac` | allocates a `0x20`-byte node with vtable pointer `+0x648`, copying the `+0x8` key | I |
| `0x7000afb4f0` | equality predicate for vtable `0x70021a9658`: `+0x8` then `+0x10` pair compare | I |
| `0x7000afb530` | free() slot of vtable `0x70021a9690` | C |
| `0x7000afb534` | type-checked container accessor (vtable `0x70021a9690`): `+0x18` vs `x3`, then tail-calls `f_700089b3c0` | I |
| `0x7000afb5c0` | dispatch through `x1` behind the null, `+0x18` type and `+0xc0` field guards (vtable `0x70021a9690`) | I |
| `0x7000afb610` | getter for `+0x18` (vtable `0x70021a9690` slot 4) | I |
| `0x7000afb618` | constant getter returning 1 (vtable `0x70021a9690` slot 5) | I |
| `0x7000afb620` | destroy helper for vtable `0x70021a96d0`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afb644` | thunk over `+0x10` with the `+0x20` tag, tail-dispatching slot `x4` | I |
| `0x7000afb660` | free() slot of vtable `0x70021a96f8` | C |
| `0x7000afb664` | same shape: compares `+0x18` with `x3`, allocates, returns 0 | I |
| `0x7000afb6f8` | vtable `0x70021a96f8` slot 3: null/type/`+0xc0` guard then indirect call through `x1` | I |
| `0x7000afb748` | getter for `+0x18` (vtable `0x70021a96f8` slot 4) | I |
| `0x7000afb750` | constant getter returning 6 (vtable `0x70021a96f8` slot 5) | I |
| `0x7000afb758` | free() slot of vtable `0x70021a9738` | C |
| `0x7000afb75c` | `x7`-slot thunk over `+0x10`/`+0x20` for vtable `0x70021a9738` | I |
| `0x7000afb778` | requests `league_settings` for `league_id` and fills `LG_SETTINGS_DATA` with `can_edit` and... | C |
| `0x7000afb8c0` | requests the `league_id` settings list (`LG_SETTINGS_LIST`) and passes it to `f_70018a38a0` | C |
| `0x7000afb934` | byte getter returning `LD8[x0 + 0x98]` | I |
| `0x7000afb93c` | constructor: vtable `+0x798`, clears byte `+0x98` | I |
| `0x7000afb970` | slot 0 of the lg_TeamSettings vtable: tail-calls `f_70007e10f0` | I |
| `0x7000afb974` | deleting destructor wrapper around `f_7000afb970` | I |
| `0x7000afb998` | resets the team-settings view: clears the byte at `+0x98` after calling `f_70007df4cc` | I |
| `0x7000afb9bc` | slot 7 of the lg_TeamSettings vtable: tail-calls `f_70007df4d0` | I |
| `0x7000afb9c0` | empty virtual stub, 7 lines: prologue and return only (vtable `0x70021a97a8` slot 8) | I |
| `0x7000afb9c8` | empty function, 5 lines: prologue and return only | I |
| `0x7000afb9cc` | returns the `+0xea6` pointer, the "`lg_TeamSettings`" screen name | C |
| `0x7000afb9d8` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x6e0` field | I |
| `0x7000afb9fc` | free() slot of the league-settings basic_string vtable `0x70021a9810` | C |
| `0x7000afba00` | string assign dispatch for vtable `0x70021a9810`: `+0x18` type check then strlen/memmove | I |
| `0x7000afbc48` | string copy path slot 3 of vtable `0x70021a9810`: `f_70008dc780` then strlen/memmove | I |
| `0x7000afbda8` | getter for `+0x18` (vtable `0x70021a9810` slot 4) | I |
| `0x7000afbdb0` | constant getter returning 2 (vtable `0x70021a9810` slot 5) | I |
| `0x7000afbdb8` | slot 1 of vtable `0x70021a9850`: saves `x0` and calls `f_7001541118` | I |
| `0x7000afbddc` | thunk over `+0x8`/`+0x18`, tail-dispatching slot `x4` (vtable `0x70021a9850`) | I |
| `0x7000afbdf8` | allocates a `0x20`-byte node with vtable pointer `+0x840` and copies the `+0x8` key | I |
| `0x7000afbe3c` | equality predicate for vtable `0x70021a9850`: `+0x8` compare then the `+0x10` pair | I |
| `0x7000afbe7c` | free() slot of vtable `0x70021a9888` | C |
| `0x7000afbe80` | type-checked accessor for vtable `0x70021a9888`: `+0x18` vs `x3` then tail `f_700089b3c0` | I |
| `0x7000afbf0c` | guarded indirect dispatch through `x1` (vtable `0x70021a9888` slot 3) | I |
| `0x7000afbf5c` | getter for `+0x18` (vtable `0x70021a9888` slot 4) | I |
| `0x7000afbf64` | constant getter returning 1 (vtable `0x70021a9888` slot 5) | I |
| `0x7000afbf6c` | destroy helper for vtable `0x70021a98c8`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afbf90` | thunk over `+0x10`/`+0x20` for vtable `0x70021a98c8` | I |
| `0x7000afbfac` | slot 1 of vtable `0x70021a98f0`: stores `x0` and calls `f_7001541118` | I |
| `0x7000afbfd0` | thunk over `+0x8`/`+0x18` for vtable `0x70021a98f0` | I |
| `0x7000afbfec` | allocates a `0x20`-byte node with vtable pointer `+0x8e0` | I |
| `0x7000afc030` | equality predicate for vtable `0x70021a98f0`: `+0x8` compare, then the `+0x10` pair | I |
| `0x7000afc070` | wrapper that tail-calls the `CURRENT_PAGE` method `f_7000afc080` | C |
| `0x7000afc080` | paging label: writes the `CURRENT_PAGE` and `TOTAL_PAGES` strings into the `+0x518` labels object | C |
| `0x7000afc140` | requests the league events `page` (`league_id`, `page`) and stores the reply in `LGEDATA` | C |
| `0x7000afc1d0` | parses "`events.total_pages`" with atoi into the `LGEDATA` page count | C |
| `0x7000afc2c8` | constructor: vtable `+0x948`, sets count 1 | I |
| `0x7000afc300` | slot 0 of the lg_Events vtable: tail-calls `f_70007e10f0` | I |
| `0x7000afc304` | deleting destructor wrapper around `f_7000afc300` | I |
| `0x7000afc328` | sets the 32-bit field at `+0x98` to 1 (lg_Events slot 6) | I |
| `0x7000afc334` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021a9958` slot 7) | I |
| `0x7000afc338` | refreshes the events total_pages label: subtracts 1 from the parsed count and updates the `+0x518`... | C |
| `0x7000afc400` | returns the `+0x46f` pointer, the "`lg_Events`" screen name | C |
| `0x7000afc40c` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x520` field | I |
| `0x7000afc430` | free() slot of the lg_Events basic_string vtable `0x70021a99c0` | C |
| `0x7000afc434` | string assign dispatch for vtable `0x70021a99c0`: `+0x18` type check, strlen/memmove | I |
| `0x7000afc67c` | string copy path slot 3 of vtable `0x70021a99c0`: `f_70008dc780` then strlen/memmove | I |
| `0x7000afc7dc` | getter for `+0x18` (vtable `0x70021a99c0` slot 4) | I |
| `0x7000afc7e4` | constant getter returning 2 (vtable `0x70021a99c0` slot 5) | I |
| `0x7000afc7ec` | slot 1 of vtable `0x70021a9a00`: stores `x0` then calls `f_7001541118` | I |
| `0x7000afc810` | thunk over `+0x8`/`+0x18` for vtable `0x70021a9a00` | I |
| `0x7000afc82c` | allocates a `0x20`-byte node with vtable pointer `+0x9f0` | I |
| `0x7000afc870` | equality predicate for vtable `0x70021a9a00`: `+0x8` then the `+0x10` pair | I |
| `0x7000afc8b0` | free() slot of vtable `0x70021a9a38` | C |
| `0x7000afc8b4` | type-checked accessor for vtable `0x70021a9a38`: `+0x18` vs `x3`, tail `f_700089b3c0` | I |
| `0x7000afc940` | guarded dispatch through `x1` for vtable `0x70021a9a38` slot 3 | I |
| `0x7000afc990` | getter for `+0x18` (vtable `0x70021a9a38` slot 4) | I |
| `0x7000afc998` | constant getter returning 1 (vtable `0x70021a9a38` slot 5) | I |
| `0x7000afc9a0` | destroy helper for vtable `0x70021a9a78`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afc9c4` | thunk over `+0x10`/`+0x20` for vtable `0x70021a9a78` | I |
| `0x7000afc9e0` | requests the `league_id` all-star data into `LG_AS_DATA` | C |
| `0x7000afca5c` | sends a league "`action`" request and compares the 16-bit field at `+0x98` with 3 | C |
| `0x7000afcad8` | calls `f_70008bbc30` with a stack u16 and flag 1 | I |
| `0x7000afcb1c` | constructor: vtable `+0xad8`, clears u16 `+0x98` | I |
| `0x7000afcb50` | slot 0 of the lg_AdvancementStatus vtable: tail-calls `f_70007e10f0` | I |
| `0x7000afcb54` | deleting destructor wrapper around `f_7000afcb50` | I |
| `0x7000afcb78` | resets the advancement view: clears the 16-bit field at `+0x98` after `f_70007df4cc` | I |
| `0x7000afcb9c` | slot 7 of the lg_AdvancementStatus vtable: tail-calls `f_70007df4d0` | I |
| `0x7000afcba0` | returns the `+0x55f` pointer, the "`lg_AdvancementStatus`" screen name | C |
| `0x7000afcbac` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x398` field | I |
| `0x7000afcbd0` | free() slot of the advancement basic_string vtable `0x70021a9b50` | C |
| `0x7000afcbd4` | string assign dispatch for vtable `0x70021a9b50`: `+0x18` type check then strlen/memmove | I |
| `0x7000afce1c` | string copy path slot 3 of vtable `0x70021a9b50`: `f_70008dc780` then strlen/memmove | I |
| `0x7000afcf7c` | getter for `+0x18` (vtable `0x70021a9b50` slot 4) | I |
| `0x7000afcf84` | constant getter returning 2 (vtable `0x70021a9b50` slot 5) | I |
| `0x7000afcf8c` | slot 1 of vtable `0x70021a9b90`: stores `x0` and calls `f_7001541118` | I |
| `0x7000afcfb0` | thunk over `+0x8`/`+0x18` for vtable `0x70021a9b90` | I |
| `0x7000afcfcc` | allocates a `0x20`-byte node with vtable pointer `+0xb80` | I |
| `0x7000afd010` | equality predicate for vtable `0x70021a9b90`: `+0x8` compare then `+0x10` pair | I |
| `0x7000afd050` | free() slot of vtable `0x70021a9bc8` | C |
| `0x7000afd054` | type-checked accessor for vtable `0x70021a9bc8`: `+0x18` vs `x3`, tail `f_700089b3c0` | I |
| `0x7000afd0e0` | guarded dispatch through `x1` for vtable `0x70021a9bc8` slot 3 | I |
| `0x7000afd130` | getter for `+0x18` (vtable `0x70021a9bc8` slot 4) | I |
| `0x7000afd138` | constant getter returning 1 (vtable `0x70021a9bc8` slot 5) | I |
| `0x7000afd140` | destroy helper for vtable `0x70021a9c08`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afd164` | thunk over `+0x10`/`+0x20` for vtable `0x70021a9c08` | I |
| `0x7000afd180` | fills the `player` card colours (`primary_hue`, `primary_saturation`, `primary_brightness`) for t... | C |
| `0x7000afd350` | 32-bit getter returning `LD32[x0 + 0x9c]` | I |
| `0x7000afd358` | constructor: vtable `+0xc68`, zeroes `+0x98` and `+0x18` | I |
| `0x7000afd38c` | ddPlayerCardInfo slot 0: releases the card source at object`+0x90`/`+0xf8` then tail-calls `f_70007e10f0` | I |
| `0x7000afd418` | deleting destructor wrapper around `f_7000afd38c` | I |
| `0x7000afd43c` | slot 6: calls the virtual method at vtable `+0x8` of the `+0xf8` object and clears the `+0x98` pointer | I |
| `0x7000afd4a0` | slot 7: null-guards the `+0x90`/`+0xf8`/`+0x18` chain and calls its virtual method | I |
| `0x7000afd4e0` | wrapper that tail-calls the PAGE method `f_7000afd4f0` | C |
| `0x7000afd4f0` | PAGE label builder: writes the page counter and the `0x3e190000` float into the `+0x158` label fields | C |
| `0x7000afd704` | sets the `BAR_PAGE` / `bar_page` stat bar for the card using "`player.is_pitcher`" | C |
| `0x7000afd848` | updates the stat-bar page count from "`statbars.statpage.vcount`" | C |
| `0x7000afd9a8` | returns the card's stat page value, or 0 when the `ddPlayerCardInfo` lookup fails | C |
| `0x7000afda20` | constructor: vtable `+0xd18`, clears `+0x98` | I |
| `0x7000afda54` | slot 0 of the dd_PlayerCard vtable: tail-calls `f_70007e10f0` | I |
| `0x7000afda58` | deleting destructor wrapper around `f_7000afda54` | I |
| `0x7000afda7c` | clears the 32-bit field at `+0x98` (dd_PlayerCard slot 6) | I |
| `0x7000afda84` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021a9d28` slot 7) | I |
| `0x7000afda88` | dd_PlayerCard slot 8: looks the entry up in the `+0x7d0` table and re-applies it via `f_7000df0df8` | I |
| `0x7000afdaf8` | returns the `+0xee3` pointer, the "`ddPlayerCardInfo`" screen name | C |
| `0x7000afdb04` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x7d8` field | I |
| `0x7000afdb28` | returns the `+0x295` pointer, the "`dd_PlayerCard`" screen name | C |
| `0x7000afdb34` | writes a two-pointer result: the `+0x718` object `+0x10` and the `+0x7e0` field | I |
| `0x7000afdb58` | free() slot of the dd_PlayerCard basic_string vtable `0x70021a9d90` | C |
| `0x7000afdb5c` | string assign dispatch for vtable `0x70021a9d90`: `+0x18` type check then strlen/memmove | I |
| `0x7000afdda4` | string copy path slot 3 of vtable `0x70021a9d90`: `f_70008dc780` then strlen/memmove | I |
| `0x7000afdf04` | getter for `+0x18` (vtable `0x70021a9d90` slot 4) | I |
| `0x7000afdf0c` | constant getter returning 2 (vtable `0x70021a9d90` slot 5) | I |
| `0x7000afdf14` | slot 1 of vtable `0x70021a9dd0`: stores `x0` and calls `f_7001541118` | I |
| `0x7000afdf38` | thunk over `+0x8`/`+0x18` for vtable `0x70021a9dd0` | I |
| `0x7000afdf54` | allocates a `0x20`-byte node with vtable pointer `+0xdc0` | I |
| `0x7000afdf98` | equality predicate for vtable `0x70021a9dd0`: `+0x8` then `+0x10` pair compare | I |
| `0x7000afdfd8` | free() slot of vtable `0x70021a9e08` | C |
| `0x7000afdfdc` | type-checked accessor for vtable `0x70021a9e08`: `+0x18` vs `x3`, tail `f_700089b3c0` | I |
| `0x7000afe068` | guarded dispatch through `x1` for vtable `0x70021a9e08` slot 3 | I |
| `0x7000afe0b8` | getter for `+0x18` (vtable `0x70021a9e08` slot 4) | I |
| `0x7000afe0c0` | constant getter returning 1 (vtable `0x70021a9e08` slot 5) | I |
| `0x7000afe0c8` | destroy helper for vtable `0x70021a9e48`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afe0ec` | thunk over `+0x10`/`+0x20` for vtable `0x70021a9e48` | I |
| `0x7000afe108` | slot 1 of vtable `0x70021a9e70`: stores `x0` and calls `f_7001541118` | I |
| `0x7000afe12c` | thunk forwarding the `x3` slot over `+0x8`/`+0x18` (vtable `0x70021a9e70`) | I |
| `0x7000afe148` | allocates a `0x20`-byte node with vtable pointer `+0xe60` | I |
| `0x7000afe18c` | equality predicate for vtable `0x70021a9e70`: `+0x8` compare then `+0x10` pair | I |
| `0x7000afe1cc` | free() slot of vtable `0x70021a9ea8` | C |
| `0x7000afe1d0` | type-checked accessor for vtable `0x70021a9ea8`: `+0x18` vs `x3`, tail `f_700089b3c0` | I |
| `0x7000afe25c` | guarded dispatch through `x1` for vtable `0x70021a9ea8` slot 3 | I |
| `0x7000afe2ac` | getter for `+0x18` (vtable `0x70021a9ea8` slot 4) | I |
| `0x7000afe2b4` | constant getter returning 1 (vtable `0x70021a9ea8` slot 5) | I |
| `0x7000afe2bc` | destroy helper for vtable `0x70021a9ee8`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000afe2e0` | thunk over `+0x10`/`+0x20` for vtable `0x70021a9ee8` | I |
| `0x7000afe2fc` | rebuilds `DD_LINEUP_DATA` from `LINEUPS`: strcmp on `position`, with `BENCH` as the alternative | C |
| `0x7000afe4f8` | looks up the `CURRENT_PLAYER` node at `+0x68` and returns 0 when the lookup fails | C |
| `0x7000afe570` | assigns the selected player to `display_position`, formatting the "`^c%d^%s`" colour tag with snp... | C |
| `0x7000afe72c` | formats the selected DD lineup player row: reads `CURRENT_PLAYER`/`lineup_position` and snprintfs... | C |
| `0x7000afe8f4` | writes the arena team's DD lineup card: selected and candidate player rows, name/description thro... | C |
| `0x7000afec08` | writes the candidate player row for the `CURRENT_PLAYER`/`lineup_position` pair; both exits return 0 | C |
| `0x7000afed54` | writes the assign-selected-player record carrying `lineup_position` and `order_index` for the are... | C |
| `0x7000afef40` | constructor: vtable from `+0xfa8` | I |
| `0x7000afef70` | dd_Lineups vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | C |
| `0x7000afef74` | deleting destructor wrapper around `f_7000afef70` | I |
| `0x7000afef98` | dd_Lineups vtable slot 6 thunk to `f_70007df4cc` (base teardown) | C |
| `0x7000afef9c` | dd_Lineups vtable slot 7 thunk to `f_70007df4d0` (base property update) | C |
| `0x7000afefa0` | returns this`+0x7fb`, the `dd_Lineups` class-name string for vtable slot 4 | C |
| `0x7000afefac` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0x728]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000afefd0` | destructor thunk: tail-calls free on the object; vtable `0x70021aa020` slot 1 of 6 | C |
| `0x7000afefd4` | keyed tree lookup: on a `+0x18` match with `x3` it walks the `+0x10` node and tail-calls `f_700089b3c0`;... | I |
| `0x7000aff060` | guarded virtual dispatch: needs `x1`, a `+0x18` match and a non-null `+0xc0`, then jumps through the po... | I |
| `0x7000aff0b0` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa020` | I |
| `0x7000aff0b8` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa020` | I |
| `0x7000aff0c0` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object to its owner; vtable `0x70021`... | I |
| `0x7000aff0e4` | adjustor thunk: rebases `x0` to `x8` + (`[x0+0x20]` >> 1) and dispatches through the loaded slot; vtabl... | I |
| `0x7000aff100` | destructor thunk: tail-calls free; slot 1 of the string-owner interface at vtable `0x70021aa088` | C |
| `0x7000aff104` | string copy-assign: strlen then memmove into the node's buffer, first resolved by `f_70008dc780`; s... | I |
| `0x7000aff34c` | string move-assign twin of `0x7000aff104`: `f_70008dc780` first, then memmove; slot 3 of vtable `0x700`... | I |
| `0x7000aff4ac` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa088` | I |
| `0x7000aff4b4` | returns the constant 2; slot 5 kind tag of vtable `0x70021aa088` | I |
| `0x7000aff4bc` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aa0c8` | I |
| `0x7000aff4e0` | adjustor thunk: rebases `x0` to `x8` + (`[x0+0x18]` >> 1) then dispatches through the loaded slot; vtab... | I |
| `0x7000aff4fc` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0xb8+0x10`; vtable... | I |
| `0x7000aff540` | key equality test: `+0x8` pointer comparison then the `+0x10` pair, returning 1 when both match; slot... | I |
| `0x7000aff580` | splits the DD rotation/pitcher data: strcmp on the requested kind picks `DD_ROTATION_DATA` or... | C |
| `0x7000aff704` | looks up `CURRENT_PLAYER` under the `+0x68` subtree with `f_70007dbf20` and runs `f_7000a64520` on the hit | C |
| `0x7000aff774` | snprintfs the `CURRENT_PLAYER` `display_name` as "`^c%d^%s`" for the `DD_ASSIGN_SELECTED_PLAYER` row | C |
| `0x7000aff910` | reads `arena_pitching_rotation` for the arena team and writes the `ROTATION` and `BULLPEN` data b... | C |
| `0x7000affa3c` | writes the `player1[pitching_position]` and `pitching_role` entries for the arena pitcher picked... | C |
| `0x7000affbc0` | constructor: vtable from `+0x168` | I |
| `0x7000affbf0` | dd_PitchingRotation vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | C |
| `0x7000affbf4` | deleting destructor wrapper around `f_7000affbf0` | I |
| `0x7000affc18` | dd_PitchingRotation vtable slot 6 thunk to `f_70007df4cc` | C |
| `0x7000affc1c` | dd_PitchingRotation vtable slot 7 thunk to `f_70007df4d0` | C |
| `0x7000affc20` | returns this`+0x86c`, the `dd_PitchingRotation` class-name string for vtable slot 4 | C |
| `0x7000affc2c` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0x7a0]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000affc50` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa1e0` | C |
| `0x7000affc54` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000affce0` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000affd30` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa1e0` | I |
| `0x7000affd38` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa1e0` | I |
| `0x7000affd40` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa220` slot 1 | I |
| `0x7000affd64` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aa220` slot 2 | I |
| `0x7000affd80` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa248` | C |
| `0x7000affd84` | string copy-assign: strlen + memmove into the node buffer via `f_70008dc780`; slot 2 of vtable `0x70`... | I |
| `0x7000afffcc` | string move-assign twin: `f_70008dc780` then memmove; slot 3 of vtable `0x70021aa248` | I |

</details>
<details>
<summary><code>0x7000b00000</code> to <code>0x7000b3ffff</code> · 803 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000b0012c` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa248` | I |
| `0x7000b00134` | returns the constant 2; slot 5 kind tag of vtable `0x70021aa248` | I |
| `0x7000b0013c` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aa288` | I |
| `0x7000b00160` | adjustor thunk: rebases to `x8` + (`[x0+0x18]` >> 1) and dispatches; vtable `0x70021aa288` slot 2 | I |
| `0x7000b0017c` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0x278+0x10`; vtabl... | I |
| `0x7000b001c0` | key equality test on the `+0x8` pointer and `+0x10` pair, returning 1 when both match; slot 4 of vtab... | I |
| `0x7000b00200` | applies `f_700092b004` to the squad at engine`+0x350` | I |
| `0x7000b00280` | calls `f_700092b3fc` on the `+0x350` squad when present | I |
| `0x7000b002bc` | creates a squad entry with operator new, fills `+0xb6` | I |
| `0x7000b003a8` | builds a `RAID` entry: reads `UNIVERSAL_PROFILE_VIEW`'s `response` and copies its `name` and... | C |
| `0x7000b004b0` | tail-calls `f_7000b004c0`, the property writer that declares `MOST_PLAYED_HAS_RECORD` | C |
| `0x7000b004c0` | declares the most-played history record at `+0x308` (0.15/2.0 float fields) and finishes through f_... | C |
| `0x7000b006e0` | constructor: vtable from `+0x310` | I |
| `0x7000b00710` | ol_ChallengeReview vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | C |
| `0x7000b00714` | deleting destructor wrapper around `f_7000b00710` | I |
| `0x7000b00738` | slot 6 of ol_ChallengeReview: base `f_70007df4cc` then tail-call `f_7000b0075c`, which reloads Challe... | C |
| `0x7000b0075c` | reads the `ChallengeOptions` entry's `CHALLENGETYPE` field (`+0x26` byte) and dispatches on the... | C |
| `0x7000b00890` | resolves the object with `f_70008dc780`, checks its `+0x318` table, then forwards to `f_70007df4d0` wit... | I |
| `0x7000b00918` | emits the challenge review's year-by-year player history rows from `UNIVERSAL_PROFILE_VIEW` (... | C |
| `0x7000b00d00` | returns this`+0xd99`, the `ol_ChallengeReview` class-name string for vtable slot 4 | C |
| `0x7000b00d0c` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0xcc0]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000b00d30` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa388` | C |
| `0x7000b00d34` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b00dc0` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b00e10` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa388` | I |
| `0x7000b00e18` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa388` | I |
| `0x7000b00e20` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa3c8` slot 1 | I |
| `0x7000b00e44` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aa3c8` slot 2 | I |
| `0x7000b00e60` | constructor: vtable `+0x3e0` then 45 more initialisation ops | I |
| `0x7000b00e90` | ol_ChallengeRequest vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | C |
| `0x7000b00e94` | unreachable trap stub, 4 bytes with 1 `rt_udf` site: a pure-virtual vtable slot | I |
| `0x7000b00e98` | vtable slot 1 thunk to `f_70007df4cc` (base teardown) in the `ChallengeOptions` overlay object | C |
| `0x7000b00e9c` | vtable slot 2 thunk to `f_70007df4d0` (base property update) in the `ChallengeOptions` overlay object | C |
| `0x7000b00ea0` | loads the `ChallengeOptions` schema with `f_70018a38a0` and registers each option (enum/int validat... | C |
| `0x7000b00f98` | allocates a `0x1e0`-byte object, writes 1 and `0x101` | I |
| `0x7000b01098` | builds the `ChallengeOptions` view pairs at `+0x2b8` and `+0x350`, allocating the row with operator new | C |
| `0x7000b01134` | resolves `ChallengeOptions` and stores each `CHALLENGE_FORCED_OPTIONS` entry's `type` into the fo... | C |
| `0x7000b01268` | allocates `0x10` bytes at engine`+0x2b8` and inits it | I |
| `0x7000b012c0` | iterates the `ChallengeOptions` vector at `+0xc48` and builds each option, bounds-checked by f_7000... | C |
| `0x7000b014e0` | tail-call chain step: forwards all arguments to `f_7000b014f0` (16-byte body, no other work) | I |
| `0x7000b014f0` | tail-call chain step: forwards all arguments to `f_7000b01500` (16-byte body) | I |
| `0x7000b01500` | tail-call chain step into `f_7000b01510`, the function that declares the `CHALLENGE_OPTION` property | C |
| `0x7000b01510` | declares the `CHALLENGE_OPTION` property block at `+0x480` (float fields at `+0x54`/`+0x64`) and tail-c... | C |
| `0x7000b01758` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa518` | C |
| `0x7000b0175c` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b017e8` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b01838` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa518` | I |
| `0x7000b01840` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa518` | I |
| `0x7000b01848` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa558` slot 1 | I |
| `0x7000b0186c` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aa558` slot 2 | I |
| `0x7000b01888` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa580` | C |
| `0x7000b0188c` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b01918` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b01968` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa580` | I |
| `0x7000b01970` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa580` | I |
| `0x7000b01978` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa5c0` slot 1 | I |
| `0x7000b0199c` | adjustor thunk with 2 trap sites: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches through the loa... | I |
| `0x7000b019c0` | tail-call chain step into `f_7000b019d0`, which declares the `SELECTED_OPTION_IDX` property | C |
| `0x7000b019d0` | declares `SELECTED_OPTION_IDX` at base `+0x570`: a 16-bit flag at `+0x16` and the name pointer taken... | C |
| `0x7000b01a7c` | copies byte `+0x11b` when (`x1+0x26`)&`0x3f` equals `0x10` | I |
| `0x7000b01ab0` | handles nodes of type `0x13`, copying via `f_700154104c` | I |
| `0x7000b01bc4` | loads the `SEARCH_FILTER` block (`x0+0x8`) and writes its `page` index through `f_7000a14360` | C |
| `0x7000b01c38` | constructor: vtable `+0xe90`, zeroes `+0x98`/`+0xb0`/`+0xb8` | I |
| `0x7000b01c7c` | destructor: vtable `+0xe90`, frees the `+0xb0` tree | I |
| `0x7000b01cb4` | deleting destructor wrapper around `f_7000b01c7c` | I |
| `0x7000b01ce0` | rebuilds the `FilteringOverlay`'s `category_filters` and `search_filters` tables from the... | C |
| `0x7000b01ebc` | turns a `search_filter` index in `x4` into its filter descriptor, bounds-checked by `f_70008bf240` | C |
| `0x7000b01fb0` | trap-guarded tail thunk to `f_70007df4d0` (3 `rt_udf` sites, no other work shown) | I |
| `0x7000b01fc0` | walks the filter table at `+0xe98` and emits every entry through `f_7000df0aa0`/`f_7000df0dd4`; slot 8 | I |
| `0x7000b02114` | returns this`+0xc00`, the `FilteringOverlay` class-name string for vtable slot 4 | C |
| `0x7000b02120` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0xea0]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000b02144` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa698` | C |
| `0x7000b02148` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b021d4` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b02224` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa698` | I |
| `0x7000b0222c` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa698` | I |
| `0x7000b02234` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa6d8` slot 1 | I |
| `0x7000b02258` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aa6d8` slot 2 | I |
| `0x7000b02274` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa700` | C |
| `0x7000b02278` | string copy-assign: strlen + memmove into the node buffer via `f_70008dc780`; slot 2 of vtable `0x70`... | I |
| `0x7000b024c0` | string move-assign twin: `f_70008dc780` then memmove; slot 3 of vtable `0x70021aa700` | I |
| `0x7000b02620` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa700` | I |
| `0x7000b02628` | returns the constant 2; slot 5 kind tag of vtable `0x70021aa700` | I |
| `0x7000b02630` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aa740` | I |
| `0x7000b02654` | adjustor thunk: rebases to `x8` + (`[x0+0x18]` >> 1) and dispatches; vtable `0x70021aa740` slot 2 | I |
| `0x7000b02670` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0x730+0x10`; vtabl... | I |
| `0x7000b026b4` | key equality test on the `+0x8` pointer and `+0x10` pair, returning 1 when both match; slot 4 of vtab... | I |
| `0x7000b026f4` | recursively frees the binary tree at `x1` (children +0, +8) | I |
| `0x7000b0274c` | reset handler: clears the byte at `+0x98` to zero and returns 0 | I |
| `0x7000b02758` | forwards to `f_7000ac38d8` and returns 0 | I |
| `0x7000b02770` | forwards to `f_7000ac38d8` and returns 0 | I |
| `0x7000b02788` | forwards to `f_7000ac38d8` and returns 0 | I |
| `0x7000b027a0` | forwards to `f_7000ac38d8` and returns 0 | I |
| `0x7000b027b8` | advances byte state `+0x98` up to 4, then refreshes | I |
| `0x7000b027e0` | decrements byte state `+0x98`, clamping at 0, then refreshes | I |
| `0x7000b0280c` | triggers the position_player_duty action and returns 0 | C |
| `0x7000b02824` | builds command `0x5c85` and dispatches position_player_duty | C |
| `0x7000b028f0` | tail-call chain step into `f_7000b02900`, which declares the `SELECTED_MENU_INDEX` property | C |
| `0x7000b02900` | declares the menu-state block at `+0x680` (`SELECTED_MENU_INDEX`, `FACESCAN_ACTIVE`,... | C |
| `0x7000b02b38` | starts `SaveUserInventory` when the `+0xf38` object is ready | C |
| `0x7000b02b80` | walks `mission_ids` and emits a formatted progress row per `mission`, including the `is_complete`... | C |
| `0x7000b02e20` | constructor: vtable `+0x870`, zeroes `+0x98` through `+0xf8` | I |
| `0x7000b02e90` | `BpCustomize` slot 6: runs base `f_70007df4cc` and `f_7000b02ebc`, then clears the byte at `+0xf8` | C |
| `0x7000b02ebc` | looks up resource `0xd06` through object`+0x760` | I |
| `0x7000b02fa4` | `BpCustomize` slot 7: forwards `x1` to `f_70007df4d0`; for a negative index it calls `f_7000d25870` first | I |
| `0x7000b03004` | slot 8 thunk: dispatches through the virtual entry at `[x0]+0x48` and then returns the same `x0` | I |
| `0x7000b03030` | `BpCustomize` slot 9: prepares the element list with `f_7000df0e34`/`f_7000df0aa0` and adds items with... | I |
| `0x7000b0315c` | destructor: calls `f_70007e10f0` then frees this | I |
| `0x7000b03180` | returns this`+0x824`, the `BpCustomize` class-name string for vtable slot 4 | C |
| `0x7000b0318c` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0x8b8]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000b031b0` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa8e8` | C |
| `0x7000b031b4` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b03240` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b03290` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa8e8` | I |
| `0x7000b03298` | returns the constant 1; slot 5 kind tag of vtable `0x70021aa8e8` | I |
| `0x7000b032a0` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aa928` slot 1 | I |
| `0x7000b032c4` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aa928` slot 2 | I |
| `0x7000b032e0` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aa950` | C |
| `0x7000b032e4` | string copy-assign: strlen + memmove into the node buffer via `f_70008dc780`; slot 2 of vtable `0x70`... | I |
| `0x7000b0352c` | string move-assign twin: `f_70008dc780` then memmove; slot 3 of vtable `0x70021aa950` | I |
| `0x7000b0368c` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aa950` | I |
| `0x7000b03694` | returns the constant 2; slot 5 kind tag of vtable `0x70021aa950` | I |
| `0x7000b0369c` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aa990` | I |
| `0x7000b036c0` | adjustor thunk: rebases to `x8` + (`[x0+0x18]` >> 1) and dispatches; vtable `0x70021aa990` slot 2 | I |
| `0x7000b036dc` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0x980+0x10`; vtabl... | I |
| `0x7000b03720` | key equality test on the `+0x8` pointer and `+0x10` pair, returning 1 when both match; slot 4 of vtab... | I |
| `0x7000b03760` | counts free players: compares `f_70008c9d68` with 4 | I |
| `0x7000b03790` | logs the free-player list size via `f_70008c97e0` | C |
| `0x7000b037ac` | sets a free-player flag with argument 1 via `f_70008c9d40` | I |
| `0x7000b037cc` | reads `ARENA_PANELS`, compares the mode id against `0xea61` and checks `DiamondDynasty`/item_exclusiv... | C |
| `0x7000b03850` | compares the `+0xa8` object's value against `0xea61` | I |
| `0x7000b0389c` | releases the `ARENA_PANELS` panel held at `+0xa0` through `f_70015411f0` and clears the field | C |
| `0x7000b038d8` | forwards to `f_7000943fa0` and returns 0 | I |
| `0x7000b038f0` | clears the `DiamondDynasty` field `+0x268` | C |
| `0x7000b03910` | returns 0 | I |
| `0x7000b03918` | posts an `ARENA_NOTIF` of the requested `type` to the notification list, resolving the `type` thr... | C |
| `0x7000b03980` | fills the `P_DATA` `program`'s `reward` and `item` rows, reading the `program` id at `+0x1b8` | C |
| `0x7000b03af0` | tail-call chain step into `f_7000b03b00`, which declares the `OP_PLAYER_TOTAL_CARDS` property | C |
| `0x7000b03b00` | declares the opponent-team property block at `+0x9b0` (`OP_TEAM_LOGO`/NAME/`RATING`/RANK/AVG/ERA) a... | C |
| `0x7000b03e74` | constructor: vtable `+0xab0`, allocates `0x10`, clears `+0xa8`/`+0xb0` | I |
| `0x7000b03f04` | dd_NavDiamondDynasty slot 0: sets the vtable at `+0xab0`, frees the `+0x98` sub-object, then construc... | C |
| `0x7000b03f74` | deleting destructor wrapper around `f_7000b03f04` | I |
| `0x7000b03f98` | builds the DD nav badge rows: `BADGE%d`/`BEST%d` labels and the `2500+` text from the DD profile;... | C |
| `0x7000b04468` | dd_NavDiamondDynasty slot 6: reloads the `PopupTab` widget and resolves its DD data with `f_700090`... | C |
| `0x7000b04574` | dd_NavDiamondDynasty slot 7: forwards to `f_70007df4d0`, and for a negative index tail-calls f_7000... | I |
| `0x7000b045c0` | returns the `dd_NavDiamondDynasty` or `dd_NavDiamondDynasty_BETA` name string depending on one bi... | C |
| `0x7000b045f4` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0xac0]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000b04618` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aab38` | C |
| `0x7000b0461c` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b046a8` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b046f8` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aab38` | I |
| `0x7000b04700` | returns the constant 1; slot 5 kind tag of vtable `0x70021aab38` | I |
| `0x7000b04708` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aab78` slot 1 | I |
| `0x7000b0472c` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aab78` slot 2 | I |
| `0x7000b04748` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aaba0` | C |
| `0x7000b0474c` | string copy-assign: strlen + memmove into the node buffer via `f_70008dc780`; slot 2 of vtable `0x70`... | I |
| `0x7000b04994` | string move-assign twin: `f_70008dc780` then memmove; slot 3 of vtable `0x70021aaba0` | I |
| `0x7000b04af4` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aaba0` | I |
| `0x7000b04afc` | returns the constant 2; slot 5 kind tag of vtable `0x70021aaba0` | I |
| `0x7000b04b04` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aabe0` | I |
| `0x7000b04b28` | adjustor thunk: rebases to `x8` + (`[x0+0x18]` >> 1) and dispatches; vtable `0x70021aabe0` slot 2 | I |
| `0x7000b04b44` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0xbd0+0x10`; vtabl... | I |
| `0x7000b04b88` | key equality test on the `+0x8` pointer and `+0x10` pair, returning 1 when both match; slot 4 of vtab... | I |
| `0x7000b04bc8` | rebuilds `DYNAMIC_PANELS` from the items list | C |
| `0x7000b04c00` | lists the `RECENT` `items` as `CARD%d` rows, pulling each `item` through `f_7000a659c0` and f_7000a... | C |
| `0x7000b04d10` | tail-call chain step: forwards all arguments to `f_7000b04d20` (16-byte body, no other work) | I |
| `0x7000b04d20` | writes 0.15 float at `+0xac0+0x64` and value at `+0x54` | I |
| `0x7000b04ecc` | constructor: vtable from `+0xc38` | I |
| `0x7000b04efc` | dd_Home vtable slot 0 thunk: tail-calls `f_70007e10f0`, the widget constructor | C |
| `0x7000b04f00` | deleting destructor: calls `f_7000b04efc` then frees | C |
| `0x7000b04f24` | dd_Home slot 6: calls `f_70007df4cc` and `f_70008e0510` then tail-calls the `DiamondDynasty` resolver f... | C |
| `0x7000b04f3c` | dd_Home vtable slot 7 thunk to `f_70007df4d0` | C |
| `0x7000b04f40` | slot 8: reads the property id at +0 and passes the `+0xdf0` table to `f_7000df0aa0` with count 0 | I |
| `0x7000b04f80` | builds the `DYNAMIC_PANELS` tile grid, naming each cell `CARD_%d_%d` from the `Tiles` `item` list | C |
| `0x7000b050e0` | loads the `RECENT` `items` under the `+0x176` subtree and writes each as a `CARD%d` row | C |
| `0x7000b051d8` | returns this`+0xf74`, the `dd_Home` class-name string for vtable slot 4 | C |
| `0x7000b051e4` | fills a `0x18`-byte property tuple at `x8` from [`[x9+0xdf8]`] and [`[x10+0x718]+0x10`]; slot 10 | I |
| `0x7000b05208` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aacb0` | C |
| `0x7000b0520c` | keyed tree lookup: `+0x18` against `x3`, then the `+0x10` node, tail-calling `f_700089b3c0`; slot 2 of vt... | I |
| `0x7000b05298` | guarded virtual dispatch through `x1` after checking `x1`, a `+0x18` match and `[x1+0xc0]`; slot 3 of vta... | I |
| `0x7000b052e8` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aacb0` | I |
| `0x7000b052f0` | returns the constant 1; slot 5 kind tag of vtable `0x70021aacb0` | I |
| `0x7000b052f8` | calls `f_700088feb8` then tail-calls `f_70008b8530` to attach the object; vtable `0x70021aacf0` slot 1 | I |
| `0x7000b0531c` | adjustor thunk: rebases to `x8` + (`[x0+0x20]` >> 1) and dispatches; vtable `0x70021aacf0` slot 2 | I |
| `0x7000b05338` | destructor thunk: tail-calls free; slot 1 of vtable `0x70021aad18` | C |
| `0x7000b0533c` | string copy-assign: strlen + memmove into the node buffer via `f_70008dc780`; slot 2 of vtable `0x70`... | I |
| `0x7000b05584` | string move-assign twin: `f_70008dc780` then memmove; slot 3 of vtable `0x70021aad18` | I |
| `0x7000b056e4` | returns the 64-bit field at `+0x18`; slot 4 getter of vtable `0x70021aad18` | I |
| `0x7000b056ec` | returns the constant 2; slot 5 kind tag of vtable `0x70021aad18` | I |
| `0x7000b056f4` | runs `f_7001541118` on the object; slot 1 of vtable `0x70021aad58` | I |
| `0x7000b05718` | adjustor thunk: rebases to `x8` + (`[x0+0x18]` >> 1) and dispatches; vtable `0x70021aad58` slot 2 | I |
| `0x7000b05734` | allocates `0x20` bytes with `f_7001541064` and builds a vtable wrapper pointing at `+0xd48+0x10`; vtabl... | I |
| `0x7000b05778` | key equality test on the `+0x8` pointer and `+0x10` pair (2 trap sites); slot 4 of vtable `0x70021aad58` | I |
| `0x7000b057c0` | parses the DD `response`'s `mode`/`data` blocks (`SINGLE_PLAYER` vs `MULTIPLAYER`) and fills the... | C |
| `0x7000b06060` | clears the int at `+0x268` on the `DiamondDynasty` global | C |
| `0x7000b06080` | parses the string option with strlen and memmove, tail `f_7000b06254` | C |
| `0x7000b06254` | tests whether the `+0x1348` and `+0x1350` pair is empty | I |
| `0x7000b0627c` | returns 0 if `x3` is null; otherwise fetches the `DiamondDynasty` object and hands the... | C |
| `0x7000b062c4` | same guarded label registration for the multiplayer reward row: bails on a null `x3`, then feeds f_... | C |
| `0x7000b06380` | builds the `CARD%d` pack-`preview` text with sprintf and reads the `only_packs`, `preview`,... | C |
| `0x7000b064c0` | parses the season info block: reads `ratings`, `rewards` and `rating_coop` and builds the coopera... | C |
| `0x7000b066e0` | 16-byte tail-call thunk that jumps straight into `f_7000b066f0`, the slot 335 widget binder | I |
| `0x7000b066f0` | slot 335 UI binder: writes the layout fields at `+0xbf0` of the object (floats and pointers) and ta... | C |
| `0x7000b068bc` | constructor: type table `+0xe40` at `+0x0` | I |
| `0x7000b068ec` | vtable slot 0 destructor thunk for the dd_Play card class: tail-calls `f_70007e10f0`, 4-byte body | I |
| `0x7000b068f0` | deleting destructor: calls `f_7000b068ec` then frees | C |
| `0x7000b06914` | slot 6 activation override: calls `f_70007df4cc`, `f_70009fa32c`, `f_7000943fa0` and `f_70009062fc`, then... | I |
| `0x7000b06970` | 4-byte thunk for vtable slot 7: tail-calls `f_70007df4d0`, the shared base routine | I |
| `0x7000b06974` | binds the `Achievement_WS_L` list row: copies the item id from `+0x0`, loads the label at `+0xf0` and... | C |
| `0x7000b069d8` | fills a mode card from the node at `x1+0x112`: reads `updated`, `name`, `mode_name` and... | C |
| `0x7000b06c1c` | name accessor for the `dd_Play` action: returns `x0` advanced by `0x897`, the pointer to that label | C |
| `0x7000b06c28` | fills a 24-byte out struct: dereferences the pointer at `+0xf8` and stores it with the string at +0... | I |
| `0x7000b06c4c` | deleting-destructor thunk: tail-calls free on the object; vtable `0x70021aaeb8` slot 1 | I |
| `0x7000b06c50` | bounds-checked element access: compares `x3` with the count at `+0x18`, reads through the pointer at... | I |
| `0x7000b06cdc` | indexed store for the same container: checks `x1`, the count at `+0x18` and the `+0xc0` pointer, then d... | I |
| `0x7000b06d2c` | count getter for the collection whose vtable is `0x70021aaeb8`: returns the field at `+0x18` | I |
| `0x7000b06d34` | constant accessor returning 1, the type tag of the `0x70021aaeb8` instantiation | I |
| `0x7000b06d3c` | destructor of the two-member container: calls `f_700088feb8` on the first member then tail-calls f_... | I |
| `0x7000b06d60` | virtual-call thunk: forms the adjusted this from `+0x10` and `+0x20` and dispatches through vtable sl... | I |
| `0x7000b06d7c` | deleting-destructor thunk for the `0x70021aaf20` string container: tail-calls free | I |
| `0x7000b06d80` | string container insert/replace: length-checks the field at `+0x18` then copies with strlen and mem... | I |
| `0x7000b06fc8` | string container assign overload: same strlen and memmove copy path, 103 lines, reached from f_70... | I |
| `0x7000b07128` | count getter for the collection whose vtable is `0x70021aaf20`: returns the field at `+0x18` | I |
| `0x7000b07130` | constant accessor returning 2, the type tag of the `0x70021aaf20` instantiation | I |
| `0x7000b07138` | member destructor: calls `f_7001541118` on the subobject at `x0` and returns | I |
| `0x7000b0715c` | virtual-call thunk on the `+0x8`/`+0x18` pair: adjusts this by (`x9` >> 1) and dispatches slot `x4` | I |
| `0x7000b07178` | allocates a `0x20`-byte node with `f_7001541064` and fills it with the `+0xf50`/`+0x10` pointer and the v... | I |
| `0x7000b071bc` | equality compare of two such nodes: the pointer at `+0x8` and the 16 bytes at `+0x10` decide the 1/0... | I |
| `0x7000b07200` | walks the `+0x0` list head reading pairs at `+0x0`/`+0x8` and `+0x958` | I |
| `0x7000b072c0` | recursively walks both child links, then reads byte `+0x28` | I |
| `0x7000b07340` | dispatch loop over `0x40`-byte records: per iteration it calls `f_7000b086e0`, `f_7000b08010`, `f_7000b0`... | I |
| `0x7000b07950` | early-returns when `x0` equals `x1`, else compares fields at `+0x40` | I |
| `0x7000b07b90` | early-returns if `x0` or `x0+0x40` equals `x1` | I |
| `0x7000b07db0` | reads `+0xa`/`+0x10` fields, calls `f_7000b086e0`, stores at `x19-0x10` | I |
| `0x7000b08010` | loads pair at `+0x10` and key `+0xa`, calls `f_7000b086e0` | I |
| `0x7000b082a0` | counts 64-byte elements from `x1`-`x0` and compares with 5 | I |
| `0x7000b086e0` | node helper reading `+0xa` and `+0x8` bytes, called by five routines | I |
| `0x7000b088b0` | orders the keys of `x0`/`x1`/`x2` and calls `f_7000b086e0` | I |
| `0x7000b089c0` | returns early when argument `x2` is below 2 | I |
| `0x7000b08c50` | guards `x3` < 2 then calls `f_7000b08ef0` and `f_7000b09040` | I |
| `0x7000b08ef0` | loads `+0x958` and picks `x2`-1 or `x2`-2 | I |
| `0x7000b09040` | guards `x3` < 2 then updates stack-resident data | I |
| `0x7000b09230` | counts 64-byte elements in the vector at `+0x0`, tail `f_7000b0938c` | I |
| `0x7000b0938c` | copy-constructs a string vector into `x0` using memmove | C |
| `0x7000b094c8` | throws the `vector` length_error for the container at `+0x4c0` through `f_700000e650`, then tail-call... | C |
| `0x7000b094dc` | looks up the `P_OVERVIEW` node and hands it to `f_7000b09eb0`, which builds the CARD_%d_%d list | C |
| `0x7000b09524` | looks up the `DATA_PROG` node and hands it to `f_7000b0a0c0`, which resolves the final_reward cards | C |
| `0x7000b0956c` | looks up the `P_STATS` node and hands it to `f_7000b0a230`, which resolves the next_reward stat cards | C |
| `0x7000b095b4` | looks up the `P_PXP` node and hands it to `f_7000b09ff0`, which builds the PXP card rows | C |
| `0x7000b095fc` | stores the 16-bit setting from `f_70008bb110` into `+0x98` | I |
| `0x7000b0963c` | reads the `programs` array out of the `P_STATS` node and walks each `program` entry, 26 ops elided | C |
| `0x7000b096fc` | guarded registration of the `P_OVERVIEW` row: returns 0 on a null `x3`, else calls `f_7000b09eb0` wit... | C |
| `0x7000b0975c` | guarded registration of the `LASTFIVE` row: returns 0 on a null `x3`, else passes the label at `x2`+0... | C |
| `0x7000b097a4` | applies the position and level filters to the PXP card list: compares `filter_position` and... | C |
| `0x7000b0983c` | guarded registration of the `DATA_PROG` row: returns 0 on a null `x3`, else registers the label at... | C |
| `0x7000b09884` | guarded registration of the `P_STATS` row: returns 0 on a null `x3`, else registers the label at `x2`... | C |
| `0x7000b098cc` | guarded registration of the `DASHBOARD` row, without the `DiamondDynasty` lookup: null-check `x3`, th... | C |
| `0x7000b0990c` | accumulates the float at `+0x9c`, stores 0 back and, when the sum exceeded 8.0, calls `f_7000a8e648`... | C |
| `0x7000b09950` | 16-byte thunk that tail-calls `f_7000b09960`, the slot 336 binder for the player info panel | I |
| `0x7000b09960` | slot 336 UI binder: writes the layout constants around `+0xda0` and tail-calls `f_7000df0950` with th... | C |
| `0x7000b09b98` | constructor storing type table `+0xb8+0x10` at `+0x0` | I |
| `0x7000b09bd0` | vtable slot 0 destructor: vptr from `+0x140`, releases `+0xb0` | I |
| `0x7000b09c2c` | deleting destructor: calls `f_7000b09bd0` then frees | C |
| `0x7000b09c50` | slot 6 activation override for the progress page: runs `f_70007df4cc`, `f_70008e0510` and `f_70009062f`... | I |
| `0x7000b09c7c` | 4-byte thunk for vtable slot 7: tail-calls `f_70007df4d0` | I |
| `0x7000b09c80` | slot 8 binder for the online stats page: reads the row id, then builds the `PXPCARD%d`,... | C |
| `0x7000b09eb0` | walks the `programs` list and fills each `program` `item` under the `CARD_%d_%d` names, 50 ops el... | C |
| `0x7000b09ff0` | reads the `cards` node at `x1+0x89e` and builds the `PXPCARD%d` entries, 26 ops elided | C |
| `0x7000b0a0c0` | picks `final_reward` and `next_reward` out of the `programs` list and names the resulting cards... | C |
| `0x7000b0a230` | reads the `rewards` list, takes `next_reward` and builds `STATCARD%d` entries for the stats page | C |
| `0x7000b0a34c` | name accessor for the progress page: returns `x0` advanced by `0xf41`, the pointer to `dd_Progress` | C |
| `0x7000b0a358` | fills a 24-byte out struct from the `+0x150` pointer and the string at `+0x718+0x10` | I |
| `0x7000b0a37c` | deleting-destructor thunk for the container at vtable `0x70021ab130`: tail-calls free | I |
| `0x7000b0a380` | bounds-checked element access for vtable `0x70021ab130`: compares `x3` against `+0x18` and tail-calls f... | I |
| `0x7000b0a40c` | indexed store for vtable `0x70021ab130`: range-checks `x3` and the `+0xc0` pointer, then dispatches thr... | I |
| `0x7000b0a45c` | count getter for the container whose vtable is `0x70021ab130`: returns the field at `+0x18` | I |
| `0x7000b0a464` | constant accessor returning 1, the type tag of the `0x70021ab130` instantiation | I |
| `0x7000b0a46c` | member destructor for vtable `0x70021ab170`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b0a490` | virtual-call thunk for vtable `0x70021ab170`: adjusts this by (`x9` >> 1) from `+0x10` and `+0x20` and di... | I |
| `0x7000b0a4ac` | deleting-destructor thunk for the string container at vtable `0x70021ab198`: tail-calls free | I |
| `0x7000b0a4b0` | string container insert/replace at vtable `0x70021ab198`: length check on `+0x18`, then strlen and me... | I |
| `0x7000b0a6f8` | string container assign overload for vtable `0x70021ab198`: the same strlen and memmove path, 103 l... | I |
| `0x7000b0a858` | count/size getter for the string container at vtable `0x70021ab198`: returns the field at `+0x18` | I |
| `0x7000b0a860` | constant accessor returning 2, the type tag of the `0x70021ab198` string instantiation | I |
| `0x7000b0a868` | member destructor for vtable `0x70021ab1d8`: calls `f_7001541118` on the subobject at `x0` | I |
| `0x7000b0a88c` | virtual-call thunk for vtable `0x70021ab1d8`: adjusts this by (`x9` >> 1) from `+0x8` and `+0x18` and dis... | I |
| `0x7000b0a8a8` | allocates a `0x20`-byte node with `f_7001541064` and fills it from the `+0x1c8` pointer and the value a... | I |
| `0x7000b0a8ec` | equality compare for vtable `0x70021ab1d8`: the pointer at `+0x8` and the 16 bytes at `+0x10` decide th... | I |
| `0x7000b0a92c` | deleting-destructor thunk for the container at vtable `0x70021ab210`: tail-calls free | I |
| `0x7000b0a930` | bounds-checked `0x20`-byte element copy for vtable `0x70021ab210`: checks the count at `+0x18` and the... | I |
| `0x7000b0a998` | indexed write with a `0x10` stride (`x3` << 4) into the vector at `+0x10`, reading `+0x168` and calling f... | I |
| `0x7000b0a9e8` | count getter for the container whose vtable is `0x70021ab210`: returns the field at `+0x18` | I |
| `0x7000b0a9f0` | constant accessor returning 3, the type tag of the `0x70021ab210` instantiation | I |
| `0x7000b0a9f8` | 4-byte thunk for vtable `0x70021ab250` slot 1: tail-calls `f_70008b8530`, the release routine | I |
| `0x7000b0a9fc` | virtual-call thunk that dispatches slot `x1` after adjusting this by (`x9` >> 1) from `+0x8` and `+0x18` | I |
| `0x7000b0aa18` | equality compare mirroring `f_7000b0a8ec` with the operands swapped: `+0x8` pointer then the 16 bytes... | I |
| `0x7000b0aa60` | builds a UI element after checking the global from `f_70008e0510` | I |
| `0x7000b0ade0` | loads `DD_BUILD_INVENTORY`, enumerates its `items` as `CARD%d` and reads the `PLAYER_UPDATES`... | C |
| `0x7000b0b1ec` | walks the team items across `DD_TEAM_ITEMS`, `DD_AUDIO` and `DD_BUILD_INVENTORY` for the... | C |
| `0x7000b0b2fc` | filters the `Stadium Sounds` and `Home Run Call` unlockables by `filter_type` and `filter_series`... | C |
| `0x7000b0b4b0` | reads the `card_data` node at `x1+0xda8`, adds an `items`/`item` entry and names it `CARD%d`; 36 op... | C |
| `0x7000b0b5b0` | walks `PLAYER_UPDATES` `info` `impacteds` and rewrites each affected entry `super_charges` under... | C |
| `0x7000b0b830` | 16-byte thunk that tail-calls `f_7000b0b840`, the slot 337 binder for the away player panel | I |
| `0x7000b0b840` | slot 337 UI binder: writes the layout fields around `+0xef0` and tail-calls `f_7000df0950` for the... | C |
| `0x7000b0ba28` | constructor: type table `+0xd38` at `+0x0`, zeroes `+0x98` | I |
| `0x7000b0ba6c` | vtable slot 0 destructor thunk for the build page class: tail-calls `f_70007e10f0` | I |
| `0x7000b0ba70` | deleting destructor: calls `f_7000b0ba6c` then frees | C |
| `0x7000b0ba94` | slot 6 reset override: base init via `f_70007df4cc`, clears the 16 bytes at `+0x98`, releases `+0xa8` w... | I |
| `0x7000b0bac4` | 4-byte thunk for vtable slot 7 of the build page: tail-calls `f_70007df4d0` | I |
| `0x7000b0bac8` | slot 8 binder: copies the item id from `+0x0`, resolves the label at `+0xd40` with `f_7000df0aa0` and c... | I |
| `0x7000b0bb3c` | name accessor for the build page: returns `x0` advanced by `0xb28`, the pointer to `dd_Build` | C |
| `0x7000b0bb48` | fills a 24-byte out struct from the `+0xd48` pointer and the string at `+0x718+0x10` | I |
| `0x7000b0bb6c` | deleting-destructor thunk for the container at vtable `0x70021ab378`: tail-calls free | I |
| `0x7000b0bb70` | bounds-checked element access for vtable `0x70021ab378`: compares `x3` with `+0x18` then tail-calls f_7... | I |
| `0x7000b0bbfc` | indexed store for vtable `0x70021ab378`: range check on `x3` and the `+0xc0` pointer, then a vtable dis... | I |
| `0x7000b0bc4c` | count getter for the container whose vtable is `0x70021ab378`: returns the field at `+0x18` | I |
| `0x7000b0bc54` | constant accessor returning 1, the type tag of the `0x70021ab378` instantiation | I |
| `0x7000b0bc5c` | member destructor for vtable `0x70021ab3b8`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b0bc80` | virtual-call thunk on the `+0x10`/`+0x20` pair: adjusts this by (`x9` >> 1) and dispatches slot `x4` | I |
| `0x7000b0bc9c` | deleting-destructor thunk for the string container at vtable `0x70021ab3e0`: tail-calls free | I |
| `0x7000b0bca0` | string container insert/replace at vtable `0x70021ab3e0`: length check on `+0x18` then strlen and mem... | I |
| `0x7000b0bee8` | string container assign overload for vtable `0x70021ab3e0`, same strlen/memmove copy; 103 lines | I |
| `0x7000b0c048` | count/size getter for the string container at vtable `0x70021ab3e0`: returns the field at `+0x18` | I |
| `0x7000b0c050` | constant accessor returning 2, the type tag of the `0x70021ab3e0` string instantiation | I |
| `0x7000b0c058` | member destructor for vtable `0x70021ab420`: calls `f_7001541118` on the subobject at `x0` | I |
| `0x7000b0c07c` | virtual-call thunk for vtable `0x70021ab420`: adjusts this by (`x9` >> 1) from `+0x8` and `+0x18` and dis... | I |
| `0x7000b0c098` | allocates a `0x20`-byte node with `f_7001541064` and fills it from the `+0x410` pointer plus the value... | I |
| `0x7000b0c0dc` | equality compare for vtable `0x70021ab420`: the pointer at `+0x8` and the 16 bytes at `+0x10` decide th... | I |
| `0x7000b0c11c` | when `x3` is set, reads the `collection_groups` array and registers the `DATA_CGS` label; 35 lines,... | C |
| `0x7000b0c190` | 16-byte thunk that tail-calls `f_7000b0c1a0` with no other work | I |
| `0x7000b0c1a0` | widget initialiser storing floats 0.15, 2.0, 3.0 at `+0x54`/`+0x64` | I |
| `0x7000b0c34c` | constructor: type table `+0x460` at `+0x0` | I |
| `0x7000b0c37c` | vtable slot 0 destructor thunk for the collect page class: tail-calls `f_70007e10f0` | I |
| `0x7000b0c380` | deleting destructor: calls `f_7000b0c37c` then frees | C |
| `0x7000b0c3a4` | slot 6 reset override: base init via `f_70007df4cc` and `f_70008e0510`, then if the screen exists tai... | I |
| `0x7000b0c3cc` | 4-byte thunk for vtable slot 7 of the collect page: tail-calls `f_70007df4d0` | I |
| `0x7000b0c3d0` | slot 8 binder: copies the item id from `+0x0` and calls `f_7000df0aa0` on the pointer at `+0xd98` with... | I |
| `0x7000b0c40c` | name accessor for the collect page: returns `x0` advanced by `0xabd`, the pointer to `dd_Collect` | C |
| `0x7000b0c418` | fills a 24-byte out struct from the `+0xda0` pointer and the string at `+0x718+0x10` | I |
| `0x7000b0c43c` | deleting-destructor thunk for the container at vtable `0x70021ab4d8`: tail-calls free | I |
| `0x7000b0c440` | bounds-checked element access for vtable `0x70021ab4d8`: compares `x3` with the count at `+0x18` then t... | I |
| `0x7000b0c4cc` | indexed store for vtable `0x70021ab4d8`: range check plus the `+0xc0` pointer, then dispatch through... | I |
| `0x7000b0c51c` | count getter for the container whose vtable is `0x70021ab4d8`: returns the field at `+0x18` | I |
| `0x7000b0c524` | constant accessor returning 1, the type tag of the `0x70021ab4d8` instantiation | I |
| `0x7000b0c52c` | member destructor for vtable `0x70021ab518`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b0c550` | virtual-call thunk on the `+0x10`/`+0x20` pair for vtable `0x70021ab518`: adjusts this by (`x9` >> 1) and... | I |
| `0x7000b0c56c` | deleting-destructor thunk for the string container at vtable `0x70021ab540`: tail-calls free | I |
| `0x7000b0c570` | string container insert/replace at vtable `0x70021ab540`: length check on `+0x18`, then strlen and me... | I |
| `0x7000b0c7b8` | string container assign overload for vtable `0x70021ab540`, same strlen/memmove copy; 103 lines | I |
| `0x7000b0c918` | count/size getter for the string container at vtable `0x70021ab540`: returns the field at `+0x18` | I |
| `0x7000b0c920` | constant accessor returning 2, the type tag of the `0x70021ab540` string instantiation | I |
| `0x7000b0c928` | member destructor for vtable `0x70021ab580`: calls `f_7001541118` on the subobject at `x0` | I |
| `0x7000b0c94c` | virtual-call thunk for vtable `0x70021ab580`: adjusts this by (`x9` >> 1) from `+0x8` and `+0x18` and dis... | I |
| `0x7000b0c968` | allocates a `0x20`-byte node with `f_7001541064` and fills it from the `+0x570` pointer plus the value... | I |
| `0x7000b0c9ac` | equality compare for vtable `0x70021ab580`: the pointer at `+0x8` and the 16 bytes at `+0x10` decide th... | I |
| `0x7000b0c9f0` | 16-byte thunk that tail-calls `f_7000b0ca00`, the slot 339 binder for the audio select message panel | I |
| `0x7000b0ca00` | slot 339 UI binder at `+0x2b0`: wires up the colour picker and audio page widgets (picker colour, c... | C |
| `0x7000b0cd08` | reads 16-bit value via `f_70008bb110` and clears `+0x1f8` | I |
| `0x7000b0cd6c` | validates the create-team name entry: atoi on the argument, reports `Error` and filters invalid c... | C |
| `0x7000b0d128` | atoi-parses option string, drives `f_7000b0d210` `SatValHorizontalSelector` | C |
| `0x7000b0d210` | builds the colour-wheel selectors (hue vertical, hue, sat/val horizontal and vertical) when the b... | C |
| `0x7000b0d528` | atoi-parses the option and checks (value/2) equals 6 | C |
| `0x7000b0d56c` | advances index `+0x1dc`, wrapping to 0 at the mode bound | I |
| `0x7000b0d59c` | decrements index `+0x1dc`, wrapping to the mode bound | I |
| `0x7000b0d5d8` | steps index `+0x1dc` by 10, clamped to the mode bound | I |
| `0x7000b0d618` | clamps index `+0x1dc` to 0..9 then rebuilds the selector | I |
| `0x7000b0d658` | compares an input key with strcmp and reads `team.vcount` and `location.vcount` from the... | C |
| `0x7000b0d7dc` | resolves the `team[%d].index`/name and `location[%d].index`/name entries, indexing the table at +... | C |
| `0x7000b0d904` | audio preview: dispatches through vtable slot `0x40` and, on failure, reports that audio cannot be... | C |
| `0x7000b0da84` | resets both locations through `f_70008cb178` (location[`%d`].name) | C |
| `0x7000b0dad0` | large arena-audio rebuild of the team and location lists (934 lines) that also logs the invalid M... | C |
| `0x7000b0e8c8` | copies the `+0x244` and `+0x3ac` blocks into globals `+0x8b0`/`+0xa18` | I |
| `0x7000b0e9f8` | setter: stores `x8` into the field at `+0x210` and returns 0 | I |
| `0x7000b0ea08` | returns the byte flag at `+0x218` | I |
| `0x7000b0ea10` | getter: returns the byte at `+0x218` | I |
| `0x7000b0ea18` | atoi-parses option, applies accent colour via `f_7000b12164` | C |
| `0x7000b0ea60` | handles the team-edit dialog result: strcmp against `confirm`, then writes the three bytes at +0x... | C |
| `0x7000b0edfc` | formats the `Color%d` widget name from the picker index at `+0x200` and the colour byte at `+0x219`,... | C |
| `0x7000b0eea8` | applies the `Color%d` command: atoi on the argument and adds the result to the value at `+0x210`, t... | C |
| `0x7000b0ef94` | applies the `Team%d` command: atoi on the argument and adds it to the value at `+0x214`, warning wh... | C |
| `0x7000b0f054` | atoi delta added into byte `+0x218`, builds MLBColor%d%d | C |
| `0x7000b0f0d0` | ASTC codec helper reached from the team-name verify path: formats the... | C |
| `0x7000b0f3b0` | reads `psnMatchEventId` out of the object at `+0x408`, validates it through three PS4/PSN helpers a... | C |
| `0x7000b0f488` | parses the team identity: `name`, `abbreviation`, `location` and the primary/secondary hue, satur... | C |
| `0x7000b0f6a4` | tiny argument shim: sets `x1` = 0 and `x4` = `0xff` and tail-calls `f_7000b97da0` | I |
| `0x7000b0f6b0` | applies team-edit data into the arena team record: `arena_team_id` plus the `name`,... | C |
| `0x7000b0f890` | rebuilds the `teams` and `locations` totals for `ARENA_AUDIO_TEAMS` and `ARENA_AUDIO_LOCATIONS`;... | C |
| `0x7000b0fb0c` | constructor writes `+0xa8`/`+0xb0` from `f_7000b90838`, tail `f_70016aa518` | I |
| `0x7000b0fc50` | vtable slot 0 destructor: vptr from `+0x540`, checks `+0x568`/`+0x578` | I |
| `0x7000b0fefc` | deleting destructor: calls `f_7000b0fc50` then frees | C |
| `0x7000b0ff20` | team-edit page slot 8 builder: fills the `Team Color 1`/2 rows and the `SELECT COMM. NAME` and... | C |
| `0x7000b10560` | colour-wheel page slot 6: creates the hue vertical, sat/val horizontal and vertical selector widg... | C |
| `0x7000b10cf0` | creates the `HueTexture` and `SatValTexture` images named `m_pTeamColorTex[%d]` and stores them i... | C |
| `0x7000b11160` | sets selector value `+0x108` and refreshes via `f_70012fbc20` | I |
| `0x7000b112b8` | releases the colour texture handles: frees the `+0xb8` image, clears that field, then handles the +... | I |
| `0x7000b113f0` | small key compare that returns 0 when the string_view-shaped key at `x1` (flags byte `+0x0`, length +... | I |
| `0x7000b11450` | sanitises input string, builds FavoriteColorSpriteUE_%d via `f_7000b115c0` | C |
| `0x7000b115c0` | formats `FavoriteColorSpriteUE_%d` with snprintf and passes it to the sprite helpers `f_700088e520`... | C |
| `0x7000b11690` | rebuilds the `ARENA_AUDIO_TEAMS` and `ARENA_AUDIO_LOCATIONS` name arrays with memmove into the sc... | C |
| `0x7000b11ef0` | copies the string at `x1` and compares its length with 3 | I |
| `0x7000b12000` | formats the `MLBColor%d%d` texture name and warns when the MLB colour league lookup fails; 64 ops... | C |
| `0x7000b12164` | returns the help text for colour slot `x1`: a switch over 8 slots picks the main, first accent or s... | C |
| `0x7000b12264` | name accessor for the team-edit page: returns `x0` advanced by `0xa32`, the pointer to `dd_EditTeam` | C |
| `0x7000b12270` | fills a 24-byte out struct from the `+0x550` pointer and the string at `+0x718+0x10` | I |
| `0x7000b12294` | deleting-destructor thunk for the container at vtable `0x70021ab8f0`: tail-calls free | I |
| `0x7000b12298` | bounds-checked element access for vtable `0x70021ab8f0`: compares `x3` with the count at `+0x18` then t... | I |
| `0x7000b12324` | indexed store for vtable `0x70021ab8f0`: range check plus the `+0xc0` pointer, then a dispatch throug... | I |
| `0x7000b12374` | count getter for the container whose vtable is `0x70021ab8f0`: returns the field at `+0x18` | I |
| `0x7000b1237c` | constant accessor returning 1, the type tag of the `0x70021ab8f0` instantiation | I |
| `0x7000b12384` | member destructor for vtable `0x70021ab930`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b123a8` | virtual-call thunk on the `+0x10`/`+0x20` pair for vtable `0x70021ab930`: adjusts this by (`x9` >> 1) and... | I |
| `0x7000b123c4` | deleting-destructor thunk for the string container at vtable `0x70021ab958`: tail-calls free | I |
| `0x7000b123c8` | string container insert/replace at vtable `0x70021ab958`: length check on `+0x18`, then strlen and me... | I |
| `0x7000b12610` | string container assign overload for vtable `0x70021ab958`, same strlen/memmove copy; 103 lines | I |
| `0x7000b12770` | count/size getter for the string container at vtable `0x70021ab958`: returns the field at `+0x18` | I |
| `0x7000b12778` | constant accessor returning 2, the type tag of the `0x70021ab958` string instantiation | I |
| `0x7000b12780` | member destructor for vtable `0x70021ab998`: calls `f_7001541118` on the subobject at `x0` | I |
| `0x7000b127a4` | virtual-call thunk for vtable `0x70021ab998`: adjusts this by (`x9` >> 1) from `+0x8` and `+0x18` and dis... | I |
| `0x7000b127c0` | allocates a `0x20`-byte node with `f_7001541064` and fills it from the `+0x988` pointer plus the value... | I |
| `0x7000b12804` | equality compare for vtable `0x70021ab998`: the pointer at `+0x8` and the 16 bytes at `+0x10` decide th... | I |
| `0x7000b12850` | 16-byte thunk that tail-calls `f_7000b12860`, the slot 340 binder for the CARD element | I |
| `0x7000b12860` | slot 340 UI binder: writes the layout constants around `+0x3c0` and tail-calls `f_7000df0950` for the... | C |
| `0x7000b12a18` | allocates a `0x10`-byte element, stores 1 at `+0x8`, links at `+0x2b8` | I |
| `0x7000b12a90` | empty stub returning 0 | H |
| `0x7000b12a98` | converts string argument with strlen and memmove into lineup data | C |
| `0x7000b12d3c` | constructor: type table `+0xa08` at `+0x0` | I |
| `0x7000b12d6c` | vtable slot 0 destructor thunk for the events page class: tail-calls `f_70007e10f0` | I |
| `0x7000b12d70` | deleting destructor: calls `f_7000b12d6c` then frees | C |
| `0x7000b12d94` | slot 6 reset override: runs `f_70007df4cc`, `f_70009fa32c` and `f_7000943fa0`, then tail-calls `f_7000a6`... | I |
| `0x7000b12de8` | slot 7 deactivate override: calls `f_70007df4d0` and, when the handle has its sign bit set, tail-ca... | I |
| `0x7000b12e20` | empty stub, 7 lines: vtable slot 8 of `0x70021aba18` with no operations at all | I |
| `0x7000b12e28` | name accessor for the events page: returns `x0` advanced by `0x1c2`, the pointer to `dd_Events` | C |
| `0x7000b12e34` | fills a 24-byte out struct from the `+0x618` pointer and the string at `+0x718+0x10` | I |
| `0x7000b12e58` | deleting-destructor thunk for the container at vtable `0x70021aba80`: tail-calls free | I |
| `0x7000b12e5c` | bounds-checked element access for vtable `0x70021aba80`: compares `x3` with the count at `+0x18` then t... | I |
| `0x7000b12ee8` | indexed store for vtable `0x70021aba80`: range check plus the `+0xc0` pointer, then dispatch through... | I |
| `0x7000b12f38` | count getter for the container whose vtable is `0x70021aba80`: returns the field at `+0x18` | I |
| `0x7000b12f40` | constant accessor returning 1, the type tag of the `0x70021aba80` instantiation | I |
| `0x7000b12f48` | member destructor for vtable `0x70021abac0`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b12f6c` | virtual-call thunk on the `+0x10`/`+0x20` pair for vtable `0x70021abac0`: adjusts this by (`x9` >> 1) and... | I |
| `0x7000b12f90` | 16-byte thunk that tail-calls `f_7000b12fa0`, the slot 341 binder for the lineup select tab | I |
| `0x7000b12fa0` | slot 341 lineup-tab binder at `+0x670`: wires the active wild card, current tab, slot colour name,... | C |
| `0x7000b132b4` | reads a 16-bit index with `f_70008bb110` and indexes the `arena_cards` list of `DD_MS_DATA` to set... | C |
| `0x7000b13394` | reads 16-bit value via `f_70008bb110`, copies `+0xbc` into `+0xc4` | I |
| `0x7000b133e4` | when `+0x274` >= 1 opens the `PlayerCard` panel | C |
| `0x7000b1343c` | maps the `RIGHT` and `DOWN` navigation strings with strcasecmp and applies the resulting selectio... | C |
| `0x7000b13510` | atoi-parses option 1, loads `DD_LINEUP_DATA` from `DiamondDynasty` | C |
| `0x7000b135c0` | resolves `SELL_CARD` and stores the selected position into the `DD_LINEUP_DATA` player entry at +0x... | C |
| `0x7000b13680` | initialises -2 sentinel pairs at `+0xb8`..`+0xc8` | I |
| `0x7000b13698` | validates the -2 sentinels at `+0xb8`..`+0xc8` | I |
| `0x7000b136d0` | validates positions through `f_7000b179f8` all_positions, reads `+0xc8` | C |
| `0x7000b1372c` | reads and writes the `filter_pos_name` option inside `DD_MS_FILTER` and warns when the named opti... | C |
| `0x7000b137c0` | loads the `LINEUPS` table and sorts the `lineup` entries by `position` into `starters`, `bench` a... | C |
| `0x7000b13b10` | applies the `DD_MS_FILTER` position filter: resolves the `filter_pos_name` option and pushes it i... | C |
| `0x7000b13bac` | returns 1 when the `+0xb4` field of the object at `x0` equals 1, else 0 (lineup-variant test) | I |
| `0x7000b13bbc` | returns 1 when the `+0xb4` field of the object at `x0` equals 2, else 0 | I |
| `0x7000b13bcc` | starts the `SELL_CARD` flow: queries the `DiamondDynasty` manager for `DD_LINEUP_DATA` and the... | C |
| `0x7000b13d14` | when `+0xb4` == 1, rebuilds the `DD_LINEUP_DATA` entry and refreshes the `position` field | C |
| `0x7000b13eb4` | when `+0xbc` == 1 and `+0xc4` == 1, writes the refreshed value into the `+0xc0` field of the... | C |
| `0x7000b13fb4` | resets the `PLAYER_FILTER` `ary_moment` and `CATEGORY_FILTER` selections to index 0 | C |
| `0x7000b14038` | parses the `FILT_TYPE` / `FILT_POS` / `FILT_ROLE` filter arguments (atoi on the value) and applie... | C |
| `0x7000b14188` | sets the `+0x278` byte flag and applies the `OVR_LIMIT` / `VALUE` team filter | C |
| `0x7000b14234` | tests the pointer at `+0xfd0` for null | I |
| `0x7000b1424c` | formats the `ACTIVE_WILD_CARD%d` key with sprintf and reads the `WILD_SWAP_ID` value for the acti... | C |
| `0x7000b142e0` | resets the roster at `+0x290` and calls `LoadRosterFileFromDisk` | C |
| `0x7000b14324` | writes the `mini_run_id` field (6-byte length) from the `+0xfac` field of the DD data object at `x0` | C |
| `0x7000b14380` | captain-mode setup for the player filter: reads roster_player_id and pushes `CAPTAIN_MODE` and... | C |
| `0x7000b147c8` | reads the `player_filters`/`search_filter` entry and mirrors it into the `PLAYER_FILTER` and... | C |
| `0x7000b148e0` | formats the `ARENACARD%d` key against `DD_MS_DATA` and reads `squad_type` / `mini_run_id` from it | C |
| `0x7000b14a80` | large arena lineup builder: resolves `arena_team_id` and `squad_type` and writes the... | C |
| `0x7000b15480` | writes the `mini_squad_id` / `mini_run_id` slot and, when the resolved squad type is 6, fills... | C |
| `0x7000b15550` | applies a `slot_from` to `slot_to` mini-squad change of `type1` through `f_7000a14c98` | C |
| `0x7000b1567c` | assigns `item_mlb_player_id` to a `slot` of the team/squad resolved from `arena_team_id` and... | C |
| `0x7000b15814` | moves a mini-squad player from `slot_from` to `slot_to` when the resolved squad type is 6 | C |
| `0x7000b15908` | reads the `CAPTINFO` `captains` entry and sets the `is_pitcher` (`CaptPitcher`) flag for the squad | C |
| `0x7000b15a44` | writes `CAPTAIN_MODE` and `REPLACEMENT` onto the `CAPTCARD` using `item_mlb_player_id` | C |
| `0x7000b15b90` | restores the `ORIGINAL` `roster_player_id` / `item_id` and resets `FILT_POS`, `FILT_PAGE` and... | C |
| `0x7000b15ea0` | captain-mode filter setup for the raid team: reads `raid_team_id` and pushes `CAPTAIN_MODE` and... | C |
| `0x7000b16208` | raid-team copy of the `player_filters`/`search_filter` reader that mirrors the entry into... | C |
| `0x7000b16320` | formats the `ARENACARD%d` key for `DD_MS_DATA` from the `raid_team_id` entry | C |
| `0x7000b163d0` | raid-team lineup builder: fills `DD_LINEUP_FILTER` and `DD_LINEUP_DATA` for the current player's... | C |
| `0x7000b16b90` | applies a `slot_from` to `slot_to` raid-team lineup change of `type1` / `type2` through `f_7000a14c98` | C |
| `0x7000b16c74` | places `item_mlb_player_id` into a raid-team `slot` of the given `type` and refreshes... | C |
| `0x7000b16d84` | moves a raid-team player from `slot_from` to `slot_to` | C |
| `0x7000b16e30` | sets the raid team's captain-pitcher flag (`CaptPitcher` / `is_pitcher`) from the `CAPTINFO` entry | C |
| `0x7000b16edc` | writes the `CAPTCARD` `item_mlb_player_id` for the raid team's captain card | C |
| `0x7000b16f8c` | sets `+0xb0`/`+0xb8`/`+0xc0`/`+0xc8` to 1, tail `f_70016aa518` | I |
| `0x7000b17014` | vtable slot 0 destructor: vptr from `+0x8b0`, releases `+0xf8` | I |
| `0x7000b17098` | deleting destructor: calls `f_7000b17014` then frees | C |
| `0x7000b170bc` | vtable slot 6: resets `+0xa8` and `+0x270`, calls six helpers | I |
| `0x7000b172f0` | vtable slot 7: clears `+0xa8` and sets sentinel at `+0xb4` | I |
| `0x7000b1738c` | dd_MySquad lineup screen builder: fills the `LINEUPS` tab rows with `STATS.OVR` and `ARENACARD` l... | C |
| `0x7000b178a4` | position test for a `DD_LINEUP_DATA` entry: needs `+0xb8` == 2 and `+0xc8` <= 3, then calls `f_7000b18040` | C |
| `0x7000b179f8` | enumerates all positions of the `DD_LINEUP_DATA` lineup (when `+0xc8` == 1) and tests each against... | C |
| `0x7000b17cfc` | maps the `PLAYER_FILTER` `position` selection to an index using the `0,1,3,4,5,6,7,8,9,10`... | C |
| `0x7000b17e50` | formats a `PLAYER_FILTER` `position` label with snprintf, then tail-calls the `position` test f_7... | C |
| `0x7000b18040` | checks an entry's `position` and `role` fields and reports whether it matches `SELL_CARD` | C |
| `0x7000b18148` | returns the `dd_MySquad` class-name pointer at `+0xf94` (vtable slot 4) | C |
| `0x7000b18154` | fills a 24-byte out-struct from the `+0x8c0` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b18178` | deleting-destructor thunk: 4 bytes that tail-call free on the object in `x0` | C |
| `0x7000b1817c` | grow/copy slot: reallocates for n `0x18`-byte elements and tail-calls `f_700089b3c0` | I |
| `0x7000b18208` | element dispatcher: bails when the argument or its `+0xc0` is null, else tail-dispatches through `x1` | I |
| `0x7000b18258` | returns the element count at `+0x18` (container size getter) | I |
| `0x7000b18260` | returns the constant 1 as this container's element-size / type tag | I |
| `0x7000b18268` | vtable slot 1 wrapper: calls `f_700088feb8` on `x0` then tail-calls `f_70008b8530` | I |
| `0x7000b1828c` | pointer-to-member thunk: computes the adjusted this-pointer from `+0x10`/`+0x20` then tail-dispatches... | I |
| `0x7000b182a8` | deleting-destructor thunk for the basic_string vtable: tail-calls free | C |
| `0x7000b182ac` | basic_string assign slot: takes strlen and memmoves into the `+0x10` buffer under the `+0x18` capacit... | C |
| `0x7000b184f4` | basic_string slot 3 (insert/replace): strlen plus memmove into the `+0x18`-sized buffer | C |
| `0x7000b18654` | basic_string size getter: returns the length field at `+0x18` | C |
| `0x7000b1865c` | returns the constant 2 (basic_string type tag for this vtable) | C |
| `0x7000b18664` | allocator-wrapper slot: calls `f_7001541118` with the object pointer and returns | I |
| `0x7000b18688` | pointer-to-member thunk over `+0x8`/`+0x18` then tail-dispatch of the member function | I |
| `0x7000b186a4` | allocates a `0x20`-byte node with `f_7001541064` and fills it with a static table pointer plus the +0... | I |
| `0x7000b186e8` | equality comparator: compares the `+0x8` key and the 16-byte value at `+0x10` of two objects | I |
| `0x7000b18730` | thunk that tail-calls the `TAB_LINEUP_SELECT` lineup-tab UI builder `f_7000b18740` | C |
| `0x7000b18740` | builds the lineup-tab UI: writes `SLOT_COLORNAME` and `TAB_ACTIVE_COLOR` onto the `CARD` widget f... | C |
| `0x7000b18998` | reads the `arena_cards` / `arena_card` entry from `DD_MS_DATA` and marks it `SELL_CARD` | C |
| `0x7000b18a78` | reads 16-bit value via `f_70008bb110`, copies `+0xbc` into `+0xc4` | I |
| `0x7000b18ac8` | when `+0x104` >= 1 opens the `PlayerCard` panel | C |
| `0x7000b18b20` | parses the `RIGHT` / `DOWN` navigation argument with strcasecmp and returns the resolved direction | C |
| `0x7000b18bf0` | atoi-parses option 1, loads `DD_LINEUP_DATA` from `DiamondDynasty` | C |
| `0x7000b18ca0` | marks the `DiamondDynasty` lineup entry `SELL_CARD` after resolving the filter_pos_name position, s... | C |
| `0x7000b18d5c` | initialises -2 sentinel pairs at `+0xb8`..`+0xc8` | I |
| `0x7000b18d74` | validates the -2 sentinels at `+0xb8`..`+0xc8` | I |
| `0x7000b18dac` | validates positions through `f_7000b1a558` all_positions, reads `+0xc8` | C |
| `0x7000b18e10` | maps the `lineup` page at `+0xc8` to a `LINEUPS` section (`starters`, `bench`, `relief`) and return... | C |
| `0x7000b19160` | returns 1 when `+0xb4` equals 1, else 0 (second copy of the lineup-variant test) | I |
| `0x7000b19170` | returns 1 when `+0xb4` equals 2, else 0 (second copy of the test) | I |
| `0x7000b19180` | builds a `DD_LINEUP_DATA` / `SELL_CARD` entry starting from the passed struct's `+0x26` field and r... | C |
| `0x7000b192e4` | event-squad copy of the `+0xb4` == 1 branch that rebuilds the `DD_LINEUP_DATA` entry | C |
| `0x7000b19484` | event-squad copy of the `+0xbc`/`+0xc4` branch that writes the `+0xc0` field of the `DD_LINEUP_DATA` ob... | C |
| `0x7000b19584` | sets the `+0x108` flag on the event squad and applies the `OVR_LIMIT` / `VALUE` filter | C |
| `0x7000b19630` | tests `+0xfd0` then fills a structure when `x2` is non-zero | I |
| `0x7000b19650` | builds the `DD_MS_FILTER` record from `squad_type` and the `ARENACARD%d` entry when the `+0x108` fl... | C |
| `0x7000b19a20` | applies the `singles_criteria` rules (`singles_player_ovr_min`, `singles_team_max`) to the arena... | C |
| `0x7000b19b30` | arena_team_id lineup filter setup gated on the `+0x108` flag, writing `DD_LINEUP_FILTER` | C |
| `0x7000b19c88` | applies an `arena_team_id` slot change, choosing type 2 or 4 from the `+0x108` flag | C |
| `0x7000b19d78` | writes `item_mlb_player_id` into an `arena_team_id` `slot`, with `type` 2 or 4 selected by the +0... | C |
| `0x7000b19e40` | moves an `arena_team_id` lineup player from `slot_from` to `slot_to` | C |
| `0x7000b19ef8` | sets `+0xb0`/`+0xb8`/`+0xc0`/`+0xc8` to 1 then zeroes `+0xf0` | I |
| `0x7000b19f5c` | vtable slot 0 destructor: vptr from `+0xe38`, releases `+0xf8` | I |
| `0x7000b19fe0` | deleting destructor: calls `f_7000b19f5c` then frees | C |
| `0x7000b1a004` | dd_EventSquad slot 6 initialiser: zeroes `+0xa8`, writes the -1 mask at `+0x100` and registers via f_... | C |
| `0x7000b1a120` | dd_EventSquad slot 7 reset: zeroes `+0xa8` and fills `+0xb4`/`+0xbc`/`+0xc4` with `0xfffffffe` sentinels | C |
| `0x7000b1a158` | dd_EventSquad slot 8 refresh: resolves the `ARENACARD%d` row and colours it with the `^c52^` /... | C |
| `0x7000b1a404` | position test for the event-squad lineup (`+0xb8`/`+0xc8`) that resolves the filter_pos_name `position` | C |
| `0x7000b1a558` | enumerates `all_positions` of the event-squad lineup and tests each against `SELL_CARD` | C |
| `0x7000b1a85c` | reads the `DD_MS_FILTER` `filter_pos_name` option and reports whether the position matched | C |
| `0x7000b1a964` | returns the `dd_EventSquad` class-name pointer at `+0x7b6` (vtable slot 4) | C |
| `0x7000b1a970` | fills a 24-byte out-struct from the `+0xe48` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b1a994` | deleting-destructor thunk for vtable `0x70021ac300`: tail-calls free | C |
| `0x7000b1a998` | grow/copy slot for the event-squad container: copies n `0x18`-byte elements then tail-calls f_70008... | I |
| `0x7000b1aa24` | element dispatcher: null and `+0xc0` checks, then musttail dispatch through `x1` | I |
| `0x7000b1aa74` | returns the element count at `+0x18` | I |
| `0x7000b1aa7c` | returns the constant 1 as the container element-size tag | I |
| `0x7000b1aa84` | vtable slot 1 wrapper: calls `f_700088feb8` on `x0` then tail-calls `f_70008b8530` | I |
| `0x7000b1aaa8` | pointer-to-member thunk computing the adjusted this-pointer then tail-dispatching the member | I |
| `0x7000b1aac4` | deleting-destructor thunk for the basic_string vtable `0x70021ac368`: tail-calls free | C |
| `0x7000b1aac8` | basic_string assign slot for the dd_EventSquad string: strlen and memmove under the `+0x18` capacit... | C |
| `0x7000b1ad10` | basic_string slot 3 insert/replace for the dd_EventSquad string: strlen plus memmove | C |
| `0x7000b1ae70` | basic_string size getter returning the `+0x18` length | C |
| `0x7000b1ae78` | returns the constant 2 as the basic_string type tag | C |
| `0x7000b1ae80` | allocator-wrapper slot calling `f_7001541118` with the object pointer | I |
| `0x7000b1aea4` | pointer-to-member thunk over `+0x8`/`+0x18` then tail-dispatch | I |
| `0x7000b1aec0` | allocates a `0x20`-byte node and fills it with the static table at `+0x398` plus the `+0x8`/`+0x10` field... | I |
| `0x7000b1af04` | equality comparator over the `+0x8` key and the 16-byte value at `+0x10` | I |
| `0x7000b1af44` | reads the `arena_achievements` `achievement_catagory` value and stores it as `ACHIEVEMENT_CATAGORY` | C |
| `0x7000b1afec` | atoi's the achievement category argument and copies it into the `ACHIEVEMENTS` list entry | C |
| `0x7000b1b100` | constructor: type table `+0x420` at `+0x0` | I |
| `0x7000b1b130` | dd_Achievements slot 0 destructor thunk that tail-calls `f_70007e10f0` | C |
| `0x7000b1b134` | deleting destructor: calls `f_7000b1b130` then frees | C |
| `0x7000b1b158` | empty virtual stub, 4-byte span: prologue and return only, no operations | I |
| `0x7000b1b15c` | empty virtual stub, 4-byte span: no operations, return only | I |
| `0x7000b1b160` | returns the `dd_Achievements` class-name pointer at `+0xfbb` (vtable slot 4) | C |
| `0x7000b1b16c` | fills a 24-byte out-struct from the `+0x528` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b1b190` | deleting-destructor thunk for the basic_string vtable `0x70021ac498`: tail-calls free | C |
| `0x7000b1b194` | basic_string assign slot for the achievement string: strlen and memmove under the `+0x18` capacity... | C |
| `0x7000b1b3dc` | basic_string slot 3 insert/replace for the achievement string: strlen plus memmove | C |
| `0x7000b1b53c` | basic_string size getter returning the `+0x18` length | C |
| `0x7000b1b544` | returns the constant 2 as the basic_string type tag | C |
| `0x7000b1b54c` | allocator-wrapper slot calling `f_7001541118` with the object pointer | I |
| `0x7000b1b570` | pointer-to-member thunk over `+0x8`/`+0x18` then tail-dispatch | I |
| `0x7000b1b58c` | allocates a `0x20`-byte node filled with the static table at `+0x4c8` and the `+0x8`/`+0x10` fields of `x19` | I |
| `0x7000b1b5d0` | equality comparator over the `+0x8` key and the 16-byte value at `+0x10` | I |
| `0x7000b1b610` | deleting-destructor thunk for vtable `0x70021ac510`: tail-calls free | C |
| `0x7000b1b614` | grow/copy slot: copies n `0x18`-byte elements then tail-calls `f_700089b3c0` | I |
| `0x7000b1b6a0` | element dispatcher: null and `+0xc0` checks, then musttail dispatch through `x1` | I |
| `0x7000b1b6f0` | returns the element count at `+0x18` | I |
| `0x7000b1b6f8` | returns the constant 1 as the container element-size tag | I |
| `0x7000b1b700` | vtable slot 1 wrapper: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b1b724` | pointer-to-member thunk computing the adjusted this-pointer then tail-dispatching the member | I |
| `0x7000b1b740` | thunk that tail-calls the `HAS_RECORDS` profile row builder `f_7000b1b750` | C |
| `0x7000b1b750` | builds the profile row: binds `PROFILE`, `PLAYER` and `STASH_NAME` fields and the `HAS_RECORDS` f... | C |
| `0x7000b1b97c` | sets up arena matchup `list` paging: reads `page`, `per_page` and `list` and the `Stick_Left` sel... | C |
| `0x7000b1bb9c` | reads the `current_row` and stores its `ref_id` into the row selection | C |
| `0x7000b1bbfc` | reads the `MatchupList` `total_pages` value into the paging state | C |
| `0x7000b1bc90` | resets the matchup page counter at `+0xb0` to 0 and returns 0 | I |
| `0x7000b1bc9c` | steps the `+0xb0` page index down by one and re-reads `MatchupList` `total_pages` | C |
| `0x7000b1bd38` | reads `current_row` / `ref_id` and compares the row value through `f_70008dc780` | C |
| `0x7000b1bd9c` | reads `current_row`'s `team_id` and feeds it to the team lookup `f_7000ab0188` / `f_7000ab1504` | C |
| `0x7000b1be2c` | constructor zeroes `+0xa0`/`+0xa8`/`+0xb0`, type table `+0x740` at `+0x0` | I |
| `0x7000b1be70` | vtable slot 0: destroys the `+0xa0` member via `f_70008d9090` | I |
| `0x7000b1bea8` | deleting destructor: calls `f_7000b1be70` then frees | C |
| `0x7000b1bed0` | dd_MatchupRating slot 6: walks the table at `+0x6c0` (count at `+0x38`) and builds the rating rows | C |
| `0x7000b1c030` | dd_MatchupRating slot 7: destroys the `+0xa0` member and clears the list head at `+0x8` | C |
| `0x7000b1c080` | dd_MatchupRating slot 8 refresh: iterates the `MatchupList` `items` (`x2` = 4) and resolves... | C |
| `0x7000b1c388` | returns the `dd_MatchupRating` class-name pointer at `+0xa97` (vtable slot 4) | C |
| `0x7000b1c394` | fills a 24-byte out-struct from the `+0x750` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b1c3b8` | deleting-destructor thunk for the basic_string vtable `0x70021ac688`: tail-calls free | C |
| `0x7000b1c3bc` | basic_string assign slot for the matchup string: strlen and memmove under the `+0x18` capacity check | C |
| `0x7000b1c604` | basic_string slot 3 insert/replace for the matchup string: strlen plus memmove | C |
| `0x7000b1c764` | basic_string size getter returning the `+0x18` length | C |
| `0x7000b1c76c` | returns the constant 2 as the basic_string type tag | C |
| `0x7000b1c774` | allocator-wrapper slot calling `f_7001541118` with the object pointer | I |
| `0x7000b1c798` | pointer-to-member thunk over `+0x8`/`+0x18` then tail-dispatch | I |
| `0x7000b1c7b4` | allocates a `0x20`-byte node filled with the static table at `+0x6b8` and the `+0x8`/`+0x10` fields of `x19` | I |
| `0x7000b1c7f8` | equality comparator over the `+0x8` key and the 16-byte value at `+0x10` | I |
| `0x7000b1c838` | deleting-destructor thunk for vtable `0x70021ac700`: tail-calls free | C |
| `0x7000b1c83c` | grow/copy slot: copies n `0x18`-byte elements then tail-calls `f_700089b3c0` | I |
| `0x7000b1c8c8` | element dispatcher: null and `+0xc0` checks, then musttail dispatch through `x1` | I |
| `0x7000b1c918` | returns the element count at `+0x18` | I |
| `0x7000b1c920` | returns the constant 1 as the container element-size tag | I |
| `0x7000b1c928` | vtable slot 1 wrapper: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b1c94c` | pointer-to-member thunk computing the adjusted this-pointer then tail-dispatching the member | I |
| `0x7000b1c970` | thunk that tail-calls the `PLAYER` row builder `f_7000b1c980` | C |
| `0x7000b1c980` | builds the `PLAYER` row on the `+0xb40` widget, including its `TIMER` field | C |
| `0x7000b1cba0` | fills the `AugmentList` `augments` rows, reading each `augment`'s `remaining_time` | C |
| `0x7000b1cdec` | reads the `player_stash` value (key at `+0x140`) as an int | C |
| `0x7000b1ce4c` | reads `player_stash` and passes the value on through `f_70008dc780` | C |
| `0x7000b1ceb0` | looks up the `player_stash` `AugmentList` `augments` entry and copies it out | C |
| `0x7000b1cf80` | compares the `+0xb0` list with `+0xb8` and returns 0 or 1 | I |
| `0x7000b1d008` | constructor zeroes `+0xa0`/`+0xb8`/`+0xc0`, vptr from `+0x70` | I |
| `0x7000b1d060` | vtable slot 0: walks the `+0xb0` list calling `f_7000b1dc9c` then frees | I |
| `0x7000b1d128` | deleting destructor: calls `f_7000b1d060` then frees | C |
| `0x7000b1d150` | ol_Supercharged slot 6: walks the table at `+0x760` (count at `+0x38`) and rebuilds the rows | C |
| `0x7000b1d2b0` | ol_Supercharged slot 7: destroys the `+0xa0` member and unlinks the `+0xb0` list entries | C |
| `0x7000b1d370` | fills the supercharged timer row: formats the time with ^c%d^%02ds %03dms and marks expired rows... | C |
| `0x7000b1d590` | returns the `ol_Supercharged` class-name pointer at `+0x67c` (vtable slot 4) | C |
| `0x7000b1d59c` | fills a 24-byte out-struct from the `+0x80` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b1d5c0` | deleting-destructor thunk for the basic_string vtable `0x70021ac840`: tail-calls free | C |
| `0x7000b1d5c4` | basic_string assign slot for the supercharged string: strlen and memmove under the `+0x18` capacity... | C |
| `0x7000b1d80c` | basic_string slot 3 insert/replace for the supercharged string: strlen plus memmove | C |
| `0x7000b1d96c` | basic_string size getter returning the `+0x18` length | C |
| `0x7000b1d974` | returns the constant 2 as the basic_string type tag | C |
| `0x7000b1d97c` | allocator-wrapper slot calling `f_7001541118` with the object pointer | I |
| `0x7000b1d9a0` | pointer-to-member thunk over `+0x8`/`+0x18` then tail-dispatch | I |
| `0x7000b1d9bc` | allocates a `0x20`-byte node filled with the static table at `+0x870` and the `+0x8`/`+0x10` fields of `x19` | I |
| `0x7000b1da00` | equality comparator over the `+0x8` key and the 16-byte value at `+0x10` | I |
| `0x7000b1da40` | deleting-destructor thunk for vtable `0x70021ac8b8`: tail-calls free | C |
| `0x7000b1da44` | grow/copy slot: copies n `0x18`-byte elements then tail-calls `f_700089b3c0` | I |
| `0x7000b1dad0` | element dispatcher: null and `+0xc0` checks, then musttail dispatch through `x1` | I |
| `0x7000b1db20` | returns the element count at `+0x18` | I |
| `0x7000b1db28` | returns the constant 1 as the container element-size tag | I |
| `0x7000b1db30` | vtable slot 1 wrapper: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b1db54` | pointer-to-member thunk computing the adjusted this-pointer then tail-dispatching the member | I |
| `0x7000b1db70` | deleting-destructor thunk for vtable `0x70021ac920`: tail-calls free | C |
| `0x7000b1db74` | copies the element list into `f_700089ae80`, passing the `+0xc0` data pointer of `x1` | I |
| `0x7000b1dbdc` | indexes the element array with a 16-byte stride (`x3` << 4) and calls `f_700089b160` with its `+0x98` m... | I |
| `0x7000b1dc2c` | returns the element count at `+0x18` | I |
| `0x7000b1dc34` | returns the constant 3 as this container's element-size / type tag | I |
| `0x7000b1dc3c` | vtable slot 1 tail-thunk that calls `f_70008b8530` on the object | I |
| `0x7000b1dc40` | pointer-to-member thunk that dispatches the callee held in `x1` after adjusting this from `+0x8`/`+0x18` | I |
| `0x7000b1dc5c` | equality comparator with swapped operands: compares `x1`'s `+0x8` against `x0`'s, then the `+0x10` pairs | I |
| `0x7000b1dc9c` | recursively walks a two-child tree from `x1`, null-terminated | I |
| `0x7000b1dd00` | thunk that tail-calls the `NONE` menu row builder `f_7000b1dd10` | C |
| `0x7000b1dd10` | builds the `NONE` placeholder row on the `+0xc70` widget of the shared UI object | C |
| `0x7000b1def4` | stores the skill level from `f_7000b1ea0c` into `+0x98` | C |
| `0x7000b1df38` | reads the `VS_CPU` skill-level count (`VSCPU_VALUE.SKILL_LEVEL.VCOUNT`) and calls `f_7000b1ea0c` pe... | C |
| `0x7000b1dff0` | logs `stats.bin` read failure then refreshes via `f_70008c5560` | C |
| `0x7000b1e018` | resolves the arena home and away teams: `HOME_TEAM` / `AWAY_TEAM` into `ARENA_HOME_TEAM` /... | C |
| `0x7000b1e6c0` | atoi-parses the option then calls `f_7000a56dd4` | C |
| `0x7000b1e72c` | reads the `VS_CPU` skill-level choice and applies it through `f_7000b1ea0c` | C |
| `0x7000b1e774` | constructor: type table `+0xa10` at `+0x0`, zeroes `+0x98` | I |
| `0x7000b1e7a8` | dd_PlayNowVsCPU slot 0 destructor thunk that tail-calls `f_70007e10f0` | C |
| `0x7000b1e7ac` | deleting destructor: calls `f_7000b1e7a8` then frees | C |
| `0x7000b1e7d0` | dd_PlayNowVsCPU slot 6: transitions the arena sub mode (logs the from/to ids), builds the roster... | C |
| `0x7000b1e95c` | checks the live roster load state: logs the CLiveRosterEngine `LoadRosterFileFromDisk` state and re... | C |
| `0x7000b1ea04` | empty virtual stub, 8-byte span: prologue and return only, no operations | I |
| `0x7000b1ea0c` | builds the `VS_CPU` skill-level and team keys (`VSCPU_VALUE.SKILL_LEVEL[%d]`, `TEAM[%d]`,... | C |
| `0x7000b1ead0` | returns the `dd_PlayNowVsCPU` class-name pointer at `+0xdc4` (vtable slot 4) | C |
| `0x7000b1eadc` | fills a 24-byte out-struct from the `+0xca8` member and a `+0x718` string placed at `+0x10` | I |
| `0x7000b1eb00` | deleting-destructor thunk for vtable `0x70021aca88`: tail-calls free | C |
| `0x7000b1eb04` | grow/copy slot: copies n `0x18`-byte elements then tail-calls `f_700089b3c0` | I |
| `0x7000b1eb90` | element dispatcher: null and `+0xc0` checks, then musttail dispatch through `x1` | I |
| `0x7000b1ebe0` | vtable slot 4 getter of class `0x70021aca88`: returns the 64-bit field at `+0x18` of the object at `x0` | I |
| `0x7000b1ebe8` | vtable slot 5 of `0x70021aca88`: returns the constant 1, a type/kind tag for the object at `x0` | I |
| `0x7000b1ebf0` | vtable slot 1 of `0x70021aca88`: runs `f_700088feb8` for the object, saves `x19`, then tail-calls f_700... | I |
| `0x7000b1ec14` | virtual-dispatch thunk: adds the offset at `+0x20` to the pointer at `+0x10`, then jumps through the... | I |
| `0x7000b1ec30` | deleting-destructor thunk at vtable `0x70021acaf0` slot 1: frees the object at `x0` | C |
| `0x7000b1ec34` | string container slot 2: compares the `+0x18` length with `x3`, then rebuilds the `+0x10` buffer with s... | I |
| `0x7000b1ee7c` | string container slot 3: capacity check against `x3` then copies the `+0x10` buffer, ending in an unw... | I |
| `0x7000b1efdc` | vtable slot 4 of `0x70021acaf0`: getter for the 64-bit field at `+0x18` | I |
| `0x7000b1efe4` | vtable slot 5 of `0x70021acaf0`: returns the constant 2 | I |
| `0x7000b1efec` | vtable slot 1 of `0x70021acb30`: stashes `x0` on the stack and forwards to `f_7001541118`, then returns | I |
| `0x7000b1f010` | virtual-base adjust thunk: adds the offset at `+0x18` to the pointer at `+0x8` and tail-dispatches th... | I |
| `0x7000b1f02c` | allocates `0x20` bytes and fills a handle: type pointer from `x8` (`+0xb20` then `+0x10`) plus two fields... | I |
| `0x7000b1f070` | vtable slot 4 of `0x70021acb30`: equality of two objects on `+0x8` and then the 16-byte value at `+0x1`... | I |
| `0x7000b1f0b0` | thunk that tail-calls `f_7000b1f0c0`, the widget builder that uses `"INVITE_USER_STATUS_TAB"` | C |
| `0x7000b1f0c0` | builds the invite-status panel under `+0xf00`: float constants plus the "`NODATA`", "`MY_COL`", "... | C |
| `0x7000b1f3c8` | parses the standings filter request: reads "`ENTER_SLOT`", "`CURRENT_FILTER`", "`coopseason`", "... | C |
| `0x7000b1f61c` | user-search variant of the filter parse: adds "`SEARCHUSER`"/"`username`" to the "`ENTER_SLOT`"/"... | C |
| `0x7000b1f840` | fills the player-complaint reason list from "`player_complaint_reasons`" into "`complaint_type`",... | C |
| `0x7000b1fb08` | posts one report: formats "`leaderboard.player[%d].arena_team_id`" and writes "`player_id`", "... | C |
| `0x7000b1fce8` | looks up the "`leaderboard`" node under "`ARENA_STATSD`" and runs `f_70007e5188` on it; returns 0 | C |
| `0x7000b1fd68` | reads "`leaderboard.page`" and "`leaderboard.total_pages`" from "`ARENA_STATSD`" and returns 2 on... | C |
| `0x7000b1fe00` | same page/total_pages query as `0x7000b1fd68`, a duplicate landing pad with its own 0x2 return path | C |
| `0x7000b1fe98` | sets the dword at `+0xa4` to 1 and returns 0; a single-flag setter | I |
| `0x7000b1fea8` | returns 2 when the object's `+0x9c` field equals `0x4d`, after resolving "`ARENA_STATSD`"; otherwise 0 | C |
| `0x7000b1fef4` | applies a `leaderboard` row's "hue", "saturation" and "brightness" colours, reading them through... | C |
| `0x7000b200a0` | compares a "`leaderboard_columns.column[%d].name`" against "`_primary_saturation`" with memcmp an... | C |
| `0x7000b2024c` | reads "`leaderboard.player[%d].arena_team_id`" under "`ARENA_STATSD`" and returns 2 when the valu... | C |
| `0x7000b202d8` | same `+0x22b` lookup but formats the `"arena_team_id"` value through `f_70007e4b94` and `f_70008dc780` | C |
| `0x7000b20358` | strcmp's a key against "`player_name`" and writes the "`PLAYER_NAME`", "`team_data`" and "`logos`... | C |
| `0x7000b204a0` | builds a platform account-id string from "`leaderboard.player[%d].platform`" and "... | C |
| `0x7000b20644` | expands the "leaderboard.player" vector: allocates through `f_7000c9e16c` and strcpy's each "arena_... | C |
| `0x7000b20874` | constructor stores 1 at `+0x98`/`+0xa0`, zeroes `+0xa8`/`+0x118` | I |
| `0x7000b208d0` | vtable slot 0: vptr from `+0x9e0`, releases `+0x110`/`+0x118` | I |
| `0x7000b20a98` | deleting destructor: calls `f_7000b208d0` then frees | C |
| `0x7000b20abc` | standings screen init: calls `f_70007df4cc`, sets the `+0xa4` flag to 1 and clears the `+0xa8` and `+0xc`... | I |
| `0x7000b20b18` | vtable slot 7 of the standings screen: tail-calls `f_70007df4d0`, the shared base entry point | I |
| `0x7000b20b1c` | fills the standings table from "`ARENA_STATSD`"/"`leaderboard`" and shows "`No qualifying teams`"... | C |
| `0x7000b20fb0` | walks the "`leaderboard`" players and copies "`arena_team_id`", "`name`" and "`location`" into th... | C |
| `0x7000b210d0` | vtable slot 4 of the standings screen: returns the name pointer at `x0 + 0xcf3`, the literal "... | C |
| `0x7000b210dc` | vtable slot 10: fills the caller's 24-byte record at `x8` from the `+0x9f0` field and the `+0x718` tabl... | I |
| `0x7000b21100` | deleting-destructor thunk at vtable `0x70021acd50` slot 1: frees the object at `x0` | C |
| `0x7000b21104` | string container slot 2 of `0x70021acd50`: length check at `+0x18` against `x3`, then strlen/memmove re... | I |
| `0x7000b2134c` | string container slot 3 of `0x70021acd50`: copies the `+0x10` buffer after the `+0x18` capacity check;... | I |
| `0x7000b214ac` | vtable slot 4 of `0x70021acd50`: getter for the 64-bit field at `+0x18` | I |
| `0x7000b214b4` | vtable slot 5 of `0x70021acd50`: returns the constant 2 | I |
| `0x7000b214bc` | vtable slot 1 of `0x70021acd90`: stashes `x0` on the stack and forwards to `f_7001541118` | I |
| `0x7000b214e0` | virtual-base adjust thunk using the `+0x8` pointer and the `+0x18` offset, then `rt_dispatch` through `x4` | I |
| `0x7000b214fc` | allocates `0x20` bytes for a handle: type pointer from `x8` (`+0xd80` then `+0x10`) plus two fields copie... | I |
| `0x7000b21540` | vtable slot 4 of `0x70021acd90`: equality on `+0x8` and on the 16-byte value at `+0x10`; returns 1 on m... | I |
| `0x7000b21580` | deleting-destructor thunk at vtable `0x70021acdc8` slot 1: frees the object at `x0` | C |
| `0x7000b21584` | vtable slot 2 of `0x70021acdc8`: `+0x18` check against `x3` then tail-calls `f_700089b3c0` with the `+0x10`... | I |
| `0x7000b21610` | vtable slot 3: when `x1` is non-null and its `+0xc0` pointer is set, tail-dispatches through the slot... | I |
| `0x7000b21660` | vtable slot 4 of `0x70021acdc8`: getter for the field at `+0x18` | I |
| `0x7000b21668` | vtable slot 5 of `0x70021acdc8`: returns the constant 1 | I |
| `0x7000b21670` | vtable slot 1 of `0x70021ace08`: calls `f_700088feb8`, restores `x19`, then tail-calls `f_70008b8530` | I |
| `0x7000b21694` | virtual-dispatch thunk on the `+0x10` pointer with the `+0x20` offset, jumping through the slot in `x4` | I |
| `0x7000b216b0` | deleting-destructor thunk at vtable `0x70021ace30` slot 1: frees the object at `x0` | C |
| `0x7000b216b4` | vtable slot 2: compares `+0x18` with `x3`, allocates `0x18` bytes | I |
| `0x7000b21748` | vtable slot 3 of `0x70021ace30`: same null and `+0xc0` guard as `0x7000b21610` but dispatches via f_700... | I |
| `0x7000b21798` | vtable slot 4 of `0x70021ace30`: getter for the field at `+0x18` | I |
| `0x7000b217a0` | vtable slot 5 of `0x70021ace30`: returns the constant 6 | I |
| `0x7000b217a8` | deleting-destructor thunk at vtable `0x70021ace70` slot 1: frees the object at `x0` | C |
| `0x7000b217ac` | virtual-dispatch thunk with two trap sites: jumps through `x7` taken from the `+0x10` vtable and the... | I |
| `0x7000b217d0` | thunk that tail-calls `f_7000b217e0`, the pager builder that uses `"OPTION_COUNT"` | C |
| `0x7000b217e0` | builds the `OPTION`/`OPTION_COUNT` pager under `+0x50`: float constants plus one button per "... | C |
| `0x7000b219dc` | returns the 16-bit value read by `f_70008bb110` when it succeeds | I |
| `0x7000b21a10` | reads "`AG_DETAILS`" "`home_team`"/"`away_team`" and stores the chosen side in "`AG_CURRENT_TEAM`" | C |
| `0x7000b21af0` | getter for the 32-bit field at `+0x98` of the object at `x0` | I |
| `0x7000b21af8` | atoi-parses the argument into the int at `+0x98` | C |
| `0x7000b21b44` | keys "`arena_game_details`" by the `+0x1ac` id and fills the "`AG_DETAILS`" home and away team fields | C |
| `0x7000b21c68` | constructor: type table `+0xf00` at `+0x0` | I |
| `0x7000b21c98` | vtable slot 0 of the `PostGameDetails` screen: tail-calls `f_70007e10f0`, the shared constructor | I |
| `0x7000b21c9c` | deleting destructor: calls `f_7000b21c98` then frees | C |
| `0x7000b21cc0` | empty virtual stub, 5 lines: prologue and return only, no operations (slot 6 of vtable `0x70021acf10`) | I |
| `0x7000b21cc4` | empty virtual stub, 5 lines: prologue and return only, no operations (slot 7 of vtable `0x70021acf10`) | I |
| `0x7000b21cc8` | vtable slot 8: looks the record id up through `f_7000df0aa0` on the `+0x850` table and formats it wit... | I |
| `0x7000b21d88` | vtable slot 4: returns the name pointer at `x0 + 0xa9e`, the literal "`dd_PostGameDetails`" | C |
| `0x7000b21d94` | vtable slot 10: fills the caller's 24-byte record from the `+0x858` field and the `+0x718` table entry | I |
| `0x7000b21db8` | deleting-destructor thunk at vtable `0x70021acf78` slot 1: frees the object at `x0` | C |
| `0x7000b21dbc` | vtable slot 2 of `0x70021acf78`: `+0x18` check then tail-call `f_700089b3c0` with the `+0x10` buffer, siz... | I |
| `0x7000b21e48` | vtable slot 3 of `0x70021acf78`: null and `+0xc0` guard, then tail-dispatch through `x1` | I |
| `0x7000b21e98` | vtable slot 4 of `0x70021acf78`: getter for the field at `+0x18` | I |
| `0x7000b21ea0` | vtable slot 5 of `0x70021acf78`: returns the constant 1 | I |
| `0x7000b21ea8` | vtable slot 1 of `0x70021acfb8`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000b21ecc` | virtual-dispatch thunk on `+0x10` and `+0x20` of `0x70021acfb8`, jumping through the slot in `x4` | I |
| `0x7000b21ee8` | deleting-destructor thunk at vtable `0x70021acfe0` slot 1: frees the object at `x0` | C |
| `0x7000b21eec` | string container slot 2 of `0x70021acfe0`: `+0x18` length compared with `x3`, then strlen/memmove rebui... | I |
| `0x7000b22134` | string container slot 3 of `0x70021acfe0`: copy of the `+0x10` buffer after the capacity check, unwin... | I |
| `0x7000b22294` | vtable slot 4 of `0x70021acfe0`: getter for the field at `+0x18` | I |
| `0x7000b2229c` | vtable slot 5 of `0x70021acfe0`: returns the constant 2 | I |
| `0x7000b222a4` | vtable slot 1 of `0x70021ad020`: stashes `x0` on the stack and forwards to `f_7001541118` | I |
| `0x7000b222c8` | virtual-base adjust thunk on the `+0x8` pointer and `+0x18` offset with a tail dispatch through `x4` | I |
| `0x7000b222e4` | allocates `0x20` bytes for a handle: type pointer from `x8` after two `+0x10` adds, plus two copied fields | I |
| `0x7000b22328` | vtable slot 4 of `0x70021ad020`: equality on `+0x8` and the `+0x10` pair, with two trap sites | I |
| `0x7000b22370` | thunk that tail-calls `f_7000b22380`, the panel builder that uses `"COLOR_FIELD_NAME"` | C |
| `0x7000b22380` | builds the logo-editor colour panel under `+0x460` with `EDITPANE`, `LAYER_TEX`, `SHAPE_TEX`,... | C |
| `0x7000b227f8` | increments the colour index `+0x120` and refreshes Color Fields | C |
| `0x7000b228c0` | adds 8 to the colour index `+0x120` and refreshes Color Fields | C |
| `0x7000b22990` | large colour-editor update driving the `AdjustHueIndicator` slider | C |
| `0x7000b23078` | clipboard paste: sets the `+0x12d` flag, stores `x20` in `+0x128` and copies "`Clipboard_IN`" into "... | C |
| `0x7000b231a8` | sets the byte at `+0x130` to 1 and returns 0; enables one editor flag | I |
| `0x7000b231b8` | uploads the recoloured logo: rebuilds the "`LogoTeam%d_%d`" textures from the "`Color Fields`" en... | C |
| `0x7000b23508` | second logo-upload path: the same "`LogoTeam%d_%d`" and "`Color Fields`" rebuild behind the `+0x12`... | C |
| `0x7000b2386c` | when mode `+0x121` is 3, forwards 1 to `f_70016a4d80` | I |
| `0x7000b23898` | when mode `+0x121` is 3, forwards 0 to `f_70016a4d80` | I |
| `0x7000b238c4` | clears the byte at `+0x12c` and returns 0 | I |
| `0x7000b238d0` | refreshes the Color Fields panel and returns 0 | C |
| `0x7000b238e8` | tests bit 15 of `+0x750`->`+0x1c` then drives the selector | I |
| `0x7000b23978` | getter for the byte at `+0x717` | I |
| `0x7000b23980` | getter for the byte at `+0x123`, the editor's layer kind (compared with 5 elsewhere in the window) | I |
| `0x7000b23988` | toggles the boolean at `+0x12c` | I |
| `0x7000b2399c` | switches on tab index `+0x120` calling two widget helpers | I |
| `0x7000b23a2c` | scroll-bar step-up: calls `f_70016b9028` on the `+0x750` widget, then `f_70016b916c` for the "... | C |
| `0x7000b23ae4` | scroll-bar drag: calls `f_70016b907c` on the `+0x750` widget, then `f_70016b916c` for the "... | C |
| `0x7000b23b9c` | scroll-bar release: calls `f_70016b8df4` on the `+0x750` widget, then `f_70016b916c` for the "... | C |
| `0x7000b23c54` | scroll-bar auto-repeat: `f_70016b8eac` on the `+0x750` widget, then `f_70016b916c` for the "... | C |
| `0x7000b23d0c` | scroll-bar wheel handler: `f_70016b8f7c` on the `+0x750` widget, then `f_70016b916c` for the "... | C |
| `0x7000b23dc4` | scroll-bar thumb move: `f_70016b8fd8` on the `+0x750` widget, then `f_70016b916c` for the "... | C |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
