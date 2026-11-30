_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region B, part 4 of 7: 3,500 functions read from their own code (940 confirmed by a string or a named callee, 2,550 inferred from the operations, 10 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000940000</code> to <code>0x700097ffff</code> · 154 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70009628fc` | appearance-value array writer: copies the "`m_appearanceValues`" table at `x0+0x536`, 2558 lines | C |
| `0x7000964acc` | facial-hair and colour writer: memsets the colour block and writes "`m_nFacialHairStyle`" from `x0`... | C |
| `0x7000966474` | float member writer: converts the float at `x3` through `f_7000a84408` and stores the result as a byt... | I |
| `0x70009664c8` | narrowing writer: truncates `LD32[x19]` into the 1-byte call slot then invokes the callable at [`x2`+... | I |
| `0x7000966540` | frees a stats object (tail to free), 4-byte body; vtable `0x7002199bf0` slot 1 | C |
| `0x7000966544` | pitcher-attribute pointer writer: flushes "`m_pPitcherAttr`" (`x0+0xc95`) and returns 1 when the va... | C |
| `0x7000966580` | batted-ball writer: fly/ground-ball, left-field and right-field percentages at `x0+0x1e3`, chaining... | C |
| `0x7000966a90` | batting ratings writer: WAR rank, rank, contact and power vs left/right at `x0+0x34d`, 1504 lines | C |
| `0x7000967fa4` | hit-zone writer: the six `m_nHitZoneRight0`..5 values at `x0+0xaa7`, 1244 lines | C |
| `0x7000969114` | pitch-type table writer: memsets and serializes "`m_nPitchTypes`" at `x0+0xc94` | C |
| `0x7000969294` | pitcher-rating block writer: memsets then serializes "`m_nPitcherAttributes`" at `x0+0x46e` | C |
| `0x7000969780` | zero writer for a byte out-param: stores 0 then invokes the callable at `[x2+0x20]` through vtable+... | I |
| `0x70009697c4` | multiplies the two int fields at `x19` and `x20` and passes the product to the callable at `[x2+0x20]` | I |
| `0x7000969858` | frees a celebration/stance object (tail to free); vtable `0x7002199d20` slot 1 | C |
| `0x700096985c` | home-run swing writer: "`m_nHomeRunLeft`" and "`m_nHomeRunRight`" at `x0+0xf1c`, chaining to f_7000... | C |
| `0x7000969b74` | style writer: batting style, home-run celebration, pitching style, base-hit celebration, closer e... | C |
| `0x700096a314` | 16-bit writer: stores `LD32[x19]` as 16 bits into the call slot then dispatches the callable at [`x2`... | I |
| `0x700096a38c` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700096a3f8` | dispatches virtual slot `+0x18` on ref at `x1+0x20` | I |
| `0x700096a464` | frees a music-index object (tail to free), 4-byte body; vtable `0x7002199e50` slot 1 | C |
| `0x700096a468` | walk-up music start-index writer: the three start indices at `x0+0x9dc`, chaining to `f_700096a550` | C |
| `0x700096a550` | music-index writer: homerun, mound and batter walk-up music indices at `x0+0x160` | C |
| `0x700096a63c` | frees a contract object (tail to free), 4-byte body; vtable `0x7002199f80` slot 1 | C |
| `0x700096a640` | contract-type writer: serializes "`m_nType`" from `x0+0xd25` and chains into `f_700096a828` | C |
| `0x700096a828` | contract-terms writer: length, current year, options, win-now, extension and region at `x0+0xc32`,... | C |
| `0x700096ac30` | salary writer: "`m_nTotalSalary`" and "`m_nCurrSalary`" from `x0+0x738`, chaining to `f_700096afc4` | C |
| `0x700096afc4` | zero writer for a 16-bit out-param: stores 0 then invokes the callable at `[x2+0x20]` through vtabl... | I |
| `0x700096b008` | frees a player-flag object (tail to free), 4-byte body; vtable `0x700219a0b0` slot 1 | C |
| `0x700096b00c` | player-flag writer: `m_bRealPlayerFakeHead`, `m_bCreatedPlayer`, `m_bOldTimer`, `m_bFlashback`,... | C |
| `0x700096bbe8` | widening writer: expands the byte at `x19` into the 32-bit call slot then dispatches the callable a... | I |
| `0x700096bc64` | frees a quirk object (tail to free), 4-byte body; vtable `0x700219a1e0` slot 1 | C |
| `0x700096bc68` | batter-quirk writer: `HomeBody`, `RoadWarrior`, `FirstPitchHitter`, `DeadRed`, `BreakingBallHitter`, Unfaze... | C |
| `0x700096cfb8` | byte member writer: copies `LD8[x19]` into the byte call slot then invokes the callable at `[x2+0x20]` | I |
| `0x700096d02c` | frees a stance-offset object (tail to free), 4-byte body; vtable `0x700219a310` slot 1 | C |
| `0x700096d030` | batting-stance offset writer: hand offsets and rotations, hand waggle, back-elbow offset at `x0+0xd4c` | C |
| `0x700096d34c` | guarded 16-bit store at `+0x1c` from source `+0x20` | I |
| `0x700096d3d0` | returns `std::string` data pointer and size, SSO flag at `+0x0` | I |
| `0x700096d428` | two-level vtable dispatch: reads [vtable of `[x0+0x8]` `+0x4c`] and [`+0x28`], decrements the index, ca... | I |
| `0x700096d50c` | copies string fields with strncpy and memmove | I |
| `0x700096d67c` | frees a batting-stats object (tail to free), 4-byte body; vtable `0x700219a440` slot 1 | C |
| `0x700096d680` | pitching-stats pointer writer: flushes "`m_pPitchingStats`" at `x0+0x2b2` and returns the equality bit | C |
| `0x700096d720` | split-stats writer: games, at-bats vs RSP and by month/opponent hand at `x0+0x5d5`, 2224 lines | C |
| `0x700096f684` | batting-splits writer: at-bats by hand, home/away, hits and runs batted in at `x0+0x847`, 989 lines | C |
| `0x7000970448` | frees a pitching-game object (tail to free), 4-byte body; vtable `0x700219a570` slot 1 | C |
| `0x700097044c` | pitching-games writer: games home/away/this month/series and games started at `x0+0x4c2`, 2980 lines | C |
| `0x7000972e74` | second batting-splits writer: at-bats by handedness and RSP plus the hits columns at `x0+0x847`, 11... | C |
| `0x7000973e84` | float writer: converts the float at `x19` to an integer and stores it as 16 bits in the call slot | I |
| `0x7000973f04` | second copy of the float-to-16-bit writer, shared by the RBI and earned-run stat writers | I |
| `0x7000973f84` | frees a free-agency object (tail to free), 4-byte body; vtable `0x700219a6a0` slot 1 | C |
| `0x7000973f88` | offers writer: serializes the "`m_offers`" list at `x0+0x863` through `f_7001836524` (the m_fInterest... | C |
| `0x7000974020` | free-agency writer: "`m_nPrevOrg`" and "`m_nRetirementReason`" at `x0+0x30b`, chaining to `f_7000974338` | C |
| `0x7000974338` | free-agent flag writer: `m_bFreeAgent`, draft compensation, 40-man block, Super2, qualifying offe... | C |
| `0x7000974574` | arbitration-date writer: serializes "`m_nArbitrationDate`" at `x0+0xb95` and chains to `f_7000974724` | C |
| `0x7000974724` | previous-salary writer: serializes "`m_nPrevSalary`" at `x0+0xba8` and chains to `f_70009748d4` | C |
| `0x70009748d4` | arbitration-offer writer: serializes "`m_nArbitrationOffer`" at `x0+0x220` and chains to `f_7000974a84` | C |
| `0x7000974a84` | progression table writer: memsets and serializes "`m_nAttributeProgression`" at `x0+0x686` | C |
| `0x7000974afc` | frees a contract/interest object (tail to free), 4-byte body; vtable `0x700219a7d0` slot 1 | C |
| `0x7000974b00` | contract block writer: serializes "`m_contract`" at `x0+0x272` through `f_700183c5a4` | C |
| `0x7000974b98` | organization writer: serializes "`m_nOrg`" at `x0+0x873` and chains to `f_7000974d48` | C |
| `0x7000974d48` | age writer: serializes "`m_nAge`" at `x0+0x49` and chains to `f_7000974ef8` | C |
| `0x7000974ef8` | interest writer: serializes the "`m_fInterest`" float at `x0+0xd75` and ends the chain in `f_70009750a8` | C |
| `0x70009750a8` | frees a career-stats object (tail to free), 4-byte body; vtable `0x700219a900` slot 1 | C |
| `0x70009750ac` | awards writer: serializes the "`m_awards`" block at `x0+0xdf6` through `f_70017cc280` | C |
| `0x7000975144` | career counting-stats writer: errors, caught stealing, doubles, games played, GIDP over a callabl... | C |
| `0x7000975864` | second counting-stats writer: at-bats, batting strikeouts, hits, assists, innings played, putouts... | C |
| `0x7000975c9c` | frees an awards object (tail to free), 4-byte body; vtable `0x700219aa30` slot 1 | C |
| `0x7000975ca0` | award writer: MVP, Cy Young, Rookie of the Year, Hank Aaron, All-Star, Gold Glove at `x0+0x316`; 3... | C |
| `0x7000976cc0` | walks the award container at `[x0+0x8]` and dispatches each element through the callable at `[x2+0x20]` | I |
| `0x7000976dcc` | frees a career stat-line object (tail to free), 4-byte body; vtable `0x700219ab60` slot 1 | C |
| `0x7000976dd0` | career hitting line writer: at-bats, games, hits, doubles, errors, triples and more, 1685 lines | C |
| `0x7000978670` | innings writer: converts and serializes "`m_nInningsPitched`" and "`m_nInningsPlayed`", chaining... | C |
| `0x7000978944` | frees a single-game stat block (tail to free), 4-byte body; vtable `0x700219ac90` slot 1 | C |
| `0x7000978948` | single-game block writer: serializes "`m_singleGameData`" at `x0+0xd81` through `f_7001855220` | C |
| `0x70009789e0` | frees a pitching-line object (tail to free), 4-byte body; vtable `0x700219adc0` slot 1 | C |
| `0x70009789e4` | pitching line writer: innings pitched, hits allowed, earned/allowed runs, home runs allowed, stri... | C |
| `0x7000978f8c` | frees a game-log entry (tail to free), 4-byte body; vtable `0x700219aef0` slot 1 | C |
| `0x7000978f90` | game-log line writer: database index, home runs, at-bats, hits, triples, RBIs at `x0+0x7f3`, 191 lines | C |
| `0x700097922c` | initialises object: vtable, zeroes dword at `+0x10` | I |
| `0x7000979244` | empty function, 5 lines: prologue and return only; one caller at `0x7000979248`, no vtable slot | I |
| `0x7000979248` | calls `f_7000979244` then operator delete | I |
| `0x7000979274` | empty function, 5 lines: prologue and return only; four callers, the game's main among them | I |
| `0x7000979278` | builds the "`league.enter_game`" request: `league_id`, `home_mlb_team_id`, `home_player_id`, away... | C |
| `0x70009794c0` | parses a `response`'s `items` (`is_home`, `roster_player_id`) and applies the "... | C |
| `0x7000979c00` | shared service entry with 19 callers: prints "`STARTING` `SERVICE` [%s]" and copies the request b... | C |
| `0x7000979e78` | builds the "`raids.start_node`" request with `team_id` and `node_index` parameters | C |
| `0x700097a078` | sends the "`coachs_run.enter_stadium_game`" request through the shared service entry `f_7000979c00` | C |
| `0x700097a19c` | posts the in-game challenge stats (`points`, `hits`, `pitches`, `longest_hit`, `high_momentum`) v... | C |
| `0x700097a480` | requests a leaderboard `page` ("`challenge.view_leaderboard`") with `offset`, `page`, `per_page`... | C |
| `0x700097a680` | parses a `leaderboard` `response` into per-`player` entries: `username`, `points` and `hits`, 281... | C |
| `0x700097aaa0` | posts a finished game ("`league.post_game`") with `is_sim`, `discard_stats` and both player ids,... | C |
| `0x700097b538` | sends the "`textures.texture`" request through the shared service entry `f_7000979c00` | C |
| `0x700097b664` | reads the "`textures`" response object and hands each "`texture`" entry's content_url to the down... | C |
| `0x700097b6f0` | fills the "`telemetry.get_params`" request: `ClientInternalType`, `sieEvents`/`brazeEvents`,... | C |
| `0x700097b914` | parses the "`response`" object's "`param`" field and passes the event list to `f_7001548320` | C |
| `0x700097b98c` | sends the "`telemetry.get_survey`" request with `survey_id` through the shared service entry | C |
| `0x700097bbd8` | parses a survey `response` into `foundSurvey`/`title`/`question`/`option1` and formats the text w... | C |
| `0x700097bf34` | sends the "`player.get_player_settings`" request through the shared service entry `f_7000979c00` | C |
| `0x700097c040` | handler for "`CGameServicesMLB::OnGetPlayerSettings`": logs the tag and parses `response`.... | C |
| `0x700097c124` | sends "`player.set_player_settings`" carrying the "`data`" payload through the shared service entry | C |
| `0x700097c27c` | log-only handler: tail-calls `f_7001539c80` with category 0xd and the "... | C |
| `0x700097c28c` | sends the "`program.all_progress`" request through the shared service entry `f_7000979c00` | C |
| `0x700097c3c4` | logs "`debug service response %s`" and applies the returned debug parameters through `f_70008e3070` | C |
| `0x700097c460` | sends "`msstore.update_user_purchase_service_id`" carrying the `user_purchase_id` parameter | C |
| `0x700097c5ac` | sends the "`show_shop_product.redeem_all`" request through the shared service entry `f_7000979c00` | C |
| `0x700097c6e0` | empty function, 5 lines: prologue and return only; no callers and no vtable slot | I |
| `0x700097c6e4` | sends the "`arena_mini_season.start_game`" request with `run_id` through the shared service entry | C |
| `0x700097c808` | sends "`arena_mini_season.score_cpu_game`" with `winner`, `sim_game`, `stat_names` and the away/h... | C |
| `0x700097cbc4` | builds an `async.view_item_cards` request from the `item_ids` list and the `is_home` flag, then h... | C |
| `0x700097cd30` | returns true when dword at `+0x50` is non-zero | I |
| `0x700097cd60` | stores byte `+0x5d9` and string `+0x5e0`, calls `f_700097ce40` | I |
| `0x700097ce40` | builds strings and vector from `+0x10` data | I |
| `0x700097d21c` | vtable slot 1: calls `f_7001541118` then compares fields | I |
| `0x700097d240` | virtual thunk: adds the half-offset stored at `+0x18` to the pointer at `+0x8`, then tail-dispatches... | I |
| `0x700097d25c` | factory for a `0x20`-byte node: allocates through `f_7001541064` and fills its pointer fields at `+0x0`... | I |
| `0x700097d2a0` | equality test for two nodes: compares the `+0x8` fields and the 16-byte block at `+0x10`, returns 1 o... | I |
| `0x700097d2e0` | looks up service by name using memcmp on map at `+0x8` | I |
| `0x700097d4d0` | CLiveRoster::Load: reads the rosters/stats/players binaries and cancels the auto load when the se... | C |
| `0x700097d720` | stores pointer at `+0x8`, sets vtable, walks map | I |
| `0x700097d738` | vtable slot 2 property lookup: map query on the `+0x8` table, then compares the uint16 at `+0x18` with 1 | I |
| `0x700097d788` | vtable slot 3 property lookup, same 29-line body as slot 2: `f_700153fcb0` on the `+0x8` table, uint1... | I |
| `0x700097d7d8` | vtable slot 4 property lookup: identical to slots 2 and 3 except for its vtable slot; map query t... | I |
| `0x700097d828` | vtable slot 5 property lookup: `f_700153fcb0` map query then the uint16 at `+0x18` tested against 1 | I |
| `0x700097d878` | vtable slot 6 property lookup: same map-query and uint16-compare body as the other low slots of t... | I |
| `0x700097d8c8` | vtable slot 7 property lookup: map query on `+0x8` then the uint16 at `+0x18` against 1, matching slo... | I |
| `0x700097d918` | vtable slot 8 property lookup: map-query plus uint16-at-`+0x18` compare, the eighth copy of this ac... | I |
| `0x700097d968` | vtable slot 9 property lookup: same `f_700153fcb0` query and uint16 compare as its sibling slots | I |
| `0x700097d9b8` | vtable slot 10 property lookup: map query then the uint16 at `+0x18` compared with 2, not the 1 of... | I |
| `0x700097da08` | vtable slot 11 property lookup: map query then the uint16 at `+0x18` compared with 5; the longest o... | I |
| `0x700097da68` | string map lookup: strlen then compares key at `+0x8` | I |
| `0x700097dad0` | vtable slot 13 getter: map lookup on `+0x8`, then materialises the stored values into a `std::vector`... | C |
| `0x700097dcc0` | vtable slot 14 getter: same lookup as slot 13 but a different element converter, `f_70008f9b70`, bu... | C |
| `0x700097deb0` | vtable slot 15 getter: lookup on `+0x8` then `f_70008e5760` builds the returned vector; shorter 384-b... | C |
| `0x700097e030` | vtable slot 16 getter: same lookup chain as slots 13-15 with the `f_70008e6624` vector builder as i... | C |
| `0x700097e1b0` | map lookup comparing node key at `+0x10` via strcmp | I |
| `0x700097e200` | bool accessor: reads the `+0x8` field through `f_700153e25c`, stores it as the caller's 8-bit out val... | I |
| `0x700097e238` | byte accessor identical to slot 2 (same `f_700153e25c` call and ST8 store); only the vtable slot di... | I |
| `0x700097e270` | 16-bit variant of the property accessor: `f_700153e25c` result stored with ST16 into the caller's o... | I |
| `0x700097e2a8` | 16-bit property accessor that uses `f_700153e2e0` rather than slot 4's converter, stores the low ha... | I |
| `0x700097e2e0` | 32-bit property accessor: `f_700153e364` result stored as the caller's 32-bit out value, returns 1 | I |
| `0x700097e318` | 32-bit property accessor via `f_700153e3e8`; same 19-line shape as slot 6 with only the converter s... | I |
| `0x700097e350` | 64-bit property accessor: `f_700153e46c` result stored with `ST64[x19+0x0]` into the caller's out slot | I |
| `0x700097e388` | slot 9 accessor: calls `f_700153e3e8` and widens the result into the caller's 64-bit out slot, retu... | I |
| `0x700097e3c4` | float property accessor: calls `f_700153e4f4` and stores the returned single-precision value as 32... | I |
| `0x700097e3fc` | double property accessor: calls `f_700153e57c` and returns whether the result is non-zero as a sing... | I |
| `0x700097e43c` | slot 12 query: passes the caller's key at `+0xc29` to `f_700153e60c`, then replaces the string pointe... | I |
| `0x700097e4c0` | slot 13 fill: copies `x2`'s key into `+0x8`, looks it up through `f_700153dc50`, then converts via f_70... | I |
| `0x700097e5b0` | slot 14 fill: same four-call lookup as slot 13 but the value converter in the middle is `f_7000926d90` | I |
| `0x700097e6a0` | slot 15 fill: key lookup then `f_70008e5630` conversion; 256-byte body, two more ops than slots 13... | I |
| `0x700097e7a0` | slot 16 fill: the only variant whose body calls `f_700097e8f0` in addition to the shared lookup and... | I |
| `0x700097e89c` | vtable slot 1 destructor shape: forwards the object to `f_7001541118` and returns without touching... | I |
| `0x700097e8c0` | the other interface's slot 1 destructor shape: calls `f_7001541118` and returns, carrying 3 unreach... | I |
| `0x700097e8f0` | resizes vector at `+0x8` by (end-begin)>>2, calls `f_700097ea20` | I |
| `0x700097ea20` | registers player fields: jersey number, flags, contract length | C |
| `0x700097ea90` | parses the player identity block (first/last name, name ids, throw hand, jersey number) from the... | C |

</details>
<details>
<summary><code>0x7000980000</code> to <code>0x70009bffff</code> · 1,246 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000981b30` | parses the `player_flags` block (`i_am_legend` and friends) into the `+0x20` sub-object of the play... | C |
| `0x7000981dd0` | parses the animation style block (batting style, HR celebration, pitching style) into `+0x38`, then... | C |
| `0x70009823a0` | parses the contract block (length, used, option) into the `+0x50` section of the player transform,... | C |
| `0x7000982850` | allocates `0x48`-byte descriptor, registers field reader `f_70009829c0` | I |
| `0x70009829c0` | parses the batting-stance body offsets (hand, elbow, back foot) into the `+0x98` struct; 911 lines | C |
| `0x70009836c0` | parses the appearance values (head shape, hair style, face hair, skin) into `+0xb0`, then tails int... | C |
| `0x70009856a0` | parses the equipment block (arm bands, wrist guard, bat grip pattern); 4628 lines, the second lar... | C |
| `0x7000989930` | parses batting tendencies and attributes (`BAT_PRC_`*, `PLR_ATTRIBUTES`, `HIT_ZONES`) into `+0xe0`,... | C |
| `0x700098c530` | parses the pitcher/batter split stat table (`AT_BATS_RHP`/LHP/RSP/H/A/TMON); 11826 lines, the lar... | C |
| `0x7000996f70` | parses career counting stats (games, home runs, walks, stolen bases) into `+0x128`, then tails into... | C |
| `0x7000999bf0` | copies vector range at `+0x8`, tail `f_700099a030` | I |
| `0x700099a01c` | tail-call wrapper: forwards `x0+0x8` as the section pointer and `x3` as the flag to the generic trans... | I |
| `0x700099a030` | generic transform-section reader with 12 callers: reads the section at `x3` and logs a failure when... | C |
| `0x700099a178` | section wrapper for the general transform block at `+0x20`: tail-calls the shared reader `f_700099a030` | C |
| `0x700099a184` | section wrapper for the general transform block at `+0x38`: tail-calls `f_700099a030` with `x3` = `x0+0x38` | C |
| `0x700099a190` | section wrapper for the general transform block at `+0x50`; forwards `x0+0x50` to the shared reader | C |
| `0x700099a19c` | section wrapper for the general transform block at `+0x68`; tail-call into the shared section reader | C |
| `0x700099a1a8` | section wrapper for the general transform block at `+0x80`; tail-calls `f_700099a030` | C |
| `0x700099a1b4` | section wrapper for the general transform block at `+0x98`; forwards to the shared reader with `x4` = `x3` | C |
| `0x700099a1c0` | section wrapper for the accessories block at `+0xb0`: tail-calls `f_700099a030` | C |
| `0x700099a1cc` | section wrapper for the `+0xc8` block shared by appearances and accessories; two callers reach it | C |
| `0x700099a1d8` | section wrapper for the player_attributes block at `+0xe0`: tail-calls the shared reader | C |
| `0x700099a1e4` | section wrapper for last year's stats at `+0x110`: tail-calls `f_700099a030` | C |
| `0x700099a1f0` | section wrapper for the career stats block at `+0x128`: tail-calls `f_700099a030` | C |
| `0x700099a1fc` | 16-bit setter at `+0x9c` over base `+0x50`, returns previous | I |
| `0x700099a204` | field getter: returns the unsigned 16-bit value at `+0x9c` of the player record | I |
| `0x700099a20c` | field setter: writes `x1` into the 16-bit slot at `+0x9c` | I |
| `0x700099a214` | 16-bit setter at `+0x9e` over base `+0x60`, returns 7 bits | I |
| `0x700099a21c` | field getter: returns the unsigned 16-bit value at `+0x9e` | I |
| `0x700099a224` | field setter: stores `x1` into the 16-bit slot at `+0x9e` | I |
| `0x700099a22c` | masked byte getter: returns the low 7 bits of the byte at `+0x76` | I |
| `0x700099a238` | writes 7 bits into qword at `+0x74`, returns 2 bits | I |
| `0x700099a248` | packed-bit getter: extracts bits 30-31 of the 32-bit word at `+0x70` | I |
| `0x700099a254` | writes 2 bits at `+0x70`, returns 2 bits at `+0x74` | I |
| `0x700099a264` | packed-bit getter: extracts bits 23-24 of the 32-bit word at `+0x74` | I |
| `0x700099a270` | writes 2 bits at `+0x74`, returns 9 bits there | I |
| `0x700099a288` | halfword getter: returns the low 9 bits of the 16-bit field at `+0x74` | I |
| `0x700099a294` | writes 9 bits at `+0x74`, returns 7 bits there | I |
| `0x700099a2a4` | packed-bit getter: extracts bits 9-15 of the 32-bit word at `+0x74` as a 7-bit value | I |
| `0x700099a2b0` | writes 7 bits at `+0x74`, returns 7 bits at `+0x84` | I |
| `0x700099a2c0` | masked byte getter: returns the low 7 bits of the byte at `+0x84` | I |
| `0x700099a2cc` | writes 7 bits at `+0x84`, returns 7 bits there | I |
| `0x700099a2dc` | packed-bit getter: extracts bits 7-13 of the 32-bit word at `+0x84` | I |
| `0x700099a2e8` | writes 7 bits at `+0x84`, returns 3 bits at `+0x74` | I |
| `0x700099a2fc` | packed-bit getter: extracts bits 25-27 of the 32-bit word at `+0x74` | I |
| `0x700099a308` | writes 3 bits at `+0x74`, returns 7 bits at `+0x8c` | I |
| `0x700099a320` | packed-bit getter: extracts bits 14-20 of the 32-bit word at `+0x8c` | I |
| `0x700099a32c` | writes 7 bits at `+0x8c`, returns 8 bits at `+0xa2` | I |
| `0x700099a33c` | byte field getter: returns the unsigned byte at `+0xa2` | I |
| `0x700099a344` | stores byte at `+0xa2`, sets bit 21 in dword at `+0x70` | I |
| `0x700099a358` | sign-extending getter: sign-extends the 3-bit field at bits 21-23 of `+0x70` into a full 64-bit value | I |
| `0x700099a364` | writes 3 bits at `+0x70`, sets 16-bit at `+0x9a` | I |
| `0x700099a374` | field getter: returns the unsigned 16-bit value at `+0x9a` | I |
| `0x700099a37c` | field setter: stores `x1` into the 16-bit slot at `+0x9a` | I |
| `0x700099a384` | boolean flag getter: returns bit 7 of the 64-bit field at `+0x7c` | I |
| `0x700099a390` | writes 1 bit at `+0x7c`, returns 9 bits at `+0x70` | I |
| `0x700099a3a4` | sign-extending getter: sign-extends the 9-bit field at bits 0-8 of the 32-bit word at `+0x70` | I |
| `0x700099a3b0` | writes 9 bits at `+0x70`, returns 5 bits at `+0x7c` | I |
| `0x700099a3c0` | packed-bit getter: extracts bits 37-41 of the 64-bit field at `+0x7c` | I |
| `0x700099a3cc` | writes 5 bits at `+0x7c`, returns 4 bits at `+0x88` | I |
| `0x700099a3e0` | nibble getter: returns the low 4 bits of the byte at `+0x88` | I |
| `0x700099a3ec` | writes 4 bits at `+0x84`, returns 4 bits there | I |
| `0x700099a400` | nibble getter: extracts bits 36-39 of the 64-bit field at `+0x84` | I |
| `0x700099a40c` | writes 4 bits at `+0x84`, returns 4 bits there | I |
| `0x700099a420` | nibble getter: reads the unaligned 32-bit word at `+0x89` and returns its low 4 bits | I |
| `0x700099a42c` | writes 4 bits at `+0x84`, returns 4 bits there | I |
| `0x700099a440` | nibble getter: extracts bits 44-47 of the 64-bit field at `+0x84` | I |
| `0x700099a44c` | writes 4 bits at `+0x84`, returns 4 bits there | I |
| `0x700099a460` | nibble getter: reads the unaligned 32-bit word at `+0x8a` and returns its low 4 bits | I |
| `0x700099a46c` | writes 4 bits at `+0x84`, returns 4 bits at `+0x8a` | I |
| `0x700099a480` | nibble getter: extracts bits 52-55 of the 64-bit field at `+0x84` | I |
| `0x700099a48c` | writes 4 bits at `+0x84`, returns 4 bits at `+0x7c` | I |
| `0x700099a4a0` | nibble getter: extracts bits 13-16 of the 32-bit word at `+0x7c` | I |
| `0x700099a4ac` | writes 4 bits at `+0x7c`, sets dword `+0x94`, returns 6 bits | I |
| `0x700099a4c0` | field getter: returns the 32-bit value at `+0x94` | I |
| `0x700099a4c8` | field setter: stores `x1` into the 32-bit slot at `+0x94` | I |
| `0x700099a4d0` | packed-bit getter: extracts bits 26-31 of the 32-bit word at `+0x7c` as a 6-bit value | I |
| `0x700099a4dc` | writes 6 bits at `+0x7c`, returns 6 bits at `+0x74` | I |
| `0x700099a4f0` | packed-bit getter: extracts bits 42-47 of the 64-bit field at `+0x74` | I |
| `0x700099a4fc` | writes 6 bits at `+0x74`, stores byte `+0xa8`, returns 6 bits | I |
| `0x700099a510` | byte field getter: returns the unsigned byte at `+0xa8` | I |
| `0x700099a518` | byte field setter: stores `x1` at `+0xa8` | I |
| `0x700099a520` | masked getter: returns the low 6 bits of the 32-bit word at `+0x78` | I |
| `0x700099a52c` | writes 6 bits at `+0x74`, returns 5 bits at `+0x80` | I |
| `0x700099a540` | masked getter: returns the low 5 bits of the 32-bit word at `+0x80` | I |
| `0x700099a54c` | writes 5 bits at `+0x7c`, returns 1 bit at `+0x2` | I |
| `0x700099a560` | bit getter: returns bit 2 of the byte at `+0x2` as a 0/1 value | I |
| `0x700099a56c` | sets bit 18 of dword at `+0x0` from `x1` bit 0 | I |
| `0x700099a58c` | field getter: returns the 32-bit value at `+0x0` of the record | I |
| `0x700099a594` | field setter: writes `x1` into the 32-bit word at `+0x0` | I |
| `0x700099a59c` | halfword getter: returns the 16-bit value at `+0x2` | I |
| `0x700099a5a4` | halfword setter: stores `x1` into the 16-bit slot at `+0x2` | I |
| `0x700099a5ac` | halfword getter: returns the 16-bit value at `+0x6` | I |
| `0x700099a5b4` | halfword setter: stores `x1` into the 16-bit slot at `+0x6` | I |
| `0x700099a5bc` | halfword getter: returns the 16-bit value at `+0x8` | I |
| `0x700099a5c4` | halfword setter: stores `x1` into the 16-bit slot at `+0x8` | I |
| `0x700099a5cc` | byte getter: returns the unsigned byte at `+0xa` | I |
| `0x700099a5d4` | byte setter: stores `x1` at `+0xa` | I |
| `0x700099a5dc` | byte getter: returns the unsigned byte at `+0xb` | I |
| `0x700099a5e4` | byte setter: stores `x1` at `+0xb` | I |
| `0x700099a5ec` | nibble getter: returns the low 4 bits of the halfword at `+0x8` | I |
| `0x700099a5f8` | writes 4 bits into 16-bit field at `+0x8`, returns 4 bits | I |
| `0x700099a608` | nibble getter: extracts bits 4-7 of the halfword at `+0x8` | I |
| `0x700099a614` | writes 4 bits at `+0x8`, returns 2 bits at `+0x9` | I |
| `0x700099a62c` | 2-bit getter: returns the low 2 bits of the byte at `+0x9` | I |
| `0x700099a638` | writes 2 bits at `+0x8` bits 8-9, continues at `+0x4` | I |
| `0x700099a650` | field getter: returns the 32-bit value at `+0x4` | I |
| `0x700099a658` | field setter: writes `x1` into the 32-bit word at `+0x4` | I |
| `0x700099a660` | byte getter: returns the unsigned byte at `+0x0` | I |
| `0x700099a668` | byte setter: stores `x1` at `+0x0` | I |
| `0x700099a670` | byte getter: returns the unsigned byte at `+0x1` | I |
| `0x700099a678` | byte setter: stores `x1` at `+0x1` | I |
| `0x700099a680` | byte getter: returns the unsigned byte at `+0x2` | I |
| `0x700099a688` | byte setter: stores `x1` at `+0x2` | I |
| `0x700099a690` | byte getter: returns the unsigned byte at `+0x3` | I |
| `0x700099a698` | byte setter: stores `x1` at `+0x3` | I |
| `0x700099a6a0` | byte getter: returns the unsigned byte at `+0x4` | I |
| `0x700099a6a8` | byte setter: stores `x1` at `+0x4` | I |
| `0x700099a6b0` | byte getter: returns the unsigned byte at `+0x5` | I |
| `0x700099a6b8` | byte setter: stores `x1` at `+0x5` | I |
| `0x700099a6c0` | byte getter: returns the unsigned byte at `+0x6` | I |
| `0x700099a6c8` | byte setter: stores `x1` at `+0x6` | I |
| `0x700099a6d0` | byte getter: returns the unsigned byte at `+0x7` | I |
| `0x700099a6d8` | byte setter: stores `x1` at `+0x7` | I |
| `0x700099a6e0` | byte getter: returns the unsigned byte at `+0x8` | I |
| `0x700099a6e8` | byte setter: stores `x1` at `+0x8` | I |
| `0x700099a6f0` | byte getter: returns the unsigned byte at `+0x9` | I |
| `0x700099a6f8` | byte setter: stores `x1` at `+0x9` | I |
| `0x700099a700` | byte getter: returns the unsigned byte at `+0xa` | I |
| `0x700099a708` | byte setter: stores `x1` at `+0xa` | I |
| `0x700099a710` | byte getter: returns the unsigned byte at `+0xb` | I |
| `0x700099a718` | byte setter: stores `x1` at `+0xb` | I |
| `0x700099a720` | byte getter: returns the unsigned byte at `+0xf0` of the player record | I |
| `0x700099a728` | byte setter: stores `x1` at `+0xf0` | I |
| `0x700099a730` | byte getter: returns the unsigned byte at `+0x27` | I |
| `0x700099a738` | byte setter: stores `x1` at `+0x27` | I |
| `0x700099a740` | byte getter: returns the unsigned byte at `+0x28` | I |
| `0x700099a748` | byte setter: stores `x1` at `+0x28` | I |
| `0x700099a750` | byte getter: returns the unsigned byte at `+0x25` | I |
| `0x700099a758` | byte setter: stores `x1` at `+0x25` | I |
| `0x700099a760` | byte getter: returns the unsigned byte at `+0x26` | I |
| `0x700099a768` | byte setter: stores `x1` at `+0x26` | I |
| `0x700099a770` | 2-bit getter: extracts bits 29-30 of the 32-bit word at `+0x0` | I |
| `0x700099a77c` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099a78c` | 2-bit getter: extracts bits 13-14 of the 32-bit word at `+0x0` | I |
| `0x700099a798` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099a7a8` | 2-bit getter: extracts bits 15-16 of the 32-bit word at `+0x0` | I |
| `0x700099a7b4` | writes 2 bits at `+0x0`, returns 5 bits at `+0x8` | I |
| `0x700099a7c4` | 5-bit getter: extracts bits 14-18 of the 32-bit word at `+0x8` | I |
| `0x700099a7d0` | writes 5 bits at `+0x8`, returns 2 bits there | I |
| `0x700099a7e0` | 2-bit getter: extracts bits 26-27 of the 32-bit word at `+0x8` | I |
| `0x700099a7ec` | writes 2 bits at `+0x8`, sets 16-bit `+0xc` and byte `+0x4a` | I |
| `0x700099a7fc` | halfword getter: returns the 16-bit value at `+0xc` | I |
| `0x700099a804` | halfword setter: stores `x1` into the 16-bit slot at `+0xc` | I |
| `0x700099a80c` | byte getter: returns the unsigned byte at `+0x4a` | I |
| `0x700099a814` | byte setter: stores `x1` at `+0x4a` | I |
| `0x700099a81c` | 2-bit getter: extracts bits 50-51 of the 64-bit word at `+0x0` | I |
| `0x700099a828` | writes 2 bits at `+0x0`, returns 1 bit there | I |
| `0x700099a83c` | bit getter: returns bit 7 of the 32-bit word at `+0x0` | I |
| `0x700099a848` | writes 1 bit at `+0x0`, returns 2 bits there | I |
| `0x700099a858` | 2-bit getter: extracts bits 52-53 of the 64-bit word at `+0x0` | I |
| `0x700099a864` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099a878` | 2-bit getter: extracts bits 54-55 of the 64-bit word at `+0x0` | I |
| `0x700099a884` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099a898` | 2-bit getter: extracts bits 38-39 of the 64-bit word at `+0x0` | I |
| `0x700099a8a4` | writes 2 bits at `+0x0`, sets byte `+0x4b`, returns 1 bit | I |
| `0x700099a8b8` | byte getter: returns the unsigned byte at `+0x4b` | I |
| `0x700099a8c0` | byte setter: stores `x1` at `+0x4b` | I |
| `0x700099a8c8` | bit getter: returns bit 31 of the 64-bit word at `+0x0` | I |
| `0x700099a8d4` | writes 1 bit at `+0x0`, returns 1 bit there | I |
| `0x700099a8e4` | bit getter: returns bit 8 of the 64-bit word at `+0x0` | I |
| `0x700099a8f0` | writes 1 bit at `+0x0`, returns 1 bit there | I |
| `0x700099a900` | bit getter: returns bit 56 of the 64-bit word at `+0x0` | I |
| `0x700099a90c` | writes 1 bit at `+0x0`, returns 2 bits there | I |
| `0x700099a920` | 2-bit getter: extracts bits 57-58 of the 64-bit word at `+0x0` | I |
| `0x700099a92c` | writes 2 bits at `+0x0`, returns 1 bit there | I |
| `0x700099a940` | bit getter: returns the low bit of the 32-bit word at `+0x0` | I |
| `0x700099a94c` | writes 1 bit at `+0x0`, sets bytes `+0x4e`, `+0x4c`, `+0x4d` | I |
| `0x700099a95c` | byte getter: returns the unsigned byte at `+0x4e` | I |
| `0x700099a964` | byte setter: stores `x1` at `+0x4e` | I |
| `0x700099a96c` | byte getter: returns the unsigned byte at `+0x4c` | I |
| `0x700099a974` | byte setter: stores `x1` at `+0x4c` | I |
| `0x700099a97c` | byte getter: returns the unsigned byte at `+0x4d` | I |
| `0x700099a984` | byte setter: stores `x1` at `+0x4d` | I |
| `0x700099a98c` | 2-bit getter: extracts bits 19-20 of the 32-bit word at `+0x8` | I |
| `0x700099a998` | writes 2 bits at `+0x8`, sets byte `+0x4f`, returns 3 bits | I |
| `0x700099a9a8` | byte getter: returns the unsigned byte at `+0x4f` | I |
| `0x700099a9b0` | byte setter: stores `x1` at `+0x4f` | I |
| `0x700099a9b8` | 3-bit getter: returns the low 3 bits of the 32-bit word at `+0x8` | I |
| `0x700099a9c4` | writes 3 bits at `+0x8`, returns 3 bits there | I |
| `0x700099a9d4` | 3-bit getter: extracts bits 3-5 of the 32-bit word at `+0x8` | I |
| `0x700099a9e0` | writes 3 bits at `+0x8`, sets byte `+0x50`, returns 3 bits | I |
| `0x700099a9f0` | byte getter: returns the unsigned byte at `+0x50` | I |
| `0x700099a9f8` | byte setter: stores `x1` at `+0x50` | I |
| `0x700099aa00` | 3-bit getter: extracts bits 21-23 of the 32-bit word at `+0x8` | I |
| `0x700099aa0c` | writes 3 bits at `+0x8`, sets byte `+0x51`, returns 2 bits | I |
| `0x700099aa1c` | byte getter: returns the unsigned byte at `+0x51` | I |
| `0x700099aa24` | byte setter: stores `x1` at `+0x51` | I |
| `0x700099aa2c` | 2-bit getter: extracts bits 61-62 of the 64-bit word at `+0x0` | I |
| `0x700099aa38` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099aa4c` | 2-bit getter: extracts bits 45-46 of the 64-bit word at `+0x0` | I |
| `0x700099aa58` | writes 2 bits at `+0x0`, sets byte `+0x52`, returns 2 bits | I |
| `0x700099aa6c` | byte getter: returns the unsigned byte at `+0x52` | I |
| `0x700099aa74` | byte setter: stores `x1` at `+0x52` | I |
| `0x700099aa7c` | 2-bit getter: extracts bits 25-26 of the 32-bit word at `+0x0` | I |
| `0x700099aa88` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099aa98` | 2-bit getter: extracts bits 27-28 of the 32-bit word at `+0x0` | I |
| `0x700099aaa4` | writes 2 bits at `+0x0`, returns 3 bits there | I |
| `0x700099aab4` | 3-bit getter: extracts bits 42-44 of the 64-bit word at `+0x0` | I |
| `0x700099aac0` | writes 3 bits at `+0x0`, returns 2 bits at `+0x8` | I |
| `0x700099aad4` | 2-bit getter: extracts bits 7-8 of the 32-bit word at `+0x8` | I |
| `0x700099aae0` | writes 2 bits at `+0x8`, returns 3 bits there | I |
| `0x700099aaf0` | 3-bit getter: extracts bits 9-11 of the 32-bit word at `+0x8` | I |
| `0x700099aafc` | writes 3 bits at `+0x8`, returns 2 bits at `+0x5` | I |
| `0x700099ab0c` | 2-bit getter: reads the unaligned 32-bit word at `+0x5` and returns its low 2 bits | I |
| `0x700099ab18` | writes 2 bits at `+0x0`, returns 2 bits at `+0x8` | I |
| `0x700099ab2c` | 2-bit getter: extracts bits 12-13 of the 32-bit word at `+0x8` | I |
| `0x700099ab38` | writes 2 bits at `+0x8`, returns 3 bits at `+0x0` | I |
| `0x700099ab48` | 3-bit getter: extracts bits 1-3 of the 32-bit word at `+0x0` | I |
| `0x700099ab54` | writes 3 bits at `+0x0`, returns 2 bits at `+0xb` | I |
| `0x700099ab6c` | 2-bit getter: returns the low 2 bits of the byte at `+0xb` | I |
| `0x700099ab78` | writes 2 bits at `+0x8`, returns 2 bits at `+0x0` | I |
| `0x700099ab88` | 2-bit getter: extracts bits 9-10 of the 32-bit word at `+0x0` | I |
| `0x700099ab94` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099aba4` | 2-bit getter: extracts bits 5-6 of the 32-bit word at `+0x0` | I |
| `0x700099abb0` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099abc8` | 2-bit getter: extracts bits 11-12 of the 32-bit word at `+0x0` | I |
| `0x700099abd4` | writes 2 bits at `+0x0`, sets byte `+0x54`, returns 2 bits | I |
| `0x700099abe4` | last accessor of the batch: returns the unsigned byte at `+0x54` of the player record | I |
| `0x700099abec` | sets the 1-byte flag at `+0x54` of the net-session object from `x1` | I |
| `0x700099abf4` | getter for the low 2 bits of the unaligned 32-bit word at `+0x6` (packed flag pair) | I |
| `0x700099ac00` | writes 2 bits at `+0x0`, sets byte `+0x53`, returns 2 bits | I |
| `0x700099ac14` | reads the 1-byte field at `+0x53` of the session object | I |
| `0x700099ac1c` | writes the 1-byte field at `+0x53` from `x1` | I |
| `0x700099ac24` | getter for bits 34-35 of the 64-bit word at `+0x0` | I |
| `0x700099ac30` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099ac44` | getter for bits 36-37 of the 64-bit word at `+0x0` | I |
| `0x700099ac50` | writes 2 bits at `+0x0`, returns 1 bit there | I |
| `0x700099ac64` | getter for bit 63 of the 64-bit word at `+0x0` (one-bit flag) | I |
| `0x700099ac70` | writes 1 bit at `+0x0`, returns 2 bits at `+0x4` | I |
| `0x700099ac80` | getter for the low 2 bits of the 32-bit word at `+0x4` | I |
| `0x700099ac8c` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099aca0` | getter for bits 17-18 of the 32-bit word at `+0x0` | I |
| `0x700099acac` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099acbc` | getter for bits 19-20 of the 32-bit word at `+0x0` | I |
| `0x700099acc8` | writes 2 bits at `+0x0`, sets byte `+0x55`, returns 2 bits | I |
| `0x700099acd8` | reads the 1-byte field at `+0x55` | I |
| `0x700099ace0` | writes the 1-byte field at `+0x55` from `x1` | I |
| `0x700099ace8` | getter for bits 21-22 of the 32-bit word at `+0x0` | I |
| `0x700099acf4` | writes 2 bits at `+0x0`, returns 2 bits there | I |
| `0x700099ad04` | getter for bits 23-24 of the 32-bit word at `+0x0` | I |
| `0x700099ad10` | writes 2 bits at `+0x0`, returns 1 bit at `+0x8` | I |
| `0x700099ad20` | getter for bit 6 of the 32-bit word at `+0x8` | I |
| `0x700099ad2c` | writes 1 bit at `+0x8`, returns 1 bit at `+0x0` | I |
| `0x700099ad3c` | getter for bit 47 of the 64-bit word at `+0x0` | I |
| `0x700099ad48` | writes 1 bit at `+0x0`, returns 1 bit there | I |
| `0x700099ad5c` | getter for bit 59 of the 64-bit word at `+0x0` | I |
| `0x700099ad68` | writes 1 bit at `+0x0`, returns 1 bit there | I |
| `0x700099ad7c` | getter for bit 60 of the 64-bit word at `+0x0` | I |
| `0x700099ad88` | writes 1 bit at `+0x0`, no readback | I |
| `0x700099ad9c` | converts float argument to int, tail `f_700183e978` | I |
| `0x700099addc` | converts int argument to float and subtracts two floats | I |
| `0x700099ae1c` | loads the 32-bit field at `+0x4` whole | I |
| `0x700099ae24` | stores `x1` into the 32-bit field at `+0x4` | I |
| `0x700099ae2c` | 16-bit getter: returns the halfword at `+0xa` | I |
| `0x700099ae34` | 16-bit setter: stores `x1` into the halfword at `+0xa` | I |
| `0x700099ae3c` | 16-bit getter: returns the halfword at `+0x10` | I |
| `0x700099ae44` | 16-bit setter: stores `x1` into the halfword at `+0x10` | I |
| `0x700099ae4c` | 16-bit getter: returns the halfword at `+0x8` | I |
| `0x700099ae54` | 16-bit setter: stores `x1` into the halfword at `+0x8` | I |
| `0x700099ae5c` | 16-bit getter: returns the halfword at `+0xc` | I |
| `0x700099ae64` | 16-bit setter: stores `x1` into the halfword at `+0xc` | I |
| `0x700099ae6c` | 16-bit getter: returns the halfword at `+0xe` | I |
| `0x700099ae74` | 16-bit setter: stores `x1` into the halfword at `+0xe` | I |
| `0x700099ae7c` | 16-bit getter: returns the halfword at `+0x12` | I |
| `0x700099ae84` | 16-bit setter: stores `x1` into the halfword at `+0x12` | I |
| `0x700099ae8c` | 16-bit getter: returns the halfword at `+0x14` | I |
| `0x700099ae94` | 16-bit setter: stores `x1` into the halfword at `+0x14` | I |
| `0x700099ae9c` | 16-bit getter: returns the halfword at `+0x16` | I |
| `0x700099aea4` | 16-bit setter: stores `x1` into the halfword at `+0x16` | I |
| `0x700099aeac` | 16-bit getter: returns the halfword at `+0x18` | I |
| `0x700099aeb4` | 16-bit setter: stores `x1` into the halfword at `+0x18` | I |
| `0x700099aebc` | 16-bit getter: returns the halfword at `+0x1a` | I |
| `0x700099aec4` | 16-bit setter: stores `x1` into the halfword at `+0x1a` | I |
| `0x700099aecc` | 16-bit getter: returns the halfword at `+0x1c` | I |
| `0x700099aed4` | 16-bit setter: stores `x1` into the halfword at `+0x1c` | I |
| `0x700099aedc` | 16-bit getter: returns the halfword at `+0x1e` | I |
| `0x700099aee4` | 16-bit setter: stores `x1` into the halfword at `+0x1e` | I |
| `0x700099aeec` | 16-bit getter: returns the halfword at `+0x20` | I |
| `0x700099aef4` | 16-bit setter: stores `x1` into the halfword at `+0x20` | I |
| `0x700099aefc` | 16-bit getter: returns the halfword at `+0x22` | I |
| `0x700099af04` | 16-bit setter: stores `x1` into the halfword at `+0x22` | I |
| `0x700099af0c` | 16-bit getter: returns the halfword at `+0x24` | I |
| `0x700099af14` | 16-bit setter: stores `x1` into the halfword at `+0x24` | I |
| `0x700099af1c` | 16-bit getter: returns the halfword at `+0x26` | I |
| `0x700099af24` | 16-bit setter: stores `x1` into the halfword at `+0x26` | I |
| `0x700099af2c` | 16-bit getter: returns the halfword at `+0x28` | I |
| `0x700099af34` | 16-bit setter: stores `x1` into the halfword at `+0x28` | I |
| `0x700099af3c` | 16-bit getter: returns the halfword at `+0x2a` | I |
| `0x700099af44` | 16-bit setter: stores `x1` into the halfword at `+0x2a` | I |
| `0x700099af4c` | 16-bit getter: returns the halfword at `+0x2c` | I |
| `0x700099af54` | 16-bit setter: stores `x1` into the halfword at `+0x2c` | I |
| `0x700099af5c` | 16-bit getter: returns the halfword at `+0x2e` | I |
| `0x700099af64` | 16-bit setter: stores `x1` into the halfword at `+0x2e` | I |
| `0x700099af6c` | 16-bit getter: returns the halfword at `+0x30` | I |
| `0x700099af74` | 16-bit setter: stores `x1` into the halfword at `+0x30` | I |
| `0x700099af7c` | 16-bit getter: returns the halfword at `+0x32` | I |
| `0x700099af84` | 16-bit setter: stores `x1` into the halfword at `+0x32` | I |
| `0x700099af8c` | 16-bit getter: returns the halfword at `+0x34` | I |
| `0x700099af94` | 16-bit setter: stores `x1` into the halfword at `+0x34` | I |
| `0x700099af9c` | 16-bit getter: returns the halfword at `+0x36` | I |
| `0x700099afa4` | 16-bit setter: stores `x1` into the halfword at `+0x36` | I |
| `0x700099afac` | 16-bit getter: returns the halfword at `+0x38` | I |
| `0x700099afb4` | 16-bit setter: stores `x1` into the halfword at `+0x38` | I |
| `0x700099afbc` | 16-bit getter: returns the halfword at `+0x3a` | I |
| `0x700099afc4` | 16-bit setter: stores `x1` into the halfword at `+0x3a` | I |
| `0x700099afcc` | 16-bit getter: returns the halfword at `+0x3c` | I |
| `0x700099afd4` | 16-bit setter: stores `x1` into the halfword at `+0x3c` | I |
| `0x700099afdc` | 16-bit getter: returns the halfword at `+0x3e` | I |
| `0x700099afe4` | 16-bit setter: stores `x1` into the halfword at `+0x3e` | I |
| `0x700099afec` | 16-bit getter: returns the halfword at `+0x40` | I |
| `0x700099aff4` | 16-bit setter: stores `x1` into the halfword at `+0x40` | I |
| `0x700099affc` | 16-bit getter: returns the halfword at `+0x42` | I |
| `0x700099b004` | 16-bit setter: stores `x1` into the halfword at `+0x42` | I |
| `0x700099b00c` | 16-bit getter: returns the halfword at `+0x44` | I |
| `0x700099b014` | 16-bit setter: stores `x1` into the halfword at `+0x44` | I |
| `0x700099b01c` | 16-bit getter: returns the halfword at `+0x46` | I |
| `0x700099b024` | 16-bit setter: stores `x1` into the halfword at `+0x46` | I |
| `0x700099b02c` | 16-bit getter: returns the halfword at `+0x48` | I |
| `0x700099b034` | 16-bit setter: stores `x1` into the halfword at `+0x48` | I |
| `0x700099b03c` | 16-bit getter: returns the halfword at `+0x4a` | I |
| `0x700099b044` | 16-bit setter: stores `x1` into the halfword at `+0x4a` | I |
| `0x700099b04c` | 16-bit getter: returns the halfword at `+0x4c` | I |
| `0x700099b054` | 16-bit setter: stores `x1` into the halfword at `+0x4c` | I |
| `0x700099b05c` | 16-bit getter: returns the halfword at `+0x4e` | I |
| `0x700099b064` | 16-bit setter: stores `x1` into the halfword at `+0x4e` | I |
| `0x700099b06c` | 16-bit getter: returns the halfword at `+0x50` | I |
| `0x700099b074` | 16-bit setter: stores `x1` into the halfword at `+0x50` | I |
| `0x700099b07c` | 16-bit getter: returns the halfword at `+0x52` | I |
| `0x700099b084` | 16-bit setter: stores `x1` into the halfword at `+0x52` | I |
| `0x700099b08c` | loads the 32-bit header word at `+0x0` of the session record | I |
| `0x700099b094` | stores `x1` into the 32-bit header word at `+0x0` | I |
| `0x700099b09c` | 16-bit getter: returns the halfword at `+0x54` | I |
| `0x700099b0a4` | 16-bit setter: stores `x1` into the halfword at `+0x54` | I |
| `0x700099b0ac` | slot-1 destructor of vtable `0x700219b1a8`: resets vtable to `[x8+0x7a8]+0x10`, frees the `+0x18` heap... | I |
| `0x700099b10c` | slot-2 method of vtable `0x700219b1a8`: takes the pair at `+0x20`, calls `f_7001844d48`, tail-dispatche... | I |
| `0x700099b160` | slot-3 method of vtable `0x700219b1a8`: chooses the short buffer (`+0x9`) or heap pointer (`+0x18`) by... | I |
| `0x700099b1d0` | unreachable trap stub, 5 lines, 1 `rt_udf` site, no operations | I |
| `0x700099b1d4` | slot-1 destructor of vtable `0x700219b208`: vtable pointer reset from `[x8+0x7a8]+0x10`, then frees t... | I |
| `0x700099b234` | slot-2 method of vtable `0x700219b208`: masks `LD32[x2+0x70]` to 9 bits (bit 8 clears the high half),... | I |
| `0x700099b298` | slot-3 formatter of vtable `0x700219b208`: picks inline chars (`+0x9`) or heap pointer (`+0x18`) by the... | I |
| `0x700099b2f8` | slot-1 destructor of the vtable `0x700219b238` class (sibling strings `"basic_string"`): vtable reset... | C |
| `0x700099b358` | `std::basic_string` insert/append: strlen of the source, reallocates the string at `+0x20`, memmove o... | C |
| `0x700099b478` | reads flag byte `+0x8` and pointer `+0x18`, calls `f_700153a190` | I |
| `0x700099b548` | throws `std::length_error` via `f_700000e650` for the container at object`+0x4c0`, then tail-calls f_70... | C |
| `0x700099b55c` | constructor sets vtable from object `+0x7a8`, tests `+0x8` flag | I |
| `0x700099b5bc` | slot-2 method of vtable `0x700219b268`: resolves the pair at `+0x20` and jumps through that object's... | I |
| `0x700099b618` | slot-3 formatter of vtable `0x700219b268`: reads the flag byte at `+0x8` and pointer at `+0x18`, format... | I |
| `0x700099b694` | slot-1 destructor of vtable `0x700219b298`: object vtable set from `+0x7a8`, releases the owned `+0x18`... | I |
| `0x700099b6f4` | slot-2 method of vtable `0x700219b298`: pair at `+0x20` gives the target object, dispatch lands on it... | I |
| `0x700099b750` | slot-3 string writer of vtable `0x700219b298`: selects short buffer `+0x9` or heap `+0x18` by the `+0x8`... | I |
| `0x700099b7cc` | slot-1 destructor of vtable `0x700219b2c8`: vtable pointer rewritten then the `+0x18` heap block free... | I |
| `0x700099b82c` | slot-2 method of vtable `0x700219b2c8`: forwards through the `+0x20` pair to a virtual method at vtab... | I |
| `0x700099b888` | slot-3 for vtable `0x700219b2c8`: builds the object's text from the `std::string` at `x0` (flag `+0x8`, i... | I |
| `0x700099b904` | slot-1 destructor of vtable `0x700219b2f8`: resets the vtable and drops the heap buffer at `+0x18` if... | I |
| `0x700099b964` | slot-2 method of vtable `0x700219b2f8`: dispatches through the object reached from the `+0x20` pair t... | I |
| `0x700099b9c0` | slot-3 method of vtable `0x700219b2f8`: formats into the `std::string` at `x0` using the `+0x8` flag to p... | I |
| `0x700099ba3c` | slot-1 destructor of vtable `0x700219b328`: vtable reset, then frees the owned `+0x18` buffer via f_7... | I |
| `0x700099ba9c` | slot-2 method of vtable `0x700219b328`: forwards the call through the `+0x20` pair to the callee's vt... | I |
| `0x700099baf8` | slot-3 text writer of vtable `0x700219b328`: reads flag `+0x8`, chars `+0x9`, heap pointer `+0x18` and fo... | I |
| `0x700099bb74` | slot-1 destructor of vtable `0x700219b358`: vtable from `+0x7a8`, conditional release of the `+0x18` he... | I |
| `0x700099bbd4` | slot-2 method of vtable `0x700219b358`: resolves the `+0x20` pair and tail-jumps to the target's vtab... | I |
| `0x700099bc30` | slot-3 formatter of vtable `0x700219b358`: uses the `+0x8` flag to choose the inline buffer at `+0x9` o... | I |
| `0x700099bcac` | slot-1 destructor of vtable `0x700219b388`: rewrites the vtable pointer and frees the `+0x18` buffer... | I |
| `0x700099bd0c` | slot-2 method of vtable `0x700219b388`: dispatches via the `+0x20` pair to a virtual method at vtable... | I |
| `0x700099bd68` | slot-3 method of vtable `0x700219b388`: text formatting helper over the `std::string` at `x0` (flag +0x... | I |
| `0x700099bde4` | slot-1 destructor of vtable `0x700219b3b8`: vtable reset from the module object at `+0x7a8` plus cond... | I |
| `0x700099be44` | slot-2 method of vtable `0x700219b3b8`: pair at `+0x20` selects the receiver, virtual call goes to it... | I |
| `0x700099bea0` | slot-3 writer for vtable `0x700219b3b8`: formats the record's text into the string at `x0`, choosing... | I |
| `0x700099bf1c` | slot-1 destructor of vtable `0x700219b3e8`: vtable pointer from `[x8+0x7a8]+0x10` then frees the `+0x1`... | I |
| `0x700099bf7c` | slot-2 method of vtable `0x700219b3e8`: forwards through the `+0x20` pair to the target's vtable slot... | I |
| `0x700099bfd8` | slot-3 formatter of vtable `0x700219b3e8`: reads the `+0x8` flag and `+0x18` pointer of the `std::string`... | I |
| `0x700099c054` | slot-1 destructor of vtable `0x700219b418`: resets the object vtable and releases the `+0x18` heap bu... | I |
| `0x700099c0b4` | slot-2 method of vtable `0x700219b418`: dispatch through the `+0x20` pair lands on vtable slot `+0x58`... | I |
| `0x700099c110` | slot-3 text formatter of vtable `0x700219b418`: `std::string` at `x0` (flag `+0x8`, inline `+0x9`, heap +0x... | I |
| `0x700099c18c` | slot-1 destructor of vtable `0x700219b448`: vtable reset to global`+0x10` and conditional free of the... | I |
| `0x700099c1ec` | slot-2 method of vtable `0x700219b448`: resolves the `+0x20` pair to an object and tail-calls its vta... | I |
| `0x700099c248` | slot-3 method of vtable `0x700219b448`: formats the record into the string at `x0`, picking inline (+... | I |
| `0x700099c2c4` | slot-1 destructor of vtable `0x700219b478`: vtable rewrite plus conditional heap free of the `+0x18`... | I |
| `0x700099c324` | slot-2 method of vtable `0x700219b478`: passes `LD8[x20+0x40]` as first argument, then dispatches to... | I |
| `0x700099c384` | slot-3 formatter of vtable `0x700219b478`: writes the object's text into the `std::string` at `x0` from... | I |
| `0x700099c404` | slot-1 destructor of vtable `0x700219b4a8`: resets vtable from the module object and frees `+0x18` wh... | I |
| `0x700099c464` | slot-2 method of vtable `0x700219b4a8`: forwards to the receiver recovered from the `+0x20` pair, vta... | I |
| `0x700099c4c0` | slot-3 string writer of vtable `0x700219b4a8`: flag byte `+0x8`, short buffer `+0x9`, heap pointer `+0x1`... | I |
| `0x700099c53c` | slot-1 destructor of vtable `0x700219b4d8`: vtable pointer reset and conditional delete of the `+0x1`... | I |
| `0x700099c59c` | slot-2 method of vtable `0x700219b4d8`: dispatches through the `+0x20` pair to the receiver's vtable... | I |
| `0x700099c5f8` | slot-3 formatter of vtable `0x700219b4d8`: builds the text form into the `std::string` at `x0` using +0... | I |
| `0x700099c674` | slot-1 destructor of vtable `0x700219b508`: vtable from `+0x7a8+0x10`, conditional release of the +0x... | I |
| `0x700099c6d4` | slot-2 method of vtable `0x700219b508`: pair at `+0x20` resolves to an object, virtual dispatch on it... | I |
| `0x700099c730` | slot-3 text writer of vtable `0x700219b508`: selects inline buffer (`+0x9`) or heap string (`+0x18`) by... | I |
| `0x700099c7ac` | slot-1 destructor of vtable `0x700219b538`: resets the object's vtable and frees the `+0x18` allocati... | I |
| `0x700099c80c` | slot-2 method of vtable `0x700219b538`: forwards through the `+0x20` pair to the receiver's vtable sl... | I |
| `0x700099c868` | slot-3 formatter of vtable `0x700219b538`: fills the `std::string` at `x0` (flag `+0x8`, chars `+0x9`, heap... | I |
| `0x700099c8e4` | slot-1 destructor of vtable `0x700219b568`: vtable pointer rewritten, `+0x18` heap buffer freed throu... | I |
| `0x700099c944` | slot-2 method of vtable `0x700219b568`: dispatch through the `+0x20` pair to the target's vtable slot... | I |
| `0x700099c9a0` | slot-3 method of vtable `0x700219b568`: text builder over the `std::string` at `x0`, choosing the `+0x9`... | I |
| `0x700099ca1c` | slot-1 destructor of vtable `0x700219b598`: vtable reset to global`+0x10`, conditional delete of the... | I |
| `0x700099ca7c` | slot-2 method of vtable `0x700219b598`: resolves the `+0x20` pair and tail-dispatches to the receiver... | I |
| `0x700099cad8` | slot-3 formatter of vtable `0x700219b598`: writes the record text into the `std::string` at `x0` using... | I |
| `0x700099cb54` | slot-1 destructor of vtable `0x700219b5c8`: vtable rewrite plus release of the owned `+0x18` buffer | I |
| `0x700099cbb4` | slot-2 method of vtable `0x700219b5c8`: forwards through the pair at `+0x20` to a virtual method at v... | I |
| `0x700099cc10` | slot-3 string formatter of vtable `0x700219b5c8`: flag byte `+0x8` selects the `+0x9` buffer or the +0x... | I |
| `0x700099cc8c` | slot-1 destructor of vtable `0x700219b5f8`: vtable from `[x8+0x7a8]+0x10`, conditional free of `+0x18`;... | I |
| `0x700099ccf0` | slot-2 bulk method of vtable `0x700219b5f8`: 640 B loop over a container (`f_70008f9b70`, "vector") k... | C |
| `0x700099cf70` | slot-3 method of vtable `0x700219b5f8`: 244 B writer that formats the record into the string at `x0`... | I |
| `0x700099d064` | slot-1 destructor of vtable `0x700219b628`: object vtable set from `+0x7a8`, `+0x18` buffer freed when... | I |
| `0x700099d0c4` | slot-2 method of vtable `0x700219b628`: dispatch through the `+0x20` pair to the receiver's vtable sl... | I |
| `0x700099d120` | slot-3 formatter of vtable `0x700219b628`: builds the object's text in the `std::string` at `x0` (flag... | I |
| `0x700099d19c` | slot-1 destructor of vtable `0x700219b658`: vtable rewrite and conditional heap free; carries one t... | I |
| `0x700099d200` | slot-2 bulk method of vtable `0x700219b658`: 512 B loop over a collection (`f_70008e6624`, "vector")... | C |
| `0x700099d400` | slot-3 method of vtable `0x700219b658`: 256 B text writer over the `std::string` at `x0`, formatting fr... | I |
| `0x700099d500` | slot-1 destructor of vtable `0x700219b688`: resets the vtable pointer and frees the `+0x18` allocatio... | I |
| `0x700099d560` | slot-2 bulk method of vtable `0x700219b688`: 640 B loop over a container through the "vector" helpe... | C |
| `0x700099d7e0` | slot-3 writer of vtable `0x700219b688`: 244 B formatter using the `+0x8` flag and `+0x18` pointer of th... | I |
| `0x700099d8d4` | slot-1 destructor of vtable `0x700219b6b8`: vtable reset from `+0x7a8` and conditional free of the +0... | I |
| `0x700099d934` | slot-2 method of vtable `0x700219b6b8`: forwards via the `+0x20` pair to the receiver's vtable slot +... | I |
| `0x700099d990` | slot-3 formatter of vtable `0x700219b6b8`: text into the `std::string` at `x0`, short/long choice at +0... | I |
| `0x700099da0c` | slot-1 destructor of vtable `0x700219b6e8`: vtable from the module object's `+0x7a8` slot, then frees... | I |
| `0x700099da6c` | slot-2 method of vtable `0x700219b6e8`: resolves the `+0x20` pair and dispatches on the receiver's vt... | I |
| `0x700099dac8` | slot-3 writer of vtable `0x700219b6e8`: formats the object into the string at `x0` using the `+0x8` fla... | I |
| `0x700099db44` | slot-1 destructor of vtable `0x700219b718`: object vtable rewritten and `+0x18` buffer released when... | I |
| `0x700099dba4` | slot-2 method of vtable `0x700219b718`: forwards through the `+0x20` pair to a virtual method at vtab... | I |
| `0x700099dc00` | slot-3 text formatter of vtable `0x700219b718`: flag byte `+0x8`, inline buffer `+0x9`, heap pointer +0... | I |
| `0x700099dc7c` | slot-1 destructor of vtable `0x700219b748`: resets vtable to global`+0x10` and deletes the `+0x18` allo... | I |
| `0x700099dcdc` | slot-2 method of vtable `0x700219b748`: dispatch through the object reached from the `+0x20` pair, vt... | I |
| `0x700099dd38` | slot-3 formatter of vtable `0x700219b748`: fills the `std::string` at `x0` from the argument block, cho... | I |
| `0x700099ddb4` | slot-1 destructor of vtable `0x700219b778`: vtable pointer reset from `+0x7a8` and conditional free o... | I |
| `0x700099de14` | slot-2 method of vtable `0x700219b778`: pair at `+0x20` selects the receiver, virtual call to its slo... | I |
| `0x700099de70` | slot-3 string writer of vtable `0x700219b778`: text built from the `+0x8` flag, `+0x9` buffer and `+0x18`... | I |
| `0x700099deec` | slot-1 destructor of vtable `0x700219b7a8`: vtable rewrite plus heap free of `+0x18`; body holds one... | I |
| `0x700099df50` | slot-2 bulk method of vtable `0x700219b7a8`: 640 B container loop using the "vector" helper f_70008... | C |
| `0x700099e1d0` | slot-3 method of vtable `0x700219b7a8`: 244 B formatter over the `std::string` at `x0` (flag `+0x8`, `+0x9`... | I |
| `0x700099e2c4` | slot-1 destructor of vtable `0x700219b7d8`: vtable from `+0x7a8+0x10`, conditional release of the +0x... | I |
| `0x700099e324` | slot-2 method of vtable `0x700219b7d8`: dispatches through the `+0x20` pair to the receiver's vtable... | I |
| `0x700099e37c` | slot-3 formatter of vtable `0x700219b7d8`: writes the object's text into the `std::string` at `x0` from... | I |
| `0x700099e3f8` | slot-1 destructor of vtable `0x700219b808`: resets the vtable pointer and frees the owned `+0x18` hea... | I |
| `0x700099e458` | virtual adjustor thunk, vtable `0x700219b808` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099e4b4` | release helper, vtable `0x700219b808` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x700099e530` | destructor for vtable `0x700219b838` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x700099e590` | MI thunk for vtable `0x700219b838` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099e5ec` | teardown step for vtable `0x700219b838` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x700099e668` | deleting destructor, vtable `0x700219b868` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x700099e6c8` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099e724` | member-release path, vtable `0x700219b868` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x700099e7a0` | releases the vtable `0x700219b898` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x700099e800` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x700099e85c` | destructor helper, vtable `0x700219b898` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x700099e8d8` | vptr reset plus conditional delete for vtable `0x700219b8c8` slot 1: `+0x18` member freed only when b... | I |
| `0x700099e938` | virtual adjustor thunk, vtable `0x700219b8c8` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099e994` | clears the vtable `0x700219b8c8` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x700099ea10` | class destructor, vtable `0x700219b8f8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x700099ea70` | MI thunk for vtable `0x700219b8f8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099eacc` | release helper, vtable `0x700219b8f8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x700099eb48` | destructor for vtable `0x700219b928` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x700099eba8` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099ec04` | teardown step for vtable `0x700219b928` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x700099ec80` | deleting destructor, vtable `0x700219b958` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x700099ece0` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x700099ed3c` | member-release path, vtable `0x700219b958` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x700099edb8` | releases the vtable `0x700219b988` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x700099ee18` | virtual adjustor thunk, vtable `0x700219b988` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099ee74` | destructor helper, vtable `0x700219b988` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x700099eef0` | vptr reset plus conditional delete for vtable `0x700219b9b8` slot 1: `+0x18` member freed only when b... | I |
| `0x700099ef50` | MI thunk for vtable `0x700219b9b8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099efac` | clears the vtable `0x700219b9b8` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x700099f028` | class destructor, vtable `0x700219b9e8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x700099f088` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099f0e4` | release helper, vtable `0x700219b9e8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x700099f160` | destructor for vtable `0x700219ba18` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x700099f1c0` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x700099f21c` | teardown step for vtable `0x700219ba18` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x700099f298` | deleting destructor, vtable `0x700219ba48` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x700099f2f8` | virtual adjustor thunk, vtable `0x700219ba48` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099f354` | member-release path, vtable `0x700219ba48` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x700099f3d0` | releases the vtable `0x700219ba78` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x700099f430` | MI thunk for vtable `0x700219ba78` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099f48c` | destructor helper, vtable `0x700219ba78` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x700099f508` | vptr reset plus conditional delete for vtable `0x700219baa8` slot 1: `+0x18` member freed only when b... | I |
| `0x700099f568` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099f5c4` | clears the vtable `0x700219baa8` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x700099f640` | class destructor, vtable `0x700219bad8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x700099f6a0` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x700099f6fc` | release helper, vtable `0x700219bad8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x700099f778` | destructor for vtable `0x700219bb08` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x700099f7d8` | virtual adjustor thunk, vtable `0x700219bb08` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099f834` | teardown step for vtable `0x700219bb08` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x700099f8b0` | deleting destructor, vtable `0x700219bb38` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x700099f910` | MI thunk for vtable `0x700219bb38` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099f96c` | member-release path, vtable `0x700219bb38` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x700099f9e8` | releases the vtable `0x700219bb68` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x700099fa48` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099faa4` | destructor helper, vtable `0x700219bb68` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x700099fb20` | vptr reset plus conditional delete for vtable `0x700219bb98` slot 1: `+0x18` member freed only when b... | I |
| `0x700099fb80` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x700099fbdc` | clears the vtable `0x700219bb98` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x700099fc58` | class destructor, vtable `0x700219bbc8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x700099fcb8` | virtual adjustor thunk, vtable `0x700219bbc8` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x700099fd14` | release helper, vtable `0x700219bbc8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x700099fd90` | destructor for vtable `0x700219bbf8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x700099fdf0` | MI thunk for vtable `0x700219bbf8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x700099fe4c` | teardown step for vtable `0x700219bbf8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x700099fec8` | deleting destructor, vtable `0x700219bc28` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x700099ff28` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x700099ff84` | member-release path, vtable `0x700219bc28` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a0000` | releases the vtable `0x700219bc58` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a0060` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a00bc` | destructor helper, vtable `0x700219bc58` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x70009a0138` | vptr reset plus conditional delete for vtable `0x700219bc88` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a0198` | virtual adjustor thunk, vtable `0x700219bc88` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a01f4` | clears the vtable `0x700219bc88` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x70009a0270` | class destructor, vtable `0x700219bcb8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x70009a02d0` | MI thunk for vtable `0x700219bcb8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x70009a032c` | release helper, vtable `0x700219bcb8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x70009a03a8` | destructor for vtable `0x700219bce8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a0408` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x70009a0464` | teardown step for vtable `0x700219bce8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a04e0` | deleting destructor, vtable `0x700219bd18` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x70009a0540` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a059c` | member-release path, vtable `0x700219bd18` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a0618` | releases the vtable `0x700219bd48` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a0678` | virtual adjustor thunk, vtable `0x700219bd48` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a06d4` | destructor helper, vtable `0x700219bd48` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x70009a0750` | vptr reset plus conditional delete for vtable `0x700219bd78` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a07b0` | MI thunk for vtable `0x700219bd78` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x70009a080c` | clears the vtable `0x700219bd78` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x70009a0888` | class destructor, vtable `0x700219bda8` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x70009a08e8` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x70009a0944` | release helper, vtable `0x700219bda8` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x70009a09c0` | destructor for vtable `0x700219bdd8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a0a20` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a0a7c` | teardown step for vtable `0x700219bdd8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a0af8` | deleting destructor, vtable `0x700219be08` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x70009a0b58` | virtual adjustor thunk, vtable `0x700219be08` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a0bb4` | member-release path, vtable `0x700219be08` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a0c30` | releases the vtable `0x700219be38` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a0c90` | MI thunk for vtable `0x700219be38` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x70009a0cec` | destructor helper, vtable `0x700219be38` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x70009a0d68` | vptr reset plus conditional delete for vtable `0x700219be68` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a0dc8` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x70009a0e24` | clears the vtable `0x700219be68` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x70009a0ea0` | class destructor, vtable `0x700219be98` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x70009a0f00` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a0f5c` | release helper, vtable `0x700219be98` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x70009a0fd8` | destructor for vtable `0x700219bec8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a1038` | virtual adjustor thunk, vtable `0x700219bec8` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a1094` | teardown step for vtable `0x700219bec8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a1110` | deleting destructor, vtable `0x700219bef8` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x70009a1170` | MI thunk for vtable `0x700219bef8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x70009a11cc` | member-release path, vtable `0x700219bef8` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a1248` | releases the vtable `0x700219bf28` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a12a8` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x70009a1304` | destructor helper, vtable `0x700219bf28` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x70009a1380` | vptr reset plus conditional delete for vtable `0x700219bf58` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a13e0` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a143c` | clears the vtable `0x700219bf58` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x70009a14b8` | class destructor, vtable `0x700219bf88` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x70009a1518` | virtual adjustor thunk, vtable `0x700219bf88` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a1574` | release helper, vtable `0x700219bf88` slot 3: tests the `+0x8` flag, forms the buffer at `x0+0x9`, load... | I |
| `0x70009a15f0` | destructor for vtable `0x700219bfb8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a1650` | MI thunk for vtable `0x700219bfb8` slot 2: adds the `+0x20` vtable offset to `x0`, then tail-dispatches... | I |
| `0x70009a16ac` | teardown step for vtable `0x700219bfb8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a1728` | deleting destructor, vtable `0x700219bfe8` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x70009a1788` | forwards to the `+0x30` method of the interface found through the `+0x20` offset pair (vtable `0x70021`... | I |
| `0x70009a17e4` | member-release path, vtable `0x700219bfe8` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a1860` | releases the vtable `0x700219c018` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a18c0` | this-pointer fixup: `x0` = `x2` + (vtable offset at `+0x20`) then tail-call of the `+0x30` slot (vtable 0... | I |
| `0x70009a191c` | destructor helper, vtable `0x700219c018` slot 3: forms `x0+0x9` (inline buffer), loads the `+0x18` heap... | I |
| `0x70009a1998` | vptr reset plus conditional delete for vtable `0x700219c048` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a19f8` | virtual adjustor thunk, vtable `0x700219c048` slot 2: rebases `x0` by the `+0x20` offset pair and tail-... | I |
| `0x70009a1a54` | clears the vtable `0x700219c048` slot-3 object's `+0x18` member and inline buffer at `+0x9`, dispatchin... | I |
| `0x70009a1ad0` | class destructor, vtable `0x700219c078` slot 1: sets the vtable pointer at `+0x0` and tears down the... | I |
| `0x70009a1b30` | vtable `0x700219c078` slot 2 teardown: saves 10 registers, reads the `+0x40` flag, zeroes stack temps... | I |
| `0x70009a1db0` | release path, vtable `0x700219c078` slot 3: `+0x8` flag and `+0x18` member handled with 41 elided ops,... | I |
| `0x70009a1ea4` | destructor for vtable `0x700219c0a8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a1f04` | adjustor thunk, vtable `0x700219c0a8` slot 2: rebases `x0` by the `+0x20` offset pair and tail-jumps to... | I |
| `0x70009a1f60` | teardown step for vtable `0x700219c0a8` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a1fdc` | destructor for vtable `0x700219c0d8` slot 1: stores the vptr at `+0x0` and frees the `+0x18` member beh... | I |
| `0x70009a2040` | vtable `0x700219c0d8` slot 2 teardown: saves 10 registers, reads the `+0x40` flag, zeroes stack temps... | I |
| `0x70009a22c0` | release path, vtable `0x700219c0d8` slot 3: `+0x8` flag and `+0x18` member handled with 41 elided ops,... | I |
| `0x70009a23b4` | destructor for vtable `0x700219c108` slot 1: vptr store at `+0x0` plus the `+0x8`-guarded release of th... | I |
| `0x70009a2420` | vtable `0x700219c108` slot 2 teardown: reads the 32-bit `+0x40` field, drops stack temporaries and ha... | I |
| `0x70009a2620` | release helper, vtable `0x700219c108` slot 3: `+0x8` flag test and `+0x18` pointer release, with 46 eli... | I |
| `0x70009a2720` | releases the vtable `0x700219c138` slot-1 object: installs the vptr at `+0x0` and frees the `+0x18` own... | I |
| `0x70009a2780` | adjustor thunk, vtable `0x700219c138` slot 2: rebases `x0`, passes the `+0x40` word as `x1` and tail-jump... | I |
| `0x70009a27dc` | release helper, vtable `0x700219c138` slot 3: the `+0x8`/`+0x18` teardown with 17 elided ops in a 132-b... | I |
| `0x70009a2860` | deleting destructor, vtable `0x700219c168` slot 1: rewrites the `+0x0` vptr and releases the `+0x18` po... | I |
| `0x70009a28c0` | adjustor thunk, vtable `0x700219c168` slot 2: rebases `x0`, passes the `+0x40` word as `x1` and tail-jump... | I |
| `0x70009a291c` | release helper, vtable `0x700219c168` slot 3: the `+0x8`/`+0x18` teardown with 17 elided ops in a 132-b... | I |
| `0x70009a29a0` | vptr reset plus conditional delete for vtable `0x700219c198` slot 1: `+0x18` member freed only when b... | I |
| `0x70009a2a00` | adjustor thunk, vtable `0x700219c198` slot 2: rebases `x0` by the `+0x20` offset pair and tail-jumps to... | I |
| `0x70009a2a5c` | teardown step for vtable `0x700219c198` slot 3: `+0x8` flag test, `+0x18` pointer load, then two indire... | I |
| `0x70009a2ad8` | destructor variant, vtable `0x700219b1a8` slot 0: installs a vtable at `+0x1d8` and, when `+0x8` bit 0... | I |
| `0x70009a2b28` | destructor for vtable `0x700219c1c8` slot 1: stores the vptr at `+0x0`, then calls `f_7001541118` on th... | I |
| `0x70009a2b88` | adjustor thunk, vtable `0x700219c1c8` slot 2: rebases `x0` by the `+0x20` offset pair and tail-jumps to... | I |
| `0x70009a2be4` | member-release path, vtable `0x700219c1c8` slot 3: reads the flag byte at `+0x8` and the `+0x18` pointe... | I |
| `0x70009a2c60` | returns pair: subobject `+0xc8` at `+0x10` plus second word | I |
| `0x70009a2c78` | empty function, 5 lines / 4 bytes: vtable `0x700219c1f8` slot 0 is never overridden; its only call... | I |
| `0x70009a2c7c` | deleting destructor: calls `f_70009a2c78` then free | I |
| `0x70009a2ca0` | builds `0x28`-byte record with constant `0x3869`, calls `f_70008b84b0` | I |
| `0x70009a2dc0` | clears `+0xc` then calls CLiveRosterEngine `FetchLatestRosterInfo` | C |
| `0x70009a2e18` | starts a live-roster fetch: sets the roster state at `x21+0xc` to 3, calls `f_7000a8597c`, then runs... | C |
| `0x70009a2f0c` | calls `f_70009a34ac`, returns 0 and clears byte `+0x34` | I |
| `0x70009a2f24` | registers the roster commands `LRE_FetchLatestRosterArgs`, `LRE_FetchLatestRosterAndSaveArgs` and... | C |
| `0x70009a2f6c` | empty stub, 5 lines / 4 bytes: vtable `0x700219c1f8` slot 2 has no body at all and no callers | I |
| `0x70009a2f70` | empty stub, 5 lines / 4 bytes: vtable `0x700219c1f8` slot 3 has no body at all and no callers | I |
| `0x70009a2f74` | CLiveRosterEngine::`FetchLatestRosterInfo`: switches on the roster index at `+0x8` (jump table at +0x... | C |
| `0x70009a34ac` | roster activation entry: sets the state word at `x19+0xc` to 3, loads the roster pack and fails out... | C |
| `0x70009a375c` | CLiveRosterEngine::`CheckRoster`: picks the roster from the `+0x278` table by the state at `+0xc` and r... | C |
| `0x70009a385c` | CLiveRosterEngine::`LoadRosterFileFromDisk`: takes the file name in `x1` and the state at `+0xc`, loads... | C |
| `0x70009a399c` | CLiveRosterEngine::`PumpRosterDownload`: checks the roster chosen by `+0xc`, logs completion and retu... | C |
| `0x70009a3a7c` | CLiveRosterEngine::`ActivateRosterFile`: opens `roster_LIVE.dat`, `roster.dat` or `roster_MTO.dat`... | C |
| `0x70009a3cdc` | returns the latest live-roster tag: guard-protected lookup of "`LATEST`" in `LIVE_ROSTERS`, used... | C |
| `0x70009a3dbc` | slot 1 of vtable `0x700219c228`: calls `f_700088feb8` and then tail-calls `f_70008b8530` as a two-step... | I |
| `0x70009a3de0` | adjustor thunk, vtable `0x700219c228` slot 2: rebases `x0` through the `+0x10`/`+0x20` offset pair and ta... | I |
| `0x70009a3dfc` | fills the "`ForceAdvance`" command buffer at `x0+0x8` (length `0x18` at `+0x8`) and submits it through... | C |
| `0x70009a3e60` | times `+0x20` subobject against `+0x30` counter, formats with snprintf | I |
| `0x70009a3ed0` | stores int at `+0x30`, tail-calls `f_700153865c` with `+0x20` | I |
| `0x70009a3edc` | clears the 32-bit field at `+0x30` of the object at `x0`; used as a reset by its five callers | I |
| `0x70009a3ee4` | when `+0x30` nonzero, uses `GetCurrentThread` then `f_7000aa617c` | C |
| `0x70009a40c4` | session setup: stores `+0x18`, allocates via `f_7001541064`, calls helpers | I |
| `0x70009a4698` | if global `+0x408` set, resolves id `+0x18` through `f_7001524610` | I |
| `0x70009a46bc` | builds and sends the `player.friend_list_changed` service request, logging "`Successfully sent`"... | C |
| `0x70009a4814` | tests `+0xc` of subobject `+0xc0`, tail-calls `f_70009b2a60` | I |
| `0x70009a4828` | sets the flag byte at `+0x178` of the object at `x0` to 1 (no callers recorded) | I |
| `0x70009a4834` | forwards into the `+0x10` sub-object's vtable slot `+0x10`, then tail-calls the block-list requester... | C |
| `0x70009a4884` | reads session `+0xc0`/`+0x68`, calls `f_70008f99a0`, then virtual call | I |
| `0x70009a4910` | sends the `seasons.get_season_teams_info` service request carrying the `season_id` parameter | C |
| `0x70009a4aa8` | CNetPlayer::`OnAuthEvent`: maps the auth result code at `+0x18` to a new CNetPlayerAuth state via f_7... | C |
| `0x70009a4c1c` | forwarding thunk: stores the vtable at `+0x3a0` into `x0` and tail-calls slot 1 of the `+0x8` sub-objec... | I |
| `0x70009a4c44` | locks `+0xe8` mutex, sets vtable, calls `f_700093ef10` and `f_70009a5038` | I |
| `0x70009a4fdc` | locks `+0xe8`, calls `f_700093ef10` when callback `+0xc8` set | I |
| `0x70009a5038` | checks pointers `+0x68` and `+0x30`, calls `f_7001535b40`, virtual dispatch | I |
| `0x70009a51a8` | forwarding thunk: stores the vtable at `+0x360` into `x0` and tail-calls slot 1 of the `+0x8` sub-objec... | I |
| `0x70009a51d0` | forwarding thunk: stores the vtable at `+0x320` into `x0` and tail-calls slot 1 of the `+0x8` sub-objec... | I |
| `0x70009a51f8` | forwarding thunk: stores the vtable at `+0x2e0` into `x0` and tail-calls slot 1 of the `+0x8` sub-objec... | I |
| `0x70009a5220` | calls `f_70009a4c44` then destructor `f_7001541118` | I |
| `0x70009a524c` | CNetPlayer frame update: takes the lock at `+0xe8`, updates the `+0xc8` connection object, then tail-... | I |
| `0x70009a52fc` | CNetPlayer::Update state machine: switches on the state at `+0x1c` (0..6) into the connect, wait an... | C |
| `0x70009a54b4` | resolves player id `+0x18` via `f_7001524610`, calls `f_70009f8af0` | I |
| `0x70009a55a8` | sends the `SessionHeartbeat` event with `event_type`, `seconds_since_last_input`, `sp-int` and... | C |
| `0x70009a58fc` | locks `+0xe8`, updates `+0xc8` via `f_700093f5d8`, then `f_70009b27e8` | I |
| `0x70009a5954` | CNetPlayer::`ForceDisconnect`: logs the force-disconnect line, clears the `+0xe8` lock and destroys t... | C |
| `0x70009a59f4` | reads `+0xc0` subobject, tests field `+0xc`, tail-calls `f_70009b2a60` | I |
| `0x70009a5a08` | returns whether `+0x58` byte of `+0xc0` subobject is nonzero | I |
| `0x70009a5a2c` | calls `f_70009b2a4c` on `+0xc0` and returns inverted result | I |
| `0x70009a5a50` | when state `+0x1c` equals 6, calls `f_7001536230` on `+0x30` | I |
| `0x70009a5aac` | when `+0x30` set and `+0x1c` not 6, allocates and calls `f_70009eb2b0` | I |
| `0x70009a5c0c` | resolves session `+0xee0`, calls `f_7001525e80` with id `+0x18` | I |
| `0x70009a5c74` | if `+0x78` and `+0x30` set, calls `f_7001535b40` | I |
| `0x70009a5cc0` | locks `+0xe8`, resets random pool seeds via `f_700093eae4` | I |
| `0x70009a5d3c` | locks `+0xe8`, calls `f_700093e624` and seed setter `f_700093ed1c` | I |
| `0x70009a5dc4` | stores id `+0x158`, assigns string `+0x160`, sets flag `+0x178` | I |
| `0x70009a5e08` | resolves session `+0xee0`, calls `f_7001524610` with id `+0x18` | I |
| `0x70009a5e60` | resolves session `+0xee0`, calls `f_700151fcc0` with id `+0x18` | I |
| `0x70009a5eb0` | resolves player id `+0x18`, calls `f_70015277ec` and `f_70015274e8` | I |
| `0x70009a5f0c` | sends the `player.get_friend_list` request and logs the `FRIEND` LIST request line with its sent-... | C |
| `0x70009a60c0` | parses the friend-list service `response` (`Friends`, `FriendEntry`, `AcctId`, `Username`) into t... | C |
| `0x70009a65a0` | walks a vector of 12-byte friend entries (stride via `0xcccccccccccccccd`) and calls `f_70009a66d0` f... | I |
| `0x70009a66d0` | friend list walk: calls `f_70009a89cc` then `f_70009a8ba0` | I |
| `0x70009a6718` | constructor sets vtable from global `+0x1f0`, tests `+0x38` flag | I |
| `0x70009a67c0` | constructor from global `+0x1f8`, initialises fields including `+0xc8` | I |
| `0x70009a6960` | sends the `player.get_block_list` request with the `platform_blocks` array and logs the `BLOCK` L... | C |
| `0x70009a6c6c` | empty function, 5 lines / 4 bytes: sits after the block-list requester `f_70009a6960`, which is its... | I |
| `0x70009a6c70` | resolves `+0x408` table entry for id `+0x18`, virtual call `+0xd0` | I |
| `0x70009a6ca0` | resolves session `+0xee0`, calls `f_700151fce0`, returns 0 | I |
| `0x70009a6cf0` | resolves session `+0xee0`, calls `f_700151fce8`, returns 0 | I |
| `0x70009a6d40` | looks up id `+0x18`, returns [`+0xc0`]`+0x68` after `f_700151fce8` | I |
| `0x70009a6de4` | returns the pointer at `+0x68` of the object reached through the `+0xc0` field of `x0`; 64 callers read it | I |
| `0x70009a6df0` | if table `+0x408` present, resolves id `+0x18` via `f_7001524610` | I |
| `0x70009a6e30` | stores `x1` at [`+0xc0`]`+0x68`, returns bit 5 of nested `+0x70` byte | I |
| `0x70009a6e3c` | returns the address of the `+0x78` member inside the object reached through the `+0xc0` field of `x0` | I |
| `0x70009a6e48` | returns bit 5 of the flag byte at `+0x70` inside the object reached through the `+0xc0` field of `x0` | I |
| `0x70009a6e58` | on `+0xc0` subobject calls `f_70009b2a54`, `f_70009b8cd8`, `CrossPlay` check | C |
| `0x70009a6ec0` | one-time init guarded by `__cxa_guard_acquire` around `+0xf98` | C |
| `0x70009a6f6c` | resolves session `+0xee0` via `f_7001524610`, returns 0 if absent | I |
| `0x70009a6fb0` | wrapper returning table `+0x408` value for id `+0x18` | I |
| `0x70009a6ff0` | wrapper returning entitlements entry for id `+0x18` via `f_7001524610` | I |
| `0x70009a7030` | wrapper returning chat table entry for id `+0x18` | I |
| `0x70009a7070` | wrapper returning store session entry for id `+0x18` | I |
| `0x70009a70b0` | wrapper returning `+0x408` table entry for id `+0x18` | I |
| `0x70009a70f0` | wrapper returning table `+0x408` entry, fallback zero | I |
| `0x70009a7130` | wrapper returning table `+0x408` entry for id `+0x18` | I |
| `0x70009a7170` | wrapper returning table `+0x408` entry for id `+0x18` | I |
| `0x70009a71b0` | resolves id `+0x18` then long processing ending in virtual dispatch | I |
| `0x70009a71ec` | CNetPlayer::`ConnectConductorSession`: formats the conductor server address from the `+0x28` object a... | C |
| `0x70009a7340` | CNetPlayer::`UpdateWaitConductorConnect`: compares elapsed time since `+0x38` against `0x7531` and repo... | C |
| `0x70009a7454` | CNetPlayer::`ConnectServiceSession`: resolves the service server from the `+0x28` object and opens th... | C |
| `0x70009a7754` | CNetPlayer::`UpdateWaitServiceConnect`: times out the wait for the service connection after `0x7531`... | C |
| `0x70009a7800` | net-event handler: if bit 0 of `x4` is set it calls `f_70009b29b0` on the object at `+0xc0`, then tests... | C |
| `0x70009a789c` | adjustor thunk: stores the vtable at `+0x420` into `x0` and tail-jumps to the `+0x8` virtual of the obj... | I |
| `0x70009a78c4` | forwards `+0xc0` subobject to `f_70009b29b0` | I |
| `0x70009a78cc` | copies 16 bytes from `+0x140` to out`+0x8`, reads session | I |
| `0x70009a78e0` | parses the `Blocks` array of a block-list `response`, logging "`BLOCK LIST: START PROCESSING`" be... | C |
| `0x70009a7a50` | walks block list vector, calls CNetPlayer `CreateAccount` `f_70009a7b60` | C |
| `0x70009a7b60` | `CreateAccount` event: forwards `+0xc0` to `f_70009b333c` when `+0x28` is set, else logs the null-paramet... | C |
| `0x70009a7b80` | forwards `+0xc0` subobject to `f_70009b3508` | I |
| `0x70009a7b88` | returns [`+0xc0`]`+0x50` pointer, null when absent | I |
| `0x70009a7ba0` | parses a `squad`-list `response` (`teams_info`, `my_squad`, `squads`, `squad`, `name`) into the s... | C |
| `0x70009a819c` | deleting destructor: releases the `+0x8` sub-object's virtual, installs the vtable at `+0x168`, then... | I |
| `0x70009a81e0` | second deleting destructor for the same `+0x168` vtable class; frees through `f_70005b19d0` after the... | I |
| `0x70009a8224` | deleting destructor installing the vtable at `+0x1a8`, releasing the `+0x8` sub-object, then tail-cal... | I |
| `0x70009a8268` | duplicate deleting destructor of `f_70009a8224`: same `+0x1a8` vtable install and free tail | I |
| `0x70009a82ac` | deleting destructor: installs the `+0x170` vtable, runs the `+0x8` sub-object's virtual, then frees v... | I |
| `0x70009a82f0` | duplicate of `f_70009a82ac`: same `+0x170` vtable install and free tail | I |
| `0x70009a8334` | deleting destructor for the class whose vtable sits at `+0xce0`; releases the `+0x8` object then tail... | I |
| `0x70009a8378` | second copy of the `+0xce0` deleting destructor, free tail through `f_70005b19d0` | I |
| `0x70009a83bc` | constructor variant: vtable from `+0x1f0`, tests `+0x38` flag | I |
| `0x70009a846c` | calls `f_70009a67c0` then destructor `f_7001541118` | I |
| `0x70009a8498` | deleting destructor installing the `+0x230` vtable, releasing the `+0x8` sub-object, tail-calling free | I |
| `0x70009a84dc` | duplicate of `f_70009a8498` (same `+0x230` vtable install and free tail) | I |
| `0x70009a8520` | vtable `0x700219c440` slot 1: saves `x0` and calls `f_7001541118`, the base-class teardown | I |
| `0x70009a8544` | virtual thunk: rebases this to the `+0x8` sub-object using the `+0x18` offset word and tail-jumps thr... | I |
| `0x70009a8560` | slot 3 factory: operator new `0x20` bytes, installs the `+0x440` vtable and copies `+0x8` and the `+0x10`... | I |
| `0x70009a85a4` | slot 4 equality: compares the `+0x8` pointers and the `+0x10`/`+0x18` pair of two objects, returning 1... | I |
| `0x70009a85e4` | vtable `0x700219c478` slot 1: base destructor lane calling `f_7001541118` | I |
| `0x70009a8608` | virtual thunk for `0x700219c478`: rebases to the `+0x8` sub-object and tail-jumps through vtable entr... | I |
| `0x70009a8624` | slot 3 factory for `0x700219c478`: allocates `0x20` bytes and builds a node with the `+0x478` vtable | I |
| `0x70009a8668` | slot 4 equality compare of the `+0x8` pointer and `+0x10`/`+0x18` pair for `0x700219c478` objects | I |
| `0x70009a86a8` | vtable `0x700219c4b0` slot 1 destructor: calls `f_7001541118` | I |
| `0x70009a86cc` | virtual thunk: tail-jumps through vtable entry `x3` of the sub-object at `x0+0x8` | I |
| `0x70009a86e8` | slot 3 factory: `0x20`-byte node with the `+0x4b0` vtable, copies the `+0x8` pointer and `+0x10` pair | I |
| `0x70009a872c` | slot 4 equality predicate comparing `+0x8` pointers and the `+0x10` words of two `0x700219c4b0` objects | I |
| `0x70009a876c` | vtable `0x700219c4e8` slot 1: base destructor through `f_7001541118` | I |
| `0x70009a8790` | adjustor thunk for `0x700219c4e8`, dispatching through the `x2` vtable slot of the `+0x8` sub-object | I |
| `0x70009a87ac` | slot 3 factory: allocates `0x20` bytes, installs the `+0x4e8` vtable, copies three words | I |
| `0x70009a87f0` | slot 4 equality: compares `+0x8` and the `+0x10` pair of two `0x700219c4e8` objects | I |
| `0x70009a8830` | vtable `0x700219c520` slot 1: destructor forwarding to `f_7001541118` | I |
| `0x70009a8854` | virtual thunk for `0x700219c520`: rebases to `+0x8` and tail-jumps through vtable slot `x2` | I |
| `0x70009a8870` | slot 3 factory: `0x20`-byte node with the `+0x520` vtable and a copy of the source's `+0x8`/`+0x10` fields | I |
| `0x70009a88b4` | slot 4 equality compare for `0x700219c520` objects (`+0x8` pointer plus the `+0x10` pair) | I |
| `0x70009a88f4` | vtable `0x700219c558` slot 1 destructor calling `f_7001541118` | I |
| `0x70009a8918` | virtual thunk of `0x700219c558`: tail-jump through slot `x2` of the `+0x8` sub-object's vtable | I |
| `0x70009a8934` | slot 3 factory: operator new `0x20` with the `+0x558` vtable and copied `+0x8`/`+0x10` fields | I |
| `0x70009a8978` | slot 4 equality predicate for `0x700219c558` objects | I |
| `0x70009a89b8` | `std::vector` range-check helper: indexes the `vector` at `+0x4c0` through `f_700000e650`, then continu... | C |
| `0x70009a89cc` | resizes string and vector with memmove, sets vtable `+0x1f0` | I |
| `0x70009a8ba0` | rebuilds the container at `x0` with magic-multiply stride math, releasing old nodes via `f_700154104`... | I |
| `0x70009a8d00` | deleting destructor: releases subobject via `f_7001541118` | I |
| `0x70009a8d24` | slot 2 factory of `0x700219c590`: allocates `0x20` bytes, vtable `+0x590`, copies `+0x8` and the `+0x10` pair | I |
| `0x70009a8d68` | virtual thunk: rebases to the `+0x8` sub-object, masks `x4` to one bit and tail-jumps through slot `x5` | I |
| `0x70009a8d88` | slot 4 equality compare for `0x700219c590` objects (`+0x8` pointer and `+0x10` pair) | I |
| `0x70009a8dc8` | vtable `0x700219c5c8` slot 1 destructor via `f_7001541118` | I |
| `0x70009a8dec` | virtual thunk: tail-jump through vtable slot `x1` of the object at `x0+0x8` | I |
| `0x70009a8e08` | slot 3 factory: `0x20`-byte node with the `+0x5c8` vtable copying the source's `+0x8`/`+0x10` fields | I |
| `0x70009a8e4c` | slot 4 equality test for `0x700219c5c8` objects | I |
| `0x70009a8e8c` | vtable `0x700219c600` slot 1: destructor calling `f_7001541118` | I |
| `0x70009a8eb0` | virtual thunk of `0x700219c600` through slot `x2` | I |
| `0x70009a8ecc` | slot 3 factory: allocates a `0x20`-byte node with the `+0x600` vtable | I |
| `0x70009a8f10` | slot 4 equality predicate for `0x700219c600` objects | I |
| `0x70009a8f50` | copies record using memmove and basic_string, tail `f_70009a922c` | I |
| `0x70009a922c` | `std::vector` range-check helper for the container at `+0x4c0`, tail-continuing at `f_70009a9240` | C |
| `0x70009a9240` | constructor zeroes `+0x40`/`+0x50`, sets vtable from `+0x628` | I |
| `0x70009a9280` | constructor sets vtable from `+0xd38` and reads `+0x40` | I |
| `0x70009a932c` | chat-class constructor lane: runs `f_70009a9280` on the base then calls `f_7001541118`; 2 trap sites | I |
| `0x70009a9360` | tail-calls `f_70014f13c0` over `+0x40` range with vtable `+0xd58` | I |
| `0x70009a94c8` | forwards the `+0xd40`/`+0xd48` and `+0xd50`/`+0xd58` field pairs to `f_70014f13c0` | I |
| `0x70009a9518` | allocates `0x20` bytes then calls `f_70014dda10` | I |
| `0x70009a9544` | allocates `0x28` bytes then calls `f_70014de028` | I |
| `0x70009a9570` | queue sender: if the object at `+0x38` passes `f_7001536230`, drives `f_70014dd780` and forwards to f_7... | I |
| `0x70009a95e8` | variant sender: `f_70014dd780`, an indirect virtual call, then `f_7001530fb0` and `f_70008f5de8`; 3 tra... | I |
| `0x70009a9660` | drains the queue between the `+0x40` head and tail, sending each entry through `f_7001530fb0` | I |
| `0x70009a96d8` | compares a virtual-call result with the 32-bit field at `+0x8cc`, then rebuilds the list via f_7000... | I |
| `0x70009a97b4` | reads `+0x10` vtable and calls `f_70014de360`, `f_70008f5de8` | I |
| `0x70009a9828` | builds request string: `f_70014ddc70` then `f_7001530fb0` with `+0x20` | I |
| `0x70009a9920` | copies third-argument record via memmove and basic_string | I |
| `0x70009a9aa4` | range-check helper for the `std::vector` at `+0x4c0`; no tail call, 2 trap sites | C |
| `0x70009a9ac0` | rebuilds the container at `x0` with the magic-multiply stride, then tail-continues at `f_70009a9c8c` | I |
| `0x70009a9c8c` | vector bounds helper for the `+0x4c0` container, tail-calling `f_70009a9ca0` | C |
| `0x70009a9ca0` | zeroes `+0x8`/`+0x20`, stores pair `+0x10`, calls `f_70009a9360` | I |
| `0x70009a9d00` | FDI proxy response handler: on a server error it logs and skips the callback; memmove-copies the... | C |
| `0x70009aa190` | builds the `get_batting_percentiles` query with h_user_id/env/is_online/item_id/game_year and sen... | C |
| `0x70009aa650` | builds and sends the `get_pitching_percentiles` query with the same h_user_id/env/item_id/game_ye... | C |
| `0x70009aab10` | reads the batting percentile response fields (average, OBP, slugging, OPS, HR) into the caller's... | C |
| `0x70009ab050` | reads the pitching percentile response fields (ERA, WHIP, K/9, BB/9, games, innings pitched) into... | C |
| `0x70009ab420` | issues the `get_LiveGameStats` request after `f_70009b69f8` builds the URL; 3 callers in the live-g... | C |
| `0x70009ab5c0` | parses a `Games` entry: away/home team and pitcher names plus `away_pitcher_num` | C |
| `0x70009ab970` | fires the 20/45/60/90/120-minute play-session survey triggers from a minute counter | C |
| `0x70009abaf0` | zeroes a three-word triple at `+0x0`/`+0x8`/`+0x10` through `x8`; 1 trap site | I |
| `0x70009abb00` | builds the `get_showInGameSurvey` query (h_user_id, survey_type) and requests the in-game survey | C |
| `0x70009abd40` | telemetry survey: checks `f_70009ac428` then calls `f_70009ac46c` | C |
| `0x70009abe7c` | returns [`+0x98`] of the session object from `f_70009b69f8` | I |
| `0x70009abe98` | FDI-proxy constructor: installs the vtable at `+0xfd0` and tail-calls `f_70009abef8` with the `+0x20` o... | I |
| `0x70009abeb8` | slot 1 of the FDI-proxy table: same `+0xfd0` vtable install and `f_70009abef8`, then base cleanup f_7... | I |
| `0x70009abef8` | recursive tree walk over `+0x0`/`+0x8` writing double 32.0 | I |
| `0x70009abf50` | vector check on `+0x4c0` that tail-continues at `f_70009abf64` | C |
| `0x70009abf64` | second `vector` check on the `+0x4c0` container, tail-calling `f_70009abf78` | C |
| `0x70009abf78` | leaf `vector` check on `+0x4c0` with no tail call; 1 trap site | C |
| `0x70009abf90` | initialises the display block at `+0xfd8` with constant vectors (pairs stored at `+0x40` and `+0x60`),... | I |
| `0x70009ac0c0` | constructor sets vtable from `+0x7a0`, calls `f_70008a8954`, reads `+0xa80` | I |
| `0x70009ac138` | logs "`Got user survey selection: %d`" and stores `survey_id`/`survey_response`, marking... | C |
| `0x70009ac428` | getter returning the pointer at `+0x98` of the object reached through `x8` | I |
| `0x70009ac438` | reads bytes `+0x5d8`/`+0x5d9` of object from `f_70008dc780` | I |
| `0x70009ac46c` | string helper: compares tagged length at `+0x0`/`+0x8` with 0xb | I |
| `0x70009ac514` | allocates byte array via operator new[], memmove, calls `f_70008a78ac` | I |
| `0x70009aca00` | switches on `x1` value and calls survey sender `f_70009abb00` | I |
| `0x70009acad8` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x70009acadc` | deleting destructor: calls `f_7001541118` then free | I |
| `0x70009acb00` | vtable `0x700219c6f8` slot 1: destructor that tail-calls operator delete (`f_70005b19d0`) | I |
| `0x70009acb04` | virtual thunk: rebases this to the object at `+0x10` through its `+0x20` offset word, tail-jump throu... | I |
| `0x70009acb20` | sets vtable from `+0x710` and writes 16-bit field `+0x110` | I |
| `0x70009acbc0` | constructor sets vtable then walks `+0x100` tree calling three helpers | I |
| `0x70009acd98` | installs the vtable at `+0x7b8` and tail-jumps to the `+0x8` virtual of the object at `x0+0x8` | I |
| `0x70009acdc0` | `SeasonController` constructor lane: calls the base constructor `f_70009acbc0` then `f_7001541118` | C |
| `0x70009acdec` | returns `x0+0x71d`, the address of the object's embedded "`SeasonController`" name | C |
| `0x70009acdf8` | returns the constant `0x71` (113); a class-id or kind accessor | I |
| `0x70009ace00` | checks container empty then tail-calls `f_70009ae960` | I |
| `0x70009ace70` | slot 4 forwarder that tail-calls `f_70014fd490` with the object unchanged | I |
| `0x70009ace78` | if `+0x38` is valid, drives the season request queue through `f_70014f8f88`/`f_70014f8fac` and `f_70008f`... | I |
| `0x70009acf1c` | empty function, 5 lines: prologue and return only (vtable slot 6 of the `SeasonController` table) | I |
| `0x70009acf20` | slot 7 queue walk: `f_70014f8f88`, a virtual call, `f_70014f8fac` and `f_70008f5de8`, with no `+0x38` guard | I |
| `0x70009acfb4` | unreachable trap stub, 7 lines with 2 `rt_udf` sites and no operations | I |
| `0x70009acfc0` | season response handler: compares the result code and logs start/abandon completion, then tails f... | C |
| `0x70009ad6f0` | processes season-abandon record: memset, calls `f_70009aeac0` and `f_70009b0470` | I |
| `0x70009adb10` | logs the scout completion for a season area, taking the result from the `+0x8`/`+0x10` fields | C |
| `0x70009adc20` | logs the scout completion with area, location and idx byte fields, then calls `f_70008f6810` | C |
| `0x70009addc0` | finds map entry keyed by `+0xc` and clears its `+0x30` | I |
| `0x70009ade40` | finds map entry keyed by `+0xc` and clears its `+0x60` | I |
| `0x70009adf00` | walks map at `+0x70` matching key `+0xc`, updates entry | I |
| `0x70009ae000` | walks map keyed by `+0xc` and calls `f_70008f6810` | I |
| `0x70009ae180` | walks map keyed by `+0xc`, updates entry fields | I |
| `0x70009ae280` | walks map keyed by `+0xc`, calls `f_70008f6810` with entry | I |
| `0x70009ae400` | iterates vector `+0x50` unless empty | I |
| `0x70009ae470` | walks tree at `+0xf8` via `f_70009b1504`, calls `f_70014fc88c` | I |
| `0x70009ae540` | walks `+0x100` tree calling `f_70009b1570`, `f_70009b17b0`, `f_70009b0000` | I |
| `0x70009ae800` | iterates vector `+0x50` when non-empty | I |
| `0x70009ae870` | finds entry by key `+0x10`, tail-calls `f_70009aeac0` with `+0x28` | I |
| `0x70009ae8d0` | finds map entry keyed by `+0x8` and clears its `+0x30` | I |
| `0x70009ae960` | finds entry keyed by `+0x8`, calls `f_70009b1990` and `f_70008f6810` | I |
| `0x70009aeac0` | copies fields `+0x70`/`+0x74` into new record, calls `f_70009aef90` | I |
| `0x70009aebe0` | compares pointer `+0xa8` with `+0xb0` and walks children | I |
| `0x70009aef90` | copies node fields then calls `f_70009b0710`, `f_70009b0e10`, `f_70009b10b0` | I |
| `0x70009af0b4` | copies pointer to `+0x80`, calls `f_70009b1d60` on `+0x88` | I |
| `0x70009af150` | deleting destructor: installs the `+0xf0` vtable, releases the `+0x8` sub-object, tail-calls free | I |
| `0x70009af194` | duplicate deleting destructor for the `+0xf0` vtable with 2 trap sites; free tail through `f_70005b19d0` | I |
| `0x70009af1e0` | rebuilds the container at `x0` (vector `+0x0`..`+0x10`) with `f_700154104c`/10b4 and the `+0x4c0` bounds he... | I |
| `0x70009af5f0` | leaf `vector` bounds check on the `+0x4c0` container; 3 trap sites, no tail call | C |
| `0x70009af610` | inserts `x3` into the array at `+0x0`/`+0x10` whose element count comes from the byte span >> 4 | I |
| `0x70009af8a4` | vector bounds helper for the `+0x4c0` container used by the container walkers; 2 trap sites | C |
| `0x70009af8c0` | calls `f_70009afa00`, reads vtable `+0x2a0`, size `0x1b8` | I |
| `0x70009afa00` | copies vector of records with memmove and basic_string | I |
| `0x70009afe20` | walks and erases vector elements calling `f_70009affb8`, `f_70009affa4` | I |
| `0x70009affa4` | vector check tail-continuing at `f_70009affb8`; 3 callers | C |
| `0x70009affb8` | vector check tail-continuing at `f_70009affcc`; 6 callers | C |
| `0x70009affcc` | vector check tail-continuing at `f_70009affe0`; 4 callers | C |
| `0x70009affe0` | terminal `vector` check on the `+0x4c0` container; 3 trap sites, no tail call | C |
| `0x70009b0000` | inserts vector element via `f_70009af5f0`/`f_70009af8a4` when `x3` set | I |
| `0x70009b0150` | matches object `+0x98` against `+0xa0` and walks result | I |
| `0x70009b0470` | constructor: vtable from `+0x2a8`, copies `+0xf8` and `+0x280` | I |
| `0x70009b0710` | copies tree from `+0x10` then calls `f_70009b0b70` and vectors | I |
| `0x70009b0b70` | copies collection from `+0x10` using `f_70009affb8` | I |
| `0x70009b0e10` | copies collection from `+0x10` calling `f_70009affcc` | I |
| `0x70009b10b0` | walks and rebuilds the container at `x0`, calling `f_70009af1e0` and `f_70009b0000`, then the `+0x4c0` bo... | I |
| `0x70009b140c` | recursively walks `+0x0`/`+0x8` children calling `f_70009b0150` and `f_70009b0470` | I |
| `0x70009b14ac` | recursive tree walk over `+0x0`/`+0x8` children, calls `f_70015410b4` | I |
| `0x70009b1504` | recursive tree walk calling `f_70009aebe0` at each node | I |
| `0x70009b1570` | compares key `LD32[x1]` with node pointer `+0x8` | I |
| `0x70009b17b0` | copies container via `f_70009b0000` then vector insert `f_70009affe0` | I |
| `0x70009b1990` | copies collection from `+0x8`, calls `f_70014fffc4` and vector helpers | I |
| `0x70009b1c7c` | vector check on `+0x4c0` tail-continuing at `f_70009b1c90` | C |
| `0x70009b1c90` | deleting destructor thunk calling `f_7001541118` | I |
| `0x70009b1cb4` | virtual thunk of `0x700219c7d8` through slot `x4` of the `+0x8` sub-object | I |
| `0x70009b1cd0` | slot 3 factory: `0x20`-byte node with the `+0x7d8` vtable and copied `+0x8`/`+0x10` fields | I |
| `0x70009b1d14` | slot 4 equality compare for `0x700219c7d8` objects; 3 trap sites | I |
| `0x70009b1d60` | copies record from `+0x10` with memmove and basic_string | I |
| `0x70009b21a0` | builds an `XBLWEB` request object: vtable at `+0x10`, id at `+0x8`, URL copied with strlen/memmove | I |
| `0x70009b2364` | constructor sets vtable from `+0xcc8`, calls `f_70009b23ec` | I |
| `0x70009b23ec` | updates auth object: `f_7001535b40` when `+0x50`/`+0x30` set | I |
| `0x70009b2480` | calls `f_70009b2364` then destructor `f_7001541118` | I |
| `0x70009b24ac` | calls `f_70009b24d0` then tail-calls auth `SetState` `f_70009b25b8` | C |
| `0x70009b24d0` | CNetPlayerAuth::`SetState`: maps the auth state to its name and logs the `%s` => `%s` transition | C |
| `0x70009b25b8` | auth state-machine step: 14-way jump on the state at `+0xc`, running the idle handler that connects... | C |
| `0x70009b27e8` | forwards `+0x30` pointer to `f_7001536304` when set | I |
| `0x70009b27f8` | auth-state switch for `kAuthWaitSessionConnect`/`kAuthSessionConnected`(±Mobile) that clears the... | C |
| `0x70009b2914` | auth-state name lookup over the 14-entry table at `+0x858`, reporting "`unhandled state`" out of range | C |
| `0x70009b29b0` | reset: clears `+0x48`, calls `f_70014bdbb8` and `f_70008f99a0` | I |
| `0x70009b2a4c` | forwards `+0xf0` pointer to `f_7001531280` | I |
| `0x70009b2a54` | sets the flag byte at `+0x59` to 1 | I |
| `0x70009b2a60` | checks pointer `+0x50` then sets flag byte `+0x58` | I |
| `0x70009b2a9c` | auth `UpdateIdle`: waits `0x3c` ticks on the timer at `+0xf0` and connects to the authentication server | C |
| `0x70009b2c24` | `SetState` transition handler: measures elapsed time against the `+0x48` stamp and runs cleanup or se... | C |
| `0x70009b2e98` | `OnAuthComplete`: logs the mode and auth state (or registration complete) and drives the state machine | C |
| `0x70009b32fc` | if `+0x8` flag and `+0x18` set, walks `+0x958` table | I |
| `0x70009b333c` | account-creation state machine: switches on the auth state and calls CPluginAuth::`RegisterAccount` | C |
| `0x70009b3508` | login state machine: walks the auth states and calls CPluginAuth::Login, reporting a disconnected... | C |
| `0x70009b36cc` | stores `x1` into the 32-bit field at `+0xf8` (setter); 6 callers | I |
| `0x70009b36d4` | auth event handler: resolves the state name from the `+0x858` table and logs the `SetState` transition | C |
| `0x70009b3754` | returns the 32-bit field at `+0x220` of the object pointed to by `+0x50` | I |
| `0x70009b3760` | reads user name at `+0x228`, calls `RecoverMLBTSUsername` `f_70009b3814` | C |
| `0x70009b3814` | `RecoverMLBTSUsername` request: checks the session at `+0x30`/`+0x50` and calls the plugin's recover-us... | C |
| `0x70009b3920` | `ResetMLBTSPassword` request: validates the session then calls the plugin's password-reset API | C |
| `0x70009b3a2c` | `ChangePassword` request: validates the session then calls the plugin's change-password API | C |
| `0x70009b3b4c` | vtable `0x700219c830` slot 1 destructor calling `f_7001541118` | I |
| `0x70009b3b70` | virtual thunk of `0x700219c830` through slot `x1` of the `+0x8` sub-object | I |
| `0x70009b3b8c` | slot 3 factory: `0x20`-byte node with the `+0x830` vtable | I |
| `0x70009b3bd0` | slot 4 equality predicate for `0x700219c830` objects | I |
| `0x70009b3c10` | parses server config strings, calls `f_70009b3d20` and `f_70009b3f50` | I |
| `0x70009b3d20` | allocates `0x20` bytes, builds vector `f_70009b5194`, tail `f_70009b49d0` | I |
| `0x70009b3e50` | dispatches a connection result code in `x2` (0, 1, 6): on failure it `ForceDisconnects`, then tails f... | I |
| `0x70009b3f50` | allocates `0x20` bytes, builds vector `f_70009b526c`, tail `f_7001524700` | I |
| `0x70009b4080` | releases the connection object at `+0x30` (virtual teardown, clears the field) and tail-calls f_700... | I |
| `0x70009b4160` | constructor: vtable from `+0x2d0`, memmoves array, calls `f_70009b5078` | I |
| `0x70009b43ac` | calls `f_70009b4160` then destructor `f_7001541118` | I |
| `0x70009b43e0` | if container non-empty, walks and calls `f_70009a524c` | I |
| `0x70009b4460` | if container non-empty, walks and calls `f_70009a58fc` | I |
| `0x70009b44e0` | finds map entry keyed by `x1` and returns its `+0x28` | I |
| `0x70009b4530` | resolves global session via `f_70015246ac` and returns its `+0x28` | I |
| `0x70009b45d0` | walks container `+0x68` to `+0x70` and calls `f_70009a5dc4` | I |
| `0x70009b465c` | stores timestamp from `+0x80` subobject into `+0x90` | I |
| `0x70009b4684` | returns whether 30000 ms elapsed since `+0x90` timestamp | I |
| `0x70009b46c0` | creates session object via `f_70009a40c4` and registers `f_70009b81f0` | I |
| `0x70009b49d0` | resolves session `+0xee0` via `f_70015246ac`, calls `f_70000571c0` | I |
| `0x70009b4b2c` | if `+0x30` and byte `+0x98` set, virtual call `+0x10` | I |
| `0x70009b4b58` | if `+0x40` and `+0x98` set, virtual call, else `f_7001524700` | I |
| `0x70009b4b84` | forwards to the `+0x10` virtual of the object at `+0xa8`; no-op when that pointer is null | I |
| `0x70009b4b9c` | sets the byte at `+0x98` then calls the `+0x10` virtual of the object at `+0x50` | I |
| `0x70009b4bc0` | network burndown teardown: virtual-destroys the `+0x30` connection, clears it, then tail-calls f_70... | I |
| `0x70009b4ca0` | walks container and accumulates via `f_7000a1be40` | I |
| `0x70009b4d40` | walks container `+0x68` to `+0x70` calling `f_7000a1c4a8` | I |
| `0x70009b4db8` | installs the vtable at `+0x918` and tail-jumps to the `+0x8` virtual of the `+0x8` object | I |
| `0x70009b4de0` | builds a purchase-service-token request node: operator new `0x20`, copies the token string, vtable... | I |
| `0x70009b4f7c` | calls `f_70009b7c80`, virtual `+0x100`, then msstore update `f_700097c460` | C |
| `0x70009b4ff0` | deleting destructor: installs the `+0x350` vtable, releases the `+0x8` object, tail-calls free | I |
| `0x70009b5034` | duplicate of the `+0x350` deleting destructor with the same free tail | I |
| `0x70009b5078` | recursive free of tree nodes then tail `f_70009b51a8` | I |
| `0x70009b50d0` | vtable `0x700219c938` slot 1: base destructor via `f_7001541118` | I |
| `0x70009b50f4` | virtual thunk of `0x700219c938` through slot `x3` | I |
| `0x70009b5110` | slot 3 factory: `0x20`-byte node with the `+0x938` vtable | I |
| `0x70009b5154` | slot 4 equality compare for `0x700219c938` objects | I |
| `0x70009b5194` | vector check on `+0x4c0` tail-continuing at `f_70009b51a8`; 7 callers | C |
| `0x70009b51a8` | deleting destructor thunk calling `f_7001541118` | I |
| `0x70009b51cc` | virtual thunk of `0x700219c970` through slot `x1` | I |
| `0x70009b51e8` | slot 3 factory: `0x20`-byte node with the `+0x970` vtable | I |
| `0x70009b522c` | slot 4 equality predicate for `0x700219c970` objects | I |
| `0x70009b526c` | vector check on `+0x4c0` tail-continuing at `f_70009b5280` | C |
| `0x70009b5280` | deleting destructor thunk clearing `+0x30`/`+0x3d`/`+0x68` | I |
| `0x70009b52a4` | virtual thunk of `0x700219c9a8` through slot `x2` | I |
| `0x70009b52c0` | slot 3 factory: `0x20`-byte node carrying the `+0x9a8` vtable | I |
| `0x70009b5304` | slot 4 equality compare for `0x700219c9a8` objects | I |
| `0x70009b5344` | vtable `0x700219c9e0` slot 1 destructor calling `f_7001541118` | I |
| `0x70009b5368` | virtual thunk of `0x700219c9e0` through slot `x2` | I |
| `0x70009b5384` | slot 3 factory: allocates a `0x20`-byte node with the `+0x9e0` vtable | I |
| `0x70009b53c8` | slot 4 equality predicate for `0x700219c9e0` objects | I |
| `0x70009b5408` | vtable `0x700219ca18` slot 1: destructor via `f_7001541118` | I |
| `0x70009b542c` | virtual thunk of `0x700219ca18` through slot `x2` | I |
| `0x70009b5448` | slot 3 factory: `0x20`-byte node with the `+0xa18` vtable | I |
| `0x70009b548c` | slot 4 equality compare for `0x700219ca18` objects | I |
| `0x70009b54cc` | vtable `0x700219ca50` slot 1: destructor forwarding to `f_7001541118` | I |
| `0x70009b54f0` | virtual thunk of `0x700219ca50` through slot `x2` | I |
| `0x70009b550c` | slot 3 factory: `0x20`-byte node with the `+0xa50` vtable | I |
| `0x70009b5550` | slot 4 equality predicate for `0x700219ca50` objects | I |
| `0x70009b5590` | `CNETDOWNLOAD` constructor: state `+0x18` = 0, flag `+0x8` = 1, installs the vtable pair and zeroes the... | I |
| `0x70009b55d0` | constructor: zeroes `+0x18`, vtable from `+0x408`, calls `f_70009b6ad8` | I |
| `0x70009b567c` | resets state `+0x18` to 0, frees `+0x20`, returns state==2 | I |
| `0x70009b56e8` | vtable `0x700219cab0` slot 0: biases this by `-0x10` and tail-calls the download constructor `f_70009b`... | I |
| `0x70009b56f0` | vtable `0x700219ca88` slot 1: runs the download constructor then base cleanup `f_7001541118` | I |
| `0x70009b571c` | slot 1 of the second download table: constructor plus base cleanup on the this pointer biased by... | I |
| `0x70009b574c` | returns the download state field at `+0x18` (getter); 4 callers | I |
| `0x70009b5754` | returns 1 when the download state at `+0x18` is non-zero | I |
| `0x70009b5764` | returns 1 when the download state at `+0x18` differs from 2 | I |
| `0x70009b5774` | state machine on `+0x18` comparing 2 and 3 | I |
| `0x70009b586c` | handles state `+0x18` == 3, stores `+0x34`, reports `f_7001539c80` | I |
| `0x70009b59b8` | starts a download: logs the URL, sets the `If-None-Match` header and records the internal/externa... | C |
| `0x70009b5cdc` | sets the external download buffer (`+0x38` pointer, `+0x40` size) and logs the change | C |
| `0x70009b5cfc` | sets the internal download buffer (`+0x28` pointer, `+0x34` size) and logs the change | C |
| `0x70009b5d1c` | reads buffer `+0x38` and length `+0x40`, tail `f_70009b5dfc` | I |
| `0x70009b5df4` | returns the internal buffer's byte count at `+0x34` (getter) | I |
| `0x70009b5dfc` | download completion slot: logs the result code on error or the downloaded file size and releases... | C |
| `0x70009b6090` | slot 2 for the second download vtable: biases this by `-0x10` and tail-calls the completion handler | I |
| `0x70009b6098` | constructor sets vtable from `+0xac8` then destructor `f_7001541118` | I |
| `0x70009b60c8` | vtable `0x700219cad8` slot 0: tail-calls the server-select constructor `f_70009b643c` | I |
| `0x70009b60cc` | slot 1: constructs through `f_70009b60c8` and then runs base cleanup `f_7001541118` | I |
| `0x70009b60f8` | initialises platform layer with `nn::nifm` handles, calls `f_700151eb2c` | C |
| `0x70009b6170` | forwards object at `+0x148` to `f_700055afd0` with arg 1 | I |
| `0x70009b6190` | forwards `+0x148` to `f_700055aff0` or `f_700055afd0` by `x1` | I |
| `0x70009b61c0` | tail-calls aligned allocator `f_700055a820` (`MemAlign`) | C |
| `0x70009b61f0` | forwards `+0x148` to `f_700055b040` with flags 0 and 1 | I |
| `0x70009b620c` | allocates `0x110`-byte object, calls server.select parser `f_70009b6520` | C |
| `0x70009b6280` | returns `x0+0x4fc`, a pointer to an embedded string of the `0x700219cad8` class | I |
| `0x70009b628c` | COnline setup/teardown: clears `+0x98` and the `+0x10` pair, then rebuilds the SDK network objects | C |
| `0x70009b6410` | 5-line forwarder that tail-calls `f_70018c16b0` with the arguments unchanged | I |
| `0x70009b6414` | installs the vtable at `+0xbb8` and tail-jumps to the `+0x8` virtual of the object at `+0x8` | I |
| `0x70009b643c` | constructor: vtable from `+0x418`, calls server.select parser `f_70009b6520` | C |
| `0x70009b6520` | handles a "`server.select`" message: marks `+0x91` and parses the server list into the object at +0... | C |
| `0x70009b68f4` | vtable `0x700219cb08` slot 1: constructs via `f_70009b643c` then runs base cleanup `f_7001541118` | I |
| `0x70009b6920` | reads `+0xa0` object then `+0x70` field, returns 2 or 3 | I |
| `0x70009b69f8` | returns session object `+0x70` via `f_70009b4530`, else null | I |
| `0x70009b6a1c` | returns `+0x68` field of session resolved by `f_70009b4530` | I |
| `0x70009b6a54` | logs the network burndown message at level `0xb4` and resets the connection via `f_700152485c` | C |
| `0x70009b6ad8` | getter: returns the pointer at `+0x60` of the object reached through the `+0xa0` slot | I |
| `0x70009b6aec` | sibling getter reading `+0x68` of the same `+0xa0` object | I |
| `0x70009b6b00` | compares 128-bit value at [`+0xd0`]`+0x88` with argument | I |
| `0x70009b6bb0` | returns [`+0xa0`]`+0x58` pointer, null when absent | I |
| `0x70009b6bd0` | compares value at [`+0xd0`]`+0x88` with argument, returns flag | I |
| `0x70009b6c80` | calls `f_70009b6ce4` with `+0x50` subobject args 2 and 3 | I |
| `0x70009b6cc4` | returns [`+0xa0`]`+0x50` pointer, null when absent | I |
| `0x70009b6ce4` | copies name string under lock, calls `f_70004b9784` | I |
| `0x70009b6ee8` | sets flag `+0x10a`, updates player `+0x70` subobject `+0x30` | I |
| `0x70009b6fc8` | resume-from-suspend path: sets `+0x569`, notifies the `+0x70` object and calls `ResumeFromSuspend` | C |
| `0x70009b70a0` | under lock `+0xa0` calls `f_70008dcdf0` and `f_70009b4bc0` | I |
| `0x70009b71bc` | locks `+0xa0`, resets player via `f_70008dcdf0` and `f_70009b4bc0` | I |
| `0x70009b7210` | locks `+0xa0` and reads player object `+0x70`/`+0x30` | I |
| `0x70009b7298` | locks `+0xa0`, updates `+0x70` timestamp via `f_70009b465c` | I |
| `0x70009b73ac` | checks timeout `f_70009b4684` for session from `f_70009b4530` | I |
| `0x70009b742c` | returns `+0xc` of the session's `+0xc0` subobject | I |
| `0x70009b7454` | returns whether session state `+0x1c` equals 6 | I |
| `0x70009b7480` | compares `+0x70` field of two sessions, returns equality | I |
| `0x70009b74d4` | resolves session then calls CNetPlayer `CreateAccount` `f_70009a7b60` | C |
| `0x70009b75e0` | returns flag byte `+0x191` of the session object | I |
| `0x70009b760c` | clears flag byte `+0x191` of the session object | I |
| `0x70009b7630` | tail-calls `f_7001537ca0` on the `+0xa0` sub-object | I |
| `0x70009b7638` | tail-calls the olAtomic lock routine `f_7001537d68` on the `+0xa0` sub-object | C |
| `0x70009b7640` | parses a "`server=`" URL parameter with strncasecmp and stores the value in the `+0xd0` server list | C |
| `0x70009b7a74` | one-time guarded comparison of value at `+0xed0`/`+0x88` | C |
| `0x70009b7b50` | allocates `0x20` bytes, vector `f_70009b526c`, calls `f_70009b7c80` | I |
| `0x70009b7c80` | getter: reads `+0x10` of the object reached through the `+0xa0` slot | I |
| `0x70009b7c94` | accessor for the `+0x20` slot of the `+0xa0` object; 32 callers | I |
| `0x70009b7ca8` | second accessor for the same `+0x20` slot, used by 52 callers | I |
| `0x70009b7cbc` | returns `+0x70` field of session, resolved via `f_70009b4530` | I |
| `0x70009b7cf8` | under lock `+0xa0` creates `+0x28` via `f_70009bab84` | I |
| `0x70009b7d70` | under lock `+0xa0` releases `+0x28` via `f_70008f3b58` | I |
| `0x70009b7dec` | returns pointer `+0x28` of the `+0xa0` object or null | I |
| `0x70009b7e0c` | under lock `+0xa0` creates `+0x30` via `f_70009bac20` | I |
| `0x70009b7e84` | under lock `+0xa0` releases `+0x30` via `f_70008f3b58` | I |
| `0x70009b7f00` | returns pointer `+0x30` of the `+0xa0` object or null | I |
| `0x70009b7f20` | under lock `+0xa0` creates `+0x38` via `f_70009bacbc` | I |
| `0x70009b7f98` | under lock `+0xa0` releases `+0x38` via `f_70008f3b58` | I |
| `0x70009b8014` | returns pointer `+0x38` of the `+0xa0` object or null | I |
| `0x70009b8034` | under lock `+0xa0` resolves session and calls `f_7000938ec8` | I |
| `0x70009b8158` | reads *(this`+0xa0`), calls `f_7001537db0` on its `+0xa0` member | I |
| `0x70009b81d0` | getter: returns `LD64[*(this+0xa0)+0x40]`, else 0 | I |
| `0x70009b81f0` | getter: returns `LD64[*(this+0xa0)+0x48]`, else 0 | I |
| `0x70009b8210` | per-frame online update: `ProcessDeferredContexts` plus the deferred-context, stats and service pol... | C |
| `0x70009b8354` | getter returning `LD64[*(this+0xa0)+0x80]` with no null check | I |
| `0x70009b8370` | virtual method: reads `+0x148` and `+0xd08`, then tails `f_70009b8960` | I |
| `0x70009b8458` | connection state update: reports connecting progress and advances the `+0x50` login object | C |
| `0x70009b8960` | checks the `+0xed8` sub-object, returns `f_70009a4698` result as bool | I |
| `0x70009b8a24` | locks the mutex at `+0xb0`, tests byte `+0xd0`, returns 1 | I |
| `0x70009b8a9c` | sends the `BootStart` message carrying `build_version` (build string "`v17.0`") and returns success | C |
| `0x70009b8cd8` | getter: returns `LD64[*(this+0xa0)+0x88]`, else 0 | I |
| `0x70009b8cf8` | getter: returns `LD64[*(this+0xa0)+0x78]`, else 0 | I |
| `0x70009b8d18` | getter: returns `LD64[*(this+0xa0)+0x70]`, else 0 | I |
| `0x70009b8d38` | tails `f_70009b44e0` with the `+0x70` object and the argument | I |
| `0x70009b8d60` | calls `f_70009b4530` on the `+0x70` object, returns result | I |
| `0x70009b8d9c` | calls `f_70009b4530` on the `+0x70` object, returns result | I |
| `0x70009b8dd8` | calls `f_70009b4530` and `f_70009a5aac` on the `+0x70` object | I |
| `0x70009b8e28` | tails `f_70009a5c74` when `f_70009b4530` returns non-null | I |
| `0x70009b8e5c` | calls `f_70009b4530` on the `+0x70` object, returns its value | I |
| `0x70009b8e98` | calls `f_70009b4530` on the `+0x70` object, returns its value | I |
| `0x70009b8ed4` | getter: returns `LD64[*(this+0xa0)+0x18]`, else 0 | I |
| `0x70009b8ef4` | calls `f_70009b4530` then `f_70009a5a2c`/`f_70009a5a50`, returns 0 | I |
| `0x70009b8f4c` | locks the `+0xb0` mutex, reads `LD32[+0xd4]`, points `x1` at `+0xd8` | I |
| `0x70009b8ffc` | locks the `+0xb0` mutex then reads the word at `+0xd4` | I |
| `0x70009b90c8` | clears byte `+0x10a`, measures a string with strlen, returns bool | I |
| `0x70009b9128` | returns true when byte `+0xd0` and word `+0xd4` == 2 | I |
| `0x70009b9140` | network burndown: logs the reset to `SC_SERVER_DNS_STABLE`, reloads `stats.bin` and restarts the DN... | C |
| `0x70009b923c` | 5-line forwarder to the `BootStart` handshake `f_70009b8a9c` | I |
| `0x70009b9240` | resets state at `+0xd0`/`+0xd4`/`+0xd8` then tails `f_700055b040` | I |
| `0x70009b92a0` | indexed getter: returns the `x0`-th pointer from the table at global`+0xb28` | I |
| `0x70009b92b0` | constructor of the CNetHeap pool-buddy-1 object: sets `+0x8`/`+0x10`/`+0x18` and installs the vtable fr... | C |
| `0x70009b9364` | destructor-shaped: installs the base vtable from TLS`+0x4d0`, destroys the `+0x10` member, then tail-... | I |
| `0x70009b93c4` | calls `f_70009b9364`, then `f_7001541118` on the saved pointer | I |
| `0x70009b93f0` | forwards `LD64[this+0x10]` with flag 1 to `f_700055afd0` | I |
| `0x70009b9400` | forwards `LD64[this+0x10]` with args 0 and 1 to `f_700055b040` | I |
| `0x70009b9410` | returns a pointer into the object at `+0xc29` (name/string accessor), no load | I |
| `0x70009b941c` | deleting destructor: installs the vtable from `+0x438`, virtual-destroys the `+0x8` member, tail-call... | I |
| `0x70009b9460` | second deleting destructor with the same `+0x438` shape: re-installs the vtable, destroys `+0x8`, tai... | I |
| `0x70009b94a4` | vtable `0x700219cbd8` slot 1 stub: passes this to `f_7001541118` (delete thunk), no field writes | I |
| `0x70009b94c8` | thunk: tail-dispatches through the callable pointer stored at `+0x8` of the object | I |
| `0x70009b94d0` | clone factory: allocates `0x10` bytes, installs the vtable from TLS`+0xbc8` and copies the `+0x8` pointer | I |
| `0x70009b950c` | operator== comparing the `+0x8` pointers of two objects; returns 1 when they are equal | I |
| `0x70009b9520` | vtable `0x700219cc10` slot 1 stub: passes this to `f_7001541118`, no field writes | I |
| `0x70009b9544` | member-function-pointer adjustor thunk: this = `[x0+0x8]` plus the bias at `+0x18`, then tail dispatch | I |
| `0x70009b9560` | clone of a `0x20`-byte object: vtable from TLS`+0xc00`, copies fields `+0x8` and the `+0x10` pair | I |
| `0x70009b95a4` | operator== over two objects: matches the `+0x8` pointer and the two-word pair at `+0x10` | I |
| `0x70009b95e4` | vtable `0x700219cc48` slot 1 stub: calls `f_7001541118` on this and returns | I |
| `0x70009b9608` | adjustor thunk for a member function pointer, using the `+0x8` object and the `+0x18` bias | I |
| `0x70009b9624` | `0x20`-byte clone with the vtable from TLS`+0xc38`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009b9668` | operator== matching the `+0x8` pointer and the `+0x10` two-word value of two objects | I |
| `0x70009b96a8` | vtable `0x700219cc80` slot 1 stub: calls `f_7001541118` on this and returns | I |
| `0x70009b96cc` | adjustor thunk dispatching through the member pointer in `x1` after the `+0x8`/`+0x18` this-adjust | I |
| `0x70009b96e8` | `0x20`-byte clone with the vtable from TLS`+0xc70`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009b972c` | operator== matching the `+0x8` pointer and the `+0x10` pair (vtable `0x700219cc80` slot 4) | I |
| `0x70009b976c` | vtable `0x700219ccb8` slot 1 stub: calls `f_7001541118` on this and returns | I |
| `0x70009b9790` | adjustor thunk that also masks `x1` to its low bit before tail-dispatching through `x2` | I |
| `0x70009b97b0` | `0x20`-byte clone with the vtable from TLS`+0xca8`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009b97f4` | operator== matching the `+0x8` pointer and the `+0x10` two-word value (`0x700219ccb8` slot 4) | I |
| `0x70009b9834` | vtable `0x700219ccf0` slot 1 stub: calls `f_7001541118` on this and returns | I |
| `0x70009b9858` | adjustor thunk with the this-adjust at `+0x8`/`+0x18` and a tail dispatch through `x1` | I |
| `0x70009b9874` | `0x20`-byte clone with the vtable from TLS`+0xce0`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009b98b8` | operator== matching the `+0x8` pointer and the `+0x10` pair (`0x700219ccf0` slot 4) | I |
| `0x70009b98f8` | large virtual method: TLS pool init then `f_7000aa60e4` and `f_7000b9c5ac` | I |
| `0x70009b9db4` | initialises a small record: `+0x8`=1, `+0xc`=0, type `0x101` at `+0x20` | I |
| `0x70009b9de8` | initialises record: `+0x8`=1, packed `0x25` at `+0x10`, `0x101` at `+0x20` | I |
| `0x70009b9e20` | initialises record and stores the bytes `x1` and `x8` at `+0x20`/`+0x21` | I |
| `0x70009b9e5c` | initialises record with tag 8 at `+0x10` and `0x101` at `+0x20` | I |
| `0x70009b9e94` | initialises record with tag 0xa at `+0x10` and `0x101` at `+0x20` | I |
| `0x70009b9ed0` | initialises record with tag 1 at `+0x10` and `0x101` at `+0x20` | I |
| `0x70009b9f08` | initialises record with type offset `0xe38` and `0x101` at `+0x20` | I |
| `0x70009b9f40` | initialises record with type offset `0xe68` and `0x101` at `+0x20` | I |
| `0x70009b9f78` | initialises record with type offset `0xe98` and `0x101` at `+0x20` | I |
| `0x70009b9fb0` | initialiser: stores 7 or 8 from `x1` bit at `+0x20`/`+0x21` | I |
| `0x70009b9ff4` | initialises a record then tail-calls `f_7001c1fbe0` with size `0x4000` | I |
| `0x70009ba028` | returns the byte flag at `+0xc` of the object | I |
| `0x70009ba030` | vtable `0x700219cd28` slot 1 stub: calls `f_7001541118` on this and returns | I |
| `0x70009ba054` | vtable `0x700219cd58` slot 1 stub: calls `f_7001541118` on this (same shape as `0x70009ba030`) | I |
| `0x70009ba078` | vtable `0x700219cd88` slot 1 stub: calls `f_7001541118` on this, no field access | I |
| `0x70009ba09c` | vtable `0x700219cdb8` slot 1 stub: calls `f_7001541118` on this, no field access | I |
| `0x70009ba0c0` | vtable `0x700219cde8` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba0e4` | vtable `0x700219ce18` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba108` | vtable `0x700219ce48` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba12c` | vtable `0x700219ce78` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba150` | vtable `0x700219cea8` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba174` | vtable `0x700219ced8` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009ba198` | vtable `0x700219cf08` slot 1 stub: calls `f_7001541118`; 40-byte body with 1 trap site | I |
| `0x70009ba1c0` | strncpy of `x1` into the `0x4000`-byte field at `+0xcc` (tail call to strncpy) | C |
| `0x70009ba1e0` | twin of `0x70009ba1c0`: `0x4000`-byte strncpy into the `+0xcc` buffer, 3 trap sites | C |
| `0x70009ba200` | copies the string at `+0xcc` into the caller buffer with strncpy | C |
| `0x70009ba2a0` | copies the string at `+0xcc` into the caller buffer with strncpy | C |
| `0x70009ba340` | decodes a buffer using key helper `f_70009ba520` and alphabet `f_7001539cf0` | C |
| `0x70009ba520` | looks up the object registered for id 1 via `f_700151db2c` and returns it after seven virtual dispa... | I |
| `0x70009ba640` | decodes a buffer using key helper `f_70009ba520` and alphabet `f_7001539e10` | C |
| `0x70009ba820` | constructs a sub-object with `f_70008f321c`(0) and installs its vtable | I |
| `0x70009ba854` | vtable `0x700219cf38` slot 0 destructor stub: tail-calls `f_70008f3420` | I |
| `0x70009ba858` | deleting destructor for vtable `0x700219cf38`: runs the slot-0 destructor `f_70009ba854` then frees v... | I |
| `0x70009ba884` | virtual dispatch slot 1 on the object at `+0xa78`, returns 1 | I |
| `0x70009ba8e0` | builds a temporary string at `sp` and calls `f_7001546244`/`f_7001541b9c` | I |
| `0x70009ba964` | allocates `0x10` bytes, reads field `+0x620`, calls `f_70008f40b0` | I |
| `0x70009ba9b8` | zeroes the `+0x1a0` word of the `+0xd0` member and re-runs `f_70008f3854`/`f_70008f3954` on this`+0x60` | I |
| `0x70009ba9f0` | releases the pointer at `+0x408` of a global after `f_70008f4ad0`, clearing it via `f_7001524700` | I |
| `0x70009baa20` | vtable `0x700219cf88` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009baa44` | constant stub: returns 0 (false) in 7 lines | I |
| `0x70009baa4c` | second constant stub in vtable `0x700219cf88` slot 3: returns 0 | I |
| `0x70009baa54` | stores `x1` in the `+0x48` field of the object at `[x0+0x8]`, then runs the handler at `+0x38` | I |
| `0x70009baabc` | tears down the global at TLS`+0xee0` and writes `x9` into byte `+0x20` of the member at `[x19+0x8]` | I |
| `0x70009baafc` | vtable `0x700219cfc8` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009bab20` | argument-shuffling thunk: dispatches to the callable at `+0x8` passing (`x2`, `x3`) as the new (`x1`, `x2`) | I |
| `0x70009bab34` | allocates `0x10` bytes with the vtable from TLS`+0xfb8` and copies the `+0x8` pointer | I |
| `0x70009bab70` | operator== comparing the `+0x8` pointers of two objects; returns 1 on equality | I |
| `0x70009bab84` | constructs sub-object type 2 via `f_70008f321c` then tails `f_70008f3954` | I |
| `0x70009babb8` | vtable `0x700219d000` slot 0 destructor stub: tail-calls `f_70008f3420` | I |
| `0x70009babbc` | deleting destructor for vtable `0x700219d000`: calls the slot-0 destructor `f_70009babb8` then f_7001... | I |
| `0x70009babe8` | slot 6 of vtable `0x700219d000`: zeroes `+0x1a0` of the `+0xd0` member, reruns the `+0x60` pair of helpers | I |
| `0x70009bac20` | constructs sub-object type 3 via `f_70008f321c` then tails `f_70008f3954` | I |
| `0x70009bac54` | vtable `0x700219d050` slot 0 destructor stub: tail-calls `f_70008f3420` | I |
| `0x70009bac58` | deleting destructor for vtable `0x700219d050`: calls the slot-0 destructor `f_70009bac54` then f_7001... | I |
| `0x70009bac84` | slot 6 of vtable `0x700219d050`: clears the `+0x1a0` word and re-runs the `+0x60` helper pair | I |
| `0x70009bacbc` | constructs sub-object type 4 via `f_70008f321c` then tails `f_70009bd880` | I |
| `0x70009bacf0` | vtable `0x700219d0a0` slot 0 destructor stub: tail-calls `f_70008f3420` | I |
| `0x70009bacf4` | deleting destructor for vtable `0x700219d0a0`: calls the slot-0 destructor `f_70009bacf0` then f_7001... | I |
| `0x70009bad20` | slot 6 of vtable `0x700219d0a0`: zeroes `+0x1a0` of the `+0xd0` member and re-runs `f_70008f3854`/f_70008... | I |
| `0x70009bad58` | `UpdateConnectingProgress` bookkeeping: runs `f_70009baed0` then builds the connecting-screen progres... | C |
| `0x70009baed0` | CNetSessionManager state dispatch: switches on the state word at `+0x8` (0..`0x2c`) to the per-state... | I |
| `0x70009bb3b0` | kInitiateForceExitNetDlg handler: checks the `+0xc` flag and moves the session along the force-exit... | C |
| `0x70009bb4cc` | reads `+0x348`, builds `NetDialogs`, transitions state via `f_70009bd880` | C |
| `0x70009bb5c4` | `CheckMaintenance` step: rejects a null platform pointer, fires the maintenance check, then transit... | C |
| `0x70009bb730` | auth-mode branch: reads the auth mode at [`+0xc0`]`+0xf8` and moves the session to state `0x13` | C |
| `0x70009bb83c` | `ForceExitNetDlg` handler: fire the force-exit dialog through `NetDialogs`, log success or error, the... | C |
| `0x70009bbb44` | session-state handler: null-checks the network object at `+0xed8` and switches on the 7/11 result o... | I |
| `0x70009bbd5c` | second `ForceExit` path: clears the `NetDialogs` entry after the `+0x348` lookup and logs the fire result | C |
| `0x70009bbf6c` | state handler branching on `f_70009b742c`'s result 0xc/0x6 and applying `f_70009b3754`/`f_70009b3760` | I |
| `0x70009bc150` | session-connect handler: probes `f_70009b73ac`/`f_70009b7454` and reports a failed network session co... | C |
| `0x70009bc600` | `ForceExit` dialog variant: sets the dialog up through `f_7001654444` and transitions into the error-... | C |
| `0x70009bc7c0` | username-recovery flow: reads the `NetDialogs` fields and calls `f_70009b3814` to recover the `MLBTS`... | C |
| `0x70009bc8b0` | routes on `f_70009b742c`'s result (8 or 5) then drives `f_70009b36cc` and the state transition | I |
| `0x70009bc938` | `ForceExit` dialog variant through `f_7001654654`: log success or error and set the next state | C |
| `0x70009bcaf8` | password-reset flow: reads the dialog fields and calls `f_70009b3920` to reset the `MLBTS` password | C |
| `0x70009bcbe8` | state handler keyed on `f_70009b742c`'s result 0xb/0x9, tail-transitioning the session to state `0x22` | I |
| `0x70009bccdc` | `ForceExit` dialog variant through `f_70016550f8` with the `kErrorPending` bookkeeping | C |
| `0x70009bcee0` | `ChangePassword` flow: fetches the new password from the net dialog and calls `f_70009b3a2c`, logging... | C |
| `0x70009bd05c` | state handler branching on `f_70009b742c`'s result 0xd/0xb with `f_70009b3754` and `f_70009b3760` | I |
| `0x70009bd190` | `ForceExit` dialog variant through `f_7001654ec0`, logging success or error before the transition | C |
| `0x70009bd394` | reconnect flow: leaves the tutorial, cancels the session state at `+0x88` and shows the network err... | C |
| `0x70009bd7c8` | small force-exit helper: allocates `0x20` bytes, installs a TLS`+0x158` vtable and returns the dialog... | C |
| `0x70009bd880` | CNetSessionManager::`SetState`: names the new state in `x1`, logs the transition and stores it at `+0x8` | C |
| `0x70009bdb4c` | deeplink request handler: stamps the `+0x4` seen flag and switches on the request type at `+0x0` | C |
| `0x70009bde24` | checks the pending request at `+0x58` and logs through `f_7001539c80` when it is not the expected type | I |
| `0x70009bde70` | `ProcessDeferredContexts`: walks the service list at `+0x58` and runs each deferred context, logging... | C |
| `0x70009bdf80` | same deferred-context runner, entered only when the state at `+0x8` is `0x28` or `0x29` | C |
| `0x70009be054` | `OnExitNetDlg`: resets the network object and transitions the session to state `0x2c` | C |
| `0x70009be0a0` | clears the `+0x78` flag and, in state 6, tears the connection down and advances to state 7 | I |
| `0x70009be180` | reads `+0xed0`, calls `f_70009c019c`, tails state transition `0x15`/`0x1c` | C |
| `0x70009be28c` | `OnCheckedMaintenance` callback: advances the session from state 9 to state 0xa | C |
| `0x70009be314` | state setter: transitions the session to state `0x15` (7-line tail call) | I |
| `0x70009be31c` | state setter: transitions the session to state `0x1c` | I |
| `0x70009be324` | clears byte `+0x79` and transitions to state `0x20` | C |
| `0x70009be330` | duplicate of the `0x15` setter: transitions the session to state `0x15` | I |
| `0x70009be338` | state setter: transitions the session to state 0xf | I |
| `0x70009be340` | state setter: transitions the session to state `0x24` | I |
| `0x70009be348` | state setter: transitions the session to state `0x17` | I |
| `0x70009be350` | sets byte `+0x79` to 1 and transitions to state `0x20` | C |
| `0x70009be360` | `OnNetworkErrorDialogDismissed`: a `0x2c`-case state switch that validates the session state and logs... | C |
| `0x70009be914` | empty function, 5 lines: no operations at all, 4-byte body (unreachable stub) | I |
| `0x70009be918` | `OnNetworkReconnectDialogDismissed`: logs the call and branches on the `+0x88` dialog state (7) | C |
| `0x70009be9f0` | `QueuePendingEntitlementsCheck`: walks the `+0x58` vector and queues each pending entitlement check | C |
| `0x70009beb6c` | returns whether the field at `+0x7c` is non-zero (10-line bool getter) | I |
| `0x70009beb7c` | installs the vtable from TLS`+0x100` then invokes slot 1 of the member object at `+0x8` | I |
| `0x70009beba4` | state setter: transitions the session to state `0x2a` | I |
| `0x70009bebac` | `ShowNetworkErrorDialog`: builds the dialog through `NetDialogs` and logs success or error | C |
| `0x70009beca8` | deleting destructor stub: installs the vtable from `+0x3c0`, virtual-destroys `+0x8`, tail frees | I |
| `0x70009becec` | second deleting destructor with the same `+0x3c0` vtable re-install and tail free | I |
| `0x70009bed30` | vtable `0x700219d130` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009bed54` | adjustor thunk using the `+0x8` object and the `+0x18` bias, dispatching through `x2` | I |
| `0x70009bed70` | `0x20`-byte clone with the vtable from TLS`+0x120`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009bedb4` | operator== matching the `+0x8` pointer and the `+0x10` two-word value (`0x700219d130` slot 4) | I |
| `0x70009bedf4` | vtable `0x700219d168` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009bee18` | adjustor thunk dispatching through `x1` after the `+0x8`/`+0x18` this-adjust | I |
| `0x70009bee34` | `0x20`-byte clone with the vtable from TLS`+0x158`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009bee78` | operator== matching the `+0x8` pointer and the `+0x10` pair (`0x700219d168` slot 4) | I |
| `0x70009beeb8` | vtable `0x700219d1a0` slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009beedc` | adjustor thunk dispatching through `x1` after the `+0x8`/`+0x18` this-adjust | I |
| `0x70009beef8` | `0x20`-byte clone with the vtable from TLS`+0x190`, copying the `+0x8` pointer and the `+0x10` pair | I |
| `0x70009bef3c` | operator== matching the `+0x8` pointer and the `+0x10` two-word value (`0x700219d1a0` slot 4) | I |
| `0x70009bef7c` | `std::vector` member access at `+0x4c0` that calls the length_error thrower `f_700000e650` when out of... | C |
| `0x70009bef90` | replaces the `+0xd0` object, constructing it with `f_70009bf92c` | I |
| `0x70009befd8` | releases the `+0xd0` object through its vtable slot 1 | I |
| `0x70009bf010` | loads the server list: `frontend/servers_local.xml` first, then `frontend/servers.xml` through f_... | C |
| `0x70009bf050` | parses a `server`-list XML into the `session` `server` table (`server`/`name`/`short_name`/... | C |
| `0x70009bf42c` | sets the flag word at `+0x140` to 1 | I |
| `0x70009bf444` | returns whether the server-selection state at `+0x140` is non-zero | I |
| `0x70009bf454` | advances the server-selection handshake at `+0x140`: switch on 1/2/3 drives the DNS and config steps | C |
| `0x70009bf514` | marks the server as selected (`+0x140` = 3) and resolves `config.mlb.mlbtheshow.net` | C |
| `0x70009bf5f0` | picks the saved server out of the list at `+0x88` and logs "`Selected Server: %s`" | C |
| `0x70009bf768` | sets the selected-server index at `+0x80` and logs the new choice | C |
| `0x70009bf828` | returns the `+0x51` string or the `+0x58` pointer when the `+0x50` field memcmp-matches "`bypass`", else 0 | C |
| `0x70009bf884` | resolves the `cert`/`prod` environment string at `+0x964` and hands it to the server selector f_700... | C |
| `0x70009bf92c` | zeroes `+0x98`/`+0x148`, reads `+0x500`/`+0x508`, calls `f_70014cbcc4` | I |
| `0x70009bf9a0` | virtual method: installs vtable from `+0x500`, calls `f_7001535b40`/`f_7001535be0` | I |
| `0x70009bfb1c` | virtual method: installs vtable from `+0x518`, tests flag byte `+0x80` | I |
| `0x70009bfc38` | forwards to slot 1 of the `+0x8` member object after installing the vtable from TLS`+0x3c8` | I |
| `0x70009bfc60` | deleting destructor for the server-select object: runs the slot-0 destructor `f_70009bf9a0`, then f... | I |
| `0x70009bfc8c` | virtual method: installs vtable from `+0x520`, tails `f_70014f13c0` | I |
| `0x70009bfd80` | writes three name/value pairs from the globals at `+0x528`/`+0x538`/`+0x548` through `f_70014f13c0` | I |
| `0x70009bfdec` | allocates `0x40` bytes then calls `f_70014cc308` | I |
| `0x70009bfe18` | allocates `0x58` bytes then calls `f_70014cc4dc` | I |
| `0x70009bfe44` | allocates `0xf8` bytes then calls `f_70014cc5f8` | I |
| `0x70009bfe70` | builds the host name with snprintf "`mlb%d`" and falls back to the `development` endpoint | C |

</details>
<details>
<summary><code>0x70009c0000</code> to <code>0x70009fffff</code> · 817 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70009c0028` | setter: writes 3 into the server state field at `+0x140` | I |
| `0x70009c0034` | second setter writing 3 into the `+0x140` server state (vtable `0x700219d340` slot 9) | I |
| `0x70009c0040` | server-list refresh: stamps `+0x140` = 3 and re-parses `frontend/servers_local.xml` then... | C |
| `0x70009c019c` | clears a variant tag at +0 then calls `f_70000e3b50` and `f_70009c0710` | I |
| `0x70009c021c` | empty function, 5 lines: no operations (vtable `0x700219d340` slot 5 stub) | I |
| `0x70009c0220` | empty function, 5 lines: no operations (vtable `0x700219d340` slot 6 stub) | I |
| `0x70009c0224` | deleting destructor stub: installs the vtable from `+0x510`, virtual-destroys `+0x8`, tail frees | I |
| `0x70009c0268` | twin of `0x70009c0224` with one trap site: `+0x510` vtable re-install, virtual destroy, tail free | I |
| `0x70009c02b0` | iterates a container of `0x8e39`-strided entries at `x0`, inserting each through `f_70009c0430` | I |
| `0x70009c0430` | destroys a `std::string` list: memmove plus `f_70000e3894` basic_string | I |
| `0x70009c0710` | `std::vector` index guard for the container at `+0x4c0`; throws length_error through `f_700000e650` | C |
| `0x70009c0730` | parses a string list calling `f_70009c0430` and `f_70009c0a50` per element | I |
| `0x70009c0a50` | computes the element count from `+0x8` and calls `f_70009c0430` | I |
| `0x70009c0b68` | replaces the `+0xd8` object, constructing it with `f_70009c0e4c` | I |
| `0x70009c0bb0` | releases the `+0xd8` object through its vtable slot 1 | I |
| `0x70009c0be8` | reads the count at `+0x8` and sets a flag to 1 | I |
| `0x70009c0c10` | cert-download step: switches on the `+0x8` state (1/2/3) and runs the client_trust/client_cert inst... | C |
| `0x70009c0cb4` | checks for `client_cert.txt` and `client_trust.txt` and starts the downloader when either is missing | C |
| `0x70009c0db0` | virtual call slot `0xb8` on the `+0x10` object, then `f_70009ba200`/`f_70009ba2a0` | I |
| `0x70009c0e4c` | constructs a record: zeroes `+0x8`/`+0x10`/`+0x20` and sets the +0 pointer | I |
| `0x70009c0e6c` | destructor: installs vtable from `+0x570` and frees the `+0x18` pointer | I |
| `0x70009c0ee4` | calls `f_70009c0e6c` then `f_7001541118` (destructor trampoline) | I |
| `0x70009c0f10` | CCertDownloader download step: formats the "`mlb%02d`" cert URL, logs the attempt and issues the... | C |
| `0x70009c12fc` | empty function, 5 lines: no operations (CCertDownloader vtable `0x700219d418` slot 0) | I |
| `0x70009c1300` | CCertDownloader vtable slot 1 stub: calls `f_7001541118` on this, 36-byte body | I |
| `0x70009c1324` | CCertDownloader response handler: marks `+0x20` done, copies the response body and logs the null/ze... | C |
| `0x70009c14dc` | empty function, 5 lines: no operations, no callers (unreachable stub) | I |
| `0x70009c14e0` | deleting destructor: subtracts 8 from this and calls `f_7001541118` | I |
| `0x70009c1508` | lazy singleton init guarded by `__cxa_guard_acquire`, reads `+0xc80`/`+0xc88` | C |
| `0x70009c1630` | builds a returned string: memmove plus guard-protected singleton lookup | I |
| `0x70009c1850` | jump-table dispatch calling `f_7000a3def4` and `f_70005e6830` | I |
| `0x70009c19a0` | compares `x0` with `0x13f`/`0x122` and dispatches through vtable`+0x18` | I |
| `0x70009c1a00` | jump-table dispatch calling `f_70005e6830` | I |
| `0x70009c1ad0` | destructor: installs vtable from `+0x5a0` and frees the `+0x10` pointer | C |
| `0x70009c1b1c` | unreachable trap stub, 1 `rt_udf` site (vtable `0x700219d460` slot 1) | I |
| `0x70009c1b20` | returns 1 in a 10-line body that carries 2 unreachable trap sites | I |
| `0x70009c1b30` | thunks to vtable slot `0x40` after calling `f_70005e69d0` | I |
| `0x70009c1c34` | forwards to virtual slot 8 of the global object at TLS`+0x708` when that pointer is non-null | I |
| `0x70009c1c5c` | virtual slot 9: zeroes `+0x18` and clears the object at `+0x8` | I |
| `0x70009c1ca8` | NEON-zeroes a buffer then calls `f_70002310a4` and `f_70000b1350` | I |
| `0x70009c1d40` | tail-calls `f_70009c1d50` with no argument setup (script table registration entry) | I |
| `0x70009c1d50` | registers the `ARENALOGIC`/`UTILS` script constants: binds the `+0x720` and `+0x7d0` pointers into th... | C |
| `0x70009c1e20` | tokenizes the list body while tracking `CURRENT_LIST_IDX` and appending each element's text | C |
| `0x70009c24e0` | constructs an object with `f_70007e0f90` then tails `f_70007e10f0` | I |
| `0x70009c2510` | vtable `0x700219d4d8` slot 0 destructor stub: tail-calls `f_70007e10f0` | I |
| `0x70009c2514` | deleting destructor: calls `f_70009c2510` then frees | C |
| `0x70009c2538` | builds the `OnlineQueryView` screen: creates the `DiamondDynasty`/`HotBar` widgets and wires their... | C |
| `0x70009c279c` | parses key/value text with strcmp and atof into a container | C |
| `0x70009c2b80` | shared text helper: copies a key/value with memmove into a container | I |
| `0x70009c2c80` | compares two small-string objects with memcmp | C |
| `0x70009c2d40` | walks the `utliff`/`tliff` table emitting "`[%d].%s]`" and "`.VCOUNT]`" keys into the output buffer | C |
| `0x70009c380c` | returns the object's name pointer at `+0x67d` ("`OnlineQueryView`") | C |
| `0x70009c3818` | fills `x8` with a two-word result: the vtable pointer from `+0x718` and the object at `+0x738` | I |
| `0x70009c383c` | deleting-destructor stub: tail-calls free `f_70005b19d0` on this | I |
| `0x70009c3840` | appends into a container: bounds-checks the `+0x18` count and writes through `f_700089b3c0` | I |
| `0x70009c38cc` | invokes the callback at `[x1+0xc0]` after the `+0x18` count bounds check | I |
| `0x70009c391c` | returns the field at `+0x18` (container end pointer or count) | I |
| `0x70009c3924` | constant stub returning 1 (true) in 7 lines | I |
| `0x70009c392c` | teardown stub: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x70009c3950` | member-function-pointer adjustor thunk using the object at `+0x10` and the bias at `+0x20`, dispatchi... | I |
| `0x70009c396c` | allocates a `0x1360`-byte online pool view via `f_70009d3c20` | C |
| `0x70009c39bc` | `OnlineQueryView` shutdown: logs "`SHUTTING DOWN ONLINEQUERYVIEW`" and releases the `+0x1b8` pointer | C |
| `0x70009c3a20` | tail-calls the `0x70009c3a30` script-registration routine without argument setup | I |
| `0x70009c3a30` | registers the big script constant table (`LEAGUELOGIC`, `NETWORK_STORE`, `NP_USERNAME`,... | C |
| `0x70009c4994` | writes the "`Roster Update`" popup record: fills a `0x200`-byte struct and fwrites it out | C |
| `0x70009c4a9c` | calls slot `0x10` on the `+0x408` object, returns 0 | I |
| `0x70009c4ad0` | clears the online controllers on a lost connection: sets the `+0x215` cancel flag and the `+0x250` re... | C |
| `0x70009c4d94` | network reboot completion: logs "`Network Reboot Complete`" and tears down the session object at... | C |
| `0x70009c4e08` | returns whether `f_70009b6920` of the `+0xa0` object equals 3 | I |
| `0x70009c4e40` | checks the roster through `f_70009a375c` after `f_70009d5390`/`f_70008dc780` | C |
| `0x70009c4ecc` | sets byte `+0xcf1` and dispatches event `0x23` on `stats.bin` read | C |
| `0x70009c4f1c` | clears the `+0xcf1` flag and checks for a `Live Roster` update, logging "`Live Roster`" | C |
| `0x70009c4f88` | sets the `+0xcf1` flag to 1 and returns 0 | I |
| `0x70009c4f98` | queries the `+0xa0` object twice via `f_70009b8e98`, returns 0 | I |
| `0x70009c4fdc` | attribute name test: returns 1 when the string at `x3` equals "`lock`" | C |
| `0x70009c5034` | returns whether byte `+0x190` of the `f_70009b69f8` object is nonzero | I |
| `0x70009c50b0` | attribute-table walker reading `continue`/`no_warn`/`stash`/`child` directives and routing to the... | C |
| `0x70009c5c3c` | returns the byte flag at `+0xe10` | I |
| `0x70009c5c44` | sets a float constant and zeroes the timer at `+0xcdc` | I |
| `0x70009c5c80` | sets a float constant and zeroes the timer at `+0xce8` | I |
| `0x70009c5cbc` | when flag `+0xbe4` is set, calls `f_7000aa62a0` and `f_7000aa627c` | I |
| `0x70009c5d18` | when flag `+0xbe4` is set, calls `f_7000aa62d4` and `f_7000aa627c` | I |
| `0x70009c5d74` | compares a name with two string tables via strcmp, returns 6 | C |
| `0x70009c5e9c` | aggregates subsystem queries from `f_700088e520`/`f_70009a7130` into `+0x210` | I |
| `0x70009c600c` | returns 0 after `f_70007df6f8` fills a stack out-param | I |
| `0x70009c6014` | reads `UCCHALLENGE_IS_NEW` and `has_payout` from the attribute table and returns the resulting int | C |
| `0x70009c6070` | runs `f_70009b7c80` then the redeem_all script command | C |
| `0x70009c6090` | walks the `Entitlements` table and applies each entitlement's `use_count` | C |
| `0x70009c6204` | `OnlineQueryView`::`WaitSync`: logs the `COMPLETE1`/2/3 markers while polling the sync counter | C |
| `0x70009c6384` | `OnlineQueryView`::Flush: logs the flush and returns 0 | C |
| `0x70009c63a8` | `OnlineQueryView`::`CancelReady`: sets the host/peer cancel states to kCancelling and logs the ready-... | C |
| `0x70009c6758` | returns 1 when any of four subsystem predicates holds | I |
| `0x70009c67bc` | calls `f_7001524860` on the `+0x408` object, returns 0 | I |
| `0x70009c67e4` | returns whether `f_70009b6920` of the `+0xa0` object exceeds 1 | I |
| `0x70009c680c` | returns whether `f_70009b6920` of the `+0xa0` object exceeds 3 | I |
| `0x70009c6834` | calls `f_70008bb1a0` with `NULL` and returns 0 | I |
| `0x70009c6854` | converts the first argument with atoi and strlen into a saved value | C |
| `0x70009c6920` | parses a name/value pair with strcmp and atoi into the config object | C |
| `0x70009c6ae4` | calls `LoadRosterFileFromDisk` on the `+0x290` object with `NULL` | C |
| `0x70009c6b08` | returns whether `LD32[f_70008dc780()+0x2b8]` plus 1 is nonzero | I |
| `0x70009c6b28` | `StartCertDownload`: logs the call and kicks the cert downloader object at `+0xd8` | C |
| `0x70009c6b60` | reads the counter at *(this`+0xd8`)+8 after `f_70009c0c10` | I |
| `0x70009c6bac` | reads the `+0x60` counter of the `f_70009b8cf8` object and updates state | I |
| `0x70009c6c74` | compares the double at `+0x1c8` when byte `+0x1ec` is set | I |
| `0x70009c6cd0` | stores atoi(argument) at `+0xd50` and reads `+0xd60` | C |
| `0x70009c6d84` | calls `f_70008e4230` and `f_70008f31a8`, returns 0 | I |
| `0x70009c6da0` | calls `f_700152485c` on the `+0x408` object, returns 0 | I |
| `0x70009c6dc8` | returns whether `f_70008e0510`() is nonzero | I |
| `0x70009c6de4` | returns 1 when byte `+0x200` of the `f_70008dc780` object is set | I |
| `0x70009c6e18` | parses an unsigned 64-bit value with strtoull into the config | C |
| `0x70009c6f74` | compares the `+0x1348` and `+0x1350` list pointers for equality | I |
| `0x70009c6f9c` | returns bit 18 of `LD32[f_70015246ac(+0x408)+0x258]` | I |
| `0x70009c6fc4` | calls `f_7000ab0188` for an out-param, inspects `+0x328`, then `f_7000aaecb4` | I |
| `0x70009c7020` | parses a text field via `f_70009c2b80` then applies `f_70009de380` | I |
| `0x70009c7230` | resolves an audio "`value`" attribute and re-points it to the standard master voice, logging the... | C |
| `0x70009c7558` | handles a script argument set through `f_70007df6f8` and `f_70007dbe00` | I |
| `0x70009c75f8` | parses an "`entry`" attribute pair from the state buffer and stores the `value` string | C |
| `0x70009c77c0` | second-level `entry` path: parses `entry`/`value` pairs and re-inserts them into the attribute table | C |
| `0x70009c7bf0` | third-level `entry` path: parses nested `entry`/`value` pairs into the attribute table | C |
| `0x70009c7ea0` | reads the `utliff`/`tliff` localisation entries from the attribute table and copies their values | C |
| `0x70009c80f8` | parses indexed "`entry[%d]`" keys and writes each `value` into the table | C |
| `0x70009c8360` | single-level `entry` handler: parses the `entry` attribute and stores its `value` string | C |
| `0x70009c8578` | value-only attribute handler: decodes the `value` string and stores it in the table | C |
| `0x70009c8754` | second `value`-only handler with a longer numeric conversion path before storing | C |
| `0x70009c8934` | value handler with a `0xf0`-byte frame: decodes a nested `value` list into the attribute table | C |
| `0x70009c8b50` | attribute-list getter: takes element 0 of the array at `x3` and copies its "`value`" text (strlen +... | C |
| `0x70009c8d6c` | second inlined copy of the "`value`" attribute getter; same strlen/memmove copy, reached from the... | C |
| `0x70009c8f88` | third copy of the "`value`" getter, keeping element 0 in `x20`; copies the attribute text into `x0` | C |
| `0x70009c91bc` | fourth copy of the "`value`" getter, with an extra early-out branch before the copy is performed | C |
| `0x70009c93e0` | parses a value into a string entry, calls `f_70008b84b0`/`f_70008c2470` | I |
| `0x70009c9744` | runs `f_70007df6f8` with the script argument then `f_70007dc2b8` | I |
| `0x70009c978c` | looks the "`OnlineQueryView`" node up by name (`f_70007de56c`) and copies its value text; 692B, two... | C |
| `0x70009c9a40` | script handler: strlen/memmove plus `f_70007df6f8` and `f_70007dbf20` | I |
| `0x70009c9e14` | forwards the first script argument to `f_70007df44c` | I |
| `0x70009c9e40` | converts a script argument with atoi then applies `f_70007df6f8`/`f_70007dbe00` | C |
| `0x70009ca0e0` | builds a string with memmove then calls `f_7000a638a0` | I |
| `0x70009ca3e0` | builds a string with memmove then calls `f_7000a64520` | I |
| `0x70009ca610` | builds a string with memmove then calls `f_7000a64520` | I |
| `0x70009ca840` | longer variant: memmove string build then `f_7000a64520` | I |
| `0x70009cab80` | longer variant: memmove string build then `f_7000a64520` | I |
| `0x70009caeb8` | script handler: memmove plus `f_70007df6f8` and `f_70007dbf20` | I |
| `0x70009cb1d0` | large script handler with memmove and `f_70007df6f8`/`f_70007dbf20` | I |
| `0x70009cb5b4` | script handler: memmove then `f_70007df6f8` and `f_70007dbf20` | I |
| `0x70009cb84c` | atoi plus basic_string handling: parses an integer string field | C |
| `0x70009cb9c0` | parses an integer and a basic_string into the config | C |
| `0x70009cbc58` | reads `+0xf18` then forwards the script argument to `f_70007df6f8` | I |
| `0x70009cbcc0` | allocates `0x18` bytes into the `+0xd70`/`+0xd80` pair | I |
| `0x70009cbd28` | invokes a slot on the `+0xd70` object and logs a focus failure | C |
| `0x70009cbd90` | dispatches on the `+0xd70` object using the `+0xd78` member | I |
| `0x70009cbe14` | calls `f_7000889cf0` and returns 0 | I |
| `0x70009cbe2c` | parses an integer argument and applies `f_7000aa6248` and `f_70004c79c0` | C |
| `0x70009cbedc` | compares the argument string with "`normal`" (strcmp) and calls `f_7000aa56c0` / `f_70004c7270`; retu... | C |
| `0x70009cbf94` | converts an argument with atoi and passes it to `f_7000a31784` | C |
| `0x70009cbff8` | atoi argument into `f_7000a31798` and clears byte `+0x69e` | C |
| `0x70009cc068` | handles the "`check`"/"`clear`" strings: strcmp dispatch, then clears the byte at `+0x69e`; returns 0 | C |
| `0x70009cc120` | parses a string argument with atoi then calls `f_70008e0510` | C |
| `0x70009cc3f8` | fills the secondary `position`/`role` table from the "`sec_positions`", "`sec_roles`" and "... | C |
| `0x70009cc734` | reads the "`value`" attribute of the `+0x160` sub-object (`x20` = `LD64[x8 + 0x10]`) and applies it via... | C |
| `0x70009cc86c` | reads the "`value`" attribute, defaulting `x20` to 0 when it is absent, then stores it with f_7000a... | C |
| `0x70009cc960` | duplicate of the previous "`value`" reader with the same callee set; 244B, 71 lines | C |
| `0x70009cca54` | reads "`value`" through the `+0x160` object into a zeroed stack temp and stores it via `f_7000a65090`... | C |
| `0x70009ccb28` | passes the `+0xf18` element and the script argument to `f_70007df44c` | I |
| `0x70009ccb64` | reads `+0x160` then calls `f_70007df6f8` and `f_70007dbf20` | I |
| `0x70009ccbcc` | reads the "`value`" attribute of the `+0xf18` node and bails out to return 0 when the element point... | C |
| `0x70009ccc78` | large argument parser: atoi and basic_string into a container | C |
| `0x70009ccffc` | parses the six team colour keys (primary/secondary hue, saturation, brightness) with atoi out of... | C |
| `0x70009cdb20` | resolves a telemetry attribute name and logs "`No matching value for %s, not sending telemetry`"... | C |
| `0x70009ce080` | validates an entered text length against min/max and raises the "`Error`" box with the length mes... | C |
| `0x70009cea14` | validates a string entry via `f_700088fec0`/`f_700089067c` and changes focus | C |
| `0x70009ceaa4` | with two arguments, calls `f_7000a8d274` on both of them | I |
| `0x70009ceae0` | validates an option index (out-of-range message) then sets the option | C |
| `0x70009ceba8` | calls `f_700153865c` on the object at `+0xe38`, returns 0 | I |
| `0x70009cebc8` | converts one argument with atoi then calls `f_70008bbd80` | C |
| `0x70009cec7c` | converts one argument with atoi then calls `f_70008bbd80` (second variant) | C |
| `0x70009ced30` | maps a direction attribute via strcasecmp on "`RIGHT`"/"`LEFT`"/"`DOWN`" and drives the ui move h... | C |
| `0x70009cee74` | second direction reader: zeroes its 16-bit stack slots then resolves "`RIGHT`"/"`LEFT`"/"`DOWN`"... | C |
| `0x70009cefe8` | optional argument through atoi into `f_70005e6b40` | C |
| `0x70009cf030` | calls `f_70005e6b40` with code `0x36` and returns 0 | I |
| `0x70009cf060` | reads the singleton via `f_70008dc780` and stores atoi(argument) | C |
| `0x70009cf0b8` | parses an argument string into the `f_70008dc780` object via atoi | C |
| `0x70009cf1d4` | parses an argument string into the `f_70008dc780` object via atoi | C |
| `0x70009cf2f0` | large argument handler: memmove strings applied to the `f_70008dc780` object | I |
| `0x70009cf8bc` | clears `+0xe64` and compares strings of the `f_70008dc780` object | I |
| `0x70009cf948` | `BranchOnDynamicPanel`: switches the dynamic panel source among `featured`/`play`/`collect`/`packs`... | C |
| `0x70009cfcac` | stores atoi(argument) at `+0xe60` | C |
| `0x70009cfce0` | writes the `Dynamic_Panel` script args (`panel_index`, `destination_index`, `second_content`,... | C |
| `0x70009d035c` | tests the `+0xe64` counter and returns whether it is nonzero | I |
| `0x70009d0370` | zeroes a `0x1000`-byte buffer with memset, then copies the argument string in with memcpy; indirect... | I |
| `0x70009d0570` | profile-update dispatcher: atoi of the profile type, logs "... | C |
| `0x70009d0654` | returns byte `+0x570` of the `f_70008dc780` singleton | I |
| `0x70009d066c` | `FileLoadAndStash` completion: strcasecmp against "`GAMEDATA`", allocates the buffer with operator... | C |
| `0x70009d0a20` | reads the `+0xed8` sub-object and processes it | I |
| `0x70009d0a28` | reads the `+0xed8` online manager and copies its "`SessionId`" field into the object with memmove | C |
| `0x70009d0c18` | passes the `+0xebc` field to slot `0x1b0` of the `f_70009b6a1c` object | I |
| `0x70009d0c50` | handles the "`Challenge_Failed`" online event: clears the `+0x30` byte and tail-dispatches the `+0x3`... | C |
| `0x70009d0e40` | returns 100 or queries `f_70009b7454` and `f_7000929604` | I |
| `0x70009d0eb4` | returns NOT of `f_70009a70f0` when `f_70009b69f8` is valid | I |
| `0x70009d0ed8` | returns byte `+0x418` of the `f_70008dc780` singleton | I |
| `0x70009d0ef8` | copies the "`MatchId`" of the current league match into `+0x168`; returns 0 when either lookup fails | C |
| `0x70009d0f8c` | sets parameter 9 to the byte from `f_7001824b74`(1) and calls `f_700074c10c` | I |
| `0x70009d0fb8` | calls `f_700074c10c` and returns 0 | I |
| `0x70009d0fd0` | stores the `f_700076c6b0`() result at `+0xeec` | I |
| `0x70009d0ff8` | when `+0xeec` plus 1 is nonzero, sets parameter 9 via `f_7001824c18` | I |
| `0x70009d1024` | returns the low bit of `f_70008e1cd4` on the singleton | I |
| `0x70009d1048` | sets byte `+0x30c` of the `f_70008dc780` object to 1 | I |
| `0x70009d1070` | queries `f_7000aa60e4` into a stack out-param then checks the singleton | I |
| `0x70009d10e4` | parses a boolean attribute: strcasecmp against "`false`" plus a second literal, then updates the... | C |
| `0x70009d1164` | case-insensitive compare with a literal table, result stored at `+0xee8` | C |
| `0x70009d11c8` | adds `0x7e90` to the `f_70008898c4` pointer | I |
| `0x70009d1228` | when the co-op lobby is in state 4, calls the `CoOpLobby` methods | C |
| `0x70009d12b8` | `CoOpLobby` state-4 check then `f_7000b72594` and `f_7000b7302c` | C |
| `0x70009d1318` | atoi argument into the `CoOpLobby` via `f_7000b70a20` | C |
| `0x70009d13e4` | `CoOpLobby` state-4 check then `f_7000b70e5c` | C |
| `0x70009d1440` | `CoOpLobby` state-4 check then `f_7000b70e54` and `f_7000b74020` | C |
| `0x70009d14ac` | returns whether the `CoOpLobby` field `+0x104` equals 5.0 | C |
| `0x70009d14fc` | returns 1 when the singleton state at `+0xc0` equals 4 | I |
| `0x70009d1534` | reads the `CoOpLobby` state and returns it rotated, bit 0 cleared | I |
| `0x70009d15c0` | `CoOpLobby` helper passing two arguments to `f_7000b6e1f4` | C |
| `0x70009d163c` | `CoOpLobby` state-4 gate then reads one of its fields | C |
| `0x70009d1694` | on `CoOpLobby` state 4, exits the screen via `f_7000b7302c`/`f_70009d9234` | C |
| `0x70009d1714` | returns byte `+0x224` of the object at singleton`+0x318` | I |
| `0x70009d1748` | starts the Co-Op find-opponents flow when the lobby is state 4 | C |
| `0x70009d180c` | virtual call slot 4 on the singleton and returns 6 | I |
| `0x70009d18c8` | returns whether byte `+0x418` of the singleton is at most 1 | I |
| `0x70009d1910` | calls `f_70009b81f0` then returns `f_7000950890` result masked to bit 0 | I |
| `0x70009d1930` | calls `f_7000b70928` and returns 0 | I |
| `0x70009d1948` | clears byte at global`+0xef8`, returning whether it was set | I |
| `0x70009d196c` | guards on `x2` and the `x3` pointer then tail-calls `f_70009d1f28` | I |
| `0x70009d1974` | `CallGroup` helper: logs "`ScreenSet is null for %d to call CallGroup %s`" when the screen set is m... | C |
| `0x70009d1b30` | `GenerateRandomNum` command: atoi of the bounds and a draw from `std::uniform_int_distribution` over... | C |
| `0x70009d1d08` | fills an `OnlineQueryView` team record from the `team_id` / `division_id` / `league_id` /... | C |
| `0x70009d1f28` | returns 0 unless `x2` and the `x3` pointer are non-null | I |
| `0x70009d1f78` | tests byte `+0x40` of the `f_70009b8ed4` object before a 595-op body | I |
| `0x70009d1fb0` | parses the "`dyn_tiles`" JSON list; logs "`json parse failed for %s`" and starts the commerce cat... | C |
| `0x70009d21a0` | writes the "`platform`" attribute and "`content_update_type`" = "`LIVE_ROSTERS`" into the config... | C |
| `0x70009d21f4` | reads the `GLOBAL`/`playnow_settings` tuning (`coeff_f1a`, `coeff_f2a`, `coeff_f3a`) out of the c... | C |
| `0x70009d2440` | queues the `HIGH_PRIORITY_NEWS` items by `news_items.item[%d].screen_duration` and then calls Sho... | C |
| `0x70009d2528` | serialises the pitcher rotation into `sp_slot_%d` / `releiver_slot_%d` / `closer_slot_%d` keys wi... | C |
| `0x70009d2880` | writes the "`team_id`" attribute from the team id returned by `f_700065f168`; returns 0 | C |
| `0x70009d28bc` | writes the "`platform`"/"`player`" attributes from the league `player` record (`+0x1a0`) into the n... | C |
| `0x70009d2974` | picks the `event` list branch (`ARENA` or `LEAGUE`) from the `+0xca0` mode and writes... | C |
| `0x70009d2b54` | returns 0 early when `x2` is null, else calls `f_70008dc780` | I |
| `0x70009d2b60` | writes the "`mission_id`" attribute from the `+0xd50` dword of the mission record; returns 0 | C |
| `0x70009d2c68` | `InventoryView` trace block: logs "`InventoryView START`" / "`InventoryView END`" around `SaveUserIn`... | C |
| `0x70009d2cfc` | `InventoryClient` trace block: logs "`InventoryClient START`"/1/2 and sends the `mode`, `templates`... | C |
| `0x70009d2e54` | writes the "`league_id`" and "`league_game_id`" attributes from the league record; returns 0 | C |
| `0x70009d2ef4` | resolves the "`screen`"/"`SCREEN_TEX`" texture against the `+0x160` object and applies it via f_700... | C |
| `0x70009d2f90` | fills a `DYNAMIC_PANELS` "`Tiles`" entry: `platform_product_id`, `type` and the "`sale`" flag fro... | C |
| `0x70009d32f0` | copies the `new_tile_ids` list into `dyn_tile_ids` under the `DYNAMIC_PANELS`/`general` node | C |
| `0x70009d3414` | returns 0 (empty stub) | I |
| `0x70009d341c` | saves callee-saved registers and runs a 594-op body | I |
| `0x70009d3430` | writes the equipment `prop` set (`grp_luid`, `kit_id`, `cat_id`) from the player equipment record... | C |
| `0x70009d3630` | serialises the `item_ids` list as text through the `std::ostream` helpers after resolving the `+0x73`... | C |
| `0x70009d38f8` | writes the `AccountLink` "`valid_seconds`" from time() into the `+0xec8` field; first copy of the pair | C |
| `0x70009d3988` | identical second copy of the `AccountLink` `valid_seconds` writer (time() into `+0xec8`), reached f... | C |
| `0x70009d3a18` | writes the `DD_TEAM_INFO` "`player_id`" from the `+0xa658` slot of the `+0x318` DD team block | C |
| `0x70009d3ac0` | looks up the child named "`Rooster`" in the `OnlineQueryView` tree at `+0xf18` and writes its value... | C |
| `0x70009d3b1c` | reads `Program_Info`/`Program_Group_Name` into the `program_group_name` node and resolves the "... | C |
| `0x70009d3c20` | pool report: logs "`ONLINE POOL[%d] - %s`" per pool and walks the transaction list via `f_70009e07`... | C |
| `0x70009d3fa8` | returns the byte at `+0xcf1` of the object (one-instruction getter, 8 bytes) | I |
| `0x70009d3fb0` | queries the member at `+0x350` via `f_7000929604` then walks the result | I |
| `0x70009d3ff0` | `OnlineQueryView` slot 0: installs the `+0x7e8`/`+0x10` sub-object pointer at `x0` and runs the `ONLINE`... | C |
| `0x70009d4560` | iterates pool entries, testing the `+0x28` pointer after `f_70009ddfe0` | I |
| `0x70009d468c` | thunk: subtracts 8 from `x0` and tail-calls the `OnlineQueryView` slot-0 method at `0x70009d3ff0` | C |
| `0x70009d4694` | unreachable trap stub, 4 bytes: 1 `rt_udf` site filling vtable `0x700219e988` slot 1 | I |
| `0x70009d4698` | unreachable trap stub, 8 bytes: 2 `rt_udf` sites at vtable `0x700219eac8` slot 1 | I |
| `0x70009d46a0` | `OnlineQueryView` slot 10: stashes the ready-state config flags and reports the length of the produ... | C |
| `0x70009d4b6c` | sets the host-ready state field `+0x24c` and logs the transition with the state name from the `+0xb2`... | C |
| `0x70009d4bc4` | peer-ready twin of `0x70009d4b6c`: compares `+0x250` and logs with the same state-name table; 4 callers | C |
| `0x70009d4c1c` | reader of the "`value`" attribute under `+0x160`: builds a `0x70`-byte node and applies it through f_... | C |
| `0x70009d4ca8` | thunk: subtracts 8 from `x0` and tail-calls the slot-10 method `f_70009d46a0` (vtable `0x700219eac8` sl... | C |
| `0x70009d4cb0` | slot 11: calls `f_70007df4d0` on `+0x8`, then stores a dword into the league singleton's `+0x2b8` field | C |
| `0x70009d4cdc` | twin of `0x70009d4cb0` without the `+0x8` adjust: still writes the `+0x2b8` dword of the league singleton | C |
| `0x70009d4d04` | logs the allocator memory report: last call mem delta, total allocated / free / allocated space;... | C |
| `0x70009d4dd0` | walks the `ArchetypeItems` and `PerkItems` lists and applies the `UNSEEN_ITEMS` `item` results; 1... | C |
| `0x70009d5320` | returns the global online singleton pointer held at `+0x158` (413 callers), 16-byte getter | I |
| `0x70009d5330` | compares the `+0x128` bitfield and `+0x130` value of `f_70008dc780` result | I |
| `0x70009d5390` | passes `0x13` to `f_7001824b74` then range-tests its byte result | I |
| `0x70009d54b0` | allocates `0x28` bytes when `f_70009e3144` succeeds | I |
| `0x70009d5604` | walks a list of `x2` nodes at `x3` calling `f_70009db2d0` | I |
| `0x70009d5654` | walks `x2` list nodes, calling `f_70009a8e694` then `f_70009db2d0` | I |
| `0x70009d56f8` | clears byte `+0xcf0` then rebuilds state using a `0x40`-byte buffer | I |
| `0x70009d57c0` | logs "`Network Reboot Complete`" and restarts the online network burndown; returns 0xd | C |
| `0x70009d5818` | sets the `+0x214` byte flag to 1 (one-line setter reached from the "OnlineFake" path) | I |
| `0x70009d5824` | `OnlineQueryView` slot 12: the 8004B front-end/bail-reconnect handler that rebuilds the menu tree a... | C |
| `0x70009d7768` | copies the 32-bit field through a stack temp to `f_70007dbea0` | I |
| `0x70009d77ac` | tests bit 0 at `+0x1e8` then memmoves and continues in `f_70009d7858` | I |
| `0x70009d7858` | reads the string header at `+0x0`/`+0x8`, copies buffers, calls `f_7001539c80` | I |
| `0x70009d7938` | thunk: moves `x0` back 8 bytes and tail-calls the slot-12 handler `f_70009d5824` | C |
| `0x70009d7940` | ready-state machine step: handles `kReadyIdle` and drives the UI ready/sync transitions plus the... | C |
| `0x70009d8224` | dispatches on the event id `x1`: one case hides the network traffic overlay, another clears the mes... | I |
| `0x70009d83a4` | refreshes the high-priority news ticker: reads vcount/delay/screen_duration per item and hides th... | C |
| `0x70009d86fc` | refreshes the dynamic tile view (`dynamic_tiles.view` vs view_mobile) and clears the `+0xcf3` byte | C |
| `0x70009d89d0` | handles a lost opponent connection: logs "`CONNECTION WITH OPPONENT LOST!`" then clears the onlin... | C |
| `0x70009d8d7c` | `OnlineQueryView`::`ProcessUIEvent`: logs event/controller/screen, handles host and peer sync and the... | C |
| `0x70009d91e4` | unlinks a node from the doubly linked list at `+0x8` then frees | I |
| `0x70009d9234` | builds a string with strlen and memmove, then calls `f_70009d8224` | I |
| `0x70009d93e0` | vtable slot 15 handler gated on `f_7000aa60e4` then 245-op update | I |
| `0x70009d9670` | `OnlineQueryView` slot 16: loops over the active "`Service`" entries and shuts each one down; 508B | C |
| `0x70009d986c` | checks flag `+0xcf0` then builds the dd_NavDimaondDynasty_BETA path | C |
| `0x70009d99c4` | tests whether the current screen is a Diamond Dynasty nav screen by strcmp on the dd_Nav* /... | C |
| `0x70009d9d54` | returns the byte at `+0xa5` of the object (8-byte getter, one caller) | I |
| `0x70009d9d5c` | loads the `Online\Leagues\lg_Events` screen data and switches the online mode | C |
| `0x70009da250` | sets the vtable at `+0x0` from `+0x840` and copies the `+0x200` record | I |
| `0x70009da608` | clears a stack temp at `sp+0x18` then calls `f_7000ab0188` | I |
| `0x70009da654` | loads vtable slot `+0x30` of the `f_70008dc780` object, then 692 ops | I |
| `0x70009da680` | matches a screen name against `ol_ChallengeList`/Request/Review/Status, `ol_FriendList` and... | C |
| `0x70009da770` | `OnlineQueryView` slot 2 (`OnScreenEnter`): sets the host/peer cancel state fields and reads... | C |
| `0x70009dab5c` | screen-exit bookkeeping for the "`GameBoot`" screen: records time_on_screen and copies the screen... | C |
| `0x70009dada8` | `OnlineQueryView` slot 6: opens the on-screen "`Keyboard`" for text entry and runs the exit routine... | C |
| `0x70009daea8` | builds the "`In RTTS, %s %s %s`" telemetry context line from the Road-to-the-Show career state | C |
| `0x70009daff4` | sends the "`In PostSeason`" telemetry event with id 0xf through `f_70009b45d0` | C |
| `0x70009db020` | formats the franchise context line "`In Franchise, %s, %s, %d-%d, %s in %s.`" from the record and... | C |
| `0x70009db2d0` | early-returns on null pointers, else builds a string copy | I |
| `0x70009db518` | sets vtable from `+0x7e0`, tests bit 0 at `+0xa0`, frees | I |
| `0x70009db65c` | if byte global`+0xbe4` set, clears vector 0 and tail-calls `f_7000aa62a0` | I |
| `0x70009db6a4` | if byte global`+0xbe4` is set, tail-calls `f_7000aa62d4` | I |
| `0x70009db6ec` | reads `+0xc98` and `+0x958` then calls the bail_screen helper `f_70009db7f8` | I |
| `0x70009db7f8` | maps the bail option text (`ignore` / `bail_screen` / `bail_online` / `cancel` / `continue` /... | C |
| `0x70009db900` | fills the team/organisation info block from the `+0x158` singleton, with "`null`" and "... | C |
| `0x70009dc010` | dispatch helper: takes the `+0xd0` manager, then its `+0x1b8` object, and copies the payload with mem... | I |
| `0x70009dc18c` | bounds-checks `x1`-1 against 5 then dispatches to `f_7000a8d184` handlers | I |
| `0x70009dc290` | vtable `0x700219ea70` slot 0: validates, runs the notification pump and ends in a call to `f_70009db6a4` | I |
| `0x70009dc4d0` | compares the `+0x10` pointers then calls `f_7000a497a4` and returns 2 | I |
| `0x70009dc570` | empty virtual method returning 0 (vtable `0x700219ea70` slot 1, 8 bytes) | I |
| `0x70009dc578` | second empty slot that just returns 0 (same 3-slot vtable, slot 2) | I |
| `0x70009dc580` | compares the singleton from `f_70009b69f8` with `x20` and tail-calls `f_70009e15d4` on the `+0xc20` sub-o... | I |
| `0x70009dc5c4` | twin of `0x70009dc580` using `f_7000929198` and tail-calling `f_70009e1638` on the same `+0xc20` sub-object | I |
| `0x70009dc608` | `ReceiveUIEvent`: when the `+0xa98` view's `+0x18c` is set, logs the event and forwards it to `f_70015386d0` | C |
| `0x70009dc6d4` | `OnlineQueryView` slot 7 (`OnEvent`): guards on the `+0xcd8` byte, then logs and forwards the event, us... | C |
| `0x70009dc8c4` | calls `f_70009b5774` and compares its result with 2 | I |
| `0x70009dc920` | shared "`value`" attribute reader over the `+0xf18` node used by 41 writers; stashes the `value` th... | C |
| `0x70009dc9b0` | copies the value string at `+0x8` with memmove into `f_70009dcad0` | I |
| `0x70009dcad0` | clears the three qwords at the destination and reads the "`value`" of the `+0x160` child into `x0` | C |
| `0x70009dcb40` | formats a "`%s_%s%d`" lookup key with snprintf and resolves it through `f_70007df6f8` / `f_70009de510` | C |
| `0x70009dcd70` | copies the attribute block at `x1+0x5a2` into the target with strlen/memmove after the `f_7000a63c90`... | I |
| `0x70009dd4d0` | reads the count at `+0x60`, converts int to float, fills a record | I |
| `0x70009dd560` | clears the byte at `+0xec0` (one-instruction setter, no callers) | I |
| `0x70009dd568` | empty virtual method returning 0 (vtable `0x700219eaa0` slot 0 of 3) | I |
| `0x70009dd570` | empty slot returning 0 at slot 1 of the same 3-slot vtable | I |
| `0x70009dd578` | third empty slot of that 3-slot vtable: returns 0 immediately | I |
| `0x70009dd580` | sets the 16-bit field at `+0xf08` to 1 (setter, no callers) | I |
| `0x70009dd58c` | thunk: stores the `+0xbf0+0x10` pointer at `x0` and virtual-dispatches slot 1 of the `+0x8` sub-object | I |
| `0x70009dd5b4` | slot 13: builds a 3-qword result from the `+0x848` and `+0x718` sub-objects (string pointer plus type) | I |
| `0x70009dd5d8` | returns the `OnlineQueryView` object plus `0x67d` (name/string view accessor) | C |
| `0x70009dd5e4` | same `+0x67d` `OnlineQueryView` accessor reached through vtable `0x700219eac8` slot 4 | C |
| `0x70009dd5f0` | twin of `0x70009dd5b4` on the other vtable: composes the `+0x848` pointer with the `+0x718+0x10` block | I |
| `0x70009dd614` | recursively frees both children of a tree node (`+0x0`, `+0x8`) | I |
| `0x70009dd66c` | copies the 16-byte fields at `x1+0x8` and `x1+0x18` to `x0` | I |
| `0x70009dd7f4` | calls `f_70009da250` then `f_7001541118` with a stack cleanup slot | I |
| `0x70009dd820` | calls `f_70009db518` then frees the temporary via `f_70005b19d0` | I |
| `0x70009dd84c` | destructor-shaped: stores the `+0x7c8` vtable pointer, destroys the `+0x8` sub-object through slot 1,... | I |
| `0x70009dd890` | duplicate of `0x70009dd84c`: same `+0x7c8` store, slot-1 destroy and tail free; 68 bytes | I |
| `0x70009dd8d4` | virtual destructor, 4 bytes: tails straight to operator delete (vtable `0x700219ec20` slot 1) | I |
| `0x70009dd8d8` | size-guards on the `+0x18` field then allocates with operator new | I |
| `0x70009dd974` | slot 3: size-guards the `+0x18` capacity, then tail-dispatches the writer at `x1+0xc0` with a `0x18`-by... | I |
| `0x70009dd9c4` | returns the `+0x18` field of the object (size/count getter, 8 bytes) | I |
| `0x70009dd9cc` | returns the constant 6 (stream/element kind id, 8 bytes) | I |
| `0x70009dd9d4` | empty function, 5 lines: prologue and return only (vtable `0x700219ec60` slot 0) | I |
| `0x70009dd9d8` | virtual destructor stub, 4 bytes: tail operator delete (vtable `0x700219ec60` slot 1) | I |
| `0x70009dd9dc` | multiple-inheritance thunk: adjusts `x0` to `+0x10` plus the offset half at `+0x20`, then dispatches th... | I |
| `0x70009dd9f8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site with no vtable or strings | I |
| `0x70009dd9fc` | virtual destructor stub: tail operator delete for vtable `0x700219ecb0` slot 1 | I |
| `0x70009dda00` | slot 2: size-guards the `+0x18` capacity and tail-calls `f_700089b3c0` to append a `0x18`-byte element | I |
| `0x70009dda94` | slot 3: same `+0x18` size guard, then tail-dispatches the `+0xc0` writer with `0x18` bytes | I |
| `0x70009ddae4` | returns the `+0x18` count/size of the vtable `0x700219ecb0` object (8-byte getter) | I |
| `0x70009ddaec` | returns the constant 1 (element kind id, 8 bytes) | I |
| `0x70009ddaf4` | virtual destructor stub: tail operator delete for the basic_string-family vtable `0x700219ecf0` slot 1 | I |
| `0x70009ddaf8` | basic_string-like slot 2: guards the `+0x18` size, then copies the string with strlen and memmove;... | I |
| `0x70009ddd4c` | sibling writer at slot 3 of the same string vtable: same strlen/memmove copy path after the `+0x18`... | I |
| `0x70009ddeac` | getter returning the string length at `+0x18` (8 bytes, one caller) | I |
| `0x70009ddeb4` | returns the constant 2 (third element kind id, 8 bytes) | I |
| `0x70009ddebc` | slot 1: stack-saves `x0` and calls `f_7001541118` (base cleanup), then returns `x0` unchanged | I |
| `0x70009ddee0` | thunk: adds the `+0x8` base and the offset half at `+0x18`, then dispatches the virtual slot held in `x4` | I |
| `0x70009ddefc` | allocates a `0x20`-byte node, installs the vtable at `+0xd20` and copies the `+0x8`/`+0x10` fields from `x19` | I |
| `0x70009ddf40` | equality operator: compares the `+0x8` pointer and the `+0x10` pair, returns 1 only when both match | I |
| `0x70009ddf80` | recursively destroys the tree from its `+0x0` and `+0x8` children | I |
| `0x70009ddfe0` | walks the `+0x28` list matching the `+0x20` and `+0x8` keys | I |
| `0x70009de18c` | virtual destructor stub: tail operator delete (vtable `0x700219ed68` slot 1) | I |
| `0x70009de190` | thunk: base at `+0x10` plus the offset half at `+0x20`, then dispatch through the slot in `x4` | I |
| `0x70009de1ac` | slot 1: stack-saves `x0` and calls `f_7001541118` (base cleanup); 36 bytes | I |
| `0x70009de1d0` | thunk: base at `+0x8` plus the half at `+0x18`, dispatching the virtual slot held in `x2` | I |
| `0x70009de1ec` | allocates a `0x20`-byte node with the vtable at `+0xd80` and copies the two fields from `x19` | I |
| `0x70009de230` | equality comparison of the `+0x8` pointer and the `+0x10` pair; returns 1 on a match | I |
| `0x70009de270` | slot 1: calls `f_700088feb8` then tail-calls `f_70008b8530` (base destroy/cleanup) | I |
| `0x70009de294` | thunk: base at `+0x10` with the `+0x20` half, dispatch through `x4` (vtable `0x700219edc8`) | I |
| `0x70009de2b0` | slot 1: stack-saves `x0` and calls `f_7001541118` (base cleanup); 36 bytes | I |
| `0x70009de2d4` | thunk: base at `+0x8` plus the half at `+0x18`, dispatching the virtual slot in `x2` | I |
| `0x70009de2f0` | allocates a `0x20`-byte node with the vtable at `+0xde0` and copies the two fields from `x19` | I |
| `0x70009de334` | equality operator over `+0x8`/`+0x10`, returns 1 on a match; holds 3 unreachable trap sites | I |
| `0x70009de380` | compares an 8-byte key at `+0x8` with memcmp and returns match | I |
| `0x70009de510` | recursively frees a binary tree node's two children | I |
| `0x70009de584` | recursive tree destructor over the `+0x0` and `+0x8` children | I |
| `0x70009de600` | searches a container via `f_70009de730` using a stack-held key | I |
| `0x70009de730` | orders nodes by comparing the `+0x20` keys and returns the slot | I |
| `0x70009de900` | compares a length-prefixed key at `+0x8` with memcmp | I |
| `0x70009dea10` | calls `f_70009de900`, frees the found node, returns 1 | I |
| `0x70009deb00` | compares the key at `+0x8` with memcmp and returns the flag | I |
| `0x70009dec8c` | slot 1: stack-saves `x0` and calls `f_7001541118` (base cleanup) then returns | I |
| `0x70009decb0` | thunk: base at `+0x8` plus the half at `+0x18`, dispatch through `x2` (vtable `0x700219ee28`) | I |
| `0x70009deccc` | allocates a `0x20`-byte node with the vtable at `+0xe18` and copies `x19`'s `+0x8`/`+0x10` fields | I |
| `0x70009ded10` | equality comparison of the `+0x8` pointer and the `+0x10` pair; 1 when equal | I |
| `0x70009ded50` | `std::__1::uniform_int_distribution` operator(): reduces the random draw into the [lo,hi] range at... | C |
| `0x70009def04` | slot 1: stores `x0` on the stack and calls `f_7001541118` (base cleanup), 36 bytes | I |
| `0x70009def28` | thunk: adds the `+0x8` base and the `+0x18` offset half, then dispatches through `x2` (vtable `0x700219e`... | I |
| `0x70009def44` | allocates a `0x20`-byte node with the vtable at `+0xe50` and copies the two fields from `x19` | I |
| `0x70009def88` | equality operator over the `+0x8` pointer and `+0x10` pair; two trap sites, 72 bytes | I |
| `0x70009defd0` | clears `+0x48` then destroys the container elements via `f_7000011b50` | I |
| `0x70009df244` | sets the vtable and tail-calls `f_70009e06c4` with the `+0x40` field | I |
| `0x70009df290` | wrapper calling `f_70009df244` then `f_7001541118` | I |
| `0x70009df2c0` | iterates from index 0 destroying elements via `f_7000011b50` | I |
| `0x70009df520` | bails unless `x1` <= 2, then builds a `0x18`-byte record | I |
| `0x70009df600` | fills the `CoOpLobby` lineup entries (`local`, `remote1`, `remote2`) and appends the `captain_id` w... | C |
| `0x70009dfdb8` | returns 6, or reads the 32-bit field `+0xcc` when the lookup succeeds | I |
| `0x70009dfe00` | long body gated on `f_70008dc780`, allocating via `f_700154104c` | I |
| `0x70009e0110` | builds a `CoOpLobby` request once `f_70008dc780` returns an object | C |
| `0x70009e05d0` | saves `x1` and `x2`, calls `f_70008dc780`, then runs 47 ops | I |
| `0x70009e06c4` | recursive tree walk over `+0x0`/`+0x8` children with an 807-op body | I |
| `0x70009e071c` | fills the online transaction-name table (26 entries from `AllStarVoting` to `FriendsList`) into t... | C |
| `0x70009e1588` | constructor sets the vtable then tail-calls `f_70009e2b94` with `+0x10` | I |
| `0x70009e15a8` | slot 1: runs the constructor `f_70009e1588`, keeps `x19` in a stack slot and calls `f_7001541118`; 44 b... | I |
| `0x70009e15d4` | checks `+0x70` on the lookup result, then dispatches by id `+0x20` | I |
| `0x70009e1638` | looks up by the id at `+0x20` then tests the `+0x70` handle | I |
| `0x70009e1680` | slot 2 of the `Friend Request` message type: stamps time(), compares the payload and forwards the... | C |
| `0x70009e1910` | client push-notification dispatcher: reports unmatched types and refreshes the friend list, troph... | C |
| `0x70009e1c40` | Friend Request body: builds and compares the request blob (memcmp/strlen) and files it into the f... | C |
| `0x70009e22b0` | parses a presence record: `Username`, `DisplayText`, `AcctIdStr` and `OnlinePlatform` into the co... | C |
| `0x70009e24d0` | parses a league chat/news push (`username`, `type_id`, `message_time`, `sender_platform_id`,... | C |
| `0x70009e28dc` | applies a `stubs`/`wallet` reward update: reads `stubs_earned` and `stubs_platform` from the type... | C |
| `0x70009e2a1c` | builds a `system_error`/`error_info` record: strtol of the code plus the `nn::err::ErrorCode`... | C |
| `0x70009e2b94` | recursively frees a two-child tree using `f_70005b19d0` | I |
| `0x70009e2c10` | memcmp key compare, operator new, then calls `f_70009e2f10` | I |
| `0x70009e2d90` | dispatch helper that fills a vector through `f_70009e2f10` and copies elements with `f_700154104c`; 384B | I |
| `0x70009e2f10` | throws the libc++ "`vector`" length_error through `f_700000e650` after adding `0x4c0`; exception helper | C |
| `0x70009e2f30` | compares a key blob at `+0x8` with memcmp | I |
| `0x70009e3040` | recursively frees a tree, one node at a time with free | I |
| `0x70009e3080` | sets vtable from `+0xf20` and stores 16-bit 1 at `+0x8` | I |
| `0x70009e309c` | empty function, 5 lines: prologue and return only (4 bytes, one caller at `0x70009e30a0`) | I |
| `0x70009e30a0` | destroys via `f_70009e309c` then frees the object | I |
| `0x70009e30c4` | operator new child stored in the `+0x20` slot, built by `f_70009e3080` | I |
| `0x70009e310c` | forwards the `+0x20` slot object to its vtable slot `+0x8` | I |
| `0x70009e3144` | returns the pointer at `+0x20` of the global singleton (`x8` base), 22 callers | I |
| `0x70009e3154` | shows the online icon bar: logs "`Iconbar:Online icons are shown`" and calls `HideExtraInfo` | C |
| `0x70009e319c` | logs "`Iconbar:Regular screen sets are now set to shown`" and sets the `+0x8` byte on the icon-bar... | C |
| `0x70009e31d4` | unselects the online icons: logs it, clears the `+0x9` byte and moves focus to `NOFOCUS` | C |
| `0x70009e3278` | returns the `+0x9` byte (online-icons-selected flag, 17 callers, 8 bytes) | I |
| `0x70009e3280` | returns the `+0x8` byte of the icon-bar object (3 callers, 8 bytes) | I |
| `0x70009e3288` | zeroes `+0x98` and `+0xa0` then sets vtable from `+0xf40` | I |
| `0x70009e32c0` | COnlineSimulator slot 0: tail-calls the base destructor/cleanup `f_70007e10f0` | C |
| `0x70009e32c4` | destructor wrapper: `f_70009e32c0` then free | I |
| `0x70009e32e8` | operator new into the `+0x30` slot, constructed by `f_70009e3288` | I |
| `0x70009e3330` | forwards the `+0x30` slot object to vtable slot `+0x8` | I |
| `0x70009e3368` | returns the pointer at `+0x30` of the object (16-byte getter used by the simulation modules) | I |
| `0x70009e3378` | allocates 8 bytes and registers two child helper objects | I |
| `0x70009e33d8` | runs the online simulation step: logs `ONLINE SIMULATION STARTED` / kSimCheckedInAway and advance... | C |
| `0x70009e35bc` | returns the `COnlineSimulator` object plus `0xb5c` (class-name accessor, 12 bytes) | C |
| `0x70009e35c8` | slot 6: tail-calls the base helper `f_70007df4cc` (4 bytes, no own code) | I |
| `0x70009e35cc` | slot 7: tail-calls the base helper `f_70007df4d0` (4 bytes) | I |
| `0x70009e35d0` | empty virtual method, 7 lines: prologue and return only (COnlineSimulator slot 8) | I |
| `0x70009e35d8` | slot 10: composes the `+0xa68` and `+0x718+0x10` sub-objects into the caller's 3-qword result | I |
| `0x70009e35fc` | stores the static vtable pointer computed as base`+0xfa8+0x10` into the object at `x0` | I |
| `0x70009e3610` | empty function, 5 lines: prologue and return only (CChallengeModuleSimulate slot 0, 4 bytes) | I |
| `0x70009e3614` | destructor: calls `f_70009e3610` then frees | I |
| `0x70009e3638` | empty virtual method, 5 lines: prologue and return only (slot 2 of the same 12-slot vtable) | I |
| `0x70009e363c` | slot 3: runs the simulation through `f_70009e33d8` with null arguments and sets the `+0xd0` byte to 1 | I |
| `0x70009e3688` | stores the static pointer at base`+0x18+0x10` into the object at `x0` (vtable install) | I |
| `0x70009e369c` | empty constructor stub, 5 lines: prologue and return only (CChallengeModuleSync slot 0, 4 bytes) | I |
| `0x70009e36a0` | destructor then zeroes and reads the dword at `+0x8` | I |
| `0x70009e36c4` | clears the dword at `+0x8` of the CChallengeModuleSync object (slot 2 setter, 8 bytes) | I |
| `0x70009e36cc` | returns the dword at `+0x8` (CChallengeModuleSync slot 3 getter, 8 bytes) | I |
| `0x70009e36d4` | stores three 32-bit arguments at `+0x10`/`+0x14`/`+0x18` and sets vtable | I |
| `0x70009e36f0` | builds the "`arena_quests.fight`" service request: mode byte `0x24` plus a two-character code at `sp`... | C |
| `0x70009e37bc` | writes the conquest request fields `terr_id`, `terr_from`, `action`, `uuid` and `skill_level` fro... | C |
| `0x70009e390c` | vtable slot 3: checks `+0x24` mode 4 and runs the service | C |
| `0x70009e39a0` | virtual destructor stub: tail operator delete for CChallengeModuleConquestFight (4 bytes) | C |
| `0x70009e39a4` | returns the `CChallengeModuleConquestFight` object plus `0x103` (class-name accessor, 12 bytes) | C |
| `0x70009e39b0` | returns the `CChallengeModuleSimulate` object plus `0x318` (class-name accessor, 12 bytes) | C |
| `0x70009e39bc` | returns the `CChallengeModuleSync` object plus `0xb4b` (class-name accessor, 12 bytes) | C |
| `0x70009e39c8` | slot 1: stack-saves `x0` and calls `f_7001541118` (base cleanup) before returning; 36 bytes | I |
| `0x70009e39ec` | secondary-base adjustor thunk: shifts `x0` by the offset at `+0x18`/2 and tail-dispatches through the... | I |
| `0x70009e3a08` | allocates a `0x20`-byte object, installs the vtable at `+0xf8+0x10` and copies the source's `+0x8`/`+0x1`... | I |
| `0x70009e3a4c` | compares two objects by their `+0x8` pointer and the `+0x10`/`+0x18` pair; returns 1 when both match, e... | I |
| `0x70009e3a90` | builds the `stadium` and weather settings block from the keys `stadium`, `broadcastTheme` and... | C |
| `0x70009e3d90` | parses one player-settings key/value pair: compares the key against `stadium`/`timeOfDay`/... | C |
| `0x70009e3f18` | sets two vtables from `+0x8c0`/`+0x8c8` and zeroes `+0x10`, `+0x48` | I |
| `0x70009e3f84` | sets the vtable then dispatches the `+0x18` object via slot `+0x8` | I |
| `0x70009e4034` | destructor thunk: points the object at the vtable in `+0x170` and tail-dispatches the `+0x8` member i... | I |
| `0x70009e405c` | wrapper: `f_70009e3f84` then `f_7001541118` cleanup | I |
| `0x70009e4088` | builds a 64-bit constant with float bits and stores it at `+0x60` | I |
| `0x70009e40ec` | calls vtable slot `+0x10` on the `+0x10` object and clears byte `+0x20` | I |
| `0x70009e4164` | guards on the `+0x20` flag then parses the `CNETDOWNLOAD` buffer | C |
| `0x70009e428c` | parses the server maintenance block: `message`, `patch_notes_uri`, `currently_under_maintenance`... | C |
| `0x70009e44e8` | deleting-destructor thunk: installs the vtable from `+0x8d0`, then frees the `+0x8` member | C |
| `0x70009e452c` | second deleting-destructor thunk with the same `+0x8d0` vtable fixup; releases the `+0x8` member and... | C |
| `0x70009e4570` | stores the new object in slot `+0x38` and builds it via `f_70009e4ffc` | I |
| `0x70009e45b8` | forwards the `+0x38` slot object to vtable slot `+0x8` | I |
| `0x70009e45f0` | returns whether the `+0x8` vector is non-empty by divide-by-constant count | I |
| `0x70009e4650` | hex-encodes and sends the mobile auto-login request via `f_70009e47c4` | C |
| `0x70009e47c4` | once-guarded init running string escaping and reading `+0xc80`/`+0xc88` | C |
| `0x70009e4920` | iterates the `+0x8` vector reading each element's dword `+0x0` | I |
| `0x70009e4a30` | hex-encodes the request built from the `+0x8` vector | C |
| `0x70009e4c70` | searches the `+0x8` vector and returns a boolean | I |
| `0x70009e4d20` | hex-encodes the `+0x8` vector and appends it into a blob | I |
| `0x70009e4f30` | returns early when the `+0x8` vector is empty, else hex-encodes | I |
| `0x70009e4ffc` | sets the vtable, zeroes `+0x10`, calls `f_700053a690` then `f_70009e504c` | I |
| `0x70009e504c` | parses a device-info JSON document with atomic refcounts at `+0xc80`/`+0xc88` | C |
| `0x70009e5364` | sets the vtable and calls `f_70009e6000` on the `+0x8` list | I |
| `0x70009e53c0` | wrapper for `f_70009e5364` with an unwind slot and 394-op tail | I |
| `0x70009e53f0` | CDeviceInfo::`ParseJsonData`: reads the `mlbts_cred` entry's `key_id`, `device_id` and `pub_key` an... | C |
| `0x70009e57e0` | serialises the device credential `entries` (`key_id`, `device_id`, `pub_key`) back into JSON with... | C |
| `0x70009e5af0` | resizes a vector with a divide-by-constant count via `f_70009e5e00` | I |
| `0x70009e5c60` | grows the vector at `+0x0` of 20-byte elements via `f_70009e5fe8` | I |
| `0x70009e5e00` | copies a vector from `x1` with memmove and grows its storage | I |
| `0x70009e5fe8` | `std::vector` range helper: throws the length_error path for the `vector` at `+0x4c0` | C |
| `0x70009e6000` | iterates from `+0x0` applying the handler table at `+0x4f0` | I |
| `0x70009e60b4` | stores 0 at `+0x280` and calls four state helper functions | I |
| `0x70009e61a4` | sets vtable from `+0x8e8` and drives the `+0xee0` object | I |
| `0x70009e642c` | destructor wrapper for the auth plugin: calls the slot-0 teardown, then the base destructor at `sp`... | I |
| `0x70009e6458` | CPluginAuth::`RegisterAccount`: returns early when the `+0x38` session is not connected, else arms th... | C |
| `0x70009e6610` | CPluginAuth::`SetState`: when `+0x5c` differs from the new state, logs the transition and stores it back | C |
| `0x70009e668c` | CPluginAuth::Login: guards on the `+0x38` session, then sets `+0x5c` and stores the new code at `+0x158` | C |
| `0x70009e67e8` | CPluginAuth::`RecoverMLBTSUsername`: validates the session, clears the `+0x1d8` buffer and sets the +... | C |
| `0x70009e6958` | reset-password request: same session guard as recover-username but clears the `+0x160` buffer befor... | C |
| `0x70009e6ac8` | change-password request: session guard, clears the `+0x1f0` buffer and arms the request state at +0... | C |
| `0x70009e6c54` | returns whether the 32-bit field at `+0x5c` is non-zero | I |
| `0x70009e6ca0` | tests the `+0x5c` field then dispatches through vtable slot `+0x10` | I |
| `0x70009e6cc8` | destructor wrapper: releases with `f_70014c74e0`, then tail-calls the base destructor `f_70014beb10` | I |
| `0x70009e6cf0` | auth state setter: clears the `+0x248` flag, logs the CPluginAuth state change and writes `+0x5c` | C |
| `0x70009e6d44` | session-guarded state setter: only when the `+0x38` session is valid does it clear `+0x248` and updat... | C |
| `0x70009e6da0` | auth state-machine tick: only in state `+0x5c`==1 with `+0x158` in 1..6, then drives the login steps | I |
| `0x70009e79fc` | CPluginAuth::`NotifyComplete`: logs, then dispatches the `+0x48` `OnComplete` callback | C |
| `0x70009e7a40` | resolves the `+0xee0` object and queries `f_70015246ac` for validity | I |
| `0x70009e7b20` | copies the two string fields at `+0x160` and `+0x1f0` | I |
| `0x70009e7c18` | per-state auth handler: indexes `+0x5c` into the byte table at `+0xe56` and jumps to that state's han... | I |
| `0x70009e7ee0` | assigns the `+0x8` sub-object then frees the destination container | I |
| `0x70009e7f40` | copies the 16-byte field at `x1+0x8` then assigns the `+0x18` sub-object | I |
| `0x70009e7fb4` | auth plugin message pump: decodes the incoming message header and dispatches to the per-type hand... | I |
| `0x70009e8e10` | `AttemptLinkDevice2Mlbts`: builds the device-link request and passes the `true`/`false` flags | C |
| `0x70009e9184` | sets vtable from `+0x9a0` and tests bit 0 of byte `+0x90` | I |
| `0x70009e928c` | reads the flags at `+0x25b` and `+0x25a` of the `f_70009b6a1c` object | I |
| `0x70009e92c0` | CPluginAuth::`SaveCredentialsToDevice`: serialises the credentials into the CDeviceInfo reached fro... | C |
| `0x70009e96e4` | sets two vtables from `+0x9a8`/`+0x8f0` then dispatches via slot `+0x8` | I |
| `0x70009e9790` | `SendMobileAutoLogin`: RSA-encrypts the blob and copies it with strncpy, reporting an encryption fa... | C |
| `0x70009e9b20` | mobile-auto-login reply handler: checks `x1+0x28` type 2 against the `+0x158` state and advances it | I |
| `0x70009e9fb0` | thunk: points the object at the vtable in `+0x248` and tail-dispatches its `+0x8` member | I |
| `0x70009e9fd8` | selects the com.playstation.pc_as_mobile plugin using the id at `+0x58` | C |
| `0x70009ea0a0` | resolves the `+0xee0` object then copies strings with strlen and `f_70000e3b50` | I |
| `0x70009ea208` | handles a type-2 inbound message: copies `x1` into the local object and builds the reply at `+0x50` | I |
| `0x70009ea5b0` | builds the mobile auto-login request for `com.playstation.pc_as_mobile` with a time() timestamp | C |
| `0x70009eabfc` | sets vtable from `+0x9e8`, tests bit 0 at `+0x50`, frees | I |
| `0x70009eacc8` | deleting-destructor thunk: installs the vtable from `+0x910`, releases the `+0x8` member, tails to free | C |
| `0x70009ead0c` | duplicate deleting-destructor thunk for the same `+0x910` vtable; frees the `+0x8` member | C |
| `0x70009ead50` | sets vtable from `+0x9f0` and tests bit 0 of byte `+0x80` | I |
| `0x70009eae6c` | sets vtable, tests bit 0 at `+0x168`, then zeroes `+0x8` through `+0x28` | I |
| `0x70009eb0c8` | destructor wrapper: stores `x0` on the stack and calls the base-class destructor helper `f_7001541118` | I |
| `0x70009eb0ec` | this-adjustor thunk: shifts `x0` by the `+0x18` offset and tail-dispatches through the `x2` vtable slot | I |
| `0x70009eb108` | allocates a `0x20`-byte copy: installs the `+0x268` vtable and copies the `+0x8` and `+0x10` fields | I |
| `0x70009eb14c` | compares two objects by the `+0x8` pointer and the `+0x10`/`+0x18` pair, returning 1 on equality | I |
| `0x70009eb18c` | clears the object: byte `+0x0`, the `+0x28` pointer and both 16-byte pairs at `+0x8` and `+0x18` | I |
| `0x70009eb1a0` | zeroes a `0x1c`-byte header then clears the `+0x1b0` field | I |
| `0x70009eb2b0` | initialises with `f_7001530e78` and builds records via `f_70009eb6d0` | I |
| `0x70009eb6d0` | copies the 24-byte header from `x1` then inserts via `f_70009ef2a0` | I |
| `0x70009eb9b0` | compares a length-prefixed key from `x1` using memcmp | I |
| `0x70009ebe30` | sets vtable from `+0xa00` and releases the `+0x248` object | I |
| `0x70009ec10c` | CPluginChallenge destructor wrapper: slot-0 teardown then the base destructor at `sp+0x18` | I |
| `0x70009ec138` | returns the first element of the `+0x2a0` vector or null | I |
| `0x70009ec158` | returns `+0x450` when the vector is empty, else element `+0x10` | I |
| `0x70009ec174` | returns the dword `+0x8` of the first `+0x2a0` element | I |
| `0x70009ec194` | returns the dword `+0xc` of the first `+0x2a0` element | I |
| `0x70009ec1b4` | returns `+0x468` when empty, else the element field at `+0x28` | I |
| `0x70009ec1d0` | when dword `+0x240` equals 1, tail-dispatches to a computed pointer | I |
| `0x70009ec218` | returns false unless mode `+0x240` is 2, then checks `+0xa10` | I |
| `0x70009ec2a4` | mode-2 gate at `+0x240` then a 162-op body using `+0xa10` | I |
| `0x70009ec320` | vtable slot 4 tail thunk straight into `f_70014e75d0` | I |
| `0x70009ec328` | sends the matchmaking challenge request and reports a failed send with the challenge-request erro... | C |
| `0x70009ec5cc` | empty function, 5 lines: prologue and return only, no operations | I |
| `0x70009ec5d0` | hex-encodes the challenge message from `+0xa38` and sends it | C |
| `0x70009ec7c0` | builds a request from the `+0xa38` array and sends it via `f_70009eeab0` | I |
| `0x70009ec908` | sets flag bit 0x2 on the request and gates on bit 11 | I |
| `0x70009eca90` | request variant reusing the `+0xa38` table with the bit-11 gate | I |
| `0x70009ecbf4` | request variant that ORs 2 into the flags and tests bit 11 | I |
| `0x70009ecd58` | formats the challenge request text with snprintf before sending | C |
| `0x70009ecfd4` | formats a request with snprintf and appends it via `f_70009ef660` | C |
| `0x70009ed1d4` | builds a large request from the `+0xa38` table, tail-calls `f_7001539c80` | I |
| `0x70009ed5f0` | challenge state setter: virtual call on slot `+0x60`, then logs the state change and warns the sess... | C |
| `0x70009ed664` | challenge timeout check: compares the `+0x250` deadline with the clock and logs an error when it ex... | C |
| `0x70009ed6e8` | challenge reply-entry handler: clears `+0x250` and processes the `kMatchSessionReady` message | C |
| `0x70009ed9f0` | matches a reply against the challenge records and moves the matching ones with memmove | I |
| `0x70009edd2c` | challenge result handler: on an empty opponent list logs the no-opponents error and fails the match | C |
| `0x70009ede38` | on state change copies the `+0x20` message into the `+0x30` slot | I |
| `0x70009ee0a0` | scans the `+0x8d8` vector comparing entries with memcmp | I |
| `0x70009ee2d0` | match-start handler: copies the match payload into `+0x2b8` and transitions to `kMatchReady` | C |
| `0x70009ee6f0` | copies the request from `x1` and dispatches to the challenge handlers | I |
| `0x70009ee920` | switches on subtype byte `+0x8` (4 or `0x62`) to pick a handler | I |
| `0x70009eea48` | match-ready follow-up: copies `x20+0x20` into `+0x2b8`, reads the `+0x240` counter and logs the transition | C |
| `0x70009eeab0` | sends the request: flag word to `+0xd0` then `f_700153b120` | I |
| `0x70009eeec0` | sets vtable from `+0xa70` and releases the `+0x118` object | I |
| `0x70009eef9c` | forwards to vtable slot `+0x60` of the object at `+0x0` | I |
| `0x70009eefd8` | sets vtable from `+0xaf0` and forwards `x1` to `f_7001538750` | I |
| `0x70009ef050` | computes the element count of the `+0x8d8` to `+0x8e0` vector | I |
| `0x70009ef070` | bounds-checks index `x1` against the `+0x8d8` vector and returns the element | I |
| `0x70009ef0b8` | counts how many of the flags at `+0x528`/`+0x5a0`/`+0x870` are set | I |
| `0x70009ef11c` | indexes a `0x78`-byte record into the table at `+0x518` | I |
| `0x70009ef138` | matches the `+0x520` pointer against the `+0x1a0` field from `f_70008dc780` | I |
| `0x70009ef230` | sets vtable from `+0xa80` then calls vtable slot `+0x60` | I |
| `0x70009ef268` | same forwarder: vtable from `+0xa80` then slot `+0x60` | I |
| `0x70009ef2a0` | inserts the `x1` to `x2` range into a container via `f_70009ef3d0` | I |
| `0x70009ef3d0` | searches the tree comparing the `+0x20` key at `x1` | I |
| `0x70009ef598` | destructor wrapper: stores `x0` and calls the base destructor helper `f_7001541118` | I |
| `0x70009ef5bc` | this-adjustor thunk for the `x2` vtable slot: shifts `x0` by the `+0x18` offset and tail-dispatches | I |
| `0x70009ef5d8` | allocates a `0x20`-byte copy with the `+0x3a0` vtable and copies the source's `+0x8`/`+0x10` fields | I |
| `0x70009ef61c` | compares two objects by the `+0x8` pointer and the `+0x10`/`+0x18` pair, returning a bool | I |
| `0x70009ef660` | copies the vector from `+0x0` to `+0x10` with memmove | I |
| `0x70009ef7f0` | large container body ending in `f_70009efda4` and a `+0x4c0` call | I |
| `0x70009efda4` | `std::vector` range helper: throw path for the `vector` at `+0x4c0` | C |
| `0x70009efdc0` | 350-op container body copying elements with memmove via `f_70009f00c4` | I |
| `0x70009f00c4` | second `std::vector` range helper for the `+0x4c0` `vector`; throw path only | C |
| `0x70009f00e0` | chat send helper: rejects payloads of `0x800` bytes or more, copies the payload with memcpy and sen... | C |
| `0x70009f02b0` | same bounded chat send used by the challenge system when it adds an entry to the challenge list | C |
| `0x70009f03c8` | zeroes `+0x48` and `+0x60` and sets vtable from `+0xb00` | I |
| `0x70009f0420` | destroy path walking the `+0x40` list and freeing both trees | I |
| `0x70009f0528` | destructor wrapper: runs the list and tree teardown, then the base destructor | I |
| `0x70009f0560` | dispatches the virtual call at `x1` vtable`+0x10` then 85 ops | I |
| `0x70009f0720` | virtual dispatch on `x1` plus vtable from `+0xb10`, then frees | I |
| `0x70009f08f0` | checks the `+0x60` handle then returns 1 | I |
| `0x70009f09c0` | walks the `+0x60` list via `+0x20` links and frees each node | I |
| `0x70009f0a98` | builds a message from the `+0xb18` template and tail-dispatches slot `+0x18` | I |
| `0x70009f0b18` | vtable slot 4 tail thunk into `f_70014cb9d0` | I |
| `0x70009f0b20` | slot 5 handler: dispatches through the `+0xb18` vtable, walks the returned list and compares each +... | I |
| `0x70009f0c28` | slot 6 wrapper: places the `+0xb20` vtable entry on the stack and forwards to `f_7001530fb0` | I |
| `0x70009f0c60` | slot 11 dispatcher: virtual call on `x1`, then compares the answer with the `+0xb28` counter | I |
| `0x70009f0d78` | recursively frees both children of a list node | I |
| `0x70009f0dd0` | recursively frees the tree children then the node | I |
| `0x70009f0e28` | conductor-wait setup: resets the `+0xb48` vtable, calls `f_7000913540` and zeroes the `+0xe0` deadline... | I |
| `0x70009f0ec4` | same conductor-wait setup on the party-manager path, storing only the single `+0xe0` value | I |
| `0x70009f0f60` | installs the `+0xb48` vtable and the `+0xb58` second base, then calls `f_70008f5de8` on the `+0xe8` object | I |
| `0x70009f0fe0` | destructor wrapper around `f_70009f0f60`, then the base destructor at `sp+0x18` | I |
| `0x70009f100c` | sends the conductor query: stamps `+0xf0` from the `+0xf8` clock and reports a failed send | C |
| `0x70009f1294` | vtable slot 4 tail thunk into `f_7001506250` | I |
| `0x70009f129c` | conductor-query entry: only sends when the `+0x38` session is connected, else returns | I |
| `0x70009f12d4` | unconditional 5-line tail-call into the conductor-query sender from vtable slot 7 | I |
| `0x70009f12d8` | conductor timeout check: if `+0xf0` is set, compares the elapsed `+0xf8` clock against `0x4e21` (20001) | I |
| `0x70009f1400` | slot 11 dispatcher: virtual call on `x1` then compares the answer with the `+0xb50` counter | I |
| `0x70009f14ec` | gates on `f_700092ce50` and a `+0x8` range check, tail-calls `f_70015351a4` | I |
| `0x70009f15cc` | gates on `f_700092ae20` then sends via `f_700153520c` | I |
| `0x70009f1728` | builds a formatted text reply: strlen, memmove and snprintf into the buffer at `+0x10` | I |
| `0x70009f19e0` | sets vtable from `+0xb78` then dispatches on the type at `+0x238` | I |
| `0x70009f1d28` | destructor wrapper: slot-0 teardown then the base destructor, with trap sites present | I |
| `0x70009f1d60` | formats the `+0x30` float for display when it is above zero; skips the whole body when it is not | I |
| `0x70009f1e90` | handles a message with payload at `x1+0x38` and notifies `f_70009f21c0` | I |
| `0x70009f2198` | compares the two dwords at `+0x30` and returns -1, 0 or 1 | I |
| `0x70009f21c0` | checks the `+0x200` handle then walks the list via `f_70009f3720` | I |
| `0x70009f2410` | collects entries and sorts them with qsort | C |
| `0x70009f2ea0` | 313-op handler walking and freeing a list then sending via `f_70008e4170` | I |
| `0x70009f33c8` | sends a chat message: stores the type at `+0x68` then transmits | C |
| `0x70009f3498` | builds the 8-byte chat header from `+0x68` and logs it | C |
| `0x70009f3500` | compares the byte from `f_70008e8f3c` with `x1` and returns an offset | I |
| `0x70009f3550` | parses the string with strlen and atoi, returning the buffer | C |
| `0x70009f3668` | returns the string data pointer: inline `+0x11` when the `+0x10` short-string flag is clear, else the... | I |
| `0x70009f3680` | recursively destroys the list from the `+0x0`/`+0x8` links | I |
| `0x70009f3720` | walks the `+0x8` linked list freeing each node | I |
| `0x70009f3800` | clears `+0x18` and builds a multi-part message over 311 ops | I |
| `0x70009f3d80` | requires the `f_70009b7f00` and `f_70009b69f8` results, then `f_70009f7680` | I |
| `0x70009f3eec` | slot handler: installs the `+0xb98` vtable, allocates `0x61` bytes and forwards to `f_70009f7680` | I |
| `0x70009f3fe8` | wrapper: `f_70009f3eec` then unwind via `f_7001541118` | I |
| `0x70009f4014` | logs the HRD session connection success message | C |
| `0x70009f4024` | logs the HRD session connection failure message | C |
| `0x70009f4034` | logs an HRD roster change, choosing the `ADDED` or `REMOVED` word for the player | C |
| `0x70009f407c` | home-run-derby roster handler: switches on the virtual message type and calls the add/remove/upda... | I |
| `0x70009f4290` | builds one message section (365 ops) via `f_70009f7594` | I |
| `0x70009f48e0` | builds another message section, comparing the `+0x5c` counter | I |
| `0x70009f4f60` | compares the counter `+0x694` with `x19+0x10` and forwards | I |
| `0x70009f5080` | copies a message payload with memcpy into `f_70009f6e30` | I |
| `0x70009f5540` | builds a message with the constant `0x34db` magic via `f_70009f7594` | I |
| `0x70009f5710` | builds another message section (174 ops) via `f_70009f7594` | I |
| `0x70009f5a34` | copies the `+0x8` sub-object via `f_70009f7a50` and checks `+0x18` | I |
| `0x70009f5a90` | loads the vector at `x21+0x14` and builds the message via `f_70009f7594` | I |
| `0x70009f5b90` | logs a disconnect and tears down the session's connections and objects | C |
| `0x70009f5dc0` | checks whether the `+0x8` string uses the inline buffer at `+0x10` | I |
| `0x70009f5ea0` | compares string storage: inline buffer at `+0x10` versus heap pointer | I |
| `0x70009f5efc` | logs the `%s` Disconnected. message and tears down the connection | C |
| `0x70009f60a0` | builds `XBLWEB` auth string via strlen and memmove | C |
| `0x70009f62f8` | tests flag `+0x62` then calls `f_70016703f0` and `f_7001667b2c` | I |
| `0x70009f65b0` | builds `XBLWEB` string using flags `+0x62` and `+0x63` | C |
| `0x70009f6774` | tests flags `+0x62`/`+0x63` then calls `f_70009b7f00` and `f_70008f5360` | I |
| `0x70009f67f8` | stores byte at `+0x60`, tail-calls `f_70009f65b0` when bit set | I |
| `0x70009f6808` | stores flag `+0x61`, checks `+0x62`/`+0x63`, calls `f_70008f5360` | I |
| `0x70009f6870` | checks pointer `+0x18` and flag `+0x61`, compares floats | I |
| `0x70009f6910` | walks list `+0x8`..`+0x10` then clears `+0x58` and `+0x61` | I |
| `0x70009f6990` | walks vector `+0x8`..`+0x10` and returns element | I |
| `0x70009f6a00` | checks `+0x18` and `+0x60`, clears `+0x60`, returns 1 | I |
| `0x70009f6b10` | tests `f_7001323614` result then calls `f_7001323654` | I |
| `0x70009f6d90` | walks container `+0x8`..`+0x10` comparing entries | I |
| `0x70009f6e00` | indexes 32-bit table at `+0x38` by `x1`, returns 5 or 7 | I |
| `0x70009f6e30` | loads pointer `+0x10` then tail-calls `f_7001668ba0` | I |
| `0x70009f7198` | forwards constants `0x61` then `0x213` to `f_70005e6830` | I |
| `0x70009f7208` | reads flag `+0x62` then calls `f_700166f15c` with `+0x4a0` | I |
| `0x70009f72c4` | dispatches on `x0` values `0x47`/`0x61`/`0x1a9` to `f_70009f7208` | I |
| `0x70009f7430` | returns 0 when `x1`<7, else calls `f_70009f7594` | I |
| `0x70009f7594` | zero-fills `0x28`-byte record from data at `+0x760` | I |
| `0x70009f7618` | destructor wrapper: stores `x0` and calls the base destructor helper | I |
| `0x70009f763c` | getter returning the 32-bit field at `+0x9ac` | I |
| `0x70009f764c` | destructor wrapper for the sibling vtable `0x700219f560`: stores `x0` and calls the base destructor | I |
| `0x70009f7670` | getter returning the 32-bit field at `+0x9b0` | I |
| `0x70009f7680` | recursively frees tree nodes at `+0x0` and `+0x8` | I |
| `0x70009f76f8` | destructor wrapper for vtable `0x700219f598`: stores `x0` and calls the base destructor | I |
| `0x70009f771c` | this-adjustor thunk for the `x1` vtable slot: shifts `x0` by the `+0x18` offset and tail-dispatches | I |
| `0x70009f7738` | allocates a `0x20`-byte copy with the `+0x588` vtable and copies the source's `+0x8`/`+0x10` fields | I |
| `0x70009f777c` | compares two objects by the `+0x8` pointer and the `+0x10`/`+0x18` pair | I |
| `0x70009f77bc` | destructor wrapper for the basic_string helper vtable: stores `x0` and calls the base destructor | I |
| `0x70009f77e0` | allocates a `0x20`-byte string-like copy: installs the `+0x5c0` vtable and copies `+0x8`/`+0x10` | I |
| `0x70009f7824` | string assignment helper: strlen plus memmove into the buffer, then releases the old storage and... | C |
| `0x70009f7944` | compares fields `+0x8` of two objects, returns bool | I |
| `0x70009f7984` | destructor wrapper for vtable `0x700219f608`: stores `x0` and calls the base destructor | I |
| `0x70009f79a8` | this-adjustor thunk for the `x3` vtable slot: shifts `x0` by the `+0x18` offset and tail-dispatches | I |
| `0x70009f79c4` | allocates a `0x20`-byte copy with the `+0x5f8` vtable and copies the source's `+0x8`/`+0x10` fields | I |
| `0x70009f7a08` | compares two objects by the `+0x8` pointer and the `+0x10`/`+0x18` pair; two trap sites | I |
| `0x70009f7a50` | walks nodes via `+0x20` links, calls `f_70000571c0` | I |
| `0x70009f7b58` | installs vtable from `+0x630`, zeroes `+0x40` and `+0x50` | I |
| `0x70009f7b90` | installs vtable `+0xc70` then tail-calls `f_70014f13c0` | I |
| `0x70009f7c3c` | destructor wrapper: slot-0 teardown (vtable `+0xc70`) then the base destructor | I |
| `0x70009f7c70` | appends to the `+0x40` vector: stores `x1` into `+0x58` and grows the storage through `f_7000895588` | I |
| `0x70009f7e5c` | clears the `+0x58` slot to zero; tiny 7-line setter called from three places | I |
| `0x70009f7e64` | slot 4: passes the int at `+0xc78` and the object at `+0xc80` to `f_70014f13c0` | I |
| `0x70009f7e80` | allocates `0x20` bytes, calls `f_70014f47d8`, tail `f_70009f81a0` | I |
| `0x70009f7eac` | slot 5 handler: calls `f_70014f3fcc`, dispatches the `+0x10` object virtually and releases with f_700... | I |
| `0x70009f7f40` | slot 6 handler: calls `f_70014f408c` then compares the `+0x40` range before releasing | I |
| `0x70009f7fc0` | slot 11: virtual call on `x1`, then walks the `+0x9b8` list and tail-calls the insert helper `f_70009f`... | I |
| `0x70009f8128` | auth event handler reading object `+0x10` via `f_70014f4a70` | C |
| `0x70009f81a0` | hash-table insert: derives a bucket from the element count and grows or rehashes the array at `+0x0` | I |
| `0x70009f847c` | vector range helper at `+0x4c0`: length_error check, then tail-call the element handler `f_70009f8490` | C |
| `0x70009f8490` | allocates `0x10` bytes, zeroes `+0x48`/`+0x60`, stores at `+0x40` | I |
| `0x70009f8504` | service destructor: installs the `+0xc98` vtable, releases the `+0x70` object and the pool, then f_70... | I |
| `0x70009f8560` | destructor wrapper around `f_70009f8504` plus the base destructor at `sp+0x18` | I |
| `0x70009f858c` | returns the service name pointer at `+0xa1d`, whose text is `Service` | C |
| `0x70009f8598` | constant getter returning 9, the service type id | I |
| `0x70009f85a0` | increments 32-bit counter at `+0x68`, saturating | I |
| `0x70009f85c0` | sends a service request: marshals the `+0x10` name into the message and reports a failed send | C |
| `0x70009f88f0` | finds an existing service request in the `+0x60` list by its `+0x20` key and re-sends it | I |
| `0x70009f8a70` | reads pair at `+0xca0`, calls `f_70014bdbb8` | I |
| `0x70009f8af0` | allocates string from `+0xf08` data using strlen | I |
| `0x70009f8ba0` | reads tagged pointer `+0x10` and calls `f_70009f9d30` | I |
| `0x70009f8c24` | slot 4 wrapper: calls `f_70015043a0` then tail-calls `f_7001505770` | I |
| `0x70009f8c4c` | slot 5 handler: dispatches through the `+0xcb0` vtable and copies the `+0x98` field into the request | I |
| `0x70009f8cf0` | service tick: walks the pending list at `+0x8`..`+0x40` and times out or retries entries | I |
| `0x70009f9070` | slot 11: dispatches the reply and updates the dialogs object handed to `f_70016527d8` | C |
| `0x70009f95d0` | traverses list at `+0x10` calling `f_70008e4f68` | I |
| `0x70009f9968` | recursively frees tree nodes via `+0x0` and `+0x8` | I |
| `0x70009f9a04` | recursively destroys nodes at `+0x0` and `+0x8` | I |
| `0x70009f9a80` | builds service-request error record from buffer `+0x8` | I |
| `0x70009f9be0` | same error-record copy path using `LD64[x23+0x8]` | I |
| `0x70009f9d30` | walks node list `+0x8`, calls `f_70000571c0`, frees nodes | I |
| `0x70009f9e10` | installs vtable from `+0xce8`, stores `+0x10` and `+0x18` | I |
| `0x70009f9eb4` | CRaidManager constructor: installs the vtable, zeroes `+0x10`/`+0x18`/`+0x28`/`+0x30` and logs | C |
| `0x70009f9f1c` | CRaidManager destructor: logs, exits the current raid and releases the sub-objects | C |
| `0x70009f9f8c` | `ExitCurrentRaid`: leaves the game session only when the `+0xc8`/`+0xc9` flags say one is active | C |
| `0x70009fa010` | CRaidManager teardown walking `+0x8`..`+0x10` list | C |
| `0x70009fa2b0` | calls CRaidManager destructor then operator delete `f_7001541118` | C |
| `0x70009fa2dc` | replaces pointer at `+0x70` with new CRaidManager | C |
| `0x70009fa32c` | loads pointer at `+0x70` and dispatches vtable slot 1 | I |
| `0x70009fa364` | picks the `AvailableRaids` or `InProgressRaids` array by a flag and adds the raid entry to it | C |
| `0x70009fa3f0` | reads one raid entry's `Name`, `Description`, `Timed`, `TimeText` and `IsCoop` fields for the rai... | C |
| `0x70009fa7d0` | calls `f_7001538750` then checks count `+0x38`, stores pair | I |
| `0x70009fa8f0` | iterates vector `+0x8`/`+0x10` when count `+0x38` >= 1 | I |
| `0x70009fa9d0` | returns element or 0 from vector at `+0x8`/`+0x10` | I |
| `0x70009faa50` | scans vector `+0x8`/`+0x10`, returns match or 0 | I |
| `0x70009faac0` | checks count `+0x38` then calls `f_7000a7bb80` on `+0x698` | I |
| `0x70009fac10` | parses the `raid` list reply into entries: `name`, `description`, `texture` and `entry_fee` | C |
| `0x70009fb1e8` | parses `RAID_PLAYERS`: allocates a `0x70` player record and fills `name`/`valid` | C |
| `0x70009fb400` | parses `RAID_REWARD%d` blocks into `reward` rows with `display`, `use_bar`, `type` and `rarity` | C |
| `0x70009fbc60` | parses `RaidProgress`: `State`, `EquippedPerks` and the `item` list with `type_id` | C |
| `0x70009fcd00` | reads the `RaidProgress` node's `Data`/`Node`/`State`/`MomentId` into the progress object at `+0x70` | C |
| `0x70009fcf58` | calls `f_70009b69f8`/`f_70009a6de4` then `f_70009fff00` | I |
| `0x70009fcfc4` | builds a comma-separated player-id list with the `,%lu` format into the string buffer | C |
| `0x70009fd390` | clears byte `+0x58` and returns whether it was set | I |
| `0x70009fd3b0` | parses the raid result: `Rewards` items, `stubs` and `score_modifier`, including failure rows | C |
| `0x70009fdc00` | fills the raid progress node with `TeamId`, `State`, `Data` and `MomentId` | C |
| `0x70009fdd60` | destructor: vtable from `+0x7a0`, frees pointer `+0x10` | I |
| `0x70009fddac` | `RemovePlayer`: finds player via `f_70009b69f8`, then `f_7000a000b0` | C |
| `0x70009fdf04` | `RaidGameSession`::`AddPlayer`: appends a `0x60`-byte player record and logs the join | C |
| `0x70009fe080` | `RaidGameSession`::`RemovePlayer`: finds the player record by id and erases it | C |
| `0x70009fe20c` | `RaidGameSession`::`OnConnect`: logs once and sets the `+0xc8` connected flag | C |
| `0x70009fe258` | `OnDisconnect`: clears state, tail-calls `f_7000944024` | C |
| `0x70009fe290` | `RaidGameSession`::`OnDisconnect`: logs, clears the session hook and the `+0x20` flag | C |
| `0x70009fe360` | applies the equipped perk ids, logging `Perk Id[%d] was not found` for each miss | C |
| `0x70009fe5d8` | zero-initialises `0x28`-byte subobject with vtable from `+0x760` | I |
| `0x70009fe600` | destructor: sets vtable `+0x760`, frees member `+0x8` | I |
| `0x70009fe6d4` | destructor wrapper then operator delete via `f_7001541118` | I |
| `0x70009fe700` | destructor clearing `+0x118` member via `f_70009fee08` | I |
| `0x70009fe898` | destructor `f_70009fe700` plus operator delete | I |
| `0x70009fe8c4` | installs vtable `+0xcf0`, loops over `+0x20` member | I |
| `0x70009fe938` | destructor: vtable `+0xcf0`, frees `+0x20` list | I |
| `0x70009fe9b8` | destructor: vtable `+0xd08`, frees `+0x10` member | I |
| `0x70009fea14` | recursive tree free handling, then calls `f_70009fedf4` | I |
| `0x70009fea70` | copies a vector of strings: memmove with a `0x40`-byte stride plus basic_string copies | C |
| `0x70009fed44` | vtable `+0x7c0`, frees `+0x38` when flag `+0x28` set | I |
| `0x70009fed94` | destructor: vtable `+0xd00`, frees `+0x28`-guarded member | I |
| `0x70009fedf4` | vector range helper at `+0x4c0`, then tail-call the element handler `f_70009fee08` | C |
| `0x70009fee08` | recursively frees list nodes then calls `f_7000a5e75c` | I |
| `0x70009fee70` | copies a vector into the object: stride and bucket math, then tail-call `f_700091468c` | I |
| `0x70009ff178` | `std::vector` range helper for the `+0x4c0` `vector` with one trap site | C |
| `0x70009ff190` | `AddPlayer`: copies player record with memmove, grows vector | C |
| `0x70009ff434` | vector range helper at `+0x4c0`, then tail-call `f_70009ff448` | C |
| `0x70009ff448` | initialises `0x48`-byte object with vtable from `+0xd28` | I |
| `0x70009ff484` | destructor: vtable `+0xd28`, frees `+0x38` and `+0x20` trees | I |
| `0x70009ff4c0` | destructor `f_70009ff484` then operator delete | I |
| `0x70009ff4ec` | clamps the starting-score difference at `+0x8` to be non-negative and warns when the player starts... | C |
| `0x70009ff540` | finds session via `f_70009b69f8` then reads field `+0x20` | I |
| `0x70009ff5d0` | adds byte `x1` into counter at `+0x8` | I |
| `0x70009ff5e8` | adds byte `x1` into counter at `+0x9` | I |
| `0x70009ff600` | compares counters `+0x8`/`+0x9` against limits at `+0xc` | I |
| `0x70009ff630` | large vector rebuild using memmove and `f_7000a00308` | I |
| `0x70009ffc70` | checks size `+0x40` equals 2 and folds list `+0x30`/`+0x38` | I |
| `0x70009ffcf0` | looks up session then builds response with `f_7000011b50` | I |
| `0x70009ffdf0` | when `x2` equals 4 stores it at entry `+0x28` | I |
| `0x70009ffea0` | finds node by key, writes bytes `+0x29` and `+0x2a` | I |
| `0x70009fff00` | appends record to `+0x38` list, stores byte `+0x2f` | I |

</details>
<details>
<summary><code>0x7000a00000</code> to <code>0x7000a3ffff</code> · 513 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000a000b0` | frees list at `+0x38` walking `+0x20` links | I |
| `0x7000a00258` | recursively frees two-child tree nodes | I |
| `0x7000a002b0` | recursive two-child tree free then `f_7000a0031c` path | I |
| `0x7000a00308` | vector range helper at `+0x4c0`, then tail-call `f_7000a0031c` | C |
| `0x7000a0031c` | zero-fills `+0x30`..`+0x50` and initialises subobject `+0x78` | I |
| `0x7000a003a4` | tests `f_700092ce50` twice then parses via `f_7000a00750`/`f_7000a00880` | I |
| `0x7000a006f0` | bounds-checks reader, advances offset `+0xc`, returns 1 | I |
| `0x7000a00750` | reads length-prefixed field from reader, advances offset `+0xc` | I |
| `0x7000a00880` | reads length-prefixed field, advances reader offset `+0xc` | I |
| `0x7000a009ac` | large parser: two `f_700092ae20` checks then `f_7000a00f30` | I |
| `0x7000a00ea8` | returns remaining byte count and advances offset `+0xc` | I |
| `0x7000a00f30` | parses field from reader, advances offset `+0xc` | I |
| `0x7000a01080` | parses field then clears target `+0x0`/`+0x10`/`+0x20` | I |
| `0x7000a01194` | clears the object: the `+0x20` int and the 16-byte pairs at `+0x0` and `+0x10` | I |
| `0x7000a011a4` | checks `f_700092ce50` then advances reader offset `+0xc` | I |
| `0x7000a01298` | bounds-checks reader, advances offset `+0xc`, returns 1 | I |
| `0x7000a012f8` | checks `f_700092ae20` then parses field, advances offset | I |
| `0x7000a01448` | destroys three `0x28`-byte subobjects at `+0x0`/`+0x28`/`+0x50` | I |
| `0x7000a01474` | parses two subobjects at `+0x0` and `+0x28` | I |
| `0x7000a014c4` | parses two subobjects at `+0x0` and `+0x28` via `f_7000a012f8` | I |
| `0x7000a01514` | zero-initialises record from `+0x8` through `+0x88` | I |
| `0x7000a01540` | long field parse from reader `x1` using `f_700092fe24` | I |
| `0x7000a0185c` | large field parser calling `f_700092ffac` | I |
| `0x7000a01c6c` | zeroes two `0x8c`-byte records at `+0x8` and `+0x94` | I |
| `0x7000a01cb8` | parses record via `f_7000a01540`, advances offset `+0xc` | I |
| `0x7000a01e20` | parses field from reader, advances offset `+0xc` | I |
| `0x7000a01f4c` | parses field via `f_7000a0185c`, advances offset `+0xc` | I |
| `0x7000a02190` | parses field from reader, advances offset `+0xc` | I |
| `0x7000a022a4` | zero-initialises `0x3c`-byte record | I |
| `0x7000a022bc` | reads 4-byte field from reader `x1`, advances `+0xc` | I |
| `0x7000a02450` | parses variable-length field, advances reader offset `+0xc` | I |
| `0x7000a02754` | zeroes two `0x3c`-byte records at `+0x0` and `+0x3c` | I |
| `0x7000a02778` | parses record at `+0x0` then optionally `+0x3c` | I |
| `0x7000a027b8` | parses record at `+0x0` then optionally `+0x3c` | I |
| `0x7000a027f8` | zero-initialises `0x7c`-byte record | I |
| `0x7000a02820` | checks `f_700092ce50` then parses fields via `f_7000a01298` | I |
| `0x7000a02a8c` | checks `f_700092ae20` then parses fields, clears target | I |
| `0x7000a02dec` | clears the `+0x0` pointer and the 16-byte pair at `+0x8` | I |
| `0x7000a02df8` | reads 4-byte field, advances reader offset `+0xc` | I |
| `0x7000a02f40` | parses variable-length field from reader `x1` | I |
| `0x7000a0318c` | zero-initialises `0x70`-byte record | I |
| `0x7000a031b0` | checks two `f_700092ce50` flags then `f_7000a006f0` | I |
| `0x7000a0339c` | checks `f_700092ae20` twice then parses fields | I |
| `0x7000a0362c` | clears the object: `+0x28` int, `+0x0` pointer and the pairs at `+0x8` and `+0x18` | I |
| `0x7000a03640` | checks `f_700092ce50` then parses field, advances offset | I |
| `0x7000a03794` | parses long field after `f_700092ae20` check | I |
| `0x7000a039c0` | zero-initialises record then calls `f_7000a02dec`/`f_7000a0362c` | I |
| `0x7000a03a40` | large record parser chaining `f_7000a02820` and `f_7000a031b0` | I |
| `0x7000a04020` | large parser for record array, range check `+0x90` | I |
| `0x7000a04940` | iterates vector with constant stride, calls `f_7000a07d40` | I |
| `0x7000a04a20` | iterates vector with constant stride, calls `f_7000a080b0` | I |
| `0x7000a04afc` | parses record then accesses `+0x150` subobject | I |
| `0x7000a04b3c` | parses array then tests `+0x150`, tails `f_700092ce50` | I |
| `0x7000a04b7c` | small tail-call helper into `f_700092ce50` | I |
| `0x7000a04b8c` | small tail-call helper into `f_700092ae20` | I |
| `0x7000a04b9c` | zero-initialises `0x78`-byte record, fills with `x8` | I |
| `0x7000a04bd4` | bounds-checks reader then parses via `f_7000a04da0` | I |
| `0x7000a04da0` | compares reader length, copies element into caller buffer | I |
| `0x7000a04ea4` | parses array via `f_7000a05170` after `f_700092ae20` check | I |
| `0x7000a05170` | bounds-checks reader then calls `f_700097e8f0` per element | I |
| `0x7000a052bc` | zero-initialises `0xf0`-byte object, stores `x8` at `+0x0`/`+0x30` | I |
| `0x7000a052ec` | long parse of 2-byte field via `f_7000a05914` | I |
| `0x7000a05914` | reads 2-byte field from reader, advances offset `+0xc` | I |
| `0x7000a05974` | long variable-length field parse via `f_7000a0609c` | I |
| `0x7000a0609c` | returns remaining length from reader, updates offset `+0xc` | I |
| `0x7000a06100` | zero-initialises `0x48`-byte record | I |
| `0x7000a06118` | long 2-byte-field parse via `f_7000a05914` | I |
| `0x7000a06694` | long parse via `f_7000a0609c` | I |
| `0x7000a06cf4` | parses record via `f_7000a052ec` and `f_7000a06118` | I |
| `0x7000a06f74` | parses subrecords via `f_7000a05974` and `f_7000a06694` | I |
| `0x7000a07380` | parses vector of records via `f_7000a06cf4` with stride constant | I |
| `0x7000a07570` | parses record via `f_7000a06f74` after `f_7000a07710` | I |
| `0x7000a07710` | iterates vector, calls `f_7000a08400` and frees elements | I |
| `0x7000a077f0` | copies string and vector elements with memset and memmove | I |
| `0x7000a07a90` | copies string records into vector via memmove | I |
| `0x7000a07d2c` | vector range helper at `+0x4c0`, then tail-call `f_7000a07d40` | C |
| `0x7000a07d40` | copies records, calls `f_7000a07f54` per element | I |
| `0x7000a07f40` | vector range helper at `+0x4c0`, then tail-call `f_7000a07f54` | C |
| `0x7000a07f54` | copies string field with memmove, allocates via `f_70000e3894` | I |
| `0x7000a080b0` | rebuilds vector with memset, calls `f_7000a082c0` | I |
| `0x7000a082ac` | vector range helper at `+0x4c0`, then tail-call `f_7000a082c0` | C |
| `0x7000a082c0` | copies string with memmove and frees via `f_70000e3894` | I |
| `0x7000a08400` | copies records, calls `f_7000a08614` per element | I |
| `0x7000a08600` | vector range helper at `+0x4c0`, then tail-call `f_7000a08614` | C |
| `0x7000a08614` | copies `0x20`-byte record with memcpy and memmove | I |
| `0x7000a08764` | looks up indexed value in `+0x678` table via `+0xd30` | I |
| `0x7000a08830` | getter: indexes the table at `+0xd30` with (`x0` >> 3) and returns the 32-bit entry | I |
| `0x7000a08844` | zeroes fields at `+0x78`, `+0x7c` and `+0x1b8` block | I |
| `0x7000a08884` | checks session `+0xc8`, calls `f_70009b7c80`, clears `+0x10` | I |
| `0x7000a088d0` | formats names into game-log text via `f_7001844100` | C |
| `0x7000a09080` | large game-log writer reading table `+0xd40` | I |
| `0x7000a0a284` | returns `x0 + 0x80`, the pointer to the sub-object at `+0x80` | I |
| `0x7000a0a290` | reads `+0x678` table and emits log lines | I |
| `0x7000a0a508` | reads `+0x678` table entry index and posts stats | I |
| `0x7000a0a630` | box-score writer: emits the `%d,%d,%d` stat lines from the game log at `+0x998` | C |
| `0x7000a0bde0` | copies vector of records via `f_7000a08614` | I |
| `0x7000a0bf30` | builds score-poster request with `INV_ANON` and posts it | C |
| `0x7000a0c170` | builds score-record string with strlen and memmove | I |
| `0x7000a0c620` | builds the pinch-hitter text `%s%s, PH-%s` from the substitution record | C |
| `0x7000a0cd38` | reads `+0x998` field, calls `f_700181c83c` and `f_700185dcb0` | I |
| `0x7000a0ce20` | formats the pinch-hit line `%c - Batted for %s in the %s.` for the play log | C |
| `0x7000a0d120` | formats the pinch-run line `%d - Ran for %s in the %s.` | C |
| `0x7000a0d420` | formats the pitcher decision text: (W, d-d), (L, d-d), (S, d), (H, d) or (BS, d) | C |
| `0x7000a0dd40` | formats innings pitched as `%d.%d` (outs converted to thirds) into the buffer | C |
| `0x7000a0dec0` | formats a player stat line `%s %d (%d)%s` for the box score | C |
| `0x7000a0ebe0` | copies vector records with memmove and `f_70000e3894` | I |
| `0x7000a0edf0` | iterates vector, calls `f_7000a07f54` per record | I |
| `0x7000a0ef40` | copies vector records and calls `f_7000a0f08c` | I |
| `0x7000a0f08c` | posts the finished score and reports a failed post with the failed-transaction count and NP id | C |
| `0x7000a0f31c` | constructs six subobjects at `+0x0`, `+0x108` and `+0x2a8` | I |
| `0x7000a0f390` | builds the post-game summary for an `EXHIBITION` game and skips simulated games with no log | C |
| `0x7000a0ffb0` | large merge comparing 32-bit fields at `+0x110`/`+0x114` | I |
| `0x7000a11c10` | reads string field from reader, advances offset `+0xc` | I |
| `0x7000a11cb4` | copies `+0xd50` into field `+0x68` then tails `f_700183dda0` | I |
| `0x7000a11cd0` | copies vector of records calling `f_7000a08614` | I |
| `0x7000a11e50` | copies string records into vector with memmove | I |
| `0x7000a12150` | copies vector records calling `f_7000a07f54` | I |
| `0x7000a122d0` | copies records then tails `f_7001838f3c` | I |
| `0x7000a12450` | vtable slot 282: stores the 32.0 and 2.0 parameter doubles at `+0x1c0+0x50` and starts the render task | I |
| `0x7000a12584` | parses all six subrecords, returns true only if all succeed | I |
| `0x7000a12624` | parses six subrecords then dispatches through virtual slot 1 | I |
| `0x7000a126c4` | thunk: points the object at the vtable in `+0x840` and tail-dispatches its `+0x8` member | I |
| `0x7000a126ec` | constructor copying string, vtable from `+0xd68` | I |
| `0x7000a127d0` | destructor: vtable `+0xd68`, frees members | I |
| `0x7000a1293c` | destructor wrapper calling `f_7000a127d0` then operator delete | I |
| `0x7000a12970` | transaction runner: requires the context to be idle, checks the NP and service plugin, then runs... | C |
| `0x7000a13064` | `LoadPrototypeResponse`: builds `FRONTEND/UI_PROTO/%s/%s.xml` and parses it once under a guard | C |
| `0x7000a13298` | matches a pool reply by its `+0x20` id, handling the `timedout`, `status` and `message` keys | C |
| `0x7000a136b0` | forwards member `+0x8` to `f_70008dc830` with arg `+0x48` | I |
| `0x7000a136ec` | CContentDownloader::Cancel looks up then calls `f_70009f8ba0` | C |
| `0x7000a13724` | copies string member `+0x80` into new string via memmove | I |
| `0x7000a13830` | allocates strlen`+0x10` bytes, copies string, calls `f_7000a13954` | I |
| `0x7000a13954` | forwards three arguments to `f_7000a13ad0` | I |
| `0x7000a13980` | deleting-destructor thunk: installs the `+0xd60` vtable, releases the `+0x8` member, tails to free | C |
| `0x7000a139c4` | duplicate deleting-destructor thunk for the same `+0xd60` vtable; frees the `+0x8` member | C |
| `0x7000a13a08` | destructor wrapper: stores `x0` and calls the base destructor helper `f_7001541118` | I |
| `0x7000a13a2c` | this-adjustor thunk for the `x2` vtable slot: shifts `x0` by the `+0x18` offset | I |
| `0x7000a13a48` | allocates a `0x20`-byte copy with the `+0x860` vtable and copies the source's `+0x8`/`+0x10` fields | I |
| `0x7000a13a8c` | compares two objects by the `+0x8` pointer and the `+0x10`/`+0x18` pair, one trap site | I |
| `0x7000a13ad0` | copies string with memmove, calls `f_7000a13bf0` | I |
| `0x7000a13bf0` | stores vtable `+0xd88` into slot `+0x4e0`, tail `f_70000001d0` | I |
| `0x7000a13c58` | constructs variant type 1 holding byte at `+0x10` | I |
| `0x7000a13c78` | constructs variant type 2 holding 32-bit `+0x10` | I |
| `0x7000a13c98` | constructs variant type 3 holding 32-bit `+0x10` | I |
| `0x7000a13cb8` | constructs variant type 4 holding 64-bit `+0x10` | I |
| `0x7000a13cd8` | constructs variant type 5 holding 64-bit `+0x10` | I |
| `0x7000a13cf8` | constructs variant type 6 with zero field `+0x10` | I |
| `0x7000a13d18` | constructs type-8 variant, strcpy string at `+0x10` | I |
| `0x7000a13d6c` | constructs type-8 variant by strcpy of `x1` | I |
| `0x7000a13dec` | constructs variant holding memcpy buffer of `x2` bytes | I |
| `0x7000a13e48` | destroys variant, switches on type field `+0x8` | I |
| `0x7000a13ea0` | variant destructor wrapper then operator delete | I |
| `0x7000a13ecc` | compares variants: type `+0x8` then memcmp payload | I |
| `0x7000a13fbc` | constructs type-1 variant with vtable `+0xd98`, compares key | I |
| `0x7000a13ff0` | installs the `+0xd98` vtable then walks the `+0x10` list comparing each node pointer with `x22` | I |
| `0x7000a140a8` | static-init thunk: calls `f_7000a13ff0`, registers destructor `f_7001541118` | I |
| `0x7000a140e0` | compares node `+0x10` with `+0x8`, calls tree walk `f_7000a156a4` | I |
| `0x7000a14188` | string-keyed map helper: strlen, memmove, compares via `f_7000a15720` | I |
| `0x7000a14360` | string-keyed map helper: strlen, memmove, compares via `f_7000a15720` | I |
| `0x7000a14538` | string-keyed map helper: strlen, memmove, compares via `f_7000a15720` | I |
| `0x7000a14710` | string map helper: strlen, `+0x10` adjust, memmove, `f_7000a15720` | I |
| `0x7000a148e8` | string map helper: strlen, `+0x10` adjust, memmove, `f_7000a15720` | I |
| `0x7000a14ac0` | string map helper: clears stack slot, strlen, memmove, `f_7000a15720` | I |
| `0x7000a14c98` | string map helper: strlen, `+0x10` adjust, memmove, `f_7000a15720` | I |
| `0x7000a14e70` | string map helper: strlen, `+0x10` adjust, memmove, `f_7000a15720` | I |
| `0x7000a15048` | four-argument string map helper: strlen, memmove, `f_7000a15720` | I |
| `0x7000a15228` | string map helper: strlen, memmove, two `f_70000e3894` cleanups | I |
| `0x7000a15440` | acquires locks via `f_700151a1e4`/`f_700151a238`, iterates container at `+0x10` | I |
| `0x7000a156a4` | recursively destroys binary tree nodes through `+0x0` and `+0x8` links | I |
| `0x7000a15720` | tree search by string key: memcmp at every node | I |
| `0x7000a15830` | tree search or insert by string key: memcmp then `f_7000011b50` | I |
| `0x7000a159c0` | finds node by memcmp, clears the returned `0x7d`-byte result | I |
| `0x7000a15ad0` | initialises an `0x80`-byte struct: vtable from `+0x560` and every field from `+0x10` through `+0x7d` zeroed | I |
| `0x7000a15b10` | updates profile record at `+0x84`, calls `f_7000a15e8c` and `f_7000d1e89c` | I |
| `0x7000a15e8c` | clamps the float field at `+0x70` to an int, minimum 1 | I |
| `0x7000a15f40` | reads object at `+0x128`, compares state via `f_7000d1cc04`, returns flag | I |
| `0x7000a1613c` | constructs object: vtable at `+0x0`, zero-fills `+0x8` through `+0x4d` | I |
| `0x7000a16174` | zero-initializes fields `+0x10` to `+0x78` and writes the vtable | I |
| `0x7000a161e0` | sets vtable from `+0xda0`, walks node tree `f_7000a1b860` | I |
| `0x7000a16390` | static-init thunk: calls `f_7000a161e0`, registers `f_7001541118` | I |
| `0x7000a163c0` | large handler: `0xff` sentinel then `f_70008d8e80`/`f_7000a1ba20` dispatch | H |
| `0x7000a166f0` | parses the moment result into `success`/`failed` with `reward_stubs`, `reward_xp` and `moment_id` | C |
| `0x7000a17740` | loads record, calls `f_7000a6d008`/`f_7000a6cb20`, reads `+0x64` | I |
| `0x7000a17b3c` | returns whether the byte at `+0x60` equals 1 | I |
| `0x7000a17b50` | resets object: `+0x60`=`0xff`, `+0x62`=0, rewrites range at `+0x18` | I |
| `0x7000a17d74` | defaults to -1.0f, tests flag bits, calls `f_700048fdd8` | I |
| `0x7000a17e10` | builds the at-bat summary text using the `On Base` and `Outs` labels | C |
| `0x7000a184f8` | formats text with snprintf then stores the string via memmove | I |
| `0x7000a18814` | flag-gated: tests bits, reads `+0x18`, calls `f_7000d1f840` | I |
| `0x7000a18900` | walks the linked list at `+0x18` calling `f_7001859b00` per node | I |
| `0x7000a189a0` | searches list from `+0x30` for a matching node via `f_7001859b00` | I |
| `0x7000a18a80` | loads state via `f_7000d1cc04` and jumps to worker `f_7000a18db0` | I |
| `0x7000a18db0` | huge profile-load worker: iterates records via `f_700183f6e4`/`f_700183e8e0` | H |
| `0x7000a1b130` | tail lookup `f_70005e6830`(`0x200`, table`+0xda8`, 0) | I |
| `0x7000a1b148` | handles event id `0x200`, tests the global at `+0xfd0` | I |
| `0x7000a1b1b4` | tail lookup `f_70005e69d0`(`0x200`, table`+0xda8`, 0) | I |
| `0x7000a1b1c8` | maps a small string to an enum: compares the length with 2 and 1 and returns 3 or 4 | I |
| `0x7000a1b27c` | fills the team stat record keyed `SAVE`, `GAMES`, `HOLD`, `HITS`, `WALKS` and `RUNS` | C |
| `0x7000a1b860` | recursively destroys node tree, then tails `f_7000a1bba0` | I |
| `0x7000a1b8c0` | copies a stat vector: stride math with the `0xf0f0` and `0xe1e1` multipliers then `f_70008d8c0c` | I |
| `0x7000a1ba20` | second stat-vector copy with different stride constants, tail-call into `f_7000a1bba0` | I |
| `0x7000a1bba0` | vector range helper at `+0x4c0`, then tail-call `f_7000a1bbb4` | C |
| `0x7000a1bbb4` | constructs object: vtable from `+0xfc8`, zeroes `+0xc` through `+0x50` | I |
| `0x7000a1bc00` | constructor: vtable from `+0xdb0`, subobject init `f_7000a16174` | I |
| `0x7000a1bc38` | releases the `+0xb8` sub-object, installs the `+0xdb0` vtable and tail-calls `f_7000a161e0` | I |
| `0x7000a1bc80` | virtual call through the object at `+0xb8`, slot `+0x8` | I |
| `0x7000a1bcb4` | static-init thunk: calls `f_7000a1bc38`, registers `f_7001541118` | I |
| `0x7000a1bce0` | forwards to `f_7000a163c0` on subobject `+0x10`, then `f_7000a17b50` | I |
| `0x7000a1bd14` | replaces the handler at `+0xb8` after a virtual slot `+0x8` call | I |
| `0x7000a1bd60` | copies twelve fields from the argument into the object at `+0xb8` | I |
| `0x7000a1bdf8` | sets vtable from `+0x918` and stores the argument at `+0x8` | I |
| `0x7000a1be10` | empty function, 5 lines: prologue and return only, reached only from `0x7000a1be14` | I |
| `0x7000a1be14` | static-init thunk: calls `f_7000a1be10`, registers `f_7001541118` | I |
| `0x7000a1be40` | queries table `+0xdc0` for ids `0x11e` and `0x11f`, then `f_7001530da4` | I |
| `0x7000a1bf58` | message dispatcher: reads the `+0xee0` queue and forwards to the pool and file helpers | I |
| `0x7000a1c4a8` | removes ids `0x11e`/`0x11f`/`0x130` from the table at `+0xdc0` | I |
| `0x7000a1c590` | request setup: `f_7001530da8`/`f_7001538750` then `f_7000a1d0c0` | I |
| `0x7000a1c910` | dispatches handler chain at `+0x728` via `f_70009b69f8`/`f_7001323654` | I |
| `0x7000a1d0c0` | state step: stores state at `+0x0`, tests the `+0x118` pointer | I |
| `0x7000a1d37c` | checks `+0x408` pointer, calls `f_70015246ac` then `f_7000a1d3e8` | I |
| `0x7000a1d3d4` | vector range helper at `+0x4c0`, then tail-call `f_7000a1d3e8` | C |
| `0x7000a1d3e8` | builds a `std::string` via strlen/memmove, calls `f_7000a1d4dc` | I |
| `0x7000a1d4dc` | string-keyed insert at `+0x8`, tails `f_7000a1d6bc` | I |
| `0x7000a1d6bc` | releases the `+0x60` resource through `f_700058d1e0` and clears that slot | I |
| `0x7000a1d778` | static-init thunk: calls `f_7000a1d6bc`, registers `f_7001541118` | I |
| `0x7000a1d7a4` | texture download start: calls `f_7000a1dd40` `ReadTexturesDiskOnline` | C |
| `0x7000a1d830` | live-content disk load: builds the platform LIVE path and reports hashed disk asset name collisions | C |
| `0x7000a1dd40` | `ReadTexturesDiskOnline`: counts the `texture_cache.xml` `file` entries and starts the texture loader | C |
| `0x7000a1e230` | locks via `f_700151eb1c`, clears trees `f_7000a21638`/`f_7000a21698` | I |
| `0x7000a1e2a0` | container erase: compares `+0x40` with `+0x8`, calls `f_70009b567c` | I |
| `0x7000a1e3c8` | static-init thunk wrapping `f_7000a1e230`, tails `f_700151eb1c` | I |
| `0x7000a1e3f4` | 7-line forwarder: tail-calls `f_700151eb1c` with `x0+0x8` | I |
| `0x7000a1e3fc` | 7-line forwarder: tail-calls `f_700151eb24` with `x0+0x8` | I |
| `0x7000a1e404` | MD5-check state step: `f_7000a1e440` then `f_7000a1e700` | C |
| `0x7000a1e440` | download state step: on an MD5 pass moves to kStateDisc, otherwise starts the server download | C |
| `0x7000a1e700` | download state machine error/advance via `f_7000a210c0` | C |
| `0x7000a1e864` | texture compress path guarded by `+0x60`, calls `f_700129da3c` | C |
| `0x7000a1e944` | returns whether the field at `+0x50` is non-zero under lock | I |
| `0x7000a1e990` | reads the pointer at `+0x30` under lock, returns early if null | I |
| `0x7000a1ea20` | decodes the downloaded image with libwebp then advances state | C |
| `0x7000a1eae0` | queues a texture download from its `content_url` and `name` into the live-content list | C |
| `0x7000a1ece0` | erases map entries at `+0x28`/`+0x30` and frees the nodes | I |
| `0x7000a1f030` | inserts a string key into tree `f_7000a1d4dc` after `f_70018a38a0` | I |
| `0x7000a1f270` | rewrites the `texture_cache.xml` `file` list with the downloaded entries and logs the final XML size | C |
| `0x7000a1f540` | strcmp-keyed tree lookup or insert using `f_7000a1d3e8` | I |
| `0x7000a1f7c0` | prunes cache entries over the size cap and logs each one it drops | C |
| `0x7000a1fb10` | webp download state handler: on an MD5 pass moves to kStateDisc, else erases the map entry and se... | C |
| `0x7000a206c0` | texture hunt: checks the disk for the file and starts the download when it is missing | C |
| `0x7000a20d60` | thread-local init for `TextureSet`::s_bEnableAddToGlobalList, walks `+0xeb8` | C |
| `0x7000a20dc8` | computes a file's MD5 and compares it with the target hash, logging the mismatch | C |
| `0x7000a210c0` | download completion: on an MD5 failure removes the dead entry, otherwise drops or flags the entry | C |
| `0x7000a2144c` | builds a map entry from the string at `+0x10`, clears tree `f_7000a21638` | I |
| `0x7000a21638` | recursively frees a map subtree via `f_7000a1d6bc` | I |
| `0x7000a21698` | recursively walks the tree calling `f_70009b55d0` on each node | I |
| `0x7000a216f8` | `std::vector` length_error throw helper: adds `+0x4c0` to `x0` and calls the exception routine `f_700000`... | C |
| `0x7000a21710` | long container walk: saves `x19`-`x28`, steps elements with `x21` = `x19 - 0x10` and calls `f_7000a220c0`/f... | I |
| `0x7000a220c0` | indexes a byte table by count/16, clamps to 5, `f_7000a224c0` | I |
| `0x7000a224c0` | compares the keys at `+0x8` and swaps the two 16-byte entries | I |
| `0x7000a22670` | insertion sort over 16-byte elements, threshold `0x11` | I |
| `0x7000a22a14` | recursively destroys node tree, tail `f_70015410b4` | I |
| `0x7000a22a6c` | constructor: vtable from `+0xdf0`, zeroes `+0x18` and `+0x10` | I |
| `0x7000a22a90` | container iterator compare: writes the sentinel (`x8+0x10`) at `x21` then branches on pointer equalit... | I |
| `0x7000a22b48` | static-init thunk: calls `f_7000a22a90`, registers `f_7001541118` | I |
| `0x7000a22b80` | logs "`CFaceScanCache : Added scan %s.`" after adding a face scan, calling `f_7000a23a80` and f_700... | C |
| `0x7000a22c68` | sets the vtable pointer from `+0x9b0` into the object | I |
| `0x7000a22c80` | copies the string list at `+0x10`, terminates via ST8, `f_7001538cc4` | I |
| `0x7000a22d20` | loads a saved face scan through the `".dat"` path helper and logs the loaded byte count or the load... | C |
| `0x7000a22fa4` | builds the face-scan file name from `f_7001538a18` hex digits plus "`.dat`" and NUL-terminates the... | C |
| `0x7000a230c0` | tests whether the string at `+0x8` is empty, returns bool | I |
| `0x7000a23140` | queues a face-scan download through the CFaceScanCache helpers | C |
| `0x7000a23268` | checks whether a scan already exists in the cache and otherwise logs "... | C |
| `0x7000a23374` | starts the CNET download for a face scan (buffer size log via `f_70009b59b8`) and reports started o... | C |
| `0x7000a234f8` | adds the downloaded scan to the cache after checking the download state at `+0x28` and logs added o... | C |
| `0x7000a23778` | builds the "`player_creations`" path with `f_70008dc780`/`f_70008dc084` and copies it with memmove at... | C |
| `0x7000a239e4` | sets vtable from `+0x9b0` then calls `f_7001541118` | I |
| `0x7000a23a18` | recursively destroys node tree, tail `f_70015410b4` | I |
| `0x7000a23a80` | face-scan list build: `f_7001538cc4` then long insert body | H |
| `0x7000a23bcc` | resets the "`universalProfile`" object: zeroes `+0x218` and calls six small setters (`f_7000a38ad0`..... | C |
| `0x7000a23f2c` | fills the offensive XP grant table (hit, perfectHit, extraBases, runs, homeRun, homeRunDerby) fro... | C |
| `0x7000a24520` | fills the difficulty option list ("`Hitting Difficulty`", "`options[hitting_difficulty]`") into t... | C |
| `0x7000a24eb0` | virtual teardown: clears fields `+0xa880` through `+0xabe8` | I |
| `0x7000a25440` | sets byte `+0xac42` when the argument is 0 or 6 | I |
| `0x7000a2545c` | flag-gated (`+0x48`) teardown of the pointer at `+0x58` | I |
| `0x7000a25520` | frees the list at `+0x18` after comparing node pointer `+0x20` | I |
| `0x7000a25670` | destroys list at `+0x18`, compares `+0x20`, calls `f_7001541118` | I |
| `0x7000a257b8` | vtable thunk: adjusts this by `-0x8` and tail-calls the teardown `f_7000a24eb0` (slot 0 of vtable 0x7... | I |
| `0x7000a257c0` | deleting destructor for vtable `0x700219f9e0` slot 1: runs teardown `f_7000a24eb0` then frees via f_7... | I |
| `0x7000a257ec` | deleting destructor variant for vtable `0x700219fa18` slot 1: this = `x0 - 0x8`, teardown then f_7001... | I |
| `0x7000a2581c` | lookup id `0xdd` in table `+0xe10` then a long handler | I |
| `0x7000a259a0` | collects the game's XP grants (fielding Error/Putout, baserun stolenBase/taggedOut, offensive run... | C |
| `0x7000a26494` | removes ids `0xdd`/`0x258`/`0x5e` from the table at `+0xe10` | I |
| `0x7000a265d0` | returns the 32-bit field at `+0xa5b8` as an int | I |
| `0x7000a265e0` | flag-gated query via `f_70008e04b0`, returns through `f_7000490070` | I |
| `0x7000a26774` | formats the "`UNIVERSAL PROFILE: VALUE[%d]`" debug line from the counter at `+0xa5b8` and prints it... | C |
| `0x7000a26858` | stat update: argument 3 switches path, reads the field at `+0x23c` | I |
| `0x7000a26ac8` | reads record at `+0x128` via `f_7000d1f640`, tests field `+0x10` | I |
| `0x7000a26b40` | reads object at `+0x728`, tests the 32-bit field `+0x170` | I |
| `0x7000a26b90` | iterates the vector at `+0xa750`, calls `f_70018a38a0` | I |
| `0x7000a26c20` | adds offensive XP grants by name (plate appearance, hit, extraBases, homeRun, strikeout) through... | C |
| `0x7000a27098` | looks an XP grant up by prefix (`offensive`/`baserun`/`defensive`/`fielding`) with strstr and war... | C |
| `0x7000a2727c` | checks the grant table at `+0xa4e8`, calls `f_7001824b74` | I |
| `0x7000a27390` | parses the "`universal_profile`" `response` into the `+0xa808` struct: `level`, `display_level` and... | C |
| `0x7000a27b9c` | reads a `stat` record and keeps the client and game-best values ("`client_value`", "... | C |
| `0x7000a280e0` | multiplies field `+0x240` by `+0xa4dc`, stores float at `+0x248` | I |
| `0x7000a280fc` | multiplies field `+0x240` by `+0xa4e4`, stores float at `+0x24c` | I |
| `0x7000a28118` | parses the "`response`" node into `x0`'s object via `f_7000a62db4`, which reports a failed parse | C |
| `0x7000a28220` | applies the "`universal_profile`" JSON to the profile: `client_xp` plus the league/dd/playnow/pla... | C |
| `0x7000a29aa0` | flag-gated (`+0xf0`) teardown of the object at `+0x100` | I |
| `0x7000a29c74` | applies the `wallet` JSON: `currency_earned`, `currency_platform`, `currency_other` and... | C |
| `0x7000a29ec4` | formats two ints into the text field at `+0xa5b8` | C |
| `0x7000a29f50` | parses the "`%d-%d`" pair kept at `+0xa558` into two integers with atoi and memmove-based string ha... | C |
| `0x7000a2a1d0` | giant profile serialise: floats regs 8-15, `f_700181a6bc`/`f_700181c83c` | H |
| `0x7000a2c790` | giant profile deserialise loop over records via `f_700183f6e4` | H |
| `0x7000a2f4c0` | classifies the training mode from `f_7001826310` and logs `DEMO_MODE`, HRD or `TRAININGMODE_INVALID` | C |
| `0x7000a2f930` | walks the profile container via `f_7000a38010`/`f_7000a37c90` then frees | I |
| `0x7000a2fcf0` | checks the grant at `+0x260`, calls `f_7000a2727c` and `f_70008e04b0` | I |
| `0x7000a2fec0` | increments the float counter at `+0xa510+0x14c`, calls `f_7000a2ffb0` | I |
| `0x7000a2ffb0` | profile banner update via `f_7000a3a9c8`, `f_7000a3a7bc`, `f_7000a38b40` | C |
| `0x7000a30328` | clears `+0xa4a0` flag, calls `f_70009b6920` chain, tail `f_7000a14360` | H |
| `0x7000a30390` | second "`universal_profile`" parser: writes `level`/`display_level`/`prestige_anim` into the stru... | C |
| `0x7000a30dc4` | stashes the `client_currency_wallet_purchased`/earned values from the wallet at `+0xa5b8` and tails... | C |
| `0x7000a30eb0` | stores the byte at `+0x223` then grants XP via `f_7000a360c0` | I |
| `0x7000a30f84` | queries `f_7001824b74`(4), stores result at `+0x594` if below 3 | I |
| `0x7000a31024` | sets `+0x221` flag, XP path `f_7000d1cc04` then `f_7001539c80` | I |
| `0x7000a310bc` | clears the `0x2c0`-byte client_mission_ids array at `+0xa8f8` with memset | C |
| `0x7000a310d0` | virtual async-write callback: logs "`UNIVERSAL PROFILE async file write COMPLETE`" then tails f_7... | C |
| `0x7000a31100` | async file write bookkeeping: clears the busy byte at `+0x278`, logs the queued count and starts th... | C |
| `0x7000a31230` | `COMPLETE` callback for the 9-slot vtable copy: this = `x0 - 0x8`, logs and tails `f_7000a31100` | C |
| `0x7000a31260` | `STOPPED` callback: logs "`UNIVERSAL PROFILE async file write STOPPED`" and tails the queue bookkee... | C |
| `0x7000a31290` | 9-slot `STOPPED` callback: this = `x0 - 0x8`, logs and tails `f_7000a31100` | C |
| `0x7000a312c0` | `FAILED` callback: logs "`UNIVERSAL PROFILE async file write FAILED`" and tails the queue bookkeeping | C |
| `0x7000a312f0` | 9-slot `FAILED` callback: this = `x0 - 0x8`, logs and tails `f_7000a31100` | C |
| `0x7000a31320` | inserts a record into the container at `+0x298` via `f_70004c8db0` | I |
| `0x7000a313e8` | passes the SSO string at `+0x10` to `f_7000947048` | I |
| `0x7000a3146c` | compares the SSO string via `f_7000947048`, returns match flag | I |
| `0x7000a314f0` | compares the "`category_name`"/"`texture_name`" fields of an entry at `+0x245` against wanted names... | C |
| `0x7000a31748` | stores id at `+0xa840` then tails `f_7000948bdc` | I |
| `0x7000a31764` | bit test in the 64-bit mask at `+0xac10`, or byte table `+0xa848` | I |
| `0x7000a31784` | returns bit `x1` of the 64-bit flag word at `+0xac10` | I |
| `0x7000a31798` | sets bit index in the mask at `+0xac10`, calls `f_7000948748` | I |
| `0x7000a317ec` | appends a client trigger mission id to the `0xae`-entry array at `+0xa8f8`, logging when the vector i... | I |
| `0x7000a31830` | formats a key with snprintf and appends it to a string list | I |
| `0x7000a319b0` | adds an entry to vector `+0xa750`, warns on empty name | C |
| `0x7000a31c90` | compares the argument string with memcmp and copies the match | I |
| `0x7000a31e50` | parses the "`challenge_options`" JSON from the gameroom `response`: `min_length`, `max_length` an... | C |
| `0x7000a32200` | parses an integer with atoi into the container via `f_7001539890` | I |
| `0x7000a32440` | test-and-clear the byte flag at `+0x226`, returns the old value | I |
| `0x7000a32458` | formats an id with snprintf then calls `f_70008e52b0` | I |
| `0x7000a32500` | picks one of two constant strings and converts it with atoi | I |
| `0x7000a32560` | parses a float with atof into the field at `+0xa6f0` | I |
| `0x7000a32630` | updates the string field at `+0xa6f0`, `0x10`-byte op `f_7001c20160` | I |
| `0x7000a326d0` | walks the "`tendency_games`" array, matching keys with the "`UPR_`" prefix via strncmp | C |
| `0x7000a32b84` | zeroes the six universal_profile time slots at `+0x40`..`+0x98` and qsorts the `0x10`-byte records | C |
| `0x7000a32d88` | computes a packed value into out param `x2` from `0x5180`/`0xe10` | I |
| `0x7000a33070` | loads singleton at `+0xee0`, rebuilds icon list via `f_7000a33150` | I |
| `0x7000a33150` | allocates `0x20` bytes via `f_7001541064`, inserts via `f_7000a33280` | I |
| `0x7000a33280` | clears `+0x218` and rebuilds entries via `f_7000a33330` | I |
| `0x7000a33324` | returns 0 | I |
| `0x7000a33330` | updates grant data at `+0xa694` then tails `f_7000a36518` | I |
| `0x7000a3357c` | adds a tutorial entry, warns on empty via `f_7000a3a844` | C |
| `0x7000a33800` | strcmp-keyed lookup over `std::string` keys, frees on miss | I |
| `0x7000a33950` | lock-guarded profile field update via `f_700151b270` | H |
| `0x7000a33b78` | records the daily XP cap hit: stores the cap at `+0x184`, clears `+0x188` and shows a "`Warning`" dialog | C |
| `0x7000a33cf0` | formats the profile screen values, substituting "`Missing Value`" when a stat is absent | C |
| `0x7000a34350` | finds or creates the string entry at `+0xa720`, calls `f_70008bf980` | I |
| `0x7000a345e0` | finds or creates the string entry at `+0xa750`, calls `f_70008bf980` | I |
| `0x7000a34870` | walks a string container using strlen only, frees on replace | H |
| `0x7000a34b30` | container update via `f_7000a389cc` init and `f_70004c8db0` | H |
| `0x7000a350f8` | flag-gated (`+0xa7d8`) insert into the container via `f_70004c8db0` | I |
| `0x7000a352a0` | copies the 32-bit field at arg`+0x8` to `+0xa840` | I |
| `0x7000a352b0` | copies the string at arg`+0x10` into the map at `+0xa7d8` | I |
| `0x7000a355a8` | validates the server's time-played answer (delta vs `0x28`), logs the invalid-response message and... | C |
| `0x7000a356d4` | stores argument fields at `+0xac08` through `+0xac10` | I |
| `0x7000a35700` | gates XP awards (team change, training mode, options explorer, playgo) and logs "... | C |
| `0x7000a35d1c` | queries `f_70017c2350` for availability, returns a bool | I |
| `0x7000a35f70` | erases vector elements, compares `+0x8` with `+0x10`, `f_7000a38608` | I |
| `0x7000a360c0` | accumulates the float at `+0xabb8` then converts it to int | I |
| `0x7000a36240` | inserts into the containers at `+0x298` and `+0xa6c8` | I |
| `0x7000a36320` | copies a name into `+0xabb8` and inserts via `f_7000a38620` | I |
| `0x7000a36518` | dispatches on argument <= `0x15` into grant tables at `+0xa694` | I |
| `0x7000a36948` | clears the table entry at `+0xac44` indexed by the argument | I |
| `0x7000a36964` | clears the table entry at `+0xac6c` for arg < 3, returns 0 | I |
| `0x7000a36980` | empty function, 5 lines / 4 bytes: prologue and return only; no-op slot 2 of vtable `0x700219fa18` | I |
| `0x7000a36984` | empty function, 5 lines / 4 bytes: prologue and return only; no-op slot 3 of vtable `0x700219fa18` | I |
| `0x7000a36988` | empty function, 5 lines / 4 bytes: prologue and return only; no-op slot 4 of vtable `0x700219fa18` | I |
| `0x7000a3698c` | constant virtual getter: returns 0 (slot 8 of vtable `0x7002185db0`) | I |
| `0x7000a36994` | flag-gated (`+0x60`) teardown of the pointer at `+0x70` | I |
| `0x7000a36a50` | recursively destroys node tree, tail `f_70015410b4` | I |
| `0x7000a36ac8` | recursively walks and destroys tree nodes | I |
| `0x7000a36b60` | recursively frees tree nodes with minimal per-node work | I |
| `0x7000a36bb8` | recursive tree comparison returning an equality flag | I |
| `0x7000a36c30` | destructor stub for vtable `0x700219fa70` slot 1: saves this on the stack and calls `f_7001541118` | I |
| `0x7000a36c54` | virtual dispatch thunk: recreates the adjusted this (`x8` + `x9`>>1) and tail-dispatches the slot in `x3` | I |
| `0x7000a36c70` | allocates `0x20` bytes with `f_7001541064`, installs the vtable pointer at `+0xa60+0x10` and copies the... | I |
| `0x7000a36cb4` | iterator equality operator: compares the `+0x8` pointers and then the 16 bytes at `+0x10` of two iter... | I |
| `0x7000a36d00` | extracts the vector at `+0x0` into an entry via `f_7000a36f84` | I |
| `0x7000a36f84` | `std::vector` length_error throw helper at `+0x4c0`; after the throw call it tails `f_7000a36f98` | C |
| `0x7000a36f98` | `std::vector` length_error throw helper (`x0` += `0x4c0` then `f_700000e650`), shared by two callers | C |
| `0x7000a36fb0` | extracts the vector at `+0xa750` into an entry via `f_7000a37234` | I |
| `0x7000a37234` | third `std::vector` length_error throw site: adds `+0x4c0` to `x0` and calls the exception routine | C |
| `0x7000a37250` | iterates the vector at `+0x0` calling `f_7000a373b8`/`f_7000a29aa0` | I |
| `0x7000a373b8` | string-keyed search in the vector at `+0x0`, `f_7000a37994` | I |
| `0x7000a37994` | `std::vector` length_error throw site shared by `f_7000a37250` and `f_7000a373b8` | C |
| `0x7000a379b0` | iterates the vector at `+0x0` into an entry via `f_7000a37c7c` | I |
| `0x7000a37c7c` | `std::vector` length_error throw helper; after the throw call it tails `f_7000a37c90` | C |
| `0x7000a37c90` | walks the list at `+0x10` comparing keys, frees the nodes | I |
| `0x7000a37f00` | compares a string key with memcmp against node field `+0x20` | I |
| `0x7000a38010` | searches the list at `+0x10` via `f_7000a37f00`, calls `f_7000a38260` | I |
| `0x7000a38260` | allocates a `0x50`-byte entry in container `+0x958`, memcmp ordering | I |
| `0x7000a38390` | `std::vector` length_error throw helper called from `f_7000a2f930`; tails `f_7000a383a4` | C |
| `0x7000a383a4` | recursively destroys node tree, tail `f_70015410b4` | I |
| `0x7000a38420` | finds or inserts a string entry, clears via `f_7000a38ab4` | I |
| `0x7000a38608` | `std::vector` length_error throw helper with three callers (the XP-grant paths) | C |
| `0x7000a38620` | string-keyed map walk with memcmp and insert ordering | I |
| `0x7000a387d0` | map lookup by string key using memcmp at each node | I |
| `0x7000a388e0` | initializes a `0x28`-byte block to -1.0f, stores `x9` at `+0x10` | I |
| `0x7000a38908` | initializes a record with `0x5dc`/`0x7e0`/`0x7e9` constants | I |
| `0x7000a389b8` | initializes a `0x14`-byte struct at `x0`: the qword `0x5dc` stored twice and the dword `0x7e9` at `+0x10` | I |
| `0x7000a389cc` | zeroes a `0x28`-byte struct and sets halfword `+0xc` to 1 | I |
| `0x7000a389e8` | initializes index table 0,1,2 then builds a string | I |
| `0x7000a38ab4` | zeroes a `0x30`-byte struct, fields `+0x0` through `+0x28` | I |
| `0x7000a38ad0` | zeroes three 16-byte fields at `+0x0`, `+0x10` and `+0x20` of the sub-object | I |
| `0x7000a38ae0` | zeroes the 16-byte field at `+0x8` and the qword at `+0x0` | I |
| `0x7000a38aec` | clears a third sub-object: the 16-byte fields at `+0x0`, `+0x10` and `+0x20` all set to zero | I |
| `0x7000a38afc` | 4-byte forwarder: tail-calls `f_7000a38908` with `x0` unchanged | I |
| `0x7000a38b00` | zero-reset helper for the `+0x0`/`+0x10`/`+0x20` 16-byte fields of a sub-object | I |
| `0x7000a38b10` | zeroes the `+0x8` 16-byte field and the qword at `+0x0` (second copy of the `+0x8` reset) | I |
| `0x7000a38b1c` | initializes two empty lists then tails `f_7000a38b40` | I |
| `0x7000a38b40` | huge profile container operation: resets nodes, `f_7000a389cc` init | H |
| `0x7000a3a7ac` | zeroes `+0x0` and `+0x10` (16 bytes each) and the 32-bit field at `+0x20` | I |
| `0x7000a3a7bc` | same mixed reset (dword at `+0x20`, 16-byte fields at `+0x10` and `+0x0`) from the second call site | I |
| `0x7000a3a7cc` | self-referential list init then memset `0x2c0` bytes | I |
| `0x7000a3a7f4` | fills the `0x1e`-byte struct at `x0` with the byte in `x8` (stores at `+0x0`, `+0x8` and `+0x16`) | I |
| `0x7000a3a808` | memsets `0x2c0` bytes at `x0+0x8` to zero (tail to memset) | I |
| `0x7000a3a818` | stores the argument and the current time() at `+0x8` | C |
| `0x7000a3a844` | adds a tutorial-screen record (name plus timestamp) to the profile list, warning on an empty name | C |
| `0x7000a3a8c4` | adds a new-tag record to the profile list, warning when the tag name is empty | C |
| `0x7000a3a944` | clears the profile banner/icon fields and stores the "`profilebanner_theshow_logo`" and "... | C |
| `0x7000a3a9c8` | sets the banner and icon from the flag byte at `x19+0x18`, writing the two The Show logo names | C |
| `0x7000a3aa7c` | zeroes five 16-byte fields from `+0x8` through `+0x48` | I |
| `0x7000a3aa94` | zeroes five 16-byte fields from `+0x8` through `+0x48` | I |
| `0x7000a3aaac` | zeroes the record body at `+0x8` through `+0x3c` plus byte flags | I |
| `0x7000a3aacc` | constructor: vtable from `+0xe30`, clears `+0x18` and `+0x30` | I |
| `0x7000a3ab1c` | sets vtable `+0xe30`, clears the argument, tails `f_7000a3b59c` | I |
| `0x7000a3ab78` | static-init thunk: calls `f_7000a3ab1c`, registers the destructor | I |
| `0x7000a3aba4` | 12-byte forwarder: tail-calls `f_7000a3abb0`; callers include the `OPPONENT_ACCTID` lookup | I |
| `0x7000a3abb0` | walks the list at `+0x10` erasing nodes, calls `f_70015386d0` | I |
| `0x7000a3ad20` | erases the node at `+0x40` from the list, returns removal flag | I |
| `0x7000a3ad78` | erases the node at `+0x28` from the list, returns removal flag | I |
| `0x7000a3add0` | logs the universal_profile.view_vanity action then walks the list | C |
| `0x7000a3b0e0` | builds the "`universal_profile.view_vanity`" query with the `acct_ids` list and sends it via f_70... | C |
| `0x7000a3b420` | parses the "`vanities`" array into `vanity` entries (`acct_id`, `icon`, `nameplate`) | C |
| `0x7000a3b59c` | recursively destroys tree nodes, tail `f_70015410b4` | I |
| `0x7000a3b640` | walks the hash bucket chain at `+0x8`, calls `f_70000571c0` | I |
| `0x7000a3b71c` | destructor stub for vtable `0x700219fac8` slot 1: saves this and calls `f_7001541118` | I |
| `0x7000a3b740` | virtual dispatch thunk: adjusted this (`x8` + `x9`>>1) then tail-dispatch of the slot held in `x2` | I |
| `0x7000a3b75c` | allocates `0x20` bytes with `f_7001541064`, installs the vtable at `+0xab8+0x10` and copies the iterator | I |
| `0x7000a3b7a0` | iterator equality for the vtable `0x700219fac8` container: `+0x8` pointer then 16-byte compare at `+0x10` | I |
| `0x7000a3b7e0` | telemetry event entry point (32 callers): fills the "`event_type`"/"`data`" node and hands it to... | C |
| `0x7000a3b8c0` | writes the telemetry `header`: `client_timestamp`, `user_id`, `platform`, `client_ipaddress`,... | C |
| `0x7000a3bc6c` | sets vtable from `+0xaf0`, tails `f_700151a1f8` | I |
| `0x7000a3bc80` | static-init thunk: calls `f_7000a3bc6c`, registers the destructor | I |
| `0x7000a3bcac` | 8-byte wrapper: tail-calls `f_700151b5f8` with this`+0x8` (one JSON accessor) | I |
| `0x7000a3bcb4` | wrapper: emits a quoted key at this`+0x8` through `f_700151a70c` | I |
| `0x7000a3bcbc` | wrapper: opens a JSON object or array with a null key at this`+0x8` | I |
| `0x7000a3bcc8` | wrapper: appends a numeric field through `f_700151b7b0` with zeroed key and index arguments | I |
| `0x7000a3bcdc` | wrapper: closes the JSON block at this`+0x8` via `f_700151a640` | I |
| `0x7000a3bce4` | wrapper: finishes the JSON node at this`+0x8` via `f_700151a974` | I |
| `0x7000a3bcec` | compares the option string at `+0xb2a` with strcmp, returns 6 | I |
| `0x7000a3be00` | constructor: vtable `+0xe50`, clears `+0x10`, allocates `f_7001538648` | I |
| `0x7000a3beb0` | sets vtable `+0xe50` then frees members with `f_70015410b4` | I |
| `0x7000a3bfac` | static-init thunk: calls `f_7000a3beb0`, registers the destructor | I |
| `0x7000a3bfd8` | guards on `f_70009b69f8` then tails telemetry `AllowEvent` `f_7000a3c050` | C |
| `0x7000a3c050` | decides whether a telemetry event is `allowed` and logs "`Telemetry::AllowEvent [%s] : [%s]`" wit... | C |
| `0x7000a3c190` | guarded wrapper calling `f_70009b69f8` then `f_700151a640` and `f_7001537db0` | I |
| `0x7000a3c388` | 8-byte forwarder to `f_7000a3c390`, which serializes the "events" array | C |
| `0x7000a3c390` | serializes the "`events`" array with a "`count`" element and the per-event fields | C |
| `0x7000a3c6e8` | fills three pointers from `+0x38` and `+0x438` into `x8` | I |
| `0x7000a3c710` | returns early when `+0x60` null, else calls `f_70015410b4` | I |
| `0x7000a3c7cc` | sends the "`MenuScreen`" telemetry event: `menu_screen`, `referrer_menu`, `time_on_screen`,... | C |
| `0x7000a3ca7c` | sends the "`StoreStart`" telemetry event with the `store_session_id` | C |
| `0x7000a3cbec` | sends the "`ItemDetailView`" telemetry event with `store_session_id` and the product id | C |
| `0x7000a3ce14` | sends the "`CartResult`" telemetry event with `result_code` and `store_session_id` | C |
| `0x7000a3d05c` | sends the "`StoreEnd`" telemetry event with `duration_secs` and `did_purchase` | C |
| `0x7000a3d208` | sends the "`SocialInteraction`" telemetry event with target account id/name and `interaction_type` | C |
| `0x7000a3d3b0` | sends the "`CommercePurchaseProduct`" event with `item_id`, `item_name`, `item_cost` and `uuid` | C |
| `0x7000a3d770` | sends the "`CommerceConsumeEntitlement`" event with `result_code` and `uuid` | C |
| `0x7000a3d9b8` | empty function, 5 lines / 4 bytes: prologue and return only; called from the entitlement-consume... | I |
| `0x7000a3d9bc` | sends the "`CrossPlay`" telemetry event with the `allow` flag | C |
| `0x7000a3da80` | sends the "`ResumeFromSuspend`" telemetry event with the `oldSessionId` | C |
| `0x7000a3db98` | empty function, 5 lines / 4 bytes: no operations; one caller from the franchise_options path | I |
| `0x7000a3db9c` | sends the "`TcMomentStart`" event with `time_capsule_id`, `game_id`, `moment_id` and `phase` | C |
| `0x7000a3dd90` | tests `f_70000a7fa0` then tail-calls telemetry `AllowEvent` `f_7000a3c050` | C |
| `0x7000a3ddc8` | looks an event name up in the "`all_events`" table at `+0xb8` and compares it with the range at `+0xc0` | C |
| `0x7000a3def4` | operator new[] for `x0+0x20` and zeroes size field `+0x14` | C |
| `0x7000a3df40` | advances write cursor at `+0x8` and stores copy at `+0xc` | I |
| `0x7000a3e014` | compares counters at `+0x8` and stores limit to `+0x14` | I |
| `0x7000a3e0c0` | adds `x1` to cursor `+0x8` and folds pending delta `+0x18` | I |
| `0x7000a3e0fc` | computes `x1` modulo `+0x10`, stores `+0x8`, returns equality | I |
| `0x7000a3e160` | resets `+0x38` then calls four helpers including `f_7000a46f28` | I |
| `0x7000a3e24c` | fills flag bytes `+0x51` and `+0x53` after `f_7000a46f28`(`0x2ed`) | I |
| `0x7000a3e374` | clears `+0x34` then tails sync-catch logger `f_7000a44550` | C |
| `0x7000a3e3b8` | vtable slot 0 forwarder of `0x700219fb40`: tail-calls `f_70009c1ad0` | I |
| `0x7000a3e3bc` | deleting destructor: operator delete[] then free | C |
| `0x7000a3e3e0` | resumable body: switch on `pc`, memcpy, `f_7000a3df40` | C |
| `0x7000a3e4b0` | classifies the event code in `x1` around `0x121`/`0x122`/`0x123` and makes four indirect calls into the s... | I |
| `0x7000a3e74c` | allocates `0x88`-byte object and registers it through `f_7000a53070` | C |
| `0x7000a3e7a4` | reads singleton `+0x678` and stores `f_7000a59174` result at `+0x48` | I |
| `0x7000a3e878` | float-heavy body reading `+0x3c`, calls `f_7000a3ece0` with -1.0 | I |
| `0x7000a3ece0` | huge resumable switch body calling `f_7000a3ff90` and `f_7000a3e014` | I |
| `0x7000a3ee10` | coroutine cancel/catch block: reports "`<<CS>> SYNC CANCEL CATCH for %s`" while unwinding the sta... | C |
| `0x7000a3f9e0` | coroutine throw path: logs "`<<TS>> SYNC THROW for %s`" / "`<<TS>> SYNC CANCEL THROW for %s`" and... | C |
| `0x7000a3ff90` | resumable switch body calling buffer helpers `f_7000a45818`/`f_7000a45910` | I |

</details>
<details>
<summary><code>0x7000a40000</code> to <code>0x7000a7ffff</code> · 567 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000a40070` | vtable slot 7: frees object at `+0xac0` via `f_7000a5391c` | C |
| `0x7000a400b0` | large coroutine step (2016 lines) running the game-mode sync body, reporting failures as "... | C |
| `0x7000a4104c` | tests bit 2 of byte `+0x35` then calls `f_7000a57d80` | I |
| `0x7000a41188` | converts `+0x20` int to float and bounds against `+0x36c` | I |
| `0x7000a411fc` | guards on `+0x20` then calls five gameplay helpers | I |
| `0x7000a413bc` | masks `x8` with `0xfff` and returns it | I |
| `0x7000a4140c` | queries `f_7000a59138` using object at `+0xc00`, returns bool | I |
| `0x7000a41484` | same `f_7000a59138` query with inverted branch condition | I |
| `0x7000a414fc` | multi-helper boolean predicate ending in `f_7000ed2780` | I |
| `0x7000a41830` | clears `+0x18` then calls `f_7000a3e3e0` and `f_7000a45dd4` | I |
| `0x7000a419b4` | clears `+0xc` of pointers at `+0x988`, `+0x990`, `+0x9b8` | I |
| `0x7000a41a0c` | clears bits of the flags dword at `+0x34` with mask | I |
| `0x7000a41a24` | large per-frame body reading flags `+0x34` and dispatching helpers | I |
| `0x7000a41c58` | branches on the state dword at `+0x48` of the object behind `+0x798` (== 3) and tails `f_70001603a4` | I |
| `0x7000a41df0` | large (1410-line) packet body handler that buffers with memcpy and drives the `+0xe0` packet state | I |
| `0x7000a428dc` | subtracts `0x196` from id and dispatches to six helpers | I |
| `0x7000a42c9c` | packet dispatcher: indexes a byte jump table at `+0x4b4` with (`x1` & `0xffff`) - 5 over `0x27` entries,... | I |
| `0x7000a43178` | guards pointer at `+0xe0` then runs six sub-helpers | I |
| `0x7000a433b0` | packet handler on the `+0x688`/`+0x708` singletons: returns early when the object is null, then 8 ind... | I |
| `0x7000a4361c` | reads owner at `+0xc00` then calls packet helpers `f_7000a4689c` | I |
| `0x7000a437a0` | second handler on the `+0x708` singleton; calls into the `f_700181`/`f_700184` subsystem with 4 indirec... | I |
| `0x7000a43cf0` | checks bit 1 of the flag byte at `+0x35` of the `+0x708` object and tails `f_70000acf4c` | I |
| `0x7000a43edc` | reads the state dword at `+0x48` of the `+0x688` object and tails `f_700183ddd4` | I |
| `0x7000a43fe0` | handler combining the `+0x708` and `+0x678` singletons, with 8 indirect calls into the game subsystem | I |
| `0x7000a443d0` | guards `+0xe0` and forwards to `f_7000a3e3e0` plus four helpers | I |
| `0x7000a44540` | zeroes fields `+0x8` and `+0x14` of object at `+0x10` | I |
| `0x7000a44550` | vtable slot 9 sync method: zeroes `+0x9c`, writes a `0x3e99`-derived constant to `+0xdc` and catches vi... | C |
| `0x7000a447f8` | writes packet `0x10` then sets flag `0x400` at `+0x34` | I |
| `0x7000a44850` | vtable slot 4: reads the `+0x678` singleton and sets bit `0x400` in the `+0x34` flag dword | I |
| `0x7000a44db0` | predicate `f_70000a7770` then large `f_700181a6bc` body | I |
| `0x7000a44eb0` | vtable slot 5: large (618-line) coroutine step calling `f_7000a46e64` and `f_7000a3e878` | I |
| `0x7000a4536c` | stores result at `+0x88` and returns 1 after `f_7000a46f28` | I |
| `0x7000a456b8` | constant virtual getter: returns 1 (slot 6 of vtable `0x700219fb40`) | I |
| `0x7000a456c0` | frees pointer at `+0x0` then returns field `+0x8` | C |
| `0x7000a45708` | writes a 16-bit table entry indexed by `x9` | I |
| `0x7000a45818` | builds pointer and size pair by indexing a 16-bit table | I |
| `0x7000a45844` | resumable switch body with no calls | I |
| `0x7000a45910` | resets cursor `+0x8` and `+0x14` then calls `f_7000a45844` | I |
| `0x7000a45990` | same cursor reset as neighbour, calls `f_7000a45844` | I |
| `0x7000a45a04` | sets state 7 at `+0x8` and copies payload with memcpy | C |
| `0x7000a45b7c` | calls `f_7001449710` with stack result buffer at `+0x18` | I |
| `0x7000a45ce0` | writes byte `+0xb` after `f_7000a46f28`(`0xffff`) | I |
| `0x7000a45d4c` | stores 7 tag then tail memcpy of `0x130` bytes | C |
| `0x7000a45dd4` | tail-calls `f_7000a59174` with field `+0x14` | I |
| `0x7000a45de0` | writes pair 1,1 at `+0x6c` then tails `f_7000a46f28`(`0x2ed`) | I |
| `0x7000a45f08` | calls `f_7000a46f28`(`0xffff`) then tails `f_7000a60a38` | I |
| `0x7000a45fdc` | dispatches on the 16-bit code at `+0x4` toward the online bullpen and fielder-decision actions | C |
| `0x7000a460b4` | packet handler that ends by tailing `f_7000a60a38` with the low 12 bits (`x8` & `0xfff`) | I |
| `0x7000a4633c` | empty function, 5 lines / 4 bytes: no operations; called from `f_7000a46a08` | I |
| `0x7000a46340` | computes a header-derived 32-bit value and compares to constant | I |
| `0x7000a464a0` | mixes table lookup at `x1`+`x8`*8 and stores hash at `+0x8` | I |
| `0x7000a4689c` | htons a 16-bit value, stores it, sets type 7 | C |
| `0x7000a468fc` | sends a small network packet (htons of a constant) and reports "`Bad Packet`" when the send fails | C |
| `0x7000a469f8` | returns whether low 16 bits of `x0` equal `0x10` | I |
| `0x7000a46a08` | hashes via `f_7000a464a0` and writes packet with `f_7000a52cbc` | I |
| `0x7000a46b54` | resumable switch body calling `f_7000a45818` and `f_7000a45910` | I |
| `0x7000a46ca0` | reads singleton `+0x678` then sends via `f_7000a46a08` | I |
| `0x7000a46e64` | bounds `x0` to 3 and indexes 32-bit table at `+0x67e` | I |
| `0x7000a46f28` | stores id at `+0x0`, clamps `+0x700` value via `MAXNM` to `+0x2` | I |
| `0x7000a46f78` | looks up via `f_7000a52fb0` and stores 16-bit result | I |
| `0x7000a46fe4` | resumable switch body calling packet writer `f_7000a52cbc` | I |
| `0x7000a470c8` | tests `f_70000a7430` then writes two packets | I |
| `0x7000a47190` | indexes by 16-bit `+0x8` and calls `f_7000a52c28` | I |
| `0x7000a47240` | same dispatch using 16-bit index from `x1+0x8` | I |
| `0x7000a472e4` | incoming message handler: fetches the `+0x448` singleton and reads the 16-bit opcode at `+0x4` | I |
| `0x7000a47404` | copies a 16-byte pair from `+0xaa8` into a global | I |
| `0x7000a47490` | stores the `x0`/`x1` argument pair into the 16-byte field at `+0xaa8` | I |
| `0x7000a474a0` | reads byte flag `+0x44` and calls six mode helpers | I |
| `0x7000a4768c` | creates the "`Network gameload keepalive`" task with id 0xe via `f_7001537ef8` on the `+0x9c0` object | C |
| `0x7000a476d0` | vtable slot 0 forwarder of `0x700219fba0`: tail-calls `f_7001538054` | I |
| `0x7000a476d4` | destructor for vtable `0x700219fba0` slot 1: calls `f_7000a476d0` then `f_7001541118` | I |
| `0x7000a47700` | releases the sub-object at `+0x10` and its owner through `f_70005748e0` and `f_70009b7ca8` | I |
| `0x7000a477b0` | zeroes a small struct then tails `f_7000a447f8` | I |
| `0x7000a47830` | zeroes the 8 bytes at `x0` (dwords at `+0x0` and `+0x3`): clears a small header | I |
| `0x7000a4783c` | checks `+0xd0` slot then creates session via `f_7000a58890` | I |
| `0x7000a478a8` | tests `+0x18c` of object at `+0xa98` equals 1 | I |
| `0x7000a478d0` | frees session at `+0xa98` through `f_7000a588c8` | I |
| `0x7000a47914` | resets `+0xf8`, `+0x164` then logs connect via `f_7000a47a30` | C |
| `0x7000a47a30` | parses the "`olHost`", "`olConnect=`" and "`online=`" command-line arguments with strncasecmp | C |
| `0x7000a47b20` | stores `+0xe80+0x10` then invokes virtual at `+0x1a8` | I |
| `0x7000a47bfc` | inline virtual thunk: installs the vtable word at `+0xc78+0x10` and dispatches slot 1 on the object... | I |
| `0x7000a47c24` | same inline virtual thunk for the `+0xc38` vtable copy | I |
| `0x7000a47c4c` | same inline virtual thunk for the `+0xbf8` vtable copy | I |
| `0x7000a47c74` | landing pad calling `f_7000a47b20` then `f_7001541118` | I |
| `0x7000a47ca0` | maps the code at `+0x1a0` (1..`0x10`) through the table at `+0x734` to a string at `+0x33b` | C |
| `0x7000a47cd0` | returns the "`error`" text of the last store result, falling back to the constant at `+0xc5a` | C |
| `0x7000a47d10` | network message dispatcher: decodes with ntohs and handles chat, raid and audio-unlock messages | C |
| `0x7000a48010` | builds message with htons length then calls `f_7000a487b0` | C |
| `0x7000a48174` | resolves peer via `f_70008e04b0` and sends a packet | C |
| `0x7000a48210` | handles the "`received sync up ready message from peer`": copies ids with strncpy into `+0xab0` and... | C |
| `0x7000a487b0` | reads singleton `+0x678` then sends chat via `f_70000b2000` | I |
| `0x7000a48940` | large message builder ending in tail `f_7000a496e0` | I |
| `0x7000a489c0` | applies the peer's user settings and logs the HOME/AWAY index, server and client values | C |
| `0x7000a48f10` | serializes the game settings packet: `innings`, hitting/`pitching_difficulty`, `quick_counts`,... | C |
| `0x7000a49424` | virtual-dispatches slot `0x10` of the settings object and tails `f_7001833990` | I |
| `0x7000a494d0` | matches the "`Innings`" setting name with strcmp and rewrites the string at `+0xb88` | C |
| `0x7000a496e0` | htons/htonl header then memcpy payload and `f_70015427b0` | C |
| `0x7000a497a4` | builds four-argument message with htons length and sends | C |
| `0x7000a49820` | sends each changed user setting and logs "`USERSETTING SENDING: INDEX[%u] VALUE [%u]`" | C |
| `0x7000a498a4` | builds and sends the audio-unlock packet (htons fields) and logs "... | C |
| `0x7000a49d20` | sends message type `0xc4` when `+0x48` object exists | I |
| `0x7000a49d68` | sends message type `0x68` when `+0x48` object exists | I |
| `0x7000a49db0` | sends message type 0x6 when `+0x48` object exists | I |
| `0x7000a49df8` | sends message type `0x18` on game-state changes | I |
| `0x7000a49e40` | sends message type `0x18` for challenge lobby ready | I |
| `0x7000a49e88` | inserts bytes into buffer at `+0x10` using memmove | C |
| `0x7000a49f9c` | sets the online state at `+0x18c` and prints the Setting-Online-to-`ONLINE_NOT` banner with puts | C |
| `0x7000a49fe4` | sets the online state with the puts banner and resets the network session behind `+0xee0` | C |
| `0x7000a4a198` | switch on `x0` values `0x11b` and `0x122` calling subsystems | I |
| `0x7000a4a1f0` | enters the online-game state (mode byte 8), calls `f_7000a525f0` and tails `f_7000a08844` | C |
| `0x7000a4a2c8` | logs the solo online-game banner, clears the byte at `+0x188` and tails `f_7000a08844` | C |
| `0x7000a4a344` | logs the home-run-derby online-game banner and clears the byte at `+0x188` | C |
| `0x7000a4a384` | logs the King-of-the-Hill online-game banner and clears the byte at `+0x188` | C |
| `0x7000a4a3c4` | forwards to `f_7001340950` with singleton at `+0xd60` | I |
| `0x7000a4a470` | same forwarding via `f_7001340950` with object from `+0xd60` | I |
| `0x7000a4a4d4` | tests field `+0x90` of object at `+0xa98`/`+0x1a8` | I |
| `0x7000a4a504` | tests `+0x90` below 2 in the same object chain | I |
| `0x7000a4a538` | selects one of two values from `f_70008f54b4` result | I |
| `0x7000a4a58c` | calls `f_70009b8f4c` with singleton from `+0xed8` | I |
| `0x7000a4a630` | constructs object at `+0x170` and stores self at `+0x180` | I |
| `0x7000a4a660` | forwards to `f_7001538140` on the `+0x170` sub-object | I |
| `0x7000a4a668` | after-game state check: reads the `+0xed8` singleton and returns whether a count exceeds a limit | I |
| `0x7000a4a7b0` | forwards field `+0x1a8` to `TheShowNation` helper `f_7000a557e4` | C |
| `0x7000a4a7c0` | looks up asset `0x11e` from `+0xec0` twice via `f_70005e6830` | I |
| `0x7000a4a81c` | huge (2398-line) match telemetry builder: `stadium_id`, `play_mode`, `training_mode`,... | C |
| `0x7000a4cbb8` | match-end telemetry: adds `duration_secs` and `local_player_count` plus the mode fields to the sa... | C |
| `0x7000a4e2f0` | releases asset `0x11e` then runs long loop | I |
| `0x7000a4e340` | builds the "`GameOptions`" block: `resolution`, `arena_submode`, `game_mode`, `play_mode`,... | C |
| `0x7000a4f0d0` | builds the "`MyArenaTeamComposition`" node: `arena_mode`, `player_ids`, `series_ids`,... | C |
| `0x7000a4f59c` | builds a `std::string` from an integer via to_string | C |
| `0x7000a4f614` | maps the mode id from `f_70008c9788` (0..0xe) to a mode name such as "`Extra Innings`" or "... | C |
| `0x7000a4fb74` | builds a `std::string` from a number via to_string | C |
| `0x7000a4fbf0` | largest telemetry builder (2753 lines): `home_team`/`away_team` plus `home_score`/`away_score` an... | C |
| `0x7000a52450` | releases the `+0xeb0` member: virtual dispose on the pointer at `+0x8` then tail free | I |
| `0x7000a52494` | identical `+0xeb0` member release reached from the second call site (virtual dispose then free) | I |
| `0x7000a524d8` | releases the `+0xea8` member: dispose the pointer at `+0x8` then free | I |
| `0x7000a5251c` | second release of the `+0xea8` member, same dispose-then-free shape | I |
| `0x7000a52560` | releases the `+0xea0` member: dispose the pointer at `+0x8` then free | I |
| `0x7000a525a4` | second release of the `+0xea0` member (trap=2), same dispose-then-free shape | I |
| `0x7000a525f0` | logs the current training type: batter, pitching, fielder or base-running training | C |
| `0x7000a526e0` | dump helper calling `TOTAL`/MAX reporter `f_7000a61860` | C |
| `0x7000a52770` | allocates array with operator new[], memsets, indexes at `+0x28` | C |
| `0x7000a52a54` | returns the element at index `x1` of the 8-byte array based at `+0x28` | I |
| `0x7000a52a60` | clears buffer with memset using size from `+0x8` | C |
| `0x7000a52a7c` | switch body storing 16-bit `+0x12` and dword `+0x14` | I |
| `0x7000a52b50` | destructor freeing `+0x0` and `+0x10` via delete[] and free | C |
| `0x7000a52bb8` | allocates `0x38`-byte object and stores it at `+0xab8` | C |
| `0x7000a52bec` | frees object at `+0xab8` and clears the pointer | C |
| `0x7000a52c28` | indexes `0x18`-byte records at `+0x20` and calls `f_7000a61090` | I |
| `0x7000a52ca8` | returns the `0x18`-byte record for index (`x1` & `0xffff`) from the array at `+0x20` | I |
| `0x7000a52cbc` | indexes `0x18`-byte records and calls `f_7000a61200` | I |
| `0x7000a52d40` | switch body computing indexed address `x10`+`x14`*`x8` | I |
| `0x7000a52e44` | switch body indexing pointer table at `+0x28` | I |
| `0x7000a52ee4` | returns constant 1 | I |
| `0x7000a52ef0` | resumable switch body with no calls | I |
| `0x7000a52fb0` | switch body returning `0xffff` sentinel on a branch | I |
| `0x7000a53064` | empty function, 5 lines / 4 bytes: no operations; one caller (`f_7000a472e4`) | I |
| `0x7000a53068` | empty function, 5 lines / 4 bytes: second no-op called from `f_7000a472e4` | I |
| `0x7000a5306c` | empty function, 5 lines / 4 bytes: third no-op called from `f_7000a472e4` | I |
| `0x7000a53070` | lazy singleton init: operator new[], `SCREAM` ctor `f_7000a53278` | C |
| `0x7000a531e8` | zeroes `0x40-0x90` block then calls `f_7000a46f28`(`0xffff`) | I |
| `0x7000a53278` | `SCREAM` audio: builds the ring/radial sound list with operator new[] (`0x55d0` bytes) and memset | C |
| `0x7000a5391c` | frees pointers at `+0x18` and `+0x10` | C |
| `0x7000a53980` | computes record index modulo `0x12c` from `+0x41a8` | I |
| `0x7000a539e0` | large ring-buffer search driven by fields at `+0x8` | I |
| `0x7000a53a60` | `SCREAM` audio: updates the `Catch`/`Throttle` sounds through 11 indirect calls in the audio vtable | C |
| `0x7000a54010` | `SCREAM` audio: syncs the five fielder ring sounds (catch, loco, puppet, tag, throw) | C |
| `0x7000a5465c` | checks message type `0x7d` then memcpy and `f_7000a547f0` | C |
| `0x7000a547f0` | copies payload from `+0x41b8` ring with memcpy, advances cursor | C |
| `0x7000a549d0` | builds and dispatches a message via four ring helpers | I |
| `0x7000a54ec0` | ring-buffer append path calling `f_700144d090` and `f_7000a52ca8` | I |
| `0x7000a551a0` | scales index `x3` by `0x38` and tails `f_7000a55320` | I |
| `0x7000a551e0` | clears a `0x38`-byte record near `+0x41b8` | I |
| `0x7000a55240` | frees an entry found through pointer at `+0x8` | C |
| `0x7000a55308` | vtable slot 1 of `0x700219fcf0`: tail-calls free on this (bare destructor) | I |
| `0x7000a5530c` | constant virtual getter: returns 0 (slot 26 of vtable `0x700219fcf0`) | I |
| `0x7000a55320` | sync puppet ring update writing `0xff` at `+0x1c` and `+0x24` | C |
| `0x7000a55710` | initializes the colour/vector fields at `+0xad0` (`+0x10`, `+0x1c`, `+0x24`, `+0x48`, `+0x50`) with constants | I |
| `0x7000a5576c` | resets fields at `+0x90`/`+0x294` then memsets `0x200` bytes | C |
| `0x7000a557e4` | starts the online session against "`www.theshownation.com`" and sets the ready byte at `+0x90` of t... | C |
| `0x7000a55900` | online-mode body calling `f_7000a56dd4` and session helpers | I |
| `0x7000a55b10` | builds the `home`/away connection string from the `+0x678` session object via `f_7000a56dd4` | C |
| `0x7000a55dd0` | switches the online mode, seeds the random pools and logs "`RANDOM POOL SEEDS %lx %lx`" | C |
| `0x7000a56100` | switches online mode, logging via `f_70008e42f0` | C |
| `0x7000a56344` | parses the matchmaking argument string (server "`44.224.210.176`", "`(%dv%d`", "`{%dv%dg%d`", "... | C |
| `0x7000a565b0` | strncpy `0x80` bytes into `+0x10` and terminate at `+0x8f` | C |
| `0x7000a565e4` | sets the byte at `+0x294` to 1 (12-byte setter, no callers) | I |
| `0x7000a565f0` | opens "`frontend/GameOnly_hmac_key.bin`" and labels the session "`quick game <%d>`" | C |
| `0x7000a569d0` | checks byte `+0x298` then calls `f_7001824c18` | I |
| `0x7000a56afc` | calls `f_7001541118` then returns a 64-bit comparison result | I |
| `0x7000a56b20` | destructor stub for vtable `0x700219fdf8` slot 1: saves this and calls `f_7001541118` | I |
| `0x7000a56b44` | virtual dispatch thunk: adjusted this (`x8` + `x9`>>1) then tail-dispatch of the slot held in `x1` | I |
| `0x7000a56b60` | allocates `0x20` bytes, installs the vtable at `+0xde8+0x10` and copies the iterator fields | I |
| `0x7000a56ba4` | iterator equality for the vtable `0x700219fdf8` container (`+0x8` pointer, then 16 bytes at `+0x10`) | I |
| `0x7000a56be4` | initialises `+0x38` and `+0x138` fields then calls `f_7000a56dd4` | I |
| `0x7000a56dd4` | large session setup serialising into `+0x154` with memcpy | C |
| `0x7000a57abc` | serialises a peer record with strncpy and memcpy, then `f_7000a487b0` | C |
| `0x7000a57d6c` | returns the 32-bit field at `+0x0` (70 callers, mostly the packet handlers) | I |
| `0x7000a57d80` | bounds `x1` to 8 and dispatches to `f_7000a58000`/`f_70000af320` | I |
| `0x7000a57f0c` | selects between fields `+0x9c8` and `+0x9cc` by `f_7000d1e798` | I |
| `0x7000a57f40` | toggles between `+0x9c8` and `+0x9cc` via `f_7000d1e798` | I |
| `0x7000a58000` | handles indices up to 7 across five arguments | I |
| `0x7000a58368` | returns `+0x20` of one of two `0x28`-stride records | I |
| `0x7000a583a0` | per-player update calling `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000a586b0` | reads singleton `+0x678` and updates via `f_7000a5af30` | I |
| `0x7000a58830` | stores mode at `+0x8` and notifies via `f_7000d20c64` | I |
| `0x7000a58890` | allocates `0xa40`-byte session and stores at global `+0x678` | C |
| `0x7000a588c8` | frees pointer at `+0xc00` and clears it | C |
| `0x7000a58900` | uses `f_7000d1e798` result as slot index | I |
| `0x7000a58ad0` | dispatches by id up to `0x13e` then tails `f_7000a586b0` | I |
| `0x7000a58c20` | empty function, 5 lines / 4 bytes: no operations; one caller (`f_7000a45de0`) | I |
| `0x7000a58c24` | returns `+0x14` of one of two `0x28`-stride records | I |
| `0x7000a58c58` | returns `+0x10` of one of two `0x28`-stride records | I |
| `0x7000a58c8c` | guarded one-time init then tail `f_7000a58d40` | C |
| `0x7000a58d30` | trap-adjacent forwarder: clears `x0` and tail-calls `f_7000a58d40` | I |
| `0x7000a58d40` | actor update via `f_7000a5af30` using singleton `+0x678` | I |
| `0x7000a58ec0` | offline or online actor update through `f_7000a5af30` | I |
| `0x7000a59028` | selects `+0x9c8` or `+0x9cc` by `f_7000d1e798` result | I |
| `0x7000a5905c` | bounds index and returns pointer from array at `+0x988` | I |
| `0x7000a590cc` | returns `+0x9c0` of one of two records by `f_7000d1e798` | I |
| `0x7000a5911c` | reads 32-bit `+0x9c0` indexed by `x1`, default 7 | I |
| `0x7000a59138` | maps a caller id into a two-entry slot via `f_7000d1e798` | I |
| `0x7000a59174` | reads `+0x18c` state of the object at `+0xa98` | I |
| `0x7000a59200` | sets `+0x14` to 1 then runs actor update via `f_7000a5af30` | I |
| `0x7000a59394` | copies dword `+0x0` to `+0x9dc` when `+0x9e0` is zero | I |
| `0x7000a593b0` | actor update variant calling `f_7000a5af30` and `f_70000b2000` | I |
| `0x7000a59540` | big per-player update starting from `+0x9c8` state | I |
| `0x7000a5a1f0` | iterates records at `+0x9e4` via `f_7000a58900` | I |
| `0x7000a5a39c` | reads singleton `+0x6a8` then calls `f_70001db950`/`f_70001e3f98` | I |
| `0x7000a5a730` | updates records at `+0x9e4` through `f_7000a5af30` | I |
| `0x7000a5aa10` | bounds check then writes `x2` into `+0x9c0` indexed by `x1` | I |
| `0x7000a5aa2c` | empty function, 5 lines / 4 bytes: no-op called from three packet handlers | I |
| `0x7000a5aa30` | stores `x2` at `+0x9fc` of player slot `x1` | I |
| `0x7000a5aa48` | stores `x2` at `+0x9ec` of player slot `x1` | I |
| `0x7000a5aa60` | stores `x2` at `+0xa00` of player slot `x1` | I |
| `0x7000a5aa78` | stores `x2` at `+0x9f0` of player slot `x1` | I |
| `0x7000a5aa90` | resolves object at `+0xa68` and stores it at `+0xa58` | I |
| `0x7000a5ab40` | early-outs when `+0x9c8` plus `+0x9cc` is zero, else `f_70018cd48c` | I |
| `0x7000a5abd0` | message type 3 dispatch to `f_70002803f0`/`f_700028f77c` | I |
| `0x7000a5ac5c` | sets flag at `+0xc` for slot `x1` then tails `f_7000a59200` | I |
| `0x7000a5ac94` | reorders three arguments then calls `f_7000a583a0` | I |
| `0x7000a5ad10` | copies a `0x130`-byte record from array at `+0x988` | C |
| `0x7000a5ad48` | tests `x1` against a `0x24`-wide bitmask or `0x22a` | I |
| `0x7000a5ad80` | returns `+0x18` of player slot selected by `x1` | I |
| `0x7000a5ad98` | returns `+0x8` of player slot selected by `x1` | I |
| `0x7000a5adb0` | returns `+0x1c` of player slot selected by `x1` | I |
| `0x7000a5adc8` | returns `+0xc` of player slot selected by `x1` | I |
| `0x7000a5ade0` | combines two field tests after `f_7000d1e798`, one at `+0x1840` | I |
| `0x7000a5ae28` | same combined field test with constant `0x182` | I |
| `0x7000a5ae70` | runs `f_7000a5a730` on singleton `+0x678` then reads `+0x9c8` | I |
| `0x7000a5af30` | advances state: sets `+0xc` to 7, 601 ops, returns `0x2e` | I |
| `0x7000a5b080` | destructor stub for vtable `0x700219fe30` slot 1: calls `f_7001541118` | I |
| `0x7000a5b0a4` | allocates `0x20` bytes, installs the vtable at `+0xe20+0x10` and copies the iterator | I |
| `0x7000a5b0e8` | 4-argument virtual thunk: masks `x4` to a bool and tail-dispatches the slot held in `x5` | I |
| `0x7000a5b108` | equality comparator for a small value type: compares the double at `+0x8` and the 128-bit field at... | I |
| `0x7000a5b148` | vtable slot 1 dispose hook: saves `x0` on the stack and calls `f_7001541118`, the shared free/destruc... | I |
| `0x7000a5b16c` | virtual-call thunk: reads the vtable pair at `+0x8`/`+0x18` and musttails through the adjusted slot p... | I |
| `0x7000a5b188` | allocates a `0x20`-byte object and fills it: vtable pointer from the global at `+0xe68`, a copy of `x1`... | I |
| `0x7000a5b1cc` | second copy of the equality comparator for the derived vtable: `+0x8` double plus the `+0x10` quadwor... | I |
| `0x7000a5b210` | writes a table of 64-bit colour/float constant pairs into the object block at `+0xc08` and clears t... | I |
| `0x7000a5b260` | parses one criteria `condition` element, storing its `field`/`condition`/`value` strings into the... | C |
| `0x7000a5b360` | maps a condition field name to its numeric id with a strcasecmp chain over `type_id` /... | C |
| `0x7000a5ba30` | compares strings with strcasecmp and returns code 4 | C |
| `0x7000a5bb18` | references `+0xe90+0x10` then destroys via `f_70015410b4` | I |
| `0x7000a5bb68` | wrapper calling `f_7000a5bb18` then `f_7001541118`, returns `0x2c` | I |
| `0x7000a5bb94` | parses a progress criteria record: reads `progress_current`/`progress_max`, converts with atoi an... | C |
| `0x7000a5bd18` | maps a progress stat name to its id with strcasecmp over `INNINGS` / `AT_BATS` / `GAMES` / `RUNS`... | C |
| `0x7000a5c3a0` | empty function, 5 lines: 4-byte body with no operations, falls straight through to the return (tw... | I |
| `0x7000a5c3a4` | landing pad calling `f_7000a5c3a0` then `f_7001541118` | I |
| `0x7000a5c3d0` | bounds `+0x8` to `0x2d` and indexes offset table at `+0xaec` | I |
| `0x7000a5c3fc` | getter: returns the 32-bit difference between the two counters at `+0x18` and `+0x1c` (a remaining co... | I |
| `0x7000a5c408` | returns whether `+0x18` is less than `+0x20` | I |
| `0x7000a5c420` | parses a stat-criteria XML block: `name`, `criteria_id`, `sub_mode` and the condition list, keepi... | C |
| `0x7000a5cb10` | stream extraction into a `std::string` with istream helpers | C |
| `0x7000a5cc34` | destroys iostream members using basic_streambuf/basic_iostream | C |
| `0x7000a5cce0` | uses container at `+0xf20` with key `+0x90`, then destroys | I |
| `0x7000a5ce28` | landing pad calling `f_7000a5cce0` then `f_7001541118` | I |
| `0x7000a5ce60` | condition-check result logger via `f_7000a5d2a0` | C |
| `0x7000a5d180` | debug dumper for one criteria record: prints a banner plus the F/C/V/PI/PC/PM fields of the recor... | C |
| `0x7000a5d2a0` | prints one condition-check result line and returns 1 when the check passed, 0 otherwise | C |
| `0x7000a5d400` | large condition evaluator over container at `+0x50` | I |
| `0x7000a5d9b0` | searches list at `+0x10` by key `+0x20` then calls `f_70006e1ae0` | I |
| `0x7000a5da00` | `SCREAM` audio (`snd_stream_scream.cpp`): token splitter that counts the tokens of a stream string an... | C |
| `0x7000a5e4bc` | constructor: sets vtable from global`+0xf48`, zeroes fields to `+0x90` | I |
| `0x7000a5e4f4` | destructor: resets vtable from `+0xf48`, frees members at `+0x48`/`+0x60`/`+0x80`/`+0xa0` | I |
| `0x7000a5e5c0` | deleting destructor: calls `f_7000a5e4f4` then releases this via `f_7001541118` | I |
| `0x7000a5e5ec` | atoi on stored string, compares result via switch on operator code `x2` | C |
| `0x7000a5e6c0` | condition-list link helper: stores `x20` into the `+0x8` slot of the node and fixes the list pointers... | I |
| `0x7000a5e718` | constructor: sets vtable from global`+0xd30`, zeroes members to `+0x88` | I |
| `0x7000a5e75c` | destructor: resets vtable from `+0xd30`, destroys member at `+0x88` | I |
| `0x7000a5e800` | deleting destructor: calls `f_7000a5e75c` then releases this via `f_7001541118` | I |
| `0x7000a5e82c` | links node into list then destroys tree via `f_7000a60058` | I |
| `0x7000a5e890` | compares key at `+0x20`, destroys node via `f_7000a60058` | I |
| `0x7000a5e910` | destructor: resets vtable from `+0xf50`, destroys nodes via `f_7000a60058` | I |
| `0x7000a5e9c0` | deleting destructor: calls `f_7000a5e910` then releases via `f_7001541118` | I |
| `0x7000a5e9ec` | forwards event id `0x11b` with argument 3 to `f_70005e6830` | I |
| `0x7000a5ea10` | handles event `0x11b`, reads field `+0x530`, calls `f_7000a5d180` | I |
| `0x7000a5eaa8` | forwards event `0x11b` with null argument to `f_70005e69d0` | I |
| `0x7000a5eabc` | destroys subtree of node at `-0x8`, clears its links | I |
| `0x7000a5eaf0` | builds node with `f_7000a5e4bc` when pointer at `+0x10` is null | I |
| `0x7000a5ec20` | searches `0xa0`-byte records keyed at `+0x20`, calls `f_70000e3894` | I |
| `0x7000a5ec80` | builds a mission criteria record from XML (`criteria_id`, `sub_mode`) and reallocates the criteri... | C |
| `0x7000a5ef20` | parses criteria_id with stoi and builds a criteria object | C |
| `0x7000a5f0ec` | tests pointer at `+0x8`, calls `f_7000a60220`, tail `f_7000a600c0` | I |
| `0x7000a5f134` | returns bit from byte table at `+0xa84` for index up to `0x66` | I |
| `0x7000a5f1f8` | computes element count of `0xa0`-byte vector at `+0x20` | I |
| `0x7000a5f214` | returns bounds-checked element `x1` of `0xa0`-byte array at `+0x20` | I |
| `0x7000a5f244` | ostream inserter writing members, tests flag at `+0x48` | C |
| `0x7000a5f2ec` | ostream inserter, adjusts virtual base through vtable[`-0x18`] | C |
| `0x7000a5f39c` | ostream inserter freeing a temporary buffer via free | C |
| `0x7000a5f44c` | ostream inserter with flag `+0x48`, frees temporary via free | C |
| `0x7000a5f4fc` | ostream inserter on virtual base, frees temporary via free | C |
| `0x7000a5f5b4` | destructor: resets vtable from `+0xf38`, destroys streambuf at `+0x40` | C |
| `0x7000a5f610` | deleting destructor: resets vtable `+0xf38`, frees buffer via free | C |
| `0x7000a5f674` | raises `+0x58` to `+0x30` then virtual dispatch slot `+0x20` | I |
| `0x7000a5f78c` | thunk: loads the vtable at `x0` and tail-dispatches its `+0x20` slot with `x2` set to 0 | I |
| `0x7000a5f7a0` | raises `+0x58` to at least `+0x30`, returns byte from it | I |
| `0x7000a5f7f0` | raises `+0x58` bound, stores decremented pair at `+0x18`, returns 0 | I |
| `0x7000a5f85c` | walks callback list, stores new index at `+0x58` | I |
| `0x7000a5fa34` | recursively frees tree children via `f_70015410b4` | I |
| `0x7000a5fa8c` | rebuilds condition container: clears `+0x18`, calls `f_700000e650` | I |
| `0x7000a5fbd0` | erase loop over a vector of 3-way-divided elements: walks with the `0xcccd` reciprocal and compacts... | I |
| `0x7000a5fd50` | `std::vector` length_error trap: reports the `vector` literal through `f_700000e650` at offset `+0x4c0`... | C |
| `0x7000a5fd70` | vector insert/erase with memmove: shifts the elements of a 3-way element type then tail-calls the... | I |
| `0x7000a60044` | `std::vector` length_error path that reports the `vector` literal and then continues into `f_7000a60058` | C |
| `0x7000a60058` | recursively destroys tree nodes with `f_7000a5e4f4` | I |
| `0x7000a600c0` | container growth for a 20-byte element type: recomputes the buffer size with the reciprocal const... | I |
| `0x7000a60220` | inserts element with memmove, rebalances via `f_7000a60450` | C |
| `0x7000a60450` | copies string elements with memmove and `f_70000e3894` | C |
| `0x7000a605d0` | compares keys then inserts through `f_7000a60700` | I |
| `0x7000a60700` | compares int at `+0x1c` and stores node pointer at *`x2` | I |
| `0x7000a608c8` | `std::vector` length_error trap: adds `0x4c0` to `x0` and calls `f_700000e650` with the `vector` message... | C |
| `0x7000a608e0` | allocates `0x1400` bytes with operator new[] and initialises `0x80` entries | C |
| `0x7000a6098c` | frees buffer at `+0x0` and zeroes the pair | C |
| `0x7000a609c8` | allocates `0x68`-byte object, stores it at global`+0xc50` | C |
| `0x7000a609fc` | destroys object at global`+0xc50` and clears the pointer | C |
| `0x7000a60a38` | empty function, 5 lines: 4-byte body with no operations at all | I |
| `0x7000a60a3c` | saves argument and vector registers to stack for a large body | I |
| `0x7000a60a70` | decompresses a block and prints `BAD COMPRESS` when the size check at `+0x14` fails, calling f_7000... | C |
| `0x7000a60d90` | clears a buffer with memset then calls `f_7000a45844` | C |
| `0x7000a61090` | copies a block with memcpy, source chosen by compare | C |
| `0x7000a61200` | dispatches on 16-bit code at `+0x10`, tail `f_7000a60a70` | I |
| `0x7000a61340` | allocates a buffer with operator new[] and fills it | C |
| `0x7000a6184c` | null-checked deallocator: returns when `x0` is null, otherwise tails to free | C |
| `0x7000a61860` | allocates a `0x158`-byte record with operator new[] and walks a string table, printing SKIP lines a... | C |
| `0x7000a61fe0` | allocates a `0x4b8`-byte block with operator new[] and fills it | C |
| `0x7000a623a0` | builds stats block, logs `TOTAL`/MAX, frees the temporary | C |
| `0x7000a624b0` | initializer for the render/UI block at `+0xc58`: stamps double-valued defaults into `+0x0`, `+0x50` and... | I |
| `0x7000a62974` | stores a string into map entry via strlen/memmove, tail `f_7000a62a50` | C |
| `0x7000a62a50` | inserts entry keyed at `+0x28` into hash map, calls `f_7000a62c40` | I |
| `0x7000a62c40` | resolves a map entry by name then releases it | I |
| `0x7000a62d88` | deleting destructor: calls `f_7000a62a50` then `f_7001541118` | I |
| `0x7000a62db4` | parses a result object, allocating the node with operator new; logs... | C |
| `0x7000a62ed8` | lazily builds the global name-hash map, returns interned entry | C |
| `0x7000a62fc0` | interns a name into the string-to-hash table, reporting a `StringToHashAdd` collision when the new... | C |
| `0x7000a632a8` | destructor: resets vtable `+0xc90`, frees string at `+0x20` | I |
| `0x7000a63300` | interns nested keys via `f_7000a62ed8` then tail `f_7001539c80` | I |
| `0x7000a633a0` | prints the dedupe-key histogram: totals for keys used once, twice, three times, more than three a... | C |
| `0x7000a63530` | parses serialized object text and feeds `f_7000a638a0` | C |
| `0x7000a638a0` | finds or inserts a named map node keyed by `0x83` string hash | I |
| `0x7000a63b28` | returns this`+0x10` | I |
| `0x7000a63b30` | reads a non-empty string attribute by name | I |
| `0x7000a63c90` | reads a string attribute by name using strlen | C |
| `0x7000a63e30` | reads a float attribute by name via atof | C |
| `0x7000a63f80` | reads a float attribute via atof then stores extra fields | C |
| `0x7000a640d0` | parses a text setting into a value, comparing the input against the literal `true` with strcasecm... | C |
| `0x7000a64240` | reads an int attribute by name via atoi | C |
| `0x7000a643b0` | reads an int attribute by name via atoi | C |
| `0x7000a64520` | reads a long attribute by name via strtol | C |
| `0x7000a64690` | reads an attribute by name via sscanf | C |
| `0x7000a64800` | reads an int attribute by name via atoi, third variant | C |
| `0x7000a649d0` | reads an int attribute by name via atoi, fourth variant | C |
| `0x7000a64ba0` | reads an unsigned attribute by name via strtoul | C |
| `0x7000a64d90` | reads an attribute by name via sscanf into two values | C |
| `0x7000a64ef0` | writes a string attribute into the map, tail `f_7000a638a0` | I |
| `0x7000a65018` | 5-line forwarder that jumps straight to `f_7000a638a0`; 32 call sites share it | I |
| `0x7000a6501c` | passes SSO string pointer and tail `f_7000a638a0` | I |
| `0x7000a65030` | formats into a `0x40`-byte buffer with snprintf then stores | C |
| `0x7000a65090` | formats with snprintf and stores a named attribute | C |
| `0x7000a650f0` | formats with snprintf and stores a named attribute | C |
| `0x7000a65150` | formats with snprintf and stores a named attribute | C |
| `0x7000a651b0` | returns data pointer of string member at `+0x40` | I |
| `0x7000a651c8` | returns whether the string member at `+0x58` is empty | I |
| `0x7000a651e8` | passes string member at `+0x58` to `f_70000e3b50` | I |
| `0x7000a65200` | accessor thunk: sets `x1` to `x0 + 0x58` and tail-calls `f_70000e3b50`, handing out the string member a... | I |
| `0x7000a65210` | parses string member `+0x58` with atoi into *`x19` | C |
| `0x7000a65250` | allocates a `0x70`-byte map node and inserts the named key | I |
| `0x7000a65420` | registers a named object in the hash map, tail `f_7000a65760` | I |
| `0x7000a65760` | copies key/value pairs into a map bucket with memmove | C |
| `0x7000a659c0` | hash lookup returning the pointer stored at entry`+0x28` | I |
| `0x7000a65a70` | hash lookup returning the address of entry field `+0x28` | I |
| `0x7000a65b20` | resolves string via SSO flag then runs a large body | I |
| `0x7000a65bd8` | writes the XML header and checks the estimated document size, warning that a string was reallocat... | C |
| `0x7000a65e60` | serializes an object to XML text, sanitizing strings | C |
| `0x7000a660d0` | builds the final XML document text into a buffer | I |
| `0x7000a67160` | XML escaping pass: replaces &, <, >, quote and apostrophe with their entities, reporting... | C |
| `0x7000a674d0` | walks XML text, sanitizing and escaping strings | C |
| `0x7000a678ec` | destructor: resets vtable `+0xf70`, destroys member at `+0x38` | I |
| `0x7000a6794c` | constructor: sets vtable `+0xcb0`, zeroes fields to `+0xc8` | I |
| `0x7000a679ac` | constructor: sets vtable `+0xcd0`, zeroes fields to `+0xe0` | I |
| `0x7000a67a10` | constructor: sets vtable `+0x840`, memsets `0x1d4` bytes at `+0x4c` | C |
| `0x7000a67a54` | constructor: sets vtable `+0x7c0`, stores args at `+0x10` and `+0x18` | I |
| `0x7000a67a84` | constructor: sets vtable `+0xcf0`, zeroes members | I |
| `0x7000a67aa8` | constructor: sets vtable `+0xf98` and int `0x44c` at `+0x8` | I |
| `0x7000a67ad8` | constructor: sets vtable `+0xfa0` and `0x63` at `+0x10` | I |
| `0x7000a67b28` | constructor: sets vtable `+0xd50` and `0x101` at `+0x28` | I |
| `0x7000a67b78` | constructor: sets vtable fields from `+0xd70` and `+0xd90` | I |
| `0x7000a67b90` | setter that fills the 16-byte descriptor at `x0` with a pointer into the global block at `+0xda0` and... | I |
| `0x7000a67ba4` | constructor: sets vtable `+0x550` and stores the argument at `+0x10` | I |
| `0x7000a67bcc` | constructor: sets vtable `+0xdb0`, zeroes members at `+0x8`..`+0x30` | I |
| `0x7000a67bf4` | maps a singles reward type 8..`0x1f` to its table entry at `+0xb18`, logging... | C |
| `0x7000a67c3c` | constructor: sets vtable `+0x210`, zeroes members to `+0x1c` | I |
| `0x7000a67c60` | constructor: sets vtable `+0x318` and `0x539` at `+0x20` | I |
| `0x7000a67c94` | resets the singles manager: zeroes the `+0x78`, `+0x18`/`+0x20` and `+0x10`/`+0x28`/`+0x40` sub-objects and t... | C |
| `0x7000a67e40` | destroys stored records: frees pointers, calls `f_7000a7ccf0` | I |
| `0x7000a682e4` | deleting destructor: calls `f_7000a67e40` then `f_7001541118` | I |
| `0x7000a68310` | releases singleton at global`+0xfd0` and clears the pointer | I |
| `0x7000a68360` | calls virtual slot `+0x8` on singleton at global`+0xfd0` | I |
| `0x7000a68398` | single-player challenge save loader: dispatches on `SinglesChecksum` / `SinglesGroups` /... | C |
| `0x7000a68770` | loads the singles checksum file, reading each `value` element of the `Checksum` section of the... | C |
| `0x7000a68a50` | loads the singles groups file: walks every `Group` node of `SINGLES GROUPS FILE XML` into the... | C |
| `0x7000a68fd0` | loads the singles sets file: reads `Name`, `Description` and `GroupId` for each... | C |
| `0x7000a69710` | loads the singles moments file and drives the found-count dialog that asks whether to save and ap... | C |
| `0x7000a6a3b0` | serializes a moment object into XML elements | C |
| `0x7000a6a790` | walks vector at `+0x4b8`..`+0x4c0` emitting elements | I |
| `0x7000a6a8d0` | front-end element factory: builds a menu element from XML (MLElement name=`%s`) and maps style name... | C |
| `0x7000a6b6f4` | builds an XML element from strings via `f_70009b69f8` | I |
| `0x7000a6b910` | fills element fields and appends child nodes | I |
| `0x7000a6bc10` | builds an array member with memmove from `f_7000a80d10` | C |
| `0x7000a6bf60` | parses result object fields including USER WIN into structure | C |
| `0x7000a6c5f4` | returns whether singleton field `+0x24` equals 1 | I |
| `0x7000a6c650` | returns record pointer chosen by flag bit and index | I |
| `0x7000a6c910` | indexes a `0xb8`-byte array at `+0x158` through pointer `+0x28` | I |
| `0x7000a6cb20` | looks up an entry in the table at `+0x958` | I |
| `0x7000a6cda0` | looks up an entry in the table at `+0x958`, alternate variant | I |
| `0x7000a6d008` | copies field `+0x8` from the `f_7000a6cda0` result | I |
| `0x7000a6d050` | returns the global game-state singleton, thread-guarded | C |
| `0x7000a6d4e0` | looks up a table entry at `+0x958` for the current record | I |
| `0x7000a6d75c` | gets the singleton then tail-calls `f_7000a6d4e0` | I |
| `0x7000a6d7a0` | gets the singleton then updates its record fields | I |
| `0x7000a6d968` | destructor: resets vtable `+0xf80`, frees string at `+0xc0` | I |
| `0x7000a6daac` | destructor: resets vtable `+0xf88`, frees member at `+0xd8` | I |
| `0x7000a6dbf0` | parses a numeric list from text with atoi into a vector | C |
| `0x7000a6e170` | parses a numeric list from text with atoi, second variant | C |
| `0x7000a6e6f0` | parses a string list into a vector via strlen and memmove | C |
| `0x7000a6ebd0` | divides the byte span at `+0xf8` by `0x100` to count elements | I |
| `0x7000a6ec20` | iterates the vector at `+0xe0` calling `f_7000a6ed7c` | I |
| `0x7000a6ed7c` | tests singleton record byte `+0x21` against 7 | I |
| `0x7000a6edc0` | resolves a record pointer from an index, null when `x1` is 0 | I |
| `0x7000a6ef7c` | returns byte `+0x1f` of the singleton record | I |
| `0x7000a6efb0` | returns byte `+0x20` of the singleton record | I |
| `0x7000a6eff0` | iterates the criteria list, clearing entries via `f_700091482c` | I |
| `0x7000a6f1d0` | walks the criteria list calling `f_7000a6ec20` per entry | I |
| `0x7000a6f3c0` | iterates the progress vector calling `f_7000a6f6a0` | I |
| `0x7000a6f6a0` | collects matching criteria into a result vector | I |
| `0x7000a6f894` | returns the element count produced by `f_7000a6f6a0` | I |
| `0x7000a6f910` | formats criteria progress into a text line via snprintf | C |
| `0x7000a6fc30` | counts `0x100`-byte elements in the vector at `+0xf8` | I |
| `0x7000a6fc70` | stores a 16-bit element count at `+0x90a` from vector `+0xf8` | I |
| `0x7000a6fd10` | iterates progress entries calling `f_7000a70024` | I |
| `0x7000a70024` | returns field `+0xd8` of the object at global`+0x698` | I |
| `0x7000a7007c` | returns field `+0xd8` of the singleton at global`+0xfd0` | I |
| `0x7000a700b8` | returns field `+0xd8` of the singleton, both levels null-checked | I |
| `0x7000a70110` | stores `x1` into singleton field `+0x1c` | I |
| `0x7000a70134` | stores `x1` into singleton field `+0x28` | I |
| `0x7000a70158` | passes the singleton string at `+0x140` to `f_70000e3b50` | I |
| `0x7000a70180` | walks and rebuilds the child list at `+0x118` of the moment object, bailing out when the head point... | I |
| `0x7000a70404` | dispatches on byte code `x2` to a 2140-op serializer body | I |
| `0x7000a70440` | rebuilds a card/player vector: compares the range in `x2` with the destination range and reallocate... | I |
| `0x7000a70c64` | matches two card records on `rarity_id` and `type_id` and copies the better one, comparing the +0... | C |
| `0x7000a70e00` | serializes a moment totals block: `winning_totals`, `losing_totals` and `bonus_totals` entries wi... | C |
| `0x7000a71e80` | moment-group rebuild: fetches the object at `+0xd8` and re-runs the sub-parsers for its groups, scr... | I |
| `0x7000a7285c` | reads record fields and calls UI helpers, tail `f_70009fcf58` | I |
| `0x7000a72aa0` | reads the `outs_remaining` situation value, matches it with strcmp and passes the setup object on... | C |
| `0x7000a72c60` | large loader that fills a game record from stored data | I |
| `0x7000a73580` | moment-criteria reader: matches the situation key `outs_remaining` and dispatches the parsed valu... | C |
| `0x7000a73c20` | builds a moment setup from its XML: `OptionsList`, `GameplaySetupData`, `OpponentTeamData`,... | C |
| `0x7000a747d0` | large writer serializing a record, tail `f_7001539c80` | I |
| `0x7000a75080` | stashes the selected moment `criteria`: copies the `criteria`, `goals` and `bonus_goals` lists wi... | C |
| `0x7000a75740` | builds a criteria entry from moment/mission data | I |
| `0x7000a758a8` | formats one criteria entry: builds its `desc` and `status` text with snprintf and appends it to t... | C |
| `0x7000a75df0` | copies criteria fields out of a moment record | I |
| `0x7000a75f60` | parses a totals block: reads `value` and `success` under `winning_totals` and `losing_totals` int... | C |
| `0x7000a76130` | checks criterion fields `+0x1c`/`+0x24` then calls `f_7000a75740` | I |
| `0x7000a76200` | evaluates a moment condition against live game state | I |
| `0x7000a76500` | evaluates a related condition through the `f_700184` helpers | I |
| `0x7000a766cc` | returns whether `f_7000a766e8` yields the value 2 | I |
| `0x7000a766e8` | reads record byte `+0x34` and evaluates a condition | I |
| `0x7000a767a0` | clears the vector at `+0x238` via `f_7001868870` | I |
| `0x7000a76830` | evaluates a multi-part at-bat condition from game state | I |
| `0x7000a76b00` | walks a `stat_binder` block, pulling its `condition`, `field`, `value` and `mode` pairs; the map... | C |
| `0x7000a76f20` | reads the three bonus criteria blocks `first_bonus`, `second_bonus` and `third_bonus` out of the... | C |
| `0x7000a77de0` | parses a moment lock settings: `team_lock`, `series_lock` and `rarity_lock` plus `attempts`,... | C |
| `0x7000a77fd0` | frees element lists then updates via `f_7000a6fd10` | I |
| `0x7000a780c0` | destroys three member lists at `+0x8`, `+0x140` and `+0x158` | I |
| `0x7000a781d0` | reads the gameplay options block: `Balks`, `Ejections`, `GuessPitch`, `Quadrant`, `Classic` and... | C |
| `0x7000a788b0` | reads a team block: switches on `TeamType` between `mlb_team` and `custom_team` and stores... | C |
| `0x7000a789e0` | reads the criteria team block: `TeamType` selects `mlb_team`, `custom_team` or `user_dd_team`, th... | C |
| `0x7000a78d38` | reads the four current-player slots (cpu and user batter/pitcher) together with the two is-starte... | C |
| `0x7000a78fc4` | parses a `Type`/`Value` pair into the starting situation variant object, delegating the sub-objec... | C |
| `0x7000a79220` | reads the starting-situation gameplay block: `HittingStyle`, `PitchLocation`, the two AI bunt fla... | C |
| `0x7000a79770` | destructor: resets vtable `+0xd10`, frees member at `+0x38` | I |
| `0x7000a797c0` | destructor: resets vtable `+0xfa0`, tears down members to `+0xa0` | I |
| `0x7000a798c0` | iterates a list building nodes via `f_7000a79a20` | I |
| `0x7000a79a20` | resets vtable `+0xfa8` then copies from the table at `+0x958` | I |
| `0x7000a79b10` | appends a parsed value to the vector kept at `+0xd90`: compares the begin and end pointers, then ta... | I |
| `0x7000a79c80` | destructor: resets vtable `+0xdb0`, frees member at `+0x30` | I |
| `0x7000a79cd0` | parses a moment reward list, reading `type`, `value`, `rarity_id`, `type_id` and `last_name` for... | C |
| `0x7000a7aa60` | parses a moment header (`name`, `description`, `num_games`, `cur_game`, `remaining_games`) and re... | C |
| `0x7000a7b94c` | computes `SinglesChecksum` through `f_7000a68398` with flag 1 | C |
| `0x7000a7b9a0` | counts non-zero bytes in the record fields `+0x8` to `+0x12` | I |
| `0x7000a7ba10` | maps byte flags at `+0x8`/`+0x9` to the values 6 or 7 | I |
| `0x7000a7bae8` | maps an index up to 8 through the byte table at `+0x5be` | I |
| `0x7000a7bb5c` | returns whether the pointer at `+0x70` is non-null | I |
| `0x7000a7bb80` | tests singleton field `+0x38` equals 4 | I |
| `0x7000a7bc20` | loads the pointer at `+0x8f8`, builds items when null | I |
| `0x7000a7bcf0` | loads the onboarding progress block: `onboarding_phase`, `moments_total`, `moments_complete` and... | C |
| `0x7000a7bfd0` | clears the vector range `+0x8c8` to `+0x8d0` | I |
| `0x7000a7c0f4` | deleting destructor: calls `f_7000a6d968` then `f_7001541118` | I |
| `0x7000a7c120` | deleting destructor: calls `f_7000a6daac` then `f_7001541118` | I |
| `0x7000a7c14c` | releases this through `f_7001541118`, deleting destructor stub | I |
| `0x7000a7c170` | destructor: resets vtable `+0xf98`, frees member at `+0x38` | I |
| `0x7000a7c1d0` | deleting destructor: calls `f_7000a797c0` then `f_7001541118` | I |
| `0x7000a7c1fc` | deleting destructor: calls `f_7000a79a20` then `f_7001541118` | I |
| `0x7000a7c228` | releases this through `f_7001541118`, deleting destructor stub | I |
| `0x7000a7c24c` | releases this through `f_7001541118`, deleting destructor stub | I |
| `0x7000a7c270` | destructor: resets vtable `+0xfc0`, frees vector at `+0x4c0` | I |
| `0x7000a7c2d0` | `std::vector` length_error path that reports the `vector` literal and then continues into `f_7000a7c2e4` | C |
| `0x7000a7c2e4` | assigns string members from another object via memmove | C |
| `0x7000a7c5f0` | copies string vector elements, tail `f_7000a7c778` | C |
| `0x7000a7c764` | `std::vector` length_error path at `+0x4c0` whose tail continues into `f_7000a7c778` | C |
| `0x7000a7c778` | `std::vector` length_error trap with the `vector` literal, four callers, ends inside the length_err... | C |
| `0x7000a7c790` | fills an object member from table `+0xfa8` using `f_70008e5760` | I |
| `0x7000a7ca30` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x7000a7caf8` | recursively frees tree nodes via `f_70015410b4` | I |
| `0x7000a7cb50` | recursively destroys child nodes, then `f_70015410b4` | I |
| `0x7000a7cc20` | recursively destroys child nodes, then `f_70015410b4` | I |
| `0x7000a7ccf0` | recursively frees left and right children then the node | I |
| `0x7000a7cdac` | recursively frees both children then the node | I |
| `0x7000a7ce40` | recursively destroys node children via `f_70015410b4` | I |
| `0x7000a7cf10` | recursively destroys node children via `f_70015410b4` | I |
| `0x7000a7cfe0` | recursively walks a linked node loaded from `+0x0` | I |
| `0x7000a7d0b0` | recursively walks a linked node loaded from `+0x0` | I |
| `0x7000a7d180` | recursively walks a linked node loaded from `+0x0` | I |
| `0x7000a7d248` | recurses left and right children then tail `f_7000a7d420` | I |
| `0x7000a7d2a0` | walks a vector of 24-byte group records (`0x6db7` reciprocal) and rebuilds it, with `f_7000a7d828` on... | I |
| `0x7000a7d420` | loads vtable slot `+0xf80` then copies into string and vector | I |
| `0x7000a7d828` | `std::vector` length_error trap reached from the groups `vector` code: reports the `vector` literal... | C |
| `0x7000a7d840` | walks the set vector by its element stride, computes the byte count and then tail-calls `f_7000a7d980` | I |
| `0x7000a7d980` | loads vtable slot `+0xf88` then copies into string and vector | I |
| `0x7000a7dd88` | `std::vector` length_error trap for the sets parser, raised at `x0 + 0x4c0` on the `vector` literal | C |
| `0x7000a7dda0` | walks the moment-set vector with the `0xf0f1` reciprocal and hands the reordered range to `f_7000a7df00` | I |
| `0x7000a7df00` | reads vtable `+0x840`, builds strings and vectors, tail `f_7000a7ea90` | I |
| `0x7000a7e7d0` | the most-reached `std::vector` length_error trap here: five callers, `vector` literal reported at x... | C |
| `0x7000a7e7f0` | copies a range of moment-set entries into the vector at `+0x0`/`+0x10`, with the `f_7000a7ea68` error t... | I |
| `0x7000a7ea68` | `std::vector` length_error path that reports the `vector` literal and continues into `f_7000a7ea7c` | C |
| `0x7000a7ea7c` | `std::vector` length_error path whose tail continues into `f_7000a7ea90`, shared by three call sites | C |
| `0x7000a7ea90` | recursively visits children at `+0x0` and `+0x8` | I |
| `0x7000a7eaf0` | builds vector and strings from `+0x10`, calls `f_7000a7ee50` | I |
| `0x7000a7ee50` | builds strings and vector via `f_70008d8c20`, `f_70008d8c0c` | I |
| `0x7000a7f160` | copies `StartingSituationData` strings into vector `f_7000a7c764` | I |
| `0x7000a7f570` | builds vector via `f_7000a7c2d0`, tail `f_7000a7c778` | I |
| `0x7000a7f8c0` | copies the situation option vector at `+0x0`/`+0x10` through `f_7000a7c790` and tail-calls `f_7000a7fb44`... | I |
| `0x7000a7fb44` | copies fields from `x1` into `x0`, tail `f_7000a805cc` | I |
| `0x7000a7fc10` | grows the situation vector when `x3` exceeds the element count (end minus begin shifted by 4), then... | I |
| `0x7000a7fea4` | `std::vector` length_error trap used by the two situation-`vector` resizers, 28 bytes with two trap... | C |
| `0x7000a7fec0` | resizes the starting-situation vector at `+0x0`/`+0x10` and tail-calls `f_7000a80190` on the error path | I |

</details>
<details>
<summary><code>0x7000a80000</code> to <code>0x7000abffff</code> · 203 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000a80190` | `std::vector` length_error trap for the situation data, 32 bytes and three trap sites at `x0 + 0x4c0` | C |
| `0x7000a801b0` | reallocates the situation vector: memmove of the elements plus a basic_string copy, with `f_7000a8`... | I |
| `0x7000a805cc` | `std::vector` length_error path that reports the `vector` literal and continues into `f_7000a805e0` | C |
| `0x7000a805e0` | copies object pair at `+0x0` into string and vector | I |
| `0x7000a808c0` | team-record append: walks the records using the `0x37a7` element reciprocal, then tail-calls f_7000... | I |
| `0x7000a80a40` | grows the team-record vector by index (`0xaaaa` reciprocal) and tail-calls `f_7000a80ba0` after the r... | I |
| `0x7000a80ba0` | indexes vector `f_7000a80190` using divide-by-12 magic | I |
| `0x7000a80d10` | builds string and vector from pair at `+0x0`, tail `f_7000a805cc` | I |
| `0x7000a81000` | reads vtable `+0x958` then fills a `0x40`-byte buffer | I |
| `0x7000a811a0` | reads vtable `+0x958` then fills a `0x40`-byte buffer | I |
| `0x7000a81340` | reads vtable `+0x958` then fills a `0x40`-byte buffer | I |
| `0x7000a814e0` | reads vtable `+0x958` then copies `0x80` bytes | I |
| `0x7000a816c4` | initialises object: vtable `+0x4c8` at `+0x0`, ones at `+0x8` and `+0xc` | I |
| `0x7000a816ec` | formats hex text into buffer at `+0x2b8` | C |
| `0x7000a81a18` | deleting destructor for CChallengeModuleSetupVsMLBArena: tails to free with no member releases | C |
| `0x7000a81a1c` | class-name accessor: returns `x0 + 0x3ed`, the `CChallengeModuleSetupVsMLBArena` literal | C |
| `0x7000a81a28` | destructor hook for CChallengeStateInfoVsMLBArenaSetup: saves `x0` and calls `f_7001541118` with no m... | C |
| `0x7000a81a4c` | constant getter returning 5 for the CChallengeStateInfoVsMLBArenaSetup vtable slot 2 | I |
| `0x7000a81a54` | returns the `CChallengeStateInfoVsMLBArenaSetup` class-name pointer at `x0 + 0xdba` | C |
| `0x7000a81a60` | builds the same text at `+0x2b8` plus `f_70017c24a4` conversion | I |
| `0x7000a81e04` | deleting destructor for CChallengeModuleSingles: a bare tail to free | C |
| `0x7000a81e08` | class-name accessor returning `x0 + 0x889`, the `CChallengeModuleSingles` literal | C |
| `0x7000a81e14` | passes 4-byte field at `+0xa8c` to `f_70009c1850` | I |
| `0x7000a81e98` | destructor of the gameplay-play class: resets the embedded vtable pointers at `+0x0`/`+0x50` and rele... | I |
| `0x7000a81eec` | adjustor thunk: subtracts `0x50` from `x0` and tail-calls the base destructor `f_7000a81e98` | I |
| `0x7000a81ef4` | deleting destructor: runs `f_7000a81e98` and then calls `f_7001541118` to release the storage | I |
| `0x7000a81f20` | adjusting deleting destructor: subtracts `0x50`, runs the base destructor `f_7000a81e98`, then frees... | I |
| `0x7000a81f50` | sets up the solo-play fielders: sets the `+0x5b` flag, logs the SOLO `SETUP` PLAY batter/1B/2B/3B l... | C |
| `0x7000a82224` | progress hook per tick: when the `+0x58` flag is set it runs `f_7000a81f50` and increments the `+0x60`... | C |
| `0x7000a82270` | sets float -1.0 and calls `f_70009c1ca8` with 8 | I |
| `0x7000a823ac` | allocates `0x1518` bytes and calls `f_7000a81e14` | I |
| `0x7000a823f4` | slot 7 teardown: clears the `+0xfd8` pointer, calls `f_7000a609fc` and then tail-calls `f_7000a52bec` | I |
| `0x7000a82420` | 913-line play-vtable slot 3 handler: rewrites the play state string through the marker table and... | C |
| `0x7000a82b2c` | copies `0xd8` bytes from `+0x120` and calls `f_7000a46f28` | I |
| `0x7000a82d8c` | swing-result packet handler: range-checks the id `0x86`..`0x90`, ORs the table flag into `+0x34` and re... | C |
| `0x7000a82e24` | network byte-order fixup: converts the two 16-bit fields of the packet with ntohs and rejects it... | C |
| `0x7000a82e94` | the same ntohs pair fixup for the second play vtable (slot 11): converts the `+0x0`/`+0x2` words and... | C |
| `0x7000a82f04` | progress-off hook: logs the progress-off line, clears the `+0x5a` flag and copies the `+0x9` byte int... | C |
| `0x7000a82f6c` | progress-off hook of the second play vtable: the same two logs but working on the `+0x8`, `+0xa` and... | C |
| `0x7000a82fd4` | game-over hook: logs the game-over line, clears `+0x5a` and sets the finished flag at `+0x5c` | C |
| `0x7000a83008` | game-over hook of the second play vtable: logs the game-over line, clears `+0xa` and sets `+0xc` | C |
| `0x7000a8303c` | message dispatcher on the id in `x1`: branches on 3, 4, `0x800` and `0x800000` and calls the matching p... | I |
| `0x7000a831d4` | adds 1.0 to the float at `+0x18` of the play object and then tail-calls `f_7000a82270` (time/frame ac... | I |
| `0x7000a831e4` | sends a `0x175`-tagged packet: copies the `+0x8` byte and the two `+0xc` words of `x1` into a stack packe... | I |
| `0x7000a83220` | the same `0x175` packet send for the second play vtable slot 7, building the stack packet from `x1` a... | I |
| `0x7000a8325c` | returns whether byte [`0xfd8`]`+0x58` is non-zero | I |
| `0x7000a83284` | reads object at `+0xfd8` then calls `f_70009b69f8` | I |
| `0x7000a832dc` | returns whether byte [`0xfd8`]`+0x5a` is non-zero | I |
| `0x7000a83304` | returns whether byte [`0xfd8`]`+0x5c` is non-zero | I |
| `0x7000a8332c` | returns whether byte [`0xfd8`]`+0x59` is non-zero | I |
| `0x7000a83354` | returns the 32-bit field [`0xfd8`]`+0x60` | I |
| `0x7000a83380` | reads `+0xfd8` object then calls `f_7000a4689c` and `f_7000a46a08` | I |
| `0x7000a83488` | empty function, 5 lines: 4-byte body occupying slot 2 of the second play vtable, no operations | I |
| `0x7000a8348c` | empty function, 5 lines: 4-byte body in slot 3 of the second play vtable, nothing to run | I |
| `0x7000a83490` | empty function, 5 lines: 4-byte body filling slot 4 of the second play vtable | I |
| `0x7000a83494` | empty function, 5 lines: 4-byte body in slot 5 of the second play vtable | I |
| `0x7000a83498` | empty function, 5 lines: 4-byte body in slot 6 of the second play vtable | I |
| `0x7000a8349c` | static init fills a `0x1070`-byte pointer table from `x1` | I |
| `0x7000a83760` | constructs object from `x1+0x8`, builds vector, tail `f_7000a83ddc` | I |
| `0x7000a83ddc` | bounds-checked 32-bit read from vector at `+0x60` | I |
| `0x7000a83e00` | map lookup on vector at `+0x40` with static guard | I |
| `0x7000a83edc` | installs vtable and tests bit 0 of byte `+0xe8` | I |
| `0x7000a83fb0` | looks up entry on vector at `+0x48` with guard | I |
| `0x7000a84090` | destructor of a small class: installs the vtable from the `+0x10` slot and releases the `+0x60` point... | I |
| `0x7000a84140` | looks up entry on vector at `+0x50` with guard | I |
| `0x7000a8421c` | destructor sibling: installs the vtable from the `+0x20` slot and releases the `+0xe8` pointer when t... | I |
| `0x7000a842c0` | looks up entry on vector at `+0x58` with division magic | I |
| `0x7000a8438c` | third destructor sibling: vtable from the `+0x30` slot, releases the `+0x38` pointer when the `+0x28` f... | I |
| `0x7000a84408` | clamps index against 22 then tail `f_70017c2740` | I |
| `0x7000a84490` | compares pointer at `+0x48` with the other object's `+0x50` | I |
| `0x7000a84674` | empty function, 5 lines: 4-byte body, no operations and no callers | I |
| `0x7000a84678` | reads profile object at `+0x318` then calls `f_7000a84f0c` | I |
| `0x7000a84728` | queries the universal profile: fetches it, checks the `+0x318` object and returns 0 when either is... | C |
| `0x7000a84780` | profile-view response handler: parses the reply and logs the view-profile timeout, setting... | C |
| `0x7000a84950` | parses number with strtoul into profile map at `+0x318` | I |
| `0x7000a849a8` | reads profile object at `+0x318` and returns a field | I |
| `0x7000a84a60` | checks the stubs earning cap: reads the `+0x318` wallet and calls the client currency wallet purcha... | C |
| `0x7000a84b1c` | sets client_currency_wallet_purchased in `UNIVERSAL_PROFILE` | C |
| `0x7000a84b68` | loads a viewed profile: `player_id`, `vanity` and the equipped nameplate fields into the... | C |
| `0x7000a84e8c` | resolves data at `+0xb0` and `+0x3a8`, tail `f_700153865c` | I |
| `0x7000a84ecc` | `UniversalProfileState` virtual slot 0: a bare forwarder to `f_70007e10f0` with no extra work | C |
| `0x7000a84ed0` | deleting destructor: calls `f_7000a84ecc` then free | I |
| `0x7000a84ef4` | `UniversalProfileState` slot 6: runs `f_70007df4cc` then `f_7000a84f0c` with `x1` = 1, i.e. a refresh req... | C |
| `0x7000a84f0c` | issues the universal-profile refresh: takes the `+0x318` profile and runs the query with a response... | C |
| `0x7000a84fec` | `UniversalProfileState` slot 7: pure forwarder to `f_70007df4d0` | C |
| `0x7000a84ff0` | builds the universal-profile view request: packs `username`, `vanity` and `level_prog` into the... | C |
| `0x7000a85274` | returns the `UniversalProfileState` class-name pointer at `x0 + 0xce` | C |
| `0x7000a85280` | builds a 24-byte result pair: the string at global `+0x718` and the pointer taken from the `+0x40` me... | I |
| `0x7000a852a4` | deleting destructor with no member cleanup: a bare tail to free for the `0x70021a1128` vtable | C |
| `0x7000a852a8` | bounded record copy: checks the capacity at `+0x18` against `x3`, copies `0x18`-byte records and tail-c... | I |
| `0x7000a85334` | capacity-checked virtual dispatch: needs `x1` non-null, the `+0x18` capacity to fit and `x1+0xc0` set,... | I |
| `0x7000a85384` | getter returning the 64-bit capacity/count word at `+0x18` | I |
| `0x7000a8538c` | constant getter returning 1 for vtable `0x70021a1128` slot 5 | I |
| `0x7000a85394` | teardown for the `0x70021a1168` vtable: calls `f_700088feb8` and then tail-calls `f_70008b8530` | I |
| `0x7000a853b8` | virtual thunk: loads the vtable pointer pair at `+0x10`/`+0x20` and musttails through slot `x4` | I |
| `0x7000a853d4` | deleting destructor for the string-holding class: a bare tail to free | C |
| `0x7000a853d8` | string setter: capacity-checks `+0x18`, measures the source with strlen and copies it with memmove... | I |
| `0x7000a85620` | slot 3 variant of the string setter: the same strlen/memmove copy into the `+0x18` buffer, called f... | I |
| `0x7000a85780` | getter returning the buffer length word at `+0x18` (vtable `0x70021a1190` slot 4) | I |
| `0x7000a85788` | constant getter returning 2 for slot 5 of the string vtable | I |
| `0x7000a85790` | small destructor hook: stores `x0` on the stack and calls `f_7001541118` with no member work | I |
| `0x7000a857b4` | virtual thunk: dispatches through the vtable pointer at `+0x8`/`+0x18` using slot index `x4` | I |
| `0x7000a857d0` | allocates a `0x20`-byte node: vtable from the global at `+0x1d0`, the `+0x8` pointer of `x19` and a 16-by... | I |
| `0x7000a85814` | equality comparator: compares the pointers at `+0x8` and the 16-byte pair at `+0x10`, returning 1 whe... | I |
| `0x7000a85860` | resets the timer at `+0xf48` to `0x7530` and re-links the four 16-byte render slots at `+0x40`..`+0x68` | I |
| `0x7000a858e0` | checks pointer at `+0x410` then allocates for `f_7000a859dc` | I |
| `0x7000a85944` | virtual call on object at `+0x410`, slot 1 | I |
| `0x7000a8597c` | 33-caller getter: returns the global pointer stored in the block at `+0x410` | I |
| `0x7000a8598c` | zero-initialises fields from `+0x0` through `+0xb8` | I |
| `0x7000a859c8` | tests that state at `+0x0` is 8 through 10 | I |
| `0x7000a859dc` | installs vtable `+0x90`, resets `+0x98` and `+0x48` | I |
| `0x7000a85a30` | takes lock at `+0x90`, walks queue, calls `f_7000a85e60` | I |
| `0x7000a85b58` | content-downloader cancel: formats the log text through the string helpers at `+0xf8` and drops the... | C |
| `0x7000a85d0c` | resets download buffer state at `+0xb0` and `+0x20` | I |
| `0x7000a85e60` | walks list via `f_7000a88920`, compares `+0x8` and `+0x28` | I |
| `0x7000a85fb8` | deleting destructor: `f_7000a85a30` then free | I |
| `0x7000a85fe0` | compares roster name strings then tail `f_7000a8616c` | I |
| `0x7000a8616c` | checks roster name via memcmp and scans roster list | I |
| `0x7000a86230` | locks mutex at `+0xf8`, copies roster name, calls `f_7000a88b10` | I |
| `0x7000a86440` | iterates vector at `+0x8` calling `f_7000a88e10` | I |
| `0x7000a865b4` | notifies when flag `+0x98` is set and `+0xa8` non-null | I |
| `0x7000a866e8` | cancels download under lock at `+0xf8`, calls `f_7000a88b10` | I |
| `0x7000a86820` | finds content entry by name under lock at `+0xf8` | I |
| `0x7000a86968` | content-downloader disk load: rejects the load when m_state is wrong and rebuilds the `+0xf8` file-... | C |
| `0x7000a86bbc` | loads a downloaded file from disk, computes its MD5 and logs the loaded/error/empty variants of t... | C |
| `0x7000a86f28` | 22-caller helper that takes the downloader lock at `+0xf8` and returns the entry only when it is a... | I |
| `0x7000a86ffc` | finds content entry by name and calls `f_7000a88b10` | I |
| `0x7000a87130` | walks list at `+0x20`, builds strings, calls `f_7000a898b0` | I |
| `0x7000a87280` | content-downloader fetching step: pulls the next pending entry, logs the download URL and starts... | C |
| `0x7000a87598` | content-downloader dequeue: validates m_state, pops the pending queue with memmove and reports th... | C |
| `0x7000a87754` | content-downloader fetch URL: destroys the old fetch at `+0xf0`, checks the service context and sta... | C |
| `0x7000a878dc` | content-downloader fetching failure path: indexes the state table by `+0x24` and logs the `UpdateFet`... | C |
| `0x7000a87998` | content-downloader save step: stores the fetched content to disk, logging when the automatic rost... | C |
| `0x7000a87ba4` | parses the `content_update` JSON: `uuid`, `created_at`, `content_url` and `description` per... | C |
| `0x7000a87fb4` | logs download buffer state held at `+0xb8` | I |
| `0x7000a88040` | walks record container at `+0x20` comparing entries | I |
| `0x7000a88164` | finds entry, tests type 8, writes a zero byte | I |
| `0x7000a881c0` | builds the download file name: writes `NULL` for an empty string, appends `.zip` and checks the p... | C |
| `0x7000a8840c` | reports download progress through the `CNETDOWNLOAD` logger | I |
| `0x7000a884ac` | formats a `0x21`-byte hash as hex text | C |
| `0x7000a88580` | content-downloader start download: validates the URL and content size, sets the external buffer a... | C |
| `0x7000a8865c` | computes hash, strcmp with name, logs result | I |
| `0x7000a88720` | builds the `User` part of the request path, falling back to the literal at `+0x8a1` when the `+0xc00`... | C |
| `0x7000a888a0` | destroys tree children `+0x0` and `+0x8` then `f_7000a865b4` | I |
| `0x7000a88920` | walks `0x60`-byte record container at `+0x28` | I |
| `0x7000a88b10` | searches map comparing key bytes with memcmp | I |
| `0x7000a88c20` | looks up key, rebuilds record via `f_7000a8598c` | I |
| `0x7000a88e10` | grows container at `+0x20`, memmoves, calls `f_7000a893a0` | I |
| `0x7000a893a0` | iterates `0x18`-byte elements from `+0x10` | I |
| `0x7000a89530` | iterates `0x18`-byte records starting at `+0x0` | I |
| `0x7000a896d0` | walks linked list at `+0x8` then calls `f_7000a865b4` | I |
| `0x7000a897a0` | searches entries comparing keys with memcmp | I |
| `0x7000a898b0` | inserts into two containers of `0x38`-byte records | I |
| `0x7000a89c70` | iterates `0x18`-byte elements then dispatches indirectly | I |
| `0x7000a89e0c` | vtable `0x70021a1228` slot 1: saves `x0` and calls `f_7001541118` (destructor/dispose hook) | I |
| `0x7000a89e30` | virtual thunk for the same vtable: dispatch through the pointer pair at `+0x8`/`+0x18` | I |
| `0x7000a89e4c` | allocates a `0x20`-byte node with the vtable at global `+0x228` and copies `x19`'s `+0x8` plus a 16-byte... | I |
| `0x7000a89e90` | equality comparator: pointer at `+0x8` then the 16-byte pair at `+0x10`, returns 1 when both are equal | I |
| `0x7000a89ed0` | converts a stadium id between `MLB25` and `MLB24` by comparing the `+0x68` word and then re-dispatc... | C |
| `0x7000a89fd0` | tests type field `+0x60` against RIFF tag | C |
| `0x7000a89ff0` | copies payload when `+0x60` equals the RIFF tag | C |
| `0x7000a8a054` | frees tree nodes, clears `+0x688`, tail `f_7000df0950` | I |
| `0x7000a8a0b0` | tiny forwarder into `f_7000a8a0c0`, the `CURRENCY_TRUNC` number formatter | C |
| `0x7000a8a0c0` | initializes the currency/trend display block at `+0xbd8` with its six format ids and their float co... | C |
| `0x7000a8a844` | zeroes eight 16-byte slots at `+0x418` plus `0x30`..`0x70` | I |
| `0x7000a8a870` | giant action-shot text builder: formats player and team fields into colour-coded strings keyed by... | C |
| `0x7000a8c140` | formats a signed 3-digit suffix with the `,%03d%s` pattern into the caller buffer using snprintf... | C |
| `0x7000a8c250` | formats a number as plain units, thousands or millions depending on magnitude | C |
| `0x7000a8c310` | formats a date/time pair: combines the ISO timestamp and the long display form into one two-part... | C |
| `0x7000a8c628` | team-id lookup: range-checks `x0`+1 against `0x1e` and indexes the table at `+0x83c`, falling back to t... | C |
| `0x7000a8c654` | second team-id lookup: bound `0x1d`, table at `+0x8b8` and the same `TEAMIDERROR` fallback at `+0xf75` | C |
| `0x7000a8c67c` | formats the `CARD_%d_%d` key from `x0` and `x1` and tail-calls the shared key formatter `f_7000200044` | C |
| `0x7000a8c6a0` | formats the four-byte `CARD_%02X_%02X_%02X_%02X` key and tail-calls `f_7000200044` | C |
| `0x7000a8c744` | builds a two-part key from the packed id at `+0x4` and calls the `f_7000df0f50` / `f_7000df0fd0` pair | C |
| `0x7000a8c8a0` | parses integer text with atoi, tail `f_7000aac4c4` | I |
| `0x7000a8cbbc` | formats a gameplay duration in minutes with snprintf and appends it to the caller string (7 callers) | C |
| `0x7000a8d184` | forwarder: 5 lines ending in a jump to `f_7000aac4c4`, shared by 8 call sites | I |
| `0x7000a8d188` | resolves widget `0x1a` and stores handle at `+0x18` | I |
| `0x7000a8d1f0` | resolves widget id `0x1a`, returns its pointer | I |
| `0x7000a8d21c` | resolves widget id `0x19`, returns its pointer | I |
| `0x7000a8d248` | resolves widget id `0x13`, returns its pointer | I |
| `0x7000a8d274` | builds string then tail calls `f_7000a8d418` | I |
| `0x7000a8d418` | sets up UI text and buttons via `f_70004ba07c` | I |
| `0x7000a8d6cc` | handles decompression result and builds UI strings, 875 ops | I |
| `0x7000a8d9a0` | screen-stack pop loop: pops the screen set until the target is on top, warns when it pops past it... | C |
| `0x7000a8e158` | fires an animation on the current screen set, logging the fired animation or that the... | C |
| `0x7000a8e1d0` | fires the icon-bar animation: asks `f_7000aa617c` for the icon set and logs the fired animation or... | C |
| `0x7000a8e264` | focuses the icons screen set (id `0x19`) and logs the `SetFocusIcons` attempt with the focus changed... | C |
| `0x7000a8e328` | focuses the online screen set (id `0x1a`) and logs the `SetFocusOnline` attempt with the focus result | C |
| `0x7000a8e3ec` | generic `SetFocus` for 30 call sites: picks the online or icons set by querying the two screen-set... | C |
| `0x7000a8e5bc` | focus helper: asks the two screen-set queries which set is active (`0x19` or `0x1a`) and logs... | C |
| `0x7000a8e648` | validates handle with `f_7000aac4c4` then calls `f_700089d4e0` | I |
| `0x7000a8e694` | locates a text input widget then sets its text | I |
| `0x7000a8e7a0` | clears the text input element: locates it through `f_7000a8e694` and logs failed to locate text inp... | C |
| `0x7000a8e804` | reads the text input element current string at `+0x30` and reports failed to locate text input when... | C |
| `0x7000a8e890` | resolves widget `0x19` then calls `f_7000a8e694` | I |
| `0x7000a8e8e0` | fills a progress bar string via `f_70008acc70` | I |
| `0x7000a8ec9c` | appends string fields at `+0x0` onto a basic_string | I |
| `0x7000a8ee70` | formats a number with sprintf then `f_7000a8ec9c` | I |
| `0x7000a8ef40` | formats time text with `f_70004bb1ec` `%d`%s | C |
| `0x7000a8f058` | loads byte flag at `+0xbe8`, tail `f_70004aafdc` | I |
| `0x7000a8f0e0` | forwards to `f_70004aafdc` with the id 1 and the caller object in `x2` (channel-1 trigger from the SC... | I |
| `0x7000a8f0ec` | the same forwarder with the id 5, called from the player_creation position path | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
