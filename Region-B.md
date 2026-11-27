`_Generated` by `tools/wiki_build.py` from `docs/map/regions/B-0x7000600000-0x7000bfffff.md` in the repo. The page is rewritten on every build._

Region B of `main` is `0x7000600000` to `0x7000bfffff`: 6 MB in 24 windows of 256 KB each, holding between about 430 and 1,540 functions per window. Addresses are 1.0.20.

It was read from the address index and from the region's strings, callers, callees and vtable slots. The generated C was not read for any function here and no function was run.

Tags: [C] confirmed by a string, SDK symbol or documented fact shown in the index; [I] inferred from a strong pattern (neighbouring strings, callers, vtable roles); [H] guess, not checked.

## Summary

| Part | Where | What it holds |
|---|---|---|
| Whole region | 6 MB, 24 windows of 256 KB | Between about 430 and 1,540 functions per window; most of the region's functions are still only known by their strings |
| Eastern half | Upper windows | Online and Diamond Dynasty code: party and matchmaking, network sessions, login, a texture download state machine, a player-creation vault upload, and mini-season and challenge rewards |
| Western half | Lower windows | The offline game: the create-player and presentation (cutscene) front end, roster moves, franchise setup, the UI widget library, and the league and player data tables |
| First window | `0x7000600000` | A reflection and serialization layer (a "Flux" archive plus a bundled JSON library), which the rest of the game uses to read and write its data files |
| Last window | `0x7000bc0000` | The Road to the Show attribute, token and perk screens |
| Brief addresses | `0x70008dc5b0`, `0x7000a32ce0` | Not function entry points in the index, so they are not examined here |

## Windows

Each window is `0x40000` bytes. "Strings" are short fragments taken from the window's `region` theme list or from the nearest string-bearing functions.

| Window | Subsystem | Tag | Evidence |
|---|---|---|---|
| `0x7000600000` | Reflection and serialization layer, with a bundled JSON library | [I] | "FluxNodeArchive", "FluxAttributeConversion", `"nlohmann/detail/iterators"`<sup>[C]</sup> |
| `0x7000640000` | Generic parsers and text helpers (number parsing, format and pattern handling, a regex-style matcher) | [H] for the regex part; [I] for parsers | "overflow", "expected", "captures", `"calendar_date"`, `"franchise_id"`<sup>[C]</sup> |
| `0x7000680000` | Create-player and career front end | [I] | `"FRONTEND\\CreatePlayer\\CreatePlayerAnimDefns.xml"`, "Style %d"<sup>[C]</sup> |
| `0x70006c0000` | Presentation engine: cutscenes, cameras, scene players | [I] | "PresEngineBase", "SceneBase", "Camera", "DialogSceneFE"<sup>[C]</sup> |
| `0x7000700000` | Roster moves: promote, bench, waivers, designate for assignment | [I] | "Unable to designate player for assignment! team="<sup>[C]</sup> |
| `0x7000740000` | Franchise and career setup, female roster generation, schedule options | [I] | "FEMALE_ROSTERS game option is enabled", `"num_mlb_games"`<sup>[C]</sup> |
| `0x7000780000` | Trades, team strategy, uniforms | [I] | `"TradeScoreSystem.xml"`, `"FRONTEND\\Uniforms\\MlbUnis.json"`, "RivalStrategy"<sup>[C]</sup> |
| `0x70007c0000` | Player database tables and season events | [I] | `"D_PLR_PROFILE"`, `"D_PLYR_CONTRACT"`, "UpdateContracts", "EventEndOfSeason"<sup>[C]</sup> |
| `0x7000800000` | UI rendering: glow, blur, drop shadow, grid cell indexes | [I] | "UIGlowBlurRow", "UIPremultiplyAlpha", `"CELL_INDEX"`, `"CURRENT_ROW"`<sup>[C]</sup> |
| `0x7000840000` | UI widgets: tables, tabs, text boxes | [I] | "uiElementDataTable Mask 0x%lx", `"TAB_COUNT"`, `"NUM_ROWS"`<sup>[C]</sup> |
| `0x7000880000` | Options menus and texture asset lists | [I] | "option" (25 uses), `"EXT_TEX"`, "LogoNormalMap", "ArenaUniforms"<sup>[C]</sup> |
| `0x70008c0000` | League and player data access, player appearance and attribute fields | [I] | "CDataLeague", "CGameSession", `"roster_player_id"`, `"player_appearances"`, `"hit_zones"`<sup>[C]</sup> |
| `0x7000900000` | Online party and challenge system | [I] | "CPartyManager", "CHALLENGESYSTEM", "matchmaking", "Party"<sup>[C]</sup> |
| `0x7000940000` | Online roster cache | [I] | "CRosterCache: Requesting roster player id %d"<sup>[C]</sup> |
| `0x7000980000` | Online network session, online player, auth, download, live roster engine | [I] | "CNetSessionManager", "CNetPlayer", "CNETDOWNLOAD", "CLiveRosterEngine"<sup>[C]</sup> |
| `0x70009c0000` | Online account login and authorization state machine | [I] | "CPluginAuth", "kStateFetchingAuthCode", "OnlineQueryView"<sup>[C]</sup> |
| `0x7000a00000` | Texture and face-scan download state machine, universal profile | [I] | "kStateInit STARTING TEXTURE HUNT", `".webp"`, "CFaceScanCache"<sup>[C]</sup> |
| `0x7000a40000` | Game-mode settings, training, play modes, online messages | [I] | `"play_mode"`, `"training_mode"`, `"arena_submode"`, "USERSETTINGS"<sup>[C]</sup> |
| `0x7000a80000` | Content downloader, patch files, Raids challenges, account registration | [I] | "CContentDownloader", "CNetPlayerAuthRegister", "MLB26PATCH", "CZIPFILE"<sup>[C]</sup> |
| `0x7000ac0000` | Player search and list screens, draft, Diamond Dynasty card assignment | [I] | `"league_id"`, `"DD_ASSIGN_SELECTED_PLAYER"`, `"LD_PLAYER_DATA"`, `"total_pages"`<sup>[C]</sup> |
| `0x7000b00000` | Diamond Dynasty lineups, leaderboards, arena cards, quests | [I] | `"DD_LINEUP_DATA"`, `"leaderboard.page"`, `"ARENA_STATSD"`, "QUESTS"<sup>[C]</sup> |
| `0x7000b40000` | Diamond Dynasty mini-season, challenges, rewards, schedule | [I] | `"mini_season"`, `"DATA_C_CURRENT"`, `"REWARD_CARD"`, "schedule"<sup>[C]</sup> |
| `0x7000b80000` | Vault: player creation upload and face-scan upload (online) | [I] | `"CVaultView::PlayerCreationList"`, "VAULTD", `"face_scan"`, "DoUpload"<sup>[C]</sup> |
| `0x7000bc0000` | Road to the Show: attributes, tokens, perks, college and mission hub | [I] | `"tokens_remaining"`, `"PERKS_LIST_ACTIVE_INDEX"`, `"NUM_INTERESTED_COLLEGES"`, `"Rtts_CollegeCommit"`<sup>[C]</sup> |

