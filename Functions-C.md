`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

Region C holds 13,145 functions from `0x7000c00000` to `0x7000ffffff`. 3,355 carry their own evidence: 0 are named by a symbol or an import, and the rest quote a string, a file name or a library. The other 9,790 are known only by their shape or their callers; they are counted at the foot of this page and per 256 KB window on [Function census](Function-census).

## Named and string-bearing functions

3,355 functions, in address order, folded in 256 KB bands.

<details>
<summary><code>0x7000c00000</code> – <code>0x7000c3ffff</code> · 569 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000c0006c` | `0x1e8` | 0 | handles the Amateur big-board player-card commands: Prev/NextBigBoardPlayer and Prev/NextProspect... | body read (batch main-072) |
| `0x7000c0038c` | `0x48` | 0 | sets franchise option 8 through `f_700076c360` | body read (batch 098) |
| `0x7000c0042c` | `0x48` | 0 | sets franchise option 9 through `f_700076c360` | body read (batch 098) |
| `0x7000c00660` | `0x10` | 0 | one-instruction forwarder to the scout-page command builder that uses CURR_SCOUT_INDEX | body read (batch main-072) |
| `0x7000c00670` | `0x4b4` | 1 | fills the `0x4c0`-byte scout-page block at +`0xf78` with CURRENT_PAGE, DAYS_UNTIL_SIGN and CURR_SCOUT... | body read (batch main-072) |
| `0x7000c00bc8` | `0xb8` | 0 | AmateurBigBoard slot 6 activate: clears +`0x58a`/+`0x58d`, stores a boolean at +`0x58b`, then tail-call... | body read (batch main-072) |
| `0x7000c01378` | 0x4 | 0 | AmateurBigBoard slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c0137c` | `0xd7c` | 0 | AmateurBigBoard slot 8 board update: resets the list via `f_7000df0e34` then fills the row widgets... | body read (batch main-072) |
| `0x7000c02790` | `0x16b4` | 1 | loads the amateur big board from the save data: franchise_id, big_board_type, calendar_date, budg... | body read (batch main-072) |
| `0x7000c045f4` | 0xc | 0 | returns &object[`0xa10`], the AmateurBigBoard widget's sub-view accessor | body read (batch main-072) |
| `0x7000c04624` | 0x4 | 0 | free-tail stub for vtable `0x70021bc800` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c04a30` | `0x330` | 0 | builds and posts the AmateurDraftSimmed event from franchise_id, season_date and num_picks | body read (batch main-072) |
| `0x7000c05d50` | `0x260` | 0 | appends names with strlen/strcat into buffer at +`0x5e8c` | body read (batch 098) |
| `0x7000c05ff4` | `0x118` | 0 | sets the 16-bit field at +`0x6194` to `0xffff` and rebuilds the ResultsTableLeft/ResultsTableRight views | body read (batch main-072) |
| `0x7000c06170` | `0x1c8` | 0 | dispatches the DraftQueue / AmateurList / RoundPick table actions for the amateur draft screen | body read (batch main-072) |
| `0x7000c06338` | `0x13c` | 0 | handles DraftQueue/AmateurList/RoundPick commands and refreshes the ResultsTableLeft / ResultsTab... | body read (batch main-072) |
| `0x7000c06474` | `0x1dc` | 0 | handles the PlayerCardPrev/NextPickedPlayer and PlayerCardPrevQueuePlayer commands of the draft s... | body read (batch main-072) |
| `0x7000c06c80` | `0x10` | 0 | forwarder to the draft-page command builder that uses IS_USER_TEAM_INX | body read (batch main-072) |
| `0x7000c06c90` | `0x3d4` | 1 | fills the `0x3e0`-byte draft-page block at +`0x388` with IS_IN_QUEUE/IS_DRAFTING/IS_ON_CLOCK/IS_USER_... | body read (batch main-072) |
| `0x7000c07424` | 0x4 | 0 | AmateurDraftBoard slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c07428` | `0x774` | 0 | AmateurDraftBoard slot 8 draw: resets via `f_7000df0e34`, then builds the rows through `f_7000c07b9c`... | body read (batch main-072) |
| `0x7000c07d00` | `0xe0` | 3 | builds a name with strcpy from the +`0x5e80` id | body read (batch 098) |
| `0x7000c07de0` | `0xe0` | 2 | copies one of two names with strcpy based on mode | body read (batch 098) |
| `0x7000c08e34` | 0xc | 0 | returns &object[`0xed1`], the AmateurDraftBoard widget's sub-view accessor | body read (batch main-072) |
| `0x7000c08e64` | 0x4 | 0 | free-tail stub for vtable `0x70021bcc90` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c08fa0` | `0x10` | 0 | forwarder to the World Series lottery page builder that uses WORLD_SERIES_WINNER | body read (batch main-072) |
| `0x7000c08fb0` | `0x114` | 1 | fills the `0x100`-byte lottery block at +`0x4b8` with WORLD_SERIES_WINNER, PRE_LOTTERY, POST_LOTTERY... | body read (batch main-072) |
| `0x7000c09444` | `0x4c` | 0 | AmateurLottery slot 6 init: calls `f_700076ab04`, stores the `f_700185c420` result at +`0x458`, then f_... | body read (batch main-072) |
| `0x7000c09800` | 0x4 | 0 | AmateurLottery slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c09804` | `0x300` | 0 | AmateurLottery slot 8 draw: formats each pick's odds with snprintf using `"%.2f%%"` and fills the l... | body read (batch main-072) |
| `0x7000c09b28` | 0xc | 0 | returns &object[`0x76e`], the AmateurLottery widget's accessor | body read (batch main-072) |
| `0x7000c09b58` | 0x4 | 0 | free-tail stub for vtable `0x70021bcd60` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c09ca0` | `0x10` | 1 | forwarder to the draft TABLE_INDEX page builder at `f_7000c09cb0` | body read (batch main-072) |
| `0x7000c09cb0` | `0x11c` | 1 | fills the draft-table block at +`0x5a8` with PLAYER/IS_VALID/DATA/TABLE_INDEX/NUM_DRAFTED/NO_PLAYER... | body read (batch main-072) |
| `0x7000c0a37c` | `0xc4` | 0 | handles the PlayerCardPrevPlayer / PlayerCardNextPlayer commands and returns 2 when the +`0xa8` ind... | body read (batch main-072) |
| `0x7000c0a440` | `0x168` | 0 | ViewDraftPicks slot 8 draw: resets via `f_7000df0e34` and shows the "No Players" placeholder throug... | body read (batch main-072) |
| `0x7000c0a86c` | 0x4 | 1 | ViewDraftPicks destructor slot: tail-calls the widget destructor `f_70007e10f0` | body read (batch main-072) |
| `0x7000c0a894` | `0x1dc` | 0 | ViewDraftPicks slot 6 setup: memsets the view, reads the TempPoolName pool via `f_700055b900`, then... | body read (batch main-072) |
| `0x7000c0aadc` | 0xc | 0 | returns &object[`0x7d7`], the ViewDraftPicks widget's accessor | body read (batch main-072) |
| `0x7000c0ab0c` | 0x4 | 0 | free-tail stub for vtable `0x70021bce90` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c0acc0` | `0x10` | 0 | forwarder to the page builder that uses CONTROLLER_IS_CAPTAIN | body read (batch main-072) |
| `0x7000c0acd0` | `0x264` | 1 | fills the `0x1c8`-byte block at +`0x790` with SEASON/TOP_LEVEL/INBOX/ONLINE/FE_TEXTURE/SCOUT entries,... | body read (batch main-072) |
| `0x7000c0af64` | 0x4 | 1 | TeamSelect destructor slot: tail-calls `f_7000aa7088` | body read (batch main-072) |
| `0x7000c0af8c` | `0x3a4` | 0 | TeamSelect slot 2: dispatches the team-select commands with strcmp on "TeamSelect" and rebuilds t... | body read (batch main-072) |
| `0x7000c0b330` | `0x10` | 0 | forwarder to the TEXTURE page entry builder | body read (batch main-072) |
| `0x7000c0b340` | `0x38` | 1 | fills a `0x20`-byte TEXTURE entry at +`0x7b8` from the +`0xe80` resource handle, then tail `f_7000df0950` | body read (batch main-072) |
| `0x7000c0b378` | `0xe8` | 1 | builds TeamSelect list via `f_7000df0e34`, branches on mode 1 | body read (batch 098) |
| `0x7000c0b460` | `0x70` | 0 | allocates `0x78` bytes and fills them from +`0xc98` FE system | body read (batch 098) |
| `0x7000c0b4d0` | 0x4 | 0 | front-end system object slot 1: deleting destructor that tail-calls free | body read (batch main-072) |
| `0x7000c0b4d4` | `0x54` | 0 | allocates `0x10` bytes and loads the roster file via `f_70009a385c` | body read (batch 098) |
| `0x7000c0b568` | `0x38` | 1 | registers a SoundMan object, storing it at +`0xa58` | body read (batch 098) |
| `0x7000c0b5dc` | `0x5c` | 0 | front-end audio slot 2: tears down UmpireBaseAudio and PA_Announcer, then tails into the FEPlayBy... | body read (batch main-072) |
| `0x7000c0b860` | `0x70` | 0 | FE_InitSettings: registers the two scene-sound names at +`0x6e4` and +`0xe86` through `f_70003e83fc` wi... | body read (batch main-072) |
| `0x7000c0b8d0` | `0xa50` | 2 | walks the live-game base runners and logs "Found runner at index %d" for each one found | body read (batch main-072) |
| `0x7000c0c380` | `0x10` | 0 | forwarder to the INNING_SCORES scorebug page builder | body read (batch main-072) |
| `0x7000c0c390` | `0x410` | 1 | fills the +`0xac8` scorebug block with CURR_BATTER, CURR_PITCHER, OUTS, CUR_INNING and RUNNERS plus... | body read (batch main-072) |
| `0x7000c0c7a0` | `0x63c` | 1 | GameInProgress slot 8 draw: chooses between TODAY'S / SPRING / PLAYOFF / SEASON STATS and fills t... | body read (batch main-072) |
| `0x7000c0ce4c` | `0x84` | 1 | resets the GameInProgress view: memsets `0x130` bytes at +`0xa8`, clears +`0x98`, then calls `f_7000c0ced0` | body read (batch main-072) |
| `0x7000c0d028` | 0x4 | 2 | GameInProgressView destructor slot: tail-calls the widget destructor `f_70007e10f0` | body read (batch main-072) |
| `0x7000c0d08c` | 0x4 | 0 | GameInProgress slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c0d090` | `0x168` | 1 | formats text with snprintf after `f_7001823640` lookup | body read (batch 098) |
| `0x7000c0d330` | 0xc | 0 | returns &object[`0x7f2`], the GameInProgress widget's accessor | body read (batch main-072) |
| `0x7000c0d360` | 0x4 | 0 | free-tail stub for vtable `0x70021bd298` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c0d4f0` | `0x1cc` | 0 | reads the chosen_roster argument and applies it through the ModeEntryRoster event path | body read (batch main-072) |
| `0x7000c0d728` | `0x90` | 0 | parses a ROAD TO THE SHOW argument via `f_7000d74ba4` then `f_7000d75160` | body read (batch 098) |
| `0x7000c0d82c` | `0x70` | 0 | parses the command argument with atoi and strcasecmp against "true" and applies it via `f_700076c990` | body read (batch main-072) |
| `0x7000c0d8d4` | `0x8c` | 0 | looks up the "Announcements" image table and shows the image widget through `f_70007df6f8` / f_7000... | body read (batch main-072) |
| `0x7000c0d960` | `0x10` | 0 | forwarder to the SHOW_DYNAMIC_PANELS page builder | body read (batch main-072) |
| `0x7000c0d970` | `0xdc` | 1 | fills the `0x80`-byte panel block at +`0xc58` with HAS_ANNOUNCEMENTS, ANNOUNCMENT_NUMBER, SHOW_DYNAMI... | body read (batch main-072) |
| `0x7000c0da4c` | `0xb4` | 0 | GameModesMain slot 6: initialises SaveUtil and the announcement panels, then tails into `f_7000c0db00` | body read (batch main-072) |
| `0x7000c0db00` | `0x154` | 1 | builds the DYNAMIC_PANELS list: looks up the "Tiles" / "item" nodes and creates CARD_%d_%d items | body read (batch main-072) |
| `0x7000c0dc54` | `0x18` | 0 | GameModesMain slot 7: calls `f_70007df4d0` then the ResetOnlineKeyboardState helper `f_70004dde54` | body read (batch main-072) |
| `0x7000c0dc6c` | `0x2b8` | 0 | GameModesMain slot 8 draw: walks the Announcements entries (total, total_time, image, display_tim... | body read (batch main-072) |
| `0x7000c0df5c` | 0x4 | 1 | GameModesMain destructor slot: tail-calls `f_7000ab41f8` | body read (batch main-072) |
| `0x7000c0df84` | 0xc | 0 | returns &object[`0x84e`], the GameModesMain widget's accessor | body read (batch main-072) |
| `0x7000c0dfb4` | 0x4 | 0 | free-tail stub for vtable `0x70021bd4a0` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c0e0e4` | 0x4 | 0 | free-tail stub for vtable `0x70021bd508` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c0e0e8` | `0x248` | 0 | libc++ `std::basic_string` assignment: strlen of `x1`, memmove into the object at `x0`, old buffer rele... | body read (batch main-072) |
| `0x7000c0e330` | `0x160` | 1 | libc++ `std::basic_string` second assign path: strlen/memmove based rewrite of the object at `x0`, ca... | body read (batch main-072) |
| `0x7000c0e490` | 0x8 | 1 | vtable `0x70021bd508` slot 4: returns the +`0x18` pointer (basic_string data accessor) | body read (batch main-072) |
| `0x7000c0e6c8` | `0x94` | 1 | formats the value from `f_7000c9d404` with snprintf | body read (batch 098) |
| `0x7000c0e75c` | `0x74` | 1 | renders progress text with `f_7000c9dde0` and snprintf | body read (batch 098) |
| `0x7000c0e7d0` | `0x704` | 5 | builds the GM_DATA owner-expectations record from rating, rating_delta, security, contract and te... | body read (batch main-072) |
| `0x7000c0eed4` | `0xb4` | 2 | formats a string via snprintf after `f_7000c9dde0` | body read (batch 098) |
| `0x7000c0f0b0` | 0x4 | 1 | LaunchPad destructor slot: tail-calls the widget destructor `f_70007e10f0` | body read (batch main-072) |
| `0x7000c0f0d8` | `0x160` | 0 | LaunchPad slot 6 init: queries modes 1 and 2 via `f_7001824b74`, wires the launch-pad entries and t... | body read (batch main-072) |
| `0x7000c0f238` | 0x8 | 0 | LaunchPad slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c0f240` | `0x10` | 0 | forwarder to the page builder that uses IS_ALL_STAR_GAME | body read (batch main-072) |
| `0x7000c0f250` | `0xa0` | 1 | fills the `0x60`-byte block at +`0xcf0` with PITCHER, IS_ALL_STAR_GAME and VIEWED_TEAM, then tail f_7... | body read (batch main-072) |
| `0x7000c0f2f0` | `0x16c` | 0 | LaunchPad slot 8 draw: resets via `f_7000df0e34` then fills the launch-pad tiles from `f_700181c7f8`... | body read (batch main-072) |
| `0x7000c0f45c` | 0xc | 0 | returns &object[`0x7a1`], the LaunchPad widget's accessor | body read (batch main-072) |
| `0x7000c0f48c` | 0x4 | 0 | free-tail stub for vtable `0x70021bd6a8` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c0f5c0` | `0x150` | 0 | handles the "RIGHT" command argument: strcasecmp against it, then routes into `f_700181a81c` | body read (batch main-072) |
| `0x7000c0f710` | `0x10` | 0 | forwarder to the page builder that uses BATTERS_STRIKEOUTS | body read (batch main-072) |
| `0x7000c0f720` | `0x1a0` | 1 | fills the `0x180`-byte block at +`0xea0` with PLAYER, VALID_PLAYER, BATTERS_AT_BATS, NUM_PITCHERS, NU... | body read (batch main-072) |
| `0x7000c0f8c0` | `0x404` | 0 | MatchupStats slot 8 draw: resets via `f_7000df0e34` and rebuilds the matchup rows by table index (L... | body read (batch main-072) |
| `0x7000c0fd00` | `0x16c` | 0 | MatchupStats slot 6: clears +`0x98` and +`0x10`, walks the players and logs "Number of players with m... | body read (batch main-072) |
| `0x7000c0fe6c` | 0x4 | 0 | MatchupStats slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c0fe94` | 0xc | 0 | returns &object[`0xd6a`], the MatchupStats widget's accessor | body read (batch main-072) |
| `0x7000c0fec4` | 0x4 | 0 | free-tail stub for vtable `0x70021bd790` (slot 1 of 6) | body read (batch main-072) |
| `0x7000c10058` | 0x4 | 1 | LockerMain destructor slot: tail-calls the widget destructor `f_70007e10f0` | body read (batch main-072) |
| `0x7000c10080` | 0x4 | 0 | LockerMain slot 6: forwarder to `f_70007df4cc` | body read (batch main-072) |
| `0x7000c10084` | 0x4 | 0 | LockerMain slot 7: forwarder to `f_70007df4d0` | body read (batch main-072) |
| `0x7000c10088` | `0x3c` | 0 | LockerMain slot 8: copies the 32-bit id at `x1`+0x0 onto the stack and calls `f_7000df0aa0` with the... | body read (batch main-072) |
| `0x7000c100c4` | 0xc | 0 | returns &object[`0xfe2`], the LockerMain widget's accessor | body read (batch main-072) |
| `0x7000c10100` | `0x10` | 0 | forwarder to the page builder that uses TOTAL_COLLECTED | body read (batch main-072) |
| `0x7000c10110` | `0xec` | 1 | fills the collection-progress entry behind the +`0xa78` handle with TOTAL_COLLECTED and COLLECTION_... | body read (batch main-072) |
| `0x7000c101fc` | `0x80` | 0 | reads the collection-group index at +`0x9c` (limited to `0x270`) and rebuilds the `"collection_groups"`... | body read (batch main-072) |
| `0x7000c1027c` | `0x94` | 0 | writes the collection_group_id at +`0x9c` and rebuilds the "collections" DATA_CS list through f_700... | body read (batch main-072) |
| `0x7000c10310` | `0x2a0` | 0 | writes collection_id, page and per_page from +`0xa0`/+`0xa4`, then builds the CARD%d reward items and... | body read (batch main-072) |
| `0x7000c105b0` | `0x47c` | 0 | writes collection_id from +`0xa0` and rebuilds the DATA_C items, collection_index and item_ids list | body read (batch main-072) |
| `0x7000c10a2c` | `0x78` | 0 | reads the DATA_C_CURRENT item_id argument, looks it up via `f_70007dbf20` and applies it with f_700... | body read (batch main-072) |
| `0x7000c10aa4` | `0xc8` | 0 | reads the total_pages argument with atoi into the +`0xa4` page count and rebuilds the collection pa... | body read (batch main-072) |
| `0x7000c10b90` | `0x140` | 0 | looks up the DATA_CGS collection_group record and the DATA_CS collection record, resolving the gr... | body read (batch main-073) |
| `0x7000c10cd0` | `0xdc` | 0 | resolves DATA_C_CURRENT then the items/item record reached at +`0x384` | body read (batch main-073) |
| `0x7000c10dac` | `0xf4` | 0 | resolves DATA_C_REWARD_ITEM and its rewards/reward/item records at +`0x7d1` | body read (batch main-073) |
| `0x7000c10ea0` | `0x90` | 0 | tests for DATA_C_CURRENT at +`0x384` and returns 2 when the lookup fails | body read (batch main-073) |
| `0x7000c10f30` | `0x170` | 0 | scans the items table by collection_index and reads the quantity and is_collectable fields | body read (batch main-073) |
| `0x7000c110a0` | `0xe0` | 0 | reads collection_index and quantity from DATA_C_CURRENT and calls `f_7000c117d0` with them | body read (batch main-073) |
| `0x7000c11180` | `0x108` | 0 | walks the items/item list at record offset +`0x8fe` looking for a collection_index | body read (batch main-073) |
| `0x7000c112a0` | `0x138` | 0 | builds the COLLECT OPTIONS menu entries (View in Marketplace, Auto Select) for a collectable card | body read (batch main-073) |
| `0x7000c114fc` | `0xe4` | 0 | formats a FIRST_CARD_%d key from the id table at +`0xa78` and fills the list row | body read (batch main-073) |
| `0x7000c115e0` | `0x1f0` | 1 | populates the collection card list, walking items/item and building FIRST_CARD_%d keys | body read (batch main-073) |
| `0x7000c117d0` | `0xf8` | 4 | copies +`0xb4` into +`0xb0`, then finds the items/item entry at +`0x8fe` by collection_index | body read (batch main-073) |
| `0x7000c118fc` | `0x248` | 0 | string-holder virtual slot 2: checks the +`0x18` length against `x3`, then grows and copies with strl... | body read (batch main-073) |
| `0x7000c11b44` | `0x160` | 1 | string-holder virtual slot 3: same +`0x18` length check, shorter strlen/memmove copy path; entered... | body read (batch main-073) |
| `0x7000c11fd0` | `0x118` | 1 | vtable `0x700215c000` slot 447: fills an invite/buddy descriptor (sizes `0x80`, name at +`0x18`, +`0x28`... | body read (batch main-073) |
| `0x7000c120e8` | `0x178` | 0 | builds the LG_CREATE_LIST league_settings/game_settings request and calls `f_7000c13af0` for the pl... | body read (batch main-073) |
| `0x7000c12260` | `0x360` | 0 | league-creation reply: fills the LG_CREATE_GAME_LIST fields for the new league and snprintf's its id | body read (batch main-073) |
| `0x7000c125c0` | `0x570` | 0 | player search: packs search_text/substring/search_type/result_limit and walks the players/player... | body read (batch main-073) |
| `0x7000c12b30` | `0x1e8` | 1 | continuation of the search flow: appends the name field to the LG_CREATE_LIST entry | body read (batch main-073) |
| `0x7000c12d74` | `0x11c` | 0 | handler for the Enter Username dialog: stores the typed string and atoi's the selected index | body read (batch main-073) |
| `0x7000c12e90` | `0x22c` | 0 | walks the BuddyList container at +`0x20e` and fills the friend rows | body read (batch main-073) |
| `0x7000c130bc` | `0x1c4` | 0 | builds a string from the BuddyList table, reserving strlen+`0x10` bytes and comparing the result ag... | body read (batch main-073) |
| `0x7000c13280` | `0x1c4` | 1 | same string build as `0x7000c130bc` but reading the InvitedTable table | body read (batch main-073) |
| `0x7000c13484` | `0x8c` | 0 | parses a number with strtoul into the +`0xb8` field | body read (batch 098) |
| `0x7000c13510` | `0x60` | 0 | builds the 3-entry invite menu (Invite Friend, Invite By Name, Cancel) by packing label bytes and... | body read (batch main-073) |
| `0x7000c13570` | `0x14c` | 0 | fills the SEARCH RESULTS prompt and snprintf's No players found matching %s. when the search came... | body read (batch main-073) |
| `0x7000c13af0` | `0x15c` | 1 | reads the playoff_teams option and applies it alongside max_teams to the new league | body read (batch main-073) |
| `0x7000c13c80` | `0x248` | 0 | string-holder virtual slot 2: +`0x18` length check, then the strlen/memmove grow-and-copy path | body read (batch main-073) |
| `0x7000c13ec8` | `0x160` | 1 | string-holder virtual slot 3: same +`0x18` length check then the copy path, called from slot 2 | body read (batch main-073) |
| `0x7000c14620` | `0x1cc` | 4 | copies a string then memmoves into the `f_7000c147ec` vector | body read (batch 098) |
| `0x7000c147ec` | `0x14` | 2 | `std::vector` length_error path: adds `0x4c0` to `x0`, calls the length_error thrower, then tails f_700... | body read (batch main-073) |
| `0x7000c148c0` | `0x320` | 0 | builds a Leagues record with commissioner_platform_id via `f_7000937d90` | body read (batch 098) |
| `0x7000c14be0` | `0x240` | 0 | builds the league_ids list into a `0x400`-byte buffer using memmove and `f_7000a14e70` | body read (batch main-073) |
| `0x7000c14e20` | `0x40` | 0 | looks up the MY_LEAGUES_DATA record at +`0x610` and hands the found object to `f_70007dc2bc` | body read (batch main-073) |
| `0x7000c14e60` | `0x88` | 0 | logs the `stats.bin` read failure with `f_70009a34ac` | body read (batch 098) |
| `0x7000c14ee8` | `0x44` | 0 | reports a `stats.bin` failure then calls `f_7001824c18`(`0x13`) | body read (batch 098) |
| `0x7000c14f2c` | `0xf8` | 0 | reads MY_LEAGUES_DATA_CURRENT and searches it for the matching mlb_team_id | body read (batch main-073) |
| `0x7000c15230` | `0x230` | 0 | serialises an lg_Entry record with memmove and `f_70000e3894` | body read (batch 098) |
| `0x7000c15494` | `0x248` | 0 | string-holder virtual slot 2: +`0x18` length check, then strlen/memmove grow-and-copy | body read (batch main-073) |
| `0x7000c156dc` | `0x160` | 1 | string-holder virtual slot 3: +`0x18` length check then the copy path, called from slot 2 | body read (batch main-073) |
| `0x7000c15b90` | `0x3c0` | 0 | builds the `0x4000`-byte league-browser query from search_text, sort_column, sort_ascending and page | body read (batch main-073) |
| `0x7000c15f50` | `0xbc` | 0 | reads FIND_DATA_CURRENT at +`0x829` and resolves the currently selected league record | body read (batch main-073) |
| `0x7000c1600c` | `0x1a4` | 0 | fills the league-option fields (num_teams, membership, atmosphere, the three difficulty settings)... | body read (batch main-073) |
| `0x7000c161b0` | `0xd0` | 0 | compares the request name with FORMING, FRIENDS, LEAGUENAME and COMNAME and sets the byte at +`0xb8` | body read (batch main-073) |
| `0x7000c16280` | `0x120` | 0 | handles the FIND_DATA/leagues reply: atoi's total_pages and stores the paging count | body read (batch main-073) |
| `0x7000c163a0` | `0x168` | 0 | the Search button handler: collects the typed text and atoi's the selected result index | body read (batch main-073) |
| `0x7000c16534` | `0x198` | 0 | reads FIND_DATA_CURRENT and compares commissioner_platform / commissioner_platform_id to pick the... | body read (batch main-073) |
| `0x7000c166cc` | `0x200` | 1 | builds the league popup entries (League Options, Join League, View Members) from FIND_DATA_CURRENT | body read (batch main-073) |
| `0x7000c16b4c` | `0x248` | 0 | string-holder virtual slot 2: +`0x18` length check, then grows and copies with strlen/memmove | body read (batch main-073) |
| `0x7000c16d94` | `0x160` | 1 | string-holder virtual slot 3: +`0x18` length check then the copy path, called from slot 2 | body read (batch main-073) |
| `0x7000c17210` | `0x21c` | 0 | builds the LG_GAMES request with dynamic_filters and ary_moment from league_id and mlb_team_id | body read (batch main-073) |
| `0x7000c1742c` | `0xc4` | 0 | resolves the CURRENT_GAME record at +`0xe24` by league_id and league_game_id | body read (batch main-073) |
| `0x7000c174f0` | `0x480` | 0 | builds a league game-entry row from CURRENT_GAME fields (has_winner, NO_STATS, SINGLE) through th... | body read (batch main-073) |
| `0x7000c17970` | `0x1b0` | 0 | walks the LG_GAMES/league_games/league_game table filling has_winner, opp_mlb_team_id and opp_pla... | body read (batch main-073) |
| `0x7000c17b20` | `0x84c` | 0 | the league game viewer: fills league.team_view from the LG_GAMES team data, including innings, us... | body read (batch main-073) |
| `0x7000c1836c` | `0x88` | 0 | compares the request key against CURRENT and OPPONENT and sets the side flag at +`0xc9` | body read (batch main-073) |
| `0x7000c183f4` | `0x84` | 0 | reads the can_sim flag from the LG_GAMES league_team record and reports it as a boolean | body read (batch main-073) |
| `0x7000c185bc` | `0x60` | 0 | lg_GameManagement slot 7: bounds-checks the entry against the CC_FILTER list, then re-selects it | body read (batch main-073) |
| `0x7000c18624` | `0x84` | 0 | fills the league_team_stats request from league_id and mlb_team_id, reading the mode byte at +`0xcd` | body read (batch main-073) |
| `0x7000c1873c` | `0x248` | 0 | string-holder virtual slot 2: +`0x18` length check, then strlen/memmove grow-and-copy | body read (batch main-073) |
| `0x7000c18984` | `0x160` | 1 | string-holder virtual slot 3: +`0x18` length check then the copy path, called from slot 2 | body read (batch main-073) |
| `0x7000c18cf0` | `0x378` | 0 | rebuilds the league_teams_left / league_teams_right split for a league_id from the league_teams/l... | body read (batch main-073) |
| `0x7000c19068` | `0x88` | 0 | reads the LG_NEWS_CHAT_DATA chat log from from_index for a league_id | body read (batch main-073) |
| `0x7000c190f0` | `0x7c` | 0 | sets the league special option ADV_AI_ON to the value passed in | body read (batch main-073) |
| `0x7000c1916c` | `0x64` | 0 | sends the new_commissioner_id from +`0x9c` to the league service for a league_id | body read (batch main-073) |
| `0x7000c191d0` | `0x4c` | 0 | small request builder: forwards league_id to `f_7000a15228` and returns 0 | body read (batch main-073) |
| `0x7000c1921c` | `0x12c` | 0 | posts the blocked account lists and chat_text for a league_id (chat send) | body read (batch main-073) |
| `0x7000c19348` | `0xa0` | 0 | sends the CHECKRESTRICTID request for a team_id and reads back RESTRICT_RESULT | body read (batch main-073) |
| `0x7000c193e8` | `0x274` | 0 | league home lookup: reads the HOME_DATA_CURRENT player row (player_id, mlb_team_id) and validates... | body read (batch main-073) |
| `0x7000c1965c` | `0x258` | 0 | same HOME_DATA_CURRENT home lookup as `0x7000c193e8`, but its column read goes through `f_7000a63c90`... | body read (batch main-073) |
| `0x7000c198b4` | `0x8c` | 0 | refreshes the LG_NEWS_CHAT_DATA table (key `0x1a`) after a chat post | body read (batch main-073) |
| `0x7000c19940` | `0x3e0` | 0 | handler for the Enter chat text dialog: takes the typed line and writes it into the chat buffer | body read (batch main-073) |
| `0x7000c19d20` | `0x180` | 0 | logs 'Replaced %s with %s' while swapping a roster entry | body read (batch 098) |
| `0x7000c19ec0` | `0x50` | 0 | looks up LG_NEWS_CHAT_DATA and hands the chat object to `f_70007dc2bc` | body read (batch main-073) |
| `0x7000c19f10` | `0x9c` | 0 | reads commissioner_id out of HOME_DATA/league into a 32-bit output slot | body read (batch main-073) |
| `0x7000c19fac` | `0x11c` | 0 | reads the league_teams_coms / league_team communicator row and stores the player id at +`0x9c` | body read (batch main-073) |
| `0x7000c1a11c` | `0x18` | 0 | fills the FORMING OPTIONS label pair into `x3` and returns 0 | body read (batch main-073) |
| `0x7000c1a134` | `0x364` | 0 | builds the CHALLENGE OPTIONS menu from the HOME_DATA_CURRENT player row (player_platform, player_... | body read (batch main-073) |
| `0x7000c1a498` | `0x104` | 0 | builds the ABANDON OPTIONS prompt (with a CANCEL entry) for the league_teams_coms row | body read (batch main-073) |
| `0x7000c1a6a0` | `0xec` | 1 | scrolls LeagueNewsTable and LeagueNewsTable1 to their last row, logging the Error setting ... sho... | body read (batch main-073) |
| `0x7000c1a7a4` | `0x7c` | 1 | registers the LG news/chat handler: bumps the key base by +`0x439` and calls `f_70008eefc0` (first_en... | body read (batch main-074) |
| `0x7000c1a820` | `0x340` | 1 | writes block_platform_acct_ids to a stream via `f_7000c1b710` | body read (batch 098) |
| `0x7000c1ab60` | `0x338` | 1 | reads block_platform_acct_ids back from a stream | body read (batch 098) |
| `0x7000c1afb0` | 0xc | 0 | returns this+`0x2b0` as the class's lg_Home name/member pointer | body read (batch main-074) |
| `0x7000c1b048` | 0x4 | 0 | 4-byte destructor thunk, slot 1 of `0x70021be860`: tail-calls free | body read (batch main-074) |
| `0x7000c1b4c8` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021be8d8`: 4-byte body, tail-calls free | body read (batch main-074) |
| `0x7000c1b5f8` | 0x4 | 0 | destructor thunk, slot 1 of the `0x70021be940` tree table (slot 2 allocates `0x18`-byte nodes): tails... | body read (batch main-074) |
| `0x7000c1b6f0` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021be980`: 4-byte tail call to free | body read (batch main-074) |
| `0x7000c1b710` | `0x130` | 2 | looks up an entry via `f_7000c1b840` then copies its string | body read (batch 098) |
| `0x7000c1b840` | `0x410` | 1 | compares keys with memcmp while searching the tree at +0x8 | body read (batch 098) |
| `0x7000c1bc50` | `0x150` | 1 | compares two strings by strlen then copies them | body read (batch 098) |
| `0x7000c1bda0` | `0x318` | 0 | 792-byte league dispatcher: 4 indirect calls plus Leagues / commissioner_platform_id lookups; bai... | body read (batch main-074) |
| `0x7000c1c0b8` | `0x40` | 1 | returns 0 after resolving the LI_DATA key at +`0xea5` through `f_70007df6f8` / `f_70007dc2bc` | body read (batch main-074) |
| `0x7000c1c0f8` | `0xa8` | 0 | looks up the league_id key (+`0x2e`) under LI_CURRENT_DATA into a stack temp and returns 0 | body read (batch main-074) |
| `0x7000c1c1a0` | `0x240` | 0 | walks the league_ids array: allocates a `0x400` buffer and copies entries with memmove | body read (batch main-074) |
| `0x7000c1c3e0` | `0x144` | 0 | checks the league_invites store via `f_70008bb110`, then reads LI_DATA / LI_CURRENT_DATA; returns 2... | body read (batch main-074) |
| `0x7000c1c680` | `0x8c` | 0 | lg_Invites slot 6: rebinds the +`0x98` member via `f_70007df4cc` and clears the byte flag at +`0xb0` | body read (batch main-074) |
| `0x7000c1c720` | `0x230` | 0 | serialises an lg_Invites record with memmove and `f_70000e3894` | body read (batch 098) |
| `0x7000c1c950` | 0xc | 1 | returns this+`0xd77` as the lg_Invites name pointer (slot 4) | body read (batch main-074) |
| `0x7000c1c980` | 0x4 | 0 | destructor thunk, slot 1 of the `0x70021beaa0` string table: 4-byte tail to free | body read (batch main-074) |
| `0x7000c1ce00` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021beb18`: 4-byte tail call to free | body read (batch main-074) |
| `0x7000c1cffc` | `0x1fc` | 0 | lineup editor command: reads CURRENT_PLAYER, strcmp branches on LINEUPS / BENCH and touches LG_LI... | body read (batch main-074) |
| `0x7000c1d1f8` | `0x7c` | 0 | reads the CURRENT_PLAYER record and forwards its type_id (key at +`0xb91`) to `f_7000a64520` | body read (batch main-074) |
| `0x7000c1d274` | `0x180` | 0 | applies a lineup slot: strcmp against DONTSET, then writes lineup_position / lineup_position_acti... | body read (batch main-074) |
| `0x7000c1d3f4` | `0x1d0` | 0 | writes the name / name_active fields of the selected lineup player, honouring is_bench | body read (batch main-074) |
| `0x7000c1d5c4` | `0x3dc` | 0 | 988-byte lineup refresh: rebuilds LG_LINEUP_FILTER for the league and the selected player, then c... | body read (batch main-074) |
| `0x7000c1d9a0` | `0x150` | 0 | sets lineup_position_num on the current lineup entry after filtering with LG_LINEUP_FILTER | body read (batch main-074) |
| `0x7000c1daf0` | `0x264` | 0 | assigns the picked slot: writes lineup_position_num and order_index for LG_ASSIGN_SELECTED_PLAYER | body read (batch main-074) |
| `0x7000c1dd84` | 0x4 | 1 | vtable slot 0 of the lg_Lineups class: 4-byte tail call to `f_70007e10f0` (base setup) | body read (batch main-074) |
| `0x7000c1dd88` | `0x24` | 0 | deleting destructor: runs `f_7000c1dd84` then frees the object | body read (batch 099) |
| `0x7000c1ddac` | 0x4 | 0 | lg_Lineups slot 6: 4-byte forwarder to `f_70007df4cc` (member rebind) | body read (batch main-074) |
| `0x7000c1ddb0` | `0x60` | 0 | lg_Lineups slot 7: rebuilds LG_LINEUP_FILTER by re-reading the +0x8 / +`0x15c` fields and calling f... | body read (batch main-074) |
| `0x7000c1de10` | `0x2b8` | 1 | fills the defensive position table DEF_1..DEF_6 from the lineup records at +`0xd77` / +`0x91a` | body read (batch main-074) |
| `0x7000c1e0c8` | 0xc | 0 | returns this+`0xf1c` as the lg_Lineups name pointer (slot 4) | body read (batch main-074) |
| `0x7000c1e0f8` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021becc8`: tails free | body read (batch main-074) |
| `0x7000c1e228` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bed30`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c1e6b0` | `0x10` | 0 | 9-line forwarder: tail-calls `f_7000c1e6c0` (the CURRENT_FILTER handler) | body read (batch main-074) |
| `0x7000c1e6c0` | `0x208` | 1 | big UI vtable slot 448: fills the parameter block at this+`0xe0` (keys +`0x54` / +`0x64`) with float co... | body read (batch main-074) |
| `0x7000c1e8c8` | `0x24c` | 0 | roster breakdown query for mlb_team_id: reads ROSTER / ROSTER_BREAKDOWN, then calls `f_7000c1fc00`... | body read (batch main-074) |
| `0x7000c1eb14` | `0x78` | 0 | reads CURRENT_PLAYER and copies league_player_id into the caller's out slot at `x29`+`0x18` | body read (batch main-074) |
| `0x7000c1eb8c` | `0x110` | 0 | toggles the current player's is_active for item_id, resolving the league by league_id | body read (batch main-074) |
| `0x7000c1ec9c` | `0x64` | 0 | reads league_id and reaches the mode key at +`0xa8e` through `f_7000a15228`; 100-byte body with one trap | body read (batch main-074) |
| `0x7000c1ed00` | `0x190` | 0 | builds a ROSTER / filter query with snprintf over the league_player row's pos_id | body read (batch main-074) |
| `0x7000c1ee90` | `0xf0` | 0 | returns early unless `f_70008bb110` reports a CURRENT_ROSTER, then edits the CURRENT_PLAYER row | body read (batch main-074) |
| `0x7000c1ef80` | `0x2d4` | 0 | builds the CURRENT_ROSTER list and drives the two large helpers `f_7000c208d0` / `f_7000c21b20` (45 /... | body read (batch main-074) |
| `0x7000c1f254` | `0xb4` | 1 | loads CURRENT_PLAYER's player_id and calls `f_7000abd38c`, returning 2 when the read succeeds | body read (batch main-074) |
| `0x7000c1f324` | `0x7c` | 0 | same CURRENT_PLAYER / type_id read as `0x7000c1d1f8`: resolves the key at +`0xb91` and stores the typ... | body read (batch main-074) |
| `0x7000c1f3a0` | `0x184` | 0 | parses the player index with atoi and applies it to the CURRENT_ROSTER filter view (reads the +0x... | body read (batch main-074) |
| `0x7000c1f524` | `0xd8` | 0 | name dispatch: two strcmp tests against `x1`+`0x608` and `x1`+`0x21d` | body read (batch 099) |
| `0x7000c1f5fc` | `0x13c` | 0 | player-options action: copies the Deactivate player / is_active pair into the options table at `x8`... | body read (batch main-074) |
| `0x7000c1f738` | `0x144` | 0 | builds the release-confirmation text with sprintf("Releasing %s will send him to the free agent p... | body read (batch main-074) |
| `0x7000c1f99c` | `0x24` | 0 | deleting destructor: runs `f_7000c1f8d0` then frees the object | body read (batch 099) |
| `0x7000c1f9c0` | `0x130` | 0 | builds a string: strlen, allocates, memmove into the buffer | body read (batch 099) |
| `0x7000c1faf0` | `0x94` | 0 | lg_ManageRoster slot 7: rebinds the +`0x98` member through `f_70007df4d0` after an equality test | body read (batch main-074) |
| `0x7000c1fc00` | `0x280` | 1 | roster sort helper: builds position / role / name sort keys for league_player rows and filters them | body read (batch main-074) |
| `0x7000c1fe80` | `0x2f0` | 2 | roster filter pass: applies filter over league_player rows using position / role / is_active (752... | body read (batch main-074) |
| `0x7000c201d0` | 0xc | 0 | returns this+`0x766` as the lg_ManageRoster name pointer (slot 4) | body read (batch main-074) |
| `0x7000c20200` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bef60`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c20680` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021befd8`: tails free | body read (batch main-074) |
| `0x7000c207b0` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf040`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c208a8` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf080`: tails free | body read (batch main-074) |
| `0x7000c22e10` | `0x10` | 0 | 9-line forwarder: tail-calls `f_7000c22e20`, the HIGHLIGHT_ORIG handler | body read (batch main-074) |
| `0x7000c22e20` | `0x2f8` | 1 | big UI vtable slot 449: writes the highlight filter block at this+`0x370` with ORIG_IDX / DEST_IDX... | body read (batch main-074) |
| `0x7000c23118` | `0x68` | 0 | reads league_id, resolves the league record and passes `LD32[x0+0x6c8]` as the trade_id argument | body read (batch main-074) |
| `0x7000c23180` | `0x2d4` | 0 | builds the trades / TRADELIST view for a team_id out of league_teams and ROSTER_TEAMS | body read (batch main-074) |
| `0x7000c23454` | `0x2fc` | 1 | fills the trade side: copies ROSTERLEFT / ROSTERRIGHT into the CUR_ variants using the SIDE flag | body read (batch main-074) |
| `0x7000c23750` | `0x26c` | 0 | writes the trade offer slots offer_1..offer_3 and wanted_1 for a trade_id | body read (batch main-074) |
| `0x7000c239bc` | `0x284` | 0 | same offer writer as `0x7000c23750` but keyed by mlb_team_id instead of trade_id | body read (batch main-074) |
| `0x7000c23c40` | `0x64` | 0 | stores the trade record's +`0x118` block under the key at +`0x662` for a league_id / trade_id pair | body read (batch main-074) |
| `0x7000c23ca4` | `0x64` | 0 | twin of `0x7000c23c40`: identical 100-byte trade_id / league_id store at +`0x662` from +`0x118` | body read (batch main-074) |
| `0x7000c23d08` | `0x4c` | 0 | name dispatch: strcmp(`x1`+`0x54a`) then clears byte +`0xb4` | body read (batch 099) |
| `0x7000c23d54` | `0x7c` | 0 | reads the CUR_PLAYER record's type_id (key at +`0xcc0`) and forwards it through `f_7000a64520` | body read (batch main-074) |
| `0x7000c23dd0` | `0x234` | 0 | picks the left or right roster view (`x2` == 1 means CUR_ROSTERLEFT) and applies the player index | body read (batch main-074) |
| `0x7000c24004` | `0xd8` | 0 | name dispatch: strcmp against `x1`+`0x608` and `x1`+`0x21d` | body read (batch 099) |
| `0x7000c240dc` | `0x128` | 0 | edits the left-side trade roster: guards on CUR_ROSTERLEFT and writes the CUR_PLAYERLEFT row | body read (batch main-074) |
| `0x7000c24204` | `0x12c` | 0 | right-side twin of `0x7000c240dc`: guards on CUR_ROSTERRIGHT and writes the CUR_PLAYERRIGHT row | body read (batch main-074) |
| `0x7000c24330` | `0x2b0` | 0 | copies the left selection into SEL_ORIG1..SEL_ORIG3 with memmove after checking CUR_PLAYERLEFT | body read (batch main-074) |
| `0x7000c245e0` | `0x2b0` | 0 | copies the right selection into SEL_DEST1..SEL_DEST3 with memmove after checking CUR_PLAYERRIGHT | body read (batch main-074) |
| `0x7000c24960` | `0x75c` | 0 | trade builder, 1884 bytes: resets [+`0x108`] from [+`0x100`] and seeds CUR_TRADE from the SEL_ORIG /... | body read (batch main-074) |
| `0x7000c250bc` | `0x3d4` | 1 | commits the picks as a trade in TRADELIST; guarded by `f_70008bb110` and fed by the SEL_ORIG / SEL_... | body read (batch main-074) |
| `0x7000c25490` | `0x1b0` | 0 | parses a name/value string: strlen, atoi and memmove copy | body read (batch 099) |
| `0x7000c25640` | `0x140` | 0 | parses the destination index with atoi and writes SEL_DEST1..SEL_DEST3 | body read (batch main-074) |
| `0x7000c25a04` | `0x24` | 0 | deleting destructor: runs `f_7000c258f0` then frees the object | body read (batch 099) |
| `0x7000c25a28` | `0x128` | 0 | serialises the object to text: strlen and memmove into a buffer | body read (batch 099) |
| `0x7000c25bf4` | `0x4cc` | 0 | lg_OfferTrade slot 8: 1228-byte callback resolving username / league_team from ROSTER_TEAMS and f... | body read (batch main-074) |
| `0x7000c260c0` | `0x280` | 1 | clone of `0x7000c1fc00` for the trade screen: same position / role / name sort keys over league_player | body read (batch main-074) |
| `0x7000c26340` | `0x10c` | 1 | appends an offer to the vector then calls lg_OfferTrade | body read (batch 099) |
| `0x7000c2644c` | 0xc | 1 | returns this+`0x80` as the lg_OfferTrade name pointer (slot 4) | body read (batch main-074) |
| `0x7000c2647c` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf2f0`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c268fc` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf368`: tails free | body read (batch main-074) |
| `0x7000c26a2c` | `0x184` | 0 | pitching-rotation editor: strcmp decides ROTATION (LG_ROTATION_DATA) versus BULLPEN (LG_BULLPEN_D... | body read (batch main-074) |
| `0x7000c26bb0` | `0x70` | 0 | reads CURRENT_PLAYER into a stack temp and calls `f_70007df6bc` once the read succeeds | body read (batch main-074) |
| `0x7000c26c20` | `0x19c` | 0 | formats a colour-coded label with snprintf(`"^c%d^%s"`) from display_name and stores it as LG_ASSIG... | body read (batch main-074) |
| `0x7000c26dbc` | `0x160` | 0 | writes the LG_PR_DATA summary out of LG_ROTATION_DATA / LG_BULLPEN_DATA for a league_id | body read (batch main-074) |
| `0x7000c26f1c` | `0x200` | 0 | records the two picked rotation slots (SEL_1_SLOT / SEL_1_TYPE, SEL_2_...) together with the is_s... | body read (batch main-074) |
| `0x7000c2714c` | 0x4 | 1 | vtable slot 0 of lg_PitchingRotation: 4-byte tail call to `f_70007e10f0` | body read (batch main-074) |
| `0x7000c27150` | `0x24` | 0 | deleting destructor: runs `f_7000c2714c` then frees the object | body read (batch 099) |
| `0x7000c27174` | 0x4 | 0 | lg_PitchingRotation slot 6: single tail call to `f_70007df4cc` (member rebind) | body read (batch main-074) |
| `0x7000c27178` | 0x4 | 0 | lg_PitchingRotation slot 7: single tail call to `f_70007df4d0` | body read (batch main-074) |
| `0x7000c2717c` | 0xc | 0 | returns this+`0xf36` as the lg_PitchingRotation name pointer (slot 4) | body read (batch main-074) |
| `0x7000c271ac` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf4b0`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c272dc` | 0x4 | 0 | destructor thunk, slot 1 of `0x70021bf518`: 4-byte tail to free | body read (batch main-074) |
| `0x7000c2775c` | `0x210` | 0 | league settings writer: maps setting / game_settings onto LG_SETTINGS_LIST / LG_SETTINGS_GAME_LIST | body read (batch main-074) |
| `0x7000c2796c` | `0xa4` | 0 | resets LG_SETTINGS_GAME_LIST by calling `f_70018a38a0` on the +`0x4ab` sub-key; 3 trap sites | body read (batch main-074) |
| `0x7000c27a10` | `0x250` | 0 | adds one named game setting: allocates `0x28` bytes and reports missing options through `f_70008bf2b0` | body read (batch main-074) |
| `0x7000c27ce4` | `0x24` | 0 | deleting destructor: runs `f_7000c27ca4` then frees the object | body read (batch 099) |
| `0x7000c27d08` | 0x4 | 0 | lg_Settings slot 6: single 4-byte tail call to `f_70007df4cc` | body read (batch main-074) |
| `0x7000c27d0c` | 0x4 | 0 | lg_Settings vtable slot 7 hook: no operations of its own, tail-calls `f_70007df4d0` | body read (batch main-075) |
| `0x7000c27d18` | `0x15c` | 1 | reads the max_teams and playoff_teams settings of a league and logs a failed named-option lookup | body read (batch main-075) |
| `0x7000c27e74` | 0xc | 0 | returns the lg_Settings class name: adds `0x93e` to the string base in `x0` (RTTI name helper) | body read (batch main-075) |
| `0x7000c27ea4` | 0x4 | 0 | deleting-destructor slot: tail-calls free on `x0` and returns | body read (batch main-075) |
| `0x7000c28324` | 0x4 | 0 | delete thunk for the second container family: tail-calls free, nothing else | body read (batch main-075) |
| `0x7000c28520` | `0x358` | 0 | player-filter setup: reads league_id and team_id, then writes the FILT_POS, CATEGORY_FILTER and P... | body read (batch main-075) |
| `0x7000c28878` | `0x118` | 0 | resolves the selected category index into the category_filters list and fills the player_filters... | body read (batch main-075) |
| `0x7000c28990` | `0xb0` | 0 | formats the ARENACARD%d key under DD_MS_DATA using the league and team ids | body read (batch main-075) |
| `0x7000c28a40` | `0x7e0` | 0 | fills the DD lineup screen: writes the DD_LINEUP_FILTER and LINEUPS blocks from league_id, team_i... | body read (batch main-075) |
| `0x7000c29220` | `0xf0` | 0 | writes the slot_from, slot_to, type1 and type2 fields of a lineup swap message | body read (batch main-075) |
| `0x7000c29310` | `0x11c` | 0 | writes item_mlb_player_id, slot and type for one lineup entry and refreshes the PLAYER_FILTER list | body read (batch main-075) |
| `0x7000c2942c` | `0xc4` | 0 | two-slot lineup message: writes only slot_from and slot_to, no player ids; 3 trap sites | body read (batch main-075) |
| `0x7000c294f0` | `0x10` | 0 | nine-line forwarder: tail-calls `f_7000c29500`, the TOK_LEAGUE_ID token handler | body read (batch main-075) |
| `0x7000c29500` | `0x1e8` | 1 | fills the UI packet at +`0x4c0` with the TOK_LEAGUE_ID and TOK_TEAM_ID values, then tail-calls f_70... | body read (batch main-075) |
| `0x7000c296e8` | `0x160` | 0 | lg_Squad slot 8: loops over the requested count building squad rows and formats ids with `f_700153`... | body read (batch main-075) |
| `0x7000c29880` | `0x24` | 0 | deleting destructor: runs `f_7000b17014` then frees the object | body read (batch 099) |
| `0x7000c298a4` | 0xc | 0 | returns the lg_Squad class name by adding `0x8dd` to the string base | body read (batch main-075) |
| `0x7000c298d4` | 0x4 | 0 | frees `x0` and returns: slot-1 delete thunk of the lg_Squad container vtable | body read (batch main-075) |
| `0x7000c29a04` | 0x4 | 0 | operator-delete thunk: tail-calls free with `x0` unchanged | body read (batch main-075) |
| `0x7000c29e90` | `0x10` | 0 | nine-line forwarder to `f_7000c29ea0`, the STAT_DESC row builder | body read (batch main-075) |
| `0x7000c29ea0` | `0xac` | 1 | sets the STAT_DESC text row: writes the string pointer and the +`0x16` flag in the node at +`0xdf0`,... | body read (batch main-075) |
| `0x7000c29f4c` | `0xa4` | 0 | stores sort_column and sort_asc into the LG_STANDINGS_DATA standings table at +`0x98` | body read (batch main-075) |
| `0x7000c29ff0` | `0x150` | 0 | walks leaderboard.team[%d].team_id entries of LG_STANDINGS_DATA and copies the team ids into the... | body read (batch main-075) |
| `0x7000c2a140` | `0x18c` | 0 | matches leaderboard_columns.column[%d].name against a string with memcmp and reports how many pla... | body read (batch main-075) |
| `0x7000c2a3a0` | `0x24` | 0 | deleting destructor: runs `f_7000c2a344` then frees the object | body read (batch 099) |
| `0x7000c2a3c4` | `0x5c` | 0 | lg_Standings slot 6 init: after `f_70007df4cc` it sets the +`0x98` flag byte to 8 and zeroes +`0xb2` | body read (batch main-075) |
| `0x7000c2a420` | `0x20` | 0 | lg_Standings slot 7 reset: zeroes +`0x98`/+`0xa0` or clears the byte at +`0xa8`, then tail-calls f_7000... | body read (batch main-075) |
| `0x7000c2a440` | `0x94` | 0 | lg_Standings slot 8: looks the 4-byte key from `x1` up in the table at +`0xdf0` and finalises the row... | body read (batch main-075) |
| `0x7000c2a4d4` | 0xc | 0 | returns the lg_Standings class name by adding `0x898` to the string base | body read (batch main-075) |
| `0x7000c2a504` | 0x4 | 0 | slot-1 deleting destructor: tail-calls free | body read (batch main-075) |
| `0x7000c2a984` | 0x4 | 0 | delete thunk tail-calling free for the lg_Standings container | body read (batch main-075) |
| `0x7000c2aac0` | `0x10` | 0 | forwarder to `f_7000c2aad0`, the VIS_INDEX bar-row builder | body read (batch main-075) |
| `0x7000c2aad0` | `0x160` | 1 | fills the standings bar widget at +`0xe50` with the VIS_INDEX, NODATA, MY_COL, BAR_INFO, ARROWL and... | body read (batch main-075) |
| `0x7000c2ac30` | `0x2bc` | 0 | player-statistics query: writes league_id, CC_FILTER, mlb_team_id, position, page and sort_column... | body read (batch main-075) |
| `0x7000c2afb0` | `0x1ac` | 0 | reads leaderboard_columns.column[%d].name from LG_STATS_DATA and memcmp-matches it to pick the so... | body read (batch main-075) |
| `0x7000c2b15c` | `0x80` | 0 | reads the leaderboard node of LG_STATS_DATA and passes it to `f_70007e5188` | body read (batch main-075) |
| `0x7000c2b1dc` | `0x68` | 0 | checks for the LG_STATS_DATA_CURRENT_PLAYER entry and returns the current player's stats block | body read (batch main-075) |
| `0x7000c2b244` | `0x19c` | 0 | fills leaderboard.player[%d].mlb_team_id rows of LG_STATS_DATA from the current player's entry | body read (batch main-075) |
| `0x7000c2b3e0` | `0x124` | 0 | parses leaderboard.page with atoi, checks it against leaderboard.total_pages and stores the page... | body read (batch main-075) |
| `0x7000c2b504` | `0xb8` | 0 | writes an 8-byte immediate constant into `x3` and reads leaderboard.player.vcount into the sort req... | body read (batch main-075) |
| `0x7000c2b65c` | `0x24` | 0 | deleting destructor: runs `f_7000c2b600` then frees the object | body read (batch 099) |
| `0x7000c2b680` | `0x5c` | 0 | lg_PlayerStatistics slot 6 init: clears +`0xa8`/+`0x98` and the +`0xb0` flag, then stores a pointer at... | body read (batch main-075) |
| `0x7000c2b6dc` | `0x8c` | 0 | lg_PlayerStatistics slot 7: rebuilds the CC_FILTER list and resets the widget with `f_70007df4d0` | body read (batch main-075) |
| `0x7000c2b768` | `0x214` | 0 | fills the stats leaderboard rows, or a No qualifying players text when the leaderboard comes back... | body read (batch main-075) |
| `0x7000c2b97c` | 0xc | 0 | returns the lg_PlayerStatistics class name by adding `0xcf2` to the string base | body read (batch main-075) |
| `0x7000c2b9ac` | 0x4 | 0 | slot-1 deleting destructor tail-calling free | body read (batch main-075) |
| `0x7000c2be2c` | 0x4 | 0 | delete thunk: tail-calls free | body read (batch main-075) |
| `0x7000c2bf5c` | 0x4 | 0 | slot-1 delete thunk; the class note puts the real work in slot 2 at `0x7000c2bf60` | body read (batch main-075) |
| `0x7000c2c054` | 0x4 | 0 | delete thunk tail-calling free, first slot of a 3-entry vtable | body read (batch main-075) |
| `0x7000c2c074` | `0x7c` | 0 | writes league_id into the JP_TEAM_DATA table and reads the team entry back with `f_70007dc2bc` | body read (batch main-075) |
| `0x7000c2c0f0` | `0x64` | 0 | writes the +`0x98` integer as mlb_team_id in the league table | body read (batch main-075) |
| `0x7000c2c154` | `0x250` | 0 | rebuilds JP_TEAM_DATA_CURRENT: zeroes the +`0xb8` counter and walks the ROSTER/CUR_ROSTER/current-p... | body read (batch main-075) |
| `0x7000c2c3a4` | `0xec` | 0 | follows the CUR_ROSTER/league_player path from CUR_PLAYER and returns the selected league player | body read (batch main-075) |
| `0x7000c2c490` | `0x184` | 0 | parses the filter index with atoi and writes the matching CUR_ROSTER player's fields from CUR_PLAYER | body read (batch main-075) |
| `0x7000c2c620` | `0x4e4` | 0 | builds the league team list: walks league_teams entries of JP_TEAM_DATA and uses xbox_platform_ids | body read (batch main-075) |
| `0x7000c2cb0c` | `0x164` | 0 | fills the TEAM JOIN OPTIONS and JOIN TEAM entries with is_available and mlb_team_id from JP_TEAM_... | body read (batch main-075) |
| `0x7000c2cd7c` | `0x24` | 0 | deleting destructor: runs `f_7000c2ccb0` then frees the object | body read (batch 099) |
| `0x7000c2cda0` | `0x130` | 0 | serialises the object to text: strlen and memmove copy | body read (batch 099) |
| `0x7000c2ced0` | `0x8c` | 0 | lg_TeamSelect slot 7: walks and frees the list at +`0xa0` and zeroes the +`0x98` count | body read (batch main-075) |
| `0x7000c2cf70` | `0x1e0` | 1 | builds one league_player row (name, position, role) for the lg_TeamSelect list at +`0xa0`; called f... | body read (batch main-075) |
| `0x7000c2d198` | 0xc | 0 | returns the lg_TeamSelect class name by adding `0xf1c` to the string base | body read (batch main-075) |
| `0x7000c2d1c8` | 0x4 | 0 | slot-1 deleting destructor tail-calling free | body read (batch main-075) |
| `0x7000c2d648` | 0x4 | 0 | delete thunk tail-calling free | body read (batch main-075) |
| `0x7000c2d778` | 0x4 | 0 | slot-1 free thunk; the class note points at `0x7000c2d77c` for the +`0x18` compare and `0x18`-byte allo... | body read (batch main-075) |
| `0x7000c2d870` | 0x4 | 0 | delete thunk tail-calling free, slot 1 of a 3-entry vtable | body read (batch main-075) |
| `0x7000c2d960` | `0x10` | 0 | forwarder to `f_7000c2d970`, the STAT_DESC row builder of the team-stats screen | body read (batch main-075) |
| `0x7000c2d970` | `0xac` | 1 | sets the STAT_DESC text row from the node at +`0xf10` (string pointer plus the +`0x16` flag) and the... | body read (batch main-075) |
| `0x7000c2da1c` | `0xa4` | 0 | stores sort_column and sort_asc into the LG_TEAMSTATS_DATA table at +`0x98` | body read (batch main-075) |
| `0x7000c2dac0` | `0x150` | 0 | walks leaderboard.team[%d].team_id entries of LG_TEAMSTATS_DATA and copies the ids into the team-... | body read (batch main-075) |
| `0x7000c2dc10` | `0x18c` | 0 | matches leaderboard_columns.column[%d].name of LG_TEAMSTATS_DATA against a string with memcmp | body read (batch main-075) |
| `0x7000c2de70` | `0x24` | 0 | deleting destructor: runs `f_7000c2de14` then frees the object | body read (batch 099) |
| `0x7000c2de94` | `0x5c` | 0 | lg_TeamStats slot 6 init: after `f_70007df4cc` it sets the +`0x98` flag byte to 8 and zeroes +`0xb2` | body read (batch main-075) |
| `0x7000c2def0` | `0x20` | 0 | lg_TeamStats slot 7 reset: clears +`0x98`/+`0xa0` or the buffer at +`0xa8`, then tail-calls `f_70007df4d0` | body read (batch main-075) |
| `0x7000c2df10` | `0x94` | 0 | lg_TeamStats slot 8: looks the 4-byte key from `x1` up in the +`0xf10` table and finalises with f_700... | body read (batch main-075) |
| `0x7000c2dfa4` | 0xc | 0 | returns the lg_TeamStats class name by adding `0x1dc` to the string base | body read (batch main-075) |
| `0x7000c2dfd4` | 0x4 | 0 | slot-1 deleting destructor tail-calling free | body read (batch main-075) |
| `0x7000c2e454` | 0x4 | 0 | delete thunk tail-calling free | body read (batch main-075) |
| `0x7000c2e590` | `0x10` | 0 | forwarder to `f_7000c2e5a0`, the card-needs widget builder | body read (batch main-075) |
| `0x7000c2e5a0` | `0x1b0` | 1 | fills the card-needs rows at +`0xf70` with the TEAM_NEEDS_MAX / POSITIONAL_NEEDS_MAX / CARD_TOTAL /... | body read (batch main-075) |
| `0x7000c2e750` | `0x440` | 0 | builds the trade-block card list: formats CARD%d keys, reads RANK/rank and writes the trade_block... | body read (batch main-075) |
| `0x7000c2eb90` | `0x268` | 0 | writes mlb_team_id, needs and tbFlags plus the discard%d entries of the trade-block table | body read (batch main-075) |
| `0x7000c2ef60` | `0x5c` | 0 | parses an integer position with atoi then calls `f_7000c2fba0` | body read (batch 099) |
| `0x7000c2efbc` | `0x104` | 0 | reads the CARD%u entry and its tbFlags and returns 1 when the lookup succeeds | body read (batch main-075) |
| `0x7000c2f0c0` | `0x104` | 0 | second CARD%u/tbFlags lookup with its own branch targets; also returns 1 on success | body read (batch main-075) |
| `0x7000c2f1c4` | `0xec` | 0 | CARD%u/tbFlags lookup that returns 0 instead of 1 on the success path; 2 trap sites | body read (batch main-075) |
| `0x7000c2f2b0` | `0xd4` | 0 | reads the POSITIONS table and the tbFlags mask for the current trade-block card | body read (batch main-075) |
| `0x7000c2f87c` | `0x24` | 0 | deleting destructor: runs `f_7000c2f61c` then frees the object | body read (batch 099) |
| `0x7000c2f8b0` | `0xa0` | 0 | lg_TradeBlockUpdate slot 7: formats the CARD%d/RANK keys and rebuilds the POSITIONS rows while th... | body read (batch main-075) |
| `0x7000c2f950` | `0x250` | 0 | lg_TradeBlockUpdate slot 8: reads the 4-byte key from `x1`, formats CARD%d and rewrites the tbFlags... | body read (batch main-075) |
| `0x7000c2fba0` | `0x14c` | 2 | stores `x1` in the byte at +`0x342` and walks the CARD%d/POSITIONS rows counted by the +`0x341` byte | body read (batch main-075) |
| `0x7000c2fcec` | 0xc | 0 | returns the lg_TradeBlockUpdate class name by adding `0xadb` to the string base | body read (batch main-075) |
| `0x7000c2fd1c` | 0x4 | 0 | slot-1 deleting destructor tail-calling free | body read (batch main-075) |
| `0x7000c3019c` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub | body read (batch main-076) |
| `0x7000c302d0` | `0x10` | 0 | tail-call forwarder to the SELECTED_TEAM_UNTOUCHABLES_CARD_COUNT accessor | body read (batch main-076) |
| `0x7000c302e0` | `0x1a4` | 1 | writes the TEAM_* display name/value pairs into the +`0xad0` property list and calls `f_7000df0950` | body read (batch main-076) |
| `0x7000c30484` | `0xe4` | 0 | league request handler: keys off league_id and teams, then fills card rows via `f_7000c30794` | body read (batch main-076) |
| `0x7000c30730` | `0x24` | 0 | deleting destructor: runs `f_7000c306b4` then frees the object | body read (batch 099) |
| `0x7000c30758` | `0x3c` | 0 | slot-7 handler: reads TEAMS at +`0xf3c`, rebuilds the cards, tails into `f_70007df4d0` | body read (batch main-076) |
| `0x7000c30794` | `0x12c` | 3 | formats CARD%d labels and appends row entries; shared by three league views | body read (batch main-076) |
| `0x7000c308c0` | `0x3d0` | 0 | builds trade-block rows per team, indexing the vectors through `f_7000c317a8` | body read (batch main-076) |
| `0x7000c30c90` | `0x538` | 2 | rebuilds the trade-block list from TEAMS and needs, then tails into `f_7000c311c8` | body read (batch main-076) |
| `0x7000c311c8` | 0xc | 1 | slot-4 getter returning the class-name pointer at +`0xc3c` (lg_TradeBlockView) | body read (batch main-076) |
| `0x7000c311f8` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub | body read (batch main-076) |
| `0x7000c311fc` | `0x248` | 0 | basic_string writer: checks the range at +`0x18`, then strlen/memmove into the buffer | body read (batch main-076) |
| `0x7000c31444` | `0x160` | 1 | second basic_string writer: calls `f_70008dc780` then strlen/memmove on the +`0x18` buffer | body read (batch main-076) |
| `0x7000c31678` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub | body read (batch main-076) |
| `0x7000c317a8` | `0x18` | 1 | vector out-of-range failure path: throws for the container at +`0x4c0` | body read (batch main-076) |
| `0x7000c317c0` | `0x10` | 0 | tail-call forwarder to the BUDDY_LIST_TOTAL_USERS accessor | body read (batch main-076) |
| `0x7000c317d0` | `0x118` | 1 | writes the buddy/invite UI bindings (BUDDY_LIST_USERNAME, INVITE_TOTAL_USERS) then calls `f_7000df`... | body read (batch main-076) |
| `0x7000c318e8` | `0x7c` | 0 | reads the league_id member as LGUM_DATA and forwards it to `f_7000a15228` | body read (batch main-076) |
| `0x7000c31964` | `0x8c` | 0 | league-permission query: league_id + player_id + league_permission_type, answering league_permiss... | body read (batch main-076) |
| `0x7000c319f0` | `0x70` | 0 | league/player permission lookup that reads the id at +`0x9c`; three trap sites | body read (batch main-076) |
| `0x7000c31a60` | `0x254` | 0 | builds the invite_account_ids payload from league_id, formatting ids with snprintf | body read (batch main-076) |
| `0x7000c31cb4` | `0x80` | 0 | fills the REPORT_OPTIONS complaint list (report_option_list) for the given complaint_type | body read (batch main-076) |
| `0x7000c31d34` | `0x24c` | 0 | league complaint submission: reads DATA_CURRENT, builds the uuid/name payload from player_id and... | body read (batch main-076) |
| `0x7000c31f80` | `0x5b4` | 0 | player search: reads substring/search_text with search_type and result_limit and fills the player... | body read (batch main-076) |
| `0x7000c32568` | `0x1c4` | 0 | dialog action handler: atoi of childName into +`0xa4`, then reads the prompt/link fields | body read (batch main-076) |
| `0x7000c3272c` | `0xfc` | 0 | allocates a type-`0x26` container and copies a string into it | body read (batch 099) |
| `0x7000c32828` | `0xbc` | 1 | resolves a player from the platform_id string with strtoull and calls `f_70009b69f8` | body read (batch main-076) |
| `0x7000c32934` | `0x11c` | 0 | username-entry dialog: takes the text from the Enter Username prompt and validates it via f_70008... | body read (batch main-076) |
| `0x7000c32a50` | `0x200` | 0 | builds the BuddyList overlay rows through `f_70009b6a1c` and the f_7001526xxx helpers | body read (batch main-076) |
| `0x7000c32cd0` | `0x118` | 0 | parses a number with strtoul then toggles a permission | body read (batch 099) |
| `0x7000c32de8` | `0x448` | 1 | user-management action: picks the Member/Invite Users row and edits league_teams through `f_70009d`... | body read (batch main-076) |
| `0x7000c33230` | `0x3a8` | 0 | builds the invite dialog: fills description/body/childName/arena and strcpy's the text, then f_70... | body read (batch main-076) |
| `0x7000c335d8` | `0x68` | 1 | emits the three invite menu entries (Invite Friend, Invite By Name, Cancel) and returns 3 | body read (batch main-076) |
| `0x7000c33640` | `0x144` | 0 | search-results dialog: formats the no-players-found message and offers Invite this player? | body read (batch main-076) |
| `0x7000c33a7c` | `0x24` | 0 | deleting destructor: runs `f_7000c33800` then frees the object | body read (batch 099) |
| `0x7000c33aa0` | `0x110` | 0 | lg_UserManagement slot 6: clears +`0x98`/+`0xa0` and the +`0x130` flag after `f_70007df4cc` | body read (batch main-076) |
| `0x7000c33bb0` | `0x108` | 0 | lg_UserManagement slot 7: clears +`0x128`/+`0x98`/+`0xa0` and the +`0x130` byte | body read (batch main-076) |
| `0x7000c33cb8` | `0x248` | 0 | lg_UserManagement slot 8 message handler: id 4 through `f_7000df0aa0` then buddy-entry refresh | body read (batch main-076) |
| `0x7000c34040` | 0xc | 1 | slot-4 getter returning the class-name pointer at +`0x8ef` (lg_UserManagement) | body read (batch main-076) |
| `0x7000c34070` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0a60`) | body read (batch main-076) |
| `0x7000c34074` | `0x248` | 0 | basic_string range-checked writer: strlen/memmove into the +`0x18` buffer, slot 2 | body read (batch main-076) |
| `0x7000c342bc` | `0x160` | 1 | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove on the +`0x18` buffer | body read (batch main-076) |
| `0x7000c344f0` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0ad8`) | body read (batch main-076) |
| `0x7000c34620` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0b40`) | body read (batch main-076) |
| `0x7000c34718` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0b80`) | body read (batch main-076) |
| `0x7000c349e4` | `0x14` | 1 | vector length-check failure path for the container at +`0x4c0`, tailing into `f_7000c349f8` | body read (batch main-076) |
| `0x7000c349f8` | `0x18` | 3 | shared vector length_error throw site at +`0x4c0`; three callers | body read (batch main-076) |
| `0x7000c34c20` | `0x214` | 0 | program-group team assignment: matches AffinityTeamID/team_id against DATA_PG_CURRENT and DATA_PROG | body read (batch main-076) |
| `0x7000c34e34` | `0x150` | 0 | program selection: strcmp on the program name and sets active_program from programs | body read (batch main-076) |
| `0x7000c34f84` | `0xd8` | 0 | reads DATA_PG_CURRENT and looks the active entry up in programs | body read (batch main-076) |
| `0x7000c3505c` | `0x78` | 0 | reads the DATA_PG_CURRENT id and returns its value through `f_7000a64520` | body read (batch main-076) |
| `0x7000c35204` | 0x4 | 1 | deleting destructor of ol_ProgramGroups, tail into `f_70007e10f0` | body read (batch main-076) |
| `0x7000c35208` | `0x24` | 0 | deleting destructor: runs `f_7000c35204` then frees the object | body read (batch 099) |
| `0x7000c3522c` | 0x4 | 0 | ol_ProgramGroups slot 6 forwarder: tail-calls `f_70007df4cc` | body read (batch main-076) |
| `0x7000c35230` | `0x3c` | 0 | ol_ProgramGroups slot 7: `f_70007df4d0` then stores a value at +`0x1d8` when `x1` has bit 31 set | body read (batch main-076) |
| `0x7000c3526c` | 0xc | 0 | slot-4 getter returning the class-name pointer at +`0xf94` (ol_ProgramGroups) | body read (batch main-076) |
| `0x7000c3529c` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0ca0`) | body read (batch main-076) |
| `0x7000c352a0` | `0x248` | 0 | basic_string range-checked writer: strlen/memmove into the +`0x18` buffer (slot 2) | body read (batch main-076) |
| `0x7000c354e8` | `0x160` | 1 | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove | body read (batch main-076) |
| `0x7000c3571c` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c0d18`) | body read (batch main-076) |
| `0x7000c35850` | `0x10` | 0 | forwarder to the PROGRAM_LIST_INDEX accessor | body read (batch main-076) |
| `0x7000c35860` | `0x2e0` | 1 | writes the program/moment HUD bindings (PROGRAM_TIMER, MISSION_TIMER, REWARD_COUNT) then calls f_... | body read (batch main-076) |
| `0x7000c35b40` | `0xa04` | 0 | program XP/reward update: reads program_id and consume_xp, walks stages and rewrites DATA_P_CURRE... | body read (batch main-076) |
| `0x7000c3654c` | `0x100` | 0 | mission refresh: reads DATA_M_CURRENT/DATA_M and rewrites the refresh_time field | body read (batch main-076) |
| `0x7000c3664c` | `0x84` | 0 | mission lookup by mission_id against DATA_M_CURRENT; three trap sites | body read (batch main-076) |
| `0x7000c366d0` | `0x8e0` | 0 | builds the SinglesMission set from moment_ids with GroupId/SetsId/StartDate | body read (batch main-076) |
| `0x7000c36fb0` | `0x194` | 0 | mission resolution: walks the mission_id through `f_7000a6d050` and `f_7000a67a10` | body read (batch main-076) |
| `0x7000c37144` | `0xf4` | 0 | reads the current program reward chain DATA_P_CURRENT_REWARD to rewards to reward/item | body read (batch main-076) |
| `0x7000c37238` | `0x1c4` | 0 | enumerates DATA_PCURRENT_GOALS goals and formats CARD_0_%d labels for their items | body read (batch main-076) |
| `0x7000c373fc` | `0x124` | 0 | reads the mission reward chain DATA_M_CURRENT to DATA_M_CURRENT_REWARD to item | body read (batch main-076) |
| `0x7000c37520` | `0x154` | 0 | moment lookup: reads the MOMENT_DATA entry for the current moment id | body read (batch main-076) |
| `0x7000c37738` | `0x140` | 0 | stage setter: atoi of the argument, then writes DATA_PCURRENT_STAGE into stages | body read (batch main-076) |
| `0x7000c378d0` | `0x194` | 0 | reads DATA_PCURRENT_STAGE goals and hands them to `f_7000c38e00` | body read (batch main-076) |
| `0x7000c37a64` | `0x78` | 0 | reads tickets_earned and max_program_tickets from the DATA_P record | body read (batch main-076) |
| `0x7000c37adc` | `0x108` | 0 | reads the just_completed_program flag from DATA_P and returns it | body read (batch main-076) |
| `0x7000c37be4` | `0x128` | 0 | reads unlimited_tickets_earned/max_bonus_tickets and the has_unlimited_reward flag from DATA_P | body read (batch main-076) |
| `0x7000c37d0c` | `0xe8` | 0 | reads the has_unlimited_reward boolean from DATA_P and returns it | body read (batch main-076) |
| `0x7000c37df4` | `0xf4` | 0 | reads the ui_type value from DATA_P and returns it | body read (batch main-076) |
| `0x7000c37f10` | `0x94` | 0 | reads unlimited_tickets_earned as an integer from DATA_P | body read (batch main-076) |
| `0x7000c37fa4` | `0xe8` | 0 | duplicate of `0x7000c37d0c`: returns the has_unlimited_reward boolean of DATA_P | body read (batch main-076) |
| `0x7000c380a8` | `0x78` | 0 | passes the incoming value to `f_7000a64520` as num_rewards_redeemed of DATA_P | body read (batch main-076) |
| `0x7000c38120` | `0xb4` | 0 | reads the rewards array of DATA_P and returns the reward entries | body read (batch main-076) |
| `0x7000c381ec` | `0x12c` | 0 | searches the DATA_P rewards array and returns the matching reward or 0 | body read (batch main-076) |
| `0x7000c38318` | `0x78` | 0 | reads the unlimited_rewards array of DATA_P | body read (batch main-076) |
| `0x7000c38390` | `0x11c` | 0 | builds the mission options dialog (Exchange Items, Collect Mission, CANCEL) from the DATA_M_CURRE... | body read (batch main-076) |
| `0x7000c384ac` | `0x104` | 0 | checks can_discard on DATA_M_CURRENT and raises the discard-mission prompt | body read (batch main-076) |
| `0x7000c38604` | `0xa4` | 0 | loads DATA_P and zeroes the int at +`0x98` of the object in `x19` | body read (batch main-076) |
| `0x7000c38820` | `0x24` | 0 | deleting destructor: runs `f_7000c38720` then frees the object | body read (batch 099) |
| `0x7000c38844` | `0xb4` | 0 | ol_Program slot 6: resets +`0x98`/+`0x9c`/+`0x9e` then calls `f_7000a68310` | body read (batch main-076) |
| `0x7000c388f8` | `0x68` | 0 | ol_Program slot 7: on a negative argument refreshes through `f_7000a68360` and `f_70008e0510` | body read (batch main-076) |
| `0x7000c38960` | `0x3b0` | 0 | ol_Program slot 8: builds the program row text (^b76^ Earned, ^c2^EXPIRED, REWARD%d) from DATA_PC... | body read (batch main-076) |
| `0x7000c38e00` | `0x804` | 3 | evaluates singles-moment criteria: walks MOMENT_DATA goals against SINGLES_MOMENT_CRITERIA and fi... | body read (batch main-076) |
| `0x7000c39604` | 0xc | 0 | slot-4 getter returning the class-name pointer at +`0x6df` (ol_Program) | body read (batch main-076) |
| `0x7000c39634` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1108`) | body read (batch main-076) |
| `0x7000c39638` | `0x248` | 0 | basic_string range-checked writer: strlen/memmove into the +`0x18` buffer (slot 2) | body read (batch main-076) |
| `0x7000c39880` | `0x160` | 1 | basic_string slot-3 writer: `f_70008dc780` then strlen/memmove | body read (batch main-076) |
| `0x7000c39ab4` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1180`) | body read (batch main-076) |
| `0x7000c39be4` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c11e8`) | body read (batch main-076) |
| `0x7000c39cdc` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1228`) | body read (batch main-076) |
| `0x7000c39cfc` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c1250`) | body read (batch main-076) |
| `0x7000c39e30` | `0x10` | 0 | forwarder to the TAB_ACTIVE_COLOR accessor | body read (batch main-076) |
| `0x7000c39e40` | `0x2a4` | 1 | writes the lineup/draft tab bindings (ACTIVE_TAB, TAB_ACTIVE_COLOR, SLOT_COLORNAME) then calls f_... | body read (batch main-076) |
| `0x7000c3a0e4` | `0x218` | 0 | arena-card lookup for SELL_CARD: matches roster_player_id/type_id inside DD_MS_DATA arena_cards | body read (batch main-076) |
| `0x7000c3a2fc` | `0x7c` | 0 | reads the SELL_CARD record and returns its 16-bit value from the stack buffer | body read (batch main-076) |
| `0x7000c3a378` | `0x168` | 0 | handles the LEFT/RIGHT/DOWN directions over the DD_MS_DATA arena_cards list | body read (batch main-076) |
| `0x7000c3a4e0` | `0xb0` | 0 | parses a lineup index with atoi then loads DD_LINEUP_DATA | body read (batch 099) |
| `0x7000c3a5a0` | `0x124` | 0 | VIEW_PLAYER handler: reads position from DD_LINEUP_DATA and the SELL_CARD flag | body read (batch main-076) |
| `0x7000c3a72c` | `0x54` | 0 | builds three big-endian shorts with htons then calls `f_7000a49db0` | body read (batch 099) |
| `0x7000c3a780` | `0x34` | 0 | parses an int with atoi and stores it as byte +`0xb8` | body read (batch 099) |
| `0x7000c3a898` | `0xf8` | 0 | reads BR_LINEUP through `f_7000a8e694`, then the 16-bit field at +`0x2a` of the result | body read (batch main-076) |
| `0x7000c3a990` | `0x160` | 0 | builds ARENACARD%d keys from raid_team_id to find entries in DD_MS_DATA arena_cards | body read (batch main-076) |
| `0x7000c3aaf0` | `0x78` | 0 | looks item_mlb_player_id up from the id at +`0xb0` and obtains raid_team_id via `f_7000a15228` | body read (batch main-076) |
| `0x7000c3ab68` | `0x16c` | 0 | DD lineup filter: resolves raid_team_id, checks CURRENT_PLAYER/LINEUPS and applies DD_LINEUP_FILTER | body read (batch main-076) |
| `0x7000c3ad38` | 0x4 | 1 | deleting destructor of r_Draft, tail into `f_70007e10f0` | body read (batch main-076) |
| `0x7000c3ad3c` | `0x24` | 0 | deleting destructor: runs `f_7000c3ad38` then frees the object | body read (batch 099) |
| `0x7000c3ad60` | `0xfc` | 0 | r_Draft slot 6: resets +`0x98`/+`0xbc`/+`0xcc` then calls `f_700169ead8` | body read (batch main-076) |
| `0x7000c3ae5c` | `0x70` | 0 | r_Draft slot 7: calls the +`0x1c8` callback of the +`0xd0` object and stores the result byte at +`0xb8` | body read (batch main-076) |
| `0x7000c3aecc` | `0x1dc` | 0 | r_Draft slot 8: builds the ARENACARD%d row text with the ^c2^ colour prefix | body read (batch main-076) |
| `0x7000c3b0a8` | `0x3c` | 0 | RefreshFromMessage handler: calls `f_7000aac4c4` then `f_700089d4e0` with `0xff` | body read (batch main-076) |
| `0x7000c3b0e4` | `0x154` | 1 | validates the +`0xa0`/+`0xb0` slots of the DD lineup and calls `f_7000c3b238` to test the position filter | body read (batch main-076) |
| `0x7000c3b238` | `0x108` | 1 | matches the DD_MS_FILTER entry against filter_pos_name and reports unknown options via `f_70008be280` | body read (batch main-076) |
| `0x7000c3b340` | 0xc | 0 | slot-4 getter returning the class-name pointer at +`0x44c` (r_Draft) | body read (batch main-076) |
| `0x7000c3b370` | 0x4 | 0 | tail-calls free on `x0`; deleting-destructor stub (vtable `0x70021c14d8`) | body read (batch main-076) |
| `0x7000c3b4a0` | 0x4 | 0 | deleting destructor slot: tail-calls free on the object in `x0` | body read (batch main-077) |
| `0x7000c3b4a4` | `0x248` | 0 | string buffer method: bails when the +`0x18` limit is below `x3`, else rebuilds the text with strlen... | body read (batch main-077) |
| `0x7000c3b6ec` | `0x160` | 1 | vtable `0x70021c1540` slot 3 string rebuild: guards the +`0x18` limit against `x3`, then copies via str... | body read (batch main-077) |
| `0x7000c3ba10` | `0x10` | 0 | thin stub that tail-calls the `"SELECTED_AVAILABLE_RAID"` data filler at `f_7000c3ba20` | body read (batch main-077) |
| `0x7000c3ba20` | `0x1f0` | 1 | fills the raid-home UI slots keyed `"SELECTED_AVAILABLE_RAID"`: pointers at +`0xf0`+0x4/+`0x54` and the... | body read (batch main-077) |
| `0x7000c3bc10` | `0x588` | 0 | builds the raid entry tile from "response": reads `"entry_fee"`, `"is_free"`, "timed", `"time_text"` an... | body read (batch main-077) |
| `0x7000c3c1e8` | `0xb4` | 0 | looks the "raid" record of `"AVAILABLE_RAIDS"` up through `f_70007df6f8` and returns 0 after the lookup | body read (batch main-077) |
| `0x7000c3c29c` | `0xb4` | 0 | same lookup as its available-raid twin but on the `"INPROGRESS_RAIDS"` list; returns 0 | body read (batch main-077) |
| `0x7000c3c350` | `0x158` | 0 | CRaidHomeMainView::JoinSession logs the coop mode as "true"/"false" and builds the session object | body read (batch main-077) |
| `0x7000c3c4a8` | `0x1b4` | 1 | parses the "REWARD_ITEM" of an "AVAILABLE_RAIDS"/"raid" entry: "throw_hand", "bat_hand", "quantit... | body read (batch main-077) |
| `0x7000c3c65c` | `0xb4` | 0 | strcmp test that tells an "avail" raid from an "inprog" one and returns a flag | body read (batch main-077) |
| `0x7000c3c710` | `0xd4` | 0 | builds the `"AVAILABLE_RAIDS"`/"raid" entry through `f_70007df6f8`/`f_70007dbf20`/`f_70009faa50` and retu... | body read (batch main-077) |
| `0x7000c3c828` | `0x2c` | 0 | loads RAID_PLAYERS from the global at +`0xf08` | body read (batch 099) |
| `0x7000c3c854` | `0x4c` | 0 | finds the raid object and copies the string at +`0x575` into its +`0x18` field for the `"team_id"` option | body read (batch main-077) |
| `0x7000c3c8d8` | 0x4 | 1 | r_HomeMain view destructor slot: tail-calls `f_70007e10f0` | body read (batch main-077) |
| `0x7000c3c8dc` | `0x24` | 0 | deleting destructor: runs `f_7000c3c8d8` then frees the object | body read (batch 099) |
| `0x7000c3c900` | `0x40` | 0 | r_HomeMain activation: calls `f_70007df4cc`, then for mode index >= 1 runs `f_7000a68310`, `f_70009fa2`... | body read (batch main-077) |
| `0x7000c3c940` | `0x4c` | 0 | r_HomeMain deactivation: calls `f_70007df4d0`, and when the sign bit of `x1` is set stores to +`0x1138` | body read (batch main-077) |
| `0x7000c3c9fc` | 0xc | 0 | returns the r_HomeMain view member pointer at +`0x938` | body read (batch main-077) |
| `0x7000c3ca2c` | 0x4 | 0 | deleting destructor of vtable `0x70021c1778`: tail-calls free | body read (batch main-077) |
| `0x7000c3cb5c` | 0x4 | 0 | deleting destructor of vtable `0x70021c17e0`: tail-calls free | body read (batch main-077) |
| `0x7000c3cb60` | `0x248` | 0 | string rebuild slot: refuses sizes above the +`0x18` limit, else copies with strlen and memmove | body read (batch main-077) |
| `0x7000c3cda8` | `0x160` | 1 | the 103-line twin of that rebuild: guards +`0x18`, calls `f_70008dc780` and copies with strlen/memmove | body read (batch main-077) |
| `0x7000c3cfe0` | `0x10` | 0 | stub that tail-calls the `"EQUIPPED_INDEX"` data filler `f_7000c3cff0` | body read (batch main-077) |
| `0x7000c3cff0` | `0xe0` | 1 | fills the "CARD" UI node with the `"EQUIPPED_INDEX"` and `"IS_EQUIPPED"` values, storing through `x1`+0... | body read (batch main-077) |
| `0x7000c3d0d0` | `0x3c0` | 0 | builds the arena-card rows for `"RAID_PERKS"`/`"arena_cards"`, naming each with snprintf `"ARENACARD%d"` | body read (batch main-077) |
| `0x7000c3d490` | `0x134` | 0 | reads the `"arena_card"` element of `"arena_cards"` under `"RAID_PERKS"` and returns it | body read (batch main-077) |
| `0x7000c3d5c4` | `0xcc` | 0 | maps the direction text "down", "left" or "right" to a view offset by strcmp | body read (batch main-077) |
| `0x7000c3d698` | `0x110` | 0 | tests whether the list at view +`0x98` holds an `"arena_card"` of `"RAID_PERKS"`; returns a bool | body read (batch main-077) |
| `0x7000c3d7a8` | `0x1d4` | 0 | fills the `"arena_card"` row of the `"arena_cards"` list under `"RAID_PERKS"` and returns it | body read (batch main-077) |
| `0x7000c3d97c` | `0x64` | 0 | parses an index with atoi, checks 0..2, indexes `x19` | body read (batch 099) |
| `0x7000c3d9e0` | `0x17c` | 0 | applies an arena-card change: "add_item_id"/"remove_item_id" on the "raid_team_id" card set in "R... | body read (batch main-077) |
| `0x7000c3dba4` | 0x4 | 1 | r_Perks view destructor slot: tail-calls `f_70007e10f0` | body read (batch main-077) |
| `0x7000c3dba8` | `0x24` | 0 | deleting destructor: runs `f_7000c3dba4` then frees the object | body read (batch 099) |
| `0x7000c3dbcc` | `0x44` | 0 | r_Perks mode switch: calls `f_70007df4cc` and for index >= 1 clears +`0x98`, +`0x9c` and +`0xa0` | body read (batch main-077) |
| `0x7000c3dc10` | 0x4 | 0 | r_Perks slot 7: tail-calls `f_70007df4d0` | body read (batch main-077) |
| `0x7000c3dc14` | `0x1a4` | 0 | looks up and updates the `"ARENACARD%d"` widget for one card through `f_7000df0aa0`/`f_7000df0fd0` | body read (batch main-077) |
| `0x7000c3ddb8` | 0xc | 0 | returns the r_Perks screen member at +`0x231` | body read (batch main-077) |
| `0x7000c3dde8` | 0x4 | 0 | deleting destructor of vtable `0x70021c1980`: tail-calls free | body read (batch main-077) |
| `0x7000c3df18` | 0x4 | 0 | deleting destructor of vtable `0x70021c19e8`: tail-calls free | body read (batch main-077) |
| `0x7000c3df1c` | `0x248` | 0 | string buffer slot: compares the +`0x18` limit with `x3`, then rebuilds the text with strlen and memmove | body read (batch main-077) |
| `0x7000c3e164` | `0x160` | 1 | 103-line companion of that rebuild, called by `0x7000c3df1c`: same +`0x18` guard then `f_70008dc780`/st... | body read (batch main-077) |
| `0x7000c3e3a0` | `0x10` | 0 | stub that tail-calls the `"PLAYER_REWARDHASH"` data filler `f_7000c3e3b0` | body read (batch main-077) |
| `0x7000c3e3b0` | `0x140` | 1 | fills the draft-reward node: "DRAFT_TEXT", the two reward hashes and the "NODE_HIGHLIGHT"/"NODE_S... | body read (batch main-077) |
| `0x7000c3e4f0` | `0x270` | 0 | builds StartingSituationData for the current raid | body read (batch 099) |
| `0x7000c3e760` | `0x3a4` | 0 | builds the trade-proposal text and refreshes the raid entry | body read (batch 099) |
| `0x7000c3eb04` | `0x5c` | 0 | sets the hidden-until-moment flag from a string argument | body read (batch 099) |
| `0x7000c3eb60` | `0x370` | 1 | builds one moment row ("name", "description", "difficulty") from "response", showing "Hidden unti... | body read (batch main-077) |
| `0x7000c3eed0` | `0x28` | 0 | exits the current raid through `f_70009f9f8c` | body read (batch 099) |
| `0x7000c3f1b8` | `0x7c` | 0 | checks the "NodeList" at view +`0x53c` and returns the matching entry, or 0 | body read (batch main-077) |
| `0x7000c3f320` | `0xad4` | 0 | builds the singles mission set: "moment_ids", "GroupId"/"SetsId"/"StartDate" for "SinglesMissionS... | body read (batch main-077) |
| `0x7000c3fdf4` | `0x78` | 0 | writes the raid `"team_id"` and asks `f_70009fbc60` for the `"quick_sell_value"` | body read (batch main-077) |
| `0x7000c3fe6c` | `0xa4` | 0 | formats the `"team_id"` into a text buffer using the "0123456789abcdef" nibble table and stores it | body read (batch main-077) |
| `0x7000c3ff10` | `0xec` | 0 | reads `"needs_draft"` from the "raid" record and formats `"raid_team_id"` for the draft check | body read (batch main-077) |
| `0x7000c3fffc` | `0xc8` | 0 | records a `"raid_success"` result against `"player_id"`/`"team_id"`/`"raid_id"`/`"node_index"` in the save... | body read (batch main-077) |

</details>
<details>
<summary><code>0x7000c40000</code> – <code>0x7000c7ffff</code> · 418 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000c4014c` | `0x24` | 0 | deleting destructor: runs `f_7000c40114` then frees the object | body read (batch 099) |
| `0x7000c40170` | `0x58` | 0 | r_Progress activation: after `f_70007df4cc` refreshes "SinglesChecksum" through `f_7000a68398` and cl... | body read (batch main-077) |
| `0x7000c401c8` | 0x4 | 0 | r_Progress slot 7: tail-calls `f_70007df4d0` | body read (batch main-077) |
| `0x7000c401cc` | `0x318` | 0 | lays out the progress screen: `"NODE%d"` rows, reward labels and the "Resume Draft"/"Manage Squad"... | body read (batch main-077) |
| `0x7000c404e4` | 0xc | 0 | returns the r_Progress screen member at +`0xaa3` | body read (batch main-077) |
| `0x7000c40514` | 0x4 | 0 | deleting destructor of vtable `0x70021c1ca8`: tail-calls free | body read (batch main-077) |
| `0x7000c40644` | 0x4 | 0 | deleting destructor of vtable `0x70021c1d10`: tail-calls free | body read (batch main-077) |
| `0x7000c40648` | `0x248` | 0 | string buffer slot: +`0x18` limit check against `x3`, then a rebuild via strlen and memmove | body read (batch main-077) |
| `0x7000c40890` | `0x160` | 1 | 103-line companion of that rebuild, called by `0x7000c40648`; same guard and memmove copy | body read (batch main-077) |
| `0x7000c40ad0` | `0x10` | 0 | stub that tail-calls the `"PLAYER_REWARDHASH"` node filler `f_7000c40ae0` | body read (batch main-077) |
| `0x7000c40ae0` | `0xf0` | 1 | fills one node reward row (`"NUM_NODE_REWARDS"` plus the two reward hashes) and resets +`0x28` | body read (batch main-077) |
| `0x7000c40bd0` | `0x38` | 0 | calls the boss-score hook `f_70009fac10` with null arguments | body read (batch 099) |
| `0x7000c40c08` | `0x104` | 1 | builds the `"REWARD_DATA"` list of "rewards" from "response" with the `"player_reward"` helper | body read (batch main-077) |
| `0x7000c40d44` | `0x28` | 0 | exits the current raid through `f_70009f9f8c` | body read (batch 099) |
| `0x7000c40d6c` | `0x2c` | 0 | loads RAID_PLAYERS through `f_70009fb1e8` | body read (batch 099) |
| `0x7000c40e00` | `0x68` | 0 | parses a reward id with atoi and loads REWARD_DATA | body read (batch 099) |
| `0x7000c40ed0` | `0xec` | 0 | sets "TeamId" on the raid found by `"raid_id"` and frees the temporary with operator delete | body read (batch main-077) |
| `0x7000c40fbc` | `0x120` | 0 | joins `"player_ids"` into a comma list with `",%lu"` and writes "StateId" for the `"team_id"`/`"raid_id"`... | body read (batch main-077) |
| `0x7000c41118` | 0x4 | 1 | r_StartNew view destructor slot: tail-calls `f_70007e10f0` | body read (batch main-077) |
| `0x7000c4111c` | `0x24` | 0 | deleting destructor: runs `f_7000c41118` then frees the object | body read (batch 099) |
| `0x7000c41140` | `0x4c` | 0 | r_StartNew activation: calls `f_70007df4cc` and touches the object at +`0xfd0` when index >= 1 | body read (batch main-077) |
| `0x7000c4118c` | `0x30` | 0 | r_StartNew deactivation: `f_70007df4d0`, then tail `f_7000a68360` when the sign bit of `x1` is set | body read (batch main-077) |
| `0x7000c411bc` | `0x140` | 0 | looks up the `"RAID_REWARD%d"` and `"PLAYER_REWARD%d"` widgets (`x2` = 4 keys) with `f_7000df0aa0` | body read (batch main-077) |
| `0x7000c412fc` | 0xc | 0 | returns the r_StartNew screen member at +`0x6fa` | body read (batch main-077) |
| `0x7000c4132c` | 0x4 | 0 | deleting destructor of vtable `0x70021c1f10`: tail-calls free | body read (batch main-077) |
| `0x7000c4145c` | 0x4 | 0 | deleting destructor of vtable `0x70021c1f78`: tail-calls free | body read (batch main-077) |
| `0x7000c41460` | `0x248` | 0 | string buffer slot: +`0x18` limit against `x3`, then a strlen/memmove rebuild | body read (batch main-077) |
| `0x7000c416a8` | `0x160` | 1 | 103-line companion of that rebuild, called by `0x7000c41460`; same guard, `f_70008dc780` and memmove | body read (batch main-077) |
| `0x7000c418e0` | `0x10` | 0 | stub that tail-calls the `"EXCLUSIVE_PLR_INX"` filler `f_7000c418f0` | body read (batch main-077) |
| `0x7000c418f0` | `0x9fc` | 1 | fills the raid schedule panel: "CURR_DATE", "DAYS_UNTIL", "PHASE", "END_MONTH"/"END_DAY" and "EXC... | body read (batch main-077) |
| `0x7000c42f2c` | `0x4c` | 0 | parses an int with atoi and stores byte +`0x13c` | body read (batch 099) |
| `0x7000c430e0` | `0x58` | 0 | bounds-checks the player-card cursor (+`0x13d` <= 9, +`0x138` <= 1) and returns the card slot at inde... | body read (batch main-077) |
| `0x7000c43158` | `0x68` | 0 | name dispatch via strcmp(`x1`+`0x54a`) then stores two strings | body read (batch 099) |
| `0x7000c431c0` | `0x10` | 0 | stub that tail-calls the `"POS_IN_ORDER"` filler `f_7000c431d0` | body read (batch main-077) |
| `0x7000c431d0` | `0x100` | 1 | fills the player/order panel: "PLAYER", "TEAM", "OPP_PITCHER", "SEL_PLR_INX", "NUM_PLAYERS" and "... | body read (batch main-077) |
| `0x7000c4333c` | 0x4 | 1 | PlayerLock view destructor slot: tail-calls `f_70007e10f0` | body read (batch main-077) |
| `0x7000c43340` | `0x24` | 0 | deleting destructor: runs `f_7000c4333c` then frees the object | body read (batch 099) |
| `0x7000c43364` | `0x4b4` | 0 | PlayerLock view setup: zeroes +`0x80`, +`0x90` and +`0x98`, then queries the roster with `f_700181c83c`/f... | body read (batch main-077) |
| `0x7000c43818` | 0x4 | 0 | PlayerLock slot 7: tail-calls `f_70007df4d0` | body read (batch main-077) |
| `0x7000c4381c` | `0x2c8` | 0 | PlayerLock row update: for count `x2` > 0 fills the lock rows via `f_700181c83c`/`f_700184aca0`/f_70018... | body read (batch main-077) |
| `0x7000c43ae4` | 0xc | 0 | returns the PlayerLock screen member at +`0x266` | body read (batch main-077) |
| `0x7000c43b14` | 0x4 | 0 | deleting destructor of vtable `0x70021c2118`: tail-calls free | body read (batch main-077) |
| `0x7000c43c50` | `0x10` | 0 | stub that tail-calls the `"HAS_MLB_AFFILIATE"` filler `f_7000c43c60` | body read (batch main-077) |
| `0x7000c43c60` | `0x130` | 1 | fills the player "STAT_TAB": "PLAYER", "SELECTED_PLAYER", "NUM_PLAYERS" and the "HAS_`MLB_AFFILIAT`... | body read (batch main-077) |
| `0x7000c43d90` | `0x1074` | 0 | free-agent/contract editor dialog (1187 lines): edits "first_name", "last_name", "throw_hand", "m... | body read (batch main-077) |
| `0x7000c44f6c` | `0x70` | 0 | player-card paging: probes `f_70008bb110`, then clamps the cursor against the card list at +`0x98` | body read (batch main-077) |
| `0x7000c44fec` | `0x250` | 0 | formats a string with strcpy and refreshes the +`0xb0` entry | body read (batch 099) |
| `0x7000c4523c` | `0x1e0` | 0 | PlayerSearch list update: clears the widget tree with `f_7000df0e34`, then rebuilds rows via f_7001... | body read (batch main-077) |
| `0x7000c45480` | `0x3784` | 1 | builds every PlayerSearch filter row ("POSITION", "spos", "first_name", "last_name", "age_min", "... | body read (batch main-077) |
| `0x7000c48cb0` | `0x24` | 0 | deleting destructor: runs `f_7000c48c58` then frees the object | body read (batch 099) |
| `0x7000c48cd4` | `0x4a4` | 0 | parses the min_ and `_max` contract keys then copies strings | body read (batch 099) |
| `0x7000c49178` | `0x478` | 1 | registers the "_min"/"_max" option pairs of PlayerSearch and reports "named option '%s' could not... | body read (batch main-077) |
| `0x7000c495f0` | `0x6bc` | 2 | matches the `"min_"`/`"max_"` prefixed PlayerSearch options with memcmp and files each pair | body read (batch main-077) |
| `0x7000c49cac` | `0x124` | 2 | compares option names with memcmp and reports unknown options | body read (batch 099) |
| `0x7000c49dd0` | `0x338` | 1 | parses the `"ind_at1"`..`"ind_at4"` indices and the `"ind#_min,ind#_max"` spec for PlayerSearch | body read (batch main-077) |
| `0x7000c4a108` | `0x1c8` | 1 | formats a PlayerSearch option key with `"%s%d%s"` and appends it to the list | body read (batch main-077) |
| `0x7000c4a2d0` | `0x170` | 2 | registers the four contract filters: length and remaining, min and max | body read (batch main-077) |
| `0x7000c4a440` | `0xeac` | 1 | builds the "league"/"level" filter rows, parsing with atoi and formatting the text with snprintf | body read (batch main-077) |
| `0x7000c4b2ec` | `0xb60` | 2 | maps the stat abbreviations ("STA,CLT,H_PER_BF_L") to PlayerSearch stat filter rows, keyed by "PO... | body read (batch main-077) |
| `0x7000c4bee8` | `0x138` | 1 | applies the "POSITION" filter: atoi the option and hand it to `f_70018450e8` | body read (batch main-077) |
| `0x7000c4c020` | `0x3c0` | 1 | applies the "spos" position code via atoi and `f_7001844d48` | body read (batch main-077) |
| `0x7000c4c3e0` | `0x150` | 1 | formats a key with snprintf then searches it with strstr | body read (batch 099) |
| `0x7000c4c530` | `0xb4` | 1 | parses an option with atoi and checks its upper bound | body read (batch 099) |
| `0x7000c4c5e4` | `0xb4` | 1 | parses an option with atoi and checks its lower bound | body read (batch 099) |
| `0x7000c4c698` | `0x78` | 1 | resolves a named option to an integer value | body read (batch 099) |
| `0x7000c4c710` | `0xf0` | 1 | applies the "level" filter: atoi then `f_700185bc80`/`f_700185bf90`/`f_700185bf80` | body read (batch main-077) |
| `0x7000c4c800` | `0xb0` | 1 | applies the `"free_agent"` flag: atoi the option and store it through `f_70018450e8` | body read (batch main-077) |
| `0x7000c4c8b0` | `0x5a0` | 1 | loops the four `"ind_at1"`..`"ind_at4"` indicator filters, formatting their names with `"ind%d_"` | body read (batch main-077) |
| `0x7000c4ce50` | `0xc4c` | 1 | builds the player-search indicator rows including `"pitch_type"`, naming them with `"ind%d_"` (880 li... | body read (batch main-077) |
| `0x7000c4da9c` | 0xc | 1 | returns the PlayerSearch screen member at +`0xb8e` | body read (batch main-077) |
| `0x7000c4dacc` | 0x4 | 0 | deleting destructor of vtable `0x70021c2490`: tail-calls free | body read (batch main-077) |
| `0x7000c4dbfc` | 0x4 | 0 | deleting destructor slot of the small object class whose sibling compares +`0x18` and allocates 0x1... | body read (batch main-077) |
| `0x7000c4dcf4` | 0x4 | 0 | deleting destructor of vtable `0x70021c2538`: tail-calls free | body read (batch main-077) |
| `0x7000c4f0a4` | `0x6c` | 0 | sets byte +`0x9c` when the name matches case-insensitively | body read (batch 099) |
| `0x7000c4f110` | `0x78` | 0 | sets the 16-bit field +`0x98` on a case-insensitive name match | body read (batch 099) |
| `0x7000c4f188` | `0x8c` | 0 | sets byte +`0x9b` on a case-insensitive name match | body read (batch 099) |
| `0x7000c4f214` | `0xa4` | 0 | sets byte +`0x9b` on a second case-insensitive name match | body read (batch 099) |
| `0x7000c4f2b8` | `0x238` | 0 | matches a name case-insensitively then loads its resource | body read (batch 099) |
| `0x7000c4f4f0` | `0x10` | 0 | tail thunk into `f_7000c4f500`, the writer of the `"DATABASE_INDEX"` parameter table | body read (batch main-078) |
| `0x7000c4f500` | `0x100` | 1 | fills a `0xc0`-byte UI parameter table at +`0x158` with the `"DATABASE_INDEX"`/"PLAYER"/`"STAT_TYPE"` key... | body read (batch main-078) |
| `0x7000c4f600` | `0x15c` | 0 | PlayerStatsEditor widget virtual (slot 8): runs the `f_7000df0e34` setup, then `f_7000c4f75c` to rebu... | body read (batch main-078) |
| `0x7000c4f75c` | `0x1b4` | 1 | bounded strncpy of the text at `x1`+`0x30d` (length-1) and rebuild of the "EMPTY" label via `f_700048fdd8` | body read (batch main-078) |
| `0x7000c4fb94` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees the object | body read (batch 099) |
| `0x7000c4fbb8` | 0xc | 0 | returns the class-name pointer `x0`+`0xe55` ("PlayerStatsEditor") | body read (batch main-078) |
| `0x7000c4ff50` | `0x10` | 0 | tail thunk into `f_7000c4ff60`, the `"CONFIRM_BAR_CURRENT"` table writer | body read (batch main-078) |
| `0x7000c4ff60` | `0xe8` | 1 | fills a `0xa0`-byte parameter table at +`0x228` with the reveal and confirm-bar keys and three 16-bit... | body read (batch main-078) |
| `0x7000c50048` | `0x228` | 0 | Presentation widget virtual (slot 8): sets up via `f_7000df0e34`, then loops over up to `x21`-1 rows... | body read (batch main-078) |
| `0x7000c50270` | `0xa8` | 0 | Presentation slot 6: clears the pointer at +`0x18`, sets a byte from the +`0x748` table, calls f_7000... | body read (batch main-078) |
| `0x7000c504a8` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees the object | body read (batch 099) |
| `0x7000c504cc` | 0xc | 0 | returns the class-name pointer `x0`+`0xb11` ("Presentation") | body read (batch main-078) |
| `0x7000c5062c` | `0x64` | 0 | adds a parsed int to the 16-bit counter at +`0x98` | body read (batch 099) |
| `0x7000c50690` | `0x10` | 0 | tail thunk into `f_7000c506a0`, the "PLAYER" parameter-table writer | body read (batch main-078) |
| `0x7000c506a0` | `0x84` | 1 | writes the "PLAYER" entry into the table at `x0`+`0x278` (16-bit +`0x10`, 64-bit +`0x18`) and tails f_700... | body read (batch main-078) |
| `0x7000c50724` | `0xc0` | 0 | RecentGames widget virtual (slot 8): `f_7000df0e34` setup then per-row work while `x21` is non-zero | body read (batch main-078) |
| `0x7000c50858` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees the object | body read (batch 099) |
| `0x7000c5087c` | 0xc | 0 | returns the class-name pointer `x0`+`0xd21` ("RecentGames") | body read (batch main-078) |
| `0x7000c509e0` | `0x10` | 0 | tail thunk into `f_7000c509f0`, the `"SCOUT_POS_STR"` table writer | body read (batch main-078) |
| `0x7000c509f0` | `0xfc` | 1 | fills the scout-report labels (LAST_NAME, FIRST_NAME, REGION_STR, DISC_POS_STR, SCOUT_POS_STR) in... | body read (batch main-078) |
| `0x7000c50e6c` | `0xb8` | 0 | loads PlayerCard data for the selected card at +`0x448` | body read (batch 099) |
| `0x7000c50f88` | `0xc8` | 0 | ScheduleGoToTradeHub action: tests `f_7000aa617c`(`0x1a`) and pushes the trade-hub screen | body read (batch main-078) |
| `0x7000c51098` | `0xa8` | 0 | ScheduleGoToCounterTrade action: indexes the `0x160`-stride array by `LD8[x0+0x127a]` and schedules t... | body read (batch main-078) |
| `0x7000c51140` | `0x13c` | 0 | copies a name with strcpy into the slot at +`0x1279` | body read (batch 099) |
| `0x7000c5127c` | `0xd0` | 0 | parses an index with atoi and selects a card | body read (batch 099) |
| `0x7000c5134c` | `0x84` | 0 | parses an int with atoi and rewrites the slot at +`0x1279` | body read (batch 099) |
| `0x7000c513d0` | `0x10` | 0 | tail thunk into `f_7000c513e0`, the `"IS_PAST_TRADE_DEADLINE"` table writer | body read (batch main-078) |
| `0x7000c513e0` | `0x3f4` | 1 | builds the `0x400`-byte trade-deadline table at +`0x7d0` with the budget keys, counter-trade org and... | body read (batch main-078) |
| `0x7000c517d4` | `0x830` | 0 | BlockbusterTrade widget slot 8: lays out the salary rows, formatting negative amounts with `"-$%.2fM"` | body read (batch main-078) |
| `0x7000c520f0` | `0x214` | 1 | formats a label with snprintf from the card fields | body read (batch 099) |
| `0x7000c53018` | `0x24` | 0 | deleting destructor: runs `f_7000c53014` then frees the object | body read (batch 099) |
| `0x7000c530a0` | `0x8f4` | 0 | BlockbusterTrade screen routine: strcasecmp-matches `"Miscellaneous\BlockbusterTrade"` and register... | body read (batch main-078) |
| `0x7000c539ec` | `0x18c` | 0 | sibling `"Miscellaneous\BlockbusterTrade"` screen routine: strcasecmp name match then builds the sc... | body read (batch main-078) |
| `0x7000c54cb8` | 0xc | 0 | returns the class-name pointer `x0`+`0xf81` ("BlockbusterTrade") | body read (batch main-078) |
| `0x7000c54e18` | `0x314` | 4 | formats the `"%d/%d"` page counter and a "%s. %s" caption with a `"%1.2f"` value into a memset buffer... | body read (batch main-078) |
| `0x7000c5512c` | `0x34` | 0 | toggles counter +`0x28c` and refreshes the %d/%d label | body read (batch 100) |
| `0x7000c55160` | `0xc8` | 0 | checks the `f_7001812610` result, updates the %d/%d counter | body read (batch 100) |
| `0x7000c55228` | `0xbc` | 0 | compares the query result with 3, relabels the counter | body read (batch 100) |
| `0x7000c552e4` | `0x64` | 0 | builds the PlayerCard call from +`0x288`/+`0x28c`, sets +`0x290` | body read (batch 100) |
| `0x7000c55480` | `0x10` | 0 | tail thunk into `f_7000c55490`, the `"CURR_LEAGUE_STR"` table writer | body read (batch main-078) |
| `0x7000c55490` | `0x394` | 1 | builds the `0x3a0`-byte awards table at +`0xba0` from the league, month, award and pitcher keys | body read (batch main-078) |
| `0x7000c55824` | `0x544` | 0 | PlayerOfTheMonth widget slot 8: initialises and fills the month/award rows, substituting "EMPTY"... | body read (batch main-078) |
| `0x7000c56110` | `0x58` | 0 | PlayerOfTheMonth slot 6: resets +`0x28c` and rebuilds the `"%d/%d"` page text at +`0x98` from `f_7001812`... | body read (batch main-078) |
| `0x7000c5616c` | 0xc | 0 | returns the class-name pointer `x0`+`0xb2d` ("PlayerOfTheMonth") | body read (batch main-078) |
| `0x7000c562d0` | `0x10` | 0 | tail thunk into `f_7000c562e0`, the `"MILB_ROUND1"` table writer | body read (batch main-078) |
| `0x7000c562e0` | `0xc8` | 1 | writes the minor-league round results (WINS, WINNER, TEAM, MILB_ROUND1..3) into the block at `x1`+0... | body read (batch main-078) |
| `0x7000c56d24` | `0x178` | 0 | Schedule screen slot 7: strcmp-matches the screen name and opens it through `f_700075aaac` and f_70... | body read (batch main-078) |
| `0x7000c57494` | `0x3a8` | 0 | slot 13: allocates `0x160` bytes and opens the arena screen named by the "ol_MarketplaceBrowse"/"ol... | body read (batch main-078) |
| `0x7000c5783c` | `0x60` | 0 | slot 14: constructs the `0x98`-byte "Inbox" widget from the string at `x1`+`0xc12` and pushes it | body read (batch main-078) |
| `0x7000c5799c` | `0x234` | 0 | slot 16: fills the 9-byte buffer at +`0x5b8` with `0x01` bytes and re-renders the "Y057" label | body read (batch main-078) |
| `0x7000c57bd0` | `0x168` | 0 | slot 17: raises the "Are you sure you want to delete this message?" confirm, bailing out when the... | body read (batch main-078) |
| `0x7000c57d38` | `0x128` | 0 | slot 18: raises the "Are you sure you want to delete all messages?" confirm, leaving early when +... | body read (batch main-078) |
| `0x7000c57e60` | `0x128` | 0 | slot 19: parses the 16-bit selection with `f_70008bb110` and re-renders the "Y057" label via f_7000... | body read (batch main-078) |
| `0x7000c58010` | `0x10` | 0 | tail thunk into `f_7000c58020`, the `"MISSION_REFRESH_TIMER"` table writer | body read (batch main-078) |
| `0x7000c58020` | `0x110` | 1 | writes the mission timer pair (MISSION_TIMER, MISSION_REFRESH_TIMER) into the block at `x1`+`0x1a8` | body read (batch main-078) |
| `0x7000c58130` | `0x32c` | 0 | walks the "missions"/"mission" table and fills the timed-tab rows with their `"refresh_time"` | body read (batch main-078) |
| `0x7000c5845c` | `0x78` | 0 | returns the `"mission_id"` of the current mission (DATA_M_CURRENT) via the JSON key walk | body read (batch main-078) |
| `0x7000c584d4` | `0x120` | 0 | fills the DATA_M_CURRENT_REWARD row from the current mission's "reward"/"item" fields | body read (batch main-078) |
| `0x7000c585f4` | `0x11c` | 0 | builds the MISSION OPTIONS menu with "Exchange Items", "Collect Mission" and "CANCEL" entries key... | body read (batch main-078) |
| `0x7000c58710` | `0x110` | 0 | pops the "Discard mission for a new one?" confirm when the current mission's can_discard flag is set | body read (batch main-078) |
| `0x7000c58b70` | `0x134` | 0 | ol_Missions slot 8: renders the mission timer line ("^c2^EXPIRED" or "^c2^NEXT DAILY READY!") wit... | body read (batch main-078) |
| `0x7000c58ca4` | 0xc | 0 | returns the class-name pointer `x0`+`0x2e2` (`"ol_Missions"`) | body read (batch main-078) |
| `0x7000c58cd8` | `0x248` | 0 | basic_string vtable slot 2: assign path calling strlen then memmove into the string buffer | body read (batch main-078) |
| `0x7000c58f20` | `0x160` | 1 | basic_string vtable slot 3: append/insert path using `f_70008dc780`, strlen and memmove | body read (batch main-078) |
| `0x7000c594d0` | `0x10` | 0 | tail thunk into `f_7000c594e0`, the `"MISSION_TIMERS"` table writer | body read (batch main-078) |
| `0x7000c594e0` | `0xf8` | 1 | writes the `"MISSION_TIMERS"` entry at `x0`+`0xd88` and walks the `0x20`-byte stride list at `x1`+`0x110` | body read (batch main-078) |
| `0x7000c595d8` | `0x98` | 0 | fills the mission-group category rows by walking "mission_groups" and reading "mission_group_cate... | body read (batch main-078) |
| `0x7000c59670` | `0x3f0` | 0 | builds the per-group mission list (DATA_MS) from "missions"/"mission" selected by `"mission_group_id"` | body read (batch main-078) |
| `0x7000c59abc` | `0xc8` | 0 | returns the selected mission group: parses the 16-bit index then looks up `"mission_group"` under D... | body read (batch main-078) |
| `0x7000c59b84` | `0x120` | 0 | fills DATA_MS_CURRENT_REWARD from the current group mission's "reward"/"item" fields | body read (batch main-078) |
| `0x7000c59ca4` | `0x12c` | 0 | builds the MISSION OPTIONS menu for a group mission, gated on is_complete and keyed by criteria_id | body read (batch main-078) |
| `0x7000c5a280` | `0xfc` | 0 | ol_MissionGroup slot 8: writes the group timer line, using "^c2^EXPIRED" once the time has run out | body read (batch main-078) |
| `0x7000c5a37c` | 0xc | 0 | returns the class-name pointer `x0`+`0xe76` (`"ol_MissionGroup"`) | body read (batch main-078) |
| `0x7000c5a3b0` | `0x248` | 0 | basic_string vtable slot 2: assign path with strlen and memmove for the group-name string | body read (batch main-078) |
| `0x7000c5a5f8` | `0x160` | 1 | basic_string vtable slot 3: append/insert path for the group-name string | body read (batch main-078) |
| `0x7000c5aba0` | `0x10` | 0 | tail thunk into `f_7000c5abb0`, the `"FEED_TOTAL_ITEMS"` table writer | body read (batch main-078) |
| `0x7000c5abb0` | `0x190` | 1 | writes the item-feed row keys (FEED_ITEM_NAME/QTY/TYPE/RARITY/RANK, FEED_TOTAL_ITEMS) into the bl... | body read (batch main-078) |
| `0x7000c5ad40` | `0x400` | 0 | builds the `"CARD%d"` feed cards for one page of the mission's DATA_ME items | body read (batch main-078) |
| `0x7000c5b140` | `0x408` | 0 | writes the advancement result lines (item_ids, item_qtys, advancement_results) into DATA_ME_ADV u... | body read (batch main-078) |
| `0x7000c5b630` | `0x2b8` | 0 | reads the item quantity and is_feed flags out of the DATA_ME items list | body read (batch main-078) |
| `0x7000c5b8e8` | `0x428` | 0 | fills an item's name/type_id/rarity_id from the DATA_ME items list, parsing the ids with atoi | body read (batch main-078) |
| `0x7000c5bd10` | `0x37c` | 0 | matches a DATA_ME item by its feed_value (atoi) and is_feed/quantity flags and returns the item | body read (batch main-078) |
| `0x7000c5c09c` | `0x70` | 0 | returns the `"state_id"` of the DATA_ME_ADV entry, or 0 when the lookup fails | body read (batch main-078) |
| `0x7000c5c10c` | `0xc8` | 0 | reads `"total_pages"` of DATA_ME and returns it as an integer through atoi | body read (batch main-078) |
| `0x7000c5c1d4` | `0x108` | 0 | returns the type_id of the selected DATA_ME item, using the 16-bit selection index | body read (batch main-078) |
| `0x7000c5c5b0` | `0x330` | 0 | vtable slot 8: copies the id at `x1`+0x0 to the stack, looks up +`0x98`, then formats the `"%d/%d"` tex... | body read (batch main-079) |
| `0x7000c5c9e0` | `0x17c` | 4 | clears +`0xa0`/+`0xa8`, then reads the DATA_ME mission record and fills display_type, current_progres... | body read (batch main-079) |
| `0x7000c5cd44` | 0xc | 0 | returns `x0 + 0x1b5`, its `"ol_MissionExchange"` UI name string | body read (batch main-079) |
| `0x7000c5cd74` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3598` slot 1 (basic_string helper) | body read (batch main-079) |
| `0x7000c5cd78` | `0x248` | 0 | basic_string assign helper: length check on +`0x18`, then strlen/memmove through an indirect dispat... | body read (batch main-079) |
| `0x7000c5cfc0` | `0x160` | 1 | second half of the basic_string helper: rechecks +`0x18`, copies `0x18` bytes via `f_70008dc780` then m... | body read (batch main-079) |
| `0x7000c5d1f4` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3610` slot 1 | body read (batch main-079) |
| `0x7000c5d324` | 0x4 | 0 | frees the map node: tail call to free, vtable `0x70021c3678` slot 1 | body read (batch main-079) |
| `0x7000c5d41c` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c36b8` slot 1 | body read (batch main-079) |
| `0x7000c5d70c` | `0x14` | 1 | vector bounds failure: adds `0x4c0` to `x0` and calls the length_error thrower `f_700000e650`, then f_7... | body read (batch main-079) |
| `0x7000c5d720` | `0x10` | 1 | thin wrapper: tail-calls `f_7000c5d730`, the table slot that uses `"HEADER_TOTAL_USERS"` | body read (batch main-079) |
| `0x7000c5d730` | `0x188` | 1 | UI table builder: loads the header/tab and MYSTATS keys into the table object through `f_7000df0950` | body read (batch main-079) |
| `0x7000c5dfec` | `0x27c` | 0 | fills the leaderboard player rows from LB_VIEW_DATA: player_id, username, platform and platform_a... | body read (batch main-079) |
| `0x7000c5e288` | `0xe4` | 0 | picks the online mode by strcmp against COTW / ARENA_EVENT / KOTH and applies the switch through... | body read (batch main-079) |
| `0x7000c5e36c` | `0x24` | 0 | logs the online-mode switch when flag +`0xfc` is set | body read (batch 100) |
| `0x7000c5e398` | `0x34c` | 0 | builds the friends leaderboard request: LEADERBOARD_FILTER with game_type, page, per_page, column... | body read (batch main-079) |
| `0x7000c5e6e4` | `0x2e4` | 0 | builds the individual leaderboard request: type INDIVIDUAL with page, per_page and friends_only t... | body read (batch main-079) |
| `0x7000c5e9c8` | `0x250` | 0 | fills a leaderboard query: type, page, per_page, limit, friends_only and the sort column from f_7... | body read (batch main-079) |
| `0x7000c5ec18` | `0x250` | 0 | same query fill for the arena event board: type ARENAEVENT plus page, per_page, limit and friends... | body read (batch main-079) |
| `0x7000c5f14c` | `0xe0` | 0 | rate gate: if the +`0xd8` flag is set and the float at +`0xdc` is below 0.5, clears +`0xd8` and fetches... | body read (batch main-079) |
| `0x7000c5f22c` | `0x1c4` | 0 | rebuilds the current player row: reads CURRENT_PLAYER and username, and warns through `f_7000ad807`... | body read (batch main-079) |
| `0x7000c5f3f0` | `0x340` | 1 | initialises the marketplace browse screen, clears +`0xa0`, looks up EMPTY | body read (batch 100) |
| `0x7000c5f8c0` | `0x4e4` | 2 | builds a `0x60`-byte leaderboard request: parses the LIFETIME/WEEKLY/MONTHLY type with strchr and f... | body read (batch main-079) |
| `0x7000c5fdb4` | `0x1d0` | 0 | vtable slot 8: looks up the CURRENT_ROW username via `f_7000df0aa0` and renders the row with f_7000... | body read (batch main-079) |
| `0x7000c5ff84` | `0x168` | 1 | loads the LB_VIEW_MYSTATS row text for the username, branching on the +`0xf8` view mode against 4 | body read (batch main-079) |
| `0x7000c600ec` | `0x10c` | 5 | loads the leaderboard column headers: COLUMN.VCOUNT and COLUMN[%d].NAME, then writes sort_column... | body read (batch main-079) |
| `0x7000c601f8` | 0xc | 0 | returns `x0 + 0xcb5`, its `"ol_Leaderboard"` UI name string | body read (batch main-079) |
| `0x7000c60228` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3aa0` slot 1 | body read (batch main-079) |
| `0x7000c60358` | 0x4 | 0 | frees the string object: tail call to free, vtable `0x70021c3b08` slot 1 | body read (batch main-079) |
| `0x7000c6035c` | `0x248` | 0 | basic_string assign helper, same 163-line body as `0x7000c5cd78`: +`0x18` length check then strlen/me... | body read (batch main-079) |
| `0x7000c607d8` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3b80` slot 1 | body read (batch main-079) |
| `0x7000c60904` | 0x4 | 0 | frees the container node: tail call to free, vtable `0x70021c3bf0` slot 1 | body read (batch main-079) |
| `0x7000c609fc` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3c30` slot 1 | body read (batch main-079) |
| `0x7000c60ae0` | `0x10` | 0 | thin wrapper: tail-calls `f_7000c60af0`, the table slot that uses `"LINKED_ACCOUNT"` | body read (batch main-079) |
| `0x7000c60af0` | `0xec` | 1 | fills a cloud save table row: DESCRIPTION, MODE_NAME, TIME_STAMP and LINKED_ACCOUNT keys, then f_... | body read (batch main-079) |
| `0x7000c60bdc` | `0x87c` | 0 | cloud save download step: reads the CSDATA description (falls back to "No description.") and logs... | body read (batch main-079) |
| `0x7000c61458` | `0x7c` | 0 | reads CSDATA cloud_saves.total and returns that count, adding one when the stored value compares... | body read (batch main-079) |
| `0x7000c6158c` | `0x128` | 0 | parses the cloud save response: reads the type field and calls `f_7000a62db4` when the result objec... | body read (batch main-079) |
| `0x7000c616b4` | `0x6dc` | 0 | reads name, description, uuid and data from the cloud save and formats the uuid with `f_7001538a18` | body read (batch main-079) |
| `0x7000c61d90` | `0x78` | 0 | reads CSDATA cloud_saves.cloud_save[0].id through `f_70007dbe00` and returns it, or 0 when the look... | body read (batch main-079) |
| `0x7000c622ec` | `0x290` | 0 | vtable slot 8: dispatches on the id at `x1`+0x0 to `f_7000df0aa0` and renders the cloud save name/des... | body read (batch main-079) |
| `0x7000c6257c` | `0x2b4` | 1 | cloud save upload: formats cloud_saves.cloud_save[0].uuid and calls `f_700053a690`, logging the mis... | body read (batch main-079) |
| `0x7000c62840` | 0xc | 0 | returns `x0 + 0x935`, its `"ol_CloudStorage"` UI name string | body read (batch main-079) |
| `0x7000c62870` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3d88` slot 1 | body read (batch main-079) |
| `0x7000c629a0` | 0x4 | 0 | frees the string object: tail call to free, vtable `0x70021c3df0` slot 1 | body read (batch main-079) |
| `0x7000c629a4` | `0x248` | 0 | basic_string assign helper, same 163-line body as `0x7000c5cd78`: +`0x18` length check then strlen/me... | body read (batch main-079) |
| `0x7000c62e20` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c3e68` slot 1 | body read (batch main-079) |
| `0x7000c62e40` | `0x10` | 0 | thin wrapper: tail-calls `f_7000c62e50`, the table slot that uses `"PICKS_REMAINING"` | body read (batch main-079) |
| `0x7000c62e50` | `0x23c` | 1 | draft picks table row: writes the PICKS_REMAINING, PICK_INDEX and ROUND_RARITY_ID widgets at +0x2... | body read (batch main-079) |
| `0x7000c6308c` | `0x54` | 0 | writes the item_id at +`0x98` into the draft query and calls `f_7000c63d30` to refresh the previous p... | body read (batch main-079) |
| `0x7000c630e0` | `0x2b4` | 0 | parses a draft pack: reads picks_current and item_draft_pack_id and fills the item_pick_ids list | body read (batch main-079) |
| `0x7000c63394` | `0x6c` | 0 | writes item_draft_pack_id (+`0x98`) and current_round (+`0x9c`) into the request and refreshes the pr... | body read (batch main-079) |
| `0x7000c63400` | `0x144` | 0 | resolves DP_DATA_PICK_CURRENT picks_current item and leaves 2 in `x0` on the not-found path | body read (batch main-079) |
| `0x7000c63544` | `0x10c` | 0 | looks up the current draft pick (DP_DATA picks_current by pick_index) and returns 0 when the look... | body read (batch main-079) |
| `0x7000c63650` | `0x12c` | 0 | queries the draft item by type_id and leaves 2 in `x0` when the lookup fails | body read (batch main-079) |
| `0x7000c6377c` | `0x1c` | 0 | returns whether picks_current (`f_7000c63c40`) is non-zero | body read (batch 100) |
| `0x7000c637a8` | `0x110` | 0 | reads can_sell and quantity for the current draft pick from DP_DATA and returns the lookup result | body read (batch main-079) |
| `0x7000c63a4c` | `0x1f4` | 0 | vtable slot 8: renders the draft pack row from DP_DATA picks_current item, rarity_id and pick_ind... | body read (batch main-079) |
| `0x7000c63c40` | `0xf0` | 3 | resolves the current pick item: reads the +`0xa0` index and looks up picks_current/pick_index in DP... | body read (batch main-079) |
| `0x7000c63d30` | `0x230` | 3 | builds the draft pick card: formats the CARD%d widget name from round_current/picks_total and fil... | body read (batch main-079) |
| `0x7000c63f60` | 0xc | 0 | returns `x0 + 0x209`, its `"ol_DraftPacks"` UI name string | body read (batch main-079) |
| `0x7000c63f90` | 0x4 | 0 | frees the string object: tail call to free, vtable `0x70021c3fe8` slot 1 | body read (batch main-079) |
| `0x7000c63f94` | `0x248` | 0 | basic_string assign helper: length check on +`0x18`, then strlen/memmove through an indirect dispatch | body read (batch main-079) |
| `0x7000c64410` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c4060` slot 1 | body read (batch main-079) |
| `0x7000c64540` | 0x4 | 0 | frees the node table: tail call to free, vtable `0x70021c40c8` slot 1 | body read (batch main-079) |
| `0x7000c64638` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c4108` slot 1 | body read (batch main-079) |
| `0x7000c6468c` | `0xe4` | 0 | parses a challenger profile: reads team_id and league_id from the team data via `f_7000929604` and... | body read (batch main-079) |
| `0x7000c64770` | `0x848` | 0 | builds the league settings list: reads league_settings GAME_OPTIONS and fills each setting's disp... | body read (batch main-079) |
| `0x7000c65010` | `0x24` | 0 | vtable slot 6: calls `f_70007df4cc` then tail-calls `f_7000c65034`, which reads CHALLENGE_TYPE | body read (batch main-079) |
| `0x7000c65034` | `0xd4` | 1 | reads the CHALLENGETYPE type field and builds the challenge row through `f_7001541064`, logging via... | body read (batch main-079) |
| `0x7000c6510c` | 0xc | 0 | returns `x0 + 0x6d9`, its `"ol_ChallengeLeagueReview"` UI name string | body read (batch main-079) |
| `0x7000c6513c` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c41f8` slot 1 | body read (batch main-079) |
| `0x7000c6526c` | 0x4 | 0 | frees the string object: tail call to free, vtable `0x70021c4260` slot 1 | body read (batch main-079) |
| `0x7000c65270` | `0x248` | 0 | basic_string assign helper: length check on +`0x18`, then strlen/memmove through an indirect dispatch | body read (batch main-079) |
| `0x7000c656ec` | `0x134` | 0 | reads CHALLENGE_FORCED_OPTIONS and loads the forced ChallengeOptions rows for the CHALLENGETYPE t... | body read (batch main-079) |
| `0x7000c6584c` | `0x84` | 0 | reads one ChallengeOptions entry at +`0xf2a` and warns "We have a Option that's not an Enum or Int"... | body read (batch main-079) |
| `0x7000c658d0` | `0x10` | 0 | thin wrapper: tail-calls `f_7000c658e0`, the table slot that uses `"CHALLENGE_OPTION"` | body read (batch main-079) |
| `0x7000c658e0` | `0x1a8` | 1 | challenge option table row: writes the CHALLENGE_OPTION widget at +`0x3b8` with its layout values a... | body read (batch main-079) |
| `0x7000c65ae8` | `0x218` | 0 | vtable slot 8: indexes the ChallengeOptions table by the id at +`0xb30` and calls `f_70008be218` for... | body read (batch main-079) |
| `0x7000c65d00` | 0xc | 1 | returns `x0 + 0x880`, its `"ol_ChallengeInviteRequest"` UI name string | body read (batch main-079) |
| `0x7000c65d30` | 0x4 | 0 | frees the object: tail call to free, vtable `0x70021c43a0` slot 1 | body read (batch main-079) |
| `0x7000c65e60` | `0x10` | 0 | thin wrapper: tail-calls `f_7000c65e70`, the table slot that uses `"IS_RETRIEVING_DATA"` | body read (batch main-079) |
| `0x7000c65e70` | `0x280` | 1 | initialises the UI table at +`0x5a8` with constant doubles (0.125, 2.0, 2.5) and its BS_ row labels... | body read (batch main-080) |
| `0x7000c660f0` | `0x450` | 0 | queries the games table for one player's games by game_mode and page, keyed by "DHASH" / "OL_GH_F... | body read (batch main-080) |
| `0x7000c66540` | `0x480` | 0 | loads the GAME_DETAILS and box_score rows for CURRENT_GAME_DATA's mlb_game_id and player_id | body read (batch main-080) |
| `0x7000c669c0` | `0x94` | 1 | picks a report_option_list entry for a complaint_type, choosing the string at +`0x2f4` or +`0xb91` by... | body read (batch main-080) |
| `0x7000c66a54` | `0x2fc` | 0 | builds a GAME_HISTORY complaint record for the current game, resolving home_player_id and away_pl... | body read (batch main-080) |
| `0x7000c66ddc` | `0xfc` | 0 | parses GAME_LIST_DATA's `"total_pages"` with atoi, compares it with 1 and returns status 2 | body read (batch main-080) |
| `0x7000c66ee8` | `0x3bc` | 0 | fills the current-game summary from home_mlb_team_id and the away_runs/home_runs counters, storin... | body read (batch main-080) |
| `0x7000c672a4` | `0xe0` | 0 | looks up CURRENT_GAME_DATA's game_uuid and returns the matching record, or 0 when the query comes... | body read (batch main-080) |
| `0x7000c67384` | `0x1c4` | 0 | converts the "childName" argument with atoi into the +`0xc0` index and resolves the prompt/link at... | body read (batch main-080) |
| `0x7000c67694` | `0x148` | 0 | copies CURRENT_GAME_DATA's opponent_platform_id string into a freshly allocated buffer | body read (batch main-080) |
| `0x7000c677dc` | `0x294` | 1 | assembles a home/away player key with strcpy for the current game's home_player_id, away_player_i... | body read (batch main-080) |
| `0x7000c67a70` | `0x3ac` | 0 | parses the childName/body/description/arena fields and fills the dialog object whose sub-object s... | body read (batch main-080) |
| `0x7000c67e1c` | `0x298` | 1 | draw method for the ol_GameHistory list: formats colour codes with snprintf(`"^c%d^"`) and emits ea... | body read (batch main-080) |
| `0x7000c688f0` | `0x820` | 1 | formats a GameLogTextBox line with snprintf using `"^c%d^%s"` / `"^c%d^%d"` and appends it to the tex... | body read (batch main-080) |
| `0x7000c69110` | `0x5e0` | 1 | formats a decimal GameLogTextBox line with `"^c%d^%.1f"` and appends it to the log text | body read (batch main-080) |
| `0x7000c696f0` | `0x200` | 2 | formats a length-limited string field with `"^c%d^%.*s"` and compares labels case-insensitively bef... | body read (batch main-080) |
| `0x7000c698f0` | `0x140` | 1 | fills one batter stat row: clears +0x8/+`0x20`/+`0x30` of `x21` and reads the `"p_inx"`/`"player_name"` fields | body read (batch main-080) |
| `0x7000c69a30` | `0x134` | 1 | builds the `"batting_totals"` row, zeroing +0x0/+`0x18`/+`0x30`/+`0x38` of the output slots before the fi... | body read (batch main-080) |
| `0x7000c69ca4` | `0x124` | 1 | builds the `"pitching_totals"` row, clearing +0x8/+`0x20`/+`0x28` before the p_inx/player_name lookups | body read (batch main-080) |
| `0x7000c69dc8` | `0x58` | 1 | builds the two-line "highlight"/"players" table entry at `x0`, reading `x1 + 0x806` and tail-calling... | body read (batch main-080) |
| `0x7000c69e20` | `0x8bc` | 1 | fills a team's batting and pitching stat tables from team_name/team_id, batting_stats and pitchin... | body read (batch main-080) |
| `0x7000c6a6dc` | 0xc | 1 | virtual name getter: returns the pointer at +`0xde9`, which holds `"ol_GameHistory"` | body read (batch main-080) |
| `0x7000c6a7d0` | 0x4 | 0 | deleter stub: tail-calls free on `x0`, 5 lines and a 4-byte span | body read (batch main-080) |
| `0x7000c6ac50` | 0x4 | 0 | deleter stub for vtable `0x70021c4650`: tail-calls free | body read (batch main-080) |
| `0x7000c6ad80` | 0x4 | 0 | deleter stub for vtable `0x70021c46b8`: tail-calls free | body read (batch main-080) |
| `0x7000c6ae78` | 0x4 | 0 | deleter stub for vtable `0x70021c46f8`: tail-calls free | body read (batch main-080) |
| `0x7000c6b598` | `0x18` | 2 | vector bounds-error path: advances `x0` by `0x4c0` and calls the length_error thrower `f_700000e650` | body read (batch main-080) |
| `0x7000c6b718` | `0x14` | 2 | second vector bounds-error site: +`0x4c0`, `f_700000e650`, then tail-calls `f_7000c6b72c` | body read (batch main-080) |
| `0x7000c6b72c` | `0x14` | 3 | third vector bounds-error site with 3 callers: +`0x4c0`, `f_700000e650`, tail `f_7000c6b740` | body read (batch main-080) |
| `0x7000c6b878` | `0x18` | 2 | fourth vector bounds-error site, reached from `f_7000c6b740`: +`0x4c0` then `f_700000e650` | body read (batch main-080) |
| `0x7000c6bdd0` | `0x17c` | 1 | copies ChallengeOptions rows into the list | body read (batch 100) |
| `0x7000c6bf4c` | `0x178` | 1 | looks up CHALLENGETYPE.type in the ChallengeOptions table and returns 1 when the row exists, logg... | body read (batch main-080) |
| `0x7000c6c168` | `0xf4` | 0 | focus change onto an OptionsTable row taken from the 16-bit value at `sp`-0x4, logging "Challenge_F... | body read (batch main-080) |
| `0x7000c6c25c` | `0xa8` | 0 | when the +`0xa6` flag is set, moves focus to OptionsTable/ButtonTable and logs `"Challenge_Failed"` o... | body read (batch main-080) |
| `0x7000c6c328` | `0x19c` | 0 | accepts the Challenge_Failed dialog by calling the virtual method at [`x8 + 0x18`] and branching on... | body read (batch main-080) |
| `0x7000c6ca10` | `0x558` | 0 | handles the "ddTournaments" challenge: memcmp of the 0xd-byte key at `x1 + 0x729`, then the tournam... | body read (batch main-080) |
| `0x7000c6cf80` | `0x8c` | 0 | reads the StadiumSelect widget and stores its resulting flag into `ST8[x19 + 0xac]` | body read (batch main-080) |
| `0x7000c6d00c` | `0x1a4` | 0 | rebuilds the `"TABLE::VoiceChat"` table: seeds `f_7000c9e1a0` with `0x1f` and fills the rows | body read (batch main-080) |
| `0x7000c6d1b0` | `0x10` | 0 | forwarder into the CHALLENGE_OPTION_COUNT vtable method `f_7000c6d1c0` | body read (batch main-080) |
| `0x7000c6d1c0` | `0x47c` | 1 | initialises the challenge-option panel at +`0x9b8` with layout constants and registers the CHALLENG... | body read (batch main-080) |
| `0x7000c6d63c` | `0x1d8` | 0 | queries the "LIFETIME" leaderboard for one acct_id/lb_type, branching on the +`0xa0` mode field bei... | body read (batch main-080) |
| `0x7000c6d814` | `0x11c` | 0 | fills the MY_CH_LG_STATS and OPP_CH_LG_STATS rows from a team/league leaderboard query | body read (batch main-080) |
| `0x7000c6d930` | `0x848` | 0 | builds the GAME_OPTIONS list from league_settings rows (setting, display_name, default_value) | body read (batch main-080) |
| `0x7000c6e178` | `0xa4` | 0 | fills the platform_username at +`0x178` of `x19` from the player/platform_id query and returns 0 | body read (batch main-080) |
| `0x7000c6e21c` | `0xcc` | 0 | runs the Tournament Advance path (`f_7000c6fef0`) when the +`0xa5` flag is set, else tails `f_7000c700a0` | body read (batch main-080) |
| `0x7000c6e680` | `0x220` | 0 | stat-panel draw slot 6: clears the +`0xcd8` flag and walks the stat table head loaded from +`0xa98` | body read (batch main-080) |
| `0x7000c6eb48` | `0x1b4` | 0 | stat-panel slot 7: calls `f_7000c6e980` on +`0xe0` and walks the +`0xa98` rows with the column lookups | body read (batch main-080) |
| `0x7000c6ecfc` | `0x774` | 0 | the big stat-panel draw method: emits the `"icon_theshow_logo"` image plus the MY_CH_/OPP_CH_ colum... | body read (batch main-080) |
| `0x7000c6f470` | `0xc0` | 1 | fills the GAME_OPTION map from the ChallengeOptions table at +`0xf2a` and returns its entry count s... | body read (batch main-080) |
| `0x7000c6f530` | `0x114` | 1 | looks up GAME_OPTION[index].NAME, reporting "option index out of range" for a bad index | body read (batch main-080) |
| `0x7000c6f644` | `0x18c` | 1 | looks up GAME_OPTION[index].VALUE with the same bounds check and "option index out of range" report | body read (batch main-080) |
| `0x7000c6f7d0` | `0x144` | 1 | builds the `"COLUMN[%d].DISPLAY_NAME"` key for MY_CH_STAT_COLS and copies the looked-up name | body read (batch main-080) |
| `0x7000c6f914` | `0x150` | 2 | writes the `0x3002` tag at `x19` and fills the MY_CH_STAT_DATA row from COLUMN[%d].NAME / MY_CH_LG_STATS | body read (batch main-080) |
| `0x7000c6fa64` | `0xc8` | 1 | reads the `"nameplate_equipped_lg"` of UniversalProfileState into the sub-object at +`0x160` | body read (batch main-080) |
| `0x7000c6fb2c` | `0xc8` | 1 | second copy of the same nameplate lookup: UniversalProfileState +`0xce` into the object at +`0x160` | body read (batch main-080) |
| `0x7000c6fbf4` | `0x144` | 1 | opponent-team twin of `0x7000c6f7d0`: builds `"COLUMN[%d].DISPLAY_NAME"` for OPP_CH_STAT_COLS | body read (batch main-080) |
| `0x7000c6fd38` | `0x150` | 2 | opponent-team twin of `0x7000c6f914`: `0x3002` tag, then OPP_CH_STAT_DATA from OPP_CH_LG_STATS | body read (batch main-080) |
| `0x7000c6fef0` | `0x1b0` | 1 | Tournament Advance handler: branches on the +`0x2c0` mode being 6 and logs "Challenge Lobby: Tourna... | body read (batch main-080) |
| `0x7000c700a0` | `0x160` | 1 | Ready Advance handler: drives the ready toggles through `f_7000c707b4`/`f_7000c70934` and then checks... | body read (batch main-080) |
| `0x7000c702bc` | `0x314` | 1 | Game Boot Invite: builds the Diamond Dynasty co-op invite dialog through `f_700092c450`/`f_700092c5c0` | body read (batch main-080) |
| `0x7000c705d8` | `0x1dc` | 2 | toggles voice chat, logging "Enabling voice chat" or "friendInfo null, disabling voice chat" depe... | body read (batch main-080) |
| `0x7000c707b4` | `0x180` | 1 | sets the local ready toggle: logs "Challenge Lobby: %s Ready Toggle - %lu" and flips Ready_MyProf... | body read (batch main-080) |
| `0x7000c70934` | `0x130` | 1 | challenger-side ready toggle: same ready log line, flipping Ready_Challenger_ON/OFF | body read (batch main-080) |
| `0x7000c70a64` | `0xec` | 1 | both-parties-ready check: tests the lobby byte at +`0x30` and logs "Challenge Lobby: Both parties r... | body read (batch main-080) |
| `0x7000c71078` | 0xc | 0 | virtual name getter: returns the pointer at +`0x553`, which holds `"ol_ChallengeLobby"` | body read (batch main-080) |
| `0x7000c710a8` | 0x4 | 0 | deleter stub: tail-calls free, 4-byte body | body read (batch main-080) |
| `0x7000c711d8` | 0x4 | 0 | deleter stub for vtable `0x70021c4b28`: tail-calls free | body read (batch main-080) |
| `0x7000c712d0` | 0x4 | 0 | deleter stub for vtable `0x70021c4b68`: tail-calls free | body read (batch main-080) |
| `0x7000c712f0` | 0x4 | 0 | deleter stub for vtable `0x70021c4b90`: tail-calls free | body read (batch main-080) |
| `0x7000c71770` | 0x4 | 0 | deleter stub for vtable `0x70021c4c08`: tail-calls free | body read (batch main-080) |
| `0x7000c723d0` | `0x10` | 1 | forwarder into the NUM_PLAYERS_SEL_LIST vtable method `f_7000c723e0` | body read (batch main-080) |
| `0x7000c723e0` | `0x240` | 1 | builds the home-run-derby player list: HRD_PLR/NUM_DERBY_PLRS/TEAM_INX rows, ending in a tail f_7... | body read (batch main-080) |
| `0x7000c72834` | 0xc | 4 | BatterSelect base cleanup thunk: tail-calls `f_70007e10f0`, reached from four destructor paths | body read (batch main-080) |
| `0x7000c72ac4` | `0x2cc` | 0 | handles the `"HRD_PLAYERS_SCROLLER_LEFT"` event and scrolls the derby player list | body read (batch main-080) |
| `0x7000c72d90` | `0x64` | 0 | PlayerCardPrevPlayer/NextPlayer handler: accepts values 0..7 and drives the PlayerCard widget | body read (batch main-080) |
| `0x7000c72fa0` | `0x318` | 2 | walks the "Schedule" table through `LD64[x26 + 0x760]` and builds the schedule list with the f_7001... | body read (batch main-080) |
| `0x7000c735ec` | `0x494` | 0 | roster name search for the "Jeff"/"Bagwell" pair: atoi on the id plus the `f_700185bf60`/`f_700185c1`... | body read (batch main-080) |
| `0x7000c73c44` | `0x6c` | 0 | PlayerCardPrevPlayer handler: compares the event value with the index at +`0x210` and moves the pla... | body read (batch main-080) |
| `0x7000c73cf4` | `0xf8` | 0 | HitZone handler: maps the event value against the +`0x210` index and calls `f_7000480db0` | body read (batch main-080) |
| `0x7000c73dec` | `0x8c` | 0 | handles the `"HRD_PLAYER_SCROLLER"` event and applies the scroll through `f_700089de28` | body read (batch main-080) |
| `0x7000c740f0` | `0x290` | 0 | draws the hrd_BatterSelect list: calls `f_7000df0e34` and fills up to `x2` rows | body read (batch main-080) |
| `0x7000c74464` | `0x90` | 1 | resets the screen state and switches the input mode on | body read (batch 100) |
| `0x7000c744f4` | `0x34` | 1 | clears the supported pad style through `nn::hid::SetSupportedNpadStyleSet` | body read (batch 100) |
| `0x7000c74528` | `0x1c` | 0 | resets the lineup table then refreshes the Schedule screen | body read (batch 100) |
| `0x7000c74624` | `0x94` | 0 | StadiumSelect handler: reads the widget value and applies it to the lineup before `f_7000c8ae70`'s... | body read (batch main-080) |
| `0x7000c746b8` | `0x354` | 0 | draws the Lineup list, formatting each row's rating with snprintf and `"%.1f"` | body read (batch main-080) |
| `0x7000c74ad4` | 0xc | 0 | virtual name getter: returns the pointer at +`0x2c`, which holds "BatterSelect" | body read (batch main-080) |
| `0x7000c74b04` | 0xc | 0 | virtual name getter: returns the pointer at +`0xbcf`, which holds "Lineup" | body read (batch main-080) |
| `0x7000c74b34` | 0x4 | 0 | deleter stub for vtable `0x70021c5018`: tail-calls free | body read (batch main-080) |
| `0x7000c74c64` | 0x4 | 0 | deleter stub for vtable `0x70021c5080`: tail-calls free | body read (batch main-080) |
| `0x7000c74da0` | `0x460` | 0 | builds the LoadingScreenTips/TipsTab widget tree, fetching the screen set and the tips list | body read (batch main-080) |
| `0x7000c754f4` | `0x120` | 0 | picks the `"loadscreens_background"` then the DynamicLoadingScreens path, clearing the +`0x1e4` flag | body read (batch main-080) |
| `0x7000c75614` | `0xbc` | 0 | background-free twin of `0x7000c754f4`: clears +`0x1e4` and calls `f_7000c76c00` for DynamicLoadingScreens | body read (batch main-080) |
| `0x7000c75a8c` | `0xf4` | 0 | starts a movie from the CROSS Movies path with a formatted name | body read (batch 100) |
| `0x7000c75b80` | `0x10` | 0 | forwarder into the CAN_CYCLE_LOADING_SCREENS vtable method `f_7000c75b90` | body read (batch main-080) |
| `0x7000c75b90` | `0x2dc` | 1 | initialises the loading-screen widget at +`0xf64` and registers CAN_CYCLE_LOADING_SCREENS/ACTIVE_TI... | body read (batch main-080) |
| `0x7000c75e6c` | `0x2f4` | 0 | draws up to `x2` LoadingScreens rows, returning immediately when the count is zero or less | body read (batch main-080) |
| `0x7000c76350` | `0x104` | 0 | LoadingScreens slot 6: raises the +`0xdd8` flag on the screen set returned by `f_7000891edc` | body read (batch main-080) |
| `0x7000c76454` | `0x68` | 0 | LoadingScreens slot 7: sets the +`0xdd8` byte, updates the screen set, then clears it again | body read (batch main-080) |
| `0x7000c764c4` | `0x534` | 1 | launches a game from the LaunchGame handler: allocates a `0x98`-byte object and wires the StartingL... | body read (batch main-080) |
| `0x7000c76a34` | `0x1cc` | 0 | parses the game-mode string ("Normal"/"Training"/"OnlineFake") with strcasecmp and sets the mode... | body read (batch main-080) |
| `0x7000c76c00` | `0xf8` | 2 | resolves the "DynamicLoadingScreens" path, splitting it with strchr while the +`0x1d4` count is at... | body read (batch main-080) |
| `0x7000c76cf8` | 0xc | 0 | virtual name getter: returns the pointer at +`0xe42`, which holds "LoadingScreens" | body read (batch main-080) |
| `0x7000c76d28` | 0x4 | 0 | deleter stub for vtable `0x70021c5240`: tail-calls free | body read (batch main-080) |
| `0x7000c76e60` | `0x10` | 0 | forwarder into the TEAM_RECORD vtable method `f_7000c76e70` | body read (batch main-080) |
| `0x7000c76e70` | `0x188` | 1 | initialises the TEAM_RECORD/STARTER widget at +`0x70` with layout constants and a STARTER row, tail... | body read (batch main-080) |
| `0x7000c76ff8` | `0x128` | 0 | draws the PitchingMatchup list, using the "2500+" label from `f_7000cd49ac` | body read (batch main-080) |
| `0x7000c77120` | `0xa0` | 1 | constructor of GriffeyMode_PitchingMatchup: calls `f_7000cd55dc` and zeroes the +`0x1c0`/+`0x1d0` sub-o... | body read (batch main-080) |
| `0x7000c774c8` | `0x100` | 0 | formats the pitcher's record as `"%d-%d"` with snprintf for the PitchingMatchup widget | body read (batch main-080) |
| `0x7000c775ec` | 0xc | 0 | virtual name getter: returns the pointer at +`0x412`, which holds "PitchingMatchup" | body read (batch main-080) |
| `0x7000c77684` | `0x6c` | 1 | factory for the "PlayoffBracket" widget: calls `f_7000c56690` and stores `x8`+`0x340` as the vtable at `x19` | body read (batch main-081) |
| `0x7000c778f4` | 0xc | 0 | returns the class name at +`0x396`: "PlayoffBracket" | body read (batch main-081) |
| `0x7000c77924` | 0x4 | 0 | deleting-destructor slot 1 of vtable `0x70021c53a8`: tail-calls free | body read (batch main-081) |
| `0x7000c77ae8` | 0x4 | 1 | slot 0 of the HomeRunDerbyLineup vtable `0x70021c5458`: tail-calls `f_7000c72834` | body read (batch main-081) |
| `0x7000c77b10` | 0xc | 0 | returns the name string at +`0x898`: "HomeRunDerbyLineup" | body read (batch main-081) |
| `0x7000c77b40` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c54c0`: tail-calls free | body read (batch main-081) |
| `0x7000c77c70` | `0x10` | 0 | 16-byte forwarder to `f_7000c77c80`, the "DUMMY" entry binder | body read (batch main-081) |
| `0x7000c77c80` | `0x38` | 1 | binds the "DUMMY" record (string base+`0x7ec`, flag at +`0x16`) as `0x20` bytes at `x0`+`0x160`, then tail-... | body read (batch main-081) |
| `0x7000c77fb4` | 0xc | 0 | returns the name at +`0x1cf`: "COWLoading" | body read (batch main-081) |
| `0x7000c78050` | `0x10` | 0 | 16-byte forwarder to `f_7000c78060`, the `"OPP_TEAM_INX"` binder | body read (batch main-081) |
| `0x7000c78060` | `0x38` | 1 | binds `"OPP_TEAM_INX"` (base+`0xa3e`) as a `0x20`-byte record at `x0`+`0x190`, then tail-calls `f_7000df0950` | body read (batch main-081) |
| `0x7000c780c8` | 0x4 | 1 | slot 0 of the ls_CareerScoutingReport vtable `0x70021c55c0`: tail-calls `f_70007e10f0` | body read (batch main-081) |
| `0x7000c781b0` | `0x38` | 0 | slot 6: refresh with `f_70007df4cc`, then format the `"%d-%d"` pair via `f_700047af10` when `f_700047ac0`... | body read (batch main-081) |
| `0x7000c781e8` | 0xc | 0 | returns the name at +`0x8e1`: `"ls_CareerScoutingReport"` | body read (batch main-081) |
| `0x7000c78220` | `0x10` | 0 | 16-byte forwarder to `f_7000c78230`, which builds the "DESCRIPTION" table | body read (batch main-081) |
| `0x7000c78230` | `0x508` | 1 | builds the scorebug binding table at `x0`+`0x580`: layout doubles at +`0x54`/+`0x64` plus "NAME"/"DESCRIP... | body read (batch main-081) |
| `0x7000c78738` | `0xec` | 0 | matches the requested key against "first"/"second"/"third" with strcmp and returns a bit taken fr... | body read (batch main-081) |
| `0x7000c78980` | `0xad0` | 0 | MomentsLoading slot 8 table build: 683 elided ops fill the `"moment_arena_logo"` entries and call f... | body read (batch main-081) |
| `0x7000c79510` | `0x81c` | 0 | slot 6 refresh: zeroes +`0x98` then rebuilds the mode entries "ASYNCMATCH"/"CAPSULES"/"SOLOGAME"/"D... | body read (batch main-081) |
| `0x7000c79d40` | 0xc | 0 | returns the name at +`0xd7f`: "MomentsLoading" | body read (batch main-081) |
| `0x7000c79d70` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c56d0`: tail-calls free | body read (batch main-081) |
| `0x7000c79ea0` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5738`: tail-calls free | body read (batch main-081) |
| `0x7000c79ffc` | 0x4 | 0 | slot 6 of the RttsAmateurGame vtable `0x70021c57a8`: tail-calls the refresh routine `f_70007df4cc` | body read (batch main-081) |
| `0x7000c7a000` | 0x4 | 0 | slot 7 of the RttsAmateurGame vtable `0x70021c57a8`: tail-calls `f_70007df4d0` | body read (batch main-081) |
| `0x7000c7a028` | 0xc | 0 | returns the name at +`0xdae`: "RttsAmateurGame" | body read (batch main-081) |
| `0x7000c7a088` | 0x4 | 0 | slot 6 of the RttsCombineMode vtable `0x70021c5810`: tail-calls `f_70007df4cc` | body read (batch main-081) |
| `0x7000c7a08c` | 0x4 | 0 | slot 7 of the RttsCombineMode vtable `0x70021c5810`: tail-calls `f_70007df4d0` | body read (batch main-081) |
| `0x7000c7a0b4` | 0xc | 0 | returns the name at +`0x800`: "RttsCombineMode" | body read (batch main-081) |
| `0x7000c7a114` | 0x4 | 1 | slot 0 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007e10f0` | body read (batch main-081) |
| `0x7000c7a13c` | 0x4 | 0 | slot 6 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007df4cc` | body read (batch main-081) |
| `0x7000c7a140` | 0x4 | 0 | slot 7 of the Jeter_Loading vtable `0x70021c5878`: tail-calls `f_70007df4d0` | body read (batch main-081) |
| `0x7000c7a144` | 0xc | 0 | returns the name at +`0xc6b`: `"Jeter_Loading"` | body read (batch main-081) |
| `0x7000c7a180` | `0x10` | 0 | 16-byte forwarder to `f_7000c7a190`, which binds the `"HOME_TEAM_TEXTURE"` entry | body read (batch main-081) |
| `0x7000c7a190` | `0x188` | 1 | binds `"HOME_TEAM_TEXTURE"`/`"AWAY_TEAM_TEXTURE"` images at `x0`+`0x6a8` with layout constants, then tail... | body read (batch main-081) |
| `0x7000c7a35c` | 0x4 | 1 | slot 0 of the DiamondDynasty_IN vtable `0x70021c58e0`: tail-calls `f_70007e10f0` | body read (batch main-081) |
| `0x7000c7a384` | `0x1c4` | 0 | DiamondDynasty_IN slot 6: zeroes +`0x98`, stores a handle at +`0xa4` and rebuilds the "ARENA_HOME_TEA... | body read (batch main-081) |
| `0x7000c7a66c` | `0x284` | 0 | caches the arena team logos: logs "Caching home logo"/"Caching away logo" and fills "DLS_LogoHome... | body read (batch main-081) |
| `0x7000c7a8f0` | 0xc | 0 | returns the name at +`0x75b`: `"DiamondDynasty_IN"` | body read (batch main-081) |
| `0x7000c7a920` | `0x10` | 0 | 16-byte forwarder to `f_7000c7a930`, which binds the `"RTTS_PLAYER_IDX"` records | body read (batch main-081) |
| `0x7000c7a930` | `0x310` | 1 | binds the RTTS boost fields ("PLAYERS"/`"RTTS_PLAYER_IDX"`/`"PLAYER_REL_LVL"`/`"NUM_BOOSTS"`) at `x0`+0x9... | body read (batch main-081) |
| `0x7000c7ae98` | `0x68` | 1 | factory for the RttsRelationshipsBoosts widget: calls `f_70007e0f90` and stores `x8`+`0x948` as the vta... | body read (batch main-081) |
| `0x7000c7b1a0` | 0xc | 0 | returns the name at +`0xd8e`: "RttsRelationshipsBoosts" | body read (batch main-081) |
| `0x7000c7b230` | `0x10` | 0 | 16-byte forwarder to `f_7000c7b240`, which binds the `"CURR_SETTINGS_INX"` settings page | body read (batch main-081) |
| `0x7000c7b240` | `0x218` | 1 | binds the tunable-setting fields (`"STG_NAME"`/`"STG_VAL"`/`"STG_VSTR"`/`"STG_NUM"`/`"STG_DEPTH"`) into the... | body read (batch main-081) |
| `0x7000c7b484` | `0x514` | 1 | TeamSelect slot 9: clears with `f_7000df0e34` and installs the "TS_OptionsScrollerHome"/"TS_Options... | body read (batch main-081) |
| `0x7000c7bf50` | `0x590` | 3 | switch on `x1` (0..7) that rebuilds a "TeamAssociation" record: memcpy of the "profileIndex"/"origi... | body read (batch main-081) |
| `0x7000c7c660` | `0xc20` | 2 | rebuilds the "UserSettings" tree: early-outs on `f_70018250a0`, then merges the "TopLevel" settings... | body read (batch main-081) |
| `0x7000c7da50` | `0x36c` | 3 | option row refresh: when `f_700088e520` succeeds it rebuilds the sprite/animation strings from +`0xbdf` | body read (batch main-081) |
| `0x7000c7dea4` | `0x70` | 1 | matches the `"STADIUM_SELECT"` key with strcmp against the string at `x1`+`0x4d9` and clears the byte a... | body read (batch main-081) |
| `0x7000c7e004` | `0x140` | 5 | stores four arguments and dispatches CoOpLobby check `f_7000b70898` | body read (batch 101) |
| `0x7000c7e970` | `0x2e4` | 0 | builds the `"Franchise_Entry_Options"` rows: reads the franchise-mode byte at +`0x29d0` and copies la... | body read (batch main-081) |
| `0x7000c7f094` | 0x4 | 0 | slot 6 of the Options_Season vtable `0x70021c5b08`: tail-calls the option-sprite builder `f_7000c7be28` | body read (batch main-081) |
| `0x7000c7f13c` | `0x1d0` | 0 | apply-changes path for edited settings: tests `f_7000c7e590` and the `"GAMETUNING_DONT_SAVE_OPTIONS"`... | body read (batch main-081) |
| `0x7000c7f414` | `0x1dc` | 0 | save-changes path: checks the byte at +`0x890` and the "GAMETUNING_SAVE_OPTIONS"/"GAMETUNING_DONT_S... | body read (batch main-081) |
| `0x7000c7f728` | 0xc | 0 | returns the name at +`0x8d`: `"Options_Season"` | body read (batch main-081) |
| `0x7000c7f758` | 0xc | 0 | returns the name at +`0x3bf`: "MySliders" | body read (batch main-081) |
| `0x7000c7f788` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5cb0`: tail-calls free | body read (batch main-081) |
| `0x7000c7f7a8` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5cd8`: tail-calls free | body read (batch main-081) |
| `0x7000c7f8d8` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5d40`: tail-calls free | body read (batch main-081) |
| `0x7000c7fd30` | `0x88` | 0 | left card page: queries `f_70008bb4d0` on the +`0x28a8` index and drives the "PlayerCardPrevLeftPlaye... | body read (batch main-081) |
| `0x7000c7fdb8` | `0x88` | 0 | right card page: queries `f_70008bb4d0` on the +`0x28b0` index and drives the "PlayerCardPrevRightPla... | body read (batch main-081) |
| `0x7000c7ffa0` | `0x10` | 0 | 16-byte forwarder to `f_7000c7ffb0`, which binds the `"IS_TEAM_FREE_AGENT"` field table | body read (batch main-081) |
| `0x7000c7ffb0` | `0x118` | 1 | binds the free-agent fields (`"IS_VALID_CURR"`/`"TEAM_INX"`/`"CURR_PLAYER"`) at `x0`+`0x400` with a `0x100` f... | body read (batch main-081) |

</details>
<details>
<summary><code>0x7000c80000</code> – <code>0x7000cbffff</code> · 410 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000c807a8` | `0x28` | 0 | slot 6 of the PlayerMovement vtable `0x70021c5e38`: refresh then tail-call `f_7000c807d0` (the "PMLTa... | body read (batch main-081) |
| `0x7000c807d0` | `0x264` | 1 | rebuilds the "PMLTable"/"PMRTable" blocks at `x0`+`0xcb000`: memset of `0xc26f0` bytes, then memcpy of... | body read (batch main-081) |
| `0x7000c816e0` | `0x38c` | 2 | sorts a table with qsort and reports duplicates through `f_7000720980` | body read (batch 101) |
| `0x7000c81a6c` | `0x188` | 1 | reads option `0x13`, compares to 3, fills EMPTY placeholder strings | body read (batch 101) |
| `0x7000c81bf4` | `0x188` | 1 | clone of `0x7000c81a6c`: option `0x13` check then EMPTY strings | body read (batch 101) |
| `0x7000c81f08` | 0x4 | 0 | slot 0 of the PlayerMovement vtable `0x70021c5e38`: tail-calls `f_7000ccff84` | body read (batch main-081) |
| `0x7000c81f30` | 0xc | 0 | returns the name at +`0x810`: "PlayerMovement" | body read (batch main-081) |
| `0x7000c81f60` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5ea0`: tail-calls free | body read (batch main-081) |
| `0x7000c82090` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c5f08`: tail-calls free | body read (batch main-081) |
| `0x7000c82730` | `0x10` | 0 | 16-byte forwarder to `f_7000c82740`, which binds the `"SELECTED_INDEX"` team-select fields | body read (batch main-081) |
| `0x7000c82740` | `0xb8` | 1 | binds the team-select fields (`"TEAM_INDEX"`/`"PLACE_STR"`/`"SELECTED_INDEX"`/`"NUM_TEAMS"`) at `x0`+`0x4b0`,... | body read (batch main-081) |
| `0x7000c827f8` | `0x1f4` | 0 | builds the "PlayoffTeamSelectTable" rows: clears with `f_7000df0e34`, copies labels with strncpy, c... | body read (batch main-081) |
| `0x7000c82b9c` | 0xc | 0 | returns the name at +`0xb78`: `"TeamSelect_Playoffs"` | body read (batch main-081) |
| `0x7000c82bcc` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c6030`: tail-calls free | body read (batch main-081) |
| `0x7000c82e60` | `0x10` | 0 | 16-byte forwarder to `f_7000c82e70`, which binds the `"SILVER_TRAINING_PTS"` fields | body read (batch main-081) |
| `0x7000c82e70` | `0x150` | 1 | binds the training fields ("MODE"/"LEVEL"/`"GOLD_TRAINING_PTS"`/`"SILVER_TRAINING_PTS"`) at `x0`+`0x620`,... | body read (batch main-081) |
| `0x7000c8320c` | 0xc | 0 | returns the name at +`0x8ab`: "PracticeMode" | body read (batch main-081) |
| `0x7000c8323c` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c6148`: tail-calls free | body read (batch main-081) |
| `0x7000c83550` | `0x10` | 0 | 16-byte forwarder to `f_7000c83560`, which binds the `"IS_MODIFIED"` save fields | body read (batch main-081) |
| `0x7000c83560` | `0x9c` | 1 | binds the save-dialog fields (`"SAVE_TYPE"`/`"IS_MODIFIED"`/`"NUM_ENTRIES"`) at `x0`+`0x6b0`, then tail-cal... | body read (batch main-081) |
| `0x7000c83758` | 0xc | 0 | returns the name at +`0x91a`: "SaveData" | body read (batch main-081) |
| `0x7000c83788` | 0x4 | 0 | deleting destructor slot 1 of vtable `0x70021c6230`: tail-calls free | body read (batch main-081) |
| `0x7000c83cb0` | `0x2a4` | 0 | sorts the team-assignment table with qsort and formats values as `"%.2fM"`, logging duplicate-team... | body read (batch main-081) |
| `0x7000c83f54` | `0x2f0` | 0 | formats 16 bytes at +`0x13cbc` with the ,00%d pattern | body read (batch 101) |
| `0x7000c848c0` | `0x10` | 0 | 16-byte forwarder to `f_7000c848d0`, which builds the `"NO_TRADING_BLOCK_PLAYERS_TAB"` table | body read (batch main-081) |
| `0x7000c848d0` | `0x7a4` | 1 | binds the trading-block tabs (`"TRADING_BLOCK_PLAYER"`/`"SEEKING_POS_TAB"`/`"FREE_AGENT_PLAYER"`), endi... | body read (batch main-081) |
| `0x7000c85074` | `0xcbc` | 2 | PlayoffsHomeMain slot 8: clears with `f_7000df0e34` then fills the playoff series rows via `f_700079`... | body read (batch main-081) |
| `0x7000c85e10` | `0xd0` | 1 | builds a "(%d-%d, %s)" label: strncpy of `x8`-1 bytes into the buffer at `x19` and format calls throu... | body read (batch main-081) |
| `0x7000c85ee0` | `0x1a0` | 1 | formats a `"%d-%d"` series record with snprintf from values fetched via `f_70007695b8`/`f_70006ec7f0` | body read (batch main-081) |
| `0x7000c86830` | `0xd0` | 0 | handles the "ModeEntryListSave"/"ModeHomeExit" menu commands: switches on `x1`, sets the +`0xdf1` byt... | body read (batch main-082) |
| `0x7000c86a44` | `0x70` | 0 | handles the "SeasonGoToLaunchPad" command: clears the +`0xdf2` byte, then looks up the name at +`0xdc4` | body read (batch main-082) |
| `0x7000c875a8` | 0xc | 0 | returns the pointer to the "SeasonHome" name, at object+`0xfed` | body read (batch main-082) |
| `0x7000c878c0` | `0x10` | 0 | thin tail call into `f_7000c878d0`, the binder that writes the `"PREV_RECORD"` label | body read (batch main-082) |
| `0x7000c878d0` | `0x1f4` | 1 | label binder writing the `"WS_TITLES"`/"PENANTS"/`"DIV_TITLES"`/`"WILD_CARDS"`/`"100_WINS"`/`"CY_YOUNGS"` r... | body read (batch main-082) |
| `0x7000c87ac4` | `0x2c4` | 0 | Achievements screen layout: `f_7000df0e34` allocates the row list, then `f_700185a744`/`f_7001860228` p... | body read (batch main-082) |
| `0x7000c87dd0` | `0x124` | 0 | Achievements slot 6: rebuilds the view from the "HallOfFameView Pool" and lays out rows with f_70... | body read (batch main-082) |
| `0x7000c87f1c` | 0xc | 0 | returns the pointer to the "Achievements" name, at object+`0xaa8` | body read (batch main-082) |
| `0x7000c8807c` | `0x60` | 0 | parses id with atoi and passes it to the album-art loader | body read (batch 101) |
| `0x7000c881f0` | `0x10` | 0 | thin tail call into `f_7000c88200`, the binder for the `"IS_CURR_PLAYING"` label | body read (batch main-082) |
| `0x7000c88200` | `0x100` | 1 | label binder for "SONG"/`"IS_PLAYED"`/`"IS_NOT_PLAYED"`/`"CURR_ALBUM_ART"`/`"ALBUM_ART"`/`"NUM_SONGS"`: fil... | body read (batch main-082) |
| `0x7000c88300` | `0x304` | 0 | Jukebox slot 8 screen layout: `f_7000df0e34` allocates the list, rows filled through `f_70003d4960`/f... | body read (batch main-082) |
| `0x7000c887cc` | `0x60` | 1 | creates the "PlayListIcon" sprite: `f_70007e0f90` resolves the pool, `f_700058e2c0` builds the icon,... | body read (batch main-082) |
| `0x7000c8882c` | 0x4 | 1 | Jukebox vtable slot 0 base destructor: tail-calls `f_70007e10f0` | body read (batch main-082) |
| `0x7000c88ac0` | `0x374` | 1 | loads the album-art textures named `"AlbumArtTex%d"` and allocates their records (operator new[], t... | body read (batch main-082) |
| `0x7000c88e34` | 0xc | 0 | returns the pointer to the "Jukebox" name, at object+`0x95b` | body read (batch main-082) |
| `0x7000c89090` | `0x330` | 1 | stadium-list builder that enables only MLB stadiums; its dialog text is "Only MLB stadiums are se... | body read (batch main-082) |
| `0x7000c893c0` | `0x340` | 1 | near-duplicate of `f_7000c89090`: second MLB-only stadium filter, 191 ops in the elided middle, 3 t... | body read (batch main-082) |
| `0x7000c8a170` | `0x974` | 0 | matches stadium names with strcasecmp and fills the +`0x29e8` list | body read (batch 101) |
| `0x7000c8ae70` | `0x1fc` | 2 | lineup consistency checker for StadiumSelect: compares m_Leagues/m_Teams/m_LineupPlayers rows whe... | body read (batch main-082) |
| `0x7000c8b260` | `0x7d8` | 3 | opponent-lineup checker: formats "OPPONENT TEAM: NUM STARTERS[%d] NUM CLOSERS[%d] NUM RELIEVERS[%... | body read (batch main-082) |
| `0x7000c8bae0` | `0xc4` | 0 | if option `0x13` is 6, checks the DiamondDynasty screen and calls `f_70008c9ec8` | body read (batch 101) |
| `0x7000c8c290` | `0x270` | 0 | guarded static init: `f_70008c9788` then `__cxa_guard_release` | body read (batch 101) |
| `0x7000c8c760` | `0xcc` | 0 | parses an id with atoi and opens the CoOp lobby flow | body read (batch 101) |
| `0x7000c8ca0c` | `0x98` | 0 | guarded static init: `f_70005485d0` under `__cxa_guard_acquire` and release | body read (batch 101) |
| `0x7000c8cb50` | `0x120` | 0 | saves the chosen stadium record: reads +`0x1a0`, looks up the `"player_id"` key (`f_7000a148e8`) and ha... | body read (batch main-082) |
| `0x7000c8cc70` | `0x3c0` | 0 | creates or looks up the `"player_creation"` STADIUM record through four virtual calls, testing the... | body read (batch main-082) |
| `0x7000c8d030` | `0x10` | 0 | thin tail call into `f_7000c8d040`, the binder for the `"DLC_ICON_INDEX"` label | body read (batch main-082) |
| `0x7000c8d040` | `0x1d0` | 1 | binder for `"DLC_ICON_INDEX"`: sets the +0x4/+`0x54`/+`0x64` anchor fields (`0x3e190000` float) on `x0`+0x1... | body read (batch main-082) |
| `0x7000c8d210` | `0x90` | 3 | resets the StadiumSelect list head and re-adds entries through `f_700088e520` / `f_70008a1448` | body read (batch main-082) |
| `0x7000c8d2d8` | 0x4 | 1 | StadiumSelect vtable slot 0 base destructor: tail-calls `f_7000c7be24` | body read (batch main-082) |
| `0x7000c8d300` | `0xa4` | 0 | StadiumSelect slot 6 setup: builds an "OptionAnimatedSprite" via `f_7000c7be28`, then resolves game... | body read (batch main-082) |
| `0x7000c8d690` | `0x17c` | 5 | when option `0x13` is 6, checks the DiamondDynasty screen via `f_70009062fc` | body read (batch 101) |
| `0x7000c8dc34` | `0x88` | 1 | StadiumSelectList value setter: when `x1` matches the index at +`0x630` it applies the selection via... | body read (batch main-082) |
| `0x7000c8dcbc` | `0x188` | 2 | fills the StadiumSelectList: for modes 0 to 7 it calls the MLB-only filters `f_7000c89090` and f_70... | body read (batch main-082) |
| `0x7000c8de4c` | 0xc | 0 | returns the pointer to the "StadiumSelect" name, at object+`0x3cc` | body read (batch main-082) |
| `0x7000c8de7c` | 0x4 | 0 | SaveDataPoolClient deleting destructor: tail-calls free | body read (batch main-082) |
| `0x7000c8de8c` | 0xc | 0 | returns the pointer to the "SaveDataPoolClient" name, at object+`0x487` | body read (batch main-082) |
| `0x7000c8dfcc` | `0x248` | 0 | `std::__1::basic_string`-style slot 2: range-checks +`0x18`, then copies the string with strlen/memmo... | body read (batch main-082) |
| `0x7000c8e214` | `0x160` | 1 | string slot 3: same strlen/memmove copy as slot 2 but sourced from `f_70008dc780`'s result; ends by... | body read (batch main-082) |
| `0x7000c8e450` | `0x10` | 0 | thin tail call into `f_7000c8e460`, the binder for the `"TEAM_RECORD"` label | body read (batch main-082) |
| `0x7000c8e460` | `0x1b8` | 1 | binder for `"BAT_AVG"`/`"TEAM_RECORD"`/`"AWAY_CLR"`/`"HOME_CLR"`: fills the +`0x2f0` label record and tail-... | body read (batch main-082) |
| `0x7000c8e618` | `0x31c` | 0 | StartingLineup slot 8: builds the row list with `f_7000df0e34` and colours each name through the "^... | body read (batch main-082) |
| `0x7000c8e9bc` | 0x4 | 1 | StartingLineup vtable slot 0 base destructor: tail-calls `f_7000cbf328` | body read (batch main-082) |
| `0x7000c8e9f0` | `0x5c8` | 0 | StartingLineup slot 6 builder: sizes `0x13` entries through `f_7000cd93b0` and fills the lineup rows,... | body read (batch main-082) |
| `0x7000c8efb8` | 0xc | 0 | returns the pointer to the "StartingLineup" name, at object+`0xed8` | body read (batch main-082) |
| `0x7000c8f070` | 0x4 | 1 | StateFrontend vtable slot 0 base destructor: tail-calls `f_7000ab2648` | body read (batch main-082) |
| `0x7000c8f098` | 0xc | 0 | returns the pointer to the "StateFrontend" name, at object+`0x34a` | body read (batch main-082) |
| `0x7000c8f1fc` | `0x248` | 0 | `std::__1::basic_string`-style slot 2: range-checks +`0x18` then copies via strlen/memmove (`f_7001541`... | body read (batch main-082) |
| `0x7000c8f444` | `0x160` | 1 | string slot 3 of vtable `0x70021c72c0`: same bounds check plus strlen/memmove copy, sourced from f_... | body read (batch main-082) |
| `0x7000c8f678` | `0xa4` | 0 | reads the `"storyline_groups"` table (`"storyline_group"` key) out of DATA_SL and applies it via f_70... | body read (batch main-082) |
| `0x7000c8f71c` | `0xe0` | 0 | copies the `"storyline_group"` entry from DATA_SL_CURRENT into DATA_SL and posts it through f_70007... | body read (batch main-082) |
| `0x7000c8f874` | `0x4c` | 0 | reads the `"intro_watched"` int from DATA_SL_CURRENT through `f_70007dbf20` and returns it | body read (batch main-082) |
| `0x7000c8f8f4` | 0x4 | 1 | Storylines_Select vtable slot 0 base destructor: tail-calls `f_70007e10f0` | body read (batch main-082) |
| `0x7000c8f9ac` | 0xc | 0 | returns the pointer to the `"Storylines_Select"` name, at object+`0xba6` | body read (batch main-082) |
| `0x7000c8f9e0` | `0x248` | 0 | `std::__1::basic_string`-style slot 2: range-checks +`0x18` then copies via strlen/memmove (`f_7001541`... | body read (batch main-082) |
| `0x7000c8fc28` | `0x160` | 1 | string slot 3 of vtable `0x70021c7400`: bounds check plus strlen/memmove copy sourced from `f_70008d`... | body read (batch main-082) |
| `0x7000c8ff90` | `0x10` | 0 | thin tail call into `f_7000c8ffa0`, the binder for the `"LOADING_TEXTURE"` label | body read (batch main-082) |
| `0x7000c8ffa0` | `0x1f8` | 1 | binder for `"LOADING_TEXTURE"`/`"NAME_TEXTURE"`: fills the +`0x440` label record and tail-calls f_7000d... | body read (batch main-082) |
| `0x7000c9042c` | 0x4 | 1 | Storylines_Loading slot 7: tail-calls `f_70007df4d0` (the shared state update) | body read (batch main-082) |
| `0x7000c904b8` | 0xc | 0 | returns the pointer to the `"Storylines_Loading"` name, at object+`0xcb5` | body read (batch main-082) |
| `0x7000c90750` | `0x10` | 0 | thin tail call into `f_7000c90760`, the binder for the `"NARRATIVE_DURATION_MINUTES"` label | body read (batch main-082) |
| `0x7000c90760` | `0x330` | 1 | narrative HUD binder: fills the +`0x710` record for "SELECTED_STORYLINE"/"STORYLINE_STATUS"/"NARRAT... | body read (batch main-082) |
| `0x7000c90a90` | `0x3f4` | 0 | reads the "storylines" array, keys on `"storyline_group_id"` and copies the `"DATA_S"` cards out to D... | body read (batch main-082) |
| `0x7000c90e84` | `0x78` | 0 | loads the "SinglesMissionGroups" field of the `"raid_groups"` table (via `f_7000a14188`) and applies... | body read (batch main-082) |
| `0x7000c90efc` | `0x68` | 0 | reads the `"group_ids"` array into a container and adds the locked groups through `f_7000c942c4` (its... | body read (batch main-082) |
| `0x7000c90f64` | `0xe8` | 0 | builds the group list from `"group_ids"`, filters on `"is_nlb"` and stores it through `f_7000a6fc70`/f_... | body read (batch main-082) |
| `0x7000c9104c` | `0xa4` | 0 | reads the `"set_ids"` array, then adds each reward row through `f_7000c94480` (display) and `f_7000c94`... | body read (batch main-082) |
| `0x7000c910f0` | `0x820` | 0 | reads `"moment_ids"` for the SinglesMissionSet/SinglesMission tables and copies "GroupId"/"SetsId"/... | body read (batch main-082) |
| `0x7000c91910` | `0x3a0` | 0 | loads a saved "Situation" (balls/inning/inningIsTop/data) through `f_7000a65a70` and rebuilds it wi... | body read (batch main-082) |
| `0x7000c91cb0` | `0x578` | 0 | reads `"mission_ids"` and formats the "SinglesMissionProgress" summary with snprintf into the DATA_... | body read (batch main-082) |
| `0x7000c92228` | `0x118` | 0 | resolves the `"episode_id"` int (+0x8 of the record) and writes the episode reference through f_700... | body read (batch main-082) |
| `0x7000c92358` | `0x50` | 0 | reads the `"intro_watched"` flag of DATA_S and converts it to a bool through `f_7000a640d0` | body read (batch main-082) |
| `0x7000c92414` | `0x9c` | 0 | compares the `"completed_episodes"` and `"total_episodes"` values of DATA_SL and stores the result in... | body read (batch main-082) |
| `0x7000c924b0` | `0x10c` | 0 | compares the current "episode" number against `"episode_status"` and returns 1 when they differ | body read (batch main-082) |
| `0x7000c925bc` | `0xd8` | 0 | checks the "episode" entry of DATA_SL through `f_70008bb110`/`f_70007dbf20` and returns a flag comput... | body read (batch main-082) |
| `0x7000c926b0` | `0x100` | 0 | copies the `"accolade_card"` value into DATA_S_ACCOLADE_CARD through `f_70007dbf20`/`f_70007dc2bc` | body read (batch main-082) |
| `0x7000c927b0` | `0x160` | 0 | builds the storyline list from DATA_S/DATA_SL, calling `f_7000c94950` ("storyline") and `f_7000c9305`... | body read (batch main-082) |
| `0x7000c929b4` | `0x58` | 0 | reads the `"received_storyline_reward"` bool from DATA_SL and returns it | body read (batch main-082) |
| `0x7000c92a0c` | `0x58` | 0 | reads the `"outro_watched"` bool from DATA_SL and returns it | body read (batch main-082) |
| `0x7000c92a64` | `0x58` | 0 | reads the `"storyline_complete"` int from DATA_SL and returns it | body read (batch main-082) |
| `0x7000c92b20` | `0x1f8` | 0 | loads the "storyline" record named by `"storyline_complete"`, stores its id at +`0xa4` and applies it... | body read (batch main-082) |
| `0x7000c92d18` | `0x258` | 0 | grades the `"episode_number"`/"response" pair against SINGLES_MOMENT_CRITERIA and stores the result... | body read (batch main-082) |
| `0x7000c93020` | `0x3c` | 0 | calls `f_7000c951d0` with the +`0x698` list then `f_7000a6f910` | body read (batch 101) |
| `0x7000c9305c` | `0x118` | 2 | builds the "Games_List" rows: evaluates SINGLES_MOMENT_CRITERIA and adds each row with its "large... | body read (batch main-082) |
| `0x7000c93174` | `0x60` | 0 | looks up the `"Games_List"` container by name and returns its +`0xfd0` entry through `f_70008bb200` | body read (batch main-082) |
| `0x7000c934f8` | `0x50` | 0 | Storylines_Main slot 6 reset: zeroes +`0xa4`/+`0x9d`, rebuilds the +`0xfd0` list via `f_7000a68310` and s... | body read (batch main-082) |
| `0x7000c93580` | `0xd44` | 0 | Storylines_Main slot 8: builds the storyline screen text, using `std::__1::to_string` plus the "com... | body read (batch main-082) |
| `0x7000c942c4` | `0x1bc` | 2 | allocates a `0x70`-byte group row and fills its "name"/"description"/"texture_large"/"texture_small... | body read (batch main-082) |
| `0x7000c94480` | `0x100` | 3 | adds one reward row, named via `"REWARD%d"`, reading its "type"/"display"; skips when the +`0x138` li... | body read (batch main-082) |
| `0x7000c94580` | `0x3d0` | 1 | builds the reward bar: reads each "reward" with "type"/"display"/`"use_bar"` and appends rows to th... | body read (batch main-082) |
| `0x7000c94950` | `0x2f0` | 2 | copies the "storyline"/"episode" entry of DATA_S into the object with `f_70000e39f4` and writes the... | body read (batch main-082) |
| `0x7000c94c40` | `0x590` | 2 | builds the storyline movie path and fills the DATA_SL episode/video record, including the package... | body read (batch main-083) |
| `0x7000c951d0` | `0x2d0` | 1 | reads a moment's "response" object: completed/timed/time_text plus the throw_hand and bat_hand st... | body read (batch main-083) |
| `0x7000c954a0` | `0x2a0` | 1 | allocates a `0x70`-byte moment record, fills it from the response's large_texture and adds it to SI... | body read (batch main-083) |
| `0x7000c95740` | `0xd8` | 1 | looks up the DATA_ITEM_PLAYER record through the +`0x698` global and copies its throw_hand/bat_hand... | body read (batch main-083) |
| `0x7000c95818` | 0xc | 0 | name getter for vtable `0x70021c7978` slot 4: returns the `"Storylines_Main"` literal at +`0x79e` | body read (batch main-083) |
| `0x7000c95fd0` | `0x10` | 0 | one-line wrapper tail-calling `f_7000c95fe0`, the routine that fills the CRITERIA_STATUS criteria b... | body read (batch main-083) |
| `0x7000c95fe0` | `0x2b4` | 1 | initialises the result/reward panel at +`0x940`: REWARDS, RESULT_TAB, ALLOW_SKIP rows plus its floa... | body read (batch main-083) |
| `0x7000c96294` | `0x428` | 0 | resolves a storyline progress record (DATA_PG_STORYLINE, next/current episode) from storyline_id... | body read (batch main-083) |
| `0x7000c966bc` | `0xa4` | 0 | looks a storyline up by storyline_id in the storyline table (DATA_C) and returns 0 after the lookup | body read (batch main-083) |
| `0x7000c96760` | `0x8c0` | 0 | builds the initial unlock criteria: walks SinglesMissionSet/SinglesMission (GroupId, SetsId, Star... | body read (batch main-083) |
| `0x7000c97020` | `0x394` | 0 | parses the Situation packet (version, inning, inningIsTop, balls, runnerOnSecond) and returns 0 | body read (batch main-083) |
| `0x7000c973e0` | `0x1f0` | 0 | reads mission_id of the current episode's Mission entry in DATA_SL_PROG | body read (batch main-083) |
| `0x7000c975f8` | `0x58` | 0 | reads the DATA_C flag `"storyline_group_complete"` through `f_7000a640d0` and returns it as a bool | body read (batch main-083) |
| `0x7000c97700` | `0xb8` | 1 | Games_List moment flow: runs both list lookups, then the reward rows (`f_7000c985e0`) and the crite... | body read (batch main-083) |
| `0x7000c977b8` | `0x60` | 0 | checks whether the Games_List entry exists (`f_700088e520` then `f_700089de28`) and returns 0 either way | body read (batch main-083) |
| `0x7000c97818` | `0xdc` | 0 | reads episode_number from DATA_PG_NEXT_EPISODE and stores it as a byte at +`0x9c` | body read (batch main-083) |
| `0x7000c97d54` | `0x324` | 0 | post-game episode panel: reads the DATA_PG_CURRENT_EPISODE id at +`0xc58` and shows its stubs_textu... | body read (batch main-083) |
| `0x7000c980ec` | `0x174` | 0 | matches the screen name Storylines_PostGame with strcasecmp and pushes it through `f_7000aa617c` | body read (batch main-083) |
| `0x7000c98260` | `0x380` | 2 | parses a moment response: success, winning_totals, large_texture, and warns the MblPxpReRoll tele... | body read (batch main-083) |
| `0x7000c985e0` | `0x1e0` | 2 | builds one reward row: reads item_type/type/display, formats REWARD%d and sets use_bar | body read (batch main-083) |
| `0x7000c987c0` | `0x22c` | 1 | stashes the selected moment's goals, criteria and status into the PG_SINGLES_MOMENT_CRITERIA record | body read (batch main-083) |
| `0x7000c989ec` | 0xc | 1 | name getter for vtable `0x70021c7cc8` slot 4: returns the Storylines_PostGame literal at +`0x4fd` | body read (batch main-083) |
| `0x7000c99100` | `0x10` | 0 | wrapper tail-calling `f_7000c99110`, the routine that fills the VIDEO row | body read (batch main-083) |
| `0x7000c99110` | `0xe0` | 1 | fills the VIDEO row: sets the +`0x16` flag to 1, stores the name string and the fields at +`0xa30` | body read (batch main-083) |
| `0x7000c991f0` | `0x52c` | 0 | resolves a video record (DATA_V/DATA_E) from storyline_group_id, storyline_id, episode_id and vid... | body read (batch main-083) |
| `0x7000c9971c` | `0x70` | 1 | reads intro_mission_id from the DATA_V record, falling back to mission_id, and returns 0 | body read (batch main-083) |
| `0x7000c9978c` | `0x2c4` | 0 | loads the loading_texture and name_texture for a storyline_id from the DATA_L record | body read (batch main-083) |
| `0x7000c99a98` | `0x20` | 0 | sets mode 2 at +`0xa8` then calls the MovieSprite updater | body read (batch 101) |
| `0x7000c99ab8` | `0x20` | 0 | sets mode 1 at +`0xa8` then calls the MovieSprite updater | body read (batch 101) |
| `0x7000c99ad8` | `0x3c` | 0 | calls the MovieSprite updater when mode +`0xa8` is zero | body read (batch 101) |
| `0x7000c99b88` | `0x4c` | 0 | reads the int storyline_complete from the DATA_V record and returns it | body read (batch main-083) |
| `0x7000c99bd4` | `0x34` | 0 | if flag +`0x9a` is set, calls the MovieSprite updater and returns it | body read (batch 101) |
| `0x7000c99e9c` | `0x318` | 0 | picks and pushes the storyline video: intro_video or current_episode_video from DATA_V under the... | body read (batch main-083) |
| `0x7000c9a1b4` | `0x154` | 4 | creates the MovieSprite for the storyline video and places it through `f_7000df2bb0` | body read (batch main-083) |
| `0x7000c9a308` | 0xc | 0 | name getter for vtable `0x70021c8010` slot 4: returns the Storylines_Video literal at +`0x511` | body read (batch main-083) |
| `0x7000c9aa20` | `0x10` | 0 | wrapper tail-calling `f_7000c9aa30`, the routine that writes the 1P_TEAM_INX row | body read (batch main-083) |
| `0x7000c9aa30` | `0x2bc` | 1 | fills the team-index row: writes the 1P/2P TEAM/AAA/AA INDEX strings and zeroes +`0x148`, +`0x2c8`, +... | body read (batch main-083) |
| `0x7000c9acec` | `0x6e4` | 5 | rebuilds the playoff team-select scroller rows (home/away, %d-%d labels) through the `f_7000c9b3d0`... | body read (batch main-083) |
| `0x7000c9c2d4` | `0x5c` | 2 | when `f_7000aac4c4` reports advance, refreshes the TeamSelect_ToAdvance/TeamSelect_Reset labels via... | body read (batch main-083) |
| `0x7000c9c330` | `0xc0` | 1 | scans the team rows at +`0xda8`/+`0x970` and re-applies the TeamSelect advance/reset labels | body read (batch main-083) |
| `0x7000c9c530` | `0x10` | 0 | wrapper tail-calling `f_7000c9c540`, the routine that fills the IS_SELECTED_TEAM_AVAIL row | body read (batch main-083) |
| `0x7000c9c540` | `0x118` | 1 | fills the TEAM/IS_SELECTED_TEAM_AVAIL row: zeroes +`0x28` and the +`0x68` pair, sets `x0`+`0xde0`, calls... | body read (batch main-083) |
| `0x7000c9c7b4` | `0x44` | 0 | parses argument with atoi and applies it as dword +`0x38` | body read (batch 102) |
| `0x7000c9cc00` | `0x150` | 0 | builds display text with snprintf, substituting EMPTY for blank fields | body read (batch 102) |
| `0x7000c9cd50` | `0x10` | 0 | wrapper tail-calling `f_7000c9cd60`, the routine that fills the STAT_VALUE row | body read (batch main-083) |
| `0x7000c9cd60` | `0x9c` | 1 | fills the STAT_NAME/STAT_RANK/STAT_VALUE row: swaps the +`0xdb8` pointer and copies `0x60` bytes at x... | body read (batch main-083) |
| `0x7000c9cdfc` | `0x218` | 0 | TeamStats row rebuild: frees the old row with `f_7000df0e34` then rebuilds it via `f_7000cf9d68`/f_70... | body read (batch main-083) |
| `0x7000c9d07c` | 0xc | 0 | name getter for vtable `0x70021c8398` slot 4: returns the TeamStats literal at +`0x36e` | body read (batch main-083) |
| `0x7000c9d234` | `0xb4` | 0 | reads the UNIVERSAL_PROFILE_VIEW key from the global at +`0x160` and parses it into the tendency va... | body read (batch main-083) |
| `0x7000c9d2e8` | 0xc | 0 | name getter for vtable `0x70021c8468` slot 4: returns the Tendencies literal at +`0x2e1` | body read (batch main-083) |
| `0x7000c9d318` | `0x28` | 1 | registers the acquisitiontype text handler: stores `x0` at +`0xdf0` and tails `f_70004b8eb8` with the k... | body read (batch main-083) |
| `0x7000c9d3c0` | `0x28` | 1 | registers the coachgrade text handler: stores `x0` at +`0xe00` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9d434` | `0x28` | 1 | registers the coachtype text handler: stores `x0` at +`0xe10` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9d4a8` | `0x28` | 1 | registers the coachview text handler: stores `x0` at +`0xe20` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9d58c` | `0x28` | 1 | registers the contractaccepted text handler: stores `x0` at +`0xe30` and tails `f_70004b8eb8` with the... | body read (batch main-083) |
| `0x7000c9d600` | `0x28` | 1 | registers the contractcluboption text handler: stores `x0` at +`0xe40` and tails `f_70004b8eb8` with th... | body read (batch main-083) |
| `0x7000c9d674` | `0x28` | 1 | registers the contractcountered text handler: stores `x0` at +`0xe50` and tails `f_70004b8eb8` with the... | body read (batch main-083) |
| `0x7000c9d6e8` | `0x28` | 1 | registers the contractdecisionresponse text handler: stores `x0` at +`0xe60`, tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9d75c` | `0x28` | 1 | registers the contractlength text handler: stores `x0` at +`0xe70` and tails `f_70004b8eb8` with the ke... | body read (batch main-083) |
| `0x7000c9d7d0` | `0x28` | 1 | registers the contractmanagement text handler: stores `x0` at +`0xe80` and tails `f_70004b8eb8` with th... | body read (batch main-083) |
| `0x7000c9d8b4` | `0x28` | 1 | registers the contractnegotiationsover text handler: stores `x0` at +`0xe90`, tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9d928` | `0x28` | 1 | registers the contractnonegotiation text handler: stores `x0` at +`0xea0`, tails `f_70004b8eb8` with ke... | body read (batch main-083) |
| `0x7000c9d99c` | `0x28` | 1 | registers the contractplayeroption text handler: stores `x0` at +`0xeb0`, tails `f_70004b8eb8` with key... | body read (batch main-083) |
| `0x7000c9da10` | `0x28` | 1 | registers the contractstatus text handler: stores `x0` at +`0xec0` and tails `f_70004b8eb8` with the ke... | body read (batch main-083) |
| `0x7000c9daec` | `0x28` | 1 | registers the customgameentryexamples text handler: stores `x0` at +`0xed0`, tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9db60` | `0x28` | 1 | registers the draftview text handler: stores `x0` at +`0xee0` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9dc44` | `0x28` | 1 | registers the gametimedec text handler: stores `x0` at +`0xef0` and tails `f_70004b8eb8` with the key a... | body read (batch main-083) |
| `0x7000c9dd28` | `0x28` | 1 | registers the gmgoal text handler: stores `x0` at +`0xf00` and tails `f_70004b8eb8` with the key at +`0x2e3` | body read (batch main-083) |
| `0x7000c9dd9c` | `0x28` | 1 | registers the gmsubgoal text handler: stores `x0` at +`0xf10` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9de10` | `0x28` | 1 | registers the inbox text handler: stores `x0` at +`0xf20` and tails `f_70004b8eb8` with the key at +`0x2ec` | body read (batch main-083) |
| `0x7000c9df28` | `0x28` | 1 | registers the minigames text handler: stores `x0` at +`0xf30` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9df9c` | `0x28` | 1 | registers the misc text handler: stores `x0` at +`0xf40` and tails `f_70004b8eb8` with the key at +`0xada` | body read (batch main-083) |
| `0x7000c9e0b4` | `0x28` | 1 | registers the musictypes text handler: stores `x0` at +`0xf50` and tails `f_70004b8eb8` with the key at... | body read (batch main-083) |
| `0x7000c9e0f8` | `0x28` | 1 | registers the onlinefe text handler: stores `x0` at +`0xf60` and tails `f_70004b8eb8` with the key at +... | body read (batch main-083) |
| `0x7000c9e214` | `0x28` | 1 | registers the pendingtransactionsview text handler: stores `x0` at +`0xf70`, tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9e288` | `0x28` | 1 | registers the playereditorcolors text handler: stores `x0` at +`0xf80`, tails `f_70004b8eb8` with key +... | body read (batch main-083) |
| `0x7000c9e2fc` | `0x28` | 1 | registers the playersearch text handler: stores `x0` at +`0xf90` and tails `f_70004b8eb8` with the key... | body read (batch main-083) |
| `0x7000c9e414` | `0x28` | 1 | registers the rosteractions text handler: stores `x0` at +`0xfa0` and tails `f_70004b8eb8` with the key... | body read (batch main-083) |
| `0x7000c9e4f8` | `0x28` | 1 | registers the rttstooldescriptions text handler: stores `x0` at +`0xfb0`, tails `f_70004b8eb8` with key... | body read (batch main-083) |
| `0x7000c9e540` | `0x10` | 0 | wrapper tail-calling `f_7000c9e550`, the routine that writes the SOLO_Baserunning row | body read (batch main-083) |
| `0x7000c9e550` | `0xe0` | 1 | fills the solo-skills row: writes the SOLO_Contact/Power/Fielding/Throwing/Baserunning labels at... | body read (batch main-083) |
| `0x7000c9e630` | `0xfc` | 1 | TeamSelect handler: `f_7000df0e34` prologue, branches on arg 1 | body read (batch 102) |
| `0x7000c9e72c` | `0x28` | 1 | registers the scheduleview text handler: stores `x0` at +`0xfc0` and tails `f_70004b8eb8` with the key... | body read (batch main-083) |
| `0x7000c9e810` | `0x28` | 1 | registers the schedulewarningbox text handler: stores `x0` at +`0xfd0`, tails `f_70004b8eb8` with key +... | body read (batch main-083) |
| `0x7000c9e8f4` | `0x28` | 1 | registers the scoutdiscoveryposition text handler: stores `x0` at +`0xfe0`, tails `f_70004b8eb8` with k... | body read (batch main-083) |
| `0x7000c9e96c` | `0x28` | 1 | registers the scoutregion text handler: stores `x0` at +`0xff0` and tails `f_70004b8eb8` with the key a... | body read (batch main-083) |
| `0x7000c9e9e0` | `0x28` | 1 | registers the teamneeds text handler: stores `x0` at +0x0 of the table and tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9ea6c` | `0x28` | 1 | registers the todaysgames text handler: stores `x0` at +`0x10` of the table and tails `f_70004b8eb8` wi... | body read (batch main-083) |
| `0x7000c9eae0` | `0x28` | 1 | registers the tradedecision text handler: stores `x0` at +`0x20` of the table and tails `f_70004b8eb8`... | body read (batch main-083) |
| `0x7000c9eb54` | `0x28` | 1 | registers the tradeinterestreason text handler: stores `x0` at +`0x30` of the table, tails `f_70004b8e`... | body read (batch main-083) |
| `0x7000c9eb98` | `0x28` | 1 | registers the traderumors text handler: stores `x0` at +`0x40` of the table and tails `f_70004b8eb8` wi... | body read (batch main-083) |
| `0x7000c9ec40` | `0x28` | 1 | registers the tradeview text handler: stores `x0` at +`0x50` of the table and tails `f_70004b8eb8` with... | body read (batch main-083) |
| `0x7000c9ef54` | `0x390` | 0 | reads originalOrg/profileIndex into a TeamAssociation record, formatting the numbers with libc++... | body read (batch main-083) |
| `0x7000c9f4c8` | `0x94` | 0 | TitleLoadingScreen setup: initialises SaveUtil and BootFlowConfig, then writes one byte through f... | body read (batch main-083) |
| `0x7000c9f55c` | `0x34` | 0 | TitleLoadingScreen teardown: resets the online keyboard state and difficulty index, then clears t... | body read (batch main-083) |
| `0x7000c9f590` | 0xc | 0 | name getter for vtable `0x70021c85d8` slot 4: returns the TitleLoadingScreen literal at +`0x66f` | body read (batch main-083) |
| `0x7000c9f700` | `0x5c` | 0 | decides the PlayerCard prev/next button state from the bytes at +`0x3b8` and +`0x3bc` against `0x14`/0x... | body read (batch main-083) |
| `0x7000c9f770` | `0xcc` | 0 | parses argument with atoi and applies it via `f_700077b3c0` | body read (batch 102) |
| `0x7000c9f8dc` | `0x12c` | 0 | parses argument with atoi and refills the `0x320`-byte record | body read (batch 102) |
| `0x7000c9fa60` | `0x10` | 0 | tail-call thunk into `f_7000c9fa70`, the slot-508 method that uses `"SHOW_SEC_FILTER"` | body read (batch main-084) |
| `0x7000c9fa70` | `0x134` | 1 | fills the `0x120`-byte table at `x0`+`0x3f0` from the +`0x90`/+`0xa0`/+`0xa8` loads (`"SEL_PLR_INX"`, "RANK"),... | body read (batch main-084) |
| `0x7000c9fba4` | `0x370` | 0 | TopProspects view build (vtable slot 8): calls `f_7000df0e34`, then fills the list through `f_7000df`... | body read (batch main-084) |
| `0x7000ca0004` | 0x4 | 0 | tail-call thunk to `f_70007df4d0`; slot 7 of the TopProspects vtable, 4 bytes of code | body read (batch main-084) |
| `0x7000ca002c` | 0xc | 0 | returns the object's +`0xe45` name pointer; this widget's "TopProspects" label accessor | body read (batch main-084) |
| `0x7000ca005c` | 0x4 | 0 | deleting-destructor thunk: tail-calls free on `x0` (vtable `0x70021c87b8` slot 1), no base destructor... | body read (batch main-084) |
| `0x7000ca018c` | `0x6c` | 0 | parses argument with atoi and dispatches through `f_70007815f0` | body read (batch 102) |
| `0x7000ca01f8` | `0x78` | 0 | reads the "PlayerCardPrevPlayer"/"PlayerCardNextPlayer" input into `sp`+`0x1c` and compares it with t... | body read (batch main-084) |
| `0x7000ca0270` | `0x10` | 0 | tail-call thunk into `f_7000ca0280`, the slot-509 method that uses `"PLAYER_PROFILE"` | body read (batch main-084) |
| `0x7000ca0280` | `0xd0` | 1 | fills the `0xa0`-byte table at `x0`+`0x4c0` from +`0xc8`/+`0xd8`/+`0xe0` (`"PLAYER_PROFILE"`, `"TRADE_METRIC"`),... | body read (batch main-084) |
| `0x7000ca0350` | `0x1e4` | 0 | TradeMetrics view build (slot 8): `f_7000df0e34` then per-row `f_70007815f0` calls guarded by the `x22`... | body read (batch main-084) |
| `0x7000ca07c8` | 0xc | 0 | returns the object's +`0x498` name pointer; the "TradeMetrics" screen label | body read (batch main-084) |
| `0x7000ca07f8` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c88b8`: tail-calls free on `x0` and never runs a destructor body | body read (batch main-084) |
| `0x7000ca0928` | `0xe8` | 0 | resolves the `"league_slider"` record: `f_70008e04b0`/`f_70008eaa24` then `f_7000a15228` with the +`0xbdf`... | body read (batch main-084) |
| `0x7000ca0a10` | `0x98` | 0 | the same `"league_id"` lookup routed through `f_7000ca40a8` and `f_7000a14e70`, with the two stack slot... | body read (batch main-084) |
| `0x7000ca0aa8` | 0x8 | 0 | thunk to `f_7000c7dea4`, the `"STADIUM_SELECT"` routine; body is one tail call plus one unreachable t... | body read (batch main-084) |
| `0x7000ca0c88` | `0x124` | 0 | queries a dword, formats it with snprintf, stores the result | body read (batch 102) |
| `0x7000ca0dac` | `0x114` | 0 | compares the incoming mode string (`x1`+`0x4df`) with "SIMULATION"/"COMPETITIVE" by strcmp and branch... | body read (batch main-084) |
| `0x7000ca0ec0` | `0xcc` | 0 | walks the list head at +`0x780`, testing the byte at [`x19`] through `f_7001819cd0` twice with `f_700181`... | body read (batch main-084) |
| `0x7000ca0fa4` | `0x170` | 0 | passes the message "The settings configurations have been modified." (`0x3e`/`0x3d` sizes) to f_70004... | body read (batch main-084) |
| `0x7000ca1220` | `0x24` | 0 | sets team association kind 1 via `f_7000c7bf50` | body read (batch 102) |
| `0x7000ca1244` | `0x24` | 0 | sets team association kind 2 via `f_7000c7bf50` | body read (batch 102) |
| `0x7000ca1268` | `0x24` | 0 | sets team association kind 3 via `f_7000c7bf50` | body read (batch 102) |
| `0x7000ca13e0` | `0x9c` | 0 | parses argument, rebuilds roster list, calls `f_7000ca4880` then `f_7000ca1bb0` | body read (batch 102) |
| `0x7000ca147c` | `0x734` | 0 | parses the `"L1_R1_IN"` option string with atoi/operator new/memcpy into the buffers at +`0x3e04` and... | body read (batch main-084) |
| `0x7000ca1e00` | `0x110` | 0 | builds a league key via `f_7000ca40a8` and memcmps it | body read (batch 102) |
| `0x7000ca2348` | `0x9c` | 0 | parses an index with atoi and applies it through `f_7000ca3e10` | body read (batch 102) |
| `0x7000ca23e4` | `0xcc` | 0 | parses an argument and targets list state at +`0x2a28` | body read (batch 102) |
| `0x7000ca25e0` | `0x114` | 0 | parses argument then runs the entry-update path with `f_7000ca3f50` | body read (batch 102) |
| `0x7000ca2900` | `0x110` | 0 | looks up an `"Options_Table"` row via `f_700088e520`, masks the 6-bit field at +`0x26` and forwards it... | body read (batch main-084) |
| `0x7000ca2a10` | `0x1b0` | 0 | the same `"Options_Table"` lookup but keyed by `x2`, with an atoi conversion of the row text; three t... | body read (batch main-084) |
| `0x7000ca2bc0` | `0x10` | 0 | tail-call thunk into `f_7000ca2bd0`, slot 510, the options-tab descriptor builder using "GAMEPLAY_S... | body read (batch main-084) |
| `0x7000ca2bd0` | `0x45c` | 1 | fills the `0x440`-byte options-header descriptor at `x0`+`0x950` from +`0x110`/+`0x128`/+`0x130`/+`0x138`/+`0x14`... | body read (batch main-084) |
| `0x7000ca394c` | `0xe0` | 2 | copies 255 characters from +`0x744` with strncpy and maps a value | body read (batch 102) |
| `0x7000ca3a2c` | `0x174` | 1 | resets member qwords +`0xb0`..+`0xf8` and copies a short name | body read (batch 102) |
| `0x7000ca3de8` | 0x4 | 0 | tail-call thunk to `f_70007df4cc`, slot 6 of the UserSettings vtable (4 bytes of code) | body read (batch main-084) |
| `0x7000ca3dec` | `0x24` | 0 | calls `f_70007df4d0` then tail-calls `f_7000ca27c4` (UserSettings vtable `0x70021c8d40` slot 7) | body read (batch main-084) |
| `0x7000ca40a8` | `0xf4` | 3 | clears `0xc00` bytes at +`0x840` and builds a league id string | body read (batch 102) |
| `0x7000ca4280` | 0xc | 0 | returns the +`0xc52` name pointer; the "UserSettings" screen identifier | body read (batch main-084) |
| `0x7000ca42b0` | 0x4 | 0 | deleting destructor of the basic_string-keyed table: tail `f_70005b19d0`(free) at vtable `0x70021c8d`... | body read (batch main-084) |
| `0x7000ca42b4` | `0x248` | 0 | slot 2 of the basic_string-keyed table: +`0x18` key check against `x3` then strlen/memmove of the mat... | body read (batch main-084) |
| `0x7000ca44fc` | `0x160` | 1 | slot 3 of the same basic_string table: the same +`0x18` key guard, then `f_70008dc780` plus strlen/me... | body read (batch main-084) |
| `0x7000ca4730` | 0x4 | 0 | free-only slot 1 thunk of vtable `0x70021c8e20`: tail `f_70005b19d0`, no destructor work | body read (batch main-084) |
| `0x7000ca4860` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c8e88`; four bytes, tail-calls free and returns | body read (batch main-084) |
| `0x7000ca4880` | `0x14` | 7 | vector growth helper at +`0x4c0`: calls the length_error reporter `f_700000e650`, then tail-calls f_7... | body read (batch main-084) |
| `0x7000ca4e3c` | `0x14` | 2 | second vector length_error path at +`0x4c0` that tail-calls `f_7000ca4e50`, the routine formatting "^... | body read (batch main-084) |
| `0x7000ca4e50` | `0x398` | 2 | rebuilds the coloured list rooted at +`0x10c9` from [+`0x6c0`], formatting each leaf through "^c%d^%d... | body read (batch main-084) |
| `0x7000ca5518` | `0x28c` | 1 | HireCoachScroller page setup: bails to `f_7000aac4c4` on a null `x1`, then drives `f_700089de28`/f_7000... | body read (batch main-084) |
| `0x7000ca5f50` | `0x10` | 1 | second hop: tail-calls `f_7000ca5f60`, slot 511, the routine that uses `"COACH_ATTR_STR"` | body read (batch main-084) |
| `0x7000ca5f60` | `0x4ec` | 1 | builds the coach attribute table from +`0x158`/+`0x190`/+`0x1a0` ("COACH", "ROLE", `"TEAM_ABBR"`) and han... | body read (batch main-084) |
| `0x7000ca6730` | `0x444` | 1 | formats coach entries with snprintf `"%s/%s"`, clears the qword at +`0x4c` and builds the `0xbf800000`... | body read (batch main-084) |
| `0x7000ca6b9c` | `0x848` | 0 | ViewCoaches list build (slot 8): `f_7000df0e34`, then 509 elided ops filling coach rows and "%3.2fM... | body read (batch main-084) |
| `0x7000ca7580` | `0x2ac` | 0 | "Coach View" activate: stores self at +`0x10e8`, clears +`0x10f8` and rebuilds its labels via f_70018... | body read (batch main-084) |
| `0x7000ca7e94` | `0x24c` | 1 | indexes the `0x128`-byte coach records at +`0x8a8` by the +`0x950` slot and starts the "HireCoachesToNe... | body read (batch main-084) |
| `0x7000ca80e0` | `0x3e0` | 1 | renders one coach row: reads the byte at +`0x1008`, and when it equals 6 formats the colours with s... | body read (batch main-084) |
| `0x7000ca84c0` | `0x108` | 3 | fills the "HireCoachScroller" list: guards the +`0x8a8` array against the +`0xff4` count, then format... | body read (batch main-084) |
| `0x7000ca85c8` | 0x4 | 0 | non-deleting destructor stub for the ViewCoaches widget: bare tail into `f_70007e10f0` | body read (batch main-084) |
| `0x7000ca85f0` | 0xc | 0 | returns the +`0x173` name pointer; the "ViewCoaches" screen identifier | body read (batch main-084) |
| `0x7000ca8620` | 0x4 | 0 | slot-1 free thunk (vtable `0x70021c8fd8`): the destructor body is only a tail call to free | body read (batch main-084) |
| `0x7000ca8750` | 0x4 | 0 | free-only slot 1 thunk of vtable `0x70021c9040`; the object is released without running any base de... | body read (batch main-084) |
| `0x7000ca89e0` | `0x10` | 0 | tail-call thunk into `f_7000ca89f0`, slot 512, which uses `"PROGRESS_BAR_CS_LABEL"` | body read (batch main-084) |
| `0x7000ca89f0` | `0xe8` | 1 | fills the label table at `x0`+`0xf38` (`0xa0` bytes, `x8`=`0x21`) from +`0x1c8`/+`0x1d8`/+`0x1e0` ("PROGRESS_BAR_... | body read (batch main-084) |
| `0x7000ca8ad8` | `0x1a8` | 0 | FranchiseHome list build (slot 8): `f_7000df0e34` then rows via `f_700073d284` with `f_7000c85074` form... | body read (batch main-084) |
| `0x7000ca8ddc` | 0x4 | 0 | tail-call thunk to `f_7000c867e4`, slot 7 of the FranchiseHome vtable | body read (batch main-084) |
| `0x7000ca8e04` | 0xc | 0 | returns the +`0xa3d` name pointer; the "FranchiseHome" screen identifier | body read (batch main-084) |
| `0x7000ca8e34` | 0x4 | 0 | deleting-destructor thunk (vtable `0x70021c93f0` slot 1): tail-calls free on `x0` | body read (batch main-084) |
| `0x7000ca8f64` | `0xac` | 0 | when `f_70007b43c4` succeeds it loads the pointer at `sp`+0x8 and calls `f_70007b42a0`; "GM_DATA"/"rati... | body read (batch main-084) |
| `0x7000ca9010` | `0x2ac` | 0 | builds the `"Franchise_Teams"`/`"user_controlled"` query (`0x29`/0x1/0x3 on the stack), allocates with... | body read (batch main-084) |
| `0x7000ca92bc` | `0x134` | 0 | sets the byte at +`0x29e0` to 1, then rebuilds the `"GM_DATA"` page through `f_7000c9c244` and `f_700182`... | body read (batch main-084) |
| `0x7000ca99d0` | `0x12c` | 0 | when flag +`0x5a20` set, sorts and calls `f_7000c9c330` TeamSelect_ToAdvance | body read (batch 103) |
| `0x7000ca9afc` | `0x80` | 0 | reads the halfword at +`0x29e2` and allocates `0x70` bytes with `f_7001541064` for a `"GM_DATA"` row | body read (batch main-084) |
| `0x7000ca9b7c` | `0xa0` | 0 | early-outs on the byte at +`0x5a20` being zero, otherwise runs `f_700076c680`/`f_700068b5ec` into the "... | body read (batch main-084) |
| `0x7000ca9c1c` | `0x2cc` | 0 | walks the `"GM_DATA"` table at +`0x58b8` while the byte at +`0x16a` stays set, calling `f_7000c9c244` and... | body read (batch main-084) |
| `0x7000caa0a0` | `0x10` | 0 | tail-call thunk into `f_7000caa0b0`, slot 513, using `"USER_TEAM_RECENT_LIST_INDEX"` | body read (batch main-084) |
| `0x7000caa0b0` | `0x250` | 1 | fills the team table at `x0`+`0x68` with the `0x3e190000` constant and the `0x4000000000000000`/`0x4040000`... | body read (batch main-084) |
| `0x7000caa300` | `0x2f4` | 0 | TeamSelect_Franchise list build (slot 8): `f_7000df0e34` then team rows with the `"-$%.2fM"` salary t... | body read (batch main-084) |
| `0x7000caa760` | `0xdc` | 0 | marks the save dirty through SaveUtil `f_70004dda60` then `f_70004dde54` | body read (batch 103) |
| `0x7000caa83c` | `0x44` | 0 | on index >= 1 calls `f_700076c320`/`f_70007b15dc` and ends with `f_70004dde54` ("ResetOnlineKeyboardSta... | body read (batch main-084) |
| `0x7000caaef4` | `0x268` | 0 | TeamSelect_Franchise slot 11: compares the +`0x29e2` halfword against the table at +`0x59a8` (and +0x... | body read (batch main-084) |
| `0x7000cab180` | 0xc | 0 | returns the +`0x302` name pointer; the `"TeamSelect_Franchise"` screen identifier | body read (batch main-084) |
| `0x7000cab1b0` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c9648`: frees `x0` with no destructor work of its own | body read (batch main-084) |
| `0x7000cab450` | `0x20` | 1 | vector throw path at +`0x4c0`: calls the length_error reporter `f_700000e650` and never returns; 3 tr... | body read (batch main-084) |
| `0x7000cab470` | `0x10` | 0 | tail-call thunk into `f_7000cab480`, slot 514, which uses `"TRAINING_PROGRESSION_MODIFY"` | body read (batch main-084) |
| `0x7000cab480` | `0x144` | 1 | fills the training-progression descriptor from +`0x238`/+`0x268` using the +`0x507` and +`0x42f` string o... | body read (batch main-084) |
| `0x7000cab634` | `0x2ac` | 0 | parses the "left" key: loads the string from `x3`, walks its first byte and hands it to strcmp plus... | body read (batch main-084) |
| `0x7000cab8e0` | `0x7a4` | 0 | handles the "FranchiseTrainingExit" payload: works over the calendar_date/player_ids/training_ids... | body read (batch main-084) |
| `0x7000cac084` | `0x7c` | 0 | reads the PlayerCardPrev/Next input and compares it with the dword at +`0xa4`, returning 2 when it... | body read (batch main-084) |
| `0x7000cac760` | `0x3dc` | 0 | TrainingAssignments list build (slot 8): `f_7000df0e34`, rows via `f_70004365f8`/`f_70006587a8`, closin... | body read (batch main-084) |
| `0x7000cacb70` | 0x4 | 0 | tail-call thunk to `f_70007df4d0`, slot 7 of the TrainingAssignments vtable | body read (batch main-084) |
| `0x7000cacc00` | 0xc | 0 | returns the +`0x4a8` name pointer; the "TrainingAssignments" screen identifier | body read (batch main-084) |
| `0x7000cacc30` | 0x4 | 0 | free-only slot 1 thunk of vtable `0x70021c97a8`: tail `f_70005b19d0`, nothing else | body read (batch main-084) |
| `0x7000cacf8c` | `0x1e4` | 0 | formats the scout hire/fire confirmation with snprintf from "Hire %1 to your pool of scouts?" and... | body read (batch main-084) |
| `0x7000cad170` | `0x10` | 0 | tail-call thunk into `f_7000cad180`, slot 515, the routine that uses `"CURRENT_ANNUAL_SALARY"` | body read (batch main-084) |
| `0x7000cad180` | `0x278` | 1 | fills the scout-staff table at `x0`+`0x508` (`0x260` bytes, `x12`=0x5) from +`0x290`/+`0x2a0`/+`0x2b0`, then ta... | body read (batch main-084) |
| `0x7000cad3f8` | `0x5f8` | 0 | HireScout list build (slot 8): `f_7000df0e34` then scout rows via `f_7000761c84`/`f_7000761c10` with "%... | body read (batch main-084) |
| `0x7000cadb58` | `0x24` | 0 | calls `f_70007df4cc` then tail-calls `f_7000cace10` (HireScout vtable `0x70021c9888` slot 6) | body read (batch main-084) |
| `0x7000cadb7c` | 0x4 | 0 | tail-call thunk to `f_70007df4d0`, slot 7 of the HireScout vtable | body read (batch main-084) |
| `0x7000cadba8` | 0x4 | 0 | non-deleting destructor stub for the HireScout widget: bare tail into `f_70007e10f0` | body read (batch main-084) |
| `0x7000cadbd0` | 0xc | 0 | returns the +`0xa83` name pointer; the "HireScout" screen identifier | body read (batch main-084) |
| `0x7000cadc00` | 0x4 | 0 | slot-1 free thunk (vtable `0x70021c98f0`): the deleting destructor is just a tail call to free | body read (batch main-084) |
| `0x7000cadd30` | 0x4 | 0 | free-only slot 1 thunk of vtable `0x70021c9958`: releases `x0` without a destructor body | body read (batch main-084) |
| `0x7000cadd50` | `0x10` | 1 | zeroes the 24-byte pool header at `x0`: clears +`0x10` and the +0x0/+0x8 pair; called once when the "... | body read (batch main-084) |
| `0x7000cadd70` | `0x10` | 1 | second hop: tail-calls `f_7000cadd80`, slot 516, the routine that uses `"IS_PITCHER_STATS_TAB"` | body read (batch main-084) |
| `0x7000cadd80` | `0x164` | 1 | builds the All-Star ballot table from +`0x2b8` ("VOTES", `"CURR_POS"`, `"LEAGUE_STR"`) and passes it on... | body read (batch main-084) |
| `0x7000cae03c` | `0xd4` | 0 | matches argument against +`0x896` then calls RStick_Up/RStick_Down handlers | body read (batch 103) |
| `0x7000cae110` | `0x74` | 0 | reads the PlayerCardPrev/Next input, masks the code to a byte and compares it with `0x31`, returning 0 | body read (batch main-084) |
| `0x7000cae184` | `0x1d8` | 0 | AllStarVoting list build (slot 8): `f_7000df0e34` then rows via `f_7000def844`/`f_700047f664`, closing... | body read (batch main-084) |
| `0x7000cae398` | `0x268` | 0 | creates the "AllStarVotingView Pool": operator new[]\(`0x4b0`), zeroes the header via `f_7000cadd50`... | body read (batch main-084) |
| `0x7000cae770` | `0x1f8` | 3 | formats one stat line by snprintf using the "%d K" template, after reshuffling the three register... | body read (batch main-084) |
| `0x7000cae98c` | 0xc | 0 | returns the +`0x887` name pointer; the "AllStarVoting" screen identifier | body read (batch main-084) |
| `0x7000cae9bc` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c9a30`: tail `f_70005b19d0` and nothing else | body read (batch main-084) |
| `0x7000caeb00` | `0x10` | 1 | second hop: tail-calls `f_7000caeb10`, slot 517, the routine that uses `"PLAYERS_FIRSTNAME"` | body read (batch main-084) |
| `0x7000caeb10` | `0x244` | 1 | builds the player-name table from +`0x2f8` ("PLAYERS_FIRSTNAME", "PLAYERS_LASTNAME", "NO_PLAYERS_TA... | body read (batch main-084) |
| `0x7000caf214` | `0x130` | 0 | handles the "down" navigation key: loads the string from `x3`, strcasecmp's it and reads the dword... | body read (batch main-084) |
| `0x7000caf344` | `0xb4` | 0 | compares the PlayerCardPrev/Next input code with the byte at +`0xa7` and routes into `f_700180ef20`/f... | body read (batch main-084) |
| `0x7000cb04dc` | 0x4 | 1 | non-deleting destructor stub for the Awards widget: tail `f_70007e10f0`, called by the deleting des... | body read (batch main-084) |
| `0x7000cb0838` | 0xc | 0 | returns the +`0x250` name pointer; the "Awards" screen identifier | body read (batch main-084) |
| `0x7000cb0868` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c9b48`: a bare tail call to free on `x0` | body read (batch main-084) |
| `0x7000cb09b0` | `0x10` | 1 | second hop: tail-calls `f_7000cb09c0`, slot 518, the routine that uses `"CURR_MUG_INDEX"` | body read (batch main-084) |
| `0x7000cb09c0` | `0x194` | 1 | builds the player status table from +`0x338` ("STATUS", `"SHORT_STATUS"`, `"CURR_DATA"`) and hands it t... | body read (batch main-084) |
| `0x7000cb190c` | `0x84` | 0 | reads the PlayerCardPrev/Next input and returns 0 unless the byte at +`0xa0` is at most `0x10` | body read (batch main-084) |
| `0x7000cb19dc` | `0x248` | 0 | ContractStatus list build (slot 8): copies the dword at [`x1`] to the stack, then fills rows via f_... | body read (batch main-084) |
| `0x7000cb1c98` | `0x36c` | 0 | indexes the row table at +`0x308` by (`x1`-1) and allocates its view data through `f_700055b900`/f_7000... | body read (batch main-084) |
| `0x7000cb21a0` | 0xc | 0 | returns the +0xb name pointer; the "ContractStatus" screen identifier | body read (batch main-084) |
| `0x7000cb21d0` | 0x4 | 0 | slot-1 free thunk of vtable `0x70021c9c90`: tail `f_70005b19d0` releases `x0` directly | body read (batch main-084) |
| `0x7000cb2e10` | `0x16c` | 1 | builds the vtable slot 519 UI table: writes the LINEUP_INVALID/ROSTER_INVALID/40MAN_INVALID cells... | body read (batch main-085) |
| `0x7000cb2f7c` | `0x3b4` | 0 | CPURosterControl slot 8: walks all teams and rosters to fill the view via `f_7000df0e34`/`f_7000df0aa0` | body read (batch main-085) |
| `0x7000cb33fc` | `0x1c4` | 0 | maps a mode-transition id to one of the CPURosterCtrl transition names and copies it out with str... | body read (batch main-085) |
| `0x7000cb3740` | 0xc | 0 | returns the name string "CPURosterControl" at this+`0x345` for vtable slot 4 | body read (batch main-085) |
| `0x7000cb3770` | 0x4 | 0 | vtable `0x70021c9e20` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb3790` | 0x4 | 0 | vtable `0x70021c9e48` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb39c0` | `0x204` | 1 | vtable slot 520 injury-list table: fills PLAYER/HEADER/DL_TIME/INJURY_TYPE/NUM_LINES cells from +... | body read (batch main-085) |
| `0x7000cb4494` | `0x3c` | 0 | prev/next injured-player action: if +`0xd08` is set calls `f_70004d76d0` with this+`0x148` and this+0x3... | body read (batch main-085) |
| `0x7000cb44d0` | `0x3c` | 0 | prev/next manage-player action: if +`0xd08` is set calls `f_70004d76d0` with this+`0x1a` and this+`0xb32`... | body read (batch main-085) |
| `0x7000cb4c18` | `0xd8` | 0 | injury tab setup: calls `f_700076c680`/`f_700076bc80`, tests menu id `0x26` and stores the tab value at... | body read (batch main-085) |
| `0x7000cb4cf0` | `0xe0` | 0 | second injury-tab setup path with two trap sites; returns 2 when the `0x26` menu test fails | body read (batch main-085) |
| `0x7000cb54c4` | `0x29c` | 0 | DisabledList slot 8 row builder: calls `f_7000df0e34`/`f_7000df0aa0` and the DISABLED_LIST_INJURY_TAB... | body read (batch main-085) |
| `0x7000cb5760` | `0xd0` | 9 | looks up and tests the DISABLED_LIST_INJURY_TABLE entry; returns 0/1, nine callers | body read (batch main-085) |
| `0x7000cb6130` | `0xa8` | 0 | acquires the RosterView Pool, allocates +`0xd10` buffer, tail `f_7000cb3db0` | body read (batch 103) |
| `0x7000cb623c` | 0xc | 0 | returns the name string "DisabledList" at this+`0xe41` for vtable slot 4 | body read (batch main-085) |
| `0x7000cb626c` | 0x4 | 0 | vtable `0x70021ca0e0` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb639c` | 0x4 | 0 | vtable `0x70021ca148` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb63e0` | `0x3c8` | 1 | vtable slot 521 draft board: fills DRAFT_PLAYER/ELIGIBLE_PLR/DRAFT_PICK_TEAM cells from +`0x448`, 2... | body read (batch main-085) |
| `0x7000cb67a8` | `0x7d8` | 1 | Rule5Draft slot 8: 545-line layout of the draft board rows using the `"^c%d^"` colour prefix and th... | body read (batch main-085) |
| `0x7000cb7194` | `0xec` | 2 | resets the "DraftView Pool" container: calls `f_70007df4cc`, looks up "TempPoolName" via `f_700055b9`... | body read (batch main-085) |
| `0x7000cb7280` | `0x2c4` | 0 | draft transition switch: routes `x1` in 0..4 to the Rule5Draft/ExitDraftSelection transition ids an... | body read (batch main-085) |
| `0x7000cb7780` | `0x74` | 0 | initialises the FantasyDraftRoundsScroller state: zeroes +`0x2a68` and stores the scroller index at... | body read (batch main-085) |
| `0x7000cb77f4` | `0x114` | 0 | picks DraftRoundsScroller or FantasyDraftRoundsScroller from the +`0x2a60` flag and copies the name... | body read (batch main-085) |
| `0x7000cb7ef8` | `0x74` | 0 | DraftRoundsScroller variant of the scroller init: zeroes +`0x2a68`, calls `f_7000aac4c4` and writes t... | body read (batch main-085) |
| `0x7000cb7fd4` | `0x90` | 0 | prev/next player card step: reads the delta into a stack halfword, calls `f_70008bb110` and f_70006... | body read (batch main-085) |
| `0x7000cb8778` | `0xb0` | 0 | initialises the player-position tab from the FantasyDraftPlayerPositionTab node and stores the ta... | body read (batch main-085) |
| `0x7000cb8828` | `0x130` | 0 | prev/next left-player card step: tests `f_70008bb110` then the +`0x2868` index and shows the card via... | body read (batch main-085) |
| `0x7000cb8958` | `0x1a0` | 0 | prev/next right-player card step: 118 lines over `f_70008bb110`, `f_7000cd0660` and `f_700076c680`, the... | body read (batch main-085) |
| `0x7000cb8b64` | `0x1f8` | 0 | DraftPlayers slot 8 row builder: `f_7000df0e34`/`f_7000df0aa0` then `f_7000cb67a8` and `f_700066373c` | body read (batch main-085) |
| `0x7000cb8f70` | `0xf4` | 0 | FantasyDraftToDraftSelection transition: tests the +`0x420` flag, calls `f_7000cb75e0` then `f_7000666`... | body read (batch main-085) |
| `0x7000cb908c` | `0xcc` | 0 | FantasyDraft to playoffs/franchise transition: calls `f_7001824c18`(`0x14`, 2) then the mode change v... | body read (batch main-085) |
| `0x7000cb9238` | 0xc | 0 | returns the name string "Rule5Draft" at this+`0xdb3` for vtable slot 4 | body read (batch main-085) |
| `0x7000cb9268` | 0xc | 0 | returns the name string "DraftPlayers" at this+`0xb23` for vtable slot 4 | body read (batch main-085) |
| `0x7000cb9298` | 0xc | 0 | returns the name string "FantasyDraft" at this+`0x5e4` for vtable slot 4 | body read (batch main-085) |
| `0x7000cb92c8` | 0x4 | 0 | vtable `0x70021ca6f8` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb92e8` | 0x4 | 0 | vtable `0x70021ca720` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb9418` | 0x4 | 0 | vtable `0x70021ca788` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb9548` | 0x4 | 0 | vtable `0x70021ca7f0` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb9678` | 0x4 | 0 | vtable `0x70021ca858` slot 1 delete thunk: tail free(this); its sibling slot 2 is the container gro... | body read (batch main-085) |
| `0x7000cb9770` | 0x4 | 0 | vtable `0x70021ca898` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cb9790` | `0x64` | 0 | clears `0x341c` bytes then reports an assignment error via `f_7000720980` | body read (batch 103) |
| `0x7000cb9e70` | `0xf4` | 0 | prev/next free-agent step: reads the `0x4b78` record at `x0`, checks +0xc and calls `f_7000def8c8`/f_70... | body read (batch main-085) |
| `0x7000cb9f64` | `0xac` | 0 | prev/next team-player step using the `0x4b7c` record: reads +0x4/+0xc and calls `f_7000ce45b0`/f_7000... | body read (batch main-085) |
| `0x7000cba2dc` | `0x84` | 0 | refreshes the right carousel: calls `f_70006b3c50` on the +`0xcf0` node, then `f_70007215f8`/`f_7000cba010` | body read (batch main-085) |
| `0x7000cba370` | `0x214` | 1 | vtable slot 522 roster table: fills NUM_FREE_AGENTS/TEAM_PLR/CUR_VIEWED_POS cells and tail f_7000... | body read (batch main-085) |
| `0x7000cba584` | `0x3dc` | 0 | FreeAgents slot 8 row builder: 275 lines over `f_7000df0e34`/`f_7000df0aa0`, `f_7000cba960` and f_7000c... | body read (batch main-085) |
| `0x7000cbace8` | `0x12c` | 0 | slot 6 init: acquires RosterView Pool, initialises the +`0x4b7c` table | body read (batch 103) |
| `0x7000cbb004` | 0xc | 0 | returns the name string "FreeAgents" at this+`0x63b` for vtable slot 4 | body read (batch main-085) |
| `0x7000cbb034` | 0x4 | 0 | vtable `0x70021caa18` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cbb164` | 0x4 | 0 | vtable `0x70021caa80` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cbb1b0` | `0x2fc` | 1 | vtable slot 523 scoreboard table: fills TEAM/RECORD_STR/PITCHER_STR/RUNS_STR/HITS_STR/ERRORS_STR... | body read (batch main-085) |
| `0x7000cbc280` | `0x368` | 6 | sorts and fills the GamesViewScroller game list; six callers, calls qsort and `f_70018356fc` | body read (batch main-085) |
| `0x7000cbc600` | `0x54` | 0 | parses int argument and forwards it to `f_7000cbeed0`, the simulator processor | body read (batch 103) |
| `0x7000cbc654` | `0x35c` | 0 | TodaysGames slot 8 row builder: 252 lines over `f_7000df0e34`/`f_7000df0aa0`, `f_7000df0ed0` and f_7000... | body read (batch main-085) |
| `0x7000cbccfc` | `0xb4` | 0 | starts the sim processor: sets the byte at +`0x1f5` on the +`0xa30` object then calls `f_70008974fc` an... | body read (batch main-085) |
| `0x7000cbd044` | `0x6c` | 0 | goes to the launch pad: sets +`0x1f5` on the +`0xa30` sim object, then runs the `f_7000aac4c4`/`f_70008a`... | body read (batch main-085) |
| `0x7000cbd0b0` | `0x4c8` | 1 | second GamesViewScroller list pass: 337 lines over the games array with `f_7000651f40`/`f_70018356fc`... | body read (batch main-085) |
| `0x7000cbd578` | `0xce8` | 1 | formats a win-loss record with `"(%d-%d)"`; the body also carries the tc-codec footprint.cc assert... | body read (batch main-085) |
| `0x7000cbed00` | `0x1d0` | 2 | refreshes the games list when the +`0x1e9` index differs from +`0x1e8`: calls `f_7000cbc280`, `f_7001826`... | body read (batch main-085) |
| `0x7000cbeed0` | `0x2a8` | 1 | sim processor command handler: switches `x1` in 0..8 and re-sorts/refreshes via `f_7000cbc280` and f_... | body read (batch main-085) |
| `0x7000cbf178` | 0xc | 0 | returns the name string "TodaysGames" at this+`0x186` for vtable slot 4 | body read (batch main-085) |
| `0x7000cbf1a8` | 0x4 | 0 | vtable `0x70021cac30` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cbf2d8` | 0x4 | 0 | vtable `0x70021cac98` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cbfb2c` | 0xc | 0 | returns the name string `"RTTS_Anywhere_Base"` at this+`0xd70` for vtable slot 4 | body read (batch main-085) |
| `0x7000cbfb70` | `0x38` | 1 | vtable slot 524 dummy row: writes the "DUMMY" label, sets a `0x20` size at +`0x16` and tail `f_7000df0950` | body read (batch main-085) |

</details>
<details>
<summary><code>0x7000cc0000</code> – <code>0x7000cfffff</code> · 291 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000cc01bc` | `0x38` | 0 | compares the field against "HOME" with strcmp and returns 0 or 2 depending on `f_7000cbfcb8` | body read (batch main-085) |
| `0x7000cc01f4` | `0x15c` | 0 | roster position filter: strcasecmp against "pitcher"/"positionplayer" then walks the player list | body read (batch main-085) |
| `0x7000cc0360` | `0x17c` | 1 | vtable slot 525 Hall of Fame table: fills INDUCTEE/NUM_INDUCTEES/HOF_PLAYER/INDUCTEE_ROLE/INDUCTE... | body read (batch main-085) |
| `0x7000cc0b88` | `0xa8` | 1 | HallOfFameView pool setup: clears the byte at +`0x3d90` and allocates the pool through `f_700055b900` | body read (batch main-085) |
| `0x7000cc0ed0` | `0xf0` | 0 | HallOfFameInductees slot 6: resets the +`0x3d90` pool byte and rebuilds the inductee list via f_700... | body read (batch main-085) |
| `0x7000cc0fc0` | 0xc | 0 | returns the name string "HallOfFameInductees" at this+`0x1bf` for vtable slot 4 | body read (batch main-085) |
| `0x7000cc0ff0` | 0x4 | 0 | vtable `0x70021cae78` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cc1700` | `0x270` | 0 | option parser: strcasecmp against "false", then applies the setting through `f_7000725020`/`f_70009b`... | body read (batch main-085) |
| `0x7000cc2210` | `0x88` | 1 | vtable slot 526: writes the notification-level table at +`0xd48` from the `f_70008a8954` lookup, tail... | body read (batch main-085) |
| `0x7000cc2338` | 0x4 | 0 | vtable `0x70021caee0` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cc23e8` | `0x18` | 2 | libc++ `std::vector` bounds guard: rebases to +`0x4c0` and throws length_error through `f_700000e650` | body read (batch main-085) |
| `0x7000cc2568` | `0x130` | 1 | parses an int with atoi and handles RStick_Up/RStick_Down | body read (batch 104) |
| `0x7000cc2858` | `0xbc` | 0 | stores `0x100` at +`0x3c0` and creates a CARD UI element | body read (batch 104) |
| `0x7000cc2914` | `0x7c` | 0 | prev/next player card step using the +`0x3bc` index: tests `f_70008bb110` then shows the card with f_... | body read (batch main-085) |
| `0x7000cc29c0` | `0x100` | 1 | vtable slot 527 league-leaders table: fills NUM_LEADERS/PLAYER/CURR_STAT_STR/CURR_STAT_VALUE/RANK... | body read (batch main-085) |
| `0x7000cc2ac0` | `0x320` | 0 | LeagueLeaders slot 8 row builder: 222 lines over `f_7000df0e34`/`f_7000df0aa0` and the label builders... | body read (batch main-085) |
| `0x7000cc332c` | `0x248` | 1 | formats the stat value text: branches on the +`0x3c1` type byte and appends the text with strcat | body read (batch main-085) |
| `0x7000cc362c` | `0x74` | 0 | LeagueLeaders slot 6: resets the card widgets, tests menu id `0x1c` and rebuilds rows through f_700... | body read (batch main-085) |
| `0x7000cc3be0` | `0x4e0` | 6 | builds a player CARD widget: 354 lines, six callers, over `f_7001825e40`/`f_7000675970` and the `0x1c`... | body read (batch main-085) |
| `0x7000cc44f8` | 0xc | 0 | returns the name string "LeagueLeaders" at this+`0x5c0` for vtable slot 4 | body read (batch main-085) |
| `0x7000cc4528` | 0x4 | 0 | vtable `0x70021cb028` slot 1 delete thunk: tail free(this) | body read (batch main-085) |
| `0x7000cc47f4` | `0x90` | 0 | prev/next lineup-player card step: tests the +`0x396c` bits `0xfc` then advances and shows the card v... | body read (batch main-085) |
| `0x7000cc4884` | `0x90` | 0 | prev/next bench-player card step: same +`0x396c` bit test `0xfc` as the lineup variant but over the b... | body read (batch main-085) |
| `0x7000cc4e18` | `0xd4` | 1 | parses a boolean/number attribute at this+`0x3971`: strcasecmp against "true" plus atoi, then the f... | body read (batch main-085) |
| `0x7000cc5180` | `0x150` | 1 | builds a `0x140`-byte UI data block at +`0xff0` for the lineup selector (CURR_LINEUP/LINEUP_SEL_CLR),... | body read (batch main-086) |
| `0x7000cc52d0` | `0x4d8` | 0 | virtual slot 8 of the Lineups widget: opens a UI build with `f_7000df0e34` and emits colour-marked... | body read (batch main-086) |
| `0x7000cc6cac` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0xca4`, the widget name "Lineups" | body read (batch main-086) |
| `0x7000cc6cdc` | 0x4 | 0 | deleting destructor slot: 4-byte tail call to free on `x0` | body read (batch main-086) |
| `0x7000cc6e10` | `0x10` | 0 | 16-byte forwarder that tail-calls `f_7000cc6e20`, the panel builder that uses `"HLDR_FIRST_NAME"` | body read (batch main-086) |
| `0x7000cc6e20` | `0xc8` | 1 | fills the holder card rows at +`0x6f0` with the HLDR_* keys and their text offsets, then tail-calls... | body read (batch main-086) |
| `0x7000cc6ee8` | `0x358` | 0 | virtual slot 8 of the MLBRecords widget: starts a UI data build and walks the record entries into... | body read (batch main-086) |
| `0x7000cc729c` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0x945`, the string "MLBRecords" | body read (batch main-086) |
| `0x7000cc7ebc` | `0x30` | 0 | opens the PlayerCard menu via `f_70004d76d0` with the +`0x710` context | body read (batch 104) |
| `0x7000cc7f40` | `0x10` | 0 | 16-byte forwarder to `f_7000cc7f50`, the payroll panel builder that uses `"TEAM_PAYROLL_AFTER"` | body read (batch main-086) |
| `0x7000cc7f50` | `0x53c` | 1 | fills the payroll rows at +`0x610` with the TEAM_PAYROLL/CASH_FLOW_BEFORE keys, then tail-calls f_7... | body read (batch main-086) |
| `0x7000cc848c` | `0xbdc` | 0 | virtual slot 8 of the ContractNegotiation widget: builds the negotiation rows and formats year `sp`... | body read (batch main-086) |
| `0x7000cc9068` | `0x160` | 2 | picks a player-role label (None/Star/Everyday/Platoon/Depth/Closer) by index and strncpy's the na... | body read (batch main-086) |
| `0x7000cc91c8` | `0x35c` | 1 | formats the season-range label `"1-%d"` for the contract page, keyed off the byte at +`0x1d1` and the... | body read (batch main-086) |
| `0x7000cc9524` | `0x364` | 1 | sibling of `0x7000cc91c8`: formats the `"%d-%d"` contract span, reading the halfword at +`0xa0` instead... | body read (batch main-086) |
| `0x7000cc9b1c` | `0x3c8` | 1 | formats a money label with the $%.1fM format via `f_70004babc8` | body read (batch 104) |
| `0x7000cc9f78` | `0x58` | 0 | predicate for the "EnterShowShop" event: returns 1 unless the event lookup yields a handler offse... | body read (batch main-086) |
| `0x7000cca7b0` | `0x50` | 1 | sets mode 1 at +`0x750` and stores the coach argument | body read (batch 104) |
| `0x7000cca800` | `0x1210` | 1 | builds the franchise payout record from the list at +`0x710` (franchise_id, player_id, contract_sal... | body read (batch main-086) |
| `0x7000ccba10` | `0x120` | 1 | handles the "CloseContractNegotiationPage" event: resolves the handler by name and tears the page... | body read (batch main-086) |
| `0x7000ccc0cc` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0xcdd`, the string "ContractNegotiation" | body read (batch main-086) |
| `0x7000ccc0fc` | 0x4 | 0 | deleting destructor slot: 4-byte tail call to free (slot 1 of vtable `0x70021cb428`) | body read (batch main-086) |
| `0x7000ccc11c` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb450`) | body read (batch main-086) |
| `0x7000ccc4d0` | `0x9c` | 0 | looks up the "OffSeasonFreeAgentScroller" UI element and returns it through `f_70008bb110`; returns... | body read (batch main-086) |
| `0x7000ccc56c` | `0x48` | 0 | bounds-checks the +`0x9c` index against the count at +`0xa8` and returns element +`0x130` for the prev/... | body read (batch main-086) |
| `0x7000cccf70` | `0x170` | 0 | builds an EMPTY placeholder row when `f_70008a78ac` succeeds | body read (batch 104) |
| `0x7000ccd0e0` | `0x188` | 0 | formats a negative salary with the -$%.2fM format for the selected entry | body read (batch 104) |
| `0x7000ccd3f0` | `0x10` | 0 | 16-byte forwarder to `f_7000ccd400`, the free-agent header builder that uses `"CURR_POS_TITLE_TAB"` | body read (batch main-086) |
| `0x7000ccd400` | `0x2b4` | 1 | fills the free-agent panel at +`0x8b8` with CURR_POS_TITLE_TAB/PEND_OFFERS/PREV_SAL keys, then tail... | body read (batch main-086) |
| `0x7000ccd6b4` | `0x460` | 0 | virtual slot 8 of the ContractManagement widget: opens a UI build and rebuilds the contract rows | body read (batch main-086) |
| `0x7000ccde1c` | `0x670` | 0 | shows the `"OffseasonFA_ShowArbitrationPopup"` popup for the entry selected by the +`0x9c` index; ret... | body read (batch main-086) |
| `0x7000cce48c` | `0x29c` | 1 | runs the "OffSeasonFreeAgentToNegotiation" transition: same list bounds check, then builds the ne... | body read (batch main-086) |
| `0x7000cce728` | `0xc68` | 1 | writes the qualifying-offer record (franchise_id, calendar_date, player_id, contract_salary) for... | body read (batch main-086) |
| `0x7000ccfa88` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0x672`, the string "ContractManagement" | body read (batch main-086) |
| `0x7000ccfab8` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb658`) | body read (batch main-086) |
| `0x7000ccfad8` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb680`) | body read (batch main-086) |
| `0x7000ccfc10` | `0x10` | 0 | 16-byte forwarder to `f_7000ccfc20`, the org-player panel builder that uses `"VIEWED_ORG_POS_INX"` | body read (batch main-086) |
| `0x7000ccfc20` | `0xb0` | 1 | fills the org-player block at +`0x988` (`0xa0` bytes) with ORG_PLAYER/VIEWED_ORG_POS_INX keys, then t... | body read (batch main-086) |
| `0x7000cd041c` | `0x78` | 1 | matches its argument against `"AMATEUR_DRAFT"` with strcasecmp and configures the draft filter when... | body read (batch main-086) |
| `0x7000cd0558` | `0x84` | 0 | advances the org-player card index at +`0x2868` by one (masked to a byte) for the prev/next org-pla... | body read (batch main-086) |
| `0x7000cd104c` | `0x80` | 0 | steps the transaction card index at +`0x198` and refuses to go past 2, for the prev/next transactio... | body read (batch main-086) |
| `0x7000cd15f0` | `0x10` | 0 | 16-byte forwarder to `f_7000cd1600`, the short-status panel builder that uses `"SHORT_STATUS"` | body read (batch main-086) |
| `0x7000cd1600` | `0x16c` | 1 | fills the short-status panel at +`0x7e8` with CURR_TAB/MUG_INDEX/TAB_STR/NUM_PLAYERS rows, then tai... | body read (batch main-086) |
| `0x7000cd176c` | `0x278` | 0 | virtual slot 8 of the PendingTransactions widget: rebuilds the transaction rows, formatting numbe... | body read (batch main-086) |
| `0x7000cd1a30` | `0x204` | 0 | slot 6 activate of PendingTransactions: base refresh, takes the "PendingTransactionsView Pool" vi... | body read (batch main-086) |
| `0x7000cd21e4` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0x2f`, the string "PendingTransactions" | body read (batch main-086) |
| `0x7000cd2214` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb818`) | body read (batch main-086) |
| `0x7000cd2234` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cb840`) | body read (batch main-086) |
| `0x7000cd2370` | `0x334` | 1 | shows or hides the P5 pitcher-selection clips named in its strings (left/right show and hide) and... | body read (batch main-086) |
| `0x7000cd26a4` | `0x140` | 1 | hides the right P5 pitcher card ("Pitcher Select Hide P5 Right Ex") and stores the fetched halfwo... | body read (batch main-086) |
| `0x7000cd27e4` | `0x9c` | 0 | parses a "left"/"right" string argument with strcmp+atoi and forwards the resulting side to f_700... | body read (batch main-086) |
| `0x7000cd358c` | `0xbc` | 1 | clears bit 0 of the +`0x4e0` flags on the object at +`0xb8`, then calls `f_7000cd6028` to start the PS... | body read (batch main-086) |
| `0x7000cd3648` | `0x8c` | 0 | forces the result to 2 when the bytes at +`0xc4` and +`0xc5` are clear, then calls the "PitcherSelToP... | body read (batch main-086) |
| `0x7000cd36d4` | `0x70` | 0 | compares its argument with "AWAY" via strcasecmp and dispatches to `f_7000cd640c` when it matches | body read (batch main-086) |
| `0x7000cd3744` | `0xb0` | 0 | left-player card paging: acts only when the +`0xd0` object's +`0x18c` equals 1, then runs `f_7000cd62e`... | body read (batch main-086) |
| `0x7000cd37f4` | `0xbc` | 0 | right-player card paging: same +`0xd0`/+`0x18c` guard as the left version, then runs `f_7000cd62e0`; th... | body read (batch main-086) |
| `0x7000cd38b0` | `0x260` | 0 | handles the "NORESET" option string and adjusts the local team's starter/closer/reliever counts v... | body read (batch main-086) |
| `0x7000cd3b5c` | `0x208` | 0 | compares its argument with "HOME" via strcmp and toggles the home-side ready state on the object... | body read (batch main-086) |
| `0x7000cd3d64` | `0x278` | 0 | second "HOME" handler: strcmp at +`0x6c7` then updates the home ready flags through `f_70008974fc`/f_... | body read (batch main-086) |
| `0x7000cd3fdc` | `0x220` | 0 | handles "TO HOME": compares the argument with strcmp and clears the caller's flag byte through f_... | body read (batch main-086) |
| `0x7000cd41fc` | `0x198` | 0 | enables the away and home pitcher scrollers (SELECT_PITCHER_AWAY_SCROLLER_EX, SELECT_PITCHER_HOME... | body read (batch main-086) |
| `0x7000cd44f0` | `0x10` | 0 | 16-byte forwarder to `f_7000cd4500`, the pitcher panel builder that uses `"ANYWHERE_CHECKMARK"` | body read (batch main-086) |
| `0x7000cd4500` | `0x3f4` | 1 | fills the pitcher panel at +`0xdb0` (PITCHER/NUM_PITCHERS/VIS_PITCHER_INX/PLAYNOW_RATING keys) and... | body read (batch main-086) |
| `0x7000cd49ac` | `0x86c` | 2 | virtual slot 8 of the dd_SelectStarter widget: builds the starter-picker rows and shows the "2500... | body read (batch main-086) |
| `0x7000cd59b0` | `0x2c0` | 0 | three-way dispatcher on `x1` (0, 1, 2) that runs the pitcher-select timer decrement and the to-line... | body read (batch main-086) |
| `0x7000cd671c` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0x306`, the string "SelectStarter" | body read (batch main-086) |
| `0x7000cd674c` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbbc8`) | body read (batch main-086) |
| `0x7000cd687c` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc30`) | body read (batch main-086) |
| `0x7000cd6974` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc70`) | body read (batch main-086) |
| `0x7000cd6994` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbc98`) | body read (batch main-086) |
| `0x7000cd6ac0` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cbd08`) | body read (batch main-086) |
| `0x7000cd6ae0` | `0x35c` | 0 | pregame ready handler: compares flags and launches game moments or a mini season ("PreGameToLaunc... | body read (batch main-086) |
| `0x7000cd6e3c` | `0x70` | 0 | returns 1 when the argument equals "HOME" and the +`0x678` lobby object exists, else 0 | body read (batch main-086) |
| `0x7000cd6eac` | `0x1d4` | 0 | switches the pregame ready state between home and away from a "TO HOME" string compare | body read (batch main-086) |
| `0x7000cd7080` | `0x1ac` | 0 | sets the PGL ready flag chosen by a "HOME" strcmp result | body read (batch main-086) |
| `0x7000cd733c` | `0x390` | 0 | gates on subsystem `0x13`'s mode byte (returns early unless it equals 5) and then updates the prega... | body read (batch main-086) |
| `0x7000cd778c` | `0xac` | 0 | handles a "LEFT" string argument via strcasecmp and dispatches through `f_70008bb440` and `f_7000cda888` | body read (batch main-086) |
| `0x7000cd7a60` | `0x118` | 0 | left-player card paging: guards on the +`0xd0` object's +`0x18c` == 1, then calls `f_700184a1d0` with x... | body read (batch main-086) |
| `0x7000cd7b78` | `0x118` | 0 | right-player card paging: same +`0x18c` guard as the left version, then re-renders through `f_700184`... | body read (batch main-086) |
| `0x7000cd7d70` | `0x94` | 0 | opens the "StadiumSelect" page via `f_700088e520` and builds it with `f_70007de56c`; returns 0 when t... | body read (batch main-086) |
| `0x7000cd7e14` | `0xbc` | 0 | starts the DiamondDynasty nav flow rooted at +`0xfd0` | body read (batch 104) |
| `0x7000cd8320` | `0x10` | 0 | 16-byte forwarder to `f_7000cd8330`, the lineup panel builder that uses `"CAN_SHOW_PITMUG_ARENA"` | body read (batch main-086) |
| `0x7000cd8330` | `0x3ac` | 1 | fills the lineup block at +`0x100` with LINEUP_PLR/VISIBLE_PLR/HILIGHT/POS_CLR/LINEUP_INX rows and... | body read (batch main-086) |
| `0x7000cd86dc` | `0x990` | 1 | virtual slot 8 of the PreGameLineup widget: rebuilds the lineup rows with snprintf and `"^c%d^"` co... | body read (batch main-086) |
| `0x7000cd93b0` | `0x300` | 1 | slot 6 activate of PreGameLineup: base refresh, resolves `"PREGAME_AWAY"`/`"PREGAME_HOME"` and builds... | body read (batch main-086) |
| `0x7000cd96dc` | `0x574` | 0 | "PreGameCheckGameTimeDec": indexes the table at +`0x20c` by `x1` (0..3) and toggles the ready/not-rea... | body read (batch main-086) |
| `0x7000cd9ce0` | `0xbc` | 0 | guards on CoOpLobby state and the Pregame_HomeNotReady view | body read (batch 104) |
| `0x7000cd9d9c` | `0x114` | 0 | slot 7 of the StartingLineup view: clears +`0xe0` and +`0x10c` and releases the row list for the give... | body read (batch main-086) |
| `0x7000cd9eb0` | `0x340` | 7 | formats one lineup row as "%s (%d-%d, %.2f)" (name, wins-losses, rating) using snprintf | body read (batch main-086) |
| `0x7000cda49c` | `0x90` | 3 | opens or refreshes the "PreGameLineup" page via `f_700088e520`/`f_70007de56c`; returns immediately wh... | body read (batch main-086) |
| `0x7000cda52c` | `0x35c` | 3 | sets the pregame ready and not-ready labels for home and away from the lobby state at +`0xc00` | body read (batch main-086) |
| `0x7000cdaed4` | 0xc | 1 | 12-byte forwarder to `f_7000cd9eb0`, the lineup row formatter that uses "%s (%d-%d, %.2f)" | body read (batch main-086) |
| `0x7000cdbb08` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0xc71`, the string "PreGameLineup" | body read (batch main-086) |
| `0x7000cdbb40` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc118`) | body read (batch main-086) |
| `0x7000cdbc70` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc180`) | body read (batch main-086) |
| `0x7000cdbd68` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc1c0`) | body read (batch main-086) |
| `0x7000cdbd88` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc1e8`) | body read (batch main-086) |
| `0x7000cdbe80` | `0x10` | 1 | 16-byte forwarder to `f_7000cdbe90`, the team/player panel builder that uses `"NUM_PLAYERS"` | body read (batch main-086) |
| `0x7000cdbe90` | `0x140` | 1 | fills the team/player block at +`0x940` with TEAM/PLAYER/REASON/TEAM_STR/TEAM_VALID/DATA keys, then... | body read (batch main-086) |
| `0x7000cdc0f0` | `0x70` | 0 | compares the fetched halfword with the byte at +`0xa0` to decide the prev/next player card step ("P... | body read (batch main-086) |
| `0x7000cdc160` | `0x20` | 0 | logs the retired-player message then calls `f_700077b2f0` and `f_700077c534` | body read (batch 104) |
| `0x7000cdc180` | `0x138` | 0 | virtual slot 8 of the Retirement widget: opens a UI data build and rebuilds the retirement rows | body read (batch main-086) |
| `0x7000cdc2f0` | `0x140` | 1 | builds the "Free Agent" retirement row when the player pointer at +`0x98` is non-null; returns othe... | body read (batch main-086) |
| `0x7000cdc430` | `0xac` | 0 | slot 6 activate of Retirement: base refresh, takes the "RetirementView Pool" via `f_700055b900`, th... | body read (batch main-086) |
| `0x7000cdc554` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0xfa9`, the string "Retirement" | body read (batch main-086) |
| `0x7000cdc584` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc2e0`) | body read (batch main-086) |
| `0x7000cdc710` | `0x4d0` | 3 | rebuilds the roster table: zeroes +`0x1d50`, memsets the row buffer, refills rows via `f_7000def868`... | body read (batch main-086) |
| `0x7000cdcbe0` | `0x70` | 0 | compares the fetched halfword with the roster index at +`0x1d50` for the prev/next player card; one... | body read (batch main-086) |
| `0x7000cdcc50` | `0x10` | 0 | 16-byte forwarder to `f_7000cdcc60`, the no-players tab builder that uses `"NO_PLAYERS_TAB"` | body read (batch main-086) |
| `0x7000cdcc60` | `0x100` | 1 | fills the no-players tab block at +`0x3e0` (`0xe0` bytes) with YEAR/ACQUIRED/LEAGUE/NO_PLAYERS_TAB ke... | body read (batch main-086) |
| `0x7000cdcd60` | `0x30c` | 0 | virtual slot 8 of the RosterFoundation widget: opens a UI data build and rebuilds the roster rows | body read (batch main-086) |
| `0x7000cdd0fc` | 0xc | 0 | slot 4 name getter: returns the pointer at +`0xc06`, the string "RosterFoundation" | body read (batch main-086) |
| `0x7000cdd12c` | 0x4 | 0 | deleting destructor slot: tail call to free (slot 1 of vtable `0x70021cc410`) | body read (batch main-086) |
| `0x7000cdd838` | `0x6c` | 0 | reads the PlayerCardPrevPlayer/NextPlayer action state and compares it with the +`0x5c8` field | body read (batch main-087) |
| `0x7000cddd20` | `0xa10` | 1 | SCREAM audio MP3 wave-file setup; reports "s(%d) : ERROR MP3 EXT WAVEFORM -- Bad file interface."... | body read (batch main-087) |
| `0x7000cde870` | `0x750` | 1 | builds a `"%s/%s"` path from fields of the object at `x0` and hands it to the string helpers | body read (batch main-087) |
| `0x7000cdefc0` | `0x10` | 0 | one-line wrapper tail-calling `f_7000cdefd0` (the TOT_ON_ROSTER update) | body read (batch main-087) |
| `0x7000cdefd0` | `0x314` | 1 | vtable slot 538: writes the "PLAYER" row set with ACTIVE_STR/INACTIVE_STR/`MLB_STR`, then tail-call... | body read (batch main-087) |
| `0x7000cdf8e4` | 0xc | 0 | returns the object's own name string at +`0xdfe` ("RosterInfo") | body read (batch main-087) |
| `0x7000cdf914` | 0x4 | 0 | deleting-destructor thunk: tail-calls free | body read (batch main-087) |
| `0x7000ce0440` | `0x80` | 0 | reads the PlayerCardPrevPlayer/NextPlayer action and forwards the result to `f_700076c7e0` and f_70... | body read (batch main-087) |
| `0x7000ce0658` | `0x154` | 0 | guards on byte +`0x738` then logs the pitcher-reset message | body read (batch 104) |
| `0x7000ce09d0` | `0x12c` | 0 | parses numeric string arg with atoi, concatenates with strcat | body read (batch 105) |
| `0x7000ce0d80` | `0x188` | 13 | rebuilds the roster player list when +`0xcc8` is set, showing the "No players" label when the list... | body read (batch main-087) |
| `0x7000ce1c10` | `0x20c` | 1 | sets the text at +`0x760` using the `"(%s)"` format, then refreshes the widget | body read (batch main-087) |
| `0x7000ce1e1c` | `0x1794` | 0 | big handler for the roster edit-player buttons: DoImport/DoExport and RosterViewEditPlayer/Roster... | body read (batch main-087) |
| `0x7000ce3950` | `0x10` | 0 | wrapper tail-calling `f_7000ce3960`, the SHOW_SEASON_STATS_TAB update | body read (batch main-087) |
| `0x7000ce3960` | `0x584` | 1 | vtable slot 539: writes the NUM_PLAYERS/ACTIVE_PLAYER/CUR_ACTIVE_PLR elements, NO_PLAYERS fallbac... | body read (batch main-087) |
| `0x7000ce43c8` | `0x68` | 4 | inits object: memset `0x108` bytes at +`0xbb8`, stores vtable at +0 | body read (batch 105) |
| `0x7000ce47d0` | `0x468` | 0 | compares two name pointers with strcmp, 261 more ops | body read (batch 105) |
| `0x7000ce50cc` | `0x258` | 2 | builds the RosterView player scroller: copies its name and "RosterView Pool" strings and wires th... | body read (batch main-087) |
| `0x7000ce5324` | `0x98` | 2 | vtable slot 7 reset: clears +`0xbb8`/+`0xcc8`/+`0xcd0` and memsets | body read (batch 105) |
| `0x7000ce53bc` | `0x24` | 0 | destructor: calls `f_7000cddcf0` then tail `f_70005b19d0` free | body read (batch 105) |
| `0x7000ce53e0` | 0xc | 0 | returns the name string at +`0xe4e` ("ManageRoster") | body read (batch main-087) |
| `0x7000ce5410` | 0x4 | 0 | deleting-destructor thunk: tail-calls free | body read (batch main-087) |
| `0x7000ce5430` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cc7e8` slot 1) | body read (batch main-087) |
| `0x7000ce5920` | `0xb4` | 0 | PlayerCard rotation-player action: reads +`0xd0` and the +`0x6c0` object, then calls `f_700181a7e8` | body read (batch main-087) |
| `0x7000ce59d4` | `0x78` | 0 | PlayerCard bullpen-player action: reads the action id, calls `f_700076c850`, then `f_7000ce7488` | body read (batch main-087) |
| `0x7000ce6320` | `0x10` | 0 | wrapper tail-calling `f_7000ce6330`, the CURR_TABLE_FOCUS update | body read (batch main-087) |
| `0x7000ce6330` | `0x1dc` | 1 | vtable slot 540: writes the ROT_PLR/BULLPEN_PLR/OPENER_PLR table-focus elements then tail-calls f... | body read (batch main-087) |
| `0x7000ce650c` | `0x3b8` | 0 | vtable slot 8 of the PitchingRotation screen: creates its widgets through `f_7000df0e34`/`f_7000df0a`... | body read (batch main-087) |
| `0x7000ce68c4` | `0x68` | 2 | inits widget: +`0x98`=`0xffff`, memset, calls `f_70008bb440` | body read (batch 105) |
| `0x7000ce7120` | `0x364` | 5 | entry init: memset, stores +`0xa8` from mode `0x1c`, tails `f_70007df4d0` | body read (batch 105) |
| `0x7000ce75f4` | `0x388` | 2 | formats label into buffer with strlen and 225 ops | body read (batch 105) |
| `0x7000ce7c4c` | `0x110` | 2 | memsets `0x200` bytes and formats two strings via `f_70004811f0` | body read (batch 105) |
| `0x7000ce7f54` | `0x24` | 0 | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | body read (batch 105) |
| `0x7000ce7f78` | 0xc | 0 | returns the name string at +`0x976` ("PitchingRotation") | body read (batch main-087) |
| `0x7000ce7fa8` | 0x4 | 0 | deleting-destructor thunk: tail-calls free | body read (batch main-087) |
| `0x7000ce83c4` | `0xac` | 0 | checks the ScheduleExitObject record at `x0`+`0x7e90` (byte +0x2) and runs the exit sequence via f_70... | body read (batch main-087) |
| `0x7000ce8570` | `0x17c` | 0 | compares names with strcmp and formats a float with %.1f | body read (batch 105) |
| `0x7000ce8fb8` | `0x168` | 1 | ScheduleGoToGame / ScheduleGoToCareerGame action: reads the +`0xda8` pointer and schedules the game | body read (batch main-087) |
| `0x7000ce9120` | `0x58` | 0 | compares the argument with "this" via strcasecmp and clears the +`0x4bb` byte | body read (batch main-087) |
| `0x7000ce9178` | `0x144` | 1 | strcasecmp against "this" then parses the relative path with `f_700181a6bc`/`f_70018450e8` and clears... | body read (batch main-087) |
| `0x7000ce92bc` | `0x2e0` | 1 | resume handler: compares against "resume", clears +`0x3788` and +`0x4bc`, then restarts the schedule | body read (batch main-087) |
| `0x7000ce9858` | `0xca8` | 1 | builds the career schedule from the "Spring Training^e^"/"Season"/"Postseason^e^" section names (... | body read (batch main-087) |
| `0x7000cea500` | `0x1ac` | 0 | sets up the "Simulation Input Handler" object and starts the simulation via `f_70006ec4d8` | body read (batch main-087) |
| `0x7000cea6ac` | `0x38` | 0 | looks up "GameInProgress" through `f_70007e1280` and calls `f_7000c0ce28` when the object exists | body read (batch main-087) |
| `0x7000cea6e4` | `0x44` | 0 | looks up "GameInProgress" then calls `f_7000c0b8d0` with a zero index | body read (batch main-087) |
| `0x7000cea728` | `0xa4` | 0 | looks up "GameInProgress" then calls `f_7000c0d1f8`, `f_7000886f2c`, `f_700088717c` and `f_7000887d88` | body read (batch main-087) |
| `0x7000cea7cc` | `0x34` | 0 | finds the "PreGameLineup" child at +`0xf18` and calls `f_7000cd9c50` on it | body read (batch main-087) |
| `0x7000cea908` | `0x94` | 0 | StadiumSelect action: finds the widget with `f_70007de56c` and then calls `f_7000c89700` | body read (batch main-087) |
| `0x7000cea99c` | `0x94` | 0 | StadiumSelect action variant that ends in `f_7000c89f5c` instead of `f_7000c89700` | body read (batch main-087) |
| `0x7000ceaa30` | `0x94` | 0 | StadiumSelect action variant that ends in `f_7000c8ae70`, which logs the lineup indices | body read (batch main-087) |
| `0x7000ceac40` | `0xe0` | 0 | memsets `0x200` bytes then formats via `f_7000490070` | body read (batch 105) |
| `0x7000ceae2c` | `0x6c` | 0 | parses the "true"/number argument with atoi/strcasecmp and stores the flag byte at +`0x3a6c` | body read (batch main-087) |
| `0x7000ceb3c4` | `0x124` | 0 | "Navigation Handler" teardown: clears +`0x4b8`, tests the +`0x318` byte and calls `f_7000ce81e0` then f... | body read (batch main-087) |
| `0x7000cebcc0` | `0x10` | 1 | wrapper tail-calling `f_7000cebcd0`, the BACKGROUND_TYPE update | body read (batch main-087) |
| `0x7000cebcd0` | `0x71c` | 1 | vtable slot 541: writes the HAS_GAME/TEAM_NAME/OPP_NAME/DAY_VALUE header elements then tail-calls... | body read (batch main-087) |
| `0x7000cec588` | `0x5a0` | 3 | builds a coloured `"^c%d^%d"` calendar cell label from the entry flags | body read (batch main-087) |
| `0x7000cecb28` | `0xa84` | 0 | vtable slot 8 of the Schedule screen: constructs the calendar widgets through `f_7000df0e34` and f_... | body read (batch main-087) |
| `0x7000cedcb0` | `0x240` | 2 | resets +`0x379c` view and memsets record via `f_7000ced754` | body read (batch 105) |
| `0x7000cedf14` | `0x124` | 5 | sets the +`0x3790` highlight index with a "Highlight %d" label and refreshes the CalendarList rows... | body read (batch main-087) |
| `0x7000cee400` | `0x90` | 0 | ScheduleGoToGame action: disables menu items 0xf/`0x10`/`0x11` via `f_7001824c18` and clears +`0x4b8` | body read (batch main-087) |
| `0x7000cee490` | `0x800` | 2 | schedule input handler: dispatches the ScheduleToHRDerby / ScheduleToViewTeamsGames / ScheduleToV... | body read (batch main-087) |
| `0x7000ceec90` | `0x54` | 1 | ScheduleExitObject action: finds the object via `f_7000aac4c4`/`f_700089de28` and calls `f_70008a0b00` | body read (batch main-087) |
| `0x7000ceef30` | `0x6d8` | 1 | large list builder: memset then 382 ops filling records | body read (batch 105) |
| `0x7000cef9bc` | `0x12c` | 4 | formats the `"(%d-%d)"` wins-losses line for a schedule row and calls `f_7000cefae8` for the cell text | body read (batch main-087) |
| `0x7000cefae8` | `0x338` | 1 | builds the row labels with the "L: %s" and "W: %s" formats and refreshes the row widgets | body read (batch main-087) |
| `0x7000cefe20` | `0x1ba0` | 1 | fills the season stat tokens (games_remaining, games_back, session_wins, season_wins, ...) for th... | body read (batch main-087) |
| `0x7000cf1a14` | `0x200` | 0 | opens the CareerEnterGameInProgressPrompt dialog and sets the bytes at +`0x3789` and +`0x3789`+`0x2e5`... | body read (batch main-087) |
| `0x7000cf1d8c` | `0x7c` | 0 | CareerEnterGameAtStartPrompt: copies up to `0xff` bytes of prompt text with strncpy then runs f_700... | body read (batch main-087) |
| `0x7000cf2370` | `0x240` | 0 | vtable slot 6 of the Schedule view: allocates and attaches the child widgets via operator new and... | body read (batch main-087) |
| `0x7000cf2784` | `0x24` | 0 | destructor: calls `f_7000c566cc` then tail `f_70005b19d0` free | body read (batch 105) |
| `0x7000cf27a8` | 0xc | 0 | returns the name string at +`0xf92` ("Schedule") | body read (batch main-087) |
| `0x7000cf27d8` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd3a8` slot 1) | body read (batch main-087) |
| `0x7000cf27dc` | `0x248` | 0 | `std::basic_string`-shaped virtual (slot 2): copies the string with strlen and memmove into the cal... | body read (batch main-087) |
| `0x7000cf2a24` | `0x160` | 1 | `std::basic_string`-shaped virtual (slot 3): assign/copy path using strlen and memmove | body read (batch main-087) |
| `0x7000cf2c58` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd420` slot 1) | body read (batch main-087) |
| `0x7000cf2d88` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd488` slot 1) | body read (batch main-087) |
| `0x7000cf2f24` | `0x334` | 3 | stores the viewed-team selection parsed from "leftright"/"updown"/"both" into UserTeam/ViewedTeam... | body read (batch main-087) |
| `0x7000cf3258` | `0x2b4` | 0 | second, larger copy of the leftright/updown/both team-view parser (202 lines, 26-register save set) | body read (batch main-087) |
| `0x7000cf350c` | `0xe4` | 0 | parses the "false" keyword (or a number with atoi) and stores the resulting flag byte | body read (batch main-087) |
| `0x7000cf35f0` | `0x10` | 0 | wrapper tail-calling `f_7000cf3600`, the VIEWED_LEAGUE_STR update | body read (batch main-087) |
| `0x7000cf3600` | `0x188` | 1 | vtable slot 542: writes the VIEWED_ORG_INX/VIEWED_TEAM_INX/YEAR elements then tail-calls `f_7000df`... | body read (batch main-087) |
| `0x7000cf3788` | `0x678` | 1 | builds the schedule screen for the "Season"/"Postseason^e^" modes via `f_7000df0e34` (410 elided ops) | body read (batch main-087) |
| `0x7000cf3e0c` | `0x48` | 1 | lazily allocates +`0x4f8` sub-object with operator new | body read (batch 105) |
| `0x7000cf3e54` | `0x30` | 1 | frees +`0x4f8` sub-object and clears the pointer | body read (batch 105) |
| `0x7000cf3eb4` | `0x128` | 1 | dispatches on the argument (1..3) to set LeftRight/ViewedTeam/ViewedLeague and calls `f_7000cf2f24` | body read (batch main-087) |
| `0x7000cf4184` | `0x228` | 11 | shows or hides the "NextGame" button according to the mode flag returned by `f_7001824b74` | body read (batch main-087) |
| `0x7000cf5094` | `0x15c` | 0 | maps the league name ("triple-a", "double-a", ...) to its index and stores it | body read (batch main-087) |
| `0x7000cf5530` | `0x160` | 1 | handles the CHANGE_TEAM / SET_VIEWED_TEAM / VIEWED_TEAM_UP/DOWN / CHANGE_LEAGUE commands on the +... | body read (batch main-087) |
| `0x7000cf5cf4` | `0x48` | 1 | lazily allocates +`0x6c8` sub-object with operator new | body read (batch 105) |
| `0x7000cf5d3c` | `0x30` | 1 | frees +`0x6c8` sub-object and clears the pointer | body read (batch 105) |
| `0x7000cf5e10` | `0xa8` | 0 | compares arg with +`0x896` using strcasecmp then calls `f_7000cf64f4` | body read (batch 105) |
| `0x7000cf6040` | `0x10` | 0 | wrapper tail-calling `f_7000cf6050`, the WILDCARD_KEY_TAB update | body read (batch main-087) |
| `0x7000cf6050` | `0x1a0` | 1 | vtable slot 543: writes the TEAM_NAME/NUM_TEAMS/TEAM_RANK wildcard-tab elements then tail-calls f... | body read (batch main-087) |
| `0x7000cf61f0` | `0x40` | 1 | inits object: memset `0x51c` bytes and stores vtable pointer | body read (batch 105) |
| `0x7000cf6230` | `0x228` | 0 | vtable slot 6 reset: memsets `0x299` bytes at +`0x318` then rebuilds | body read (batch 105) |
| `0x7000cf64f4` | `0x360` | 4 | formats the label: memset then `f_7000cf690c` with state `0x13` | body read (batch 105) |
| `0x7000cf690c` | `0x154` | 1 | fills a standings row with a `"%s%s"` pair, calling `f_7000cf6854` and the team-strength helpers f_70... | body read (batch main-087) |
| `0x7000cf7058` | `0x24` | 0 | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | body read (batch 105) |
| `0x7000cf707c` | 0xc | 0 | returns the name string at +`0x8a1` ("Standings") | body read (batch main-087) |
| `0x7000cf70ac` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd5f0` slot 1) | body read (batch main-087) |
| `0x7000cf71dc` | `0x114` | 1 | copies name with strncpy then calls `f_700089dea0`/`f_700085c454` | body read (batch 105) |
| `0x7000cf7580` | `0x558` | 0 | appends to a name buffer with strlen/strcat over 373 ops | body read (batch 105) |
| `0x7000cf7ad8` | `0x48` | 0 | bounds-checks the +`0x6c4` index against +`0x6bc` and reads the PlayerCard entry from the +`0x98` array | body read (batch main-087) |
| `0x7000cf7c20` | `0x10` | 0 | wrapper tail-calling `f_7000cf7c30`, the IS_LEAGUE_STATS update | body read (batch main-087) |
| `0x7000cf7c30` | `0x1bc` | 1 | vtable slot 544: writes the PLAYER/CUR_COLUMN/CURR_TAB/IS_LEAGUE_STATS statistics-table elements... | body read (batch main-087) |
| `0x7000cf7e58` | `0xc4` | 0 | vtable slot 6: builds the "StatView Pool" from the TempPoolName pool via `f_700055b900` and stores... | body read (batch main-087) |
| `0x7000cf7f6c` | `0x204` | 0 | vtable slot 8 of the statistics view: sets up its widgets with `f_7000df0e34`/`f_7000df0aa0`/`f_7000df`... | body read (batch main-087) |
| `0x7000cf8bd0` | `0x1e4` | 1 | sorts rows with qsort and builds the list via `f_7000cf83b0` | body read (batch 105) |
| `0x7000cf8db4` | `0x24` | 0 | destructor: calls `f_70007e10f0` then tail `f_70005b19d0` free | body read (batch 105) |
| `0x7000cf8dd8` | 0xc | 0 | returns the name string at +`0xfd8` ("Statistics") | body read (batch main-087) |
| `0x7000cf8e08` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd7b0` slot 1) | body read (batch main-087) |
| `0x7000cf8f50` | `0x10` | 1 | wrapper tail-calling `f_7000cf8f60`, the PLAYER_STAT update | body read (batch main-087) |
| `0x7000cf8f60` | `0x1d4` | 1 | vtable slot 545: writes the PLAYER_STAT/PLACE_STR/TEAM_STAT cells from the +`0xd48`/+`0xd50` tables t... | body read (batch main-087) |
| `0x7000cf9134` | `0x1f8` | 1 | copies source record with strncpy after `f_7000df0e34` setup | body read (batch 105) |
| `0x7000cf9d68` | `0x380` | 1 | virtual init: builds object via `f_7000df0e34` and copies text with strncpy | body read (batch 106) |
| `0x7000cfa0e8` | `0x50` | 2 | constructor: stores vtable at +0x0 and memsets `0x231` bytes | body read (batch 106) |
| `0x7000cfa138` | 0x4 | 2 | vtable slot 0: tail-calls `f_70007e10f0`, the widget constructor (TeamRankings view) | body read (batch main-087) |
| `0x7000cfa13c` | `0x24` | 0 | destructor: calls `f_7000cfa138` then frees object | body read (batch 106) |
| `0x7000cfa160` | `0x2b0` | 0 | vtable slot 6: allocates the m_pppViewData[i][j] table with operator new[] and reports failures w... | body read (batch main-087) |
| `0x7000cfa410` | `0x750` | 1 | fills the team-rankings rows with `"T-%s"` team labels and the rotation-angle text (443 elided ops) | body read (batch main-087) |
| `0x7000cfacdc` | `0x2c` | 1 | indexes a 34-entry table at +`0xa40` and tail-calls `f_7000baf364` with the entry, or falls back to t... | body read (batch main-087) |
| `0x7000cfad08` | `0x4b4` | 1 | builds one team-rankings row (`x1` = column, `x2` = value) with the "EMPTY" fallback, starting with f... | body read (batch main-087) |
| `0x7000cfb1bc` | `0x4b4` | 1 | second identical copy of the preceding team-rankings row builder (same 398 lines, same "EMPTY" fa... | body read (batch main-087) |
| `0x7000cfb670` | 0xc | 0 | returns the name string at +`0x405` ("TeamRankings") | body read (batch main-087) |
| `0x7000cfb6a0` | 0x4 | 0 | deleting-destructor thunk: tail-calls free (vtable `0x70021cd8c8` slot 1) | body read (batch main-087) |
| `0x7000cfbb98` | `0x128` | 0 | strcmp against string at +`0x31c` then calls `f_7000d02640` | body read (batch 106) |
| `0x7000cfbcc0` | `0x2e0` | 0 | rebuilds the player list behind +`0x7b8`: zeroes +`0x51e0`/+`0x51e8`, writes "^c%d^" rows and "No playe... | body read (batch main-087) |
| `0x7000cfbfa0` | `0x39c` | 0 | trade-scroller setter: compares the argument with "MakeTradeScroller_OtherGuy"/"MakeTradeScroller... | body read (batch main-087) |
| `0x7000cfc33c` | `0xb4` | 0 | strcmp at +`0x31c` then formats label via `f_7000d04140` | body read (batch 106) |
| `0x7000cfc3f0` | `0x318` | 0 | handles the "eSetupPartyMatch" command: rebuilds the trade lists via `f_7000cffca0`/`f_7000d02710` | body read (batch main-087) |
| `0x7000cfc708` | `0x108` | 0 | guards byte +`0xad`, memsets buffer, builds EMPTY label | body read (batch 106) |
| `0x7000cfc810` | `0x354` | 0 | party-match setup: atoi parses the argument, then `f_7000cf3e84`/`f_7000cf5690`/`f_7000cf5810` run the... | body read (batch main-087) |
| `0x7000cfcb80` | `0x174` | 0 | rebuilds the trade partner list (MakeTradeScroller_OtherGuy) after `f_7000663d54` succeeds, zeroing... | body read (batch main-087) |
| `0x7000cfccf4` | `0x16c` | 0 | refills the visible player rows at +`0x7b8` and stores the row count at +`0x7b4` | body read (batch main-087) |
| `0x7000cfce60` | `0x294` | 0 | parses string arg with atoi and memmoves a token | body read (batch 106) |
| `0x7000cfd0f4` | `0xa0` | 1 | checks `f_70006ef4a0` then emits No players message | body read (batch 106) |
| `0x7000cfd194` | `0x248` | 0 | parses string argument with atoi and memmoves a token | body read (batch 106) |
| `0x7000cfd3dc` | `0xf4` | 1 | guards +`0xad` and formats EMPTY label for empty list | body read (batch 106) |
| `0x7000cfd4d0` | `0x144` | 0 | gates on the +`0xad` byte, looks up UI nodes `0x1f` and `0x26`, then runs the decline-trade confirmatio... | body read (batch main-088) |
| `0x7000cfd614` | `0x2c8` | 0 | resolves the offered/left/right player-card key strings into a database_index and formats the car... | body read (batch main-088) |
| `0x7000cfd8f0` | `0x310` | 0 | walks the TRADES table at +`0x30170` reading the prop_org and decOrg fields of each trade | body read (batch main-088) |
| `0x7000cfdc00` | `0x488` | 0 | builds the trade list rows for the table at +`0x30170` and stores the row count at +0xc | body read (batch main-088) |
| `0x7000cfe0b0` | `0x44` | 0 | atoi of string parameter, 0 when absent | body read (batch 106) |
| `0x7000cfe0f4` | `0xcc` | 0 | parses the Trade.vcount string with atoi, then refreshes the trade player lists and salaries | body read (batch main-088) |
| `0x7000cfe1c0` | `0x24c` | 0 | rebuilds one trade row at +`0x30170` and the +`0x5234` side table, re-parsing values with atoi | body read (batch main-088) |
| `0x7000cfe40c` | `0xa4` | 0 | trade screen: formats %.2fM and reads total_trade_suggestions | body read (batch 106) |
| `0x7000cfe4b0` | `0x1f0` | 0 | fills a trade panel row: builds the row via `f_7000d028d0` and formats a `"%.2fM"` amount with snprintf | body read (batch main-088) |
| `0x7000cfe868` | `0x1c` | 0 | invokes menu action TradeDetails_Exit with argument 2 | body read (batch 106) |
| `0x7000cfe8e0` | `0x250` | 0 | matches the widget key at `x1`+`0x31c` with strcmp, resolves it with `f_70008bb110` and formats the "^c... | body read (batch main-088) |
| `0x7000cfeb30` | `0x120` | 0 | resolves a trade entry's asking or offered player database_index from a widget key, after clearin... | body read (batch main-088) |
| `0x7000cfec50` | `0x3a0` | 1 | clears `0x200`-byte buffer and rebuilds list from +`0x4c` | body read (batch 106) |
| `0x7000cfeff0` | `0x35c` | 1 | clears `0x200`-byte buffer, rebuilds list from +`0x4c` | body read (batch 106) |
| `0x7000cffca0` | `0x1f0` | 5 | formats a colour-tagged `"^c%d^"` label for a row index, guarded by a bound check on `x1`+1 | body read (batch main-088) |
| `0x7000cffe90` | `0x23c` | 11 | sorts and rebuilds player list using qsort | body read (batch 106) |

</details>
<details>
<summary><code>0x7000d00000</code> – <code>0x7000d3ffff</code> · 204 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000d000cc` | `0x484` | 1 | dispatches the TradeDetails_Exit action: switches on argument 1..5 and runs the matching row update | body read (batch main-088) |
| `0x7000d00550` | `0x440` | 13 | formats a salary amount into `"%.2fM"` text using a `0x423f`-packed float constant; 13 callers | body read (batch main-088) |
| `0x7000d00990` | `0x370` | 2 | builds one trade suggestion row: money text via `f_7000d00550`, budget check via `f_7000d03260`, "^c%... | body read (batch main-088) |
| `0x7000d00d00` | `0x10` | 0 | tail-call thunk into the POS_SEEKING_TAB build method at `f_7000d00d10` | body read (batch main-088) |
| `0x7000d00d10` | `0x6f4` | 1 | POS_SEEKING_TAB build method: fills the NUM_PLRS_L/R, PLAYER_L/R and SELECTED_INX model fields, t... | body read (batch main-088) |
| `0x7000d01404` | `0x123c` | 0 | MakeTrade widget render method: writes Trade[%d].trade_budget_delta and draws the "x %.2f" and "T... | body read (batch main-088) |
| `0x7000d02710` | `0x1c0` | 7 | appends label with strcat then calls UI helpers `f_70007807a4` and `f_7000780878` | body read (batch 106) |
| `0x7000d028d0` | `0x400` | 2 | loads one trade row from the database: prop/dec org, num_offering, num_asking and the offered pla... | body read (batch main-088) |
| `0x7000d02cd0` | `0x130` | 4 | builds the MakeTradeScroller ME and OtherGuy scroll widgets for the trade screen | body read (batch main-088) |
| `0x7000d02e00` | `0x460` | 4 | fills the trade's asking and offering player lists at +`0x30174` with database_index values read fr... | body read (batch main-088) |
| `0x7000d03260` | `0x640` | 4 | recomputes asking_total_salary, offering_total_salary and the offering_available_budget, allocati... | body read (batch main-088) |
| `0x7000d038a0` | `0x12c` | 1 | TransactionHandbook page constructor reading +`0x30000` region and +`0xdb8` | body read (batch 106) |
| `0x7000d039cc` | `0x94` | 0 | virtual activate: allocates via operator new and shows No players | body read (batch 106) |
| `0x7000d03a60` | `0x2e4` | 4 | refreshes a trade scroller after checking the counter at +`0xe70`, then rebuilds scrollers and the... | body read (batch main-088) |
| `0x7000d03d44` | `0xcc` | 0 | MakeTrade vtable slot 7: on the sign bit of `x1`, releases the TRADES table object at +`0x30188` and... | body read (batch main-088) |
| `0x7000d03e10` | `0x330` | 3 | renders a trade row tagged with `"^c%d^"`, taking the money text from `f_7000d00550` | body read (batch main-088) |
| `0x7000d04140` | `0x6b0` | 1 | renders a table of trade rows for indices 0..10: recomputes the budget and formats each `"^c%d^"` t... | body read (batch main-088) |
| `0x7000d047f0` | `0x890` | 4 | sorts the trade player list with qsort by overall/potential and refreshes the salary text via f_7... | body read (batch main-088) |
| `0x7000d05080` | `0x77c` | 3 | saves the trade suggestion state: strncpy of franchise_id, calendar_date and trade_accepted into... | body read (batch main-088) |
| `0x7000d057fc` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees object | body read (batch 106) |
| `0x7000d05820` | 0xc | 0 | returns the name pointer at +`0x48f` of the MakeTrade widget | body read (batch main-088) |
| `0x7000d05850` | 0x4 | 0 | vtable slot 1 of `0x70021cdcc8`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d05980` | 0x4 | 0 | vtable slot 1 of `0x70021cdd30`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d059c0` | `0x10` | 1 | tail-call link into the HAS_INTERESTED_TEAM tab builder `f_7000d059d0` | body read (batch main-088) |
| `0x7000d059d0` | `0x2f0` | 1 | HAS_INTERESTED_TEAM build method: sets VIEWED_POS_STR, TEAM_RANK_POS, PLYR_OFFR_STATUS and POS_SE... | body read (batch main-088) |
| `0x7000d05cc4` | `0xbc` | 1 | appends a " - %s" line to the trading block, bumping the +`0x2868` counter and writing +`0x28a8` | body read (batch main-088) |
| `0x7000d05d80` | `0x148` | 0 | case-insensitive compare of argument against string at +`0x896` | body read (batch 106) |
| `0x7000d05ec8` | `0x114` | 0 | case-insensitive match of the key at `x1`+`0x896` (strcasecmp) before appending the trading-block " -... | body read (batch main-088) |
| `0x7000d061b4` | `0x22c` | 0 | UpdateTradingBlock render method: opens with `f_7000df0e34`, emits rows and closes with `f_7000df0ed0` | body read (batch main-088) |
| `0x7000d063e0` | `0x48` | 1 | constructor: stores base vtable and memsets `0x141` bytes at +`0x28ac` | body read (batch 106) |
| `0x7000d06428` | `0x24` | 0 | destructor: calls `f_7000d05cc0` then frees object | body read (batch 106) |
| `0x7000d0647c` | `0x34` | 0 | vtable slot 7: calls the players_on_trade_block text builder `f_7000d064b0` then tail-calls f_70007... | body read (batch main-088) |
| `0x7000d064b0` | `0x950` | 1 | builds the trading-block text at +`0x29e9` by sprintf/strcat of num_players, players_added and play... | body read (batch main-088) |
| `0x7000d06e00` | `0x144` | 4 | resets the trading-block UI: reads the +`0x2868` index, adds 1 and calls the UTB_AllReset helpers | body read (batch main-088) |
| `0x7000d06f44` | `0x188` | 1 | formats %d%s label after AMATEUR_DRAFT lookup | body read (batch 106) |
| `0x7000d0726c` | `0xc8` | 0 | atoi parameter then updates selection via `f_7000ab13a8` | body read (batch 106) |
| `0x7000d07334` | `0x94` | 0 | atoi parameter then rebuilds list via `f_7000d07fd0` | body read (batch 106) |
| `0x7000d075bc` | `0xa8` | 0 | steps the player card cursor at +`0x28a8` into the `0x1308`-byte array at +`0x3098` and calls the Playe... | body read (batch main-088) |
| `0x7000d07688` | `0xd8` | 0 | builds %s %d label from +`0x3098` record | body read (batch 106) |
| `0x7000d07760` | `0x68c` | 0 | ViewTradingBlock render method: opens with `f_7000df0e34` and formats the "%s %s" team and player l... | body read (batch main-088) |
| `0x7000d07e5c` | `0x24` | 0 | destructor: calls `f_7000d05cc0` then frees object | body read (batch 106) |
| `0x7000d084c0` | `0x270` | 2 | clears +`0x3080` and reinitialises `0x28b0` buffer | body read (batch 106) |
| `0x7000d08730` | `0x50` | 0 | virtual teardown: frees +`0x3098` buffer and zeroes +`0x3080` | body read (batch 106) |
| `0x7000d08780` | `0x110` | 1 | formats and strcat-appends text into a buffer | body read (batch 106) |
| `0x7000d089e8` | 0xc | 0 | returns the name pointer at +`0x267` of the UpdateTradingBlock object | body read (batch main-088) |
| `0x7000d08a18` | 0xc | 0 | returns the name pointer at +`0xe8` of the ViewTradingBlock object | body read (batch main-088) |
| `0x7000d08a48` | 0x4 | 0 | vtable slot 1 of `0x70021cdfc0`: frees the object at `x0` with a tail call to free | body read (batch main-088) |
| `0x7000d08b78` | 0x4 | 0 | vtable slot 1 of `0x70021ce028`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d08d24` | `0xa0` | 0 | parses index with atoi then sets selection via `f_7000cf43ac` | body read (batch 106) |
| `0x7000d08dc4` | `0x9c` | 0 | parses index with atoi then refreshes via `f_7000d09880` | body read (batch 106) |
| `0x7000d08e60` | `0x10` | 0 | tail-call link into the NUM_TRANSACTIONS build method at `f_7000d08e70` | body read (batch main-088) |
| `0x7000d08e70` | `0x134` | 1 | NUM_TRANSACTIONS build method: sets DESCRIPTION, DATE and NUM_LINES model fields, then tail-calls... | body read (batch main-088) |
| `0x7000d08fa4` | `0x20c` | 0 | CompletedTransactions render method: opens rows with `f_7000df0e34` and shows the EMPTY placeholder... | body read (batch main-088) |
| `0x7000d091b0` | `0x63c` | 3 | lays out completed-transaction rows: clears the +`0xa4` count, walks the +`0xa8` list and formats the... | body read (batch main-088) |
| `0x7000d09858` | `0x28` | 0 | destructor: calls `f_7000d09854` then frees object | body read (batch 106) |
| `0x7000d09b5c` | 0xc | 0 | returns the name pointer at +`0xd2` of the CompletedTransactions object | body read (batch main-088) |
| `0x7000d09b8c` | 0x4 | 0 | vtable slot 1 of `0x70021ce140`: frees the object at `x0` with a tail call to free | body read (batch main-088) |
| `0x7000d09cbc` | `0x34` | 0 | opens PlayerCard for object `0xd06` via `f_70004d76d0` | body read (batch 106) |
| `0x7000d09fe8` | `0x8c` | 0 | maps the string at `x1`+`0x3a0` to the COLLEGE or COMBINE case with strcasecmp, then calls `f_70007aa010` | body read (batch main-088) |
| `0x7000d0a1dc` | `0x4c` | 0 | tests the PACKAGE_SHOW flag via `f_7000aa56c0` and then queries the widget field at +`0x427` | body read (batch main-088) |
| `0x7000d0a560` | `0x10` | 0 | tail-call link into the NUM_AVAILABLE_BOOST_ATTRIBUTES build method at `f_7000d0a570` | body read (batch main-088) |
| `0x7000d0a570` | `0x4b4` | 1 | NUM_AVAILABLE_BOOST_ATTRIBUTES build method: writes double constants at +`0x64` and stores `x8` at +0... | body read (batch main-088) |
| `0x7000d0aa24` | `0x5c` | 0 | saves inventory: logs SaveUserInventory START and walks +`0x16cf0` | body read (batch 106) |
| `0x7000d0aa80` | `0x2a0` | 0 | builds the missions_progress save string, appending each completed mission id with snprintf and m... | body read (batch main-088) |
| `0x7000d0ad20` | `0x824` | 0 | RttSHomeMain render method: walks the PM_DATA package list and formats item values with `",00%d"` | body read (batch main-088) |
| `0x7000d0b660` | `0xac` | 1 | strncpy into vector at +`0x16cf8` indexed by byte argument | body read (batch 106) |
| `0x7000d0b70c` | `0x60` | 1 | copies `x2` bytes into vector element at +`0x16cf8` | body read (batch 106) |
| `0x7000d0b8b0` | `0x50` | 0 | virtual destructor freeing vector at +`0x16cf8`, sets vtable | body read (batch 106) |
| `0x7000d0b900` | 0xc | 0 | returns the name pointer at +`0xd60` of the RttSHomeMain object | body read (batch main-088) |
| `0x7000d0b930` | 0x4 | 0 | vtable slot 1 of `0x70021ce440`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d0ba60` | 0x4 | 0 | vtable slot 1 of the basic_string-like container at `0x70021ce4a8`: frees `x0` via free | body read (batch main-088) |
| `0x7000d0bee0` | `0x10` | 0 | tail-call link into the SPAN_START build method at `f_7000d0bef0` | body read (batch main-088) |
| `0x7000d0bef0` | `0xfc` | 1 | SPAN_START build method: wires the SPAN_START/SPAN_END and STAT_NAME/STAT_VAL model strings at +0... | body read (batch main-088) |
| `0x7000d0c0a0` | `0x19c` | 0 | RetirementMain render method: brackets the view with `f_7000df0e34` and emits its rows | body read (batch main-088) |
| `0x7000d0c2a0` | `0x304` | 1 | fills object from `0xd06` lookup at +`0x760` with strncpy | body read (batch 106) |
| `0x7000d0c5a4` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees object | body read (batch 106) |
| `0x7000d0c5c8` | 0xc | 0 | returns the name pointer at +`0xbdc` of the RetirementMain object | body read (batch main-088) |
| `0x7000d0c5f8` | 0x4 | 0 | vtable slot 1 of `0x70021ce5a0`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d0c890` | `0x10` | 0 | tail-call link into the FIELD_TEXTURE_TAB build method at `f_7000d0c8a0` | body read (batch main-088) |
| `0x7000d0c8a0` | `0x88` | 1 | FIELD_TEXTURE_TAB build method: sets the +`0xf50`/+`0xf60` model pointers and tail-calls `f_7000df0950` | body read (batch main-088) |
| `0x7000d0c928` | `0x17c` | 0 | TeamSelect_Career render method: opens with `f_7000df0e34` and emits the home and away team slots | body read (batch main-088) |
| `0x7000d0cae4` | `0x24` | 0 | destructor: calls `f_7000d0cae0` then frees object | body read (batch 106) |
| `0x7000d0ccd8` | 0xc | 0 | returns the name pointer at +`0xfe6` of the TeamSelect_Career object | body read (batch main-088) |
| `0x7000d0cd08` | 0x4 | 0 | vtable slot 1 of `0x70021ce6f0`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d0ce60` | `0x10` | 1 | tail-call link into the NEGOT_OPTION_STR_TAB build method at `f_7000d0ce70` | body read (batch main-088) |
| `0x7000d0ce70` | `0x39c` | 1 | NEGOT_OPTION_STR_TAB build method: fills the O_NUM, O_ORG and O_CONTRACT_LEN fields, then tail-ca... | body read (batch main-088) |
| `0x7000d0d20c` | `0xf8` | 3 | formats a value with snprintf and `std::to_string` | body read (batch 106) |
| `0x7000d0d304` | `0x64` | 0 | clears `0x300` bytes at +`0x98` then calls `f_700043b308` | body read (batch 106) |
| `0x7000d0d44c` | `0x50` | 0 | atoi parameter, returns 1 unless value equals 1 | body read (batch 106) |
| `0x7000d0d5c8` | `0x240` | 0 | ContractOffers render method: opens with `f_7000df0e34` and lists the contract offer rows | body read (batch main-088) |
| `0x7000d0d808` | `0x3c` | 1 | constructor: sets vtable from +`0xf98` and memsets `0x300` | body read (batch 106) |
| `0x7000d0de30` | `0x608` | 0 | builds the contract-offer rows: formats the `"%d-%d"` record from the offer table at +`0xf80` | body read (batch main-088) |
| `0x7000d0e438` | `0x78` | 0 | converts +`0x1c8` value into %d.%d string via `f_7000d0edec` | body read (batch 106) |
| `0x7000d0e4b0` | `0xac` | 0 | checks mode `0x13` equals 4 then formats %d.%d string | body read (batch 106) |
| `0x7000d0ecd4` | `0x98` | 1 | constructor: clears +`0x1b8`, initialises and formats a string | body read (batch 106) |
| `0x7000d0ed6c` | `0x80` | 0 | runs the ContractSigning_ShowSigExit action: reads the offer id at +`0xf80` and calls `f_7000439430`... | body read (batch main-088) |
| `0x7000d0edec` | `0x138` | 7 | formats the contract record text: ints at +`0x1c8` and +`0x1cc` turned into text and snprintf'ed as "... | body read (batch main-088) |
| `0x7000d0ef24` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees object | body read (batch 106) |
| `0x7000d0ef48` | 0xc | 0 | returns the name pointer at +`0xb63` of the ContractOffers object | body read (batch main-088) |
| `0x7000d0ef7c` | `0x24` | 0 | destructor: calls `f_70007e10f0` then frees object | body read (batch 106) |
| `0x7000d0efa0` | 0xc | 0 | returns the name pointer at +`0x20d` of the ContractSigning object | body read (batch main-088) |
| `0x7000d0efd0` | 0x4 | 0 | vtable slot 1 of `0x70021cea08`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d0f100` | 0x4 | 0 | vtable slot 1 of `0x70021cea70`: frees the object at `x0` with a tail call to free | body read (batch main-088) |
| `0x7000d0f230` | 0x4 | 0 | vtable slot 1 of `0x70021cead8`: frees the object at `x0` by tail-calling free | body read (batch main-088) |
| `0x7000d0f250` | `0x2910` | 1 | large list builder allocating entries with operator new | body read (batch 106) |
| `0x7000d11b70` | `0x10` | 1 | tail-call link into the CS_STAT_HEADER build method at `f_7000d11b80` | body read (batch main-088) |
| `0x7000d11b80` | `0x2d4` | 1 | CS_STAT_HEADER build method: writes the YEAR_STR/LEAGUE_STR/STAT header columns into the +`0x18` mo... | body read (batch main-088) |
| `0x7000d12140` | `0x6d8` | 1 | parses and validates a key with strcmp and `f_70008bb200` | body read (batch 106) |
| `0x7000d128b8` | `0x98` | 1 | constructor: allocates `0xa6a`-byte buffer and stores at +`0xb4c` | body read (batch 106) |
| `0x7000d12950` | `0x80` | 1 | destructor-like teardown freeing member and calling `f_70007e10f0` | body read (batch 106) |
| `0x7000d129d0` | `0x24` | 0 | destroying destructor: calls `f_7000d12950` then frees | body read (batch 106) |
| `0x7000d12bb8` | `0x8f0` | 0 | LockerRoom render method: opens with `f_7000df0e34` and emits the locker room rows via `f_7000d11e54`... | body read (batch main-088) |
| `0x7000d13b60` | `0x7f8` | 2 | rebuilds string list from +`0x9a8` using strncpy and EMPTY | body read (batch 106) |
| `0x7000d1435c` | 0xc | 0 | returns the name pointer at +`0xeb6` of the LockerRoom object | body read (batch main-088) |
| `0x7000d1438c` | `0x14` | 1 | libstdc++ vector length_error path for the container at +`0x4c0`, then tail-calls `f_7000d143a0` | body read (batch main-088) |
| `0x7000d143a0` | `0x14` | 2 | the same vector length_error path at +`0x4c0`, ending in operator delete via `f_7000d143b4` | body read (batch main-088) |
| `0x7000d143b4` | 0x4 | 1 | vtable slot 1 of the vector class: the operator delete tail that frees `x0` | body read (batch main-088) |
| `0x7000d144e4` | `0x78` | 1 | creates helper object for +`0x610` slot via operator new | body read (batch 106) |
| `0x7000d14594` | `0x30` | 1 | constructor setting vtable via `f_70004ef294` (Help) | body read (batch 106) |
| `0x7000d145c8` | `0x28` | 0 | destructor: calls `f_7000d145c4` then frees object | body read (batch 106) |
| `0x7000d145f0` | `0xcac` | 0 | TEAMSELECT_CONTROLLER_NSW action: resolves the GAMEMODESMAIN/AROUNDTHELEAGUEMAIN names and builds... | body read (batch main-088) |
| `0x7000d15448` | `0x60` | 1 | releases the SimCrowdSound object at +`0x258`, clears the pointer and rebuilds it via `f_7000d1529c` | body read (batch main-088) |
| `0x7000d155fc` | `0x1cc` | 0 | loads the stadium audio banks: STADIUMSFX.MRK/.TBL/.SKX and YELLS.TBL through the audio marker pool | body read (batch main-088) |
| `0x7000d157c8` | `0x14` | 0 | forwards the MLBAudio object at +`0xfc0` to `f_70003e97f4` after storing `x8` at +0x8 of `x2` | body read (batch main-088) |
| `0x7000d157dc` | `0x40` | 0 | tests the +`0x64` and +`0x4a00` flags and tail-calls the SCREAM helper `f_7001aa2720` with 0.0f or -1.0f | body read (batch main-088) |
| `0x7000d159d8` | `0xe4` | 0 | handles codes `0xb1` and `0xb2` for manual fade | body read (batch 106) |
| `0x7000d15abc` | `0x84` | 0 | handles request type 2 at +0x4, logs manual fade | body read (batch 106) |
| `0x7000d15b40` | `0x84` | 0 | handles type 6 at +0x0: issues manual stop | body read (batch 106) |
| `0x7000d15bc4` | `0x17c` | 0 | handles event `0x10e` and logs fade transition | body read (batch 106) |
| `0x7000d15d40` | `0x314` | 0 | YellsFirstIDs action: loads id `0x1c` and the +`0x68` argument into the +`0x2cd1` marker table | body read (batch main-088) |
| `0x7000d16058` | `0x108` | 1 | loads the crowd-reaction audio marker set ("REACT") through the audio marker pool | body read (batch main-089) |
| `0x7000d16160` | `0xf0` | 0 | vtable slot 5 of the post-game audio class: checks byte +`0x2cd1` then refreshes the "YellsFirstIDs... | body read (batch main-089) |
| `0x7000d164f8` | `0x34` | 1 | allocates `0x790`-byte object and stores it at +`0x618` | body read (batch 106) |
| `0x7000d1652c` | `0x3c` | 1 | frees the object at +`0x618` after calling `f_7000d168a8` | body read (batch 106) |
| `0x7000d16640` | `0x268` | 2 | constructor: zeroes `0x780` bytes and clears +`0x780` and +`0x784` | body read (batch 106) |
| `0x7000d1acfc` | `0x1c0` | 1 | builds a custom-camera file name `"CustomCams_%d.cam"` into a `0x100`-byte stack path and loads it | body read (batch main-089) |
| `0x7000d1aebc` | `0x27c` | 1 | longer custom-camera loader: fills the `0x100`-byte path from `"CustomCams_%d.cam"` and opens the cam... | body read (batch main-089) |
| `0x7000d1b138` | `0x104` | 1 | indexes the 64-byte table at +`0xc58`, reads its +0x8 int and formats the "Custom %d" camera label | body read (batch main-089) |
| `0x7000d1b23c` | `0x2a4` | 3 | switches on a camera-preset index and copies the matching "Pitcher Center"/"Pitcher Wide"/"Outfie... | body read (batch main-089) |
| `0x7000d1b51c` | `0x354` | 3 | allocates sub-object with operator new, zeroes +`0xc4` and +`0xcc` | body read (batch 106) |
| `0x7000d1b8d8` | `0x22c` | 4 | destructor: frees members at +`0x78` and +`0x28` | body read (batch 106) |
| `0x7000d1bb04` | `0x24` | 0 | destroying destructor: calls `f_7000d1b8d8` then frees | body read (batch 106) |
| `0x7000d1bb28` | `0x2b4` | 2 | virtual reset: resets `f_7001671588` handle and zeroes counters | body read (batch 106) |
| `0x7000d1bf44` | `0x290` | 0 | compares event range then logs working ring | body read (batch 106) |
| `0x7000d1c3ac` | `0xb4` | 1 | virtual update: resets pitch state and logs no pitches thrown | body read (batch 106) |
| `0x7000d1d610` | `0x2ac` | 1 | memsets `0x11c` bytes at +`0xa90` to `0xff`, clears +`0x94`/+`0xb8` | body read (batch 107) |
| `0x7000d1f938` | `0x60` | 3 | guards the +`0x1169` flag then calls `f_7000a166f0` (reward_item_id) | body read (batch 107) |
| `0x7000d21114` | `0xc4` | 7 | writes an item's JSON fields: type_id from +0x8, rarity_id from +0xc, then name, quantity and is_new | body read (batch main-089) |
| `0x7000d211d8` | `0x150` | 7 | reader counterpart: parses type_id, rarity_id, name and is_new into +0x8 of two output objects | body read (batch main-089) |
| `0x7000d21430` | `0x768` | 1 | deserialises one item template: description, texture_name, gender_restriction, slot_count, pitch_... | body read (batch main-089) |
| `0x7000d22030` | `0x604` | 0 | item-template vtable slot 2: serialises the template starting with `f_7000d21114`; the attribute_ca... | body read (batch main-089) |
| `0x7000d22690` | `0x340` | 1 | reads a second item-template flavour from JSON: description, texture_name, brand_id and the bonus... | body read (batch main-089) |
| `0x7000d22ad0` | `0x214` | 0 | bonus-item serialiser: writes brand_id and formats `"bonus_%d_name"`/`"bonus_%d_short_name"` for each... | body read (batch main-089) |
| `0x7000d22da0` | `0x3c8` | 1 | reads an item template whose extra keys are series_id and behavior/behavior2/behavior3 | body read (batch main-089) |
| `0x7000d23330` | `0x29c` | 0 | perk serialiser: writes category, is_pitcher_perk, vs_cpu_mode, pvp_mode and the per-index "attri... | body read (batch main-089) |
| `0x7000d23774` | `0x444` | 1 | reads an equipment-style template: style_name, texture_name, is_official, brand_id and slot_type_id | body read (batch main-089) |
| `0x7000d23c90` | `0xd8` | 1 | builds a basic_string from a name-table entry via strlen/memmove | body read (batch 107) |
| `0x7000d23eb0` | `0x414` | 0 | style serialiser: writes style_name, texture_name, is_official, has_item and brand_id | body read (batch main-089) |
| `0x7000d2443c` | `0x15c` | 1 | reads an unlock template: unlock_id, unlock_id2, category_id, sub_category_id and description | body read (batch main-089) |
| `0x7000d24688` | `0xdc` | 0 | unlock serialiser: writes the +`0x38` and +`0x3c` ints as unlock_id and unlock_id2 | body read (batch main-089) |
| `0x7000d24764` | `0x8c` | 1 | zeroes the +`0x10`/+`0x28` fields then builds an order/name/short_name entry and tails `f_7000a63c90` | body read (batch main-089) |
| `0x7000d24afc` | `0x228` | 1 | saves the item-template table: logs "SaveItemTemplates START", writes each template, logs END | body read (batch main-089) |
| `0x7000d24d24` | `0x2ec` | 5 | saves the user inventory: logs "SaveUserInventory START", writes the items list and the INV id | body read (batch main-089) |
| `0x7000d25010` | `0x380` | 2 | saves one inventory item: reads the list at +`0xa0`, calls the +`0x30` setter and writes quantity and... | body read (batch main-089) |
| `0x7000d25780` | `0xf0` | 22 | builds the `"INV_%lu"` save name (or INV_ANON) for the current user and loads that inventory; 22 ca... | body read (batch main-089) |
| `0x7000d259bc` | `0x2e8` | 1 | parses inventory JSON via `f_7000d25f90`, logs the parse-failure string | body read (batch 107) |
| `0x7000d25ca4` | `0x2e8` | 1 | parses quantity/items JSON via `f_7000d25010`, logs parse failure | body read (batch 107) |
| `0x7000d25f90` | `0xf14` | 1 | loads the item database from JSON: info, version, brands/brand, rarities/rarity and the partnersh... | body read (batch main-089) |
| `0x7000d26f40` | `0x150` | 2 | looks up an id in vector +`0xe0` with wmemchr, throws on miss | body read (batch 107) |
| `0x7000d2a1c0` | `0x140` | 6 | copies a string element (inline or heap) and calls `f_7000d2a300` | body read (batch 107) |
| `0x7000d2a4b0` | `0x168` | 1 | builds a sorted vector copy via `f_7000d2a618` then `f_7000d2a62c` | body read (batch 107) |
| `0x7000d2a618` | `0x14` | 1 | `std::vector` length_error path on the +`0x4c0` vector, then tails `f_7000d2a62c` | body read (batch main-089) |
| `0x7000d2a62c` | `0x14` | 2 | second `std::vector` length_error guard on the +`0x4c0` vector; tails the continuation `f_7000d2a640` | body read (batch main-089) |
| `0x7000d2a68c` | `0x114` | 1 | reads a kit template: description, texture_name, group_luid, kit_id and category_id | body read (batch main-089) |
| `0x7000d2a850` | `0xb4` | 0 | kit serialiser: writes has_item, group_luid, kit_id and category_id via `f_7000a6501c`/`f_7000a65090` | body read (batch main-089) |
| `0x7000d2a904` | `0x5c` | 1 | builds descriptor from +`0x258` for supported_archetypes, calls `f_70008e5760` | body read (batch 107) |
| `0x7000d2a960` | `0x3b8` | 1 | reads a pitch template: pitch_id, supported_archetypes, first_choice_boost and second_choice_boost | body read (batch main-089) |
| `0x7000d2adec` | `0x6c` | 0 | pitch serialiser: writes pitch_id and texture_name, but only when the base writer `f_7000d21114` su... | body read (batch main-089) |
| `0x7000d2af9c` | `0x7c` | 0 | copies the dialog scene path `"$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd"`, allocates `0x68` bytes... | body read (batch main-089) |
| `0x7000d2b7a4` | `0x4c` | 1 | checks menu byte +`0x170` then calls `f_70004cc400` (Exit) | body read (batch 107) |
| `0x7000d2bb90` | `0x904` | 0 | slot 36: saves an RTTS quest dialog with dialog_id, body_text, calendar_date, quest_type and choi... | body read (batch main-089) |
| `0x7000d2c494` | `0x30` | 1 | calls `f_7000db6afc` then `f_7000db6e54` (Exit) when true | body read (batch 107) |
| `0x7000d2c538` | `0x54` | 0 | slot 40: plays the background movie by calling `f_70004cc464` (PlayMovieBkgd) with the +`0x10`/+`0x18`... | body read (batch main-089) |
| `0x7000d2c58c` | `0x30` | 0 | slot 41: stops the background movie through `f_70004cc564` (StopMovie) | body read (batch main-089) |
| `0x7000d2c814` | `0x340` | 1 | slot 46: range-checks [`x1`+`0x24`]-7 against `0x34` then records the "TsunamiEpisodePlayed" event | body read (batch main-089) |
| `0x7000d2cc34` | 0x4 | 0 | deleting-destructor slot 1: tail-calls free on the object | body read (batch main-089) |
| `0x7000d2cc60` | `0x144` | 0 | slot 555: writes constant pairs into the +`0x740` block then calls `f_70018a38a0`; the "SYNC"/"FOCUS"... | body read (batch main-089) |
| `0x7000d32084` | 0x4 | 0 | deleting-destructor slot 1: tail-calls free on the object | body read (batch main-089) |
| `0x7000d323ac` | `0x34` | 0 | allocates a `0x2a8b0`-byte object and constructs ARHomeColorSecondary | body read (batch 107) |
| `0x7000d32490` | `0x1d0` | 1 | builds an upper-case crowd-body path and allocates aligned memory | body read (batch 107) |
| `0x7000d32660` | `0x2e0` | 3 | frees and rebuilds objects at +`0xd08` using the memory-pool init | body read (batch 107) |
| `0x7000d32940` | `0xa78` | 2 | builds the crowd head/body asset paths (`"_Pres_Head"`, femaleHandAnim, maleHandAnim) and loads them | body read (batch main-089) |
| `0x7000d33d14` | `0x37c` | 2 | team colour setup: reads the ARColorPrimary/ARHomeColor/AwayColor pairs and writes the +`0x29000`+0... | body read (batch main-089) |
| `0x7000d34410` | `0x210` | 0 | handles the `0x2da` scene event: picks the ar_ overlay name by comparing the passed kind against 8... | body read (batch main-089) |
| `0x7000d34620` | `0x730` | 0 | slot 4: allocates and memsets the window buffers and formats the `"SCwd%d"`/`"SCVn%d"` names | body read (batch main-089) |
| `0x7000d39600` | `0x1c4` | 0 | if the code at [`x1`] is not `0xf6`, runs the setstyle path that loads the "StandardMale/BodyMeta_Sta... | body read (batch main-090) |
| `0x7000d397c4` | `0x774` | 0 | walks the `"StandardMale/BodyMeta_StandardMale_LowLod"` entries, counting where `x22` differs from th... | body read (batch main-090) |
| `0x7000d3c6b8` | `0x518` | 0 | actor start-up: gets the kinematics and logs "WARNING, StartActor failed to get kinematics [" whe... | body read (batch main-090) |
| `0x7000d3d0c0` | `0x2b4` | 0 | string-compares uniform names such as `"Home_Primary_Basecolor"` and `"Away_Secondary_Basecolor"` and... | body read (batch main-090) |
| `0x7000d3dfcc` | `0x294` | 0 | virtual-calls the colour-table object at +`0x28` (slot +`0x128`) and re-inits the vector at +`0x10`; a... | body read (batch main-090) |
| `0x7000d3f000` | `0x65c` | 1 | builds the body-colour material name by formatting "body_%s-color" from the body part ("ArmsHands... | body read (batch main-090) |
| `0x7000d3f8e8` | `0x260` | 1 | builds the `"LHCM%d"`/`"RHCM%d"` catcher-mitt resource names and allocates the object with operator new | body read (batch main-090) |
| `0x7000d3fb48` | `0xf8` | 0 | gated on the byte at +`0x17e8`: updates the "PresentationCrowd" sub-objects through `f_7001756e84` an... | body read (batch main-090) |
| `0x7000d3fe18` | `0x14` | 9 | `std::string` member accessor: offsets the string by +`0x73b` and throws the out_of_range abort, then... | body read (batch main-090) |

</details>
<details>
<summary><code>0x7000d40000</code> – <code>0x7000d7ffff</code> · 119 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000d47cd0` | `0x44` | 2 | logs HInning then stores +`0x20` and calls `f_7001824c18` | body read (batch 108) |
| `0x7000d493a0` | `0x394` | 4 | logs Score: %d to %d then 193-op state update | body read (batch 108) |
| `0x7000d4bc18` | `0xb0` | 1 | advances inning counter +`0x20` then logs HInning | body read (batch 108) |
| `0x7000d4ccac` | `0xa0` | 3 | opens the "GameSystem" resource named at `x1 + 0x45`, reads it through `f_700054aab8`/`f_7000005b8c` an... | body read (batch main-090) |
| `0x7000d4cd4c` | 0x4 | 4 | vtable slot 0 of MainSystem: pure tail call to `f_7000005bdc`, no work of its own | body read (batch main-090) |
| `0x7000d4cd74` | `0x2fc` | 1 | logs Full load time then calls the LoadingScreens_IG loader | body read (batch 108) |
| `0x7000d4d070` | `0x18` | 1 | hid setup: SetSupportedNpadStyleSet(0) after `f_7000007b10` | body read (batch 108) |
| `0x7000d4d164` | `0x184` | 2 | logs the Setting Online to ONLINE_INGAME transition and walks the object at +`0x198` between f_7000... | body read (batch main-090) |
| `0x7000d4d2ec` | `0x80` | 0 | builds the `"GAME_%s_%s"` identifier: two `f_7001824b74` lookups (9 and `0x61`) then snprintf (slot 21) | body read (batch main-090) |
| `0x7000d4d36c` | `0x1d4` | 0 | one-time (guard-initialised) loader that opens the file at +`0xc80` and reports "Failed to open %s"... | body read (batch main-090) |
| `0x7000d4d540` | `0x5cc` | 0 | parses the "options" and "quirks" sections under the "$(PLATFORM)" path, formatting keys with snp... | body read (batch main-090) |
| `0x7000d4db50` | `0x14c` | 0 | initialises thread pools via TLS g_currentMemoryPool/g_currentGraphicsPool | body read (batch 108) |
| `0x7000d4e0ac` | `0x1e8` | 0 | the "Init Game UI Thread" routine: sets up the memory and graphics pools and starts the game UI t... | body read (batch main-090) |
| `0x7000d4e318` | `0x248` | 0 | guard-initialised creation of the player object ("CreatePlayer"), stored in the global at +`0xc80`... | body read (batch main-090) |
| `0x7000d4e560` | `0x3f0` | 1 | logs "Kinematics::LoadAnimBin (%p)" with sprintf and loads the animation bin through `f_700138690c`... | body read (batch main-090) |
| `0x7000d4e950` | `0xfc` | 1 | loads home umpire index array via Kinematics::CreateLoadHomeUmpIndexArrayAnd | body read (batch 108) |
| `0x7000d4eaf4` | `0x32c` | 3 | logs the Setting Online to ONLINE_NOT transition, clears the global at +`0x768` and releases the ob... | body read (batch main-090) |
| `0x7000d4ee20` | `0x674` | 0 | the main per-frame system update ("main"): reads and decrements the int at +`0x3e0` and walks the s... | body read (batch main-090) |
| `0x7000d4fb9c` | `0xb0` | 0 | the eye-stereo right-camera pass: logs "RightCamera (eyestereo)" and submits through `f_700119d9e8`... | body read (batch main-090) |
| `0x7000d4fc4c` | `0xa4` | 0 | swaps the render-state pointers at +`0x30` and +`0x40` inside the `"Render_BeforePlayers"` scope, then... | body read (batch main-090) |
| `0x7000d4fe4c` | `0x9c` | 0 | chooses `0x438` or `0x870` from the int at +`0x10` (equal to 1) and passes it into the "Render_BeforePl... | body read (batch main-090) |
| `0x7000d50030` | `0x3bc` | 1 | builds the controller debug overlay text: formats "PAD %d:" labels and the "SELECT" marker from t... | body read (batch main-090) |
| `0x7000d503ec` | `0x53c` | 1 | the debug HUD draw: prints the pitch location/type and swing widget toggles and the "VIEW: %d - P... | body read (batch main-090) |
| `0x7000d50dac` | `0x44` | 21 | starts SPFX Dissolve effect, passing `0x3c`/`0x2d`/`0x1e` | body read (batch 108) |
| `0x7000d50df0` | `0xa4` | 16 | spawns SPFX Fade with seven forwarded arguments | body read (batch 108) |
| `0x7000d50fa4` | `0x100` | 0 | picks the "SPFX - Fade" or "SPFX - Dissolve" screen effect from the int at +`0x54` after a slot +0x... | body read (batch main-090) |
| `0x7000d51278` | 0x8 | 2 | constant-return stub answering 1, shared by the `"LoadingScreens_IG"` loader path and one other caller | body read (batch main-090) |
| `0x7000d51280` | `0x44` | 1 | duplicates a string (max `0x3f` chars) into +`0xe08` | body read (batch 108) |
| `0x7000d512c4` | `0x44` | 1 | duplicates a string into +`0xe10` with the same `0x3f` clamp | body read (batch 108) |
| `0x7000d51474` | `0x2d4` | 0 | range switch on `x0` (against `0x212` and `0x162`) that routes to the "SPFX - Fade" effect code and tai... | body read (batch main-090) |
| `0x7000d51850` | `0x1c0` | 0 | fills the "GameSystem" block at +`0x874` (clears its +`0x10` word, seeds float constants such as `0x99`... | body read (batch main-090) |
| `0x7000d51a6c` | `0x1fc` | 1 | reads get_LiveGameStats and calls `f_700184aca0` | body read (batch 108) |
| `0x7000d51c68` | `0x1b4` | 1 | handler calling get_LiveGameStats twice, then `f_700184aca0` | body read (batch 108) |
| `0x7000d51ec0` | `0x240` | 0 | reads away_pitcher_num and live stats, calls `f_7001830398` | body read (batch 108) |
| `0x7000d542ec` | `0xc8` | 31 | calls SetView then writes the +`0xb80` slot | body read (batch 108) |
| `0x7000d54be0` | `0x88` | 3 | allocates `0x3ae0` bytes and constructs Camera via `f_7000d55fe8` | body read (batch 108) |
| `0x7000d551cc` | `0xdc` | 0 | gated on the byte at +`0x28`: when set and the object at +`0x10` has a non-zero int at +`0x10`, sends i... | body read (batch main-090) |
| `0x7000d552a8` | `0xbc` | 1 | the `x1`-flag variant of the phnet send: builds a `0x3d08` float constant and tails `f_7000d55364` on t... | body read (batch main-090) |
| `0x7000d55364` | `0x324` | 2 | the "phnet" packet builder: reads the object at +`0x760` and fills `0xc00` bytes through `f_7001308918`... | body read (batch main-090) |
| `0x7000d55cd0` | `0x138` | 1 | camera choice: dispatches vtable+`0x68` with id `0x45` and warns through `f_70003f1bb0` when no qualifi... | body read (batch main-091) |
| `0x7000d55e08` | `0x18` | 4 | forwards camera lookup to `f_7000d55cd0`, the no-camera warning | body read (batch 108) |
| `0x7000d55fe8` | `0xbc` | 1 | constructs the "Camera" subsystem: zeroes +0x8/+0x0, inits sub-objects at +`0xab0` and +`0xb40`, clea... | body read (batch main-091) |
| `0x7000d59074` | 0x4 | 0 | vtable slot 9 override, 5 lines: tail-jumps to the shared field-copy routine `f_7000d53578` | body read (batch main-091) |
| `0x7000d65434` | `0xc8` | 1 | "phnet" vtable slot 15: bails on null `x1`, then binds the +`0xa08` object through `f_7000d559f0`, f_70... | body read (batch main-091) |
| `0x7000d6c784` | `0x164` | 2 | turns replay off: clears +`0x520` and calls ReplayOff helper | body read (batch 109) |
| `0x7000d6cbe0` | `0xe0` | 1 | if replay active, calls `f_7000d73750` and the ReplayOn helper | body read (batch 109) |
| `0x7000d6ccc0` | `0x104` | 4 | replay-off path calling ReplayOff then `f_7000d6c8e8` | body read (batch 109) |
| `0x7000d6cdc4` | `0xcc` | 2 | single-shot replay on: calls ReplayOn and rebuilds rows | body read (batch 109) |
| `0x7000d6d660` | `0x1a8` | 1 | builds the debug HUD text with sprintf: "Inning(%d) %d Outs %d Balls, %d Strikes", "Batter : %s %... | body read (batch main-091) |
| `0x7000d6daa4` | `0x140` | 1 | logs the auto-hit and prepitch random tables: tests `f_7001656040` on +`0xea0`, then prints "auto-hit... | body read (batch main-091) |
| `0x7000d6ff7c` | 0x4 | 0 | deleting-destructor slot: tail-calls free on the pointer in `x0` with no body of its own | body read (batch main-092) |
| `0x7000d7007c` | 0x4 | 0 | deleting-destructor slot: tail-calls free on `x0` for vtable `0x70021d0b98` | body read (batch main-092) |
| `0x7000d700a0` | 0x4 | 0 | deleting-destructor slot: tail-calls free on `x0` for vtable `0x70021d0de8` | body read (batch main-092) |
| `0x7000d71284` | `0x1bc` | 1 | static-init guarded routine: `__cxa_guard_acquire`/release around a body comparing +`0x38` with a flo... | body read (batch main-092) |
| `0x7000d71800` | `0x19c` | 2 | allocator init: warns if already initialised, news an arena | body read (batch 109) |
| `0x7000d7199c` | `0x104` | 3 | thread-safe lazy init using `__cxa_guard_acquire` and guard release | body read (batch 109) |
| `0x7000d71ea0` | `0x830` | 3 | replay-vault load: builds the `"%s/ReplayD%d.bin"` path, strcpy's it and reads the file via f_70013... | body read (batch main-092) |
| `0x7000d7312c` | `0x3b8` | 2 | replay-vault file work: branches on (state +`0x698` - 4) and calls `f_70013a2f4c`, `f_70005477d0` and f... | body read (batch main-092) |
| `0x7000d73c84` | 0xc | 2 | clears `0x1b4` bytes at `x0`: tail-call to memset with a zero fill | body read (batch main-092) |
| `0x7000d73d24` | 0xc | 0 | returns this+`0x4c2`, the address of the embedded "ReplayVault" name string | body read (batch main-092) |
| `0x7000d73d90` | `0x1f8` | 2 | flow-state tick: runs the transition with the "none" state name through `f_7000d74858` and `f_700058`... | body read (batch main-092) |
| `0x7000d744d0` | `0x88` | 0 | destructor-shaped teardown: installs a vtable from the global at +`0x798` and frees the +0x8 member... | body read (batch main-093) |
| `0x7000d74844` | `0x14` | 12 | stores state at +`0x1c` and +`0x24` then logs the flow exit | body read (batch 110) |
| `0x7000d74858` | `0xc8` | 4 | state tick: compares the two dwords at +`0x18` and, unless the +`0x24` flag blocks it, writes +`0x20` a... | body read (batch main-093) |
| `0x7000d74964` | `0x64` | 1 | lazily creates the object cached at +`0xb80` with MemAlign | body read (batch 110) |
| `0x7000d74a38` | `0x48` | 1 | lazily allocates the singleton cached at +`0xb78` | body read (batch 110) |
| `0x7000d74c6c` | `0x1e0` | 1 | maps a mode name to an id by strcmp against "SEASON", "ROAD TO THE SHOW", "FRANCHISE", "POSTSEASO... | body read (batch main-093) |
| `0x7000d7543c` | `0x4c4` | 4 | save driver for save_type 0 and 2: branches on the +0xc field and calls the New_Save_Name helpers... | body read (batch main-093) |
| `0x7000d75cbc` | `0x42c` | 3 | builds a save file name: zeroes a `0x240` buffer, snprintfs the `"New_Save_File"` path and copies it... | body read (batch main-093) |
| `0x7000d76790` | `0x2bc` | 4 | save sibling: gates on the +0xc save_type (0 or 2), memsets its buffer and calls `f_700043b2d8`/f_7... | body read (batch main-093) |
| `0x7000d76b4c` | `0x394` | 4 | builds LE%s file names and fills the save buffer via +`0xd8` | body read (batch 110) |
| `0x7000d77904` | `0x44` | 2 | snprintfs the formatted name into +`0x24`, returns 1 | body read (batch 110) |
| `0x7000d779c4` | `0x184` | 1 | decodes image bytes through libwebp into the target buffer | body read (batch 110) |
| `0x7000d77b48` | `0x200` | 1 | libwebp routine for the `".webp"`/`"editor_snapshot"` path: rejects inputs under `0x68` and runs the we... | body read (batch main-093) |
| `0x7000d77d48` | 0x4 | 0 | SaveDataPoolClient vtable slot 1: deleting-destructor thunk that tail-calls free | body read (batch main-093) |
| `0x7000d77d58` | 0xc | 0 | SaveDataPoolClient slot 4: returns `x0 + 0x487`, a fixed rodata offset (class-name accessor) | body read (batch main-093) |
| `0x7000d77d64` | `0xa0` | 7 | inserts new nodes into the list at +`0x7e8` via operator new | body read (batch 110) |
| `0x7000d77e04` | `0x3c` | 0 | returns the free space of the mount at +`0x800` | body read (batch 110) |
| `0x7000d77e40` | `0xe4` | 0 | save mount maintenance: Unmount, GetSaveDataSize, ExtendSaveData then MountSaveData on the save m... | body read (batch main-093) |
| `0x7000d77f24` | 0x4 | 1 | forwards straight to `nn::os::GetSystemTick`; slot 0 of the 24-slot path-manager vtable | body read (batch main-093) |
| `0x7000d77f48` | `0x1f4` | 0 | unmounts and remounts the save data mount: `nn::fs::Unmount`, a memset of the mount state, then Mou... | body read (batch main-093) |
| `0x7000d7813c` | `0x64` | 1 | unmounts the `nn::fs` volume when the flag at +0xc is set | body read (batch 110) |
| `0x7000d781a0` | `0x270` | 0 | directory scan: snprintfs `"%s:/"`, then OpenDirectory/ReadDirectory with strncmp name filtering an... | body read (batch main-093) |
| `0x7000d78410` | `0x260` | 0 | lists a save directory via `"%s:/%s"`: OpenDirectory plus GetDirectoryEntryCount, memsetting the en... | body read (batch main-093) |
| `0x7000d78890` | `0x420` | 0 | creates the numbered save file: builds `"%s/%s%03d"`, then CreateDirectory/CreateFile/OpenFile/SetF... | body read (batch main-093) |
| `0x7000d78cb0` | `0x3a0` | 0 | reads the numbered save file back: `"%s/%s%03d"`, OpenFile/GetFileSize/ReadFile/CloseFile | body read (batch main-093) |
| `0x7000d79050` | `0x100` | 1 | opens or creates a file and moves its bytes through `nn::fs` | body read (batch 110) |
| `0x7000d79150` | `0x680` | 0 | recursive save-directory delete/recreate: DeleteDirectoryRecursively, CreateDirectory and an Open... | body read (batch main-093) |
| `0x7000d797d0` | `0xc8` | 0 | deletes the `"%s:/%s"` save file and then commits the save data with `nn::fs::Commit` | body read (batch main-093) |
| `0x7000d798a0` | `0x130` | 0 | formats a path with snprintf under a one-time initialiser guard | body read (batch 110) |
| `0x7000d79a08` | `0x44` | 0 | snprintfs the formatted string when the argument is non-null, returns 1 | body read (batch 110) |
| `0x7000d7a014` | `0xd4` | 0 | slot 9 of the stadium-entry class: dispatches +`0x10`, then the `"LE%s"` serialise path and returns +... | body read (batch main-093) |
| `0x7000d7a0e8` | `0x100` | 0 | slot 10: returns 0 unless `x1` and the singleton at +`0xe58` are set, then runs the `"LE%s"` path | body read (batch main-093) |
| `0x7000d7a29c` | `0x100` | 0 | slot 9: returns early from the +`0x59` gate, otherwise the `"LE%s"` serialise path ending in the +0x5... | body read (batch main-093) |
| `0x7000d7a39c` | `0x11c` | 0 | slot 10: requires one of the +`0x58`/+`0x59` flags before the `f_7000d7e868` and `"LE%s"` path | body read (batch main-093) |
| `0x7000d7a8b8` | `0x130` | 1 | sorts and copies save entries into the buffer at +`0x1fe08` | body read (batch 110) |
| `0x7000d7aa24` | `0x9cc` | 1 | save-slot writer (2508 bytes): formats `"%s%016X"` keys, memcpy's records under +`0x1f000`/+`0xe08` and... | body read (batch main-093) |
| `0x7000d7b4b4` | `0x1ec` | 0 | builds the directory listing string with snprintf under a static guard | body read (batch 110) |
| `0x7000d7b6a0` | `0x6f0` | 1 | path builder slot 1: dispatches +`0xa8` then snprintfs `"%s//%s"` and parses the numbers back with ss... | body read (batch main-093) |
| `0x7000d7bd90` | `0x630` | 0 | path builder slot 3: snprintfs the `"%s/%s%03d"` form under a `__cxa_guard`, reading the +`0xc80`/+`0xc8`... | body read (batch main-093) |
| `0x7000d7c3c0` | `0x2c0` | 0 | path routine slot 4: returns 3 for null arguments, else formats `"%s/%s%03d"` and copies it with st... | body read (batch main-093) |
| `0x7000d7c680` | `0x180` | 0 | path routine slot 5: lazily guarded snprintf of `"%s/%s"` with `__cxa_guard_acquire`/`__cxa_guard_release` | body read (batch main-093) |
| `0x7000d7c800` | `0x280` | 2 | resolves a path against the mount table using strncmp | body read (batch 110) |
| `0x7000d7ca80` | `0x700` | 1 | builds the `"savedata/%s"` path after dispatching the object's +`0xb8` method, with memset and snprintf | body read (batch main-093) |
| `0x7000d7d180` | `0x1fc` | 1 | builds a savedata/%s path and opens the save container | body read (batch 110) |
| `0x7000d7d37c` | `0x1d8` | 0 | path routine slot 8: memsets a `0x400`-byte buffer then snprintfs the `"%s/%s"` form under a `__cxa_guard` | body read (batch main-093) |
| `0x7000d7d708` | `0x44` | 0 | same teardown with the +`0x890` vtable: releases the +0x8 member then tail-calls free | body read (batch main-093) |
| `0x7000d7d74c` | `0xc0` | 1 | installs the "SaveServiceUIScreenLock" object into the +`0xf80` global and links its +`0x10` pair | body read (batch main-093) |
| `0x7000d7d9e0` | `0x2c8` | 0 | zeroes the `0x7f8`-byte save object and runs the New_Save_File sequence | body read (batch 110) |
| `0x7000d7e2d4` | `0x18` | 0 | formats the %s%016X key then yields the thread | body read (batch 110) |
| `0x7000d7e484` | `0x44` | 0 | second copy of the +`0x890` teardown: releases the +0x8 member and tail-calls free; no vtable slot... | body read (batch main-093) |
| `0x7000d7e7a0` | `0xc8` | 4 | returns early without +`0x48`, else reads archive version 1.2.12 | body read (batch 110) |
| `0x7000d7ea44` | `0x220` | 2 | loads the D_CSTM_SETTINGS custom settings archive and LE%s names | body read (batch 110) |
| `0x7000d7ed40` | `0x44` | 0 | snprintfs the formatted string into the given buffer, returns 1 | body read (batch 110) |
| `0x7000d7ee30` | `0x3f0` | 0 | texture-class slot 9: libwebp path gated on +`0x58` that memcpy's the image bytes and frees the ".w... | body read (batch main-093) |
| `0x7000d7f220` | `0x17c` | 0 | handles command 1 by memmoving one element out of the array | body read (batch 110) |
| `0x7000d7f39c` | `0x1b8` | 0 | texture-class slot 10: libwebp path for the `"editor_snapshot"` file, gated on +`0x58` and `f_700076d68c` | body read (batch main-093) |
| `0x7000d7f554` | `0x1c4` | 1 | libwebp writer helper: returns 0 when the length is under `0x68` or the +`0x68` buffer pointer is null | body read (batch main-093) |
| `0x7000d7f92c` | `0x74` | 0 | copies a name into the +`0x68` buffer after memset | body read (batch 110) |

</details>
<details>
<summary><code>0x7000d80000</code> – <code>0x7000dbffff</code> · 247 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000d80448` | 0x4 | 0 | slot 1: deleting-destructor thunk that tail-calls free | body read (batch main-093) |
| `0x7000d806c4` | 0x4 | 0 | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1ba8` class | body read (batch main-093) |
| `0x7000d806e4` | 0x4 | 0 | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1be0` class | body read (batch main-093) |
| `0x7000d80700` | 0x4 | 0 | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c18` class | body read (batch main-093) |
| `0x7000d80ab4` | 0x4 | 0 | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c50` class | body read (batch main-093) |
| `0x7000d80cb0` | 0x4 | 0 | slot 1: deleting-destructor thunk, tail-calls free; `0x70021d1c88` class | body read (batch main-093) |
| `0x7000d81d4c` | `0x50` | 1 | allocates a `0x148`-byte object and stores it at +`0x228` | body read (batch 110) |
| `0x7000d81de8` | `0x34` | 1 | allocates a `0x168`-byte array and stores count 10 at +0x4 | body read (batch 110) |
| `0x7000d83eb0` | `0x1f0` | 6 | bullpen screen handler: logs "ATT_SCREEN: No more pitchers left." and builds the list through f_7... | body read (batch main-093) |
| `0x7000d874ec` | `0x78` | 2 | lazily creates the help overlay cached at +`0xb70` | body read (batch 110) |
| `0x7000d8759c` | `0x30` | 1 | constructs the Help object whose vtable comes from +`0xcb0` | body read (batch 110) |
| `0x7000d87600` | `0x1c0` | 0 | picks the pause-menu variant name: snprintfs one of "PM_Main_GameOver", "SUBSTITUTION_ManagerMode... | body read (batch main-093) |
| `0x7000d87944` | `0x144` | 1 | Home Run Derby UI setup: allocates 8 bytes, copies `"ui\hrderby"`/"HRDerby" names and sprintf's the... | body read (batch main-093) |
| `0x7000d87a88` | `0x208` | 1 | loads the "Texture" asset: strncpy's the name, operator new for the wrapper and registers it with... | body read (batch main-093) |
| `0x7000d87c90` | `0x5c8` | 3 | constructs the "SubMenu Selection Box 2" screen: Dialog, Keyboard, Notification and "Selection Bo... | body read (batch main-093) |
| `0x7000d882a0` | `0x390` | 1 | queues the "Texture" draw job: reads the thread-local +`0xe20` slot (tpidr+`0x188`) and calls f_7000d... | body read (batch main-093) |
| `0x7000d8aad0` | `0xc8` | 0 | compares a caller name against "MENU"/`"CAMERA_EDITOR"` and calls the camera-editor hooks `f_700133f`... | body read (batch main-093) |
| `0x7000d8af5c` | `0x1c4` | 1 | thread-local job slot at tpidr+`0x188`: takes the +`0xe20` pointer through operator new and tail-call... | body read (batch main-093) |
| `0x7000d8b138` | `0x99c` | 0 | pause-menu builder: 639 lines creating the `"PM_Main_Alternate"` screen objects via `f_7000dc0da0`/f_... | body read (batch main-093) |
| `0x7000d8bd30` | 0x4 | 0 | vtable slot 1: deletes the object by tail-calling `f_70005b19d0` | body read (batch main-094) |
| `0x7000d8be14` | 0xc | 1 | memset helper: fills `0x13b3` bytes of the caller's buffer with zero | body read (batch main-094) |
| `0x7000d8cd94` | `0x38` | 1 | formats '%d-%d' into buffer at +`0x13b2`, size `0x100` | body read (batch 111) |
| `0x7000d930c0` | `0x120` | 1 | vector-like insert using operator new, frees old storage | body read (batch 111) |
| `0x7000d93410` | `0x20` | 1 | raises the `std::vector` length_error for the vector at +`0x4c0` via `f_700000e650` | body read (batch main-094) |
| `0x7000d93600` | `0x118` | 1 | vtable slot 562: writes the TARGET_*/BULLET_TIMER* row names into the table at +`0xb20`, then calls... | body read (batch main-094) |
| `0x7000d93d80` | `0x228` | 0 | builds ACT_PITCH_FILL_%d action, resets +`0x18` and +`0x88` | body read (batch 111) |
| `0x7000d944b0` | `0x28` | 0 | vtable slot 5: sets state 3 and plays the `"ACT_EXIT"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d94558` | `0x110` | 2 | pitch-fill meter update: zeroes +`0xa4`, calls `f_7000d9524c` for the throw meter, and reports the "A... | body read (batch main-094) |
| `0x7000d94668` | `0x1e0` | 2 | main update of the pitch-meter UI: runs only when +`0x10` is set and chains the six helpers that dr... | body read (batch main-094) |
| `0x7000d94864` | `0x38` | 1 | looks up and plays the "HookSlide" case on the object at +0x8 via `f_700089de28` | body read (batch main-094) |
| `0x7000d9489c` | `0x218` | 2 | computes angle with cosf over pitch data at +`0x720` | body read (batch 111) |
| `0x7000d94dc0` | `0x154` | 1 | shows the button-sequence prompt (format `"ShowButtonSequence%d"`) when both +`0x28` and +`0x18` are set | body read (batch main-094) |
| `0x7000d9524c` | `0x334` | 1 | drives the throw meter: moves the ThrowTick/ThrowPerfect/ThrowGood markers and plays "ThrowMeterP... | body read (batch main-094) |
| `0x7000d95618` | `0x190` | 0 | event handler: branches on event id `0x1bc`/`0x1bd` to play "ThrowMeterFinished", the Timing_* and "S... | body read (batch main-094) |
| `0x7000d95824` | 0x4 | 0 | vtable slot 1: deletes the Bullet_Time action object via `f_70005b19d0` | body read (batch main-094) |
| `0x7000d95830` | 0xc | 0 | vtable slot 7: returns the `"Bullet_Time"` name literal (base + `0xc1f`) through `f_70018a38a0` | body read (batch main-094) |
| `0x7000d958b0` | `0xe0` | 1 | vtable slot 563: fills the fielder-attribute table reached from +`0xbb8` with the FIELDER_* row nam... | body read (batch main-094) |
| `0x7000d95990` | `0x288` | 0 | vtable slot 8 of Field_Analysis: event dispatch that skips ids below 1 and calls `f_7000d1cd78`, f_... | body read (batch main-094) |
| `0x7000d95de4` | `0x2c` | 0 | vtable slot 5: sets state 3 and starts the `"ACT_EXIT"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d95ffc` | 0x4 | 0 | vtable slot 1: deletes the Field_Analysis action object via `f_70005b19d0` | body read (batch main-094) |
| `0x7000d96008` | 0xc | 0 | vtable slot 7: returns the `"Field_Analysis"` name literal (base + `0xd7c`) through `f_70018a38a0` | body read (batch main-094) |
| `0x7000d96090` | `0x16c` | 1 | vtable slot 564: fills the throw/dive table reached from +`0xbf0` with the THROW_*/DIVE_* row names... | body read (batch main-094) |
| `0x7000d961fc` | `0x31c` | 0 | vtable slot 8 of the Fielding class: event dispatch using the "^b63^"/"^b5^"/"^b4^" button glyphs... | body read (batch main-094) |
| `0x7000d9689c` | `0x28` | 0 | vtable slot 5: sets state 3 and plays the `"ACT_OFF"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d968c4` | `0x34` | 0 | vtable slot 6 update: chains the PickoffRunner, throw, switch and User_%d HUD updates | body read (batch main-094) |
| `0x7000d968f8` | `0x3a8` | 1 | builds the PickoffRunner HUD groups: gated on +`0x10`, resolves the FielderGroup/SwitchGroup/BallGr... | body read (batch main-094) |
| `0x7000d96ca0` | `0x544` | 1 | throw-sequence HUD update: plays `"ACT_THROW_START"`/`"ACT_THROW_END"` and reads the sub-object field... | body read (batch main-094) |
| `0x7000d971e4` | `0xdc` | 1 | fielder-switch HUD update: when +`0x10` is set, plays `"ACT_SWITCH_START"`/`"ACT_SWITCH_END"` based on... | body read (batch main-094) |
| `0x7000d972c0` | `0x91c` | 1 | builds each user's HUD row (format `"User_%d"`) with strncpy; 653 lines with three indirect calls | body read (batch main-094) |
| `0x7000d97bdc` | `0x6c` | 2 | turns off the pickoff prompt: follows +`0x548` and plays `"ACT_PICKOFF_RUNNER_OFF"` through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d97c48` | `0x74` | 1 | shows the cutoff prompt: plays `"ACT_CUTOFF_START"` on the +`0x548` group and sets up "BallGroup" | body read (batch main-094) |
| `0x7000d97cbc` | `0x68` | 1 | hides the cutoff prompt: plays `"ACT_CUTOFF_END"` on the +`0x548` group and clears it through f_70002... | body read (batch main-094) |
| `0x7000d97e34` | `0x310` | 0 | event handler for the fielding prompts: maps event ids `0x131`/`0x132`/`0x2ad` onto the PickoffRunner a... | body read (batch main-094) |
| `0x7000d98220` | 0x4 | 0 | vtable slot 1: deletes the Fielding action object via `f_70005b19d0` | body read (batch main-094) |
| `0x7000d9822c` | 0xc | 0 | vtable slot 7: returns the "Fielding" name literal (base + `0xead`) through `f_70018a38a0` | body read (batch main-094) |
| `0x7000d984b4` | `0x28` | 0 | vtable slot 5: sets state 3 and plays the `"ACT_EXIT"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d984dc` | `0x120` | 0 | vtable slot 6: builds the "MainGroup" panel when +`0x10` is set; loads +`0x710` and calls `f_7000dc8bf`... | body read (batch main-094) |
| `0x7000d9865c` | 0x4 | 0 | vtable slot 1: deletes the action object via `f_70005b19d0` | body read (batch main-094) |
| `0x7000d986e0` | `0x1dc` | 1 | vtable slot 565: fills the swing-feedback/ABS-challenge label table reached from +`0xc78`, then cal... | body read (batch main-094) |
| `0x7000d988bc` | `0x814` | 0 | vtable slot 8 of OnlineChatView: chat event dispatch that builds message lines and falls back to... | body read (batch main-094) |
| `0x7000d99fe0` | `0xa8` | 0 | builds a swing-feedback line: looks up the "SwingFeedback" text, then lays it out with `f_7000dc8b`... | body read (batch main-094) |
| `0x7000d9a114` | `0x54` | 0 | parses atoi argument into field +`0x33c` | body read (batch 111) |
| `0x7000d9a1a0` | `0x15c` | 0 | draws the "OnlineWait" spinner row: follows +`0xda8` and calls `f_70014a68d8` plus the layout helpers... | body read (batch main-094) |
| `0x7000d9a36c` | `0x20` | 0 | tail-calls atoi on the first string argument | body read (batch 111) |
| `0x7000d9a38c` | `0x8c` | 0 | parses atoi then calls `f_7000a57d6c`, clears +`0x6c` | body read (batch 111) |
| `0x7000d9a550` | `0x12c` | 0 | assign/copy operator using operator new, strcpy and memset | body read (batch 111) |
| `0x7000d9a6d8` | `0x58` | 0 | vtable slot 5: sets state 3 and plays the `"ACT_EXIT"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d9a730` | `0x34c` | 0 | vtable slot 6 update for OnlineChatView: handles the `"Hide_TopLeft"`/`"Unhide_TopLeft"` cases, calli... | body read (batch main-094) |
| `0x7000d9ac20` | `0x250` | 1 | copies string and walks list from +`0x18` setting flags | body read (batch 111) |
| `0x7000d9b008` | `0x104` | 6 | copies name with strncpy/strcpy into object at +`0x780` | body read (batch 111) |
| `0x7000d9b10c` | `0x110` | 1 | copies name with strncpy/strcpy into object at +`0x780` | body read (batch 111) |
| `0x7000d9b21c` | `0xfc` | 1 | assigns name fields at +0x8 via strncpy and strcpy | body read (batch 111) |
| `0x7000d9b318` | `0x10c` | 1 | assigns string fields, clears stack buffer at `sp`+`0x208` | body read (batch 111) |
| `0x7000d9b56c` | `0x18c` | 2 | shows the per-player chat prompt: picks `"ACT_P1_CHAT_ON"`/`"ACT_P2_CHAT_ON"`/`"ACT_P3_CHAT_ON"` from f... | body read (batch main-094) |
| `0x7000d9b714` | `0x13c` | 2 | co-op defensive-position prompt: selects the ACT_COOP_DEF_* or ACT_COOP_OFF_* strings based on f_... | body read (batch main-094) |
| `0x7000d9b850` | `0x68` | 1 | clears the co-op position prompt: plays `"ACT_COOP_OFF_POS_OFF"` or `"ACT_COOP_DEF_POS_OFF"` when f_7... | body read (batch main-094) |
| `0x7000d9b8b8` | `0x6c` | 5 | shows or hides the baserunning message: stores the id at +`0x34c` and plays the ACT_SHOW/HIDE_BASER... | body read (batch main-094) |
| `0x7000d9b924` | `0x88` | 3 | shows or hides the base-for-play banner: writes the id to +`0x34c`, calls `f_70005e6b40` with `0x1ff`,... | body read (batch main-094) |
| `0x7000d9ba48` | `0xa4` | 1 | stores id +`0x33c` and copies `0xff` bytes to +`0x134` | body read (batch 111) |
| `0x7000d9baec` | `0x1c` | 2 | plays the `"ACT_PAUSE_TIMER_EXPIRED"` string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d9bc80` | `0x5b0` | 0 | challenge event handler: maps event ids `0x212`/`0x213` to `"ACT_CHALLENGE_PITCH_FAIL"` and hides the b... | body read (batch main-094) |
| `0x7000d9c414` | 0xc | 0 | vtable slot 7: returns the "Icon" name literal (base + `0x91e`) through `f_70018a38a0` | body read (batch main-094) |
| `0x7000d9c480` | `0x20` | 1 | raises the `std::vector` length_error for the vector at +`0x4c0` via `f_700000e650` | body read (batch main-094) |
| `0x7000d9c4a0` | `0x190` | 4 | vector-like grow/copy using operator new, strcpy and `f_7000d9c630` | body read (batch 111) |
| `0x7000d9c660` | `0x61c` | 1 | vtable slot 566: fills the notification panel at +`0xce0` from NOTIFICATION/CHALLENGE/RELATIONSHIP_... | body read (batch main-094) |
| `0x7000d9cc7c` | `0x284` | 0 | vtable slot 8 of GameNotification: routes each notification event to the "werSwing" (`f_7000d9cf00`... | body read (batch main-094) |
| `0x7000d9cf00` | `0x63c` | 1 | builds the swing-result notification body tagged "werSwing", using `f_7000658704`/`f_7000443bb0` and... | body read (batch main-094) |
| `0x7000d9d53c` | `0x2f4` | 1 | builds the second notification detail row tagged "BE*4" from the `f_7000426da8` / `f_7000427344` acce... | body read (batch main-094) |
| `0x7000d9dba0` | `0x90` | 0 | parses atoi with negative check, compares pair at +`0x20` | body read (batch 111) |
| `0x7000d9dc30` | `0x84` | 0 | parses atoi argument into field +`0x18` | body read (batch 111) |
| `0x7000d9dcd8` | `0x4c` | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| `0x7000d9dd24` | `0x48` | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| `0x7000d9dd6c` | `0x48` | 0 | validates atoi argument then returns 0 | body read (batch 111) |
| `0x7000d9ddb4` | `0x5c` | 0 | atoi then `f_7000426eac`, returns its low byte | body read (batch 111) |
| `0x7000d9de10` | `0x44` | 0 | atoi then returns field +`0x48` | body read (batch 111) |
| `0x7000d9df0c` | `0x34` | 0 | vtable slot 5: sets state 3 and plays the "Exit" string through `f_700089d4e0` | body read (batch main-094) |
| `0x7000d9df40` | `0x6a0` | 0 | vtable slot 6 update: shows or hides the notification title, copying the text with strcpy and pla... | body read (batch main-094) |
| `0x7000d9eb2c` | `0x194` | 1 | copies string and reads object at +`0x5d8` | body read (batch 111) |
| `0x7000d9ecc0` | `0x234` | 1 | memsets then formats text with sprintf and `f_7000440bb0` | body read (batch 111) |
| `0x7000d9f1e0` | `0x188` | 1 | copies names and calls `f_7000d1e244` with three arguments | body read (batch 111) |
| `0x7000d9f368` | `0x160` | 1 | builds the "XP Gain" text: strncpy, strcat and strcpy into the notification buffer when `f_70000a7`... | body read (batch main-094) |
| `0x7000d9f4c8` | `0x168` | 1 | builds the hitting/pitching summary label: copies "Hitting" or "Pitching" with strncpy/strcpy bas... | body read (batch main-094) |
| `0x7000d9f630` | `0x4a4` | 1 | builds 'On Base' label via `f_7000a17e10` and `f_7000d1b870` | body read (batch 111) |
| `0x7000d9fad4` | `0x188` | 1 | composes the "Goals Completed" goal text with strncpy/strcpy and refreshes the goal UI | body read (batch main-095) |
| `0x7000d9fc5c` | `0x194` | 1 | computes index difference `x20`-`x21` and formats with sprintf | body read (batch 111) |
| `0x7000d9fdf0` | `0x190` | 1 | gated by byte +`0x71b`, formats then tail-calls `f_7000da4070` | body read (batch 111) |
| `0x7000d9ff80` | `0x920` | 1 | formats the at-bat result text (single/double/triple/home run) with the ^f7^%d^f0^-%d rich-text tag | body read (batch main-095) |
| `0x7000da0b80` | `0x444` | 2 | builds a two-part "%s %s" label from the +`0x5d8` sub-object and re-enters the same handler via tai... | body read (batch main-095) |
| `0x7000da118c` | `0x154` | 1 | posts the "New Goal Added!" notification: copies the goal name with strncpy/strcpy then calls f_7... | body read (batch main-095) |
| `0x7000da12e0` | `0x158` | 1 | posts the "Goal Complete" notification, gated on bit 0 of `x3`; same strncpy/strcpy plus `f_700041bf`... | body read (batch main-095) |
| `0x7000da1440` | `0x668` | 2 | formats a challenge reward line: "+%d%%" multiplier, or package/token reward, with an "Unknown Re... | body read (batch main-095) |
| `0x7000da1aa8` | `0x5c` | 1 | hides the challenge element when the +`0x48` code is 2 and the +`0x40` pointer is set | body read (batch main-095) |
| `0x7000da254c` | 0xc | 0 | returns the "GameNotification" element name: `x0` += `0x6b1` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000da3040` | `0x180` | 10 | copies key string with strcpy into node at +`0x18` | body read (batch 111) |
| `0x7000da3964` | `0x17c` | 2 | copies key string with strcpy into node at +`0x18` | body read (batch 111) |
| `0x7000da3ae0` | `0x330` | 1 | tree insert using strcpy and `f_7000da31c0` | body read (batch 111) |
| `0x7000da3e10` | `0x260` | 1 | tree rotation/copy when count >= 2, uses strcpy | body read (batch 111) |
| `0x7000da5280` | `0x330` | 1 | tree insert with strcpy and `f_7000da4ad0` | body read (batch 111) |
| `0x7000da55b0` | `0x258` | 1 | tree rotation/copy when count >= 2, uses strcpy | body read (batch 111) |
| `0x7000da5808` | `0x148` | 2 | vector assign/insert with operator new, memcpy and memmove | body read (batch 111) |
| `0x7000da5950` | `0x10` | 0 | nine-line shim that tail-calls `f_7000da5960`, the builder of the GESTURE_DIRECTION_COLOR table | body read (batch main-095) |
| `0x7000da5960` | `0x150` | 1 | builds the GESTURE_DIRECTION_COLOR stat descriptor: zeroes +`0x148`, writes the name/slot pointers,... | body read (batch main-095) |
| `0x7000da5ab0` | `0x188` | 0 | builds the pitch-feedback value text with `"%.2f"` and picks the variant from the mode in `x2` | body read (batch main-095) |
| `0x7000da5c38` | `0x274` | 0 | allocates and registers the pitch-feedback render widget (`x0` = `0x28`) when the +0x8 pointer is set | body read (batch main-095) |
| `0x7000da5fa4` | `0x298` | 1 | looks up the "PitchFeedback" element through `f_700089de28` and updates it via `f_7000dc88b0` and f_7... | body read (batch main-095) |
| `0x7000da6428` | `0x2b0` | 0 | event `0x21d` handler building 'PitchFeedback' UI | body read (batch 111) |
| `0x7000da66ec` | 0x4 | 0 | vtable slot 1 is a bare deleting-destructor tail-call to free | body read (batch main-095) |
| `0x7000da66f8` | 0xc | 0 | returns the `"Pitch_Feedback"` element name: `x0` += `0x37c` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000da6790` | `0x10` | 0 | nine-line shim that tail-calls `f_7000da67a0`, the CALLOUT_PITCH_INFO_ON table builder | body read (batch main-095) |
| `0x7000da67a0` | `0x1e4` | 1 | builds the CALLOUT_* descriptor table starting at +`0x60` with packed float constants, then tail-ca... | body read (batch main-095) |
| `0x7000da6984` | `0x3a4` | 0 | slot-8 builder that fills the pitch-history table entries, including the `"0:CFV]"` label | body read (batch main-095) |
| `0x7000da6d28` | `0x368` | 0 | slot-15 constructor for the pitch-history widget tree: allocates (`x0` = `0x28`) and registers throug... | body read (batch main-095) |
| `0x7000da70ac` | `0x94` | 0 | builds a 'Callout' when `f_700166a3c0` passes and +`0x304` != 4 | body read (batch 111) |
| `0x7000da8b80` | `0x12c` | 0 | slot-5 stop handler: plays `"ACT_CALLOUT_OFF"`/`"ACT_HISTORY_OFF"` and resets the flash fields throug... | body read (batch main-095) |
| `0x7000da8cac` | `0x144` | 1 | toggles the callout: chooses `"ACT_CALLOUT_ON"` or `"ACT_CALLOUT_OFF"` from the flag in `x1` and the st... | body read (batch main-095) |
| `0x7000da8df0` | `0x100` | 1 | toggles the pitch-history display, playing `"ACT_HISTORY_ON"`/`"ACT_HISTORY_OFF"` and resetting flash... | body read (batch main-095) |
| `0x7000da8ef0` | `0x268` | 0 | slot-6 per-frame update of the callout/history panel, gated by the +`0x22` enable byte; drives f_70... | body read (batch main-095) |
| `0x7000da9158` | `0x1c8` | 2 | builds the "Callout" text element and lays it out, guarded by the +`0x152` enable byte | body read (batch main-095) |
| `0x7000da9320` | `0x2e0` | 1 | formats the `"PH%d"` history label with sprintf and places it on the pitch-history panel | body read (batch main-095) |
| `0x7000da9600` | `0x254` | 2 | second `"PH%d"` label builder: sprintf, then sets the text through `f_7000dc865c`/`f_7000dc870c`/f_7000... | body read (batch main-095) |
| `0x7000da9854` | `0x184` | 1 | picks one of the two "Callout" sub-elements by the state at +`0x10` (`x8`-1 <= 1) and updates its vis... | body read (batch main-095) |
| `0x7000da9bd0` | 0xc | 0 | returns the `"Pitch_History"` element name: `x0` += `0xee4` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000da9c3c` | `0x14` | 1 | C++ `std::vector` bounds throw helper: reports the "vector" length_error through `f_700000e650`, then... | body read (batch main-095) |
| `0x7000da9c50` | `0x164` | 2 | vector-like copy using operator new, strcpy, then `f_7000da9db4` | body read (batch 111) |
| `0x7000da9db4` | `0x14` | 1 | second `std::vector` length_error throw shim, same "vector" message, tail-calling `f_7000da9dc8` | body read (batch main-095) |
| `0x7000da9f44` | `0x20` | 0 | stores field +`0x18` then calls Tick_Flash | body read (batch 111) |
| `0x7000da9f80` | `0x3c` | 0 | parses atoi into +`0x10` when value <= 3 | body read (batch 111) |
| `0x7000da9ff4` | `0x4c` | 0 | slot-4 activation for the pitch meter: sets +`0x10` to 1 and calls `f_7000898620` then `f_700089c720` | body read (batch main-095) |
| `0x7000daa040` | `0x28` | 0 | slot-5 hide handler: sets +`0x10` to 3 and plays "HidePitchMeter" through `f_700089d4e0` | body read (batch main-095) |
| `0x7000daa068` | 0x4 | 0 | five-line shim tail-calling `f_7000daa06c`, the perfect-glow updater of the pitch meter | body read (batch main-095) |
| `0x7000daa06c` | `0x2e8` | 1 | pitch-meter glow update for the perfect case: drives the tick and perfect groups via `f_7000dbc2fc`... | body read (batch main-095) |
| `0x7000daa354` | `0x11c` | 1 | updates the meter's Tick_Flash/Tick_Pulse elements, scaling the float at +`0x18` with -0.5f | body read (batch main-095) |
| `0x7000daa4dc` | 0x4 | 0 | vtable slot 1 is a bare deleting-destructor tail-call to free for the pitch meter | body read (batch main-095) |
| `0x7000daa4e8` | 0xc | 0 | returns the "PitchMeter" element name: `x0` += `0xc1` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000daa560` | `0x10` | 0 | nine-line shim tail-calling `f_7000daa570`, the PITCH_TYPE_SHORT_STR table builder | body read (batch main-095) |
| `0x7000daa570` | `0x39c` | 1 | builds the PITCH_TYPE_STR / PITCH_TYPE_SHORT_STR / speed-range descriptor table and tail-calls f_... | body read (batch main-095) |
| `0x7000daa90c` | `0x938` | 0 | slot-8 table build and refresh for the guess-pitch screen: entries NONE, Normal, Pitch Types, Con... | body read (batch main-095) |
| `0x7000dab244` | `0x1b0` | 2 | maps pitch-type flag `0x2bab` to the nickname pairs ("Dipsy-Doo"/"DIPSY", "Bee-Ball") and returns t... | body read (batch main-095) |
| `0x7000dab3f4` | `0x34` | 4 | copies up to `0xff` chars, terminates, then strcat | body read (batch 111) |
| `0x7000dab4e4` | `0x10dc` | 0 | slot-15 constructor of the pitch-select screen's widget tree: 1085 lines of allocation and regist... | body read (batch main-095) |
| `0x7000dac5c0` | `0x314` | 0 | builds the "%d-%d MPH" pitch-speed range text and positions it with `f_7000dae4e8` | body read (batch main-095) |
| `0x7000dac950` | `0x1c` | 0 | shows two widgets via `f_7000db2b80` and `f_7000db6368` | body read (batch 111) |
| `0x7000dac96c` | `0x1c` | 0 | hides two widgets via `f_7000db2bac` and `f_7000db6394` | body read (batch 111) |
| `0x7000dac9a0` | `0x7c` | 0 | atoi-bounded setter calling `f_7000238ef4` and `f_70002317b8` | body read (batch 111) |
| `0x7000daca1c` | `0x10c` | 0 | atoi setter that also calls `f_70005e6b40` | body read (batch 111) |
| `0x7000dacee0` | `0x40` | 0 | atoi argument then `f_7000d20a10`, returns bool | body read (batch 111) |
| `0x7000dad5f0` | `0x3c` | 0 | parses atoi into +`0x28` when value <= 3 | body read (batch 111) |
| `0x7000dad640` | `0x3c` | 0 | parses atoi into +`0x2c` when value <= 3 | body read (batch 111) |
| `0x7000dad690` | `0x3c` | 0 | atoi stored at +`0x30` when value 3 or less | body read (batch 112) |
| `0x7000dad714` | `0x24` | 0 | slot-9 reset that zeroes +`0x40` and +`0x3a`, then plays `"ACT_FLASH_RESET"` on the +0x8 element | body read (batch main-095) |
| `0x7000dad738` | `0x30` | 4 | resets the flash fields (+`0x44`, +`0x41`, and +`0x3d`/+`0x3a` when bit 0 of `x1` is set), then plays "ACT_... | body read (batch main-095) |
| `0x7000dad870` | `0x260` | 0 | slot-4 activation of the flash sequence, gated on the `"ACT_FLASH_RESET"` action via `f_70000aa6c0` a... | body read (batch main-095) |
| `0x7000dadad0` | `0x74` | 0 | slot-5 handler: sets state 3, clears +`0x41`, plays `"ACT_FLASH_RESET"` then restarts via `f_7000d9840c` | body read (batch main-095) |
| `0x7000dadb44` | `0x28` | 2 | shows the element held at owner+`0x4b0` by playing "Show" on it (`x1` += `0xdd`) | body read (batch main-095) |
| `0x7000dadb6c` | `0x28` | 2 | hides the element held at owner+`0x4b0` by playing "Hide" on it (`x1` += `0x8cf`) | body read (batch main-095) |
| `0x7000dadb94` | `0x104` | 0 | slot-6 update: copies +`0x574` into +`0x578` and, for codes `0x11`-`0x13` in the +`0x5b0` field, runs the a... | body read (batch main-095) |
| `0x7000dadc98` | `0x6f8` | 1 | drives the ambush flash sequence: builds the `"ACT_FLASH_%d"` action name and plays Ambush_L/Ambush... | body read (batch main-095) |
| `0x7000dae4e8` | `0x55c` | 2 | lays out an element under MainGroup with MainLayout and SafeArea insets, writing the result at +0... | body read (batch main-095) |
| `0x7000daea5c` | `0x24` | 5 | stores `x1` into the byte at +`0x39` and, when the +`0x10` state is set, applies `"ACT_UPDATE"` to the el... | body read (batch main-095) |
| `0x7000daeb04` | `0x3e4` | 0 | handles pitch-select action ids `0x21a`/`0x21b`/`0x2bd`, starting `"PS_START"` and copying a name with st... | body read (batch main-095) |
| `0x7000daef54` | 0x4 | 0 | vtable slot 1 is a bare deleting-destructor tail-call to free for the pitch-select class | body read (batch main-095) |
| `0x7000daef60` | 0xc | 0 | returns the `"Pitch_Select"` element name: `x0` += `0x11f` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000daefd0` | `0x10` | 0 | nine-line shim tail-calling `f_7000daefe0`, the RUNNER_RATING_TAB table builder | body read (batch main-095) |
| `0x7000daefe0` | `0x1c0` | 1 | builds the target-base / pip / steal / runner-rating descriptor table, then tail-calls `f_7000df0950` | body read (batch main-095) |
| `0x7000daf1a0` | `0x720` | 0 | slot-8 build of the baserunner-advance controls: ADV RUNNERS, ADV/RTN RUNNER, ADV ALL, RTN ALL, Home | body read (batch main-095) |
| `0x7000dafae0` | `0x984` | 0 | slot-15 constructor of the runner-advance widget tree: 615 lines of allocation and registration v... | body read (batch main-095) |
| `0x7000db0464` | `0xa0` | 0 | updates the cutoff indicator: clears +`0x20`, stores +`0x3c` and plays `"ACT_CUTOFF_ON"`/`"ACT_CUTOFF_OFF"` | body read (batch main-095) |
| `0x7000db0f58` | `0x3d4` | 0 | parses the `"FIELDER_BASE_SELECT"` action: atoi on the argument, then resets HL/suggest and arms th... | body read (batch main-095) |
| `0x7000db132c` | `0x1c` | 0 | calls the Show pair on both subobjects | body read (batch 112) |
| `0x7000db1348` | `0x1c` | 0 | calls the Hide pair on both subobjects | body read (batch 112) |
| `0x7000db1980` | `0x28` | 0 | slot-5 handler: sets state 3 at +`0x10` and plays `"ACT_EXIT"` on the element at +0x8 | body read (batch main-095) |
| `0x7000db19a8` | `0xe8` | 0 | slot-6 update: mirrors +`0x18` into +`0x1c` and, for codes `0x11`-`0x13`, redraws the runner arrows and t... | body read (batch main-095) |
| `0x7000db1a90` | `0xb3c` | 1 | 789-line builder that places the `"Runner%d_Arrow"` markers using Measure_Dim/Measure_Mound and the... | body read (batch main-095) |
| `0x7000db25cc` | `0x5b4` | 1 | drives the `"SUGGEST_RESET"` suggested-runner overlay, refreshing the icons and their positions | body read (batch main-095) |
| `0x7000db2b80` | `0x2c` | 2 | shows the runner element at owner+`0x7c8` by playing "Show" and clearing its +`0x20` byte | body read (batch main-095) |
| `0x7000db2bac` | `0x30` | 2 | hides the runner element at owner+`0x7c8` by playing "Hide" and setting its +`0x20` byte to 1 | body read (batch main-095) |
| `0x7000db2d14` | `0x1c4` | 1 | composes the `"Feedback_%s"`/`"FB_%s_%s"` element names with strncpy and strlen, then plays them | body read (batch main-095) |
| `0x7000db2ed8` | `0x60` | 1 | toggles the slide indicator between `"ACT_SLIDE_ON"`/`"ACT_SLIDE_OFF"`, mirroring the +`0x10` word into... | body read (batch main-095) |
| `0x7000db3060` | `0x4b4` | 0 | dispatches runner-advance visual actions: cutoff on/off, tag-up, advance loop and return-all, key... | body read (batch main-095) |
| `0x7000db3600` | 0x4 | 0 | vtable slot 1 is a bare deleting-destructor tail-call to free for the runner-advance class | body read (batch main-095) |
| `0x7000db360c` | 0xc | 0 | returns the `"Lead_Runner"` element name: `x0` += `0x81a` then tail-calls `f_70018a38a0` | body read (batch main-095) |
| `0x7000db3678` | 0x4 | 0 | slot 1 of the seven-slot helper vtable: bare deleting-destructor tail-call to free | body read (batch main-095) |
| `0x7000db367c` | `0x34` | 0 | allocates `0x10`-byte object holding +`0x4b0` pointer and qword | body read (batch 112) |
| `0x7000db36cc` | 0x4 | 0 | slot 5 of the helper vtable: bare deleting-destructor tail-call to free | body read (batch main-095) |
| `0x7000db36d8` | 0x4 | 0 | slot 1 of a second helper vtable: bare deleting-destructor tail-call to free | body read (batch main-095) |
| `0x7000db36dc` | `0x34` | 0 | allocates `0x10`-byte object holding +`0x4f8` pointer and qword | body read (batch 112) |
| `0x7000db372c` | 0x4 | 0 | slot 5 of the second helper vtable: bare deleting-destructor tail-call to free | body read (batch main-095) |
| `0x7000db3740` | `0x1b0` | 1 | resolves a pitch nickname by testing game flag `0x2bab`, choosing between the "Dipsy-Doo"/"DIPSY" a... | body read (batch main-095) |
| `0x7000db38f0` | `0x10` | 0 | nine-line shim tail-calling `f_7000db3900`, the ANALYSIS_BATTER_TEAM_ID table builder | body read (batch main-095) |
| `0x7000db3900` | `0x2bc` | 1 | builds the swing-analysis stat table (ANALYSIS_BATTER, LAST_PITCH_TYPE/SPEED, SWING_CONTACT_MADE)... | body read (batch main-095) |
| `0x7000db3bbc` | `0x434` | 0 | slot-8 table build for the swing-analysis screen; fills the entries and calls `f_7000db3740` for th... | body read (batch main-095) |
| `0x7000db3ff0` | `0x5b0` | 0 | slot-15 constructor of the swing-analysis widget tree: allocates (`x0` = `0x28`) and registers via f_... | body read (batch main-095) |
| `0x7000db45a0` | `0x1310` | 0 | 1331-line builder of the plate-coverage display: Window_%d, PCI_%d, PCI_Inner_%d, PCI_Outer_%d, P... | body read (batch main-095) |
| `0x7000db591c` | `0x3c` | 0 | atoi stored at +`0x24` when value 3 or less | body read (batch 112) |
| `0x7000db596c` | `0xc0` | 0 | shows or hides the swing-timing feedback: clears +`0x38`, tests the +`0x45` byte and bit 21, plays "A... | body read (batch main-095) |
| `0x7000db5b74` | `0x1c` | 0 | calls the Hide pair on both subobjects | body read (batch 112) |
| `0x7000db5b90` | `0x1c` | 0 | calls the Show pair on both subobjects | body read (batch 112) |
| `0x7000db622c` | `0x28` | 0 | slot-5 exit handler: stores state 3 at +`0x10` and plays `"ACT_EXIT"` through `f_700089d4e0` | body read (batch main-095) |
| `0x7000db6368` | `0x2c` | 2 | shows the swing-analysis element at owner+`0xad8` by playing "Show" and clearing its +`0x28` byte | body read (batch main-095) |
| `0x7000db6394` | `0x30` | 2 | hides the swing-analysis element at owner+`0xad8` by playing "Hide" and setting its +`0x28` byte to 1 | body read (batch main-095) |
| `0x7000db6448` | `0x2a8` | 0 | routes event ids `0xa4`/`0xa5`/`0x11a` to Perfect handling | body read (batch 112) |
| `0x7000db675c` | 0x4 | 0 | free thunk: tails the free import on the pointer in `x0`; 4-byte vtable slot 1 of the ACT_EXIT help... | body read (batch main-096) |
| `0x7000db6768` | 0xc | 0 | returns the address of the `"Swing_Analysis"` name buffer at +`0xd81` | body read (batch main-096) |
| `0x7000db67e0` | `0x10` | 0 | tail-calls `f_7000db67f0`, the prompt builder whose role is using `"NUM_SELECTIONS"` | body read (batch main-096) |
| `0x7000db67f0` | `0xc8` | 1 | builds a UI struct from "TITLE"/"SUBTITLE"/`"BODY_STR"`/`"SELECTION_STR"` then tails `f_7000df0950` | body read (batch main-096) |
| `0x7000db68b8` | `0x244` | 1 | clears +`0x410`/+`0x19`/+`0x10` then rebuilds the "^b0^ CONTINUE" prompt through `f_7000df0e34` and friends | body read (batch main-096) |
| `0x7000db6db4` | `0xa0` | 1 | copies a name string then finds the matching widget | body read (batch 112) |
| `0x7000db6e54` | `0x48` | 1 | tests the pointer at +0x8 and the byte at +`0x30`, returns a bool, and takes the "Exit" call path w... | body read (batch main-096) |
| `0x7000db6eac` | `0x16c` | 1 | allocates and copies a `0x100`-byte buffer, frees old | body read (batch 112) |
| `0x7000db7074` | `0x64` | 0 | deleting destructor calling `f_7000dc8610` then freeing | body read (batch 112) |
| `0x7000db7194` | `0x24` | 0 | deleting destructor calling `f_7000db7174` then freeing | body read (batch 112) |
| `0x7000db7288` | `0x24` | 0 | deleting destructor calling `f_7000db7268` then freeing | body read (batch 112) |
| `0x7000dbac6c` | `0x7f8` | 3 | sine-driven animation pass using sinf and `f_700148ed58` | body read (batch 112) |
| `0x7000dbc330` | `0x10` | 0 | tail-calls `f_7000dbc340`, the widget builder whose role is using "HEADER" | body read (batch main-096) |
| `0x7000dbc340` | `0x54` | 1 | builds the "HEADER"/"TEXT" label at +`0xd18` from the +`0xa1c` template and tails `f_7000df0950` | body read (batch main-096) |
| `0x7000dbc43c` | `0x324` | 0 | lays out the `"Header_Text"`/`"Body_Text"`/`"Body_Border"` widget set after resolving element `0x35` | body read (batch main-096) |
| `0x7000dbc7cc` | `0x470` | 0 | rebuilds the base-running widget set "MainGroup"/"ControlGroup"/"StealPrompt"/"Finger"/"LeadRunner" | body read (batch main-096) |
| `0x7000dbcc3c` | `0x824` | 0 | builds the finger/runner base-running buttons (`"Finger_Down"`,`"Runner_1"`,`"Button_2B"`,`"BR_1"`) | body read (batch main-096) |
| `0x7000dbd690` | `0x144` | 0 | switches on the event id (`0x1bd`/`0x1be`/`0x1ea`/`0x1eb`) and refreshes the "ExitScreen" widgets | body read (batch main-096) |
| `0x7000dbd7d4` | `0x88` | 1 | shows/hides the "ExitScreen" text through `f_7000898620` and refreshes the panel | body read (batch main-096) |
| `0x7000dbd85c` | `0xdc` | 1 | turns the footer text on (`"ACT_TEXT_ON"`) and refreshes the header/footer widgets | body read (batch main-096) |
| `0x7000dbd938` | `0x178` | 1 | looks up the `"Footer_Text"` element and wraps the `"Body_Text"` content | body read (batch main-096) |
| `0x7000dbdab0` | `0xb04` | 2 | lays out the four shade borders ("TopShade".."RightShade") and their `"HL_Top"`/`"HL_Bot"` highlights | body read (batch main-096) |
| `0x7000dbe5b4` | `0x49c` | 2 | measures the `"Header_Text"`/`"Body_Text"` strings with strlen and lays out the border | body read (batch main-096) |
| `0x7000dbea50` | `0x198` | 1 | copies the `"Footer_Text"` string at +`0x348` into a new[] buffer and strcmp-compares it | body read (batch main-096) |
| `0x7000dbebe8` | `0x34c` | 1 | creates the four shade widgets ("TopShade".."RightShade") from the element ids at `x1`+`0x3d2` | body read (batch main-096) |
| `0x7000dbef34` | `0x175c` | 1 | large play-call handler: builds the `"TagUp_Prompt"`/"MeasureCB" prompts and updates "FielderGroup"... | body read (batch main-096) |

</details>
<details>
<summary><code>0x7000dc0000</code> – <code>0x7000dfffff</code> · 179 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000dc075c` | `0x5a4` | 1 | creates the `"Header_Text"` options panel with "LeftShade"/"RightShade" and its option table | body read (batch main-096) |
| `0x7000dc0d20` | `0x40` | 0 | deleting destructor clearing +`0xcd0`, calling `f_7000dc8610`, freeing | body read (batch 112) |
| `0x7000dc0eec` | `0x24` | 0 | deleting destructor calling `f_7000dc0e80` then freeing | body read (batch 112) |
| `0x7000dc0f10` | `0x28` | 0 | destructor adjusting this by -8 then freeing | body read (batch 112) |
| `0x7000dc0f38` | `0x28` | 0 | destructor adjusting this by -`0xa0` then freeing | body read (batch 112) |
| `0x7000dc0f60` | `0x9d8` | 0 | builds the pause menu's row list ("Main Menu","Settings","Controller Select","Exit") into the con... | body read (batch main-096) |
| `0x7000dc19d0` | `0xc8` | 0 | finds the `"HitZone_"` element inside the "MainMenuTable" and returns it | body read (batch main-096) |
| `0x7000dc1b10` | `0x50` | 0 | sets the +`0x380` flag then dispatches the game-over virtual for `"PM_Main_GameOver"` | body read (batch main-096) |
| `0x7000dc1c64` | `0x54` | 0 | parses atoi up to 2 and triggers simulate-to-end action | body read (batch 112) |
| `0x7000dc1cb8` | `0x40` | 0 | parses atoi then calls the menu-focus helper | body read (batch 112) |
| `0x7000dc1eb4` | `0x34` | 0 | parses atoi and sets supported controller styles | body read (batch 112) |
| `0x7000dc27f8` | `0x240` | 0 | sets busy flag +`0x3cc` and configures practice type | body read (batch 112) |
| `0x7000dc2bbc` | `0x7c` | 0 | resolves the "HelpDescription" element on the help panel at +`0x738` | body read (batch main-096) |
| `0x7000dc2dd4` | `0x160` | 1 | dispatches menu events 0..0xe through the jump table at +`0x413` (`"ACT_MENU_FOCUS"`..`"ACT_EXIT_TO_FE"`) | body read (batch main-096) |
| `0x7000dc2f34` | `0xc8` | 0 | teardown clearing help override, lists and field +`0x378` | body read (batch 112) |
| `0x7000dc31d0` | `0x464` | 1 | applies the user settings ("Hitting Discipline","Base Stealing","Fielding","Bat Control") from th... | body read (batch main-096) |
| `0x7000dc3634` | `0x11c` | 2 | handles `"ACT_MENU_EXIT"`: raises the +`0x338` state and applies settings through `f_7000dc31d0` | body read (batch main-096) |
| `0x7000dc40f0` | `0x51c` | 1 | fills the pause menu's action rows ("Restart","Confirm Restart","Fast Forward","Exit") | body read (batch main-096) |
| `0x7000dc4730` | `0xdc` | 1 | resolves the focused row via `f_7001320b30` and fires `"SELECT_ADVANCE"` or `"ACT_MENU_EXIT"` | body read (batch main-096) |
| `0x7000dc4f10` | `0x10` | 0 | tail-calls `f_7000dc4f20`, the help-tab builder whose role is using `"CYCLING_HELP_TAB_QUERY"` | body read (batch main-096) |
| `0x7000dc4f20` | `0x898` | 1 | builds the cycling-help tab list ("HEADER","ITEM","FOOTER",`"CYCLING_HELP_TEXT"`) | body read (batch main-096) |
| `0x7000dc57b8` | `0x1158` | 1 | home-run-derby HUD update: shows "CURRENT SCORE"/"FINAL SCORE" and the "14_Medal_Gold"/"14_Medal_... | body read (batch main-096) |
| `0x7000dc693c` | 0xc | 0 | returns the address of the `"Pause_Root"` name at +`0xe15` (vtable `0x70021d38c0` slot 15) | body read (batch main-096) |
| `0x7000dc6948` | 0xc | 0 | same `"Pause_Root"` name accessor returning +`0xe15`, this time from vtable `0x70021d3970` slot 4 | body read (batch main-096) |
| `0x7000dc69b8` | 0x4 | 0 | free thunk for vtable `0x70021d3e68` slot 1: tails the free import on the pointer in `x0` | body read (batch main-096) |
| `0x7000dc69d8` | `0xc8` | 1 | copies `0x20`-byte name and stores int at +`0x80` | body read (batch 112) |
| `0x7000dc6b60` | `0x80` | 1 | destroys array: frees entries and zeroes slots | body read (batch 112) |
| `0x7000dc6c70` | `0x2d0` | 1 | allocates `0x88`-byte entry, copies name, appends to list | body read (batch 112) |
| `0x7000dc6f60` | `0x1d4` | 1 | allocates `0x50`-byte node, copies string, links list | body read (batch 112) |
| `0x7000dc7140` | 0x4 | 0 | free thunk for vtable `0x70021d3f10` slot 2: tails the free import | body read (batch main-096) |
| `0x7000dc72a0` | `0x90` | 0 | deleting destructor clearing the entry list then freeing | body read (batch 112) |
| `0x7000dc74dc` | 0x4 | 0 | free thunk for vtable `0x70021d3f90` slot 2: tails the free import | body read (batch main-096) |
| `0x7000dc7520` | `0x54` | 2 | creates the object at +`0x620` when the slot is empty | body read (batch 112) |
| `0x7000dc7574` | `0x30` | 2 | frees and clears the object at +`0x620` | body read (batch 112) |
| `0x7000dc8140` | `0x138` | 1 | loads custom camera file CustomCams_%d.cam | body read (batch 112) |
| `0x7000dc83c8` | `0x104` | 1 | formats "Custom %d" from the index at +`0x10` (entry +`0xc58` + index*`0x40`) into the pitch-type name... | body read (batch main-096) |
| `0x7000dc84cc` | `0x6c` | 1 | copies up to 255-byte camera name then virtual call | body read (batch 112) |
| `0x7000dc8538` | `0x98` | 1 | strncpy of the 255-byte pitch-type name at +`0x744` ("Analog"/"Pinpoint"/"Meter") into the caller's... | body read (batch main-096) |
| `0x7000dc8638` | `0x24` | 0 | deleting destructor calling `f_7000dc8610` then freeing | body read (batch 112) |
| `0x7000dc899c` | `0x94` | 2 | formats an ordinal (`"%dth"`) with sprintf, special-casing the 10..20 range | body read (batch main-096) |
| `0x7000dc8a30` | `0x1c8` | 3 | formats text with sprintf and copies it via memcpy | body read (batch 113) |
| `0x7000dc9880` | `0x218` | 0 | handles the on-screen keyboard events (`"CURSOR_UP"`..`"TYPE_UP"`) for the "GUESSPITCH" entry field | body read (batch main-096) |
| `0x7000dc9ac8` | `0xd4` | 0 | maps `"MENU_SFX_VOLUME"` events (ids `0xc4`/`0xb7`/`0x21`) to SFX ids and calls `f_70003e83fc` | body read (batch main-096) |
| `0x7000dc9ba0` | `0x370` | 0 | runs the mode's init-settings hook (`"COTW_InitSettings"`..`"CRAS_Editor_InitSettings"`) and its mix... | body read (batch main-096) |
| `0x7000dc9f10` | `0xbb4` | 0 | plays the gameplay sound cue for an event id ("FOOT_TAG_BASE","HAND_CLAP","SLIDE_DIRT","SLIDE_GRA... | body read (batch main-096) |
| `0x7000dcaac4` | `0x5f4` | 0 | plays the bat and swing sound cues (`"BAT_SWING"`,`"BAT_HIT_TIP"`,`"BAT_DROP"`,`"SWING_BUNT"`) | body read (batch main-096) |
| `0x7000dcb0b8` | `0xf0c` | 0 | plays contact and catch sound cues ("SND_CS_CCATCH_HARD","BALL_HIT_GRASS","BAREHAND_CATCH","BALL_... | body read (batch main-096) |
| `0x7000dcbffc` | `0x94` | 0 | stops the `"SHOWTIME_BEARDOWN"` audio cue for event ids 0 and 1 | body read (batch main-096) |
| `0x7000dcc090` | `0xf4` | 0 | plays the plate-contact cue (`"PM_PERFECT"`,`"PM_GOOD"`,`"PM_EARLY"`,`"PM_LATE"`) for the swing result | body read (batch main-096) |
| `0x7000dcc2a8` | `0xe8` | 0 | handles showtime events `0x81`/`0x82`, playing the `"SHOWTIMEQT_CATCH"`/`"SHOWTIMEQT_ACTIVE"` cues | body read (batch main-096) |
| `0x7000dcc390` | `0xc0` | 0 | maps pause/menu event ids to SCREAM audio calls and sets the +`0x345` byte | body read (batch main-096) |
| `0x7000dcc450` | `0x6c` | 0 | starts/stops the `"RTTS_DIALOGSCENE_START"`/`"RTTS_DIALOGSCENE_STOP"` cue and clears the +`0x345` byte | body read (batch main-096) |
| `0x7000dcc528` | `0x324` | 0 | handles event `0x25c` and the `"HIGH_PRESSURE"` state for the "Pause Menu" audio | body read (batch main-096) |
| `0x7000dcc924` | `0x2b4` | 0 | pause-menu audio for events `0x262`..`0x26e`: drives the SCREAM stream through `f_7001aa1de0` | body read (batch main-096) |
| `0x7000dccbd8` | `0x70` | 0 | plays `"P_RUNNER_STEALING"` when the sign bit of the +`0xa8` word in the runner state is set | body read (batch main-096) |
| `0x7000dcd330` | `0x1e0` | 1 | builds settings object and copies a name with strncpy | body read (batch 113) |
| `0x7000dcd530` | `0x44c` | 4 | starts the ballpark ambience and flyby cues (`"Ballpark_Ambiances_CC"`,`"JETS_FLYBY_01"`) when +`0x390`... | body read (batch main-096) |
| `0x7000dcdce8` | `0x44` | 1 | constructor: calls `f_70003d4110`, installs the vtable at +0x0 and the "JetSoundTaskClass" name at... | body read (batch main-096) |
| `0x7000dcdd2c` | `0x140` | 0 | picks the ballpark's jet sound (`"JET_CITI_CCSound"`..`"JET_Petco_CCSound"`) from an id compared agai... | body read (batch main-096) |
| `0x7000dcde98` | `0x294` | 0 | computes an angle with acosf and updates sound members | body read (batch 113) |
| `0x7000dce170` | `0x24` | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| `0x7000dce19c` | `0x224` | 4 | initialises members at +`0x2cd8`/+`0x32b0` with default string | body read (batch 113) |
| `0x7000dce600` | `0x174` | 0 | handles the "THUNDERSTIX"/"COWBELLS" crowd-instrument cues and writes the state byte at `x2`+`0x3119` | body read (batch main-096) |
| `0x7000dcfc54` | `0x24` | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| `0x7000dcfc78` | `0x24` | 0 | vtable slot 1 destructor: destroys members then frees | body read (batch 113) |
| `0x7000dd36f0` | `0x9b8` | 12 | computes atan2 heading from floats +`0x30`/+`0x38`, calls `f_7000de8094` | body read (batch 113) |
| `0x7000dd6068` | `0x34` | 8 | reads the table pointer at +`0xd48`, calls `f_7000dd609c` on the "LI Tier" entry and returns one of t... | body read (batch main-097) |
| `0x7000dd609c` | `0xe4` | 5 | copies a string into `std::string` at +`0x380` via operator new | body read (batch 113) |
| `0x7000dd65e8` | `0x9c` | 2 | copies a name string (tail strncpy) when float +`0x330` > 0 | body read (batch 113) |
| `0x7000dd6684` | `0x118` | 1 | copies an inning-flow state label (FF_NONE to FF_TO_INNING_QM) with strncpy into a `0xff`-byte fiel... | body read (batch main-097) |
| `0x7000dd8b60` | `0xb0` | 16 | string-keyed lookup: strcasecmp against table via `f_70018bad50` | body read (batch 113) |
| `0x7000dd8c10` | `0xa0` | 17 | second string-keyed lookup by name (strcasecmp) at +`0x9e` | body read (batch 113) |
| `0x7000dd8cb0` | `0x7c` | 4 | searches a name table with strcasecmp over `x0` entries | body read (batch 113) |
| `0x7000ddacfc` | `0x18` | 1 | registers the "PlayerHistory" table at `x2`+`0x716` through `f_70003d3d50` with entry size `0x80` | body read (batch main-097) |
| `0x7000ddec7c` | `0x244` | 0 | pitch-meter widget update (class with "HideMeter"/"ChangePlayer"): passes id 0xe and this+8 to f_... | body read (batch main-097) |
| `0x7000ddeef4` | `0x3c` | 0 | parses text with atoi and stores small result at +`0x14` | body read (batch 114) |
| `0x7000ddefac` | `0x3c8` | 2 | builds the meter's "MeasureMinMax" table together with "Tick", "Perfect", "Good", "Okay" and "Pul... | body read (batch main-097) |
| `0x7000ddf374` | `0xbc` | 0 | vtable slot 13 ("ChangePlayer"/"HideMeter"): compares the +`0x10`/+`0x14` indices and calls `f_7000898`... | body read (batch main-097) |
| `0x7000ddf458` | `0x3c` | 1 | "StartMeter": forces +`0x14` to 2, mirrors it into +`0x18` and tails `f_700089d4e0` | body read (batch main-097) |
| `0x7000ddf494` | `0x1c` | 1 | "StopMeter": tails `f_700089d4e0` with the literal at `x1`+`0xdc6` and `0xff` | body read (batch main-097) |
| `0x7000ddf4b0` | `0x40` | 0 | "Pulse": when `x0` is `0x2b5` and the value at `x1`+0x4 is at most 5, stores it at +`0x18` and tails f_70... | body read (batch main-097) |
| `0x7000ddf4f0` | `0x10` | 0 | tail thunk into `f_7000ddf500`, the slot-576 routine that sets up the "RATING" table | body read (batch main-097) |
| `0x7000ddf500` | `0x50` | 1 | vtable slot 576: writes a "NAME"/"RATING" UI table entry (`0x40` bytes, +`0x95d`/+`0xc8c` text ids) and... | body read (batch main-097) |
| `0x7000ddf550` | `0x1cc` | 1 | formats text with the control codes "^b86^" to "^b89^" through `f_7000df0f50` | body read (batch main-097) |
| `0x7000ddf7c0` | `0x10` | 0 | tail thunk into `f_7000ddf7d0`, the slot-577 routine that fills the `"PITCH_METER_NAME"` preset table | body read (batch main-097) |
| `0x7000ddf7d0` | `0xb0` | 1 | vtable slot 577: builds the preset table entry holding `"PRESET_NAME"` and `"PITCH_METER_NAME"` (`0x50`... | body read (batch main-097) |
| `0x7000ddf880` | `0xe0` | 0 | CameraEditor slot 8: constructs the editor's option list via `f_7000df0e34` and labels items "Custo... | body read (batch main-097) |
| `0x7000ddfc98` | 0xc | 0 | CameraEditor slot 4: returns this+`0x915`, the widget's name/path field | body read (batch main-097) |
| `0x7000ddfcc8` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000ddfe00` | `0x10` | 0 | tail thunk into `f_7000ddfe10`, the slot-578 routine that publishes `"IS_CUSTOM_CAMERA"` | body read (batch main-097) |
| `0x7000ddfe10` | `0x80` | 1 | vtable slot 578: writes the `"IS_CUSTOM_CAMERA"` table entry (`0x20` bytes, +`0x94d` text id) and calls... | body read (batch main-097) |
| `0x7000ddfe90` | `0x134` | 0 | CameraSettings slot 8: constructs the settings page with `f_7000df0e34` and adds option entries via... | body read (batch main-097) |
| `0x7000de0230` | `0x78` | 0 | CameraSettings slot 6: creates an "OptionAnimatedSprite" option (`f_7000de3a60`) and applies f_7000... | body read (batch main-097) |
| `0x7000de040c` | 0xc | 0 | CameraSettings slot 4: returns this+0xd, the page's name/id field | body read (batch main-097) |
| `0x7000de043c` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000de0570` | `0x10` | 0 | tail thunk into `f_7000de0580`, the slot-579 routine for `"SUBCATEGORY_CURRENT_INDEX"` | body read (batch main-097) |
| `0x7000de0580` | `0x304` | 1 | vtable slot 579: builds the category/subcategory table entries ("CATEGORY_NAME", "SUBCATEGORY_NAM... | body read (batch main-097) |
| `0x7000de0e94` | `0x128` | 2 | strncpy `0xff` bytes from +`0x744`, then compares with `0x59` | body read (batch 114) |
| `0x7000de0fbc` | `0x138` | 1 | strncpy `0xff` bytes from +`0x744`, NUL at +`0xff`, calls `f_7000de0e94` | body read (batch 114) |
| `0x7000de10f4` | `0x18c` | 1 | clears +`0xa0`..+`0xf0` block then strncpy from +`0x744` | body read (batch 114) |
| `0x7000de14f0` | `0xb8c` | 0 | large initialiser: operator new, memcpy, writes +`0x2d58` block | body read (batch 114) |
| `0x7000de207c` | `0x150` | 1 | resets +`0x2d58` flags and allocates 4 bytes | body read (batch 114) |
| `0x7000de21cc` | `0xa4` | 0 | clears +`0x2d58` flags then reallocates via operator new | body read (batch 114) |
| `0x7000de2270` | `0x90` | 0 | allocates 4 bytes and clears the +`0x2d58` header fields | body read (batch 114) |
| `0x7000de25a0` | `0x4d0` | 0 | builds the user-settings screen: walks "Options_Table" rows creating "OptionSprite"/"OptionAnimat... | body read (batch main-097) |
| `0x7000de3148` | `0x9c` | 0 | parses index with atoi then calls `f_7000de3f68` | body read (batch 114) |
| `0x7000de31e4` | `0xcc` | 0 | atoi index, then `f_7000de3f68` over the +`0x2d40` array | body read (batch 114) |
| `0x7000de33d4` | `0xa0` | 0 | atoi argument, converts it, then calls `f_7000de40a0` | body read (batch 114) |
| `0x7000de3660` | `0x110` | 0 | looks up an `"Options_Table"` row and reads its input flags at +`0x26` masked with `0x3f` | body read (batch main-097) |
| `0x7000de3770` | `0x1b0` | 0 | parses the value of an `"Options_Table"` row with atoi and stores the row fields; three trap sites | body read (batch main-097) |
| `0x7000de3a60` | `0x1a0` | 1 | UserSettings slot 6: creates an "OptionAnimatedSprite" option (`f_70007df4cc`, `f_700088e530`) and fi... | body read (batch main-097) |
| `0x7000de435c` | 0xc | 0 | UserSettings slot 4: returns this+`0xc52`, the page's name/id field | body read (batch main-097) |
| `0x7000de438c` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000de44d0` | `0x10` | 1 | second-stage thunk into `f_7000de44e0`, the slot-580 routine for `"MY_RANKING_VISIBLE"` | body read (batch main-097) |
| `0x7000de44e0` | `0x18c` | 1 | vtable slot 580: fills the ranking table with "PLAYER", "RANK", "POSITION", "VALUE" and "MY_RANKI... | body read (batch main-097) |
| `0x7000de494c` | `0xe0` | 0 | RttsCombineLB slot 8: builds the leaderboard page via `f_7000df0dd4`/`f_7000df0aa0` and adds rows wit... | body read (batch main-097) |
| `0x7000de4ccc` | `0x338` | 0 | records the `"leaderboard_viewed"` telemetry event with `"user_ranking"`, parsing values with atoi an... | body read (batch main-097) |
| `0x7000de5020` | `0x33c` | 0 | RttsCombineLB slot 6: 828-byte builder of the leaderboard rows through `f_7000d8c960`, `f_7000d8c98c`... | body read (batch main-097) |
| `0x7000de5384` | 0xc | 0 | RttsCombineLB slot 4: returns this+`0xd6e`, the page's name/id field | body read (batch main-097) |
| `0x7000de53b4` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000de54e4` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000de5610` | `0x10` | 0 | tail thunk into `f_7000de5620`, the slot-581 routine that builds `"SCOUTING_REPORT_TAB"` | body read (batch main-097) |
| `0x7000de5620` | `0x2a4` | 1 | vtable slot 581: builds the scouting-report table entries (`"GAME_STATS"`, `"GAME_GRADE"`, combine te... | body read (batch main-097) |
| `0x7000de58c4` | `0x648` | 0 | RTTSCombine_PM slot 8: builds the combine postgame menu with an "Exit" option labelled "Return to... | body read (batch main-097) |
| `0x7000de6240` | `0x87c` | 0 | RTTSCombine_PM slot 6: 2172-byte builder of the postgame lines such as "%s IP, %d ER" over the co... | body read (batch main-097) |
| `0x7000de6b18` | 0xc | 0 | RTTSCombine_PM slot 4: returns this+`0x922`, the page's name/id field | body read (batch main-097) |
| `0x7000de6b98` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000de7d9c` | `0x60` | 2 | maps a small id through `f_700076ce78` and, when it is 6, builds the `"%s%d"` name string with snprintf | body read (batch main-097) |
| `0x7000de8710` | `0xb0` | 1 | formats a "%s %s" pair with sprintf into the row selected by the `x0` * `0x1b4e81b5` / `0x4b` scaling,... | body read (batch main-097) |
| `0x7000de96a0` | `0x2d4` | 2 | one-time static initialisation building a table via `f_70019c7290` | body read (batch 115) |
| `0x7000de9a9c` | `0x34` | 2 | snprintf of the name into a `0x40`-byte caller buffer | body read (batch 115) |
| `0x7000dea57c` | `0x298` | 3 | allocates and fills a "Texture" option object from a caller string: strncpy, strchr for the separ... | body read (batch main-097) |
| `0x7000deaadc` | 0x4 | 0 | vtable slot 1: tail-calls free on this | body read (batch main-097) |
| `0x7000ded4e0` | `0x150` | 9 | builds `"%s_%s"` asset names into the caller buffer using the AssetNames.csv table (`f_7000ded630`) p... | body read (batch main-097) |
| `0x7000ded630` | `0x310` | 1 | lazily loads and parses `"$(PLATFORM)/Characters/AssetNames.csv"` into a name table, keyed with atoi | body read (batch main-097) |
| `0x7000dedb20` | `0x530` | 1 | lazily loads `"$(PLATFORM)/Characters/JzNameOverrides.csv"` to override player names by id | body read (batch main-097) |
| `0x7000dee050` | `0x90` | 5 | maps a byte in `0xc1`..`0xfa` through the "NAEIOUnaeiou" accent table to a plain ASCII letter | body read (batch main-097) |
| `0x7000dee0e0` | `0x4e8` | 3 | normalises position names ("1st Baseman".."Reliever") with strcasecmp/toupper/strcmp and maps the... | body read (batch main-097) |
| `0x7000dee5c8` | `0x3e8` | 5 | guarded singleton accessor for the character-CSV cache at this+`0x100420`, replacing it with free a... | body read (batch main-097) |
| `0x7000dee9b0` | `0x3a0` | 3 | hash map insert: probes buckets, may grow through `__next_prime` | body read (batch 115) |
| `0x7000deeff0` | `0x3a0` | 2 | second hash map insert growing through `__next_prime` and `f_7000def390` | body read (batch 115) |
| `0x7000def800` | `0x34` | 2 | string lookup: selects the base +`0x4b8` or +`0x600` by `x1`&1, loads table[`x0`], or returns the literal... | body read (batch main-098) |
| `0x7000def9b0` | `0x458` | 5 | writes a `"NAME="` record: measures the string with strlen under a `__cxa_guard` and stores the objec... | body read (batch main-098) |
| `0x7000defe30` | `0x74` | 1 | clears the target via `f_7000defecc`, writes a small header (ST16 +`0x16`, ST64 +`0x18`) and tails f_70... | body read (batch main-098) |
| `0x7000defed8` | `0x68` | 8 | large initialiser building records via `f_7000deff40` and `f_7000df0c00` | body read (batch 115) |
| `0x7000deff40` | `0xa10` | 23 | rebuilds the object once `x1` and [`x0`] are non-null; 600+ elided ops ending by zeroing +`0x7ee0`/+`0x7ee8` | body read (batch main-098) |
| `0x7000df1850` | `0x2b0` | 17 | formats a `"LE%s"` name with snprintf, copies it into a new buffer and stoi-converts it; stores +0x... | body read (batch main-098) |
| `0x7000df1be4` | `0x11c` | 17 | releases cached buffers, guarded by `__cxa_guard_acquire` | body read (batch 115) |
| `0x7000df2050` | `0x3cc` | 1 | walks the tag table, logging "DISCARDING UNMAPPED TAG %s" for tags it cannot map and keeping the... | body read (batch main-098) |
| `0x7000df2430` | `0x278` | 2 | compares tag names with strcmp then walks the +`0x20` buffer | body read (batch 115) |
| `0x7000df270c` | `0x68` | 6 | looks up the `"[DESC]"` entry (kind 4) through `f_7000df1d30` and returns 1 when the result is 0 | body read (batch main-098) |
| `0x7000df27d4` | `0x3c` | 6 | looks up the `"[DATA]"` entry (kind 6) through `f_7000df1d30` and returns 1 when the result is 0 | body read (batch main-098) |
| `0x7000df2818` | `0x214` | 91 | tag writer: strncmp and strncpy feeding `f_7000df2430` | body read (batch 115) |
| `0x7000df2a2c` | `0x84` | 1 | strncmp over the buffer span from +`0x20` to +`0x30` | body read (batch 115) |
| `0x7000df2bbc` | `0x20` | 1 | when the AudioProfile telemetry gate byte at `x8`+`0xbe0` is set, prints the string at `x0`+`0x2ed` with... | body read (batch main-098) |
| `0x7000df2bdc` | `0x340` | 1 | emits the "PresentationInfo" telemetry event with PRES_TYPE, FIRST_ITEM_TYPE and EXIT_ITEM_* fields | body read (batch main-098) |
| `0x7000df2f1c` | `0x294` | 2 | emits the "PresOptInInfo" event with UID_LEAD, UID_QUEUED and OPTED_IN fields | body read (batch main-098) |
| `0x7000df31b0` | `0x2bc` | 2 | emits the "OsdInGameInfo" event with SCREEN_NAME, GAME_UUID and OSD_SUBMIT_ID | body read (batch main-098) |
| `0x7000df346c` | `0x240` | 3 | emits the "CustomizedAudio" event with PLAYER_ID, TEAM_ID, AUDIO_TYPE and AUDIO_SLOT | body read (batch main-098) |
| `0x7000df36ac` | `0x310` | 5 | emits the "CustomizedAudio" event carrying AUDIO_UUID and GAME_UUID, substituting NULL_UUID when... | body read (batch main-098) |
| `0x7000df3a24` | `0x1cc` | 2 | emits the "MediaBites" event with media_id, elapsed_time, clip_length and was_x_out | body read (batch main-098) |
| `0x7000df3bf0` | `0x2fc` | 2 | emits the "UnlimitedProgramReward" event with program_id, reward_id and stub_amount | body read (batch main-098) |
| `0x7000df3eec` | `0x2e4` | 2 | emits the "StorylineMomentFailedSelection" event with moment_id, selection and group_id | body read (batch main-098) |
| `0x7000df41d0` | `0x640` | 2 | emits the "CameraSettingChanged" event with game_id, game_mode, arena_submode and inning | body read (batch main-098) |
| `0x7000df4810` | `0x690` | 2 | emits the `"CRAS_Exit"` event with StadiumID, Parent_StadiumID, Stadium_Name and Version | body read (batch main-098) |
| `0x7000df4ea0` | `0x2b4` | 2 | emits the "GriefReport" event with report_type, the two user ids, vault_id and stadium_id | body read (batch main-098) |
| `0x7000df5154` | `0x27c` | 2 | emits the "SwitchInterfaceProfile" event with game_id, console_interface and controller_interface | body read (batch main-098) |
| `0x7000df53d0` | `0x4a0` | 1 | emits the "PitchSuggest" event with game_id, captain, inning, role and pitch_type | body read (batch main-098) |
| `0x7000df5870` | `0x194` | 4 | formats the three ids from `x4` as `"[%ld,%ld,%ld]"` into the team_user_ids field | body read (batch main-098) |
| `0x7000df5a04` | `0x15c` | 3 | reads the coop mode from `f_70008dc780` (+`0xc8`) and stores it as text under the coop_mode_type key | body read (batch main-098) |
| `0x7000df5b60` | `0x840` | 1 | emits the "RTTSQuestEnd" event with quest_type, quest_reward_type, curr_year and season_date | body read (batch main-098) |
| `0x7000df66c4` | `0x1fc` | 1 | builds a "FrameRateSummary" record: allocates `0x2b0` bytes and fills it from the +`0xae0` member | body read (batch main-098) |
| `0x7000df6a00` | `0x1e0` | 3 | fills a game-start record header: ST32 +0x8 = `x1`, +0xc = `x2`, ST8 +`0x10` = `x3`, zeroes +`0x11`/+`0x18`,... | body read (batch main-098) |
| `0x7000df6d2c` | `0xdfc` | 1 | emits the game-start telemetry record with team_size, user_id_captain, stadium_id and the difficu... | body read (batch main-098) |
| `0x7000df7b30` | `0x1fc` | 13 | composes the `"%s%03d%03d%03d"` key with snprintf from a prefix and three numbers | body read (batch main-098) |
| `0x7000df7d2c` | `0x294` | 4 | emits the "PresentationInfoExit" event with GAME_UUID and PRES_SUBMIT_COUNT | body read (batch main-098) |
| `0x7000df7fc0` | `0x10a8` | 1 | vtable slot 2: builds the game-start option record (game_mode, play_mode, num_innings, retromode)... | body read (batch main-098) |
| `0x7000df9180` | `0x6a70` | 0 | vtable slot 1: the huge per-pitch plate-appearance record with plate_appearance_id, pitcher_id an... | body read (batch main-098) |
| `0x7000dffbf0` | `0x7b0` | 0 | vtable slot 3: emits the fielding record with position_id, throwing_error and target_base | body read (batch main-098) |

</details>
<details>
<summary><code>0x7000e00000</code> – <code>0x7000e3ffff</code> · 65 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000e003a0` | `0x1190` | 0 | vtable slot 4: emits the baserunning record with position_id, recievers_position_id and target_base | body read (batch main-098) |
| `0x7000e017f0` | `0x1a0` | 3 | formats three ids as `"[%ld,%ld,%ld]"` into the opponent_user_ids field | body read (batch main-098) |
| `0x7000e01990` | `0x1d0` | 1 | writes the six selected player ids as `"[%d,%d,%d,%d,%d,%d]"` under a user%d_selected_players key | body read (batch main-098) |
| `0x7000e01b60` | `0x1a0` | 1 | writes the team_user_coop_ratings triple, sprintf-formatted as `"[%ld,%ld,%ld]"` | body read (batch main-098) |
| `0x7000e01d00` | `0x1b0` | 2 | writes the opponent_user_coop_ratings triple, sprintf-formatted as `"[%ld,%ld,%ld]"` | body read (batch main-098) |
| `0x7000e01eb0` | `0x1c0` | 1 | writes the defense_roles triple as `"[%d,%d,%d]"`, reading the count at +0x8 of the shared object | body read (batch main-098) |
| `0x7000e02070` | `0x1f4` | 1 | writes the offense_roles triple as `"[%d,%d,%d]"` from the array whose count sits at +0x8 | body read (batch main-098) |
| `0x7000e02264` | `0x2ec` | 2 | maps the plate-appearance result code to its name (Strikeout Swinging, Intentional Walk, Hit By P... | body read (batch main-098) |
| `0x7000e02550` | `0x648` | 1 | emits the "Dashboard Enter" record with screen_name, game_time_sec and Dashboard_UID | body read (batch main-098) |
| `0x7000e02b98` | `0xbe8` | 4 | in-play state record: game_mode, arena_submode, plate_appearance_id, stadium_id and fielder_with_... | body read (batch main-098) |
| `0x7000e03780` | `0x720` | 4 | emits the "OnlineHangRecover" record with play_time and the in-play ids, gated by the +`0xd08` flag | body read (batch main-098) |
| `0x7000e03ea0` | `0x3940` | 1 | builds the end-of-game summary ("MblEndOfGameSummary"/"EndOfGameSummary") with arena_submode and... | body read (batch main-098) |
| `0x7000e07820` | `0x8000` | 1 | builds the plate-appearance summary ("MblEndPlateAppearanceSummary") with half_inning and the pit... | body read (batch main-098) |
| `0x7000e0fb10` | `0x13790` | 1 | the 79 KB game-mode description builder naming modes such as "HR Derby", "Retro Mode" and "Spring... | body read (batch main-098) |
| `0x7000e23460` | `0x840` | 1 | vtable slot 586: allocates a `0x30`-byte node and fills it with an achievement line such as "Rob a... | body read (batch main-098) |
| `0x7000e23d50` | `0x9b0` | 1 | vtable slot 588: fills the card-hand block at +`0x890` with HAND_SIZE, HAND_MOMENTUM and STARTING_H... | body read (batch main-098) |
| `0x7000e268d0` | `0x518` | 0 | card-select screen slot 2: drives the "CARDSELECT SCREEN ACTIVE" path through the +`0x98` selection... | body read (batch main-098) |
| `0x7000e27290` | `0x910` | 1 | dumps the board delta report, printing "DELTA INFORMATION FOR: %s" and "Above delta caused by: %s" | body read (batch main-098) |
| `0x7000e28368` | 0xc | 0 | vtable slot 14: prints the string at `x0`+`0x835` with puts | body read (batch main-098) |
| `0x7000e28384` | `0x4c` | 0 | vtable slot 13: range-checks the value at +0xc (minus 5), stores it back and tail-calls `f_700089d`... | body read (batch main-098) |
| `0x7000e28bd8` | `0x44` | 3 | sets the payoff fields at +`0x1c`/+`0x20` then requests the `"ACT_MOMENT_PAYOFF"` animation through f_7... | body read (batch main-098) |
| `0x7000e28c1c` | `0x34` | 2 | clears the +`0x20` flag, writes +`0x1c` and plays the `"ACT_PAYOFF_OUT"` animation via `f_700089d4e0` | body read (batch main-098) |
| `0x7000e28c60` | `0x50` | 1 | vtable slot 589: writes the `"PLAYER_ON_BASE"` record into the +`0x300` buffer (flags at +`0x16`/+`0x36`)... | body read (batch main-098) |
| `0x7000e28e60` | 0x4 | 4 | PresEngineBase slot 0: a bare tail-call to `f_700178dea8` | body read (batch main-098) |
| `0x7000e28e74` | `0xc8` | 0 | lazily loads the presentation data files (SPresData.spf / SPresData_PlayGo.spf) once, behind a __... | body read (batch main-098) |
| `0x7000e2c3a0` | `0x66c` | 0 | vtable slot 19: fast-forward bullpen fix-up that logs "Pitcher %s was removed from the bullpen" a... | body read (batch main-098) |
| `0x7000e2f2dc` | `0x108` | 0 | MainSystem slot 12 "Enter Game Loop": sets up and enters the main loop through `f_70005398c0`/f_700... | body read (batch main-098) |
| `0x7000e2f418` | `0x288` | 0 | MainSystem slot 62: when `f_70009b6a1c` returns an object whose +`0x1a9` byte is set, takes the insta... | body read (batch main-098) |
| `0x7000e2f6d0` | `0xac` | 0 | MainSystem slot 14 "Exit Game Loop": writes the loop-exit message through the guarded log stream... | body read (batch main-098) |
| `0x7000e2f77c` | `0x308` | 0 | MainSystem slot 44: dumps the pitcher scores as "StarterSubScore: %d" and "Bullpen %d: %s (%d)" l... | body read (batch main-098) |
| `0x7000e2fd9c` | 0xc | 0 | MainSystem slot 2: returns the literal "GAME" at `x0`+`0x431` | body read (batch main-098) |
| `0x7000e3127c` | `0xe0c` | 0 | logs the active game mode ("[MODE: EXHIBITION]"/"[MODE: SEASON]"/"[MODE: RTTS]") and runs the mod... | body read (batch main-098) |
| `0x7000e32088` | `0x1a8` | 0 | gameplay event slot 4: mode dispatch that logs "[MODE: EXHIBITION]" and jumps into the mode vtabl... | body read (batch main-098) |
| `0x7000e32230` | `0x480` | 0 | half-inning start handler: clears the event buffer ("[Half Inning Start: Cleared Event Buffer]")... | body read (batch main-098) |
| `0x7000e326b0` | `0x60` | 0 | game pause handler: stores the thread value from `f_70003e9f70` at +`0x258` and dispatches virtual sl... | body read (batch main-098) |
| `0x7000e32710` | `0xd4` | 0 | game resume handler for event ids `0xdd`/`0x135`: refreshes the thread value and clears the +`0x41e` flag | body read (batch main-098) |
| `0x7000e327e4` | `0x80` | 0 | moments-mode start handler: logs "[MOMENTS MODE START]" and stores the virtual +`0xc8` result at +0... | body read (batch main-098) |
| `0x7000e32864` | `0x128` | 0 | pitch-selected handler: copies the pitch id into +`0x2cc` and +`0x70`, sets +`0x46a` and clears the pos... | body read (batch main-098) |
| `0x7000e333b4` | `0x1d4` | 0 | ball-bounce handler: when the sign bit at +`0x1c` is set, bumps the bounce counters and stops the e... | body read (batch main-098) |
| `0x7000e33cc4` | `0x3c` | 0 | writes state 2 at +0x8, clears the +`0x4c0` pointer and tails `f_70003e1ef4` with the "[HALF INNING]"... | body read (batch main-098) |
| `0x7000e33d00` | `0x648` | 0 | join-in-progress handler: sets +`0x3d2` and clears the script phrases ("[JoinGameInProgress: Clear... | body read (batch main-098) |
| `0x7000e34348` | `0xf8` | 0 | fast-forward handler for ids `0x25a`/`0x25c`: clears the event buffer and issues the manual audio sto... | body read (batch main-098) |
| `0x7000e34440` | `0x650` | 0 | fast-forward runner: prints "FF Mode: %s" and drives the FF sequence through `f_70003e93f0`/f_70003... | body read (batch main-098) |
| `0x7000e34a90` | `0xd0` | 0 | fast-forward screen handler: on event 1 stops the FF screen ("[FastForwardScreenHandler: Stop]")... | body read (batch main-098) |
| `0x7000e34b60` | `0x44` | 0 | pitcher-warmup handler: when +`0x2f4` equals 1, clears the event buffer and tails `f_70003e1ef4` | body read (batch main-098) |
| `0x7000e34c0c` | `0x444` | 0 | hit-by-pitch handler: builds the award path with `f_7000dd2674`/`f_700181c83c` and records the "Hit B... | body read (batch main-098) |
| `0x7000e35050` | `0x380` | 0 | clears the conversation follow-up list ("[Cleared Conversation Follow Ups]") after `f_70003d5970` r... | body read (batch main-098) |
| `0x7000e353d0` | `0x594` | 0 | batter intro handler: when the byte at +`0x488` is set, clears the event buffer ("[Batter Intro Eve... | body read (batch main-098) |
| `0x7000e359e0` | `0xc84` | 2 | hit-prediction handler naming "HitPredictFoulReact"/"HitPredictFairBallRISP" that runs the batted... | body read (batch main-098) |
| `0x7000e36e20` | `0x108` | 0 | end-of-game handler: clamps the event code (1..`0x3d`) and tails `f_7000e46e50` with the "[END GAME]"... | body read (batch main-098) |
| `0x7000e37224` | `0x40c` | 0 | runner-touched-base handler: reads the base index at +0x4/+0x8 and records the "RunnerTouchedBase... | body read (batch main-098) |
| `0x7000e37630` | `0x14e0` | 1 | baserunning result dispatcher settling "BaseResultHandler"/"PickoffStealResult"/"DoPickoffResultP... | body read (batch main-098) |
| `0x7000e39d28` | `0x44` | 0 | end-game: when the state at +0x8 is at most 0xf, sets it to `0x10` and tails `f_70003e1ef4` with the... | body read (batch main-098) |
| `0x7000e39d6c` | `0x88` | 0 | commercial-break handler: when the fade flag at +`0x13` is clear, clears the event buffer and sets... | body read (batch main-098) |
| `0x7000e39e3c` | `0xd34` | 0 | throw-release handler: records "ThrowReleasedHandler" and updates the throw and fielding state | body read (batch main-098) |
| `0x7000e3b208` | `0x458` | 0 | fly-out handler: when +`0x416` is set it clears +`0x474` and stops the fly-out sequence ("[FlyOut: St... | body read (batch main-098) |
| `0x7000e3b660` | `0x8a0` | 0 | ball-fielded handler: dispatches on the result code (<=8) and records "BallFieldedHandler" with e... | body read (batch main-098) |
| `0x7000e3c0d4` | `0xc1c` | 0 | fielder-missed-catch handler: on event 1 clears the event buffer and stops the sequence ("[Fielde... | body read (batch main-098) |
| `0x7000e3cd9c` | `0x668` | 0 | ball-deflected event handler: clears the event buffer, fires the stop cue and runs the dive/glove... | body read (batch main-099) |
| `0x7000e3d830` | `0x410` | 0 | homerun handler: builds the homerun message with sprintf/strncpy into the buffer at `x2`+`0x415` | body read (batch main-099) |
| `0x7000e3dc70` | `0x104` | 0 | pitcher pre-pitch handler: strncpy's the handler name, then dispatches the vtable method at +`0xf8` | body read (batch main-099) |
| `0x7000e3dd74` | `0x448` | 0 | pitch event router: clears the PBP batter intro on pitch trigger and the post-pitch buffer on pit... | body read (batch main-099) |
| `0x7000e3e530` | `0x74` | 0 | clears the conversation follow-up buffer (`0x98` bytes) and a `0x21`-byte buffer, then tail-dispatche... | body read (batch main-099) |
| `0x7000e3e5a4` | `0xb5c` | 0 | post-pitch entry: flushes the conversation follow-up buffer and dispatches the play-result handlers | body read (batch main-099) |
| `0x7000e3f100` | `0x2f8` | 0 | conversation update: loads the 32-bit value at `x1`+0x4, seeds 4.0 and 8.0 floats and tail-dispatch... | body read (batch main-099) |

</details>
<details>
<summary><code>0x7000e40000</code> – <code>0x7000e7ffff</code> · 82 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000e407e0` | `0xa0` | 0 | quick-time-event start: if the object at +`0x2d8` exists, compares its elapsed time with 2.0 and co... | body read (batch main-099) |
| `0x7000e42b9c` | `0x58` | 11 | clears the conversation follow-up buffer (`0x98`) and the `0x21`-byte buffer, then tail-calls f_70003... | body read (batch main-099) |
| `0x7000e472cc` | `0x1464` | 3 | fielder-missed-catch handler (vtable slot 5): clears its event buffer, fires the next-action fade... | body read (batch main-099) |
| `0x7000e488fc` | `0x78` | 3 | resets the `0x80`-byte result block at `x8` to zero and copies the home-run reason text over the default | body read (batch main-099) |
| `0x7000e4911c` | `0x70` | 0 | steal task update: stores the float at +`0x30`, calls virtual +`0xe0` and returns 1 unless the result... | body read (batch main-099) |
| `0x7000e4918c` | `0xd4` | 0 | steal task tick: subtracts from the +`0x30` timer, strncpy's the task name and returns a comparison... | body read (batch main-099) |
| `0x7000e4ade0` | `0xb0` | 2 | allocates `0x800` bytes for `0x100` records, calls `f_700107bcd0` | body read (batch 117) |
| `0x7000e4ae90` | `0x174` | 0 | vtable slot 9: logs the conversation-kill line and clears the conversation event buffer | body read (batch main-099) |
| `0x7000e4e088` | `0x24` | 0 | destructor: calls `f_70003d4138` then frees object | body read (batch 117) |
| `0x7000e4e0ac` | `0x24` | 0 | destructor: `f_70003d4138` then free, `f_70003e5418` cleanup | body read (batch 117) |
| `0x7000e4e170` | `0x370` | 1 | hash table resize via operator new and `__next_prime` | body read (batch 117) |
| `0x7000e4e4e0` | `0x260` | 1 | allocates aligned node block with bad_array_new_length guard | body read (batch 117) |
| `0x7000e4e740` | `0x1ac` | 1 | copies table then rehashes via `f_7000e4e170` | body read (batch 117) |
| `0x7000e4e8ec` | `0x5c` | 2 | lazily creates the PitchCom object and caches it at +`0xaa0`, returning the existing one if present | body read (batch main-099) |
| `0x7000e4ec08` | `0xf4` | 0 | seeds srand from time, compares state `0x10e`, fades | body read (batch 117) |
| `0x7000e4eef0` | `0x154` | 0 | pitch-com audio bank setup: loads the MRK/TBL/CTL/SKX bank for the PITCHCOM audio marker pool | body read (batch main-099) |
| `0x7000e4f068` | `0x40` | 0 | pitch-com event handler: reports the event id and parameter through `f_70003e92d4` and returns `0xfffc` | body read (batch main-099) |
| `0x7000e4f248` | `0x24` | 0 | deleting destructor: calls `f_7000e4f1b0` then frees | body read (batch 117) |
| `0x7000e4f350` | `0x7a0` | 1 | parses the CrowdEventData table into freshly allocated arrays for the crowd event list | body read (batch main-099) |
| `0x7000e4fb30` | `0x6a8` | 0 | virtual update: memmove then `f_7000dd5b20` dispatch | body read (batch 117) |
| `0x7000e506ec` | `0xa8` | 1 | destructor unbinding slots `0x11e`/`0x123` and freeing | body read (batch 117) |
| `0x7000e507dc` | `0x44` | 1 | destroys and clears object at +`0xab0` | body read (batch 117) |
| `0x7000e50820` | `0xc4c` | 1 | team-standing narrative selector: picks a division/wild-card/prospect/world-series line when the... | body read (batch main-099) |
| `0x7000e530e0` | `0x150` | 1 | rebuilds array of count at +0x0 via operator new[] | body read (batch 117) |
| `0x7000e53230` | `0x1b0` | 1 | copies count-at-+0x0 array into fresh storage | body read (batch 117) |
| `0x7000e53518` | `0xb4` | 2 | resolves the base-runner record at +`0xd48` and passes it under the "base" key to `f_70010e68e0` | body read (batch main-099) |
| `0x7000e53654` | `0xa2c` | 2 | large init: memset/memcpy at +`0x25f34` then `f_7000e54c00` | body read (batch 117) |
| `0x7000e55c80` | `0x3e8` | 2 | fills +`0x2fc` record and copies a name via strcpy | body read (batch 117) |
| `0x7000e59ae0` | `0x170` | 1 | memmoves `0x48` bytes then calls five helpers | body read (batch 117) |
| `0x7000e59c50` | `0x536c` | 0 | large PXP text emitter: formats the play-by-play line into the caller's buffer and dispatches it | body read (batch main-099) |
| `0x7000e5f7f8` | `0x5c8` | 1 | unbinds slots `0x1b`/`0x30` and clears `0x2004` bytes | body read (batch 117) |
| `0x7000e5ffa8` | `0xbc` | 3 | memsets `0xa00` bytes and fills -1 sentinels | body read (batch 117) |
| `0x7000e61918` | `0xb0` | 1 | destructor unbinding slots `0x12c`/`0x3f` and freeing | body read (batch 117) |
| `0x7000e61a10` | `0x40` | 1 | destroys and clears object at +`0xab8` | body read (batch 117) |
| `0x7000e61a50` | `0x2e0` | 1 | allocates and clears array with count at +0x0 | body read (batch 117) |
| `0x7000e62450` | `0xd0` | 1 | frees each element of array at +0x0 via `f_70014bbd4c` | body read (batch 117) |
| `0x7000e62520` | `0x210` | 2 | rebuilds array with count at +`0x10` via operator new[] | body read (batch 117) |
| `0x7000e62730` | `0x210` | 2 | sibling array rebuild with count at +`0x10` | body read (batch 117) |
| `0x7000e62a20` | `0x220` | 1 | third array rebuild with count at +`0x10` | body read (batch 117) |
| `0x7000e62c40` | `0x48c` | 1 | large array rebuild from count at +`0x10` | body read (batch 117) |
| `0x7000e63820` | `0x148` | 1 | HUD field writer: stores the balls/strikes/outs and score values into the widget at +`0x450` then t... | body read (batch main-099) |
| `0x7000e63c00` | `0x30` | 1 | frees singleton at +`0xc48` and clears the slot | body read (batch 118) |
| `0x7000e63c40` | `0x1b8` | 1 | headline widget setter: writes the headline text/team fields at +`0xcd8` and tail-calls `f_7000df0950` | body read (batch main-099) |
| `0x7000e63f08` | `0x38` | 1 | frees member at +0x8 then clears a 16-byte field | body read (batch 118) |
| `0x7000e641c0` | `0xc10` | 1 | extra-innings comeback story: formats the rally-from-behind line into the news buffer | body read (batch main-099) |
| `0x7000e652c0` | `0x920` | 1 | promotion story: picks Double-A/Triple-A and formats the call-up news line | body read (batch main-099) |
| `0x7000e65be0` | `0x11a0` | 1 | clinch story: formats the clinch-title line from strcpy-assembled arguments | body read (batch main-099) |
| `0x7000e66d80` | `0x640` | 1 | trade story: formats the acquire-in-exchange-for line with both player and team names | body read (batch main-099) |
| `0x7000e673c0` | `0xd10` | 1 | designate-for-assignment story: formats the DFA line with the story id `0x13` | body read (batch main-099) |
| `0x7000e680d0` | `0x3f0` | 1 | bullpen story: formats the bullpen ERA and saves line, with a two-decimal ERA | body read (batch main-099) |
| `0x7000e684c0` | `0x270` | 1 | home-run streak story: formats the consecutive-games HR streak line | body read (batch main-099) |
| `0x7000e68730` | `0xc00` | 1 | series story: with the sweep flag formats the runs-per-game and home-run series line | body read (batch main-099) |
| `0x7000e69330` | `0x490` | 1 | league offense story: qsorts the team run totals and formats the three-team top-offense line | body read (batch main-099) |
| `0x7000e6a0a0` | `0x15f0` | 1 | holiday and opening-day story: picks among the Easter/Opening Day templates and formats the netwo... | body read (batch main-099) |
| `0x7000e6b950` | `0x780` | 1 | SCREAM audio library code: prepares the audio text fragment and posts it through the formatter calls | body read (batch main-099) |
| `0x7000e6c0d0` | `0x1114` | 1 | RBI story: formats the collects-N-RBI-in-series line from the box score | body read (batch main-099) |
| `0x7000e6d1e4` | `0x157c` | 1 | hit-streak chase story: builds the shy-of-the-record headline and calls `f_7000e75d30` with the sto... | body read (batch main-099) |
| `0x7000e6e760` | `0x1d60` | 1 | prospect-rank text builder: selects among the MLB Prospect rank variants and formats the tag | body read (batch main-099) |
| `0x7000e704c0` | `0x79c` | 1 | hit-streak story: allocates the argument node and formats the extends-hit-streak line | body read (batch main-099) |
| `0x7000e70c5c` | `0x37c` | 1 | home-run lead story: formats the leading-HR-total and on-pace line | body read (batch main-099) |
| `0x7000e70fd8` | `0x52c` | 1 | Triple Crown story: formats the inches-closer-to-the-Triple-Crown line | body read (batch main-099) |
| `0x7000e71504` | `0xa14` | 1 | record story: formats the ties-Charles-Radbourn single-season win record line | body read (batch main-099) |
| `0x7000e71f18` | `0xd98` | 1 | save-streak record story: formats the ties-Eric-Gagne save streak line | body read (batch main-099) |
| `0x7000e72cb0` | `0x19e0` | 1 | second prospect-rank builder: same rank-variant family over the parameter block at `LD64[x2+0x0]` | body read (batch main-099) |
| `0x7000e74690` | `0xa78` | 1 | news builder whose own string fragment is the user-inventory tag: allocates an 8-byte node and fo... | body read (batch main-099) |
| `0x7000e75108` | `0x6fc` | 1 | strikeout-race story: formats the collects-strikeout-now-tied-for-the-lead line | body read (batch main-099) |
| `0x7000e75804` | `0x52c` | 1 | builds the Triple Crown progress headline, formatting player and stat fragments through the stat-... | body read (batch main-100) |
| `0x7000e75d30` | `0xac` | 13 | copies argument text with strcpy then forwards to `f_7000e80880` | body read (batch 118) |
| `0x7000e75ddc` | `0x84` | 11 | formats a small number with its ordinal suffix by dividing `x1` by 10 and tail-calling `f_700047f10c` | body read (batch main-100) |
| `0x7000e75e60` | `0x60` | 10 | length-checks and searches a substring with strlen and strstr | body read (batch 118) |
| `0x7000e75ec0` | `0x7c0` | 1 | builds the Pitchers of the Month news item, joining several player/team name pairs into one line | body read (batch main-100) |
| `0x7000e76680` | `0x1d10` | 1 | large news-text builder that embeds menu-string fragments and drives six text helpers | body read (batch main-100) |
| `0x7000e78390` | `0x710` | 1 | builds the Top 100 Prospects rankings headline, allocating its text buffer with operator new[] | body read (batch main-100) |
| `0x7000e78aa0` | `0x1bd0` | 1 | builds the MLB Top Prospect Highlight text, joining prospect rank and name fragments with commas | body read (batch main-100) |
| `0x7000e7a670` | `0xd90` | 1 | builds the Opening Day news item; sorts the club list with qsort before writing the text | body read (batch main-100) |
| `0x7000e7b49c` | `0xd64` | 1 | builds the MVP, Cy Young and ROTY Favorites award-prediction headlines from three format strings | body read (batch main-100) |
| `0x7000e7c200` | `0x390` | 1 | builds the season win-total Projection headline, choosing the improve or decrease wording and cop... | body read (batch main-100) |
| `0x7000e7c590` | `0x1eb0` | 1 | builds the closing-in-on-career-strikeouts item using a temporary operator new[] buffer that it f... | body read (batch main-100) |
| `0x7000e7e440` | `0xa50` | 1 | builds the Trade Deadline buyer/seller note and the Teams Reportedly Seeking headline | body read (batch main-100) |
| `0x7000e7ee90` | `0x1b0` | 1 | grows a heap array, reading count at +0x0 and freeing old | body read (batch 118) |
| `0x7000e7f040` | `0x6a0` | 1 | builds a Trade Rumor headline, picking one of three templates and copying team/player names with... | body read (batch main-100) |
| `0x7000e7f6e0` | `0x11a0` | 1 | builds the nine-figure free-agency report headline, choosing between deal and deals | body read (batch main-100) |

</details>
<details>
<summary><code>0x7000e80000</code> – <code>0x7000ebffff</code> · 168 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000e80880` | `0x2b0` | 35 | allocates a `0x10c`-byte text buffer, memsets, strcpy, frees | body read (batch 118) |
| `0x7000e80b30` | `0xd50` | 1 | builds a random challenge text using rand and strcpy | body read (batch 118) |
| `0x7000e81880` | `0x540` | 2 | copies a string list into a new heap buffer | body read (batch 118) |
| `0x7000e81dc0` | `0xc0` | 1 | walks count at +0x0 and copies each string with strcpy | body read (batch 118) |
| `0x7000e81e80` | `0x120` | 1 | zeroes a `0x109`-byte buffer with memset then strcpy | body read (batch 118) |
| `0x7000e81fa0` | `0x594` | 1 | builds the win-series and take-sole-possession-of-first standings headline | body read (batch main-100) |
| `0x7000e82534` | `0x39c` | 1 | builds the losing-streak matchup headline naming both clubs and the games-back deficit | body read (batch main-100) |
| `0x7000e82a40` | `0x58` | 0 | function-local static initialiser guarded at +`0xdb0` | body read (batch 118) |
| `0x7000e82a98` | `0x104` | 0 | converts a small integer to ordinal text in a stack buffer with strncpy; no direct callers | body read (batch main-100) |
| `0x7000e82b9c` | `0xd4` | 4 | formats a number plus ordinal suffix into a stack buffer, dividing with the `0x6667` magic constant | body read (batch main-100) |
| `0x7000e82d80` | `0x10` | 0 | thunk whose only operation is a tail call to the jumbotron layout builder `f_7000e82d90` | body read (batch main-100) |
| `0x7000e82d90` | `0x1d0` | 1 | vtable slot 594: writes the jumbotron panel dropline/notable/percentile fields, then tails f_7000... | body read (batch main-100) |
| `0x7000e83c20` | `0x8d8` | 4 | long inline text-buffer builder that loads the invalid-voice-context error literal; only two calls | body read (batch main-100) |
| `0x7000e844f8` | `0x128` | 1 | validates voice index, copies name with strlen/strcpy, calls `f_7000df0dd4` | body read (batch 118) |
| `0x7000e84d10` | `0x478` | 1 | builds the Last N Games hot/cold player-card lines (batting AVG, OPS, runs) | body read (batch main-100) |
| `0x7000e85188` | `0x8f8` | 1 | builds the career milestone lines for hits and home runs, with the season count in parentheses | body read (batch main-100) |
| `0x7000e85a80` | `0xb74` | 1 | builds a regular-season stat resume line into a `0x308`-byte stack buffer | body read (batch main-100) |
| `0x7000e866b8` | `0x12a8` | 1 | builds the league ranking line that names a player and his average placement | body read (batch main-100) |
| `0x7000e87960` | `0x990` | 1 | builds a player-and-team summary line, copying names with strncpy; one indirect dispatch | body read (batch main-100) |
| `0x7000e882f0` | `0x2250` | 1 | builds the monthly-award accomplishment list (Player/Pitcher/Rookie of the Month), parsing years... | body read (batch main-100) |
| `0x7000e8a540` | `0x434` | 1 | builds the All-Star appearance and vote-ranking lines, ranking through GetAllStarVotePlayerRank | body read (batch main-100) |
| `0x7000e8a974` | `0x18ac` | 1 | builds the single-season home-run record lines, including the broke-the-record sentence | body read (batch main-100) |
| `0x7000e8c220` | `0x16a0` | 1 | builds the extra-base-hit line, switching between Triple and Double phrasing by count | body read (batch main-100) |
| `0x7000e8d8c0` | `0xf6c` | 1 | builds the career-stats-versus-this-opponent lines (AVG, HR, RBI over N at-bats) | body read (batch main-100) |
| `0x7000e8e82c` | `0x1584` | 1 | builds the compact extra-base line combining doubles and triples for the stat card | body read (batch main-100) |
| `0x7000e9016c` | `0x484` | 2 | builds the Silver Slugger award line, appending the most-recent year through `f_7000e999a0` | body read (batch main-100) |
| `0x7000e905f0` | `0x160` | 2 | parses a value with atoi and reads a table at +`0x350` | body read (batch 118) |
| `0x7000e90d50` | `0x12a0` | 1 | builds the online-versus-CPU stat comparison text, selecting wording from the mode strings | body read (batch main-100) |
| `0x7000e91ff0` | `0x1070` | 1 | builds the active-team ranking line; returns early when the pointer at `x0`+0x0 is null | body read (batch main-100) |
| `0x7000e93060` | `0x3c50` | 1 | big stat-line generator: clears the output at +0x0, then emits career-high and All-Star voting lines | body read (batch main-100) |
| `0x7000e96cb0` | `0x160` | 1 | rebuilds an array of `0x18`-byte entries with operator new[] | body read (batch 118) |
| `0x7000e96e10` | `0x280` | 1 | builds a name-plus-qualifier-on-team line using the two-name format | body read (batch main-100) |
| `0x7000e972bc` | `0x2fc` | 1 | builds the two-name-in-team line, copying text with strncpy and writing flags at +0xf and +`0x12` | body read (batch main-100) |
| `0x7000e975b8` | `0x348` | 1 | rolls rand and gates on positive arguments `x1` to `x4` | body read (batch 118) |
| `0x7000e97900` | `0x4bc` | 1 | builds the active-roster stat line from the two-name format, reading the pool at +`0xc29` | body read (batch main-100) |
| `0x7000e97ee0` | `0x394` | 1 | builds the regular-season line, then tails `f_7000e98e40` for the mode-specific block | body read (batch main-100) |
| `0x7000e98274` | `0x50c` | 1 | builds the season extra-base line from doubles and triples counts; zeroes the first output byte | body read (batch main-100) |
| `0x7000e98780` | `0x3d0` | 1 | builds the This Season hit line and prefixes it with POST: for post-season games | body read (batch main-100) |
| `0x7000e98b50` | `0x2f0` | 1 | builds the slash-line summary of average, OPS, home runs and RBI | body read (batch main-100) |
| `0x7000e98e40` | `0x960` | 1 | builds the mode-prefixed stat block, choosing the ONLINE: or VS CPU: prefix | body read (batch main-100) |
| `0x7000e997a0` | `0x200` | 1 | picks a random index and strcpy-copies text into +`0x6b50` | body read (batch 118) |
| `0x7000e999a0` | `0x1bc` | 1 | appends the Most Recent year line with strcat and zeroes the `0xc0`..`0xf0` output fields | body read (batch main-100) |
| `0x7000e99b5c` | `0x4f4` | 1 | builds a wins-losses record line, testing `x3` for the optional suffix pointer | body read (batch main-100) |
| `0x7000e9a050` | `0x3fc` | 1 | builds a label-and-value line with snprintf for the record field | body read (batch main-100) |
| `0x7000e9a44c` | `0x54` | 1 | recursively frees a binary tree, freeing data at +`0x30` | body read (batch 118) |
| `0x7000e9a770` | `0x700` | 1 | builds a one-decimal rating line from the values reached through `x8`+`0x104` and `x8`+`0x13c` | body read (batch main-100) |
| `0x7000e9ae70` | `0x10` | 0 | thunk whose only operation is a tail call to the preseason-value layout builder `f_7000e9ae80` | body read (batch main-100) |
| `0x7000e9ae80` | `0x250` | 1 | vtable slot 595: writes the preseason/midseason stat panel fields, then tails `f_7000df0950` | body read (batch main-100) |
| `0x7000e9b510` | `0xad0` | 1 | scans a stat string for the literal 2020 with strstr, then formats the result; one indirect dispatch | body read (batch main-100) |
| `0x7000e9bfe0` | `0xe00` | 1 | builds a two-name attribution line, delegating the date-aware part to `f_7000ea03a0` | body read (batch main-100) |
| `0x7000e9cde0` | `0xc70` | 1 | builds another two-name stat line, refilling the text through `f_7000ea0120` and `f_70007679b4` | body read (batch main-100) |
| `0x7000e9e790` | `0xa24` | 1 | builds a two-name stat line for the next category; early-returns when `x1` is null | body read (batch main-100) |
| `0x7000e9fee0` | `0x240` | 1 | allocates and copies a list node with operator new/strcpy/memset | body read (batch 118) |
| `0x7000ea0120` | `0x280` | 9 | builds a list of `LD16[x0+0x98]` entries with operator new and strcpy | body read (batch 118) |
| `0x7000ea03a0` | `0x1040` | 1 | builds the date-attributed stat text, scanning for the literal 2020 with strstr | body read (batch main-100) |
| `0x7000ea13e0` | `0xf10` | 1 | date-aware stat text builder like `f_7000ea03a0`, saving one fewer register pair | body read (batch main-100) |
| `0x7000ea22f0` | `0xa30` | 1 | computes geometry with pow and sqrtf, calls `f_7000ea2d20` | body read (batch 118) |
| `0x7000ea3128` | `0x738` | 2 | evaluates an interpolation curve with powf and float fused multiply-add | body read (batch 118) |
| `0x7000ea3860` | `0xea8` | 1 | large float model update calling `f_7000ea4708`, sqrtf and pow | body read (batch 118) |
| `0x7000ea51b0` | `0x180` | 2 | indexes a 16-byte-element array, growing it with operator new[] | body read (batch 118) |
| `0x7000ea5a9c` | `0x44` | 1 | recursively frees a tree of nodes via free | body read (batch 118) |
| `0x7000ea5ae0` | `0x10` | 0 | thunk whose only operation is a tail call to the storyline-logo layout builder `f_7000ea5af0` | body read (batch main-100) |
| `0x7000ea5af0` | `0x1b8` | 1 | vtable slot 596: writes the storyline panel text/team/logo/count fields, then tails `f_7000df0950` | body read (batch main-100) |
| `0x7000ea5d90` | `0x38` | 1 | frees member at +0x8 then clears a 16-byte field | body read (batch 118) |
| `0x7000ea6078` | `0x22c` | 1 | builds the Starting Pitching Duel preview line naming both starters and their clubs | body read (batch main-100) |
| `0x7000ea62a4` | `0x28c` | 1 | builds the brooms-out sweep line when the series length equals 3 | body read (batch main-100) |
| `0x7000ea6530` | `0xfb0` | 1 | builds the pitcher-looks-to-snap-a-losing-streak matchup line | body read (batch main-100) |
| `0x7000ea74e0` | `0x1230` | 1 | builds the enters-tie-for-the-league-home-run-lead line | body read (batch main-100) |
| `0x7000ea8710` | `0x690` | 1 | builds the extra-inning loss-streak note, selecting the extra-inning wording | body read (batch main-100) |
| `0x7000ea8da0` | `0x908` | 1 | builds the last-N-games team form line with runs per game, average and home runs | body read (batch main-100) |
| `0x7000ea96a8` | `0x420` | 1 | builds the possible-postseason-preview note for an early-season matchup | body read (batch main-100) |
| `0x7000ea9ac8` | `0xe5c` | 1 | builds the player-wins-Pitcher-of-the-Month-Award line | body read (batch main-100) |
| `0x7000eaa924` | `0x740` | 1 | builds the last-N-games record line, choosing extend or snap wording from the int at +`0x18` | body read (batch main-100) |
| `0x7000eab064` | `0xa20` | 1 | builds the Wild Card positioning line for two clubs from the pool at +`0x998` | body read (batch main-100) |
| `0x7000eaba84` | `0x29c` | 1 | emits the draft-day or deadline-day headline, picking between the two fixed sentences | body read (batch main-100) |
| `0x7000eac2d0` | `0x100` | 2 | copies six arguments into a record at +`0x24`, calls `f_7000eac850` | body read (batch 118) |
| `0x7000eac850` | `0x3ac` | 11 | builds a `0x128`-byte text record with new[], memset, strcpy, free | body read (batch 118) |
| `0x7000eacc58` | `0x4c` | 3 | destructor: restores vtable at +`0x98`, frees +`0xb8`, calls `f_70007e10f0` | body read (batch 118) |
| `0x7000eaccac` | `0x24` | 0 | deleting destructor: calls `f_7000eacc58` then frees the object | body read (batch 118) |
| `0x7000eaccd0` | `0x28` | 0 | adjusting deleting destructor for the +`0x98` subobject, then free | body read (batch 118) |
| `0x7000eacd00` | `0xa0` | 1 | GameLog text-box constructor: sets +`0xd4` = 0xe, clears +`0x100` and configures the text callbacks | body read (batch main-100) |
| `0x7000eace64` | `0x44` | 0 | parses an integer argument with atoi and calls `f_7000ead89c` | body read (batch 118) |
| `0x7000eaceb4` | `0x1b0` | 0 | clamps index at +`0xfc` to 1..11 and strcmp-compares a name | body read (batch 118) |
| `0x7000ead064` | `0x9c` | 0 | clamps index at +`0xfc` to 0..10 then strcmp-compares a name | body read (batch 118) |
| `0x7000ead110` | `0x10` | 1 | thunk whose only operation is a tail call to the strategy-panel layout builder `f_7000ead120` | body read (batch main-100) |
| `0x7000ead120` | `0x138` | 1 | vtable slot 597: writes the strategy panel lineup/bench/at-bat-logo fields, then tails `f_7000df0950` | body read (batch main-100) |
| `0x7000ead368` | `0x180` | 2 | formats the score line from the index at +`0xf8` over `0x58`-byte records, comparing names with strcmp | body read (batch main-100) |
| `0x7000ead4e8` | `0x1c4` | 1 | constructor: installs vtable at +0x0 and memsets member state | body read (batch 118) |
| `0x7000ead700` | `0x24` | 0 | deleting destructor: calls `f_7000ead6ac` then frees the object | body read (batch 118) |
| `0x7000ead724` | `0x28` | 0 | adjusting deleting destructor for the +`0x98` subobject, then free | body read (batch 118) |
| `0x7000ead74c` | `0x28` | 0 | resets object: memset `0x2710` bytes at +`0x278`, clears +`0x200` | body read (batch 118) |
| `0x7000ead89c` | `0xe8` | 3 | Strategy Text Box constructor: clears +`0xf0` and formats the label text at +`0xf8` with snprintf | body read (batch main-100) |
| `0x7000eadd54` | `0x24` | 0 | deleting destructor: calls `f_7000eadd00` then frees the object | body read (batch 118) |
| `0x7000eadd78` | `0x28` | 0 | adjusting deleting destructor clearing +`0xe0` before freeing | body read (batch 118) |
| `0x7000eae4b8` | 0xc | 0 | returns the GameLog literal plus `0x581` as this panel's name string | body read (batch main-100) |
| `0x7000eae570` | 0xc | 0 | returns the Controls literal plus `0x60d` as this panel's name string | body read (batch main-100) |
| `0x7000eae5a0` | 0xc | 0 | returns the BattingOrder literal plus `0x483` as this panel's name string | body read (batch main-100) |
| `0x7000eae5d0` | 0x4 | 0 | operator delete thunk: tail-calls free on this; vtable slot 1 | body read (batch main-100) |
| `0x7000eae700` | 0x4 | 0 | operator delete thunk: tail-calls free on this; vtable slot 1 | body read (batch main-100) |
| `0x7000eae8dc` | `0x24` | 0 | deleting destructor: calls `f_7000eae8bc` then frees the object | body read (batch 118) |
| `0x7000eaf0e0` | `0x44` | 0 | BaseGroup setup: stores a zero float at +`0x38`, builds the named node via `f_7000dc86ac` and calls f... | body read (batch main-100) |
| `0x7000eaf23c` | `0xac` | 1 | toggles the TURN_OFF visibility label from the flag at +`0x28` through four UI helpers | body read (batch main-100) |
| `0x7000eaf2e8` | `0x1f8` | 2 | updates the BaseGroup scene object: walks the list at +`0x6a8` of the object at +0x8, then tails f_... | body read (batch main-100) |
| `0x7000eaf4e0` | `0xb0` | 1 | the same TURN_OFF label toggle for the flag at +`0x2c` and the child object at +`0x10`; three trap sites | body read (batch main-100) |
| `0x7000eaf590` | `0x474` | 1 | places the base and runner locator nodes in the field scene by name lookup | body read (batch main-100) |
| `0x7000eafa04` | `0xc0` | 1 | toggles the TEXT_OFF label from the flag at +`0x30` and the child object at +`0x18` | body read (batch main-100) |
| `0x7000eafac4` | `0x44` | 1 | animates the float at +`0x3c` down by the +`0xcd0` value and pushes the TEXT_OFF label | body read (batch main-100) |
| `0x7000eafb08` | `0x88` | 1 | restores the float at +`0x3c` and writes the TEXT_ON label, copying text with strncpy | body read (batch main-100) |
| `0x7000eafbe0` | `0x30` | 0 | refreshes the UPDATE label only for event ids `0x13f` and `0x51` while the object at `x2`+0x8 exists | body read (batch main-100) |
| `0x7000eafc10` | `0x10` | 0 | thunk whose only operation is a tail call to the feedback-panel layout builder `f_7000eafc20` | body read (batch main-100) |
| `0x7000eafc20` | `0xc8` | 1 | vtable slot 598: fills the pitch-feedback panel text/subtext/pip/zone fields, then tails `f_7000df`... | body read (batch main-100) |
| `0x7000eb0528` | `0x4f8` | 1 | per-frame score-post wait: logs the waiting message, builds a timestamp and polls the score-post... | body read (batch main-100) |
| `0x7000eb0a20` | `0x1d4` | 1 | builds the seconds-suffix clock string into a `0xff`-byte stack buffer | body read (batch main-100) |
| `0x7000eb108c` | `0xe4` | 5 | returns 1 while the online score post is still running and 0 once it is done | body read (batch main-100) |
| `0x7000eb1544` | `0x84` | 1 | shows the re-connect-account prompt when the account check comes back false | body read (batch main-100) |
| `0x7000eb2ac0` | 0x4 | 0 | operator delete thunk: tail-calls free on this; vtable slot 1 | body read (batch main-100) |
| `0x7000eb2ae0` | `0x180` | 2 | stores the message-box state at +0x4 and shows the teammate-quit text through the display helper | body read (batch main-100) |
| `0x7000eb2c60` | `0x10` | 0 | thunk whose only operation is a tail call to the opponent-panel layout builder `f_7000eb2c70` | body read (batch main-100) |
| `0x7000eb2c70` | `0x1fc` | 1 | vtable slot 599: writes the opponent panel pause times, level, captain and pause flags, then tail... | body read (batch main-100) |
| `0x7000eb2e6c` | `0x290` | 1 | loads the DisplayText UI resource, builds the message with snprintf and hands it to `f_7000eb2ae0` | body read (batch main-100) |
| `0x7000eb3198` | `0x24` | 0 | deleting destructor: calls `f_7000eb30fc` then frees the object | body read (batch 118) |
| `0x7000eb31bc` | `0x434` | 1 | fills a two-part label with a seconds suffix, resetting and refilling the text nodes around f_700... | body read (batch main-100) |
| `0x7000eb3668` | `0x52c` | 1 | TurnOFFMessageBox handler: jumps through a byte table on the box id at +`0x1c` minus 4 to hide the... | body read (batch main-100) |
| `0x7000eb3b94` | `0xbc` | 7 | logs the turn-off of message box id from +`0x18` and forwards the hide to `f_7000899ae4` | body read (batch main-100) |
| `0x7000eb3c50` | `0x14c` | 5 | logs the turn-on of a message box with both ids, then shows it through the display helpers | body read (batch main-100) |
| `0x7000eb3d9c` | `0x320` | 1 | second turn-off path: handles box ids 2 and 5 with separate teardown branches | body read (batch main-100) |
| `0x7000eb4318` | `0x29c` | 0 | message-box button handler: sends the two select buttons to the turn-off paths `f_7000eb3668` and f... | body read (batch main-100) |
| `0x7000eb46d8` | 0x4 | 0 | operator delete thunk: tail-calls free on this; vtable slot 1 | body read (batch main-100) |
| `0x7000eb4724` | `0x14c` | 0 | parses an argument with atoi then updates via `f_700065efb0`/`f_700065f2e0` | body read (batch 118) |
| `0x7000eb4870` | `0x170` | 0 | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | body read (batch 118) |
| `0x7000eb49e0` | `0x15c` | 0 | parses an argument with atoi then updates via `f_700065efb0`/`f_700065f8e0` | body read (batch 118) |
| `0x7000eb4b3c` | `0x1b8` | 0 | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | body read (batch 118) |
| `0x7000eb4cf4` | `0x1b8` | 0 | parses an argument with atoi, calls `f_7001868870` and `f_700065f2e0` | body read (batch 118) |
| `0x7000eb5294` | `0x12c` | 0 | sets supported controller style 3 and initialises once | body read (batch 118) |
| `0x7000eb53f0` | `0x48` | 0 | parses an argument with atoi and sends it to `f_70005e6b40` | body read (batch 118) |
| `0x7000eb5438` | `0x48` | 0 | parses an argument with atoi and sends it to `f_70005e6b40` | body read (batch 118) |
| `0x7000eb54b0` | `0x10` | 0 | thunk whose only operation is a tail call to the dummy-panel layout builder `f_7000eb54c0` | body read (batch main-100) |
| `0x7000eb54c0` | `0x70` | 1 | vtable slot 600: writes the dummy panel pointers and a size of `0x20`, then tails `f_7000df0950` | body read (batch main-100) |
| `0x7000eb5628` | `0x24` | 0 | deleting destructor: calls `f_7000eb5624` then frees the object | body read (batch 118) |
| `0x7000eb5654` | 0xc | 0 | name getter: returns the address of the `"OnRamp_Panels"` literal at `x0`+`0x1e9` | body read (batch main-101) |
| `0x7000eb5684` | 0x4 | 0 | deleting-destructor thunk: tail-calls free on `x0` (vtable slot 1 of 6) | body read (batch main-101) |
| `0x7000eb57c0` | `0x10` | 0 | tail-call stub into `f_7000eb57d0`, the function that quotes "Both Foul Poles" | body read (batch main-101) |
| `0x7000eb57d0` | `0x10c0` | 1 | stadium-creator prop setup: fills the "Create Prop"/"Stadium"/"Camera" option tables, then tail-c... | body read (batch main-101) |
| `0x7000eb6890` | `0x224` | 1 | grows a vector of 8-byte elements with operator new and memmove | body read (batch 118) |
| `0x7000eb6b74` | `0x144` | 1 | inserts into a vector using memcpy/memmove, operator new and delete | body read (batch 118) |
| `0x7000eb6cb8` | 0x4 | 1 | free thunk: single tail call to free; vtable slot 1 of 6 | body read (batch main-101) |
| `0x7000eb6cd8` | 0x4 | 0 | free thunk for the next sibling vtable: one tail call to free; slot 1 of 6 | body read (batch main-101) |
| `0x7000eb6e10` | `0x260` | 1 | allocates aligned storage with operator new, throwing bad_array_new_length | body read (batch 118) |
| `0x7000eb72b0` | 0x4 | 0 | free thunk: single tail call to free (stadium-creator vtable slot 1) | body read (batch main-101) |
| `0x7000eb72b4` | 0xc | 0 | state-name getter: returns the address of the `"GAME_STATE_STADIUM_CREATOR"` literal at `x0`+`0x4d0` | body read (batch main-101) |
| `0x7000eb7370` | `0x10` | 0 | tail-call stub into `f_7000eb7380`, the lineup-position builder | body read (batch main-101) |
| `0x7000eb7380` | `0xc8` | 1 | lineup-position setup: zeroes the +`0xb0`..+`0xf0` slots of the +`0xab0` object and copies `0x20` bytes f... | body read (batch main-101) |
| `0x7000eb77d8` | `0xb4` | 0 | virtual voice-parameter setter with strlen check, calls `f_7000df0f50` | body read (batch 118) |
| `0x7000eb788c` | `0xac` | 0 | virtual voice-parameter setter variant, calls `f_7000df0f50` | body read (batch 118) |
| `0x7000eb7978` | `0x68` | 0 | TodaysGames screen init: calls `f_700075aaac` on the +`0x98` sub-object and fetches text id `0xd06` | body read (batch main-101) |
| `0x7000eb79e0` | `0xbc` | 0 | builds a path with `f_7000497130`, puts, clears flag at +`0xa90` | body read (batch 118) |
| `0x7000eb7a9c` | `0xe0` | 0 | prints with puts then builds a %s/%s path via `f_7000497130` | body read (batch 118) |
| `0x7000eb7c64` | `0x24` | 0 | deleting destructor: calls `f_70007e10f0` then frees the object | body read (batch 118) |
| `0x7000eb7c88` | 0xc | 0 | name getter: returns the address of the "TodaysGames" literal at `x0`+`0x186` | body read (batch main-101) |
| `0x7000eb7cb8` | 0x4 | 0 | free thunk: one tail call to free; slot 1 of the TodaysGames helper vtable | body read (batch main-101) |
| `0x7000eb7de8` | `0x34` | 1 | allocates one byte, constructs via `f_7000eb7e68`, stores at +`0x478` | body read (batch 118) |
| `0x7000eb7e1c` | `0x3c` | 1 | destroys the object at +`0x478` via `f_7000eb7eb4` and free | body read (batch 118) |
| `0x7000eb9760` | `0x1a70` | 1 | at-bat assignment pass: logs "Pitcher in DH game does not get at-bats assigned." after 1,630 elid... | body read (batch main-101) |
| `0x7000ebb854` | `0xb0` | 1 | creates the object for slot +`0x480` via operator new and `f_70005e6830` | body read (batch 118) |
| `0x7000ebb904` | `0x90` | 1 | destroys slot +`0x480`: frees, unregisters id `0x11b` | body read (batch 118) |
| `0x7000ebbc04` | `0x814` | 2 | at-bat record handler: reads the type byte at +0xe and builds the recorded-at-bat message via f_7... | body read (batch main-101) |
| `0x7000ebc418` | `0x198` | 1 | overturned-call path: skips when the +`0xe58` object is null, else builds the removed-at-bat messag... | body read (batch main-101) |
| `0x7000ebc5b0` | `0x1ac` | 2 | pinch-runner at-bat branch: only for `x2` <= 2, logs through `f_7001833948` and `f_7000505298`'s format | body read (batch main-101) |

</details>
<details>
<summary><code>0x7000ec0000</code> – <code>0x7000efffff</code> · 138 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000ec037c` | `0x28` | 1 | stores `x0` into the +`0xb48` slot and tail-calls `f_70004b8eb8` with the "onlineig" display text at +0... | body read (batch main-101) |
| `0x7000ec4f1c` | `0x14` | 1 | `std::vector` length-error path: calls the throw helper `f_700000e650` for the +`0x4c0` vector, then ch... | body read (batch main-101) |
| `0x7000ec4f30` | `0x14` | 2 | second `std::vector` length-error helper: calls `f_700000e650` on the +`0x4c0` vector then chains to f_... | body read (batch main-101) |
| `0x7000ec4f44` | `0x1c` | 2 | `std::vector` length-error helper: calls `f_700000e650` for the +`0x4c0` vector and returns; 2 traps | body read (batch main-101) |
| `0x7000ec4f60` | `0x10` | 0 | tail-call stub into `f_7000ec4f70`, the half-inning table builder | body read (batch main-101) |
| `0x7000ec4f70` | `0xcb4` | 1 | half-inning table data: writes the CURRENT_PITCHER/CURRENT_BATTER/AB_OFFSET keys, then tail-calls... | body read (batch main-101) |
| `0x7000ec5c24` | `0x3a00` | 1 | very large routine (3,688 elided ops) that quotes "Found Home!" and "Tonight" and ends by calling... | body read (batch main-101) |
| `0x7000ec9ec0` | `0x7a8` | 1 | builds a player-name block: zeroes +0x8/+`0x1c`/+`0xe0`/+`0xf0` and picks among "Goldy", "Vladdy Jr.",... | body read (batch main-101) |
| `0x7000ecb164` | `0x19c` | 0 | help overlay constructor: allocates `0x40` bytes, loads the help layout ("help-ig") and installs it... | body read (batch main-101) |
| `0x7000ecc890` | `0x134` | 0 | clears the help override: runs `f_70004ef9d4`(`"Help_ClearOverride"`) and `f_70010ad304`, then nulls th... | body read (batch main-101) |
| `0x7000eccb30` | 0x4 | 0 | functor deleting-destructor thunk: tail-calls free (vtable slot 1 of 7) | body read (batch main-101) |
| `0x7000eccb6c` | 0x4 | 0 | functor destroy thunk: one tail call to free (slot 5) | body read (batch main-101) |
| `0x7000eccb94` | 0x4 | 0 | second functor's destroy thunk: tail-calls free (vtable `0x70021dbc38` slot 1) | body read (batch main-101) |
| `0x7000eccbd0` | 0x4 | 0 | second functor's destroy thunk: one tail call to free (slot 5) | body read (batch main-101) |
| `0x7000ecda2c` | `0x168` | 1 | manager-signal selector: stores `x1` at +`0x34` and picks "Offspeed"/"Fastball"/"Steal Situation" fro... | body read (batch main-101) |
| `0x7000ecdc10` | `0x10` | 0 | tail-call stub into `f_7000ecdc20`, the challenge-timer builder | body read (batch main-101) |
| `0x7000ecdc20` | `0x16c` | 1 | challenge-timer screen data: writes the CHALLENGE_TIMER/CALL/RESULT/TEAM/TIP_HEADER keys, then ta... | body read (batch main-101) |
| `0x7000ecdd8c` | `0x420` | 1 | manager-suggestion prompt: formats ":%02d To Challenge" around "Manager Suggestion" and clears th... | body read (batch main-101) |
| `0x7000ece240` | `0x10` | 0 | tail-call stub into `f_7000ece250`, the confirm-bar builder | body read (batch main-101) |
| `0x7000ece250` | `0x2dc` | 1 | confirm-bar screen data: writes ACCEPT/CANCEL_CONFIRM_BAR_* and MESSAGE keys from +`0xe98`, then ta... | body read (batch main-101) |
| `0x7000ece52c` | `0x570` | 1 | Game Complete summary: strncpy's the title and formats "Game %d Complete" before `f_70008e0510`/f_7... | body read (batch main-101) |
| `0x7000ecea9c` | `0x47c` | 0 | MomentResult screen build: tests `f_7000d88258`(`0x22`) and fills the +0x8 panel (217 elided ops) | body read (batch main-101) |
| `0x7000ecf0c8` | `0xa8` | 0 | menu "Quit" action: copies the label and calls `f_7000d1f898`, then `f_7000ecf714` with the +`0x7e8` ob... | body read (batch main-101) |
| `0x7000ecf170` | `0x64` | 0 | "Retry" action: copies `0xff` bytes from the label at +`0x58`, then calls `f_7000ecf714` and touches +0... | body read (batch main-101) |
| `0x7000ecf1d4` | `0x80` | 0 | "RetryTutorial" action: copies the label at +`0x35b`, then runs `f_7000ecf714` and `f_7001080700` | body read (batch main-101) |
| `0x7000ecf350` | `0x268` | 0 | parses the moment result ("response"/"goals"/"criteria"/"status") and stashes the criteria, warni... | body read (batch main-101) |
| `0x7000ecf5b8` | `0xa4` | 1 | "Skip to Next Episode" action: reads the +`0x7e8` object and copies the "Skip to Next Episode & Qui... | body read (batch main-101) |
| `0x7000ecf6f8` | `0x1c` | 1 | forwards the "ExitScreen" name (`0xff` max) to `f_700089d4e0` on the +0x8 widget | body read (batch main-101) |
| `0x7000ecf714` | `0xc0` | 4 | handles a storyline-failure selection and copies its label | body read (batch 119) |
| `0x7000ecf7d4` | `0x64` | 0 | MomentResult destructor: points `x0` at the +`0x808` sub-object, zeroes the +`0x790` slot and detaches... | body read (batch main-101) |
| `0x7000ecf8c8` | 0xc | 0 | name getter: returns the address of the "MomentResult" literal at `x0`+`0x53c` | body read (batch main-101) |
| `0x7000ecfd8c` | `0x8c` | 3 | Exit handler: when the +`0x10` state is 1 or 2 it stores 3, then calls `f_70000a7fa0` and `f_700089d4e`... | body read (batch main-101) |
| `0x7000ecfe18` | `0x20` | 1 | shows the auto-pitching widget: clears +`0x18` then sends the "ShowAutoPitching" name (`0xff`) to f_7... | body read (batch main-101) |
| `0x7000ecfe38` | `0x24` | 2 | hides auto-pitching: stores `x8` at +`0x18` and sends "HideAutoPitching" to the +0x8 widget | body read (batch main-101) |
| `0x7000ecfe5c` | `0x24` | 1 | shows auto-hitting: sets +`0x18` to 1 and sends the "ShowAutoHitting" name at +`0xf7c` | body read (batch main-101) |
| `0x7000ecfe80` | `0x24` | 2 | hides auto-hitting: stores `x8` at +`0x18` and sends "HideAutoHitting" at +`0x369` to `f_700089d4e0` | body read (batch main-101) |
| `0x7000ecfea4` | `0xdc` | 3 | picks "PlayScoreAnim" when the +`0x28` value equals `x2`, otherwise "PlayGoalChangeAnim", through f_7... | body read (batch main-101) |
| `0x7000ecff80` | `0x10` | 0 | tail-call stub into `f_7000ecff90`, the CHALLENGE_SCORE_NEXT builder | body read (batch main-101) |
| `0x7000ecff90` | `0x134` | 1 | warm-up screen data: writes IS_WARM/WARMTH/WARMUP_PITCHES/ON_RAMP_* keys from +`0xc0`, then f_7000d... | body read (batch main-101) |
| `0x7000ed0350` | `0x268` | 0 | options-on-ramp enter: resets +`0x26`/+`0x30`, calls `f_7000a83284` and logs "ATT_SCREEN: OptionsOnRamp." | body read (batch main-101) |
| `0x7000ed12b8` | `0x130` | 1 | shows the AutoPitching and AutoHitting rows, stores +`0x1c` | body read (batch 119) |
| `0x7000ed1738` | `0xc8` | 1 | hides the AutoPitching and AutoHitting rows, stores +`0x1c` | body read (batch 119) |
| `0x7000ed20cc` | 0x4 | 0 | free thunk for the options-on-ramp object: one tail call to free | body read (batch main-101) |
| `0x7000ed20d0` | 0xc | 0 | state-name getter: returns the address of the `"GAME_STATE_OPTIONS_ON_RAMP"` literal at `x0`+`0x279` | body read (batch main-101) |
| `0x7000ed2174` | 0x8 | 0 | deleting destructor: subtracts the `0x10`-byte base offset from `x0` and tail-calls free | body read (batch main-101) |
| `0x7000ed3720` | `0xa10` | 1 | formats the `"%2.1f"` readout: calls `f_7001824b74`(`0x13`) then the `f_70007454f4`/`f_7000745edc` text hel... | body read (batch main-101) |
| `0x7000ed4e50` | `0x640` | 4 | dispatcher: calls `f_70008e0510`, then the "mlb26" helpers `f_7000edad40` and `f_7000edae60`, finishing... | body read (batch main-101) |
| `0x7000ed54b0` | `0x54` | 1 | waits for the score post and logs the waiting message | body read (batch 119) |
| `0x7000ed562c` | `0x20c` | 1 | pitcher-change confirmation: formats the bring-in prompt and "Do you still want to change pitcher... | body read (batch main-101) |
| `0x7000ed5838` | `0x78` | 1 | posting-result screen: clears +`0x32` and shows "Posting Result"/"Please wait..." via `f_70008a78ac`... | body read (batch main-101) |
| `0x7000ed8c30` | `0x1be0` | 5 | very large play-result formatter (1,631 elided ops) that names "Home Run", "Sacrifice Fly" and "S... | body read (batch main-101) |
| `0x7000eda810` | `0x228` | 0 | builds the slugging-percentage percentile block | body read (batch 119) |
| `0x7000edab90` | `0x1b0` | 0 | builds the innings-pitched percentile block | body read (batch 119) |
| `0x7000edad40` | `0x120` | 1 | builds the "mlb26" user-id query: calls `f_70009aa190` (the h_user_id query builder) and reuses it... | body read (batch main-101) |
| `0x7000edae60` | `0x120` | 1 | twin of the mlb26 query builder: same body but calls `f_70009aa650` instead of `f_70009aa190` | body read (batch main-101) |
| `0x7000edcc20` | `0x3c0` | 2 | formats a "%d for %d, %s" line, passing the object at +`0x998` and a stack slot to `f_700181cac4` | body read (batch main-102) |
| `0x7000edea30` | `0x35c` | 5 | formats a text line with sprintf and `f_7001824b74` | body read (batch 120) |
| `0x7000edf394` | `0x170` | 0 | parses an int argument and builds a CROSS\Movies path | body read (batch 120) |
| `0x7000edf504` | `0x170` | 0 | parses an int argument and builds a CROSS\Movies path | body read (batch 120) |
| `0x7000edfbd0` | `0x3c` | 0 | atoi argument forwarded to `f_7000d4bec0` | body read (batch 120) |
| `0x7000edfc74` | `0xd8` | 0 | compares a team string with "DEFENSE"/"OFFENSE" via strcmp and picks a branch from the result | body read (batch main-102) |
| `0x7000edfd4c` | `0x78` | 0 | checks byte +`0x125` on two objects and logs no pitchers left | body read (batch 120) |
| `0x7000edfdc4` | `0x124` | 0 | same HOME/AWAY side lookup as `f_7000edfc74` but also parses the trailing number with atoi | body read (batch main-102) |
| `0x7000edffcc` | `0x138` | 0 | guarded static initialisation calling `f_70005398c0` | body read (batch 120) |
| `0x7000ee0614` | `0x4c` | 0 | maps an atoi argument to `0x2bc` and calls `f_70005e6b40` | body read (batch 120) |
| `0x7000ee08d4` | `0x114` | 0 | fills a stack struct from the "player"/`"player_num"` UI fields, based at `x0`+`0xd71` | body read (batch main-102) |
| `0x7000ee09e8` | `0x50` | 0 | tests a field against "right" with strcmp and calls one of the two `f_70002ea` setters afterwards | body read (batch main-102) |
| `0x7000ee0a38` | `0x1e0` | 0 | maps a mode/team string ("REGIONAL", "REPLAY", "DEFENSE", "HOME") to a branch, then calls f_7000e... | body read (batch main-102) |
| `0x7000ee0c84` | `0x9c` | 0 | compares the argument against "FIRST" and "SECOND" with strcmp and returns a 0/1 flag | body read (batch main-102) |
| `0x7000ee0d20` | `0x84` | 0 | looks up time_capsule_id and calls `f_7000a6d050` | body read (batch 120) |
| `0x7000ee0e30` | `0x1940` | 1 | builds the player card text for "Career AVG"/"Season", reading the record behind +`0x6a0` | body read (batch main-102) |
| `0x7000ee2770` | `0x1a8` | 2 | formats a line with sprintf via `f_7001860370` and `f_700185c0f0` | body read (batch 120) |
| `0x7000ee2918` | `0xc8` | 4 | formats an ordinal `"%dth"` string with sprintf, choosing the suffix from ranges below 0xb and `0x65` | body read (batch main-102) |
| `0x7000ee2bb0` | `0x23c0` | 1 | builds the "Lineup Outlook"/"Projections" screen text pool; 3 indirect calls, 1998 elided ops | body read (batch main-102) |
| `0x7000ee4f70` | `0x2f4` | 1 | copies one of two strings with tail strcpy | body read (batch 120) |
| `0x7000ee52a0` | `0x18` | 1 | strcpy-shaped: copies `x1` into +`0x172` or +`0x272` of the object depending on a zero test | body read (batch main-102) |
| `0x7000ee52b8` | `0x18` | 1 | strcpy-shaped twin: copies `x1` into +`0x372` or +`0x472` depending on a zero test | body read (batch main-102) |
| `0x7000ee52d0` | `0xbc` | 0 | reads an atoi argument and copies it with strncpy | body read (batch 120) |
| `0x7000ee538c` | `0x186c` | 0 | builds the presentation transition names ("Trans") for replay and inning cutscenes from the argum... | body read (batch main-102) |
| `0x7000ee71dc` | `0x34` | 0 | atoi argument forwarded to `f_7000ee7210` | body read (batch 120) |
| `0x7000ee75ec` | 0x4 | 0 | vtable slot 1 destructor for `0x70021dc038`: tail-calls free | body read (batch main-102) |
| `0x7000ee7eb4` | `0xd8` | 1 | after `f_7000d1fdec` test fires ACT_SHOW_BASERUNNING_MSG | body read (batch 120) |
| `0x7000ee8960` | `0x10` | 0 | one-line forwarder to the `"OSD_MOVIE_FILE_NAME"` control setup `f_7000ee8970` | body read (batch main-102) |
| `0x7000ee8970` | `0x352c` | 1 | 13 KB control builder: registers the "PLAYER"/"SCORER"/`"OSD_MOVIE_FILE_NAME"` keys then tail-calls... | body read (batch main-102) |
| `0x7000eebef8` | `0x24` | 0 | deleting destructor calling `f_7000eebed8` then free | body read (batch 120) |
| `0x7000eebf38` | `0xc828` | 0 | 51 KB slot-2 body of the online/pause screen: draws "Press ^b0^ To Exit", 54 indirect calls | body read (batch main-102) |
| `0x7000ef8760` | `0x4a0` | 1 | formats the " %s %d, %s %d (F%d)" score line into a stack buffer using strncpy | body read (batch main-102) |
| `0x7000ef8c00` | `0x46c` | 1 | builds the pitcher decision line, defaulting to "NO DECISION", and copies it with strncpy | body read (batch main-102) |
| `0x7000ef906c` | `0x254` | 1 | builds the series summary text ("Series Tied %d-%d", default "Game 1") and tail-calls `f_7000000f10` | body read (batch main-102) |
| `0x7000ef92c0` | `0xd0` | 1 | measures the string at `x0` with strlen before copying | body read (batch 120) |
| `0x7000ef9390` | `0xd8` | 4 | replaces a string using operator new[], strcpy and free | body read (batch 120) |
| `0x7000ef94f0` | 0x4 | 0 | vtable slot 4: one-line tail-call to `f_7000def9b0`, the `"NAME="` setter | body read (batch main-102) |
| `0x7000ef9500` | `0x358` | 0 | formats the resize-handle names `"RSZred%d"`/`"RSZblu%d"`/`"RSZblank%d"` with sprintf | body read (batch main-102) |
| `0x7000ef9878` | `0x130` | 0 | computes an atan2f direction and returns 6 or 7 | body read (batch 120) |
| `0x7000ef99a8` | `0x28` | 0 | logs an int pair via `f_7000f43efc` using format %d for %d | body read (batch 120) |
| `0x7000ef99d0` | `0x60` | 1 | constructs the "OnlinePause" child widget and stores it at +`0x98` of the object | body read (batch main-102) |
| `0x7000ef9a84` | `0x24` | 0 | deleting destructor calling `f_7000ef9a30` then free | body read (batch 120) |
| `0x7000ef9aa8` | `0x28` | 0 | secondary deleting destructor on this-`0x98` then free | body read (batch 120) |
| `0x7000ef9ad4` | `0x164` | 1 | builds the `"RPM_LeftField1"`/`"RPM_CenterField1"`/`"RPM_RightField1"` widgets from the pool at +`0x998` | body read (batch main-102) |
| `0x7000ef9d68` | `0x14` | 1 | fires the `"ACT_UPDATE_ONLINE_TIMER"` action on the +`0xc0` object with mask `0xff` | body read (batch main-102) |
| `0x7000ef9dbc` | 0xc | 0 | vtable slot 4: returns the object's own "OnlinePause" name string at +`0x2fd` | body read (batch main-102) |
| `0x7000ef9dec` | 0x4 | 0 | vtable slot 1 destructor for `0x70021dc348`: tail-calls free | body read (batch main-102) |
| `0x7000ef9f20` | `0x10` | 0 | one-line forwarder to the `"BASE_TAB_IGNORE_INNING"` control setup `f_7000ef9f30` | body read (batch main-102) |
| `0x7000ef9f30` | `0xe0` | 1 | fills the at-bat tab keys (`"AB_OFFSET"`, `"AB_STR_SHORT"`, `"AB_STR_LONG"`) into the record, tail-call... | body read (batch main-102) |
| `0x7000efa6c8` | `0x38` | 1 | copies at most `0x7f` bytes then strcat | body read (batch 120) |
| `0x7000efa700` | `0x10` | 0 | one-line forwarder to the `"MOMENT_CRITERIA_PROGRESS"` control setup `f_7000efa710` | body read (batch main-102) |
| `0x7000efa710` | `0x554` | 1 | fills the moment panel keys (`"MOMENT_DESCRIPTION"`, `"MOMENT_CRITERIA_STATUS"`) and tail-calls f_700... | body read (batch main-102) |
| `0x7000efac64` | `0x122c` | 1 | builds the at-bat result text ("Out", "Outs", "TRY AGAIN", "DEFEAT") after a plate appearance | body read (batch main-102) |
| `0x7000efbf20` | `0x130` | 1 | walks +`0xfd0` records and adds an On Base entry | body read (batch 120) |
| `0x7000efc268` | `0xf4` | 1 | measures a string then memmoves to insert characters | body read (batch 120) |
| `0x7000efc35c` | `0x104` | 1 | assigns a string with memmove then calls `f_7000efc5ac` | body read (batch 120) |
| `0x7000efc460` | `0x10` | 0 | one-line forwarder to the `"SLICE_SELECTED_TAB"` control setup `f_7000efc470` | body read (batch main-102) |
| `0x7000efc470` | `0x118` | 1 | fills the slider/option keys (`"SLIDER_MIN"`, `"SLIDER_VALUE"`, `"OPTION_CUR_INDEX"`) and tail-calls f_... | body read (batch main-102) |
| `0x7000efc85c` | `0x138` | 1 | clears `0x60` bytes of fields then copies a label with strncpy | body read (batch 120) |
| `0x7000efd130` | `0x24` | 0 | deleting destructor: sets state +`0x98`=4 and clears +`0xa4` | body read (batch 120) |
| `0x7000efd1a8` | `0x7c` | 0 | parses an int argument with atoi into a request record | body read (batch 120) |
| `0x7000efd224` | `0x90` | 0 | atoi argument then calls `f_7000efd610` | body read (batch 120) |
| `0x7000efd354` | `0x54` | 0 | atoi argument combined with member +`0xb8` then `f_7000efd894` | body read (batch 120) |
| `0x7000efd3e4` | `0x48` | 0 | atoi argument forwarded to `f_7000efc994` | body read (batch 120) |
| `0x7000efd518` | `0xf8` | 1 | option stepper: fires `"ACT_INCR_OPTION"`/`"ACT_DECR_OPTION"` from the +`0x98`, +`0xa0` and +`0xb8` state | body read (batch main-102) |
| `0x7000efd87c` | 0xc | 0 | vtable slot 6: prints "Radial Wheel Activated!" with puts | body read (batch main-102) |
| `0x7000efd888` | 0xc | 0 | vtable slot 7: prints "Radial Wheel Deactivated!" with puts | body read (batch main-102) |
| `0x7000efd964` | 0xc | 0 | vtable slot 4: returns the `"IG_Wheel"` name string at +`0xa46` | body read (batch main-102) |
| `0x7000efd9e0` | `0x10` | 0 | one-line forwarder to the "SHIFT" control setup `f_7000efd9f0` | body read (batch main-102) |
| `0x7000efd9f0` | `0x38` | 1 | writes a "SHIFT" label record (ST16 +`0x16` = 1) and tail-calls `f_7000df0950` | body read (batch main-102) |
| `0x7000efde00` | `0x6c` | 1 | constructor: memsets a member and tail-calls `f_7000efde6c` | body read (batch 120) |
| `0x7000efe200` | `0x24` | 0 | deleting destructor calling `f_7000efe1ac` then free | body read (batch 120) |
| `0x7000efe224` | `0x28` | 0 | secondary deleting destructor on this-`0x98` then free | body read (batch 120) |
| `0x7000efe394` | `0xb8` | 0 | compares a name against "default" and either allocates `0x25e` units or calls `f_7000efeca4` | body read (batch main-102) |
| `0x7000efe44c` | `0xdc` | 0 | strcmps the argument against a table name then dispatches | body read (batch 120) |
| `0x7000efe528` | `0x40` | 0 | stores an atoi argument in byte +`0xe2` | body read (batch 120) |
| `0x7000efe8ec` | `0x44` | 0 | stores an atoi argument in byte +`0xe0` | body read (batch 120) |
| `0x7000efe930` | `0x40` | 0 | stores an atoi argument in byte +`0xe4` | body read (batch 120) |
| `0x7000efef04` | 0xc | 0 | vtable slot 4: returns the "QUICKSHIFT" name string at +`0xd3d` | body read (batch main-102) |
| `0x7000efefb0` | `0x10` | 0 | one-line forwarder to the `"HEADLINE_LOGO_TAB"` control setup `f_7000efefc0` | body read (batch main-102) |
| `0x7000efefc0` | `0x54c` | 1 | fills the headline panel keys (`"SERIES_HEADER"`, `"MLB_RECORD"`, `"HEADLINE_TEXT"`) and tail-calls f_7... | body read (batch main-102) |
| `0x7000eff50c` | `0x24` | 0 | vtable slot 8: calls the pre-game-show builder `f_7000eff530` (formats "%d-%d (%s in %s)") | body read (batch main-102) |
| `0x7000eff530` | `0x100c` | 1 | builds the pre-game show tab labels ("Pitchers", "Batters", "Games", "Usage", "Date") | body read (batch main-102) |

</details>
<details>
<summary><code>0x7000f00000</code> – <code>0x7000f3ffff</code> · 243 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000f00b90` | `0x3d4` | 3 | pre-game-show destructor: rebinds the vtables at +0x0/+`0x98`, releases members, tail-calls f_70007... | body read (batch main-102) |
| `0x7000f00f6c` | `0x24` | 0 | deleting destructor calling `f_7000f00b90` then free | body read (batch 120) |
| `0x7000f00f90` | `0x28` | 0 | secondary deleting destructor on this-`0x98` then free | body read (batch 120) |
| `0x7000f00fb8` | 0xc | 0 | vtable slot 6: prints "PreGameShow activated" with puts | body read (batch main-102) |
| `0x7000f00fe8` | `0x100` | 0 | formats the Last percent-d Games line by state +`0xf8` | body read (batch 120) |
| `0x7000f01154` | `0x4c` | 0 | stores an atoi argument at +`0xf8` | body read (batch 120) |
| `0x7000f011b4` | `0x4c` | 0 | stores an atoi argument at +`0x100` after clearing +`0xfc` | body read (batch 120) |
| `0x7000f013cc` | `0x68` | 1 | initialises panel state and formats Series Tied percent-d-percent-d | body read (batch 120) |
| `0x7000f01434` | `0x12c` | 1 | formats the series line ("Game 1 of %d" / "Series Tied %d-%d") into the caller's buffer | body read (batch main-102) |
| `0x7000f01560` | `0xf00` | 1 | builds the roster/transaction line "#%d MLB," and appends the level text ("between AA/AAA") | body read (batch main-102) |
| `0x7000f02460` | `0x8b0` | 1 | builds the season result text "Defeated %s (%d-%d)" and handles the "Season hasn't started" case | body read (batch main-102) |
| `0x7000f02d10` | `0x290` | 1 | clears stat arrays and formats Last percent-d Appearances | body read (batch 120) |
| `0x7000f03164` | `0x29c` | 1 | builds the batting line with strcat/strrchr ("2B,", "3B,") from the +0x4 stat bits | body read (batch main-102) |
| `0x7000f03400` | `0x9e8` | 1 | builds the player summary block ("ETA: %d", "Prospect Ranks: #%d MLB", "Last %d Games: %s AVG, %s... | body read (batch main-102) |
| `0x7000f03de8` | `0x1108` | 1 | builds the pitcher appearance summary and its grade words ("elite", "strong", "moderate", "Poor") | body read (batch main-102) |
| `0x7000f04ef0` | `0x1840` | 1 | builds the batter split summary ("against LHP", "against RHP", "with RISP") into the +`0x208` text | body read (batch main-102) |
| `0x7000f06730` | `0x1a0` | 1 | formats a `"%d-%d"` record line into the buffer at `x2`+`0x528` and returns 1 | body read (batch main-102) |
| `0x7000f068d0` | `0x3b0` | 1 | builds a stats text block from `f_7000def868` and references the assert text "esult.GetResult() fai... | body read (batch main-102) |
| `0x7000f06c80` | `0x230` | 3 | allocates a `0x2a30`-byte array and fills it via `f_7000f09120` | body read (batch 120) |
| `0x7000f07678` | `0xdc4` | 1 | builds the batter scouting comment ("Elite threat, pitch carefully throughout", ", dangerous vs l... | body read (batch main-102) |
| `0x7000f0843c` | `0x39c` | 1 | picks the pitcher availability comment ("Rested and available to throw today", "Has pitched 3 con... | body read (batch main-102) |
| `0x7000f087d8` | `0x754` | 1 | picks the opposing-starter comment ("Opener, expect 1-2 innings before passing to the bullpen", "... | body read (batch main-102) |
| `0x7000f08f54` | 0xc | 0 | vtable slot 4: returns the "PreGameShow" name string at +`0xe4e` | body read (batch main-102) |
| `0x7000f08f90` | `0x148` | 2 | reallocates a buffer with operator new[], memset and free | body read (batch 120) |
| `0x7000f09120` | `0x8b0` | 3 | deep-copies a record: strcpy strings and operator new[] | body read (batch 120) |
| `0x7000f099d0` | `0x10` | 0 | one-line forwarder to the `"CURRENT_TEAM_AWAY_SCORE_HL"` control setup `f_7000f099e0` | body read (batch main-102) |
| `0x7000f099e0` | `0x61c` | 1 | fills the scoreboard keys (`"CURRENT_TEAM_HOME_SCORE"`, `"NEXT_TEAM_AWAY_SCORE"`, the `_HL` variants) a... | body read (batch main-102) |
| `0x7000f09ffc` | `0xe4c` | 1 | builds the scores/leaders labels ("SCORES", "ASG VOTE", "NL LEADERS") and the MLB attribution line | body read (batch main-102) |
| `0x7000f0aeb0` | `0x1ac` | 1 | destructor clearing members then freeing the object | body read (batch 120) |
| `0x7000f0b138` | `0x28` | 0 | deleting destructor calling `f_7000f0aeb0` then free | body read (batch 120) |
| `0x7000f0b160` | `0x850` | 1 | builds coloured chat lines ("^c23^", "^c45^", "^c20^") for the "OnlineChatView", using operator n... | body read (batch main-102) |
| `0x7000f0b9b0` | `0x140` | 0 | bounds-checks an atoi argument below 3 then `f_7000898620` | body read (batch 120) |
| `0x7000f0bd7c` | `0xb8` | 0 | moves the `"Modifiable_Scroll_Text"` child's `"Current_Text"` into `"Next_Text"` | body read (batch main-102) |
| `0x7000f0be34` | `0xc8` | 0 | same scroll swap for the `"Headline_Scroll_Text"` child (`"Current_Text"` to `"Next_Text"`) | body read (batch main-102) |
| `0x7000f0befc` | `0x50` | 0 | atoi argument handled against state +`0xe4` == 2 | body read (batch 120) |
| `0x7000f0c0bc` | `0x4c` | 1 | fires `"ACT_HEADLINE_SCROLLING_TEXT"`/`"ACT_ON_SCROLLING_TEXT"` from the +`0xb4` flag and the +`0xd8` state | body read (batch main-102) |
| `0x7000f0c108` | `0x39c` | 1 | drives the headline/score/standings carousel actions ("ACT_PLAY_HEADLINES_TO_SCORES", "ACT_NEXT_S... | body read (batch main-102) |
| `0x7000f0c4a4` | `0x30` | 1 | fires `"ACT_PLAY_SCORES_TO_STANDINGS"` when +`0x20` is set, else calls `f_7000899ae4` with -1.0f | body read (batch main-102) |
| `0x7000f0c4d4` | `0x30` | 1 | fires `"ACT_STANDINGS_TO_LEADERS"` when +`0x30` is set, else calls `f_7000899ae4` with -1.0f | body read (batch main-102) |
| `0x7000f0c504` | `0x78` | 1 | selects the `"ACT_LEADERS_TO_MODIFIABLE"` transition from the +`0xdc` state and stores a value at +`0xa4` | body read (batch main-102) |
| `0x7000f0c5f0` | `0x97c` | 2 | large panel build copying records from +`0xc40` | body read (batch 120) |
| `0x7000f0cf6c` | `0x1f4` | 1 | formats the "%s EST" start-time label with sprintf/strlen into the widget text | body read (batch main-102) |
| `0x7000f0d160` | `0x560` | 1 | builds the pitcher record line "W: %s (%d-%d) L: %s (%d-%d)" plus ", HR (%d)" | body read (batch main-102) |
| `0x7000f0d6c0` | `0x6f0` | 1 | rebuilds a `0x120`-stride string array with new[], strcpy, free | body read (batch 120) |
| `0x7000f0ddb0` | `0x820` | 1 | builds the standings projection rows ("STANDINGS", "PROJ. FINISH", `"+%2.1f"`) with operator new[]/... | body read (batch main-102) |
| `0x7000f0e5d0` | `0x180` | 1 | allocates records and fills them via `f_7000f106d0` | body read (batch 120) |
| `0x7000f0e750` | `0xb10` | 1 | builds the projected leaders table ("AL P WAR", "NL Wins", "PROJ. LEADERS") formatting with `"%1.2f"` | body read (batch main-102) |
| `0x7000f0f260` | `0x160` | 1 | allocates records and fills them via `f_7000f10814` | body read (batch 120) |
| `0x7000f0f3c0` | `0x6c0` | 1 | allocates and fills a ranked-list row text ("%s%d. %s%s %s (%s)") with strcpy | body read (batch main-102) |
| `0x7000f1042c` | `0x25c` | 0 | dispatches on the presentation id and fires "ACT_PAUSED_EOI_OFF"/"ACT_PAUSED_EOI_ON" for "PresSid... | body read (batch main-102) |
| `0x7000f10968` | `0x730` | 0 | opens the "BullpenActionBox" prompt that leads to `"ACT_BullpenExitToGame"` | body read (batch main-102) |
| `0x7000f11098` | `0x77c` | 0 | builds the bullpen table (`"Bullpen_Table"`, "OpponentBullpen") and parses an index with atoi | body read (batch main-102) |
| `0x7000f11824` | `0x1c8` | 0 | tests three predicates then builds substitution prompts | body read (batch 121) |
| `0x7000f119ec` | `0xe8` | 0 | tests for the `"Bullpen_Table"` child at +`0x4b8` and returns 0/1 | body read (batch main-102) |
| `0x7000f11d5c` | `0x174` | 1 | toggles the +`0x108` Starters/Relievers flag ("Starters", "Relievers") and refreshes the list | body read (batch main-102) |
| `0x7000f1201c` | `0x22c` | 1 | returns early unless the +`0x104` flag is set, then runs the `"ACT_BullpenExitToGame"` path on the +0... | body read (batch main-102) |
| `0x7000f12780` | `0x10` | 0 | one-line forwarder to the `"BULLPEN_HOT_COLD"` control setup `f_7000f12790` | body read (batch main-102) |
| `0x7000f12790` | `0x7b4` | 1 | fills the bullpen hot/cold keys ("SELECTION", "PITCHER", "SLOT1", "WARMTH") and tail-calls f_7000... | body read (batch main-102) |
| `0x7000f130f0` | `0x390` | 0 | stores the slot at +`0x136` and fires `"ACT_Slot1Out"`/`"ACT_Slot2Out"` (or `"ACT_BullpenExitToGame"`) | body read (batch main-102) |
| `0x7000f13480` | `0x344` | 1 | fills the pitching-change action list ("Warm Up", "Stretch and Toss", "Cancel") into the menu at... | body read (batch main-102) |
| `0x7000f13920` | `0x24` | 0 | vtable slot 8: calls `f_7000f13944`, the builder of the "Suggested (Warm)" list | body read (batch main-102) |
| `0x7000f13944` | `0x10f4` | 1 | builds the bullpen action rows ("BullpenActionBox", "Suggested (Warm)", `"^c%d^"` colour codes) | body read (batch main-102) |
| `0x7000f14c00` | `0xb4` | 0 | fires `"ACT_SET_PITCH_TYPES_BP"` unless the +`0x142` flag is already set | body read (batch main-102) |
| `0x7000f14cb4` | `0xc0` | 0 | slot 23 twin of the `"ACT_SET_PITCH_TYPES_BP"` guard, reading the byte at +`0xaa` | body read (batch main-102) |
| `0x7000f14eac` | `0x6e4` | 3 | builds the "Cancel Scheduled Pitcher"/"Continue" confirmation and the Player Lock warning | body read (batch main-102) |
| `0x7000f15590` | `0x13f0` | 1 | builds the warm-up / put-in-game confirmation prompts ("Do you want %s %s to warm up or sit down?") | body read (batch main-102) |
| `0x7000f16980` | `0x6e0` | 2 | refills the "Starters"/"Relievers" list from the roster (memset + `f_700184bf70`) and clears +`0x111` | body read (batch main-102) |
| `0x7000f17060` | `0x3c0` | 3 | refreshes the `"Bullpen_Table"` widget from the +`0x778` roster and re-reads the +`0x6f5` string | body read (batch main-102) |
| `0x7000f17ae8` | `0xec` | 1 | fires `"ACT_Slot1Out"`/`"ACT_Slot2Out"` after comparing +`0x788` with the +`0xfc` value | body read (batch main-102) |
| `0x7000f17c4c` | `0x1c` | 1 | fires `"ACT_BullpenExitToGame"` on the +`0xc0` object when that pointer exists | body read (batch main-102) |
| `0x7000f17c74` | 0xc | 0 | vtable slot 4: returns the "Bullpen" name string at +`0x548` | body read (batch main-102) |
| `0x7000f17cb4` | 0x4 | 0 | vtable slot 1 destructor for `0x70021dcda8`: tail-calls free | body read (batch main-102) |
| `0x7000f17de4` | 0x4 | 0 | vtable slot 1 destructor for `0x70021dce10`: tail-calls free | body read (batch main-102) |
| `0x7000f17e10` | `0x10` | 0 | one-line forwarder to the `"BEST_DUEUP_PLAYER"` control setup `f_7000f17e20` | body read (batch main-102) |
| `0x7000f17e20` | `0xe4` | 1 | fills the due-up batter keys (`"PLAYER_AB_STAT"`, `"BATTER_INDEX"`, `"TODAYS_RESULTS"`) and clears thre... | body read (batch main-102) |
| `0x7000f183a8` | `0x378` | 1 | builds a batter line ending in "%d RBI" from the player record at +`0x30` | body read (batch main-102) |
| `0x7000f18720` | `0x60c` | 2 | builds a " - %s, %s" player line (callers pass "IP %s H %d SO %d BB %d ER %d") and logs it | body read (batch main-102) |
| `0x7000f18d2c` | `0x368` | 1 | picks the plate-appearance heading ("First Plate Appearance:", "Two Plate Appearances:") from +`0x344` | body read (batch main-102) |
| `0x7000f19140` | `0x2ac` | 7 | assembles the multi-line batter summary from `f_7000f18d2c` and `f_7000f183a8` | body read (batch main-102) |
| `0x7000f193ec` | `0x14c` | 1 | walks +`0x348` list formatting %s(E%d) labels | body read (batch 121) |
| `0x7000f19778` | `0x88` | 0 | creates ClosedCaption element under manager | body read (batch 121) |
| `0x7000f19840` | `0x10` | 0 | one-line forwarder to the `"NUM_FIELD_RESULTS"` control setup `f_7000f19850` | body read (batch main-102) |
| `0x7000f19850` | `0x29c` | 1 | fills the result-tab keys ("MODE", `"CURRENT_TAB"`, "INNING", "RESULT") from the +`0x398`/+`0x3b8` records | body read (batch main-102) |
| `0x7000f19aec` | `0x24` | 0 | vtable slot 8: calls the RTTSSummary row builder `f_7000f19b10` | body read (batch main-102) |
| `0x7000f19b10` | `0x4cc` | 1 | builds the "RTTSSummary" rows with "%d RBI" totals; 3 indirect calls, 287 elided ops | body read (batch main-102) |
| `0x7000f1a0a0` | `0x4b0` | 1 | looks up the help text `"HLP_%d"` and writes it into the widget, logging with `f_7000000f10` | body read (batch main-102) |
| `0x7000f1a550` | `0x408` | 1 | builds a highlight label with `"HL_%d"`: memsets the struct then runs the `f_700088e520` / `f_700089de`... | body read (batch main-103) |
| `0x7000f1a958` | `0x3c` | 0 | queries score then calls `f_700047af10` (`"%d-%d"`) | body read (batch 121) |
| `0x7000f1a994` | `0x40` | 0 | looks up the `"ACT_SR_EXIT"` action and, if it is present, plays it with `x2` = `0xff` | body read (batch main-103) |
| `0x7000f1a9d4` | `0xc4` | 0 | dispatches RTTS table or PlayerCard view by argument count | body read (batch 121) |
| `0x7000f1aae4` | `0x30` | 0 | RTTS Scouting Report slot 6: reads field +`0xac` of the table at +`0x728` and tails `f_7000f26054` | body read (batch main-103) |
| `0x7000f1ab18` | `0xa4` | 1 | resolves the `"RTTS_SR_Table"` resource and builds it through `f_700047ac0c` / `f_700089de28` | body read (batch main-103) |
| `0x7000f1abe0` | 0xc | 0 | slot 4 name getter: returns `x0 + 0xa42`, the "RTTSSummary" panel caption | body read (batch main-103) |
| `0x7000f1ac34` | 0xc | 0 | slot 4 name getter: returns `x0 + 0x87d`, the "RTTS Scouting Report" panel caption | body read (batch main-103) |
| `0x7000f1ac64` | 0x4 | 0 | vtable `0x70021dcfe0` slot 1: frees the object | body read (batch main-103) |
| `0x7000f1ad94` | 0x4 | 0 | vtable `0x70021dd048` slot 1: frees the object | body read (batch main-103) |
| `0x7000f1aee0` | `0x90c` | 1 | lays out the CONTACT_TITLE_STR / PITCH_COUNT / BULLPEN label quads in the +`0xb50` block, then tail... | body read (batch main-103) |
| `0x7000f1b938` | `0x135c` | 1 | fills the batting-breakdown panel (BATTING BREAKDOWN / SWING / 1 Pitch / SOLO HOME RUN rows) from... | body read (batch main-103) |
| `0x7000f1cc94` | `0x9e4` | 0 | OnlineChatView slot 2: allocates the caption children and fills the ClosedCaption line list | body read (batch main-103) |
| `0x7000f1dab0` | `0x18` | 0 | calls Target handler `f_7000f1e410` and returns 0 | body read (batch 121) |
| `0x7000f1dae4` | `0x1e8` | 0 | destructor: releases pitcher quirks then frees | body read (batch 121) |
| `0x7000f1dccc` | `0x150` | 1 | compares the module name at +`0x38` against debug command strings (GetInningsPitched, IsPlayGoActiv... | body read (batch main-103) |
| `0x7000f1e218` | `0x78` | 0 | handles key codes `0x13f`/`0x47`, moves focus by 0.5 | body read (batch 121) |
| `0x7000f1e32c` | `0xe4` | 1 | ACT_EXIT predicate: compares the float at +`0xc8` with the +`0xa48` threshold and returns 1/0 for the... | body read (batch main-103) |
| `0x7000f1e410` | `0x150` | 2 | resolves the "Target" name for the object at +`0x60` and calls `f_7000dc8bf8` only when the +`0xc4` sta... | body read (batch main-103) |
| `0x7000f1e560` | `0xe4` | 1 | returns 0 while +`0xc0` is set; otherwise starts the pitcher/batter bars out animation via `f_7000f5`... | body read (batch main-103) |
| `0x7000f1e644` | `0x68` | 2 | checks input `0x5b` then triggers ACT_PITCHER_BATTER_BARS_OUT | body read (batch 121) |
| `0x7000f1e6ac` | `0x64` | 5 | checks input `0x5b` and returns bars-hidden flag | body read (batch 121) |
| `0x7000f1e9a4` | `0x10` | 1 | forwards subobject +`0x88` to action handler `f_7000f0c108` | body read (batch 121) |
| `0x7000f1e9b4` | `0x60` | 1 | if `f_7001824b74`(`0x13`)==6, locks mutex and calls `f_7000a1e2a0` | body read (batch 121) |
| `0x7000f1ea14` | 0x4 | 0 | slot 6 of vtable `0x70021dd138`: tail-forwards to `f_7000f1e9b4`, the class's `nn::os::UnlockMutex` for... | body read (batch main-103) |
| `0x7000f1ebb8` | `0x5c` | 2 | queries the "ClosedCaption" object at +`0x30` for the name at +`0xc1c` and returns 0/1 | body read (batch main-103) |
| `0x7000f1edb0` | `0x38` | 1 | registers the `"IS_PLAYING"` text node at +`0xc38` (string +`0x952`) and tail-calls `f_7000df0950` | body read (batch main-103) |
| `0x7000f1f764` | `0x2c` | 0 | triggers SELECT_RETREAT when manager +`0xaa0` set | body read (batch 121) |
| `0x7000f1f918` | `0x368` | 1 | saves a debug movie: enforces the one-second minimum, then reports success or the save-error dialog | body read (batch main-103) |
| `0x7000f1fcc8` | 0x4 | 0 | slot 1 of `0x70021dd2f0`: frees the object | body read (batch main-103) |
| `0x7000f1fcf0` | `0x5cc` | 0 | builds coloured text runs with `"^c%d^"` (snprintf) for the panel, resetting the +`0x98` state first | body read (batch main-103) |
| `0x7000f207b8` | `0x150` | 1 | allocates the `0x1c8`-byte All-Star exit loading-screen widget and registers its loading screens | body read (batch main-103) |
| `0x7000f20920` | `0x2dc` | 1 | lays out the winning team's TEAM_NAME / TEAM_CITY / TEAM_RECORD_STR text nodes at +`0xe0c` | body read (batch main-103) |
| `0x7000f20bfc` | `0x24` | 0 | slot 8 wrapper that calls `f_7000f20c20` to build the All-Star winner line | body read (batch main-103) |
| `0x7000f20c20` | `0x510` | 1 | composes the All-Star result caption, falling back to "*UNKNOWN*" when the league or team is unset | body read (batch main-103) |
| `0x7000f21138` | `0x164` | 2 | counts the `"DynamicLoadingScreens_IG"` entries via `f_70008e0510` / `f_70008c9788` and compares the co... | body read (batch main-103) |
| `0x7000f212cc` | 0xc | 0 | slot 4 name getter: returns `x0 + 0x496`, the `"LoadingScreens_IG"` screen name | body read (batch main-103) |
| `0x7000f212fc` | 0x4 | 0 | vtable `0x70021dd410` slot 1: frees the object | body read (batch main-103) |
| `0x7000f21430` | `0x954` | 0 | registers the small-field hit labels (Field_Small_1B .. Field_Small_1Bto2B) and clears the flags... | body read (batch main-103) |
| `0x7000f22040` | `0x354` | 1 | fills the career-player row (CR_PLYR_NAME / POS / NUM and CR_PLYR_STAT_VAL) at +`0x258`, then tails... | body read (batch main-103) |
| `0x7000f22394` | `0x24` | 2 | delegates to PLAYOFF STATS builder | body read (batch 121) |
| `0x7000f223b8` | `0xc7c` | 1 | career-player stats page (slot 9): fills the SEASON / SPRING / PLAYOFF STATS table rows | body read (batch main-103) |
| `0x7000f23034` | 0xc | 0 | slot 4 name getter: returns `x0 + 0xa03`, the "Career Players Last Game" caption | body read (batch main-103) |
| `0x7000f23064` | 0x4 | 0 | vtable `0x70021dd510` slot 1: frees the object | body read (batch main-103) |
| `0x7000f23194` | `0x4c` | 0 | builds save and stat text rows after clearing +`0x270` | body read (batch 121) |
| `0x7000f23240` | `0x1f4` | 1 | registers the winning-space rows (INNING_STR, PITCHER_STR, SAVE_STR, NOTABLE_PLAYER) at +`0x468` | body read (batch main-103) |
| `0x7000f23434` | `0x24` | 0 | slot 8 of the LS_FinalLineScore widget: builds the line score by calling `f_7000f23458` | body read (batch main-103) |
| `0x7000f23980` | `0x610` | 1 | builds the "SAVE: %s %s (%d)" closer line, falling back to "No Player" | body read (batch main-103) |
| `0x7000f23f90` | `0x86c` | 1 | assembles the save/notables text with "Save ^n^%s %s" and the HOME_NOTABLES / ROAD_NOTABLES lists... | body read (batch main-103) |
| `0x7000f247fc` | `0x1f4` | 1 | formats the pitcher line "IP %s H %d SO %d BB %d ER %d" into +`0x268` of the widget | body read (batch main-103) |
| `0x7000f24ba8` | `0x1ac` | 1 | appends the pitcher's earned-run text ("%d ER, ") to a buffer using strlen/strcat and `f_7001859b50` | body read (batch main-103) |
| `0x7000f24d78` | 0xc | 0 | slot 4 name getter: returns `x0 + 0xe01`, the `"LS_FinalLineScore"` caption | body read (batch main-103) |
| `0x7000f24da8` | 0x4 | 0 | vtable `0x70021dd5f8` slot 1: frees the object | body read (batch main-103) |
| `0x7000f24fa0` | `0x38` | 1 | registers the `"COMBINE_DAY"` text node at +`0x498` (string +`0x8ef`) and tail-calls `f_7000df0950` | body read (batch main-103) |
| `0x7000f25138` | 0xc | 0 | slot 4 name getter: returns `x0 + 0x7f3`, the `"LS_RttsCombineMode"` caption | body read (batch main-103) |
| `0x7000f259f0` | `0x20` | 0 | slot 6: calls `f_7000f25a10` then tail-calls the pitch-count OSD formatter `f_7000f25dc4` | body read (batch main-103) |
| `0x7000f25dc4` | `0xb8` | 1 | formats and shows "Pitcher Pitch Count OSD: %d (%d-%d)" when `f_70000a8c50` and `f_70000ab0a0` both a... | body read (batch main-103) |
| `0x7000f26270` | `0xe0` | 0 | runs a vtable +`0xf8` call on the object at +`0x798`, then tail-calls the "Exit" handler `f_7000ecfd8c` | body read (batch main-103) |
| `0x7000f263b0` | `0x50` | 0 | looks up challenge then calls HideChallenge | body read (batch 121) |
| `0x7000f26400` | `0x30` | 0 | forwards the low bit of `x0` to the ACT_EXIT handler `f_7000f1e32c` when +`0xac8` is non-null | body read (batch main-103) |
| `0x7000f26430` | `0x30` | 0 | forwards the float at +`0xac8`+`0xcd0` to the "Target" query `f_7000f1e410` when +`0xac8` exists | body read (batch main-103) |
| `0x7000f26824` | `0x690` | 0 | large switch on the pitch result code (`x0` vs `0xe0`, and the `0x71`..`0x94` range) that fills the resul... | body read (batch main-103) |
| `0x7000f27170` | 0x4 | 0 | vtable `0x70021dd888` slot 1: frees the object | body read (batch main-103) |
| `0x7000f271a0` | `0x168` | 1 | registers the manager-action rows (ACTION_STR, ACTION_COUNT, STRATEGY_STR) at +`0x628` and tails f_... | body read (batch main-103) |
| `0x7000f27400` | `0x404` | 1 | fills the manager-mode action list ("Play Ball", "Set Batter Action", "Cancel Pitcher Action") an... | body read (batch main-103) |
| `0x7000f27b50` | `0xb0` | 0 | sets +`0x10` / +`0x30` to 1, plays the manager-mode exit transition (`f_700133fcc0`) and returns 0 | body read (batch main-103) |
| `0x7000f27d4c` | `0x1bc` | 0 | reads walkup state then calls `f_700108b500` | body read (batch 121) |
| `0x7000f28640` | `0x4c` | 1 | when the +`0x10` byte is set, runs the "Exit" transition (`f_700133fcc0`) then `f_700089d4e0` with `0xff` | body read (batch main-103) |
| `0x7000f2868c` | `0x44` | 1 | sets the +`0x30` state to 7 and runs the same "Exit" transition (`f_700133fcc0`, then `f_700089d4e0` wi... | body read (batch main-103) |
| `0x7000f29804` | `0x17c` | 2 | when active calls `f_700108b500` then `f_7000f286d0` | body read (batch 121) |
| `0x7000f29fc0` | `0x14` | 1 | libc++ `std::vector` length_error path: reports the error for the vector at +`0x4c0`, then calls f_70... | body read (batch main-103) |
| `0x7000f2a0a0` | `0x4c` | 0 | logs "Pausemenu screen inactive", then clears +`0x398` when the +`0x310` child and the +`0x39d` flag ar... | body read (batch main-103) |
| `0x7000f2a57c` | `0xcc` | 0 | strcmps an argument string with "concede" and, on a match, writes 2 into the +`0x690` field of the... | body read (batch main-104) |
| `0x7000f2a8ac` | `0x40` | 0 | checks +`0x69d` then calls `f_7000f32cb4` with `0x20` | body read (batch 121) |
| `0x7000f2a8ec` | `0x18` | 0 | calls home run handler `f_7000f33780` | body read (batch 121) |
| `0x7000f2a948` | `0x4c` | 0 | tests an argument string with strstr for "Menu" and sets the byte flag at +`0x3a3` when it is found | body read (batch main-104) |
| `0x7000f2a9b8` | `0x40` | 0 | sets +`0x388`=10, virtual slot `0x80`(9), calls `f_7001091fb4` | body read (batch 121) |
| `0x7000f2ac3c` | `0x124` | 0 | mound-visit flow: indexes the player by the +`0x698` int, tests the byte at +`0x124`, then calls the... | body read (batch main-104) |
| `0x7000f2b270` | `0x34` | 0 | atoi(argument) then `nn::hid::SetSupportedNpadStyleSet` | body read (batch 122) |
| `0x7000f2b4d0` | `0x328` | 0 | parses the argument with atoi and builds the `"player_complaint.create"` request, copying its strings | body read (batch main-104) |
| `0x7000f2bc50` | `0x1e4` | 0 | compares a role string against "BATTER"/"PITCHER" and fills the matching player card or next-appe... | body read (batch main-104) |
| `0x7000f2be78` | `0x74` | 0 | when +`0x330` set, `f_7000d8af28` then BoxScore handler `f_70004eb59c` | body read (batch 122) |
| `0x7000f2bf7c` | `0x12c` | 0 | sets the +`0x68c` mode to 2, then strcmps the argument against the Move* action names ("MoveMM", "M... | body read (batch main-104) |
| `0x7000f2c344` | `0x98` | 2 | refreshes the help panel: tests the +`0x5a7` flag, then feeds the +`0x6c0` object to the help text se... | body read (batch main-104) |
| `0x7000f2c424` | `0x200` | 0 | updates the wind HUD: queries the wind value, subtracts 2 from a float and drives the "WIND"/"Win... | body read (batch main-104) |
| `0x7000f2ce90` | `0x10` | 1 | one-jump wrapper into `f_7000f2cea0`, the `"LINEUP_FROM_TEAM_POS_STR"` table builder | body read (batch main-104) |
| `0x7000f2cea0` | `0xc1c` | 1 | builds UI-table slot 626: the double constants plus the SUMMARY_PITCHER/DEF_POS/WL_RECORD rows, t... | body read (batch main-104) |
| `0x7000f2ddd0` | `0x24` | 0 | pause-menu vtable slot 8: calls `f_7000f2ddf4` to build the "Quick Manage" screen | body read (batch main-104) |
| `0x7000f2ddf4` | `0x222c` | 1 | builds the "Quick Manage" pause screen: 2403 lines of widget setup with 5 indirect calls, then br... | body read (batch main-104) |
| `0x7000f30a58` | `0x1c8` | 2 | strncpys the "Next Appearance" label (`0xff` bytes) into a stack buffer, then builds the Fast Forwa... | body read (batch main-104) |
| `0x7000f31edc` | `0x584` | 0 | replay-vault action dispatcher: routes ACT_REPLAY / ACT_DO_REPLAY / ACT_DELETE_HDD_FILES to the m... | body read (batch main-104) |
| `0x7000f324a0` | `0x144` | 1 | clears the +`0x6a8` pointer, then sets up the screen display-name override with handle `0x2e7` and th... | body read (batch main-104) |
| `0x7000f325e8` | 0x8 | 0 | interface thunk: rebases `x0` by -`0x308` and tail-jumps to the screen-name-override setup `f_7000f324a0` | body read (batch main-104) |
| `0x7000f32688` | `0x88` | 2 | when the +`0x5a8` flag is set and the +`0x320` object exists, sends the "ForcedExit" action with leng... | body read (batch main-104) |
| `0x7000f32710` | `0x44` | 0 | pause-menu activation hook: prints "Pause Menu activated", then runs the SaveUtil and BootFlowCon... | body read (batch main-104) |
| `0x7000f32754` | `0x44` | 0 | deactivation hook: prints "Pause Menu deactivated", resets the online keyboard state and refreshe... | body read (batch main-104) |
| `0x7000f327f8` | `0x2d8` | 0 | builds the player-complaint record: reads the +`0x1a0` player id and fills the player_id / uuid / c... | body read (batch main-104) |
| `0x7000f32cb4` | `0x8ec` | 16 | save/simulate confirmation used by 16 callers: picks the "Do you want to save changes?" or the "S... | body read (batch main-104) |
| `0x7000f33780` | `0x550` | 1 | builds the at-bat result text ("single"/"double"/"triple"/"home run") from the +`0x5d0` buffer and... | body read (batch main-104) |
| `0x7000f3414c` | `0x288` | 4 | handles PauseMenu option via `f_7000f25f3c` and `f_700066cdf0` | body read (batch 122) |
| `0x7000f34460` | `0x60` | 4 | sends `"ACT_EXIT_ONLINE_SCREEN"` when the +`0x69e` flag and the +`0x5f0` object are both live | body read (batch main-104) |
| `0x7000f344c0` | `0x44` | 1 | sends `"ACT_SWITCH_PITCHER"` to the +`0x310` ui object and stores the return value back into +`0x398` | body read (batch main-104) |
| `0x7000f34504` | `0x50` | 3 | sends `"ACT_MM_BULLPEN"` and copies the argument's low bit into the byte at +`0x104` of the returned... | body read (batch main-104) |
| `0x7000f34554` | `0x44` | 2 | sends `"ACT_MM_PINCH_HIT"` to the +`0x310` ui object and stores the result in +`0x398` | body read (batch main-104) |
| `0x7000f34894` | `0x7c` | 1 | sets +`0x384` to 1 and runs the mound-visit sequence (`f_7000d47d14`, `f_7000d1cd78`, `f_7000205ff8`) | body read (batch main-104) |
| `0x7000f34cb8` | `0x108` | 1 | looks up the replay-vault entry, logs "Replay Vault could NOT find a valid entry" when missing, a... | body read (batch main-104) |
| `0x7000f34e40` | `0x1a0` | 2 | maps currency id up to 0xb through table +`0x2d6`, calls `f_7000f3d960` | body read (batch 122) |
| `0x7000f35140` | `0x1c` | 1 | tail-sends the `"ACT_SAVE_GAME"` action to the +`0x310` ui object when it exists | body read (batch main-104) |
| `0x7000f35684` | `0xe0` | 2 | post-game screen: sets +`0x3a3`, formats pitching line via `f_7000f35764` | body read (batch 122) |
| `0x7000f35764` | `0x504` | 2 | formats the pitcher line "IP %s H %d SO %d BB %d ER %d" after incrementing the counter at +`0xa3c` | body read (batch main-104) |
| `0x7000f35c68` | `0x118` | 1 | game-over: tests `f_7000f35d80`, sets +`0x68c`=2, formats text | body read (batch 122) |
| `0x7000f35d80` | `0x5a0` | 1 | builds the notables panel: memsets a label buffer, then sets HOME_NOTABLES / ROAD_NOTABLES text a... | body read (batch main-104) |
| `0x7000f36320` | `0x60` | 1 | runs three ui-object resets on the +`0x310` handle, then tail-sends `"ACT_INJURY_SUB"` | body read (batch main-104) |
| `0x7000f364c4` | `0x48` | 1 | resets the +`0x310` ui object twice, then tail-sends `"ACT_MM_BULLPEN"` | body read (batch main-104) |
| `0x7000f3650c` | `0x14` | 1 | one-line tail call that sends `"ACT_INJURY_SUB"` to the +`0x310` ui object | body read (batch main-104) |
| `0x7000f36520` | `0x18` | 1 | clears +`0x398` and tail-sends `"ACT_Set_DoubleSwitch"` to the +`0x310` ui object | body read (batch main-104) |
| `0x7000f3667c` | `0x284` | 16 | runs ACT_DEF_POS_EXIT_MENU action when flag +`0x1fc8` is set | body read (batch 122) |
| `0x7000f36900` | `0x12c` | 1 | dispatches ACT_BullpenExitToGame through `f_7000f1201c` when +`0x1fc8` set | body read (batch 122) |
| `0x7000f36a2c` | `0x74` | 0 | slot 11: unless +`0x398` == 1, fetches the object at +`0xac0` and touches its +`0x58` field | body read (batch main-104) |
| `0x7000f36aa0` | `0x80` | 0 | MovieSprite slot 2: the same +`0xac0` lookup keyed on the +`0x300` state; the body also holds 3 trap... | body read (batch main-104) |
| `0x7000f36cfc` | `0xc8` | 1 | picks the trend caption ("MY PITCHING TRENDS", "BATTING BREAKDOWN") from the record's +`0x1c` value... | body read (batch main-104) |
| `0x7000f37070` | 0xc | 0 | returns the address of the `"Pause_Root"` name at +`0xe15` of the object | body read (batch main-104) |
| `0x7000f370a8` | 0xc | 0 | returns the address +`0xd60` of the object, its "eTutorialMoviePlayerClient" sub-object | body read (batch main-104) |
| `0x7000f370bc` | 0xc | 0 | returns the +`0xd60` sub-object of MovieSprite, its eTutorialMoviePlayerClient member | body read (batch main-104) |
| `0x7000f37360` | `0x3dc` | 1 | builds the team-select rotation: sprintf of `"TS_P%d_%s_BOT_INIT"`/`"TS_P%d_%s_TOP_INIT"` for HOME/AW... | body read (batch main-104) |
| `0x7000f37744` | `0x94` | 0 | strcmps an incoming team string against "AWAY" and "HOME" and returns 1 on a match | body read (batch main-104) |
| `0x7000f377d8` | `0x274` | 0 | resolves the TS_CONTROLLER_BR/BL widgets for the current team and sprintf's the `"P%d_TO_%s_BOT"` r... | body read (batch main-104) |
| `0x7000f37a4c` | `0x2d4` | 0 | resolves the TS_CONTROLLER_M%d widget and sprintf's the mid-inning move labels (`"P%d_%s_%s_TO_MID"`) | body read (batch main-104) |
| `0x7000f38424` | `0x74` | 3 | TeamSelectGame destructor: resets the vtables from +`0x318`, frees the +`0x110` buffer and calls f_70... | body read (batch main-104) |
| `0x7000f38860` | `0x4a8` | 3 | large controller handler driving TS_CONTROLLER slots via `f_70002030d0` | body read (batch 122) |
| `0x7000f38d08` | 0xc | 0 | returns the address of the "TeamSelectGame" name at +`0x6bb` | body read (batch main-104) |
| `0x7000f396b0` | `0x10` | 0 | one-jump wrapper into `f_7000f396c0`, the `"NUM_INF_SHIFTS"` table builder | body read (batch main-104) |
| `0x7000f396c0` | `0x118` | 1 | builds UI-table slot 627: writes the QUICK_SHIFT / CURRENT_SHIFT option rows into the +`0xbb8` entr... | body read (batch main-104) |
| `0x7000f397d8` | `0x24` | 0 | vtable slot 8: calls `f_7000f397fc` to build the "Saved Shift (Custom)" list | body read (batch main-104) |
| `0x7000f397fc` | `0x714` | 1 | builds the defensive-positioning list (At Bat / Batting Lineup / Custom / Shift Duration); 512 li... | body read (batch main-104) |
| `0x7000f39f10` | `0xd10` | 2 | saves custom shift via virtual `f_70000c4290` and operator new[] | body read (batch 122) |
| `0x7000f3b5e0` | 0x4 | 0 | empty function, 5 lines: slot 6 of the DefPositioning table is a bare return | body read (batch main-104) |
| `0x7000f3b5e4` | 0x4 | 0 | empty function, 5 lines: slot 7 of the same DefPositioning table, also a bare return | body read (batch main-104) |
| `0x7000f3b758` | `0x68` | 0 | slot 13: if the +`0x80` virtual check passes, sends action 0xf through the +`0x778`/+`0x310` ui object | body read (batch main-104) |
| `0x7000f3b7c0` | `0x68` | 0 | slot 27 of the other DefPositioning vtable: the same action-0xf send, object taken at `x0`-`0x98` | body read (batch main-104) |
| `0x7000f3b838` | `0x730` | 1 | bounds-checks an action id against 8 and switches (table at +`0x37e`) to the reset / ACT_DEF_POS_EX... | body read (batch main-104) |
| `0x7000f3bf68` | `0x27c` | 8 | defensive alignment coordinator: clamps record index +`0x124` to 9 | body read (batch 122) |
| `0x7000f3c1e4` | `0x88` | 1 | looks up handle `0x25f`, tests the +`0x50` field, then sends the "ACT_DEF_POS_EXIT_MM"/"ACT_DEF_POS_E... | body read (batch main-104) |
| `0x7000f3c26c` | `0x86c` | 7 | applies a positioning selection: switches on the +`0x238` table id and writes the "Set shift for"/"... | body read (batch main-104) |
| `0x7000f3cad8` | `0xd0` | 1 | virtual check at +`0x80`, then `f_7001086eb0`, the exit-menu action send and the save/simulate prompt | body read (batch main-104) |
| `0x7000f3cc48` | `0xa8` | 0 | parses the argument with atoi and looks up the `"DEF_POS_Table1"` entry, returning 0 on failure | body read (batch main-104) |
| `0x7000f3ccf0` | `0x4c0` | 0 | table rebuild for the positioning screen: when the +`0x23e` flag is set it formats each entry via f... | body read (batch main-104) |
| `0x7000f3d1b0` | `0xe0` | 0 | when the +`0x23d` flag is clear, sends `"ACT_DP_HELP_OFF"`, sets the pause mode to 7 and refreshes th... | body read (batch main-104) |
| `0x7000f3d298` | `0x18` | 0 | calls `f_7000f3c26c` (left fielder text) and returns 0 | body read (batch 122) |
| `0x7000f3d2b0` | `0x15c` | 0 | strcmps the argument against "default", then routes to ACT_RESET_TO_CURRENT / ACT_RESET_TO_DEFAUL... | body read (batch main-104) |
| `0x7000f3d40c` | `0x14c` | 0 | the other reset variant: same strcmp, looks up handle `0x25f` and sends `"ACT_RESET_TO_CURRENT"` afte... | body read (batch main-104) |
| `0x7000f3d8f4` | `0x6c` | 0 | slot 11: strcasecmp against the "DefPositioning" help text fetched from the +`0x310` ui object of t... | body read (batch main-104) |
| `0x7000f3d960` | `0x360` | 3 | rebuilds defensive positioning: resets +`0x234`/+`0x120`, calls `f_7000f3dd2c` | body read (batch 122) |
| `0x7000f3dcc0` | `0x6c` | 0 | slot 4 of the `0x70021defe8` table: the same "DefPositioning" help lookup, one op longer | body read (batch main-104) |
| `0x7000f3f87c` | 0xc | 0 | returns the address of the "DefPositioning" help string at +`0x375` | body read (batch main-104) |
| `0x7000f3fe90` | `0x10` | 0 | one-jump wrapper into `f_7000f3fea0`, the `"PITCH_COUNT_STRIKES"` table builder | body read (batch main-104) |
| `0x7000f3fea0` | `0x614` | 1 | fills UI-table slot 628 with the PITCH_COUNT_BALLS/STRIKES and STRIKE_PCNT columns, then tail-cal... | body read (batch main-104) |

</details>
<details>
<summary><code>0x7000f40000</code> – <code>0x7000f7ffff</code> · 164 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000f404b4` | `0x24` | 0 | slot 8: builds the PitcherBatterStatus screen by calling `f_7000f404d8` | body read (batch main-104) |
| `0x7000f404d8` | `0x17f4` | 1 | builds the whole PitcherBatterStatus screen: 1713 lines of layout, SEASON/GAME tabs and a profile... | body read (batch main-104) |
| `0x7000f41e64` | `0x358` | 1 | appends the stat suffixes (", %d 3B", ", %d 2B", ", %d SB", ", %d BB") to a label with strcat | body read (batch main-104) |
| `0x7000f421bc` | `0x290` | 1 | formats the "Pitch %d" column header (`0xff`-byte strncpy) and fills the pitch list rows | body read (batch main-104) |
| `0x7000f43240` | `0xe0` | 0 | handles the ACT_PB_HANDEDNESS toggle: copies the +`0x788` value into +`0x12c` and refreshes the bat text | body read (batch main-104) |
| `0x7000f43320` | `0x140` | 0 | switches the panel to batter analysis: mode +`0xf8` = 3, stores the +`0x118` pointer and loads the "B... | body read (batch main-104) |
| `0x7000f43460` | `0x108` | 0 | pitcher analysis view: mode +`0xf8` = 2, byte at +`0x30662` = 1, then the "PITCHERANALYSIS" label and... | body read (batch main-104) |
| `0x7000f436a8` | `0x70` | 0 | stores atoi at +`0x134` then updates BatText and Zone_%d widgets | body read (batch 122) |
| `0x7000f43718` | `0xa8` | 0 | stores atoi at +`0x138`, updates Zone_%d text, sets +`0x144` | body read (batch 122) |
| `0x7000f437dc` | `0x44` | 0 | atoi(argument) then ACT_PB_HANDEDNESS handler `f_7000f448c0` | body read (batch 122) |
| `0x7000f43820` | `0x2ac` | 1 | cycles the stat page on ACT_BATTER_TO_AVG / ACT_AVG_TO_SLUG / ACT_SLUG_TO_PLOT and rebuilds the z... | body read (batch main-104) |
| `0x7000f43acc` | `0x34` | 1 | picks `"ACT_EXIT_PB_STATS"` or `"ACT_EXIT_TO_GAME"` from the +`0xf4`/+`0x144` flags and sends it | body read (batch main-104) |
| `0x7000f43b00` | `0x2b8` | 4 | when the +`0x100` count is non-zero, snprintf's `"Zone_%d"` names for the grid at +`0x18000` and create... | body read (batch main-104) |
| `0x7000f43db8` | 0x8 | 0 | interface thunk: rebases `x0` by -`0x98` and tail-jumps to the stat-page cycler `f_7000f43820` | body read (batch main-104) |
| `0x7000f43dc0` | `0x13c` | 2 | edits defensive alignment and formats text via `f_7000f43efc` | body read (batch 122) |
| `0x7000f43efc` | `0x9c4` | 4 | composes the pitcher-batter history text: dispatches +`0x78`, formats "%d for %d" and snprintfs a 0... | body read (batch main-104) |
| `0x7000f44c74` | `0x5bc` | 8 | refreshes the bat-text panel: picks the pitch history at +`0x18650` and rebuilds the "PitchHistory_... | body read (batch main-104) |
| `0x7000f45a50` | `0x314` | 1 | snprintf's `"PitchHistory_%d"` widget names and fills the pitch-history rows | body read (batch main-104) |
| `0x7000f460f4` | 0xc | 0 | returns the address of the "PitcherBatterStatus" screen name at +`0x4e3` | body read (batch main-104) |
| `0x7000f46170` | `0x274` | 0 | formats label with snprintf from fields of +`0xde8` | body read (batch 123) |
| `0x7000f46438` | 0x4 | 1 | PlayerOfTheGame destructor thunk: tail-calls `f_70007e10f0` on the object | body read (batch main-104) |
| `0x7000f46460` | `0x10` | 0 | one-jump wrapper into `f_7000f46470`, the `"PLAYER_TEAM_INX"` row builder | body read (batch main-104) |
| `0x7000f46470` | `0x204` | 1 | fills UI-table slot 629 with the PLAYER / PLAYER_TEAM_INX / STAT_STR rows and its doubles, then t... | body read (batch main-104) |
| `0x7000f46848` | 0xc | 0 | returns the address of the "PlayerOfTheGame" text field at +`0xcc6` of `x0` | body read (batch main-105) |
| `0x7000f46878` | 0x4 | 0 | vtable `0x70021df848` delete-stub: tail-calls free on `x0` with no field access | body read (batch main-105) |
| `0x7000f469b0` | `0x10` | 0 | tail-calls `f_7000f469c0`, which builds the bullpen panel's `"NUM_PITCHERS_IN_PEN"` element | body read (batch main-105) |
| `0x7000f469c0` | `0x36c` | 1 | builds the bullpen widget element table ("PITCHER", `"HOT_COLD"`, `"MENU_LABEL"`, `"W_STATUS"`) and han... | body read (batch main-105) |
| `0x7000f46d2c` | `0x24` | 0 | vtable slot 8 wrapper that calls `f_7000f46d50` to build the opponent's bullpen panel | body read (batch main-105) |
| `0x7000f46d50` | `0xb0c` | 1 | builds the opponent's bullpen substitution panel with the "SUBSTITUTION", "CONTACT" and "CLUTCH"... | body read (batch main-105) |
| `0x7000f47dd8` | 0xc | 0 | prints the log text at +`0x3fb` ("QuickMenu activated") with puts | body read (batch main-105) |
| `0x7000f47e78` | `0xd8` | 0 | parses int argument with atoi, then three setters | body read (batch 123) |
| `0x7000f47f94` | `0x18c` | 0 | the "@@A@@AAAAAAAAAAAAAA" menu handler: atoi of the argument into +`0xf8`, then `f_7000f48678` and f_... | body read (batch main-105) |
| `0x7000f4877c` | 0xc | 0 | returns the address of the "GoToMenu" menu-name string at +`0x2f1` | body read (batch main-105) |
| `0x7000f489b0` | `0x108` | 0 | resets the "FILTERED RESULTS" filter state: mode 2 at +`0xec` and a `0x144`-byte `0xff` fill at +`0x124` | body read (batch main-105) |
| `0x7000f48de8` | `0x4c` | 0 | initialises the ReplayVault list: calls `f_7000f49a30`, stores the result at +`0xf4` and hands +`0xb70`... | body read (batch main-105) |
| `0x7000f48e34` | `0x108` | 0 | switches the vault into the "SELECTED REPLAYS" mode: +`0xec` = 1, +`0xe8` = 1, +`0x22e8` cleared | body read (batch main-105) |
| `0x7000f48f50` | `0x10` | 0 | tail-calls `f_7000f48f60`, which builds the `"RV_FILTER_REPLAY_TYPE"` filter row | body read (batch main-105) |
| `0x7000f48f60` | `0x188` | 1 | builds the replay-vault row element table ("RV_ITEM", "RV_FILTER", "REPLAY_VAULT_ROWS", "RV_INNIN... | body read (batch main-105) |
| `0x7000f490e8` | `0x24` | 0 | vtable slot 8 wrapper that calls `f_7000f4910c` to build the ReplayVault filter panel | body read (batch main-105) |
| `0x7000f4910c` | `0x364` | 1 | builds the ReplayVault filter panel with the "All Players", "Both" and "All Innings" filter rows | body read (batch main-105) |
| `0x7000f49470` | `0x130` | 1 | fills the "All Plays" filter description: batter index from +`0xf4`, formatted via `f_7000f4a0a4` the... | body read (batch main-105) |
| `0x7000f495a0` | `0x14c` | 3 | fills a replay entry's description, falling back to "no description available" and logging a vaul... | body read (batch main-105) |
| `0x7000f496ec` | `0x148` | 1 | builds the replay comment buffer at +`0x2268` (operator new[] + memset) and stores the "not set" pl... | body read (batch main-105) |
| `0x7000f49a30` | `0x38c` | 4 | rebuilds replay list, measuring strings with strlen | body read (batch 123) |
| `0x7000f49dbc` | `0x130` | 1 | shows the `"RV_ExitSprite"` sprite: tests the pointer at +`0xe0` and drives the sprite via `f_700088e5`... | body read (batch main-105) |
| `0x7000f49eec` | 0x8 | 0 | adjustor thunk for the RV_ExitSprite method: this -= `0x98` then tail-calls `f_7000f49dbc` | body read (batch main-105) |
| `0x7000f49ef4` | `0xd8` | 0 | updates the `"By_FilterFocusSprite"` focus sprite from the byte at +`0x98` and returns 1 | body read (batch main-105) |
| `0x7000f49fcc` | `0xd8` | 0 | slot 28 copy of the focus-sprite routine: drives `"By_FilterFocusSprite"` from the byte at +`0x98` an... | body read (batch main-105) |
| `0x7000f4a0a4` | `0x12c` | 2 | formats a batter's name into the description buffer, writing "batter not found" when the index is... | body read (batch main-105) |
| `0x7000f4a5b8` | 0xc | 0 | returns the address of the "ReplayVault" title string at +`0x4c2` | body read (batch main-105) |
| `0x7000f4a608` | 0x4 | 0 | operator-delete stub for vtable `0x70021dfe00`: tail-calls free on `x0` | body read (batch main-105) |
| `0x7000f4a740` | `0x10` | 0 | tail-calls `f_7000f4a750`, which builds the scoreboard's `"PITCHES_IN_INNING"` element | body read (batch main-105) |
| `0x7000f4a750` | `0x1034` | 1 | builds the home-run/scoreboard element table ("SPEED", "SPEED2", "HR_TEAM", "HR_DIST", "GP_BUTTON... | body read (batch main-105) |
| `0x7000f4b784` | `0x4370` | 1 | large linescore formatter: builds the box-score text rows ("SOLO", "LEFT ON BASE", "HOME RUNS") i... | body read (batch main-105) |
| `0x7000f5039c` | `0xce0` | 0 | event switch on the animation id (`0x166`/`0xdc`/`0x47`): dispatches the batter-bar swap, pitch-speed a... | body read (batch main-105) |
| `0x7000f510a4` | `0xbc` | 1 | hides the pitcher/batter bars: checks the enabled byte at +`0x10` and fires the "ACT_PITCHER_BATTER... | body read (batch main-105) |
| `0x7000f51160` | `0x70` | 1 | brings in the final-inning pitcher bar when the mode field at +`0x808` equals 2, tail-calling f_700... | body read (batch main-105) |
| `0x7000f511d0` | `0x6d8` | 1 | picks the team crowd/home-run callout ("LET'S GO RED SOX!", "GOODBYE HOMERUN!", "Grand Slam") fro... | body read (batch main-105) |
| `0x7000f518a8` | `0x190` | 2 | builds the "First AB" player-card stat line, formatting a rate with the `"%1.2f"` helper `f_7001859b50` | body read (batch main-105) |
| `0x7000f51a38` | `0x238` | 1 | maps a panel name (":STARTING_LINEUP", ":STARTING_PITCHER", ":REPLAY") to its title ("Starting Li... | body read (batch main-105) |
| `0x7000f51c70` | `0x82c` | 1 | panel switch (compares `x2` with `0x16`) that fills the box-score totals rows (":TOTALLEFTONBASE", ":... | body read (batch main-105) |
| `0x7000f5249c` | `0x10c` | 1 | formats the pitch speed with snprintf and pushes it into the `"ACT_PITCH_SPEED"` label | body read (batch main-105) |
| `0x7000f525a8` | `0xb0` | 1 | checks moment payoff state and calls `f_7000e28bd8` | body read (batch 123) |
| `0x7000f52658` | `0x2a0` | 1 | starts the scorebar quick-off set ("ACT_HR_ANIM_QUICK_OFF", "ACT_SLIDEOUT_OUT", "ACT_INTERACTIVE_... | body read (batch main-105) |
| `0x7000f528f8` | `0x4c` | 1 | marks the interactive prompt closed at +`0x64` and brings in the next slideout when the counter at... | body read (batch main-105) |
| `0x7000f52944` | `0x2bc` | 1 | drives the pitch clock prompt: turns "ACT_PITCH_CLOCK_ON"/"ACT_PITCH_CLOCK_OFF" and triggers "ACT... | body read (batch main-105) |
| `0x7000f52e48` | `0x1720` | 1 | large panel builder using operator new[] and free | body read (batch 123) |
| `0x7000f54568` | `0x340` | 0 | parses the "Scorebar state %d" argument with atoi and animates the scorebar into the requested state | body read (batch main-105) |
| `0x7000f548c4` | `0x124` | 0 | chooses which stolen-base indicator (`"SB_FIRST_BASE"`, `"SB_SECOND_BASE"`, `"SB_THIRD_BASE"`) to display | body read (batch main-105) |
| `0x7000f549f0` | `0x25c` | 0 | parses "STARTING"/"LEAVING" with atoi and starts or ends the pitcher/batter bars via `f_700058a0e0` | body read (batch main-105) |
| `0x7000f54da8` | `0x574` | 0 | maps a defensive-position index to its label: 1 selects `"DP_LF"`/`"DP_CF"`/`"DP_RF"`, otherwise `"DP_%d"` | body read (batch main-105) |
| `0x7000f55414` | `0x7c` | 0 | hides the batter bars when the mode at +`0x60` is set and the state at +`0x808` differs; returns 1 ot... | body read (batch main-105) |
| `0x7000f554fc` | `0x54` | 0 | parses atoi argument and stores at +`0x30` | body read (batch 123) |
| `0x7000f55550` | `0x150` | 0 | sets +`0x828`=2 and builds string via operator new[]/strcpy | body read (batch 123) |
| `0x7000f556a0` | `0x24` | 0 | returns ClosedCaption flag via `f_7000f1ebb8` on +`0xac8` | body read (batch 123) |
| `0x7000f55720` | `0x160` | 0 | plays `"Scorebar_SlideUps"` on the LineupTable sub-object and stores the value in +`0xe54`; 3 trap sites | body read (batch main-105) |
| `0x7000f55880` | `0x428` | 0 | builds the batter-info databars: names `"BatterInfo%d"`, `"Databar%d"` and their `"Bar%d"`/"Percentage"... | body read (batch main-105) |
| `0x7000f55cb0` | `0x124` | 0 | atoi of "STARTING"/"LEAVING" then `f_700058a0e0`, gated on the byte at +`0x3b` | body read (batch main-105) |
| `0x7000f55dd4` | `0x124` | 0 | atoi of "STARTING"/"LEAVING" then `f_700058a0e0`, gated on the byte at +`0x3b` (second 292-byte copy) | body read (batch main-105) |
| `0x7000f55ef8` | `0x60` | 0 | fires the home/away score scroll (`"ACT_HOME_SCORE_SCROLL"`, `"ACT_AWAY_SCORE_SCROLL"`) when the cach... | body read (batch main-105) |
| `0x7000f56004` | `0x4c` | 0 | stores atoi argument at +`0xa48` | body read (batch 123) |
| `0x7000f56050` | `0x118` | 0 | atoi of a slide-up index, then sets the "ModifiableText" label on the `"Scorebar_SlideUps"` object | body read (batch main-105) |
| `0x7000f561d0` | `0x34` | 0 | tests `f_7000e28ba4` then calls `f_7000e28c1c` | body read (batch 123) |
| `0x7000f56204` | `0xa8` | 0 | parses atoi argument and calls `f_7000a6d7a0` | body read (batch 123) |
| `0x7000f56410` | `0x9c` | 1 | stops the `"ACT_HR_ANIM_QUICK_OFF"` and `"ACT_SLIDEOUT_OUT"` animations when the selector at +`0xa34` i... | body read (batch main-105) |
| `0x7000f564b4` | `0x23c` | 3 | one-shot quick-off: hides the pitcher/batter bars, HR anim, slideout and interactive prompt toget... | body read (batch main-105) |
| `0x7000f566f0` | `0x2d4` | 1 | runs the batter-bar swap sequence (swap-set, player card on, swap-in/out) using a new[]-allocated... | body read (batch main-105) |
| `0x7000f56a10` | 0x4 | 0 | operator-delete stub for vtable `0x70021dfe68`: tail-calls free on `x0` | body read (batch main-105) |
| `0x7000f56a60` | `0x10` | 0 | tail-calls `f_7000f56a70`, which builds the player-stats table's `"NUM_PLAYERS"` element | body read (batch main-105) |
| `0x7000f56a70` | `0x470` | 1 | builds the player-stats table element table: "PLAYER", `"NUM_PLAYERS"`, `"NUM_STATS"`, `"COL_1_TOTAL"`... | body read (batch main-105) |
| `0x7000f56ee0` | `0xa0` | 0 | looks up "PlayerStatsTableSD" by name and stores the resulting row index at +`0x260` | body read (batch main-105) |
| `0x7000f56f80` | `0xa0` | 0 | looks up "PlayerStatsTableSD" from the +`0x28` sub-object and stores the resulting row index at +`0x1c8` | body read (batch main-105) |
| `0x7000f575c8` | `0x24` | 0 | vtable slot 8 wrapper that calls `f_7000f575ec` to build the "POSITION PLAYERS" stats panel | body read (batch main-105) |
| `0x7000f575ec` | `0x918` | 1 | builds the PlayerStats panel: tabs "POSITION PLAYERS"/"PITCHERS", columns "PCLT", `"HR/9"`, `"BB/9"`,... | body read (batch main-105) |
| `0x7000f588b8` | `0xa8` | 1 | constructor: installs vtable, operator new[], tail `f_7000f58b5c` | body read (batch 123) |
| `0x7000f59514` | 0xc | 0 | returns the address of the "PlayerStats" panel title at +`0x939` | body read (batch main-105) |
| `0x7000f595b4` | `0xc60` | 0 | builds the substitution screen with the LineUp_Table and Bench_Table panes plus the SUBSTITUTION_... | body read (batch main-105) |
| `0x7000f5a214` | `0x190` | 0 | backs out of the substitution screen via the cancel animations and the designated-hitter/backed-o... | body read (batch main-105) |
| `0x7000f5a420` | `0x658` | 0 | switches the substitution screen between the `"LineUp_Table"` and `"Bench_Table"` panes when the benc... | body read (batch main-105) |
| `0x7000f5aa78` | `0x2d8` | 0 | logs the "Player index = %d Bench Index = %d" pair and performs the lineup-to-bench player swap | body read (batch main-105) |
| `0x7000f5ad50` | `0x2b4` | 0 | handles a `"LineUp_Table"` row selection: atoi of the row index and an update of the selected-row f... | body read (batch main-105) |
| `0x7000f5b33c` | `0x60` | 0 | looks up the `"LineUp_Table"`/`"Bench_Table"` object by name from +`0x27` and writes the resulting flag... | body read (batch main-105) |
| `0x7000f5b39c` | `0x40` | 0 | parses atoi argument then calls `f_70000aa6c0` | body read (batch 123) |
| `0x7000f5b3dc` | `0x5a4` | 0 | atoi of the mode argument, then picks the SUBSTITUTION_2P / CoopNonCapt / ManagerMode / Retro var... | body read (batch main-105) |
| `0x7000f5b998` | `0x38c` | 0 | builds the manager-mode substitution line-up table, naming its row-count element `"_COUNT"` | body read (batch main-105) |
| `0x7000f5bd34` | `0x40` | 0 | parses atoi argument into byte +`0x17e` | body read (batch 123) |
| `0x7000f5bda8` | `0x70` | 0 | parses atoi argument and compares with 1 | body read (batch 123) |
| `0x7000f5be18` | `0x90` | 0 | atoi then keys `f_7000f5fc80` on +`0x16c` | body read (batch 123) |
| `0x7000f5bea8` | `0x124` | 0 | atoi, bound-checks below 3, calls `f_7000f60218` | body read (batch 123) |
| `0x7000f5bfcc` | `0x7c` | 0 | stores atoi at +`0x198` and range-checks to 7 | body read (batch 123) |
| `0x7000f5c048` | `0x80` | 0 | stores atoi argument at +`0x19c` | body read (batch 123) |
| `0x7000f5c0d0` | `0x10` | 0 | tail-calls `f_7000f5c0e0`, which builds the lineup/bench widget's `"SELECTED_PLAYER"` element | body read (batch main-105) |
| `0x7000f5c0e0` | `0x4ac` | 1 | builds the lineup/bench list element table ("LINEUP", "BENCH", "LINEUP_POS", "BENCH_POS", "SELECT... | body read (batch main-105) |
| `0x7000f5c58c` | `0x12c` | 1 | constructor: installs vtable, operator new(`0x28`), links helpers | body read (batch 123) |
| `0x7000f5c6b8` | `0x368` | 1 | exit path of the `"LineUp_Table"` pane: dispatches the ACT_Exit_Sub_StandAlone animation for codes... | body read (batch main-105) |
| `0x7000f5cb0c` | `0x24` | 0 | vtable slot 8 wrapper that calls `f_7000f5cb30` to build the "OFFENSIVE SUBSTITUTION" dialog | body read (batch main-105) |
| `0x7000f5cb30` | `0xea4` | 1 | builds the substitution dialog rows: "LINEUP", "OFFENSIVE SUBSTITUTION", "INJURY SUBSTITUTION", "... | body read (batch main-105) |
| `0x7000f5de60` | `0x110` | 1 | when the byte at +`0x17e` is set, looks up `"LineUp_Table"` (name at +`0x4b6`) and refills the pointer... | body read (batch main-105) |
| `0x7000f5df70` | 0x8 | 0 | adjustor thunk: this -= `0x98` then tail-calls the LineUp_Table method `f_7000f5de60` | body read (batch main-105) |
| `0x7000f5e2e0` | `0x1434` | 8 | substitution validator: shows the error/confirm text ("Cannot sub for Pitcher.", "You must replac... | body read (batch main-105) |
| `0x7000f5f900` | `0x310` | 2 | refreshes the `"LineUp_Table"` rows: reads the row count at +`0x174` and rebuilds the entries through... | body read (batch main-105) |
| `0x7000f60120` | `0xf8` | 1 | selects the exit animation ("ACT_Exit_Substitution", "ACT_Exit_Sub_Offense", "ACT_Exit_Sub_StandA... | body read (batch main-105) |
| `0x7000f611f8` | 0xc | 0 | returns the address of the "Substitution" title string at +`0x932` | body read (batch main-105) |
| `0x7000f61248` | 0x4 | 0 | operator-delete stub for vtable `0x70021e04d0`: tail-calls free on `x0` | body read (batch main-105) |
| `0x7000f61378` | 0x4 | 0 | operator-delete stub for vtable `0x70021e0538`: tail-calls free on `x0` | body read (batch main-105) |
| `0x7000f613a0` | `0x10` | 0 | tail-calls `f_7000f613b0`, which builds the player card's `"PLAYER_ETEAM"` logo element | body read (batch main-105) |
| `0x7000f613b0` | `0x1d0` | 1 | builds the player-card element table ("LOGO", "PLAYER", `"PLAYER_TEAM"`, `"PLAYER_ETEAM"`) then tail-... | body read (batch main-105) |
| `0x7000f617a0` | `0x23c` | 1 | custom team transition: runs the PLAY_MOVIE / PLAY_MOVIE_LOOP / SET_MOVIE_NAME commands and the T... | body read (batch main-105) |
| `0x7000f6206c` | `0x6c` | 0 | atoi argument then tail `f_7000899ae4` with float zero | body read (batch 123) |
| `0x7000f621dc` | `0x100` | 0 | handles the three transition exit codes `0x7a`/`0x7b`/`0x7c` and plays the `"ACT_EXIT"` animation | body read (batch main-105) |
| `0x7000f624e0` | 0x4 | 0 | operator-delete stub for vtable `0x70021e05e0`: tail-calls free on `x0` | body read (batch main-105) |
| `0x7000f6256c` | `0x18` | 1 | tail-calls `f_70003d3d50` on the GameAudio sub-object at `x2`+`0x6e0` with length `0x80` and flag 1 | body read (batch main-106) |
| `0x7000f62684` | `0x2fc` | 0 | virtual update gated by +`0x10` byte, calls GameUniScorer | body read (batch 123) |
| `0x7000f62980` | `0x30` | 0 | on the Pause Menu event, sets -1.0f and passes the +`0xe22` field to the SCREAM audio call `f_7001aa`... | body read (batch main-106) |
| `0x7000f62a0c` | `0x74` | 0 | event `0x164` ("Sub Pitcher - Game Audio") handler: tests the byte at `x1`+1, then builds a name via... | body read (batch main-106) |
| `0x7000f62a80` | `0xfc` | 0 | event `0x183` handler: reads the float at `x1`+0xc, checks the +`0x345` flag and plays the PITCHER_THRO... | body read (batch main-106) |
| `0x7000f62b7c` | `0x204` | 0 | event `0x182` handler: compares the float at `x1`+`0x18` and plays the FIELDER_CATCH / CATCH_BULLPEN au... | body read (batch main-106) |
| `0x7000f62d80` | `0x380` | 0 | SCREAM audio update: calls `f_7001aa1d70` then `f_70003e9a18` | body read (batch 123) |
| `0x7000f6319c` | `0x60` | 0 | compares 12 bytes at `x1`+`0xea2` with `"<HR_EMITTER>"` after checking the value at `x1`+`0x10` is 1 or 2 | body read (batch main-106) |
| `0x7000f63670` | `0x5d4` | 0 | copies state with memcpy and calls `f_7000d6a02c` | body read (batch 123) |
| `0x7000f63c44` | `0x17c` | 0 | serialises a block with strcpy, memcpy and memset | body read (batch 123) |
| `0x7000f63dc0` | `0x154` | 0 | HomeRunSoundTaskClass entry: stores the `x9`+`0x6e3` name pointer at +`0x28` and compares the sound id... | body read (batch main-106) |
| `0x7000f63f14` | `0x118` | 0 | HomeRunSoundTaskClass slot 4: compares the ids at `x1`+`0xb0` and +`0xf8` against 1, then calls f_70003... | body read (batch main-106) |
| `0x7000f6404c` | `0x154` | 0 | HomeRunMarkerSoundTaskClass entry: stores the `x9`+`0x909` name at +`0x28` and compares the sound id at... | body read (batch main-106) |
| `0x7000f641a0` | `0x118` | 0 | HomeRunMarkerSoundTaskClass slot 4: compares the ids at `x1`+`0xb0` and +`0xf8` against 4 and calls f_7... | body read (batch main-106) |
| `0x7000f64320` | `0x5c` | 1 | lazily creates the `"PlayByPlay_Griffey"` object and stores it in the +`0x228` slot of the script object | body read (batch main-106) |
| `0x7000f643ac` | 0x4 | 1 | slot 0 of the KG_Welcome vtable: single tail call to `f_70003e5418` | body read (batch main-106) |
| `0x7000f647f4` | `0x13c` | 0 | picks one of the KG_Pos_Def_* position-defence lines from the virtual at vtable+`0x100` compared ag... | body read (batch main-106) |
| `0x7000f64930` | `0x90` | 0 | chooses between KG_Pos_Off_HR and KG_Pos_Off_NDHR from the +`0x120` value and the +`0x125` byte, then... | body read (batch main-106) |
| `0x7000f649c0` | `0xc0` | 0 | checks the +`0x9c` byte and calls `f_70003e83fc` with the `"KG_Pos_Def_Generic"` line, `x2` = 0, `x3` = `0x400` | body read (batch main-106) |
| `0x7000f64a80` | `0x1a4` | 0 | handles event codes `0xe1` and `0x144` by calling `f_7000dcd510` and building the "GJJJJJGJGJJJGGJJJ" line | body read (batch main-106) |
| `0x7000f64e0c` | `0x78` | 0 | plays `"KG_Welcome"` when the float at +`0x28` is above zero, pulling the object at +`0x628` | body read (batch main-106) |
| `0x7000f64e84` | `0x5c` | 1 | lazily registers the `"PlayByPlay_RF_RF"` handler in the +`0x228` slot, creating it once | body read (batch main-106) |
| `0x7000f64f94` | `0x950` | 0 | PXP slot 31: "DoIntroLineupLeadInPXP" — branches on the +`0x2e4` state (`0x1d`), builds the intro lin... | body read (batch main-106) |
| `0x7000f6daf0` | `0x2d0` | 0 | PXP slot 67: StealRunnerGoes steal commentary; builds a tagged record and dispatches a virtual ne... | body read (batch main-106) |
| `0x7000f6ddc0` | `0x28f0` | 0 | PXP slot 72: hit-prediction call path with HitPredictionGRD / HitPredictionRISPThirdTwoOuts / Fin... | body read (batch main-106) |
| `0x7000f706b0` | `0x16a0` | 0 | PXP slot 71: "BaseResultOut" result handler; calls `f_7000dcfcd4` then `f_7000206020` and the score h... | body read (batch main-106) |
| `0x7000f74440` | `0x1408` | 0 | PXP slot 17: "Strikeout" commentary branch; tests the +`0x68` field and clears two 8-byte stack slots | body read (batch main-106) |
| `0x7000f76770` | `0x7d0` | 0 | PXP slot 16: IntentionalWalk handler; clears the walk script phrases via `f_70003d9494` on the +0x1... | body read (batch main-106) |
| `0x7000f77610` | `0x5b8` | 0 | PXP slot 95: TagOutBetweenBases play-result handler; calls `f_70016703f0` and `f_7001662598` | body read (batch main-106) |
| `0x7000f7804c` | `0x7f4` | 0 | PXP slot 105: CatchLinerInfielder result handler; 423 operations, one unreachable trap site | body read (batch main-106) |
| `0x7000f7a650` | `0x400` | 0 | PXP slot 91: CatcherBlockInfoHandler — reads the +`0x487` byte and calls `f_70000c1230` and `f_7000329ec4` | body read (batch main-106) |
| `0x7000f7afd8` | `0x374` | 0 | PXP slot 86: HitByPitch event handler; builds a `0x70`-tagged stack record and calls `f_7000fa20a4` | body read (batch main-106) |
| `0x7000f7b34c` | `0xd50` | 0 | PXP slot 84: SubPitcher handler; reads +`0x320`, takes `x29`-0x8 as an out pointer and calls `f_700181`... | body read (batch main-106) |

</details>
<details>
<summary><code>0x7000f80000</code> – <code>0x7000fbffff</code> · 29 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000f844a8` | `0x200` | 0 | PXP slot 21: PitcherHit handler; early-out on the +`0x402` byte and reads the float at +`0x4fc` | body read (batch main-106) |
| `0x7000f846a8` | `0x668` | 0 | PXP slot 61: the PxPHitResultFoul stop path that clears the hit-result event buffer | body read (batch main-106) |
| `0x7000f84f20` | `0x1088` | 0 | PXP slot 19: BaseHitOutfield handler; gated on +`0x433`/+`0x3e2` and ends storing `x24` into +`0x3f2` | body read (batch main-106) |
| `0x7000f88b28` | `0xcac` | 0 | PXP slot 55: Misplay handler; reads the float at +`0x4bc` and writes +`0x240` and +`0x1e0` | body read (batch main-106) |
| `0x7000f8a0c0` | `0x730` | 0 | PXP slot 39: StealResultThrow handler, entered only when +`0x204` is not 1; calls `f_7000e42b9c` | body read (batch main-106) |
| `0x7000f8a7f0` | `0x10f0` | 0 | PXP slot 43: RunnerScores / RunnerScoresWinning scoring commentary handler, 966 operations | body read (batch main-106) |
| `0x7000f8e55c` | `0xdd4` | 0 | PXP slot 32: CatchFly handler; 748 operations, calls `f_7000dda5f0` | body read (batch main-106) |
| `0x7000f90034` | `0x408` | 0 | PXP slot 103: FieldedBall handler; calls `f_7000d1cd78` first and clears the +`0xb4` stack slot | body read (batch main-106) |
| `0x7000f906cc` | `0x268` | 0 | PXP slot 101: GreatStop handler; loads the +`0xda0` object and calls `f_7000e467b8` | body read (batch main-106) |
| `0x7000f92c08` | `0x148` | 0 | PXP slot 10: audio-bank loader for PXP_RF — returns 0 when `f_70000a7fa0` reports already loaded, e... | body read (batch main-106) |
| `0x7000f92d50` | `0xa78` | 0 | PxP handler dispatching via `f_7000e488fc` No Doubt Home Run | body read (batch 123) |
| `0x7000f93834` | `0x20c` | 0 | PXP_RF id mapper: compares the 16-bit id at +0x8 with `0x22d` / `0x2a7` / `0x35d` and returns a code, 0... | body read (batch main-106) |
| `0x7000f93a94` | `0x214` | 0 | slot 12 ReloadSaveData: re-reads PXP_RF_SAVE.BIN through `f_70003d5ea0` with a `__cxa_guard_acquire`... | body read (batch main-106) |
| `0x7000f93ca8` | `0x114` | 0 | slot 13: saves the pxpSave block into PXP_RF_SAVE.BIN via `f_70003d5aa0`, tagged with the 1.2.12 ve... | body read (batch main-106) |
| `0x7000f93e80` | `0x38` | 1 | resets `0x2e4`-byte buffer to `0xff` and sets +`0x3844`=19 | body read (batch 123) |
| `0x7000f94700` | `0x27e0` | 0 | slot 123: pitcher-intro script handler for the Pitcher Intro clear phrases and the HALF INNING line | body read (batch main-106) |
| `0x7000f9d764` | `0x2b4` | 12 | computes a distance using sqrtf over `f_7000e4a8e4` | body read (batch 124) |
| `0x7000fa28b0` | `0x42c` | 1 | sorts a float array with qsort and reads fields | body read (batch 125) |
| `0x7000fa5910` | `0x430` | 2 | reads the +`0xda0` record and qsorts a derived array | body read (batch 125) |
| `0x7000fa6ef0` | `0x3dc` | 1 | allocates a vector with operator new, fills and frees it | body read (batch 125) |
| `0x7000fa95b0` | `0x1dc` | 3 | parses text with atoi into two zeroed output ints | body read (batch 125) |
| `0x7000fab57c` | `0x14` | 3 | `std::vector` length-error path for the vector at +`0x4c0`: reports through `f_700000e650`, then f_7000... | body read (batch main-106) |
| `0x7000fad808` | `0x5c` | 1 | lazily registers the PlayByPlayMiLB handler in the +`0x228` slot, creating it once | body read (batch main-106) |
| `0x7000fad928` | `0x9a8` | 0 | PXP_MILB slot 31: the DoIntroLineupLeadInPXP variant that branches on +`0x2e4` == `0x3e` and uses rand() | body read (batch main-106) |
| `0x7000fb5d80` | `0x21c` | 0 | PXP_MILB slot 67: StealRunnerGoes handler; stores the `0xfb` record and calls `f_7000fee620` / f_7000... | body read (batch main-106) |
| `0x7000fb6154` | `0x265c` | 0 | PXP_MILB slot 72: hit-call path that adds the NoHitterHitCall line to the RF twin's prediction st... | body read (batch main-106) |
| `0x7000fb87b0` | `0x1650` | 0 | PXP_MILB slot 71: BaseResultOut result handler, 1256 operations and 2 trap sites | body read (batch main-106) |
| `0x7000fbc764` | `0xdd8` | 0 | PXP_MILB slot 17: Strikeout commentary handler, 782 operations with `f_7000dd9448` | body read (batch main-106) |
| `0x7000fbd684` | `0x760` | 0 | PXP_MILB slot 16: IntentionalWalk handler that clears the walk script phrases | body read (batch main-106) |

</details>
<details>
<summary><code>0x7000fc0000</code> – <code>0x7000ffffff</code> · 29 functions</summary>

| Address | Bytes | Callers | Role | Basis |
|---|---|---|---|---|
| `0x7000fc061c` | `0x594` | 0 | PXP_MILB slot 95: TagOutBetweenBases play-result handler, 300 operations, calls `f_7000dd9448` | body read (batch main-106) |
| `0x7000fc0d40` | `0x528` | 0 | PXP_MILB slot 91: PitchGetsAway handler; reads the +`0x487` byte and calls the fielding-info helpers | body read (batch main-106) |
| `0x7000fc17f8` | `0x3b4` | 0 | PXP_MILB slot 86: play-by-play handler for the "HitByPitch" event; builds the event record then m... | body read (batch main-107) |
| `0x7000fc1bac` | `0xd3c` | 0 | PXP_MILB slot 84: "SubPitcher" handler; reads the +`0x320` field into the stack record before the c... | body read (batch main-107) |
| `0x7000fca108` | `0x1f8` | 0 | PXP_MILB slot 21: "PitcherHit" handler; gates on the +`0x402` byte and reads the +`0x4fc` float | body read (batch main-107) |
| `0x7000fca300` | `0x628` | 0 | PXP_MILB slot 61: foul-result handler; gates on +`0x3d8`, clears the event buffer, compares +`0x240`... | body read (batch main-107) |
| `0x7000fcc354` | `0xfdc` | 0 | PXP_MILB slot 19: "BaseHitOutfield" handler; gates on +`0x433` and writes the +`0x3f2` byte | body read (batch main-107) |
| `0x7000fcf368` | `0xb80` | 0 | PXP_MILB slot 55: "Misplay" handler; reads the +`0x4bc` float and writes +`0x240` and +`0x1e0` | body read (batch main-107) |
| `0x7000fd076c` | `0x70c` | 0 | PXP_MILB slot 39: "StealResultThrow" handler; early-outs when +`0x204` is 1 and sets +`0x23c` to 1 | body read (batch main-107) |
| `0x7000fd1910` | `0x840` | 0 | PXP_MILB slot 105: "CatchLinerInfielder" handler; 540 lines with three unreachable trap sites | body read (batch main-107) |
| `0x7000fd2150` | `0x1080` | 0 | PXP_MILB slot 43: picks between the "RunnerScores" and "RunnerScoresWinning" lines for a scoring... | body read (batch main-107) |
| `0x7000fd480c` | `0xae8` | 0 | PXP_MILB slot 32: "CatchFly" handler; 717 lines of fly-ball commentary with 13 indirect calls | body read (batch main-107) |
| `0x7000fd6594` | `0x280` | 0 | PXP_MILB slot 101: "GreatStop" fielding-highlight handler using the +`0xda0` member | body read (batch main-107) |
| `0x7000fd85bc` | 0x4 | 0 | PXP_MILB slot 5: 5-line tail call into `f_7000e472cc`, the FielderMissedCatchHandler routine | body read (batch main-107) |
| `0x7000fd85c0` | `0x140` | 0 | PXP_MILB slot 10: loads the PXP_MILB audio bank (mrk, tbl, ctl, skx) and returns 0 on both exits | body read (batch main-107) |
| `0x7000fd9494` | `0x21c` | 0 | PXP_MILB slot 12: ReloadSaveData_MiLB - reloads PXP_MILB_SAVE.BIN behind the save-code guard | body read (batch main-107) |
| `0x7000fd96b0` | `0x114` | 0 | PXP_MILB slot 13: pxp_MiLBSave - writes the PXP_MILB progress block to PXP_MILB_SAVE.BIN | body read (batch main-107) |
| `0x7000fd9a80` | `0x1b4` | 1 | memsets `0x2e4` bytes at object+`0x356c` to `0xff` | body read (batch 126) |
| `0x7000fd9d44` | `0x6f8c` | 0 | PXP_MILB slot 120: 7517-line chatter dispatcher with 130 indirect calls; logs the Tsunami registr... | body read (batch main-107) |
| `0x7000fe0cd0` | `0x29a4` | 0 | PXP_MILB slot 123: clears defensive-lineup, pitcher-intro and sub-intro script phrases; emits HAL... | body read (batch main-107) |
| `0x7000ff6560` | `0x1dc` | 2 | parses text with atoi into two out params and calls `f_700183aa1c` | body read (batch 128) |
| `0x7000ff98e8` | `0x5c` | 1 | lazy accessor for the `"PlayByPlay_PG"` object: creates it at +`0x228` once and returns the pointer | body read (batch main-107) |
| `0x7000ff9944` | `0x40` | 1 | constructs object: class ptr at +0x0, 0 at +0x8, `f_70003ef934` at +`0x20` | body read (batch 128) |
| `0x7000ff99ac` | `0xc8` | 0 | PGPXP marker-pool slot 2: one-time init protected by `__cxa_guard_acquire`, walking +`0xc80` and +`0xc88` | body read (batch main-107) |
| `0x7000ff9bb8` | `0x174` | 0 | menu callback using "Options Explorer": switches on `x0 - 0x33` and reads the +`0xa8c` option index | body read (batch main-107) |
| `0x7000ff9d2c` | `0xa4` | 0 | formats the "[HALF INNING]" script tag into the +`0x154` buffer and dispatches when +0xc is set | body read (batch main-107) |
| `0x7000ffa154` | `0x114` | 0 | PGPXP marker-pool slot 10: loads the PGPXP marker bank and its Audio Marker Pool | body read (batch main-107) |
| `0x7000ffa2b4` | `0x5c` | 1 | lazy accessor for the "PlayByPlay" object: allocates it at +`0x228` on first use | body read (batch main-107) |
| `0x7000ffa3d4` | `0xabc` | 0 | PXP slot 31: DoIntroLineupLeadInPXP - builds the lineup intro lead-in with strncpy and rand | body read (batch main-107) |

</details>

## Functions by shape

These functions have no string and no symbol. The shape is read from the generated C: a getter loads a field and returns it, a forwarder tail-calls another function, an empty stub returns at once. They are counted here; listing them one by one would run to thousands of rows.

| Shape | Count | Meaning |
|---|---|---|
| unknown | 7341 | no simple shape; counted with its caller only |
| getter | 505 | reads a field and returns it |
| thunk | 402 | jumps through a function pointer |
| empty | 395 | returns immediately; an empty virtual hook |
| const | 368 | returns a constant |
| tailcall | 316 | tail-calls another function |
| setter | 266 | writes a field |
| dispatch | 185 | calls through a table |
| trap | 12 | unreachable trap (an assert stub) |
