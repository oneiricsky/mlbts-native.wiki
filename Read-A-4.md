_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region A, part 4 of 5: 3,500 functions read from their own code (986 confirmed by a string or a named callee, 2,500 inferred from the operations, 14 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000440000</code> to <code>0x700047ffff</code> · 374 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000467870` | guards via `f_700043b2d8` then applies several 4572xx updates | I |
| `0x70004679a0` | guards via `f_700043b2d8`, returns `LD8[object+0xb8]` | I |
| `0x7000467ab0` | returns the byte at `+0xb8` of the object in `x8` | I |
| `0x7000467ac0` | null-guards out-param then reads via `f_700043b2d8`, second variant | I |
| `0x7000467b60` | guards via `f_700043b2d8` then calls `f_70004572cc` | I |
| `0x7000467bb0` | clamps `LD32[+0xe98]` to 0xe and branches on 4 | I |
| `0x7000467bd8` | default switch arm: prints "`Not handled in switch statement`" and returns 0 after looking up the... | C |
| `0x7000467cec` | lookup via `f_700044b2d4` then `f_700044b460` | I |
| `0x7000467d2c` | runs `f_7000468c58` then `f_7000467d48` in sequence | I |
| `0x7000467d48` | handles map entry `0xd06` via `f_700040f21c`/`f_70006f1f54` | I |
| `0x7000467dc4` | updates state via `f_70004666b0` then `f_70007696a4` | I |
| `0x7000467e34` | runs `f_700066cc70` then `f_700045c724` and `f_700066c9d0` | I |
| `0x70004680f0` | updates record at `+0x760` for id `0xd06` | I |
| `0x700046823c` | lookup via `f_700044b2d4` then `f_70006b96a0`, 351 more ops | I |
| `0x70004682b0` | formats and logs the game grade with the "`Game Grade %.2f (B %.2f/%d, F %.2f/%d P %.2f/%d)`" format | C |
| `0x70004687fc` | calls `f_7000440cc0`/`f_70004449b0` then tails `f_700043e8d4` | I |
| `0x7000468814` | sets flag via `f_700044b334`(1) then calls `f_7000434b0c` | I |
| `0x700046884c` | clears flag via `f_700044b334`(0) after lookup | I |
| `0x7000468880` | handles id `0xd06` record then tails `f_700040fdc0` | I |
| `0x7000468a68` | builds list via `f_7000744e84`/`f_7000744ef0` after flag test | I |
| `0x7000468c58` | guards on `f_700040f14c`/`f_700040f21c` then calls `f_700070eb3c` | I |
| `0x7000468cf0` | loads record at `+0x760` and rewrites via `f_700184cc20` | I |
| `0x7000468f40` | stores the pointer built from `+0xbc0` + `0x10` into the object's first field | I |
| `0x7000468f54` | empty function, 5 lines: prologue and return only | I |
| `0x7000468f58` | destructor: calls `f_7000468f54` then tail free | C |
| `0x7000468f80` | loads `+0x730` object then builds `INV_ANON` item | C |
| `0x7000469098` | returns the byte at `+0xc19` of the object in `x8` | I |
| `0x70004690a8` | returns `LD8[+0x8c]` when type byte `+0x88` equals 0xe | I |
| `0x70004690d0` | calls `f_700040fad4` and returns 0 | I |
| `0x70004690e8` | disables recording and screenshots then runs RTTS startup | C |
| `0x700046915c` | calls four cleanup helpers in sequence | I |
| `0x7000469180` | tests `f_70003fde14` then tails `f_70003ff0ac` | I |
| `0x70004691a0` | fetches object via `f_70018356d0` then updates at `+0x760` | I |
| `0x7000469454` | guards `LD32[x0]` type then calls `f_7000468cf0` | I |
| `0x7000469590` | thin wrapper calling `f_700046884c` | I |
| `0x70004695a8` | handles type `0x17` record via `f_70006b3c50`/`f_7000725020` | I |
| `0x7000469734` | handles record via `f_700185c420` and `f_700181ad34` | I |
| `0x70004699cc` | looks up object type `0x11` then calls `f_70007aa010` on `+0xc80` | I |
| `0x7000469a28` | calls `f_700042dd60` then `f_700042df70` | I |
| `0x7000469a48` | calls `f_7000427360` with argument 1 | I |
| `0x7000469a64` | calls `f_700041d240` with argument 1 | I |
| `0x7000469a80` | reads flag `0x14` via `f_7001824b74` then calls `f_70007aa010` | I |
| `0x7000469ad0` | runs `f_7000467dc4` then branches on flag `0x14` value | I |
| `0x7000469bf4` | calls `f_700043aa30`, `f_7000436f04` and `f_7000444a14` | I |
| `0x7000469c14` | looks up object type 3 then calls `f_70007aa010` on `+0xc80` | I |
| `0x7000469c54` | looks up object type 3 via `f_70006e04b0` then `f_70007aa010` | I |
| `0x7000469c88` | tests byte at `+0x73` then calls `f_700078cfbc` for `0xd06` | I |
| `0x7000469d00` | looks up object type `0x19` then calls `f_70007aa010` | I |
| `0x7000469d40` | reads `LD16[+0x32]` from `+0x350` object then `f_70006f4c74` | I |
| `0x7000469db4` | checks packed constant via `f_70005398c0` then `f_7000405808` | I |
| `0x7000469ec0` | branches on `f_70004000e8` state then `f_70003fee0c`/`f_70007aa010` | I |
| `0x7000469f28` | guards on `f_70003fde9c` then calls `f_70006f4c3c` | I |
| `0x7000469f74` | thin wrapper calling `f_70003ff0ac` | I |
| `0x7000469f8c` | switches on `f_70004000e8` state 1/2 then `f_7000405808` | I |
| `0x700046a0e8` | calls `f_70007aa010` with id `0x2e` on `+0xc80` object | I |
| `0x700046a118` | thin wrapper calling `f_7000467e34` | I |
| `0x700046a130` | runs `f_700066cc70` then calls `f_700183f6e4`/`f_700183e8e0` | I |
| `0x700046a39c` | looks up object type 1 then calls `f_70007aa010` | I |
| `0x700046a3e0` | handles message type `0x12` with flag +7 via `f_70006e8e8c` | I |
| `0x700046a930` | handles message type `0x12` via `f_7000723a9c`/`f_7000725630` | I |
| `0x700046a98c` | thin wrapper calling `f_7000447240` | I |
| `0x700046a9a4` | handles message type `0x12` flag +5 via `f_70006e9670` | I |
| `0x700046a9e4` | handles message type `0x12` via `f_70006ea560` | I |
| `0x700046aa14` | handles type `0x1a` record then calls `f_7000468a68` | I |
| `0x700046aa48` | thin wrapper calling `f_700065a980` | I |
| `0x700046aa60` | handles type `0x1a` via `f_7000744e84` and `f_70007bb804` | I |
| `0x700046ab0c` | thin wrapper calling `f_7000446f00` | I |
| `0x700046ab24` | calls `f_7000415600` with arguments 0 and 1 | I |
| `0x700046ab44` | runs seven-step RTTS stat reset sequence | I |
| `0x700046ab78` | advances 16-bit counter at `+0x1a` after `f_700066cdf0` | I |
| `0x700046af48` | calls `f_70007aa010` with id `0x1f` on `+0xc80` object | I |
| `0x700046af84` | handles type `0x1d` record via `f_700066fd04` | I |
| `0x700046aff4` | clears many slots by calling `f_7000400ae8` repeatedly | I |
| `0x700046b254` | sets value 6 via `f_7001824c18` then `f_700076c6b0` | I |
| `0x700046b284` | handles type `0x21` record then calls `f_7000468814` | I |
| `0x700046b2f8` | guards via `f_70006ef4a0` then updates id `0xd06` record | I |
| `0x700046b3dc` | handles type 0xd record via `f_70007bfaa0` | I |
| `0x700046b468` | handles type 0xd at `+0x760` then calls `f_7000468880` | I |
| `0x700046b52c` | handles type 0xd via `f_7000723c10` | I |
| `0x700046b5c0` | null-guarded stats routine; 327 hidden ops calling `f_700185c230` and `f_70004388f0` | I |
| `0x700046bb6c` | checks type word 0xd, then formats a string via `f_70006fa4d8` | I |
| `0x700046bc28` | looks up key `0xd06` in table at `+0x760`, returns first field | I |
| `0x700046bcc0` | forwards to `f_70004350a0` then returns 0 | I |
| `0x700046bcd8` | chains `f_7001824b74`, two bit tests, then `f_700044717c` | I |
| `0x700046bd3c` | forwards to `f_7000446fc0`, returns 0 | I |
| `0x700046bd54` | type`-0x15` handler: `f_7000467e34` then `f_7000659254` | I |
| `0x700046be00` | type`-0x15` object with `+0x8` set, calls `f_70006f72f8` | I |
| `0x700046be94` | calls `f_700066e15c` then `f_70004687fc` | I |
| `0x700046beb0` | forwards to `f_7000407de0` | I |
| `0x700046bec8` | forwards to `f_70004004a8` | I |
| `0x700046bee0` | type`-0x16` handler producing Game Grade text via `f_70004682b0` | C |
| `0x700046bfa8` | queries `f_700075aaac` then reads `+0x398` and `+0x3c5` | I |
| `0x700046bff0` | forwards to `f_700040079c` | I |
| `0x700046c008` | type`-0x16` object with `+0x4` set, calls `f_70006b96a0` | I |
| `0x700046c05c` | sets byte 1 at [[obj`+0xce0`]] | I |
| `0x700046c074` | forwards to `f_7000de7c28` | I |
| `0x700046c08c` | queries id `0x18`, returns 1 when result is 3 | I |
| `0x700046c0c4` | reads 16-bit field at `+0x32` of object at `+0x350` | I |
| `0x700046c130` | key`-0xd06` lookup at `+0x6c0` then 78-op update | I |
| `0x700046c290` | disables recording and screenshots, then runs `f_700044ca04` path | C |
| `0x700046c328` | creates player options through `f_70004121a0` with createplayeroptions | C |
| `0x700046c3dc` | re-enables recording and screenshots, then calls `f_7000431440` | C |
| `0x700046c3fc` | key`-0xd06` lookup at `+0x6c0` then `f_7000658af0` | I |
| `0x700046c424` | loops all teams to find a player (`f_7000770900`) | C |
| `0x700046c504` | key`-0xd06` lookup, then `f_70006f32c8` with local flag | I |
| `0x700046c588` | sets attribute by index, logs error when index invalid | C |
| `0x700046c624` | reads pointer at `+0x350`, falls back to `f_70018263f8` | I |
| `0x700046c694` | `f_70007698d8` then key`-0xd06` lookup and 73-op body | I |
| `0x700046c804` | returns bitfield `x8` and `0x1ff` compared against `0x5e` | I |
| `0x700046c870` | sets id `0x14` to 0 then calls `f_70003fc9d0` | I |
| `0x700046c894` | table at `+0x760` keyed `0xd06` then 103-op compare | I |
| `0x700046ca4c` | forwards to `f_7000404950` | I |
| `0x700046ca70` | branches on count at `+0x760+0x38` below 1 | I |
| `0x700046caf4` | type`-0x2f` object with `+0x8`==2, calls `f_70006f4c3c` | I |
| `0x700046cb5c` | type`-0x33` object with `+0x8`==1, calls `f_70006700f0` | I |
| `0x700046cba4` | key`-0xd06` lookup then 191-op loop calling `f_70017c146c` | I |
| `0x700046cd0c` | resolves the player node at `x0+0x6c0` and logs "`ERROR`! Could not find player %s %s on team %d!"... | C |
| `0x700046cec8` | type`-0x3e` object with pointer at `+0x8`, calls `f_700045efc8` | I |
| `0x700046cf08` | type`-0x43` handler dispatching many table entries | I |
| `0x700046d008` | type`-0x46` handler with index at `+0x8`, 253 ops | I |
| `0x700046d120` | tests the `RTTS_Player_Made_MLB` `season_date` flag; returns 0 early when `x0` is null or `LD32[x0]`... | C |
| `0x700046d474` | calls `f_70015410b4` with pointer at `+0x10` when flag set | I |
| `0x700046d4b4` | type`-0x40` handler walking list at `+0x18` | I |
| `0x700046d720` | type`-0x42` handler checking `f_70007695f8` and `f_70018260f0` | I |
| `0x700046d8e0` | type`-0x42` handler ending in `f_7000725630` | I |
| `0x700046d98c` | type`-0x48` handler building UI via `f_7000439750` family | I |
| `0x700046da8c` | type`-0x6b` handler reading pointer at `+0x8` | I |
| `0x700046db08` | type`-0x4a` handler with 151-op body | I |
| `0x700046dd7c` | type`-0x49` handler looping via `f_700077e74c` | I |
| `0x700046def8` | type`-0x55` handler checking `f_7000725020` result | I |
| `0x700046dffc` | type`-0x5e` handler reading pointer at `+0x8` | I |
| `0x700046e0f4` | reads count at `+0x760+0x38`, then 107-op dispatch | I |
| `0x700046e228` | schedules the career-arbitration popup: resolves the `+0x6c0` node, tests `f_700183aa74`, then fires... | C |
| `0x700046e2fc` | type`-0x65` handler with 84-op body | I |
| `0x700046e4a0` | type`-0x61` handler on object at `+0x8` | I |
| `0x700046e508` | type`-0x62` handler using pointer at `+0x10` | I |
| `0x700046e560` | type`-0x38` handler testing `f_7000725020` flag | I |
| `0x700046e668` | type`-0x69` handler with object at `+0x8` | I |
| `0x700046e6dc` | type`-0x6c` handler reading pointer at `+0x10` | I |
| `0x700046e72c` | key`-0xd06` lookup then 77-op body | I |
| `0x700046e8b8` | type`-0x6a` handler reading pointer at `+0x10` | I |
| `0x700046e910` | type`-0x6d` handler calling `f_7001824c18` and `f_70006f3154` | I |
| `0x700046e9ac` | key`-0xd06` lookup then `f_70007107e4` and `f_70007108d0` | I |
| `0x700046eaa0` | compares `x0` with 5, returns 0 or 1 | I |
| `0x700046eaac` | uses low byte of `x0`, table `+0x760` keyed `0xd06` | I |
| `0x700046eb14` | probes the `+0x760` node and compares the low byte of `x0` with 5 before branching to `f_7001843da0` an... | I |
| `0x700046eb90` | table at `+0x760` keyed `0xd06`, calls `f_700183bacc` | I |
| `0x700046ec4c` | maps a byte to 4, 10 or a rotated constant | I |
| `0x700046ec90` | copies 12 bytes from `x1` and zeroes three fields | I |
| `0x700046eca4` | zeroes the small block at `x0`: the dword at `+0x20` and the 16 bytes at `+0x10` and `+0x0` | I |
| `0x700046ecb4` | table at `+0x760` keyed `0xd06`, stores int at `+0x14` | I |
| `0x700046eda4` | vector-register saving computation after keyed lookup | I |
| `0x700046eff8` | walks `+0x760` table, calls `f_700077785c` and `f_700046eda4` | I |
| `0x700046f2e8` | very large routine selecting 1, 2 or 3 from comparisons | I |
| `0x700046f9d4` | table at `+0x760` keyed `0xd06`, 145-op body | I |
| `0x700046fc08` | table at `+0x760` keyed `0xd06` via `f_700181a81c` | I |
| `0x700046fd40` | tail-calls `f_70004b8994` with `x1`=2 after constant compare | I |
| `0x700046fd48` | maps an index up to 6 to its table row through `f_70004b8994`, otherwise returns the default at `+0x30d` | C |
| `0x700046fd64` | index lookup for values up to 11 that tail-calls `f_70004b8960` with `x1` = 0, else returns `x0 + 0x30d` | C |
| `0x700046fd80` | formats one labelled name/value line with snprintf, resolving indices through `f_70004b8994` and f_... | C |
| `0x700047001c` | builds a two-field text line with `f_7000559eac` and snprintf, mapping the second index through f_7... | C |
| `0x70004701d8` | formats the "`%d%s%d%s%d`" score-like line with snprintf after two preparation calls (`f_7000559f9`... | C |
| `0x7000470334` | registers the dynamic loading-screen root (`DynLoadScrRoot`, `DynamicLoadingScreens`) for the ui... | C |
| `0x70004704a4` | toggles the loading-screen view: reads the `+0xe88` pointer and drives the `LoadingScreens` and... | C |
| `0x70004705d0` | loading-screen step: `f_7000470ffc` then `f_700089e8c4` loop | I |
| `0x7000470674` | builds the "`Texture`" asset binding, taking the pointer at `x8+0xec8` and finishing with `f_70008b8`... | C |
| `0x70004707bc` | rebinds the "`Texture`" asset entry, taking the pointer at `x21+0xe0` and releasing through f_70008... | C |
| `0x70004708c0` | builds the "`EnterGame`" loading-screen asset (with the "`Texture`" entry) and finalises it via f... | C |
| `0x7000470b98` | checks object at `+0xe0` and calls `f_700089e8c4` with 1 | I |
| `0x7000470bd4` | lazily allocates `0x188`-byte thread object at `+0xe20` | I |
| `0x7000470d6c` | duplicate lazy `0x188`-byte thread creator at `+0xe20` | I |
| `0x7000470ef8` | reads `+0xe0` and `+0x5f8`, tail-calls `f_700089d728` | I |
| `0x7000470f1c` | writes pointer from `+0xe0` out, returns non-null bool | I |
| `0x7000470f4c` | allocates 1 byte and stores it in `+0xe40` slot | I |
| `0x7000470fbc` | returns pointer at `+0xf8` through out-param | I |
| `0x7000470fdc` | same `+0xf8` pointer getter, returns 1 | I |
| `0x7000470ffc` | returns `+0xe50` pointer when `+0xe68` slot non-empty | I |
| `0x7000471040` | loading-screen update walking `+0xe60` vector via `f_70004724d0` | I |
| `0x70004714b0` | large loading task runner polling `f_70008dc780` repeatedly | I |
| `0x7000471c1c` | opens container via `f_700180ef20` then dispatches `f_70000001d0` | I |
| `0x7000471ee0` | creates a `DynamicLoadingScreens` entry: snprints the "$(PLATFORM)" name, allocates it with opera... | C |
| `0x7000472280` | empty function, 5 lines: vtable `0x700217dbf0` slot 0 is a bare return | I |
| `0x7000472284` | checks `+0xe50`/`+0xe40` slots, builds `DynamicLoadingScreens` path | C |
| `0x70004722f0` | compares index with count at [`+0xe60`], returns bool | I |
| `0x70004723b0` | indexes `+0xe60` array element via `f_7000472538` | I |
| `0x700047248c` | vtable slot 1 of 6: tail-calls operator delete on the object | I |
| `0x7000472490` | vtable slot 2: passes the count at `x2+0xc` and the buffer at `x2+0x10` to `f_7000472570` | I |
| `0x70004724bc` | empty function, 5 lines: vtable `0x700217dbf0` slot 3 returns immediately | I |
| `0x70004724c0` | vtable slot 4: constant stub that sets `x0` = 0 | I |
| `0x70004724c8` | vtable slot 5: constant stub that sets `x0` = 0, 7 lines with no callers | I |
| `0x70004724d0` | bounds-checked 8-byte element lookup by 16-bit count | I |
| `0x7000472504` | same bounds-checked 8-byte element lookup | I |
| `0x7000472538` | bounds-checks 64-bit count, returns element with stride `0x18` | I |
| `0x7000472570` | walks collection at `+0x8` calling `f_70004726e0` | I |
| `0x70004726e0` | sets flag byte at `+0x3`, tail-calls `f_7000472710` | I |
| `0x7000472700` | thunk with no callers: tail-calls `f_7000472710`, the chat-pie field writer | I |
| `0x7000472710` | vtable slot 95: writes the chat-pie and voice-chat block (`TEXTCHAT_ENABLED`, `VOICECHAT_ENABLED`... | C |
| `0x7000472cb4` | turns the voice-chat slides on: checks `f_700089e8c4` on the `+0x20` view, focuses via `f_7000475bc0` a... | C |
| `0x7000472d54` | turns the voice-chat slides off: sends the `+0x9b7` message (`0xff`) with `f_700089d4e0` and clears the... | C |
| `0x7000472da8` | activates the chat window: sends the `+0x1d0` message (`0xff`) and clears the byte at `+0x40` | C |
| `0x7000472dec` | returns the 32-bit field at `+0x30` of the object | I |
| `0x7000472df4` | atoi-parses a string then memsets the output buffer | I |
| `0x7000472e68` | atoi parse with 83-op body after non-empty check | I |
| `0x7000472eac` | parses the id with atoi and creates a player_complaint object through operator new and `f_70004766f8` | C |
| `0x7000473010` | `CoOpLobby` roster walk guarded by int at `+0x3c` | C |
| `0x7000473370` | `CoOpLobby`: decrements count at `+0x3c` and branches | C |
| `0x7000473468` | `CoOpLobby`: reads `+0x3c`, calls `f_7000b725c0` | C |
| `0x7000473600` | `CoOpLobby`: follows `+0x30` to `+0xc00` object | C |
| `0x7000473690` | `CoOpLobby`: 170-op loop over `+0x3c` entries | C |
| `0x700047398c` | checks state at `+0x34` not 0 or 2, calls `f_7000475d70` | I |
| `0x7000473994` | resets the chat highlight: branches on the mode at `+0x34` and calls the activate, show-messages, r... | C |
| `0x7000473b3c` | constructor: vtable at +0, zero fields, memset `0xf5d` | I |
| `0x7000473b8c` | destructor: restores vtable, frees `+0x28`, releases members | I |
| `0x7000473c2c` | jump-table dispatcher: switches on `x0 - 0x12e` using the byte table at `+0x4a8` and calls `f_700089d4`... | C |
| `0x7000473cb0` | vtable `0x700217dc30` slot 1 of 34: tail-calls the destructor `f_7000473b8c` | I |
| `0x7000473cb4` | clears the `OnlineChatView` pointer and posts message `0x12` via `f_7000aa617c`; 18 callers | C |
| `0x7000473d40` | constructor storing `x1` at `+0x20` and state at `+0x30` | I |
| `0x7000473de0` | tail-calls memset to zero `0xf5d` bytes at `x0+0x50` | I |
| `0x7000473df0` | vtable slot 11: calls the 810-line text writer `f_7000473e14` and returns | I |
| `0x7000473e14` | vtable slot 12: zeroes the text block with `f_7000df0e34` and then writes the `^b0^` and `^b16^` li... | C |
| `0x700047499c` | builds a basic_string from a C string | C |
| `0x7000474a44` | shared helper with 91 callers: if the flag at `x0+0x0` is set and `+0x10` non-null, passes that point... | I |
| `0x7000474a84` | `CoOpLobby`: `+0x30` to `+0xc00` then `f_7000b728b0` | C |
| `0x7000474b14` | `CoOpLobby`: returns int at `+0x8` of `+0xc00` object | C |
| `0x7000474b90` | `CoOpLobby` lookup, reads int at `+0x8` | C |
| `0x7000474c14` | indexes `0x90`-byte records at `+0x50`, tail-sets `f_70004b9754` | I |
| `0x7000474d00` | returns int at `+0x4` of `+0xc00` object | I |
| `0x7000474d58` | `CoOpLobby` set or clear then tail-calls `f_70004b9754` | C |
| `0x7000474e08` | compares `+0xc00` field with argument, returns bool | I |
| `0x7000474f4c` | returns `CoOpLobby` record pointer plus `0xb0` | C |
| `0x7000475020` | reads `+0xc00` object pointer and returns a field | I |
| `0x70004750c0` | tail-calls `f_7000a57d6c` on `+0xc00` object | I |
| `0x7000475130` | returns int at `+0x2c` of `CoOpLobby` `+0xc00` object | C |
| `0x70004751b4` | three service guards then 1040-op body | I |
| `0x70004751e4` | vtable slot 4: returns 1 when the mode field at `+0x34` equals 2, else 0 | I |
| `0x70004751f4` | activates the chat window for a message id: masks `x1` to 7 bits, indexes the `+0x7d8` table and send... | C |
| `0x70004753f0` | scrolls the chat table one step: drives `SetFocus_VCT` and `Scroll Chat Table Up`/Down and re-sen... | C |
| `0x70004757a4` | rebuilds the `VoiceChatTable` rows and resets their focus (`SetFocus_VCT`) after checking the +0x... | C |
| `0x7000475bc0` | resets focus in the chat view at `+0x20`: the mode at `+0x34` picks `f_7000898620` or `f_700089e8c4` and... | C |
| `0x7000475d70` | shows one, two or three chat messages and pushes them into the `TextBox`: Messages builder `f_700047`... | C |
| `0x7000476168` | deactivates the chat window when the mode at `+0x34` is not 1, sending the `+0x1d0` message (`0xff`) | C |
| `0x700047627c` | forwards to `f_700047826c` when `+0x28` non-null | I |
| `0x700047629c` | `CoOpLobby` routine passing `x1`,`x2`,`x3` to `f_7000b73c70` | C |
| `0x70004762fc` | assembles the `GAME COMPLAINT` and `FE COMPLAINT` payload with `player_id`, `uuid` and... | C |
| `0x70004766f8` | writes one complaint string field: measures it with strlen, copies it with memmove into the buffe... | I |
| `0x70004768dc` | runs a service and logs Could not run service on failure | C |
| `0x7000476a40` | checks `ArenaCoOpPitcherSelect`, then strcmps the name at `+0x90` and returns the id at `+0xc0` | C |
| `0x7000476b50` | builds the `TextBox: Messages` string with sprintf from the ^j2^ and ^j0^ colour templates and co... | C |
| `0x7000477080` | empty function, 5 lines: vtable `0x700217dc30` slot 2 is a bare return | I |
| `0x7000477084` | empty function, 5 lines: vtable `0x700217dc30` slot 3 returns immediately | I |
| `0x7000477088` | vtable slot 5: constant stub returning 0, 7 lines | I |
| `0x7000477090` | empty function, 5 lines: vtable `0x700217dc30` slot 6 does nothing | I |
| `0x7000477094` | empty function, 5 lines: vtable `0x700217dc30` slot 7 does nothing | I |
| `0x7000477098` | vtable slot 8: constant stub returning 1 | I |
| `0x70004770a0` | empty function, 5 lines: vtable `0x700217dc30` slot 9 is a bare return | I |
| `0x70004770a4` | vtable slot 10: constant stub returning 0 | I |
| `0x70004770ac` | vtable slot 13: returns the address of element `x1` in the array at `+0x458` (stride `0x18`) | I |
| `0x70004770c0` | vtable slot 14: builds the `0x28`-byte element `x1` of the array at `+0x458` using `f_70008b84b0` and f_7... | I |
| `0x7000477160` | vtable slot 15: dispatches through object `x2`'s first virtual method, then tail-calls `f_70008b8530` | I |
| `0x7000477198` | vtable slot 16: returns the address of element `x1` in the array at `+0x468` (stride `0x18`) | I |
| `0x70004771ac` | vtable slot 17: same `0x28`-byte element builder as slot 14 but for the array at `+0x468` | I |
| `0x700047724c` | vtable slot 18: dispatches object `x2`'s first virtual method, then tail-calls `f_70008b8530` | I |
| `0x7000477284` | vtable slot 19: tail-calls `f_70008a8954` with no other work | I |
| `0x7000477288` | vtable slot 20: constant stub returning 0 | I |
| `0x7000477290` | empty function, 5 lines: vtable `0x700217dc30` slot 21 returns immediately | I |
| `0x7000477294` | vtable slot 22: bare tail-call to `f_70008a8954` | I |
| `0x7000477298` | vtable slot 23: constant stub returning 0 | I |
| `0x70004772a0` | empty function, 5 lines: vtable `0x700217dc30` slot 24 does nothing | I |
| `0x70004772a4` | vtable slot 25: bare tail-call to `f_70008a8954` | I |
| `0x70004772a8` | vtable slot 26: constant stub returning 0 | I |
| `0x70004772b0` | empty function, 5 lines: vtable `0x700217dc30` slot 27 is a bare return | I |
| `0x70004772b4` | vtable slot 28: bare tail-call to `f_70008a8954` | I |
| `0x70004772b8` | vtable slot 29: constant stub returning 0 | I |
| `0x70004772c0` | empty function, 5 lines: vtable `0x700217dc30` slot 30 returns immediately | I |
| `0x70004772c4` | vtable slot 31: tests element `x1` (16 bytes) of the array at `+0x600` for zero and returns 1 when it... | I |
| `0x70004772f0` | vtable slot 32: allocates a `0x20`-byte entry (`f_70008b84b0`) for element `x1` of the array at `+0x470`,... | I |
| `0x7000477340` | vtable slot 33: dispatches object `x2`'s first virtual method, then tail-calls `f_70008b8530` | I |
| `0x7000477378` | wrapper storing `x0` and calling `f_7001541118` | I |
| `0x700047739c` | vtable `0x700217dd70` slot 1: calls `f_700088feb8` on the object then tail-calls `f_70008b8530` | I |
| `0x70004773c0` | adjustor thunk: loads the sub-object at `+0x10` (delta at `+0x20`) and tail-dispatches its fourth vir... | I |
| `0x70004773dc` | empty function, 5 lines: vtable `0x700217dd98` slot 0 is a bare return | I |
| `0x70004773e0` | vtable `0x700217dd98` slot 1: tail-calls `f_70008b8530` | I |
| `0x70004773e4` | adjustor thunk on the sub-object at `+0x8` (delta at `+0x18`), tail-dispatching its first virtual met... | I |
| `0x7000477400` | comparator: compares the `+0x8` pointers and the 16-byte `+0x10` members of two objects and returns 1... | I |
| `0x7000477440` | empty function, 5 lines: vtable `0x700217dde8` slot 0 returns immediately | I |
| `0x7000477444` | stores pointer to `+0xdb8+0x10`, checks refcount byte | I |
| `0x7000477494` | stores pointer to `+0x440+0x10` and frees member | I |
| `0x70004774f0` | vtable slot 3: allocates a `0x20`-byte copy (`f_7001541064`) carrying the `+0xdd8+0x10` table and copie... | I |
| `0x7000477534` | vtable slot 1: saves `x0` on the stack and calls `f_7001541118` | I |
| `0x7000477558` | adjustor thunk on the sub-object at `+0x8` (delta at `+0x18`), tail-dispatching its fourth virtual me... | I |
| `0x7000477574` | comparator: checks the `+0x8` pointers and the 16-byte `+0x10` members of two objects for equality | I |
| `0x70004775c0` | chat-view constructor: zeroes `+0x208`, memsets, calls `f_7000477960` | I |
| `0x7000477864` | sets `OnlineChatView` flag byte at `+0x4c8` | C |
| `0x7000477960` | allocates `0x400`-byte buffer and tokenizes with strtok | I |
| `0x7000477d0c` | frees pointer at +0, releases pointer at `+0x8` | I |
| `0x7000477d74` | constructor stub: stores the table at `+0xf38` + `0x10` into the object's first field | I |
| `0x7000477d90` | parses strings with strcpy/strcmp into table indexed at `+0x98` | I |
| `0x70004780c0` | clears `OnlineChatView` flag and dispatches on communication_type | C |
| `0x700047826c` | strncpy copy into the chat-view message buffer | I |
| `0x7000478390` | chat roster walk: `f_70009b81d0` iteration with 914 ops | I |
| `0x70004785c0` | serialises a `CoOpCommunication` message: writes `communication_type` plus the `quick_chat_pie`/p... | C |
| `0x7000479450` | iterates entries then tail-dispatches through vtable slot | I |
| `0x700047963c` | thunk: installs the `+0xeb0+0x10` table in the object, then tail-dispatches the `+0x8` member's first... | I |
| `0x7000479664` | bounds-checked element of `0x220`-byte array, returns `+0x98` | I |
| `0x7000479690` | compares field `+0x98` of `0x220`-stride record with bound | I |
| `0x7000479720` | tests `0x220`-stride record field `+0x98` against a limit | I |
| `0x70004797a8` | returns 1: 7-line constant stub used by the ^b16^ text writer | I |
| `0x70004797b0` | reads pointer `+0xa8` of record, adds `0xc29` | I |
| `0x7000479808` | reads pointer `+0xa8` with `0x18` stride offset | I |
| `0x7000479860` | copies records counted by 16-bit field at `+0x1c` | I |
| `0x70004798ec` | clears counter `+0x1c` and memsets `0x480` at `+0x20` | I |
| `0x7000479900` | keyboard chat submit: checks the `+0x18` state, builds the text via `f_7000478390` and `f_70010a5544`,... | C |
| `0x7000479dc0` | chat update: strncpy then `f_7000479450` | I |
| `0x7000479f34` | resets `+0x1c` counter and `+0x4c8` flag, calls `f_7000479f60` | I |
| `0x7000479f60` | parses a chat command line with strtoull into the buffer at `+0x4d0`, clears `+0x4e8` and empties the... | I |
| `0x700047a4b4` | computes atan2f from `+0x680` and `+0x7d8`, updates Keyboard | I |
| `0x700047a670` | copies widget data to `+0x78`/`+0x98` then `f_7000df0950` | I |
| `0x700047a7c4` | thunk: installs the `+0xef0+0x10` table, then tail-dispatches the `+0x8` member's first virtual method | I |
| `0x700047a7ec` | deleting destructor: installs the `+0x358+0x10` table, releases the `+0x8` member and tail-calls oper... | I |
| `0x700047a830` | deleting destructor, twin of `0x700047a7ec`: same `+0x358+0x10` table and `+0x8` member release, then o... | I |
| `0x700047a874` | deleting destructor using the `+0x378+0x10` table: releases the `+0x8` member then tail-calls operato... | I |
| `0x700047a8b8` | deleting destructor, twin of `0x700047a874`: `+0x378+0x10` table, `+0x8` member release, then operator... | I |
| `0x700047a8fc` | clears the `std::vector` at `x0+0x4c0` via `f_700000e650` and frees its buffer with `f_700047a910` | C |
| `0x700047a910` | vtable `0x700217df20` slot 1: tail-calls operator delete, freeing a vector buffer | I |
| `0x700047a914` | adjustor thunk on the sub-object at `+0x10` (delta at `+0x20`), tail-dispatching its second virtual m... | I |
| `0x700047a930` | unreachable trap stub, 1 `rt_udf` site, 5 lines | I |
| `0x700047a934` | vtable `0x700217df70` slot 1: saves `x0` and calls `f_7001541118` | I |
| `0x700047a958` | adjustor thunk on the `+0x8` sub-object (delta `+0x18`), masking `x1` to one bit before tail-dispatch | I |
| `0x700047a978` | vtable slot 3: allocates a `0x20`-byte copy via `f_7001541064` with the `+0xf60+0x10` table, copying th... | I |
| `0x700047a9bc` | comparator: compares the `+0x8` pointers and the 16-byte `+0x10` members of two objects | I |
| `0x700047a9fc` | vtable `0x700217dfa8` slot 1: saves `x0` on the stack and calls `f_7001541118` | I |
| `0x700047aa20` | vtable slot 2: allocates a `0x20`-byte copy (`f_7001541064`) with the `+0xf98+0x10` table and copies th... | I |
| `0x700047aa64` | adjustor thunk on the `+0x8` sub-object (delta `+0x18`), masking `x3` and `x4` to one bit before tail-dis... | I |
| `0x700047aa88` | comparator: compares the `+0x8` pointers and the 16-byte `+0x10` members of two objects for equality | I |
| `0x700047aad0` | thunk with no callers: tail-calls `f_700047aae0`, the vs-player stat table writer | I |
| `0x700047aae0` | vtable slot 96: writes the vs-player stat table layout (`VS_TEAM_STAT_HEADER`, `VS_PLAYER`,... | C |
| `0x700047aba8` | initialises -1 at `+0xe70`, 2 at `+0xe78`, memsets | I |
| `0x700047abc4` | allocates and initialises object, stores at `+0x700` | I |
| `0x700047ac0c` | returns object at `+0x700` through out-param, bool result | I |
| `0x700047ac2c` | menu text builder: strncpy plus `f_7000df0e34`/`f_7000df0aa0` draws | I |
| `0x700047af10` | resets the `+0xe70` counter and rebuilds the stat block with the "`%d-%d`" pair formatter (`f_700181`... | C |
| `0x700047b79c` | clamps index against `+0xe70` (max `0x13`), tail-calls `f_70004b98dc` | I |
| `0x700047b7c4` | clamps the low byte of `x0` to at most `0x13` and tail-calls `f_70004b98dc`; 30 callers | I |
| `0x700047b7d8` | clears qwords at `+0x168` and `+0x16e`, tail-calls `f_7000df0950` | I |
| `0x700047b81c` | builds the "`%s %s`" name line: zeroes the buffer using the size at `+0x8`, then fills it via f_700... | C |
| `0x700047b940` | thunk with no callers: tail-calls `f_700047b950`, the pitch-type label writer | I |
| `0x700047b950` | vtable slot 97: writes the pitch-type and ordinal labels (`FIRST` to `FIFTH`, `NAME`) into the re... | C |
| `0x700047baa0` | draws a table row via `f_7000df0e34` then `f_700047b7d8` | I |
| `0x700047be34` | clears three 16-bit fields `+0x736`/`+0x756`/`+0x776`, tail `f_7000df0950` | I |
| `0x700047be60` | thunk with no callers: tail-calls `f_700047be70`, the fielding-ability table writer | I |
| `0x700047be70` | vtable slot 98: writes the attribute table (`RANK`, `CONTACT`, `POWER`, `SPEED`, `POTENTIAL`,... | C |
| `0x700047c6e4` | large row builder indexing `0x21a`-byte records | I |
| `0x700047d470` | tail-calls `f_7001843da0` on `[x0]` or a default | I |
| `0x700047d490` | resolves `[x0]` or default, calls `f_70007a0718`, returns 1 | I |
| `0x700047d518` | queries id `0x13`, true when result is 3 or 4 | I |
| `0x700047d55c` | sets two flags via `f_70004b9938` using count at `+0x8` | I |
| `0x700047d5a4` | 7-line wrapper with 33 callers: masks `x1` to one bit and tail-calls `f_70004b9938` | I |
| `0x700047d5ac` | reads counter at `+0xfc8` then 1596-op UI path | I |
| `0x700047d600` | thunk with no callers: tail-calls `f_700047d610`, the secondary-position table writer | I |
| `0x700047d610` | vtable slot 99: writes the secondary-position and bench table (`SEC_POS_STR`, `BENCH_POS_STR`,... | C |
| `0x700047df34` | writes the player bio block (weight with "`%d lbs`") into the target after zeroing it with f_7000... | C |
| `0x700047ef9c` | forwards dereferenced argument to `f_7000480160` | I |
| `0x700047efcc` | resolves player record then tail-calls `f_70004b9aac`(1) | I |
| `0x700047f10c` | printf-style formatter calling vsnprintf then NUL-terminating | C |
| `0x700047f190` | builds text: `f_70016aa518` then string copy at `+0xe8` | I |
| `0x700047f3e0` | checks `f_70007a0458` then resolves player, calls `f_70006abc34` | I |
| `0x700047f4ac` | 19-line helper: passes the argument at `x1+0x51a` to `f_7000416b40` and returns the object unchanged | I |
| `0x700047f4e4` | converts `x0` into feet and inches (magic multiply by `0xaaab`) and formats the string at `x1+0x21a` th... | C |
| `0x700047f540` | appends text with strcat, tail-calls `f_70004b9aac`(0xb,2) | I |
| `0x700047f664` | 68-caller dispatch: validates `x1` <= 9 and `x0` <= 5 against the byte table at `+0x668` and defaults t... | I |
| `0x700047f780` | appends trend text: strcat then `f_7000481e9c` | I |
| `0x700047f8d0` | builds a stat string with strcat then `f_70004b9aac` | I |
| `0x700047fc40` | concatenates award text into a buffer with strcat | I |
| `0x700047ffe0` | strips last character of a string when non-empty | I |

</details>
<details>
<summary><code>0x7000480000</code> to <code>0x70004bffff</code> · 619 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x700048003c` | binary-search compare over container at `+0x998` | I |
| `0x70004800f4` | tail-calls `f_7000481e9c` with object at `+0x60` | I |
| `0x7000480138` | 15-line thunk: repacks the arguments around the `+0x50` and `+0x60` members and tail-calls `f_7000481e9c` | I |
| `0x7000480160` | large text composer ending in tail `f_7000416b40` | I |
| `0x70004807d8` | formats a signed number with snprintf | C |
| `0x7000480860` | builds contract text with $%.1fM via `f_70004babc8` | C |
| `0x7000480980` | formats a "`%s %s`" line from the structure at `x1` (bails out when its first field is null) via f_... | C |
| `0x7000480d58` | argument shim forwarding to `f_70004817f0` with `+0x50` | I |
| `0x7000480db0` | formats `%s`%d%d player key after name resolution | C |
| `0x7000480e00` | builds and registers the "`%s%d%d`" asset key with snprintf, then binds it through `f_70018a38a0` a... | C |
| `0x70004811d4` | 12-line wrapper: passes `x0` = 0 and `x2` = `x1` straight to the `"%s%d%d"` key builder `f_7000480e00` | I |
| `0x70004811f0` | formats a "`%s. %s`" sentence into the caller's buffer: zeroes it, snprintfs and strncpys the pieces | C |
| `0x70004817f0` | second "`%s. %s`" formatter: appends through `f_70008aa900` and `f_70008acc70` and copies with strncpy | C |
| `0x7000481e9c` | text draw helper: `f_7000482018` then `f_70004817f0` | I |
| `0x7000482018` | looks up widget via `f_700088a16c` then draws | I |
| `0x7000482114` | reads byte `+0x19c` and int `+0x624`, writes out | I |
| `0x7000482194` | large text builder ending in tail `f_70004b9a48` | I |
| `0x700048253c` | decodes 6-bit code at `+0x26` into a label | I |
| `0x7000482720` | calls `f_700048253c`, fills `0x280`/`0x18` descriptor | I |
| `0x70004827d0` | copies scorebar fields `+0xd78`..`+0xd98` into draw buffer | I |
| `0x7000482830` | parses the player appearance block (`cap_style`, `pants_type`, `batting_gloves`, `turtle_neck`,... | C |
| `0x7000485cc0` | parses the facial and body appearance block (`eye_color`, `brow_style`, `feature_neck_size`,... | C |
| `0x7000489090` | thunk with no callers: tail-calls `f_70004890a0`, the RTTS count-stats table writer | I |
| `0x70004890a0` | vtable slot 100: writes the RTTS stat-page layout (`RTTS_DATA`, `RTTS_VS_STATS`, `HALL_OF_FAME`,... | C |
| `0x700048a4cc` | stores base`+0x1b0+0x10` pointer into object | I |
| `0x700048a4fc` | vtable `0x70021f3a60` slot 0: 4-byte tail stub into `f_7000def980`, shared by five callers | I |
| `0x700048a500` | main stat-line text emitter (28 indirect calls): lays out the text applying the "`^c%d^^b44^^c0^`... | C |
| `0x700048c3e4` | submits `0x70`-byte record then clears three slots | I |
| `0x700048c420` | vtable `0x700217e1d0` slot 3: 9-line constant stub returning 0 | I |
| `0x700048c430` | thunk with no callers: tail-calls `f_700048c440`, the pitching split table writer | I |
| `0x700048c440` | vtable slot 101: writes the pitching split table (`PITCHING_AT_BATS_RHB`/LHB/RSP,... | C |
| `0x700048e1c0` | screen draw: 921 ops building rows via `f_700048ee00` | I |
| `0x700048ee00` | formats a stat row with %1.2f | C |
| `0x700048ef70` | row formatter reading count at `+0x954`, two floats | I |
| `0x700048f1b0` | looks up byte at `+0x950` plus index*8 | I |
| `0x700048f210` | formats two stat floats with %1.2f | C |
| `0x700048f2ac` | formats tied-rank stat line with %1.2f | C |
| `0x700048f340` | formats one float with %1.2f via `f_700048fb60` | C |
| `0x700048f3c4` | formats one float with %1.2f, second variant | C |
| `0x700048f440` | formats games-started stat line with %1.2f | C |
| `0x700048f53c` | formats float at [obj`+0x68`] with %1.2f | C |
| `0x700048f5a0` | formats a float with %1.2f, second accessor pair | C |
| `0x700048f600` | thunk with no callers: tail-calls `f_700048f610`, the rate-stat table writer | I |
| `0x700048f610` | vtable slot 102: writes the rate-stat columns (`HR_PER_9`, `H_PER_9`, `BB_PER_9`, `BB_PERC`,... | C |
| `0x700048f6f0` | setter: stores `x1` into the first field of the object at `x0`; called from the ^c%d^ text emitter | I |
| `0x700048f6f8` | draws stat comparison row calling six f_70006b8xxx accessors | I |
| `0x700048f820` | formats a "`%d%s`" value with the suffix table at `+0xa32`/`+0x719` for a 4 to `0x14` index, through sn... | C |
| `0x700048f910` | string length plus loop writing 16-bit units | I |
| `0x700048fa10` | formats a three-decimal average, returning the literal "`1.000`" when the value is at least 1.0 | C |
| `0x700048fb60` | 18-caller converter: picks one of four cases from `x1` and copies the resulting stat string with st... | C |
| `0x700048fdd8` | name formatter: memset, strncpy from record `+0x8` length | I |
| `0x700048fe74` | name formatter variant using `f_70004b88d4` | I |
| `0x700048ff10` | builds the half-inning label: chooses "Top" or "`Bottom`" from `x1`'s low bit and formats "`%s%dth`... | C |
| `0x700048ffec` | picks the ordinal suffix (base at `+0xbad`) for `x0` equal to 1, 3 or 2 and tail-calls snprintf with... | C |
| `0x7000490070` | 39 callers: appends the "`,00%d`" or "`,0%d`" numeric token to a name with strcat | C |
| `0x7000490240` | checks `+0x878` slot, then key`-0xd06` lookup and allocation | I |
| `0x70004902c4` | looks up record `0xd06` through `+0x6c0`, stores a flag byte | I |
| `0x7000490308` | frees the pointer at `+0x878` and clears it | C |
| `0x7000490338` | copies pointer at `+0x878` to out, returns set flag | I |
| `0x7000490358` | formats a float with %1.2f and strncpy's it out | C |
| `0x70004904ec` | formats a small index via `f_70004b8b6c` then NUL-terminates | I |
| `0x7000490540` | toggles byte at `+0x880` then tail-calls `f_7000490570` | I |
| `0x7000490560` | thunk with no callers: tail-calls `f_7000490570`, the batting count-stat writer | I |
| `0x7000490570` | vtable slot 103: writes the batting count-stat columns (`COUNT_STAT`, `BATTER_HITS`,... | C |
| `0x7000490710` | UI panel builder placing text at `+0x38` and `+0x56` | I |
| `0x7000490ac0` | thunk with no callers: tail-calls `f_7000490ad0`, the position-role row writer | I |
| `0x7000490ad0` | vtable slot 104: writes the position row (`POSITION_STR`, `POS_LONG_ROLE`, `TEAM`) into the recor... | C |
| `0x7000490b38` | UI panel builder filling fields to `+0x268`, tail `f_7000df0950` | I |
| `0x7000490cd0` | thunk: 16-byte body that only tail-calls `f_7000490ce0`, the slot-105 `CHAMP_SERIES_VIC` layout builder | I |
| `0x7000490ce0` | vtable slot 105: writes `CHAMP_SERIES_VIC` rows and float-pair constants into the object at `x1+0xf0`... | C |
| `0x70004910ac` | UI panel builder calling `f_700070cf04` and `f_700070e4a0` | I |
| `0x70004915a4` | copies a 16-bit-indexed entry with memcpy after memset | I |
| `0x7000491618` | emits a `%s`. `%s` label then tail-calls `f_7000df0950` | C |
| `0x7000491688` | clears `x2`&`0xffff` bytes with memset, calls `f_7000c9d478` when the length exceeds 5, then tail-calls... | C |
| `0x7000491700` | thunk: only tail-calls `f_7000491710`, the slot-106 `SHOW_RUMOR_DEBUG_INFO` layout builder | I |
| `0x7000491710` | vtable slot 106: writes the `PLAYER`/`FA_TARGET`/`IS_MULTI_YR` rows into the object at `x1+0xf00`,... | C |
| `0x70004918d0` | large UI panel builder clearing `+0x2c8` and `+0x2e8` | I |
| `0x7000491e20` | thunk: one tail call into `f_7000491e30`, the slot-107 `CONTRACT_OFFER_SALARY` layout builder | I |
| `0x7000491e30` | vtable slot 107: writes the contract-negotiation rows (`ASKING_SALARY`, `ASKING_TERM`,... | C |
| `0x70004920ec` | UI panel builder with $%.1fM salary text and `0x100` buffer | C |
| `0x70004928b0` | walks entries via `f_70006b9da4`, returns 0 when empty | I |
| `0x70004929ac` | returns 0 unless index is below 0xa, then looks up | I |
| `0x7000492a3c` | walks a table through `f_70006777b4`, `NULL`-guarded | I |
| `0x7000492b70` | enumerates entries via `f_70006b9da4` with bounds checks | I |
| `0x7000492c3c` | collects rows through `f_70006777b4` then tail `f_7000df0950` | I |
| `0x7000492d90` | thunk: only tail-calls `f_7000492da0`, the slot-108 `GIP_NOTABLE` entry builder | I |
| `0x7000492da0` | vtable slot 108: registers the single `GIP_NOTABLE` entry with a flag at `+0x16` and `0x20`-byte size... | C |
| `0x7000492dd8` | UI panel builder using `f_7000685a78` with `0x100` buffer | I |
| `0x700049303c` | builds an ER/RBI stat line, ends with tail `f_7000df0950` | C |
| `0x7000493230` | thunk: single tail call into `f_7000493240`, the slot-109 `EQUIPMENT_ATTRIBUTE_VALUE` layout builder | I |
| `0x7000493240` | vtable slot 109: writes the equipment rows (`RARITY`, `IS_NEW`, `EQUIPMENT_TEXTURE`,... | C |
| `0x7000493358` | UI panel builder with `f_7000d210fc` image, clears `+0x248` | I |
| `0x7000493680` | thunk: only tail-calls `f_7000493690`, the slot-110 playoff-bracket builder | I |
| `0x7000493690` | vtable slot 110: writes the bracket rows (`TEAM_1_WINS`, `TEAM_2_WINS`, `WINNER`, `AL_WC_1`) at x... | C |
| `0x70004938cc` | UI panel builder writing widgets at `+0x58` and `+0x76` | I |
| `0x7000493cd0` | range check on a byte argument: if (`x0` & `0xff`) <= `0x16` it tail-calls `f_70004b99ec`, otherwise retu... | I |
| `0x7000493cf0` | thunk: one tail call to `f_7000493d00`, the slot-111 `LEAGUE_FROM_TEAM_STR` layout builder | I |
| `0x7000493d00` | vtable slot 111: writes the league rows (`LEAGUE_FROM_TEAM_STR`, `IS_LEAGUE_VALID`,... | C |
| `0x7000493d80` | UI panel builder with strncpy label writing `+0x78` and `+0x98` | I |
| `0x7000493f60` | thunk: only tail-calls `f_7000493f70`, the slot-112 name-row builder | I |
| `0x7000493f70` | vtable slot 112: writes the name rows (`FIRST_NAME`, `LAST_NAME`, `FULL_NAME`, `NICKNAME`,... | C |
| `0x7000494008` | UI panel builder pointing `+0xb8` and `+0xd8` at static text | I |
| `0x70004940a0` | thunk: single tail call into `f_70004940b0`, the slot-113 perk-summary builder | I |
| `0x70004940b0` | vtable slot 113: writes the perk-summary rows (`NUM_PERK_CATEGORIES`, `HAS_PERKS`,... | C |
| `0x7000494190` | UI panel builder calling `f_7000411c50` helpers, clears `+0x5e8` | I |
| `0x70004944a0` | thunk: only tail-calls `f_70004944b0`, the slot-114 `NUM_UNLOCKED_INGAME_PERKS` table builder | I |
| `0x70004944b0` | vtable slot 114: builds a `0x620`-byte perk table (`NAME`, `DESC`, `TEXTURE`, `CATEGORY`) at `x1+0x8`... | C |
| `0x7000494a8c` | very large UI panel builder using `f_7000417204`, 1911 ops omitted | I |
| `0x70004959f0` | thunk: single tail call into `f_7000495a00`, the slot-115 training/sim-rank builder | I |
| `0x7000495a00` | vtable slot 115: builds a `0x680`-byte training/sim-rank table (`AUTO_TRAIN_ENABLED`,... | C |
| `0x700049603c` | 504-line text builder: sets up `f_7000df0e34`, formats numbers through `f_700048fb60` (a `"%1.2f"`) and... | C |
| `0x70004966f0` | thunk: only tail-calls `f_7000496700`, the slot-116 `ACTIVE_PLAYER_PREFERRED_POS` builder | I |
| `0x7000496700` | vtable slot 116: writes the player-status rows (`LAST_POSITION`, `SUGGESTED_POSITION`,... | C |
| `0x7000496b1c` | UI panel builder with `f_7000439130` and `f_700040f0e8` | I |
| `0x7000497130` | builds a "`%s/%s`" path pair from the object at `x22+0xda0`, with a counter of 5 and calls to f_700... | C |
| `0x7000497450` | queries record `0xd06` at `+0x760`, then `f_7001843da0` | I |
| `0x700049758c` | reads record `0xd06` or `+0x6c0` and stores 32 bits | I |
| `0x7000497690` | gets record `0xd06` at `+0x760` and forwards to `f_70006abc34` | I |
| `0x7000497820` | sets attribute on record `0xd06`, logs an error otherwise | C |
| `0x70004978b4` | sets (`x0`, `x1`, `x2`) = (0, 1, 1) and tail-calls `f_700049758c`; three callers | I |
| `0x70004978d0` | thunk: single tail call into `f_70004978e0`, the slot-117 `CURRENT_LEAGUE_TYPE_STR` builder | I |
| `0x70004978e0` | vtable slot 117: writes the league-type rows (`CURRENT_LEAGUE_TYPE`, `CURRENT_LEAGUE_TYPE_STR`,... | C |
| `0x70004979a8` | UI panel builder calling `f_7000497c10` and `f_700045a884` | I |
| `0x7000497c10` | resolves record `0xd06` at `+0x6c0` then `f_700185c230` | I |
| `0x7000497ce0` | copies a bounded string with strncpy after memset, sets `+0x98` | C |
| `0x7000497ec0` | thunk: only tail-calls `f_7000497ed0`, the slot-118 `SHOW_POINTS_EARNED_IG` builder | I |
| `0x7000497ed0` | vtable slot 118: writes the points rows (`SHOW_POINTS`, `SHOW_TOKEN_COST`, `SHOW_TOKENS`,... | C |
| `0x7000497f98` | thin wrapper around `f_7000497fbc` | I |
| `0x7000497fbc` | UI panel builder emitting a ,00%d label via `f_7000490070` | C |
| `0x7000498120` | outer link of a two-step thunk chain (`f_7000498130` then `f_7000498140`) ending at the `PERK_CATEGORY`... | I |
| `0x7000498130` | middle thunk: only tail-calls `f_7000498140`, whose target `f_7000498150` is vtable slot 119 (`PERK_CA`... | I |
| `0x7000498140` | innermost thunk: tail-calls `f_7000498150`, the slot-119 `PERK_CATEGORY` layout builder | I |
| `0x7000498150` | vtable slot 119: writes the perk rows (`TYPE`, `VALUE`, `VALUE_FMT`, `PERK_ID`, `PERK_CATEGORY`,... | C |
| `0x7000498308` | formats a "`+%d%%`" or "`+%d %s`" bonus suffix through `f_7000df0e34`/`f_7000df0aa0` and calls f_7000... | C |
| `0x70004984e0` | UI panel builder using `f_7000427334` and `f_7000426da8` | I |
| `0x7000498678` | UI panel builder calling `f_70004984e0`, clears `+0x388` | I |
| `0x70004987e0` | thunk: only tail-calls `f_70004987f0`, the slot-120 college-row builder | I |
| `0x70004987f0` | vtable slot 120: writes the college rows (`COLLEGE_STR_ABBR`/`SHORT`/LONG, `IS_COLLEGE_VALID`,... | C |
| `0x7000498b6c` | UI panel builder with a `0x117` stack buffer and loop | I |
| `0x7000499088` | validates a 16-bit id via `f_70003fddc4` then emits a row | I |
| `0x7000499110` | formats a "`%d - %d`" range: memsets a local buffer, then calls `f_7000408718`/`f_7000405e4c` and fin... | C |
| `0x7000499220` | thunk: single tail call into `f_7000499230`, the slot-121 high-school builder | I |
| `0x7000499230` | vtable slot 121: writes the high-school rows (`IS_HIGHSCHOOL_VALID`, `HIGHSCHOOL_STR_SHORT`/LONG,... | C |
| `0x7000499364` | UI panel builder using `f_70004b95e0`, writes `+0x76` and `+0x58` | I |
| `0x7000499600` | thunk: only tail-calls `f_7000499610`, the slot-122 `EQUIP_TYPE_TEXT` builder | I |
| `0x7000499610` | vtable slot 122: writes the type-text rows (`EQUIP_TYPE_TEXT`, `PERK_TYPE_TEXT`, `NIL_EQUIP_TYPE`... | C |
| `0x7000499690` | UI panel builder then tail `f_70004b9c74` with index+4 | I |
| `0x7000499860` | maps a byte `x0` <= 7 to index `x0`+4 and tail-calls `f_70004b9c74`; anything larger returns `x0+0xc29` | I |
| `0x7000499880` | maps a 0/1 byte to an element id, tail `f_70004b9c74` | I |
| `0x70004998b0` | thunk: single tail call into `f_70004998c0`, the slot-123 goal-progress builder | I |
| `0x70004998c0` | vtable slot 123: writes the goal/progress rows (`CUR_VAL`, `TARGET_VAL`, `CUR_VAL_STR`,... | C |
| `0x7000499bbc` | UI list builder with strncpy rows calling `f_700049a434` | I |
| `0x700049a434` | tests byte at `+0x2` then tail `f_7000420c0c` | I |
| `0x700049a484` | returns `LD32[x0+0x20]` when byte at `+0x2` is set | I |
| `0x700049a4a0` | formats a stat with %1.2f into a zeroed buffer | C |
| `0x700049a5e0` | formats `LD64[x1+0x0]` with %1.2f into a buffer | C |
| `0x700049a708` | zeroes buffer then formats the last element via `f_700049ac08` | I |
| `0x700049a848` | reads count `+0x1e` and 16-bit id, calls `f_70004212ac` | I |
| `0x700049a89c` | same `+0x1e` and `+0x0` reads, variant of `f_70004212ac` | I |
| `0x700049a8f4` | compares byte `+0x1e` with 4 across `f_7001859` accessors | I |
| `0x700049a9d0` | zeroes storage then builds rows via `f_70006b8fa8` | I |
| `0x700049abd0` | returns `LD32[x0+0x70]` from a nested guarded object | I |
| `0x700049ac08` | zeroes buffer and formats a stat row via `f_700049a5e0` | I |
| `0x700049ae98` | zeroes a struct and strncpy's a label into it | C |
| `0x700049afb4` | zeroes 8 bytes at `x0` with two 32-bit stores (`ST32[x0+0x3]` and `ST32[x0+0x0]`); two callers | I |
| `0x700049afc0` | second 12-byte zeroing helper with the same two stores at `x0`; called from `f_7000bce8e0` and f_7000... | I |
| `0x700049afcc` | tests index>=3 then tail-calls `f_700049aff0` | I |
| `0x700049afe0` | thunk: only tail-calls `f_700049aff0`, the slot-124 `NUM_FRIENDS` builder | I |
| `0x700049aff0` | vtable slot 124: calls `f_700049afb4` on `x19+0x7`/`+0xe`/`+0x15` to clear slots, then writes the... | C |
| `0x700049b15c` | UI panel builder resolving via `f_700181a6bc` then `f_700042fd20` | I |
| `0x700049b334` | clears a buffer and strncpy's the element label | C |
| `0x700049b3d0` | returns 16-bit `+0x98` field mapped through `f_700042fba0` | I |
| `0x700049b450` | indexes the table at `+0x900` then calls `f_7000430a00` | I |
| `0x700049b71c` | bounds-checks index below 8 and reads a byte from `+0x900` | I |
| `0x700049b744` | reads byte at index*8+sub+1 with two bounds checks | I |
| `0x700049b778` | reads byte `+0x4` of the 2-D table entry | I |
| `0x700049b7b0` | table `+0x908` lookup then `f_700028e274` and `f_700028f77c` | I |
| `0x700049ba60` | reads table `+0x908` byte after check against 9 | I |
| `0x700049ba88` | reads `+0x1` byte of the table `+0x908` entry | I |
| `0x700049babc` | validates indices then emits a row at `+0xd8` and `+0xf6` | I |
| `0x700049baf0` | thunk: single tail call into `f_700049bb00`, the slot-125 occurrence-row builder | I |
| `0x700049bb00` | vtable slot 125: writes the occurrence rows (`ACTOR`, `DRAFT_TEAM`, `ORDINAL_STR`,... | C |
| `0x700049bd30` | upcases text with toupper then builds a panel row | C |
| `0x700049c270` | thunk: only tail-calls `f_700049c280`, the slot-126 `NUM_TEAMS` builder | I |
| `0x700049c280` | vtable slot 126: writes the `TEAM`/`NUM_TEAMS`/`DIV_INX` rows at `x1+0xe20` with index `0xed0`, then... | C |
| `0x700049c2e8` | UI panel builder using `f_70006650e4`, clears `+0x5a8` | I |
| `0x700049c4c8` | 6-line trampoline into `f_70004b9498` with no argument setup; 15 call sites | I |
| `0x700049c4d0` | thunk: single tail call into `f_700049c4e0`, the slot-127 scouting-attribute builder | I |
| `0x700049c4e0` | vtable slot 127: writes the scouting rows (`CERTAINTY`, `SCOUT_ATTR_MAX`/MIN, `FUTURE_ATTR_MAX`)... | C |
| `0x700049ca7c` | very large UI panel builder using `f_700076c680`, 1222 ops omitted | I |
| `0x700049dde0` | thunk: only tail-calls `f_700049ddf0`, the slot-128 debug-toggle builder | I |
| `0x700049ddf0` | vtable slot 128: writes the two debug toggles (`SHOW_FRAN_EXP_UI`, `SHOW_DEBUG_UI`) as `0x40` bytes... | C |
| `0x700049de40` | UI panel builder branching on a compare, sets `x2`=2 | I |
| `0x700049dee0` | thunk: single tail call into `f_700049def0`, the slot-129 draft-pick builder | I |
| `0x700049def0` | vtable slot 129: writes the draft rows (`CURRENT_PICK`, `CURRENT_PICK_TEAM`, `BONUS_TOTAL`,... | C |
| `0x700049e164` | 562-line clock-text builder: initialises `f_7000df0e34` then calls `f_7000666200`/`f_700071c850` to pro... | C |
| `0x700049e974` | clears a stack object and returns `0xffff` via `f_70017cd080` | I |
| `0x700049e9e0` | initialises the caller buffer then queries `f_70017cd080` | I |
| `0x700049ea60` | thunk: only tail-calls `f_700049ea70`, the slot-130 budget builder | I |
| `0x700049ea70` | vtable slot 130: writes the budget rows (`AVAIL_BUDGET`, `PROJ_CASH_FLOW`, `SALARY_STR`) at `x1`+0x... | C |
| `0x700049ead8` | huge UI builder with $%.1fM salary text, 1781 ops omitted | C |
| `0x700049eca0` | thunk: single tail call into `f_700049ecb0`, the slot-131 criteria-progress builder | I |
| `0x700049ecb0` | vtable slot 131: builds the goal-criteria table (`NAME`, `DESCRIPTION`, `LENGTH_REMAINING`,... | C |
| `0x700049f5f0` | large UI builder that logs "`pNetSoloGame is NULL in TOK_ASYNC_BREAKDOWN_SIZE`" when the net game... | C |
| `0x70004a08d0` | builds a basic_string from the `+0x318` pointer with memmove | C |
| `0x70004a0a20` | vtable slot 0: sets vptr from `+0xf10`, calls `f_70015410b4` | I |
| `0x70004a0b14` | reads byte at `+0x1169` of the `f_70008e0510` object | I |
| `0x70004a0c40` | builds the On Base status text via `f_7000a17e10` | C |
| `0x70004a0f60` | forwards the `+0xfd0` object to `f_7000a184f8`, `NULL`-guarded | I |
| `0x70004a1070` | forwards the `+0xfd0` object to `f_7000a18814`, `NULL`-guarded | I |
| `0x70004a1178` | moves a small basic_string then tail-calls `f_70004a1220` | C |
| `0x70004a1220` | clears a 16-bit out param and reads the `+0x958` field | I |
| `0x70004a1288` | measures string length then tail `f_70000e38a8` | C |
| `0x70004a12bc` | moves the `+0x6c8` basic_string member | C |
| `0x70004a1370` | sets the vptr word from `+0x318` and calls `f_70015410b4` | I |
| `0x70004a1440` | initialises two pointers from `+0x318` then `f_7001541118` | I |
| `0x70004a151c` | calls `f_7001541118` then tail-calls `f_70004a1550` | I |
| `0x70004a1540` | thunk: only tail-calls `f_70004a1550`, the slot-132 stadium-row builder | I |
| `0x70004a1550` | vtable slot 132: writes the stadium rows (`CAPACITY`, `CITY`, `ABBR`, `ELEVATION`, `NAME`,... | C |
| `0x70004a164c` | maps a field-surface code to text: compares `x20` with 2 and returns "`Grass`" or "`Turf`" via the... | C |
| `0x70004a17fc` | resets with `f_700076d18c` and zero argument then `f_700076d08c` | I |
| `0x70004a1820` | thunk: single tail call into `f_70004a1830`, the slot-133 custom-stadium builder | I |
| `0x70004a1830` | vtable slot 133: writes the custom-stadium rows (`CREATOR_NAME`, `DOWNLOAD_COUNT`,... | C |
| `0x70004a1acc` | long surface-line builder: appends the "`Grass`"/"`Turf`" text through `f_7000df0dd4`/`f_7000df0ed0`... | C |
| `0x70004a1fc8` | guards id below `0x1d` and reads the stadium row at `+0x27c` | I |
| `0x70004a2028` | combines bytes from `+0xcf0`, `+0xcd8` and `+0xd00` into a key | I |
| `0x70004a208c` | dispatches to `f_70012e8170` or `f_70012e87a0` on an argument bit | I |
| `0x70004a21b0` | stores mode at `+0xce0` and loads the ui art textures path | C |
| `0x70004a249c` | loads the stadium logo art: tests the pointers at `x20+0x250`/`+0x258`, allocates the texture path an... | C |
| `0x70004a2590` | releases texture handles via `f_70008b8530` then `f_70004a268c` | I |
| `0x70004a268c` | frees the object at `+0x250` and resets the field | C |
| `0x70004a2724` | reads 32-bit `+0x4c` of the `0x68`-stride entry | I |
| `0x70004a2770` | bounds-checks index below `0x1e` and stores it at `+0x634` | I |
| `0x70004a27b0` | rebuilds the stadium list inserting `EMPTY` rows | C |
| `0x70004a2c10` | orders objects by the string at `+0x28` using strcmp | C |
| `0x70004a2c60` | thunk: only tail-calls `f_70004a2c70`, the slot-134 `BATTER_INDEX` entry builder | I |
| `0x70004a2c70` | vtable slot 134: registers the single `BATTER_INDEX` entry (flag at `+0x16`, `0x20` bytes) and tail-c... | C |
| `0x70004a2ca8` | UI panel builder using `f_700183b3c0`, clears `+0x1e0` | I |
| `0x70004a2e10` | thunk: single tail call into `f_70004a2e20`, the slot-135 franchise-option builder | I |
| `0x70004a2e20` | vtable slot 135: writes the franchise-option rows (`FRAN_IS_AUTO`, `FRAN_LINEUPS`,... | C |
| `0x70004a2fe0` | UI panel builder using `f_700076c4d0`, clears `+0x180` | I |
| `0x70004a33a0` | thunk: only tail-calls `f_70004a33b0`, the slot-136 input/button-mask builder | I |
| `0x70004a33b0` | vtable slot 136: writes the input rows (`BUTTON_MASK_UI_ACCEPT`, `BTN_HOLD_TIME_MAX`,... | C |
| `0x70004a351c` | UI panel builder calling `f_70004a37c0` and `f_7001340470` | I |
| `0x70004a37c0` | maps an attribute index to `LD32[+0x1c]` after a compare | I |
| `0x70004a3840` | virtual dispatch through the object at `+0x40` when ids match | I |
| `0x70004a3914` | parses the argument string with atof, 0 when absent | C |
| `0x70004a39f4` | arity check then `f_70008bb110` lookup, returning -1 on failure | I |
| `0x70004a3ab8` | arity check then `f_70008bb4d0` lookup for one argument | I |
| `0x70004a3bac` | strcmp's a named argument then dispatches to `f_70008bbc30` | C |
| `0x70004a3d90` | resolves a handle via `f_700089a3dc` then `f_70007d4ed0` | I |
| `0x70004a3ed0` | passes the `+0x490` member of the argument object | I |
| `0x70004a3ed8` | parses a key/value setting: strcasecmp of the key at `x1+0x490` against "`true`", otherwise atoi of... | C |
| `0x70004a3fb0` | parses floats with atof into the value converter | C |
| `0x70004a40d4` | parses an int argument with atoi then applies it | C |
| `0x70004a44b4` | checks two converter states and returns 0 | I |
| `0x70004a450c` | returns the inverted result of the `f_700088fec0` lookup | I |
| `0x70004a45b8` | compares a value read via `f_70013417d0` against a bound | I |
| `0x70004a4674` | virtual call slot `+0x28` on the object at `+0x3a8` | I |
| `0x70004a46b0` | snprintf's a composed string into a basic_string buffer | C |
| `0x70004a4f90` | zeroes a `0x1000`-byte buffer then memcpy's into it | C |
| `0x70004a5260` | builds constant `0x6f006666` then resolves via `f_70008dc780` | I |
| `0x70004a5430` | byte-swaps a 32-bit value from the argument object | I |
| `0x70004a54d0` | byte-swaps then runs 935 more ops for the converter | I |
| `0x70004a5578` | query-evaluator branch for the "`contains`" operator: strlen/memmove over the terms and a call to... | C |
| `0x70004a5a4c` | duplicate of the "`contains`"-operator evaluator at `0x70004a5578`, reached only from it and ending... | C |
| `0x70004a5f20` | builds the "`value`" query fragment: memset, strlen, memcpy/memmove of the string at `x2+0x0` and a... | C |
| `0x70004a6240` | second copy of the "`value`" query-fragment builder, called only from `f_70004a5f20` | C |
| `0x70004a6560` | writes a value into the object at `+0x990` | I |
| `0x70004a65dc` | handles the `CURRENT_TABLE_COL` argument, building a string | C |
| `0x70004a6844` | evaluates a "`value`" term: strlen/memmove on the argument, nested query through `f_70004a87e0`, th... | C |
| `0x70004a6b00` | copy of the "`value`"-term evaluator at `0x70004a6844`, called from it, with one unreachable trap site | C |
| `0x70004a6dc0` | evaluates a query via `f_70004a8f40` then tail `f_70004a70b4` | I |
| `0x70004a70b4` | resolves a value through `f_70007df6f8` and stores at `+0x990` | I |
| `0x70004a7160` | parses a float and builds a value via `f_70004aa4f0` | I |
| `0x70004a7338` | returns constant 0 | H |
| `0x70004a7340` | parses a string as an unsigned long with strtoul | C |
| `0x70004a739c` | constant stub returning 3 (7 lines, one instruction) | I |
| `0x70004a73a4` | returns whether strcasecmp of the argument equals zero | C |
| `0x70004a73dc` | queries `f_7001824b74`(`0x13`) and maps the result below 8 | I |
| `0x70004a741c` | tests flag `0x21108949` via `f_70005398c0` | I |
| `0x70004a743c` | one-byte getter: returns the byte at the base pointer `x8` plus `0x4ba` | I |
| `0x70004a744c` | returns constant 0 | H |
| `0x70004a7460` | zeroes a `0x1000` buffer, copies query text, tail `f_70004a7768` | C |
| `0x70004a7768` | sets bit 0 of the 32-bit flag at `+0x4e0` | I |
| `0x70004a77a4` | converts the argument with atoi into an enum 1/2 | C |
| `0x70004a7808` | constant stub returning 2 | I |
| `0x70004a7810` | constant stub returning 1 | I |
| `0x70004a7818` | a second constant stub returning 2, separate from the one at `0x70004a7808` | I |
| `0x70004a7820` | reads the 16-bit value written by `f_70008bb110` on success | I |
| `0x70004a7850` | strcmp's the argument against a literal then `f_7001824b74` | C |
| `0x70004a78d8` | tests flag `0xe8ca4021` via `f_70005398c0` | I |
| `0x70004a7900` | checks a non-empty argument then calls `f_70005398c0` | I |
| `0x70004a79a0` | forwards the argument to `f_7000aa617c` with selector `0x1a` | I |
| `0x70004a7a18` | forwards the argument to `f_7000aa617c` with selector `0x14` | I |
| `0x70004a7a90` | allocates with operator new and copies the argument string | C |
| `0x70004a7e98` | parses the argument with atoi after copying it | C |
| `0x70004a82b8` | converts the argument index with atoi for `f_70012f3f38` | C |
| `0x70004a8414` | same atoi conversion path feeding `f_70012f3f38` | C |
| `0x70004a8570` | maps a parsed index into the SPFX Dissolve lookup | C |
| `0x70004a85d8` | second variant mapping an atoi index to SPFX Dissolve | C |
| `0x70004a8640` | resets SPFX via `f_70012f3604` and returns 0 | I |
| `0x70004a8658` | returns whether the byte at `+0x12b` is nonzero | I |
| `0x70004a8670` | returns whether the byte at `+0x12b` differs from `0xff` | I |
| `0x70004a8688` | checks the `+0x318` pointer before calling `f_7000a3357c` | I |
| `0x70004a86f0` | searches the string for a substring with memchr and memcmp | C |
| `0x70004a87e0` | evaluates a query term, reporting mismatched brackets | C |
| `0x70004a88e0` | compares two counted strings with memcmp | C |
| `0x70004a89a0` | finds a substring with memchr then memcmp | C |
| `0x70004a8a90` | rebuilds the "`CURRENT_TABLE_COL`" query token with memchr/strlen/sprintf and `f_700085c454`, then... | C |
| `0x70004a8f40` | evaluates a query expression and writes results through `x6` | I |
| `0x70004a9390` | query parser: checks bracket matching, logs "`CheckAndEvalQuery() mismatched [] in query: %s`" an... | C |
| `0x70004aa1ec` | returns or replaces the pointer at `+0x940` | I |
| `0x70004aa23c` | writes `0x14` into two globals and clears a third | I |
| `0x70004aa268` | walks the list at `+0x940` via `f_70004aa740` | I |
| `0x70004aa2ac` | reads a byte from the per-index table at `+0x218` | I |
| `0x70004aa2d4` | vtable slot 1 of `0x700217e240`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70004aa2f8` | vtable slot 2 thunk: loads the callback pointer at `x0+0x10`, passes `x2` as `x1` and tail-dispatches t... | I |
| `0x70004aa30c` | moves a small string then tail-calls `f_70004aa4d8` | C |
| `0x70004aa4d8` | throws the `std::basic_string` out_of_range error: `x0` += `0x73b` then calls `f_7000011d30`; 40 call sites | C |
| `0x70004aa4f0` | builds a list node with `f_7000888a48` and `f_7000888a4c` | I |
| `0x70004aa5fc` | throws the `std::vector` out_of_range error via `f_7000011d30`, then tail-calls `f_70004aa610` | C |
| `0x70004aa610` | copies a counted string then walks children via `f_70004aa740` | C |
| `0x70004aa740` | recursively frees list nodes via `f_7000888a48` and `f_70008b8530` | I |
| `0x70004aa7a0` | vtable slot 137 constructor: stores the float constant `0xbd380000` into the object at `x19+0x40` and... | I |
| `0x70004aad60` | thunk: single tail call into `f_70004aad70`, the slot-138 `IS_SPRING_TRAINING` entry builder | I |
| `0x70004aad70` | vtable slot 138: registers the single `IS_SPRING_TRAINING` entry (`0x20` bytes, flag at `+0x16`) and... | C |
| `0x70004aada8` | small UI panel builder using `f_70007695f8`, tail `f_7000df0950` | I |
| `0x70004aae40` | thunk: only tail-calls `f_70004aae50`, the slot-139 `POS_STR` entry builder | I |
| `0x70004aae50` | vtable slot 139: registers the single `POS_STR` entry (`0x20` bytes, table index `0xd60`) and tail-ca... | C |
| `0x70004aae88` | UI panel builder with strncpy then tail `f_70004b9aac`(0xb,1) | I |
| `0x70004aafdc` | bounds-checks `x0` <= 5 and `x1` <= 9, indexes the byte table at `x9+0x53c`, then tail-calls `f_70004b9aac` | I |
| `0x70004ab0c8` | looks up a 32-bit value in the 0xc-entry table `+0x548` | I |
| `0x70004ab0f0` | scans `0x48`-stride entries at `+0x608` for a matching key | I |
| `0x70004ab140` | large panel builder formatting stats with %1.2f and strncpy | C |
| `0x70004ab640` | thunk: single tail call into `f_70004ab650`, the slot-140 batting-stat builder | I |
| `0x70004ab650` | vtable slot 140: writes the batting-stat rows (`AT_BATS`, `HITS`, `HOME_RUNS`, `STOLEN_BASES`,... | C |
| `0x70004abf0c` | guards the arguments then forwards to `f_7000df0dd4` | I |
| `0x70004abf90` | large panel builder with %1.2f and strncpy text rows | C |
| `0x70004ac600` | special-cases index `0x1e` and writes 0xf via `f_70004b8ae0` | I |
| `0x70004ac6a0` | thunk: only tail-calls `f_70004ac6b0`, the slot-141 batting-stat block builder | I |
| `0x70004ac6b0` | vtable slot 141: writes a `0x980`-byte batting-stat block (`AT_BATS`, `HITS`, `RUNS_BATTED_IN`,... | C |
| `0x70004acfec` | large UI panel builder using a `0x4c`-byte buffer | I |
| `0x70004ad8c0` | thunk: single tail call into `f_70004ad8d0`, the slot-142 awards builder | I |
| `0x70004ad8d0` | vtable slot 142: writes the awards rows (`CY_YOUNG`, `ROTY`, `HANK_AARON`, `ALL_STAR`,... | C |
| `0x70004adb4c` | UI panel builder appending a comma `%d` list text | C |
| `0x70004adf68` | maps index below 0xf through the table at `+0xacc` | I |
| `0x70004adfc0` | appends formatted text: calls `f_700065e484` then strcat of "`, %d`" into the buffer, only when `x0`... | C |
| `0x70004ae090` | groups rows returned by `f_700065e484` into sections | I |
| `0x70004ae700` | second section builder over `f_700065e484` rows | I |
| `0x70004aea44` | indexes the byte table at `+0xab6` for values below 0xf | I |
| `0x70004aeb28` | UI panel builder driving `f_70006e1d48` and `f_70006e823c` | I |
| `0x70004aeed8` | UI panel builder driving `f_70006e4810` and `f_70006e85f8` | I |
| `0x70004af248` | reads `+0x4` of the entry indexed by the `+0xcb8` table | I |
| `0x70004af278` | maps ids `0x10`..`0x21` through the `+0xd38` table | I |
| `0x70004af2b0` | thunk: only tail-calls `f_70004af2c0`, the slot-143 schedule/stat builder | I |
| `0x70004af2c0` | vtable slot 143: writes the schedule rows (`DATE_STR`, `OPP_TEAM_INDEX`, `NUM_GAMES`,... | C |
| `0x70004af75c` | formats a "`%d-%d`" record line: initialises `f_7000df0e34`, then calls `f_70006e1df0`/`f_70006e2b10` a... | C |
| `0x70004afca0` | thunk: single tail call into `f_70004afcb0`, the slot-144 AWAY/HOME/`STARTER` builder | I |
| `0x70004afcb0` | vtable slot 144: writes the `AWAY`/`HOME`/`STARTER` rows at `x1+0xf58` and tail-calls `f_7000df0950` | C |
| `0x70004afd18` | UI panel builder resolving via `f_700181c7f8` and `f_700184aca0` | I |
| `0x70004afe68` | forwards to `f_70004b0a64` then tail `f_70004afea0` | I |
| `0x70004afe90` | thunk: only tail-calls `f_70004afea0`, the slot-145 UI parent/selection builder | I |
| `0x70004afea0` | vtable slot 145: writes the UI parent/selection rows (`SELECTED_ELEMENT`, `PARENT_GRAPH`, PARENT_... | C |
| `0x70004b0a64` | 1776-line text builder: emits colour-tagged "`^c%d^`" runs through `f_7000df0eb0` and the `f_700088`... | C |
| `0x70004b22ec` | converter filling a stack temporary then calling `f_700088bfa4` | I |
| `0x70004b2640` | converter clearing outputs then calling `f_70007d52bc` | I |
| `0x70004b2720` | thunk: single tail call into `f_70004b2730`, the slot-146 game-day builder | I |
| `0x70004b2730` | vtable slot 146: writes the game-day rows (`GAME_IDX`, `IS_IN_GAMEDAY`, `GAME_NAME`, `GAME_TYPE`)... | C |
| `0x70004b28b8` | UI panel builder returning an index offset by `0x87` | I |
| `0x70004b2b44` | resolves record `0xd06` then copies its label with strncpy | I |
| `0x70004b2c54` | clears a record then tail-calls `f_7000416b40` | I |
| `0x70004b2e10` | formats a "`%d-%d`" record: reads the byte at (`x8+0xc90`), then calls `f_700181a6bc`/`f_70003fee58` an... | C |
| `0x70004b2f24` | only for type 2, formats and NUL-terminates a label | I |
| `0x70004b2fb0` | builds a label via `f_7000405808` and writes `+0x2f6` | I |
| `0x70004b3220` | thunk: only tail-calls `f_70004b3230`, the slot-147 extra-base-hit builder | I |
| `0x70004b3230` | vtable slot 147: writes the extra-base-hit rows (`DOUBLES`, `TRIPLES`, `RUNS_BATTED_IN`, `HITS`)... | C |
| `0x70004b3504` | UI panel builder then tail `f_700182e2f4` | I |
| `0x70004b3868` | generated switch-dispatch body: guards `x3` == 0, calls `f_7000675318`/`f_700067536c` and tails f_70018... | I |
| `0x70004b3a78` | continuation-dispatched builder using switch(`pc`) then `f_7000675318` | I |
| `0x70004b3bd4` | second generated dispatch body: guards `x2` == 0, calls `f_7000674f9c`/`f_7000674c50` and tails f_70006... | I |
| `0x70004b3df0` | thunk: single tail call into `f_70004b3e00`, the slot-148 quirks builder | I |
| `0x70004b3e00` | vtable slot 148: writes the quirk rows (`NUM_QUIRKS`, `NUM_QUIRKS_TAB`, `NAME`, `DESC`) at `x1+0xfe0` | C |
| `0x70004b3e98` | stores a pointer at `+0x0` and a byte at `+0x8` | I |
| `0x70004b3eb0` | UI panel builder calling `f_70006e1850` and `f_70006e19e0` | I |
| `0x70004b4180` | thunk: only tail-calls `f_70004b4190`, the slot-149 championship-count builder | I |
| `0x70004b4190` | vtable slot 149: writes the championship rows (`NUM_WS_WINS`, `NUM_DT_WINS`, `NUM_LC_WINS`) at `x1`... | C |
| `0x70004b41f8` | UI panel builder using `f_700185a744` and `f_7000000f10` | I |
| `0x70004b4340` | queries record at `+0x6c0` and ORs three lookups | I |
| `0x70004b4410` | same `+0x6c0` lookup returning an ORed flag | I |
| `0x70004b44e0` | guarded by byte `+0x9dc`, gathers state via `f_70008e1930` | I |
| `0x70004b46e0` | queries record `0xd06` base `+0x760`, calls `f_700185bb78` | I |
| `0x70004b4790` | clears stack strings and calls three helpers on object`+0x760` | I |
| `0x70004b4840` | iterates table from `+0xff0` calling `f_700169ec14` and `f_70016b98fc` | I |
| `0x70004b4920` | calls `f_700169ec14` with zeroed args and returns a compare flag | I |
| `0x70004b49fc` | switches on mode `x3` and writes bytes at `+0x4c`, `+0x4e` | I |
| `0x70004b4c74` | formats player text through six string helpers and %1.2f | C |
| `0x70004b4d40` | thunk: single tail call into `f_70004b4d50`, the slot-150 team/city record builder | I |
| `0x70004b4d50` | vtable slot 150: writes the team/city record rows (`CITY_TEAM`, `CITY_RECORD`, `TEAM_RECORD`) plu... | C |
| `0x70004b54a4` | stat-line builder: uses the "`^c%d^`" colour tags and the "`EMPTY`" placeholder, calling `f_70004b`... | C |
| `0x70004b5d28` | fetches record with `f_70008dc780` then fills six UI fields | I |
| `0x70004b5e70` | clears string, copies element via `f_70004b87e4`, zeroes via `f_7000416b40` | I |
| `0x70004b5ffc` | reads record with `f_70008dc780` then five field getters | I |
| `0x70004b614c` | record-pair formatter: reads both numbers through `f_7000767adc`/`f_7000767094` and finishes with f_7... | I |
| `0x70004b61cc` | clears target and copies a string with strncpy | C |
| `0x70004b6238` | copies name with strncpy then reads two property getters | C |
| `0x70004b6324` | same record-pair formatter for the other table, via `f_700076f5b8`/`f_700076f634` with `x1` = 1 and tai... | I |
| `0x70004b63ac` | tests flag with `f_700185c110` and returns object`+0x2e` or null | I |
| `0x70004b641c` | looks up the record text at the object's `+0x760` field via `f_700181aeec` and returns it or the fall... | C |
| `0x70004b6468` | copies name then converts through `f_7001825e40` and three helpers | C |
| `0x70004b64ec` | copies string then formats with property getter `f_70004b9644` | C |
| `0x70004b654c` | copies the caller's string with strncpy then formats a "`%.1f`" number through `f_70007677fc` and f... | C |
| `0x70004b65cc` | the same strncpy plus "`%.1f`" formatter but through `f_70007677b4`, for a different stat slot | C |
| `0x70004b664c` | third copy of the strncpy plus "`%.1f`" formatter, this one through `f_70007677d8` | C |
| `0x70004b66cc` | copies count from `+0x8` and characters at `+0xf1d` | C |
| `0x70004b67e0` | copies count-1 entries starting at `+0xf1d` through two helpers | C |
| `0x70004b68ec` | formats date text via `f_70004b6d90` on object`+0x760` | C |
| `0x70004b6954` | formats date then returns string chosen by flag at `+0x2e` | C |
| `0x70004b69c4` | returns the record text at `x0+0x760` (`f_700181aeec`) or the fallback at `x9+0x30d`; 69 callers | C |
| `0x70004b6a0c` | memsets the buffer, strncpy's the input and snprintfs a "`%.1f`" value, then tail-calls `f_7001c1fbf0` | C |
| `0x70004b6ab4` | reads the `+0x998` record through `f_700181c96c` and returns its text or the fallback at `x9+0x30d` wit... | C |
| `0x70004b6afc` | returns the text of the `+0x760` record (`f_700181aeec`) or the fallback at `x9+0x30d`, offset `+0x1a`; 2... | C |
| `0x70004b6b44` | global-record variant: `f_700185c110` then the `+0x760` lookup by `f_700181aeec`, fallback offset `+0x1a`... | C |
| `0x70004b6b90` | global-record variant of the `+0x760` lookup with the `+0x42` fallback offset; 13 callers | C |
| `0x70004b6bdc` | the non-global `+0x760` lookup variant with the `+0x42` fallback offset; 18 callers | C |
| `0x70004b6c24` | reads the `+0x998` record via `f_700181c96c` and returns it or the `+0x2e` fallback offset; 11 callers | C |
| `0x70004b6c6c` | compares computed name from `f_70004b5ffc` using strcmp | C |
| `0x70004b6d90` | clears the first byte of the output buffer at `x2+0x0`, then formats an ordinal "`%dst`" through f_... | C |
| `0x70004b6f08` | long builder copying text then tail-calling `f_70004b8eb8` | C |
| `0x70004b6f70` | serialises a custom franchise team: writes the `team_identifier`/`custom_type`/`team_name` fields... | C |
| `0x70004b87bc` | clone-screen binder for "`allstargameinfo`": stores the object at `x8+0x0` and forwards to `f_70004b`... | C |
| `0x70004b87e4` | reads table at `+0xb8` and tails getter `f_70004b8f34` | I |
| `0x70004b8814` | stores element from table at `+0x8`, tails `f_70004b8eb8` | I |
| `0x70004b8848` | clone-screen binder for "`battingstats`": stores the object at `x8+0x10` and forwards to `f_70004b8eb8` | C |
| `0x70004b8870` | reads table at `+0xc8` via `+0x10`, tails `f_70004b8f34` | I |
| `0x70004b88a0` | reads table at `+0x18` via `+0x10`, tails `f_70004b8f64` | I |
| `0x70004b88d4` | stores element from table at `+0x18`, tails `f_70004b8eb8` | I |
| `0x70004b8908` | clone-screen binder for "`calendar`": stores the object at `x8+0x20` and forwards to `f_70004b8eb8` | C |
| `0x70004b8930` | reads table at `+0xd8` via `+0x20`, tails `f_70004b8f34` | I |
| `0x70004b8960` | reads table at `+0x28` via `+0x20`, tails `f_70004b8f64` | I |
| `0x70004b8994` | stores element from table at `+0x28`, tails `f_70004b8eb8` | I |
| `0x70004b89c8` | clone-screen binder for "`careerawards`": stores the object at `x8+0x30` and forwards to `f_70004b8eb8` | C |
| `0x70004b89f0` | stores element from table at `+0xe8` via `+0x30` | I |
| `0x70004b8a20` | clone-screen binder for "`colleges`": stores the object at `x8+0x40` and forwards to `f_70004b8eb8` | C |
| `0x70004b8a48` | reads table at `+0x48` via `+0x40`, tails `f_70004b8fa0` | I |
| `0x70004b8a7c` | stores element from table at `+0x48` via `+0x40` | I |
| `0x70004b8ab8` | clone-screen binder for "`commonui`": stores the object at `x8+0x50` and forwards to `f_70004b8eb8` | C |
| `0x70004b8ae0` | reads table at `+0x108` via `+0x50`, tails `f_70004b8f34` | I |
| `0x70004b8b10` | reads table at `+0x58` via `+0x50`, tails `f_70004b8f64` | I |
| `0x70004b8b44` | clone-screen binder for "`countstats`": stores the object at `x8+0x80` and forwards to `f_70004b8eb8` | C |
| `0x70004b8b6c` | reads table at `+0x88` via `+0x80`, tails `f_70004b8f64` | I |
| `0x70004b8ba0` | nulls pointer then tails display-text constructor `f_70004b8bb0` | C |
| `0x70004b8bb0` | `DisplayText` asset path builder: null-checks `x0` and builds the text path with snprintf plus the As... | C |
| `0x70004b8e80` | unlocks mutex and frees buffer, returning success flag | C |
| `0x70004b8eb8` | resolves the "`DisplayText`" asset: returns 0 when `x8` is null, else looks it up at `x0+0x9cb` via f... | C |
| `0x70004b8f34` | bounds-checks 16-bit count at `+0x0` then indexes `+0x8` table | I |
| `0x70004b8f64` | indexes table at `+0x10` or `+0x18` after count check | I |
| `0x70004b8fa0` | indexes `0x18`-byte records at `+0x18`, returns field `+0x8` | I |
| `0x70004b900c` | indexes pointer table at `+0x20` after `+0x6` count check | I |
| `0x70004b9054` | bounds-checks `+0x6` count and reads table at `+0x20` | I |
| `0x70004b90d0` | zeroes out-param at `x5` then builds value via `f_70004b9230` | I |
| `0x70004b9200` | vtable slot 1 of `0x700217e268`: 4-byte body tail-calling the operator delete at `f_70005b19d0` | C |
| `0x70004b9204` | vtable slot 2 of `0x700217e268`: sets `x19` = `x2+0x10` then calls `f_70004b9230` | I |
| `0x70004b922c` | empty vtable slot 3: 5 lines, 4 bytes, no operations at all | I |
| `0x70004b9230` | fixes self-relative pointers at `+0x8` then tails `f_70004b8eb8` | I |
| `0x70004b9470` | clone-screen binder for "`division`": stores the object at `x8+0xa8` and forwards to `f_70004b8eb8` | C |
| `0x70004b9498` | stores element from table at `+0xb0` via `+0xa8` | I |
| `0x70004b94cc` | clone-screen binder for "`duration`": stores the object at `x8+0xb8` and forwards to `f_70004b8eb8` | C |
| `0x70004b94f4` | reads table at `+0xc0` via `+0xb8`, tails `f_70004b8f64` | I |
| `0x70004b9528` | clone-screen binder for "`hand`": stores the object at `x8+0xe8` and forwards to `f_70004b8eb8` | C |
| `0x70004b9550` | stores element from table at `+0xf0` via `+0xe8` | I |
| `0x70004b9584` | clone-screen binder for "`highschools`": stores the object at `x8+0xf8` and forwards to `f_70004b8eb8` | C |
| `0x70004b95ac` | reads table at `+0x100` via `+0xf8`, tails `f_70004b8fa0` | I |
| `0x70004b95e0` | stores element from table at `+0x100` via `+0xf8` | I |
| `0x70004b961c` | clone-screen binder for "`league`": stores the object at `x8+0x138` and forwards to `f_70004b8eb8` | C |
| `0x70004b9644` | reads table at `+0x140` via `+0x138`, tails `f_70004b8eb8` | I |
| `0x70004b9678` | clone-screen binder for "`leaguetype`": stores the object at `x8+0x148` and forwards to `f_70004b8eb8` | C |
| `0x70004b96a0` | double dispatch through the callback pointers at `+0x148`/`+0x150`: tail-calls `f_70004b8fa0`, or retur... | I |
| `0x70004b96d4` | clone-screen binder for "`mlbteamnicknametext`": stores the object at `x8+0x158` and forwards to f_... | C |
| `0x70004b96fc` | reads table at `+0x188` via `+0x158`, tails `f_70004b8f34` | I |
| `0x70004b972c` | clone-screen binder for "`online`": stores the object at `x8+0x168` and forwards to `f_70004b8eb8` | C |
| `0x70004b9754` | reads table at `+0x198` via `+0x168`, tails `f_70004b8f34` | I |
| `0x70004b9784` | reads table at `+0x170` via `+0x168`, tails `f_70004b900c` | I |
| `0x70004b97b8` | stores element from table at `+0x170` via `+0x168` | I |
| `0x70004b97f4` | clone-screen binder for "`pitchingstats`": stores the object at `x8+0x198` and forwards to `f_70004b`... | C |
| `0x70004b981c` | reads table at `+0x1a8` via `+0x198`, tails `f_70004b8f34` | I |
| `0x70004b984c` | reads table at `+0x1a0` via `+0x198`, tails `f_70004b8f64` | I |
| `0x70004b9880` | stores element from table at `+0x1a0` via `+0x198` | I |
| `0x70004b98b4` | clone-screen binder for "`pitchtypes`": stores the object at `x8+0x1a8` and forwards to `f_70004b8eb8` | C |
| `0x70004b98dc` | stores element from table at `+0x1b0` via `+0x1a8` | I |
| `0x70004b9910` | clone-screen binder for "`playerattributes`": stores the object at `x8+0x1b8` and forwards to f_700... | C |
| `0x70004b9938` | stores element from table at `+0x1c0` via `+0x1b8` | I |
| `0x70004b996c` | clone-screen binder for "`playerui`": stores the object at `x8+0x1c8` and forwards to `f_70004b8eb8` | C |
| `0x70004b9994` | stores element from table at `+0x1d8` via `+0x1c8` | I |
| `0x70004b99c4` | clone-screen binder for "`playoffround`": stores the object at `x8+0x1d8` and forwards to `f_70004b8eb8` | C |
| `0x70004b99ec` | stores element from table at `+0x1e0` via `+0x1d8` | I |
| `0x70004b9a20` | clone-screen binder for "`position`": stores the object at `x8+0x1f8` and forwards to `f_70004b8eb8` | C |
| `0x70004b9a48` | reads table at `+0x1f8` via `+0x1f8`, tails `f_70004b8f34` | I |
| `0x70004b9a78` | reads table at `+0x200` via `+0x1f8`, tails `f_70004b8f64` | I |
| `0x70004b9aac` | stores element from table at `+0x200` via `+0x1f8` | I |
| `0x70004b9ae0` | clone-screen binder for "`rttsagent`": stores the object at `x8+0x208` and forwards to `f_70004b8eb8` | C |
| `0x70004b9b08` | stores element from table at `+0x210` via `+0x208` | I |
| `0x70004b9b44` | clone-screen binder for "`rttsamateurgame`": stores the object at `x8+0x218` and forwards to f_7000... | C |
| `0x70004b9b6c` | reads table at `+0x218` via `+0x218`, tails `f_70004b8f34` | I |
| `0x70004b9b9c` | clone-screen binder for "`rttsgoals`": stores the object at `x8+0x228` and forwards to `f_70004b8eb8` | C |
| `0x70004b9bc4` | reads table at `+0x228` via `+0x228`, tails `f_70004b8f34` | I |
| `0x70004b9bf4` | clone-screen binder for "`rttsrelationships`": stores the object at `x8+0x288` and forwards to f_70... | C |
| `0x70004b9c1c` | reads table at `+0x238` via `+0x288`, tails `f_70004b8f34` | I |
| `0x70004b9c4c` | clone-screen binder for "`rttsrewards`": stores the object at `x8+0x298` and forwards to `f_70004b8eb8` | C |
| `0x70004b9c74` | builds `0x20`-byte descriptor from `+0x248`, tails `f_7000df0950` | I |
| `0x70004b9cb0` | thunk: single tail call into `f_70004b9cc0`, the slot-151 `RECOMM_STRATEGY` entry builder | I |
| `0x70004b9cc0` | vtable slot 151: registers the single `RECOMM_STRATEGY` entry (`0x20` bytes, index `0x270`) and tail... | C |
| `0x70004b9cf8` | constructs container with `f_7000df0e34` and fills four fields | I |
| `0x70004b9dac` | 164-line helper: gates on `f_70008a78ac`, then calls `f_70004ba010` and `f_7000c9ec84`/`f_70008a7d30` to... | C |
| `0x70004b9fe8` | clone-screen binder for "`selectionbox`": stores the object at `x8+0x2c8` and forwards to `f_70004b8eb8` | C |
| `0x70004ba010` | reads table at `+0x280` via `+0x2c8`, tails `f_70004b8f34` | I |
| `0x70004ba040` | reads table at `+0x2d0` via `+0x2c8`, tails `f_70004b9054` | I |
| `0x70004ba07c` | reads table at `+0x2d0` then tails `f_70004b90d0` | I |
| `0x70004ba0b4` | allocates one byte at `+0x288` and sets a flag | C |
| `0x70004ba0f0` | frees pointer at `+0x288` and clears flag at `+0x290` | C |
| `0x70004ba12c` | returns pointer at `+0x288` through out-param with null test | I |
| `0x70004ba15c` | walks list via `f_70004ba320` and updates two tables | I |
| `0x70004ba284` | checks byte at `+0x998+0x44` then calls `f_700066cdf0` | I |
| `0x70004ba320` | walks numbered list 1..n calling three update helpers | I |
| `0x70004ba3e4` | walks list `f_70004ba320` then rebuilds through `f_70007a381c` | I |
| `0x70004ba4c0` | walks list then tails `f_70007a381c` with a success flag | I |
| `0x70004ba4ec` | walks list and updates both `f_70007a4c40` and `f_70007a3a4c` | I |
| `0x70004ba62c` | parses count with atoi then forwards to `f_70004ba4ec` | C |
| `0x70004ba69c` | maps four params into `f_70007a3a90` and three helpers | I |
| `0x70004ba710` | thunk: only tail-calls `f_70004ba720`, the slot-152 uniform-row builder | I |
| `0x70004ba720` | vtable slot 152: writes the uniform rows (`UNIFORM_PANT_NAME`, `UNIFORM_HAT_NAME`,... | C |
| `0x70004ba7d0` | 278-line helper for the "`Custom`" case: `f_7000df0e34` setup, then `f_70004ba12c`/`f_70007a3c30` and f... | C |
| `0x70004babc8` | formats a money string: compares `x0` with `0xf0000` and emits "`$%.1fM`" or "`$%dK`" through f_70004... | C |
| `0x70004bac38` | signed money formatter: picks "`$%.2fM`"/"`-$%.2fM`" or "`$%dK`"/"`-$%dK`" and writes via f_70004... | C |
| `0x70004bad1c` | pitching-line formatter appending "`, %d R`", "`, %d ER`", "`, %d BB`" and "`, %d H`" through f_7... | C |
| `0x70004baf80` | batting-line formatter appending "`, %d R`", "`, %d HR`", "`, HR`", "`, RBI`" and "`, %d RBI`" th... | C |
| `0x70004bb1ec` | formats a "`%d%s`" ordinal suffix: bounds-checks (`x0`-4) against `0x10` and picks the suffix before... | C |
| `0x70004bb2d8` | builds a "`%d/%d`" string: calls `f_70004bb884`, then strncpy of the result and finishes with f_700... | C |
| `0x70004bb3b0` | big menu switch formatting text with snprintf and atoi | C |
| `0x70004bb85c` | clone-screen binder for "`contractoptions`": stores the object at `x8+0x60` and forwards to f_70004... | C |
| `0x70004bb884` | stores element from table at `+0x68` via `+0x60` | I |
| `0x70004bb8b8` | clone-screen binder for "`saveutil`": stores the object at `x8+0x2a8` and forwards to `f_70004b8eb8` | C |
| `0x70004bb8e0` | reads table at `+0x378` via `+0x2a8`, tails `f_70004b8f34` | I |
| `0x70004bb910` | reads table at `+0x2b0` then builds descriptor for `f_7000df0950` | I |
| `0x70004bb950` | first of two nested thunks; tail-calls `f_70004bb960`, which reaches the `TRAINING_FOCUS_CATEGORY_NA`... | I |
| `0x70004bb960` | inner thunk: tail-calls `f_70004bb970`, whose string is `"TRAINING_FOCUS_CATEGORY_NAME"` | I |
| `0x70004bb970` | vtable slot 153: stores float/const fields into the attribute object at `+0xcc8` (`ST64[x19+0x64]`) a... | C |
| `0x70004bc39c` | constructs list node with `f_7000df0e34` and three helpers | I |
| `0x70004bc494` | replaces object at `+0x608`, constructing via `f_70004be0e8` | C |
| `0x70004bc4f0` | returns pointer at `+0x480` through out-param, non-null flag | I |
| `0x70004bc514` | decrements refcount at `+0x8` then frees object at `+0x480` | C |
| `0x70004bc570` | initialises handle `+0x28`/`+0x2a` then calls `f_7000464ebc` | I |
| `0x70004bc5a0` | parses argument with atoi then applies four setters | C |
| `0x70004bc750` | calls `f_7000464ebc` and returns zero | I |
| `0x70004bc770` | reads RTTSTrainingFocusSelected key and sets focus fields | C |
| `0x70004bc884` | calls RTTSTrainingFocusAttrCAPMet helper and returns zero | C |
| `0x70004bc89c` | tests 16-bit value at `+0x5e0` against `0xffff` | I |
| `0x70004bc8b4` | reads 16-bit id at `+0x5e0` and calls `f_7000462430` | I |
| `0x70004bc900` | reads option byte into local through `f_70008bb110` | I |
| `0x70004bc940` | parses value with atoi and updates record at `+0x5e0` | C |
| `0x70004bc9b8` | reads id at `+0x5e0` then calls `f_7000463110` | I |
| `0x70004bca04` | fetches object via `f_70006cda04` then reads byte `+0x2c` | I |
| `0x70004bca5c` | RTTS minigame check: calls `f_70006cda04`, stringifies fields with `std::to_string` and frees the tem... | C |
| `0x70004bccc8` | writes 32-bit value at `+0x20` of object from `f_70006cda04` | I |
| `0x70004bcd00` | compares the byte at `+0x28` with `0xff`, then calls `f_7000aa6248` and `f_70004c6f30` for a... | C |
| `0x70004bcd74` | parses float with atof and applies it through `f_70007d48bc` | C |
| `0x70004bcee4` | parses index with atoi then walks table at `+0xd98` | C |
| `0x70004bd04c` | clears byte at `+0x284` of object at `+0xd98` | I |
| `0x70004bd070` | gates work on four predicate calls before acting | I |
| `0x70004bd0f0` | checks int at `+0xb8` equals `0x78` then calls `f_70004bd13c` | I |
| `0x70004bd118` | vtable `0x700217e2a8` slot 11: calls `f_70004bd13c` and returns its result | I |
| `0x70004bd13c` | vtable slot 12 builder creating menu rows via `f_7000df0e34` | I |
| `0x70004be06c` | reads pointer at `+0x38` and clamps byte argument to `0xff` | I |
| `0x70004be0e8` | initialises fields `+0x8`, `+0x28`, `+0x2a` then fills object | I |
| `0x70004be140` | `CareerDecisionView` pool builder: reads the pool pointer at `+0x1c8` and makes records via `f_700055b`... | C |
| `0x70004be2cc` | releases object at `+0x308` then memsets the empty record | C |
| `0x70004be32c` | fires the `Exit` event: loads the object at `+0x20` and calls `f_700089e8c4` then `f_700089d4e0` | C |
| `0x70004be378` | queries object at `+0x20` through `f_700089e8c4`, returns bit | I |
| `0x70004be3ac` | computes difference of fields `+0x220` and `+0x218` | I |
| `0x70004be410` | fires the `ExitTrainingFocusSelection` event: loads the object at `+0x20`, calls `f_700089e8c4` with... | C |
| `0x70004be45c` | computes span between `+0x220` and `+0x218`, calls `f_700089c720` | I |
| `0x70004be4bc` | fires the `ExitTrainingFocusResults` event from the object at `+0x20` via `f_700089e8c4`/`f_700089d4e0` | C |
| `0x70004be508` | computes span then calls `f_700089c720` and `f_7001824b74` | I |
| `0x70004be570` | fires the `ExitMiniGameSelection` event from the object at `+0x20`, one caller `0x70006c7660` | C |
| `0x70004be5bc` | clamps byte argument below 9 and stores at `+0x2b` | I |
| `0x70004be5d0` | stores flag returned by `f_70006cf3c4` at `+0x2c` | I |
| `0x70004be604` | virtual-calls slot `+0x20` of object at `+0x480` | I |
| `0x70004be630` | memsets record then fills it via four option setters | C |
| `0x70004be920` | vtable slot 1 stub: 5 lines, tails the base-class stub `f_70008a6f34` | I |
| `0x70004be924` | returns the byte field at `+0x18` (vtable slot 4 getter) | I |
| `0x70004be92c` | vtable slot 13 thunk: 5 lines, tails `f_70008a8954` | I |
| `0x70004be930` | returns 0 from vtable slot 14 (constant stub) | I |
| `0x70004be938` | empty function, 5 lines: prologue and return only (vtable slot 15) | I |
| `0x70004be93c` | returns the address of element `x1` of the `0x18`-byte array at `+0x6c0` | I |
| `0x70004be950` | copies the `0x18`-byte record at `+0x6c0` + `x1`*`0x18` into a fresh `0x28`-byte allocation | I |
| `0x70004be9f0` | virtual dispatch: calls `x2`'s vtable slot 0, then tails `f_70008b8530` to build the record | I |
| `0x70004bea28` | returns unsigned 0 from vtable slot 31 | I |
| `0x70004bea30` | returns 0 from vtable slot 32 (constant stub) | I |
| `0x70004bea38` | empty function, 5 lines: prologue and return only (vtable slot 33) | I |
| `0x70004bea3c` | calls `f_700088feb8` and then tails `f_70008b8530` (vtable `0x700217e3c8` slot 1) | I |
| `0x70004bea60` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] | I |
| `0x70004bea7c` | looks up a `gift`/`stubs` record with `f_7000a659c0` and copies it to `+0xe8`, else returns 0 | C |
| `0x70004beb0c` | selects `BottomShade` widget 1 in Selection Box 2 | C |
| `0x70004bebc8` | selects `BottomShade` widget 2 in Selection Box 2 | C |
| `0x70004bec5c` | selects `BottomShade` widget 3 in Selection Box 2 | C |
| `0x70004becf0` | increments counter at `+0xfc` then refreshes Selection Box 2 | C |
| `0x70004beda8` | selects `BottomShade` widget 5 in Selection Box 2 | C |
| `0x70004bee3c` | selects `BottomShade` widget 6 in Selection Box 2 | C |
| `0x70004beed0` | selects `BottomShade` widget 7 in Selection Box 2 | C |
| `0x70004bef64` | selects `BottomShade` widget 8 in Selection Box 2 | C |
| `0x70004beff8` | selects `BottomShade` widget 9 in Selection Box 2 | C |
| `0x70004bf08c` | selects `BottomShade` widget 10 in Selection Box 2 | C |
| `0x70004bf120` | selects `BottomShade` widget 11 in Selection Box 2 | C |
| `0x70004bf1b4` | selects `BottomShade` widget 12 in Selection Box 2 | C |
| `0x70004bf248` | selects `BottomShade` widget 13 then runs 1603 ops | C |
| `0x70004bf2e0` | FE tutorial stepper: reads `+0xa1`, drives `Show`/`Hide` with `Current_Step`/`Total_Steps` and remo... | C |
| `0x70004bfa20` | tutorial quit handler: strcmp against `GameModesMain` and tests `exit_dd_on_quit` /... | C |
| `0x70004bfe04` | empty function, 5 lines: prologue and return only (vtable `0x700217e6f8` slot 0) | I |
| `0x70004bfe08` | screen input driver: stores the widget at `+0xbb8`/`+0x10`, runs `run_actions` and applies... | C |

</details>
<details>
<summary><code>0x70004c0000</code> to <code>0x70004fffff</code> · 973 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70004c0eac` | recursively destroys child tree at `+0xbc0`, vtable slot 0 | I |
| `0x70004c1018` | installs the type tag from `+0x6c8`/`+0x10` into `x0`, then dispatches the child at `+0x8` through its sl... | I |
| `0x70004c1040` | thunk: subtracts 8 from this and tails the destructor `f_70004c0eac` | I |
| `0x70004c1048` | destroys node then frees it in vtable slot 1 | C |
| `0x70004c106c` | adjusts `-0x8`, destroys, frees, tails `f_70004c10a0` | C |
| `0x70004c10a0` | tutorial view slot 12: calls `f_70007df4cc` on `+0x8` and walks the child tree at `+0x170` | I |
| `0x70004c12d0` | thunk: subtracts 8 from this and tails `f_70004c10a0`; 2 unreachable trap sites | I |
| `0x70004c12e0` | refreshes widget at +8 gated by flag `+0xe2` | I |
| `0x70004c1438` | thunk: subtracts 8 from this and tails `f_70004c12e0` | I |
| `0x70004c1440` | reads vtable slot `+0x20` of `+0x2a0` then strncpy | C |
| `0x70004c14cc` | dispatches `+0x20` then `+0x30` on object at `+0x2a0` | I |
| `0x70004c1580` | returns `+0x170` or `+0x178` chosen by byte `+0xe4` | I |
| `0x70004c15b4` | compares string key then repaints `BottomShade` widget | C |
| `0x70004c1688` | tutorial overlay layout: tests the float at `+0xd8` and places the Top/Right/Bottom/Left shade widgets | C |
| `0x70004c1d0c` | Selection Box 2 handler: loads the widget at `+0x188`, checks it and fires `SelBoxAccept` | C |
| `0x70004c1db0` | resets byte `+0xa8` and rebuilds menu through `f_70004c8820` | I |
| `0x70004c1e9c` | builds the tutorial XML path from the two Frontend/Tutorial format strings into the caller's buffer | C |
| `0x70004c20c0` | big tutorial screen setup: builds the widget tree, asks `f_70004c1e9c` for the XML path and allocat... | I |
| `0x70004c5070` | walks container at `+0x1c8` with `0x38` stride | I |
| `0x70004c51c0` | formats `Hide_%s` with sprintf for a widget and drives the callout through `f_70004c5370` | C |
| `0x70004c5370` | tutorial callout controller: applies `Show_Callout`/`Hide_Callout` and animates the `TopShade`/... | C |
| `0x70004c6adc` | clamps the screen index to 1..13, reads the table at `+0x18c` and logs the invalid-input warning | C |
| `0x70004c6ba0` | advances frame counter and opens Leave_Tutorial window | C |
| `0x70004c6f30` | opens the tutorial Screen chosen by strcmp (`r_Progress`/`ProfileHub`) and then calls `f_70004c20c0` | C |
| `0x70004c7170` | loads tutorial XML `Frontend/Tutorial/InGame/%s.xml` once, guarded | C |
| `0x70004c7270` | opens tutorial XML for ol_RankedPlayNow and pushes dialog | C |
| `0x70004c7394` | resets the tutorial fields `+0x104`/`+0xfc`/`+0xd8`/`+0x108` and clears the `Leave_Tutorial` widget at +0... | C |
| `0x70004c73ec` | clears the `Leave_Tutorial` widget at `+0x168` and returns 0 | C |
| `0x70004c7410` | computes step from counter `+0xa4`, tails `f_70000e3b50` | I |
| `0x70004c74b0` | steps item counter at `+0xa4` then updates list `f_70000e3894` | I |
| `0x70004c7550` | reads the `exit_dd_on_quit` option (via `f_70004b9754`) and copies its value string with memmove | C |
| `0x70004c768c` | subtracts step from counter `+0xa4`, returns zero if negative | I |
| `0x70004c7724` | advances counter `+0xa4` and scrolls list via `f_700089d4e0` | I |
| `0x70004c77bc` | builds the `%s_%d` widget name with snprintf, stores the index at `+0xf0` and calls `f_70004c1e9c` | C |
| `0x70004c7918` | matches a node name against `Leave_Tutorial` with strlen/memcmp and clears the widget at `+0x168` | C |
| `0x70004c79c0` | guards lock and inserts element via `f_70018a38a0` | I |
| `0x70004c7ab0` | searches list at `+0x210` by 32-bit key, frees node | C |
| `0x70004c7b04` | empty function, 5 lines: prologue and return only (vtable `0x700217e570` slot 4) | I |
| `0x70004c7b08` | empty function, 5 lines: prologue and return only (vtable `0x700217e570` slot 5) | I |
| `0x70004c7b0c` | empty function, 5 lines: prologue and return only (vtable `0x700217e570` slot 6) | I |
| `0x70004c7b10` | returns 0 from vtable `0x700217e570` slot 7 | I |
| `0x70004c7b18` | empty function, 5 lines: prologue and return only (vtable `0x700217e570` slot 8) | I |
| `0x70004c7b1c` | returns 1 from vtable `0x700217e570` slot 9 | I |
| `0x70004c7b24` | returns a string view: pointer at `+0x718`/`+0x10` with the length/flag word from `+0xbd8` | I |
| `0x70004c7b48` | returns the class-name pointer at `+0xb61` (`ol_Tutorial`) | C |
| `0x70004c7b54` | returns the `ol_Tutorial` class-name pointer at `+0xb61` from vtable `0x700217e5f0` slot 4 | C |
| `0x70004c7b60` | empty function, 5 lines: prologue and return only (vtable `0x700217e5f0` slot 9) | I |
| `0x70004c7b64` | returns a string view from the pointer at `+0x718`/`+0x10` and the word at `+0xbd8` | I |
| `0x70004c7b88` | empty function, 5 lines: prologue and return only (vtable `0x700217e658` slot 0) | I |
| `0x70004c7b8c` | vtable `0x700217e658` slot 1: frees this by tail-calling operator delete | I |
| `0x70004c7b90` | empty function, 5 lines: prologue and return only (vtable `0x700217e658` slot 2) | I |
| `0x70004c7b94` | empty function, 5 lines: prologue and return only (vtable `0x700217e658` slot 3) | I |
| `0x70004c7b98` | deleting destructor: writes the `+0xbd0` type tag, dispatches the child at `+0x8` through slot 1, the... | I |
| `0x70004c7bdc` | deleting destructor variant: writes the `+0xbd0` tag word, calls the child's slot 1 and frees this | I |
| `0x70004c7c20` | recursively frees binary tree children then the node | I |
| `0x70004c7c78` | frees this through operator delete (vtable `0x700217e6f8` slot 1) | I |
| `0x70004c7c7c` | string grow/append: compares the length at `+0x18` with `x3` and moves the buffer with memmove | I |
| `0x70004c7ed0` | string assign: bounds-checks the length at `+0x18` against `x3` then copies the characters with memmove | I |
| `0x70004c8030` | returns the string length field at `+0x18` | I |
| `0x70004c8038` | returns 2 (vtable `0x700217e6f8` slot 5 constant) | I |
| `0x70004c8040` | tree lookup comparing keys with memcmp | C |
| `0x70004c8150` | tree insert or lookup using memcmp comparisons | C |
| `0x70004c82e8` | installs the type tag at `+0x748`/`+0x10` and dispatches the child at `+0x8` through its slot 1 | I |
| `0x70004c8310` | deleting destructor: writes the `+0xbf8` tag word, dispatches child slot 1 and frees this | I |
| `0x70004c8354` | second deleting destructor for the `+0xbf8` tag: calls the child's slot 1 then operator delete | I |
| `0x70004c8398` | calls `f_7001541118` with this saved on the stack (vtable `0x700217e778` slot 1) | I |
| `0x70004c83bc` | virtual thunk: shifts `x0` by `+0x8` and dispatches through the table selected by [`+0x18`] (vtable 0x7... | I |
| `0x70004c83d8` | allocates `0x20` bytes with `f_7001541064`, installs the `+0x768` tag and copies the `+0x8` field | I |
| `0x70004c841c` | equality test of the two string views at `+0x8`/`+0x10`, returns 1 when equal | I |
| `0x70004c8460` | walks tree at `+0x8` and dispatches a virtual slot | I |
| `0x70004c8540` | frees this with operator delete (vtable `0x700217e7b0` slot 1) | I |
| `0x70004c8544` | bounds-checks the count at `+0x18` against `x3`, then tails `f_700089b3c0` to place a record | I |
| `0x70004c85d8` | checks the count at `+0x18` and the record pointer at `[x1+0xc0]`, then tail-calls it | I |
| `0x70004c8628` | returns the count field at `+0x18` (vtable `0x700217e7b0` slot 4) | I |
| `0x70004c8630` | returns 1 (vtable `0x700217e7b0` slot 5 constant) | I |
| `0x70004c8638` | calls `f_700088feb8` then tails `f_70008b8530` (vtable `0x700217e7f0` slot 1) | I |
| `0x70004c865c` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] (vtable 0x... | I |
| `0x70004c8678` | recursively destroys left and right children | I |
| `0x70004c86f0` | compares `+0x8` key and recurses into both children | I |
| `0x70004c8820` | recursively destroys tree nodes through `f_70015410b4` | I |
| `0x70004c8880` | rebalances tree with memmove then inserts via `f_70004c8a64` | C |
| `0x70004c8a64` | copies `0x18`-byte node fields and rebalances with memmove | C |
| `0x70004c8c80` | returns when node pointers equal, else calls `f_70004c8db0` | I |
| `0x70004c8db0` | compares node keys at `+0x19` and fixes tree links | I |
| `0x70004c8f78` | throws the `vector` length_error through `f_700000e650` for the container at `+0x4c0` | C |
| `0x70004c8f90` | vector insert path with rebalance helper calls | I |
| `0x70004c91c0` | rebuilds vector at `+0x0` and tails `f_70004c933c` | I |
| `0x70004c933c` | throws the `vector` length_error at `+0x4c0` and then tails `f_70004c9350` | C |
| `0x70004c9350` | checks container at `+0x10` and rebuilds its subtree | I |
| `0x70004c9480` | replaces object at `+0xcb0` via `f_70004cb934` Random | C |
| `0x70004c94dc` | returns pointer at `+0xda0` through out-param, non-null flag | I |
| `0x70004c9500` | decrements refcount then frees object at `+0xda0` | C |
| `0x70004c9560` | tail-calls `f_70004c9570`, the `MUGSHOT_NPC_INDEX` attribute writer | C |
| `0x70004c9570` | vtable slot 154: writes the phone/name attributes (`PHONE_POSITION`, `NAME`, `STYLE`, `TITLE`) at... | C |
| `0x70004ca004` | forwards to `f_70004ca028`, the mInit.maxModulationDests attribute writer | C |
| `0x70004ca028` | writes the `mInit.maxModulationDests.`NN keys, formatting the index with the `:%02d` pattern | C |
| `0x70004ca82c` | returns field `+0x168` when mode `+0x30` equals 8 | I |
| `0x70004ca888` | returns field `+0x16c` when mode `+0x30` equals 8 | I |
| `0x70004ca8e4` | enables widget, clears `+0x172` and `+0x378`, calls `f_700133fcc0` | I |
| `0x70004ca918` | disables widget and clears `+0x177`, calls `f_700133fd90` | I |
| `0x70004ca93c` | returns the 32-bit field at `+0x30` | I |
| `0x70004ca944` | copies field `+0x34` to `+0x30`, returns zero | I |
| `0x70004ca954` | parses attribute text with atoi and stores result | C |
| `0x70004ca9a4` | parses attribute with atoi and sets byte `+0x172` | C |
| `0x70004ca9f4` | returns the flag byte at `+0x172` | I |
| `0x70004ca9fc` | returns the flag byte at `+0x172` (second accessor for the same field) | I |
| `0x70004caa04` | frees buffer at `+0x148` and clears count `+0x140` | C |
| `0x70004caa44` | clamps byte `+0x140` to 0xa and indexes `+0x150` | I |
| `0x70004caa64` | returns the flag byte at `+0x150` | I |
| `0x70004caa6c` | returns the 32-bit field at `+0x168` | I |
| `0x70004caa74` | converts attribute text with atoi and stores it | C |
| `0x70004caabc` | reads mode at `+0x30`, dispatches five setter helpers | C |
| `0x70004cac48` | acts only when mode `+0x30` equals 3, calls `f_70004cbe10` | I |
| `0x70004cacb8` | subtracts count at `+0xcd0` from field `+0x160` when positive | I |
| `0x70004cace8` | clears `+0x168` and calls `f_7001819dc0` when mode not 8 | I |
| `0x70004cad60` | parses attribute with atoi, skipping when zero | C |
| `0x70004cadcc` | copies field `+0x16c` to `+0x168`, returns zero | I |
| `0x70004cade0` | clears byte `+0x4a8` then formats id `0xd06` at `+0x760` | I |
| `0x70004cb210` | creates element via `f_700088fec0`, parses id with atoi | C |
| `0x70004cb300` | fetches element from `f_700088fec0` then resets fields | I |
| `0x70004cb378` | enables widget with args 1, `0xff`, 0 via `f_700133fcc0` | I |
| `0x70004cb39c` | copies name into buffer when `+0x4ac` is set | C |
| `0x70004cb45c` | chooses index from bytes at `+0x420` and `+0x720` | I |
| `0x70004cb494` | parses attribute with atoi and applies it | C |
| `0x70004cb4e8` | tests the `SHM_personality` lookup against the `0x3e000+0xa82` range and calls `f_70004c7270` | C |
| `0x70004cb540` | sets flag `+0x8b4` and posts event `0x2bc` | I |
| `0x70004cb578` | clears flag `+0x8b4` and posts event `0x2bb` | I |
| `0x70004cb5ac` | returns the byte field at `+0x8b5` | I |
| `0x70004cb5b4` | plays tutorial movie chosen by atoi index via `f_7000892ae0` | C |
| `0x70004cb694` | copies movie path with strcpy and starts playback | C |
| `0x70004cb7a0` | starts movie via `f_70008936a0` when path given | I |
| `0x70004cb840` | returns the byte field at `+0x175` | I |
| `0x70004cb848` | returns the byte field at `+0x174` | I |
| `0x70004cb850` | reads the pad button mask at `+0xd` (bit 5) and drives the `ConfirmPressed` widget | C |
| `0x70004cb8e0` | reads list at `+0x20` and stores entry into out-param | I |
| `0x70004cb934` | initialises a name record: count at `+0x8`, flag at `+0x174`, and fills the names from `Joanna`/`Random` | C |
| `0x70004cbaac` | clears flag `+0x4ac` then appends text with memmove | C |
| `0x70004cbbc4` | same clear-and-append path, tails `f_70004cbcdc` | C |
| `0x70004cbcdc` | vtable destructor releasing object at `+0x158`, tails `f_70008a6f34` | C |
| `0x70004cbd48` | deleting destructor thunk: tails `f_70004cbcdc`, which releases the member at `+0x158` | I |
| `0x70004cbd4c` | reads pointer at `+0x20` into *`x1`, returns non-null flag | I |
| `0x70004cbd70` | copies up to `0xff` bytes into `+0x178`, clears byte `+0x140` | I |
| `0x70004cbdd0` | clears state byte `+0x150`, qword `+0x164`, dword `+0x16c` | I |
| `0x70004cbde8` | if flag `+0x171` set, tail-calls `f_7000899ae4` on `+0x20` | I |
| `0x70004cbe10` | string setup with strncpy/strcpy, calls `f_70004cc7f0` and `f_70013f1050` | I |
| `0x70004cc094` | if state byte `+0x150` <= 2, tail-calls `f_70004cc0b0` | I |
| `0x70004cc0b0` | builds strings in operator-new[] buffers, ends tail `f_700089d4e0` | I |
| `0x70004cc304` | shows the selection UI: fires `ShowSelections`/`ChangeStyle` through `f_700089e8c4` and `f_700089c720` | C |
| `0x70004cc3a4` | hides the `ShowBoost` widget when the `+0x170` flag is clear | C |
| `0x70004cc400` | hides the `Exit` widget (name at `+0x40`) when the `+0x170` flag is clear | C |
| `0x70004cc42c` | compares `+0x164` with state byte `+0x150` then dispatches virtual method | I |
| `0x70004cc464` | movie playback control: copies the `PlayMovie`/`PlayMovieBkgd` names and toggles those widgets | C |
| `0x70004cc564` | stops playback: hides the `StopMovie` widget at offset `+0xff` when `+0x8b4` is clear | C |
| `0x70004cc590` | returns the address of element `x1` of the `0x18`-byte array at `+0xdf8` | I |
| `0x70004cc5a4` | copies the `0x18`-byte record at `+0xdf8` + `x1`*`0x18` into a new `0x28`-byte allocation | I |
| `0x70004cc644` | virtual dispatch: calls `x2`'s vtable slot 0 then tails `f_70008b8530` (vtable `0x700217e818` slot 18) | I |
| `0x70004cc67c` | returns 1 when the 16-byte entry at `+0xab0` + `x1`*16 is non-empty | I |
| `0x70004cc6a8` | allocates `0x20` bytes for the entry at `+0xe08` + `x1`*16 and installs the `+0x950` tag | I |
| `0x70004cc6f8` | slot 33 dispatch: calls through `x2`'s vtable slot 0 then tails `f_70008b8530` | I |
| `0x70004cc730` | calls `f_700088feb8` then tails `f_70008b8530` (vtable `0x700217e938` slot 1) | I |
| `0x70004cc754` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] (vtable 0x... | I |
| `0x70004cc770` | tails `f_70008b8530`, the object teardown helper (vtable `0x700217e960` slot 1) | I |
| `0x70004cc774` | virtual thunk: shifts `x0` by `+0x8` and dispatches through the table selected by [`+0x18`] (vtable 0x7... | I |
| `0x70004cc790` | equality test of the two string views at `+0x8`/`+0x10`, returns 1 when equal (vtable `0x700217e960` sl... | I |
| `0x70004cc7d0` | frees this with operator delete (vtable `0x700217e990` slot 1) | I |
| `0x70004cc7d4` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] with `x2` (v... | I |
| `0x70004cc7f0` | copies a string and allocates a buffer with operator new[] | I |
| `0x70004cca54` | replaces object at `+0x9c0`, allocates via operator new, calls `f_70004cd6b0` | I |
| `0x70004ccab0` | returns pointer at `+0x780`, writing it to *`x0` | I |
| `0x70004ccad4` | reads object at `+0x780`, decrements `LD32[+0x5e8]`, frees it | I |
| `0x70004ccb34` | validates 16-bit value with `f_70008bb110` then calls `f_700041d7ec` | I |
| `0x70004ccba0` | parses 8-bit index with `f_70008bb110`, applies `f_70004cedd4` | I |
| `0x70004ccc80` | parse step: `f_70008bb110`, then `f_70004cedd4`, tail `f_70004ccf84` | I |
| `0x70004ccd10` | tail-calls `f_70004ccd20`, which writes the `SUCCESSFUL_GOALS_PERCENTAGE` attribute | C |
| `0x70004ccd20` | vtable slot 155: writes the goal attributes (`NUM_SUCCESSFUL_GOALS`, `GOAL_SLOT_STATE`) into the... | C |
| `0x70004ccf84` | slot 8: writes the `UserSelectedGoals` attribute block, formatting percentages through `f_70004ce4e4`... | C |
| `0x70004cd6a8` | shifts this by `-0x5e0` and tails `f_70004ccf84` (vtable `0x700217ea58` slot 11) | I |
| `0x70004cd6b0` | initialises `+0x5e8`=1, `+0x5f0`=0 then virtual call slot `+0x38` | I |
| `0x70004cd714` | slot 6 thunk: tails `f_70004cf0e4` | I |
| `0x70004cd718` | slot 7 thunk: tails `f_70004cf120` | I |
| `0x70004cd71c` | virtual call: invokes the method at vtable `+0x30` (slot 6) with `x1` = 1 | I |
| `0x70004cd72c` | shifts this by `-0x5e0` then invokes vtable `+0x30` (slot 6) with `x1` = 1 | I |
| `0x70004cd740` | tail-calls the virtual method at vtable `+0x38` (slot 7) with `x1` | I |
| `0x70004cd750` | shifts this by `-0x5e0` then tail-calls the virtual method at vtable `+0x38` | I |
| `0x70004cd764` | reads range `+0x218`/`+0x220` of object at `+0x600` | I |
| `0x70004cd7c4` | fires the `ExitGoalSelection` event from the object at `+0x600` via `f_700089e8c4`/`f_700089d4e0` | C |
| `0x70004cd810` | releases object at `+0x600` then tail `f_70004cdb34` | I |
| `0x70004cd850` | goal-list rebuild: walks the vector at `+0x578` and re-sorts its elements with the f_700041cxxx/f_7... | I |
| `0x70004cdb34` | resets fields `+0x608`, `+0x5d8`, `+0x628` then tail `f_70004cdff8` | I |
| `0x70004cdb6c` | destructor: installs the vtable tags from `+0x9e8`, releases the `+0x610` member and tails `f_70007e10f0` | I |
| `0x70004cdbf0` | second destructor entry: the same `+0x9e8` tags and `+0x610` release, tail `f_70007e10f0` at slot 1 | I |
| `0x70004cdc74` | returns the `UserSelectedGoals` class-name pointer at `+0x603` | C |
| `0x70004cdc80` | returns a string view from the pointer at `+0x718`/`+0x10` and the word at `+0x9f0` | I |
| `0x70004cdca4` | returns the address of element `x1` of the `0x18`-byte array at `+0x9f8` | I |
| `0x70004cdcb8` | copies the goal record at `+0x9f8` + `x1`*`0x18` into a new `0x28`-byte allocation | I |
| `0x70004cdd58` | virtual dispatch: calls `x2`'s vtable slot 0 then tails `f_70008b8530` (slot 17) | I |
| `0x70004cdd90` | destructor for the `-0x5e0` view: installs the `+0x9e8` tags, releases `+0x30` and tails `f_70007e10f0` | I |
| `0x70004cde24` | second destructor for the `-0x5e0` view: `+0x9e8` tags, releases `+0x30`, tail `f_70007e10f0` | I |
| `0x70004cdeb8` | returns element `x1` of the `0x18`-byte array at `+0x9f8` through the `-0x5e0` view | I |
| `0x70004cdecc` | copies the `+0x9f8` record at index `x1` into a `0x28`-byte allocation (view at `-0x5e0`) | I |
| `0x70004cdf6c` | virtual dispatch: calls `x2`'s vtable slot 0 then tails `f_70008b8530` (vtable `0x700217ea58` slot 18) | I |
| `0x70004cdfa4` | calls `f_700088feb8` then tails `f_70008b8530` (vtable `0x700217eb78` slot 1) | I |
| `0x70004cdfc8` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] (vtable 0x... | I |
| `0x70004cdfe4` | throws the `vector` length_error for the container at `+0x4c0`, then tails `f_70004cdff8` | C |
| `0x70004cdff8` | validates an index against vector at `+0xb0` via `f_70008bb110` | I |
| `0x70004ce048` | parses 16-bit index via `f_70008bb110`, passes it to `f_70004cfb30` | I |
| `0x70004ce0dc` | parses 16-bit index then `f_70004cfb30` lookup | I |
| `0x70004ce160` | parses string with strtoul base 10, calls `f_70004cf130` | I |
| `0x70004ce1b0` | parses string with strtoul base 10, then `f_70004cf130` string handling | I |
| `0x70004ce200` | tail-calls `f_70004ce210`, which writes the `PROGRESS_VALUE_STR` attribute | C |
| `0x70004ce210` | vtable slot 156: copies the goal descriptor at `+0xd20` (`NUM_GOALS`, `NUM_REWARDS`, `GAMES_LEFT`)... | C |
| `0x70004ce4e4` | slot 8: writes the RTTS_Goals attribute block, formatting the progress with `%d%%` via snprintf | C |
| `0x70004cedd4` | bounds-checks byte index against vector at `+0xb0`, stores result | I |
| `0x70004cee08` | reads byte `+0xc8` and vector `+0xb0`, calls `f_7000419acc` | I |
| `0x70004cee6c` | reads byte `+0xc8` and vector `+0xb0`, calls `f_7000419aec` | I |
| `0x70004ceed0` | bounds-checks byte `+0xc8` against vector `+0xb0`, calls `f_70004212ac` | I |
| `0x70004cef70` | memsets `0x131` bytes at `+0x98`, clears `+0xe0`, tail `f_70004cf470` | I |
| `0x70004cf0e4` | calls `f_70007df4cc` then virtual slots `+0x58`/`+0x60`, tail `f_70007df4d0` | I |
| `0x70004cf120` | slot 7: tails `f_70007df4d0`; 3 unreachable trap sites | I |
| `0x70004cf130` | copies vector pointer `+0xb0` into `+0x8` and rebuilds via `f_70004cf2c0` | I |
| `0x70004cf2c0` | iterates collection calling `f_700041dae0` and `f_700041db30` per item | I |
| `0x70004cf454` | compares byte `+0x4` of *`x2` with `x1`, returns less-than | I |
| `0x70004cf470` | clears string fields `+0xc8` and `+0x5d0`, refills via strncpy | I |
| `0x70004cf664` | reads byte `+0x1e` of argument and counter `+0x5d8`, calls `f_70004212ac` | I |
| `0x70004cf77c` | strcmp-driven record comparison, returns 1, tail `f_70007e10f0` | I |
| `0x70004cf924` | destructor: installs the `+0x880` tag, releases the vector at `+0xb0` and tails `f_70007e10f0` | I |
| `0x70004cf974` | destructor: installs vtable from `+0x880`, frees vector `+0xb0` | I |
| `0x70004cf9cc` | returns the `RTTS_Goals` class-name pointer at `+0xc1f` | C |
| `0x70004cf9d8` | returns a string view from the pointer at `+0x718`/`+0x10` and the word at `+0x888` | I |
| `0x70004cf9fc` | frees this with operator delete (vtable `0x700217ec90` slot 1) | I |
| `0x70004cfa00` | element insert guard: compares the count at `+0x18` with `x3`, then forwards to `f_700089b3c0` (slot 2... | I |
| `0x70004cfa8c` | checks the count at `+0x18` and the record pointer at `[x1+0xc0]`, then tail-calls it (slot 3) | I |
| `0x70004cfadc` | returns the count field at `+0x18` (vtable `0x700217ec90` slot 4) | I |
| `0x70004cfae4` | returns 1 (vtable `0x700217ec90` slot 5 constant) | I |
| `0x70004cfaec` | calls `f_700088feb8` then tails `f_70008b8530` (vtable `0x700217ecd0` slot 1) | I |
| `0x70004cfb10` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`] (vtable 0x... | I |
| `0x70004cfb30` | merge/insert loop over an array: moves elements with `f_70004d03d0`/`f_70004d04d0` and compares with... | I |
| `0x70004d02f0` | calls `f_70004d06c0` then `f_70004cf77c` on two records | I |
| `0x70004d03d0` | loads records through three pointers and calls `f_70004cf77c` | I |
| `0x70004d04d0` | computes element count from pointer difference, then `f_70004d03d0` | I |
| `0x70004d06c0` | calls `f_70004d03d0` then orders entries via `f_70004cf77c` | I |
| `0x70004d0770` | builds a coloured text line from the ^c%d^The ^c%d^%1 format and joins it with `%s`. `%s` | C |
| `0x70004d1110` | transaction description builder: composes names with `(%s %s)` and appends them through `f_70004811f0` | C |
| `0x70004d2490` | maps codes 0xe/`0x22` to table index, strncpy then `f_70004d26dc` | I |
| `0x70004d24dc` | formats via `f_70004701d8`, dispatches through table `+0x2e0` | I |
| `0x70004d252c` | registers the `transactions` display text: stores the object at `+0x2d8` and forwards the string to... | C |
| `0x70004d2554` | swaps field `+0xd30` of sub-object `+0x2d8`, tail `f_70004b8eb8` | I |
| `0x70004d2584` | registers the `injury` display text: stores the object at `+0x118` and forwards the string to f_700... | C |
| `0x70004d25ac` | reads sub-object `+0x118` field `+0xd40`, tail `f_70004b8f34` | I |
| `0x70004d25dc` | sets field `+0x120` of `+0x118` sub-object, tail `f_70004b8eb8` | I |
| `0x70004d2610` | maps ids 1..3 to `f_70004d2654`, otherwise returns the string literal at `+0xc29` | I |
| `0x70004d262c` | registers the `waivers` display text: stores the object at `+0x2e8` and forwards the string to f_70... | C |
| `0x70004d2654` | swaps field `+0xd50` of sub-object `+0x2e8`, tail `f_70004b8eb8` | I |
| `0x70004d2684` | registers the `injuryduration` display text: stores the object at `+0x108` and forwards the string... | C |
| `0x70004d26ac` | reads sub-object `+0x108` field `+0xd60`, tail `f_70004b8f34` | I |
| `0x70004d26dc` | reads field `+0x110` of `+0x108` sub-object with bool flag | I |
| `0x70004d2710` | sets field `+0x110` of `+0x108` sub-object, tail `f_70004b8eb8` | I |
| `0x70004d274c` | formats a date/time with snprintf using the `%.2d%s%.2d%s%.2d %s` pattern | C |
| `0x70004d2878` | registers the `controller` display text: stores the object at `+0x70` and forwards the string to f_... | C |
| `0x70004d28a0` | swaps field `+0xd70` of sub-object `+0x70`, tail `f_70004b8eb8` | I |
| `0x70004d28d0` | registers the `difficulty` display text: stores the object at `+0x90` and forwards the string to f_... | C |
| `0x70004d28f8` | registers the `gameinprogresssituation` display text at `+0xc8` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2920` | swaps field `+0xd90` of sub-object `+0xc8`, tail `f_70004b8eb8` | I |
| `0x70004d2950` | registers the `gameresult` display text at `+0xd8` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2978` | reads field `+0xe0` of `+0xd8` sub-object with bool flag | I |
| `0x70004d29ac` | registers the `leagueleaders` display text at `+0x128` and forwards it to `f_70004b8eb8` | C |
| `0x70004d29d4` | swaps field `+0xdb0` of sub-object `+0x128`, tail `f_70004b8eb8` | I |
| `0x70004d2a04` | registers the `options` display text at `+0x178` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2a2c` | swaps field `+0xdc0` of sub-object `+0x178`, tail `f_70004b8eb8` | I |
| `0x70004d2a5c` | registers the `perpitchstats` display text at `+0x188` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2a84` | registers the `playresult` display text at `+0x1e8` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2aac` | swaps field `+0xde0` of sub-object `+0x1e8`, tail `f_70004b8eb8` | I |
| `0x70004d2adc` | registers the `rttshighlightsmilestones` display text at `+0x238` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2b04` | reads field `+0x240` of `+0x238` sub-object with bool flag | I |
| `0x70004d2b38` | registers the `rttshighlightssituations` display text at `+0x248` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2b60` | reads sub-object `+0x248` field `+0xe00`, tail `f_70004b8f34` | I |
| `0x70004d2b90` | reads field `+0x250` of `+0x248` sub-object with bool flag | I |
| `0x70004d2bc4` | registers the `rttsmilestonecategory` display text at `+0x258` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2bec` | registers the `rttspitchgrades` display text at `+0x268` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2c14` | swaps field `+0xe20` of sub-object `+0x268`, tail `f_70004b8eb8` | I |
| `0x70004d2c44` | registers the `rttsquest` display text at `+0x278` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2c6c` | reads field `+0x280` of `+0x278` sub-object with bool flag | I |
| `0x70004d2ca0` | registers the `seasonawards` display text at `+0x2b8` and forwards it to `f_70004b8eb8` | C |
| `0x70004d2cc8` | reads field `+0x2c0` of `+0x2b8` sub-object, tail `f_70004b8fa0` | I |
| `0x70004d2cfc` | calls virtual slot `+0x70`, then `f_70008a78ac` and `f_70004bb910` | I |
| `0x70004d2de0` | builds item type `0x1a` via `f_7000aa617c`, sets `HideExtraInfo` | I |
| `0x70004d2e6c` | builds the save file name: calls `f_7000d749f0`, reads the id at `+0xf98` and formats it with the... | C |
| `0x70004d2ec0` | composes a two-name description with the `%s and %s %s` pattern, falling back to the `EMPTY` text | C |
| `0x70004d3500` | large item setup: type `0x1a`, strlen/memmove strings, `f_700154104c` | I |
| `0x70004d3a58` | returns the byte field at `+0x48` | I |
| `0x70004d3a60` | builds node with `+0x8`=1, `+0x10`=0, `+0x20` from `+0xd48` | I |
| `0x70004d3ac0` | destroys member at `+0x20` then tail `f_70008a6f34` | I |
| `0x70004d3ae8` | thunk: subtracts `0x20` from this and tails `f_70004d3ac0` (vtable `0x700217ee20` slot 0) | I |
| `0x70004d3af0` | vtable `0x700217ecf8` slot 1: tails `f_70004d3ac0`, the member-at-`+0x20` destructor | I |
| `0x70004d3af4` | thunk: subtracts `0x20` from this and tails `f_70004d3ac0` (vtable `0x700217ee20` slot 1) | I |
| `0x70004d3afc` | slot 34: calls the virtual reset at vtable `+0x20` with `x1` = `x2` = 0, then runs `f_70004d3f70` on `+0x20` | I |
| `0x70004d3b54` | view at `-0x20`: calls the `+0x20` virtual reset with 0/0 then `f_70004d3f70` on the sub-object | I |
| `0x70004d3bac` | sets up help description via `f_70004d3c18` and `f_700089c720` | I |
| `0x70004d3c18` | sets the `HelpDescription` text: reads the widget at `+0x38` and pushes the string through `f_700089`... | C |
| `0x70004d3ccc` | populates container from `f_7000aa56c0` lookup, clears `+0x38` | I |
| `0x70004d3db8` | returns the address of element `x1` of the `0x18`-byte array at `+0x2c8` | I |
| `0x70004d3dcc` | copies the `0x18`-byte record at `+0x2c8` + `x1`*`0x18` into a new `0x28`-byte allocation | I |
| `0x70004d3e6c` | virtual dispatch: calls `x2`'s vtable slot 0 then tails `f_70008b8530` (slot 18) | I |
| `0x70004d3ea4` | calls `f_700088feb8` then tails `f_70008b8530` (vtable `0x700217ee58` slot 1) | I |
| `0x70004d3ec8` | virtual thunk: shifts `x0` by `+0x10` and dispatches through the table selected by [`+0x20`]; 3 trap sites | I |
| `0x70004d3ef0` | vtable slot 157: writes a record (float at `+0x0`, the string from `+0x2b0` at `+0x8`) into the array a... | I |
| `0x70004d3f54` | writes vtable `+0xe70+0x10` into `+0x0`, `x1` into `+0x8` | I |
| `0x70004d3f6c` | empty function, 5 lines: prologue and return only (2 callers) | I |
| `0x70004d3f70` | stores `x1` into the field at `+0x8` (setter) | I |
| `0x70004d3f78` | saves the old vptr at `+0x10` and tail-calls the virtual method at vtable `+0x10` | I |
| `0x70004d3f88` | calls the virtual method at vtable `+0x10` with the saved pointer from `+0x10`, then zeroes `+0x10` | I |
| `0x70004d3fb8` | passes this`+0xe48` with flag 1 to `f_70004811d4` (`HitZone` toggle) and returns 0 | C |
| `0x70004d3fe0` | if flag `+0xe90` set, counts entries via `f_70007695b8` | I |
| `0x70004d40b0` | checks event type `LD32[+0x26]`&`0x3f`==`0x1c`, stores byte `+0x401` | I |
| `0x70004d4290` | if flag `+0xa9` set, builds text via `f_700089d728`, returns 2 | I |
| `0x70004d434c` | if flag `+0xe9` set, builds text via `f_700089d728`, returns 2 | I |
| `0x70004d4408` | if flag `+0xa9` set, builds text then calls `f_70008dc780` | I |
| `0x70004d4584` | returns whether byte `+0xa8` is non-zero, tail `f_70004d45b0` | I |
| `0x70004d45a0` | 9-line tail-call thunk into `f_70004d45b0`, the `ATTRIBUTE_ORIG_VALUE` table writer | C |
| `0x70004d45b0` | player attribute table (slot 158): fills the entries and zeroes `+0x6c8`/`+0x6e8`, then tail-calls f_... | C |
| `0x70004d4cbc` | vtable slot 8 wrapper: calls `f_70004d4ce0`, the Arena matchup panel builder | C |
| `0x70004d4ce0` | large Arena matchup panel builder (slot 9): starts with `f_7000df0e34` and reads the `arena_player`... | C |
| `0x70004d5c00` | if `+0x400` set and `+0x3f7`==5, calls `f_700065272c` | I |
| `0x70004d5cac` | queries state `f_70007a0458`, reads input `0x13`, sets `f_70007a064c` | I |
| `0x70004d5d10` | queries `f_70018260f0`, reads input `0x27`, returns zero flag | I |
| `0x70004d5d44` | constructs `HitZone` panel: memset, `f_70004d65a4`, `f_70007d52bc` | C |
| `0x70004d5edc` | constructs `HitZone` with operator new, `f_70004d65a4`, `f_700183a6f4` | C |
| `0x70004d6084` | destructor: installs vtable from `+0x4c0`, frees, tail `f_70007e10f0` | I |
| `0x70004d60cc` | destructor: calls `f_70004d6084` then frees this | I |
| `0x70004d60f0` | slot 6 update: calls `f_70007df4cc`, then tests the `+0x730` pointer and a byte against 4 | I |
| `0x70004d616c` | slot 7: zeroes the byte behind `+0x490`, calls `f_70007df4d0` and tests the `+0x730` pointer with the +... | I |
| `0x70004d61c8` | stores argument at `+0x5d0`, tail `f_7000692524` on `+0xe98` | I |
| `0x70004d61e0` | clears `+0x400` and the `+0x3f7` block, refreshes via `f_7000667bd0` | I |
| `0x70004d65a4` | clears the card fields `+0xa9`/`+0x83`/`+0x34d` and fills the `+0x34b` text buffer with memset/strncpy | C |
| `0x70004d6794` | reads object `+0xa0` and field `+0x7c`, then `f_70004d25ac` and strncpy | I |
| `0x70004d6880` | builds a coloured "`^c%d^`" label from the `+0xa0` player, returning early when `+0xa0` is null | C |
| `0x70004d6d88` | formats stat block from `+0xa0` object, strncpy labels | I |
| `0x70004d7450` | sets `+0x3f4`=`0xff`, queries `f_700077cd80` into `+0x3f5` | I |
| `0x70004d7534` | if pointer `+0x5d0` non-null, tail `f_7000898990` with `x1`=0 | I |
| `0x70004d7550` | `PlayerCard` rebuild: frees the old card, runs `f_70004d65a4` and `f_70004dc620`, then tails `f_70007ddf00` | C |
| `0x70004d76d0` | 62-caller `PlayerCard` variant: frees, calls `f_70004d65a4` then `f_70004dc7e0`, and returns without... | C |
| `0x70004d7870` | third `PlayerCard` variant: runs `f_70004d65a4` then `f_70004dc9ac`, allocating the new card with ope... | C |
| `0x70004d7a28` | vtable slot 4: returns the `PlayerCard` name pointer at this`+0xd36` | C |
| `0x70004d7a34` | slot 10: writes a `0x20`-byte view holding the `+0x718+0x10` pointer and the `+0x4d8` value | I |
| `0x70004d7a58` | deleting destructor: tail-calls operator delete on this (4-byte body) | C |
| `0x70004d7a5c` | container accessor slot 2: bounds-compares the `+0x18` count with `x3` and tails `f_700089b3c0` with st... | I |
| `0x70004d7ae8` | slot 3: null-checks `x1`, tests its `+0xc0` pointer and the `+0x18` bound, then dispatches through `x1` | I |
| `0x70004d7b38` | vtable `0x700217efc8` slot 4: returns the pointer at `+0x18` | I |
| `0x70004d7b40` | vtable `0x700217efc8` slot 5: returns constant 1 | I |
| `0x70004d7b48` | vtable `0x700217f008` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x70004d7b6c` | virtual thunk: this adjusted by `[x0+0x20]`>>1, dispatch through the `[x0+0x10]` slot | I |
| `0x70004d7b88` | twin of `0x70004d3fb8`: same this`+0xe48` flag-1 call to `f_70004811d4` (`HitZone`), returns 0 | C |
| `0x70004d7bb0` | `PlayerCardTab` handler: gates on the `+0x493` byte (<2) and the `+0x26` &`0x3f` code, default return 2 | C |
| `0x70004d7d00` | twin of `0x70004d7bb0` without the trap site: same `PlayerCardTab` `+0x493`/`+0x26` gate, default 2 | C |
| `0x70004d7e4c` | `PlayerCardTab` text handler: needs a non-null string, parses it with atoi and runs the tab-update... | C |
| `0x70004d7ff0` | returns signed byte `+0x71` per `+0x72` when event type `0x1c` | I |
| `0x70004d8020` | if flag `+0x5d9` set, counts entries via `f_70007695b8` | I |
| `0x70004d80f0` | picks the attribute page: tests (`LD32[x1+0x26]` & `0x3f`) == `0x1c` and stores the choice at `+0x496` | C |
| `0x70004d83ac` | stat-page name matcher: strcmp against the "`Position Player Stats`"/"`Pitcher Stats`"/RG variant... | C |
| `0x70004d84cc` | builds two-line text via `f_700089d728`, returns 2 | I |
| `0x70004d8578` | builds text then returns whether byte `+0xab` is non-zero | I |
| `0x70004d8624` | inverted flag test: returns 1 when the byte at `+0xa9` is zero | I |
| `0x70004d8634` | same inverted flag test on the neighbouring byte at `+0xaa` | I |
| `0x70004d8644` | third inverted flag test, on the byte at `+0xab` | I |
| `0x70004d8654` | calls `f_70008dc780` twice, compares `LD32[+0xc0]` with 4 | I |
| `0x70004d86d0` | tail-call thunk into `f_70004d86e0`, the `ATTRIBUTE_CATEGORY_IDX` table writer | C |
| `0x70004d86e0` | attribute table slot 159: writes the entries and zeroes `+0x7c8`/`+0x7e8`/`+0x808`, then tail-calls f_7... | C |
| `0x70004d8f0c` | PlayerCard_Old vtable slot 8 wrapper: calls `f_70004d8f30`, the Arena matchup builder | C |
| `0x70004d8f30` | PlayerCard_Old Arena matchup builder (slot 9): 1205 ops elided, three trap sites and three indire... | C |
| `0x70004da200` | if `+0x493` set and `+0x48a`==5, calls `f_700065272c` | I |
| `0x70004da2ac` | queries `f_70007a0458`, reads input `0x13`, sets `f_70007a064c` | I |
| `0x70004da30c` | copies the `+0x98` tab byte while formatting the text at this`+0xbee` against the `+0x500` list | C |
| `0x70004da390` | constructs `PlayerCardTab` panel: memset, `f_70004db000`, `f_70007d52bc` | C |
| `0x70004da510` | constructs `PlayerCardTab` with operator new and `f_70004db000` | C |
| `0x70004da690` | destructor: installs vtable from `+0x548`, frees, tail `f_70007e10f0` | I |
| `0x70004da6d8` | destructor: calls `f_70004da690` then frees this | I |
| `0x70004da6fc` | slot 6 refresh: tests `+0x493` and reads `+0x48a` before calling `f_70004da7f0` with the `+0x500` list | C |
| `0x70004da7f0` | writes the `+0xe48` selection through `f_7000480db0` over the `+0x500` list, then tails the stat-page b... | C |
| `0x70004da8c0` | slot 7 of PlayerCard_Old: zeroes the byte behind `+0x508`, calls `f_70007df4d0` and tests `+0x498` | I |
| `0x70004da91c` | stores argument at `+0xe38`, tail `f_7000692524` on `+0x5e0` | I |
| `0x70004da934` | rebuilds the available-tab name list at `+0x48a` and clears the `+0x493` state byte | C |
| `0x70004db000` | copies the `PlayerCardTab` header: reads `+0x493`/`+0x98`, then memset/strncpy from the `+0x500` list | C |
| `0x70004db250` | builds the `PreGame` lineup / `SelectStarter` page, gated on the `+0xa8` byte and the `+0xa0` card | C |
| `0x70004db724` | reads object `+0xa0` and field `+0x7c`, then `f_70004d25ac` and strncpy | I |
| `0x70004db820` | twin of `0x70004d6880`: coloured "`^c%d^`" label from the `+0xa0` player with the same null early-out | C |
| `0x70004dbd10` | large stats text build from `+0xa0` object, tail `f_70004dd508` | I |
| `0x70004dc40c` | maps the current stat category onto the season stat page names and stores the result byte at `+0xad` | C |
| `0x70004dc620` | PlayerCard_Old loader: strcmp on `ProfileHub`/`cbp_LoadOut`, frees the old card, calls `f_70004db0`... | C |
| `0x70004dc7e0` | PlayerCard_Old variant gated first on `f_7000aa60e4`, then loading through `ProfileHub`/... | C |
| `0x70004dc9ac` | PlayerCard_Old variant that allocates the new card with operator new before calling `f_70004db000` | C |
| `0x70004dcb88` | vtable slot 4 of `PlayerCard_Old`: returns the name pointer at this`+0xc7f` | C |
| `0x70004dcb94` | slot 10: writes a `0x20`-byte view with the `+0x718+0x10` pointer and the `+0x550` value | I |
| `0x70004dcbb8` | deleting destructor of vtable `0x700217f1e8`: tail-calls operator delete | C |
| `0x70004dcbbc` | same container accessor as `0x70004d7a5c`, in vtable `0x700217f1e8`: `+0x18` bound vs `x3`, tail `f_700089`... | I |
| `0x70004dcc48` | same slot-3 dispatch check as `0x70004d7ae8`: `x1` and `+0xc0` tests, then indirect call through `x1` | I |
| `0x70004dcc98` | vtable `0x700217f1e8` slot 4: returns the pointer at `+0x18` | I |
| `0x70004dcca0` | vtable `0x700217f1e8` slot 5: returns constant 1 | I |
| `0x70004dcca8` | vtable `0x700217f228` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x70004dcccc` | virtual thunk of vtable `0x700217f228`: dispatches the `x4` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004dcce8` | creates the cycling-help widget: `f_70004d3f54`, `f_70004dd4c8`, operator new[] for the text array, t... | C |
| `0x70004dce5c` | formats with snprintf into a new buffer, calls `f_70004dd508` | I |
| `0x70004dcfc0` | frees entries with `f_70004dd4dc`, installs vtable from `+0xc68` | I |
| `0x70004dd064` | setter: stores `x1` at `+0x248`, zeroes `+0x254` and sets `+0x260` to 1 | I |
| `0x70004dd078` | commits the pending `+0x248` value into `+0x8` when `+0x254` is zero and `+0x260` is 1, then tails f_7000... | I |
| `0x70004dd0a4` | slot 3: compares the `+0x264` byte with the low bit of `x2` and dispatches the virtual at `+0x30` | I |
| `0x70004dd144` | slot 4: records `x2`/`x3` at `+0x266`/`+0x267` and re-textures the string at `+0x1c8` with `x2` = `0xff` | I |
| `0x70004dd1c8` | advances lists `+0x8`/`+0x248`, subtracting float `+0x254` | I |
| `0x70004dd2d0` | removes entries via `f_70004dd4dc` when `+0x250` is negative | I |
| `0x70004dd31c` | returns whether byte at *(*(`x0+0x8`)`+0x18`) is non-zero | I |
| `0x70004dd340` | writes pointer *(`x0+0x8`)`+0x18` to *`x1`, returns 1 | I |
| `0x70004dd368` | writes pointer *(`x0+0x8`)`+0x20` to *`x1` then `f_70004dd3c0` | I |
| `0x70004dd390` | slot 2: forwards the descriptor at `x2+0x10` with the count at `x2+0xc` to `f_70004dd3c0` | I |
| `0x70004dd3c0` | advances byte offset `+0x8` by itself, resets `+0x0`/`+0x10`/`+0x20` | I |
| `0x70004dd4c4` | empty function, 5 lines: prologue and return only (vtable `0x700217f298` slot 3) | I |
| `0x70004dd4c8` | zeroes the `0x30`-byte structure at `x0` (the `+0x0`, `+0x10` and `+0x20` halves) | I |
| `0x70004dd4d8` | empty stub, 5 lines: four-byte body with no operations, reached from one caller | I |
| `0x70004dd4dc` | bounds-checked read of pointer array `+0x28` into *`x2` | I |
| `0x70004dd508` | bounds-checked store into pointer array `+0x28` at index `x1` | I |
| `0x70004dd520` | scans list `+0x0`/`+0x8`, writes found entry to *`x2`, frees | I |
| `0x70004dd5a8` | deleting destructor of vtable `0x700217f298`: tail-calls operator delete | C |
| `0x70004dd5ac` | clears flag `+0xcf` and word `+0xcd`, returns 1 or 2 | I |
| `0x70004dd5d0` | queries `f_7000d74ba4` then `f_7000d76a4c`, returns 1 | I |
| `0x70004dd62c` | reads New_Save_Name via `f_7000d7543c` then virtual slot `+0x58` | I |
| `0x70004dd688` | thunk: invokes the virtual at `[x0]+0x58` with argument 1 | I |
| `0x70004dd698` | same thunk shape with argument 2 instead of 1 | I |
| `0x70004dd6a8` | same thunk shape with argument 8 | I |
| `0x70004dd6b8` | formats save name with `%s`%d, calls `f_7000d7e58c` | I |
| `0x70004dd770` | queries Road to the Show save then calls `f_70004de290` | C |
| `0x70004dd820` | queries `f_7000d779a8` and sets byte `+0xcc`=1 | I |
| `0x70004dd898` | same thunk shape with argument 6 | I |
| `0x70004dd8a8` | sets the dirty flag byte at `+0xcc` and returns 0 | I |
| `0x70004dd8b8` | queries `f_7000d74f20` and sets byte `+0xcf`=1 | I |
| `0x70004dd92c` | constructor: installs vtables at `+0x0` and `+0xa0` from `+0xb10`/`+0xca8` | I |
| `0x70004dd950` | destructor: calls `f_70004dd92c` then frees this | I |
| `0x70004dd974` | returns 1 for ids `0x2e6` and `0x2e4` | I |
| `0x70004dd9b4` | `SaveUtil` slot 6: calls `f_70007df4cc`, dispatches the `+0x68` virtual and zeroes the state word at `+0xc8` | C |
| `0x70004dd9e8` | slot 7 mirror: calls `f_70007df4d0` and the `+0x70` virtual, then clears `+0xcc` and `+0xc8` | C |
| `0x70004dda60` | `SaveUtil` helper for 10 callers: resolves this or the singleton at `+0xf18` and runs `f_70007e09c0`/f_... | C |
| `0x70004ddcbc` | clears flag `+0xcf` and word `+0xcd`, returns 1 | I |
| `0x70004ddce0` | tests the mode string against `ROAD TO THE SHOW`/`FRANCHISE`/`POSTSEASON` and returns a truth value | C |
| `0x70004dddd0` | queries Road to the Show flag via `f_7000d74ba4` and `f_70004ddffc` | C |
| `0x70004dde48` | clears the `+0x98` selector word and returns 0 | I |
| `0x70004dde54` | `SaveUtil` name dispatcher for 10 callers: resolves this via the `+0xf18` singleton and runs the name... | C |
| `0x70004ddf40` | clears `0x40` bytes at `+0xe44` then strncpy up to `0x7f` | I |
| `0x70004ddf84` | queries `f_7000d74ba4` then `f_7000d77948`, returns result | I |
| `0x70004ddfbc` | queries `f_7000d74ba4` then `f_7000d77960` | I |
| `0x70004ddffc` | maps a mode name (`SEASON`, `ROAD TO THE SHOW`, `FRANCHISE`, `POSTSEASON`, `ROSTER`, `AI_SLIDERS`... | C |
| `0x70004de1d8` | `SaveUtil` slot 11: gates on `f_7000d74ba4` and returns 1 on its fast path after `f_7000d76790` | C |
| `0x70004de238` | slot 12: same `f_7000d74ba4` check, then runs `f_7000d76790` with selector 2 and `x1` = 0 | C |
| `0x70004de290` | formats transaction text with `%s` and `%s` `%s`, calls `f_70008a78ac` | I |
| `0x70004de4f4` | resolves via `f_7000aa60e4` then calls `f_70005e6830` | I |
| `0x70004de568` | resolves via `f_7000aa60e4`, `f_70005e69d0`, calls `f_70004de764` | I |
| `0x70004de5e0` | tail-call thunk into `f_70004de5f0`, the `IS_DELETE_MODE` file-entry writer | C |
| `0x70004de5f0` | file entry slot 160: writes the `MODE_INX`/`IS_DELETE_MODE`/`FILE_`* descriptor, zeroes `+0x118`/+0... | C |
| `0x70004de740` | vtable `0x700217f490` slot 6 wrapper that calls `f_70004de764`, the strcmp name lookup | C |
| `0x70004de764` | matches name with strcmp among `f_7000df0e34` results | I |
| `0x70004dea7c` | constructor: vtable from `+0xb10`, `ST32[+0x98]`=0, memset fields | I |
| `0x70004deb5c` | slot 5: calls `f_70007df4d0` and the `+0x70` virtual, then clears `+0xcc` and the indexed byte at [`x19`+`x8`] | I |
| `0x70004debd4` | looks up object at `+0xea0` by id 5 via `f_7001340950` | I |
| `0x70004dec08` | returns 1 when the state word at `+0xc8` equals 3 | I |
| `0x70004dec18` | validates 16-bit field at `+0x9d50` via `f_70008bb110` | I |
| `0x70004dec80` | reads byte `+0x9d51`, tests it against 4 and low 2 bits | I |
| `0x70004ded20` | state step on byte `+0x9d51` then virtual dispatch | I |
| `0x70004deda8` | vtable slot 4 of `SaveUtil` (`0x700217f3f8`): returns the label pointer at this`+0x7a6` | C |
| `0x70004dedb4` | slot 10: fills a `0x20`-byte view with the `+0x718+0x10` pointer and the `+0xb78` value | I |
| `0x70004dedd8` | deleting destructor of vtable `0x700217f510`: tail-calls operator delete | C |
| `0x70004deddc` | vtable `0x700217f510` slot 2: same `+0x18` bound compare as `0x70004d7a5c`, then tail `f_700089b3c0` | I |
| `0x70004dee68` | vtable `0x700217f510` slot 3: `x1` null and `+0xc0` checks, then indirect dispatch through `x1` | I |
| `0x70004deeb8` | vtable `0x700217f510` slot 4: returns `LD64[x0 + 0x18]` | I |
| `0x70004deec0` | vtable `0x700217f510` slot 5: returns constant 1 | I |
| `0x70004deec8` | deleting destructor of vtable `0x700217f550`: tail-calls operator delete | C |
| `0x70004deecc` | virtual thunk of vtable `0x700217f550`: dispatches the `x2` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004deee8` | vtable `0x700217f578` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x70004def0c` | virtual thunk of vtable `0x700217f578`: dispatches the `x4` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004def28` | sets state `+0xc8`=3 and calls `f_7000d7e040` with 2 | I |
| `0x70004def60` | sets state `+0xc8`=1 and calls `f_7000d7e040` with 0 | I |
| `0x70004def98` | save-name dialog: `f_7000d7d984` then `f_7000699b8c` | I |
| `0x70004df160` | if `+0xcf` set, runs `f_7000d76790` and `f_7000699b8c` dialog | I |
| `0x70004df300` | dialog flow: `f_7000d7d984` then `f_70007accbc` and `f_70007ad8bc` | I |
| `0x70004df4fc` | if `+0xcf` set, opens message via `f_70007accbc`, returns 1 | I |
| `0x70004df634` | sets `+0xc8`=1, clears `+0xcd`, calls `f_7000d7d984` | I |
| `0x70004df6ac` | parses atoi string then `f_7000d7d984`, validated by `f_70008bb110` | I |
| `0x70004df780` | atoi then sign-extends the low 16 bits, calls `f_7000d7d984` | I |
| `0x70004df870` | parses atoi string then tail `f_70004dd92c` | I |
| `0x70004df8d0` | progress-popup controller: shows and hides the popup and runs the thread-local init `f_7001c1fc00`... | C |
| `0x70004dfaf8` | queues a save-data operation: touches `+0x19f10`/`+0x19d58`, allocates a task and calls `f_7000d7e620` | C |
| `0x70004dfc58` | `SaveUtil` teardown body: installs the vtable from `+0xaa0`, releases the `+0xa98` list and tails f_700... | C |
| `0x70004dfd00` | destructor: calls `f_70004dfc58` then frees this | I |
| `0x70004dfd30` | formats a save file's size ("`%d bytes`", "`%0.2f KB`", "`%0.2f MB`") and its ctime timestamp int... | C |
| `0x70004dff84` | slot 13: follows the object at `+0xea0`, asks `f_7001340950` for kind 5, then runs `f_7000d7d984` | I |
| `0x70004e00d4` | memcmp/memcpy of `0xce40`-byte block at `+0xd0` under lock | I |
| `0x70004e02c4` | clears dword at `+0x9d55` then calls `f_70004e04a4` on `+0x19d58` | I |
| `0x70004e02e0` | setter: stores `x1` at this`+0x19d54` (`x8` = `0x9d54` with bit 16 forced on) | I |
| `0x70004e02f0` | tail-calls `f_70004e04a4` on the `+0x19d58` sub-object with selector 2 or 3 taken from the low bit of `x1` | I |
| `0x70004e0308` | slot 14 twin of `f_70004dff84`: resolves `+0xea0`, asks `f_7001340950` for kind 5 and takes the alterna... | I |
| `0x70004e03a4` | slot 11: sets the state word `+0xc8` to 2 and clears the 2-byte field at `+0xcd` after `f_7000d7d984` | I |
| `0x70004e042c` | slot 12: also sets `+0xc8` = 2, but tests `f_7000d74ba4` first and then `f_7000d7d984` | I |
| `0x70004e04a4` | locks and walks list at `+0xe20`, tail `f_7000573d04` | I |
| `0x70004e0630` | locks and walks list at `+0xe20`, returns found node | I |
| `0x70004e07e0` | allocates `0x188`-byte node into `+0xe20` list under lock | I |
| `0x70004e0958` | vtable slot 4 of `0x700217f7f0`: returns the label pointer at this`+0x7a6` | C |
| `0x70004e0964` | slot 10: fills a `0x20`-byte view with the `+0x718+0x10` pointer and the `+0xae8` value | I |
| `0x70004e0988` | deleting destructor of vtable `0x700217f880`: tail-calls operator delete | C |
| `0x70004e098c` | vtable `0x700217f880` slot 2: `+0x18` bound compare, then tail `f_700089b3c0` with stride `0x18` | I |
| `0x70004e0a18` | vtable `0x700217f880` slot 3: `x1` null and `+0xc0` checks, then indirect dispatch through `x1` | I |
| `0x70004e0a68` | vtable `0x700217f880` slot 4: returns `LD64[x0 + 0x18]` | I |
| `0x70004e0a70` | vtable `0x700217f880` slot 5: returns constant 1 | I |
| `0x70004e0a78` | vtable `0x700217f8c0` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x70004e0a9c` | virtual thunk of vtable `0x700217f8c0`: dispatches the `x4` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004e0ab8` | deleting destructor of vtable `0x700217f8e8`: tail-calls operator delete | C |
| `0x70004e0abc` | slot 2: compares `+0x18` with `x3` and tails `f_700089ae80` with element size `0x20` and `x1`'s `+0xc0` pointer | I |
| `0x70004e0b24` | slot 3: indexes the element at (`x3` << 4) and calls `f_700089b160` with the `+0xaf8` table | I |
| `0x70004e0b74` | vtable `0x700217f8e8` slot 4: returns `LD64[x0 + 0x18]` | I |
| `0x70004e0b7c` | vtable `0x700217f8e8` slot 5: returns constant 3 rather than 1 | I |
| `0x70004e0b84` | vtable `0x700217f928` slot 1: tail-call only, jumps straight to `f_70008b8530` | I |
| `0x70004e0b88` | virtual thunk of vtable `0x700217f928`: dispatches the `x1` slot after the `[x0+0x18]`>>1 adjustment | I |
| `0x70004e0ba4` | slot 3 equality test: compares the `+0x8` pointers and the `+0x10` value pairs, returns 1 when they m... | I |
| `0x70004e0be4` | vtable `0x700217f958` slot 1: spills this on the stack and calls `f_7001541118` | I |
| `0x70004e0c08` | virtual thunk of vtable `0x700217f958`: dispatches the `x3` slot after the `[x0+0x18]`>>1 adjustment | I |
| `0x70004e0c24` | slot 3: allocates a `0x20`-byte node, installs the vtable at `+0x948+0x10` and copies `+0x8`/`+0x10` | I |
| `0x70004e0c68` | slot 4 equality test in vtable `0x700217f958`: `+0x8` pointer then the `+0x10` value pair | I |
| `0x70004e0ca8` | vtable `0x700217f990` slot 1: spills this on the stack and calls `f_7001541118` | I |
| `0x70004e0ccc` | virtual thunk of vtable `0x700217f990`: dispatches the `x1` slot after the `[x0+0x18]`>>1 adjustment | I |
| `0x70004e0ce8` | slot 3: `0x20`-byte node with the vtable at `+0x980+0x10` and copies of the `+0x8`/`+0x10` pair | I |
| `0x70004e0d2c` | slot 4 equality test in vtable `0x700217f990`: `+0x8` pointer then the `+0x10` value pair | I |
| `0x70004e0d6c` | vtable `0x700217f9c8` slot 1: spills this on the stack and calls `f_7001541118` | I |
| `0x70004e0d90` | virtual thunk of vtable `0x700217f9c8`: dispatches the `x2` slot after the `[x0+0x18]`>>1 adjustment | I |
| `0x70004e0dac` | slot 3: `0x20`-byte node with the vtable at `+0x9b8+0x10` and copies of the `+0x8`/`+0x10` pair | I |
| `0x70004e0df0` | slot 4 equality test in vtable `0x700217f9c8`: `+0x8` pointer then the `+0x10` value pair | I |
| `0x70004e0e30` | vtable `0x700217fa00` slot 1: spills this on the stack and calls `f_7001541118` | I |
| `0x70004e0e54` | thunk: masks `x1` to one bit and dispatches the `x2` slot after the this-adjustment | I |
| `0x70004e0e74` | slot 3: `0x20`-byte node with the vtable at `+0x9f0+0x10` and copies of the `+0x8`/`+0x10` pair | I |
| `0x70004e0eb8` | slot 4 equality test in vtable `0x700217fa00`: `+0x8` pointer then the `+0x10` value pair | I |
| `0x70004e0ef8` | rebuilds widget from `+0x6c0` data, memsets scratch space | I |
| `0x70004e1254` | sends message `0x25c` via `f_70005e6b40` reading counter at `+0xba8` | I |
| `0x70004e134c` | sends message `0x25a` with byte `+0x9e0`, checks `+0xa8` | I |
| `0x70004e1394` | clears the byte at `+0xa8` and returns 0 | I |
| `0x70004e13a0` | sets the byte at `+0xa8` to 1 and returns 0 | I |
| `0x70004e13b0` | returns 1 when the byte at `+0xa8` is zero | I |
| `0x70004e13c0` | raw getter for the `+0xa8` byte | I |
| `0x70004e13c8` | tests counter at `+0xb28` for the value -1 | I |
| `0x70004e13e0` | compares flag `+0x44` of `+0x6c0` object with byte at *(`x9+0x48`) | I |
| `0x70004e1488` | duplicate raw getter for the `+0xa8` byte, same 8-byte body as `0x70004e13c0` | I |
| `0x70004e1490` | looks up `TeamTab` in the `+0x98` table and masks the found entry's `+0x26` word with `0x3f` | C |
| `0x70004e1500` | returns the byte at `+0x9e0` (9 lines, two trap sites behind the load) | I |
| `0x70004e1510` | bullpen pitcher-removal handler gated on the `+0x9e0` flag; walks the `+0x5e0` list and calls f_7000d... | C |
| `0x70004e1820` | releases object at `+0x778` via `f_7000f343f4`, then `f_70005e85a0` | I |
| `0x70004e1958` | if pointer `+0xaa8` non-null, calls `f_7000f32490` with `0x64` | I |
| `0x70004e1984` | checks the `+0xbd04` flag and raises the `SimManagerExitScreen` confirm when it is set | C |
| `0x70004e1a68` | queries keys 1 and 7, stores result at `+0x9d8` | I |
| `0x70004e1b08` | calls `f_70004e5cf4` and returns 0 | I |
| `0x70004e1b20` | returns counter `+0xcc` minus 1 when below 8, else 0 | I |
| `0x70004e1b34` | if `+0xd0` within [0,`+0xcc`), calls `f_70008bb1a0` | I |
| `0x70004e1b68` | validates via `f_70008bb110` and sends when counter `+0xb28` != -1 | I |
| `0x70004e1c70` | clears flag `+0x9e1`, returns 1 if it was set | I |
| `0x70004e1c8c` | validates 16-bit field via `f_70008bb110` when argument non-null | I |
| `0x70004e1cfc` | sets `+0x9f8`=`0x101`, `+0x9e8`=1, sends message `0x257` | I |
| `0x70004e1d3c` | sets counter `+0xba8` to 5, clears `+0x9f9`, message `0xb4` | I |
| `0x70004e1d88` | clears struct `+0x9fc`..`+0xa14` then calls `f_70017a0b4c` | I |
| `0x70004e1e00` | queries `f_70008898c4` then `f_7000d543b4` and `f_70004e7b18` | I |
| `0x70004e20c0` | in-game management menu: builds `Pinch Hitter`/`Pitching Change`/`Simulate to End of Game` entrie... | C |
| `0x70004e2544` | if state `+0x788`==3, clears `+0x778`/`+0x780`, returns `+0xe4` | I |
| `0x70004e258c` | returns the byte at `+0xf0` | I |
| `0x70004e2594` | atoi argument into byte `+0x9fc` | I |
| `0x70004e25e4` | atoi argument then clears byte `+0x9fc` | I |
| `0x70004e2630` | atoi argument then returns dword `+0xa00` | I |
| `0x70004e2678` | atoi argument then returns whether the field is non-zero | I |
| `0x70004e26c8` | atoi argument then returns byte `+0xa10` | I |
| `0x70004e2710` | atoi argument then returns byte `+0xa14` | I |
| `0x70004e2758` | bounds-checked lookup in dword table `+0xac` by index `+0xcc` | I |
| `0x70004e2788` | compares count at `+0xbcf8`, decrements counter `+0x9e4` | I |
| `0x70004e27b4` | indexes 16-bit table at `+0xbcf8` by counter `+0x9e4` | I |
| `0x70004e2808` | resolves a lineup slot by strcmp (`BATTER`/`PITCHER`/`BENCH`/`BULLPEN`/`LINEUP`) and returns the... | C |
| `0x70004e293c` | defensive-substitution validation: strcmp `DefensiveSub`, then reports the cannot-be-replaced tex... | C |
| `0x70004e2af8` | resolves position name via `f_70004e712c`, default `NONE` | C |
| `0x70004e2bc0` | returns 1 when the word at `+0x914` equals 5 | I |
| `0x70004e2bd0` | selects `PlayerCard` widget by kind 2, calls `f_70004d7550`/`f_70004d76d0` | C |
| `0x70004e2cb4` | opens `BoxScore` panel, reads `LD32[+0xc]` of handle `+0xda0` | C |
| `0x70004e2d00` | if pointer `+0xa18` set, walks it via `f_700088e520` and `f_700086dadc` | I |
| `0x70004e2d50` | tail-call thunk into `f_70004e2d60`, the `PLAYER_IN_ORDER` lineup table writer | C |
| `0x70004e2d60` | lineup table slot 161: fills `PLAYER_AT_POS`/`PLAYER_IN_ORDER` entries at `+0x5e8` and zeroes `+0x52`... | C |
| `0x70004e3328` | vtable slot 8 of `SportscastManager`: wrapper that calls `f_70004e334c` | C |
| `0x70004e334c` | large update loop over list, dispatches `f_700181a6bc`/`f_700181c83c` | I |
| `0x70004e40d8` | constructor: operator new, vtable, `ST32[+0x788]`=0, tail `f_70007e10f0` | I |
| `0x70004e438c` | map-mode dispatcher: modes 3 and 2 run the `SimManagerExitScreen` and `GameOver` paths and return 1 | C |
| `0x70004e4440` | `SportscastManager` base destructor: installs the vtable from `+0xbc8`, releases the `+0xa0` child, tai... | C |
| `0x70004e4484` | destructor: calls `f_70004e4440` then frees this | I |
| `0x70004e44a8` | slot 6 setup: stores itself into the `+0xbb8` slot, links the manager at `+0x9d0` and zeroes `+0xd4` | C |
| `0x70004e47f0` | clears field `+0xa1a8` of object `+0x9d0`, memsets members | I |
| `0x70004e4988` | copies string of length from `+0xa20` object with memcpy | I |
| `0x70004e4a2c` | updates widget `+0xbb8`, copies byte `+0x9f9` to `+0xa14` | I |
| `0x70004e4ae8` | compares argument with 3, reads byte `+0x9e2` of widget `+0xbb8` | I |
| `0x70004e4b68` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x70004e4b6c` | runner animation step: sprintf `AnimateRunner_%d`, compares the `+0xec` index with the `+0xbcfe` tabl... | C |
| `0x70004e4db4` | empty stub, 5 lines: no operations and no callers | I |
| `0x70004e4db8` | returns the byte at `+0x9e2` of the object reached through the `+0x58` field | I |
| `0x70004e4dcc` | reads dword `+0xbcf4` of object `+0x9d0`, calls `f_70017a0c80` | I |
| `0x70004e4e40` | stores 5 at `+0x9d8` of widget `+0xbb8` | I |
| `0x70004e4e58` | tail `f_70004e5000` on pointer at this`+0x58` | I |
| `0x70004e4e68` | empty function, 5 lines: four-byte body with nothing in it | I |
| `0x70004e4e6c` | second adjacent empty stub, 5 lines: four-byte body, no operations | I |
| `0x70004e4e70` | queries input `0x25` via `f_70018688e4`, calls `f_70013402e0` | I |
| `0x70004e4ec8` | empty stub, 5 lines: no operations (the third of this adjacent group) | I |
| `0x70004e4ecc` | sends message `0x118` with three bytes and two dwords | I |
| `0x70004e4f08` | sends message `0x114` with a two-byte payload | I |
| `0x70004e4f40` | tail `f_7000dced40` on dword table entry `+0x978[x0]` | I |
| `0x70004e4f50` | packs four stack arguments and calls `f_70005e6b40` with selector `0x115` | I |
| `0x70004e4f8c` | packs two byte arguments and calls `f_70005e6b40` with selector `0x259` | I |
| `0x70004e4fc0` | packs three arguments and calls `f_70005e6b40` with selector `0x117` | I |
| `0x70004e5000` | inning-over update: sprintf's the text and calls `f_7000886f2c`/`f_700088717c` to advance the half-in... | C |
| `0x70004e5900` | memsets then calls layout helpers `f_700184e4bc` and `f_700183e8e0` for `UpdateInningOver` | I |
| `0x70004e5cf4` | `SwitchMode` handler: tests byte `+0x9e1` then rewrites mode word at `+0xac` | I |
| `0x70004e6350` | builds sub-widget at object`+0x998` and returns 1 on the empty path | I |
| `0x70004e64a0` | releases sub-widget at `+0x998`, calls `f_70017b641c` and layout helpers | I |
| `0x70004e65c4` | compares caller state with `0x1d` and dispatches `UpdateInningOver` cases | I |
| `0x70004e6cd0` | memsets and initialises the panel at object`+0x7d0` | I |
| `0x70004e6f40` | large widget rebuild: memset, layout calls, then `f_70000e3894` and `f_70004e7b18` | I |
| `0x70004e70d4` | mode switch: stores the new mode at `+0xa8`, zeroes `+0xcc`, calls `f_70004e5cf4` and re-textures the... | C |
| `0x70004e712c` | index dispatcher for `x1` up to `0x25`: picks the `game_mode` label (`Franchise`, `RTTS`, `Other`) an... | C |
| `0x70004e7b18` | reads pointer at `+0x9d0` and dispatches the `GameOver` submenu via `f_70004e7be4` | I |
| `0x70004e7be4` | game-over handler: tests the `+0x6c0` clock state and the `+0x44` byte, then runs the `GameOver` sequ... | C |
| `0x70004e7e04` | play-result line builder: picks `Single`/`Runner Out`/N Runs from the `+0x788` result code and form... | C |
| `0x70004e84b0` | sprintf-formats a label and fills a `GameOver` menu entry | I |
| `0x70004e8604` | vtable slot 4 of `SportscastManager`: returns the label pointer at this`+0xb2e` | C |
| `0x70004e8610` | slot 10: fills a `0x20`-byte view with the `+0x718+0x10` pointer and the `+0xc88` value | I |
| `0x70004e8634` | deleting destructor of vtable `0x700217fef0`: tail-calls operator delete | C |
| `0x70004e8638` | vtable `0x700217fef0` slot 2: `+0x18` bound compare, then tail `f_700089b3c0` with stride `0x18` | I |
| `0x70004e86c4` | vtable `0x700217fef0` slot 3: `x1` null and `+0xc0` checks, then indirect dispatch through `x1` | I |
| `0x70004e8714` | vtable `0x700217fef0` slot 4: returns `LD64[x0 + 0x18]` | I |
| `0x70004e871c` | vtable `0x700217fef0` slot 5: returns constant 1 | I |
| `0x70004e8724` | vtable `0x700217ff30` slot 1: calls `f_700088feb8`, then tail-calls `f_70008b8530` | I |
| `0x70004e8748` | virtual thunk of vtable `0x700217ff30`: dispatches the `x4` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004e8764` | deleting destructor of vtable `0x700217ff58`: tail-calls operator delete | C |
| `0x70004e8768` | virtual thunk of vtable `0x700217ff58`: dispatches the `x4` slot after the `[x0+0x20]`>>1 adjustment | I |
| `0x70004e8784` | box-score refresh: compares the `+0xb18` counter with `+0xc64` and rebuilds the panel via `f_70004eb76`... | C |
| `0x70004e8814` | compares bytes at `+0x9d` and `+0x9c` and returns a boolean | I |
| `0x70004e882c` | returns the byte at `+0x9c` | I |
| `0x70004e8834` | when byte `+0x9c` is set, forwards object at `+0x778` to `f_7000f2c344` | I |
| `0x70004e886c` | guards on byte `+0x9c` then calls `f_7000ab0188` and `f_7000aaec58` | I |
| `0x70004e88cc` | strtouls the argument then stores `0x64` into byte at `+0x99` | I |
| `0x70004e8928` | parses argument, compares 3 with the word at `+0xcd0` object`+0x18` | I |
| `0x70004e89b4` | strtouls the argument then stores 0x7 into byte at `+0x9b` | I |
| `0x70004e8a10` | flips the byte flag at `+0x98` between 1 and 0 | I |
| `0x70004e8a28` | writes 1 through the pointer at `+0xb28` | I |
| `0x70004e8a40` | loops `0xa8` times allocating `0x80`-byte entries via `f_70008b84b0` | I |
| `0x70004e8b90` | walks the list at object`+0xda0` comparing entries | I |
| `0x70004e8c60` | `BoxScore` layout: fills rows and rebuilds attributes via `f_70004e8a40` | I |
| `0x70004e9be0` | at-bat summary builder: formats the "`^c%d^%s, %s`" and "`^c%d^ (%s, %d-%d)`" text, 1492 ops elided | C |
| `0x70004eb458` | stores three arguments through pointers at `+0xb30`, `+0xb18`, `+0xb20` | I |
| `0x70004eb480` | assigns or clears the pointer at object`+0x620` | I |
| `0x70004eb494` | clears the pointer at object`+0x620` | I |
| `0x70004eb4a4` | returns the byte at object`+0x628` | I |
| `0x70004eb4b4` | `BoxScore` widget factory: gates on `f_7000aa60e4`, allocates the widget, calls `f_70004eee14` and tail... | C |
| `0x70004eb59c` | variant factory reached through `+0x10`: builds the `BoxScore` widget with the name at `x1+0xf2` | C |
| `0x70004eb660` | third `BoxScore` factory: `f_7000aa60e4` gate, then `f_70004eee14` and tail `f_70007ddf00`, one trap site | C |
| `0x70004eb760` | attribute display builder: walks the equipment attribute values and formats "`^c%d^%d`" into the... | C |
| `0x70004ec9f0` | sibling sportscast builder: the same `"^c%d^"` formats over string pairs, ending with a call to f_7... | C |
| `0x70004edf84` | null-guarded record formatter calling `f_7000480d58` for a coloured label | I |
| `0x70004ee020` | queries setting `0x13` and tests it against 1 and 5 | I |
| `0x70004ee0f0` | reads the list at `+0xda0` and formats a float with %1.2f | C |
| `0x70004ee204` | formats two floats with %1.2f then hands off to `f_70004ee8ac` | C |
| `0x70004ee680` | tail-call thunk into `f_70004ee690`, the `SHOWDATE_TAB` line-score writer | C |
| `0x70004ee690` | line-score table slot 162: fills the `IS_DIVIDER`/`TEXT`/`COL_TEXT` rows at `+0x830`, zeroes `+0x1e8`... | C |
| `0x70004ee888` | vtable slot 8 of `BoxScore`: wrapper that calls `f_70004ee8ac` | C |
| `0x70004ee8ac` | vtable slot 9 update: begins layout with `f_7000df0e34` and walks children | I |
| `0x70004eee14` | `BoxScore` row setup on object`+0x6b40` via `f_7000f36cd8` | I |
| `0x70004eef44` | `BoxScore` slot 6: when the `+0x9c` flag is set runs `f_7000ab1b14`, otherwise `f_7000ab0188`; three trap... | C |
| `0x70004eefb0` | `BoxScore` slot 7 teardown: clears `+0x9d`/`+0x9a` and the `+0xb30` flag, saves `+0xb18`, then the DLViewed... | C |
| `0x70004ef110` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004ef134` | vtable slot 4 of `BoxScore`: returns the label pointer at this`+0xf2` | C |
| `0x70004ef140` | slot 10: fills a `0x20`-byte view with the `+0x718+0x10` pointer and the `+0xb50` value | I |
| `0x70004ef164` | deleting destructor of vtable `0x70021800d8`: tail-calls operator delete | C |
| `0x70004ef168` | vtable `0x70021800d8` slot 2: `+0x18` bound compare, then tail `f_700089b3c0` with stride `0x18` | I |
| `0x70004ef1f4` | range-guarded indirect dispatch: rejects when `LD64[x0+0x18]` <= `x3` or `x1+0xc0` is null, then jumps... | I |
| `0x70004ef244` | returns the pointer field at `+0x18` of the object (vtable `0x70021800d8` slot 4 getter) | I |
| `0x70004ef24c` | returns the constant 1 (vtable `0x70021800d8` slot 5 predicate) | I |
| `0x70004ef254` | 3-slot vtable stub (`0x7002180118` slot 1): calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70004ef278` | this-adjusting vtable thunk (`0x7002180118` slot 2): `x0` = `LD64[x0+0x10]` + (`LD64[x0+0x20]` >> 1), the... | I |
| `0x70004ef294` | builds a help popup: 8-byte operator new, resolves the "`Help`" asset through the `AssetBinder`, fo... | C |
| `0x70004ef4f0` | resets vtable from `+0x290`, unlocks mutex, frees child at `+0x8` | I |
| `0x70004ef550` | destructor: calls `f_70004ef4f0` then frees the object | I |
| `0x70004ef574` | one-shot setup for the player-card widget: sets the `+0x30` latch, makes the virtual call and store... | I |
| `0x70004ef668` | watches flag at `+0x30` and notifies via `f_70004dd520` | I |
| `0x70004ef74c` | clears the `+0x30` latch byte when it is set (vtable `0x7002180140` slot 5) | I |
| `0x70004ef75c` | copies counter `+0x1c` to `+0x18` then calls `f_70004ef668` | I |
| `0x70004ef798` | virtual dispatch: tests `+0x30` then tail-calls slot at `+0x20` | I |
| `0x70004ef818` | creates a `0x28`-byte item and populates the list via `f_70008b84b0` | I |
| `0x70004ef8f8` | snapshots a counter and calls `f_70004ef668`, tolerating a null argument | I |
| `0x70004ef944` | guards on `+0x30` and invokes the child virtual slot at `+0x20` | I |
| `0x70004ef9d4` | applies or clears the help override: guards null `x1`, offsets the name by `+0xfff`/`+0xced`, calls f_7... | C |
| `0x70004efa28` | vtable slot 10: stores `x9` and forwards to `f_70018a38a0` | I |
| `0x70004efa40` | 3-slot vtable stub (`0x70021801a8` slot 1): calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70004efa64` | this-adjusting vtable thunk (`0x70021801a8` slot 2): base plus the half-word offset at `+0x20`, jumps... | I |
| `0x70004efa80` | trampoline that tail-calls `f_70004efa90`, the `TEXTURETEMPLATE_TAB` overlay builder | C |
| `0x70004efa90` | fills the `TEXTURETEMPLATE_TAB` rows (list node `+0x18`/`+0x28`) and tail-calls the UI list builder f... | C |
| `0x70004efb60` | serialises the RTTS `TeamAssociation` record: indexes the `+0x98` byte table by the `+0xb6` selector,... | C |
| `0x70004eff60` | parses an integer argument and stores it via `f_7001819d80` | I |
| `0x70004f0030` | maps byte `+0xb7` in range 2..10 to an index 1..9 | I |
| `0x70004f0050` | reads pointer at `+0x970`, clamps the value and stores it | I |
| `0x70004f037c` | parses argument, validates via `f_700065f168`, returns 2 on mismatch | I |
| `0x70004f0410` | validates a parsed integer through `f_700065feb0` and stores it | I |
| `0x70004f060c` | reads object at `+0x970` and applies the setting via `f_700181a680` | I |
| `0x70004f06b0` | atoi argument then stores the value through `f_700181a678` | I |
| `0x70004f0728` | atoi argument then sets a value compared with byte `+0xb7` | I |
| `0x70004f07a0` | validates a value bounded by `0x1d` from `f_700185c420` | I |
| `0x70004f07dc` | atoi argument then compares it with the byte at `+0xb7` | I |
| `0x70004f084c` | returns the byte flag at `+0x990` of the object (getter through the `x8` base) | I |
| `0x70004f085c` | looks up an entry via `f_7001080700` and dispatches offset 0xb | I |
| `0x70004f08cc` | calls `f_70007c84e8` and returns 0 | I |
| `0x70004f08e4` | guarded static init: acquire, register via `f_70005485d0`, release | C |
| `0x70004f0980` | guarded static init of a second list via `f_70005485d0` | C |
| `0x70004f0a18` | strtouls argument, validates via `f_700065feb0`, stores with `f_7001819d80` | I |
| `0x70004f0b1c` | toggles the byte flag at `+0xb9` between 0 and 1 | I |
| `0x70004f0b34` | returns the byte at `+0xb9` of the object (getter) | I |
| `0x70004f0b3c` | sorts a table with qsort after packing four key constants | I |
| `0x70004f0bd0` | `BootFlowConfig` slot 6: runs `f_70007df4cc` and, when the `+0x990` byte is clear, tails `f_70007b01c0` | C |
| `0x70004f0bfc` | forwards to the base widget method `f_70007df4d0` (`BootFlowConfig` slot 7 trampoline) | I |
| `0x70004f0c00` | reads the first-boot answers (`favorite_team`, `gameplay_style`, `difficulty`,... | C |
| `0x70004f1114` | `BootFlowConfig` activation path (pause menu activated): resolves the `+0xf18` object and runs the wi... | C |
| `0x70004f1678` | pause-menu-deactivated path: applies the team and difficulty settings and saves the defaults | C |
| `0x70004f17e8` | `BootFlowConfig` slot 8: forwards to its own builder `f_70004f180c` | C |
| `0x70004f180c` | vtable slot 9 update: layout begin, `f_70004a17fc`, layout end | I |
| `0x70004f19f0` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004f1a14` | returns the widget name pointer `x0+0xb42` (`BootFlowConfig` slot 4) | C |
| `0x70004f1a20` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0xaf8]`} into the 3-word result at `x8` | I |
| `0x70004f1a44` | operator-delete thunk (vtable `0x7002180400` slot 1): tails `f_70005b19d0` so the storage is freed | C |
| `0x70004f1a48` | bounds-checked element accessor: rejects `LD64[x0+0x18]` <= `x3`, else tails `f_700089b3c0` | I |
| `0x70004f1ad4` | range-guarded indirect dispatch (vtable `0x7002180400` slot 3): `+0x18`/`x3` and `+0xc0` checks, then jum... | I |
| `0x70004f1b24` | returns the `+0x18` pointer field (vtable `0x7002180400` slot 4 getter) | I |
| `0x70004f1b2c` | returns the constant 1 (vtable `0x7002180400` slot 5 predicate) | I |
| `0x70004f1b34` | 3-slot vtable stub (`0x7002180440` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004f1b58` | this-adjusting vtable thunk (`0x7002180440` slot 2): `x0` = base + (`LD64[x0+0x20]` >> 1), jumps slot `x4` | I |
| `0x70004f1b74` | checks `f_700066cdf0` and `f_700183ac6c` and returns a boolean | I |
| `0x70004f1bd4` | parses an integer argument with atoi and returns it | I |
| `0x70004f1c20` | drives the `TOKEN_PROGRESS_FILL` bar: reads the `+0x918` count and `+0xf7a` flag, calls `f_700044018c`... | C |
| `0x70004f1cb8` | plays the token-earned tally: caches `TOKEN_PROGRESS_FILL`/`TOKEN_PROGRESS_END` and runs the... | C |
| `0x70004f1e7c` | resolves name `0xd06` under pointer `+0x6c0` then calls `f_7000405808` | I |
| `0x70004f1f60` | trampoline to `f_70004f1f70`, the `SHOW_TOKENS_TALLY_PREV` row builder | C |
| `0x70004f1f70` | fills the points/tokens tally panel rows (`0x480`-byte block, slot 164) and tails the UI list build... | C |
| `0x70004f23e4` | `PostGameProgression` slot 8: forwards to its own builder `f_70004f2408` | C |
| `0x70004f2408` | vtable slot 9 update: layout plus two entry lookups via `f_700045dd24` | I |
| `0x70004f2a1c` | looks up a named entry with `f_700045dd24` and tests it | I |
| `0x70004f2a7c` | resolves a named entry via `f_700045dd24` and `f_700045dde0` | I |
| `0x70004f2ae4` | ten-way switch on `f_70004205e4` result selecting a message | I |
| `0x70004f2b28` | renders a percentage label: formats the "`%d%%`" text with sprintf and hands it to the row via f_... | C |
| `0x70004f2c28` | constructor: clears `+0x98` and `+0x1a5` then tail `f_70007df4d0` | I |
| `0x70004f2c6c` | `PostGameProgression` refresh (slot 6): calls `f_70007df4cc` then the line builders `f_70004f2d80` and... | C |
| `0x70004f2d80` | builds one post-game comparison line ("`%d for %d`"): clears the `+0xa5`/`+0x100` bytes and formats b... | C |
| `0x70004f3124` | builds the innings-pitched line ("`%d.%d IP`"): clears `+0xa3`/`+0x2a5`/`+0x3a5` then formats the outs-... | C |
| `0x70004f3378` | `PostGameProgression` slot 7: calls `f_7000413844` with `x1`, restores `x1` and tail-calls `f_70007df4d0` | I |
| `0x70004f33a4` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004f33c8` | returns the widget name pointer `x0+0xad8` (`PostGameProgression` slot 4) | C |
| `0x70004f33d4` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x770]`} into the result at `x8` | I |
| `0x70004f33f8` | operator-delete thunk (vtable `0x7002180548` slot 1): tails `f_70005b19d0` | C |
| `0x70004f33fc` | bounds-checked element accessor for vtable `0x7002180548`: guards `+0x18` against `x3`, tails `f_700089b3c0` | I |
| `0x70004f3488` | range-guarded indirect dispatch (vtable `0x7002180548` slot 3) through the pointer at `x1+0xc0` | I |
| `0x70004f34d8` | returns the `+0x18` pointer field (vtable `0x7002180548` slot 4 getter) | I |
| `0x70004f34e0` | returns the constant 1 (vtable `0x7002180548` slot 5 predicate) | I |
| `0x70004f34e8` | 3-slot vtable stub (`0x7002180588` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004f350c` | this-adjusting thunk with two trap sites (`0x7002180588` slot 2): base plus half offset, jumps slot `x4` | I |
| `0x70004f3530` | builds the box-score lines: walks the `+0x98` list and adds each row via `AddBattingListItem` /... | C |
| `0x70004f3b70` | trampoline to `f_70004f3b80`, the `PITCHING_LIST_TYPE` row builder | C |
| `0x70004f3b80` | fills the pitching stat rows (`x11` = 1, `0xc0` bytes at `+0xe80`) with `PITCHING_LABEL`/... | C |
| `0x70004f3c64` | `AmateurGameStats` slot 6: caches the list bounds (`+0x98` to `+0xa0`, `+0xb0` to `+0xb8`) and calls f_7000... | C |
| `0x70004f3c94` | `AmateurGameStats` slot 7: re-caches the `+0x98`/`+0xb0` list bounds then tails `f_70007df4d0` | I |
| `0x70004f3ca8` | `AmateurGameStats` slot 8: forwards to its own stat-table builder `f_70004f3ccc` | C |
| `0x70004f3ccc` | `AmateurGameStats` slot 9: lays out the stat table rows (`f_7000df0e34`/`f_7000df0aa0`) and formats the... | C |
| `0x70004f4110` | copies a label with strncpy and duplicates count-1 entries | I |
| `0x70004f4188` | `AmateurGameStats` slot 0 destructor: resets the vtable from `+0x5d0`, frees the `+0xb0` list, tails f_... | I |
| `0x70004f41d8` | destructor: sets vtable from `+0x5d0`, frees list at `+0xb0` | I |
| `0x70004f4230` | returns the widget name pointer `x0+0x7d` (`AmateurGameStats` slot 4) | C |
| `0x70004f423c` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x5d8]`} into the result at `x8` | I |
| `0x70004f4260` | operator-delete thunk (vtable `0x7002180630` slot 1): tails `f_70005b19d0` | C |
| `0x70004f4264` | bounds-checked element accessor (vtable `0x7002180630`): guards `+0x18` against `x3` then tails f_70008... | I |
| `0x70004f42f0` | range-guarded indirect dispatch (vtable `0x7002180630` slot 3) via `x1`'s `+0xc0` entry | I |
| `0x70004f4340` | returns the `+0x18` pointer field (vtable `0x7002180630` slot 4 getter) | I |
| `0x70004f4348` | returns the constant 1 (vtable `0x7002180630` slot 5 predicate) | I |
| `0x70004f4350` | 3-slot vtable stub (`0x7002180670` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004f4374` | this-adjusting thunk (`0x7002180670` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004f4390` | `std::vector` growth guard: raises length_error for the oversized request at `x0+0x4c0` then tails f_... | C |
| `0x70004f43a4` | maps value at `+0x98` in `0x87`..`0x9a` to 1 or 2 | I |
| `0x70004f43dc` | sets `+0x98` from the list at `+0xa8`/`+0xb0` | I |
| `0x70004f444c` | calls `f_70008bb110` for a 16-bit id then loads `+0xb8` | I |
| `0x70004f44a0` | trampoline to `f_70004f44b0`, the `TEAM_LIST_COUNT` row builder | C |
| `0x70004f44b0` | fills the team list rows (`x11` = 3, `0x80` bytes at `+0xf30`) with `TEAM`/`COLLEGE_INDEX` and tails f_... | C |
| `0x70004f4568` | Celebration slot 8: forwards to its own builder `f_70004f458c` | C |
| `0x70004f458c` | vtable slot 9 layout pass: begin, children, end | I |
| `0x70004f46c0` | slot 6 rebuild: frees children then tail-calls `f_70007df4d0` | I |
| `0x70004f4a78` | Celebration slot 7 trampoline: tails the base widget method `f_70007df4d0` (one trap site) | I |
| `0x70004f4a80` | slot 0 destructor: vtable from `+0x6d8`, frees child at `+0xb8` | I |
| `0x70004f4b20` | slot 1 destructor: releases child at `+0xb8` then tail `f_70004f4d34` | I |
| `0x70004f4bc0` | returns the widget name pointer `x0+0x9f5` (`Celebration` slot 4) | C |
| `0x70004f4bcc` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x6e0]`} into the result at `x8` | I |
| `0x70004f4bf0` | operator-delete thunk (vtable `0x7002180748` slot 1): tails `f_70005b19d0` | C |
| `0x70004f4bf4` | bounds-checked element accessor (vtable `0x7002180748`): `+0x18` against `x3`, then tail `f_700089b3c0` | I |
| `0x70004f4c80` | range-guarded indirect dispatch (vtable `0x7002180748` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004f4cd0` | returns the `+0x18` pointer field (vtable `0x7002180748` slot 4 getter) | I |
| `0x70004f4cd8` | returns the constant 1 (vtable `0x7002180748` slot 5 predicate) | I |
| `0x70004f4ce0` | 3-slot vtable stub (`0x7002180788` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004f4d04` | this-adjusting thunk (`0x7002180788` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004f4d20` | second `std::vector` growth guard (Celebration list): length_error on the `+0x4c0` size then tails f_... | C |
| `0x70004f4d34` | queries setting `0x13`, when equal 4 resolves name `0xd06` | I |
| `0x70004f4d88` | clamps `+0x98` between 1 and 2 then calls `f_70004f54c0` | I |
| `0x70004f4dc0` | trampoline to `f_70004f4dd0`, the `MLB_TEAM_INTEREST_PLAYER` row builder | C |
| `0x70004f4dd0` | fills the team-interest rows (`x11` = 2, from `+0x60`) for `MLB_TEAM_INTEREST_PLAYER` and... | C |
| `0x70004f4f30` | writes the `missions_progress` record: snprintf's each `mission` id with its `is_complete` flag a... | C |
| `0x70004f51d0` | `InterestDetails` slot 8: forwards to its own builder `f_70004f51f4` | C |
| `0x70004f51f4` | slot 9 layout: begin, then `f_70003fece0` and `f_70003fdd74` | I |
| `0x70004f5444` | constructor: vtable from `+0x710` then memset of `0x398` bytes | I |
| `0x70004f5480` | `InterestDetails` slot 6 refresh: build steps `f_70004f54c0` and `f_70004f5698` then tail `f_70004f5a90` | I |
| `0x70004f54c0` | fills the list at `+0x10c0` with strncpy and calls `f_70004f61f0` | I |
| `0x70004f5698` | clears `+0x10c0` and `+0x11cc` then calls builder `f_70004fb1c0` | I |
| `0x70004f5a90` | sorts rows with qsort then formats them via `f_7001843da0` | I |
| `0x70004f5be4` | `InterestDetails` slot 7 trampoline: tails the base widget method `f_70007df4d0` | I |
| `0x70004f5be8` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004f5c0c` | returns the widget name pointer `x0+0x497` (`InterestDetails` slot 4) | C |
| `0x70004f5c18` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x718]`} into the result at `x8` | I |
| `0x70004f5c3c` | operator-delete thunk (vtable `0x7002180860` slot 1): tails `f_70005b19d0` | C |
| `0x70004f5c40` | bounds-checked element accessor (vtable `0x7002180860`): `+0x18` against `x3`, tail `f_700089b3c0` | I |
| `0x70004f5ccc` | range-guarded indirect dispatch (vtable `0x7002180860` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004f5d1c` | returns the `+0x18` pointer field (vtable `0x7002180860` slot 4 getter) | I |
| `0x70004f5d24` | returns the constant 1 (vtable `0x7002180860` slot 5 predicate) | I |
| `0x70004f5d2c` | 3-slot vtable stub (`0x70021808a0` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004f5d50` | this-adjusting thunk (`0x70021808a0` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004f5d6c` | operator-delete thunk for the basic_string helper (vtable `0x70021808c8` slot 1): tails `f_70005b19d0` | C |
| `0x70004f5d70` | basic_string slot 2: bounds check on `+0x18` then a strlen/memmove copy of the string through f_700... | C |
| `0x70004f5fb8` | basic_string slot 3: second copy path, guarded on `+0x18`, copies via `f_70008dc780` and memmove | I |
| `0x70004f6118` | returns the `+0x18` length/pointer field (basic_string slot 4 getter) | I |
| `0x70004f6120` | returns the constant 2 (basic_string slot 5 trait tag) | I |
| `0x70004f6128` | 5-slot helper slot 1: passes the object in `x0` to `f_7001541118` and returns | I |
| `0x70004f614c` | this-adjusting thunk on the `+0x8`/`+0x18` pair (vtable `0x7002180908` slot 2), jumps slot `x4` | I |
| `0x70004f6168` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at `+0x8f8` with the key at `+0x8` | I |
| `0x70004f61ac` | node key comparator: checks `+0x8` equality then the `+0x10` pair, returns 1 when both match | I |
| `0x70004f61f0` | string-keyed table rebuild using strcmp/strcpy and the `f_70004f6f00` family | I |
| `0x70004f6f00` | compares keys with strcmp, copies with strcpy, calls `f_70004f7790` | I |
| `0x70004f71b0` | matches a key with strcmp and copies its label with strcpy | I |
| `0x70004f74e0` | keyed lookup with strcmp then rebuild via `f_70004f71b0` and `f_70004f6f00` | I |
| `0x70004f7790` | strcmp and strcpy key helper for the row rebuild group | I |
| `0x70004f79a0` | large table builder: strcpy rows and call `f_70004f8ca0` and `f_70004f9010` | I |
| `0x70004f8ca0` | copies a row with strcpy then calls `f_70004f9770` | I |
| `0x70004f9010` | reads the 16-bit field `+0x106` and writes a formatted row | I |
| `0x70004f9430` | row dispatcher: strcpy then `f_70004f9010`, `f_70004f9770`, `f_70004f8ca0` | I |
| `0x70004f9770` | reads 16-bit field `+0x108` then calls `f_70004f9010` and strcpy | I |
| `0x70004f9a10` | second table builder mirroring `f_70004f61f0` via the `f_70004fa9d0` family | I |
| `0x70004fa720` | strcpys a row then calls the `f_70004fafb0` comparator | I |
| `0x70004fa9d0` | compares bytes at `+0x104` then copies the label with strcpy | I |
| `0x70004fad00` | row rebuild: strcpy then the `f_70004fa9d0` and `f_70004fafb0` pair | I |
| `0x70004fafb0` | compares byte `+0x104` then calls `f_70004fa9d0` and strcpy | I |
| `0x70004fb1c0` | third table builder using the `f_70004fc190` family and strcpy | I |
| `0x70004fbee0` | strcpys a row then calls the `f_70004fc770` comparator | I |
| `0x70004fc190` | compares words at `+0x106` then strcpys the label | I |
| `0x70004fc4c0` | row rebuild dispatching to `f_70004fc190` and `f_70004fc770` | I |
| `0x70004fc770` | compares word `+0x106` then calls `f_70004fc190` and strcpy | I |
| `0x70004fc97c` | calls `f_70008bb110` for a 16-bit id then tests byte `+0xa5` | I |
| `0x70004fc9bc` | returns 1 when the byte at `+0xa5` is non-zero (bool getter) | I |
| `0x70004fc9cc` | fills a 16-bit out-param via `f_70008bb110` and returns 0 | I |
| `0x70004fca0c` | reads `+0xa7`/`+0xaa` bytes and calls `f_7000414480` on the `+0xab` array | I |
| `0x70004fca5c` | atoi argument then stores it into byte `+0xaa` | I |
| `0x70004fca90` | jump table on byte `+0xaa` (0..3) calling `f_700043db00` | I |
| `0x70004fcb50` | mode handler on `+0xaa`: resolves `0xd06` and calls three update helpers | I |
| `0x70004fcc30` | trampoline to `f_70004fcc40`, the `NUM_PERK_OPTIONS` reward row builder | C |
| `0x70004fcc40` | fills the reward/perk option rows (`x10` = 7, `0x1a0` bytes at `+0x250`) with `REWARD_NAME`/`REWARD_DESC` | C |
| `0x70004fce30` | second `missions_progress` writer: snprintfs `mission` ids and `is_complete` flags, same 186-line... | C |
| `0x70004fd0d0` | serialises one `missions_reward_info` record ("`Missions_Reward_Info`") with snprintf/memcpy, ski... | C |
| `0x70004fd274` | resolves `client_mission_ids`/`popper_item_ids` and appends the matching `item_archetype_id` entr... | C |
| `0x70004fd398` | RTTS_Rewards slot 8: forwards to its own row builder `f_70004fd3bc` | C |
| `0x70004fd3bc` | RTTS_Rewards slot 9: lays out the reward rows, calling the Missions_Reward_Info builder `f_70004fd`... | C |
| `0x70004fd684` | builds one `Missions_Reward_Info` row, switching on the selector byte (0..4) read from the `+0xaf7`... | C |
| `0x70004fd8a8` | maps byte 0..4 to index`+0xf` then tails `f_7000416b40` | I |
| `0x70004fd8ec` | constructor: clears `+0xa3`, `+0xab`, `+0xa7` then tail `f_70007df4cc` | I |
| `0x70004fd938` | RTTS_Rewards slot 6 reset: clears the `+0xa3`/`+0xa5`/`+0xa7` flags, stores `x8` at `+0x98` and tails f_700... | I |
| `0x70004fd950` | RTTS_Rewards slot 7 trampoline: tails the base widget method `f_70007df4d0` | I |
| `0x70004fd954` | jump table on byte `+0xaa` calling `f_7000400f58` | I |
| `0x70004fda10` | resolves name `0xd06` under `+0x760` and calls `f_7000400db4` | I |
| `0x70004fdbd8` | branches on byte `+0xaa` equal to 1 or 3 then calls `f_7000400c94` | I |
| `0x70004fdc70` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004fdc94` | returns the widget name pointer `x0+0xcdc` (`RTTS_Rewards` slot 4) | C |
| `0x70004fdca0` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x930]`} into the result at `x8` | I |
| `0x70004fdcc4` | operator-delete thunk (vtable `0x7002180a98` slot 1): tails `f_70005b19d0` | C |
| `0x70004fdcc8` | bounds-checked element accessor (vtable `0x7002180a98`): `+0x18` against `x3`, tail `f_700089b3c0` | I |
| `0x70004fdd54` | range-guarded indirect dispatch (vtable `0x7002180a98` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004fdda4` | returns the `+0x18` pointer field (vtable `0x7002180a98` slot 4 getter) | I |
| `0x70004fddac` | returns the constant 1 (vtable `0x7002180a98` slot 5 predicate) | I |
| `0x70004fddb4` | 3-slot vtable stub (`0x7002180ad8` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004fddd8` | this-adjusting thunk (`0x7002180ad8` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004fddf4` | operator-delete thunk for the basic_string helper (vtable `0x7002180b00` slot 1): tails `f_70005b19d0` | C |
| `0x70004fddf8` | basic_string slot 2: guarded (`+0x18` vs `x3`) strlen/memmove copy of the string, 584-byte body | C |
| `0x70004fe040` | basic_string slot 3: secondary copy path that calls `f_70008dc780` then the `f_700154104c`/memmove copy | I |
| `0x70004fe1a0` | returns the `+0x18` length/pointer field (basic_string slot 4 getter) | I |
| `0x70004fe1a8` | returns the constant 2 (basic_string slot 5 trait tag) | I |
| `0x70004fe1b0` | 5-slot helper slot 1: passes the object in `x0` to `f_7001541118` and returns | I |
| `0x70004fe1d4` | this-adjusting thunk on the `+0x8`/`+0x18` pair (vtable `0x7002180b40` slot 2), jumps slot `x4` | I |
| `0x70004fe1f0` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at `+0xb30` with the key at `+0x8` | I |
| `0x70004fe234` | node key comparator: `+0x8` equality plus the `+0x10` pair, returns 1 on match (three trap sites) | I |
| `0x70004fe280` | trampoline to `f_70004fe290`, the `COLLEGE_TEAM_IDX` row builder | C |
| `0x70004fe290` | fills the college-team row block (`x11` = 1, `0xa0` bytes at `+0x340`) with `COLLEGE_TEAM_IDX`/... | C |
| `0x70004fe3a0` | `RttsCollegeBracket` slot 8: forwards to its own builder `f_70004fe3c4` | C |
| `0x70004fe3c4` | slot 9 row layout formatting `%d` - `%d` via `f_70004fe690` | C |
| `0x70004fe690` | builds the bracket matchup rows: memsets the row and fills the seed pair rendered as "`%d - %d`" | C |
| `0x70004fe7b4` | constructor: memset `0x240` bytes, vtable from `+0x7c0` | I |
| `0x70004fe7f0` | `RttsCollegeBracket` slot 6: calls `f_70007df4cc` then tails its own builder `f_70004fe820` | I |
| `0x70004fe820` | clears the `0x240`-byte table at `+0x98` and fills it | I |
| `0x70004fe9dc` | `RttsCollegeBracket` slot 7 trampoline: tails the base widget method `f_70007df4d0` | I |
| `0x70004fe9e0` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004fea04` | returns the widget name pointer `x0+0x937` (`RttsCollegeBracket` slot 4) | C |
| `0x70004fea10` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0x7c8]`} into the result at `x8` | I |
| `0x70004fea34` | operator-delete thunk (vtable `0x7002180be0` slot 1): tails `f_70005b19d0` | C |
| `0x70004fea38` | bounds-checked element accessor (vtable `0x7002180be0`): `+0x18` against `x3`, tail `f_700089b3c0` | I |
| `0x70004feac4` | range-guarded indirect dispatch (vtable `0x7002180be0` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004feb14` | returns the `+0x18` pointer field (vtable `0x7002180be0` slot 4 getter) | I |
| `0x70004feb1c` | returns the constant 1 (vtable `0x7002180be0` slot 5 predicate) | I |
| `0x70004feb24` | 3-slot vtable stub (`0x7002180c20` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004feb48` | this-adjusting thunk (`0x7002180c20` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004feb64` | operator-delete thunk for the basic_string helper (vtable `0x7002180c48` slot 1): tails `f_70005b19d0` | C |
| `0x70004feb68` | basic_string slot 2: guarded strlen/memmove copy of the string (584-byte body) | C |
| `0x70004fedb0` | basic_string slot 3: second copy path, calls `f_70008dc780` then the `f_700154104c`/memmove copy | I |
| `0x70004fef10` | returns the `+0x18` length/pointer field (basic_string slot 4 getter) | I |
| `0x70004fef18` | returns the constant 2 (basic_string slot 5 trait tag) | I |
| `0x70004fef20` | 5-slot helper slot 1: passes the object in `x0` to `f_7001541118` and returns | I |
| `0x70004fef44` | this-adjusting thunk on the `+0x8`/`+0x18` pair (vtable `0x7002180c88` slot 2), jumps slot `x4` | I |
| `0x70004fef60` | allocates a `0x20`-byte node with `f_7001541064` and installs the vtable at `+0xc78` | I |
| `0x70004fefa4` | node key comparator: `+0x8` equality plus the `+0x10` pair, returns 1 on match | I |
| `0x70004fefe4` | checks flag at `+0x990` then tails `f_70004ff390` with `0x66` or 2 | I |
| `0x70004ff050` | loads selector 3 into `x1` and tails `f_70004ff390` (the enum/slot case helper) | I |
| `0x70004ff058` | loads selector `0x66` (102) into `x1` and tails `f_70004ff390` | I |
| `0x70004ff060` | loads selector 2 into `x1` and tails `f_70004ff390` | I |
| `0x70004ff068` | checks flag at `+0x990` then tails `f_70004ff390` with `0x1f` or `0x32` | I |
| `0x70004ff0c8` | loads selector `0x28` (40) into `x1` and tails `f_70004ff390` | I |
| `0x70004ff0d0` | loads selector 0xf (15) into `x1` and tails `f_70004ff390` | I |
| `0x70004ff0d8` | loads selector `0x1f` (31) into `x1` and tails `f_70004ff390` | I |
| `0x70004ff0e0` | loads selector `0x32` (50) into `x1` and tails `f_70004ff390` | I |
| `0x70004ff0e8` | clears through `f_70000a8220` then calls update `f_70004ff254` | I |
| `0x70004ff120` | trampoline to `f_70004ff130`, the `RTTS_BASERUNNING` attribute row builder | C |
| `0x70004ff130` | fills the RTTS attribute rows (`x11` = 0xa, `0xe0` bytes at `+0x470`) from `CHK_SET` through... | C |
| `0x70004ff230` | `GameControls` slot 8: forwards to its own builder `f_70004ff254` | C |
| `0x70004ff254` | slot 9 update: layout, setting `0x13` test, `f_70004ff390` | I |
| `0x70004ff390` | stores an option id via `f_7001819d80` after testing byte at `+0x48` | I |
| `0x70004ff494` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x70004ff4b8` | returns the widget name pointer `x0+0x4b3` (`GameControls` slot 4) | C |
| `0x70004ff4c4` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0xf28]`} into the result at `x8` | I |
| `0x70004ff4e8` | operator-delete thunk (vtable `0x7002180e18` slot 1): tails `f_70005b19d0` | C |
| `0x70004ff4ec` | bounds-checked element accessor (vtable `0x7002180e18`): `+0x18` against `x3`, tail `f_700089b3c0` | I |
| `0x70004ff578` | range-guarded indirect dispatch (vtable `0x7002180e18` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004ff5c8` | returns the `+0x18` pointer field (vtable `0x7002180e18` slot 4 getter) | I |
| `0x70004ff5d0` | returns the constant 1 (vtable `0x7002180e18` slot 5 predicate) | I |
| `0x70004ff5d8` | 3-slot vtable stub (`0x7002180e58` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004ff5fc` | this-adjusting thunk (`0x7002180e58` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004ff618` | when byte `+0x270` is 0xa, formats `%s` `%s` from `+0x7a8` | C |
| `0x70004ff65c` | reads byte `+0x270` and passes it to `f_700075f080` | I |
| `0x70004ff694` | atoi argument then sets end_date_selected via `f_700075e64c` | C |
| `0x70004ff734` | builds ordinal date text with snprintf using `%s`%dth | C |
| `0x70004ff820` | trampoline to `f_70004ff830`, the `CURRENT_BATTER_TARGET_HRS` row builder | C |
| `0x70004ff830` | fills the game-in-progress situation rows (`x11` = 5, `0x120` bytes at `+0x5c0`) and tails `f_7000df0950` | C |
| `0x70004ff964` | `GameInProgressView` slot 8: forwards to its own builder `f_70004ff988` | C |
| `0x70004ff988` | `GameInProgressView` slot 9: rebuilds the inning rows via `f_7000df0e34`/df0aa0 and formats the ordinal | C |
| `0x70004ffb78` | sets a seven-entry constant table at object`+0x1e4` | I |
| `0x70004ffbe4` | `GameInProgressView` slot 6 init: stores `f_7001824b74`(10) at `+0x270` and `f_700066d17c`'s result at +0... | I |
| `0x70004ffc18` | `GameInProgressView` slot 7 trampoline: tails the base widget method `f_70007df4d0` | I |
| `0x70004ffc1c` | clears the four 16-byte header strings at `x0+0x22c` and snprintf's the "`%s %s`" stat text into them | C |
| `0x70004ffd70` | destructor: calls `f_7000c0d028` then frees the object | I |
| `0x70004ffd94` | returns the widget name pointer `x0+0x71e` (`GameInProgressView` slot 4) | C |
| `0x70004ffda0` | slot 10 pair helper: writes {`LD64[x10+0x718]+0x10`, `LD64[x9+0xf88]`} into the result at `x8` | I |
| `0x70004ffdc4` | operator-delete thunk (vtable `0x7002180f60` slot 1): tails `f_70005b19d0` | C |
| `0x70004ffdc8` | bounds-checked element accessor (vtable `0x7002180f60`): `+0x18` against `x3`, tail `f_700089b3c0` | I |
| `0x70004ffe54` | range-guarded indirect dispatch (vtable `0x7002180f60` slot 3) via `x1`'s `+0xc0` slot | I |
| `0x70004ffea4` | returns the `+0x18` pointer field (vtable `0x7002180f60` slot 4 getter) | I |
| `0x70004ffeac` | returns the constant 1 (vtable `0x7002180f60` slot 5 predicate) | I |
| `0x70004ffeb4` | 3-slot vtable stub (`0x7002180fa0` slot 1): calls `f_700088feb8`, tails `f_70008b8530` | I |
| `0x70004ffed8` | this-adjusting thunk (`0x7002180fa0` slot 2): base plus the `+0x20` half offset, jumps slot `x4` | I |
| `0x70004ffef4` | constructor: zeroes `+0xc0`..`+0xf0`, sets `+0x100` to 0xb | I |
| `0x70004fff40` | two-hop trampoline: tails `f_70004fff50`, itself a trampoline to the `NUM_FILES_DEVICE` row builder | I |
| `0x70004fff50` | trampoline to `f_70004fff60`, the `NUM_FILES_DEVICE`/`NUM_FILES_HOST` file-list builder | C |
| `0x70004fff60` | fills the save-transfer file list rows (`TITLE`/`TIME`/`SIZE`/`TYPE` columns, slot 172) and tails... | C |

</details>
<details>
<summary><code>0x7000500000</code> to <code>0x700053ffff</code> · 559 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70005000f0` | layout pass: begin, `f_7000df0ed0`, end | I |
| `0x70005001ec` | iterates the container at `+0x96d8` with `f_7000d77d64` and `f_7000d7d180` | I |
| `0x70005002ac` | matches a "`DEVICE`"/"`HOST`" name with strcmp and returns the list element found at `x3` | C |
| `0x700050043c` | tests the dword at `+0x96d8` against range 5..7 | I |
| `0x7000500458` | `DebugSaveDataTransfer` slot 8: forwards to its own builder `f_700050047c` | C |
| `0x700050047c` | slot 9 layout plus guarded static init via `f_70005485d0` | I |
| `0x7000500660` | allocates a `0xcb20`-byte object, vtable from `+0xa40`, calls `f_70004ffef4` | I |
| `0x70005006f4` | `DebugSaveDataTransfer` slot 6 reset: zeroes its `0x96d8` field, then refreshes through `f_7001340950`... | C |
| `0x70005007f4` | zeroes the 16-bit field at `x19+0x96dc`, then calls through the object pointer at `x19+0x1a57c` when... | I |
| `0x7000500858` | memsets the large region from `+0x98` up to `+0x19000` | I |
| `0x7000500920` | formats the save-transfer timestamp for display: localtime then strftime with the date format, pr... | C |
| `0x7000500db8` | destructor: calls `f_70007e10f0` then frees the object | I |
| `0x7000500ddc` | returns the address of the widget's save-data-transfer label text at `x0+0x731` | C |
| `0x7000500de8` | fills the out struct at `x8` with a pointer from `+0x718+0x10` and the dereferenced pointer at `+0xa58` | I |
| `0x7000500e0c` | deleting destructor tail: frees the object at `x0` | C |
| `0x7000500e10` | bounds-checked element access: compares the `+0x18` size with `x3`, then tail-calls `f_700089b3c0` with... | I |
| `0x7000500e9c` | virtual dispatch shim: returns early unless `x1` and its `+0xc0` slot are set and the size check passes | I |
| `0x7000500eec` | getter: returns the qword at `x0+0x18` | I |
| `0x7000500ef4` | constant stub returning 1; predicate that always reports true | I |
| `0x7000500efc` | destructor body: releases the member via `f_700088feb8` then tail-calls `f_70008b8530` to free the ob... | I |
| `0x7000500f20` | non-virtual thunk: rebases `x0` onto the `+0x10` subobject plus half the `+0x20` offset, then jumps to... | I |
| `0x7000500f3c` | vtable slot 1 hook: calls `f_7001541118` on the object and returns | I |
| `0x7000500f60` | allocates a `0x20`-byte node, installs the vtable from `+0xe8` and copies the reference at `x19+0x8` in... | I |
| `0x7000500fa4` | non-virtual thunk: rebases `x0` from the `+0x8` base at half the `+0x18` offset, then tail-dispatches v... | I |
| `0x7000500fc0` | equality predicate: compares the `+0x8` pointers and then the 16-byte values at `+0x10`, returning 0... | I |
| `0x7000501000` | operator new node linked into the list at `+0x2f8` | I |
| `0x700050105c` | releases the reference-counted object at `+0x758`, frees at zero | I |
| `0x70005010b8` | parses a string argument with strtoul and copies it with strncpy | I |
| `0x7000501180` | decrements counter `+0xac` and emits a UI item via `f_7000df0950` | I |
| `0x70005011c0` | tail forwarder to the `TRANSITION_MOVIE` event sender `f_70005011d0` | C |
| `0x70005011d0` | fills and sends the `TRANSITION_MOVIE` packet: string constant at `+0x0`, flag at `+0x16`, tail-call... | C |
| `0x7000501284` | initialises a list node: count 1 at `+0x8`, zero `+0x10` and `+0x18` | I |
| `0x70005012d4` | deleting destructor slot 0 of vtable `0x7002181120`: tail-call to `f_70008a6f34` frees the object | I |
| `0x70005012d8` | forwarder one step up the destructor chain: tail-calls `f_70005012d4` | I |
| `0x70005012dc` | indexed container accessor (slot 11): zeroes the out-args, calls `f_7000df0e34` then `f_7000892210` a... | I |
| `0x7000501388` | second indexed accessor over the neighbouring container (slot 12): same zeroed out-args and count... | I |
| `0x700050142c` | constant stub returning 0; predicate that always answers no | I |
| `0x7000501434` | getter: returns element `x1` (stride `0x18`) of the array at `+0x320` | I |
| `0x7000501448` | allocates a `0x28`-byte element for index `x1` of the `+0x320` array and initialises it via `f_70008b84b`... | I |
| `0x70005014e8` | dispatch shim (slot 15): calls the virtual function held by `x2`'s first vtable entry, then tail-ca... | I |
| `0x7000501520` | getter: returns element `x1` (stride `0x18`) of the array at `+0x330` | I |
| `0x7000501534` | allocates a `0x28`-byte element for index `x1` of the `+0x330` array and initialises it via `f_70008b84b0` | I |
| `0x70005015d4` | dispatch shim (slot 18): virtual call through `x2`'s first vtable entry then tail-call `f_70008b8530` | I |
| `0x700050160c` | release path for vtable `0x7002181240`: calls `f_700088feb8` then tail-calls the free routine f_70008... | I |
| `0x7000501630` | non-virtual thunk adding the `+0x10` base and half the `+0x20` offset before the virtual jump to `x4` | I |
| `0x700050164c` | initialises a node then calls `f_70008a6f34` and `f_7000501678` | I |
| `0x7000501678` | constructs the closed-caption state object: installs the vtable from `+0xc00+0x10`, clears the flag... | C |
| `0x7000501758` | tail forwarder to the closed-caption constructor `f_7000501678` | C |
| `0x700050175c` | initialises a `0x202c`-byte object: arg at `+0x2020`, clears flag | I |
| `0x7000501930` | atoi argument then memsets a buffer when it is non-zero | I |
| `0x70005019a0` | atoi argument, branches on dword `+0x2030` equal to 2 | I |
| `0x70005019f0` | closed-caption text handler: reads the caption track pointer at `+0x2020`, strcpy's the cue text to... | C |
| `0x7000501b08` | closed-caption action dispatcher: switches on codes `0x30`, `0x36` and `0x11e` and pushes text through... | C |
| `0x7000501d4c` | refreshes the caption display: loads the enabled byte at `+0x3002` and rebuilds the text with id 0x... | C |
| `0x7000501e7c` | advances the caption line: strncpy/strcat the `CC_Next` text into `CC_Text` when the flag at `+0x2`... | C |
| `0x7000502068` | parses caption text for `SCRIPT` tags with strncmp and feeds the parsed line to the caption renderer | C |
| `0x700050224c` | tail forwarder to the caption refresh `f_7000501d4c` | C |
| `0x7000502250` | tail forwarder to the `MOVIE_CC` message builder `f_7000502260` | C |
| `0x7000502260` | posts the `0x20`-byte `MOVIE_CC` message built from the object at `+0x808` through `f_7000df0950` | C |
| `0x7000502298` | wrapper that calls the `MovieSprite` tick `f_70005022bc` and returns its value | C |
| `0x70005022bc` | `MovieSprite` playback tick: zeroes the args, calls `f_7000df0f50` then walks the sprite list at `+0xc`... | C |
| `0x70005023b4` | constant stub returning 0 for the caption widget's virtual query | I |
| `0x70005023bc` | release path for vtable `0x7002181388`: `f_700088feb8` then tail-call to the free routine `f_70008b8530` | I |
| `0x70005023e0` | non-virtual thunk (one unreachable trap site): rebases `x0` then tail-dispatches vtable entry `x4` | I |
| `0x7000502400` | tail forwarder one step into the attribute-category event chain (`f_7000502410`) | I |
| `0x7000502410` | tail forwarder to the `ATTRIBUTE_CATEGORY` message builder `f_7000502420` | C |
| `0x7000502420` | builds the attribute-category UI payload, writing `MESSAGE`/`DETAIL`/`SIZE`/`TYPE_TAB` fields int... | C |
| `0x7000502890` | render pass calling `f_700183a0b0` and `f_7000658704` between layout calls | I |
| `0x7000502b3c` | links new nodes into the free list at `+0xfb8` | I |
| `0x7000502bb0` | releases the reference-counted object at `+0xbb0` | I |
| `0x7000502c10` | parses a non-negative integer argument with atoi | I |
| `0x7000502ca0` | atoi then rejects a negative value before storing it | I |
| `0x7000502d24` | empty stub returning 0 | H |
| `0x7000502d2c` | empty stub returning 0 | H |
| `0x7000502d34` | scans the list at `+0x218`..`+0x220` for `Exit` entries and tail-calls `f_7000503040` with the outcome | C |
| `0x7000502df8` | indexed list update (slot 11): zeroes the args, calls `f_7000df0e34` then `f_7000502890` and the f_70... | I |
| `0x7000502fc4` | emits UI element `0x274` with three arguments via `f_70005e6830` | I |
| `0x7000503040` | builds a path label with strcpy/sprintf/strcat then calls `f_700089d4e0` | I |
| `0x7000503730` | queues the New Goal Added notification: copies the goal text with strncpy/strcpy and calls f_7000... | C |
| `0x7000503884` | queues the `Goal Complete` notification through the same queue helper `f_7000503f80` | C |
| `0x70005039dc` | queues the `Message Received` notification entry with strncpy/strcpy and `f_7000503f80` | C |
| `0x7000503b0c` | dispatches ids `0x274`..`0x276` to Goal Complete, Message Received, New Goal | C |
| `0x7000503b60` | slot 0 destructor: vtable from `+0xfc0`, frees via `f_70008a6f34` | I |
| `0x7000503bd8` | slot 1 destructor: restores vtable `+0xfc0` and frees children | I |
| `0x7000503c50` | getter: returns element `x1` (stride `0x18`) of the array at `+0x10` | I |
| `0x7000503c64` | allocates and initialises the `0x28`-byte element at `+0x10`[`x1`*`0x18`] through `f_70008b84b0` and f_7000... | I |
| `0x7000503d04` | dispatch shim (slot 15): virtual call through `x2`'s first vtable entry then tail-call `f_70008b8530` | I |
| `0x7000503d3c` | getter: returns element `x1` (stride `0x18`) of the array at `+0x20` | I |
| `0x7000503d50` | allocates and initialises the `0x28`-byte element at `+0x20`[`x1`*`0x18`] through `f_70008b84b0` | I |
| `0x7000503df0` | dispatch shim (slot 18): virtual call through `x2` then tail-call `f_70008b8530` | I |
| `0x7000503e28` | tests entry `x1` (stride `0x10`) of the table at `+0xc80` for a non-zero value and returns the boolean | I |
| `0x7000503e54` | allocates a `0x20`-byte holder for table slot `x1` of the `+0x28` array and stores `x19` plus an address... | I |
| `0x7000503ea4` | dispatch shim (slot 33): virtual call through `x2` then tail-call `f_70008b8530` | I |
| `0x7000503edc` | release path for vtable `0x70021814d0`: `f_700088feb8` then tail-call to the free routine `f_70008b8530` | I |
| `0x7000503f00` | non-virtual thunk rebasing `x0` by the `+0x10` base and half the `+0x20` offset, then virtual jump to `x4` | I |
| `0x7000503f1c` | deleting-destructor stub: tail-call to `f_70008b8530` frees the object at `x0` | I |
| `0x7000503f20` | non-virtual thunk (slot 2 of vtable `0x70021814f8`) rebasing `x0` from `+0x8` at half `+0x18`, then dispa... | I |
| `0x7000503f3c` | equality predicate comparing the `+0x8` pointers and the 16-byte payloads at `+0x10`, with one unreac... | I |
| `0x7000503f80` | grows a vector: operator new, strcpy entries, frees the old block | I |
| `0x7000504144` | `std::vector` range-error path: raises the length_error for the `vector` at `+0x4c0` via `f_700000e650` | C |
| `0x7000504160` | tail forwarder to the `GAMES_AGAINST` career-stats message builder `f_7000504170` | C |
| `0x7000504170` | fills the career-stats message with the `HITS`/`HOME_RUNS`/`AT_BATS`/`STRIKEOUTS`/`WALKS`/... | C |
| `0x70005042f8` | guards null and index below 1 then layout begin and end | I |
| `0x7000504354` | queries setting `0x1c` then calls `f_7000455dc0` and `f_70018450e8` | I |
| `0x7000504550` | checks id 0xf then copies a label via strncpy and `f_70004d2cc8` | I |
| `0x7000504614` | builds the matchup text (`vs. %s %s`) for two teams, copying the names with strncpy and reading t... | C |
| `0x7000504e80` | appends `std::to_string` output to a buffer with strcat | C |
| `0x7000505190` | copies an RBI label with strncpy and tails `f_7000505280` | I |
| `0x700050526c` | empty stub, 4 bytes: prologue and return only | I |
| `0x7000505270` | tail forwarder to `f_7000505280`; 16 bytes with no other operations | I |
| `0x7000505280` | forwards a UI item at `+0xe78` to `f_7000df0950` | I |
| `0x7000505298` | formats a player reference as name plus error code into the caller's buffer, reading two bytes at `x0` | C |
| `0x70005054ac` | allocates a `0x50`-byte object, vtable from `+0x390`, sets `+0x28` | I |
| `0x70005054f8` | empty stub, 4 bytes, called from `0x70005054fc`; no effect | I |
| `0x70005054fc` | destructor: calls `f_70005054f8` then frees the object | I |
| `0x7000505520` | locks memory-pool mutexes, guarded global init, calls `f_70018a9580` | I |
| `0x70005056fc` | empty stub returning 0 | H |
| `0x7000505704` | empty stub, 4 bytes, called from `0x700064ef80`; no effect | I |
| `0x7000505708` | empty stub reached from three sites, including the game's main paths; no operations | I |
| `0x700050570c` | empty stub, 4 bytes, two callers; no effect on the game | I |
| `0x7000505710` | hash-indexed lookup: rotates a byte then indexes the table at `+0x78` | I |
| `0x7000505720` | hash-table probe helper: hashes a byte into the table at `x12+0x78` and writes the slot index to `x0` | I |
| `0x7000505890` | Dear `ImGui` `GetKeyData`: indexes g.IO.`KeysData` at `+0x100` with the key, asserting the key range | C |
| `0x70005058f0` | strncpy copy that handles the trailing-newline case | I |
| `0x7000505920` | increments the `ImGui` context refcount at `+0xf4` and tail-dispatches the callback at `+0xcb8` | I |
| `0x7000505950` | decrements the `ImGui` context refcount at `+0xf4` and tail-dispatches the callback at `+0xcc0` | I |
| `0x7000505990` | scans backwards for a two-byte `0x000A` line break in the `ImGui` text buffer, stopping at `x1` | I |
| `0x70005059c0` | inserts text into a buffer with memmove | I |
| `0x7000505a70` | large `ImGui` text and format engine (10 KB body): hex digit tables plus the chat-table scrolling p... | C |
| `0x7000508190` | clears the chat-table state block with memset then fills rows | I |
| `0x70005087d0` | null-guarded row lookup that calls `f_7000505a70` | I |
| `0x70005088e0` | adds `x2` to the write offset at `+0xc` and returns `+0x10` | I |
| `0x7000508900` | advances buffer offset `+0xc`, reallocating past the size at `+0x8` | I |
| `0x7000508980` | packs a profiler row and calls `f_7000505a70` | I |
| `0x7000508ad0` | sets up the stack text-format context and calls the big formatter `f_7000505a70` | I |
| `0x7000508c30` | null-guarded compare then calls `f_7000505a70` for a row | I |
| `0x7000508d50` | formats a name string then adds a row via `f_7000508c30` | I |
| `0x7000508e00` | reads a context pointer then adds a row via `f_7000508c30` | I |
| `0x7000508e80` | bitmask helper over `x1` bytes from `x0`, returning the complemented mask | I |
| `0x7000508f60` | inserts between the iterators `x0` and `x0`+`x1`*2 in the container, then returns the new midpoint | I |
| `0x7000509040` | walks `x1` elements from `x19` to `x21` calling `f_7000505720` for each and returning the accumulated result | I |
| `0x70005090e0` | byte fill over `x1` bytes at `x0`, writing the value `x11` with the index masked to `0x3f` | I |
| `0x7000509280` | compares two ranges and returns 0 on mismatch, otherwise the remaining byte count | I |
| `0x7000509310` | hash-table bucket walk with an inline assertion | I |
| `0x7000509388` | Dear `ImGui` vector `insert`: asserts the iterator, then memmoves the tail and memcpys the new elem... | C |
| `0x7000509510` | hash lookup then calls `f_7000509388` for the found entry | I |
| `0x70005095c0` | ORs bit 0 into the dword at `+0x3fec` and clears `+0x3ff0` | I |
| `0x70005095e0` | packs four byte fields into `x0` and calls `f_7000509648` | I |
| `0x7000509648` | Dear `ImGui` container element copy with an index bounds assert; the selected element is memcpy'd out | C |
| `0x7000509900` | reads the `ImGui` key/mod entry at g.`ImGui+0x3858`+`x0`*`0x10` and packs the `+0xc8`/`+0xd0` values into an... | I |
| `0x70005099b0` | memcpys a block then writes a 2 by 1 pair at `+0x8` | I |
| `0x7000509b40` | memcpys node data and compares tree fields around offset `0x40d0` | I |
| `0x7000509ca0` | Dear `ImGui` `pop_back` on the `+0x40d0` stack: asserts non-empty and decrements the size | C |
| `0x7000509d60` | Dear `ImGui` `PushStyleVar`: validates idx against ImGuiStyleVar_COUNT and copies the style value o... | C |
| `0x7000509f10` | second copy of the style-var push (assert line `0xba5`): same bounds test and value copy onto the s... | C |
| `0x700050a0d0` | Dear `ImGui` `PopStyleVar`: pops the `+0x40e0` style stack, restores the style var, then continues in f... | C |
| `0x700050a200` | returns the visible length of an `ImGui` label by skipping everything from the first `0x23` hash char... | I |
| `0x700050a250` | measures a string then draws it with the %*s%.*s format | C |
| `0x700050a3e0` | `ImGui` line formatter: pads and truncates a text line while scanning for line breaks with memchr | C |
| `0x700050a5e0` | draws a text row with %*s%.*s after strlen | C |
| `0x700050a740` | draws a tree row: size query then `f_7000524994` | I |
| `0x700050aa00` | returns the visible/clipped width for a text range, honouring the `x2` flag and the `ImGui` context a... | I |
| `0x700050aae0` | clamps the requested range and forwards to the line formatter `f_700050a3e0` | I |
| `0x700050abc0` | tree-node render: size pass then draw via `f_700050a740` | I |
| `0x700050b160` | sets up the `ImGui` draw-list vertex batch (index constants 0..3) and calls the two f_7000524xxx ba... | I |
| `0x700050b370` | second vertex-batch builder with the same 0..3 index setup and a single call to `f_70005244d0` | I |
| `0x700050b540` | renders a property-grid cell via `f_7000521f40`, asserts at `0x41c0` | I |
| `0x700050b810` | Dear `ImGui` window move/tab handler: parses the MOVE and TAB label prefixes and reorders the dock tab | C |
| `0x700050bc20` | reads the window ID stack size at `+0x108` and the top entry at `+0x110`, then calls the window dump... | C |
| `0x700050bd90` | Dear `ImGui` window debug printer: formats the window pointer and the override-flag line into the log | C |
| `0x700050c13c` | window-dump step: reads the `+0x108` stack top, repeats the dump through `f_700050bd90`, continues in... | C |
| `0x700050c258` | third step of the window dump: same stack-top read, then tail-call to `f_700050c324` | C |
| `0x700050c324` | subtracts the float at `+0x128` from the top stack element at `+0x110`[`x8`-1] | C |
| `0x700050c4b0` | copies text into a draw buffer, resets `+0x400`, grows from `+0x3f8` | I |
| `0x700050c650` | Dear `ImGui` `SetActiveID`(0) path: cancels the moving-window state and logs the cancel trace | C |
| `0x700050c7a0` | Dear `ImGui` debug-log line writer: formats the frame counter and records the stack entry | C |
| `0x700050c8d0` | clears the `ImGui` moving-window state at `+0x3f50`/`+0x3f84` and records the `SetActiveID` cancel trace | C |
| `0x700050c9c0` | stores the `ImGui` active id at `+0x3f70`/`+0x3f74` and clears the `+0x3f7c` record when the id changes | I |
| `0x700050ca00` | marks the drag-drop flag byte at g.`ImGui+0x3fb4` when the id matches `+0x3f84` or `+0x3fb0` | I |
| `0x700050ca50` | Dear `ImGui` `MarkItemEdited`: asserts the active-id/drag-drop precondition and sets the edited fla... | C |
| `0x700050cac0` | Dear `ImGui` `IsItemHovered`: reads the item flags at `+0x41c0`/`+0x3f91` and jumps into `f_700050cc40` w... | C |
| `0x700050cc40` | focuses the foreground window: compares the `+0x3f78` ids and brings the foreground window forward... | C |
| `0x700050ceb0` | hit test: returns 0 when the point lies outside the clip rect floats at `+0x258`/`+0x25c`, else passe... | I |
| `0x700050cf80` | compares the float at `x0+0xc` with the clip value at `+0x25c` and returns 1 or 0 | I |
| `0x700050d020` | clamps a float against the `ImGui` context value at `+0x3f30`, returning 1.0 on the negative-input path | I |
| `0x700050d080` | calls the platform callback at `+0xb0` with the object at `+0xc0` when set, otherwise returns `x0+0xc29` | I |
| `0x700050d0b0` | calls the second platform callback at `+0xb8` with the object at `+0xc0`, doing nothing when it is unset | I |
| `0x700050d0e0` | Dear `ImGui` `GetIO`: returns the IO struct at context`+0x8`, asserting the context is non-null | C |
| `0x700050d120` | walks the mouse-button list at `+0x90` and refreshes the per-button state through `f_70005212f8` and... | I |
| `0x700050d260` | Dear `ImGui` `SetActiveIdUsingNavAndKeys`: asserts an active id, sets it via `f_700050d3b0` and cance... | C |
| `0x700050d3b0` | Dear `ImGui` window focus: moves the focused window and nav window to `x0`, logging the focus trace a... | C |
| `0x700050d6d0` | resolves a draw-list entry via `+0xf08` then calls `f_700050d910` | I |
| `0x700050d7b0` | Dear `ImGui` `IsMouseClicked`: indexes the mouse-down array at `+0x36e0` with `x0` and returns the flag | C |
| `0x700050d890` | Dear `ImGui` `IsMouseDragging`: reads the dragging byte at g.`ImGui`+`x0+0xde4` and compares the drag d... | C |
| `0x700050d910` | memcpys vertex data into the `0x54a0`-byte structure | I |
| `0x700050da70` | Dear `ImGui` `IsMousePosValid`: reads the mouse position pair at g.IO`+0xddc` and tests it | C |
| `0x700050dae0` | Dear `ImGui` `SetWindowPos`: validates cond as 0 or a power of two and stores the new position stat... | C |
| `0x700050dc10` | compares the window pointer at `+0x30` and the flags mask `0x1400` | I |
| `0x700050de30` | Dear `ImGui` `IsPopupOpen`: scans the popup stack at `+0x4130` for id `x0` using the flag bits carried... | C |
| `0x700050df50` | Dear `ImGui` `ClosePopupsOverWindow`: walks the `+0x4130` popup stack and closes every popup above th... | C |
| `0x700050e090` | Dear `ImGui` `SetCurrentFont`: validates the font is loaded with a positive scale, then installs it... | C |
| `0x700050e180` | Dear `ImGui` `FocusTopMostWindowUnderOne`: picks the top window under `x0` and focuses it via f_70005... | C |
| `0x700050e340` | `ImGui` frame and window-build core (23.8 KB body): the `NewFrame` to Begin path with focus-scope and... | C |
| `0x7000514050` | sets the `+0xcd` flag on the current `ImGui` window and passes its `+0x2c0` pointer to `f_7000522060` | C |
| `0x70005140e0` | Dear `ImGui` End: pops the `+0x3f00` window stack entry and runs the end-of-window bookkeeping and as... | C |
| `0x7000514490` | reads global`+0xf08`, tests flag `+0x3f84`, continues at `0x7000514700` | I |
| `0x70005144c0` | mouse-click query variant: reads the `+0x36e0` array entry for `x0` and calls the hover test `f_700050`... | C |
| `0x7000514520` | compares the active id at `+0x3f70` with the `+0x88` field and sets the pending byte at `+0x3f91` when... | I |
| `0x7000514580` | clears the `ImGui` navigation request flags at g.`ImGui+0x41fc` to `+0x41fe` | C |
| `0x70005145e0` | window name and ID update: builds the debug name and re-runs nav init and focus for the window at... | C |
| `0x70005147e0` | loads float `+0x274` from object `+0x3f30`, tests pointer `+0x1c8` | I |
| `0x7000514840` | Dear `ImGui` `NavInitWindow`: asserts the window is g.`NavWindow` and initialises its navigation items | C |
| `0x7000514a20` | sets the current window's `+0xcd` flag then runs the nav and name update `f_70005145e0` on the stack top | C |
| `0x7000514b50` | Dear `ImGui` `EndChild`: asserts the child-window flag and closes the child window through `f_700051`... | C |
| `0x7000514d50` | clears the `ImGui` window layout state: zeroes `+0x118` and `+0x150` and saves the `+0x154` value when +0... | I |
| `0x7000514e90` | Dear `ImGui` `ItemAdd`: registers the item rect in the current window and updates navigation state... | C |
| `0x7000515580` | scans the text at `x0` byte by byte and returns the entry mapped at `+0x8` on a match, else 0 | I |
| `0x7000515690` | checks the `+0xce` flag and the `+0xe4`/`+0xe5` bytes then tail-calls `f_7000515b10` with packed coordinates | I |
| `0x7000515780` | returns the window's `+0x60` and `+0x68` values through `x1` and `x2` when the `+0xce` child flag and `+0xe4`... | I |
| `0x70005158c0` | converts the window rect floats at `+0xc` into the navigation-space rect and calls `f_7000515b10` | I |
| `0x7000515b10` | stores the packed `x1` coordinates into the g.`ImGui` nav rect at `+0x4040` and recomputes the dependen... | I |
| `0x7000515d40` | Dear `ImGui` `UpdateWindowParentAndRootLinks`: writes the parent at `+0x390` and self-links `+0x3a0` to... | C |
| `0x7000515e10` | Dear `ImGui` `UpdateWindowInFocusOrderList`: erases the window from the focus order list and re-ins... | C |
| `0x70005160a0` | Dear `ImGui` `SetWindowDock`: clears the dock flag bits in the `+0xf0` flags and attaches the window... | C |
| `0x70005161e0` | Dear `ImGui` `BeginDocked`: locates the dock node at `+0x5490`, checks its size and leaf state and be... | C |
| `0x7000516c10` | Dear `ImGui` `SetWindowSize`: validates the power-of-two condition and stores the new size through... | C |
| `0x7000516d30` | Dear `ImGui` `FindBestWindowPosForPopup`: scans the candidate rects to choose the popup anchor posi... | C |
| `0x7000517190` | Dear `ImGui` `AddUpdateViewport`: adds or updates the viewport in the platform list and logs its id... | C |
| `0x70005175f0` | Dear `ImGui` `BringWindowToDisplayBehind`: memmoves the window list so `x0` sits directly before `x1` | C |
| `0x70005177b0` | computes the clamped min/max popup rect from the window floats at `+0xa8`, `+0xb0`, `+0xb8` and `+0xc0` | I |
| `0x70005179a0` | Dear `ImGui` `BeginDockableDragDropSource`: starts a dock drag from the window `MoveId` after checkin... | C |
| `0x7000517e10` | Dear `ImGui` `BeginDockableDragDropTarget`: accepts a dock drag, testing the payload and the `NoDock`... | C |
| `0x70005182a0` | Dear `ImGui` `LogFinish`: flushes and closes the active log file and resets the log state | C |
| `0x70005183bc` | Dear `ImGui` settings handler `CompareWithCurrentState`: compares the saved setting block with the... | C |
| `0x70005185a0` | Dear `ImGui` `BringWindowToFocusFront`: moves the window to the front of g.`WindowsFocusOrder` at +0x... | C |
| `0x7000518730` | removes one entry from g.`WindowsFocusOrder` by memmoving the `+0x3ed0`/`+0x3ed8` array | I |
| `0x7000518840` | pushes the current font: copies the font record with memcpy and installs it through `f_700050e090` | I |
| `0x70005189b0` | pops the font stack: releases the font at window`+0x2c0` via `f_7000522170` and restores the previous... | I |
| `0x7000518a80` | copies a block with memcpy after reading object `+0x348` | I |
| `0x7000518bd0` | Dear `ImGui` `EndDisabled`: decrements the disabled-stack size at `+0x1330` and pops the disabled alp... | C |
| `0x7000518cb0` | Dear `ImGui` `SetNextWindowPos`: validates the corner/cond argument with a popcount test before sto... | C |
| `0x7000518d60` | stores the next-window pivot and size into g.`ImGui+0x4080` to `+0x4098` and sets bit `0x10` of the +0x... | I |
| `0x7000518da0` | checks the current window's `+0xd1` flag and calls the scroll-to-rect routine `f_7000518ec0` | C |
| `0x7000518ec0` | Dear `ImGui` `ScrollToRectEx`: computes the scroll delta that brings the given rect into view (297... | C |
| `0x7000519370` | copies the current window id-stack state with memcpy and continues into `f_7000519530` with the cli... | I |
| `0x7000519530` | calls `f_700050c13c` and memcpy, stores result at `+0x108` | I |
| `0x7000519650` | calls `f_700050c258` and memcpy, stores result at `+0x108` | I |
| `0x7000519770` | adds floats, zeroes `+0x118`, calls `f_700050bd90` and memcpy | I |
| `0x70005198a0` | Dear `ImGui` `PopID`: decrements the window IDStack size at `+0x108` while it is above one | C |
| `0x70005198f0` | float range clamp: returns `x9`-`x8` after the sign and zero comparisons on the input pair | I |
| `0x7000519980` | Dear `ImGui` `GetKeyData` wrapper: validates the key range at `+0x100` then tail-calls `f_70005199e0` | C |
| `0x70005199e0` | masks the flag argument to one bit and tail-calls the key-down query `f_70005199f0` | I |
| `0x70005199f0` | key-state query: reads the key data at `+0x100`+`x0`*4, tests the down bits and asserts the key range | C |
| `0x7000519ba0` | Dear `ImGui` `IsMouseDragPastThreshold`: compares the drag distance against the threshold at `+0x38` | C |
| `0x7000519c00` | Dear `ImGui` `EndGroup`: closes the group rect stack at `+0x4120` and merges it into the parent item | C |
| `0x7000519ef0` | finalises the `ImGui` item: sets the `+0x11c` and `+0x158` status fields and zeroes the `+0x150` offset | I |
| `0x7000519f80` | marks the current window `+0xcd` dirty and adds the float at `+0x160` to the running value | I |
| `0x7000519fd0` | second copy of the `+0xcd` mark plus `+0x160` float accumulation, reached from `f_7000532680` | I |
| `0x700051a020` | writes int pairs 1,2 and 0,1 to output struct, subtracts floats | I |
| `0x700051a370` | marks the window `+0xcd` and returns whether the `+0x1e8` counter is non-zero | I |
| `0x700051a3e0` | bundles the `ImGui` state byte at `+0x3fec` with the window's `+0x1dc` value into the return registers | I |
| `0x700051a460` | derives a rect from the current window floats at `+0x3f30`, falling back to the `+0x270` base rect | I |
| `0x700051a530` | getter: returns the 32-bit value at g.`ImGui+0x3ca0` as a float | I |
| `0x700051a550` | computes the `+0x3ca0` value times the `+0x3898` value plus 2.0 with a fused multiply-add | I |
| `0x700051a570` | copies one element out of the `+0x4120` group stack into the caller's buffer with memcpy | I |
| `0x700051a750` | getter: returns the float at the current window's `+0xa4` | I |
| `0x700051a770` | zeroes the three float fields at `x0+0xac`, `+0xb4` and `+0xbc` (the window resize state) | I |
| `0x700051a780` | opens the default tooltip window by calling `f_700051a790` with a zero id | C |
| `0x700051a790` | Dear `ImGui` `BeginTooltipEx`: opens a tooltip window named by the tooltip format string and runs its... | C |
| `0x700051a9b0` | Dear `ImGui` `EndTooltip`: verifies the tooltip flag on the current window and ends it via `f_700051`... | C |
| `0x700051aa00` | Dear `ImGui` `OpenPopupEx`: logs the new popup id and pushes the entry onto the popup stack at `+0x4130` | C |
| `0x700051acd0` | computes the popup auto-position from the `+0x41f4` state by calling the rect helper `f_70005177b0` | I |
| `0x700051ae70` | Dear `ImGui` `ClosePopupToLevel`: pops the popup stack down to the given level and refocuses the ne... | C |
| `0x700051b0a0` | Dear `ImGui` `CloseCurrentPopup`: logs the level change and closes the top popup through `f_700051ae70` | C |
| `0x700051b1b0` | Dear `ImGui` `EndPopup`: checks the popup flag and the `+0x4140` stack size, then ends the window | C |
| `0x700051b2b0` | clamps 4-component float vectors with min/max selects (`ImGui` rect add/clip inner loop) | I |
| `0x700051b880` | `ImGui`: compares a window's `+0x44` nav field with the context counter at `+0x3818`, guarded by an... | C |
| `0x700051b940` | `SetNavID`: writes a nav id into the context array at `+0x41b8` indexed by `x1` | C |
| `0x700051b9e0` | `SetFocusID`: validates the id, sets the nav window/focus id and logs the focus change | C |
| `0x700051bb70` | tests a byte at context`+0x4215` plus the fields at `+0x53` and `+0xb3`, returning 0 or 1 | I |
| `0x700051bbb0` | fills a `0x20`-byte out struct with the current window pointer (ctx`+0x3f30`) and two small rect pairs | I |
| `0x700051bc10` | tests float argument against zero, reads `+0x348` global | I |
| `0x700051be40` | `BeginDragDropSource`: opens a drag-drop source for the item under the cursor | C |
| `0x700051c280` | `EndDragDropSource`: closes the drag-drop source, ending the tooltip window it used | C |
| `0x700051c3e0` | `SetDragDropPayload`: copies the payload bytes and type into the drag-drop state | C |
| `0x700051c6d0` | `BeginDragDropTargetCustom`: starts a custom drag-drop target for the given id | C |
| `0x700051c840` | `AcceptDragDropPayload`: matches the payload type with strcmp and accepts the drop | C |
| `0x700051caa0` | saves the caller's SIMD and argument registers, then forwards a context-pointer call to `f_700051cb40` | I |
| `0x700051cb40` | serialises buffer to file with fwrite after memcpy | I |
| `0x700051cca0` | stores `x0` and `x1` into the `ImGui` context fields at `+0x5548` and `+0x5550` | I |
| `0x700051ccc0` | dock context: undocks a window from its dock node and emits the persistent-clear log | C |
| `0x700051ce00` | reads the window flag bits at `+0xc4`/`+0xc6` (bit 9) and updates the window's size fields | I |
| `0x700051ced0` | `DockContextQueueDock`: queues a dock operation, memcpying the target rectangle | C |
| `0x700051d080` | `DockNodePreviewDockSetup`: builds the preview rectangle for a prospective dock split | C |
| `0x700051d87c` | clears a dock node's rect and count fields (`+0x18`, `+0x28`, `+0x60`..`+0xb0`) at `x0` | I |
| `0x700051d8fc` | walks a window's parent chain (`+0x40`, `+0x90`) and dispatches through the parents' function pointers | I |
| `0x700051da00` | `DockNodeRemoveWindow`: detaches a window from its dock node and logs the removal | C |
| `0x700051ded0` | `DockContextAddNode`: creates a dock node with the given id in the context node pool | C |
| `0x700051e110` | `DockContextRemoveNode`: removes a dock node and releases its children | C |
| `0x700051e410` | `DockNodeMoveWindows`: moves every window of the source dock node to the destination node | C |
| `0x700051e6e0` | iterates the dock context's chunked pointer list at `+0x54f0`, calling `f_700051e820` per entry | I |
| `0x700051e820` | returns 1 when the node at `x1+0x428` holds a window at `+0x20`, else walks the window list | I |
| `0x700051e9a0` | recursive search down a dock tree: follows the `+0x20` child and `+0x28` sibling links | I |
| `0x700051e9f0` | `ImGui` end-of-frame render: walks the window and foreground lists, adds tab bars, pops the draw list | C |
| `0x700051f74c` | decrements the context refcount at `+0xf4` and tail-dispatches through the callback at `+0xcc0` | I |
| `0x700051f790` | 8-line thunk that tail-calls `f_70005b2bd0` with the arguments unchanged | I |
| `0x700051f7a0` | 8-line thunk that tail-calls `f_70005b2da0` with the arguments unchanged | I |
| `0x700051f7b0` | inserts a value into the context stack at `+0x4158`/`+0x4160` when the count is positive | I |
| `0x700051f8a8` | `ImVector` `insert`-in-middle: memmoves the tail and copies the new element into the gap | C |
| `0x700051fa20` | `GetResizeBorderRect`: computes the grab rectangle used to resize the hovered window | C |
| `0x700051fec0` | `NavScoreItem`: scores a candidate item for gamepad/keyboard navigation distance | C |
| `0x70005202c0` | stores count-1 into the 16-bit nav index at `x0+0x7c`, clamped against the context counter | I |
| `0x70005203f0` | pops the last window-stack entry and re-adds it to its dock node via `f_7000520440` | I |
| `0x7000520440` | `DockNodeAddWindow`: adds a window to a dock node and relinks its parent/root windows | C |
| `0x70005208b0` | clears the `0x4000` flag bit in the 24-bit word at `x8` and reloads the node pointer at `x8-0xa4` | I |
| `0x7000520930` | `DockNodeTreeUpdatePosSize`: recomputes a dock node's position and size from its split | C |
| `0x7000520d60` | recursively rebuilds a dock node from its two children at `+0x20`/`+0x28`, moving their windows | I |
| `0x70005212f8` | checks field `+0xac` below 2, calls `f_70005215b0` and memcpy | I |
| `0x70005215b0` | rebuilds a window's draw list after a channel change: pops commands, adds a command, restores the... | I |
| `0x7000521b40` | walks the draw list's channel count at `+0x8` and re-adds each channel's draw command | I |
| `0x7000521c4c` | `AddDrawCmd`: appends a new draw command to the draw list's current channel | C |
| `0x7000521d74` | `_OnChangedClipRect`: propagates a clip-rect change onto the pending draw commands | C |
| `0x7000521e54` | `_OnChangedTextureID`: propagates a texture-id change onto the pending draw commands | C |
| `0x7000521f40` | copies two pointer arguments via memcpy, calls `f_7000521d74` | I |
| `0x7000522060` | pops the clip-rect stack (count at `+0x58`) and notifies `_OnChangedClipRect` | C |
| `0x70005220c0` | compares words at `+0x68`, calls memcpy and `f_7000521e54` | I |
| `0x7000522170` | pops the texture-id stack (count at `+0x68`) and notifies `_OnChangedTextureID` | C |
| `0x70005221cc` | iterates `0x38`-byte records at `+0x8`, copies via memcpy | I |
| `0x7000522320` | draws a thick polyline into the draw list, returning early with fewer than 2 points | I |
| `0x7000522d80` | fills a convex polygon of 3 or more points into the draw list | I |
| `0x7000523100` | computes angles with acosf and copies vectors via memcpy | I |
| `0x7000523520` | converts angle with cosf and sinf into a vector | I |
| `0x7000523740` | compares value at `+0x78` with 0.5, calls `f_7000523100` | I |
| `0x700052381c` | angle-to-vector conversion with cosf and sinf, calls `f_7000523100` | I |
| `0x7000523cec` | `FixRectCornerFlags`: recomputes which rounded corners are legal for a rectangle | C |
| `0x700052433c` | tests high byte of `x3`, calls `f_7000522320` then copies | I |
| `0x70005244d0` | tests `x3` byte, reads byte `+0x30`, calls `f_7000522320` | I |
| `0x700052458c` | tests `x3` byte, calls `f_7000522d80` then `f_70005221cc` | I |
| `0x70005246f0` | tests `x4` byte, copies via memcpy, calls `f_7000522d80` | I |
| `0x70005248d4` | compares 0.5, calls `f_700052381c` and `f_7000523100`, reads `+0x38` | I |
| `0x7000524994` | `AddText`: draws a string into the draw list after the font-atlas texture check | C |
| `0x7000524ae0` | text layout: finds newlines with memchr and emits glyph quads line by line | I |
| `0x7000525210` | splits the current draw command at the cursor so a new command starts inside the channel | C |
| `0x7000525420` | `SetCurrentChannel`: switches the draw list's active channel after a bounds check | C |
| `0x700052553c` | indexes the 16-bit offset table at `+0x20` and returns the pointer from `+0x30` or `+0x38` | I |
| `0x7000525580` | measures strings with strlen, calls `f_7000505720` in a loop | I |
| `0x7000525a3c` | masks `x4` to 16 bits, reads `+0x18`, calls `f_70005221cc` | I |
| `0x7000525bf0` | `RenderArrow`: emits the arrow glyph quad for combos and scrollbar directions | C |
| `0x7000525d60` | fills a UI rectangle through `AddConvexPolyFilled`, skipping when the colour alpha is zero | I |
| `0x7000525df0` | uses 5.0f threshold, calls `f_7000522320` with copied args | I |
| `0x7000526030` | uses float constant, calls `f_700052458c` and `f_70005246f0` | I |
| `0x7000526150` | tests two rectangles for overlap: adds their extents and compares all four edges | I |
| `0x70005261e0` | builds an id from the label with strlen, then runs five `ImGui` window helpers to begin/lookup it | I |
| `0x70005265a0` | forwards arguments to `f_7000508e00` and `SCREAM` `f_70005261e0` | I |
| `0x7000526670` | `ButtonBehavior`: runs the press/hover/held state machine for one item id | C |
| `0x7000526d00` | calls UI helpers then recurses into itself with `x2`=0 | I |
| `0x7000526f30` | 9-line thunk tail-calling `f_7000526d00` with the third argument forced to 0 | I |
| `0x7000526f40` | draws via `f_70005248d4` and `f_700052433c` after setup helpers | I |
| `0x7000527180` | draws via `f_70005248d4` and `f_7000526030`, ends in `f_7000514490` | I |
| `0x7000527350` | picks the `#SCROLLX` or `#SCROLLY` id and dispatches the window scrollbar to `ScrollbarEx` | C |
| `0x7000527520` | `ScrollbarEx`: draws one scrollbar and applies the resulting scroll delta | C |
| `0x7000527990` | calls six UI helpers and tails `f_700051b1b0` | I |
| `0x7000527c90` | `BeginCombo`: opens a combo widget's popup window and formats the preview value | C |
| `0x70005280e0` | `BeginComboPopup`: lays out and draws the item list inside the combo popup | C |
| `0x7000528360` | 8-line thunk tail-calling the `ImGui` routine `f_700051b1b0` | I |
| `0x7000528370` | panel routine calling `f_7000518a80` and `f_70005360a0`, tests flag | I |
| `0x70005287f0` | menu page calling six helpers, tails `f_70005295d0` | I |
| `0x7000528990` | `DataTypeFormatString`: formats one scalar with its data type's printf format | C |
| `0x7000528a80` | `DataTypeApplyFromText`: sscanf's edited text back into the scalar after sanitising the format | C |
| `0x7000528d90` | `DataTypeCompare`: jump table over the ten scalar types comparing two values | C |
| `0x7000528ed0` | `DataTypeClamp`: jump table over the ten scalar types clamping a value to min and max | C |
| `0x7000529110` | `DragBehavior`: drag state machine for scalar widgets that writes the dragged value back | C |
| `0x70005295d0` | slider row: powf, `f_700051bc10`, `f_7000533f10` | I |
| `0x7000529ca0` | slider row computing powf and logf, calls `f_700051bc10` | I |
| `0x700052a490` | slider row with powf and `f_70005347c0` helper | I |
| `0x700052ab60` | slider row with powf and log, calls `f_700051bc10` | I |
| `0x700052b3a0` | slider row with powf and `f_70005350c0` helper | I |
| `0x700052baa0` | slider row with powf and `f_7000535710`, tails `f_700052cb30` | I |
| `0x700052c1b0` | `DragScalar`: formats the value, runs `DragBehavior` and applies the changed value | I |
| `0x700052c680` | builds the printf format for a drag widget from its prefix, width and suffix | C |
| `0x700052c820` | `TempInputText`: opens the in-place text editor on the active id and reads the edited value | C |
| `0x700052cb30` | editor calling `f_700051a020` and `f_7000519650` sub-widgets | I |
| `0x700052cd00` | pushes stack ints 1 and 2, calls `f_700052c1b0` | I |
| `0x700052cd40` | pushes stack int 2, calls `f_700052cb30` with `x3`=3 | I |
| `0x700052cd90` | calls `f_700052c1b0` then zero-fills the output struct | I |
| `0x700052cde0` | `InputTextEx`: the whole text-input widget, scrolling, cursor, selection and drawing | C |
| `0x700052fb50` | stb text-edit state machine: applies key operations to the edit state, cursor and undo stack | C |
| `0x70005312e8` | zeroes a `0x30`-byte state struct: clears `+0x0`, `+0x8`, `+0x18` and `+0x28` | I |
| `0x70005312fc` | compares `+0x4` with argument, copies via memcpy | I |
| `0x7000531390` | tests byte `+0x17`, compares ints, calls `f_7000533cd0` | I |
| `0x70005313f0` | reads a 16-bit entry from the table at `+0x18`, bounds-checked against the count at `+0x10` | I |
| `0x7000531440` | resolves a line index: checks the line count at `+0x4` and bit 7 of the flag byte at `+0xe81` | I |
| `0x7000531530` | clamps the pair at `x1+0x4`/`+0x8` around `x0` and stores the chosen value at `x1+0x8` | I |
| `0x7000531590` | tests byte `+0x17`, calls `f_7000533cd0`, asserts on failure | I |
| `0x7000531600` | `InputTextFilterCharacter`: filters one typed character by the input flags and emits its bytes | C |
| `0x7000531830` | compares ints at `+0x4` on both objects, calls `f_7000533880` | I |
| `0x7000531900` | compares keys at `+0x4`, calls `f_7000533880` and `f_70005339b0` | I |
| `0x7000531ad0` | rewrites the text buffer over the range `x1`..`x1`+`x2`, copying through the string helpers | I |
| `0x7000531d00` | sets global byte `+0xcd` to 1, calls `f_7000531d70` | I |
| `0x7000531d70` | `TreeNodeBehavior`: draws and handles one tree node row (arrow, label, open/close) | C |
| `0x70005324e0` | sets byte `+0xcd` on global `+0x3f30`, calls `f_7000531d70` | I |
| `0x7000532550` | runs the tree node's open/close animation helpers when flag bit 8 is clear | I |
| `0x7000532680` | `TreePop`: unwinds the tree stack, popping the id and the indent level | C |
| `0x700053279c` | folds 16-bit fields at `+0x12` into the 32-bit counter at `+0x0` and stores the sum at `+0x10` | I |
| `0x700053282c` | clears a `0x90`-byte `ImGui` struct: zeroes `+0x0` through `+0x88` and stores `x8` at `+0x24` | I |
| `0x7000532870` | linear search of the 32-bit id array at `+0x8` for value `x1`, returning the matching slot | I |
| `0x70005328b0` | walks the `0x38`-byte-stride entry array at `+0x8` looking for a match, else returns 0 | I |
| `0x7000532910` | `TabBarAddTab`: appends a window's tab to the tab bar's tab vector | C |
| `0x7000532ac0` | erases one `0x38`-byte element from a vector and memmoves the tail down | C |
| `0x7000532bd0` | calls `f_700050aa00` with -1.0f as the size argument (negative-size item query) | I |
| `0x7000532c60` | `TabItemBackground`: draws the tab strip background into the draw list | C |
| `0x7000533050` | draws list rows via `f_7000526f40`, tails `f_70005339b0` | I |
| `0x7000533370` | stb `STB_TEXTEDIT_INSERTCHARS`: memmoves the tail and inserts new characters at pos | C |
| `0x7000533580` | moves the text-edit cursor to a byte index by walking the line table at `+0x18` | I |
| `0x7000533880` | inserts or deletes text at position `x2` in the line buffer, then notifies the glyph manager | I |
| `0x70005339b0` | shifts elements with memmove, tails `f_7000533f10` | I |
| `0x7000533bf0` | clamps a text index between 1 and the line count at `+0x10` before mapping it to a position | I |
| `0x7000533cd0` | sums the 16-bit advance table at `+0x18` up to a line to compute the cursor offset | I |
| `0x7000533f10` | computes logf and returns the float result | I |
| `0x70005340e0` | computes powf with guards on base and exponent | I |
| `0x70005342e0` | `RoundScalarWithFormatT`: rounds a float by printing it through its format and re-reading with atof | C |
| `0x7000534550` | second inlined copy of `RoundScalarWithFormatT` (format print plus atof round trip) | C |
| `0x70005347c0` | computes double log of an integer range, early-out on equality | I |
| `0x70005349c0` | computes double pow with range guards and assert | I |
| `0x7000534be0` | third inlined copy of `RoundScalarWithFormatT` for another drag scalar flavour | C |
| `0x7000534e50` | fourth inlined copy of `RoundScalarWithFormatT` (print through format, parse back) | C |
| `0x70005350c0` | computes logf and returns with 1.0 fallback | I |
| `0x7000535290` | computes powf after checking base and exponent, asserts | I |
| `0x70005354a0` | fifth inlined copy of `RoundScalarWithFormatT`, used by one more drag scalar type | C |
| `0x7000535710` | computes double log with 1.0 fallback value | I |
| `0x7000535920` | computes double pow with guards and assert on failure | I |
| `0x7000535b50` | sixth inlined copy of `RoundScalarWithFormatT`; 179 generated C lines | C |
| `0x7000535db0` | reads globals `+0x3f30`/`+0x4418`, forwards to `f_7000525420` | I |
| `0x7000535e20` | sets the draw list's current channel, then the table column offset for the current column | C |
| `0x7000535ed0` | `SetColumnOffset`: writes one table column's x offset into the column array | C |
| `0x70005360a0` | checks index `+0x10`, writes four ints, tails `f_7000525420` | I |
| `0x7000536120` | zeroes output struct and forwards to `f_7000536690` | I |
| `0x70005361a0` | `GetColumnOffset`: returns a table column's x offset, laying out the columns when needed | C |
| `0x7000536658` | initializes a small container header (`+0x8` = 0, `+0x18` = 0, `+0x20` = 2) then tail-calls `f_7000536690` | I |
| `0x7000536670` | sets bit 1 of flags at `+0x20` from boolean argument | I |
| `0x7000536690` | acquires OS lock via thread helpers, recurses with `x1`=7 | I |
| `0x70005367c8` | initializes the memory allocator once: warns on a second init, allocates and memsets the pool | C |
| `0x700053694c` | sets bit 0 of `+0x20` then virtual-dispatches via `+0x18` | I |
| `0x700053695c` | getter returning bit 0 of the 32-bit word at `+0x20` | I |
| `0x7000536968` | getter returning bit 1 of the byte at `+0x20` | I |
| `0x7000536974` | virtual thunk dispatching through the object's vtable entry at `+0x18` with `x2` = 1 | I |
| `0x7000536984` | compares `+0x18` with argument, uses thread id helpers | I |
| `0x7000536b48` | finds free run of `x1` bits in bitmask at `+0x1c` | I |
| `0x7000536b70` | tests flag bit at `+0x20`, unlocks via tail `f_7000574830` | I |
| `0x7000536ce8` | resets cursor `+0x10` from `+0x8`, releases lock | I |
| `0x7000536e0c` | frees buffers with free and releases the lock | I |
| `0x7000536f2c` | computes the remaining byte count: (`+0x10` - `+0x8`) plus `+0x18` minus `+0x1c`, 0 on underflow | I |
| `0x7000536f50` | unreachable infinite-loop stub (jumps to itself), vtable `0x7002181688` slot 6 | I |
| `0x7000536f60` | empty 6-line stub whose body only jumps to itself (vtable slot 7) | I |
| `0x7000536f64` | constant stub: returns 0 (`x0` = 0), vtable slot 8 | I |
| `0x7000536f70` | unreachable infinite-loop stub (jumps to itself), vtable slot 9 | I |
| `0x7000536f80` | empty 6-line stub jumping to itself, vtable slot 10 | I |
| `0x7000536f84` | empty function, 5 lines: vtable slot 0 with no operations at all | I |
| `0x7000536f88` | deleting destructor thunk: tail-calls operator delete (free) on `x0` | C |
| `0x7000536f8c` | formats text with snprintf, stores length at `+0x28` | I |
| `0x7000537008` | allocates object with operator new, initialises via `f_700053715c` | I |
| `0x700053715c` | builds the platform/world texture extension table from `PLATFORM`, `EXT_TEX` and `MODC` name pairs | C |
| `0x70005379e8` | frees heap block at `+0x0` then checks `+0x8` | I |
| `0x7000537a84` | builds formatted name, compares with strcasecmp, calls `f_7000537f88` | I |
| `0x7000537ba0` | getter returning the i-th pointer of an array, biased by `+0x14` | I |
| `0x7000537bac` | thunk saving `x2` on stack then calling `f_7000537bd0` | I |
| `0x7000537bd0` | expands $(VAR) macros using strchr of `0x24` | I |
| `0x7000537f88` | `std::string` length_error path: reports the error through the throw helper, then continues | C |
| `0x7000537f9c` | stores two pointers at global `+0xfa8` and `+0xfa0` | I |
| `0x7000537fb8` | stores two pointers at global `+0xfc0` and `+0xfb8` | I |
| `0x7000537fe0` | parses hash-prefixed (`0x23`) string, returning 0 on mismatch | I |
| `0x7000538478` | formats a value through `std::iostream` and locale calls | C |
| `0x70005386c0` | JSON path parser calling `f_70005390f0` and `f_7000539520` | C |
| `0x7000538930` | builds a `std::string` from a string_view substring (regex/JSON text handling) | C |
| `0x7000538d5c` | range-checks float against 0 and 1.0, returns boolean | I |
| `0x7000538f24` | writes number to stringbuf stream then frees buffer | C |
| `0x70005390f0` | nlohmann json iter_impl::operator->: checks the iterator's container kind, then returns the element | C |
| `0x70005392b0` | asserts type byte 3 else aborts, moves string data | C |
| `0x70005393a4` | grows string buffer with `MemAlign`, memmove, frees old | C |
| `0x7000539520` | allocates node with operator new, copies key via memmove | I |
| `0x7000539714` | unlinks list node, clearing `+0x18` and patching `+0x540`/`+0x538` | I |
| `0x7000539820` | writes constants into the node fields at `+0xcf0`/`+0x518`/`+0x520`/`+0x538`/`+0x540` (vtable slot 178) | I |
| `0x70005398a4` | tail-calls tree walk `f_700053a710` with child at `+0x8` | I |
| `0x70005398ac` | tail-calls tree destroy `f_700053a764` with child at `+0x8` | I |
| `0x70005398c0` | looks up a node by 32-bit key in the tree rooted at global`+0xff8`, returning 1 on a hit | I |
| `0x7000539920` | walks tree at global`+0xff8` comparing keys, returns match | I |
| `0x7000539980` | finds tree node at global`+0xff8`, writes result to out pointer | I |
| `0x70005399f0` | allocates container storage with `MemAlign` for list at `+0x548` | I |
| `0x7000539af0` | walks tree at `+0x548`, frees nodes, rebuilds via `f_700053e540` | I |
| `0x7000539be0` | regular-expression compile: parses the pattern text and builds the regex node tree | I |
| `0x700053a2c0` | compiles digit regex once under guard, calls `f_70005485d0` | C |
| `0x700053a5c0` | parses the config line starting with the spamfilter key and hands the pattern to the regex compiler | C |
| `0x700053a668` | getter returning the global 32-bit value at `+0xff0` | I |
| `0x700053a678` | returns pointer stored at global `+0xfe8` | I |
| `0x700053a690` | finds node in tree at global`+0x10`, writes to out pointer | I |
| `0x700053a710` | recursively destroys tree nodes, freeing via `f_700055b040` | I |
| `0x700053a764` | recursively frees tree nodes with free and locale destructor | I |
| `0x700053a7d0` | releases the shared_ptr-style object at `+0x30` and destroys the `std::locale` member | C |
| `0x700053a840` | dispatches on field `+0x1c` to vector resize helpers | I |
| `0x700053aac0` | reads pointer pair from `x3` then calls `f_700053df90` | I |
| `0x700053aca0` | reallocates vector with operator new and free, calls `f_700053c68c` | I |
| `0x700053aee0` | regex state copy/assign: allocates a node, copies the old state with memcpy and frees the source | I |
| `0x700053b460` | vector reallocation driver using `f_700053c7e0`, `f_700053c930`, `f_700053d610` | I |
| `0x700053bb20` | copies vector storage: operator new, memcpy, `f_7001c1fce0` compare | I |
| `0x700053c240` | aborts with a regex_error in -fno-exceptions mode | C |
| `0x700053c260` | second copy of the regex_error abort helper (libc++ verbose abort) | C |
| `0x700053c280` | allocates array with operator new, throws bad_array_new_length guard | I |
| `0x700053c46c` | `std::vector` length_error path, then tail to the allocator `f_700053c480` | C |
| `0x700053c480` | allocates vector storage from `+0x8` range and copies | I |
| `0x700053c68c` | another `std::vector` length_error path, tail-calling `f_700053c6a0` | C |
| `0x700053c6a0` | resizes vector of 16-byte elements with memset and operator new | I |
| `0x700053c7c8` | `std::vector` length_error abort with no tail call | C |
| `0x700053c7e0` | computes element count from pointer range, calls `f_700053cdd0` | I |
| `0x700053c930` | frees node storage at `+0x20` using `0xc30d` divisor | I |
| `0x700053ca90` | frees linked list at `+0x28` with `0xc30d` size divisor | I |
| `0x700053cc90` | calls `f_700053ca90` then frees node at `+0x28` | I |
| `0x700053cdd0` | vector growth: operator new, memmove copy, calls `f_700053d2f0` | I |
| `0x700053d2f0` | moves 16-byte elements between buffers after bounds check | I |
| `0x700053d480` | copies element range from `+0x0` after bounds comparison | I |
| `0x700053d610` | places elements with `f_700053d990` then `f_700053d480` moves | I |
| `0x700053d990` | moves element range, throws bad_array_new_length on overflow | I |
| `0x700053db20` | copies vector with operator new and memcpy, then `f_700053c68c` | I |
| `0x700053dd90` | copies vector range between `+0x0` and `+0x10` via memcpy | I |
| `0x700053df90` | rebuilds vector storage from `+0x8` with operator new | I |
| `0x700053e204` | `std::vector` length_error path for the regex character-class `vector` | C |
| `0x700053e220` | regex node allocation: operator new then build the node from the parsed fields | I |
| `0x700053e540` | regex_error abort helper: libc++ verbose abort on the message at `+0x4ce` | C |
| `0x700053e560` | inserts regex node read from `+0x38` via `f_700053ef70` | I |
| `0x700053e710` | copies regex node: operator new, `f_7000544cb0`, throws regex_error | C |
| `0x700053e8a0` | clones regex node at `+0x38` via `f_70005454f8` | I |
| `0x700053ea20` | scans with memchr then copies regex node via `f_700053e710` | I |
| `0x700053ebf0` | scans with memchr then clones node via `f_700053e8a0` | I |
| `0x700053edc0` | regex_error abort, then tail-calls operator delete on the regex object | C |
| `0x700053edd4` | deleting destructor: tail-calls operator delete (free) on `x0` | C |
| `0x700053edd8` | setter: stores `x8` into the 32-bit field at `x1+0x0` | I |
| `0x700053ede4` | empty function, 5 lines with no operations (vtable `0x70021816f0` slot 3) | I |
| `0x700053ede8` | empty function, 5 lines, vtable `0x7002181788` slot 2 | I |
| `0x700053edec` | releases `std::__shared_weak_count` then frees memory | C |
| `0x700053ee10` | thunk forwarding to the virtual entry at `+0x8` of the object found at [obj`+0x18`] | I |
| `0x700053ee28` | 6-line stub that tail-calls operator delete (free) on `x0` | C |
| `0x700053ee2c` | destructor: restores the vtable from `+0x400`, releases the pointer at `+0x8`, then frees | I |
| `0x700053ee70` | iterator move-assign: writes state to `[x1]` and the object's `+0x8` pointer to `x1+0x50` | I |
| `0x700053ee84` | destructor of a second regex iterator: restores vtable `+0x400`, releases `+0x8`, frees | I |
| `0x700053eed0` | regex parse loop calling `f_700053f004` and `f_700053f2ac` | I |
| `0x700053ef70` | parses alternative then repeats using `f_700053f500` | I |
| `0x700053f004` | handles '[' character class, allocates node, calls `f_700053e220` | I |
| `0x700053f2ac` | regex parser step: dispatches on the current pattern character and allocates the matching node | I |
| `0x700053f500` | builds regex repetition node with operator new, throws regex_error | C |
| `0x700053fb6c` | initialises locale facets and clears fields `+0x8`/`+0x30` | C |
| `0x700053fbc0` | allocates `0x58`-byte node with operator new, fills locale references | I |
| `0x700053fc80` | regex_error abort helper used by the parser, then tail-calls `f_700053fc94` | C |
| `0x700053fc94` | destructor thunk: vtable from `+0x400`, release the `+0x8` object, tail free | I |
| `0x700053fcd8` | regex iterator increment: tests the `+0x58`/`+0x5c` flags and updates the `+0x50` target | I |
| `0x700053fd38` | destructor thunk: vtable from `+0x400`, release the `+0x8` object, tail free | I |
| `0x700053fd7c` | regex iterator compare/update: matches `+0x10` with `x9` and tests bit 1 of `+0x58` | I |
| `0x700053fdcc` | sets vtable pointer from `+0x408` then destroys locale member | I |
| `0x700053fe28` | destructor: restores vtable `+0x408`, destroys the `std::locale` member and frees | C |
| `0x700053fe80` | regex iterator seek: three-way compares `+0x8` and `+0x10` against `+0x18` and steps one position | I |
| `0x700053ffd0` | destroys object: sets vtable `+0x438`, releases count, frees | I |

</details>
<details>
<summary><code>0x7000540000</code> to <code>0x700057ffff</code> · 856 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000540080` | destructor: restores vtable `+0x438`, releases the shared count at `+0x40` and destroys the locale | C |
| `0x7000540120` | rebuilds container from field `+0x2c`, calls `f_700053aca0` | I |
| `0x70005402b0` | dispatches on node type byte to `f_7000540b30`/`f_7000540c44` | I |
| `0x7000540440` | parses bracket expression: operator new, `f_7000541738`, `f_7000542830` | I |
| `0x7000540580` | regex_error abort helper, then tail-calls `f_7000540594` | C |
| `0x7000540594` | dispatches on byte minus `0x24`, calls `f_7000540b30` | I |
| `0x7000540600` | destructor thunk: vtable `+0x400` restore, release of `+0x8`, tail free | I |
| `0x7000540650` | regex_error abort helper used by the character-class code, tail-calling `f_7000540664` | C |
| `0x7000540664` | handles byte `0x44` case, allocates node, calls `f_7000541738` | I |
| `0x70005407f8` | regex parser switch on a character in `0x30`..`0x78`, building or copying the parse node | I |
| `0x7000540b30` | tests state bits at `+0x18`, allocates locale node | I |
| `0x7000540c30` | regex_error abort helper, then tail to `f_7000540c44` | C |
| `0x7000540c44` | tests `+0x18` bits then stores value at `+0x38` | I |
| `0x7000540d10` | sets vtable from `+0x448`, destroys locale, clears `+0x50` | I |
| `0x7000540d6c` | destructor: restores vtable `+0x448`, destroys the locale, clears `+0x50`, frees | C |
| `0x7000540dc4` | regex iterator step: compares the `+0x10` pointers and dispatches through the vtable entry at `+0x28` | I |
| `0x7000540e44` | sets vtable from `+0x450` and destroys locale members | I |
| `0x7000540ea0` | destructor: restores vtable `+0x450` and destroys the `std::locale` member, then frees | C |
| `0x7000540ef8` | compares a character with the object's `+0x28` byte, then sets the `+0x50` iteration target | I |
| `0x7000540f40` | destructor thunk: vtable `+0x400` restore, release of `+0x8`, tail free | I |
| `0x7000540f84` | compares a character with the object's `+0x10` byte and advances the `+0x50` target by one | I |
| `0x7000540fcc` | sets vtable from `+0x460`, destroys locale, clears fields | I |
| `0x7000541028` | destructor: restores vtable `+0x460`, destroys the locale and clears the iterator fields | C |
| `0x7000541080` | indexes the `0x18`-byte entry array at `+0x20` by the `+0x28` count and visits the last entry | I |
| `0x7000541178` | sets vtable from `+0x468` then frees the object | I |
| `0x70005411d4` | destructor: restores vtable `+0x468` then frees the object | C |
| `0x7000541230` | writes the iteration target from the last `0x18`-byte entry, honouring its `+0x10` flag byte | I |
| `0x70005412c4` | destructor thunk: vtable `+0x400` restore, release of `+0x8`, tail free | I |
| `0x7000541308` | compares node data with memcmp, calls `f_70005413d0` | I |
| `0x70005413d0` | regex node list build: allocates the replacement array, copies entries and frees the old storage | I |
| `0x7000541738` | constructs locale-based node from vtable `+0x470`, frees temp | I |
| `0x7000541850` | destroys object using vtable `+0x470`, frees member at `+0x88` | I |
| `0x70005419a0` | destructor calling `f_7000541850` then freeing the object | I |
| `0x70005419d0` | regex matcher: memchr, memcmp scanning, calls `f_7000542538` | I |
| `0x7000542538` | allocates and copies a byte range (`x1`..`x2` plus a `0x10` header), string path on overflow | I |
| `0x700054263c` | same allocate-and-copy helper, with basic_string and collation-name paths on overflow | I |
| `0x7000542810` | regex_error abort with no tail call (13 lines) | C |
| `0x7000542830` | dispatches on char to `f_7000542cd0`/`f_7000543d74`/`f_7000543110` | I |
| `0x7000542cd0` | requires two-char input, allocates node, calls `f_7000543bb0` | I |
| `0x7000542ef0` | two-char path throwing regex_error, calls `f_7000542fc0` | C |
| `0x7000542fc0` | regex parser switch on characters `0x44`..`0x77`, delegating to the node builders | I |
| `0x7000543110` | classifies character against `0x22`/`0x54` bounds, builds string node | I |
| `0x7000543320` | copies node flags `+0xa5`/`+0xa6`, calls `f_7000544210`/`f_7000544380` | I |
| `0x7000543720` | regex node rebuild: allocates storage, frees the old block and copies the vector contents | I |
| `0x70005439c0` | regex_error abort helper on the message at `+0x4ce`, then tail `f_70005439d4` | C |
| `0x70005439d4` | allocates and copies string of length (`x2`-`x1`)`+0x10` | I |
| `0x7000543bb0` | allocates and copies a byte range using the string-length helper and frees the old block | I |
| `0x7000543d60` | regex_error abort helper, then tail to `f_7000543d74` | C |
| `0x7000543d74` | builds string node with operator new and memcpy | I |
| `0x7000543ea0` | regex node copy: allocates the replacement array and frees the source entries | I |
| `0x7000544210` | allocates string buffer of length (`x2`-`x1`)`+0x10`, frees old | I |
| `0x7000544360` | regex_error abort with no tail call (character-class builder path) | C |
| `0x7000544380` | copies char vector: operator new, `f_700054450c`, sets `+0x10` | I |
| `0x700054450c` | `std::vector` length_error path, then tail to `f_7000544520` | C |
| `0x7000544520` | `std::vector` length_error path, then tail to the allocator `f_7000544534` | C |
| `0x7000544534` | destructor thunk: vtable `+0x400` restore, release of `+0x8`, tail free | I |
| `0x7000544578` | setter: stores the iteration target into the last `0x18`-byte entry of the array at `+0x20` | I |
| `0x70005445a8` | destructor thunk copied for a second scalar type (vtable `+0x400` restore, then free) | I |
| `0x70005445ec` | setter variant that also writes entry`+0x8` and marks the entry's `+0x10` byte | I |
| `0x7000544634` | allocates `0x10`-byte node and stores count at `+0x20` | I |
| `0x7000544718` | allocates `0x10`-byte node with operator new and fills fields | I |
| `0x7000544810` | regex_error abort helper with no tail call | C |
| `0x7000544830` | regex_error abort helper, then tail to `f_7000544844` | C |
| `0x7000544844` | destructor: restores vtable `+0x478`, visits the list at `+0x10`, then frees | I |
| `0x70005448b0` | walks the 16-byte-stride table at `+0x38` indexed by the `+0x28` counter and updates the `+0x50` target | I |
| `0x7000544a50` | sets the `+0x50` target, then compares the object's `+0x34` byte against the low bit of `x1` | I |
| `0x7000544aec` | destructor thunk for the same node: vtable `+0x478` restore, release `+0x10`, free | I |
| `0x7000544b54` | deleting destructor: 5-line tail to operator delete (free) | C |
| `0x7000544b58` | setter for vtable `0x7002181ab8` slot 2: writes `x8` to `[x1]` and the `+0x8` pointer to `x1+0x50` | I |
| `0x7000544b6c` | vtable slot 0: installs the vptr from `x8+0x478` and dispatches the inner object at `+0x10` through i... | I |
| `0x7000544bd8` | destructor-shaped slot 1: installs the vptr from `x8+0x478`, releases the `+0x10` inner object and ta... | I |
| `0x7000544c40` | vtable slot 2 writer: stores the 32-bit value in `x8` into the first field of the out-buffer `x1` | I |
| `0x7000544c4c` | vtable slot 3: picks `x0`'s `+0x8` or `+0x10` field with the low bit of `x1` and stores it at `x2+0x50` | I |
| `0x7000544c70` | empty function, 5 lines: prologue and return only (vtable `0x70021816f0` slot 0) | I |
| `0x7000544c74` | delete-operator stub: vtable `0x7002181b18` slot 1 is a bare tail call to operator delete | C |
| `0x7000544c78` | vtable slot 2: writes a 32-bit status into `x1` and copies `x0`'s `+0x8` pointer to `x1+0x50` (one trap s... | I |
| `0x7000544c90` | aborts with the libc++ regex_error message; the shared 4-caller throw path for that diagnostic | C |
| `0x7000544cb0` | parses repetition via `f_70005452b0`/`f_7000544ed0`, throws regex_error | C |
| `0x7000544ed0` | builds repetition node, throws regex_error on bad form | C |
| `0x70005452b0` | dispatches node copy to `f_7000540440` and `f_7000540b30` | I |
| `0x70005453ec` | vtable slot 0: installs the vptr from `x8+0x778` and tail-dispatches the `+0x8` object's `+0x8` virtual | I |
| `0x7000545414` | destructor-shaped slot 1: installs the vptr from `x8+0x400`, dispatches the `+0x8` object and tail-frees | I |
| `0x7000545458` | vtable slot 2: reads the next byte at `+0x10`, stores it at `+0x0` and advances, zeroing the `+0x50` po... | I |
| `0x7000545498` | tests type bits `0x30`/`0x38` then calls `f_7000540c44` | I |
| `0x70005454f8` | clones node children using `+0x38` and `+0x1c` fields | I |
| `0x7000545764` | maps byte to node kind, calls `f_7000540b30` | I |
| `0x70005457d8` | byte-wise scan/compare of the range at `x19` against `x2`, returning the differing byte while advanci... | I |
| `0x70005458a0` | vtable slot 179 of the main game class: re-links the intrusive list heads at `+0x548` and `+0x558`, t... | I |
| `0x700054590c` | zero-initialises `0x110`-byte structure, stores size at `+0xb8` | I |
| `0x7000545980` | one-time global init under `__cxa_guard`, calls `f_70005485d0` | I |
| `0x7000545fcc` | lazily initialises global `+0xc80`, returns pointer `+0xc88` | I |
| `0x7000546060` | creates OS thread/mutex via `f_7000573b00`, allocates with `MemAlign` | I |
| `0x7000546304` | guards on flag `+0xd9`, locks thread state, calls `f_70005464d4` | I |
| `0x70005464d4` | clears range at `+0x1b0`, writes `+0x1c8` buffer with fwrite | I |
| `0x70005465e0` | starts the `DataStream` process and callback threads after allocating a `0x1d8` object; logs creation... | C |
| `0x70005466fc` | tail thunk into `f_7000548120`, the `DataStream` process-thread body | I |
| `0x7000546700` | virtual-dispatches a thread object, clears `+0x8` and `+0x10` | I |
| `0x7000546ac0` | `DataStream` work-buffer setup: fills the `DS::WorkBufferAllocateLock` block, allocates the buffer... | C |
| `0x7000546d34` | vtable slot 11: forwards to the virtual at vtable`+0x40` with `x2`=0, `x3`=1 | I |
| `0x7000546d48` | empty function, 5 lines: prologue and return only (vtable slot 0 of 15) | I |
| `0x7000546d4c` | vtable slot 5: clears the `+0x8` word and the 16-byte pair at `+0x10` (object reset) | I |
| `0x7000546d60` | thread entry: captures stack args and virtual-dispatches | I |
| `0x700054745c` | calls `f_7000547e60` and returns 1 | I |
| `0x7000547474` | wrapper passing stack arguments to `f_7000546d60` | I |
| `0x70005474cc` | wrapper calling `f_7000546d60` with mode `x2`=1 | I |
| `0x7000547524` | forwards a length, the literal `user` and two stack fields into `f_7000546d60` (name/path request s... | C |
| `0x7000547580` | wrapper calling `f_7000546d60` with mode `x2`=2 | I |
| `0x70005475d8` | sets byte `+0xd9` on object when non-null, returns 0 | I |
| `0x70005475f0` | clears object range at `+0xb0` and stores pointer through `x23` | I |
| `0x70005477d0` | retries in usleep loop, calls `f_70005475f0` and `f_7000547e60` | I |
| `0x7000547980` | thread body locking object `+0xe20` and calling `f_7000547e60` | I |
| `0x7000547cac` | getter: returns the 32-bit counter at `+0x8` (vtable slot 4) | I |
| `0x7000547cc0` | `DataStream` thread release: clears `+0xb0`, resolves the current thread handle and tail-calls f_7000... | I |
| `0x7000547e60` | `DataStream` worker step: returns early when `+0xe20` is clear, else runs the per-thread update and r... | I |
| `0x70005480cc` | vtable slot 13: drops the node at `+0x10` only when `x1` matches the stored key, then zeroes the pair | I |
| `0x7000548120` | `DataStream` process-thread body: drains the work list at `+0x8`/`+0x10` and tears down the thread (253... | I |
| `0x7000548478` | free stub for vtable `0x7002181b78` slot 1: tail to operator delete | C |
| `0x700054847c` | getter: returns the pointer at `+0x10` (vtable slot 2) | I |
| `0x7000548484` | getter: returns the pointer at `+0x18` (vtable slot 3) | I |
| `0x700054848c` | empty function, 5 lines: prologue and return only (vtable slot 6) | I |
| `0x7000548490` | vtable slot 7: calls the virtual at vtable`+0x30`, then reports whether the `+0x8` pointer differs fr... | I |
| `0x70005484d8` | vtable slot 8: inserts the node `x2` into the intrusive list at `x0` (flag `x3`) and bumps the `+0x8` count | I |
| `0x7000548568` | vtable slot 9: forwards to the virtual at vtable`+0x40` with `x3`=1 | I |
| `0x7000548578` | vtable slot 10: forwards to the virtual at vtable`+0x40` with `x3`=0 | I |
| `0x7000548588` | vtable slot 12: forwards to the virtual at vtable`+0x40` with `x2`=0 and `x3`=0 | I |
| `0x700054859c` | vtable slot 14: if the `+0x10` object exists, tail-dispatches its vtable`+0x68` method | I |
| `0x70005485d0` | allocates object and builds path with `f_70005702a0` | C |
| `0x7000548728` | initialises object: memset, then `f_70005489bc` and `f_7000548acc` | I |
| `0x70005489bc` | constructor clearing `+0x28` block, zeroing pointer, releasing lock | I |
| `0x7000548acc` | constructor variant clearing `+0x28` and setting flag 1 | I |
| `0x7000548bd4` | indexes 64-byte array at `+0xc80` and tails `f_7000548c10` | I |
| `0x7000548c10` | clears entry `+0x28` when `+0x20` nonzero, releases lock | I |
| `0x7000548d80` | string length rounded up by parity for alignment | I |
| `0x7000548e20` | copies up to `0x100` bytes into thread-local `+0x70` buffer | I |
| `0x7000548e64` | predicate: returns whether the pointer at `+0xc30` is non-null | I |
| `0x7000548e74` | returns `x1` when both arguments nonzero, stores via `f_700055b040` | I |
| `0x7000548ea0` | loads a named asset: strlen, a `MemAlign` pool allocation and memmove of the payload (367 lines, 8... | I |
| `0x70005493d0` | archive stream reader: checks the `1.2.12` header tag and drives the inflate helpers (`PA_SAVE`.BIN... | C |
| `0x7000549620` | allocation shim: allocates `x1`*`x2` elements through the pool allocator `f_700055afd0` | I |
| `0x7000549630` | free shim: tail to the pool free path `f_700055b040` with (0,1) | I |
| `0x700054963c` | allocates buffer with operator new[], frees the previous one | I |
| `0x7000549770` | inflate into a `Zip Heap Pool` buffer: allocates the output, reads the `1.2.12` stream and copies... | C |
| `0x7000549a70` | empty function, 5 lines: prologue and return only (vtable `0x7002181c00` slot 0) | I |
| `0x7000549a74` | free stub: vtable `0x7002181c00` slot 1 tail-calls operator delete | C |
| `0x7000549a78` | const stub, vtable slot 2: returns 0 (absent/null entry of the interface) | I |
| `0x7000549a80` | const stub, vtable slot 3: returns 0 | I |
| `0x7000549a88` | const stub, vtable slot 4: returns 0 | I |
| `0x7000549a90` | empty function, 5 lines: no operations (vtable slot 5) | I |
| `0x7000549a94` | const stub, vtable slot 6: returns 0 | I |
| `0x7000549a9c` | const stub, vtable slot 7: returns 0 | I |
| `0x7000549aa4` | empty function, 5 lines: no operations (vtable slot 8) | I |
| `0x7000549aa8` | empty function, 5 lines: no operations (vtable slot 9) | I |
| `0x7000549aac` | empty function, 5 lines: no operations (vtable slot 10) | I |
| `0x7000549ab0` | const stub, vtable slot 11: returns 0 | I |
| `0x7000549ab8` | const stub, vtable slot 12: returns 0 | I |
| `0x7000549ac0` | const stub, vtable slot 13: returns 0 | I |
| `0x7000549ac8` | const stub, vtable slot 14: returns 0 | I |
| `0x7000549ad0` | const stub, vtable slot 15: returns 0 | I |
| `0x7000549ad8` | const stub, vtable slot 16: returns 0 | I |
| `0x7000549ae0` | const stub, vtable slot 17: returns 0 | I |
| `0x7000549ae8` | const stub, vtable slot 18: returns 0 | I |
| `0x7000549af0` | empty function, 5 lines: no operations (vtable slot 19) | I |
| `0x7000549af4` | empty function, 5 lines: no operations (vtable slot 20) | I |
| `0x7000549af8` | empty function, 5 lines: no operations (vtable slot 21) | I |
| `0x7000549afc` | const stub, vtable slot 22: returns 0 | I |
| `0x7000549b04` | empty function, 5 lines: no operations (vtable slot 23) | I |
| `0x7000549b08` | empty function, 5 lines: no operations (vtable slot 24) | I |
| `0x7000549b0c` | empty function, 5 lines: no operations (vtable slot 25) | I |
| `0x7000549b10` | vtable slot 26: builds a 6-byte stack tag word, passes it to `f_7000549c50` and frees the buffer | I |
| `0x7000549b70` | empty function, 5 lines: no operations (vtable slot 27) | I |
| `0x7000549b74` | const stub, vtable slot 28: returns 0 | I |
| `0x7000549b7c` | empty function, 5 lines: no operations (vtable slot 29) | I |
| `0x7000549b80` | empty function, 5 lines: no operations (vtable slot 30) | I |
| `0x7000549b84` | empty function, 5 lines: no operations (vtable slot 31) | I |
| `0x7000549b88` | empty function, 5 lines: no operations (vtable slot 32) | I |
| `0x7000549b8c` | empty function, 5 lines: no operations (vtable slot 33) | I |
| `0x7000549b90` | empty function, 5 lines: no operations (vtable slot 34) | I |
| `0x7000549b94` | empty function, 5 lines: no operations (vtable slot 35) | I |
| `0x7000549b98` | empty function, 5 lines: no operations (vtable slot 36) | I |
| `0x7000549b9c` | empty function, 5 lines: no operations (vtable slot 37) | I |
| `0x7000549ba0` | empty function, 5 lines: no operations (vtable slot 38) | I |
| `0x7000549ba4` | empty function, 5 lines: no operations (vtable slot 39) | I |
| `0x7000549ba8` | const stub, vtable slot 40: returns 1 (the single true entry of the interface) | I |
| `0x7000549bb0` | const stub, vtable slot 41: returns 0 | I |
| `0x7000549bb8` | const stub, vtable slot 42: returns 0 | I |
| `0x7000549bc0` | const stub, vtable slot 43: returns 0 | I |
| `0x7000549bc8` | const stub, vtable slot 44: returns 0 | I |
| `0x7000549bd0` | const stub, vtable slot 45: returns 0 | I |
| `0x7000549bd8` | const-shaped stub, vtable slot 46: the body lists no operations, 7 lines (constant-return entry) | I |
| `0x7000549be0` | empty function, 5 lines: no operations (vtable slot 47) | I |
| `0x7000549be4` | const stub, vtable slot 48: returns 1 | I |
| `0x7000549bec` | empty function, 5 lines: no operations (vtable slot 49) | I |
| `0x7000549bf0` | empty function, 5 lines: no operations (vtable slot 50) | I |
| `0x7000549bf4` | returns `x0` plus `0xe11`, i.e. a per-object string/table pointer at offset `+0xe11` (vtable slot 51) | I |
| `0x7000549c00` | const stub, vtable slot 52: returns 0 | I |
| `0x7000549c08` | const stub, vtable slot 53: returns 0 | I |
| `0x7000549c10` | const stub, vtable slot 54: returns 0 | I |
| `0x7000549c18` | const stub, vtable slot 55: returns 0 | I |
| `0x7000549c20` | const stub, vtable slot 56: returns 0 | I |
| `0x7000549c28` | const stub, vtable slot 57: returns 0 | I |
| `0x7000549c30` | const stub, vtable slot 58: returns 0 | I |
| `0x7000549c38` | const stub, vtable slot 59: returns 0 | I |
| `0x7000549c40` | empty function, 5 lines: no operations (vtable slot 60) | I |
| `0x7000549c44` | const stub, vtable slot 61: returns 0 | I |
| `0x7000549c4c` | empty function, 5 lines: no operations (vtable slot 62, last of the table) | I |
| `0x7000549c50` | grows string: `MemAlign` allocate, memmove, then `f_7000549db4` | I |
| `0x7000549db4` | throws the libc++ length_error for the `vector` whose header is at `x0+0x4c0` (7 callers) | C |
| `0x7000549dd0` | trivial stub with no recorded operations | H |
| `0x7000549de0` | trivial stub with no recorded operations | H |
| `0x7000549df0` | lazy-init guard on global `+0x230`, returns object at `+0x298` | I |
| `0x7000549e00` | returns the interned `FluxLabel` type name object at `+0x228`, built once under `__cxa_guard` | C |
| `0x7000549e90` | returns the interned type-name object for `float` at `+0x238`, built once under `__cxa_guard` | C |
| `0x7000549f20` | returns the interned type-name object for `int32` at `+0x248`, built once under `__cxa_guard` | C |
| `0x7000549fb0` | returns the interned type-name object for `bool` at `+0x288`, built once under `__cxa_guard` | C |
| `0x700054a040` | returns the interned type-name object for `std::string` at `+0x298`, built once under `__cxa_guard` | C |
| `0x700054a0d0` | sets flag byte `+0x2dc` from argument bit, returns it | I |
| `0x700054a0ec` | copies string with strncpy and fills node at `+0x20`/`+0x10` | I |
| `0x700054a13c` | allocates node with operator new for list at `+0x2c0` | I |
| `0x700054a2cc` | copies string into container then allocates via `f_700054a13c` | I |
| `0x700054a338` | hot tail thunk: calls `f_700054a6b0` with the key `x1+0xc29` and size 0 (742 callers) | I |
| `0x700054a348` | pushes a node onto the head of the list, linking at `+0x10` | I |
| `0x700054a590` | compares `x0` with `x1` then links the node at `+0x10` | I |
| `0x700054a6b0` | builds a string from lengths then tail-dispatches through `rt_dispatch` | I |
| `0x700054aab8` | bare tail thunk into `f_700054a6b0`, the generic flag/name query used by 665 call sites | I |
| `0x700054aabc` | generic object teardown: gets the object from `f_700054a13c`, calls its `+0x20` virtual and tail-disp... | I |
| `0x700054ab44` | unwraps the string layout then tails to `f_700054a6b0` | I |
| `0x700054ab60` | formats and allocates a string buffer with operator new[] | I |
| `0x700054ae10` | returns early on null then reallocates the buffer with new[] | I |
| `0x700054b114` | stores fields, zeroes a pointer and branches on `x24` | I |
| `0x700054b390` | the 26 KB label-registry pass: cycles the `+0x220` refcount and populates the `ROOT`/`SYSTEM`/... | C |
| `0x7000551970` | frees the old buffer and rebuilds the string via `f_700054ab60` | I |
| `0x7000551c1c` | formats a `%s%c%s`-style key into the record at `+0x608` and hands it to the writer (called from nl... | C |
| `0x7000551cb4` | splits a name with strrchr and builds the string parts | I |
| `0x7000551d94` | parses the text after strrchr and converts a number with strtol | I |
| `0x7000551e58` | builds an `FG:%s:%ld` formatted tag (`0x80`-byte buffer) and dispatches it through `f_700054b114` | C |
| `0x7000551ec0` | spills variadic arguments and formats an error message | I |
| `0x7000551f78` | zeroes a pool object and stores a handle at `+0x50` | I |
| `0x7000551fe0` | frees a pool block after the read-only memory check | I |
| `0x70005521c0` | second free path: read-only check then frees the block | I |
| `0x70005523d0` | inserts a keyed entry into the hash map, growing if needed | I |
| `0x7000552680` | returns 1 when the dword at `+0x8` is the smaller one | I |
| `0x70005526a0` | allocates and inserts a string-keyed hash-map entry | I |
| `0x7000552a10` | erases a map entry then reinserts it | I |
| `0x7000552c20` | walks the tree at `+0x58` by key then tails to `f_700054aabc` | I |
| `0x7000552c60` | links a new node at the end of the `+0x18` chain | I |
| `0x7000552c90` | grows the hash table, allocating buckets sized by `__next_prime` | I |
| `0x7000553010` | allocates an array and throws bad_array_new_length on misalignment | C |
| `0x7000553270` | second copy of the length_error throw for the `vector` header at `x0+0x4c0` | C |
| `0x7000553290` | dispatches to string and container helpers from its arguments | I |
| `0x7000553690` | compares two keys then updates the container entry | I |
| `0x7000553910` | compares two pointers then rebuilds the node in place | I |
| `0x7000553b60` | copies or erases a range of container elements | I |
| `0x7000553e80` | erases a range, destroying each element with `f_700054a2cc` | I |
| `0x70005541b0` | erases a range with element destruction and reallocation | I |
| `0x70005544a0` | computes the range length and moves the elements | I |
| `0x7000554780` | moves a range beginning at the node held in `x21` | I |
| `0x70005549a0` | wraps the range move, forwarding to `f_7000554780` | I |
| `0x7000554c60` | returns early below two elements, else moves the range | I |
| `0x7000554ec0` | checks the count against 2 and calls `f_7000555060` | I |
| `0x7000555060` | runs 1833 inlined ops then tail-dispatches through `f_70000001d0` | I |
| `0x70005551c0` | vtable slot 180 (18.9 KB): the main game object's per-frame update, walking the `+0x5f8` and `+0xfe8`... | I |
| `0x7000559bcc` | writes zero and one constant through globals at `+0x818` to `+0x838` | I |
| `0x7000559c14` | reads the global at `+0x818` and clears two counters | I |
| `0x7000559c3c` | adds the floats at `+0x32c` and `+0x330` then clears `+0x334` | I |
| `0x7000559c60` | zeroes the two float counters at `+0x330` and `+0x334` | I |
| `0x7000559c7c` | adds the float at `+0x330` and writes the sum to `+0x334` | I |
| `0x7000559c9c` | reads the counter at `+0x32c`, clears `+0x334`, tails onward | I |
| `0x7000559cc0` | tail thunk into `f_70013e8350`, reached from 13 call sites (3 trap sites) | I |
| `0x7000559cd0` | computes a 64-bit Murmur-style hash of the input string | I |
| `0x7000559dcc` | fetches the localized string stored at `+0x8b8` | I |
| `0x7000559eac` | reads the localized text at `+0x8c8` and its length at `+0x8d0` | I |
| `0x7000559f90` | returns the string pointer stored at `+0x8d8` | I |
| `0x700055a074` | reads the value at `+0x8e0` with the flag at `+0x8f0` | I |
| `0x700055a150` | returns the field at `+0x8e8` when the `+0x8f0` byte is set | I |
| `0x700055a234` | resets a counter and compares names with strcasecmp | I |
| `0x700055a360` | returns 1 when the dword at `+0xce8` equals 1 | I |
| `0x700055a378` | reads and clears the byte flag at `+0x8c2` | I |
| `0x700055a390` | copies a flag into the pool at `+0x918` then allocates | I |
| `0x700055a3b0` | formats the `Pool: %s,` statistics line (size/used/free) and appends it to the caller's buffer | C |
| `0x700055a490` | pool reset: zeroes the `+0x10`..`+0x50` bookkeeping fields and walks the block list under the owning... | I |
| `0x700055a810` | returns 0 unconditionally; the 218-caller not-available/!ok predicate | I |
| `0x700055a820` | `MemAlign` pool allocator: carves the block from the named pool, prints the OOM diagnostic and fall... | C |
| `0x700055afd0` | small-allocation shim: `0x10` bytes from the default pool through `f_700055a820` | I |
| `0x700055aff0` | tail-calls the aligned allocator with alignment `0x10` | I |
| `0x700055b020` | allocation shim: `0x10` bytes with flag 1 (alternate pool) through `f_700055a820` | I |
| `0x700055b040` | pool free: returns a block to its pool, merges neighbours and updates the pool header at `+0x920` (... | I |
| `0x700055b860` | tests the heap state at `+0x6c8` and forwards to `f_700055b040` | I |
| `0x700055b8c0` | free shim: tail to `f_700055b040` with mode 1 (2 callers) | I |
| `0x700055b8d0` | adds `x0` to the counter at `+0xcf8` and stores it | I |
| `0x700055b8f0` | static setter: stores `x0` into the global pointer at `x8+0xcf8` | I |
| `0x700055b900` | named-pool creation: memsets the header, copies the pool name (`TempPoolName` when unnamed) and l... | C |
| `0x700055bd00` | names a temp pool with strncpy and the current thread | C |
| `0x700055c460` | pool destroy: reads the `+0x6c8` refcount, checks the `+0xf00`/`+0xcec` flags, memsets the header and c... | I |
| `0x700055c580` | copies a pool name with strcpy and records the thread | I |
| `0x700055c970` | empty 16-byte function with no operations to identify it | H |
| `0x700055c980` | empty 16-byte function with no operations to identify it | H |
| `0x700055c990` | queries the pool at `+0x920` under thread locks | I |
| `0x700055cb10` | reads heap statistics through the pool at `+0x920` | I |
| `0x700055cd00` | pool query under lock, used by `RenderProbeControl` | I |
| `0x700055cec0` | heap statistics query through the pool at `+0x920` | I |
| `0x700055d060` | returns the address of the field at `+0x6e0` | I |
| `0x700055d070` | locked pool operation ending with the `f_7000574830` unlock | I |
| `0x700055d280` | sets or clears flag bit 1 of the byte at `+0x6d0` | I |
| `0x700055d2b0` | sets or clears flag bit 2 of the byte at `+0x6d0` | I |
| `0x700055d2e0` | empty 16-byte function with no operations to identify it | H |
| `0x700055d2f0` | empty function, 5 lines: prologue and return only | I |
| `0x700055d2f4` | empty 12-byte function with no operations to identify it | H |
| `0x700055d300` | returns the memory pool at `+0xd08`, initialising it first | I |
| `0x700055d320` | returns the graphics pool at `+0xd10`, initialising it lazily | I |
| `0x700055d340` | assert reporter: vsnprintf-formats the `DyingAssert` line and hands it to `f_7000574c40` before the f... | C |
| `0x700055d450` | empty 16-byte function with two callers, identity unknown | H |
| `0x700055d460` | copies a shader bank name and stores an id at `+0x198` | I |
| `0x700055d520` | reads the pool counters that start at `+0x8a0` | I |
| `0x700055d610` | returns the constant `0x700` | I |
| `0x700055d620` | zeroes a `0xd000`-byte pool block with memset | I |
| `0x700055d910` | allocation-report row builder: fills the `Unnamed` fallback name and formats one entry via f_7000... | C |
| `0x700055da30` | formats one allocation-table row with the wide diff columns, printing `(diff)` for changed entries | C |
| `0x700055db90` | walks the allocation record list at `+0x198`, compares two snapshots with memcmp and emits the diff... | I |
| `0x700055df00` | constructs a pool: memset, name, default flag at `+0x14` | I |
| `0x700055e020` | vtable slot 181: initialises the iterator at `x9+0x938` (pointer from `+0xcb0`, zero count, flag byte... | I |
| `0x700055e04c` | brackets a call with a reference count at `+0x8e0` | I |
| `0x700055e0ac` | increments the counter at `+0x8e0` and calls `f_70005b2da0` | I |
| `0x700055e114` | empty 8-byte function called only from `TempPoolName` | H |
| `0x700055e11c` | zeroes the object fields from `+0x10` through `+0xa0` | I |
| `0x700055e160` | vtable slot 0 constructor zeroing the fields from `+0x10` | I |
| `0x700055e19c` | constructor wrapper: runs the zeroing constructor `f_700055e160` then the base setup `f_700055e0ac` | I |
| `0x700055e1c0` | vtable slot 2: clears ten 16-byte slots from `+0x8` through `+0x98` (array reset) | I |
| `0x700055e1ec` | vtable slot 3: second, identical reset that re-zeroes the ten 16-byte slots from `+0x8` to `+0x98` | I |
| `0x700055e218` | vtable slot 4: restores saved begin pointers `+0x58` to `+0x60`, `+0x18` to `+0x20` and `+0x38` to `+0x40` | I |
| `0x700055e234` | vtable slot 5: advances the `+0x48` cursor and the `+0x38` read pointer up to the `+0x58` end when flag... | I |
| `0x700055e2ac` | vtable slot 6: consumes `x1`/`x2` bytes from the window, advancing `+0x10` and shrinking `+0x50`, rewriti... | I |
| `0x700055e2e8` | vtable slot 7: maps an id in 1..`0x14` through the byte table at `+0xdaf` and returns the `+0x98` or +0... | I |
| `0x700055e3c0` | vtable slot 8: returns the `(unknown)` placeholder or the name from the offset table at `+0xdc4` fo... | C |
| `0x700055e3ec` | constructor: `0x400` buffer via memset and range at `+0x48` | I |
| `0x700055e490` | vtable slot 3 constructor taking its vtable from `+0x4b8` | I |
| `0x700055e4c8` | pool constructor variant: builds the object with `f_700055e490` then runs the base init `f_700055e0ac` | I |
| `0x700055e4ec` | returns constant 4 (block-size/alignment query, vtable slot 5) | I |
| `0x700055e500` | tests whether a pointer lies in the range at `+0x48` | I |
| `0x700055e5f0` | block allocator: compares the index at `+0xa8` and allocates | I |
| `0x700055eaf0` | appends a node and increments the count at `+0xa8` | I |
| `0x700055ec00` | relinks a node keyed at `+0x18` back into the list | I |
| `0x700055ec90` | walks a free list and writes state 2 through `x5` | I |
| `0x700055f260` | vtable slot 0: mutex-locked pool allocate and free | I |
| `0x700055fbb0` | vtable slot 1: locked deallocation guarded by the byte at `+0x41` | I |
| `0x70005602a0` | detaches a node from the list and clears its first field | I |
| `0x7000560380` | vtable slot 2: 10 KB mutex-locked allocation path | I |
| `0x7000562d00` | range lookup at `+0x48` followed by 765 inlined ops | I |
| `0x7000562ebc` | vtable slot 8: id switch over 1..`0x24` via table `+0xe14`, returning the `+0x98` field or bit 4 of the... | I |
| `0x7000562f58` | vtable slot 9: id dispatch over 1..`0x24` through table `+0xe39`, then tail to `f_700055e5f0` | I |
| `0x70005630d8` | vtable slot 10: returns the `+0x48` base plus the size-table entry chosen for `x2` (1..3) from `+0xe5e` | I |
| `0x7000563140` | vtable slot 11: returns the `+0x50` total minus the used amount from `+0x60` (free bytes, 4-entry var... | I |
| `0x70005631a8` | vtable slot 12: stores `x2`/`x3` into the `+0x48` pair when `x1` is in range and the `+0x4e0` flag allows it | I |
| `0x70005631d0` | vtable slot 13: zeroes the `+0x48` pair under the same flag/range check (clear variant, 2 trap sites) | I |
| `0x7000563200` | vtable slot 14: dispatch over ids 0xd..`0x13` through table `+0xe67`, then action through `f_7000563b44` | I |
| `0x7000563350` | vtable slot 16: searches the block range starting at `+0x48` and writes the matching block's `+0x8` p... | I |
| `0x7000563450` | vtable slot 17: same block search but returns the matching block's `+0x18` field instead | I |
| `0x7000563548` | returns constant 0 (vtable slot 18, no-op entry) | I |
| `0x7000563550` | vtable slot 19: finds the block containing `x1` in the `+0x48` region and returns its `+0x28` payload p... | I |
| `0x7000563668` | vtable slot 20: pool teardown switching on ids 1..8; frees blocks, memsets and destroys the mutex | I |
| `0x70005638f8` | initialises a mutex and stores a 16-bit flag field | I |
| `0x7000563958` | sets an object's flags then dispatches through a function pointer | I |
| `0x700056398c` | empty function, 5 lines: prologue and return only (vtable `0x7002181f28` slot 3, 4 callers) | I |
| `0x7000563990` | vtable slot 4 wrapper: calls the empty `f_700056398c` then the base teardown `f_700055e0ac` | I |
| `0x70005639b4` | returns constant 0 (vtable slot 5 of the 23-slot table) | I |
| `0x70005639bc` | increments the 32-bit reference count at `+0x8` (vtable slot 6) | I |
| `0x70005639cc` | decrements the `+0x8` reference count, then tail-dispatches the object's `+0x20` virtual | I |
| `0x70005639ec` | const stub, vtable slot 0: returns 0 | I |
| `0x70005639f4` | const stub, vtable slot 1: returns 0 | I |
| `0x70005639fc` | const stub, vtable slot 2: returns 0 | I |
| `0x7000563a04` | vtable slot 8: maps ids 0xd to `0x1b` through table `+0xe78` | I |
| `0x7000563a74` | vtable slot 9: maps ids 0xd to `0x10` through table `+0xe87` | I |
| `0x7000563b0c` | const stub, vtable slot 10: returns 0 | I |
| `0x7000563b14` | const stub, vtable slot 11: returns 0 | I |
| `0x7000563b1c` | const stub, vtable slot 12: returns 0 | I |
| `0x7000563b24` | const stub, vtable slot 13: returns 0 | I |
| `0x7000563b2c` | vtable slot 15: tail-dispatches the `+0x30` sub-object's `+0x20` virtual when that pointer is set | I |
| `0x7000563b44` | vtable slot 14: tail-dispatches the `+0x30` sub-object's `+0x38` virtual (called from `f_7000563200`) | I |
| `0x7000563b60` | returns constant 0 (vtable slot 16) | I |
| `0x7000563b68` | returns constant 0 (vtable slot 17) | I |
| `0x7000563b70` | returns constant 0 (vtable slot 18) | I |
| `0x7000563b78` | const stub, vtable slot 19: returns 0 | I |
| `0x7000563b80` | vtable slot 20 setter: stores `x1` at `+0x30` of the target | I |
| `0x7000563b88` | getter: returns the pointer at `+0x30` (vtable slot 21) | I |
| `0x7000563b90` | setter: stores `x1` into the pointer field at `+0x30` (vtable slot 22) | I |
| `0x7000563b98` | vtable slot 3 constructor: vtable pointer taken from `+0x488` | I |
| `0x7000563bcc` | constructor wrapper for vtable `0x7002181ff0` slot 4: calls `f_7000563b98` then the base init | I |
| `0x7000563bf0` | returns constant 1 (vtable `0x7002181ff0` slot 5, 2 trap sites) | I |
| `0x7000563c00` | vtable slot 0: locked method dispatching through vtable `+0x70` | I |
| `0x70005640d4` | vtable slot 1: clears bit 25 of the argument flag word | I |
| `0x70005642b8` | vtable slot 2: memmove then dispatch through vtable `+0x50` | I |
| `0x7000564ba4` | vtable slot 8: id switch over 1..`0x26` via table `+0xe8c`, returning the `+0x60` field or bit 5 of the... | I |
| `0x7000564c28` | vtable slot 9: id dispatch over 1..`0x26` through table `+0xeb3` then tail to `f_7000563a74` (7 indirec... | I |
| `0x7000564e28` | vtable slot 10: tail-dispatches the object at `+0x38` through its vtable`+0x38` method | I |
| `0x7000564e38` | vtable slot 11: tail-dispatches the object at `+0x38` through its vtable`+0x40` method | I |
| `0x7000564e48` | vtable slot 12: tail-dispatches the object at `+0x38` through its vtable`+0x48` method | I |
| `0x7000564e58` | vtable slot 13: tail-dispatches the object at `+0x38` through its vtable`+0x50` method | I |
| `0x7000564e68` | vtable slot 14: switch over ids 1 to `0x14` on `+0x30` | I |
| `0x7000565110` | vtable slot 16: calls the `+0x38` object's `+0x58` virtual with `x2-0x8` and post-processes the returne... | I |
| `0x70005651d8` | vtable slot 17: second variant of the `+0x58` virtual call, offset `x2-0x8` into `x20` | I |
| `0x7000565270` | returns constant 0 (vtable slot 18) | I |
| `0x7000565278` | vtable slot 19: returns 0 when `+0x20` is null, else dispatches the `+0x58` virtual with `x1-0x8` | I |
| `0x7000565318` | vtable slot 20: mutex-locked pool teardown switching on ids 1..8, unlocking then destroying the m... | I |
| `0x700056560c` | constructs the sub-object at `+0x128` using the pool at `+0x490` | I |
| `0x7000565724` | destructor: installs the vptr from `x8+0x490`, frees the `+0x40` block, destroys the mutex and resets... | I |
| `0x70005657f8` | slot 4 wrapper: runs the destructor body `f_7000565724` then the base teardown `f_700055e0ac` | I |
| `0x700056581c` | constructor: clears fields and sets bit 1 of the `+0x60` flags | I |
| `0x7000565858` | vtable slot 0 constructor zeroing the sub-object fields | I |
| `0x7000565888` | vtable slot 1 wrapper for the sub-object: runs `f_7000565858` then the base init `f_700055e0ac` | I |
| `0x70005658ac` | vtable slot 2: switch over ids 1 to 5 then memmove | I |
| `0x7000565aac` | vtable slot 3: id switch over 1..`0x23` via table `+0xefc`, returning the `+0x50` or `+0x48` field | I |
| `0x7000565b04` | vtable slot 4: computes free space from fields at `+0x10` and `+0x20` | I |
| `0x7000565b74` | setter: stores the pair `x1`/`x2` at `+0x38` and returns 1 (vtable slot 5) | I |
| `0x7000565b80` | vtable slot 7: returns the `+0x28` total plus the used amount at `+0x10` (4-entry variant) | I |
| `0x7000565bec` | vtable slot 8: returns the `+0x10` total minus the used amount at `+0x20` (free bytes) | I |
| `0x7000565c54` | vtable slot 9: stores the three arguments into the object fields | I |
| `0x7000565c78` | vtable slot 10: clears `+0x30`/`+0x20`/`+0x10` for `x1` of 0 or 1 and returns whether `x1`+1 is at least 2 | I |
| `0x7000565c9c` | vtable slot 11: tests whether `x1` exceeds the `+0x28` total adjusted by the `+0x10` amount | I |
| `0x7000565cb8` | vtable slot 6 of the buffer container: jump-table dispatch on the id in `x1` (`x1`-5) that tail-calls... | I |
| `0x7000565d1c` | vtable slot 12: guarded memmove of the buffer at `+0x28` | I |
| `0x7000565dd0` | vtable slot 13: memmove into the buffer at `+0x40` | I |
| `0x7000565e98` | vtable slot 14: memmove then dispatch through vtable `+0x48` | I |
| `0x7000565f5c` | empty function, 5 lines: prologue and return only (slot 0 of vtable `0x7002182270`) | I |
| `0x7000565f60` | vtable slot 2: null-checks the sub-object at `x0+0x8` then tail-calls its virtual at `+0x10` | I |
| `0x7000565fd4` | vtable slot 3: picks the `+0x8` or `+0x10` sub-object by an r2 flag bit and tail-calls its virtual `+0x18` | I |
| `0x7000565ffc` | vtable slot 4: same `+0x8`/`+0x10` sub-object selection, then tail-calls the sub-object's virtual at... | I |
| `0x7000566024` | vtable slot 5: selects the sub-object by the r3 flag bit and tail-calls its virtual at `+0x28` | I |
| `0x700056604c` | thunk: forwards to the virtual `+0x30` of the `+0x8` sub-object, falling back to the `+0x10` field when... | I |
| `0x7000566070` | vtable slot 7: same forwarding shape as slot 2 but through the sub-object's virtual at `+0x38` | I |
| `0x70005660f0` | vtable slot 8: branches on id `0x10` or 0xd and runs the matching sub-object virtual sequence | I |
| `0x70005661d0` | thunk: returns early when `x0+0x8` is null, otherwise tail-calls that sub-object's virtual at `+0x48` | I |
| `0x70005661e8` | vtable slot 10: forwards to the virtual `+0x50` of the `+0x8` object | I |
| `0x7000566240` | points the buffer at `+0x10` to `+0x270` and initialises it | I |
| `0x7000566280` | vtable slot 0: destroys the sub-objects at `+0x270` and `+0x18` | I |
| `0x70005662b0` | vtable slot 1 deleting destructor: runs the destructor `f_7000566280` then tail-calls operator delete | I |
| `0x70005662d4` | sets the block sizes at `+0x218`, `+0x220` and `+0x228` | I |
| `0x7000566338` | vtable slot 1 deleting destructor of `0x7002182270`: calls the empty `f_7000565f5c` then operator delete | I |
| `0x7000566360` | vtable slot 2: switch over ids 1 to 5 returning a status | I |
| `0x7000566400` | inserts a node into the bucket list selected by `+0x210` | I |
| `0x7000566530` | removes a node from the bucket list and clears its bit | I |
| `0x70005666c0` | vtable slot 3: clears a bit in the mask at `+0x208` | I |
| `0x7000566888` | vtable slot 4: finds the node keyed by `LD32[x1]` in the list at `+0x230`, unlinks it and clears its... | I |
| `0x7000566928` | unlinks a list node and clears its bit at `+0x208` | I |
| `0x7000566980` | negates the key and inserts into the bucket table at `+0x210` | I |
| `0x7000566ca8` | packs the block count into the header word at `+0x4` | I |
| `0x7000566d40` | looks up the key in the bucket table at `+0x210` | I |
| `0x7000567070` | vtable slot 5: allocate and free over masks at `+0x208` and `+0x20c` | I |
| `0x70005678c0` | resizes the pool: compares capacity at `+0x220`, updates `+0x250` | I |
| `0x7000567b50` | getter: returns the `+0x220` field when the requested id `x1` is 0xc, otherwise 0 | I |
| `0x7000567b60` | setter: for id 0xc writes `x2` into both `+0x220` and `+0x218` and returns 1, else returns 0 | I |
| `0x7000567b80` | vtable slot 8: for ids `0x10`/0xd returns free space from the buffer at `+0x200` (sub-object `+0x240` f... | I |
| `0x7000567e1c` | getter: returns the pointer field at `+0x248` | I |
| `0x7000567e24` | setter: stores `x1` at `+0x248` and sets the cached link at `+0x250` (to `x1+0x38` when `x1` is non-null, e... | I |
| `0x7000567e40` | empty function, 5 lines: prologue and return only | I |
| `0x7000567e44` | initialises a TLS-backed object using tpidr offset `0x18` | I |
| `0x7000567e84` | frees through the thread-local allocator, warning "... | C |
| `0x7000567f8c` | second free path with the same read-only `DataAllocator` warning; 60 lines, 208-byte body | C |
| `0x700056805c` | free-with-context path (116 lines): logs the read-only `DataAllocator` warning then calls `f_70005b2`... | C |
| `0x70005681f8` | throws the `std::vector` out-of-range error: hands the "`vector`" literal at `x0+0x4c0` to the throw... | C |
| `0x7000568210` | starts an MTQ task-processor thread ("`MTQRunTasks`"/"`MTQThreadIdle`") through the thread helper... | C |
| `0x70005683b0` | signals a condition then frees the wait structure | I |
| `0x7000568420` | marks the waiter at `+0x20` as set and cleans up | I |
| `0x70005686d0` | task dispatch: binds the thread's memory pools through `f_7000574860` and runs the body `f_70005689e4` | I |
| `0x70005689e4` | forwards to the object at `+0x18` for comparison | I |
| `0x7000568b70` | calls the virtual `+0x40` of the object at `+0x18` | I |
| `0x7000568d60` | inserts into the sorted list: compares then tails to `f_7000568b70` | I |
| `0x7000568e40` | compares the key then inserts, ending in `f_70005742b0` | I |
| `0x7000568f18` | splices two lists keyed by the words at `+0x20` | I |
| `0x7000569060` | dispatch variant with 12 callers: allocates its JSON object in the thread pool via `f_7000569294` t... | I |
| `0x7000569294` | nlohmann JSON object constructor that allocates in the current memory pool and logs "... | C |
| `0x700056942c` | nlohmann JSON destructor: logs "`Destroying json object from %p`" and frees the node through the... | C |
| `0x70005695a8` | returns the thread-local value at tpidr offset `0x178` | I |
| `0x7000569610` | JSON conversion using the thread-local memory pools | I |
| `0x70005697c0` | builds the JSON key "`label`": strlen then the nlohmann string helpers `f_700056a550` | C |
| `0x7000569900` | constructs a JSON entry from a label string | I |
| `0x7000569aa0` | second overload constructing a JSON entry from a label | I |
| `0x7000569c40` | dispatches a libc++ string to the JSON handlers | I |
| `0x7000569d28` | cleans up a JSON value, freeing members through helpers | I |
| `0x7000569ea0` | builds a `std::string` from the path then dispatches it | I |
| `0x7000569f50` | loads a JSON document once, guarded by `__cxa_guard_acquire` | I |
| `0x700056a2b0` | lazily loads the versioned Flux registry, guarded once | I |
| `0x700056a430` | looks up a name in the cached Flux registry | I |
| `0x700056a4c0` | wrapper that builds a name and queries the Flux registry | I |
| `0x700056a550` | nlohmann JSON iter_impl::operator-> with the object/array end assertions | C |
| `0x700056a718` | nlohmann JSON lexer::get_decimal_point: takes the decimal point from localeconv | C |
| `0x700056a8b0` | nlohmann JSON serialiser: writes values out with "`<U+%.4X>`" escapes and `assert_invariant` checks | C |
| `0x700056ae50` | nlohmann JSON lexer::scan: BOM check then token dispatch | C |
| `0x700056b0d0` | nlohmann JSON lexer buffer growth: operator new/free around the token string, then `f_700056b300` (... | C |
| `0x700056b300` | nlohmann JSON lexer::scan_comment: handles the // and /* */ comment forms | C |
| `0x700056b450` | nlohmann JSON lexer::scan_literal: compares the input against a literal such as true/false/null | C |
| `0x700056b510` | nlohmann JSON lexer::scan_string: decodes escapes and UTF-8, raising the invalid-string diagnostics | C |
| `0x700056c690` | nlohmann JSON lexer::scan_number: parses digits with strtoll and errno and reports number syntax... | C |
| `0x700056cd90` | JSON parser step: allocates storage and builds the value | I |
| `0x700056cf7c` | nlohmann JSON lexer::get_codepoint: decodes a unicode escape after the 'u' | C |
| `0x700056d160` | nlohmann JSON sax parser: token loop over arrays and objects, keys and separators, with number-ov... | C |
| `0x700056d940` | nlohmann JSON: formats one code point as a "`<U+%.4X>`" escape into the output string | C |
| `0x700056d9f0` | nlohmann JSON parse_error builder: assembles the parse error text from the parse position and the... | C |
| `0x700056df40` | second nlohmann JSON parser instantiation: same token loop, 590 lines | C |
| `0x700056e780` | 5-line tail thunk into the `PackedPtrPool` teardown helper `f_700056ed80` | I |
| `0x700056e784` | frees the pointer read from *`x0` | I |
| `0x700056e7a0` | `PackedPtrPool` allocate and free through the pool at `+0xa50` | I |
| `0x700056e9c0` | `PackedPtrPool` allocator: walks the block chain at `+0xa58` and allocates the next block through the... | C |
| `0x700056ed80` | `PackedPtrPool` teardown: walks the list rooted at `+0xa58` and releases each block with `f_700055b040` | C |
| `0x700056eef0` | `PackedPtrPool` table rehash: picks the next prime bucket count and reinserts the entries via f_700... | C |
| `0x700056f2e0` | twin of `0x700056eef0`: another `PackedPtrPool` rehash with `__next_prime` over the map at `+0xa58` | C |
| `0x700056f6d0` | vtable slot 2: resets the pool at `+0xa50` and zeroes it | I |
| `0x700056f76c` | tails to `f_700055a234` and returns 0 | I |
| `0x700056f790` | frees the list hanging off the global at `+0xa78` | I |
| `0x700056f850` | clears the head at `+0xa80` and frees the `+0xa78` list | I |
| `0x700056f910` | formats a variadic string with vsnprintf and allocates it | I |
| `0x700056fb40` | formats a variadic string, 75 callers, then allocates it | I |
| `0x700056fdc0` | lowercases the string bytes with tolower | I |
| `0x700056fe10` | allocates from the pool pointer at `+0x918` | I |
| `0x700056fe6c` | allocation helper: allocates, copies with memmove, may throw | I |
| `0x700057000c` | string assignment with reallocation and memmove | I |
| `0x70005701d8` | `std::string` out-of-range throw setup: passes the "`basic_string`" literal then tail-calls f_70005... | C |
| `0x70005701ec` | empty function, 5 lines: vtable slot 0 of `0x70021822d8`, prologue and return only | I |
| `0x70005701f0` | vtable slot 1 of `0x70021822d8` deleting destructor: tail-calls operator delete | I |
| `0x70005701f4` | vtable slot 2: allocates `0x10` bytes and stores base`+0x2d8` | I |
| `0x7000570218` | setter slot 3: stores the base`+0x2d8` sub-object pointer into `[x1]` | I |
| `0x7000570228` | empty function, 5 lines: vtable slot 4 of `0x70021822d8`, prologue and return only | I |
| `0x700057022c` | vtable slot 5 of `0x70021822d8` deleting destructor: tail-calls operator delete | I |
| `0x7000570230` | vtable slot 6: frees the pointer at `[x1]` through the pool helper `f_700055b040` with flag `x3` = 1 | I |
| `0x700057024c` | getter slot 51: returns the file-system object's field at `+0xd08` | I |
| `0x700057025c` | getter slot 52: returns the field at `+0xd10` (next handle of the `+0xd08`..`+0xd28` block) | I |
| `0x700057026c` | getter slot 53: returns the field at `+0xd20` | I |
| `0x700057027c` | getter slot 54: returns the field at `+0xd18` | I |
| `0x700057028c` | getter slot 55: returns the field at `+0xd28` | I |
| `0x70005702a0` | mounts the `RomFS`: `nn::fs::QueryMountRomCacheSize`, allocates the cache, then `nn::fs::MountRom` | C |
| `0x70005707e4` | locked operation on the queue at `+0xc68` | I |
| `0x7000570904` | drains the queue at `+0xc68` and unlocks it | I |
| `0x7000570a24` | locked list walk on the object at `+0xc68` | I |
| `0x7000570b4c` | locked operation on `+0xc68` then drops the global lock at `+0xf28` | I |
| `0x7000570c70` | vtable slot 20: expands the "`$(PLATFORM)`" token in a path and copies the result with strncpy | C |
| `0x7000570fac` | opens a file: splits the path and resolves $(`WORLD_PLATFORM`) | I |
| `0x700057159c` | path probe: substitutes `$(EXT_TEX)`/`$(EXT_WORLD_TEX)`, appends "`.fbn`" and checks `nn::fs::GetE`... | C |
| `0x70005717f0` | formats a path into a `0x400`-byte buffer with vsnprintf | I |
| `0x7000571874` | closes a file: flushes and frees the handle | I |
| `0x7000571a34` | flushes the open file at `+0x410` and clears the dirty byte | I |
| `0x7000571a60` | reads data: adds the byte count to the counter at `+0x818` | I |
| `0x7000571d6c` | opens a file with `nn::fs::OpenFile` after checking the path | I |
| `0x70005721a8` | deletes a file after clearing the `0x400`-byte path buffer | I |
| `0x7000572244` | returns the file size, switching on mode 1 or 2 | I |
| `0x70005722e4` | measures a file by opening, sizing and closing it | I |
| `0x70005723a0` | queries the size of the file at `+0x418` | I |
| `0x7000572404` | thunk slot 16: calls the path helper `f_700057159c` with `x3`, `x4` and `x5` all zeroed | I |
| `0x7000572420` | builds a path: substitutes with strstr and concatenates | I |
| `0x7000572680` | slot 7 stub: reads `+0x418` of `x1`, but the trailing zeroing leaves the return value 0 | I |
| `0x70005726a0` | creates a directory with `nn::fs::CreateDirectory` | I |
| `0x7000572850` | slot 15: 3-way select of the sub-objects at `+0x430`, `+0x438` and `+0x440` by the index in `x3` | I |
| `0x7000572880` | slot 14: calls the path helper `f_700057159c` with a `0x400` buffer then returns 0 | I |
| `0x70005728c0` | resolves a path against the working directory and caches it | I |
| `0x7000572c44` | opens a directory with `nn::fs::OpenDirectory` | I |
| `0x7000572d90` | closes the directory at `+0x418` and unlocks | I |
| `0x7000572dc8` | reads the next directory entry with `nn::fs::ReadDirectory` | I |
| `0x7000572e38` | getter slot 0: returns the byte flag at `+0x10` | I |
| `0x7000572e40` | getter slot 1: returns `x0+0x420` when the `+0x10` flag is set, else null | I |
| `0x7000572e54` | predicate slot 2: 1 when the `+0x10` flag is set and the mode byte at `+0x724` is zero | I |
| `0x7000572e6c` | getter slot 3: returns the `+0x728` pointer only when mode `+0x724` == 1 and the `+0x10` flag is set | I |
| `0x7000572e88` | slot 4: formats a "`%s/%s`" path into the guarded static buffer and returns the pointer at `+0xc88` | C |
| `0x7000572f80` | slot 5: same "`%s/%s`" path build as slot 4, gated on the `+0x724` == 1 mode | C |
| `0x7000573158` | sets the file size with `nn::fs::SetFileSize` when the dirty byte is set | I |
| `0x70005731a4` | stub slot 28: returns 0 | I |
| `0x70005731ac` | thunk slot 31: tail-dispatches the virtual at vtable offset `+0x130` | I |
| `0x70005731b8` | slot 35: probes through `f_70005398c0` and records bit 0 of `x19` in the block at `+0x23000` | I |
| `0x700057321c` | slot 38: sets the byte at `+0x231d4` from the flag at `+0x231d3` and returns 1 | I |
| `0x7000573284` | patch-state predicate: 1 when the flag byte at `+0x231d4` is set and the field at `+0xd30` equals 1 | C |
| `0x70005732fc` | empty function, 5 lines: vtable slot 0 of the file-system class `0x7002182320` | I |
| `0x7000573300` | vtable slot 1 deleting destructor of the file-system class: tail-calls operator delete | I |
| `0x7000573304` | slot 26: builds a small 6-byte name from immediates then calls `f_7000549c50` and the pool helper f... | I |
| `0x70005733b0` | empty function, 5 lines: vtable slot 33 of the file-system class, prologue and return only | I |
| `0x70005733b4` | setter slot 36: stores the byte `x1` at `+0x231d5` | I |
| `0x70005733c4` | setter slot 37: stores the byte `x1` at `+0x231d6` | I |
| `0x70005733d4` | getter slot 42: returns the flag byte at `+0x231d4` | I |
| `0x70005733e4` | getter slot 43: returns the flag byte at `+0x231d3` | I |
| `0x70005733f4` | getter slot 44: returns the byte at `+0x231d5` | I |
| `0x7000573404` | getter slot 45: returns the byte at `+0x231d6` | I |
| `0x7000573414` | empty function, 5 lines: vtable slot 0 of `0x7002182568`, prologue and return only | I |
| `0x7000573418` | vtable slot 1 of `0x7002182568` deleting destructor: tail-calls operator delete | I |
| `0x700057341c` | getter slot 2: returns the pointer at `+0x420` | I |
| `0x7000573430` | slot 182: resets the record at `+0xaa0` (pointer from `+0xcb0`, count 0, flag 1) after calling f_7000... | I |
| `0x7000573480` | uppercases a path string with toupper | I |
| `0x7000573564` | allocates an array and clears flag bytes at stride `0x10` | I |
| `0x700057362c` | checks the state byte at `+0xc` against the limit at `+0x8` | I |
| `0x70005737a8` | inserts a key and value pair into the list at `+0xac0` | I |
| `0x700057385c` | removes the matching entry from the list at `+0xac0` | I |
| `0x7000573964` | calls the function pointer stored at `+0xb40` | I |
| `0x7000573a90` | destructor: sets the vtable and destroys the mutex | I |
| `0x7000573aa4` | constructor: sets the vtable and initialises a mutex | I |
| `0x7000573adc` | deleting destructor: destroys the mutex then frees | I |
| `0x7000573b00` | locks the mutex and waits, sleeping with usleep | I |
| `0x7000573c44` | takes the mutex with trylock and records the owner | I |
| `0x7000573d04` | unlocks the mutex and clears the recorded owner | I |
| `0x7000573dcc` | constructs a mutex and condition variable pair | I |
| `0x7000573e20` | destructor: destroys the condition variable and the mutex | I |
| `0x7000573e64` | deleting destructor for the mutex and condition object | I |
| `0x7000573e88` | waits on the condition, timed when a timeout is given | I |
| `0x7000573f7c` | signals the condition variable at `x0+0x18` (pthread_cond_signal) | C |
| `0x7000573f84` | wakes every waiter on the condition variable at `x0+0x18` (pthread_cond_broadcast) | C |
| `0x7000573f8c` | constructs the sync object and stores the priority at `+0x28` | I |
| `0x7000573fc8` | 6-line tail thunk into `f_7000573e20`, the task start helper | I |
| `0x7000573fd0` | locks the mutex and waits on the condition at `+0x18` | I |
| `0x7000574150` | locks the mutex, walks the wait list and unlocks | I |
| `0x70005742b0` | signals the condition at `+0x18` after locking | I |
| `0x7000574420` | frees the linked list starting at `+0x10` | I |
| `0x7000574480` | runs both TLS pool initializers, calls `f_70005b2da0`, frees buffer | I |
| `0x7000574620` | creates and starts a named engine thread ("`Display Engine`") with `nn::os::CreateThread`/`StartThread` | C |
| `0x7000574830` | atomic CAS loop publishes zero 16-byte pair at `x1` and `x1+0x10` | I |
| `0x7000574860` | returns the current thread handle through `nn::os::GetCurrentThread` (203 callers) | C |
| `0x7000574870` | yields the calling thread (`nn::os::YieldThread`) | C |
| `0x7000574880` | slot 183: clears the record hanging off `+0xb08` (mode word at `+0x20`) then forwards to `f_70000001d0` | I |
| `0x70005748ac` | reads system tick and converts it to a time span | C |
| `0x70005748e0` | reads system tick, converts to time span, tails `f_7001c20ba0` | C |
| `0x7000574914` | empty function, 5 lines: prologue and return only; called from the config-load path | I |
| `0x7000574918` | sleep helper: tail-calls usleep with the byte count in `x0` (22 callers) | C |
| `0x700057491c` | loads field at `+0x8` and tail-calls tree walker `f_7000574e3c` | I |
| `0x7000574930` | 9-line thunk into `f_7000574940` with the second argument forced to 0 | I |
| `0x7000574940` | splits input with strtok, copies tokens, compares, inserts via `f_7000574eb0` | C |
| `0x7000574c40` | formats variadic arguments with vsnprintf and prints with printf | C |
| `0x7000574e3c` | recursively destroys both tree children then calls `f_700055b040` | I |
| `0x7000574eb0` | searches tree via `f_7000574fa0` and relinks node at `+0x8` | I |
| `0x7000574fa0` | walks binary tree comparing key bytes with memcmp | I |
| `0x70005750b0` | allocates a node with aligned allocator and links it into tree | C |
| `0x7000575250` | slot 184: initialises the container at `+0xb80` (nulls `+0x10`, stores `x8`) then forwards to `f_70000001d0` | I |
| `0x7000575280` | returns 32-bit table entry at `+0x338` indexed by `x0` | I |
| `0x70005752a0` | creates `nn::socket` socket and maps error through `f_7000575280` | C |
| `0x7000575370` | calls `nn::socket` Shutdown and maps the error | C |
| `0x70005753f0` | calls `nn::socket` Close and maps the error | C |
| `0x7000575450` | calls `nn::socket` Bind with 16-byte address and maps error | C |
| `0x70005754b0` | builds fd sets and calls `nn::socket` Select | C |
| `0x70005756b0` | calls `nn::socket` `SendTo` and maps the error | C |
| `0x7000575760` | calls `nn::socket` `RecvFrom` and stores byte count at `[x0]` | C |
| `0x7000575820` | setter: writes the error code `x8` into `[x0]` when `x0` is non-null (socket error out-parameter) | I |
| `0x7000575830` | parses IPv4 text with `nn::socket` `InetAton` into address field | C |
| `0x7000575880` | formats address with `InetNtoa` and copies string with memcpy | C |
| `0x70005758c0` | converts a port from network to host order (`nn::socket::InetNtohs`) | C |
| `0x70005758d0` | converts a port from host to network order (`nn::socket::InetHtons`) | C |
| `0x70005758e0` | zeroes a 16-byte sockaddr and sets family byte to 2 | I |
| `0x7000575910` | stores 32-bit IPv4 address at sockaddr`+0x4` | I |
| `0x7000575930` | stores 16-bit port at sockaddr`+0x2` | I |
| `0x7000575950` | copies 32-bit address from sockaddr`+0x4` to output | I |
| `0x7000575970` | copies 16-bit port from sockaddr`+0x2` to output | I |
| `0x7000575990` | stores option value then calls `nn::socket` `SetSockOpt` | C |
| `0x7000575a00` | masks input to one bit and calls `SetSockOpt` | C |
| `0x7000575a70` | calls `SetSockOpt` with level `0x1001` then dispatches a vtable | C |
| `0x7000575ae0` | thunk: calls the callback pointer held at `+0xb98` when it is non-null | I |
| `0x7000575b00` | byte-wise aligned copy loop with memcpy fast path | I |
| `0x7000575b80` | computes population count of a 64-bit word by bit twiddling | I |
| `0x7000575bc0` | counts a bit run in a 64-bit word, result capped at 7 | I |
| `0x7000575ce4` | frees owned buffer at `+0x8` when flag bit 1 is set | I |
| `0x7000575d20` | validates identifier characters with isalpha and frees old buffer | C |
| `0x7000575e00` | XML entity decoder: expands the "`quot`"/"`apos`" entities and trims with isspace | C |
| `0x7000576110` | parses numeric character reference, uses strchr, dispatches vtable | I |
| `0x7000576360` | XML reader: skips "`<!--`" comments and "`<![CDATA[`" sections and copies the text chunk | C |
| `0x70005768c0` | slot 14: virtual call through `+0x10`, then forwards the child at `+0x38` through its virtual `+0x18` | I |
| `0x7000576940` | iterates children at `+0x38` and decodes each via `f_7000575e00` | I |
| `0x7000576a6c` | unreachable trap stub, 5 lines: vtable slot 1 of `0x7002182718` | I |
| `0x7000576a70` | XML node text helper: calls the virtual at `+0x48`, then decodes `x19+0x18` with `f_7000575e00` when it... | I |
| `0x7000576ab0` | compares node fields at `+0x8` and stores `x20` at `+0x10` | I |
| `0x7000576c20` | finds child at `+0x38` by name with strncmp | I |
| `0x7000576d10` | finds child at `+0x50` by name with strncmp | I |
| `0x7000576e00` | XML parse driver: tracks the nesting counter at `+0x104` and dispatches the element and declaration... | C |
| `0x7000577328` | XML error formatter: builds the error text (name, id, line number) with vsnprintf | C |
| `0x70005774c0` | compares tag name and reports error via `f_7000577328` | C |
| `0x7000577644` | slot 12: virtual lookup at `+0x48` then tail into `f_70005776a4` for the name compare | I |
| `0x70005776a4` | copies name into buffer at `+0x208` with operator new and memcpy | I |
| `0x7000577824` | virtual call through `+0x38` then name compare and decode | I |
| `0x70005778e4` | thunk slot 14: tail-dispatches the virtual at `+0x38` of the argument object | I |
| `0x70005778fc` | zeroes fields and installs vtable from global offset `+0xb28` | I |
| `0x700057792c` | destructor: calls `f_7000579ed0` then frees the object | I |
| `0x7000577950` | compares name, reports error via `f_7000577328`, rebuilds via `f_7000577a94` | C |
| `0x7000577a2c` | slot 12 of `0x7002182740`: virtual call through `+0x48` then tail into `f_7000577a94` | I |
| `0x7000577a94` | constructs child at `+0x288` and copies the name buffer | I |
| `0x7000577be0` | virtual call through `+0x40` then name compare and decode | I |
| `0x7000577ca0` | thunk slot 14 of `0x7002182740`: tail-dispatches the virtual at `+0x40` | I |
| `0x7000577cb8` | zeroes fields and installs vtable from global offset `+0xb30` | I |
| `0x7000577ce8` | destructor: releases members via `f_7000579ed0` then frees | I |
| `0x7000577d10` | compares tag name at `x1`+2, frees, reports error | C |
| `0x7000577df8` | slot 12 of the declaration node: virtual call at `+0x48` then writes the header via `f_7000577e60` | I |
| `0x7000577e60` | writes the UTF-8 XML declaration header into the output buffer | C |
| `0x7000577fbc` | virtual call through `+0x50` then name compare and decode | I |
| `0x700057807c` | thunk slot 14 of the declaration node: tail-dispatches the virtual at `+0x30` | I |
| `0x7000578094` | zeroes fields and installs vtable from global offset `+0xb38` | I |
| `0x70005780c4` | destructor: releases members via `f_7000579ed0` then frees | I |
| `0x70005780f0` | parses tag name at `x1`+1 and reports error via `f_7000577328` | C |
| `0x70005781a8` | slot 12 of `0x7002182880`: virtual call at `+0x48` then tail into `f_7000578210` | I |
| `0x7000578210` | constructs child at `+0x288` and copies name with memcpy | I |
| `0x700057835c` | virtual lookup through `+0x58`, decodes fields at `+0x8` and `+0x20` | I |
| `0x700057841c` | thunk slot 14 of `0x7002182880`: tail-dispatches the virtual at `+0x48` | I |
| `0x7000578434` | decode helper: entity-decodes the field at `x0+0x8` through `f_7000575e00` | I |
| `0x700057843c` | decode helper: entity-decodes the field at `x0+0x20` through `f_7000575e00` | I |
| `0x7000578450` | parses element name and attributes, skips spaces, stores count at `+0x20` | I |
| `0x700057860c` | initializes node fields and links child at `+0x40` | I |
| `0x7000578650` | XML element destructor part: installs the vtable from `+0xb40` and walks the child list at `+0x70` | I |
| `0x7000578758` | destructor: calls `f_7000578650`, decodes member, then frees | I |
| `0x7000578780` | finds a named child in the list at `+0x38` by virtual name test, then decodes its text at `+0x18` | I |
| `0x70005787f0` | rebuilds attribute list via `f_7000578bfc` and reports errors | I |
| `0x7000578930` | XML start-tag handler: validates the element name with isalpha/isspace and reports "... | C |
| `0x7000578bfc` | allocates and copies a node object, stores it at `+0x68` | I |
| `0x7000578ea0` | constructs child node at `+0x108` and copies its name | I |
| `0x7000578ff0` | parses element name, skips spaces, checks nesting depth | C |
| `0x7000579110` | adds child element: constructs child, copies strings, appends via `f_70005787f0` | I |
| `0x7000579240` | virtual lookups through `+0x30` and `+0x28` then name compare | I |
| `0x70005793a0` | slot 14 of the element node: passes `+0x70` through `+0x20`, then the `+0x38` child through `+0x28` | I |
| `0x7000579420` | constructor zeroes field blocks at `+0xb0` and `+0x108` | I |
| `0x7000579540` | destructor walks children, frees them, clears vtable from `+0xb50` | I |
| `0x7000579810` | destructor: installs vtable `+0xb70`, frees child list and buffer | I |
| `0x7000579890` | destructor: installs vtable `+0xb68`, frees child list and buffer | I |
| `0x7000579910` | destructor: installs vtable `+0xb60`, frees child list and buffer | I |
| `0x7000579990` | destructor: installs vtable `+0xb58`, frees child list and buffer | I |
| `0x7000579a10` | destructor: runs `f_7000579540` then frees the element | I |
| `0x7000579a40` | matches child at `+0x38` then virtual call through `+0x20` | I |
| `0x7000579bc0` | copies element subtree, duplicating child strings with memcpy | I |
| `0x7000579e78` | stub slot 0 of `0x70021826a0`: returns 0 | I |
| `0x7000579e80` | empty function, 5 lines: vtable slot 1 of `0x7002182a60`, prologue and return only | I |
| `0x7000579e84` | stub slot 2 of `0x70021826a0`: returns 0 | I |
| `0x7000579e8c` | stub slot 3 of `0x70021826a0`: returns 0 | I |
| `0x7000579e94` | stub slot 4 of `0x70021826a0`: returns 0 | I |
| `0x7000579e9c` | stub slot 5 of `0x70021826a0`: returns 0 | I |
| `0x7000579ea4` | stub slot 6 of `0x70021826a0`: returns 0 | I |
| `0x7000579eac` | empty function, 5 lines: vtable slot 7 of `0x7002182a60`, prologue and return only | I |
| `0x7000579eb0` | stub slot 8 of `0x70021826a0`: returns 0 | I |
| `0x7000579eb8` | stub slot 9 of `0x70021826a0`: returns 0 | I |
| `0x7000579ec0` | stub slot 10 of `0x70021826a0`: returns 0 | I |
| `0x7000579ec8` | stub slot 11 of `0x70021826a0`: returns 0 | I |
| `0x7000579ed0` | destructor: releases children via `f_7000576940`, installs vtable `+0xb18` | I |
| `0x7000579f7c` | destructor: releases children and frees the element | I |
| `0x700057a030` | stub slot 1 of `0x70021826a0`: returns 0 | I |
| `0x700057a038` | stub slot 7 of `0x70021826a0`: returns 0 | I |
| `0x700057a040` | empty function, 5 lines: vtable slot 2 of `0x7002182740`, prologue and return only | I |
| `0x700057a044` | empty function, 5 lines: vtable slot 8 of `0x7002182740`, prologue and return only | I |
| `0x700057a048` | empty function, 5 lines: vtable slot 4 of `0x70021827e0`, prologue and return only | I |
| `0x700057a04c` | empty function, 5 lines: vtable slot 10 of `0x70021827e0`, prologue and return only | I |
| `0x700057a050` | empty function, 5 lines: vtable slot 5 of `0x7002182880`, prologue and return only | I |
| `0x700057a054` | empty function, 5 lines: vtable slot 11 of `0x7002182880`, prologue and return only | I |
| `0x700057a058` | empty function, 5 lines: vtable slot 0 of the element node `0x7002182920`, prologue and return only | I |
| `0x700057a05c` | empty function, 5 lines: vtable slot 6 of the element node `0x7002182920`, prologue and return only | I |
| `0x700057a060` | empty function, 5 lines: vtable slot 3 of `0x70021829c0`, prologue and return only | I |
| `0x700057a064` | empty function, 5 lines: vtable slot 9 of `0x70021829c0`, prologue and return only | I |
| `0x700057a068` | stub slot 12 of `0x70021829c0`: returns 0 | I |
| `0x700057a070` | stub slot 13 of `0x70021829c0`: returns 0 | I |
| `0x700057a078` | destroys two sub-objects at `+0x20` via `f_7000575ce4` | I |
| `0x700057a0b0` | destroys both `+0x20` sub-objects then frees the object | I |
| `0x700057a100` | destroying delete: clears vtable `+0xb58`, frees buffer, returns `0x78` | I |
| `0x700057a184` | const slot 2: returns the `0x78`-byte node size | I |
| `0x700057a18c` | clones node: operator new, memset, copies buffers, decrements `+0x7c` | I |
| `0x700057a3a8` | slot 4: decrements the `+0x70` counter and pushes the buffer `x1` onto the free list at `+0x68` | I |
| `0x700057a3c8` | slot 5: decrements the reference counter at `+0x7c` | I |
| `0x700057a3e0` | destroying delete: clears vtable `+0xb60`, frees buffer, decrements `+0x7c` | I |
| `0x700057a464` | const slot 2 of `0x7002182b60`: returns the `0x50`-byte element node size | I |
| `0x700057a46c` | slot 4 of the `0x50`-byte node: decrements `+0x70` and pushes `x1` onto the `+0x68` free list | I |
| `0x700057a48c` | slot 5 of the `0x50`-byte node: decrements the reference counter at `+0x7c` | I |
| `0x700057a4a0` | destroying delete: clears vtable `+0xb68`, frees buffer, returns `0x70` | I |
| `0x700057a524` | const slot 2 of `0x7002182ba0`: returns the `0x70`-byte node size | I |
| `0x700057a52c` | clones node: operator new, memset, copies buffers, decrements `+0x7c` | I |
| `0x700057a758` | slot 4 of the `0x70`-byte node: decrements `+0x70` and pushes `x1` onto the `+0x68` free list | I |
| `0x700057a778` | slot 5 of the `0x70`-byte node: decrements the reference counter at `+0x7c` | I |
| `0x700057a790` | destroying delete: clears vtable `+0xb70`, frees buffer, returns `0x68` | I |
| `0x700057a814` | const slot 2 of `0x7002182be0`: returns the `0x68`-byte node size | I |
| `0x700057a81c` | clones node: operator new, memset, copies buffers, decrements `+0x7c` | I |
| `0x700057aa64` | slot 4 of the `0x68`-byte node: decrements `+0x70` and pushes `x1` onto the `+0x68` free list | I |
| `0x700057aa84` | slot 5 of the `0x68`-byte node: decrements the reference counter at `+0x7c` | I |
| `0x700057aa94` | initializes decoder, checks libwebp version `f_700057b6fc`, calls `f_700057bfb0` | C |
| `0x700057ab08` | compares buffer sizes, memmoves data, calls decoder `f_700057bf80` | I |
| `0x700057abe0` | initializes bit reader state with memset and pointer stores | C |
| `0x700057acb0` | libwebp chunk helper (slot 7 of `0x7002182c88`): dispatches through the vtable at `+0x8`, 8 indirect... | I |
| `0x700057ada4` | initialises a bit-reader record: mode at `+0x10`, span at `+0x18`..`+0x28`, vtable from the global at +... | I |
| `0x700057add0` | copies bytes from buffer base`+0x18` with memcpy | I |
| `0x700057ae3c` | copies a chunk with memcpy and stores cursor at `+0x30` | I |
| `0x700057aeac` | slot 6: feeds the buffer span at `+0x18` to the virtual at `+0x48` with the length flag `x3` = 1 | I |
| `0x700057aec8` | slot 7: calls the virtual at `+0x40` over the `+0x18` span and stores the result at `+0x30` | I |
| `0x700057af00` | returns buffer pointer from `+0x20` or `+0x30` by flag at `+0x10` | I |
| `0x700057af1c` | lazily initializes a static and stores mode at `+0x10` | C |
| `0x700057b104` | guarded accessor reading global pointer at `+0xc80` and `+0xc88` | I |
| `0x700057b1c4` | vtable method reading global state at `+0xc80` and `+0xc88` | I |
| `0x700057b28c` | vtable method reading global state at `+0xc80` and `+0xc88` | I |
| `0x700057b350` | vtable method reading global state at `+0xc80` and `+0xc88` | I |
| `0x700057b41c` | returns difference of two pointers from guarded global state | I |
| `0x700057b4e0` | slot 3: subtracts the virtual `+0x10` result from the saved count, i.e. the bytes the filter consumed | I |
| `0x700057b530` | guarded accessor requiring flag at `+0x10` to be zero | I |
| `0x700057b614` | guarded accessor requiring mode at `+0x10` to equal 1 | I |
| `0x700057b6fc` | stream/decoder constructor: stores the version "`1.2.12`" and memsets its `0x20000`-byte state | C |
| `0x700057b850` | inflates a 128 KB window using zlib `f_7001a5dd00` | C |
| `0x700057ba10` | resets a decode state block with memset and two helper calls | I |
| `0x700057bb90` | copies the `0x20000`-byte window with memset and memcpy | I |
| `0x700057bd60` | copies window at `+0x44000` and stores its size at `+0xc` | I |
| `0x700057bf80` | switches on mode at `+0x20024` to copy or inflate window | I |
| `0x700057bfb0` | switches on mode at `+0x20024` to reset or copy window | I |
| `0x700057bff0` | save-data container constructor: memsets the state, zeroes `+0x134` and loads the key object via f_... | I |
| `0x700057c290` | loads "`FRONTEND/SAVEDATA_KEY.BIN`" through the guarded file-system singleton | C |
| `0x700057c3e0` | runs block decode using state at `+0x1690` via `f_70018c2b50` | I |
| `0x700057c6f0` | decodes a block from state at `+0x1690`, virtual tail dispatch | I |
| `0x700057c8d4` | no operations in the body: 7-line vtable slot 1 of the libwebp stream class `0x7002182d58` | I |
| `0x700057c8dc` | empty function, 5 lines: vtable slot 4 of the libwebp inflate class `0x7002182cf0` | I |
| `0x700057c8e0` | slot 5: calls the virtual at `+0x18` and returns 1 when that call returns zero (end of stream) | I |
| `0x700057c904` | const slot 10 of `0x7002182c88`: returns 1 | I |
| `0x700057c90c` | getter slot 0: returns the cursor at `+0x28` | I |
| `0x700057c914` | slot 1: clamps `x1` to the buffer length at `+0x20` and stores it as the cursor at `+0x28` | I |
| `0x700057c930` | slot 3: returns the buffer length as the difference of the two words at `+0x20` | I |
| `0x700057c93c` | slot 4: resets the cursor at `+0x28` to 0 | I |
| `0x700057c944` | slot 10: bounds check — 1 when `x2` bytes past the base at `+0x18` still reach `x1` | I |
| `0x700057c958` | thunk slot 0: forwards to the virtual at `+0x0` of the embedded stream at `+0x20018` | I |
| `0x700057c970` | slot 1: calls the embedded stream's virtual `+0x8` with `x1`, then returns 0 | I |
| `0x700057c9a8` | thunk slot 2: forwards to the virtual at `+0x10` of the stream at `+0x20018` | I |
| `0x700057c9c0` | thunk slot 3: forwards to the virtual at `+0x18` of the stream at `+0x20018` | I |
| `0x700057c9d8` | getter slot 5: returns the mode byte at `+0x20014` | I |
| `0x700057c9e8` | thunk slot 0: forwards to the virtual at `+0x0` of the decoder state at `+0x1698` | I |
| `0x700057c9f8` | thunk slot 2: forwards to the virtual at `+0x10` of the decoder state at `+0x1698` | I |
| `0x700057ca08` | thunk slot 3: forwards to the virtual at `+0x18` of the decoder state at `+0x1698` | I |
| `0x700057ca18` | getter slot 5: returns the byte at `+0x1690` | I |
| `0x700057ca24` | constructor: zeroes fields and installs vtable from `+0xdb0` | I |
| `0x700057ca48` | destructor: installs vtable `+0x8a0`, frees string at `+0x18` | I |
| `0x700057cad4` | destructor: calls `f_700057ca48` then frees the object | I |
| `0x700057caf8` | runs guarded setup then calls `f_700057cc00` and `f_700057e7e0` | I |
| `0x700057cc00` | pool-backed block copy: `MemAlign` for the size in `x3`, memcpy from the source, then `f_700057e7e0` fo... | I |
| `0x700057ce2c` | checks string at `+0x18` then global at `+0xd08`, returns 1 | I |
| `0x700057ce98` | const slot 5 of the player/head class `0x7002182dc0`: returns 1 | I |
| `0x700057cea0` | destroys embedded object at `x20`-8 via `f_7000a8a054` | I |
| `0x700057cf30` | concatenates records with operator new and memmove, calls `f_700057e800` | I |
| `0x700057d3dc` | rebuilds string in place via `f_700057e910`, frees old buffer | I |
| `0x700057d560` | builds a `std::string` record and sets flag at `+0x58` | C |
| `0x700057d7b0` | libwebp context init: width/height at `+0x20`, stride at `+0x28`, then `f_700057d9b0` | I |
| `0x700057d810` | resizes vector by calling `f_700057d9b0` when begin differs from end | I |
| `0x700057d8c0` | frees vector storage and stores end pointer at `+0x8` | I |
| `0x700057d938` | assigns a string of given length via `f_700057d9b0`, null returns 0 | I |
| `0x700057d9b0` | grows container storage with operator new and memcpy, calls `f_700057ea88` | C |
| `0x700057db3c` | assigns a string of length+1 through `f_700057d9b0` | I |
| `0x700057dbc0` | computes element count from byte span and reallocates via `f_700057ddc0` | I |
| `0x700057dd00` | libwebp: derives the element count of the span at `+0x0` (division by 24) and writes the stride at... | I |
| `0x700057ddc0` | allocates a 16-byte-aligned block and memsets it | I |
| `0x700057dec0` | constructs a container from another vector, copying elements with memcpy | I |
| `0x700057e170` | lazily initializes a table sized from the count at `+0x1c` | C |
| `0x700057e3d0` | calls `f_700057e170` then reports whether the range is non-empty | I |
| `0x700057e638` | slot 4: returns 1 only when both words of the handle pair at `+0x8` are non-zero | I |
| `0x700057e64c` | destructor: installs vtable `+0x8b0`, frees members, checks flag `+0x58` | I |
| `0x700057e704` | destructor variant calling `f_700000e650` when flag at `+0x58` is clear | I |
| `0x700057e7b8` | slot 4 of `0x7002182e00`: validity test — the pair at `+0x8` and the pointer at `+0x48` must all be non... | I |
| `0x700057e7e0` | throws the `std::vector` length_error: hands the "`vector`" literal at `x0+0x4c0` to `f_700000e650` | C |
| `0x700057e800` | searches container comparing keys with memcmp, returns node | I |
| `0x700057e910` | finds or inserts element, allocates node, throws via `f_700000e650` | I |
| `0x700057ea88` | `std::vector` length_error helper: calls `__throw_length_error` with the "`vector`" tag at this`+0x4c0`... | C |
| `0x700057ea9c` | empty function, 5 lines: prologue and return only (vtable `0x7002182e40` slot 0) | I |
| `0x700057eaa0` | copies four fields from table at `+0xea8` indexed by `x1` and `x2` | I |
| `0x700057eac0` | guarded global fetch then virtual call through slot `+0x10` | I |
| `0x700057eb84` | guarded global fetch then virtual call through slot `+0x18` | I |
| `0x700057ec54` | guarded global fetch then virtual call through slot `+0x20` | I |
| `0x700057ed24` | guarded global fetch then virtual call through slot `+0x40` | I |
| `0x700057eddc` | guarded global fetch then virtual call through slot `+0x60` | I |
| `0x700057eea0` | guarded global fetch then virtual call through slot `+0x58` | I |
| `0x700057ef58` | guarded global fetch then virtual call through slot `+0x38` | I |
| `0x700057f010` | guarded global fetch, virtual call through `+0x30`, then frees | I |
| `0x700057f0d4` | deleting destructor: tail-calls free on the object at `x0` (vtable `0x7002182e40` slot 1) | C |
| `0x700057f0e0` | clears 32 bytes at `x1` and frees the `f_700054b114` object | I |
| `0x700057f190` | vtable slot 185: seeds the `0x20`-byte record at `[x1+0x908]`, zeroes `+0x0`/`+0x10` and stores at `+0x20`,... | I |
| `0x700057f1bc` | constructs a statistics object and registers its table via `f_700057f740` | C |
| `0x700057f420` | builds stat-entry map with `std::string` keys starting at `+0x158` | C |
| `0x700057f740` | JSON/expression tokenizer: regex-shaped literals for numbers, quoted strings and comments, buildi... | C |

</details>
<details>
<summary><code>0x7000580000</code> to <code>0x70005bffff</code> · 119 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000580090` | guarded teardown: when byte `+0x2d8` is clear frees [`+0x2e8`], runs a `std::locale`/shared_weak_count... | I |
| `0x700058025c` | looks up or inserts hash map entry, sets flag at `+0x100` | I |
| `0x7000580330` | assigns string and vector fields of a stat record | I |
| `0x70005806ec` | one-byte setter: stores the low byte of `x1` at object `+0x89` | I |
| `0x7000580700` | reallocates a vector of three-field records via `f_7000018f6c` | I |
| `0x7000580830` | second tokenizer body in the same family (guard at `+0xc10`); reports a bad event instead of a pars... | C |
| `0x7000581080` | walks hash bucket chain at `+0x8` and calls `f_70005811d8` | I |
| `0x70005811d8` | walks bucket list and rehashes via `f_7000581340` | I |
| `0x7000581340` | rehashes table: picks next prime size and redistributes buckets | C |
| `0x70005816e0` | rehash worker: allocates new bucket array and relinks nodes | I |
| `0x7000581a88` | allocates a `0x28`-byte node and moves the entry into it | I |
| `0x7000581b70` | second map lookup walking bucket chain at `+0x8`, calls `f_7000581d3c` | I |
| `0x7000581d3c` | walks bucket list and rehashes via `f_7000581eb0` | I |
| `0x7000581eb0` | rehashes table: picks next prime and redistributes buckets | C |
| `0x7000582250` | rehash worker: allocates new buckets and relinks entries | I |
| `0x7000582600` | erases map entry: moves remaining elements, calls `f_7001206a3c` | I |
| `0x7000582968` | recursively frees both binary tree children then the node | I |
| `0x70005829c0` | allocates a vector of records, calls `f_7000582b5c` | I |
| `0x7000582b5c` | `std::vector` length_error path at this`+0x4c0`, then tail into `f_7000582b70` (the container's grow ro... | C |
| `0x7000582b70` | allocates an 8-byte control block holding `[x8+0x3c8]+0x10`, then dispatches through `f_70005832d0` w... | I |
| `0x7000582d30` | parses bracket expression, builds nodes via `f_7000583670` and `f_7000583b60` | I |
| `0x7000582fc0` | compiles a regex atom, calls `f_7000583150`, throws via `f_7000544c90` | C |
| `0x7000583150` | parses regex alternation terms, throws via `f_7000544c90` | C |
| `0x70005832d0` | splits regex term at a character found by memchr | I |
| `0x70005834a0` | splits regex group at a character found by memchr | I |
| `0x7000583670` | parses bracket expression beginning '[', calls `f_7000582b70` | I |
| `0x7000583918` | handle compare plus leading-byte range test (`0x28`..`0x5c`) that routes to `f_7000584110` / `f_70005843ec` | I |
| `0x7000583b60` | regex parser handles quantifiers, throws via `f_7000544810` | C |
| `0x7000584110` | parses a regex escape atom, throws via `f_7000540c30` | C |
| `0x70005842b0` | parses a regex group node, throws via `f_7000542810` | C |
| `0x70005843ec` | tests for '$' anchor and advances the scan pointer | I |
| `0x7000584458` | parses character class escape starting 'D', allocates a node | I |
| `0x70005845ec` | byte range check `0x30`..`0x78` on `[x19]`, then `std::string` work and dispatch; error path tails into f... | I |
| `0x7000584934` | parses alternation branches, dispatches `f_7000584cd0` and `f_70005851f4` | I |
| `0x7000584cd0` | builds a bracket range node from two characters | I |
| `0x7000584f00` | validates a two-character range, throws via `f_7000542810` | C |
| `0x7000584fc0` | builds class node, frees temporary, throws on bad range | C |
| `0x70005850a0` | same dispatch family with a `0x44`..`0x77` byte range check on `[x1]`, calling `f_70005845ec` / `f_7000543`... | I |
| `0x70005851f4` | parses quoted literal in regex, throws via `f_7000540650` | C |
| `0x7000585400` | allocates a string of length`+0x10` for a class name | I |
| `0x7000585620` | allocates a class-name node and calls `std::__get_classname` | C |
| `0x7000585790` | parses a regex escape sequence, throws via `f_7000540c30` | C |
| `0x70005859a0` | builds a regex subtree, throws via `f_7000544810` | C |
| `0x7000585db8` | parses an escape sequence and dispatches to `f_70005842b0` | I |
| `0x7000585f34` | iterates group alternatives calling `f_7000583150` and `f_7000583b60` | I |
| `0x70005861a8` | tests for '$' anchor and advances the pointer | I |
| `0x700058621c` | advances past a quote and parses literal via `f_70005851f4` | C |
| `0x70005862e0` | builds a locale/formatting object (operator new plus `std::locale`) and stores its handle through f... | I |
| `0x7000586504` | `std::vector` length_error path at this`+0x4c0`, forwarded on to `f_7000586518` | C |
| `0x7000586518` | shortest variant: length_error with the "`vector`" tag at this`+0x4c0`, no tail call after it | C |
| `0x7000586530` | duplicates a vector of records via `f_7000582b5c` | I |
| `0x70005866d0` | inserts into hash table, rehashes with `__next_prime`, calls `f_70012059f0` | C |
| `0x7000586b40` | inserts into hash table, rehashes with `__next_prime`, calls `f_7001206120` | C |
| `0x7000586fc0` | reallocates a vector of 32-byte elements, calls `f_7000587100` | I |
| `0x7000587100` | passes field at `+0x8` to tree destroyer `f_70005872fc` | I |
| `0x7000587110` | advances a `0x70`-byte counter record and stores timestamp at `+0x370` | I |
| `0x70005871f0` | walks list at global `+0x900`, calls `f_70000571c0` and frees | I |
| `0x70005872fc` | recursively frees both binary tree children then the node | I |
| `0x7000587350` | converts a time via mktime to chrono and stores it at `+0x8` | C |
| `0x7000587410` | returns the constant 0, no other work | I |
| `0x7000587420` | replaces callback at `+0x3c0` and releases the old one | I |
| `0x7000587478` | forwards field at `+0x48` to Dear `ImGui` helper `f_7000505950` | C |
| `0x7000587490` | do-once guard: sets byte `+0x3b0` and clears the pointer at `+0x3a0` only when the byte was 0 | I |
| `0x70005874c0` | `ImGui` debug panel tick: gated on byte `+0x838`, runs `f_7000587790` then tears down via `f_7000588740`... | C |
| `0x7000587790` | builds the `ImGui` node graph: allocates nodes, walks the list at `+0x38`, serializes group_size and... | C |
| `0x7000587b10` | `ImGui` node writer for the `group_size` field: builds a small name (bytes 6c 6f 63 61) and pushes... | C |
| `0x7000587d70` | frees node and children depending on type at `+0x18` | I |
| `0x7000587e2c` | opens a file with fopen and parses it through `std::filebuf` | C |
| `0x7000587ff0` | serializes one graph `node:` writes the node/link/pin/`selection` keys and `std::to_string` ids, th... | C |
| `0x7000588714` | destructor: calls `f_70005888f0` then frees the object | I |
| `0x7000588740` | frees the element array living at `+0x10`: memmove of the survivors plus operator delete of the old... | I |
| `0x7000588880` | calls Dear `ImGui` helper on objects at `+0x68` and `+0x80` | C |
| `0x70005888f0` | destructor: clears block at `+0xf18` and resets `+0x440` pointer | I |
| `0x70005889bc` | empty function, 5 lines: prologue and return only (vtable `0x7002183f28` slot 2) | I |
| `0x70005889c0` | empty function, 5 lines: prologue and return only (vtable `0x7002183f28` slot 3) | I |
| `0x70005889c4` | empty function, 5 lines: prologue and return only (vtable `0x7002183f28` slot 4) | I |
| `0x70005889c8` | unreachable trap stub, 1 `rt_udf` site, in vtable `0x7002183f28` slot 5 (8-byte body) | I |
| `0x70005889d0` | do-once init: sets byte `+0x438` and clears the pointer at `+0x430` when the flag was clear | I |
| `0x7000588a00` | same pattern one field over: sets byte `+0x448` and zeroes the pointer at `+0x440` | I |
| `0x7000588a30` | recursively frees children, clears type at `+0x18`, frees node | I |
| `0x7000588b04` | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000588b18` | C |
| `0x7000588b18` | `std::vector` length_error path at this`+0x4c0`, tail into `f_7000588b2c` (the `ImGui` container code) | C |
| `0x7000588b2c` | variant tag copy: stores `[x1+0x18]` at `+0x18`, branches on tags 1..4 using the table at `+0x848`, cle... | I |
| `0x7000588c20` | switches on type at `x1` and frees the subtree via `f_7000588a30` | I |
| `0x7000588ce4` | library variant `operator[]`: switches on the tag at `+0x18` and asserts when the type is unsupported | C |
| `0x7000588d60` | variant `push_back`: resets the tag at `+0x18` to 2, zeroes the payload pair and asserts on unsuppo... | C |
| `0x7000588dec` | variant compare/copy: compares the tags at `+0x18` and copies the four-word payload when they match... | I |
| `0x7000588fb8` | tears down a local string stream with ios_base and basic_streambuf calls | I |
| `0x7000589120` | JSON value printer: emits `null`, `true`, `false` or the number through `std::ostream` | C |
| `0x70005896e4` | reads the counter at `+0x108`, locale work when at least 1 | I |
| `0x70005897c0` | reallocates a string element, copying with memmove after operator new | I |
| `0x70005899a0` | reallocates a vector of 32-byte elements, freeing the old buffer | I |
| `0x7000589ae0` | returns zero | I |
| `0x7000589af0` | returns one | I |
| `0x7000589b00` | zero-fills a `0x9e0`-byte object, stores a pointer, tails an init | I |
| `0x7000589b08` | fills the crash dying-message region: memsets `0x9e0` bytes with the build stamp and pool usage, th... | C |
| `0x7000589bd0` | concatenates a path string for index up to 5, tail `f_70001fffc0` | I |
| `0x7000589d18` | logs "`HInning: %d`": passes the inning number at `x1+0x5fc` to the formatter `f_700058a0e0` with the... | C |
| `0x7000589d2c` | logs "`Score: %d to %d`" from two ints, first zeroing the 16-byte string at `+0xd0` | C |
| `0x7000589d44` | resets the screen-name block at `+0x160`: clears five `std::strings` from `+0x190` to `+0x1d0`, then writ... | C |
| `0x7000589de8` | formats "`Module: %s`" from the name at `x1+0x83e` into the buffer at `x0+0x40` | C |
| `0x7000589dfc` | dumps the game-state header: inning, score and a stadium name with the `_Day`/`_Night` suffix cho... | C |
| `0x7000589ee4` | maps a game-mode/season code to its tag (`SEASON`, `PLYFFS`, `AMTEUR`, `HRDRBY`, `SPRNGT`), defau... | C |
| `0x700058a0cc` | logs "`Online: %d`" with the low bit of `x1` into the buffer at `x0+0x60` | C |
| `0x700058a0e0` | formats a message with vsnprintf from a stack va_list | I |
| `0x700058a164` | resets the state block from `+0x8` to `+0xe0` to the none defaults and formats the `GameState`/`PauseSta`... | C |
| `0x700058a200` | per-thread trace printer: formats the thread-tagged arrow line with `nn::os::GetCurrentThread`, the... | C |
| `0x700058a49c` | vsnprintf into a `0x200`-byte buffer, then NUL at `+0x1ff` | I |
| `0x700058a520` | empty function, 5 lines: prologue and return only (reached from the test-message path `0x70005ed220`) | I |
| `0x700058a524` | copies the string at `+0xb88` with strcpy | I |
| `0x700058a540` | loads `changelist.txt` into memory, atoi's the changelist number and prints the `ERROR` messages... | C |
| `0x700058a760` | zeroes a chain of flag bytes reached through `+0xb88`, `+0xb90`, `+0xb98` up to `+0xbf8`; carries the pla... | C |
| `0x700058a850` | getter: returns the byte at this`+0x311` | I |
| `0x700058a860` | allocates min(strlen,`0x3f`)+1 bytes and copies the string | I |
| `0x700058a8b0` | empty body; returns without touching state | H |
| `0x700058a8c0` | copies 16 bytes from `x0` into the object at `+0x970` | I |
| `0x700058a8e0` | copies vectors from `+0x970` and resets counters at `+0x158` and `+0x160` | I |
| `0x700058a910` | getter: returns the 32-bit field at this`+0x148` | I |
| `0x700058a920` | setter: stores the first argument `x0` at this`+0x158` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