Notes on the table:

| Window | Note |
|---|---|
| `0x7000640000` | Mixes several generic helpers. The regex reading is a [H] guess from words like "captures" and "pattern" and was not checked in the code. |
| `0x7000a40000` | Has a "Setting" theme, but its strings are mostly UI and mode names, so the reading stays<sup>[I]</sup>. |

## Key functions

| Address | Role | Tag | Evidence | What it does |
|---|---|---|---|---|
| `0x70007703f0` | Shared helper with 38 callers | [I] | string `"FILEFNAMJSON_XMLLODSLRIG..."`<sup>[C]</sup>; 38 callers<sup>[C]</sup> | Its string is a table of file-type names (JSON, XML, LOD and others) |
| `0x7000a3a844` | Logs the empty-tutorial-screen warning | [C] for the string, [I] for its role | string "UNIVERSAL PROFILE: Trying to add empty tutorial screen"<sup>[C]</sup>, 2 callers<sup>[C]</sup> | Logs the warning when the universal profile gets an empty tutorial screen name |
| `0x7000a3357c` | Adds a finished tutorial to the universal profile list | [I] | calls `0x7000a3a844`<sup>[C]</sup>; the add itself is not confirmed by a string | It calls the logging helper above (`0x7000a3a844`) |
| `0x70009a34ac` | Live roster load from disk | [C] for the strings, [I] for the role | "CLiveRosterEngine::LoadRosterFileFromDisk immediate - LoadDiskContent failed", `"DEFAULT_ROSTERS"`<sup>[C]</sup>; 23 callers<sup>[C]</sup> | Loads the live roster file from disk; when that load fails it falls back to the default roster |
| `0x70009a2f74` | Live roster update flow | [I] | "Fetching Latest Live Roster", "Live roster download failed or is invalid"<sup>[C]</sup> | Fetch, then apply, then print the success or failure message |
| `0x70009510c0` | CRosterCache roster request | [C] for the strings, [I] for the role | "CRosterCache: Requesting roster player id %d"<sup>[C]</sup> | Requests a roster player and attaches a completion callback |
| `0x7000939338` | CPartyManager state update | [C] for the string, [I] for the role | "CPartyManager::UpdateState : timed out waiting for party server connection"<sup>[C]</sup> | Updates the party state; it times out while it waits for the party server |
| `0x70009baed0` | CNetSessionManager error path | [C] for the strings | "[CNetSessionManager] : Invalid COnline pointer encountered!"<sup>[C]</sup> | Handles an invalid online object pointer, and failed session connect calls |
| `0x70009e6458` | CPluginAuth login and registration | [C] for the strings, [I] for the role | "CPluginAuth::RegisterAccount: session not connected"<sup>[C]</sup> | Login and account registration, with state checks |
| `0x70009e6610` | CPluginAuth::`SetState` | [C] | "CPluginAuth::SetState %s => %s"<sup>[C]</sup> | Logs each state change |
| `0x7000a1fb10` | Texture-download state machine | [I] | "kStateInit MD5 PASSED. State changed to kStateDisc", "Loading (online) Webp texture"<sup>[C]</sup>; 46 callees<sup>[C]</sup> | Check disk, then check MD5, then fetch from the server, then load the .webp |
| `0x7000a62db4` | Online response parser | [I] | "ResultObject FAILED TO PARSE"<sup>[C]</sup>; 32 callers<sup>[C]</sup> | Parses an online response; prints an error if the parse fails |
| `0x7000a5da00` | Mixed function, role unclear | [H] | "There are [%u] tokens", "central", "east", "west", `"snd_stream_scream.cpp"`<sup>[C]</sup> | Prints a token count, but also has region names and a sound-stream file path; role unclear |
| `0x7000a9e5ac` / `0x7000a9e5c0` | Tiny entries naming Raids challenge modules | [C] for the names | "CChallengeModuleRaidsJoinGameSession"<sup>[C]</sup> | Name the Raids join-game and match-done challenge modules |
| `0x70008df840` | Player appearance loader | [I] | `"player_appearances"`, "ACCESSORIES"<sup>[C]</sup>; 10 callers<sup>[C]</sup> | Loads the appearance and accessories sections |
| `0x700095c2a8` | Player appearance field serializer | [I] | `"m_nCapStyle"`, `"m_nPantsType"`, `"m_nJerseyType"`, `"m_nBatKnob"`<sup>[C]</sup> | A very large function (2,542 lines) with 77 indirect branches |
| `0x700098c530` | Large stats-field function | [I] | `"AT_BATS_RHP"`, `"AT_BATS_LHP"`<sup>[C]</sup> | 11,826 lines; carries batting and pitching stat keys |
| `0x7000b5eee0` | Mini-season awards | [I] | "AWARDS", `"avg_leader"`, `"era_leader"`, `"AVG_CARD%d"`<sup>[C]</sup> | Builds leader cards for average, ERA, OPS and home runs |
| `0x70007a1a70` | Uniform catalogue loader | [I] | `"FRONTEND/Uniforms/MlbUnis.json"`<sup>[C]</sup>; 6 callers<sup>[C]</sup> | Loads the uniform catalogue (`MlbUnis`.json) and reads its entries |
| `0x70006eaea0` | Schedule file loader | [I] | `"Frontend\\Schedule\\162.bin"` and three others<sup>[C]</sup> | Loads the schedule files for each league level (162-game, spring, triple-A, double-A) |
| `0x700069ba30` | Create-player animation definitions loader | [I] | `"FRONTEND\\CreatePlayer\\CreatePlayerAnimDefns.xml"`<sup>[C]</sup> | A 1,218-line function that loads the create-player animation definitions |
| `0x7000b9fa70` | Vault player-creation list request | [I] | `"+CVaultView::PlayerCreationList"`, `"VAULT_SEARCH_OPTIONS"`<sup>[C]</sup> | Sets up the player-creation list request, with search filters |
| `0x7000ba02e4` | Vault face-scan reply reader | [I] | "CVaultView. Got uuid: [%s]", `"logo_bmp_url"`<sup>[C]</sup> | Reads the face-scan reply (uuid, `data.bin`, logo, face URL) |
| `0x70009dcb40` | Name builder | [I] | `"%s_%s%d"`<sup>[C]</sup>; neighbour string "OnlineQueryView::OnEvent[%d] Event %d Controller"<sup>[C]</sup> | Builds a name from a base and a counter, used by the online query view |
| `0x700091f1c0` | game_option view | [I] | `"game_option.view"`<sup>[C]</sup>; vtable `0x7002196d40` slot 2 of 12<sup>[C]</sup> | A slot of a vtable with 12 slots |
| `0x7000bdc7e0` | Player-card lookup | [I] | `"PLAYER_PROFILE"`, `"PLAYER_TEAM"`<sup>[C]</sup>; vtable `0x700215c000` slot 421<sup>[C]</sup> | Looks up the `PLAYER` and `PLAYER_PROFILE` cards; one slot in a 1,025-entry vtable |
| `0x7000bd1a4c` | Road to the Show hub menu entry | [H] for the exact menu; [I] for the area | neighbour `"PERKS_LIST_ACTIVE_INDEX"` at `0x7000bd38a0`<sup>[C]</sup>; "PerksProgression" at `0x7000bd6a74`<sup>[C]</sup> | Nearby strings point to perks and attributes; the role is not confirmed |
| `0x7000bc0130` | Path join | [C] | `"%s\\%s"`<sup>[C]</sup> | Joins a folder and a file name |

