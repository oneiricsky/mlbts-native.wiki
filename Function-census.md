Every recompiled function belongs to exactly one 256 KB window of its module. The counts below add up to the whole binary, so a reader can see where the code is and how much of it carries evidence.

| Tag | Meaning |
|---|---|
| C | string, symbol, import |
| I | inferred via shape of code or call graph |
| H | inferred via neighbours |

## main
| Window | Functions | C | I | H | Read | Imports | Strings | Top strings |
|---|---|---|---|---|---|---|---|---|
| `0x7000000000` | 676 | 229 | 447 | 0 | 676 | 0 | 116 | assert_invariant; this->constructed() |
| `0x7000040000` | 292 | 160 | 129 | 3 | 292 | 0 | 113 | handle_value; !keep_stack.empty() |
| `0x7000080000` | 1167 | 58 | 1109 | 0 | 1167 | 0 | 39 | thread constructor failed; MSDF took %.4fms for %ux%u (not including SDF) |
| `0x70000c0000` | 675 | 123 | 546 | 6 | 675 | 0 | 44 | plate_appearance_id; `VIRTUAL` `ASSERT`: Minor problem with pitcher logic.  Let bma know. |
| `0x7000100000` | 465 | 93 | 367 | 5 | 465 | 0 | 25 | Working ring; turn-to-catch end trans |
| `0x7000140000` | 366 | 16 | 338 | 12 | 366 | 0 | 9 | canceled catch ring; Avoid OF collision |
| `0x7000180000` | 482 | 54 | 387 | 41 | 482 | 0 | 28 | working throw ring; Working Ring |
| `0x70001c0000` | 343 | 35 | 308 | 0 | 343 | 0 | 26 | play candidate tag ring; Unresolved contact..what gives? We'll assume it's foul |
| `0x7000200000` | 801 | 60 | 740 | 1 | 801 | 0 | 13 | `FRONTEND`\tutorial\`InGame`\`OnRamp`.xml; $(`PLATFORM`)/`PRESENTATION`/`EmoSitchTree`.sit |
| `0x7000240000` | 445 | 75 | 370 | 0 | 445 | 0 | 55 | `STANDING` IDLE; `TURN_TO_FACE` |
| `0x7000280000` | 490 | 70 | 420 | 0 | 490 | 0 | 48 | Hit reaction; Working ring |
| `0x70002c0000` | 413 | 102 | 311 | 0 | 413 | 0 | 83 | Working ring; Working Ring |
| `0x7000300000` | 771 | 162 | 609 | 0 | 771 | 0 | 45 | Working ring; Working Ring |
| `0x7000340000` | 411 | 74 | 337 | 0 | 411 | 0 | 38 | OFF IDFF RATE %f; Broken Bat Chance: %.3f, Speed %.2f, Location %.2f, Timing %.2f |
| `0x7000380000` | 508 | 60 | 447 | 1 | 508 | 0 | 26 | Working catch ring; predictive idle |
| `0x70003c0000` | 1019 | 208 | 807 | 4 | 1019 | 0 | 95 | `SL_EXIT_STOP_ALL`; Audio\`%s`.bnk |
| `0x7000400000` | 582 | 62 | 520 | 0 | 582 | 0 | 31 | calendar_date; evaluation_duration |
| `0x7000440000` | 968 | 203 | 765 | 0 | 968 | 0 | 135 | `D_PITCHER_STATS`; calendar_date |
| `0x7000480000` | 619 | 258 | 359 | 2 | 619 | 0 | 158 | `HOME_RUNS`; `RUNS_BATTED_IN` |
| `0x70004c0000` | 973 | 280 | 693 | 0 | 973 | 0 | 167 | Leave_Tutorial; PlayerCard_Old |
| `0x7000500000` | 559 | 197 | 359 | 3 | 559 | 0 | 191 | (size_t)(fmt_end - fmt_in + 1) < fmt_out_size; pop_back |
| `0x7000540000` | 856 | 134 | 714 | 8 | 856 | 0 | 79 | regex_error was thrown in -fno-exceptions mode; Attempting to Free memory from a read-only `DataAl`... |
| `0x7000580000` | 639 | 182 | 445 | 12 | 639 | 0 | 81 | hang in kick `%u`; .$(`EXT_TEX`) |
| `0x70005c0000` | 717 | 177 | 539 | 1 | 717 | 0 | 88 | Method_Broadcaster; Method_RecurseGroup |
| `0x7000600000` | 780 | 341 | 433 | 6 | 780 | 0 | 207 | no `FluxAttributeConversion` for type `%s`; function or expression needs too many registers |
| `0x7000640000` | 700 | 214 | 484 | 2 | 700 | 0 | 146 | attempt to use a closed file; calendar_date |
| `0x7000680000` | 617 | 40 | 568 | 9 | 617 | 0 | 15 | `ERROR`! Invalid position for player in `GeneratePlayer`!; `FRONTEND`\`CreatePlayer`\`CreatePlayerAnimDefn`... |
| `0x70006c0000` | 1070 | 103 | 967 | 0 | 1070 | 0 | 67 | who is a picher. Resetting all matchups to 0's; $(`PLATFORM`)/`PRESENTATION`/PresAudio_RF.paf |
| `0x7000700000` | 465 | 45 | 420 | 0 | 465 | 0 | 22 | Notification System; Error: Unable to remove player when trying to promote him to CP. |
| `0x7000740000` | 746 | 54 | 687 | 5 | 746 | 0 | 11 | Looping over all teams to find a player; `FEMALE_ROSTERS` game option is enabled |
| `0x7000780000` | 642 | 60 | 534 | 48 | 642 | 0 | 31 | `ERROR`: Unable to place player on waivers! team=`%s` player=`%s` `%s`; Trying to set uniform color on a... |
| `0x70007c0000` | 1012 | 106 | 906 | 0 | 1012 | 0 | 33 | `CURRENT_ROW_TEMPLATE_INSTANCE_NZ`; `UpdateContracts` looping over `%d` players |
| `0x7000800000` | 432 | 37 | 395 | 0 | 432 | 0 | 17 | `CURRENT_INDEX_NZ`; `CURRENT_INDEX` |
| `0x7000840000` | 548 | 35 | 513 | 0 | 548 | 0 | 14 | basic_string; `CURRENT_ROW` |
| `0x7000880000` | 1075 | 194 | 869 | 12 | 1075 | 0 | 88 | option index out of range; .$(`EXT_TEX`) |
| `0x70008c0000` | 806 | 236 | 570 | 0 | 806 | 0 | 176 | arena_player; roster_player_id |
| `0x7000900000` | 1158 | 404 | 752 | 2 | 1158 | 0 | 265 | mini_season; league_id |
| `0x7000940000` | 603 | 204 | 398 | 1 | 603 | 0 | 150 | CRosterCache: data transform failed for `%d`; CRosterCache: Received roster player id `%d` |
| `0x7000980000` | 1246 | 176 | 1070 | 0 | 1246 | 0 | 135 | [CNetSessionManager] : Invalid COnline pointer encountered!; unhandled state |
| `0x70009c0000` | 817 | 285 | 532 | 0 | 817 | 0 | 205 | unhandled state; [CPluginChallenge] State changed to `%s` |
| `0x7000a00000` | 513 | 129 | 374 | 10 | 513 | 0 | 104 | store_session_id; universal_profile |
| `0x7000a40000` | 567 | 187 | 380 | 0 | 567 | 0 | 93 | arena_submode; rarity_id |
| `0x7000a80000` | 1360 | 438 | 920 | 2 | 1360 | 0 | 257 | Focus `FAILED` to Change to '`%s`'; `UNIVERSAL_PROFILE` |
| `0x7000ac0000` | 1540 | 440 | 1092 | 8 | 1540 | 0 | 286 | league_id; `CURRENT_PLAYER` |
| `0x7000b00000` | 1371 | 574 | 795 | 2 | 1371 | 0 | 354 | squad_type; `DD_LINEUP_DATA` |
| `0x7000b40000` | 1478 | 520 | 946 | 12 | 1478 | 0 | 333 | `DATA_CC_CURRENT`; collection_id |
| `0x7000b80000` | 1103 | 415 | 686 | 2 | 1103 | 0 | 259 | `CV_PLATFORM_DATA`; `VAULT_SEARCH_OPTIONS` |
| `0x7000bc0000` | 1077 | 314 | 761 | 2 | 1077 | 0 | 135 | calendar_date; `INV_DATA` |
| `0x7000c00000` | 1377 | 569 | 808 | 0 | 1377 | 0 | 337 | league_id; mlb_team_id |
| `0x7000c40000` | 1163 | 418 | 745 | 0 | 1163 | 0 | 252 | Challenge_Failed; `CURRENT_GAME_DATA` |
| `0x7000c80000` | 1378 | 410 | 966 | 2 | 1378 | 0 | 262 | storyline_id; Games_List |
| `0x7000cc0000` | 888 | 291 | 597 | 0 | 888 | 0 | 175 | No players; `NUM_PLAYERS` |
| `0x7000d00000` | 867 | 204 | 662 | 1 | 867 | 0 | 96 | texture_name; `StandardMale`/BodyMeta_StandardMale_LowLod |
| `0x7000d40000` | 1157 | 119 | 1038 | 0 | 1157 | 0 | 50 | `CRAS_TEMP`.BIN; editor_snapshot |
| `0x7000d80000` | 914 | 247 | 663 | 4 | 914 | 0 | 140 | `ACT_EXIT`; `ACT_FLASH_RESET` |
| `0x7000dc0000` | 1081 | 179 | 888 | 14 | 1081 | 0 | 103 | Options_Table; `NULL_UUID` |
| `0x7000e00000` | 265 | 65 | 200 | 0 | 265 | 0 | 63 | [Cleared Conversation Follow Ups]; plate_appearance_id |
| `0x7000e40000` | 506 | 82 | 424 | 0 | 506 | 0 | 51 | #`%d` MLB Prospect, #`%d` `%s`, #`%d` `%s`; #`%d` MLB Prospect, #`%d` `%s` |
| `0x7000e80000` | 463 | 168 | 293 | 2 | 463 | 0 | 93 | `TURN_OFF`; `TEXT_OFF` |
| `0x7000ec0000` | 556 | 138 | 418 | 0 | 556 | 0 | 72 | `AB_OFFSET`; Do you still want to bring `%s` `%s` into the game? |
| `0x7000f00000` | 891 | 243 | 640 | 8 | 891 | 0 | 159 | `ACT_DEF_POS_EXIT_MENU`; `ACT_SET_PITCH_TYPES_BP` |
| `0x7000f40000` | 516 | 164 | 349 | 3 | 516 | 0 | 112 | LineUp_Table; `ACT_PITCHER_BAR_OUT` |
| `0x7000f80000` | 556 | 29 | 527 | 0 | 556 | 0 | 22 | `PXP_RF_SAVE`.BIN; [Pitcher Intro: Cleared Event Buffer] |
| `0x7000fc0000` | 567 | 29 | 532 | 6 | 567 | 0 | 25 | `PXP_MILB_SAVE`.BIN; `PXP_MILB` |
| `0x7001000000` | 375 | 28 | 347 | 0 | 375 | 0 | 23 | `PXP_SAVE`.BIN; [Pitcher Intro: Cleared Event Buffer] |
| `0x7001040000` | 779 | 142 | 637 | 0 | 779 | 0 | 107 | `GAME_STATE_PRE_PLAY`: state = `%s`; [HALF `INNING`] |
| `0x7001080000` | 923 | 172 | 751 | 0 | 802 | 0 | 111 | `GAME_STATE_GAME_OVER`: state = `NONE`; `GAME_STATE_GAME_OVER`: state = `POST_GAME_MENU` |
| `0x70010c0000` | 1248 | 104 | 1138 | 6 | 956 | 0 | 81 | Runs/Game; `ACT_UPDATE_PERCENTILE_BARS` |
| `0x7001100000` | 1543 | 22 | 1521 | 0 | 1370 | 0 | 3 | Perfect Grounder; Perfect Flyball |
| `0x7001140000` | 403 | 135 | 256 | 12 | 196 | 0 | 132 | .\`src/utils/bit_reader_inl_utils.h`; total_size <= (size_t)`0x7fffffff` |
| `0x7001180000` | 523 | 148 | 367 | 8 | 305 | 0 | 112 | `DEFINE_CLASSLABEL`(`YourClassName`);; Method_Broadcaster |
| `0x70011c0000` | 736 | 209 | 527 | 0 | 378 | 0 | 150 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x7001200000` | 1007 | 258 | 748 | 1 | 440 | 0 | 182 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x7001240000` | 751 | 139 | 609 | 3 | 383 | 0 | 113 | rebuilding bottom-level and top-level BVHs ..; flux handle for prop (`%s` 0x%p) is invalid! 0x%08x%08x |
| `0x7001280000` | 790 | 254 | 529 | 7 | 404 | 0 | 166 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x70012c0000` | 439 | 111 | 328 | 0 | 254 | 0 | 95 | Method_Broadcaster; Exceeded 65535 dispatch in dimension! |
| `0x7001300000` | 1055 | 164 | 891 | 0 | 417 | 0 | 123 | Method_Broadcaster; `HRDERBY_STATE_IN_PLAY`: state = `PLAY_OVER` |
| `0x7001340000` | 1106 | 53 | 1053 | 0 | 715 | 0 | 20 | `TOUCH`: [`%d`] current=%.2f,%.2f start=%.2f,%.2f CURR=`%d` PREV=`%d`; NS60WXIGQ0ON179Z9X0YPOU29RHZTNHJHM... |
| `0x7001380000` | 730 | 53 | 676 | 1 | 524 | 0 | 25 | PS4/Animation/MlbPitchingCore_PATCH.xbn; PS4/Animation/MlbBattingCore_PATCH.xbn |
| `0x70013c0000` | 485 | 45 | 440 | 0 | 434 | 0 | 13 | Bad custom value '`%s`' in parent <`%s`>!; Unable to allocate memory for attribute '`%s`' in element `%s`! |
| `0x7001400000` | 520 | 50 | 467 | 3 | 381 | 0 | 33 | `LocoManager` end trans; `LocoManager` start trans |
| `0x7001440000` | 1045 | 115 | 929 | 1 | 800 | 0 | 66 | Working ring; Stream.`IsWrite`() |
| `0x7001480000` | 787 | 114 | 672 | 1 | 425 | 0 | 66 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x70014c0000` | 1542 | 17 | 1525 | 0 | 501 | 0 | 11 | New Message |
| `0x7001500000` | 1599 | 175 | 1423 | 1 | 673 | 0 | 97 | [olPlatform] Error: The network is not available.; HIGH:TLSv1.3:TLSv1.2:!aNULL:@`STRENGTH` |
| `0x7001540000` | 972 | 334 | 638 | 0 | 336 | 0 | 327 | [RDP] Failed to set socket receive buffer size to `%d`; [RDP] Failed to set socket send buffer size... |
| `0x7001580000` | 1002 | 244 | 754 | 4 | 554 | 0 | 236 | assertion failed: ctx->digest->md_size <= `EVP_MAX_MD_SIZE`; assertion failed: b <= sizeof(ctx->final) |
| `0x70015c0000` | 802 | 301 | 499 | 2 | 328 | 0 | 265 | `OpenSSL` NIST SP 800-90A DRBG; Enter PEM pass phrase: |
| `0x7001600000` | 847 | 509 | 338 | 0 | 231 | 0 | 403 | No ciphers enabled for max supported SSL/TLS version; SSL alert number |
| `0x7001640000` | 561 | 169 | 390 | 2 | 371 | 0 | 106 | NO `CONTACT`; Passwords do not match. |
| `0x7001680000` | 456 | 113 | 343 | 0 | 337 | 0 | 57 | $(`PLATFORM`)/`CreatePlayer`; `CROSS`/`CreatePlayer` |
| `0x70016c0000` | 507 | 132 | 375 | 0 | 283 | 0 | 105 | $(`PLATFORM`)/Characters/`MasterFiles`/Cloth/; .$(`EXT_TEX`) |
| `0x7001700000` | 521 | 150 | 368 | 3 | 266 | 0 | 114 | future `%s`: `%d` mlb `%d`; $(`PLATFORM`)/Characters/`MasterFiles`/ |
| `0x7001740000` | 679 | 158 | 519 | 2 | 377 | 0 | 100 | $(`PLATFORM`)/Characters/Heads; Arm_D0-color |
| `0x7001780000` | 901 | 93 | 808 | 0 | 480 | 0 | 57 | first base; `ERROR`: Why are there no pres. items in |
| `0x70017c0000` | 4710 | 127 | 4583 | 0 | 1003 | 0 | 117 | `PINSTRIPES_STYLE`; `D_PLR_PROFILE` |
| `0x7001800000` | 3200 | 200 | 3000 | 0 | 940 | 0 | 117 | `D_AWARD_STRUCT`; `D_PLR_PROFILE` |
| `0x7001840000` | 2207 | 138 | 2067 | 2 | 812 | 0 | 98 | `VIRTUAL` `ASSERT`: The same inning was ended twice.; `PACKED_DATA` |
| `0x7001880000` | 1306 | 170 | 1135 | 1 | 479 | 0 | 145 | ..\`Utility/Halyard/HalyardClientImpl.h`; Method_Broadcaster |
| `0x70018c0000` | 532 | 53 | 477 | 2 | 416 | 0 | 25 | attempted to make duplicate UDP connection:; -*-*-*-Sitch Tree Param values-*-*-*- |
| `0x7001900000` | 314 | 76 | 238 | 0 | 230 | 0 | 54 | assert_invariant; Item_Highlight_Off |
| `0x7001940000` | 347 | 94 | 253 | 0 | 224 | 0 | 83 | $(`PLATFORM`)/Stadiums; Found curve with `%d` knots |
| `0x7001980000` | 524 | 77 | 445 | 2 | 335 | 0 | 68 | $(`PLATFORM`)/stadiums/common/Grass/; `ViewerData`/grass/hex_sampling_bridson_%`u_snorm16x2.bin` |
| `0x70019c0000` | 596 | 156 | 439 | 1 | 344 | 0 | 103 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x7001a00000` | 688 | 178 | 509 | 1 | 328 | 0 | 145 | Method_Broadcaster; `DEFINE_CLASSLABEL`(`YourClassName`); |
| `0x7001a40000` | 695 | 245 | 450 | 0 | 397 | 0 | 147 | Method_Broadcaster; 1.3.1.f-`NINTENDO`-SDK-v1 |
| `0x7001a80000` | 829 | 302 | 526 | 1 | 401 | 0 | 251 | `AUDIO` (Scream): `%s`(`%d`) `%s`: Invalid parameter.; (`%d`) (`"%s"`) Handle 0x%x, Grain `%i`: `%s` |
| `0x7001ac0000` | 540 | 308 | 230 | 2 | 118 | 0 | 280 | Assertion failed: `%s`; `AUDIO` (Scream): `%s`(`%d`) `%s`: Invalid parameter. |
| `0x7001b00000` | 398 | 191 | 207 | 0 | 106 | 0 | 167 | Assertion failed: `%s`; `ERROR`: sndi_MySynthUnlock: Attempt to unlock when not locked! |
| `0x7001b40000` | 738 | 81 | 655 | 2 | 431 | 0 | 50 | kParam_Gain; kConstructorParam_DelayModXFadeThreshold |
| `0x7001b80000` | 330 | 169 | 161 | 0 | 74 | 0 | 158 | Assertion failed: `%s`; hostBussIndex < static_cast<`int32_t`>(numBussFrames) |
| `0x7001bc0000` | 359 | 163 | 196 | 0 | 146 | 0 | 144 | Assertion failed: `%s`; index < numInputs |
| `0x7001c00000` | 936 | 756 | 180 | 0 | 141 | 724 | 4 | Out of range thread number.; Thread number not started. |
| **Total** | 94991 |  |  |  |  |  |  |  |

## sdk
| Window | Functions | C | I | H | Read | Imports | Strings | Top strings |
|---|---|---|---|---|---|---|---|---|
| `0x7004c00000` | 719 | 355 | 364 | 0 | 719 | 0 | 2 | Wrong JPEG library version: library is `%d`, caller expects `%d`; basic_string |
| `0x7004c40000` | 706 | 585 | 121 | 0 | 706 | 0 | 202 | out of place; invalid after png_start_read_image or png_read_update_info |
| `0x7004c80000` | 1486 | 1016 | 470 | 0 | 1486 | 0 | 141 | 1.3.1.f-`NINTENDO`-SDK-v1; , offset: `%ld`, size: %zu, read_size: %zu |
| `0x7004cc0000` | 1361 | 718 | 643 | 0 | 1361 | 0 | 381 | , savedataspaceid: `%s`, savedataid: 0x%lX; , savedataid: 0x%lX |
| `0x7004d00000` | 1294 | 888 | 406 | 0 | 1294 | 0 | 109 | EESP_E6ObjectE; lterTagEEEvEESP_E6ObjectE |
| `0x7004d40000` | 1978 | 1084 | 894 | 0 | 1978 | 0 | 81 | TagEEEvEESM_E6ObjectE; Error string is not available |
| `0x7004d80000` | 2200 | 1182 | 934 | 84 | 2000 | 0 | 74 | unnamed-`%lld`-`%d`; (size >= (`SIZE_MAX` - sizeof(`SharedBuffer`))) |
| `0x7004dc0000` | 1958 | 683 | 904 | 371 | 456 | 0 | 72 | 19ProcessModifierImplINS2_21DefaultProxyFilterTagEEEvEE; , entry_count: `%d` |
| `0x7004e00000` | 1609 | 1092 | 325 | 192 | 0 | 0 | 58 | Not Requested; Numerator: %.2f %.2f %.2f Denominator: %.2f %.2f |
| `0x7004e40000` | 570 | 375 | 123 | 72 | 0 | 0 | 33 | , class_name: `DeliveryCacheDirectory`; , offset: `%ld`, size: %zu, class_name: `DeliveryCacheFile` |
| `0x7004e80000` | 469 | 325 | 91 | 53 | 0 | 0 | 2 | AAC Decoder Lib |
| `0x7004ec0000` | 424 | 330 | 81 | 13 | 0 | 0 | 6 | PCM Downmix Lib; AAC Encoder |
| `0x7004f00000` | 254 | 203 | 22 | 29 | 0 | 0 | 4 | MPEG Transport; SBR Decoder |
| `0x7004f40000` | 1083 | 747 | 211 | 125 | 0 | 0 | 63 | dst_app_id; one_time_purchase |
| `0x7004f80000` | 946 | 483 | 261 | 202 | 0 | 0 | 81 | NS3_19ProcessModifierImplINS2_21DefaultProxyFilterTagEEEvEE; , save_data_size_max: `%ld`, save_data... |
| `0x7004fc0000` | 2361 | 1384 | 716 | 261 | 0 | 0 | 33 | rocessModifierImplINS4_21DefaultProxyFilterTagEEEvEESL_E6ObjectE; , name_space: nfp |
| `0x7005000000` | 2440 | 1415 | 764 | 261 | 0 | 0 | 35 | rocessModifierImplINS4_21DefaultProxyFilterTagEEEvEESL_E6ObjectE |
| `0x7005040000` | 1052 | 689 | 144 | 219 | 0 | 0 | 129 | `NN_ABORT`; persist.tegra.gpu_mapping_cache |
| `0x7005080000` | 2407 | 426 | 1382 | 599 | 0 | 0 | 165 | NVRM_GPU_; `NvOsMutexUnlockEx`() failed |
| `0x70050c0000` | 993 | 294 | 367 | 332 | 0 | 0 | 14 | exceeded a pre-set level.; ression exceeded a pre-set level. |
| `0x7005100000` | 1917 | 1040 | 724 | 153 | 0 | 0 | 53 | <Function Unknown> |
| `0x7005140000` | 1076 | 689 | 223 | 164 | 0 | 0 | 50 | : option requires an argument:; No error information |
| `0x7005180000` | 903 | 656 | 123 | 124 | 0 | 0 | 52 | mutex lock failed; basic_string |
| `0x70051c0000` | 1047 | 742 | 146 | 159 | 0 | 0 | 59 | : out of range; : no conversion |
| `0x7005200000` | 5197 | 4704 | 256 | 237 | 0 | 4342 | 116 | time_get_byname failed to construct for; time_put_byname failed to construct for |
| `0x7005240000` | 3619 | 3619 | 0 | 0 | 0 | 3619 | 0 |  |
| **Total** | 40069 |  |  |  |  |  |  |  |

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