Not confirmed:

| Address | Status | Nearest entries | Note |
|---|---|---|---|
| `0x70008dc5b0`, `0x7000a32ce0` | Not function entry points in the index | `0x70008dc1c0` to `0x70008dc30c` (save and league name lists), `0x7000a32b84` (universal-profile time keys) | Reported to return the universal profile object and check the tutorial list, not confirmed; their real starts need checking at 1.0.20 |

## Vtables

About 1,451 vtables have at least half their methods in this region. Only the most-populated ones were read by string. Vtable addresses are in the data section (`0x70021`...), and their methods are in this region.

| Vtable | Methods | Tag | Role |
|---|---|---|---|
| `0x7002188740` | 132 of 208 | [I] | Presentation scene player: "Why are there no pres. items", "PresEngineBase", `".spf"` scene files<sup>[C]</sup> |
| `0x7002239190` | 112 of 208 | [I] | Same presentation family: "PresEngineBase", `"ROPFILE..."`<sup>[C]</sup> |
| `0x70021d58f0` | 108 of 213 | [I] | Same presentation family: `"SPresData.spf"`, "PresAudio"<sup>[C]</sup> |
| `0x70021b7a38` | 57 of 57 | [H] | Game-mode or online state screen: `"GameModesMain_ForBeta"`, "UniversalProfileState", "Online Icons"<sup>[C]</sup> |
| `0x7002188fd8` | 47 of 85 | [I] | Canned cutscene scenes: `"FemaleReporter/BodyMeta"`, "StandardMale", "StartActor failed"<sup>[C]</sup> |
| `0x70021884f8` | 44 of 53 | [I] | Camera playlists and dialog scenes: "Camera Playlist %d", "DialogSceneFE", `"dialog_id"`<sup>[C]</sup> |
| `0x70021a4770` | 34 of 39 | [I] | Online query view: `"OnlineQueryView::SetHostReadyState"`, "Keyboard", "chat"<sup>[C]</sup> |
| `0x70021a35d0` and `0x70021bcf90` | 30 and 29 | [I] | Asset loading: "LoadCommonAssets", "Load Player Assets Thread", `"FRONTEND_%i"`<sup>[C]</sup> |
| `0x7002199730` to `0x700219aef0` (about 25 vtables, 36 methods each) | 36 each | [I] | One accessor per data field of a player-data record, each slot naming a field: `"m_nAtBats"`, `"m_nHits"`, `"m_contract"`, `"m_pAccessories"`<sup>[C]</sup> |

The 25-vtable series with 36 methods each looks like a family of field-accessor tables for the game's player-data records, one vtable per record kind (batting, pitching, awards, contract, appearance, animation). That is an [I] pattern, not a confirmed reflection system.

## Open questions

| Area | Note |
|---|---|
| Online and Diamond Dynasty classes | Out of scope for the offline port (`CONTRIBUTING`: online play and Diamond Dynasty are out of scope). This note only names them: CPartyManager, `CHALLENGESYSTEM`, CNetSessionManager, CNetPlayer, CPluginAuth, `OnlineQueryView`, CRosterCache, CContentDownloader, CNetPlayerAuthRegister, CVaultView, CLiveRosterEngine, the Raids challenge modules, and the mini-season and leaderboard code. |
| `0x7000600000` "Flux" archive | The name is confirmed by strings, but its reading as a general serialization layer is [I]. |
| Road to the Show upgrade menu | `0x7000bd1a4c` to `0x7000bd35e0` was only checked by its neighbour strings. Its commands were not read one by one. |
| Vtables at `0x70008bfd60` to `0x70008c23a8` and at `0x7000914dfc` to `0x7000933ac8` | `0x70021893b8` and others, 18 to 25 methods each; and `0x7002196a90` and `0x7002196b40`. Not read by string. |
| 1,025-entry vtable at `0x700215c000` | Spans far beyond this region. Its owner class is unknown<sup>[H]</sup>. |
| Generated C | Not read for any function here. All readings rest on strings, callers, callees and vtable slots. |
| 1.0.15 addresses | Not compared. This note covers 1.0.20 only. |
| Function runs and game code | No function was run, and no game code was changed. |

Every function in this range that carries a symbol, an import or a string is listed on [Functions B](Functions-B); the ones with no string or symbol are counted there by shape and on [Function census](Function-census).
