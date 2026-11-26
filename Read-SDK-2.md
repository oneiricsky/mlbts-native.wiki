`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

`_Tags`: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region SDK, part 2 of 2: 3,500 functions read from their own code (2,226 confirmed by a string or a named callee, 1,274 inferred from the operations, 0 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7004cc0000</code> – <code>0x7004cfffff</code> · 572 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004cd5d00` | condition-variable wait loop on the mutex at `x0`+8, polling the word at `x20`+0xc | C |
| `0x7004cd5e0c` | locks the mutex, stores the object at +`0xf30`+`0x10` into `x20` and cancels the request via `f_7004cd5f`... | I |
| `0x7004cd5e60` | condition wait under the mutex at `x0`+`0x18` that returns while the word at `x20`+`0x20` is non-zero | C |
| `0x7004cd5ed8` | unlinks the current thread from the wait list at `x20`+`0x20`/+`0x28` under the mutex at `x0`+`0x18`, then... | I |
| `0x7004cd5f50` | times the fs request out on the word at +`0x3c`, waits on the condition variable at +`0x18` and finis... | I |
| `0x7004cd6060` | under the mutex at `x0`+`0x18` drains the reply through `nn::sf::hipc` and stores the result word into... | C |
| `0x7004cd6148` | tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd6150` | `nn::sf::impl` service check plus `f_7004cc4130` on `x19`+0x8 with the +`0x510` adjustment | C |
| `0x7004cd61c4` | reserves an out slot at `x29`+`0x18`, calls the `0x160a` request `f_7004cd62b8` and releases the slot whe... | I |
| `0x7004cd61cc` | 57-line adapter: clears the out slot at `x29`+`0x18` and forwards `x4` to the `0x160a` IPC wrapper f_7004... | I |
| `0x7004cd6290` | thunk: passes `x3` = 1 to `f_7004cd4434` on the object at `x0`+0x8 | I |
| `0x7004cd629c` | thunk: passes `x2` = 2 to `f_7004cc4c68` on the object at `x0`+0x8 | I |
| `0x7004cd62a8` | 8-byte adjustor: `x0 + 0x8`, no call | I |
| `0x7004cd62b0` | 8-byte adjustor: `x0 - 0x18`, no call | I |
| `0x7004cd62b8` | largest body in the batch (177 lines, 648 B, 6 indirect calls), quoting the `std::__1` type-name "e... | C |
| `0x7004cd6540` | tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x28` | C |
| `0x7004cd6548` | `nn::sf::impl` service check, then `f_7004cc4130` on `x19`+0x8 and the +`0x510` adjustment | C |
| `0x7004cd65bc` | 8-byte adjustor: `x0 + 0x20`, no call | I |
| `0x7004cd65c4` | loads the 2-word structs at `x4` and `x6`, zeroes a stack slot and calls `f_7004cd6630` with the byte i... | I |
| `0x7004cd6608` | thunk: passes `x2` = 1 to `f_7004cc64a8` on the object at `x0`+0x8 | I |
| `0x7004cd6614` | thunk: passes `x2` = 2 to `f_7004cc4c68` on the object at `x0`+0x8 | I |
| `0x7004cd6620` | 8-byte adjustor: `x0 + 0x8`, no call | I |
| `0x7004cd6628` | 8-byte adjustor: `x0 - 0x18`, no call | I |
| `0x7004cd6630` | 141-line IPC wrapper that parks `x3` and `x6` at `sp`+`0x10` and quotes the `std::__1` type-name "erTagEEEEE" | C |
| `0x7004cd6838` | initialises the fs request state at `x19`+`0x820`: handle from +`0x490`, word at +`0x18` zeroed, condvar... | I |
| `0x7004cd6960` | locks the mutex and re-sends the fs request with `x1` = 0 through `f_7004cd5b50` after pointing `x20` a... | I |
| `0x7004cd69a4` | thunk: tails into the condvar wait `f_7004cd5d00` with the mutex at `x0`+`0x10` | I |
| `0x7004cd69ac` | thunk: tails into the wait-list insert `f_7004cd5a78` with the mutex at `x0`+`0x10` and `x1` truncated to... | I |
| `0x7004cd69c0` | vtable slot 5 method: shifts `x1` by +`0x3b8` and `x2` by +`0x2b8`, then tail-calls `f_7004c005c0` | I |
| `0x7004cd69dc` | `nn::fs::detail` thunk: stores the type-info at +`0xf38`+`0x10` in `x0`, then dispatches the object from... | C |
| `0x7004cd6a0c` | `nn::fs::detail` thunk: stores the +`0xf38` type-info pair and dispatches the object at `x0`+0x8 throug... | C |
| `0x7004cd6a34` | `nn::fs::detail` helper: calls `f_7005234290`, then tails into `f_70052331f0` with the size `0x10` | C |
| `0x7004cd6a5c` | virtual-call thunk: reads the 32-bit flag at *`x5` and dispatches vtable slot +`0x20` of the object a... | I |
| `0x7004cd6ac0` | reads the flag at *`x4`, puts `x2` on the stack and calls vtable slot +`0x28` of the object at `x0`+0x8 | I |
| `0x7004cd6af4` | forwards to vtable slot +`0x30` of the object at `x0`+0x8 | I |
| `0x7004cd6b04` | forwards to vtable slot +`0x38` of the object at `x0`+0x8, passing `x2` | I |
| `0x7004cd6b14` | forwards to vtable slot +`0x40` of the object at `x0`+0x8, passing `x2` | I |
| `0x7004cd6b24` | maps `x3` (2 or 3), `x1` and `x2` == `0x40` to the packed 32-bit status `0x2f5c02`, setting `0x200` on one path | I |
| `0x7004cd6bf4` | `nn::fs::detail` thunk on the +`0xf40` object: stores its type-info at `x0` and dispatches the object f... | C |
| `0x7004cd6c24` | `nn::fs::detail` thunk: +`0xf40` type-info pair plus vtable slot 1 of the object at `x0`+0x8 | C |
| `0x7004cd6c4c` | `nn::fs::detail` helper calling `f_70052342a0`, then `f_70052331f0` with size `0x10` | C |
| `0x7004cd6c74` | indexes an array of `0x310`-byte elements by `x3`, then dispatches vtable slot +`0x20` of the object at... | I |
| `0x7004cd6cac` | forwards `x2` to vtable slot +`0x28` of the object at `x0`+0x8 | I |
| `0x7004cd6cbc` | stores the (+`0xf48`+`0x10`, +`0xf48`+`0xd8`) pointer pair at `x0`, then forwards the object at `x1` to vtabl... | I |
| `0x7004cd6cf0` | same +`0xf48` pointer pair, but dispatches the object at `x0`+`0x10` through vtable slot 1 | I |
| `0x7004cd6d1c` | `nn::fs::detail` helper calling `f_70052342b0`, then `f_70052331f0` with size `0x18` | C |
| `0x7004cd6d50` | zeroes a `0x301`-byte path buffer and calls the `nn::fs::Path` helper `f_7005233700` on `x3` | C |
| `0x7004cd6e70` | path builder: memsets `0x301` bytes, builds an `nn::fs::Path`, then loops from L_7004cd6eb0 (40 ops e... | C |
| `0x7004cd6f70` | same `0x301`-byte memset and `nn::fs::Path` setup, with the loop from L_7004cd6fb0 | C |
| `0x7004cd7070` | another copy of the `0x301`-byte path builder, loop entered at L_7004cd70b0 | C |
| `0x7004cd7170` | another copy of the `0x301`-byte path builder, loop entered at L_7004cd71b0 | C |
| `0x7004cd7270` | last of the five 76-line copies: `0x301`-byte memset, `nn::fs::Path`, loop at L_7004cd72b0 | C |
| `0x7004cd7370` | path builder (121 lines) that memsets `0x301` bytes twice before the `nn::fs::Path` setup; 74 ops elided | C |
| `0x7004cd7510` | second copy of the 121-line double-memset path builder, 416 bytes and one trap site | C |
| `0x7004cd76b0` | memsets `0x301` bytes, calls `nn::fs::Path`, then 43 ops with three trap sites | C |
| `0x7004cd77c0` | same `0x301`-byte memset plus `nn::fs::Path` body as its neighbour, entered at `0x7004cd77f8` | C |
| `0x7004cd78d0` | third copy of the 80-line memset + `nn::fs::Path` builder, 3 trap sites | C |
| `0x7004cd79e0` | path helper (114 lines) that builds the packed result `0x1ab802` and calls `nn::fs::detail` at f_7005... | C |
| `0x7004cd7b60` | near-copy of `0x7004cd79e0` with `f_70052342c0` in place of `f_7005234070` and the same `0x1ab802` result | C |
| `0x7004cd7cdc` | forwards to vtable slot +`0x78` of the object at `x0`+`0x10` | I |
| `0x7004cd7cf0` | memsets `0x301` bytes, calls `nn::fs::Path`, then 43 ops with a single indirect call | C |
| `0x7004cd7df4` | forwards to vtable slot +`0xa8` of the object at `x0`+`0x10`, passing `x2` | I |
| `0x7004cd7e10` | memsets `0x301` bytes, builds an `nn::fs::Path`, then 48 ops with the out-pointer in `x5` | C |
| `0x7004cd7f38` | thunk: stores the object at `x0`+`0x10` into *`x8`, then dispatches its vtable slot 0 | I |
| `0x7004cd7f54` | thunk: same store-and-dispatch shape but on the object at `x0`+0x8 | I |
| `0x7004cd7f70` | `nn::fs::GetFsStackUsage:` opens the fs client, reads the 64-bit out slot at `x29`+`0x18` and reports f... | C |
| `0x7004cd7ff0` | `nn::fs::GetGameCardHandle:` talks to the fs client with the out slot at `x29`-0x8 and returns the ha... | C |
| `0x7004cd8110` | `nn::fs::MountGameCardPartition:` keeps `x1`/`x2`, calls the fs client plus the `nn::fs::fsa` helper f_70... | C |
| `0x7004cd82b0` | `nn::fs::OpenGameCardDetectionEventNotifier:` queries the fs client and builds the notifier through... | C |
| `0x7004cd83e0` | `nn::fs::IsGameCardInserted:` writes the out byte at `x29`-0xc, queries the fs client, then tails int... | C |
| `0x7004cd84d0` | `nn::fs::OpenGameCardAwakenReadyEventNotifier:` builds the notifier via `nn::fs::detail` and tails in... | C |
| `0x7004cd8600` | `nn::fs::OpenGameCardPartition:` keeps the partition id `x2` in `x19`, passes the out slot at `x29`+`0x18`,... | C |
| `0x7004cd8760` | `nn::fs::EraseGameCard:` queries the fs client with the out slot at `x29`-0x8 and tails into GetGameC... | C |
| `0x7004cd8880` | `nn::fs::GetGameCardUpdatePartitionInfo:` memsets the out block for `x2`, then 94 ops; 3 trap sites | C |
| `0x7004cd8a60` | `nn::fs::FinalizeGameCardDriver:` opens the fs client, uses a stack out slot and reports through nn... | C |
| `0x7004cd8b40` | `nn::fs::GetGameCardAttribute:` keeps the out pointer `x1` in `x21` and issues the attribute query; 53... | C |
| `0x7004cd8c60` | `nn::fs::GetGameCardAttribute2:` memsets the query structure with the out slot at `x29`+`0x18` | C |
| `0x7004cd8dc0` | `nn::fs::GetGameCardCompatibilityType:` keeps the out pointer `x1` in `x21`, 53 ops elided, one trap site | C |
| `0x7004cd8ee0` | `nn::fs::GetGameCardPackageId:` rejects the buffer length `x1` below 7 before issuing the query and m... | C |
| `0x7004cd9080` | `nn::fs::GetGameCardDeviceCertificate:` out pointer `x2` kept in `x20`, out slot at `x29`+`0x18`, 50 ops el... | C |
| `0x7004cd91b0` | second `nn::fs::GetGameCardDeviceCertificate` overload: takes `x3` as the certificate buffer and the... | C |
| `0x7004cd92f0` | `nn::fs::ChallengeCardExistence:` six arguments (the last in `x6`), then tails into GetGameCardAsicInfo | C |
| `0x7004cd9450` | `nn::fs::GetGameCardAsicInfo:` memsets and then memcpys the Asic info block out, 59 ops elided | C |
| `0x7004cd95b0` | `nn::fs::GetGameCardAsicCertificate:` memsets `0x513` bytes and memcpys the `0x513`-byte certificate | C |
| `0x7004cd96f0` | `nn::fs::GetGameCardIdSet:` two stack out slots (`x29`+`0x18` and `x29`-0x8) for the id set | C |
| `0x7004cd9820` | `nn::fs::GetGameCardCid:` rejects a length `x1` below 0xb, then tails into GetGameCardApplicationIdList | C |
| `0x7004cd99a0` | `nn::fs::GetGameCardApplicationIdList:` rejects the buffer length `x2` below `0x5ff`, out pointer `x3` ke... | C |
| `0x7004cd9b10` | `nn::fs::GetGameCardCardHeaderSet:` memsets `0x600` bytes, checks `x20` against `0x600` and memcpys the h... | C |
| `0x7004cd9ca0` | `nn::fs::WriteToGameCard:` writes to the card with the out slot at `x29`+`0x18`, 55 ops elided | C |
| `0x7004cd9de0` | `nn::fs::SetVerifyWriteEnableFlag:` takes the enable flag in `x0` (kept in `x20`) and sends the verify-... | C |
| `0x7004cd9f00` | `nn::fs::GetGameCardImageHash:` out pointer `x2` kept in `x19`, out slot at `x29`+`0x18`, 57 ops elided | C |
| `0x7004cda040` | `nn::fs::GetGameCardDeviceIdForProdCard:` two stack slots and a tail call into EraseAndWriteParamDi... | C |
| `0x7004cda180` | `nn::fs::EraseAndWriteParamDirectly:` erases and rewrites the card parameter, reading the out slot... | C |
| `0x7004cda2b0` | `nn::fs::ReadParamDirectly:` same 90-line shape as EraseAndWriteParamDirectly but for the read path | C |
| `0x7004cda3e0` | `nn::fs::ForceEraseGameCard:` forces the erase with a stack out slot, 49 ops elided, three trap sites | C |
| `0x7004cda4f0` | `nn::fs::GetGameCardErrorInfo:` fills a two-word error-info block at `sp`+`0x10` and the out slot at `x2`... | C |
| `0x7004cda610` | `nn::fs::GetGameCardErrorReportInfo:` zeroes five two-word stack slots for the report and queries t... | C |
| `0x7004cda750` | `nn::fs::CheckGameCardPartitionAvailability:` keeps `x0`/`x1` and returns the value it read from `x1` in `x0` | C |
| `0x7004cda820` | `nn::fs::GetGameCardDeviceId:` rejects a length `x1` below 7 and uses the +`0x870` detail table for the... | C |
| `0x7004cda9a0` | `nn::fs::SetGameCardSessionCreationDelay:` keeps the delay `x1` in `x19` and tails into SimulateGameCar... | C |
| `0x7004ce7f70` | `nn::fs::CreateSystemSaveData:` opens a detail transaction at mode 0x2, builds a SaveDataAttribute... | C |
| `0x7004ce8270` | `nn::fs::CreateSystemSaveData` overload that takes its flag byte from the caller's stack slot `x29`+0... | C |
| `0x7004ce8580` | `nn::fs::detail` helper: zeroes a local handle, calls `f_7005233b10` and dispatches through the vtabl... | C |
| `0x7004ce8600` | `nn::fs::ExtendSaveData:` gates on `f_7005234020`, renders the id with IdString::ToString and issues... | C |
| `0x7004ce8790` | `nn::fs::ExtendSaveData` alternate: keeps the attribute pointer in `x23` while the `f_7005234020` gate... | C |
| `0x7004ce8920` | `nn::fs::detail` helper: NULL-checks the handle, clears the out slot at `x29`+`0x18` and returns the ha... | C |
| `0x7004ce89d0` | `nn::fs::QuerySaveDataTotalSize:` asks `nn::fs::detail` for the data and journal sizes and logs both | C |
| `0x7004ce8b90` | `nn::fs::GetSaveDataOwnerId:` memsets the `0x200`-byte result struct and fills it from `nn::fs::detail` | C |
| `0x7004ce8d80` | `nn::fs::GetSaveDataOwnerId` form that also takes a namespace id string in `x1` and renders it with I... | C |
| `0x7004ce8fa0` | `nn::fs::GetSaveDataFlags:` clears the result with memset and reads the flags of one savedataid | C |
| `0x7004ce9190` | `nn::fs::GetSaveDataFlags` form taking the namespace id string in `x1` and formatting it before the q... | C |
| `0x7004ce93b0` | `nn::fs::GetSystemSaveDataFlags:` reads the attribute from `x3`, memsets `0x200` bytes and queries the... | C |
| `0x7004ce9670` | 9-line forwarder: moves `x1` to `x2` and tail-calls `nn::fs::SetSaveDataFlags` with the space id set to 0 | C |
| `0x7004ce9680` | `nn::fs::SetSaveDataFlags:` packs the attribute and flag word into stack arguments and writes them... | C |
| `0x7004ce97a0` | `nn::fs::SetSystemSaveDataFlags:` loads the attribute from `x2` and writes the flags through the deta... | C |
| `0x7004ce9a10` | `nn::fs::GetSaveDataTimeStamp:` memsets the `0x200`-byte record and reads the savedata timestamp into it | C |
| `0x7004ce9c00` | `nn::fs::GetSaveDataAcdIndex:` reads the ACD index for the namespace and id pair into the caller's... | C |
| `0x7004ce9e20` | `nn::fs::SetSaveDataTimeStamp:` copies the 64-bit timestamp from `x2` and calls the time-stamp setter... | C |
| `0x7004ce9fc0` | `nn::fs::GetSaveDataTimeStamp` form with the namespace id string in `x1` rendered by IdString::ToString | C |
| `0x7004cea1e0` | `nn::fs::detail` helper: NULL-checks `x0`, memsets `0x200` bytes and then fills the record from f_70052... | C |
| `0x7004cea290` | `nn::fs::detail` helper: keeps `x1` in `x21` while it memsets `0x200` bytes of the record, then calls f_7... | C |
| `0x7004cea350` | `nn::fs::GetSaveDataAvailableSize:` memsets the size record and queries the free size for one saved... | C |
| `0x7004cea540` | `nn::fs::GetSaveDataAvailableSize` form keyed by a namespace id string in `x1` | C |
| `0x7004cea760` | `nn::fs::detail` helper for the available-size query: zeroes a `0x200`-byte buffer behind a NULL guard | C |
| `0x7004cea810` | `nn::fs::detail` helper: keeps both `x1` and the `0x200` length in callee-saved registers before the me... | C |
| `0x7004cea8d0` | `nn::fs::GetSaveDataJournalSize:` reads the journal size for one savedataid into a memset-cleared r... | C |
| `0x7004ceaac0` | `nn::fs::GetSaveDataJournalSize` form keyed by the namespace id string in `x1` | C |
| `0x7004ceace0` | `nn::fs::GetSaveDataCommitId:` reads the commit id for the namespace/id pair and logs it | C |
| `0x7004ceaeb0` | `nn::fs::SetSaveDataCommitId:` takes the 64-bit commit id from `x2` and calls the detail setter | C |
| `0x7004ceb050` | `nn::fs::detail` helper: clears the out slot at `x29`+`0x18`, keeps `x1` in `x21` and returns the stored ha... | C |
| `0x7004ceb100` | `nn::fs::QuerySaveDataInternalStorageTotalSize:` reports the internal-storage total for a namespace... | C |
| `0x7004ceb2d0` | 13-line forwarder to `nn::fs::VerifySaveData` with the second argument forced to 0 | C |
| `0x7004ceb2f0` | `nn::fs::VerifySaveData:` clears the handle slot, calls `nn::fs::detail` and maps the result with f_7... | C |
| `0x7004ceb420` | `nn::fs::CorruptSaveDataForDebug:` dispatches virtual method +`0x2d0` on the fs client with a zero ar... | C |
| `0x7004ceb4c0` | `nn::fs::CorruptSaveDataForDebug` form that forwards `x0` as the corruption target to virtual method... | C |
| `0x7004ceb560` | `nn::fs::CorruptSaveDataForDebug` form using a stack handle slot at `x29`+`0x18` and keeping the target... | C |
| `0x7004ceb610` | `nn::fs::DisableAutoSaveDataCreation:` calls virtual slot +`0x368` on the fs client, then tail-calls... | C |
| `0x7004ceb690` | `nn::fs::DeleteCacheStorage:` passes the detail gate and deletes the cache storage at the given index | C |
| `0x7004ceb820` | `nn::fs::GetCacheStorageSize:` takes the client from `f_7005233b10` and writes both size outputs | C |
| `0x7004ceb9e0` | `nn::fs::OpenCacheStorageList:` prepares the list handle plus three stack pointers and calls f_7004... | C |
| `0x7004cebb40` | `nn::fs::ReadCacheStorageList:` reads the entries of an open cache-storage list into the caller's b... | C |
| `0x7004cebda0` | `nn::fs::CloseCacheStorageList:` frees the list bytes between +0x8 and +`0x18` and republishes the st... | C |
| `0x7004cebe40` | `nn::fs::UpdateSaveDataMacForDebug:` dispatches virtual method +`0x158` with the target pointer from `x0` | C |
| `0x7004cebee0` | `nn::fs::ListApplicationAccessibleSaveDataOwnerId:` rejects null `x0`/`x1`/`x5`, then lists owner ids thr... | C |
| `0x7004cec030` | `nn::fs::GetSaveDataRestoreFlag:` reads the restore flag for a named savedata and logs it as true o... | C |
| `0x7004cec3e0` | `nn::fs::GetDeviceSaveDataSize:` builds a SaveDataAttribute and queries the device save size | C |
| `0x7004cec6d0` | `nn::fs::detail` helper: memsets a `0x200`-byte request and issues the WriteSaveDataFileSystemExtraDa... | C |
| `0x7004cec810` | long cache-storage-list open dispatch: retries through `nn::fs::detail`, sleeps with SleepThread an... | I |
| `0x7004cecbc4` | adds `0x1fa` to `x0` and calls `f_7004c00230`, the out-of-line helper the "vector" string belongs to | I |
| `0x7004cecbe0` | reads a save-data thumbnail file through `f_7004ced1c0` and verifies its bytes with the ReadAndChec... | C |
| `0x7004cecde0` | ReadAndCheckHash: hashes the read bytes with `nn::crypto::GenerateSha256Hash` and compares them via... | C |
| `0x7004cecf20` | 16-byte thunk that tail-calls `nn::fs::detail` `f_7005234700` with its arguments unchanged | I |
| `0x7004cecf30` | reads the save-data thumbnail header with mode 1 through `f_7004ced1c0` and hash-checks it | C |
| `0x7004ced0b0` | `nn::fs::OpenSaveDataThumbnailFile:` opens the thumbnail file in mode 1 and reports failures at err... | C |
| `0x7004ced140` | `nn::fs::OpenSaveDataThumbnailFile` alternate that leaves the open mode in `x1` as the caller set it | C |
| `0x7004ced1c0` | shared helper (8 callers): resolves the fs client, builds a SaveDataAttribute and opens the thumb... | I |
| `0x7004ced300` | 16-byte thunk that tail-calls `nn::fs::detail` `f_7005234710` with no argument changes | I |
| `0x7004ced310` | writes a save-data thumbnail: opens the file via `f_7004ced1c0` and hashes the payload with Generat... | I |
| `0x7004ced4d0` | `nn::fs::WriteSaveDataThumbnailFile:` calls `f_7005234720` and reports failures at error offset `0x94a` | C |
| `0x7004ced550` | writes the thumbnail header: reopens the file in mode 1 and hashes the header block with Generate... | I |
| `0x7004ced6f0` | `nn::fs::WriteSaveDataThumbnailFileHeader:` calls `f_7005234730` and reports failures at error offset... | C |
| `0x7004ced770` | opens the thumbnail handle in mode 1 and returns the handle left in the local slot at `x29`+`0x18` | I |
| `0x7004ced830` | `nn::fs::CorruptSaveDataThumbnailFileForDebug:` opens the thumbnail in mode 1 and damages it for de... | C |
| `0x7004ced930` | `nn::fs::MountSdCard:` mounts the SD card through `f_7005233940`, then runs the operator helper f_700... | C |
| `0x7004ceda90` | SD-card operator routine shared by both mount calls: polls the operator and sleeps between attempts | I |
| `0x7004cedd70` | `nn::fs::MountSdCardForDebug:` takes the debug gate at 0x1, mounts the SD card and logs the mount name | C |
| `0x7004cee020` | `nn::fs::OpenSdCardDetectionEventNotifier:` opens the SD detection notifier through `f_7005233f20` an... | C |
| `0x7004cee3d0` | `nn::fs::IsSdCardInserted:` asks the SD operator whether a card is present and returns the byte result | C |
| `0x7004cee690` | 9-line accessor for the SD-card operator holder: no operations beyond loading 0 into `x0` | I |
| `0x7004cee6a0` | `nn::fs::GetSdCardSpeedMode:` writes the SD speed mode into the caller's out pointer | C |
| `0x7004cee9e0` | `nn::fs::GetSdCardCid:` reads the SD card identification into the caller's buffer, retrying with Sl... | C |
| `0x7004ceed50` | `nn::fs::GetSdCardUserAreaSize:` reports the size of the SD card's user area | C |
| `0x7004cef080` | `nn::fs::GetSdCardProtectedAreaSize:` reports the size of the SD card's protected area | C |
| `0x7004cef3b0` | `nn::fs::GetAndClearSdCardErrorInfo:` validates three out pointers and clears the SD error record a... | C |
| `0x7004cef7d0` | `nn::fs::FormatSdCard:` dispatches virtual slot +`0x78` to format the card and sleeps in a retry loop | C |
| `0x7004cefa60` | `nn::fs::FormatSdCardDryRun:` calls virtual slot +`0xa8` to dry-run the format without writing | C |
| `0x7004cefaf0` | `nn::fs::IsExFatSupported:` asks virtual slot +`0xb0` and returns 1 when the answer is not zero | C |
| `0x7004cefb90` | `nn::fs::SetSdCardEncryptionSeed:` forwards the seed to virtual slot +`0x2f8` of the fs client | C |
| `0x7004cefc30` | `nn::fs::SetSdCardAccessibility:` passes the `x0` boolean to virtual slot +`0x300` and tail-calls f_700... | C |
| `0x7004cefcf0` | non-tail copy of the SD accessibility setter: same dispatch through virtual slot +`0x300`, then ret... | I |
| `0x7004cefd90` | `nn::fs::IsSdCardAccessible:` queries virtual slot +`0x308` and converts the reply into a boolean | C |
| `0x7004cefe30` | `nn::fs::SimulateSdCardDetectionEvent:` injects a simulated insert or remove event with `x0` as its p... | C |
| `0x7004cefee0` | `nn::fs::SetSdCardSimulationEvent` two-argument form that stores the event id and its value through... | C |
| `0x7004cefff0` | `nn::fs::SetSdCardSimulationEvent` three-argument form carrying `x2` as the event payload | C |
| `0x7004cf0100` | `nn::fs::SetSdCardSimulationEvent` four-argument form keeping `x2` in `x21` and `x0` in `x20` | C |
| `0x7004cf0210` | `nn::fs::ClearSdCardSimulationEvent:` clears the pending simulated SD event through the fs client | C |
| `0x7004cf0320` | `nn::fs::GetSdCardHostControllerStatus:` writes the SD host controller status word to the caller's... | C |
| `0x7004cf0470` | `nn::fs::GetSdmmcConnectionStatus:` rejects null `x0` and `x1`, then reports the sdmmc connection state... | C |
| `0x7004cf05f0` | `nn::fs::SuspendSdmmcControl:` sends the sdmmc suspend request through the fs client | C |
| `0x7004cf0700` | `nn::fs::ResumeSdmmcControl:` sends the matching sdmmc resume request through the fs client | C |
| `0x7004cf0810` | `nn::fs::IsValidSignedSystemPartitionOnSdCard:` opens the partition check via `f_7005233900` and retu... | C |
| `0x7004cf0910` | `nn::fs::SetSpeedEmulationMode:` writes the requested emulation mode into the fs client request | C |
| `0x7004cf0a30` | `nn::fs::GetSpeedEmulationMode:` reads the current emulation mode into the out pointer given in `x0` | C |
| `0x7004cf0ba0` | `nn::fs::QueryMountSystemDataCacheSize:` queries the cache size for a systemdataid and logs the pair | C |
| `0x7004cf0cc0` | `nn::fs::MountSystemData:` mounts system data of type 3 through `f_7005233fc0` | C |
| `0x7004cf0d40` | `nn::fs::MountSystemData` alternate that mounts through the mount-name-taking entry `f_7005234000`, s... | C |
| `0x7004cf0dd0` | `nn::fs::OpenSystemDataUpdateEventNotifier:` opens the update notifier and tail-calls `f_7004cf0f00` | C |
| `0x7004cf0f00` | `nn::fs::NotifySystemDataUpdateEvent:` dispatches virtual slot +`0x260` to signal a system-data update | C |
| `0x7004cf0f90` | 13-line forwarder to `nn::fs::MountSystemSaveData` with `x1`, `x3` and `x4` all zeroed | C |
| `0x7004cf0fb0` | forwarder to `nn::fs::MountSystemSaveData` that only clears the name argument in `x1` | C |
| `0x7004cf0fd0` | 9-line forwarder to `nn::fs::MountSystemSaveData` that zeroes only the last two arguments `x3` and `x4` | C |
| `0x7004cf0fe0` | `nn::fs::MountSystemSaveData:` mounts system save data through the fs client and builds the mount r... | C |
| `0x7004cf11c0` | `nn::fs::IsInitializationMode:` asks virtual slot +`0xc0` and returns a boolean | C |
| `0x7004cf1260` | `nn::fs::GetGlobalAccessLogMode:` reads the access-log mode via virtual slot +`0x378` | C |
| `0x7004cf1300` | `nn::fs::SetGlobalAccessLogMode:` writes the new access-log mode through virtual slot +`0x370` | C |
| `0x7004cf13a0` | `nn::fs::SetLocalAccessLog:` single store of `x0` into the byte at global+`0x990` | C |
| `0x7004cf13b0` | `nn::fs::SetLocalApplicationAccessLog:` single store of `x0` into the same byte at global+`0x990` | C |
| `0x7004cf13c0` | `nn::fs::OutputApplicationInfoAccessLog:` dispatches virtual slot +`0x3c0` to emit one application ac... | C |
| `0x7004cf1410` | formats a name into the caller's buffer with `nn::util::SNPrintf`, size `0x20` and the format at +`0xd64` | I |
| `0x7004cf1444` | IdString::ToString for a 3-value enum: bounds-checks `x1` and loads the literal pointer from the ta... | C |
| `0x7004cf149c` | IdString::ToString for a 4-value enum reading the 8-byte literal pointers at +`0xae0` | C |
| `0x7004cf14f4` | IdString::ToString mapping the storage type 0 to "SdCard" and 1 to "Nand" | C |
| `0x7004cf1564` | IdString::ToString for a 5-value enum using 32-bit offsets from the table at +`0x8dc` | C |
| `0x7004cf15c0` | IdString::ToString for a 4-value enum using 32-bit offsets from the table at +`0x8f0` | C |
| `0x7004cf161c` | IdString::ToString mapping ids 0-4 to "System", "User", "SafeMode", "SdSystem" and "Temporary" | C |
| `0x7004cf1720` | IdString::ToString for a 5-value enum using 32-bit offsets from the table at +`0x900` | C |
| `0x7004cf177c` | IdString::ToString for a 39-value enum: bounds test, a `0x401` bit mask shifted by `x1`, then an offs... | C |
| `0x7004cf17ec` | IdString::ToString mapping entry type 0 to "File" and 1 to "Directory" | C |
| `0x7004cf185c` | IdString::ToString for the host mount option flag, rendering "MountHostOptionFlag_PseudoCaseSensi... | C |
| `0x7004cf18b0` | IdString::ToString mapping journal mode 0 to "NoJournal" and 1 to "Normal" | C |
| `0x7004cf1930` | access-log header: checks the log mode and the byte at +`0x990`, takes the SDK mutex and calls f_70... | I |
| `0x7004cf1b60` | writes the FS_ACCESS sdk_version/spec banner with SNPrintf, then the log tail `f_7004cf1c50` | C |
| `0x7004cf1c50` | 9-line thunk that loads 3 into `x0` and tail-calls the `nn::fs::detail` gate `f_7005234020` | I |
| `0x7004cf1c60` | builds the vararg frame for one FS access-log line and forwards it to `f_7004cf1d60` | I |
| `0x7004cf1d60` | formats one FS access-log record with start/end times and result code, then writes it out | C |
| `0x7004cf1fa0` | access-log formatter variant that saves `x7` and `x19`-`x28` and calls `f_7004cf1d60` without a priority... | I |
| `0x7004cf20a0` | access-log formatter that also fetches the current thread's raw priority before calling `f_7004cf1d60` | I |
| `0x7004cf21a0` | priority-carrying access-log formatter that stacks the `x6` and `x7` pair at `x29`-`0x70` first | I |
| `0x7004cf22a0` | priority-carrying access-log formatter whose argument area starts at `x29`-`0x70` plus `0x10` | I |
| `0x7004cf23a0` | last of the four 256-byte priority access-log formatters, same shape as its siblings | I |
| `0x7004cf24a0` | access-log writer that reports an out-of-memory failure through the SD-card path `f_7004cf2df0` | I |
| `0x7004cf2600` | helper gated on bit 1 of the global byte at +`0x99c`, which then calls `f_7005233b10` | I |
| `0x7004cf2670` | same +`0x99c` bit-1 gate, then dispatches virtual slot +`0x3b8` on the fs client | I |
| `0x7004cf26d0` | access-log formatter that spills the vector argument registers VGET(0)-VGET(3) before calling f_7... | I |
| `0x7004cf27d0` | second vector-spilling access-log formatter of the group, same 256-byte body | I |
| `0x7004cf28d0` | third vector-spilling access-log formatter, identical in shape to its two siblings | I |
| `0x7004cf29d0` | three-way predicate: 1 when `x0` is null, else whether the byte at `x0`->[`0x18`]+`0x68` is non-zero | I |
| `0x7004cf2a00` | two-way predicate reading the byte at `x0`->[`0x18`]+`0x68` and returning non-zero as 1 | I |
| `0x7004cf2a20` | constant-return stub: 16 bytes that only load 1 into `x0`, with two trap sites | I |
| `0x7004cf2a30` | one-test predicate inverting `x0` against zero, returning 1 when `x0` is 0 | I |
| `0x7004cf2a40` | reports the result of `f_7005233910`: 1 when it fails, else a boolean built from the out value at s... | I |
| `0x7004cf2a90` | `nn::fs::EnableFileSystemAccessorAccessLog:` enables the log via `f_7005233910` and reports failures... | C |
| `0x7004cf2b00` | C++ static setter: guards the function-local static at +`0x9a8` with `__cxa_guard_acquire` and stores `x0` | I |
| `0x7004cf2b80` | empty stub: 8 generated lines with no operations, three unreachable trap sites | I |
| `0x7004cf2b90` | `nn::fs::RegisterAccessLogGeneratedCallback:` takes the SDK mutex and installs the callback pair at... | C |
| `0x7004cf2be0` | `nn::fs::UnregisterAccessLogGeneratedCallback:` clears the callback under the mutex and tail-calls... | C |
| `0x7004cf2c40` | flushes pending FS access-log lines under the SDK mutex when bit 1 of +`0x99c` is set | I |
| `0x7004cf2d10` | reports the FS access-log allocation failure and tails into the SD-card variant `f_7004cf2df0` | C |
| `0x7004cf2df0` | SD-card variant of the access-log allocation failure message, carrying error `0xa000`/`0x2e79` | C |
| `0x7004cf2ee0` | `nn::fs::SetEnabledAutoAbort:` single store of `x0` into the byte at global+`0x8a8` | C |
| `0x7004cf2ef0` | `nn::fs::IsAutoAbortPolicyCustomized:` checks the byte at +`0x8a8` and the per-thread FS context from... | C |
| `0x7004cf2f50` | `nn::fs::GetCurrentThreadFsContext:` returns the TLS slot at +`0x9c8`, falling back to the global at... | C |
| `0x7004cf2f80` | reads the auto-abort byte at +`0x8a8` and returns a rotate of its zero test masked with `0xfffffffe` | I |
| `0x7004cf2fa0` | constant stub: 8 bytes that only return 2 | I |
| `0x7004cf2fa8` | `nn::fs::ScopedAutoAbortDisabler:` saves the previous TLS FS context at `x19`+0 and tail-calls SetTls... | C |
| `0x7004cf2ff0` | `nn::fs::SetCurrentThreadFsContext:` stores `x0` into the TLS slot at +`0x9c8` via `nn::os::SetTlsValue` | C |
| `0x7004cf3000` | `nn::fs::SetDefaultFsContextResultHandler:` stores the handler, or the default at +`0xf58`, into the... | C |
| `0x7004cf3020` | `nn::fs::IsResolubleAccessFailureResult:` decodes the 9-bit module and description fields and range... | C |
| `0x7004cf3050` | vtable slot 6: allocates the FS TLS slot at +`0x9c8` and calls `f_7004c005c0` when the allocation fails | I |
| `0x7004cf30d0` | `nn::fs::SetResultHandledByApplication:` single store of `x0` into the byte at global+`0x9e0` | C |
| `0x7004cf30e0` | `nn::fs::DisableAbortByHostAccessFailed:` behind the log gate, sets the byte at +`0x9e1` to 1 | C |
| `0x7004cf3160` | dispatches through the FS context vtable and calls `nn::detail::UnexpectedDefaultImpl` when the ans... | I |
| `0x7004cf3270` | bit-test helper: 1 when the low 9 bits of `x0` are at most `0x20` and the shifted bit of `x9` is set | I |
| `0x7004cf3290` | 9-line thunk: masks `x0` to 32 bits, zeroes `x2` and `x3`, and tail-calls the HOST PC error reporter f_... | I |
| `0x7004cf32a0` | large FS error reporter: decodes a result code and prints it through the per-cause message helpers | C |
| `0x7004cf3fc0` | formats a log line with VSNPrintf and logs "Error: Log output failed to allocate memory." when th... | C |
| `0x7004cf4100` | guarded setter under the mutex at +`0x9e8`, storing only when +`0x9f0` and the byte at +`0x9e4` are clear | I |
| `0x7004cf4160` | publishes the pending byte at +`0x9e4` under its mutex and then invokes the stored callback | I |
| `0x7004cf41e0` | accessor under the +`0x9e4` mutex returning the 64-bit value at +0xc of the FS error record | I |
| `0x7004cf4270` | message helper for an SD-card access failure: prints the generic format with "failed to access th... | C |
| `0x7004cf42b8` | message helper for a Game Card access failure: "failed to access the Game Card" | C |
| `0x7004cf4300` | message helper for an unimplemented operation: "failed because the operation is not implemented" | C |
| `0x7004cf4348` | message helper for an existing target: "failed because the target already exists" | C |
| `0x7004cf4390` | message helper for an out-of-range operation: "failed because the operating range was out of scope" | C |
| `0x7004cf43d8` | message helper for an allocation failure: "failed to allocate memory" | C |
| `0x7004cf4420` | message helper for internal storage: "failed to access the System Memory (the Internal Storage)" | C |
| `0x7004cf4468` | message helper for a bad HOST PC state: "failed because the HOST PC was unexpected status" | C |
| `0x7004cf44b0` | message helper for corrupted content: "failed because the ROM or the AddOnContent was corrupted" | C |
| `0x7004cf44f8` | second copy of the unexpected-HOST-PC-status helper, same string and same +`0x1f7` offset | C |
| `0x7004cf4540` | message helper with only the generic format, using offset +`0x24d` for an unlabelled cause | C |
| `0x7004cf4588` | message helper for NCA corruption: "failed because the NCA was corrupted" | C |
| `0x7004cf45d0` | message helper for a corrupted file system: "failed because the file system was corrupted" | C |
| `0x7004cf4618` | third copy of the unexpected-HOST-PC-status helper, same string and +`0x1f7` offset | C |
| `0x7004cf4660` | message helper for a bad Game Card logo: "failed because the logo data of the Game Card was corru... | C |
| `0x7004cf46a8` | message helper for corrupt data: "failed because the data was corrupted" | C |
| `0x7004cf46f0` | message helper for an unexpected error: "failed because an unexpected error occurred" | C |
| `0x7004cf4738` | message helper for an over-long path: "failed because the path was too long" | C |
| `0x7004cf4780` | message helper for a bad path character: "failed because of invalid character in the path" | C |
| `0x7004cf47c8` | message helper for a malformed path: "failed because the path was invalid format" | C |
| `0x7004cf4810` | message helper for a missing directory: "failed because the directory was unobtainable" | C |
| `0x7004cf4858` | message helper for a path that will not normalize: "failed because the path could not be normalized" | C |
| `0x7004cf48a0` | message helper for an invalid path: "failed because the path was invalid" | C |
| `0x7004cf48e8` | message helper for an invalid operation on a path: "failed because the operation was invalid on t... | C |
| `0x7004cf4930` | message helper for a bad offset: "failed because the offset was invalid" | C |
| `0x7004cf4978` | message helper for a bad size: "failed because the size was invalid" | C |
| `0x7004cf49c0` | message helper for a null argument: "failed because of Null pointer argument" | C |
| `0x7004cf4a08` | message helper for a misaligned buffer: "failed because of invalid alignment" | C |
| `0x7004cf4a50` | message helper for a bad mount name: "failed because the mount name was invalid" | C |
| `0x7004cf4a98` | message helper with only the generic format, using offset +`0xfa` for an unlabelled cause | C |
| `0x7004cf4ae0` | last helper of the cause table: generic format only, offset +`0x145` | C |
| `0x7004cf4b28` | `nn::fs::detail` error reporter for the reason "failed because the handle was invalid" | C |
| `0x7004cf4b70` | `nn::fs::detail` error reporter for the reason "failed because the CacheStorage size was too large" | C |
| `0x7004cf4bb8` | `nn::fs::detail` error reporter for the reason "failed because the CacheStorage index was too large" | C |
| `0x7004cf4c00` | `nn::fs::detail` error reporter for the reason "failed because the number of mount names was invalid" | C |
| `0x7004cf4c48` | `nn::fs::detail` error reporter for the reason "failed because the file open mode was invalid" | C |
| `0x7004cf4c90` | `nn::fs::detail` error reporter for the reason "failed because the file size was too large" | C |
| `0x7004cf4cd8` | `nn::fs::detail` error reporter for the reason "failed because the directory open mode was invalid" | C |
| `0x7004cf4d20` | `nn::fs::detail` error reporter for the reason "failed because the commit option was invalid" | C |
| `0x7004cf4d68` | `nn::fs::detail` error reporter for the reason "failed because of invalid enum value" | C |
| `0x7004cf4db0` | `nn::fs::detail` error reporter for the reason "failed because the logo data of the Game Card was t... | C |
| `0x7004cf4df8` | `nn::fs::detail` error reporter whose only literal is "Error: nn::fs::%s() %s."; unnamed reason at... | C |
| `0x7004cf4e40` | `nn::fs::detail` error reporter for the reason "failed because of invalid argument" | C |
| `0x7004cf4e88` | `nn::fs::detail` error reporter with no reason literal shown, only "Error: nn::fs::%s() %s." | C |
| `0x7004cf4ed0` | `nn::fs::detail` error reporter for the reason "failed because the read operation was unpermitted" | C |
| `0x7004cf4f18` | `nn::fs::detail` error reporter for the reason "failed because the write operation was unpermitted" | C |
| `0x7004cf4f60` | `nn::fs::detail` error reporter for the reason "failed because the operation was illegal for the op... | C |
| `0x7004cf4fa8` | `nn::fs::detail` error reporter for the reason "failed because the operation is unsupported" | C |
| `0x7004cf4ff0` | `nn::fs::detail` error reporter for the reason "failed because of permission denied" | C |
| `0x7004cf5038` | `nn::fs::detail` error reporter for the reason "failed because the file was not flushed" | C |
| `0x7004cf5080` | `nn::fs::detail` error reporter for the reason "failed because not all files were closed" | C |
| `0x7004cf50c8` | `nn::fs::detail` error reporter for the reason "failed because not all directories were closed" | C |
| `0x7004cf5110` | `nn::fs::detail` error reporter for the reason "failed because there was a file opened with write m... | C |
| `0x7004cf5158` | `nn::fs::detail` error reporter for the reason "failed because an allocator was already registered" | C |
| `0x7004cf51a0` | `nn::fs::detail` error reporter with only "Error: nn::fs::%s() %s." in its strings; reason at `x2`+`0x33f` | C |
| `0x7004cf51e8` | `nn::fs::detail` error reporter for the reason "failed because the logo data of the Game Card was i... | C |
| `0x7004cf5230` | `nn::fs::detail` error reporter with only the format string "Error: nn::fs::%s() %s." | C |
| `0x7004cf5278` | `nn::fs::detail` error reporter for the reason "failed because Global File Data Cache was already e... | C |
| `0x7004cf52c0` | `nn::fs::detail` error reporter carrying no reason literal, only "Error: nn::fs::%s() %s." | C |
| `0x7004cf5308` | `nn::fs::detail` error reporter with only the format literal in its strings line | C |
| `0x7004cf5350` | `nn::fs::detail` error reporter for the reason "failed because the user did not exist" | C |
| `0x7004cf5398` | `nn::fs::detail` error reporter whose reason text is not listed, only "Error: nn::fs::%s() %s." | C |
| `0x7004cf53e0` | `nn::fs::detail` error reporter with the format string only in its strings line | C |
| `0x7004cf5428` | `nn::fs::detail` error reporter with no named reason, only the format literal | C |
| `0x7004cf5470` | `nn::fs::detail` error reporter carrying only the format literal, reason at `x2`+`0xb4` | C |
| `0x7004cf54b8` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xc13` | C |
| `0x7004cf5500` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xe88` | C |
| `0x7004cf5548` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xc66` | C |
| `0x7004cf5590` | `nn::fs::detail` error reporter for the reason "failed because of precondition violation" | C |
| `0x7004cf55d8` | `nn::fs::detail` error reporter for the reason "did not find the file" | C |
| `0x7004cf5620` | `nn::fs::detail` error reporter for the reason "did not find the directory" | C |
| `0x7004cf5668` | `nn::fs::detail` error reporter for the reason "did not find the program index" | C |
| `0x7004cf56b0` | `nn::fs::detail` error reporter for the reason "did not find the target" | C |
| `0x7004cf56f8` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xec7` | C |
| `0x7004cf5740` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xddb` | C |
| `0x7004cf5788` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0x279` | C |
| `0x7004cf57d0` | `nn::fs::detail` error reporter for the reason "failed because the operation was out of resource" | C |
| `0x7004cf5818` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xf0d` | C |
| `0x7004cf5860` | `nn::fs::detail` error reporter for the reason "failed because the mount name was not mounted" | C |
| `0x7004cf58a8` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0x89` | C |
| `0x7004cf58f0` | `nn::fs::detail` error reporter with only the format literal, reason at `x2`+`0xbca` | C |
| `0x7004cf5938` | `nn::fs::detail` error reporter for the reason "failed because of bad state" | C |
| `0x7004cf5980` | `nn::fs::detail` error reporter for the reason "failed because the RamDisk was corrupted" | C |
| `0x7004cf59c8` | `nn::fs::detail` helper: stores the vtable word from +`0xf68` at +0x0 and the argument pair at +`0x10` | C |
| `0x7004cf59e0` | empty function, 5 lines and a 4-byte span: prologue and return only | I |
| `0x7004cf59e4` | calls `f_7005234840`, then tail-calls `nn::fs::detail` with size `0x20` | C |
| `0x7004cf5a0c` | dispatches through the vtable slot at +`0x30` with a stack out-parameter, then runs 39 more operations | I |
| `0x7004cf5aec` | `nn::fs::RomFsFileSystem` getter: returns the word at +`0x118` | C |
| `0x7004cf5af4` | subtracts the two words at +`0x10` and stores the difference to *`x1`; returns 0 | I |
| `0x7004cf5b08` | returns the difference of the word pair at +`0x10` (size getter) | I |
| `0x7004cf5b14` | branches on `x3` being 3 or 2, dispatches indirectly and returns a code built from `0x310000` plus 0x... | I |
| `0x7004cf5bb0` | returns the constant code `0x300000` / `0x7602` | I |
| `0x7004cf5bbc` | returns 0 | I |
| `0x7004cf5bc4` | returns the constant code `0x300000` / `0x7602` | I |
| `0x7004cf5bd0` | returns the word at +`0x10` of the object | I |
| `0x7004cf5bd8` | loads the pointer at +0x8 and returns its +`0x118` field | I |
| `0x7004cf5be4` | `nn::fs::RomFsFileSystem` constructor: vtable from +`0xf70`, table built by `f_7005234120`, +`0x118`/+0x1... | C |
| `0x7004cf5c20` | `nn::fs::RomFsFileSystem` destructor: clears +`0x140` and tail-calls `f_7004cf5cd0` on this+0x8 | C |
| `0x7004cf5cd0` | resets the object at +`0xc8` and releases the pointer at +`0xf8` through `std::__1::__shared_weak_count` | C |
| `0x7004cf5e20` | calls `f_7005234880` then tail-calls `nn::fs::detail` with size `0x150` | C |
| `0x7004cf5e48` | returns this+0x8, the address of the embedded sub-object | I |
| `0x7004cf5e50` | zeroes four 16-byte stack slots, sets `x3` = `0x50`, makes one indirect call and returns a pointer in... | I |
| `0x7004cf5ee0` | takes over the pointer at +`0x120` of the new owner and releases the previous one via `f_7005234090` | C |
| `0x7004cf5f48` | large `nn::fs::RomFsFileSystem` routine: allocates `0x50` bytes and drives the HierarchicalRomFileTab... | C |
| `0x7004cf6474` | handles the (`x3` & 7) == 1 mode: builds an `nn::fs::Path`, queries the table and formats the answer | C |
| `0x7004cf6580` | looks up this+0x8 in the table and maps a found offset to an index, defaulting to `0x202` | C |
| `0x7004cf65d4` | resolves a path through `f_7005233700` and the table lookup `f_7005234180`, then handles the not-foun... | C |
| `0x7004cf66d0` | looks a path up in the table and compares the answer with `0x402`, setting a flag byte | C |
| `0x7004cf6770` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf677c` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf6788` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf6794` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf67a0` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf67ac` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf67b8` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf67c4` | returns the constant code `0x310000` / `0xb802` | I |
| `0x7004cf67d0` | returns 0 | I |
| `0x7004cf67d8` | returns the constant code `0x310000` / `0xba02` | I |
| `0x7004cf67e4` | returns 0 | I |
| `0x7004cf67ec` | returns 0 and clears the word at *`x1` | I |
| `0x7004cf67f8` | returns the constant code `0x310000` / `0xbc02` | I |
| `0x7004cf6804` | fills a status struct at `x1` (`0x101` at +0x0, `0x30000000300` at +`0x28`) and returns 0 | I |
| `0x7004cf684c` | looks up this+0x8 in the table and adds the base at +`0x148` to the found offset | C |
| `0x7004cf68d8` | empty function, 5 lines and a 4-byte span: nothing but the return | I |
| `0x7004cf68dc` | tail-calls `nn::fs::detail` with size `0x28` | C |
| `0x7004cf68e4` | tail-calls `f_7004cf6930` with `x2` = this+`0x10` | I |
| `0x7004cf68f4` | calls `f_7004cf6930` with the word at +`0x18` as the fifth argument and `x3` = `x4` = 0 | I |
| `0x7004cf6930` | table insert/erase core: allocates `0x301` bytes via `nn::fs::detail` and calls the HierarchicalRomFi... | C |
| `0x7004cf6d50` | unreachable trap stub: 8 lines, 3 `rt_udf` sites, no operations | I |
| `0x7004cf6d60` | unreachable trap stub for `nn::fs::SetPseudoSaveData:` 3 `rt_udf` sites, no body | C |
| `0x7004cf6d70` | `nn::fs::SetBisRootForHost:` builds code `0x170000` / `0x7202` and reports it through `nn::diag::detail` | C |
| `0x7004cf6db0` | unreachable trap stub for `nn::fs::SetDefaultSaveDataVersionAsNx`, 3 `rt_udf` sites | C |
| `0x7004cf6dc0` | unreachable trap stub for `nn::fs::ResetDefaultSaveDataVersion`, 3 `rt_udf` sites | C |
| `0x7004cf6dd0` | `nn::fs::HierarchicalRomFileTable` teardown: builds code `0x350000` / `0xec02` and releases the IStorag... | C |
| `0x7004cf6fc8` | initialises the table object: clears +`0x10`..+`0x78` and puts the +`0xe90` vtable word at +`0xc8` | I |
| `0x7004cf7030` | large table routine with eight indirect calls, starting from the code `0x350000` / `0xec02` | C |
| `0x7004cf7430` | clears +`0x10`..+`0x30`, dispatches on the pointer at +`0x38` and tail-calls `std::__1::__shared_weak_count` | C |
| `0x7004cf75a0` | forwards to `f_7004cf9134` with the code `0x75b0000` / `0xcd15` built on the stack | I |
| `0x7004cf7600` | resolves a path to storage: `f_70052348e0` with flag 1, then `f_70052348f0` and `f_7004cf9134` | C |
| `0x7004cf7900` | tail-calls the table hash lookup `f_70052348e0` with flag 1 | C |
| `0x7004cf7910` | entry lookup: xors the key word at `x1` with `0x75b0000` / `0xcd15` and runs `f_7004cf9310` and `f_7004cf98f0` | I |
| `0x7004cf7ac0` | tail-calls `f_7005234160` (table) with `x4` = 0 | C |
| `0x7004cf7ad0` | path-to-storage resolver built on `f_70052348e0`, `f_70052348f0` and `f_7004cf9714` | C |
| `0x7004cf7e34` | tail-calls the hash lookup `f_70052348e0` with flag 0 | C |
| `0x7004cf7e40` | looks a name up with flag 1 and writes the 32-bit value from `f_7005234900` to *`x19` | C |
| `0x7004cf7ec0` | lookup variant keyed on the word at `x3`, running `f_7004cf9310` and `f_7004cf98f0` | I |
| `0x7004cf80a8` | looks a name up with flag 1 and writes the 32-bit value from `f_7005234910` to *`x19` | C |
| `0x7004cf8130` | lookup variant starting from this+`0x88` that calls `f_7004cf98f0` then `f_7004cf9310` | I |
| `0x7004cf8310` | looks a name up with flag 0 and stores the 16-byte answer of `f_7005234910` to *`x19` | C |
| `0x7004cf8394` | passes a stack index to `f_7005234910` and copies the returned 16-byte pair to *`x19` | C |
| `0x7004cf83f0` | calls `f_7005234920` and copies the returned 16-byte pair to *`x19` | C |
| `0x7004cf8444` | checks the interior storage at +`0xd0`/+`0xe0` and forwards the caller's range to `nn::fs::IStorage` | C |
| `0x7004cf85a4` | looks a name up with flag 1 and writes the 8-byte answer of `f_7005234900` to *`x19` | C |
| `0x7004cf862c` | seeds the query from `x8`, calls `f_7005234900` and writes the 8-byte answer to *`x19` | C |
| `0x7004cf868c` | seeds the query from `x8`, calls `f_7005234930` and writes the 8-byte answer to *`x19` | C |
| `0x7004cf86e4` | same IStorage forwarding as `f_7004cf8444`, for the interior region at +`0x48`/+`0x58` | C |
| `0x7004cf8840` | queries `f_7004cf95c8` with the key word at *`x2` and stores the returned offset at *`x19` | I |
| `0x7004cf88bc` | same query as `f_7004cf8840` on the second key word at *`x2`+0x4, via `f_7004cf9ba8` | I |
| `0x7004cf8940` | returns the words at +`0x78` and +`0x100` through `x1` and `x2` and returns 0 | I |
| `0x7004cf8958` | tail-calls `f_7005234940` with `x1` = `x2` = 0 | C |
| `0x7004cf8970` | walks the entry tree formatting the path with `nn::util::SNPrintf`, then builds storage via f_70052... | C |
| `0x7004cf8b78` | resolves an entry through `nn::fs::RomPathTool` and the +`0x48` storage, one indirect call | C |
| `0x7004cf8c70` | RomPathTool-driven path walk that reads the +`0x48` storage | C |
| `0x7004cf8ed8` | composes the path through six `nn::fs::RomPathTool` helpers plus `f_7005234970` | C |
| `0x7004cf9134` | walk helper: calls `f_7004cf9310` and `f_7004cf94a4`, returning the found index or a code in `x24` | I |
| `0x7004cf9310` | one-component lookup: strncmp against the name, entries via `f_7004cf95c8`, error `0x350000` / `0xec02` | C |
| `0x7004cf94a4` | issues a range query on the storage pair at +0x0/+`0x10` through `nn::fs::IStorage` with error `0x3500`... | C |
| `0x7004cf95c8` | queries the +`0x48` storage with one indirect call and returns `0x350000` / `0xec02` on failure | C |
| `0x7004cf9714` | second walk helper: `f_7004cf98f0` and `f_7004cf9a84`, returning the found index or a code | I |
| `0x7004cf98f0` | one-component lookup in the second namespace: strncmp plus `f_7004cf9ba8`, error `0x350000` / `0xec02` | C |
| `0x7004cf9a84` | storage range query for the second namespace, same shape as `f_7004cf94a4` | C |
| `0x7004cf9ba8` | queries the +`0x48` storage with one indirect call, second-namespace variant | I |
| `0x7004cf9cf4` | `nn::fs::RomPathTool` initialiser: clears +0x0, the pair at +0x8 and the byte at +`0x18` | C |
| `0x7004cf9d10` | skips leading '/' bytes of the string at `x1` and returns 0 or error `0x3d0000` / `0xd602` | I |
| `0x7004cf9d4c` | clears the `nn::fs::RomPathTool` object: +0x0, the pair at +0x8 and the byte at +`0x18` | C |
| `0x7004cf9d5c` | returns the flag byte at +`0x18` | I |
| `0x7004cf9d64` | tests the byte at +`0x10` against `0x2e` and the byte before it against `0x2f`, returning 1 or 0 | I |
| `0x7004cf9dc0` | validates the span at +0x0 against `0x300`, copies it to *`x1` and returns `0x3d0000` / `0xd802` on overflow | I |
| `0x7004cf9e4c` | copies the +0x0 span to *`x1` when it is at most `0x300`, else returns `0x3d0000` / `0xd802` | I |
| `0x7004cf9e74` | span getter returning `0x3d0000` / `0xda02` when the +0x0 range exceeds `0x300` | I |
| `0x7004cf9ea0` | classifies the name at *`x1`, testing its length against 2 and scanning for '.' (`0x2e`), returning a... | I |
| `0x7004cf9fdc` | `nn::fs::FileStorage` constructor: vtable from +`0xf78` at +0x0 and +`0x20`, +`0x10` cleared | C |
| `0x7004cf9ffc` | `nn::fs::FileStorage` constructor variant that also stores the handle `x1` at +0x8 | C |
| `0x7004cfa020` | `nn::fs::FileStorage` move constructor: steals the two words of `x1` into +0x8 and +`0x18` and clears t... | C |
| `0x7004cfa058` | `nn::fs::FileStorage` transfer core: validates `x2` and `x3`, uses the handle at +`0x20`, error `0x2f0000`... | C |
| `0x7004cfa1a4` | calls through the handle at +0x8 and stores the returned value at +`0x20` | I |
| `0x7004cfa204` | second `nn::fs::FileStorage` transfer core with the same validation and `0x2f0000` / `0x5c02` error | C |
| `0x7004cfa348` | stores the offset at +`0x20` then tail-dispatches the handle's vtable slot +`0x28`; a negative `x1` giv... | I |
| `0x7004cfa370` | reports the position at +`0x20` through *`x19` and writes back the updated position | I |
| `0x7004cfa3e4` | tail-dispatches vtable slot +`0x20` of the handle at +0x8 | I |
| `0x7004cfa3f4` | mode switch on `x3` (3 or 2) that forwards the request to `nn::fs::IStorage` | C |
| `0x7004cfa58c` | `nn::fs::FileStorageBasedFileSystem` constructor: vtable from +`0xf80`, `x9` stored at +`0x20` | C |
| `0x7004cfa5b0` | `nn::fs::FileStorageBasedFileSystem` open: rejects modes above 7 with low bits set, then dispatches | C |
| `0x7004cfa6e4` | `nn::fs::FileHandleStorage` constructor: vtable from +`0xf88`, handle `x1` at +0x8, +`0x10` and +`0x20` cle... | C |
| `0x7004cfa708` | `nn::fs::FileHandleStorage` constructor variant storing the byte `x2` at +`0x10` | C |
| `0x7004cfa72c` | `nn::fs::FileHandleStorage` destructor: closes the handle at +0x8 with `nn::fs::CloseFile` when +`0x10`... | C |
| `0x7004cfa750` | calls `f_70052349f0` then tail-calls `nn::fs::detail` with size `0x28` | C |
| `0x7004cfa778` | `nn::fs::FileHandleStorage` read: locks the `nn::os::SdkMutexType` at +`0x20`, reads via `nn::fs::ReadFi`... | C |
| `0x7004cfa85c` | gets the handle size with `nn::fs::GetFileSize` and caches it at +`0x18` | C |
| `0x7004cfa8b4` | `nn::fs::FileHandleStorage` write: locks the mutex at +`0x20`, writes via `nn::fs::WriteFile`, unlocks | C |
| `0x7004cfa998` | reports the position at +`0x18` through *`x19` and refreshes it from `nn::fs::GetFileSize` | C |
| `0x7004cfaa04` | sets the cached size at +`0x18` then tail-calls `nn::fs::SetFileSize` on the handle at +0x8 | C |
| `0x7004cfaa14` | tail-calls `nn::fs::FlushFile` on the handle at +0x8 | C |
| `0x7004cfaa1c` | validates the query (`x3` == 3, `x2` == `0x40`) and forwards it to `nn::fs::QueryRange` | C |
| `0x7004cfaa70` | `nn::fs::FileStorage` destructor: releases the pointer at +`0x18` and tail-calls `std::__1::__shared_w`... | C |
| `0x7004cfaae0` | `nn::fs::FileStorage` deleting destructor: releases +`0x18` then frees `0x28` bytes through `nn::fs::detail` | C |
| `0x7004cfab70` | `nn::fs::FileStorageBasedFileSystem` destructor: clears +`0x38`, makes three indirect calls, releases... | C |
| `0x7004cfac60` | deleting destructor for `nn::fs::FileStorageBasedFileSystem:` frees `0x40` bytes via `nn::fs::detail` a... | C |
| `0x7004cfad5c` | `nn::fs::IStorage` range check returning the `0x7a02` / `0x5c02` family codes for an overflowing or neg... | C |
| `0x7004cfad98` | second `nn::fs::IStorage` range check using the complement of `x1` and the sign bits of `x0` and `x1` | C |
| `0x7004cfadcc` | `nn::fs::Path` default constructor: empty string pointer from +`0xaa7`, +`0x10` and +`0x20` cleared | C |
| `0x7004cfade4` | `nn::fs::Path` move: moves the buffer to `x8` and resets the source to the empty literal at +`0xaa7` | C |
| `0x7004cfae00` | `nn::fs::Path` destructor: frees the buffer at +0x8 and resets the object to the empty literal | C |
| `0x7004cfae40` | `nn::fs::Path` assignment: steals the buffer from `x1`, frees the old one and takes over the length | C |
| `0x7004cfae98` | `nn::fs::Path` constructor from a C string: stores the pointer at +0x0 and clears +`0x18` | C |
| `0x7004cfaecc` | `nn::fs::Path` buffer growth: rounds `x1` up to 8 bytes and allocates it through `nn::fs::detail` | C |
| `0x7004cfaf54` | `nn::fs::Path` string assignment that rejects a null pointer with error `0x2f0000` / `0x5e02` | C |
| `0x7004cfafa4` | returns the string pointer stored at +0x0 | I |
| `0x7004cfafb0` | grows the path when the flag at +`0x20` is set: strlen then reallocation via `nn::fs::detail` | C |
| `0x7004cfb100` | appends the C string `x1` (at most `x2` bytes) to the path buffer, growing it by `x2`+1 | I |
| `0x7004cfb248` | rejects a null pointer with `0x2f0000` / `0x5e02`, else strlen plus the `nn::fs::Path` helper `f_7005234a00` | C |
| `0x7004cfb2a4` | path setter: strlen, then `nn::fs::IsPathRelative`, IsWindowsPath and PathNormalizer | C |
| `0x7004cfb388` | formats the path with `nn::fs::PathFormatter` and picks separators from IsPathRelative and IsWindow... | C |
| `0x7004cfb500` | frees the buffer at +0x8, resets the string to the empty literal and stores `x8` at +`0x20` | I |
| `0x7004cfb54c` | null-checked conversion of `x1` through `f_7005234a00`, error `0x2f0000` / `0x5e02` otherwise | C |
| `0x7004cfb590` | normalises a path: `f_7005234a00` then `nn::fs::IsPathRelative`, IsWindowsPath and PathNormalizer | C |
| `0x7004cfb65c` | variadic path formatter: spills `x2`..`x7` and the vector registers, then calls `nn::util::VSNPrintf` | C |
| `0x7004cfb7b0` | null-checked strlen plus `f_7005234a00` path setter with 27 further operations | C |
| `0x7004cfb860` | second null-checked strlen plus `f_7005234a00` path setter, 18 further operations | C |
| `0x7004cfb8f0` | parses a `":///"` path: strlen, `f_7005234a00`, then strstr on the scheme separator | C |
| `0x7004cfba40` | large path rewrite: `nn::fs::IsWindowsPath` check, strlen, buffer edits, ending with flag 1 and cod... | C |
| `0x7004cfbd44` | loads the object pointer at `x1`+0x0 and tail-calls the `nn::fs::Path` forwarder `f_7005234a60` | C |
| `0x7004cfbd50` | assigns an `nn::fs::Path:` null and empty checks on `x1`, strlen, then `nn::fs::detail` helpers and f_7... | C |
| `0x7004cfbfb4` | forwarder to the `nn::fs::Path` helper `f_7005233be0` with `x1` loaded from `x1`+0x0 | C |
| `0x7004cfbfbc` | computes a Path's length: strlen of both stored pointers, adds them, reads +`0x18`, then `nn::fs::de`... | C |
| `0x7004cfc0a0` | validates a Path: null test on +0x8, strlen of +0x0, then `nn::fs::detail` calls; three unreachable... | C |
| `0x7004cfc260` | `nn::fs::SetUpFixedPath:` zeroes a local at `sp`+0x0 and runs the path through `nn::fs::PathNormalizer` | C |
| `0x7004cfc320` | `nn::fs::SetUpFixedPath` with varargs: spills `x4`-`x7`, formats with `nn::util::VSNPrintf`, normalises w... | C |
| `0x7004cfc490` | `nn::fs::PathFormatter` copy helper: memcpy's path text, choosing the length by comparing `x3` agains... | C |
| `0x7004cfc610` | `nn::fs::PathFormatter` scan: walks the bytes at `x2` branching on `0x2f` and `0x39` and returns `x8` - `x2`;... | C |
| `0x7004cfc9e0` | `nn::fs::PathFormatter:` converts a path, dispatching on IsWindowsDrive/IsUncPath/IsDosDevicePath a... | C |
| `0x7004cfce10` | classifies a path by mode `x1` (1 or 2): tests the bytes at `x8` for '.' (`0x2e`), returning 1/0 or a p... | I |
| `0x7004cfcea0` | 4-byte forwarder: tail-calls the `nn::fs::PathFormatter` entry `f_7005234a80` with every register unc... | C |
| `0x7004cfcea4` | calls `nn::fs::PathFormatter` `f_7005234a80` with `x2`/`x3` zeroed after setting a flag byte, then clears... | C |
| `0x7004cfcf04` | zeroes the flag byte at `x2` and tests the path with `nn::fs::IsRelativePathStartingWithCurrentDirec`... | C |
| `0x7004cfcfac` | same prefix test as its sibling: clears the flag byte at `x2`, then IsRelativePathStartingWithCurre... | C |
| `0x7004cfd054` | advances the path cursor: calls IsRelativePathStartingWithCurrentDirectory with `x1` = 2, then `x20`... | C |
| `0x7004cfd0d4` | validates and formats a path: null checks on `x0`/`x1` then CheckUtf8, IsWindowsPath, IsSeparator, th... | C |
| `0x7004cfd3f0` | walks a path separator by separator (`nn::fs::IsSeparator`, memcpy) and passes components to `nn::fs`... | C |
| `0x7004cfd894` | unreachable stub, 12 bytes: sets the return value to 0 with one op and holds one `rt_udf` trap site | I |
| `0x7004cfd8a0` | classifies the first byte at `x0`: '\' (`0x5c`), '/' (`0x2f`) and '.' (`0x2e`) tests decide the returned... | I |
| `0x7004cfd980` | `nn::fs::PathNormalizer` core: validates with CheckInvalidCharacter and the relative-prefix tests w... | C |
| `0x7004cfdf60` | `nn::fs::PathNormalizer:` normalises a path and falls into `nn::detail::UnexpectedDefaultImpl` on an... | C |
| `0x7004cfe160` | forwarder to `nn::fs::PathNormalizer` `f_7005234b40` that clears argument `x6` first | C |
| `0x7004cfe168` | forwarder to `nn::fs::PathNormalizer` `f_7005234b30` with argument `x3` zeroed | C |
| `0x7004cfe170` | `nn::fs::IsSeparator:` returns 1 for '/' (`0x2f`) at modes 0/2 or '\' (`0x5c`) below mode 3, otherwise 0 | C |
| `0x7004cfe1a0` | `nn::fs::IsRelativePathStartingWithCurrentDirectory:` tests the bytes '.' plus a separator at `x0`, h... | C |
| `0x7004cfe1f0` | `nn::fs::IsRelativePathStartingWithParentDirectory:` tests '..' followed by a separator or end of s... | C |
| `0x7004cfe250` | `nn::fs::IsPathRelative:` returns whether the path at `x0` lacks a leading '/', consulting `nn::fs::Is`... | C |
| `0x7004cfe290` | `nn::fs::ConvertToFspPath:` copies the path byte by byte into the FSP buffer, then formats via Path... | C |
| `0x7004cfe4a0` | `nn::fs::IsDirectoryPath:` reports whether the byte string at `x0` ends with '/' within the `x1`-byte l... | C |
| `0x7004cfe500` | `nn::fs::IsDirectoryPath` overload bounded by `0x300` characters (the FSP path limit) instead of a le... | C |
| `0x7004cfe550` | `nn::fs::CheckUtf8:` walks the string at `x0` with `nn::util::PickOutCharacterFromUtf8String` and Conve... | C |
| `0x7004cfe5c0` | `nn::fs::CheckInvalidCharacter:` returns an fs error code when the character is '/' (`0x7c`), otherwi... | C |
| `0x7004cfe610` | `nn::fs::CheckInvalidBackslash:` scans `x1` for a backslash, writing a flag byte at `x0` and returning... | C |
| `0x7004cfe670` | `nn::fs::CheckEntryNameBytes:` validates the entry-name bytes at `x0` against the limit `x1`, returning... | C |
| `0x7004cfe6d0` | `nn::fs::IsSubPath:` compares two paths, using repeated `nn::fs::IsUncPath` calls for the prefix, and... | C |
| `0x7004cfe7e4` | `nn::fs::SaveDataAttribute` init: rejects type byte `x2` above 5 or `x7` above 1, else zeroes +`0x34`/+0x... | C |
| `0x7004cfe834` | `nn::fs::SaveDataAttribute` setter: type `x2` to +`0x20`, `x1`/`x3` to +0x0, 16-bit `x6` to +`0x22`, `x4`/`x5` to +... | C |
| `0x7004cfe87c` | `nn::fs::SaveDataAttribute` variant: same field writes as its sibling but clears the 8-byte slots a... | C |
| `0x7004cfe8bc` | `nn::fs::SaveDataCreationInfo` init: rejects a negative size (sign of `x1`/`x2`), validates class byte... | C |
| `0x7004cfe914` | `nn::fs::SaveDataCreationInfo2` constructor: reads stack args +`0x60`/+`0x68`, memsets and copies the s... | C |
| `0x7004cfea40` | checks the creation-info flag bytes at +`0x6e`, +`0x6f`, +`0x71` and +`0x72` of `x8`, returning 0 or 1 | I |
| `0x7004cfec10` | `nn::fs::SaveDataFilter` compare: splits `x1`'s +0x8 into flag bytes `x11`/`x13` against the attribute at... | C |
| `0x7004cfed9c` | second `nn::fs::SaveDataFilter` comparison: same field split into `x12`/`x13`, returning the `0xe202`-bas... | C |
| `0x7004cfef30` | `nn::fs::IsWindowsDrive:` returns 1 when `x0` holds a letter A-Z or a-z followed by ':' (`0x3a`) | C |
| `0x7004cfef60` | `nn::fs::IsWindowsDriveRootPath:` fetches the path with `nn::fs::Path` then checks drive letter, ':'... | C |
| `0x7004cfefc0` | `nn::fs::IsUncPath:` returns 1 when the path starts with a doubled separator (`0x5c` or `0x2f` pair) | C |
| `0x7004cff010` | `nn::fs::IsUncPath` overload: with flag `x1` set it also accepts a leading '/' pair, returning 1 on a... | C |
| `0x7004cff060` | `nn::fs::GetUncPathPrefixLength:` scans from `x0` counting bytes up to NUL, splitting on `0x2f`/`0x5c`, a... | C |
| `0x7004cff0c0` | `nn::fs::IsDosDevicePath:` matches the `0x5c` `0x5c` `0x3f` prefix in the string at `x0` | C |
| `0x7004cff110` | constant stub: `nn::fs::GetDosDevicePathPrefixLength` returns 4, with two unreachable trap sites in... | C |
| `0x7004cff120` | `nn::fs::IsWindowsPath:` returns nonzero for a drive-letter path (letter plus ':') or another Windo... | C |
| `0x7004cff1c0` | `nn::fs::GetWindowsSkipLength:` measures the leading bytes to skip for a DOS-device or drive prefix... | C |
| `0x7004cff2b0` | `nn::fs::CheckCharacterCountForWindows:` walks the path's UTF-8 characters with `nn::util` helpers an... | C |
| `0x7004cff5b0` | `nn::fs::OpenSaveDataMover:` opens a save-data mover through `nn::fs::detail`, reporting failures und... | C |
| `0x7004cff6d4` | `nn::fs::SizeCalculatorForSaveDataMover:` adds `x9` to [`x1`+`0x30`], masks the low bits, adds the runnin... | C |
| `0x7004cff6f4` | `nn::fs::SizeCalculatorForSaveDataMover` getter: returns the total at `x0`+0x0 plus a `0x100000` allowance | C |
| `0x7004cff700` | queries free space through `nn::fs::detail`, logging failures under the tag "GetFreeSpaceSize" and... | C |
| `0x7004cff7b4` | destructor thunk: stores the table at `x8`+`0xe70` into `x0`+0x0 and dispatches slot +0x8 of the object... | I |
| `0x7004cff7d8` | deleting destructor: installs the table at `x8`+`0xe70`, dispatches the virtual at +0x8, then tail-ca... | C |
| `0x7004cff81c` | forwards to virtual slot +`0x20` of the object at `x0`+0x8 and reports the status under the tag "Regi... | C |
| `0x7004cff8a0` | calls virtual slot +`0x28` (tag "Process") on the object at `x0`+0x8 and wraps the result with the nn... | C |
| `0x7004cff924` | calls virtual slot +`0x30` (tag "Cancel") on the object at `x0`+0x8 and logs failures through `nn::fs:`... | C |
| `0x7004cff9a8` | `nn::fs::SaveDataTransferManager` constructor: clears +0x0 and obtains the interface via vtable slo... | C |
| `0x7004cffa38` | `nn::fs::SaveDataTransferManager::GetChallenge:` passes `x1`/`x2` to virtual slot +`0x20` and logs the re... | C |
| `0x7004cffac4` | `nn::fs::SaveDataTransferManager::SetToken:` passes `x1`/`x2` to virtual slot +`0x28` and logs the status | C |
| `0x7004cffb50` | `nn::fs::SaveDataTransferManager::OpenSaveDataExporter:` calls virtual slot +`0x30` then builds an nn... | C |
| `0x7004cffc68` | `nn::fs::SaveDataTransferManager::OpenSaveDataImporter:` builds an `nn::fs::SaveDataImporter` from th... | C |
| `0x7004cffdd4` | `nn::fs::SaveDataTransferSizeCalculator::QuerySaveDataExportSize:` converts the description via nn:... | C |
| `0x7004cffeb0` | computes a transfer size: [`x0`+`0x30`] plus a flag-dependent constant (`0x4060` with `0x40000`), then 0x... | I |
| `0x7004cffee0` | QuerySaveDataExportSize with a caller buffer: zeroes `x22`, null-checks `x2` and forwards to `f_7004cf`... | C |
| `0x7004cffff0` | sums the per-chunk sizes of `x1` entries based at `x8`+`0x30`, each plus `0x1c000`, returning 0 when the... | I |

</details>
<details>
<summary><code>0x7004d00000</code> – <code>0x7004d3ffff</code> · 1,294 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004d00044` | queries free space for the size calculator via `nn::fs::detail` with the tag "GetFreeSpaceSize" and... | C |
| `0x7004d000f8` | `nn::fs::SaveDataExporter` move-constructor: steals the interface from `x1` (clearing `x1`+0x0), dispat... | C |
| `0x7004d0016c` | returns this+0x8, the address of the interface sub-object inside the exporter | I |
| `0x7004d00174` | `nn::fs::SaveDataExporter::PullInitialData:` passes `x1`/`x2` to virtual slot +`0x38` and reports the status | C |
| `0x7004d00200` | `nn::fs::SaveDataExporter::Pull:` calls virtual slot +`0x30` with a size out-parameter at `x29`+`0x18` an... | C |
| `0x7004d002ac` | `nn::fs::SaveDataExporter::GetRestSize:` queries virtual slot +`0x28` and moves the importer out thro... | C |
| `0x7004d00318` | `nn::fs::SaveDataImporter` move-constructor: steals `x1`+0x0 into `x0`+0x0, dispatches virtual +`0x20`, t... | C |
| `0x7004d0038c` | `nn::fs::SaveDataImporter::Finalize:` calls virtual slot +`0x38` and logs the status | C |
| `0x7004d00410` | returns this+0x8, the address of the importer's interface sub-object | I |
| `0x7004d00418` | `nn::fs::SaveDataImporter::Push:` stores `x1`/`x2` in the argument block and calls virtual slot +`0x30` | C |
| `0x7004d004a4` | `nn::fs::SaveDataImporter::GetRestSize:` queries virtual slot +`0x28` then builds a repair transfer m... | C |
| `0x7004d00510` | `nn::fs::SaveDataTransferManagerForRepair` constructor: clears +0x0 and creates the interface throu... | C |
| `0x7004d005a0` | repair manager OpenSaveDataExporter: calls virtual slot +`0x20` with a description at `x29`+`0x18`, the... | C |
| `0x7004d006d4` | repair manager OpenSaveDataImporter: passes a `0x2000`-byte block and context, then chains `f_7004d0`... | C |
| `0x7004d00814` | allocates a `0x1fd0`-byte object, memsets `0x1fc8` bytes and copies the save attribute under the tag... | C |
| `0x7004d00984` | vtable-slot-0 destructor thunk of the class at `0x700573fef0`: stores `x8`+`0xf90`+`0x10` and dispatches... | I |
| `0x7004d009ac` | deleting destructor for the same object: installs `x8`+`0xf90`+`0x10`, dispatches virtual +0x8, then ca... | C |
| `0x7004d009f4` | vtable slot 2: SetDivisionCount forwards `x0`/`x1` to virtual slot +`0x20` of the object at `x0`+0x8 and... | C |
| `0x7004d00a78` | vtable slot 3: OpenSaveDataDiffChunkIterator calls virtual +`0x30` with a context at `x29`+`0x18`, then... | C |
| `0x7004d00bac` | vtable slot 4: OpenSaveDataChunkExporter passes an id masked to 16 bits and the context, then cha... | C |
| `0x7004d00ce4` | vtable slot 5: GetKeySeed zeroes two stack buffers, passes a `0x20` size and the count at `x29`+`0x1c`,... | C |
| `0x7004d00db8` | vtable slot 6: GetInitialDataMac zeroes a stack buffer and calls virtual slot +`0x50` to fetch the MAC | C |
| `0x7004d00e5c` | vtable slot 7: GetInitialDataMacKeyGeneration zeroes the 32-bit out at `x29`+`0x1c` and calls virtual... | C |
| `0x7004d00ef4` | vtable slot 8: FinalizeExport forwards to virtual slot +`0x58` and logs the status through `nn::fs::`... | C |
| `0x7004d00f78` | vtable slot 9: CancelExport forwards to virtual slot +`0x40` and logs the status | C |
| `0x7004d00ffc` | vtable slot 10: SuspendExport passes `x1` plus an `0x4000` size word to virtual slot +`0x48` | C |
| `0x7004d0108c` | vtable slot 11: GetImportInitialDataAad zeroes two 16-byte stack blocks and calls virtual slot +`0x70` | C |
| `0x7004d0113c` | vtable slot 12: SetExportInitialDataAad forwards `x1` to virtual slot +`0x78` and logs the status | C |
| `0x7004d011c0` | vtable slot 13: GetSaveDataCommitId memsets `0x200` bytes then queries the commit id through the vi... | C |
| `0x7004d01270` | vtable slot 14: GetSaveDataTimeStamp memsets `0x200` bytes then fills the timestamp through the vir... | C |
| `0x7004d01320` | vtable slot 15: GetReportInfo forwards to virtual slot +`0x80` and logs the result | C |
| `0x7004d013a4` | destructor thunk for vtable `0x700573ffc8`: stores `x8`+`0xfa0`+`0x10` in `x0`+0x0 and dispatches the virtu... | I |
| `0x7004d013cc` | deleting destructor of the iterator class: installs `x8`+`0xfa0`+`0x10`, dispatches, then tail-calls nn... | C |
| `0x7004d01414` | iterator vtable slot 2: GetId zeroes the 32-bit out at `x29`-0x4 and asks virtual slot +`0x30` for th... | C |
| `0x7004d01480` | iterator vtable slot 3: Next advances via virtual slot +`0x20` and tail-calls the IsEnd wrapper f_7... | C |
| `0x7004d014e0` | iterator vtable slot 4: IsEnd zeroes the bool at `x29`-0x4, calls virtual slot +`0x28`, then chains f... | C |
| `0x7004d0154c` | destructor thunk for vtable `0x7005740048`: stores `x8`+`0xfa8`+`0x10` and jumps through the object's vir... | I |
| `0x7004d01574` | deleting destructor for the reader class at vtable `0x7005740048`: installs `x8`+`0xfa8`+`0x10` and calls... | C |
| `0x7004d015bc` | reader vtable slot 2: Pull clears the size out-parameter at `x29`+`0x18` and passes `x2`/`x3` to virtual... | C |
| `0x7004d01668` | reader vtable slot 3: GetRestRawDataSize calls virtual slot +`0x28` for the size and tail-calls f_7... | C |
| `0x7004d016d4` | destructor thunk for vtable `0x70057400c0`: stores `x8`+`0xf98`+`0x10` in `x0`+0x0 and dispatches the virtu... | I |
| `0x7004d016fc` | deleting destructor of the chunk-reader class: installs `x8`+`0xf98`+`0x10`, then calls `nn::fs::detail`... | C |
| `0x7004d01744` | chunk-reader slot 2: OpenSaveDataDiffChunkIterator calls virtual +`0x28` with a context, then chain... | C |
| `0x7004d01878` | chunk-reader slot 3: InitializeImport forwards to virtual slot +`0x30` and logs the status via nn::... | C |
| `0x7004d018fc` | chunk-reader slot 4: FinalizeImport calls virtual slot +`0x38` and reports the result | C |
| `0x7004d01980` | chunk-reader slot 5: FinalizeImportWithoutSwap forwards to virtual slot +`0x58`, logging the status | C |
| `0x7004d01a04` | chunk-reader slot 6: CancelImport calls virtual slot +`0x40` and logs the status | C |
| `0x7004d01a88` | chunk-reader slot 7: GetImportContext passes `x1` with a `0x4000` size word to virtual slot +`0x48` | C |
| `0x7004d01b18` | chunk-reader slot 8: SuspendImport forwards to virtual slot +`0x50` and logs the status | C |
| `0x7004d01b9c` | chunk-reader slot 9: OpenSaveDataChunkImporter masks the id to 16 bits and chains `f_7004d01cd4` | C |
| `0x7004d01cd4` | chunk-reader slot 10: GetImportInitialDataAad zeroes two 16-byte blocks and calls virtual slot +`0x68` | C |
| `0x7004d01d84` | chunk-reader slot 11: GetSaveDataCommitId memsets `0x200` bytes at `x20` then queries the commit id | C |
| `0x7004d01e34` | chunk-reader slot 12: GetSaveDataTimeStamp memsets `0x200` bytes then fills the timestamp structure | C |
| `0x7004d01ee4` | chunk-reader slot 13: GetReportInfo forwards to virtual slot +`0x70` and logs via `nn::fs::detail` | C |
| `0x7004d01f68` | destructor thunk for vtable `0x7005740188`: stores `x8`+`0xfb0`+`0x10` and dispatches the virtual at +0x8 | I |
| `0x7004d01f90` | deleting destructor at vtable `0x7005740188`: installs `x8`+`0xfb0`+`0x10` then calls `nn::fs::detail` with... | C |
| `0x7004d01fd8` | writer vtable slot 2: Push passes `x1`/`x2` to virtual slot +`0x20` of the object at `x0`+0x8 | C |
| `0x7004d02064` | `nn::fs::SaveDataTransferManagerForSaveDataRepair` constructor: clears +0x0 and fetches the interfa... | C |
| `0x7004d020f4` | save-data-repair manager GetChallenge: passes `x1` plus a `0x10` size word to virtual slot +`0x20` | C |
| `0x7004d02184` | save-data-repair manager SetKeyPackage: passes `x1` plus an `0x280` size word to virtual slot +`0x28` | C |
| `0x7004d02214` | save-data-repair manager OpenSaveDataExporterAndGetEncryptedKey: passes an `0x100`-byte key buffer,... | C |
| `0x7004d02398` | save-data-repair manager PrepareOpenSaveDataImporter: zeroes four 16-byte stack blocks, memcpys t... | C |
| `0x7004d0248c` | repair-manager OpenSaveDataImporter overload: passes an `0x2000`-byte description, then chains f_70... | C |
| `0x7004d025d4` | second repair-manager OpenSaveDataImporter overload with the same `0x2000`-byte description, tail-c... | C |
| `0x7004d02714` | OpenDeviceSaveDataImporter: adds `0xc68` to `x4` to pick the device-save description and passes an 0x... | C |
| `0x7004d02868` | OpenDeviceSaveDataImporter variant: takes the description from `x3` (`x4` = `x3`) with the same `0x2000`... | C |
| `0x7004d029b4` | OpenSaveDataExporterWithKey: passes an `0x10`-byte key block to the virtual and chains `f_7004d02af4` | C |
| `0x7004d02af4` | OpenSaveDataImporterWithKey: passes a `0x10`-byte key, an `0x2000` description and the byte flag `x5` t... | C |
| `0x7004d02c44` | OpenSaveDataExporterWithKey overload with an `0x20`-byte key block, chaining `f_7004d02d84` | C |
| `0x7004d02d84` | OpenSaveDataImporterWithKey overload: `0x20`-byte key plus an `0x2000` description, then the Version2... | C |
| `0x7004d02ed4` | `nn::fs::SaveDataTransferManagerVersion2` constructor: clears +0x0 and creates the interface throug... | C |
| `0x7004d02f64` | Version2 manager SetMode: forwards to virtual slot +`0x28` and logs the status via `nn::fs::detail` | C |
| `0x7004d02fe8` | Version2 manager SetAttribute: forwards `x1` to virtual slot +`0x30` and logs failures | C |
| `0x7004d0306c` | Version2 manager GetChallenge: passes `x1` plus a `0x10` size word to virtual slot +`0x20` | C |
| `0x7004d030fc` | Version2 manager SetKeySeedPackage: passes `x1` plus an `0x200` size word to virtual slot +`0x38` | C |
| `0x7004d0318c` | Version2 manager OpenSaveDataFullExporter: calls virtual slot +`0x40` with a description at `x29`+0x1... | C |
| `0x7004d032c0` | Version2 manager OpenSaveDataDiffExporter: passes an `0x2000`-byte diff description and chains f_70... | C |
| `0x7004d03400` | Version2 manager OpenSaveDataExporterByContext: passes an `0x4000`-byte context block and chains f_... | C |
| `0x7004d03540` | Version2 manager OpenSaveDataImporterImpl: memsets `0x200` bytes and tail-calls `f_7004d036bc` with `x6` | C |
| `0x7004d036bc` | argument shuffler for the Version2 importer: moves `x3` to `x6`, adds `0xc78` to `x4`, zeroes `x3`/`x5`, tail... | C |
| `0x7004d036d4` | Version2 manager OpenSaveDataImporterByContext: passes an `0x4000`-byte context to the virtual and... | C |
| `0x7004d03814` | builds an `nn::fs::SaveDataAttribute` of type 1 from the context at `x1`, then chains `f_7004d0389c` | C |
| `0x7004d0389c` | same attribute builder with type 3: zeroes `x3`-`x7`, calls `nn::fs::SaveDataAttribute`, then chains f_... | C |
| `0x7004d03924` | Version2 manager CancelSuspendingImport: forwards to virtual slot +`0x68` and logs the status | C |
| `0x7004d039a8` | second CancelSuspendingImport entry: dispatches virtual slot +`0x70` instead of +`0x68` | C |
| `0x7004d03a2c` | Version2 manager SwapSecondary: reads the optional 8-byte value at `x2`+0x8 (null when the byte at... | C |
| `0x7004d03ad0` | `nn::fs::detail` factory helper: creates an object with `f_7005233b10`, calls a virtual, and builds e... | C |
| `0x7004d03bc0` | `nn::fs::OpenSaveDataTransferProhibiterForCloudBackUp:` calls `f_7005234bf0` and reports failure thro... | C |
| `0x7004d03c40` | cloud-backup prohibiter overload: rejects a count below 1, then builds the owner-id list through... | C |
| `0x7004d03cf0` | `nn::fs::GetCountOfApplicationAccessibleSaveDataOwnerId:` queries the count via `f_7005233b10` and th... | C |
| `0x7004d03dc0` | `nn::fs::GetOccupiedWorkSpaceSizeForCloudBackUp:` builds an `nn::fs::SaveDataFilter` on the stack and... | C |
| `0x7004d03fa0` | guarded accessor: one-time-initialises the lock at +`0xa00`, then holds `nn::os::AcquireReadLock` whi... | C |
| `0x7004d04040` | guarded accessor variant: same read-lock pattern with an extra saved register `x21` passed to f_700... | C |
| `0x7004d04130` | guarded write-side accessor: initialises the lock once then calls `f_7004c005c0` under `nn::os::Acqu`... | C |
| `0x7004d041e0` | `nn::fs::EnableGlobalFileDataCache:` checks availability, times with `nn::os::GetSystemTick`, applies... | C |
| `0x7004d042c0` | `nn::fs::DisableGlobalFileDataCache:` disables the cache through `f_7004d04630`, timing both sides wi... | C |
| `0x7004d04360` | `nn::fs::EnableDefaultGlobalFileDataCache:` calls `f_7004d04700` with flag `x2` = 1, then logs through... | C |
| `0x7004d043d0` | formats the default cache size with `nn::util::SNPrintf` into the FS_ACCESS line, under the cache r... | C |
| `0x7004d04490` | `nn::fs::IsDefaultGlobalFileDataCacheEnabled:` lazily inits the lock, reads the flag under `nn::os::`... | C |
| `0x7004d04540` | `nn::fs::EnableGlobalFileDataCache` overload with explicit size: saves `x2`/`x3`, checks availability,... | C |
| `0x7004d0461c` | tail-calls `nn::os::FinalizeReaderWriterLock` on the lock at `x0`+0x8 | C |
| `0x7004d04630` | write-locked accessor used by DisableGlobalFileDataCache: owns `nn::os::AcquireWriteLock` and calls... | C |
| `0x7004d04700` | shared enable worker: under the write lock creates and finalises the `nn::fs::RomFsFileDataCache` o... | C |
| `0x7004d048a8` | cache-object initialiser: self-links the head at +`0x38`, zeroes +`0x20`/+`0x28`, inits the light event... | C |
| `0x7004d04900` | tears the cache object down: `f_7005234c30`, then `nn::os::FinalizeReaderWriterLock` at +`0x78` and Fin... | C |
| `0x7004d04930` | frees the object's list nodes between +`0x58` and +`0x60`, then calls `f_7004d05120` when [`x0`+0x0] is n... | I |
| `0x7004d04a50` | hash-table insert path for the file cache: gated by `nn::diag::detail`, picks a bucket via `f_7004d0`... | C |
| `0x7004d04db8` | maps a byte count `x2` to a bucket index: special-cases `0xa8` and a rotated `0x219` form, storing the... | I |
| `0x7004d04e9c` | constant stub returning `0x48`: an eight-byte body reporting a 72-byte size | I |
| `0x7004d04ea4` | constant stub returning `0x60` (a 96-byte size), the sibling of the `0x48` stub at `0x7004d04e9c` | I |
| `0x7004d04eac` | pushes a `0x30`-byte free node onto the list at `x0`+`0x10` (self-linked pointers at +`0x18`/+`0x28`/+`0x38`)... | C |
| `0x7004d04f30` | picks a power-of-two bucket: tests `x20` against `x20`-1 behind an `nn::diag::detail` gate, then calls... | C |
| `0x7004d0506c` | dispatches on size class `x1` (2 or 3): class 3 pops a node and its table at +`0xfc8`; anything else... | C |
| `0x7004d05120` | unlinks every node of the list anchored at `x0`+`0x20` (relinking the `x11`/`x10` pairs) and clears +0x8/... | I |
| `0x7004d05220` | looks up a cached file block: takes the read lock, scans the tree via `f_7005234c70`/`f_7005234c80` u... | C |
| `0x7004d055d0` | fills a cache entry from a requested range: validates the length at `x3`+0x8, memcpys the data and... | C |
| `0x7004d0573c` | range-overlap test: compares the begin/end pair at `x1` with the pair at `x2` and returns 1 when the... | I |
| `0x7004d057e0` | upgrades from the read lock to the cache write lock, updates the tree via `f_7005234c70`/`f_7005234c`... | C |
| `0x7004d05b10` | write-locked eviction: under `nn::os::AcquireWriteLock` it walks the list at `x21`+`0x10` calling f_700... | C |
| `0x7004d05c40` | large cache lookup and refill: dispatches through a table at `LD64[x1+0x0]`+`0x30` inside the write l... | C |
| `0x7004d06704` | validates a block size: rejects `x3` above the byte count at +0x8 shifted left 14 or an empty reque... | I |
| `0x7004d06750` | recomputes the cached byte count: subtracts the base at `x0`+0x0 from `x1` and stores the result (rot... | I |
| `0x7004d06850` | copies a byte range into its buffer and signals `nn::os::SignalLightEvent` when the range completes... | C |
| `0x7004d06a00` | synchronous cache fill: releases the write lock, waits on `nn::os::WaitLightEvent` for the loader,... | C |
| `0x7004d06c80` | wait-for-fill on another range: releases the write lock, waits on the light event, re-acquires an... | C |
| `0x7004d07330` | converts the absolute address `x1` into a cache-relative offset (`x1` - [`x0`+0x0], rotated by 14) and... | I |
| `0x7004d07520` | inserts node `x2` into the ordered list at `x1`: walks while the priority at +`0x10` is smaller, then r... | I |
| `0x7004d07588` | returns [`x0`+0x0] plus the sign-extended 32-bit `x1` scaled by `0x4000`, an address-to-block-offset co... | I |
| `0x7004d075a0` | walks the linked list anchored at `x0`+`0x58` and returns the 32-bit field at +`0x20` of the best match | I |
| `0x7004d07600` | searches the same +`0x58` list with 120 elided ops, then tail-calls `f_7005234d20` with the found val... | I |
| `0x7004d077e4` | returns the pointer at +0x8 advanced by `x1` 16-byte elements | I |
| `0x7004d077f0` | turns key `x1` into a table index: difference from the base at +0x0, rotate 14, masked with `0x3ffff`... | I |
| `0x7004d07800` | walks the list at `x0`+`0x58`, then stores 0 to `x1` and the +`0x20` field to `x2` | I |
| `0x7004d07880` | large `nn::fs` detail helper: spills `x19`-`x28`, calls memcpy and runs ~400 elided ops taking `x2`/`x3` | I |
| `0x7004d07eb4` | prepares a `0x4000`-byte copy between the buffers at `x1` and `x2` with memcpy and stores the cursor at... | I |
| `0x7004d07f38` | maps the key at `x1`+0x0 to a 16-byte element of the table at +0x0 (rotate 14 of the difference, ma... | I |
| `0x7004d07f50` | indexes key `x1` against the count at +0x8 (rotate 4, mask `0xfffffffffffffff`) | I |
| `0x7004d07f60` | deleting destructor for vtable `0x70057401f8` slot 1: tail-calls operator delete | C |
| `0x7004d07f64` | stores `x1` into +`0x10` (vtable `0x70057401f8` slot 2 setter) | I |
| `0x7004d07f6c` | empty function, 5 lines: vtable `0x70057401f8` slot 3 body holds no operations | I |
| `0x7004d07f70` | takes the mutex at `x0`+0x8, walks the container at +`0x28` through `f_7005231c90`/cb0 and releases it | I |
| `0x7004d0810c` | locks the mutex at `x0`+0x8, adds the two words at +0x0 and stores the sum at +`0x20`, then unlocks | I |
| `0x7004d08150` | deleting destructor, vtable `0x7005740260` slot 1: tail-calls operator delete | C |
| `0x7004d08154` | stores `x1` into +`0x10` (vtable `0x7005740260` slot 2 setter) | I |
| `0x7004d0815c` | locks `x0`+0x8, walks the container comparing the +`0x20` word, then tail-calls `f_7004d082f8` | I |
| `0x7004d082f8` | empty function, 5 lines: vtable `0x7005740260` slot 5, reached only from `0x7004d0815c` | I |
| `0x7004d082fc` | empty function, 5 lines: vtable `0x70057401f8` slot 0 stub with no operations | I |
| `0x7004d08300` | deleting destructor, vtable `0x70057402b8` slot 1: tail-calls operator delete | C |
| `0x7004d08304` | empty function, 5 lines: vtable `0x70057402b8` slot 2 body | I |
| `0x7004d08308` | returns zero in both `x0` and `x1` (const vtable `0x70057402b8` slot 4) | I |
| `0x7004d08314` | empty function, 5 lines: vtable `0x70057402b8` slot 5 body | I |
| `0x7004d08318` | installs the pointer +`0xfb8`+`0x10` at `x0` and tail-calls `f_7004d05120` (vtable `0x7005740310` slot 0) | I |
| `0x7004d0832c` | sets the object pointer from +`0xfb8`+`0x10`, calls `f_7004d05120` and then operator delete | I |
| `0x7004d08360` | unlinks the node at `x0`+`0x38` from its intrusive list and repairs the neighbours' links (vtable slo... | I |
| `0x7004d083fc` | splices node `x1` into the intrusive list anchored at `x0`+`0x20` and stores it at +`0x28` | I |
| `0x7004d08444` | walks the tree rooted at +`0x20` re-linking nodes and returns the +`0x30` pointer | I |
| `0x7004d084f0` | installs +`0xfc0`+`0x10` as the object pointer and tail-calls `f_7004d05120` | I |
| `0x7004d08504` | sets the object pointer from +`0xfc0`+`0x10`, calls `f_7004d05120` and tail-calls operator delete | I |
| `0x7004d08538` | unlinks the node at `x0`+`0x38` and relinks both neighbours using the index in `x10` (vtable `0x70057403`... | I |
| `0x7004d085d8` | clears the 32-bit field at `x1`+`0x38` (vtable `0x7005740370` slot 3) | I |
| `0x7004d085e0` | inserts nodes ordered by the 32-bit key at +`0x38` into the list at `x0`+`0x20` and returns the +`0x30` p... | I |
| `0x7004d086f8` | `nn::fs` detail constructor: makes the list head at +0x0 point at itself and initialises the reader... | C |
| `0x7004d08730` | computes a djb2-style 32-bit string hash (seed `0x1505`, times 33 per byte) into +0x0 and returns 0 | I |
| `0x7004d08790` | write-locks the reader-writer lock at `x0`+`0x10`, destroys each `0x88`-byte entry and finalises the lock | C |
| `0x7004d08840` | read-locks `x0`+`0x10`, probes with TryAcquireReadLock, memcpy's the entry out and releases; builds c... | I |
| `0x7004d08a30` | insert path: takes the write lock, memcpy's the new entry, calls `f_7005234d80` and releases the lo... | I |
| `0x7004d08c54` | stores the lock address `x0`+`0x10` at `x8`+0x0 and tail-calls `nn::os::AcquireWriteLock` | I |
| `0x7004d08c60` | write-locks `x0`+`0x10` and scans the list for a key matching `LD32[x2]`, returning 0 or 1 | I |
| `0x7004d08d20` | write-locks the lock at `x0`+`0x10` and walks the node list from +0x8, returning a value from the walk | I |
| `0x7004d08de0` | write-locks `x0`+`0x10` and frees each `0x88`-stride node through `f_70052331f0`, then finalises the lock | I |
| `0x7004d08ea0` | write-locked path search: compares each stored `nn::fs::Path` with strcmp and returns the matching... | C |
| `0x7004d08fc0` | unlocked path search over the list, comparing `nn::fs::Path` entries with strcmp | C |
| `0x7004d090a0` | write-locked lookup: builds an `nn::fs::Path`, strcmp's it against each node and releases the write... | C |
| `0x7004d09190` | read-locked lookup: builds an `nn::fs::Path`, strcmp's it against each node and releases the read lock | C |
| `0x7004d0927c` | stores `x8` into the field at +`0x40` | I |
| `0x7004d0928c` | stores `x1` into +`0x40`, with three unreachable trap sites in the body | I |
| `0x7004d092a0` | one-time init: under `__cxa_guard_acquire` builds an `nn::fs::Path` and calls `f_7004c005c0` on the +0x... | C |
| `0x7004d09340` | returns early when the guarded flag at +`0xa48` is set, otherwise runs the init and `__cxa_guard_rel`... | C |
| `0x7004d093b0` | one-time init that stores `x9` to the global +`0xa90` under `__cxa_guard_acquire`/release | C |
| `0x7004d09430` | one-time init storing the new object `x0` to +`0xa90` and returning it, guarded by the byte at +`0xa48` | I |
| `0x7004d094d0` | takes the write lock, lazily initialises the +`0xa48` global and calls `f_7004c005c0` on the +`0xa60` o... | I |
| `0x7004d09560` | lazily initialises the +`0xa48` global, then tail-calls `f_7005234da0` on the object at +`0xa50` | I |
| `0x7004d09600` | one-time init that forwards `x2`/`x3` to `f_7005234d80` against the singleton, with three trap sites | I |
| `0x7004d096c0` | lazily initialises then builds an `nn::fs::Path` and calls `f_7005234db0`, with one indirect call | I |
| `0x7004d097e0` | one-time init around an `nn::fs::Path` and `f_7005234dd0`, guarded by the byte at +`0xa48` | I |
| `0x7004d09910` | lazily initialises the singleton and calls `f_7005234d50` with six arguments taken from `x29`+`0x60` an... | I |
| `0x7004d09a50` | one-time init then calls `f_7005234d70` with six arguments, `x27` and `x23` passed as `x2` and `x5` | I |
| `0x7004d09b90` | `nn::fs::EnableIndividualFileDataCache:` logs the path with buffer and file size, then enables per-... | C |
| `0x7004d09d60` | `nn::fs::DisableIndividualFileDataCache:` turns per-file data caching off for the given path | C |
| `0x7004d09ec8` | shared cache bookkeeping behind Enable/DisableIndividualFileDataCache: sets up the map and its re... | I |
| `0x7004d0a210` | removes one path from the file-data cache under the write lock; called from DisableIndividualFile... | I |
| `0x7004d0a420` | `nn::fs::RomFsFileDataCache` helper: writes the pointer from +`0xfe8`+`0x10` and a zero as a two-word r... | C |
| `0x7004d0a434` | RomFsFileDataCache teardown: releases the object at +0x8 through `f_7005234d40` and clears the slot | C |
| `0x7004d0a470` | RomFsFileDataCache deleting destructor: calls `f_7005234df0` then tail-calls operator delete | C |
| `0x7004d0a494` | RomFs cache allocator: rounds `x1` up to 8 bytes, adds `0xa8` and prepares a node for `x1`+`x2` bytes | I |
| `0x7004d0a560` | second half of the RomFs cache allocator: aligns `x1`, adds `0xa8`, checks the `x1`+`x2` bound and tail-c... | I |
| `0x7004d0a610` | releases the RomFs cache node at +0x8 via `f_7005234d40` and zeroes the pointer | I |
| `0x7004d0a63c` | RomFs cache request: calls `f_7005234860`/4850/4870 around `f_7005234c60` and builds result `0x177a02` | I |
| `0x7004d0a734` | tail-calls `f_7005234ca0` on the object pointer at +0x8 | I |
| `0x7004d0a73c` | null-checked virtual thunk: dispatches vtable slot +0x8 of the object at +0x0 | I |
| `0x7004d0a760` | `nn::htc::Initialize:` bumps the +`0xa98` refcount under the +`0x8b0` mutex and calls `f_7005234e10` on t... | C |
| `0x7004d0a7c0` | `nn::htc::detail` reference grab: increments the +`0xa98` count under the mutex and calls `f_7005234e10` | C |
| `0x7004d0a830` | `nn::htc::Finalize:` decrements the +`0xa98` count and calls `f_7005234e30` on +`0xaa0` when it reaches zero | C |
| `0x7004d0a880` | `nn::htc::GetEnvironmentVariableLength:` strlen of the name, then the length from `f_7005234e40` on t... | C |
| `0x7004d0a970` | `nn::htc::GetEnvironmentVariable:` strlen's the name, then reads the value through `f_7005234e50` und... | C |
| `0x7004d0aa70` | `nn::htc::BindHostConnectionEvent:` locks, gets the handle from `f_7005234e60` and attaches it to the... | C |
| `0x7004d0aaf0` | `nn::htc::BindHostDisconnectionEvent:` locks, gets the handle from `f_7005234e70` and attaches it to... | C |
| `0x7004d0ab70` | `nn::htc::BindHostConnectionEventForSystem:` locks and attaches the handle from `f_7005234e80` to the... | C |
| `0x7004d0abf0` | `nn::htc::BindHostDisconnectionEventForSystem:` locks and attaches the handle from `f_7005234e90` | C |
| `0x7004d0ac70` | `nn::htc::GetBridgeIpAddress:` returns the bridge IP from `f_7005234ea0` under the +`0x8b0` mutex | C |
| `0x7004d0ace0` | `nn::htc::GetBridgeSubnetMask:` returns the subnet mask from `f_7005234eb0` under the mutex | C |
| `0x7004d0ad50` | `nn::htc::GetBridgeMacAddress:` returns the bridge MAC from `f_7005234ec0` under the mutex | C |
| `0x7004d0adc0` | `nn::htc::GetBridgePort:` returns the bridge port from `f_7005234ed0` under the mutex | C |
| `0x7004d0ae30` | `nn::htc::GetBridgeSerialNumber:` returns the serial number from `f_7005234ee0` under the mutex | C |
| `0x7004d0aea0` | `nn::htc::GetBridgeFwVersion:` returns the firmware version from `f_7005234ef0`, or its error code wh... | C |
| `0x7004d0af10` | `nn::htc::SetBridgeIpAddress:` forwards the address to `f_7005234f00` under the mutex and returns its... | C |
| `0x7004d0af80` | `nn::htc::SetBridgeSubnetMask:` forwards the mask to `f_7005234f10` under the mutex | C |
| `0x7004d0aff0` | `nn::htc::SetBridgePort:` forwards the port to `f_7005234f20` under the mutex | C |
| `0x7004d0b060` | `nn::htc::SetUsbDetachedForDebug:` passes the inverted flag (1 & ~`x19`) to `f_7005234f40` under the mutex | C |
| `0x7004d0b0b0` | `nn::htc::GetWorkingDirectoryPathSize:` queries the path size through `f_7005234f50` into a stack int | C |
| `0x7004d0b120` | `nn::htc::GetWorkingDirectoryPath:` copies the working directory through `f_7005234f60` into the call... | C |
| `0x7004d0b190` | `nn::htc::RunOnHost:` strlen's the command, starts it via `f_7005234f70`, waits on a system event and... | C |
| `0x7004d0b290` | `nn::htc::ResetBridgeSettings:` calls `f_7005234fb0` under the mutex and returns result `0x19212` | C |
| `0x7004d0b320` | `nn::htc::UpdateBridge:` sizes and reads the firmware file with `nn::fs::GetFileSize`/ReadFile and fe... | C |
| `0x7004d0b490` | `nn::htc::GetBridgeType:` returns the bridge type from `f_7005234ff0` with two out pointers at `x29`+0x... | C |
| `0x7004d0b520` | vtable `0x700573b000` slot 7: forwards the +`0xaa0` object and a +`0x2b8` argument to `f_7004c005c0` | I |
| `0x7004d0b540` | `nn::htc::GetTargetEnvironmentVariableLength:` resolves the session with `f_7004d0b650`, then queries... | C |
| `0x7004d0b650` | one-time initialiser of the target-environment-variable session through `f_7004d0b8e0`, which opens... | C |
| `0x7004d0b730` | `nn::htc::GetTargetEnvironmentVariable:` resolves the session via `f_7004d0b650` and copies the varia... | C |
| `0x7004d0b860` | `nn::htc::WaitUntilTargetEnvironmentVariableAvailable:` polls `f_7004d0b650`'s session with a 64-bit... | C |
| `0x7004d0b8e0` | opens the `"htc:tenv"` service session through `nn::sf::hipc` and allocates its client from the exp heap | C |
| `0x7004d0bcec` | null-checked virtual thunk dispatching vtable slot +0x8 of the pointer at +0x0 (caller `0x7004d0b8e0`) | I |
| `0x7004d0bd04` | tail-calls `nn::sf::impl` on the sub-object at +`0x28` | C |
| `0x7004d0bd0c` | if the `nn::sf` object at +`0x28` is live, frees the client via `f_7004cc4130` and returns the block to... | C |
| `0x7004d0bd78` | adjustor thunk: returns the object pointer plus `0x20` | I |
| `0x7004d0bd80` | allocates the request with `f_7004d0c024` and sends it via `f_7004d0be2c`, returning `0x160a` on the er... | I |
| `0x7004d0be1c` | adjustor thunk: returns the object pointer plus 0x8 | I |
| `0x7004d0be24` | adjustor thunk: returns the this pointer minus `0x18` | I |
| `0x7004d0be2c` | shared `nn::sf` IPC round trip: builds the cmif message and talks to the service through the hipc h... | C |
| `0x7004d0c024` | allocates the request object from the exp heap under `nn::os::LockMutex` and unlocks before returning | C |
| `0x7004d0c0cc` | tail-calls `nn::sf::impl` on the +`0x28` sub-object (second copy of the `0x7004d0bd04` wrapper) | C |
| `0x7004d0c0d4` | checks the `nn::sf` object at +`0x28`, frees the client with `f_7004cc4130` and the heap block via Free... | C |
| `0x7004d0c140` | adjustor thunk: returns the object pointer plus `0x20` (sibling of `0x7004d0bd78`) | I |
| `0x7004d0c148` | wrapper: moves `x2`'s value to `x3` and forwards `x0`+0x8 with `x5`=0 to `f_7004d0c188` | C |
| `0x7004d0c160` | wrapper: forwards `x0`+0x8 with `x3`=1 to `f_7004d0c3a4` | I |
| `0x7004d0c16c` | wrapper: forwards `x0`+0x8 with `x2`=2 to `f_7004cc64a8` | I |
| `0x7004d0c178` | adjustor thunk: returns the object pointer plus 0x8 | I |
| `0x7004d0c180` | adjustor thunk: returns the this pointer minus `0x18` | I |
| `0x7004d0c188` | IPC request on the `"EESP_E6ObjectE"` service through the `nn::sf::hipc`/cmif helpers (109 elided ops) | C |
| `0x7004d0c3a4` | `nn::sf::hipc`/cmif IPC request wrapper taking a command id in `x3`, with two indirect calls | C |
| `0x7004d0c520` | vtable `0x700573b000` slot 8: creates the `0x1000`-byte exp heap at +`0xab0`+`0x30` and initialises its m... | C |
| `0x7004d0c560` | `nn::htc::ServiceHolder:` opens the session through `nn::sf::hipc` and allocates its client from the... | C |
| `0x7004d0c624` | `nn::htc::ServiceHolder` reset: clears the stored pointer and virtual-dispatches its vtable slot +0x8 | C |
| `0x7004d0c644` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x20` of the object at +0x0 into `x4` | I |
| `0x7004d0c654` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x28` of the object at +0x0 into `x3` | I |
| `0x7004d0c664` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x30` of the object at +0x0 into `x2` | I |
| `0x7004d0c674` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x38` of the object at +0x0 into `x2` | I |
| `0x7004d0c684` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x40` of the object at +0x0 into `x2` | I |
| `0x7004d0c694` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x48` of the object at +0x0 into `x2` | I |
| `0x7004d0c6a4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x50` of the object at +0x0 into `x2` | I |
| `0x7004d0c6b4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x58` of the object at +0x0 into `x2` | I |
| `0x7004d0c6c4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xb0` of the object at +0x0 into `x2` | I |
| `0x7004d0c6d4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xb8` of the object at +0x0 into `x2` | I |
| `0x7004d0c6e4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x60` of the object at +0x0 into `x2` | I |
| `0x7004d0c6f4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x68` of the object at +0x0 into `x2` | I |
| `0x7004d0c704` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x70` of the object at +0x0 into `x2` | I |
| `0x7004d0c714` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x98` of the object at +0x0 into `x2` | I |
| `0x7004d0c724` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xa0` of the object at +0x0 into `x2` | I |
| `0x7004d0c734` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xa8` of the object at +0x0 into `x2` | I |
| `0x7004d0c744` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x78` of the object at +0x0 into `x3` | I |
| `0x7004d0c754` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x80` of the object at +0x0 into `x2` | I |
| `0x7004d0c764` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x88` of the object at +0x0 into `x4` | I |
| `0x7004d0c774` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0x90` of the object at +0x0 into `x3` | I |
| `0x7004d0c784` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xc0` of the object at +0x0 into `x2` | I |
| `0x7004d0c794` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xc8` of the object at +0x0 into `x5` | I |
| `0x7004d0c7a4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xd0` of the object at +0x0 into `x3` | I |
| `0x7004d0c7b4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xd8` of the object at +0x0 into `x2` | I |
| `0x7004d0c7c4` | `nn::htc::ServiceHolder` virtual forwarder: dispatches slot +`0xe0` of the object at +0x0 into `x3` | I |
| `0x7004d0c7d4` | tail-calls `nn::sf::impl` on the sub-object at +`0x18` | C |
| `0x7004d0c7dc` | `nn::sf` driver teardown: checks the object at +`0x18` and calls the hipc close helpers with the hand... | C |
| `0x7004d0c8ac` | adjustor thunk: returns the object pointer plus `0x10` | I |
| `0x7004d0c8b4` | wrapper: forwards the `x2` and `x3` values with `x6`=0 to `f_7004d0ca74` | C |
| `0x7004d0c8d0` | wrapper: forwards `x2`'s value with `x4`=1 to `f_7004d0cc14` | C |
| `0x7004d0c8e4` | wrapper: forwards `x0`+0x8 with `x2`=2 to `f_7004d0cd9c` | I |
| `0x7004d0c8f0` | wrapper: forwards `x0`+0x8 with `x2`=3 to `f_7004d0cd9c` | I |
| `0x7004d0c8fc` | wrapper: forwards `x0`+0x8 with `x2`=4 to `f_7004d0cd9c` | I |
| `0x7004d0c908` | wrapper: forwards `x0`+0x8 with `x2`=5 to `f_7004d0cd9c` | I |
| `0x7004d0c914` | wrapper: passes the value at `x1` with command id 6 to `f_7004c99f74` | I |
| `0x7004d0c928` | wrapper: passes the value at `x1` with command id 7 to `f_7004c99f74` | I |
| `0x7004d0c93c` | wrapper: masks the boolean `x1` and forwards command id 8 to `f_7004d0ceb8` | I |
| `0x7004d0c94c` | wrapper: passes the value at `x1` with command id 9 to `f_7004c99f74` | I |
| `0x7004d0c960` | wrapper: passes the value at `x1` with command id 0xa to `f_7004c99f74` | I |
| `0x7004d0c974` | wrapper: forwards `x2` in `x3` with command id 0xb to `f_7004d0cfac` | I |
| `0x7004d0c990` | wrapper: forwards `x0`+0x8 with command id 0xc to `f_7004d0d12c` | I |
| `0x7004d0c99c` | wrapper: forwards the value at `x3` with command id 0xd to `f_7004d0d228` | I |
| `0x7004d0c9b0` | wrapper: forwards `x2` with command id 0xe to `f_7004d0d3e8` | I |
| `0x7004d0c9c0` | wrapper: forwards the value at `x1` with command id 0xf to `f_7004d0d4ec` | I |
| `0x7004d0c9d4` | wrapper: forwards the value at `x1` with command id `0x10` to `f_7004d0d4ec` | I |
| `0x7004d0c9e8` | wrapper: forwards the value at `x1` with command id `0x11` to `f_7004d0d4ec` | I |
| `0x7004d0c9fc` | wrapper: forwards the value at `x1` with command id `0x12` to `f_7004c99f74` | I |
| `0x7004d0ca10` | wrapper: forwards `x0`+0x8 with command id `0x13` to `f_7004d0d664` | I |
| `0x7004d0ca1c` | wrapper: forwards `x0`+0x8 with command id `0x14` to `f_7004d0d12c` | I |
| `0x7004d0ca28` | wrapper: forwards `x4` with command id `0x15` to `f_7004d0d760` | I |
| `0x7004d0ca38` | wrapper: forwards `x2`'s value with command id `0x16` to `f_7004d0cc14` | I |
| `0x7004d0ca4c` | wrapper: forwards `x0`+0x8 with command id `0x17` to `f_7004d0d12c` | I |
| `0x7004d0ca58` | wrapper: forwards `x0`+0x8 with command id `0x18` to `f_7004d0d880` | I |
| `0x7004d0ca64` | adjustor thunk: returns the object pointer plus 0x8 | I |
| `0x7004d0ca6c` | adjustor thunk: returns the this pointer minus 0x8 | I |
| `0x7004d0ca74` | IPC request on `"EESP_E6ObjectE"` with the extra argument in `x6`, message block at +`0xbec` | C |
| `0x7004d0cc14` | IPC request on `"EESP_E6ObjectE"` using the message block at +`0xc24` (two callers) | C |
| `0x7004d0cd9c` | shared `nn::sf::hipc` request packing command word `0x800000006`, closing the handle on the error pat... | C |
| `0x7004d0ceb8` | shared `nn::sf::hipc` request packing command word `0x900000006` (50 callers) | C |
| `0x7004d0cfac` | IPC request on `"EESP_E6ObjectE"` using the message block at +`0xc08` with the argument in `x4` | C |
| `0x7004d0d12c` | shared `nn::sf::hipc` request packing command word `0x800000006` (53 callers) | C |
| `0x7004d0d228` | IPC request on `"EESP_E6ObjectE"` using the block at +`0xc24` with the extra argument from `x5` | C |
| `0x7004d0d3e8` | shared `nn::sf::hipc` request packing command word `0x900000006` for the command in `x3` (6 callers) | C |
| `0x7004d0d4ec` | IPC request on `"EESP_E6ObjectE"` using the block at +`0xc24`, shared by commands 0xf to `0x11` (24 cal... | C |
| `0x7004d0d664` | shared `nn::sf::hipc` request packing command word `0x800000006` (20 callers) | C |
| `0x7004d0d760` | `nn::sf::hipc` request with two extra arguments, `x4` and `x5`, and the command in `x5` (2 callers) | C |
| `0x7004d0d880` | shared `nn::sf::hipc` request packing command word `0x800000006` with the argument in `x3` (5 callers) | C |
| `0x7004d0d990` | vtable `0x700573b000` slot 9: creates the `0x4000`-byte exp heap at +`0xc40`+`0x30` with flag 4 and initi... | C |
| `0x7004d0d9d0` | nnosGetDefaultUserExceptionStackForApplication: returns 0, i.e. no alternate exception stack | C |
| `0x7004d0d9e0` | nninitInitializeSdkModule: brings up diag, virtual address memory, `nn::oe`, `nn::aoc` and `nn::err` in... | C |
| `0x7004d0da30` | nninitFinalizeSdkModule: empty body, 8 lines and 3 unreachable traps, no teardown calls at all | C |
| `0x7004d0da40` | nninitUsingAtExit: empty body, 8 lines and 3 unreachable traps | C |
| `0x7004d0da50` | `nn::init::Start:` runs `_init_libc0`, nnosInitialize, `_init_libc1`, nninitInitializeSdkModule and nni... | C |
| `0x7004d0dab0` | thin wrapper that tail-calls `_init_libc0` | C |
| `0x7004d0dac0` | thin wrapper that tail-calls `_init_libc1` | C |
| `0x7004d0dad0` | 16-byte tail-call thunk that jumps straight to `_init_libc2`, the libc startup routine | C |
| `0x7004d0dae0` | forwards to `nn::lmem::detail` entry `f_7005235100` in a single tail call; 8 lines, no callers | C |
| `0x7004d0daf0` | second 16-byte `nn::lmem::detail` thunk, tail-calling `f_7005235110` with the arguments untouched | C |
| `0x7004d0db00` | `nn::lmem::GetTotalSize:` takes the mutex at +`0x40` unless +`0x60` bit 2 is set, calls detail `f_700523`... | C |
| `0x7004d0db70` | `nn::lmem::GetStartAddress:` returns `LD64[x0 + 0x30]`, the heap start, under the mutex at +`0x40` | C |
| `0x7004d0dbd0` | `nn::lmem::HasAddress:` calls detail `f_7005235140` under the +`0x40` mutex and returns its answer mask... | C |
| `0x7004d0dc50` | `nn::lmem::CreateExpHeap:` calls detail `f_7005235150`, then Initializes the mutex at +`0x40` when `x2` b... | C |
| `0x7004d0dc90` | `nn::lmem::DestroyExpHeap:` Finalizes the mutex at +`0x40` if +`0x60` bit 2 is set, then tail-calls det... | C |
| `0x7004d0dcc0` | `nn::lmem::AllocateFromExpHeap:` locks +`0x40`, calls detail `f_7005235180` with alignment `x2` = `0x10`, u... | C |
| `0x7004d0dd20` | `nn::lmem::AllocateFromExpHeap:` same allocation but passes the caller's alignment, saved from `x2` i... | C |
| `0x7004d0dd90` | `nn::lmem::FreeToExpHeap:` locks +`0x40`, calls detail `f_70052351a0` to release the block, then tail-c... | C |
| `0x7004d0ddf0` | `nn::lmem::ResizeExpHeapBlock:` locks +`0x40`, calls detail `f_70052351b0` with the block and new size,... | C |
| `0x7004d0de60` | `nn::lmem::AdjustExpHeap:` calls detail `f_70052351c0` under the +`0x40` mutex and re-tests +`0x60` befor... | C |
| `0x7004d0def0` | `nn::lmem::GetExpHeapTotalFreeSize:` locks +`0x40`, calls detail `f_70052351e0`, unlocks and returns th... | C |
| `0x7004d0df60` | `nn::lmem::GetExpHeapAllocatableSize:` locks +`0x40`, re-passes alignment `x1` (saved in `x20`) to detail... | C |
| `0x7004d0dfe0` | `nn::lmem::SetExpHeapAllocationMode:` locks +`0x40`, passes mode `x1` to detail `f_7005235200`, tail-call... | C |
| `0x7004d0e040` | `nn::lmem::GetExpHeapAllocationMode:` locks +`0x40`, reads the mode via detail `f_7005235210` and retur... | C |
| `0x7004d0e0b0` | `nn::lmem::SetExpHeapUseMarginOfAlignment:` locks +`0x40`, passes `x1` & 1 to detail `f_7005235220`, then... | C |
| `0x7004d0e110` | `nn::lmem::GetExpHeapUseMarginOfAlignment:` locks +`0x40`, reads the flag through detail `f_7005235230`... | C |
| `0x7004d0e180` | `nn::lmem::SetExpHeapGroupId:` locks +`0x40`, passes the group id `x1` to detail `f_7005235240`, tail-cal... | C |
| `0x7004d0e1e0` | `nn::lmem::GetExpHeapGroupId:` locks +`0x40`, reads the group id through detail `f_7005235250` and retu... | C |
| `0x7004d0e250` | forwards to `nn::lmem::detail` `f_7005235260` by tail call; 8 lines, no callers | C |
| `0x7004d0e260` | tail-call shim to the `nn::lmem::detail` routine `f_7005235270`, the neighbour of `f_7005235260` | C |
| `0x7004d0e270` | `nn::lmem::GetExpHeapAllocationDirectionOfBlock:` calls detail `f_7005235280` and returns the result... | C |
| `0x7004d0e290` | `nn::lmem::CheckExpHeap:` locks +`0x40`, calls detail `f_7005235290` with `x1`, keeps the answer in `x20` a... | C |
| `0x7004d0e310` | `nn::lmem::CheckExpHeapBlock:` locks +`0x40`, calls detail `f_70052352a0` with block `x1` and size `x2`, un... | C |
| `0x7004d0e380` | `nn::lmem::VisitExpHeapAllBlocks:` locks +`0x40`, calls detail `f_70052352b0`, tail-calls UnlockMutex | C |
| `0x7004d0e3f0` | `nn::lmem::DumpExpHeap:` locks +`0x40`, calls detail `f_70052352c0` to print the heap, tail-calls Unloc... | C |
| `0x7004d0e440` | `nn::lmem::CreateFrameHeap:` calls detail `f_70052352e0`, then Initializes the mutex at +`0x40` when `x2`... | C |
| `0x7004d0e480` | `nn::lmem::CreateFrameHeap`, second entry point: calls detail `f_70052352f0`, then Initializes the +0... | C |
| `0x7004d0e4c0` | `nn::lmem::DestroyFrameHeap:` Finalizes the +`0x40` mutex when +`0x60` bit 2 is set, then tail-calls de... | C |
| `0x7004d0e4f0` | `nn::lmem::AdjustFrameHeap:` locks +`0x40`, passes `x1` to detail `f_7005235320` and unlocks | C |
| `0x7004d0e560` | `nn::lmem::AllocateFromFrameHeap:` locks +`0x40`, calls detail `f_7005235330` with alignment `0x10`, unlocks | C |
| `0x7004d0e5c0` | `nn::lmem::AllocateFromFrameHeap:` passes the caller's alignment (saved from `x2`) to detail `f_700523`... | C |
| `0x7004d0e630` | `nn::lmem::FreeToFrameHeap:` locks +`0x40`, passes block `x1` to detail `f_7005235350`, tail-calls Unlock... | C |
| `0x7004d0e690` | `nn::lmem::ResizeFrameHeapBlock:` locks +`0x40`, calls detail `f_7005235360`, unlocks and restores `x19`-`x21` | C |
| `0x7004d0e700` | `nn::lmem::GetFrameHeapAllocatableSize:` locks +`0x40`, re-passes alignment `x1` to detail `f_7005235380`... | C |
| `0x7004d0e780` | `nn::lmem::GetFrameHeapState:` fills the caller's state block via detail `f_70052353a0` under the +0x... | C |
| `0x7004d0e810` | `nn::lmem::RestoreFrameHeapState:` locks +`0x40`, calls detail `f_70052353c0` to put the saved state ba... | C |
| `0x7004d0e870` | `nn::lmem::DumpFrameHeap:` locks +`0x40`, calls detail `f_70052353d0` to print the frame heap, tail-cal... | C |
| `0x7004d0e8c0` | `nn::lmem::CreateUnitHeap:` calls detail `f_70052353e0` with alignment `0x10` and two zeroed options, t... | C |
| `0x7004d0e910` | `nn::lmem::CreateUnitHeap:` moves `x3` into `x4` and calls detail `f_70052353e0`, then Initializes the +0... | C |
| `0x7004d0e960` | `nn::lmem::CreateUnitHeap:` passes `x4` as `x3` and 0 as `x5` to detail `f_70052353e0`, then Initializes th... | C |
| `0x7004d0e9b0` | `nn::lmem::DestroyUnitHeap:` Finalizes the +`0x40` mutex when +`0x60` bit 2 is set, tail-calls detail f... | C |
| `0x7004d0e9e0` | `nn::lmem::InvalidateUnitHeap:` locks +`0x40`, calls detail `f_7005235420` and tail-calls UnlockMutex | C |
| `0x7004d0ea30` | `nn::lmem::ExtendUnitHeapArea:` locks +`0x40`, calls detail `f_7005235440` to add the extra area, tail-... | C |
| `0x7004d0ea90` | `nn::lmem::AllocateFromUnitHeap:` locks +`0x40`, calls detail `f_7005235460`, unlocks and returns the unit | C |
| `0x7004d0eb00` | `nn::lmem::FreeToUnitHeap:` locks +`0x40`, calls detail `f_7005235480` to return the unit, tail-calls U... | C |
| `0x7004d0eb60` | 8-line tail-call shim into `nn::lmem::detail` `f_7005235490` | C |
| `0x7004d0eb70` | `nn::lmem::GetUnitHeapAllocatableCount:` locks +`0x40`, reads the count through detail `f_70052354a0`,... | C |
| `0x7004d0ebe0` | `nn::lmem::GetUnitHeapAllocatedCount:` locks +`0x40`, reads the allocated count through detail f_7005... | C |
| `0x7004d0ec50` | tail-call shim into `nn::lmem::detail` `f_70052354d0`, 16 bytes | C |
| `0x7004d0ec60` | tail-call shim into `nn::lmem::detail` `f_70052354e0`, the neighbour of the 54d0 shim | C |
| `0x7004d0ec70` | `nn::lmem::DumpUnitHeap:` locks +`0x40`, calls detail `f_70052354f0` to print the unit heap, tail-calls... | C |
| `0x7004d0ecc0` | stamps the lmem heap header: `x1` at +0x0, `x2`/`x3` at +`0x30`, `x4` at +`0x60`; no calls | I |
| `0x7004d0ecd0` | unreachable trap stub: 8 lines, 3 `rt_udf` sites, no operations at all | I |
| `0x7004d0ece0` | unreachable trap stub: 8 lines, 3 `rt_udf` sites, empty body used only as a symbol address | I |
| `0x7004d0ecf0` | swaps a 32-bit slot in the table at `x8`+`0x8d0`, indexed by `ROR64`(`x0`, 62), and returns the old value | I |
| `0x7004d0ed10` | reads the 32-bit table entry at `x8`+`0x8d0` indexed by `x0` and returns it | I |
| `0x7004d0ed20` | tests a pointer against the block bounds derived from `x0`+`0x30` and returns 0 or 1 | I |
| `0x7004d0ed80` | returns the offset of a pointer inside the block bounded by `LD64[x0+0x30]` and +`0x38`, or 0 when ou... | I |
| `0x7004d0ede0` | rounds a requested size up to 8 bytes and calls `f_7005235500` to place the lmem block | I |
| `0x7004d0ee80` | tail-call shim into `nn::lmem::detail` `f_7005235510`, the block-free routine | C |
| `0x7004d0ee90` | large lmem allocation front end: derives the size class from `x2` (fallback 0x4) and calls `f_7004d0`... | I |
| `0x7004d0f070` | splits or trims an lmem block: compares the aligned size with the header at `x1`-`0x18` and walks the... | I |
| `0x7004d0f290` | walks the block chain from the header at `x1`-`0x18` and reads the tag bits at `x1`-`0x1c`, starting from... | I |
| `0x7004d0f410` | sums `LD64[node+0x8]` over the linked list at `x0`+`0x68` and returns the total, 0 for an empty list | I |
| `0x7004d0f440` | walks the list at `x0`+`0x68` accumulating sizes, handling a negative `x1` by negating it, and returns... | I |
| `0x7004d0f4c0` | sets bit 0 of the 16-bit flag at `x0`+`0x8a` from `x1` and returns the previous value | I |
| `0x7004d0f4e0` | returns bit 0 of the 16-bit field at `x0`+`0x8a` | I |
| `0x7004d0f4f0` | stores `x1` in the byte at `x0`+`0x8c` and returns the byte it replaced | I |
| `0x7004d0f500` | returns the byte at `x0`+`0x8c` | I |
| `0x7004d0f510` | stores the 16-bit value `x1` at `x0`+`0x88` and returns the previous 16-bit value | I |
| `0x7004d0f520` | returns the 16-bit field at `x0`+`0x88` | I |
| `0x7004d0f530` | returns the 64-bit block size stored just before the block, at `x0`-`0x18` | I |
| `0x7004d0f540` | returns the tag byte stored just before the block, at `x0`-`0x1c` | I |
| `0x7004d0f550` | returns the 16-bit header at `x0`-`0x1c` rotated right 15 and masked to 17 bits | I |
| `0x7004d0f560` | shrinks the free region at `x0`+`0x38` by the block reached through the pointer at +`0x70`, when that p... | I |
| `0x7004d0f5e0` | validates a heap: checks the magic `0x45585048` at +0x0 and walks the block chain at +`0x78`, returni... | I |
| `0x7004d0f740` | checks that the block at `x0`-`0x20` lies inside the heap range at `x1`+`0x30` and `x1`+`0x38`, returning 0 or 1 | I |
| `0x7004d0f8a0` | walks the list at `x0`+`0x78` and calls each node's callback with `x0` = node+`0x20` through `rt_dispatch` | I |
| `0x7004d0f8f0` | calls detail `f_7005235520`, then walks the +`0x78` list checking each node's `0x5544` marker | I |
| `0x7004d0f950` | carves a new lmem block: reads the tag at `x1`+0x4, writes the size at `x2`-0x8 and links the block a... | I |
| `0x7004d0fae0` | returns the 64-bit heap field at `x0`+`0x68` | I |
| `0x7004d0faf0` | returns the 64-bit heap field at `x0`+`0x70`, the pair partner of +`0x68` | I |
| `0x7004d0fb00` | aligns a size to 4 bytes (`x8`+3) and calls `f_7005235500` to place the block | I |
| `0x7004d0fb70` | aligns base+size to 4 bytes and stores the pair into the heap fields at +`0x68` and +`0x70` | I |
| `0x7004d0fbe0` | tail-call shim into `nn::lmem::detail` `f_7005235510`, 16 bytes, no callers | C |
| `0x7004d0fbf0` | normalises a block request: size class from `x2` with a 0x4 floor, count from `x1` with a 1 floor, st... | I |
| `0x7004d0fc90` | resets the +`0x68` and +`0x70` heap pointers from +`0x30` and +`0x38` when `x1` bit 0 or bit 1 is set | I |
| `0x7004d0fcc0` | aligns `x1` down to the heap's granularity and returns the room left between the +`0x70` limit and th... | I |
| `0x7004d0fcf0` | loads the two heap pointers at `x0`+`0x68` into `x8` and `x1` and returns | I |
| `0x7004d0fd00` | copies the 64-bit pair at `x1` into the heap fields at `x0`+`0x68` and `x0`+`0x70` | I |
| `0x7004d0fd20` | restores the heap end fields at +`0x38` and +`0x70` to the saved +`0x68` value when `x1` selects mode 0 or 1 | I |
| `0x7004d0fda0` | checks whether the aligned size fits the gap between the heap pointer at +`0x68` and `x1`, storing th... | I |
| `0x7004d0fdf0` | tail-call shim into `nn::lmem::detail` `f_7005235520` | C |
| `0x7004d0fe00` | multi-block lmem allocation: takes alignment max(`x3`, 8) and calls `f_7005235500`, spilling `x19`-`x24` | I |
| `0x7004d0ffe0` | clears the heap pointer at +`0x68` when it is set, then tail-calls detail `f_7005235510` | I |
| `0x7004d0fff0` | zeroes the heap pointer at `x0`+`0x68` and does nothing else | I |
| `0x7004d10000` | appends a block: walks the chain at +`0x68` to the last node, re-links it and lowers the heap end a... | I |
| `0x7004d100c0` | pops the head of the list at `x0`+`0x68` and increments the 32-bit node count at +`0x7c` | I |
| `0x7004d100f0` | pushes `x1` onto the list at `x0`+`0x68` and decrements the node count at +`0x7c` | I |
| `0x7004d10110` | second reader of the 64-bit slot at `x0`+`0x70`, returning it directly | I |
| `0x7004d10120` | counts the nodes of the list starting at `x0`+`0x68` and returns `x0` plus that count | I |
| `0x7004d10140` | returns the 32-bit node count at `x0`+`0x7c` | I |
| `0x7004d10150` | returns the 32-bit field at `x0`+`0x78`, the same slot later read as a 64-bit list head | I |
| `0x7004d10160` | computes the metadata address for a size class: max(`x2`, 8) aligned, plus a `0x8f`-based stride time... | I |
| `0x7004d101a0` | calls detail `f_7005235520`, then walks from +`0x30` to +`0x70` checking the nodes counted at +`0x7c` | I |
| `0x7004d10250` | nnmem_nlib_getversion: returns the fixed version word `0x134b3ca` | C |
| `0x7004d10260` | nnmem_nlib_compiler_version: returns the fixed compiler version word `0x29816` | C |
| `0x7004d10270` | nnmem_nlib_thread_attr_init: writes 1 and 0 into the attribute, asks nnmem_nlib_thread_priority_d... | C |
| `0x7004d102c0` | nnmem_nlib_thread_attr_destroy: returns 0 without touching the attribute | C |
| `0x7004d102d0` | nnmem_nlib_thread_attr_setint: notifies the thread pool, locks its mutex, writes the int field ch... | C |
| `0x7004d103a0` | nnmem_nlib_thread_attr_getint: notifies the thread pool, locks the mutex, reads the int field cho... | C |
| `0x7004d10450` | nnmem_nlib_thread_attr_setptr: unsupported, returns the error constant `0x16` and stores nothing | C |
| `0x7004d10460` | nnmem_nlib_thread_attr_getptr: unsupported, returns the error constant `0x16` like its setter | C |
| `0x7004d10470` | nnmem_nlib_thread_attr_setstack: notifies the pool, takes its mutex, records the stack base and s... | C |
| `0x7004d104d0` | nnmem_nlib_thread_attr_getstack: notifies the pool, locks, copies the stack base and size out and... | C |
| `0x7004d10540` | nnmem_nlib_rwlock_init: initialises recursive mutexes at +0xc and +`0x14` plus a cond var, destroyi... | C |
| `0x7004d10600` | nnmem_nlib_rwlock_destroy: destroys the mutexes at +0xc and +`0x14` and the condition variable, ret... | C |
| `0x7004d10660` | nnmem_nlib_rwlock_rdlock: notifies the pool, locks the internal mutex at +0xc, bumps the reader c... | C |
| `0x7004d106f0` | shared rwlock helper: brackets a pthread_mutex_lock with two threadpool_notify calls; the three r... | I |
| `0x7004d10730` | nnmem_nlib_rwlock_tryrdlock: pthread_mutex_trylock, bumps the reader count on success, unlocks an... | C |
| `0x7004d107b0` | nnmem_nlib_rwlock_tryrdlock_for: tries the recursive mutex with the timeout `x1` and bumps the read... | C |
| `0x7004d10830` | nnmem_nlib_rwlock_tryrdlock_until: turns the deadline into a relative timeout with nnmem_nlib_epo... | C |
| `0x7004d108e0` | nnmem_nlib_rwlock_rdunlock: locks the cond mutex at +`0x14`, drops the reader count, signals a wait... | C |
| `0x7004d10960` | nnmem_nlib_rwlock_wrlock: takes the mutex at +0xc and waits on the condition variable until the r... | C |
| `0x7004d10a80` | nnmem_nlib_rwlock_trywrlock: pthread_mutex_trylock, then checks the reader count and returns with... | C |
| `0x7004d10b40` | nnmem_nlib_rwlock_trywrlock_until: absolute-deadline write lock built on nnmem_nlib_cond_wait_until | C |
| `0x7004d10cb0` | nnmem_nlib_rwlock_trywrlock_for: adds the relative timeout `x1` to the epoch time and calls rwlock_... | C |
| `0x7004d10d00` | nnmem_nlib_rwlock_wrunlock: decrements the writer count at +0x8 and unlocks the mutexes at +`0x14`... | C |
| `0x7004d10d40` | nnmem_nlib_condrwlock_init: pthread_cond_init on `x0` and pthread_mutex_init on `x0`+0x8, returning 0 | C |
| `0x7004d10d80` | nnmem_nlib_condrwlock_destroy: pthread_cond_destroy on `x0` then pthread_mutex_destroy on `x0`+0x8, r... | C |
| `0x7004d10db0` | nnmem_nlib_condrwlock_signal: takes the mutex at `x0`+0x8, signals the cond var and unlocks, return... | C |
| `0x7004d10e10` | nnmem_nlib_condrwlock_broadcast: broadcasts the cond var at `x0` under the mutex at `x0`+0x8 | C |
| `0x7004d10e70` | nnmem_nlib_condrwlock_wait: releases the rwlock, waits on the cond var, signals and re-acquires t... | C |
| `0x7004d11010` | nnmem_nlib_condrwlock_wait_for: the condrwlock wait loop bounded by the relative timeout in `x3` | C |
| `0x7004d11190` | nnmem_nlib_condrwlock_wait_until: the same wait loop bounded by an absolute deadline | C |
| `0x7004d11310` | nnmem_nlib_error_string: maps error code `x0` through the table at `x8`+`0x740` (only <= `0x83`) to a mes... | C |
| `0x7004d11340` | nnmem_nlib_snprintf: builds the va_list on the stack and hands it to nnmem_nlib_vsnprintf | C |
| `0x7004d113b0` | nnmem_nlib_vdprintf: formats into a heap buffer with nnmem_nlib_vsnprintf and writes it to fd `x0`... | C |
| `0x7004d115b0` | nnmem_nlib_dprintf: spills the varargs and forwards to nnmem_nlib_vdprintf | C |
| `0x7004d11620` | nnmem_nlib_printf: sets up the varargs and formats to stdout via vfprintf, returning 0 | C |
| `0x7004d116e0` | nnmem_nlib_snwprintf: spills the varargs and calls nnmem_nlib_vsnwprintf | C |
| `0x7004d11750` | nnmem_nlib_vdwprintf: formats a wide string into a `0x4000` memset buffer, converts to UTF-8 and pr... | C |
| `0x7004d119f0` | thin tail-call shim to nnmem_nlib_utf32_to_utf8 | C |
| `0x7004d11a00` | nnmem_nlib_dwprintf: spills the varargs and forwards to nnmem_nlib_vdwprintf | C |
| `0x7004d11a70` | nnmem_nlib_wprintf: builds the va_list, calls nnmem_nlib_vdwprintf and negates the result on one... | C |
| `0x7004d11b10` | nnmem_nlib_memcmp_generic: word-wise compare of `x2` bytes with an alignment pre-check, delegating... | C |
| `0x7004d11d70` | nnmem_nlib_memchr_generic: scans `x2` bytes from `x0` for byte `x1` with a musttail `pc` state machine | C |
| `0x7004d11f30` | nnmem_nlib_memrchr_generic: scans backwards from `x0`+`x2` for byte `x1` & `0xff`, returning the last mat... | C |
| `0x7004d12080` | nnmem_nlib_memchr_not_generic: second byte-scan variant of memchr with the same musttail dispatch | C |
| `0x7004d121f0` | nnmem_nlib_memchr_range_not_generic: range-restricted memchr variant, 291 lines of generated C | C |
| `0x7004d12420` | nnmem_nlib_memchr_lt_generic: scans for the first byte below the `x1` & `0x7f` bound | C |
| `0x7004d125a0` | nnmem_nlib_memchr_gt_generic: scans for the first byte above the `x1` & `0x7f` bound | C |
| `0x7004d12720` | nnmem_nlib_memchr_mb_generic: multi-byte-aware memchr that returns early on a null string pointer | C |
| `0x7004d12840` | nnmem_nlib_memspn: counts how many of `x2` bytes belong to the byte set `x3`, using the table at `x8`+0... | C |
| `0x7004d12e10` | nnmem_nlib_memcspn: the complement of memspn, measuring the run that does not belong to set `x3` | C |
| `0x7004d13390` | nnmem_nlib_strlen_generic: length of the NUL-terminated string at `x0`, byte loop then aligned word... | C |
| `0x7004d13480` | nnmem_nlib_memccpy: NEON copy of at most `x3` bytes from `x1` to `x0` that stops after the byte `x4` | C |
| `0x7004d13520` | nnmem_nlib_skipws_generic: skips whitespace over `x3` bytes with NEON compares against fixed `0x0a`/0... | C |
| `0x7004d13770` | nnmem_nlib_strnlen_generic: strlen of `x0` bounded by `x1` | C |
| `0x7004d138a0` | nnmem_nlib_strcpy: measures the source with nnmem_nlib_strnlen and copies it with memcpy | C |
| `0x7004d13930` | nnmem_nlib_strncpy: bounded length via nnmem_nlib_strnlen, then memcpy of the padded buffer | C |
| `0x7004d139f0` | nnmem_nlib_strchr_generic: finds the first byte `x1` in the string `x0`, byte loop then word scan | C |
| `0x7004d13b50` | nnmem_nlib_strrchr_generic: takes strlen and tail-calls nnmem_nlib_memrchr over the whole string | C |
| `0x7004d13b80` | tail-call shim to nnmem_nlib_utf32len_ | C |
| `0x7004d13b90` | tail-call shim to nnmem_nlib_utf32nlen_ | C |
| `0x7004d13ba0` | nnmem_nlib_wcscpy: measures with nnmem_nlib_wcsnlen and copies the 4-byte code units with memcpy | C |
| `0x7004d13c40` | nnmem_nlib_wcsncpy: bounded wcsnlen plus memcpy, rejecting negative `x1` or `x3` | C |
| `0x7004d13d00` | nnmem_nlib_utf32_to_utf8: converts up to `x2` code points to UTF-8, returning `0x54` on an invalid co... | C |
| `0x7004d13ef0` | tail-call shim to nnmem_nlib_utf8_to_utf32 | C |
| `0x7004d13f00` | nnmem_nlib_utf8_to_utf32: converts UTF-8 to UTF-32, sizing with strlen and nnmem_nlib_memcplen | C |
| `0x7004d141b0` | tail-call shim to nnmem_nlib_memutf32_to_utf8 | C |
| `0x7004d141c0` | nnmem_nlib_memutf32_to_utf8: converts a counted run of UTF-32 code points to UTF-8 and reports co... | C |
| `0x7004d14460` | nnmem_nlib_memutf8_to_wide: UTF-8 to wide-character conversion built on nnmem_nlib_memutf8_to_utf... | C |
| `0x7004d14650` | nnmem_nlib_memutf8_to_utf32: counted UTF-8 to UTF-32 conversion, twin of the memutf8_to_wide routine | C |
| `0x7004d14840` | nnmem_nlib_strcplen: takes both strlen and nnmem_nlib_memcplen and prefers memcplen's answer | C |
| `0x7004d148c0` | nnmem_nlib_wcscplen: counts code units of the UTF-16 string `x1` into *`x8`, rejecting surrogates wit... | C |
| `0x7004d14910` | nnmem_nlib_utf32cplen: stores the code-point count (byte length / 4) into *`x8`, returning `0x54` on... | C |
| `0x7004d14960` | nnmem_nlib_utf16len_generic: counts UTF-16 code units in `x0` until the 0 terminator | C |
| `0x7004d149d0` | nnmem_nlib_utf16nlen_generic: UTF-16 length bounded by `x1`, same surrogate-aware shape as utf16len | C |
| `0x7004d14a50` | nnmem_nlib_utf16cpy_: measures with nnmem_nlib_utf16nlen_ and copies the code units with memcpy | C |
| `0x7004d14af0` | nnmem_nlib_utf16ncpy_: bounded UTF-16 copy with negative-length guards and memcpy | C |
| `0x7004d14bb0` | nnmem_nlib_utf32len_generic: counts UTF-32 code points in `x0` until a 0 word | C |
| `0x7004d14c20` | nnmem_nlib_utf32nlen_: UTF-32 length bounded by `x1` | C |
| `0x7004d14ca0` | nnmem_nlib_utf32cpy_: measures with nnmem_nlib_utf32nlen_ and memcpys the code points | C |
| `0x7004d14d40` | nnmem_nlib_utf32ncpy_: bounded UTF-32 copy with the same negative-length guards | C |
| `0x7004d14e00` | nnmem_nlib_utf16cplen_ex_generic: counts UTF-16 units of `x2` with surrogate handling, returning 0x... | C |
| `0x7004d14ec0` | nnmem_nlib_utf16_to_utf32char: decodes one UTF-16 unit (merging a surrogate pair from `x2`) into th... | C |
| `0x7004d14f20` | nnmem_nlib_utf32char_to_utf16: encodes one code point, writing a surrogate pair to `x0` and `x1` when... | C |
| `0x7004d14f80` | nnmem_nlib_memutf8_to_utf32char: decodes one UTF-8 sequence via the table at `x8`+`0xd4`, writing U+F... | C |
| `0x7004d15280` | nnmem_nlib_utf32char_to_utf8: encodes one code point into 1-4 bytes by the `0x7f` / `0x7ff` / `0xe000`... | C |
| `0x7004d15350` | nnmem_nlib_utf16_to_utf8: measures with nnmem_nlib_utf16len_ and converts through nnmem_nlib_memu... | C |
| `0x7004d15690` | nnmem_nlib_memutf16_to_utf8: bulk UTF-16 to UTF-8 conversion with NEON `0x7f00` comparisons and sur... | C |
| `0x7004d15b40` | nnmem_nlib_utf8_to_utf16: sizes the string with strlen and nnmem_nlib_memcplen, then calls nnmem_... | C |
| `0x7004d15cc0` | nnmem_nlib_memutf8_to_utf16: counted UTF-8 to UTF-16 conversion built on nnmem_nlib_memutf8_to_ut... | C |
| `0x7004d15f40` | nnmem_nlib_log_vprint: tests level bit `x0` & 7 in the mask at `x8`+`0xc7c` and forwards to the "%s: "... | C |
| `0x7004d15f90` | prefixing logger: memsets a `0x400` buffer, formats with nnmem_nlib_snprintf/vsnprintf and prints v... | C |
| `0x7004d16140` | nnmem_nlib_log_print: same level-bit test on `x0` & 7, then passes the varargs block to `f_7004d15f90` | C |
| `0x7004d161d0` | nnmem_nlib_log_attr_setint: validates the id in `x1` (`x1`-6 range test, error `0x16`) then sets a log... | C |
| `0x7004d16490` | nnmem_nlib_fd_readv: scatters a read into the iovec array, rejecting counts above `0x400` with stat... | C |
| `0x7004d166b0` | nnmem_nlib_fd_writev: gathers the iovec array into one buffer with memcpy and hands it to nnmem_n... | C |
| `0x7004d16890` | nnmem_nlib_fd_preadv: positional read scattered into an iovec array through nnmem_nlib_fd_pread,... | C |
| `0x7004d16ac0` | nnmem_nlib_fd_pwritev: gathers an iovec array into one buffer and writes it at an offset with nnm... | C |
| `0x7004d16ca0` | nnmem_nlib_basename: strrchr for '/' (`0x2f`) and returns the part after the last slash, or `x0` when... | C |
| `0x7004d16cd0` | nnmem_nlib_dirname: finds the last '/' with strrchr and returns the prefix length of the director... | C |
| `0x7004d16d60` | nnmem_nlib_mkostemps: replaces the "XXXXXX" template tail with generated characters and opens the... | C |
| `0x7004d16f90` | nnmem_nlib_mq_open: allocates a queue object, initialises its mutex and condvar and seeds it from... | C |
| `0x7004d17680` | nnmem_nlib_mq_getattr: fills a `0x1010`-byte attribute block after resolving the queue reference at... | C |
| `0x7004d177e0` | shared helper behind every mq_* entry point: resolves the queue handle in `x0` to its state word an... | I |
| `0x7004d179c0` | nnmem_nlib_mq_close: tears down the queue found at +`0xc70` and frees its `0x1010`-byte control block | C |
| `0x7004d17b60` | nnmem_nlib_mq_readonly: reports whether the queue at +`0xc70` is read-only, through the shared mq h... | C |
| `0x7004d17cc0` | nnmem_nlib_mq_send: posts a message at priority `x2`, rejecting priorities above `0x1f` with status `0x16` | C |
| `0x7004d17e30` | nnmem_nlib_mq_send_until: timed post at priority `x2`, rejecting priorities above `0x1f` with status... | C |
| `0x7004d17fb0` | nnmem_nlib_mq_receive: receives into a `0x1010`-byte buffer after reading the queue pointer at +`0xc70` | C |
| `0x7004d18130` | nnmem_nlib_mq_receive_until: timed receive that looks the queue up at +`0xc70` and frees the `0x1010`... | C |
| `0x7004d182b0` | nnmem_nlib_mq_drop: discards one message from the queue at +`0xc70` through the shared mq helper | C |
| `0x7004d18430` | nnmem_nlib_crc32: CRC-32 over `x2` bytes at `x1` with the CRC32 instruction, seeded with the compleme... | C |
| `0x7004d18560` | nnmem_nlib_crc32c: CRC-32C over `x2` bytes at `x1` using the CRC32C instruction, seeded with ~`x0` | C |
| `0x7004d18690` | nnmem_nlib_vsnprintf_fallback: copies the va_list at `x4` and calls the printf engine `f_7004d18730`,... | C |
| `0x7004d18730` | the printf formatting engine (1178 lines): walks the format and dispatches to the flag, width, pr... | C |
| `0x7004d196b0` | nnmem_nlib_snprintf_fallback: spills the vararg registers into a va_list at `x29`-`0x60` and calls th... | C |
| `0x7004d19790` | nnmem_nlib_vsnwprintf_fallback: wide counterpart of the vsnprintf wrapper, calling the wide engin... | C |
| `0x7004d19830` | wide-char printf engine (1178 lines) mirroring `f_7004d18730`: dispatches to the 32-bit-wide flag,... | C |
| `0x7004d1a7b0` | `nn::nlibsdk::VsnPrintfFallback:` 17-line thunk copying the va_list at `x3` onto the stack and invoki... | C |
| `0x7004d1a7e0` | wide `nn::nlibsdk::VsnPrintfFallback` thunk: copies the va_list at `x3` and calls the wide engine f_7... | C |
| `0x7004d1a810` | 2.2k-line conversion engine: copies the va_list at `x3`, makes 5 indirect calls and ends returning... | I |
| `0x7004d1c4b0` | wide sibling of `f_7004d1a810`: wcslen/strlen helpers, 5 indirect calls, returns (`x23`-`x0`)>>2, a 32-... | I |
| `0x7004d1e130` | nnmem_nlib_snwprintf_fallback: builds a va_list from the vararg registers and calls the wide prin... | C |
| `0x7004d1e210` | nnmem_nlib_strto_int32_fallback: checks the conversion flags byte at `x1` then calls the shared cor... | C |
| `0x7004d1e380` | shared from_chars digit parser for the four strto fallbacks: handles '-' at `x2`, writes the end po... | I |
| `0x7004d1e690` | nnmem_nlib_strto_int64_fallback: same flags gate on `x1` then the 64-bit signed parse through f_700... | C |
| `0x7004d1e7f0` | nnmem_nlib_strto_uint32_fallback: flags gate then `f_7004d1e380` for the unsigned 32-bit parse | C |
| `0x7004d1e930` | nnmem_nlib_strto_uint64_fallback: flags gate then `f_7004d1e380` for the unsigned 64-bit parse | C |
| `0x7004d1ea30` | nnmem_nlib_strto_double_fallback: parses a double from the char range gated by the flags byte at... | C |
| `0x7004d1ef60` | nnmem_nlib_strto_float_fallback: parses through nnmem_nlib_strto_double_fallback into a stack tem... | C |
| `0x7004d1f040` | nnmem_nlib_strto_int32: clears errno and converts with strtol, writing the int through the out po... | C |
| `0x7004d1f150` | nnmem_nlib_strto_int64: errno reset plus strtoll for the 64-bit signed conversion | C |
| `0x7004d1f230` | nnmem_nlib_strto_uint32: pre-checks a leading '-' (`0x2d`) and converts with strtoul | C |
| `0x7004d1f370` | nnmem_nlib_strto_uint64: same '-' pre-check then strtoull for the unsigned 64-bit conversion | C |
| `0x7004d1f480` | nnmem_nlib_strto_double: errno reset then strtod, leaving the double result through `x0` | C |
| `0x7004d1f550` | nnmem_nlib_strto_float: converts with strtod and returns the narrowed float in the vector return... | C |
| `0x7004d1f6b0` | nnmem_nlib_int8_from_chars: parses via `f_7004d1fbc0`, then stores the end pointer at `x20` and the 8... | C |
| `0x7004d1f770` | nnmem_nlib_int16_from_chars: parses via `f_7004d1fbc0` and stores the 16-bit value at `x19` with the... | C |
| `0x7004d1f830` | nnmem_nlib_int32_from_chars: parses via `f_7004d1fbc0` and stores the 32-bit value at `x19` with the... | C |
| `0x7004d1f900` | nnmem_nlib_int64_from_chars: parses via `f_7004d1fbc0` and stores the end pointer; the shown tail r... | C |
| `0x7004d1f9c0` | nnmem_nlib_uint8_from_chars: parses via `f_7004d1fbc0` and stores the 8-bit unsigned value at `x19` | C |
| `0x7004d1fa40` | nnmem_nlib_uint16_from_chars: parses via `f_7004d1fbc0` and stores the 16-bit unsigned value at `x19` | C |
| `0x7004d1fac0` | nnmem_nlib_uint32_from_chars: parses via `f_7004d1fbc0` and stores the 32-bit unsigned value at `x19` | C |
| `0x7004d1fb40` | nnmem_nlib_uint64_from_chars: parses via `f_7004d1fbc0` and stores the 64-bit unsigned value at `x19` | C |
| `0x7004d1fbc0` | the shared from_chars core for the eight *`_from_chars` wrappers: parses digits in [`x2`,`x3`), records... | I |
| `0x7004d1fdf0` | nnmem_nlib_double_from_chars: copies the char range into a stack buffer, NUL-terminates it and ru... | C |
| `0x7004d20500` | nnmem_nlib_float_from_chars: calls nnmem_nlib_double_from_chars into a stack temp and returns the... | C |
| `0x7004d205c0` | wakes every waiter on the condvar at +`0x8f8`: notifies the thread pool, locks the mutex at +`0x8e8`... | I |
| `0x7004d20620` | vtable slot 1 thunk that tail-calls at_quick_exit | C |
| `0x7004d20630` | nnmem_nlib_timer_create: allocates and zeroes a timer object and links it under the pool mutex | C |
| `0x7004d208d0` | timer thread body: names itself `"nlib_timer"` via pthread_setname and runs the expiry loop, freein... | C |
| `0x7004d20d24` | frees the timer node: reads the pointer at `x0`, zeroes the slot and releases the inner block with... | I |
| `0x7004d20d60` | nnmem_nlib_timer_settime: stores the new expiry from `x1`, re-arms the timer list and signals the c... | C |
| `0x7004d20fc0` | re-links timer node `x1` into the array at `x0`, caching its slot index in +`0x28` | I |
| `0x7004d21130` | grows the timer array at `x0` when its count at +0x8 changes, through nnmem_nlib_realloc | I |
| `0x7004d21200` | nnmem_nlib_timer_gettime: locks the pool mutex and copies the timer's current time into the struc... | C |
| `0x7004d212d0` | nnmem_nlib_timer_delete: unlinks the timer through `f_7004d20fc0` and waits on the condvar until th... | C |
| `0x7004d214d0` | destructor: installs the vtable at `x8`+`0x818`, destroys the mutex and frees the array at +`0x20` with... | I |
| `0x7004d21590` | deleting destructor: same `x8`+`0x818` vtable store, mutex destroy and delete[] of +`0x20`, then operat... | I |
| `0x7004d21650` | lock state machine: tests the atomic word at `x0`+0x8 and the mode `x4`, returning status 0xb, 9 or 1 | I |
| `0x7004d21710` | unlock-side sibling of the same state machine: returns 0xb unless mode `x4` is 2 | I |
| `0x7004d217ec` | re-entry dispatch shim at `0x7004d217ec`: takes the pool lock, notifies the thread pool and returns 0 | I |
| `0x7004d21894` | base destructor: installs the vtable at `x8`+`0x878` and deletes the buffer at +`0x28` with operator de... | I |
| `0x7004d218dc` | deleting form of that destructor: `x8`+`0x878` vtable store, delete[] at +`0x28`, then operator delete... | I |
| `0x7004d21920` | constant stub: returns `0x16` (22) and nothing else | I |
| `0x7004d21928` | constant stub: returns `0x16`, identical body to `0x7004d21920` | I |
| `0x7004d21930` | trap-only constant stub: returns `0x16` with 2 unreachable trap sites | I |
| `0x7004d21940` | destructor: installs the vtable at `x8`+`0x8b0` and deletes the buffers at +`0x20` and +`0x28` | I |
| `0x7004d21a10` | deleting destructor: same `x8`+`0x8b0` teardown of +`0x20`/+`0x28`, ending with operator delete on the ob... | I |
| `0x7004d21ae0` | `nn::nlibsdk::LockFreePlaceHolderPool` helper: tests the live count at `x0`+`0x50` and returns 1 after... | I |
| `0x7004d21c00` | lock-free pool acquire: spins on the atomic word at `x0`+0x8 to take a placeholder, bailing out wit... | I |
| `0x7004d22270` | re-entry dispatch shim at `0x7004d22270` for the pool release path, ending with a 32-bit zero store | I |
| `0x7004d223c0` | `nn::nlibsdk::LockFreePlaceHolderPool` pop: CAS loop on the head at `x0`, returning 0xb when the list... | C |
| `0x7004d22560` | destructor: installs the vtable at `x8`+`0x900` and destroys the mutex plus the condvars at +`0x58` and... | I |
| `0x7004d2262c` | deleting destructor: runs `f_7004d22560` then tail-frees the object with operator delete | I |
| `0x7004d22650` | condvar wait helper: waits on the object's condvar with the mutex held until signalled or the dea... | I |
| `0x7004d22830` | timed wait variant: picks the relative or absolute wait from mode `x4` (0, 1 or 2) and signals the... | I |
| `0x7004d22a3c` | re-entry dispatch shim at `0x7004d22a3c`: broadcasts the object's condvar under its mutex | I |
| `0x7004d22af0` | timer-thread cleanup: tests the flag at `x0`+`0x54` and frees the node with nnmem_nlib_free | I |
| `0x7004d22bd0` | printf flag scanner: walks the spec after '%', OR-ing each flag byte into the result and advancin... | I |
| `0x7004d22c50` | printf width parser: handles a '*' argument and stores the width/flags word into the int at `x1` | I |
| `0x7004d22cf0` | printf precision parser: consumes the '.' (`0x2e`) and advances the format cursor at `x9` past it | I |
| `0x7004d22d90` | printf length-modifier decoder: maps 'h'/'l' and neighbours (`x8`-`0x68`, range 0x9) to codes `0x68` or... | I |
| `0x7004d22e70` | format-output character writer: advances the output cursor at `x0` one byte per emitted character a... | I |
| `0x7004d22fc0` | printf %s conversion: substitutes "(null)" for a NULL pointer and copies the argument string with... | C |
| `0x7004d231c0` | wide-conversion copy: measures the argument with wcslen and copies its code units into the output... | I |
| `0x7004d23410` | floating-point formatter for the printf engine: clamps the precision to `0x12` and writes sign and... | I |
| `0x7004d238c0` | wide flag scanner: reads 32-bit spec characters from `x8`, ORs them into the result and steps by 4 | I |
| `0x7004d23940` | wide width parser: handles '*' and stores the width word into the int at `x1` | I |
| `0x7004d239e0` | wide precision parser: consumes the '.' (`0x2e`) and advances the 32-bit format cursor by 4 | I |
| `0x7004d23a80` | wide length-modifier decoder: maps spec characters to codes `0x68`/`0x6c` using the table at `x13`+`0xca` | I |
| `0x7004d23b60` | wide character writer: advances the output cursor at `x0` by 4 bytes per emitted character | I |
| `0x7004d23cb0` | wide %s conversion: substitutes "(null)" for a NULL pointer and copies the argument's characters | C |
| `0x7004d23f00` | wide string copy conversion: measures the argument with wcslen and memcpy's it to the output | I |
| `0x7004d24100` | wide floating-point formatter: same `0x12` precision clamp as `f_7004d23410` but stepping 4 bytes per... | I |
| `0x7004d245b0` | vtable slot 2 thunk that tail-calls at_quick_exit | C |
| `0x7004d245c0` | empty trap-only stub: 8 generated-C lines, 16 bytes, 3 trap sites and no operations at all | I |
| `0x7004d245d0` | nnmem_nlib_get_native_last_error: runs the once-init at +`0xcb8` then reads the error via `nn::os::G`... | C |
| `0x7004d24600` | tail-calls `nn::os::AllocateTlsSlot` for the slot variable at +`0x920` with a null destructor | C |
| `0x7004d24610` | nnmem_nlib_epochtime: converts `nn::os::GetSystemTick` through ConvertToTimeSpan and a 64-bit magic... | C |
| `0x7004d24660` | nnmem_nlib_ticktime: the same GetSystemTick/ConvertToTimeSpan scaling, returned in tick units at `x19` | C |
| `0x7004d246b0` | nnmem_nlib_gen_random: fills the caller's buffer through `nn::os::GenerateRandomBytes` and returns 0 | C |
| `0x7004d246d0` | nnmem_nlib_yield: calls `nn::os::YieldThread` and returns 0 | C |
| `0x7004d246f0` | nnmem_nlib_sleep: converts the duration in `x0` to ticks and calls `nn::os::SleepThread` after notify... | C |
| `0x7004d247d0` | nnmem_nlib_mempagesize: writes the page size already in `x8` through `x0` and returns 0 | C |
| `0x7004d247e0` | nnmem_nlib_virtual_alloc: reserves an address region, allocates memory blocks and applies the pag... | C |
| `0x7004d248c0` | caches the result of `nn::os::IsVirtualAddressMemoryEnabled` into the byte at +`0xcc0` | I |
| `0x7004d248e0` | memory-error translator: once-inits the TLS slot, masks the handle with `0x3fffff`, compares `0x202`... | I |
| `0x7004d24e70` | nnmem_nlib_virtual_free: releases the address region and its memory blocks when the +`0xcc0` flag i... | C |
| `0x7004d24f50` | nnmem_nlib_physical_alloc: page-aligns `x0` to `0x1000`, allocates memory pages and sets their permis... | C |
| `0x7004d25090` | nnmem_nlib_physical_free: frees the page-aligned range [`x0`, `x0`+`x1`) and resets its permission | C |
| `0x7004d25180` | nnmem_nlib_mprotect: page-aligns [`x0`, `x1`) and applies the protection bits (`x2` & 3) with `nn::os::S`... | C |
| `0x7004d251c0` | nnmem_nlib_mlock: no-op success stub that returns 0 | C |
| `0x7004d251d0` | nnmem_nlib_munlock: no-op success stub that returns 0 | C |
| `0x7004d251e0` | nnmem_nlib_barrier_wait: notifies the pool and waits on pthread_barrier_wait, folding its return... | C |
| `0x7004d25230` | nnmem_nlib_mutex_recursive_init: initialises a recursive (attr type 1) pthread mutex on `x0` | C |
| `0x7004d25270` | nnmem_nlib_mutex_recursive_timed_init: the timed variant of the recursive mutex setup on `x0`, same... | C |
| `0x7004d252b0` | nnmem_nlib_mutex_trylock_for: retries pthread_mutex_trylock with nnmem_nlib_sleep until the deadl... | C |
| `0x7004d253c0` | nnmem_nlib_semaphore_init: rejects counts of `0x10000` and above, else `nn::os::InitializeSemaphore`... | C |
| `0x7004d253f0` | nnmem_nlib_semaphore_wait: notifies the pool, acquires the semaphore and re-notifies before retur... | C |
| `0x7004d25430` | nnmem_nlib_semaphore_trywait: tries `nn::os::TryAcquireSemaphore` and maps a miss to 0xb | C |
| `0x7004d25450` | nnmem_nlib_semaphore_trywait_for: notifies then waits up to `x19`*`0x64` with `nn::os::TimedAcquireSem`... | C |
| `0x7004d254b0` | nnmem_nlib_semaphore_post: rejects a null handle with `0x5f`, otherwise calls `nn::os::ReleaseSemaphore` | C |
| `0x7004d254e0` | nnmem_nlib_semaphore_post_ex: rejects a null count with `0x5f`, otherwise the ex-form semaphore rel... | C |
| `0x7004d25510` | nnmem_nlib_semaphore_destroy: finalises the semaphore through `nn::os::FinalizeSemaphore` and retur... | C |
| `0x7004d25530` | nnmem_nlib_cond_wait_for: converts the relative timeout and waits with pthread_cond_clockwait, 0x... | C |
| `0x7004d25640` | nnmem_nlib_cond_wait_until: waits on the absolute deadline with pthread_cond_clockwait using the... | C |
| `0x7004d25710` | empty trap-only stub: 8 lines, 16 bytes, 3 trap sites and no operations in the body | I |
| `0x7004d25720` | nnmem_nlib_thread_create: unsupported stub that returns `0x26` instead of creating a thread | C |
| `0x7004d25730` | nnmem_nlib_thread_join: calls pthread_join with a null thread-return slot and returns | C |
| `0x7004d25760` | nnmem_nlib_thread_detach: takes and releases the global lock at +`0x924`, then pthread_join's the t... | C |
| `0x7004d257b0` | nnmem_nlib_thread_getid: stores `nn::os::GetCurrentThread`() into the int at `x19` and returns 0 | C |
| `0x7004d257e0` | nnmem_nlib_thread_getcpu: stores `nn::os::GetCurrentCoreNumber`() into the int at `x19` and returns 0 | C |
| `0x7004d25810` | nnmem_nlib_thread_setaffinity: passes the core mask `x1` as an 8-byte mask to pthread_setaffinity_np | C |
| `0x7004d25840` | nnmem_nlib_thread_setname: formats the name into the stack buffer at `x29`+`0x18`, then applies pthre... | C |
| `0x7004d258a0` | formats a thread name with vsnprintf into the stack buffer after clearing errno | I |
| `0x7004d259b0` | nnmem_nlib_thread_getconcurrency: counts the set bits of `nn::os::GetThreadAvailableCoreMask` and s... | C |
| `0x7004d259f0` | nnmem_nlib_thread_getpriority: reads the sched parameters with pthread_getschedparam and stores t... | C |
| `0x7004d25a40` | forwards to pthread_setschedprio | C |
| `0x7004d25a50` | nnmem_nlib_thread_priority_min: stores sched_get_priority_min's answer at `x19` and returns 0 | C |
| `0x7004d25a80` | nnmem_nlib_thread_priority_max: stores sched_get_priority_max's answer at `x19` and returns 0 | C |
| `0x7004d25ab0` | nnmem_nlib_thread_priority_default: averages the min and max priorities with `fadd32` and stores th... | C |
| `0x7004d25b00` | nnmem_nlib_thread_exit: calls pthread_exit(NULL) and then tail-enters the C++ exit path | C |
| `0x7004d25b10` | nnmem_nlib_thread_exit_cpp: pthread_exit(NULL) followed by a tail call into nnmem_nlib_write_stdout | C |
| `0x7004d25b20` | nnmem_nlib_write_stdout: notifies the pool, clamps the length to `0x400` and selects fd 1 | C |
| `0x7004d25b70` | nnmem_nlib_write_stderr: the same clamp-to-`0x400` notifying write path, for the stderr descriptor | C |
| `0x7004d25bc0` | nnmem_nlib_debug_break: trap-only stub, 8 lines with 3 `rt_udf` sites and no operations | C |
| `0x7004d25bd0` | nnmem_nlib_debug_backtrace: zeroes `x2` pointer slots at `x1` with memset and returns `0x5f`, or `0x16` f... | C |
| `0x7004d25c00` | nnmem_nlib_debug_backtrace_gettext: returns `0x16`, or `0x5f` after writing one NUL byte when `x1` and... | C |
| `0x7004d25c20` | nnmem_nlib_getenv: no environment support, returns `0x16` or `0x5f` from its null checks | C |
| `0x7004d25c40` | nnmem_nlib_fd_open: vararg-register save stub that returns `0x26` without opening anything | C |
| `0x7004d25c70` | nnmem_nlib_fd_close: closes the handle with close() and returns errno when the close fails | C |
| `0x7004d25c90` | nnmem_nlib_fd_read: notifies the pool, reads `x2` bytes into `x1` with libc read and maps errors to `0x16` | C |
| `0x7004d25d20` | nnmem_nlib_fd_write: same pool notification and `0x16` error mapping around the libc write | C |
| `0x7004d25db0` | nnmem_nlib_fd_seek: notifies the pool and lseeks the handle to `x1` with the whence `x3` (checked aga... | C |
| `0x7004d25e40` | nnmem_nlib_fd_pread: notifies the pool, fstats the handle and preads into `x1` at the given offset | C |
| `0x7004d25f70` | nnmem_nlib_fd_getsize: fstats the handle and returns its size, or the errno value | C |
| `0x7004d26020` | nnmem_nlib_fd_pwrite: notifies the pool then pwrites `x2` bytes at an offset, mapping errors to `0x16` | C |
| `0x7004d260b0` | nnmem_nlib_fd_truncate: notifies the pool, ftruncates to `x19` after a sign check and returns errno... | C |
| `0x7004d26120` | nnmem_nlib_fd_flush: no-op success stub that returns 0 | C |
| `0x7004d26130` | nnmem_nlib_fd_sync: no-op success stub that returns 0 | C |
| `0x7004d26140` | nnmem_nlib_fd_native_handle: widens `x1` into a 64-bit handle, stores it at `x0` and returns 0 | C |
| `0x7004d26150` | nnmem_nlib_unlink: notifies the pool, unlinks the path and returns errno on failure | C |
| `0x7004d261b0` | nnmem_nlib_mkdir: notifies the pool, creates the directory with mode `x1` and returns errno on failure | C |
| `0x7004d26220` | nnmem_nlib_rmdir: notifies the pool, removes the directory and returns errno on failure | C |
| `0x7004d26280` | nnmem_nlib_remove: notifies the pool, removes the path and returns errno on failure | C |
| `0x7004d262e0` | nnmem_nlib_rename: notifies the pool, renames the source to the destination and uses access() as... | C |
| `0x7004d263c0` | nnmem_nlib_exist_path: notifies the pool, clears errno and tests the path with access() | C |
| `0x7004d26450` | nnmem_nlib_dir_open: notifies the pool, opendir's the path and returns 0 or the errno value | C |
| `0x7004d264c0` | nnmem_nlib_dir_close: closedir's the handle and returns errno when the close fails | C |
| `0x7004d264e0` | nnmem_nlib_dir_read: notifies the pool, zeroes a `0x118`-byte dirent, calls readdir_r and strcpy's... | C |
| `0x7004d265b0` | nnmem_nlib_is_dir: notifies the pool and asks `nn::fs::GetEntryType` whether the path is a directory | C |
| `0x7004d26660` | nnmem_nlib_disk_freespace: unsupported stub returning `0x16` for a null path and `0x5f` otherwise | C |
| `0x7004d26680` | nnmem_nlib_fd_fileid: unsupported stub that returns `0x5f` | C |
| `0x7004d26690` | nnmem_nlib_readlink: unsupported stub that returns `0x5f` | C |
| `0x7004d266a0` | nnmem_nlib_vsnprintf: clears errno, copies the va_list at `x22` and formats with vsnprintf | C |
| `0x7004d26770` | nnmem_nlib_vsnwprintf: clears errno and formats with vswprintf, falling back to nnmem_nlib_vsnwpr... | C |
| `0x7004d26860` | nnmem_nlib_malloc_: allocation stub that returns a null pointer | C |
| `0x7004d26870` | nnmem_nlib_free: empty trap-only stub, 8 lines with 3 trap sites and no operations | C |
| `0x7004d26880` | nnmem_nlib_calloc_: allocation stub that returns a null pointer | C |
| `0x7004d26890` | nnmem_nlib_realloc_: allocation stub that returns a null pointer | C |
| `0x7004d268a0` | nnmem_nlib_memalign: aligned-allocation stub that returns a null pointer | C |
| `0x7004d268b0` | nnmem_nlib_free_size_: empty trap-only stub with no operations | C |
| `0x7004d268c0` | nnmem_nlib_malloc_size_: allocation-size stub that returns a null pointer | C |
| `0x7004d268d0` | nnmem_utf16chr_mb_simd: vector scan for a 16-bit character through a UTF-16 string, returning the... | C |
| `0x7004d269f0` | nnmem_nlib_strchr_simd: 16-byte NEON scan for byte `x1` in `x0`, returning the pointer or 0 | C |
| `0x7004d26b40` | nnmem_nlib_strchrnul: like the strchr scan but returning the terminating NUL position when the by... | C |
| `0x7004d26c50` | nnmem_nlib_strrchr_simd: NEON scan for the last occurrence of byte `x1` in `x0` | C |
| `0x7004d26dd0` | memchr: 32-byte unrolled NEON search for byte `x1` in the `x2`-byte block at `x0` | C |
| `0x7004d26ea0` | nnmem_nlib_memrchr: backwards NEON scan for the last `x1` byte in the `x2`-byte block at `x0` | C |
| `0x7004d26fa0` | nnmem_nlib_memchr_not: finds the first byte in `x0`[0..`x2`) that differs from `x1` | C |
| `0x7004d270a0` | nnmem_nlib_memchr_range_not: builds a 3-byte set from `x1` and finds the first byte in `x0` that is o... | C |
| `0x7004d27170` | nnmem_nlib_memchr_lt_simd: finds the first byte in `x0`[0..`x2`) below (`x1` & `0x7f`) | C |
| `0x7004d27260` | nnmem_nlib_memchr_gt_simd: scans the `x0` buffer in 16-byte SIMD chunks for a byte greater than `x1`'... | C |
| `0x7004d27350` | nnmem_nlib_memchr_mb_simd: SIMD scan that masks each byte by its sign (VREG(vs8) < 0) to find a m... | C |
| `0x7004d27430` | nnmem_nlib_strlen_simd: returns the length of the NUL-terminated string at `x0` found by 16-byte SI... | C |
| `0x7004d27550` | nnmem_nlib_strnlen: returns min(string length at `x0`, `x1`), scanning 16 bytes at a time; a null `x0`... | C |
| `0x7004d276a0` | nnmem_nlib_utf16len_simd: returns the UTF-16 length of the string at `x0` as a count of code units,... | C |
| `0x7004d277c0` | nnmem_nlib_utf16nlen_: returns min(UTF-16 length at `x0`, `x1`) by halving the byte offset scanned (x... | C |
| `0x7004d27930` | nnmem_nlib_utf16cplen_ex_simd: counts the code points of the UTF-16 data at `x2`, pairing the `0xd80`... | C |
| `0x7004d27ab0` | nnmem_nlib_memcmp_simd: tail-calls memcmp for short lengths, otherwise compares 16/32-byte SIMD c... | C |
| `0x7004d27c10` | nnmem_nlib_swapendian_16_simd: byte-swaps 16-bit elements in place over `x1` bytes with a rev16 SHU... | C |
| `0x7004d27d40` | nnmem_nlib_swapendian_32_simd: byte-swaps 32-bit elements in place over `x1` bytes using a rev32 SH... | C |
| `0x7004d27e20` | nnmem_nlib_memcplen: copies at most `x4` bytes with memcpy, stopping on a character boundary found... | C |
| `0x7004d28680` | nnmem_nlib_sanitize_utf8: rewrites the UTF-8 text at `x2`/`x3` into the buffer at `x6`, decoding with m... | C |
| `0x7004d28dd0` | sanitize_utf8 helper: compares the two buffer lengths (`x1`-`x0` against `x3`-`x2`) and memcpy's the shor... | C |
| `0x7004d28eb0` | builds an 8-lane byte mask by narrowing the compare (shrn, rbit, clz) and stores the 32-byte resu... | I |
| `0x7004d29030` | writes the match count minus one at `x0`+0x0 and the 32-byte lane mask at `x0`+`0x20` | I |
| `0x7004d29090` | nnmem_nlib_threadpool_create: allocates the pool and inits its mutex, condition, timer and worker... | C |
| `0x7004d29220` | thread-pool watchdog: frees dead worker records, calls `0x7004d2a5f0` to spawn a worker, re-arms th... | I |
| `0x7004d296d0` | nnmem_nlib_threadpool_destroy: returns 9 while +`0x64` is set, else locks the pool mutex, releases... | C |
| `0x7004d297f0` | nnmem_nlib_threadpool_submit: fetches the pool, allocates a job node and broadcasts the pool cond... | C |
| `0x7004d29930` | lazily returns the global thread pool: if the pointer at +`0xcd0` is null it is created with nnmem_... | I |
| `0x7004d29b50` | nnmem_nlib_threadpool_apply: splits the range into per-thread jobs, inits a semaphore and dispatc... | C |
| `0x7004d29d50` | job dispatch: bumps the atomic counter at `x0`+`0x18` and posts the pool semaphore so the waiting cal... | I |
| `0x7004d29df0` | nnmem_nlib_threadpool_notify: accepts only pool index 1 and bumps the pending count at +`0x92c`; re... | C |
| `0x7004d29e50` | nnmem_nlib_taskgroup_create: allocates a `0x38`-byte task group, zeroes its pending counter and ini... | C |
| `0x7004d29f00` | nnmem_nlib_taskgroup_destroy: stamps the `0xdead`/`0xbeef` magic at +0x8, destroys the semaphore at +... | C |
| `0x7004d29f50` | nnmem_nlib_taskgroup_enter: atomically increments the group's pending counter at +0x0; a null gro... | C |
| `0x7004d29f80` | nnmem_nlib_taskgroup_leave: atomically decrements the counter at +0x0 and on the last one posts t... | C |
| `0x7004d2a0b0` | nnmem_nlib_taskgroup_wait: waits on the semaphore at +`0x10` while the pending count at +0x0 stays... | C |
| `0x7004d2a110` | nnmem_nlib_taskgroup_wait_for: reads the tick time and waits on the semaphore at +`0x10` with the c... | C |
| `0x7004d2a220` | nnmem_nlib_taskgroup_submit: increments the counter, allocates a task node and submits it to the... | C |
| `0x7004d2a300` | nnmem_nlib_taskgroup_then: allocates a `0x28`-byte continuation node and queues it on the pool so i... | C |
| `0x7004d2a460` | nnmem_nlib_threadpool_submit_sync: queues a job with a local semaphore and blocks until the worke... | C |
| `0x7004d2a5ac` | creates the thread-local pool key stored at +`0x92c` and clears this thread's value for it | I |
| `0x7004d2a5f0` | spawns a pool worker: mallocs a `0x30`-byte record, names the thread with `"tp%u"` and calls nnmem_nl... | C |
| `0x7004d2a790` | worker main loop: names the thread `"nlib_tp_worker"`, binds the pool to the thread-local key and s... | C |
| `0x7004d2aae8` | destroys a worker record: pthread_cond_destroy at +`0x18`, pthread_mutex_destroy at +`0x10`, then fre... | I |
| `0x7004d2ab18` | task trampoline: calls the function pointer at `x0`+0x8, then leaves the task group and frees the node | I |
| `0x7004d2ab48` | task trampoline: calls the function pointer at `x0`+0x0, then posts the semaphore at +`0x10` | I |
| `0x7004d2ab80` | nlibsdk heap allocate entry: tries up to `0x39` heap slots in order through `0x7004d2abf0` and return... | I |
| `0x7004d2abf0` | locks the heap mutex at +`0x38`, allocates through the `nn::nlibsdk::heap` hooks and unlocks; returns... | I |
| `0x7004d2ad00` | nlibsdk heap free entry: walks up to `0x39` slots like the alloc path and tail-calls the heap relea... | I |
| `0x7004d2ae00` | returns the constant 1; the whole body is `x0` = 0x1 with no memory access and no call | I |
| `0x7004d2ae08` | checks a pointer against the heap at +`0x40` (page index below its size) and then frees the block w... | I |
| `0x7004d2ae9c` | frees the page-aligned block at `x1` in the heap at +`0x38`: takes the mutex, calls the heap free hoo... | I |
| `0x7004d2af54` | size-class lookup: indexes the byte table at `LD64[+0x20]` with (`x2`+0xf)>>4 and tail-calls the heap... | I |
| `0x7004d2b01c` | stamps a heap block at `x2`: memsets it, fills time and random values and writes the `0x1010` tag at... | I |
| `0x7004d2b16c` | TlsHeapCache::AllocFuncMode0: per-thread heap allocation of `x1` bytes using the size-class byte ta... | C |
| `0x7004d2b260` | TlsHeapCache::AllocFuncAlgnMode0: aligned per-thread allocation; a non-power-of-two or over-`0x100`... | C |
| `0x7004d2b440` | TlsHeapCache::FreeFuncMode0: frees `x1` in the per-thread heap after checking its page index agains... | C |
| `0x7004d2b5ac` | TlsHeapCache::FreeFuncSizeMode0: frees `x1` using the `x2` size class read from the byte table at LD6... | C |
| `0x7004d2b6f4` | TlsHeapCache::ReallocFuncMode0: allocates the new size, memcpy's the old contents, frees the old... | C |
| `0x7004d2b880` | second TlsHeapCache::AllocFuncMode0 variant: allocates `x1` bytes from the per-CPU cache picked by... | C |
| `0x7004d2bb00` | second TlsHeapCache::AllocFuncAlgnMode0 variant: aligned allocation from the per-CPU cache select... | C |
| `0x7004d2be40` | per-CPU TlsHeapCache::FreeFuncMode0: validates `x1` against the heap at +`0x40`, frees via `0x7004d2ab`... | C |
| `0x7004d2c0f0` | per-CPU TlsHeapCache::FreeFuncSizeMode0: same validated free path, with the size class taken from... | C |
| `0x7004d2c37c` | per-CPU TlsHeapCache::ReallocFuncMode0: allocates the new size, memcpy's, frees the old block and... | C |
| `0x7004d2c4fc` | returns the heap's field: loads the heap pointer at `x0`+`0x40` and returns `LD64[heap+0x30]` | I |
| `0x7004d2c510` | acquires the heap mutex at +`0x38`: retries the trylock up to `0x258` times, notifying the thread poo... | I |
| `0x7004d2c598` | heap record init: derives the `0x90`-byte record index of `x1` in `x2` with the `0xb6db` magic and links... | I |
| `0x7004d2c624` | claims the first free bit of the record bitmap at `x1`+`0x10` with clz of its complement and links th... | I |
| `0x7004d2c6b0` | heap record scanner: reads the page count `LD16[x1+0x18]` and flag `LD8[x1+0x1a]` and claims or merge... | I |
| `0x7004d2cd18` | frees a heap record: checks its state byte at +`0x13` is 2, finds the bitmap span with memchr/memrc... | I |
| `0x7004d2cec4` | clears the byte at +`0x40` and the pointer at +0x0 (heap teardown or re-init) | I |
| `0x7004d2ced0` | destroys the heap mutex at +`0x38` when the pointer at +0x0 is non-null | I |
| `0x7004d2cee4` | backs a heap range with physical memory: finds the free run with memchr/memchr_not and allocates... | I |
| `0x7004d2d0c4` | releases the page range covering [`x1`, `x1`+`x2`): page-aligns both ends, memsets each page and runs t... | I |
| `0x7004d2d180` | tears down a mapped heap region when the flag at +`0x2c` is set: frees the physical pages and memse... | I |
| `0x7004d2d300` | heap grow: inits the mutex at +`0x38`, memsets a new page table and backs it with nnmem_nlib_physic... | I |
| `0x7004d2d760` | heap record lookup: rejects `x1` below `LD64[heap]`>>2 and follows the page-table hooks to the record | I |
| `0x7004d2dc30` | walks the free-list head at `x0`+`0x48` and calls the heap hook `0x7005235eb0` on each node until the l... | I |
| `0x7004d2dcb0` | maps block index `x1` to its bitmap word: rejects `x1` under `0x100` and indexes the table at `x0`+`0x858`,... | I |
| `0x7004d2de40` | frees the record at `x1`: reads its span from `x1`+`0x18`, rounds the size to pages and calls `0x7005235`... | I |
| `0x7004d2e2d0` | links a record into the page table at `LD64[x0+0x8]` by index (`x1`-`x0`)>>12 and stores the span `x2`/`x3`... | I |
| `0x7004d2e350` | large-record allocator: rejects `x1` below the heap base `LD64[x0]`>>2 and carves the range out throu... | I |
| `0x7004d2ed20` | heap page accounting: turns the address range into a page index and ORs its bits into the bitmap... | I |
| `0x7004d2fba0` | unreachable trap stub, 8 lines: tail-calls nnmem_nlib_debug_break and does nothing else | C |
| `0x7004d2fbb0` | scans the bitmap words at +`0x858`/+`0x860` for a set page and releases it through the heap hooks, br... | I |
| `0x7004d30050` | releases every page of the bitmap word selected by `x1`: memsets each record and calls `0x7004d304c0`... | I |
| `0x7004d304c0` | releases the deferred block at +`0x28` when it lies below the page end at +`0x18`, then clears it; br... | I |
| `0x7004d30580` | frees the heap range described by `x2`: walks its records, memsets them and unlinks the reservation... | I |
| `0x7004d30980` | unlinks a reserved run: XORs the cookie at `LD64[x0+0x28]` with `LD64[x1+0x38]` and clears the slot | I |
| `0x7004d30ae4` | validated free: checks the page index (`x1`-`x0`)>>12 against `LD64[x0]`, memsets the record and calls... | I |
| `0x7004d30cc0` | page-aligned heap free entry: returns 0xe for a misaligned `x1`, else locks the mutex at +`0x38` and... | I |
| `0x7004d31230` | second page-aligned heap entry: rejects a misaligned `x1` and works under the mutex at +`0x38` via 0x... | I |
| `0x7004d3149c` | lazily sets up the virtual-address state with pthread_once at +`0xce8` and returns the page-aligned... | I |
| `0x7004d31500` | caches the result of `nn::os::IsVirtualAddressMemoryEnabled` in the global byte at +`0xce8` | C |
| `0x7004d31520` | sizes the heap's virtual address space from `nn::os::QueryMemoryInfo`, scanning the memory map with... | C |
| `0x7004d31860` | picks a usable region: walks the entries at `LD64[x0+0x8]` and writes the chosen start/size pair to... | I |
| `0x7004d31a10` | queries the heap's free space: zeroes three stack records, calls `0x7005235f40`/`0x7005235f30` and sc... | I |
| `0x7004d31ba0` | releases a heap reservation: memsets the record at `x0` and calls `0x7004d31d70` to drop the lock pas... | I |
| `0x7004d31d70` | clears the busy byte at +`0x40`, unlocks the mutex at +`0x38`, dispatches the pending call and then n... | I |
| `0x7004d31e40` | block lookup: walks the list at `LD64[x0+0x8]` comparing each entry's +`0x18` size with `LD64[x0+0x0]`;... | I |
| `0x7004d31fb0` | clears the heap bookkeeping: locks the mutex at +`0x38`, memsets the record described by `x1` and not... | I |
| `0x7004d322a0` | frees `x1` in the heap at `x0`: trylocks the mutex at +`0x38` up to `0x258` times, calls `0x7005235eb0` and... | I |
| `0x7004d32440` | trap stub, 8 lines: tail-calls nnmem_nlib_debug_break and returns nothing else | C |
| `0x7004d32450` | trap stub, 5 lines with a 4-byte body: tail-calls nnmem_nlib_debug_break | C |
| `0x7004d32454` | reserves a page-aligned heap region: rejects an unaligned `x2`, allocates virtual and physical page... | I |
| `0x7004d325dc` | releases the region at `x19`: frees the physical pages and the virtual range, clearing the flag at... | I |
| `0x7004d32644` | allocation from a heap record: reads the flags byte `LD8[+0x35]`, takes the mutex at +`0x38` and allo... | I |
| `0x7004d32750` | aligned allocation: counts the set bits of `x2` with the `0x5555`/`0x3333` masks to size the request an... | I |
| `0x7004d3296c` | free of the block at `x1`: returns early for a null `x1`, 0xe unless 8-byte aligned, else frees under... | I |
| `0x7004d32ad8` | validated allocation: rejects a negative or over-`0xbf0` size and a null block, otherwise allocates... | I |
| `0x7004d32c5c` | free of the page holding `x1`: returns early when `x1` is 0, checks the page index against `LD64[heap]`... | I |
| `0x7004d32d0c` | moves a heap block: memcpy's `x2` bytes through the copy hook `0x7005236000` with the heap mutex at +... | I |
| `0x7004d32fe0` | allocates `x2` bytes for the heap holding `x1`: returns `0x16` for a negative or over-`0xbf0` request, el... | I |
| `0x7004d330d4` | packs the two 16-byte argument vectors at `x2` onto the stack and calls the allocator core `0x7004d3`... | I |
| `0x7004d33110` | heap allocator core: allocates through the `nn::nlibsdk::heap` hooks `0x7005235f40`, `0x7005235f30` and... | I |
| `0x7004d33ac0` | thunk into `0x7004d33110`: stages four argument pairs on the stack and passes `LD64[x0+0x0]` as the heap | I |
| `0x7004d33b2c` | heap query: locks the mutex at heap+`0x38` and calls `0x7005235f60` with `x1`, then unlocks; a null hea... | I |
| `0x7004d33bb0` | calls the heap hook `0x7005235f70` under the mutex at +`0x38`, then unlocks; used by the allocator co... | I |
| `0x7004d33c08` | dispatches to the heap hook at `LD64[heap+0x0]`, falling back to `0x7005235e80` for a null pointer; a... | I |
| `0x7004d33c2c` | dispatches to the heap hook at `LD64[heap+0x8]`; a null pointer goes to `0x7005235e80` and a negative... | I |
| `0x7004d33ca4` | forwards a page operation to the heap hook at `LD64[heap+0x20]`; returns 0 when `x1` is null | I |
| `0x7004d33cc4` | forwards a page operation to the heap hook at `LD64[heap+0x10]`; returns 0 when `x1` is null | I |
| `0x7004d33ce4` | forwards to the heap hook at `LD64[heap+0x18]`; returns `0x16` for a negative size and 0 for a null b... | I |
| `0x7004d33d24` | size-change wrapper: guards against a null block and a negative size and calls `0x7005236070` befor... | I |
| `0x7004d33e00` | forwards to the heap hook at `LD64[heap+0x30]`; returns `0x16` for a null block or a negative size | I |
| `0x7004d33e34` | tail-calls the heap hook `0x7005235d60` on `LD64[x0+0x0]` when it is non-null | I |
| `0x7004d33e44` | queries property 0xe through `0x70052360d0` into a local and returns 1 when the value is nonzero | I |
| `0x7004d33e78` | stages the eight stacked arguments at `x29`-`0x50` into the heap record and stores the result at *`x19` | I |
| `0x7004d33fa8` | frees the heap object at `LD64[x0+0x0]` with `0x7005235db0` and clears the slot at *`x19` | I |
| `0x7004d33fd4` | releases the previous object at `LD64[x0+0x0]` and stores the new pointer `x19` into *`x20` | I |
| `0x7004d34004` | move-out: reads the pointer at +0x0 into `x8` and zeroes the slot | I |
| `0x7004d34014` | property dispatcher: picks `0x7005235dc0`, `0x7005235db0` or `0x7005235d60` according to the key `x1` (0x... | I |
| `0x7004d340e8` | zero-initialises the `nn::mem::StandardAllocator` header: +0x0, +0x8, +`0x18`, +`0x20`, +`0x24`, +`0x2c` an... | C |
| `0x7004d34108` | `nn::mem::StandardAllocator` setup: zeroes the same header fields and tail-calls `0x7005236100` with... | C |
| `0x7004d3412c` | tail thunk: runs the `nn::mem::StandardAllocator` setup at `0x7005236100` with `x3` = 0 | C |
| `0x7004d34134` | second constructor variant: zeroes the same header fields and tail-calls `0x7005236100` with `x3` = 0 | C |
| `0x7004d34154` | `nn::mem::StandardAllocator::Initialize:` reserves the TLS slot with `nn::os::SdkAllocateTlsSlot` and... | C |
| `0x7004d34220` | guard thunk: does nothing for a null `x0`, otherwise tail-calls `0x7005235db0` | I |
| `0x7004d3422c` | `nn::mem::StandardAllocator` teardown: frees the TLS slot with `nn::os::FreeTlsSlot` and the backing... | C |
| `0x7004d34270` | builds the thread-local allocator cache: sizes it with `0x7005236080`/`0x70052360f0` and stores it wi... | C |
| `0x7004d3439c` | allocator thunk: tail-calls the `nn::mem::StandardAllocator` allocate at `0x70052340c0` with size `0x10` | C |
| `0x7004d343a4` | frees a block through the allocator at +`0x18`: `0x70052360a0` finds the cache, then it tails `0x70052`... | C |
| `0x7004d34428` | allocate `x2` bytes: rounds to 16, serves it from the TLS cache and falls back to `0x7005235fe0` for... | C |
| `0x7004d345dc` | free variant for a cached block: calls `0x70052360c0` and tail-calls `0x7005236020` when a thread-loc... | C |
| `0x7004d346dc` | realloc: returns 0 for a pointer not 16-byte aligned, otherwise reallocates the block through the... | C |
| `0x7004d347d8` | queries allocator property `0x11` through `0x7005236050` and returns the 8-byte out value | C |
| `0x7004d34820` | queries allocator property `0x12` through `0x7005236050` and returns the 8-byte out value | C |
| `0x7004d34868` | flushes the thread-local allocator cache: gets the TLS value, calls `0x70052360d0` with 0xf and the... | C |
| `0x7004d348bc` | tail thunk: queries property 8 on the allocator object at +`0x18` through `0x7005236050` | C |
| `0x7004d348c8` | collects allocator statistics: gets the TLS cache, calls `0x70052360d0`/`0x7005236060` and returns th... | C |
| `0x7004d34940` | queries property `0x12` with `0x7005236050` and falls back to a second query (key 8) when the first f... | C |
| `0x7004d34990` | allocator query: zeroes three 16-byte stack records and calls `nn::crypto::detail` `0x700522f620` plu... | C |
| `0x7004d34a70` | hashes two 8-byte values through `nn::crypto::detail` and stores the two 64-bit halves at *`x19` | C |
| `0x7004d34ae0` | `nn::mem::NumberLineAllocator::Initialize:` allocates the `0x3988`-byte pool through the caller's fun... | C |
| `0x7004d34cb0` | page walk of the NumberLineAllocator: from `x0`+`0x3950` to `LD64[x0+0x3978]`, calling the block callbacks | C |
| `0x7004d34df4` | stores `x5` into the lock byte at +`0x38` and tail-calls the allocator constructor `0x7005236140` | C |
| `0x7004d34dfc` | releases the allocator: walks the pool with `0x7004d34cb0`, calls the release pointer at `LD64[x19]`... | C |
| `0x7004d34e38` | locks the mutex at +`0x18` with `nn::os::LockMutex`, calls the allocation core `0x7004d34ed0` and unloc... | C |
| `0x7004d34ed0` | NumberLineAllocator allocation core: walks the free lists from `x0`+`0x3978` via `0x7004d37f70` and spl... | C |
| `0x7004d354f8` | free entry: locks the mutex at +`0x18`, calls the free core `0x7004d35590` with `x1`/`x2` and unlocks | C |
| `0x7004d35590` | free core: walks the `0x30`-byte descriptors at `x0`+`0x3978` through `0x7004d37f70` and returns the bloc... | C |
| `0x7004d35bb8` | size-change entry: locks the mutex at +`0x18`, calls the core `0x7004d35c90` with `x2` and unlocks | C |
| `0x7004d35c90` | size-change core: memsets the target and walks the pool with `0x7004d37f70`, moving the block to it... | C |
| `0x7004d36690` | second size-change entry: locks the mutex at +`0x18` and calls `0x7004d35c90` with the four arguments | C |
| `0x7004d36758` | aligned-allocate entry: zeroes the out slot, locks the mutex at +`0x18`, calls `0x7004d36840` and unl... | C |
| `0x7004d36840` | aligned-allocate core: walks the free lists at `x0`+`0x820` via `0x7004d37f70` and calls `0x7004d38230` f... | C |
| `0x7004d373e8` | second aligned-allocate entry: locks the mutex at +`0x18` and calls the core `0x7004d36840` | C |
| `0x7004d374bc` | lookup entry: locks the mutex at +`0x18`, reads `LD64[x20+0x0]` and tail-calls `0x7004d37520` for the a... | C |
| `0x7004d37520` | address tree descent: indexes `LD64[x8+0x20]` with (`x1`>>16)&`0xffff` then (`x1`>>8)&`0xff`, invoking the... | I |
| `0x7004d37954` | iterates the pool's block list under the mutex at +`0x18`, passing `x1`/`x2` to the visitor and unlocking | I |
| `0x7004d37a94` | range query under the mutex at +`0x18`: walks the descriptors for the address `x1` and returns the match | I |
| `0x7004d37bd0` | validates a block header: compares the cookie at `LD64[+0x938]` with `x12` under the mutex at +`0x18` | I |
| `0x7004d37ce0` | second cookie check at +`0x938` against `x12` under the lock at +`0x18`, returning 1 when they match | I |
| `0x7004d37df4` | under the mutex at +`0x18`, reads and clears the pointer at `LD64[x20+0x0]` and returns it in `x8` | I |
| `0x7004d37e54` | returns the 32-bit allocator counter at heap+`0x3980`, read under the mutex at +`0x18` | I |
| `0x7004d37eb0` | scans the `0x30`-byte descriptor array at heap+`0x920` for one whose +`0x938` self-pointer is valid and... | I |
| `0x7004d37f70` | pool walker shared by every NumberLineAllocator path: iterates from `x0`+`0x3950` to `LD64[x0+0x3978]`... | I |
| `0x7004d38230` | aligned slot search: clamps `x1`-1 to `0xff` and walks the `0x30`-byte descriptors at heap+`0x100` counti... | I |
| `0x7004d38400` | `nn::os::InitializeBarrier:` stores the count at +0x0, zeroes +0x2/+0x4 and inits the `nn::os::detai`... | C |
| `0x7004d38440` | `nn::os::FinalizeBarrier:` clears the 16-bit barrier count at +0x0 and returns | C |
| `0x7004d38450` | `nn::os::AwaitBarrier:` bumps the arrival counter at +0x2, compares it with the count at +0x0 and w... | C |
| `0x7004d38500` | `nn::os::InitializeBusyMutex:` writes the initialised byte 1 at +0x0 and zeroes +0x8 and +`0x10` | C |
| `0x7004d38520` | `nn::os::FinalizeBusyMutex:` clears the initialised byte at +0x0 | C |
| `0x7004d38530` | `nn::os::LockBusyMutex:` bumps the thread's nesting count at tpidrro+`0x100` and spins on the lock wo... | C |
| `0x7004d38600` | `nn::os::TryLockBusyMutex:` tail-calls the try-lock at `0x7004d38610` on the lock word at +`0x10` | C |
| `0x7004d38610` | busy-mutex try-lock body: bumps the nesting count at tpidrro+`0x100` and claims the lock word with... | I |
| `0x7004d386f0` | `nn::os::UnlockBusyMutex:` releases the word at +`0x10`, decrements the nesting count and calls `0x700`... | C |
| `0x7004d38720` | `nn::os::FlushDataCache:` sets the per-thread maintenance byte at tpidrro+`0x104`, cleans the `x1` byte... | C |
| `0x7004d38780` | `nn::os::FlushEntireDataCache:` tail-calls `0x7004d701b4` | C |
| `0x7004d38790` | `nn::os::InitializeConditionVariable:` inits the `nn::os::detail` object at +0x4 and sets the initial... | C |
| `0x7004d387c0` | `nn::os::FinalizeConditionVariable:` clears the initialised byte at +0x0 | C |
| `0x7004d387d0` | forwards to `nn::os::detail` `0x70052361f0` with this+0x4 (condition-variable wake path) | C |
| `0x7004d387e0` | forwards to `nn::os::detail` `0x70052361d0` with this+0x4 (condition-variable wake path) | C |
| `0x7004d387f0` | `nn::os::WaitConditionVariable:` checks the caller owns the mutex at `x1` and waits on its `nn::os::de`... | C |
| `0x7004d38860` | `nn::os::TimedWaitConditionVariable:` checks the mutex owner, converts the timeout with `0x700523622`... | C |
| `0x7004d38930` | `nn::os::InitializeEvent:` inits the `nn::os::detail` objects at +`0x1c`/+`0x20` and writes the signal fl... | C |
| `0x7004d38990` | `nn::os::FinalizeEvent:` clears the event flag byte at +`0x13` | C |
| `0x7004d389a0` | `nn::os::SignalEvent:` sets the signalled byte at +`0x10` and wakes the `nn::os::detail` waiters at +`0x1c` | C |
| `0x7004d38a40` | `nn::os::ClearEvent:` clears the signalled byte at +`0x10` between the `nn::os::detail` lock and unlock | C |
| `0x7004d38a70` | `nn::os::WaitEvent:` waits on the `nn::os::detail` object at +`0x1c` until the signalled byte at +`0x10`... | C |
| `0x7004d38af0` | `nn::os::TryWaitEvent:` consumes the signal at +`0x10` when the auto-clear byte at +`0x12` matches | C |
| `0x7004d38b40` | `nn::os::TimedWaitEvent:` converts the `x1` timeout to ticks (`rt_ticks` plus `LD64[+0x78]`+`0x3f0`) and wa... | C |
| `0x7004d38c10` | `nn::os::InitializeMultiWaitHolder:` fills the link fields at +0x0/+`0x10`/+`0x20`/+`0x30` with `x0`+0x8, x... | C |
| `0x7004d38c40` | `nn::os::InitializeLightEvent:` sets the initialised byte at +0x1, the clear-mode flag at +0x0 from... | C |
| `0x7004d38c70` | `nn::os::FinalizeLightEvent:` clears the initialised byte at +0x1 | C |
| `0x7004d38c80` | `nn::os::SignalLightEvent:` sets the state word to 2 with the `0xfa01` tag and wakes the waiters, ass... | C |
| `0x7004d38da0` | `nn::os::ClearLightEvent:` atomically swaps the state word at +0x4 from 2 to 0 | C |
| `0x7004d38de0` | `nn::os::WaitLightEvent:` loops on the light-event state with the tags 1/`0xfa01` and waits via `0x700`... | C |
| `0x7004d38f40` | `nn::os::TryWaitLightEvent:` tries the light event at `x0` without blocking, clearing its state word... | C |
| `0x7004d38fa0` | `nn::os::TimedWaitLightEvent:` waits on the light event at `x0` with a deadline built from `rt_ticks` a... | C |
| `0x7004d39170` | `nn::os::InitializeTimerEvent:` runs the `nn::os::detail` inits on +`0x38` and +`0x3c` and clears the 16-... | C |
| `0x7004d391c0` | `nn::os::FinalizeTimerEvent:` single-byte stub that clears the initialised flag at `x0`+`0x10` | C |
| `0x7004d391d0` | `nn::os::StartOneShotTimerEvent:` converts the span `x1` with `nn::os::ConvertToTimeSpan` and stores th... | C |
| `0x7004d39260` | `nn::os::StartPeriodicTimerEvent:` same arming path as the one-shot timer, keeping the ConvertToTim... | C |
| `0x7004d392f0` | `nn::os::StopTimerEvent:` takes the +`0x38` detail lock, calls `f_70052362e0` and reads the event point... | C |
| `0x7004d39360` | `nn::os::SignalTimerEvent:` skips the conversion when the byte at +`0x12` is set, else signals throug... | C |
| `0x7004d39420` | `nn::os::ClearTimerEvent:` converts `rt_ticks` then calls `f_7005236300` and branches on its low bit to... | C |
| `0x7004d394e0` | `nn::os::WaitTimerEvent:` blocks on the timer event at `x0`, re-checking the tick field at +0x8 until... | C |
| `0x7004d39670` | `nn::os::TryWaitTimerEvent:` one non-blocking check of the timer event at `x0`, bool result from the... | C |
| `0x7004d39750` | `nn::os::InitializeMultiWaitHolder:` writes the self-links at +`0x10`/+`0x20` and the +`0x88` vtable kind... | C |
| `0x7004d39780` | `nn::os::FinalizeInterruptEvent:` clears the flag at `x0`+`0x11` then tail-calls the `nn::os::detail` fin... | C |
| `0x7004d39790` | thin forwarder to the interrupt-event detail helper `f_7005236370`, passing `x0` advanced to +`0x14` | C |
| `0x7004d397a0` | one-store thunk to the `nn::os::detail` interrupt helper `f_7005236390` with `x0` moved on by `0x14` | C |
| `0x7004d397b0` | forwards to `nn::os::detail` `f_70052363b0` after adding `0x14` to `x0` (interrupt-event accessor thunk) | C |
| `0x7004d397c0` | 16-byte thunk that advances `x0` by `0x14` and tail-calls the `nn::os::detail` interrupt helper f_70052... | C |
| `0x7004d397d0` | `nn::os::GetInterruptEventHandle:` returns the 32-bit handle stored at `x0`+`0x14` | C |
| `0x7004d397e0` | `nn::os::InitializeMultiWaitHolder:` builds an interrupt-event holder using the +`0x90` vtable tag an... | C |
| `0x7004d39810` | `nn::os::CreateSystemEvent:` creates the event from `x1` via `f_7004d3e240`, initialises it with `nn::os`... | C |
| `0x7004d39880` | `nn::os::AttachSystemEvent:` attaches the event in `x1` through `f_7005236410` and sets the kind byte a... | C |
| `0x7004d398b0` | `nn::os::AttachReadableHandleToSystemEvent:` shifts the handle `x3` into `x5`, zeroes `x3`/`x4` and records... | C |
| `0x7004d398f0` | `nn::os::AttachWritableHandleToSystemEvent:` shifts `x1`..`x3` into `x3`..`x5`, zeroes `x1`/`x2` and calls f_70... | C |
| `0x7004d39930` | bare tail-call to the `nn::os::detail` system-event helper `f_7005236440`, arguments untouched | C |
| `0x7004d39940` | 16-byte thunk whose only operation is the tail call into `nn::os::detail` `f_7005236460` | C |
| `0x7004d39950` | `nn::os::DestroySystemEvent:` clears the kind byte +`0x28` and dispatches to FinalizeEvent (1) or f_7... | C |
| `0x7004d39980` | `nn::os::WaitSystemEvent:` switches on the kind byte at +`0x28` between `nn::os::WaitEvent` and the det... | C |
| `0x7004d399b0` | `nn::os::TryWaitSystemEvent:` kind dispatch at +`0x28` between `nn::os::TryWaitEvent` and the detail tr... | C |
| `0x7004d399e0` | `nn::os::TimedWaitSystemEvent:` kind dispatch at +`0x28` to `nn::os::TimedWaitEvent` or `f_70052364c0`, a... | C |
| `0x7004d39a10` | `nn::os::SignalSystemEvent:` signals a kind-1 event with `nn::os::SignalEvent` or a kind-2 one with f... | C |
| `0x7004d39a40` | `nn::os::ClearSystemEvent:` kind dispatch at +`0x28` between `nn::os::ClearEvent` and the detail clear... | C |
| `0x7004d39a70` | 16-byte forwarder: tail-calls `nn::os::detail` `f_7005236520` with the caller's arguments | C |
| `0x7004d39a80` | 16-byte forwarder to the `nn::os::detail` routine `f_7005236540`, register state unchanged | C |
| `0x7004d39a90` | holder init for message-queue events: inspects the kind at `x1`+`0x28`, links `x0`, then tail-calls nn:... | C |
| `0x7004d39b00` | `nn::os::InitializeMessageQueue:` runs detail inits on +`0x38`/+`0x3c`/+`0x40` and writes the buffer and... | C |
| `0x7004d39b70` | `nn::os::FinalizeMessageQueue:` clears the initialised byte at `x0`+`0x34` | C |
| `0x7004d39b80` | `nn::os::SendMessageQueue:` waits while the counts at +`0x28` are full, then pushes through the list... | C |
| `0x7004d39c40` | `nn::os::TrySendMessageQueue:` single non-blocking push into `x0`, returning early when the counts at... | C |
| `0x7004d39cf0` | `nn::os::TimedSendMessageQueue:` builds a deadline from `rt_ticks` and the span `x2` before pushing int... | C |
| `0x7004d39e20` | `nn::os::JamMessageQueue:` enqueues into `x0` through the +`0x3c` list, comparing the counts at +`0x28` f... | C |
| `0x7004d39ee0` | `nn::os::TryJamMessageQueue:` one attempt to jam a message into `x0`, bailing out when the counts at... | C |
| `0x7004d39f90` | `nn::os::TimedJamMessageQueue:` timed jam whose deadline comes from `rt_ticks` and the span `x2` | C |
| `0x7004d3a0c0` | `nn::os::ReceiveMessageQueue:` waits for the count at +`0x2c` to become non-zero and takes the head o... | C |
| `0x7004d3a170` | `nn::os::TryReceiveMessageQueue:` pops one message when +`0x2c` is non-zero and returns immediately o... | C |
| `0x7004d3a220` | `nn::os::TimedReceiveMessageQueue:` waits for a message at `x0` until the `rt_ticks` deadline built fro... | C |
| `0x7004d3a360` | `nn::os::PeekMessageQueue:` waits until a message exists, then copies the head of the +`0x40` list to... | C |
| `0x7004d3a3d0` | `nn::os::TryPeekMessageQueue:` single look at the message count +`0x2c` and the head pointer at +`0x20` | C |
| `0x7004d3a430` | `nn::os::TimedPeekMessageQueue:` peek with a timeout, deadline taken from `rt_ticks` plus the span `x2` | C |
| `0x7004d3a520` | `nn::os::InitializeMultiWaitHolder` for light message queues: fills the holder links when `x2` is 1 o... | C |
| `0x7004d3a590` | `nn::os::InitializeLightMessageQueue:` stores buffer `x1` at +0x0 and capacity `x2` at +0x8, zeroing th... | C |
| `0x7004d3a5c0` | `nn::os::FinalizeLightMessageQueue:` clears the initialised byte at `x0`+`0x14` | C |
| `0x7004d3a5d0` | `nn::os::SendLightMessageQueue:` calls the shared push helper `f_7004d3a6c0` and raises a `nn::diag` as... | C |
| `0x7004d3a6c0` | shared light-queue push helper: reads the core id from tpidrro+`0x100` and takes the per-core lock... | I |
| `0x7004d3a8e0` | `nn::os::TrySendLightMessageQueue:` one non-blocking push into the light queue at `x0` using the core... | C |
| `0x7004d3aab0` | `nn::os::TimedSendLightMessageQueue:` builds a deadline with `rt_ticks` and then calls the push helpe... | C |
| `0x7004d3ac20` | `nn::os::JamLightMessageQueue:` delegates to `f_7004d3ad10` and reports failure through the `nn::diag`... | C |
| `0x7004d3ad10` | shared light-queue jam helper behind the Jam wrappers: core id from tpidrro+`0x100`, then the lock... | I |
| `0x7004d3af30` | `nn::os::TryJamLightMessageQueue:` attempted jam into the light queue at `x0` without waiting, core l... | C |
| `0x7004d3b100` | `nn::os::TimedJamLightMessageQueue:` timed jam that goes through the helper `f_7004d3ad10` after a rt... | C |
| `0x7004d3b270` | `nn::os::ReceiveLightMessageQueue:` calls the shared pop helper `f_7004d3b370` and asserts through nn... | C |
| `0x7004d3b370` | shared light-queue pop helper for the Receive wrappers: core id at tpidrro+`0x100` and the queue lo... | I |
| `0x7004d3b590` | `nn::os::TryReceiveLightMessageQueue:` non-blocking pop from the light queue at `x0`, TLS core id and... | C |
| `0x7004d3b760` | `nn::os::TimedReceiveLightMessageQueue:` pop with a deadline from `rt_ticks` feeding the `f_7004d3b370`... | C |
| `0x7004d3b8e0` | `nn::os::PeekLightMessageQueue:` calls the peek helper `f_7004d3b9e0` and reports failure through nn:... | C |
| `0x7004d3b9e0` | shared light-queue peek helper returning a bool; the only external call is `f_7004d7021c`, and both... | I |
| `0x7004d3bb50` | `nn::os::TryPeekLightMessageQueue:` single look at the light queue at `x0`, returning 0 or 1 without... | C |
| `0x7004d3bc80` | `nn::os::TimedPeekLightMessageQueue:` timed peek that computes a deadline from `rt_ticks` before call... | C |
| `0x7004d3be00` | `nn::os::InitializeMultiWait:` zeroes the list head at +`0x18`, self-links +0x8, runs a detail init a... | C |
| `0x7004d3be40` | `nn::os::FinalizeMultiWait:` writes 0 to the guard byte at `x0`+0x0 | C |
| `0x7004d3be50` | `nn::os::WaitAny:` forwards the multi-wait at `x0`+0x8 with `x2`=1 to `f_7005236630` and returns the hold... | C |
| `0x7004d3be90` | `nn::os::TryWaitAny:` same `f_7005236630` call on `x0`+0x8 with the non-blocking flag `x2`=0 | C |
| `0x7004d3bed0` | `nn::os::TimedWaitAny:` calls `f_7005236630` with `x2`=0 and the caller's timeout in `x3`, returning the... | C |
| `0x7004d3bf10` | empty function, 8 lines: prologue and return only, no operations; its 3 trap sites were dropped a... | I |
| `0x7004d3bf20` | `nn::os::LinkMultiWaitHolder:` splices holder `x1` into the list anchored at `x0` and records the owner... | C |
| `0x7004d3bf50` | `nn::os::UnlinkMultiWaitHolder:` removes the holder from its list unless +`0x28` equals `x0`+0x8, then... | C |
| `0x7004d3bf90` | `nn::os::UnlinkAllMultiWaitHolder:` loops the list at +`0x10` clearing the owner field +`0x20` of every... | C |
| `0x7004d3bfe0` | `nn::os::MoveAllMultiWaitHolder:` walks the list at `x1`+`0x10` and repoints each holder's +`0x20` to `x0`+0x8 | C |
| `0x7004d3c050` | `nn::os::SetMultiWaitHolderUserData:` stores the user value `x1` at `x0`+`0x38` | C |
| `0x7004d3c060` | `nn::os::GetMultiWaitHolderUserData:` returns the user value kept at `x0`+`0x38` | C |
| `0x7004d3c070` | `nn::os::InitializeMultiWaitHolder:` builds a handle holder with the +`0xb0` vtable tag, handle `x1` at... | C |
| `0x7004d3c0a0` | `nn::os::InitializeMutex:` runs the detail init on +`0x18` and stores the recursive flag `x1` and the o... | C |
| `0x7004d3c0f0` | `nn::os::FinalizeMutex:` clears the initialised byte at `x0`+0x0 | C |
| `0x7004d3c100` | `nn::os::LockMutex:` bumps the count at +0x8 when the owner at +`0x10` is already this thread at tpid... | C |
| `0x7004d3c150` | `nn::os::TryLockMutex:` compares the owner at +`0x10` with the current thread, then calls `f_700523668`... | C |
| `0x7004d3c1c0` | `nn::os::UnlockMutex:` decrements the recursion count at +0x8, clears the owner +`0x10` and releases... | C |
| `0x7004d3c1e0` | `nn::os::IsMutexLockedByCurrentThread:` 1 when the owner at +`0x10` equals the thread at tpidrro+`0x1f8` | C |
| `0x7004d3c200` | `nn::os::GenerateRandomBytes:` locks the global at +`0x940`, checks the ready byte +`0xcf0`, fills the... | C |
| `0x7004d3c280` | `nn::os::InitializeReaderWriterLock:` runs the detail inits on +`0x24`/+`0x28` and zeroes the reader co... | C |
| `0x7004d3c2d0` | `nn::os::FinalizeReaderWriterLock:` clears the initialised byte at `x0`+`0x10` | C |
| `0x7004d3c2e0` | 16-byte forwarder to the reader/writer lock detail routine `f_70052366a0` | C |
| `0x7004d3c2f0` | one-instruction thunk: tail-calls `nn::os::detail` `f_70052366b0` with `x0` unchanged | C |
| `0x7004d3c300` | tail-call thunk into `nn::os::detail` `f_70052366c0`, third reader/writer lock wrapper in this run | C |
| `0x7004d3c310` | forwards to the `nn::os::detail` lock routine `f_70052366d0` without touching the arguments | C |
| `0x7004d3c320` | bare tail call to `nn::os::detail` `f_70052366f0`, the fifth reader/writer lock wrapper here | C |
| `0x7004d3c330` | `nn::os::ReleaseWriteLock:` proceeds only when the owner at +`0x18` is the thread at tpidrro+`0x1f8`, e... | C |
| `0x7004d3c360` | `nn::os::IsReadLockHeld:` tests the low 10 bits of the 16-bit field at +0x4 and the counter at +0xc | C |
| `0x7004d3c390` | `nn::os::IsWriteLockHeldByCurrentThread:` compares the owner at +`0x18` with tpidrro+`0x1f8` and tests... | C |
| `0x7004d3c3c0` | `nn::os::IsReaderWriterLockOwnerThread:` returns whether the owner at +`0x18` is the current thread | C |
| `0x7004d3c3d8` | 4-byte thunk whose body is only tail `f_7005236720`, the condition-variable detail helper | C |
| `0x7004d3c3dc` | condition-variable wait entry: validates the mutex through `f_7005232c50` then tail-calls the inter... | C |
| `0x7004d3c414` | condition-variable wait body: waits under a `rt_ticks` deadline when `x21` is non-zero, using the +0x... | C |
| `0x7004d3c4cc` | condition-variable notify: checks `f_7005236740`, clears the waiter count at +0x4 and wakes one thr... | C |
| `0x7004d3c528` | timed condition-variable notify: waits with a `rt_ticks` deadline when `x21` is set, then tail-calls... | C |
| `0x7004d3c600` | 4-byte forwarder: tail-calls `nn::os::detail` `f_70052361f0`, the condition-variable wake routine | C |
| `0x7004d3c604` | 4-byte forwarder to `nn::os::detail` `f_70052361d0` on the condition-variable unlock path | C |
| `0x7004d3c608` | 4-byte thunk into `nn::os::detail` `f_7005236760`, the SdkMutex handle validator | C |
| `0x7004d3c60c` | 4-byte forwarder to `nn::os::detail` `f_7005236780`, the SdkRecursiveMutex handle validator | C |
| `0x7004d3c610` | SdkMutexType lock: validates the handle with `f_7005236760`, then tail-calls the `nn::os::detail` loc... | C |
| `0x7004d3c63c` | SdkMutexType try-lock: validates with `f_7005236760` then tail-calls the detail try-lock `f_7005236680` | C |
| `0x7004d3c668` | SdkMutexType unlock: validates the handle then tail-calls the detail unlock `f_70052361c0` | C |
| `0x7004d3c694` | 5-line thunk to `nn::os::detail` `f_7005236760`, reached from the failed SdkMutexType unlock check | C |
| `0x7004d3c698` | SdkRecursiveMutexType constructor: calls `f_7005236780` and then zeroes the recursion count at +0x4 | C |
| `0x7004d3c6bc` | SdkRecursiveMutexType lock: validates, calls the detail lock `f_70052361a0` and increments the recu... | C |
| `0x7004d3c6fc` | SdkRecursiveMutexType try-lock: calls `f_7005236680` and, on success, increments the count at +0x4 | C |
| `0x7004d3c754` | SdkRecursiveMutexType unlock: decrements the count at +0x4 and tail-calls the detail unlock only... | C |
| `0x7004d3c7a0` | `nn::os::InitializeSemaphore:` runs detail inits on +`0x1c` and +`0x20` and stores the initial `x1` and m... | C |
| `0x7004d3c7f0` | `nn::os::FinalizeSemaphore:` clears the initialised byte at `x0`+`0x10` | C |
| `0x7004d3c800` | `nn::os::AcquireSemaphore:` holds the +`0x1c` lock and waits on the +`0x20` condition while the count a... | C |
| `0x7004d3c860` | `nn::os::TryAcquireSemaphore:` decrements the count at +`0x14` when it is non-zero and returns withou... | C |
| `0x7004d3c8b0` | `nn::os::TimedAcquireSemaphore:` acquire bounded by the `rt_ticks` deadline from the span `x1`, waiting... | C |
| `0x7004d3c990` | `nn::os::ReleaseSemaphore:` adds one to the count at +`0x14` and wakes a waiter through `f_70052361f0` | C |
| `0x7004d3ca00` | `nn::os::ReleaseSemaphore:` adds the release count `x1` to +`0x14` and wakes the waiters on the +`0x20` c... | C |
| `0x7004d3ca70` | `nn::os::GetCurrentSemaphoreCount:` returns the 32-bit count at `x0`+`0x14` | C |
| `0x7004d3ca80` | `nn::os::InitializeMultiWaitHolder:` builds a semaphore holder with the +`0xb8` vtable tag and `x1` as... | C |
| `0x7004d3cab0` | `nn::os::InitializeLightSemaphore:` stores init `x1` and max `x2` at +0x4/+0x8, zeroes the count +`0x10`... | C |
| `0x7004d3cae0` | `nn::os::FinalizeLightSemaphore:` clears the initialised byte at `x0`+0x0 | C |
| `0x7004d3caf0` | `nn::os::AcquireLightSemaphore:` spins on the count at +`0x10` under the light lock at +`0x18`, asserti... | C |
| `0x7004d3cce0` | `nn::os::TryAcquireLightSemaphore:` one attempt at the light semaphore at `x0`, returning 0 or 1 from... | C |
| `0x7004d3cdf0` | `nn::os::TimedAcquireLightSemaphore:` light-semaphore acquire bounded by a `rt_ticks` deadline, then... | C |
| `0x7004d3d040` | `nn::os::ReleaseLightSemaphore:` raises the count at +`0x10` under the +`0x18` lock and wakes one waite... | C |
| `0x7004d3d1d0` | `nn::os::ReleaseLightSemaphore:` bulk release of the `x1` permits, adding them to +`0x10` and waking th... | C |
| `0x7004d3d370` | `nn::os::GetCurrentLightSemaphoreCount:` reads the count at +`0x10` under the light lock and returns it | C |
| `0x7004d3d480` | `nn::os::CreateThread:` shifts `x6` to `x7` and `x5` to `x6`, then tail-calls `f_70052367d0` with [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d4b0` | `nn::os::CreateThread` core-number form: maps `x5` to `x6` and passes [`x8`+`0x78`]+`0xf0` as `x0` to `f_70052367e0` | C |
| `0x7004d3d4e0` | `nn::os::DestroyThread:` tail-calls `f_70052367f0` with the internal thread object at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d500` | `nn::os::StartThread:` loads the internal thread at [`x8`+`0x78`]+`0xf0` and tail-calls `f_7005236800` | C |
| `0x7004d3d520` | `nn::os::SetThreadName:` checks the name bytes of `x1`, copies them with memcpy into the thread and a... | C |
| `0x7004d3d770` | `nn::os::SetThreadNamePointer:` stores the name pointer `x1` at thread +`0x1a0` and tail-calls the deta... | C |
| `0x7004d3d7a0` | `nn::os::GetThreadNamePointer:` returns the name pointer stored at thread +`0x1a0` | C |
| `0x7004d3d7b0` | `nn::os::GetCurrentThread:` returns the per-thread pointer kept at tpidrro+`0x1f8` | C |
| `0x7004d3d7c0` | `nn::os::ChangeThreadPriority:` locks +`0x1a8`, reads the base priority at +`0x44` and calls `f_70052368`... | C |
| `0x7004d3d820` | `nn::os::GetThreadPriority:` returns the 16-bit priority at `x0`+`0x44` | C |
| `0x7004d3d830` | `nn::os::GetThreadCurrentPriority:` tail-calls `f_7005236890` with the internal thread at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d850` | `nn::os::YieldThread:` tail-calls `f_70052368a0` with the internal thread object at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d860` | 16-byte forwarder into `nn::os::detail` `f_70052368b0`, no argument changes | C |
| `0x7004d3d870` | `nn::os::TryWaitThread:` tail-calls `f_70052368c0` with the thread object at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d890` | `nn::os::WaitThread:` loads [`x8`+`0x78`]+`0xf0` and tail-calls the detail wait `f_70052368d0` | C |
| `0x7004d3d8b0` | `nn::os::GetCurrentCoreNumber:` tail-calls `f_70052368e0` with the internal thread at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d8c0` | `nn::os::GetCurrentProcessorNumber:` identical body to the core-number getter, tail-calling f_70052... | C |
| `0x7004d3d8d0` | `nn::os::InitializeMultiWaitHolder:` builds a thread holder with the +`0xc0` vtable tag and the threa... | C |
| `0x7004d3d900` | `nn::os::SetThreadCoreMask:` moves the mask `x1` into `x2` and tail-calls `f_7005236900` on the thread at... | C |
| `0x7004d3d920` | `nn::os::GetThreadCoreMask:` tail-calls `f_7005236920` with the thread object at [`x8`+`0x78`]+`0xf0` | C |
| `0x7004d3d940` | `nn::os::GetThreadAvailableCoreMask:` tail-calls `f_7005236930` with the internal thread at [`x8`+`0x78`]... | C |
| `0x7004d3d950` | `nn::os::GetThreadId:` returns the 64-bit thread id kept at `x0`+`0x1b8` | C |
| `0x7004d3d960` | `nn::os::QuickExit:` computes the internal thread at [`x8`+`0x78`]+`0xf0` and calls then tail-calls f_700... | C |
| `0x7004d3d978` | 12-byte thunk: calls `f_7004d3d984` and then tail-calls the same address; its only caller is `nn::os`... | I |
| `0x7004d3d984` | exit thunk: calls musl quick_exit with status 0; three trap sites follow, so the tail after it is... | C |
| `0x7004d3d9a0` | `nn::os::GetSystemTick:` returns the host tick counter through `rt_ticks` | C |
| `0x7004d3d9b0` | `nn::os::GetSystemTickOrdered:` two seq_cst fences, then `rt_ticks`, then a third fence | C |
| `0x7004d3d9d0` | `nn::os::GetSystemTickFrequency:` returns the constant tick rate `0x1240000` | C |
| `0x7004d3d9e0` | `nn::os::ConvertToTimeSpan:` tail-calls `f_7005236980` with the +`0x3f0` conversion state from [`x8`+`0x78`] | C |
| `0x7004d3da00` | `nn::os::ConvertToTick:` tail-calls `nn::os::detail` `f_7005236220` with the +`0x3f0` conversion state | C |
| `0x7004d3da20` | 16-byte forwarder to `nn::os::detail` `f_70052369a0`, arguments passed through | C |
| `0x7004d3da30` | 16-byte forwarder to `nn::os::detail` `f_70052369c0` with `x0` untouched | C |
| `0x7004d3da40` | `nn::os::CloseNativeHandle:` returns at once for handle 0, else calls `f_7004d700e4` and raises the n... | C |
| `0x7004d3da80` | empty function, 9 lines: prologue and return only, no operations; the dossier names it `nn::dd::Ge`... | I |
| `0x7004d3da90` | empty function, 9 lines: prologue and return only, no operations; the dossier names it `nn::os::Ge`... | I |
| `0x7004d3daa0` | nnosCreateThread: calls `nn::os::CreateThread` and masks the returned handle down to `0x3fffff` | C |
| `0x7004d3dac0` | nnosCreateThreadWithCoreNumber: calls `nn::os::CreateThread` through `f_70052323f0` and masks the han... | C |
| `0x7004d3dae0` | bare tail call to the internal `nn::os::DestroyThread` routine `f_70052323d0` | C |
| `0x7004d3daf0` | 16-byte thunk forwarding to the internal `nn::os::StartThread` routine `f_7005232410` | C |
| `0x7004d3db00` | thin forwarder to the internal `nn::os::GetCurrentThread` routine `f_70052330d0` | C |
| `0x7004d3db10` | forwards to the internal `nn::os::WaitThread` routine `f_7005232420` with the caller arguments intact | C |
| `0x7004d3db20` | forwards to the internal `nn::os::YieldThread` routine `f_70052359e0` | C |
| `0x7004d3db30` | forwards to the internal `nn::os::SleepThread` routine `f_7005233f90`, no argument changes | C |
| `0x7004d3db40` | forwards to the internal `nn::os::ChangeThreadPriority` routine `f_7005236850` | C |
| `0x7004d3db50` | forwards to the internal `nn::os::GetThreadPriority` routine `f_7005236870` | C |
| `0x7004d3db60` | forwards to the internal `nn::os::GetThreadCurrentPriority` routine `f_7005236880` | C |
| `0x7004d3db70` | forwards to the internal `nn::os::SetThreadName` routine `f_7005236810` | C |
| `0x7004d3db80` | forwards to the internal `nn::os::SetThreadNamePointer` routine `f_7005236830` | C |
| `0x7004d3db90` | forwards to the internal `nn::os::GetThreadNamePointer` routine `f_7005236840` | C |
| `0x7004d3dba0` | forwards to the core-number query `f_7005235be0`; first of the two GetCurrentCoreNumber thunks here | C |
| `0x7004d3dbb0` | second GetCurrentCoreNumber thunk, the same single tail call to `f_7005235be0` as its neighbour | C |
| `0x7004d3dbc0` | forwards to the internal `nn::os::SetThreadCoreMask` routine `f_70052368f0` | C |
| `0x7004d3dbd0` | forwards to the internal `nn::os::GetThreadCoreMask` routine `f_7005236910` | C |
| `0x7004d3dbe0` | nnosQuickExit: calls `nn::os::QuickExit` through `f_7005236940` and then returns to its caller | C |
| `0x7004d3dbf0` | forwards to the internal `nn::os::InitializeMultiWaitHolder` routine `f_7005232320` | C |
| `0x7004d3dc00` | forwards to the internal `nn::os::InitializeSemaphore` routine `f_7005235b00` | C |
| `0x7004d3dc10` | forwards to the internal `nn::os::FinalizeSemaphore` routine `f_7005235ba0` | C |
| `0x7004d3dc20` | forwards to the internal `nn::os::AcquireSemaphore` routine `f_7005235b20` | C |
| `0x7004d3dc30` | forwards to the internal `nn::os::TryAcquireSemaphore` routine `f_7005235b30` | C |
| `0x7004d3dc40` | forwards to the internal `nn::os::TimedAcquireSemaphore` routine `f_7005235b50` | C |
| `0x7004d3dc50` | forwards to the internal single-release `nn::os::ReleaseSemaphore` routine `f_7005235b70` | C |
| `0x7004d3dc60` | forwards to the internal counted `nn::os::ReleaseSemaphore` routine `f_7005235b80` | C |
| `0x7004d3dc70` | forwards to the internal `nn::os::GetCurrentSemaphoreCount` routine `f_70052367c0` | C |
| `0x7004d3dc80` | forwards to the internal `nn::os::InitializeMultiWaitHolder` routine `f_7005232300` | C |
| `0x7004d3dc90` | forwards to the internal `nn::os::InitializeTimerEvent` routine `f_7005236280` | C |
| `0x7004d3dca0` | forwards to the internal `nn::os::FinalizeTimerEvent` routine `f_7005236290` | C |
| `0x7004d3dcb0` | forwards to the internal `nn::os::StartOneShotTimerEvent` routine `f_70052362a0` | C |
| `0x7004d3dcc0` | forwards to the internal `nn::os::StartPeriodicTimerEvent` routine `f_70052362c0` | C |
| `0x7004d3dcd0` | `nn::os` forwarding stub for StopTimerEvent: tail-calls `f_70052362d0` and does nothing else | C |
| `0x7004d3dce0` | `nn::os::SignalTimerEvent` thunk: a single tail call into `f_70052362f0`, no other work | C |
| `0x7004d3dcf0` | thin `nn::os` shim: forwards to ClearTimerEvent by tail-calling `f_7005236310` | C |
| `0x7004d3dd00` | forwarding entry for `nn::os::WaitTimerEvent:` tail-calls `f_7005236320` unchanged | C |
| `0x7004d3dd10` | `nn::os::TryWaitTimerEvent` stub: tail-calls `f_7005236330` and returns its result | C |
| `0x7004d3dd20` | `nn::os::InitializeMultiWaitHolder` variant: tail-calls `f_7005232330` for one holder type | C |
| `0x7004d3dd30` | `nn::os::InitializeMutex` stub: tail-call forward to `f_7005231df0` | C |
| `0x7004d3dd40` | `nn::os::FinalizeMutex` stub: tail-call forward to `f_7005231e70` | C |
| `0x7004d3dd50` | `nn::os::LockMutex` thunk: one tail call to `f_7005231e40`, 16-byte stub with 3 trap sites | C |
| `0x7004d3dd60` | `nn::os::TryLockMutex` thunk: tail-calls `f_7005231e30` and passes the arguments straight through | C |
| `0x7004d3dd70` | `nn::os::UnlockMutex` thunk: tail-calls `f_7005231e50` and returns its result | C |
| `0x7004d3dd80` | forwarder to `nn::os::InitializeConditionVariable` via a tail call to `f_70052322c0` | C |
| `0x7004d3dd90` | forwarder to `nn::os::FinalizeConditionVariable` via a tail call to `f_7005231e60` | C |
| `0x7004d3dda0` | `nn::os::SignalConditionVariable` stub: tail-calls `f_70052322d0` with the mutex object unchanged | C |
| `0x7004d3ddb0` | `nn::os::BroadcastConditionVariable` stub: tail-calls `f_7005236200` | C |
| `0x7004d3ddc0` | `nn::os::WaitConditionVariable` stub: tail-calls `f_70052322e0` with arguments unchanged | C |
| `0x7004d3ddd0` | `nn::os::TimedWaitConditionVariable` stub: tail-calls `f_7005236210` | C |
| `0x7004d3dde0` | nnosCreateSystemEvent: calls `nn::os::CreateSystemEvent` then masks its result with `0x3fffff` | C |
| `0x7004d3de00` | `nn::os::AttachSystemEvent` stub: tail-calls `f_7005236400` | C |
| `0x7004d3de10` | `nn::os::AttachReadableHandleToSystemEvent` stub: tail-calls `f_7005233f10` | C |
| `0x7004d3de20` | `nn::os::AttachWritableHandleToSystemEvent` stub: tail-calls `f_7005236420` | C |
| `0x7004d3de30` | `nn::os::DetachReadableHandleOfSystemEvent` stub: tail-calls `f_7005236430` | C |
| `0x7004d3de40` | `nn::os::DetachWritableHandleOfSystemEvent` stub: tail-calls `f_7005236450` | C |
| `0x7004d3de50` | `nn::os::DestroySystemEvent` stub: tail-calls `f_7005234fa0` | C |
| `0x7004d3de60` | `nn::os::WaitSystemEvent` stub: tail-calls `f_7005234f80` and returns its result | C |
| `0x7004d3de70` | `nn::os::TryWaitSystemEvent` stub: tail-calls `f_7005236490` | C |
| `0x7004d3de80` | `nn::os::TimedWaitSystemEvent` stub: tail-calls `f_70052364b0` with a timeout argument | C |
| `0x7004d3de90` | `nn::os::SignalSystemEvent` stub: tail-calls `f_70052364d0` | C |
| `0x7004d3dea0` | `nn::os::ClearSystemEvent` stub: tail-calls `f_70052364f0` | C |
| `0x7004d3deb0` | `nn::os::GetReadableHandleOfSystemEvent` stub: tail-calls `f_7005236510` to return the handle | C |
| `0x7004d3dec0` | `nn::os::GetWritableHandleOfSystemEvent` stub: tail-calls `f_7005236530` to return the handle | C |
| `0x7004d3ded0` | second `nn::os::InitializeMultiWaitHolder` variant: tail-calls `f_7005232310` | C |
| `0x7004d3dee0` | `nn::os::InitializeEvent` stub: tail-calls `f_7005231dd0` | C |
| `0x7004d3def0` | `nn::os::FinalizeEvent` stub: tail-calls `f_7005231e90` | C |
| `0x7004d3df00` | `nn::os::WaitEvent` stub: tail-calls `f_7005236250` and passes the event in `x0` | C |
| `0x7004d3df10` | `nn::os::TimedWaitEvent` stub: tail-calls `f_7005236260` with the timeout forwarded | C |
| `0x7004d3df20` | `nn::os::TryWaitEvent` stub: tail-calls `f_7005232370` | C |
| `0x7004d3df30` | `nn::os::SignalEvent` stub: tail-calls `f_7005231e10` | C |
| `0x7004d3df40` | `nn::os::ClearEvent` stub: tail-calls `f_7005231f00` | C |
| `0x7004d3df50` | third `nn::os::InitializeMultiWaitHolder` variant: tail-calls `f_7005231d80` | C |
| `0x7004d3df60` | `nn::os::FinalizeInterruptEvent` stub: tail-calls `f_7005236340` | C |
| `0x7004d3df70` | `nn::os::WaitInterruptEvent` stub: tail-calls `f_7005236380` | C |
| `0x7004d3df80` | `nn::os::TimedWaitInterruptEvent` stub: tail-calls `f_70052363c0` | C |
| `0x7004d3df90` | `nn::os::TryWaitInterruptEvent` stub: tail-calls `f_70052363a0` | C |
| `0x7004d3dfa0` | `nn::os::ClearInterruptEvent` stub: tail-calls `f_7005236360` | C |
| `0x7004d3dfb0` | fourth `nn::os::InitializeMultiWaitHolder` variant: tail-calls `f_70052363e0` | C |
| `0x7004d3dfc0` | `nn::os::InitializeMessageQueue` stub: tail-calls `f_7005236550` | C |
| `0x7004d3dfd0` | `nn::os::FinalizeMessageQueue` stub: tail-calls `f_7005236560` | C |
| `0x7004d3dfe0` | `nn::os::SendMessageQueue` stub: tail-calls `f_7005236570` and returns its result | C |
| `0x7004d3dff0` | `nn::os::TrySendMessageQueue` stub: tail-calls `f_7005236580` | C |
| `0x7004d3e000` | `nn::os::TimedSendMessageQueue` stub: tail-calls `f_7005236590` | C |
| `0x7004d3e010` | `nn::os::JamMessageQueue` stub: tail-calls `f_70052365a0` | C |
| `0x7004d3e020` | `nn::os::TryJamMessageQueue` stub: tail-calls `f_70052365b0` | C |
| `0x7004d3e030` | `nn::os::TimedJamMessageQueue` stub: tail-calls `f_70052365c0` | C |
| `0x7004d3e040` | `nn::os::ReceiveMessageQueue` stub: tail-calls `f_70052365d0` | C |
| `0x7004d3e050` | `nn::os::TryReceiveMessageQueue` stub: tail-calls `f_70052365e0` | C |
| `0x7004d3e060` | `nn::os::TimedReceiveMessageQueue` stub: tail-calls `f_70052365f0` | C |
| `0x7004d3e070` | `nn::os::PeekMessageQueue` stub: tail-calls `f_7005236600` | C |
| `0x7004d3e080` | `nn::os::TryPeekMessageQueue` stub: tail-calls `f_7005236610` | C |
| `0x7004d3e090` | `nn::os::TimedPeekMessageQueue` stub: tail-calls `f_7005236620` | C |
| `0x7004d3e0a0` | fifth `nn::os::InitializeMultiWaitHolder` variant: tail-calls `f_70052322f0` | C |
| `0x7004d3e0b0` | `nn::os::InitializeMultiWait` stub: tail-calls `f_7005232150` | C |
| `0x7004d3e0c0` | `nn::os::FinalizeMultiWait` stub: tail-calls `f_7005232170` | C |
| `0x7004d3e0d0` | `nn::os::WaitAny` stub: tail-calls `f_7005232190` | C |
| `0x7004d3e0e0` | `nn::os::TryWaitAny` stub: tail-calls `f_70052321c0` | C |
| `0x7004d3e0f0` | `nn::os::TimedWaitAny` stub: tail-calls `f_7005236640` | C |
| `0x7004d3e100` | `nn::os::FinalizeMultiWaitHolder` stub: tail-calls `f_7005232140` | C |
| `0x7004d3e110` | `nn::os::LinkMultiWaitHolder` stub: tail-calls `f_7005232180` | C |
| `0x7004d3e120` | `nn::os::UnlinkMultiWaitHolder` stub: tail-calls `f_7005232130` | C |
| `0x7004d3e130` | `nn::os::UnlinkAllMultiWaitHolder` stub: tail-calls `f_7005236650` | C |
| `0x7004d3e140` | `nn::os::MoveAllMultiWaitHolder` stub: tail-calls `f_7005236660` | C |
| `0x7004d3e150` | `nn::os::SetMultiWaitHolderUserData` stub: tail-calls `f_7005232120` | C |
| `0x7004d3e160` | `nn::os::GetMultiWaitHolderUserData` stub: tail-calls `f_70052321b0` | C |
| `0x7004d3e170` | `nn::os::CloseNativeHandle` stub: tail-calls `f_7005233f00` | C |
| `0x7004d3e180` | `nn::os::GetSystemTick` stub: tail-calls `f_7005232470` to read the tick counter | C |
| `0x7004d3e190` | `nn::os::GetSystemTickOrdered` stub: tail-calls `f_7005236960` | C |
| `0x7004d3e1a0` | `nn::os::GetSystemTickFrequency` stub: tail-calls `f_7005236970` | C |
| `0x7004d3e1b0` | `nn::os::ConvertToTimeSpan` stub: tail-calls `f_7005232480` | C |
| `0x7004d3e1c0` | `nn::os::ConvertToTick` stub: tail-calls `f_7005236990` | C |
| `0x7004d3e1d0` | os-detail shim that calls `nn::diag::detail` (`f_700522f3d0`) with no argument setup and returns | C |
| `0x7004d3e1e0` | formats a value into hex digits bounded by `0x30`/`0x37` and stores the byte at [`x0`], or a 0 when a c... | I |
| `0x7004d3e240` | helper for CreateSystemEvent: passes a stack out-param to `f_7004d4523c` and stores 16 bits at +`0x11` | I |
| `0x7004d3e2c0` | clears the flag at +`0x11` and, when +`0x12` is set, releases the handle at +`0x14` through `f_7005236a20` | I |
| `0x7004d3e320` | initializes a wait object at `x0`: self-links +0x0/+0x8, stores `x1`/`x3` at +`0x14`/+`0x18` and sets bytes... | I |
| `0x7004d3e350` | takes the handle out of +`0x14`, zeroes that field and the byte at +`0x12`, and returns the handle | I |
| `0x7004d3e370` | takes the value out of +`0x18`, zeroes it and the byte at +`0x13`, and returns the value | I |
| `0x7004d3e390` | tail-calls `f_7005236a30` with the handle at +`0x14` and the byte at +`0x10` as the two arguments | I |
| `0x7004d3e3a0` | tail-calls `f_7005236a40` with the handle at +`0x14` and the byte at +`0x10` as the two arguments | I |
| `0x7004d3e3b0` | tail-calls `f_7005236a50` with the handle at +`0x14` and the byte at +`0x10` as the two arguments | I |
| `0x7004d3e3d0` | passes only the 32-bit value at +`0x18` to `f_7005236a60` in a tail call | I |
| `0x7004d3e3e0` | forwards the handle at +`0x14` to `f_7005236a70`, falling back to the value at +`0x18` when it is zero | I |
| `0x7004d3e400` | plain getter used by the os detail helpers: returns the 32-bit handle stored at +`0x14` | I |
| `0x7004d3e410` | plain getter used by the os detail helpers: returns the 32-bit value stored at +`0x18` | I |
| `0x7004d3e420` | zeroes a `0x1c0`-byte detail object with memset, initializes it via `f_7005236160`/`f_7005236170` and c... | I |
| `0x7004d3e510` | runs `f_7005236a90` on the +`0x2e0` sub-object, then the lock helpers around `f_70052361d0`/`f_7005236240` | I |
| `0x7004d3e58c` | tries `f_7005236aa0` with the pointer at +`0x50` and, when it returns true, sets the flag byte at +`0x41` | I |
| `0x7004d3e5d0` | ends a wait: calls `f_7005236ab0` with (+`0x50`, +`0x48`, +`0x58`), clears +`0x41` and copies +`0x48` into +`0x50` | I |
| `0x7004d3e608` | thread setup: zeroes a `0x1c0` block, names the thread from `"Thread_0x"`/"MainThread" and calls f_70... | C |
| `0x7004d3e820` | dispatch stub: makes `x0` the current thread at tpidrro+`0x1f8`, locks +`0x1a8` and branches on the sta... | I |
| `0x7004d3e8fc` | 8-byte thunk that tail-calls `f_70052367d0` (`nn::os::detail`) with the arguments unchanged | I |
| `0x7004d3e904` | takes the lock at +`0x1a8`, calls `f_7005236ad0`, sets the state byte at +`0x40` to 3 and unlocks | I |
| `0x7004d3e958` | if `f_7005236ae0` succeeds, takes the +`0x1a8` lock and works on the flag byte at +`0x41` under it | I |
| `0x7004d3e9c8` | calls `f_7005236af0`, then under the +`0x1a8` lock releases the wait through the pair at +`0x48` when +... | I |
| `0x7004d3ea28` | state change: replaces the state byte +`0x40` = 1 with 2 under the `x1`+`0x1a8` lock and tail-calls f_7... | I |
| `0x7004d3eaa0` | holds the +`0x1a8` and +`0x1c8` locks while calling `f_7005236ab0`/`f_7005236b10` on the list head at +`0x1d0` | I |
| `0x7004d3eb68` | increments the nesting counter at +`0x43` under the +`0x1a8` lock and calls `f_7005236b30` only on the... | I |
| `0x7004d3ebc4` | decrements the counter at +`0x43` and calls `f_7005236b50` under the +`0x1a8` lock only once it reaches... | I |
| `0x7004d3ec24` | with the lock at `x2`+`0x1a8` held, calls `f_7005236b70` with the caller's `x0`/`x1` and then unlocks | I |
| `0x7004d3ec70` | under the +`0x1c8` lock, tests whether the wait list at +`0x1d0` is empty by comparing +`0x1d8` with +0... | I |
| `0x7004d3ecd8` | fills the thread name buffer at +`0x189` from the descriptor at +`0x68` and stores the result at +`0x1a0` | C |
| `0x7004d3ed64` | initializes the thread wait lists at +`0x1c8`/+`0x1d0`, writes 3 at +`0x1e0` and calls `f_7005236b90` | I |
| `0x7004d3ee28` | `nn::os` tick conversion: builds a 64-bit constant by masked ORs and returns `x8` + `x9`*`x11` through a... | I |
| `0x7004d3eeb0` | signed tick difference: magic-multiplies `x1`-`x0` (seed `0x94b3`) and negates the result when the comp... | I |
| `0x7004d3ef1c` | if the deadline at [`x0`] is still ahead of `rt_ticks`, computes the wait and tails `f_7005236980` on t... | I |
| `0x7004d3ef50` | saturating add: returns `x0` + `x1` unless the sum passes `x9`, in which case it returns `x9` | I |
| `0x7004d3ef70` | clears the 64-bit field at +`0x20` and the state byte at +`0x13` in one 9-line stub | I |
| `0x7004d3ef80` | switches on the state byte at +`0x13` over the wait record at +`0x20` and aborts via `nn::detail::Unex`... | C |
| `0x7004d3f030` | wait-list routine: walks the holder list from `x0`+0x8, converts deadlines with `nn::os::ConvertToTi`... | C |
| `0x7004d3f2e0` | walks the list rooted at `x0`+0x8, returning at once when it wraps to `x0`, and makes one indirect ca... | I |
| `0x7004d3f390` | loops over the list at +0x8 with `x22` as the running value and stores the final value at [`x19`] | I |
| `0x7004d3f420` | result-returning wait setup: clears +`0x10`, reads tpidrro, runs `f_7005236bb0` under the lock table... | I |
| `0x7004d3f550` | walks the list at +0x8 to its end, dereferencing [node-0x8] per node and making one indirect call | I |
| `0x7004d3f5d0` | for each node in the list at +0x8, dispatches the function pointer at node-8's +`0x10` through `rt_d`... | I |
| `0x7004d3f618` | under the `f_70052361a0` lock, calls `f_7005236bd0` only when the pointer at +`0x10` is non-null | I |
| `0x7004d3f678` | returns whether the object at +`0x30` has state byte +`0x40` equal to 4, read under the +`0x1a8` lock | I |
| `0x7004d3f6c0` | under the +`0x1a8` lock, links [`x8`] to the +`0x10` field of the +`0x30` object and returns a bool | I |
| `0x7004d3f72c` | returns whether the +`0x10` field of the +`0x30` object equals the pointer at `x20`+`0x18`, under the +0x... | I |
| `0x7004d3f78c` | constant stub: returns 0 in one instruction, 8-byte body | I |
| `0x7004d3f794` | empty constant stub: 7 lines, 8 bytes, no operations listed in the body | I |
| `0x7004d3f79c` | returns whether the 32-bit counter at +`0x14` of the +`0x30` object is above zero, read under the +0x... | I |
| `0x7004d3f7e4` | under the +`0x1c` lock, writes the +`0x30` object's +0x0 field into the record at +`0x18` and returns a... | I |
| `0x7004d3f850` | compares the +`0x30` object with the pointer at `x20`+`0x18` under the +`0x1c` lock and returns the equal... | I |
| `0x7004d3f8ac` | reads the byte at +`0x10` of the +`0x30` object under the +`0x1c` lock and returns it | I |
| `0x7004d3f8ec` | copies the first 64-bit field of the +`0x30` object into the node at +`0x18` while holding the +`0x1c`... | I |
| `0x7004d3f950` | equality test of the list head (`x20`+`0x18`) against the +`0x30` object's first pointer, under the +0x... | I |
| `0x7004d3f9ac` | under the +`0x38` lock, passes the +`0x28` pointer and its +`0x18` field to `f_7005236300` | I |
| `0x7004d3f9f8` | under the +`0x38` lock, copies the +`0x30` object's +0x0 field into [`x9`] and returns a bool | I |
| `0x7004d3fa6c` | under the +`0x38` lock, compares (`x20`+`0x18`) against the value at +`0x30` and returns the 64-bit compa... | I |
| `0x7004d3fac8` | under the +`0x38` lock, returns the +`0x20` field only when the state byte at +`0x13` is set | I |
| `0x7004d3fb2c` | returns the constant 2 in an 8-byte body | I |
| `0x7004d3fb34` | writes the +`0x30` object's 32-bit +`0x14` into *`x1` and returns 1 | I |
| `0x7004d3fb48` | returns the constant 2, an 8-byte const stub with no calls | I |
| `0x7004d3fb50` | empty function, 5 lines and 4 bytes: prologue and return only, no operations | I |
| `0x7004d3fb54` | returns constant 2; 7-line body with a single immediate move | I |
| `0x7004d3fb5c` | writes the 32-bit field at +`0x14` of the +`0x30` object through `x1` and returns 1 | I |
| `0x7004d3fb70` | under the +`0x38` lock, compares the two 32-bit counters at +`0x28`/+`0x2c` and returns whether the fir... | I |
| `0x7004d3fbb8` | under the +`0x38` lock, stores +0x0 of the +`0x30` object through the pointer at +`0x18` | I |
| `0x7004d3fc24` | under the +`0x38` lock, tests (`x20`+`0x18`) against the +`0x30` object's first field and returns the flag | I |
| `0x7004d3fc80` | returns whether the 32-bit counter at +`0x2c` of the +`0x30` object is above zero, under the +`0x38` lock | I |
| `0x7004d3fcc8` | under the +`0x38` lock, stores the +`0x10` field of the +`0x30` object into the node at +`0x18` | I |
| `0x7004d3fd34` | under the +`0x38` lock, compares (`x20`+`0x18`) with the +`0x10` field of the +`0x30` object | I |
| `0x7004d3fd94` | returns constant 2; no calls, 8-byte body | I |
| `0x7004d3fd9c` | reads the 32-bit value at +`0x30` (not through a pointer) into *`x1` and returns 1 | I |
| `0x7004d3fdb0` | `nn::os::SetHostArgc:` stores the argc in `x0` into the global's 32-bit field at +0x0 | C |
| `0x7004d3fdc0` | `nn::os::GetHostArgc:` returns the 32-bit argc held in the global at +`0xc8` | C |
| `0x7004d3fdd0` | `nn::os::SetHostArgv:` stores the argv pointer into the global at +`0xc8`, offset +0x8 | C |
| `0x7004d3fde0` | `nn::os::GetHostArgv:` returns the argv pointer held at global+`0xc8`+0x8 | C |
| `0x7004d3fdf0` | `nn::os::GetCurrentStackInfo:` calls `f_7005236c20` and copies the returned stack range into the two... | C |
| `0x7004d3fe40` | 16-byte thunk tail-calling `f_7005236c30` (`nn::os::detail`) with unchanged arguments | I |
| `0x7004d3fe50` | `nn::os::GetIdleTickCount:` queries property 0xa through `f_7004d7019c`, returns the tick value, call... | C |
| `0x7004d3fea0` | `nn::os::GetThreadTickCount:` queries property `0x19` through `f_7004d7019c` and calls `nn::diag::detail`... | C |
| `0x7004d3fef0` | `nn::os::IsMemoryLocked:` returns the negated 0/1 flag produced by `f_7005236c40` | C |
| `0x7004d3ff10` | `nn::os::IsMemoryLocked`, second slot: same negation of `f_7005236c40` into 0 or 1 | C |
| `0x7004d3ff30` | `nn::os::GetFreeThreadCount:` queries property `0x18`, returns the 32-bit count and calls `nn::diag::d`... | C |
| `0x7004d3ff80` | `nn::os::SetDyingMessageRegion:` passes region property `0x14` to `f_7004d7019c` and returns the two ou... | C |
| `0x7004d3ffe0` | `nn::os::InitializeFiber:` fills the fiber record (+`0x48` entry, +`0x28` stack, +`0x20` flags, +`0x38`) an... | C |

</details>
<details>
<summary><code>0x7004d40000</code> – <code>0x7004d7ffff</code> · 1,634 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7004d40044` | 12-byte tail-call thunk to `f_7005236c60`, reached from `nn::os::InitializeFiber` | I |
| `0x7004d40050` | `nn::os::FinalizeFiber:` when +`0x21` is set, releases the stack via `f_7005236c70` and clears +`0x20`/+`0x21` | C |
| `0x7004d40090` | `nn::os::SwitchToFiber:` checks the target's +`0x20` state byte, then switches through `f_7005236c80`,... | C |
| `0x7004d40180` | validates the fiber in `x0` (state byte +`0x20` must be 1) and tail-calls `f_7004d401c4` to perform the... | I |
| `0x7004d401c4` | adds `0x50` to both pointers and tail-calls `f_7005236c80`, the fiber context switch | I |
| `0x7004d401d0` | `nn::os::GetCurrentFiber:` returns the +`0x70` fiber pointer of the thread at tpidrro+`0x1f8` | C |
| `0x7004d401e0` | switches to the fiber at `x0`+`0x30`: saves the stack via `f_7005236c90`, marks state 4 and updates the... | I |
| `0x7004d40230` | `nn::os::SuspendThread:` forwards to `f_7005236b20` on the thread's +`0xf0` object | C |
| `0x7004d40250` | `nn::os::ResumeThread:` forwards to `f_7005236b40` on the thread's +`0xf0` object | C |
| `0x7004d40270` | `nn::os::GetThreadSuspendCount:` returns the suspend-count byte at +`0x43` | C |
| `0x7004d40280` | `nn::os::GetThreadContext:` forwards to `f_7005236b60` on the thread's +`0xf0` context object | C |
| `0x7004d402a0` | `nn::os::AllocateTlsSlot:` allocates from the +`0x2e0` TLS pool, returning error `0x1203` when `f_700523`... | C |
| `0x7004d402f0` | `nn::os::SdkAllocateTlsSlot:` same +`0x2e0` pool with mode 1, returning 0 on success and `0x1203` on fa... | C |
| `0x7004d40330` | `nn::os::FreeTlsSlot:` frees slot `x0` in the +`0x2e0` pool via `f_7005236cb0` | C |
| `0x7004d40350` | `nn::os::GetTlsValue:` returns slot `x0` from the thread's TLS array at +`0x80` | C |
| `0x7004d40370` | `nn::os::SetTlsValue:` stores `x1` into slot `x0` of the thread's TLS array at +`0x80` | C |
| `0x7004d40390` | `nn::os::GetUsedTlsSlotCount:` returns the used-slot count kept at +`0x2e0` | C |
| `0x7004d403a0` | `nn::os::RegisterSystemWorkerHandler:` one-time `__cxa_guard` setup linking the "SdkSystemThread" hol... | C |
| `0x7004d4054c` | finalizes the event at +`0x228`; helper reached from `nn::os::RegisterSystemWorkerHandler` | C |
| `0x7004d40560` | system worker loop: `nn::os::WaitAny` on the holder set, then unlink/relink the holders, clear the... | C |
| `0x7004d40610` | `nn::os::SetMemoryHeapSize:` forwards to `f_7005236ce0` on the heap record at +`0x3f8` | C |
| `0x7004d40630` | `nn::os::GetMemoryHeapAddress:` returns the heap base stored at +`0x3f8` | C |
| `0x7004d40640` | `nn::os::GetMemoryHeapSize:` returns the heap size stored at +`0x400` | C |
| `0x7004d40650` | `nn::os::AllocateMemoryBlock:` forwards to `f_7005236d00` on the heap record at +`0x3f8` | C |
| `0x7004d40670` | `nn::os::FreeMemoryBlock:` rejects a range outside [heap, heap+size] through `nn::diag`, otherwise ta... | C |
| `0x7004d406b0` | `nn::os::CreateSharedMemory:` creates the handle via `f_7004d43b00` then initializes the record with... | C |
| `0x7004d40730` | `nn::os::AttachSharedMemory:` fills the record (+`0x18` handle, +0x8/+`0x10` address and size) and init... | C |
| `0x7004d40770` | `nn::os::DestroySharedMemory:` under the +`0x3c` lock releases the mapping via `f_7005236d50`/`f_7005236`... | C |
| `0x7004d40800` | `nn::os::UnmapSharedMemory:` under the +`0x3c` lock unmaps the handle at +`0x18` over the range at +0x8... | C |
| `0x7004d40860` | `nn::os::MapSharedMemory:` takes the thread's +`0x1a8` lock and the record's +`0x3c` lock, then maps th... | C |
| `0x7004d40900` | `nn::os::GetSharedMemoryAddress:` returns the mapped address at +0x8 | C |
| `0x7004d40910` | `nn::os::GetSharedMemorySize:` returns the mapped size at +`0x10` | C |
| `0x7004d40920` | `nn::os::GetSharedMemoryHandle:` returns the 32-bit handle at +`0x18` | C |
| `0x7004d40930` | `nn::os::CreateTransferMemory:` creates the block via `f_7005236de0` and initializes the record with... | C |
| `0x7004d409b0` | `nn::os::AttachTransferMemory:` stores `x1` and `x2` at +0x8/+`0x18` and `x3` at +0x1, then calls `nn::os::d`... | C |
| `0x7004d409f0` | `nn::os::DetachTransferMemory:` writes state 3 into the halfword at +0 and returns the dword at +0x... | C |
| `0x7004d40a10` | `nn::os::DestroyTransferMemory:` when the state byte at +0 is 2 it calls the `nn::os::detail` helpers... | C |
| `0x7004d40aa0` | `nn::os::UnmapTransferMemory:` takes the lock at `x0`+`0x3c`, unmaps from +0x8/+`0x18` when the state byt... | C |
| `0x7004d40b00` | `nn::os::MapTransferMemory:` takes the current thread's object at +`0x1a8` and maps through `f_7004d43`... | C |
| `0x7004d40bb0` | `nn::os::MapTransferMemoryAligned:` the same thread lock and argument setup as MapTransferMemory, b... | C |
| `0x7004d40c60` | `nn::os::SetUserExceptionHandler:` stores the handler and its three arguments in the globals at +0x... | C |
| `0x7004d40cb0` | `nn::os::EnableUserExceptionHandlerOnDebugging:` writes the flag byte `x0` into the global reached th... | C |
| `0x7004d40cc0` | `nn::os::SetSdkUserExceptionHandler:` stores the handler and its arguments into the SDK copies of t... | C |
| `0x7004d40d10` | `nn::os::DefaultUserExceptionHandler:` no operations at all, 8 lines ending in three unreachable tr... | C |
| `0x7004d40d20` | `nn::os::SetMemoryAllocatorForThreadLocal:` stores the allocator pair when both pointers are non-nu... | C |
| `0x7004d40d60` | `nn::os::MemoryAllocatorForThreadLocalInitialized:` returns 1 when the allocator function pointer a... | C |
| `0x7004d40d80` | nnosAllocateMemoryForThreadLocal: tail-dispatches through the allocator at +0x8 with size `0x10` | C |
| `0x7004d40d90` | nnosFreeMemoryForThreadLocal: tail-dispatches to the free function at +`0x10`, doing nothing when x... | C |
| `0x7004d40db0` | nnosGetModuleCountMax: returns the constant `0x80` | C |
| `0x7004d40dc0` | `nn::os::GetLastThreadInfo:` fetches the last thread with `f_7004d701cc` and hands its block to `nn::o`... | C |
| `0x7004d40e50` | `nn::os::GetThreadStackInfo:` picks the stack descriptor at `x2`+`0x58` or `x9`+`0x48` from the state byte... | C |
| `0x7004d40eb0` | nnosExitProcess: hands the global block at +`0x78` plus `0xf0` to `f_7004d40ec8` | C |
| `0x7004d40ec8` | exit trampoline: calls `f_7004d40ed4` and then tail-calls it again, with no other work | I |
| `0x7004d40ed4` | calls `f_7004d70024` and then the `nn::diag::detail` abort routine, so it never returns | I |
| `0x7004d40ef0` | one-instruction forwarder that tail-calls `nn::os::detail` `f_7005236e80` | C |
| `0x7004d40f00` | nnosBreak: raises the break through `nn::os::detail` and then spins forever calling `nn::os::SleepTh`... | C |
| `0x7004d40f30` | `nn::os::InitializeVirtualAddressMemory:` forwards the allocator state at global+`0x428` to `nn::os::d`... | C |
| `0x7004d40f40` | `nn::os::AllocateAddressRegion:` tail-calls `nn::os::detail` `f_7005236eb0` with the state block at glo... | C |
| `0x7004d40f60` | `nn::os::AllocateMemory:` tail-calls `nn::os::detail` `f_7005236ec0` with the state block at global+`0x428` | C |
| `0x7004d40f80` | `nn::os::AllocateMemoryPages:` tail-calls `nn::os::detail` `f_7005236ed0` with the state block at globa... | C |
| `0x7004d40fa0` | `nn::os::FreeAddressRegion:` tail-calls `nn::os::detail` `f_7005236ee0` with the state block at global+... | C |
| `0x7004d40fc0` | `nn::os::FreeMemoryPages:` tail-calls `nn::os::detail` `f_7005236ef0` with the state block at global+`0x428` | C |
| `0x7004d40fe0` | `nn::os::GetVirtualAddressMemoryResourceUsage:` tail-calls `nn::os::detail` `f_7005236f00` with the blo... | C |
| `0x7004d40ff0` | `nn::os::IsVirtualAddressMemoryEnabled:` tail-calls `nn::os::detail` `f_7005236f10` with the block at g... | C |
| `0x7004d41000` | nnosAllocateTlsSlot: calls `nn::os::SdkAllocateTlsSlot` and masks the returned slot number down to... | C |
| `0x7004d41020` | `nn::os::FreeTlsSlot:` zero-extends the slot number and tail-calls `nn::os::FreeTlsSlot` | C |
| `0x7004d41030` | `nn::os::GetTlsValue:` zero-extends the slot number and tail-calls `nn::os::GetTlsValue` | C |
| `0x7004d41040` | `nn::os::SetTlsValue:` zero-extends the slot number and tail-calls `nn::os::SetTlsValue` | C |
| `0x7004d41050` | `nn::os::GetUsedTlsSlotCount:` bare forwarder to `nn::os::GetUsedTlsSlotCount` `f_7005236cc0` | C |
| `0x7004d41060` | `nn::os::detail` helper: reads the field at +`0x118` and the global at +`0x78`, then calls two `nn::os::`... | I |
| `0x7004d41148` | `nn::os::detail:` with bit 0 of `x1` set it requires the pointers at +`0xe8` through +`0x108` to be non-n... | I |
| `0x7004d413c4` | resets an `nn::os` object: zeroes the dword at +0 and the pointer pairs from +0x8 to +`0xf8`, and re-... | I |
| `0x7004d41430` | `nn::os::detail:` resolves the thread block from tpidrro+`0x1f8` (base +`0x80`) and dispatches through... | I |
| `0x7004d415f8` | `nn::os::detail:` works on the current thread's object at tpidrro+`0x1f8` plus `0x1a8` through four nn:... | I |
| `0x7004d416e0` | empty function, 5 lines and 4 bytes: prologue and return only, no operations | I |
| `0x7004d416e4` | `nn::os::detail:` takes the thread object and the lock at `x20`+`0x108`, then unlinks the entry through... | I |
| `0x7004d41760` | `nn::os::detail:` unlinks the node `x1` from the intrusive list headed at `x0`+`0x18` and clears its links | I |
| `0x7004d417c0` | `nn::os::detail:` walks the list rooted at `x0`+`0x20` along its +0x8 links until it reaches the head a... | I |
| `0x7004d4181c` | `nn::os::detail:` splits the free block `x1` at `x2` bytes, giving the tail its own links and the trunc... | I |
| `0x7004d41860` | `nn::os::detail:` inserts the block `x1` of size `x2` into the free list anchored at `x0`+`0x18`, walking i... | I |
| `0x7004d41950` | `nn::os::detail:` scans the blocks from `x0`+`0x20` and returns 1 when one covers the address `x1` within... | I |
| `0x7004d419a0` | `nn::os::detail:` takes the current thread's two locks (`x0`+`0x1a8` and `x21`+`0x28`) and calls `f_7005236f`... | I |
| `0x7004d41bc0` | `nn::os::detail:` the same two-lock sequence on the current thread (`x0`+`0x1a8` and `x23`+`0x28`) without... | I |
| `0x7004d41d00` | `nn::os::detail:` under the thread lock it applies `nn::os::SetMemoryPermission` and `nn::os::SetMemor`... | I |
| `0x7004d41eb0` | `nn::os::detail:` initialises the object from the base at global+`0x120` plus `0x10` and compares the b... | I |
| `0x7004d41fa0` | `nn::os::detail:` walks the page range described at `x0`+`0x10` one 4 KB page at a time, releasing each... | I |
| `0x7004d42128` | `nn::os::detail:` rounds `x1` and `x2` down to 4 KB boundaries and tail-dispatches through the pointer... | I |
| `0x7004d4213c` | `nn::os::detail:` calls the function at [`x0`] with `x1` minus `x3`, then follows the second pointer at [... | I |
| `0x7004d421c0` | `nn::os::detail:` turns the value reported for the block at +`0x78` into an index by taking it modulo... | I |
| `0x7004d421f4` | `nn::os::detail:` draws two `nn::util::TinyMt` values while holding the mutex at `x19`+0x4 and combines... | I |
| `0x7004d42248` | initialises the reader-writer lock at `x0`+`0x10` through `nn::os::InitializeReaderWriterLock`, then ha... | I |
| `0x7004d42278` | calls the syscall wrapper `f_7004d7019c` with selector 2 and a null `x3`, then continues in `f_7004d42318` | I |
| `0x7004d42318` | takes the write lock at `x0`+`0x10`, branches on the heap pointer at `x20`+`0x40`, then releases the lock... | I |
| `0x7004d423ac` | calls the syscall wrapper `f_7004d7019c` with selector `0x10` and returns 1 only when both the result... | I |
| `0x7004d423ec` | creates a unit heap over [`x1`, `x1`+`x8`) with `0x1000`-byte units via `nn::lmem::CreateUnitHeap` and reco... | I |
| `0x7004d424e0` | under the write lock it allocates a unit for the entry at `x23`+`0x18` through `f_7004d43390` and relea... | I |
| `0x7004d42660` | takes the write lock, allocates a unit at `x24`+`0x18` and frees it again through `f_7004d42830` | I |
| `0x7004d42830` | unlinks the block behind `x1` and returns it to `nn::lmem::FreeToUnitHeap` with the heap pointer from... | I |
| `0x7004d42c30` | looks the heap entry up under `nn::os::AcquireReadLock`, following the +`0x10` pointer of the root at... | I |
| `0x7004d42dc0` | frees the block referenced by the entry at `x21`+`0x40` under the write lock via `f_7004d42830` | I |
| `0x7004d42ed0` | reads the heap entry under `nn::os::AcquireReadLock`, releases the lock and tail-calls `f_7004d43070` | I |
| `0x7004d43070` | calls the syscall wrapper `f_7004d7019c` with selector `0x10` and returns the out value it leaves on... | I |
| `0x7004d430f0` | removes the block matching the key at `x1`+`0x20` from the hash chain rooted at `x0` and clears the tag... | I |
| `0x7004d43390` | takes a unit from the heap at +`0xb0` via `nn::lmem::AllocateFromUnitHeap`, first extending the area... | I |
| `0x7004d43440` | one-store setter: writes 0 into the dword at `x0`; called by `nn::ro::InitializeForRuntime` and `nn::r`... | I |
| `0x7004d43450` | `nn::ro::detail` reference hold: bumps the thread-local 16-bit counter at tpidrro+`0x100` and calls f... | I |
| `0x7004d43520` | reference drop: decrements the count at `x0` with an ldx32/stx32 loop and the thread counter at tpi... | I |
| `0x7004d43560` | reference hold: bumps the thread counter at tpidrro+`0x100` and then the count at `x0` with a prfm pl... | I |
| `0x7004d43660` | increments the byte at `x0`+0x2 with stl8, decrements the thread counter at tpidrro+`0x100` and tail-... | I |
| `0x7004d436a0` | `nn::os::WaitForAddress:` calls `f_7004d7032c` with mode 3 and treats only result `0xfa01` as a non-fat... | C |
| `0x7004d436f0` | `nn::os::SignalToAddress:` calls `f_7004d70214` with `x1` and `x2` zero and the flag `x3` = 1, aborting on... | C |
| `0x7004d43730` | `nn::os::BroadcastToAddress:` the same `f_7004d70214` call as SignalToAddress but without the `x3` = 1... | C |
| `0x7004d43770` | flushes the instruction cache for the code range at `x1` through the per-thread maintenance byte at... | I |
| `0x7004d437c8` | `nn::os::detail:` reads the current thread's stack fields at +`0x50`, +`0x58` and +`0x70` and reports the... | I |
| `0x7004d4385c` | calls the syscall wrapper `f_7004d7019c` with selector `0x16` and returns its out value, aborting via... | I |
| `0x7004d43920` | checks that adding `x1` to `x0` does not wrap, asks `f_7004d7000c` for the mapping, then continues in f... | I |
| `0x7004d439a4` | stores `x1` at +`0x60` of the block base and writes the object back at -`0xf0` plus the base at `x0`+`0x50` | I |
| `0x7004d439bc` | `nn::os::detail:` queries the global block at +`0x98` through `f_7005236f40` and returns 1 when the que... | I |
| `0x7004d43a30` | calls `f_7004d70004` and returns 1 exactly when that call returns 0 | I |
| `0x7004d43a50` | bare dispatch thunk: jumps to the function pointer in `x1`, reached from `f_7004d43aec` | I |
| `0x7004d43a54` | calls `f_7004d6fffc` and returns 1 exactly when that call returns 0 | I |
| `0x7004d43a70` | one-instruction forwarder that tail-calls `f_7004d70004` | I |
| `0x7004d43a74` | no-op body: spills `x19`-`x28` and the vector registers to the frame, reloads them unchanged and returns | I |
| `0x7004d43aec` | zeroes `x29` and calls the indirect dispatch thunk `f_7004d43a50` | I |
| `0x7004d43b00` | validates that `x2` and `x3` are each 1 or 3, then calls `f_7004d7023c` and continues in `f_7004d43b98` | I |
| `0x7004d43b98` | calls `f_7004d700e4` on the handle and returns, sending a non-zero result to `nn::diag::detail` | I |
| `0x7004d43bd0` | validates `x3`, then walks the handle through `f_7004d700bc` and `f_7004d700c4` between the `nn::os::det`... | I |
| `0x7004d43e48` | calls `f_7004d700c4` and, on success, tail-calls `f_7004d43e78`; a failure goes through `nn::diag::detail` | I |
| `0x7004d43e78` | rejects selectors above 4, calls `f_7004d700cc` and then continues in `f_7004d43f28` | I |
| `0x7004d43f28` | calls `f_7004d700e4` and forwards to `f_7004d43f58` on success, otherwise aborts via `nn::diag::detail` | I |
| `0x7004d43f58` | 8-byte forwarder to `f_7005236fe0`, the tail of the transfer-memory map path | I |
| `0x7004d43f60` | `nn::Result` `nn::os:` rejects a selector above 3, then drives the syscall `f_7004d700c4` for the handl... | I |
| `0x7004d4429c` | 4-byte forwarder to `f_7005236ff0`, the tail of the aligned-map path | I |
| `0x7004d442a0` | rejects selectors above 4, allocates through `f_7004d7019c`, maps via `f_7004d700c4` and continues in... | I |
| `0x7004d44484` | issues `f_7004d7025c` for the handle and continues in `f_7004d444b4`, aborting via `nn::diag::detail` o... | I |
| `0x7004d444b4` | calls `f_7004d700f4` with an out dword on the stack, stores it at `x19` and continues in `f_7004d4454c` | I |
| `0x7004d4454c` | loads the dword at `x0` and passes it to `f_7004d7010c`, aborting through `nn::diag::detail` if that fails | I |
| `0x7004d4457c` | queries the range via `f_7004d7000c` and unmaps it through `nn::os::detail` `f_7005236a80`, then contin... | I |
| `0x7004d44648` | asks `f_7005236f40` about the global at +`0x98`, switches on the answer and routes unexpected values... | I |
| `0x7004d446cc` | calls `f_7004d70004` and returns 1 exactly when that call reports 0 | I |
| `0x7004d446f4` | reads the thread fields at `x1`+`0x44` and +`0x50`, waits through `f_7004d7002c` and `nn::os::SleepThread`,... | I |
| `0x7004d44a50` | installs `x0` as the current thread at tpidrro+`0x1f8` and parks in an endless loop after `f_7004d7004`... | I |
| `0x7004d44ac4` | passes the thread id at `x1`+`0x1b0` to `f_7004d70044` and continues in `f_7004d44af4` | I |
| `0x7004d44af4` | closes the thread through `f_7004d700e4` and clears its id field at `x19`+`0x1b0` | I |
| `0x7004d44b30` | hands a copy of the thread id and an out dword to `f_7004d700f4` with count 1, then stores the result | I |
| `0x7004d44bf0` | the same `f_7004d700f4` call on the thread id at +`0x1b0`, finished off by `f_7004d44c7c` | I |
| `0x7004d44c7c` | 8-byte forwarder that tail-calls `f_7004d70054` | I |
| `0x7004d44c84` | calls `f_7004d70074` for the thread at +`0x1b0` into the buffer at `x2`+`0x1c`, tolerating result `0xe001` | I |
| `0x7004d44cbc` | asks `f_7004d7005c` for the thread at +`0x1b0` and returns the out pointer minus `0x1c` | I |
| `0x7004d44cfc` | sets flag 1 on the thread id at +`0x1b0` through `f_7004d70204` | I |
| `0x7004d44d30` | clears the flag on the thread id at +`0x1b0` through `f_7004d70204` | I |
| `0x7004d44d64` | queries `f_7004d7020c` for the thread at +`0x1b0`, then copies `0xe8` bytes of its state with memcpy | I |
| `0x7004d44dfc` | 4-byte forwarder that tail-calls `f_7004d700a4` | I |
| `0x7004d44e00` | passes the thread id at +`0x1b0` and the argument `x2` to `f_7004d7009c`, then continues in `f_7004d44e38` | I |
| `0x7004d44e38` | gives `f_7004d7007c` the thread id at `x3`+`0x1b0` with a cleared out slot, then continues in `f_7004d44ea0` | I |
| `0x7004d44ea0` | calls `f_7004d7019c` with selector 0 and returns the 64-bit out value it placed on the stack | I |
| `0x7004d44ef0` | calls `f_7004d6fffc`, tolerates result `0xd401` and otherwise maps the range via `f_7004d7000c` before... | I |
| `0x7004d44fe4` | 4-byte forwarder that tail-calls `f_7004d70004` | I |
| `0x7004d44fe8` | closes the handle in the dword at `x0` via `f_7004d700e4` and continues in `f_7004d45018` | I |
| `0x7004d45018` | loads the dword at `x0` and hands it to `f_7004d700b4`, aborting through `nn::diag::detail` on failure | I |
| `0x7004d45050` | retries `f_7004d700f4` with a cleared out dword while the result stays `0xfa01` | I |
| `0x7004d450d0` | when the byte at `x0`+0x4 is set it retries `f_7004d700f4` while the result is `0xea01`, then returns 1 | I |
| `0x7004d45160` | times the `f_7005236220` wait on the block at global+`0x3f0` against `rt_ticks` before issuing `f_7004d7`... | I |
| `0x7004d4523c` | calls `f_7004d702cc` and stores its out dword at `x20`, then continues in `f_7004d452d8` | I |
| `0x7004d452d8` | when `x0` is non-null it closes it with `f_7004d700e4` and continues in `f_7004d4530c` | I |
| `0x7004d4530c` | calls `f_7004d700ac` and continues in `f_7004d4533c`, aborting via `nn::diag::detail` when it returns n... | I |
| `0x7004d4533c` | passes `x0` straight to `f_7004d700b4` and aborts via `nn::diag::detail` on a non-zero result | I |
| `0x7004d45370` | when bit 0 of `x1` is set it polls `f_7004d700f4` with a one-element count while the result is `0xfa01` | I |
| `0x7004d45420` | when bit 0 of `x1` is set it returns whether `f_7004d700ec` on `x0` gives 0; otherwise it returns 1 wit... | I |
| `0x7004d454a0` | times `f_7004d700ec` against `rt_ticks` around `f_7005236220`, then issues `f_7004d700f4` and finishes in... | I |
| `0x7004d455f4` | calls `f_7004d6ffd4` and swallows result `0xce01`, sending anything else to `nn::diag::detail` | I |
| `0x7004d45660` | switches on the mode in `x2` (0, 1 or 3) and drives `f_7004d7000c` and `f_7004d6ffec`, aborting for any... | I |
| `0x7004d457f0` | maps mode 0 to 8 and lets 1 through, rejecting every other mode through `nn::detail::UnexpectedDef`... | I |
| `0x7004d458b0` | one-store setter: writes 0 into the dword at `x0`; `f_7004d457f0` tails into it | I |
| `0x7004d458b8` | one-store setter: writes 0 into the dword at `x0`, with no callers in the map | I |
| `0x7004d458c0` | returns untouched when the dword at `x0` is 0, else tail-calls `f_7004d7012c` with `x1` = 1 | I |
| `0x7004d458d4` | returns untouched when the dword at `x0` is 0, else tail-calls `f_7004d7012c` without setting `x1` | I |
| `0x7004d458e8` | compares the owner id at `x1` masked with `0xbfffffff` against `nn::os::GetCurrentThread`'s id at +`0x1b`... | I |
| `0x7004d45954` | re-checks the masked owner id against the current thread and then acts through `f_7005236270` and f... | I |
| `0x7004d45a14` | for a null object it tail-calls `f_7004d70054`, otherwise it forwards the global block at +`0xf0` to... | I |
| `0x7004d45a30` | nnosInitialize: stores the argument at global+`0x128` and brings the OS up through `nn::os::detail`,... | C |
| `0x7004d45c88` | calls `f_7004d7019c` with selector 0xe, then `f_7005236f80`, and continues in `f_7004d45d54` | I |
| `0x7004d45d54` | calls `f_7004d7019c` with selector 4 and continues in `f_7004d45e74`, aborting via `nn::diag::detail` o... | I |
| `0x7004d45e74` | asks `f_7004d7000c` for the mapping, then checks that `x20`+`x19`-1 falls inside it and returns 1 | I |
| `0x7004d45eec` | one-store setter: writes 0 into the dword at `x0`, 8 bytes of body | I |
| `0x7004d45ef4` | one-store setter: writes 0 into the dword at `x0`, no calls and no callers | I |
| `0x7004d45efc` | try-lock: stores the current thread id from tpidrro+`0x1f8` plus `0x1b0` into the word at `x0` when it... | I |
| `0x7004d45fa0` | one try-lock attempt on the word at `x0`: returns 1 when it stored the thread id and 0 when the wor... | I |
| `0x7004d45fe0` | releases the lock word at `x0` only if it still holds the current thread's id, else aborts via nn::... | I |
| `0x7004d4603c` | returns 1 when the lock word at `x0`, masked with `0xbfffffff`, matches the current thread's id | I |
| `0x7004d46060` | dispatch thunk: jumps to the pointer in `x1` with the registers unchanged, taken from `f_7004d46cb8` | I |
| `0x7004d46070` | second jump thunk to `x1`, also reached from `f_7004d46cb8` | I |
| `0x7004d46080` | calls `f_7004d7019c` with selector `0x17` and returns whether the 64-bit out value is zero | I |
| `0x7004d460cc` | takes the lock, calls `f_7004d7019c` with selector 0xb and mode 2, and seeds `nn::util::TinyMt` throu... | I |
| `0x7004d46150` | the same selector 0xb call with mode 0, then a `nn::util::TinyMt` seeding step before `f_7004d461d0` | I |
| `0x7004d461d0` | tail-calls `f_7004d7018c` with the error code `0x80000007` | I |
| `0x7004d461e0` | branches on `x0` against 2: one path aborts through `nn::detail::UnexpectedDefaultImpl` into `f_7004d4`... | I |
| `0x7004d461f8` | increments the 32-bit counter at `x0`+0xc | I |
| `0x7004d46210` | waits on the object at `x0`+`0x18` while it is not the current thread, using `f_70052361b0` and f_7004d... | I |
| `0x7004d46470` | returns 1 when the owner at `x0`+`0x18` is the current thread and the chain at `x0` is non-empty, bumpi... | I |
| `0x7004d46510` | decrements the counter at `x0`+0xc and, once it and the field at +`0x20` are zero, releases the objec... | I |
| `0x7004d46620` | drains the object when both +0xc and +`0x20` are zero, clearing the owner slot at `x19`+`0x18` and call... | I |
| `0x7004d46720` | re-checks the owner at +`0x18` and then releases the waiting chain through `f_7005237020` and f_70052... | I |
| `0x7004d46930` | waits for the owner slot at `x0`+`0x18` to stop matching the current thread, then continues in f_7004... | I |
| `0x7004d46b10` | compares the owner at `x0`+`0x18` with the current thread, writes a value to +`0x20` and returns 1, or... | I |
| `0x7004d46bb0` | decrements the count at `x0`+`0x20` and hands the object to `f_7004d46cb8` once +0xc and +`0x20` are both... | I |
| `0x7004d46cb8` | large `nn::os::detail` routine: saves every register, calls `f_7004d4709c`, `f_7004d47154` and `f_7004d7`... | I |
| `0x7004d4709c` | picks the TLS block at +`0x50` or the one `0x340` below it and passes it to `f_7004d7000c`, returning 0... | I |
| `0x7004d47154` | copies the thread-state block from `x1` into `x0`+`0x10` field by field, up to the dword at +`0x324` and... | I |
| `0x7004d472f0` | pthread_key_create: claims a slot in the key table at +`0x5e0` and mangles the result, under the nn... | C |
| `0x7004d473c0` | empty body, 8 lines and 16 bytes: no operations at all, only three unreachable trap sites | I |
| `0x7004d473d0` | pthread_key_delete: rejects keys above `0x7f`, then touches the 16-byte slot at table+`0x5e0` under t... | C |
| `0x7004d47470` | dispatch shape: runs the per-key destructor loop fed from `LD8[x0+0x8]` under the `nn::os::SdkRecurs`... | I |
| `0x7004d47610` | pthread_getspecific: returns the value at +`0x10` of the per-thread key slot, or 0 for an out-of-ra... | C |
| `0x7004d47670` | pthread_setspecific: allocates and zeroes the per-thread key table and stores the value through n... | C |
| `0x7004d477e0` | pthread_barrier_init: returns `0x16` for a null attribute or a count below 1, otherwise calls `nn::o`... | C |
| `0x7004d47850` | pthread_barrier_destroy: finalises the barrier through `nn::os::FinalizeBarrier` and returns 0 | C |
| `0x7004d47870` | pthread_barrier_wait: clears the byte at +`0x14`, waits in `nn::os::AwaitBarrier` and returns -1 or 0... | C |
| `0x7004d478b0` | pthread_barrierattr_init: zeroes the attribute dword and returns 0 | C |
| `0x7004d478c0` | pthread_barrierattr_destroy: returns 0 and touches nothing (9-line, 16-byte body) | C |
| `0x7004d478d0` | pthread_barrierattr_getpshared: writes 1 into `x1` when the attribute dword is non-zero and 0 other... | C |
| `0x7004d478f0` | pthread_barrierattr_setpshared: stores 0 and returns 0 for pshared 0, returns `0x5f` for 1 and `0x16`... | C |
| `0x7004d47920` | pthread_cond_init: returns `0x16` for a clock field other than 2 in the attribute, else initialises... | C |
| `0x7004d47980` | pthread_cond_destroy: zeroes the first byte of the condition variable and returns 0 | C |
| `0x7004d47990` | pthread_cond_wait: waits on the `nn::os::SdkConditionVariableType` at `x0`+4 with the mutex at `x1`+4 a... | C |
| `0x7004d47a00` | pthread_cond_timedwait: loads the flag halfword at `x0`+0x2 as an extra argument and tail-calls the... | C |
| `0x7004d47a10` | shared timed-wait body: computes the deadline with clock_gettime, validates the attributes, then... | I |
| `0x7004d47bc0` | pthread_cond_clockwait: a bare tail call into the shared timed-wait body `f_7004d47a10` | C |
| `0x7004d47bd0` | pthread_cond_broadcast: broadcasts on the condition variable at `x0`+4 through `f_7005234230` and ret... | C |
| `0x7004d47bf0` | pthread_cond_signal: signals the condition variable at `x0`+4 through `f_7005236750` and returns 0 | C |
| `0x7004d47c10` | pthread_condattr_init: zeroes the condition-variable attribute dword and returns 0 | C |
| `0x7004d47c20` | pthread_condattr_destroy: returns 0 with an empty body | C |
| `0x7004d47c30` | pthread_condattr_getclock: returns the clock field of the attribute, masked with `0x7fffffff`, thro... | C |
| `0x7004d47c50` | pthread_condattr_setclock: validates the clock id against the 2 and 0xc boundaries, stores it in... | C |
| `0x7004d47ca0` | pthread_condattr_getpshared: copies bit 31 of the attribute word at `x0` into *`x1` and returns 0 | C |
| `0x7004d47cc0` | pthread_condattr_setpshared: clears bit 31 for argument 0, returns `0x5f` when asked for process-sh... | C |
| `0x7004d47cf0` | startup hook called from nninitInitializeSdkModule: reads the available core mask, then tail-call... | C |
| `0x7004d47d10` | pthread_mutex_init: validates the attribute bits from `x1`, then calls `f_7005236770` to build the nn... | C |
| `0x7004d47d70` | pthread_mutex_destroy: writes a zero byte at `x0`+0x0 and returns 0 | C |
| `0x7004d47d80` | pthread_mutex_lock: reads the mutex kind byte at `x0`+0x1 and locks the `nn::os::SdkMutexType` at `x0`+0x4 | C |
| `0x7004d47e40` | pthread_mutex_trylock: same kind dispatch on `x0`+0x1, try-locking the SdkMutexType at `x0`+0x4 | C |
| `0x7004d47f00` | pthread_mutex_unlock: checks the kind byte at `x0`+0x1, decrements the 16-bit count at +0x2 and rel... | C |
| `0x7004d47f80` | pthread_mutexattr_init: zeroes the 32-bit attribute word at `x0`+0x0 and returns 0 | C |
| `0x7004d47f90` | pthread_mutexattr_destroy: no-op, 9 lines with no stores and no calls, returns 0 | C |
| `0x7004d47fa0` | pthread_mutexattr_gettype: writes the low two bits of the attribute word at `x0` into *`x1` and retur... | C |
| `0x7004d47fc0` | pthread_mutexattr_settype: merges the kind into the low two bits of the attribute word, rejecting... | C |
| `0x7004d47ff0` | pthread_mutexattr_getpshared: writes bit 7 of the attribute word at `x0` into *`x1` and returns 0 | C |
| `0x7004d48010` | pthread_mutexattr_setpshared: clears bit 7 for argument 0, returns `0x5f` for 1 and `0x16` for anythi... | C |
| `0x7004d48040` | pthread_rwlock_init: rejects a null lock or attr and otherwise calls `nn::os::InitializeReaderWrit`... | C |
| `0x7004d48070` | pthread_rwlock_destroy: finalizes a non-null lock with `nn::os::FinalizeReaderWriterLock`, else ret... | C |
| `0x7004d480a0` | pthread_rwlock_rdlock: returns `0x23` when the caller holds the write lock, otherwise takes the rea... | C |
| `0x7004d480f0` | pthread_rwlock_wrlock: calls `nn::os::AcquireWriteLock` on a non-null lock and returns `0x16` for a n... | C |
| `0x7004d48120` | pthread_rwlock_tryrdlock: refuses when the caller holds the write lock, else returns 0 or `0x10` fr... | C |
| `0x7004d48180` | pthread_rwlock_trywrlock: maps a failed `nn::os::TryAcquireWriteLock` to `0x10` and a null lock to `0x16` | C |
| `0x7004d481b0` | pthread_rwlock_unlock: releases the write lock when the current thread holds it, otherwise releas... | C |
| `0x7004d48210` | pthread_rwlockattr_init: writes a 64-bit zero at `x0`+0x0 and returns 0 | C |
| `0x7004d48220` | pthread_rwlockattr_destroy: empty body of 9 lines, returns 0 without touching memory | C |
| `0x7004d48230` | pthread_rwlockattr_getpshared: copies the whole attribute word at `x0` into *`x1` with no masking and... | C |
| `0x7004d48240` | pthread_rwlockattr_setpshared: stores 0 for argument 0, returns `0x5f` for 1 and `0x16` otherwise | C |
| `0x7004d48270` | sched_get_priority_min: returns 0x5 on the accepted path and sets errno to `0x16` on the rejected one | C |
| `0x7004d482a0` | sched_get_priority_max: returns `0x24` on the accepted path and sets errno to `0x16` on the rejected one | C |
| `0x7004d482d0` | sched_yield: calls `nn::os::YieldThread` and returns 0 | C |
| `0x7004d482f0` | `__sched_cpucount`: counts the set bits of an `x0`-byte cpu_set, eight bytes per iteration | C |
| `0x7004d483f0` | sched_getaffinity: unsupported here, sets errno to 0x3 and returns without filling the mask | C |
| `0x7004d48410` | sched_setaffinity: unsupported here, sets errno to 0x3 and ignores the requested mask | C |
| `0x7004d48430` | sched_getcpu: unsupported here, sets errno to `0x26` and returns that error location | C |
| `0x7004d48450` | pthread_getaffinity_np: zeroes the cpu_set with memset and fills it from `nn::os::GetThreadCoreMas`... | C |
| `0x7004d48510` | pthread_setaffinity_np: checks the requested mask against `nn::os::GetThreadAvailableCoreMask` and... | C |
| `0x7004d48610` | pthread_getschedparam: reads `nn::os::GetThreadPriority` and writes the policy and priority out thr... | C |
| `0x7004d486b0` | pthread_setschedparam: validates policy 0/1 and priority 5..`0x24`, then calls `nn::os::ChangeThread`... | C |
| `0x7004d48740` | pthread_setschedprio: range-checks the priority against 5..`0x24` and calls `nn::os::ChangeThreadPri`... | C |
| `0x7004d487b0` | sem_init: rejects a negative count, reports `0x26` for a process-shared semaphore and calls `nn::os:`... | C |
| `0x7004d48810` | sem_destroy: calls `nn::os::FinalizeSemaphore` and returns 0 | C |
| `0x7004d48830` | sem_getvalue: reports `nn::os::GetCurrentSemaphoreCount` clamped to non-negative through *`x19` | C |
| `0x7004d48860` | sem_post: releases the semaphore with `nn::os::ReleaseSemaphore` and returns 0 | C |
| `0x7004d48880` | sem_wait: blocks on `nn::os::AcquireSemaphore` and returns 0 | C |
| `0x7004d488a0` | sem_trywait: try-acquires the semaphore and sets errno to 0xb when the count is zero | C |
| `0x7004d488e0` | sem_timedwait: zeroes the clock-id argument and tail-calls the shared timed wait at `f_7004d488f0` | C |
| `0x7004d488f0` | shared timed semaphore wait behind sem_timedwait and sem_clockwait: try-acquire, read clock_getti... | I |
| `0x7004d48a80` | sem_clockwait: tail-calls the shared timed wait at `f_7004d488f0`, keeping the caller's clock id in `x1` | C |
| `0x7004d48a90` | pthread_self: reads the pthread record from TLS at tpidrro+`0x1e0`, compared against the nn thread... | C |
| `0x7004d48ae0` | pthread_equal: returns 1 when `x0` and `x1` name the same thread and 0 otherwise | C |
| `0x7004d48af0` | pthread_create: allocates and fills the thread record (aligned_alloc, memset, GetThreadPriority)... | C |
| `0x7004d48d30` | thread entry trampoline: publishes the pthread record at tpidrro+`0x1e0`, sets the TLS value, setjm... | I |
| `0x7004d48da0` | pthread_exit: stores the exit value at +`0x1d0`, longjmps out of the thread and tail-calls pthread_... | C |
| `0x7004d48e10` | pthread_join: rejects a misaligned or self handle and waits for the thread, storing its result th... | C |
| `0x7004d48ee0` | pthread_detach: masks the low three bits of the handle and tail-calls the release helper `f_7004d4`... | C |
| `0x7004d48f00` | copies the running thread's default attribute set (`0x38`-byte stride, table at +`0x980`) into the bl... | I |
| `0x7004d48f80` | records the current core in the default thread table at +`0xde8` under an SdkMutexType, after check... | I |
| `0x7004d49050` | pthread_attr_init: fills the attribute block — flag word `0x14000`, priority `0x14` and the global st... | C |
| `0x7004d49090` | pthread_attr_destroy: 9-line no-op that returns 0 without touching the attribute block | C |
| `0x7004d490a0` | pthread_attr_getstacksize: copies the 64-bit stack size at `x0`+0x0 into *`x1` and returns 0 | C |
| `0x7004d490b0` | pthread_attr_setstacksize: requires at least `0x1000` bytes and `0x1000` alignment before storing the... | C |
| `0x7004d490e0` | pthread_attr_getdetachstate: copies the 32-bit detach state at `x0`+`0x18` into *`x1` and returns 0 | C |
| `0x7004d490f0` | pthread_attr_setdetachstate: accepts 0 or 1 into +`0x18` and returns `0x16` for anything wider | C |
| `0x7004d49110` | pthread_attr_getstack: writes the size from +0x0 to *`x2` and the stack base from +`0x10` to *`x1` | C |
| `0x7004d49130` | pthread_attr_setstack: requires a `0x1000`-aligned base and a size of at least `0x1000`, storing base... | C |
| `0x7004d49160` | pthread_attr_getscope: always writes the constant 1 to *`x1` and returns 0 | C |
| `0x7004d49170` | pthread_attr_setscope: accepts only 1, returning `0x5f` for 0 and `0x16` for other values | C |
| `0x7004d49190` | pthread_attr_getschedpolicy: copies the 32-bit policy at `x0`+`0x20` into *`x1` and returns 0 | C |
| `0x7004d491a0` | pthread_attr_setschedpolicy: stores policies 0 and 1 at +`0x20` and falls back to `0x5f` for wider va... | C |
| `0x7004d491c0` | pthread_attr_getschedparam: copies the 32-bit priority at `x0`+`0x24` into *`x1` and returns 0 | C |
| `0x7004d491d0` | pthread_attr_setschedparam: range-checks the priority against 5..`0x24` and stores it at +`0x24`, els... | C |
| `0x7004d49200` | pthread_attr_getinheritsched: copies the 32-bit inherit flag at `x0`+`0x1c` into *`x1` and returns 0 | C |
| `0x7004d49210` | pthread_attr_setinheritsched: accepts 0 or 1 into +`0x1c` and returns `0x16` for values outside that | C |
| `0x7004d49230` | pthread_attr_getaffinity_np: writes the saved core mask at +`0x28` into the cpu_set and memsets the... | C |
| `0x7004d49280` | pthread_attr_setaffinity_np: validates the cpu_set against `nn::os::GetThreadAvailableCoreMask` and... | C |
| `0x7004d49330` | pthread_getattr_default_np: copies the current default attribute block from the `0x38`-byte-stride... | C |
| `0x7004d493b0` | pthread_setattr_default_np: validates the supplied block and installs it as the defaults under an... | C |
| `0x7004d494b0` | pthread_getname_np: reads the thread name pointer with `nn::os::GetThreadNamePointer` and copies it... | C |
| `0x7004d49580` | pthread_setname_np: measures the name with strnlen and applies it with `nn::os::SetThreadName`, def... | C |
| `0x7004d49640` | pthread_once: returns 0 once the control word reads 2, otherwise runs the routine once under an n... | C |
| `0x7004d496cc` | pthread_once epilogue: loads the completion pointer at `x0`, stores it at `x8`+0x8 and tail-calls ope... | I |
| `0x7004d496f0` | creates and starts the `nn::os` thread for a pthread record and names it "PthreadWorker" | C |
| `0x7004d49820` | thread-exit cleanup: under the per-thread mutex walks the objects queued at +`0xe18`, freeing them... | I |
| `0x7004d49960` | locks the registry mutex at +`0xe04` and joins or destroys every queued thread record at +`0xe18` via... | I |
| `0x7004d499cc` | destroys the container at `x0`+`0x1fa` and then tail-calls `f_7004d499e0` to reinitialise it | C |
| `0x7004d499e0` | vtable slot 10: zeroes the three container words at +`0xe18` and tail-calls `f_7004c005c0` with the a... | I |
| `0x7004d49a10` | returns the lazily created pthread TLS slot: one-time guard, allocate through `f_7004d49cd8`, then... | I |
| `0x7004d49aa0` | thread-exit path: walks the TLS destructor list, frees the records, calls `f_7004d49820` and clears... | I |
| `0x7004d49cd8` | allocates the pthread TLS slot with `nn::os::SdkAllocateTlsSlot`, stores it in the guard word and r... | I |
| `0x7004d49d10` | waits for the thread, copies its exit value to *`x20`, marks the record dead at +`0x310`, destroys th... | I |
| `0x7004d49d60` | builds the default thread name from the `"Pthread_0x"` prefix and the thread id, then calls `nn::os:`... | C |
| `0x7004d49ef0` | `nn::result::detail:` puts the result code on the stack, calls `f_7004d49f10` and then the `nn::diag` e... | C |
| `0x7004d49f10` | loads the 32-bit result code at `x0`+0x0 and hands it to the `nn::diag::detail` reporter | I |
| `0x7004d49f30` | `nn::result::detail:` truncates the result to 32 bits, calls `f_70052370c0`, then tail-calls nnResult... | C |
| `0x7004d49f40` | nnResultGetModule: extracts the module field as the low 9 bits of the result code | C |
| `0x7004d49f50` | nnResultGetDescription: extracts the description field, bits 9 through 21 of the result code | C |
| `0x7004d49f60` | nnResultIsSuccess: returns 1 when the result code is zero and 0 otherwise | C |
| `0x7004d49f70` | nnResultIsFailure: returns 1 when the result code is non-zero and 0 otherwise | C |
| `0x7004d49f80` | nnResultSuccess: returns the constant success value 0 | C |
| `0x7004d49f90` | `nn::ro::InitializeForRuntime:` one-time guard, initialises the reader-writer lock at +`0x10` and cal... | C |
| `0x7004d49ff0` | `nn::ro::InitializeWithPortName:` builds the ro runtime — reader-writer lock, exp heap, mutex and t... | C |
| `0x7004d4a1a0` | forwards to `nn::ro::InitializeWithPortName` with the `"ldr:ro"` port name at `x0`+`0xe2a` | C |
| `0x7004d4a1b0` | `nn::ro::Finalize:` takes the write lock and module mutex, tears down the module registry via f_700... | C |
| `0x7004d4a350` | `nn::ro::GetBufferSize:` checks the header magic at `x1`+`0x10` (`0x524e` with `0x304f0000`) and copies the... | C |
| `0x7004d4a380` | `nn::ro::RegisterModuleInfo:` stashes the caller's module base at +`0xde8` on the stack and calls the... | C |
| `0x7004d4a3b0` | locks the module mutex, checks the header magic in `x1`'s first word and records the module in the... | I |
| `0x7004d4a4e0` | `nn::ro::RegisterModuleInfo` overload: passes a stack result word and the base at +`0xe68` through to... | C |
| `0x7004d4a514` | empty stub, 7 lines in a 12-byte span: no operations at all beyond the two trap sites | I |
| `0x7004d4a520` | `nn::ro::UnregisterModuleInfo:` unlinks the module from the list based at +`0x10` under the mutex at... | C |
| `0x7004d4a5e0` | `nn::ro::LoadModule:` tail-calls the 2496-byte loader at `f_7004d4a5f0` with a zero fifth argument | C |
| `0x7004d4a5f0` | NRO loader: validates the header magic, applies the relative and PLT relocations and warns about... | C |
| `0x7004d4afb0` | `nn::ro::LoadModule` entry: 8 lines that tail-call the relocating loader at `f_7004d4a5f0` | C |
| `0x7004d4afc0` | `nn::ro::LookupSymbol:` zeroes the third argument and tail-calls the shared symbol walker at f_7004... | C |
| `0x7004d4afd0` | symbol walker: takes the module read lock, walks the module list at +`0x170` and matches each modul... | I |
| `0x7004d4b160` | `nn::ro::LookupNextSymbol:` passes `x2` through unchanged and tail-calls the symbol walker at f_7004d... | C |
| `0x7004d4b180` | `nn::ro::LookupModuleSymbol:` resolves one name in one module via `f_7004d4b1e0`, then returns its va... | C |
| `0x7004d4b1e0` | symbol matcher with 7 callers: walks the module's symbol entry tables at `0x50`-byte stride and com... | I |
| `0x7004d4b2e0` | `nn::ro::UnloadModule:` finds the dynamic segment, runs the TLS-destructor count helper and compare... | C |
| `0x7004d4b4b0` | `nn::ro::FindDynamicSegment:` under the read lock searches the module list at +`0x170` for the entry... | C |
| `0x7004d4b5a0` | `nn::ro::ProtectFullRelroForAllModules:` takes the read lock and runs the PLT/GOT fixer `f_7004d4b63`... | C |
| `0x7004d4b630` | fixes one module's PLT/GOT relocations, asserting that m_ArchData.defaultPltGot is zero | C |
| `0x7004d4b8a4` | thunk: loads `x0` from [`x0`] and tail-dispatches its vtable slot +0x8, doing nothing when the pointe... | I |
| `0x7004d4b8bc` | forwarder: tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x18` | C |
| `0x7004d4b8c4` | sf request dispatch: probes the sub-object at +`0x18` then issues the hipc calls using the byte at... | I |
| `0x7004d4b994` | 8-byte accessor: returns `x0`+`0x10`, the embedded sub-object of the sf object | I |
| `0x7004d4b99c` | forwards to the sf request helper `f_7004d4b9f4` with the object at `x0`+0x8 and a zero seventh argument | I |
| `0x7004d4b9a8` | forwards to `f_7004d4bb2c` with the object at `x0`+0x8 and command id 1 in `x3` | I |
| `0x7004d4b9b4` | forwards to `f_7004d4bc30` with the object at `x0`+0x8 and the id 2 in `x4` | I |
| `0x7004d4b9c0` | forwards to `f_7004d4bb2c` with the object at `x0`+0x8 and command id 3 in `x3` | I |
| `0x7004d4b9cc` | forwards to `f_7004d4bd3c` with the object at `x0`+0x8 and command id 4 in `x3` | I |
| `0x7004d4b9d8` | forwards to `f_7004d4be70` with the object at `x0`+0x8 and the extra argument 0xa in `x5` | I |
| `0x7004d4b9e4` | 8-byte accessor: returns `x0`+0x8, the base of the embedded hipc interface | I |
| `0x7004d4b9ec` | adjustor thunk: subtracts 8 from `x0` to recover the enclosing object | I |
| `0x7004d4b9f4` | sends one sf request: reads the handle at `x0`+0x4, calls `f_7005232bc0` and `f_7005232c20` and convert... | I |
| `0x7004d4bb2c` | common sf request marshaller with 12 callers: builds the header from the handle at `x0`+0x4 and the... | I |
| `0x7004d4bc30` | sf request variant with a second command word: the id in `x4` plus the `0x4653` tag, wrapped around t... | I |
| `0x7004d4bd3c` | sf request that closes the native handle it receives with `nn::os::CloseNativeHandle` on the way out | I |
| `0x7004d4be70` | sf request carrying argument 0xa in `x5` that also closes a native handle with `nn::os::CloseNativeH`... | I |
| `0x7004d4bfb0` | thunk: calls the object at `x8`+0x8 through vtable slot +`0x30` with a zero first argument | I |
| `0x7004d4bfd0` | deleting-destructor stub: 5 lines in a 4-byte span that only tail-call operator delete | C |
| `0x7004d4bfd4` | closes the object's handle: stores the word from [`x8`] on the stack and calls `nn::os::CloseNativeH`... | I |
| `0x7004d4c038` | 6-line stub in an 8-byte span that tail-calls operator delete as the deleting destructor | C |
| `0x7004d4c040` | zero-fills a module-header block on the stack, fills it through `f_7004d7000c` and returns a null p... | C |
| `0x7004d4c170` | vtable slot 11 forwarder: tail-calls `f_7004c005c0` with the container at `x1`+0x8 and the allocator... | I |
| `0x7004d4c190` | `nn::ro::ProtectRelro:` re-protects the RELRO range described from `x3`+`0x20`, calling `f_7004d6ffec`/f_... | C |
| `0x7004d4c2c0` | `nn::ro::detail` RELRO descriptor builder: zeroes a stack record, fills it via `f_7004d7000c` and rep... | C |
| `0x7004d4c530` | `nn::ro::detail` symbol fixup: bounds the table at +`0x88` (`x8` against `x9`>>4) and resolves each entry... | C |
| `0x7004d4c6c0` | `nn::ro::detail` table walk over `0x30`-byte entries, indexing with the `0xaaab` multiply from the coun... | C |
| `0x7004d4c780` | `nn::ro::detail:` the same `0x30`-byte table walk over +`0x80` and +`0x98` that also reads the module bas... | C |
| `0x7004d4c8c0` | `nn::ro::detail:` validates the segment at +`0x38` (at least `0x18` bytes) and flag bit 1 of the byte a... | C |
| `0x7004d4c970` | `nn::ro::detail:` walks the module's `0x18`-byte entries from +`0x10` and registers each one via f_7004... | C |
| `0x7004d4cac0` | `nn::ro::detail:` opens the module registry through the handle at +`0x138` and walks the list at +`0x150` | C |
| `0x7004d4cb70` | empty stub, 8 lines in a 16-byte span: no operations besides the three trap sites | I |
| `0x7004d4cb80` | reports the failure through `nn::diag::detail` and then tail-calls `nn::ro::BindEntry` | I |
| `0x7004d4cb8c` | `nn::ro::BindEntry:` spills `x0`-`x8` and v0-v7, calls `f_7005237140` with the saved registers and restor... | C |
| `0x7004d4cc00` | `nn::sf::GetNewDeleteMemoryResource:` runs the one-time guard at +`0x4a0` and returns the resource at... | C |
| `0x7004d4cc60` | `nn::sf::GetGlobalDefaultMemoryResource:` returns the 64-bit memory resource stored at +`0xa58` | C |
| `0x7004d4cc70` | `nn::sf::SetGlobalDefaultMemoryResource:` stores `x0` into the global at +`0xa58`, keeping the previous... | C |
| `0x7004d4cc90` | `nn::sf::GetCurrentMemoryResource:` creates the TLS slot at +`0xa30` once under the mutex, then retur... | C |
| `0x7004d4cd20` | `nn::sf::SetCurrentMemoryResource:` stores the resource in the thread's TLS slot, then returns the... | C |
| `0x7004d4cdc0` | `nn::sf::GetCurrentEffectiveMemoryResource:` returns the TLS resource, falling back to the guarded... | C |
| `0x7004d4ceb8` | `nn::sf::ScopedCurrentMemoryResourceSetter` constructor: saves the current TLS resource and install... | C |
| `0x7004d4cf5c` | ScopedCurrentMemoryResourceSetter destructor: restores the saved resource into the TLS slot at +0... | C |
| `0x7004d4cf70` | `nn::sf::detail:` under the mutex reads the thread's resource slot and allocates a new resource obj... | C |
| `0x7004d4d060` | `nn::sf::detail:` resolves the inner object from `x0`-`x3` and calls its vtable slot +`0x18`, or tail-cal... | C |
| `0x7004d4d0a0` | 5-line, 4-byte stub that only tail-calls operator delete | C |
| `0x7004d4d0a4` | loads the allocator pointer at +`0xdc8` and tail-calls operator new with it | I |
| `0x7004d4d0b8` | loads the allocator pointer at +`0xdc8` and tail-calls the matching operator delete | I |
| `0x7004d4d0cc` | equality thunk: returns 1 when `x0` and `x1` are equal and 0 otherwise | I |
| `0x7004d4d0e0` | `nn::sf::cmif:` returns the thread-local pointer stored at `nn::os::GetCurrentThread`()+`0x100` | C |
| `0x7004d4d100` | `nn::sf::cmif:` swaps the pointer at GetCurrentThread()+`0x100` with `x19` in an stxr loop and returns... | C |
| `0x7004d4d140` | `nn::sf::GetFsInlineContext:` atomically loads the byte at `x0`+`0x100` and returns it | C |
| `0x7004d4d150` | `nn::sf::SetFsInlineContext:` stores `x1` into the byte at `x0`+`0x100` with a store-exclusive retry loop | C |
| `0x7004d4d170` | `nn::sf::cmif:` initialises a table of `x2` entries `0x30` bytes apart at +`0x18`, clearing +0x8 and +0x1... | C |
| `0x7004d4d1d0` | `nn::sf::cmif:` walks the `0x20`-byte entry table and destroys each entry through an indirect call | C |
| `0x7004d4d240` | `nn::sf::cmif:` fills the request header — count 1 at +`0x10`, two tables from +`0x178`, `x1` at +`0x18` an... | C |
| `0x7004d4d270` | `nn::sf::cmif:` under the mutex frees every block in the list bounded by +`0x20` and +`0x28` and resets it | C |
| `0x7004d4d340` | `nn::sf::cmif:` pushes `x19` onto the singly-linked list at +`0x18` under the mutex at +`0x10` | C |
| `0x7004d4d384` | `nn::sf::cmif:` takes the head of the +`0x18` list and tail-dispatches its vtable slot +0x8 | C |
| `0x7004d4d3c0` | `nn::sf::cmif:` sizes the `0x30`-byte table for `x2` entries under the mutex, using the `0xaaab` multiply... | C |
| `0x7004d4d494` | `nn::sf::cmif:` pops the head of the +`0x18` list under the mutex at +`0x10` and returns it | C |
| `0x7004d4d4e0` | Domain::ReserveEntry: reserves one `0x30`-byte slot for index `x2` in the domain table under the SdkM... | C |
| `0x7004d4d5c0` | `nn::sf::cmif:` looks up the `0x30`-byte table entry for index `x2` under the mutex, with no growth path | C |
| `0x7004d4d660` | Domain::UnReserveEntry: releases the reserved `0x30`-byte table slot for index `x2` under the SdkMute... | C |
| `0x7004d4d700` | `nn::sf::cmif:` converts the object id in `x1` into a `0x30`-byte table slot and dispatches through a f... | C |
| `0x7004d4d7b4` | Domain::RegisterObject: registers the object at `x0`-0x8 into slot `x1` of the domain table under the... | C |
| `0x7004d4d878` | `nn::sf::cmif:` rejects id 0 and then walks the domain entry for id `x1`-1 to find or replace its object | C |
| `0x7004d4d9a8` | adjustor forwarder: shifts `x0` down by 8, truncates `x1` to 32 bits and tail-calls `f_7005237180` | C |
| `0x7004d4d9b4` | `nn::sf::cmif:` resolves id `x1`-1 against the entry's count at +`0x10` and pointer at +`0x18`, then call... | C |
| `0x7004d4da90` | Domain::GetObject: looks up the object for id `x1`-1 in the domain table based at +`0x10` | C |
| `0x7004d4db6c` | `nn::sf::cmif:` sets up the request object — zero at +0x8, the table from +`0x180` plus `0x10` at +0x0... | C |
| `0x7004d4db8c` | `nn::sf::cmif:` calls the object's first vtable slot and, when it returns non-null, passes the resu... | C |
| `0x7004d4dbcc` | vtable slot 0 forwarder: tail-calls `nn::sf::impl` (`f_7005232ba0`) on the sub-object at `x0`+`0x10` | C |
| `0x7004d4dbd4` | vtable slot 1: probes the sub-object at +`0x10` with `f_7005232bb0`, then tail-dispatches the list he... | I |
| `0x7004d4dc24` | vtable slot 2: constant-return stub that always returns 0 | I |
| `0x7004d4dc30` | `nn::sf::hipc:` stores `x0` into the global hook slot at +`0x4a8` | C |
| `0x7004d4dc40` | `nn::sf::hipc:` stores `x0` into the second global hook slot at +`0x4b0` | C |
| `0x7004d4dc50` | `nn::sf::hipc:` calls the hook installed at +`0x4a8` with the zero-extended 32-bit `x0`, doing nothing... | C |
| `0x7004d4dc70` | `nn::sf::hipc:` calls the hook installed at +`0x4b0` with the zero-extended 32-bit `x0`, doing nothing... | C |
| `0x7004d4dc88` | `nn::sf::hipc:` zeroes a 16-bit stack field, passes it to `f_7005237200` and gives up when that call... | C |
| `0x7004d4dcec` | `nn::sf::hipc:` dispatches the object's first vtable slot, then `f_7005237220`, then the object's nex... | C |
| `0x7004d4dd50` | `nn::sf::hipc` forwarder: moves `x1` into `x0` and tail-calls `f_7004d4e8d0` | C |
| `0x7004d4dd60` | `nn::sf::hipc` wrapper: moves `x1` into `x0` and tail-calls `f_7004d4de70` | C |
| `0x7004d4dd70` | hipc call wrapper: calls `f_7004d4e5a0`, then closes the handle via `nn::os::CloseNativeHandle` or re... | C |
| `0x7004d4ddf0` | hipc wrapper: calls `f_7004d4e150` with mode 0x4, closes the handle on failure, else tails `f_7004d4`... | C |
| `0x7004d4de70` | `nn::sf::hipc` IPC request: builds a `0x10`-byte stack message tagged `0x140000` and submits it via nn:... | C |
| `0x7004d4e150` | `nn::sf::hipc` IPC request: builds a `0x100`-byte message tagged `0x100000` and submits it via `nn::sf::`... | C |
| `0x7004d4e4a0` | hipc teardown: walks the entry count at +`0x44` and closes each native handle with `nn::os::CloseNat`... | C |
| `0x7004d4e5a0` | `nn::sf::hipc` IPC request: builds a `0x100`-byte message tagged `0x100010` with command 7 and calls nn... | C |
| `0x7004d4e8d0` | `nn::sf::hipc` IPC request: builds a `0x20`-byte message tagged `0x120000` and dispatches it through nn... | C |
| `0x7004d4ebb0` | hipc argument check: compares `x1` with 4, loads the word at +0x0 and tail-calls `f_7004d4ebcc` | C |
| `0x7004d4ebcc` | parses three bytes at `x1` into the object: stores the base at +`0x18` and clears the qword at +`0x20` | I |
| `0x7004d4ece8` | hipc ctor: stores `x1`/`x2` at +0x0/+0x8, tests the byte at +0xb against 3, else `f_7004d4eea8` | C |
| `0x7004d4eea8` | unpacks bit-fields of `x2` into the bytes at `x1`+0x3 and `x1`+0x4 and stores `x2`/`x3` into the object | I |
| `0x7004d4efa4` | writes the 16-bit value `x1` through the pointer held at +`0x18` | I |
| `0x7004d4efb0` | returns the 32-bit field behind the pointer stored at +`0x18` | I |
| `0x7004d4efbc` | writes the pointer `x1` through the pointer held at +`0x28` | I |
| `0x7004d4efc8` | returns the 64-bit value behind the pointer stored at +`0x28` | I |
| `0x7004d4efd4` | stores `x2` into the 32-bit array behind +`0x30` at index `x1` | I |
| `0x7004d4efe0` | reads the 32-bit array behind +`0x30` at index `x1` | I |
| `0x7004d4efec` | stores `x2` into the 32-bit array behind +`0x38` at index `x1` | I |
| `0x7004d4eff8` | reads the 32-bit array behind +`0x38` at index `x1` | I |
| `0x7004d4f004` | packs `x2`/`x3` and a flag bit from `x1` into the two descriptor words at +`0x40` | I |
| `0x7004d4f03c` | reads the descriptor pair at +`0x40` indexed by `x1` and rebuilds the 64-bit value | I |
| `0x7004d4f068` | returns the low four bits of the descriptor at +`0x40` indexed by `x1` | I |
| `0x7004d4f07c` | packs `x2`, `x3` and `x4` into the word at +`0x48` + `x1`*0xc + 0x8 | I |
| `0x7004d4f0cc` | reads the 12-byte entry at +`0x48` index `x1` into the record at `x8` (qword plus a flags word at +`0x10`) | I |
| `0x7004d4f110` | packs `x2`, `x3` and `x4` into the word at +`0x50` + `x1`*0xc + 0x8 | I |
| `0x7004d4f160` | reads the 12-byte entry at +`0x50` index `x1` into the record at `x8` (qword plus a flags word at +`0x10`) | I |
| `0x7004d4f1a4` | packs `x2`, `x3` and `x4` into the word at +`0x58` + `x1`*0xc + 0x8 | I |
| `0x7004d4f1f4` | reads the 12-byte entry at +`0x58` index `x1` into the record at `x8` (qword plus a flags word at +`0x10`) | I |
| `0x7004d4f238` | returns the 64-bit field at +`0x60` | I |
| `0x7004d4f240` | stores `x2` and an `x3`-derived halfword into the descriptor pair behind +`0x68` at index `x1` | I |
| `0x7004d4f25c` | reads the descriptor pair behind +`0x68` at index `x1` and returns it with the low 7 bits shifted int... | I |
| `0x7004d4f27c` | loads the 32-bit field at +`0x44` and tail-calls `nn::sf::hipc` `f_7005237260` | C |
| `0x7004d4f284` | returns a 16-byte span pointing `0x10` bytes into the object at +`0x188` | I |
| `0x7004d4f298` | if the handle at `x1`+`0x58` is set, registers a wait on it using the user data at +`0x60` | C |
| `0x7004d4f378` | hipc wait object: dispatches the virtual at `x0`+0x8, then links the multi-wait holder under the mu... | C |
| `0x7004d4f41c` | calls `nn::sf::hipc` `f_70052372a0` then dispatches the virtual at `x0`+0x8 with a stack pointer as `x2` | C |
| `0x7004d4f4c0` | hipc client teardown: walks the client list, closes each native handle and builds error `0x3240b` | C |
| `0x7004d4f654` | returns the 64-bit field at +0x8 | I |
| `0x7004d4f65c` | returns 0 and clears the 64-bit value at `x1` | I |
| `0x7004d4f668` | empty function, 5 lines: no operations at all, falls straight to the return | I |
| `0x7004d4f66c` | clears the flag at +`0x70`, sets the holder user data to 1 and re-signals the event under the mutex... | C |
| `0x7004d4f6c8` | same body as `0x7004d4f66c`: clears +`0x70`, sets user data 1, links the holder at +`0x160` and signals... | C |
| `0x7004d4f724` | returns the constant `0x20b` without reading any argument | I |
| `0x7004d4f72c` | empty stub, 5 lines: no operations, immediate return | I |
| `0x7004d4f730` | dispatches an `nn::sf::cmif` request on the command word at `x2`, masked to `0xfffe` and bounded by 6 | C |
| `0x7004d4f8f8` | dispatches the virtual at `x0`+`0x10`, then releases the object it returned by clearing the pointer a... | I |
| `0x7004d4f998` | releases the object at +`0x48` (calls its virtual at +0x8) and tail-dispatches the destructor slot... | I |
| `0x7004d4fa18` | third copy of the +`0x70`/user-data-1 wait fixup: clears the flag, links the holder at +`0x160` and s... | C |
| `0x7004d4fa74` | writes the 64-bit value `x1` at +0x8 | I |
| `0x7004d4fa7c` | builds an `nn::sf::hipc` request through `f_70052372f0` using the vtable at +`0x1a0` and the buffer at... | C |
| `0x7004d4fb50` | if the object at +0x8 holds a waiter at +`0x48`, unlinks it and re-signals the multi-wait event | C |
| `0x7004d4fca8` | stores `x1` and `x2` as the 16-byte value at `x0` | I |
| `0x7004d4fcb0` | dispatches the object at `x0`+`0x10` through `nn::sf::cmif` `f_70052371b0` and returns early when the res... | C |
| `0x7004d4fdb4` | hipc close path: packs error `0x3d60b`, reads the waiter at +`0x48` and re-signals the multi-wait obj... | C |
| `0x7004d4ff10` | forwards the 64-bit value at `x0` to `nn::sf::hipc` `f_7005237300` as `x2` | C |
| `0x7004d4ff18` | returns 0 and writes the low halfword of the field at +`0x60` of the object at +0x8 into `x1` | I |
| `0x7004d4ff2c` | dispatches the virtual at +`0x38` of the object at `x0` and returns error `0x20a` when it fails | I |
| `0x7004d4ff80` | fills a `0x20`-byte descriptor from the spans at +`0x188` and +`0x1c0`, resolving them through `nn::sf::`... | C |
| `0x7004d4ffc8` | initializes the event at +`0x70` and the multi-wait set, then links the holder | C |
| `0x7004d500a0` | unlinks and finalizes the multi-wait holder at +`0x148`/+`0x150`, then unlinks every holder of the ob... | C |
| `0x7004d50198` | stores `x2` at +`0x54`, sets the holder user data to 2 and links the holder at +`0x40` | C |
| `0x7004d50200` | dispatches the virtual at +`0x48`, then links the wait holder with the user data derived from `x2` | C |
| `0x7004d50290` | dispatches the virtual at +`0x48`, clears the byte at +`0x61` and links the wait holder under the mutex | C |
| `0x7004d50354` | calls `nn::sf::hipc` `f_7005237360` into a zeroed stack slot and returns early when a value came back | C |
| `0x7004d503a4` | copies the name in `x3` with strcpy and registers the wait holder for the new session | C |
| `0x7004d504b4` | forwards to `nn::os::ClearEvent` on the event at +`0x70` | C |
| `0x7004d504bc` | forwards to `nn::os::SignalEvent` on the event at +`0x70` | C |
| `0x7004d504d0` | waits on the object's multi-wait set: takes both mutexes, moves the holders and calls `nn::os::Wai`... | C |
| `0x7004d505b4` | checks a wait result: needs user data 1 and a clear byte at +`0x70`, else reports through `nn::diag`... | C |
| `0x7004d50630` | second wait-result check: same user-data and +`0x70` test, then `nn::sf::hipc` `f_7005237270` and the c... | C |
| `0x7004d506ac` | third wait-result check that also calls `nn::sf::hipc` `f_7005237390` before chaining to `f_7004d5073c` | C |
| `0x7004d5073c` | wait-result check whose body loops back to its own L_7004d50774 label before chaining to `f_7004d5`... | I |
| `0x7004d507cc` | after the user-data check, copies the reply with memcpy and calls the `nn::sf::hipc` callback f_700... | C |
| `0x7004d508cc` | switches on the tag byte at `x1`+`0x40` (1/2/3) to unlink or finalize the holder, default `nn::detail:`... | C |
| `0x7004d509d0` | user-data check then copies a `0x100`-byte block with memcpy and calls the hipc callback `f_7005237390` | C |
| `0x7004d50abc` | handles the user-data 2 result: dispatches the object at +`0x68` and re-signals the event under the... | C |
| `0x7004d50be8` | routes the wait result for user data 1 and 2 to the matching `nn::sf::hipc` callbacks `f_70052373c0`... | C |
| `0x7004d50ca8` | converts an error with `f_70052373d0` and reports it through `nn::diag`'s error helper `f_7005231ec0` | C |
| `0x7004d50cfc` | second error-report path: stores the `f_70052373d0` result on the stack and reports it through f_70... | C |
| `0x7004d50d40` | retries the `f_70052373d0` conversion in the L_7004d50d60 loop, reports through `f_7005231ec0` and co... | C |
| `0x7004d50d94` | re-links the wait holder with the user data from the result and signals the event at +`0xd8` | C |
| `0x7004d50de8` | stores `x1` into the field at +0x8 of `x0` | I |
| `0x7004d50df0` | stores the `f_70052373e0` result on the stack, then dispatches the virtual at +0x8 of the object at... | C |
| `0x7004d50eb0` | vtable slot 0 of class `0x70057412d0`: parses the 16-bit request at `x1` into the fields at +`0x10` and... | I |
| `0x7004d51168` | vtable slot 1: returns 0 and writes the descriptor selected by the 2-bit index at obj+`0x18` into `x1` | I |
| `0x7004d51190` | vtable slot 2: returns error `0x31a0b` or `0x3480b` depending on the byte at +`0x4d` and the sum at +`0x70` | I |
| `0x7004d513f0` | vtable slot 3: closes the native handles owned by the slot when the flag at +`0x50` is set | C |
| `0x7004d514f0` | vtable slot 4: returns the constant `0x20b` | I |
| `0x7004d51500` | vtable slot 5: clears the `0x62`-byte buffer and rebuilds the request via `f_7004d519e0` when +`0x51` i... | C |
| `0x7004d51640` | vtable slot 6: packs the counters at +`0x38` and the bytes at +`0x52` into the buffer at +`0x8c` when +... | I |
| `0x7004d51740` | vtable slot 7: walks the array at +`0x2a` while +`0x4f` is set, dispatching `f_7005237310` per entry | C |
| `0x7004d51820` | vtable slot 8: walks the reply buffer at +`0x62` for the count at +`0x38` and hands the pair to f_700... | I |
| `0x7004d51900` | vtable slot 9: rounds the size to 4 bytes, clears the scratch buffer with memset and rebuilds via... | C |
| `0x7004d519d4` | empty function, 7 lines: no operations, return only | I |
| `0x7004d519e0` | zeroes the `0x20`-byte record at `x8` and dispatches the entry's virtual through `f_7004c9a8f0` | I |
| `0x7004d51b38` | empty function, 5 lines: prologue and return only | I |
| `0x7004d51b3c` | empty stub, 5 lines: vtable slot 1 of `0x7005741380` with no body | I |
| `0x7004d51b40` | vtable slot 4: dispatches through `nn::sf::cmif` `f_70052371b0` on the sub-object at +`0x18` and return... | C |
| `0x7004d51c44` | forwards to `nn::sf::hipc` `f_7005237320` on the sub-object at +0x8 with the 32-bit length `x2` | C |
| `0x7004d51c50` | forwards the pointer at +0x8 to `nn::sf::hipc` `f_7005237300` as `x2` | C |
| `0x7004d51c58` | returns 0 and writes the low halfword of the field at +`0x60` of the object at +`0x10` into `x1` | I |
| `0x7004d51c6c` | dispatches the virtual at +`0x38` of the object at +0x8 and returns error `0x20a` on failure | I |
| `0x7004d51cc0` | resolves the handle in the stack slot with `f_70052373f0` and, on success, links the wait holder an... | C |
| `0x7004d51d74` | unpacks the `0x10`-byte descriptor at `x2` (`0x4653` tag) and passes it to the dispatcher `f_7004d51e7c` | I |
| `0x7004d51e7c` | dispatch table on `x4` (0..4, byte table at `x9`+`0x5fc`) routing to `f_7004d52180`, `f_7004d522ec` and f_7... | I |
| `0x7004d52180` | calls the virtual in `x2` with the table entry at `x1`+`0x1e0` and closes the resulting handle | C |
| `0x7004d522ec` | same virtual-call pattern as `f_7004d52180` but reads the table entry at `x1`+`0x1e8` and closes the ha... | C |
| `0x7004d52460` | invokes the virtual in `x2` with the table entry at `x1`+`0x1f0` and closes the handle via `nn::os::Clos`... | C |
| `0x7004d525cc` | passes the object at `x0`+0x8 (null when `x0` is null) to `f_7004d525ec` | I |
| `0x7004d525ec` | copies the request payload with memcpy in `0x3000`-byte steps after checking the tag byte at `x2` aga... | C |
| `0x7004d52758` | vtable slot 0 of class `0x70057414d0`: validates the byte at `x1`+0x7 (max 8) and returns `0x1d60a` or... | I |
| `0x7004d52844` | thunk: forwards to the virtual at +0x8 of the object at `x0`+0x8 | I |
| `0x7004d52854` | thunk: forwards to the virtual at +`0x10` of the object at `x0`+0x8 | I |
| `0x7004d52864` | thunk: forwards to the virtual at +`0x18` of the object at `x0`+0x8 | I |
| `0x7004d52880` | vtable slot 4: when the count at +`0x48` is at least 1, walks the entries and returns 0 | I |
| `0x7004d5292c` | vtable slot 5: dispatches the virtual at +`0x28`, then copies the result and the word at +`0x4c` into... | I |
| `0x7004d5299c` | thunk: forwards to the virtual at +`0x30` of the object at `x0`+0x8 | I |
| `0x7004d529b0` | vtable slot 7: copies one `0x20`-byte record per count at +`0x4c` with memcpy | C |
| `0x7004d52a5c` | thunk: forwards to the virtual at +`0x40` of the object at `x0`+0x8 | I |
| `0x7004d52a6c` | vtable slot 9: dispatches the virtual at +`0x48` with the buffer `x2`+`0x10` and the 32-bit length `x3` | I |
| `0x7004d52ae4` | thunk: forwards to the virtual at +`0x50` of the object at `x0`+0x8 | I |
| `0x7004d52af4` | reads the id at `x1`+`0x44`, finalizes the multi-wait holder and dispatches the object at `x20` before... | C |
| `0x7004d52b40` | `nn::sf::InitializeForHipcServerSessionManagerHandler:` one-shot init that allocates the TLS slot i... | C |
| `0x7004d52b90` | `nn::sf::GetCurrentHipcClientIdOnServer:` returns the TLS value for the client id at +`0x4bc`, else 0 | C |
| `0x7004d52bc0` | returns the byte at +`0x4b8`, the hipc TLS-slot initialised flag | I |
| `0x7004d52bd0` | stores the value at `x0` through the TLS slot at +`0x4bc` when the flag at +`0x4b8` is 1 | C |
| `0x7004d52c00` | returns `f_7005232240` of the id at +`0x4bc` when the flag at +`0x4b8` equals 1, else 0 | C |
| `0x7004d52c30` | atomically increments the 64-bit counter at +`0xa60` in an `ldx64`/`stx64` retry loop | I |
| `0x7004d52c60` | atomically increments the 32-bit counter at `x0` and reports through `nn::diag` when it wraps to zero | C |
| `0x7004d52ca0` | atomically decrements the 32-bit counter at `x0` and returns 1 when it reaches zero, reporting a wrap | C |
| `0x7004d52ce0` | calls `f_7004d700e4` with the 32-bit `x0`, stores the result and reports it through `nn::diag` before f... | C |
| `0x7004d52d10` | zero-extends `x1` to 32 bits and tail-calls `f_7004d7030c` | I |
| `0x7004d52d20` | second call wrapper around `f_7004d700e4` that stores the result, reports via `nn::diag` and continue... | C |
| `0x7004d52d50` | returns the current thread pointer (tpidrro) | I |
| `0x7004d52d60` | compares the thread pointer with `x1` and picks `f_7004d7014c` or `f_7004d70154`, returning 0 when the... | I |
| `0x7004d52dc0` | maps the `f_7004d7015c` result: `0x25a0b` when the low 22 bits are `0xf601`, 0 when the result is 0 | I |
| `0x7004d52e10` | calls `f_7004d700f4` on a two-word stack record and chains the result into `f_7004d52e70` | I |
| `0x7004d52e70` | third `f_7004d700e4` call wrapper: stores the result, reports via `nn::diag` and continues to f_7004d... | C |
| `0x7004d52ea0` | zeroes `x3` and `x4` and tail-calls `f_7004d702ec` | I |
| `0x7004d52eb0` | looks the session up with `f_7005237400` and dispatches its virtual at +`0x30`, reporting a miss thro... | C |
| `0x7004d52f10` | forwards to `nn::os::InitializeMultiWaitHolder` with the arguments unchanged | C |
| `0x7004d52f20` | looks the session up with `f_7005237400` and dispatches its virtual at +`0x20`, falling back to f_700... | C |
| `0x7004d52f70` | calls `f_7004d70264` with zeroed padding and maps a low-22-bit result of `0xce01` to error `0x160b` | I |
| `0x7004d52fb0` | calls `f_7004d700e4` and, on a non-zero result, reports it through `nn::diag` before `f_7004d52fe0` | C |
| `0x7004d52fe0` | tail-calls `nn::os::InitializeMultiWaitHolder`, forwarding all arguments | C |
| `0x7004d52ff0` | checks the thread pointer against `x2` and routes the 32-bit request to `f_7004d702b4` or `f_7004d7029c` | I |
| `0x7004d530a0` | thread-pointer check then `f_7004d702b4`/`f_7004d7029c`, with the L_7004d53160 path returning 2 | I |
| `0x7004d53170` | runs the request through `f_7004d7029c` and reports failures with `nn::diag` after comparing the thre... | C |
| `0x7004d53210` | third forwarder to `nn::os::InitializeMultiWaitHolder`; tail call only | C |
| `0x7004d53220` | if the server at +`0x4c0` exists, dispatches its first virtual with the 32-bit `x8` as `x1` | I |
| `0x7004d53270` | if the server at +`0x4c0` exists, dispatches its virtual at +0x8 and then reads the entry at +0x0 | I |
| `0x7004d532c0` | `nn::sf::InitializeInProcessPort:` builds the in-process port object at +`0x4c0` with an empty list a... | C |
| `0x7004d53310` | `nn::sf::InitializeInProcessPort:` creates an `nn::lmem` unit heap (`0x80`-byte blocks) for the port at... | C |
| `0x7004d53390` | `nn::sf::RegisterPortNameForInProcess:` under the mutex, allocates a node with operator new and app... | C |
| `0x7004d53470` | walks the port-name list under the mutex and returns the readable system-event handle of the entries | C |
| `0x7004d53530` | searches the port-name list under the mutex, comparing each name with strcmp | C |
| `0x7004d535b0` | creates the system event for a registered port name, found with strcmp, via `nn::os::CreateSystemE`... | C |
| `0x7004d536e0` | finds the port entry by name with strcmp under the mutex and hands it to `f_7004d53780` | C |
| `0x7004d53780` | destroys a port entry: clears its system event with `nn::os::ClearSystemEvent` and frees the node w... | C |
| `0x7004d53920` | looks a port up by name under the mutex, dispatches it through `f_7005237310` and reports a miss th... | C |
| `0x7004d53ac0` | finalizes the port entry found under the mutex: deletes it with operator delete, then tail-calls... | C |
| `0x7004d53c48` | vtable slot 1: deleting destructor that tail-calls operator delete | C |
| `0x7004d53c4c` | vtable slot 2: allocates from the `nn::lmem` unit heap stored at +0x8 | C |
| `0x7004d53c54` | vtable slot 3: frees to the `nn::lmem` unit heap stored at +0x8 | C |
| `0x7004d53c5c` | vtable slot 4: returns 1 when `x0` equals `x1`, else 0 | I |
| `0x7004d53c70` | `nn::sf` wrapper around `nn::sm::Initialize` that reports the result through `nn::diag` | C |
| `0x7004d53ca0` | `nn::sf` wrapper around `nn::sm::Finalize` that reports the result through `nn::diag` | C |
| `0x7004d53cd0` | resolves the service name with `f_7005237410` and registers it via `nn::sm::RegisterService` after st... | C |
| `0x7004d53d50` | unregisters a service name via `nn::sm::UnregisterService` after strlen, reporting through `nn::diag` | C |
| `0x7004d53db0` | assert-failure helper: calls the `nn::diag` report routine `f_700522f3d0` unconditionally | C |
| `0x7004d53dc0` | fetches a service handle with `nn::sm::GetServiceHandle` after resolving the name via `f_7005237410`... | C |
| `0x7004d53e20` | fails through `nn::diag` (calls `f_700522f3d0`) and returns; no other work | C |
| `0x7004d53e30` | `nn::sm::Initialize:` takes the mutex at +`0xa68` and waits for the service manager until the count a... | C |
| `0x7004d53f90` | `nn::sm::Finalize:` returns 0 immediately, performing no teardown | C |
| `0x7004d53fa0` | `nn::sm::GetServiceHandle:` validates the 1-byte name in `x1` and issues the request to the service m... | C |
| `0x7004d54110` | `nn::sm::RegisterService:` validates the 1-byte name in `x1` and issues the registration request | C |
| `0x7004d54290` | `nn::sm::UnregisterService:` checks the name length in `x1` and issues the unregister request | C |
| `0x7004d543e8` | sets the thread error word to 0xf, then forwards the two 32-bit arguments to `f_7004d7014c` and f_7... | I |
| `0x7004d54420` | `nn::sm::InitializeForManager:` initializes `nn::sm` and opens `"sm:m"` through `nn::sm::GetServiceHandl`... | C |
| `0x7004d544f0` | `nn::sm::FinalizeForManager:` 9 lines that delegate straight to the `nn::diag` check `f_700522f3d0` | C |
| `0x7004d54500` | `nn::sm::RegisterProcess:` fills the thread request block (`0x200000200010` and the handle at +`0x20`)... | C |
| `0x7004d545b0` | `nn::sm::UnregisterProcess:` fills the request block with opcode `0x200000011` and issues the unregis... | C |
| `0x7004d54604` | forwards to `nn::os::FinalizeMutex` on the mutex at +`0x28` | C |
| `0x7004d54610` | `nn::socket::detail` forwarder: tail-calls `f_7005237480` with the arguments unchanged | C |
| `0x7004d54620` | `nn::socket::detail` forwarder: tail-calls `f_70052374a0` with the arguments unchanged | C |
| `0x7004d54630` | `nn::socket::detail` forwarder: tail-calls `f_70052374b0` with the arguments unchanged | C |
| `0x7004d54640` | `nn::socket::detail` forwarder: tail-calls `f_70052374d0` with the arguments unchanged | C |
| `0x7004d54650` | `nn::socket::detail` forwarder: tail-calls `f_70052374e0` with the arguments unchanged | C |
| `0x7004d54660` | `nn::socket::detail` forwarder: tail-calls `f_7005237500` with the arguments unchanged | C |
| `0x7004d54670` | `nn::socket::detail` forwarder: tail-calls `f_7005237510` with the arguments unchanged | C |
| `0x7004d54680` | `nn::socket::detail` forwarder: tail-calls `f_7005237530` with the arguments unchanged | C |
| `0x7004d54690` | `nn::socket::detail` forwarder: tail-calls `f_7005237540` with the arguments unchanged | C |
| `0x7004d546a0` | `nn::socket::detail` forwarder: tail-calls `f_7005237560` with the arguments unchanged | C |
| `0x7004d546b0` | `nn::socket::detail` forwarder: tail-calls `f_7005237570` with the arguments unchanged | C |
| `0x7004d546c0` | `nn::socket::detail` forwarder: tail-calls `f_7005237590` with the arguments unchanged | C |
| `0x7004d546d0` | `nn::socket::detail` forwarder: tail-calls `f_70052375a0` with the arguments unchanged | C |
| `0x7004d546e0` | `nn::socket::detail` forwarder: tail-calls `f_70052375c0` with the arguments unchanged | C |
| `0x7004d546f0` | `nn::socket::detail` forwarder: tail-calls `f_70052375d0` with the arguments unchanged | C |
| `0x7004d54700` | `nn::socket::detail` forwarder: tail-calls `f_70052375f0` with the arguments unchanged | C |
| `0x7004d54710` | `nn::socket::detail` thunk: tail-jumps to `f_7005237600` with all arguments unchanged | C |
| `0x7004d54720` | forwards its arguments unchanged to `f_7005237620`, a 16-byte `nn::socket::detail` tail thunk | C |
| `0x7004d54730` | tail-jump into `nn::socket::detail` at `f_7005237630`; the entire body is the branch | C |
| `0x7004d54740` | 16-byte `nn::socket::detail` stub that passes control to `f_7005237650` untouched | C |
| `0x7004d54750` | `nn::socket::detail` entry that re-dispatches to `f_7005237660` with `x0`..`x7` as given | C |
| `0x7004d54760` | thin alias of `f_7005237670` in `nn::socket::detail`, 16 bytes, arguments intact | C |
| `0x7004d54770` | tail-call thunk that jumps to `f_7005237690`, the `nn::socket::detail` implementation | C |
| `0x7004d54780` | `nn::socket::detail` jump stub to `f_70052376a0`, arguments not modified | C |
| `0x7004d54790` | 16-byte trampoline into `nn::socket::detail` at `f_70052376b0` | C |
| `0x7004d547a0` | passes the call straight through to `f_70052376d0` (`nn::socket::detail`) | C |
| `0x7004d547b0` | `nn::socket::detail` thunk: tail-jumps to `f_70052376e0` keeping every argument register | C |
| `0x7004d547c0` | forwards to `f_70052376f0` in `nn::socket::detail` as a plain tail call | C |
| `0x7004d547d0` | tail-jump to `nn::socket::detail` `f_7005237710`; no register or stack work | C |
| `0x7004d547e0` | 16-byte `nn::socket::detail` alias that hands the call to `f_7005237720` | C |
| `0x7004d547f0` | `nn::socket::detail` stub: jumps to `f_7005237730` with `x0`..`x7` untouched | C |
| `0x7004d54800` | argument-preserving tail call into `f_7005237740` (`nn::socket::detail`) | C |
| `0x7004d54810` | `nn::socket::detail` thunk to `f_7005237750`; 16 bytes, no locals | C |
| `0x7004d54820` | hands the call to `f_7005237760` in `nn::socket::detail` without touching the arguments | C |
| `0x7004d54830` | `nn::socket::detail` jump stub to `f_7005237770` | C |
| `0x7004d54840` | tail-jumps to `f_7005237790`, preserving every argument (`nn::socket::detail`) | C |
| `0x7004d54850` | 16-byte `nn::socket::detail` thunk forwarding to `f_70052377a0` | C |
| `0x7004d54860` | `nn::socket::detail` tail thunk to `f_70052377c0` | C |
| `0x7004d54870` | `nn::socket::Fcntl:` builds the variadic argument frame on the stack and calls `f_70052377d0` with th... | C |
| `0x7004d54910` | `nn::socket::Fcntl` second entry: same stack variadic frame, calls `f_70052377f0` | C |
| `0x7004d549b0` | `nn::socket::detail` thunk: jumps to `f_7005237810`, arguments unchanged | C |
| `0x7004d549c0` | `nn::socket::EventFdRead:` reads 8 bytes through `f_7005237750` and compares the count with 8 | C |
| `0x7004d54a20` | `nn::socket::EventFdWrite:` writes the 8-byte value `x1` via `f_7005237740`, returning 0 only when 8 by... | C |
| `0x7004d54a50` | `nn::socket::detail` alias of `f_7005237840`; 8-line, 16-byte body | C |
| `0x7004d54a60` | tail-jump into `nn::socket::detail` at `f_7005237860` | C |
| `0x7004d54a70` | `nn::socket::detail` thunk to `f_7005237870`, all arguments forwarded | C |
| `0x7004d54a80` | 16-byte stub handing the call to `f_7005237890` (`nn::socket::detail`) | C |
| `0x7004d54a90` | `nn::socket::detail` entry forwarding to `f_70052378a0` | C |
| `0x7004d54aa0` | jump stub into `f_70052378c0`, the `nn::socket::detail` body | C |
| `0x7004d54ab0` | zero-extends `x0` to 32 bits, then tail-jumps to `f_70052378d0` (`nn::socket::detail`) | C |
| `0x7004d54ac0` | 32-bit-truncating tail thunk to `nn::socket::detail` `f_70052378f0` | C |
| `0x7004d54ad0` | `nn::socket::detail` thunk: tail-jumps to `f_7005237900` untouched | C |
| `0x7004d54ae0` | forwards the call to `f_7005237910` without changing the arguments | C |
| `0x7004d54af0` | 16-byte `nn::socket::detail` trampoline to `f_7005237920` | C |
| `0x7004d54b00` | `nn::socket::detail` tail call to `f_7005237930`, arguments intact | C |
| `0x7004d54b10` | stub that jumps into `nn::socket::detail` at `f_7005237940` | C |
| `0x7004d54b20` | `nn::socket::detail` thunk forwarding to `f_7005237950`; 16 bytes | C |
| `0x7004d54b30` | tail-jump to `f_7005237970` in `nn::socket::detail`, no argument edits | C |
| `0x7004d54b40` | 16-byte `nn::socket::detail` alias of `f_7005237990` | C |
| `0x7004d54b50` | `nn::socket::detail` entry that re-dispatches to `f_70052379b0` | C |
| `0x7004d54b60` | argument-preserving jump to `f_70052379d0` (`nn::socket::detail`) | C |
| `0x7004d54b70` | `nn::socket::detail` thunk to `f_70052379e0`, 8 lines | C |
| `0x7004d54b80` | forwards to `f_7005237a00` in `nn::socket::detail` via tail branch | C |
| `0x7004d54b90` | 16-byte stub into `nn::socket::detail` at `f_7005237a10` | C |
| `0x7004d54ba0` | `nn::socket::detail` tail thunk to `f_7005237a20` | C |
| `0x7004d54bb0` | jump thunk to `nn::socket::detail` `f_7005237a30` | C |
| `0x7004d54bc0` | `nn::socket::detail` alias handing the call to `f_7005237a50` | C |
| `0x7004d54bd0` | 16-byte `nn::socket::detail` thunk to `f_7005237a60` | C |
| `0x7004d54be0` | `nn::socket::detail` entry jumping to `f_7005237a70` | C |
| `0x7004d54bf0` | tail thunk into `f_7005237a80`, arguments passed through | C |
| `0x7004d54c00` | `nn::socket::detail` stub for `f_7005237aa0`; no argument setup | C |
| `0x7004d54c10` | truncates `x1` to 32 bits, then tail-jumps to `nn::socket::detail` `f_7005237ab0` | C |
| `0x7004d54c20` | `nn::socket::detail` thunk to `f_7005237ac0`, 16 bytes | C |
| `0x7004d54c30` | forwards unchanged to `f_7005237ae0` (`nn::socket::detail`) | C |
| `0x7004d54c40` | `nn::socket::detail` jump stub to `f_7005237af0` | C |
| `0x7004d54c50` | tail-jump into `nn::socket::detail` at `f_7005237b00`, arguments intact | C |
| `0x7004d54c60` | 16-byte `nn::socket::detail` alias of `f_7005237b10` | C |
| `0x7004d54c70` | `nn::socket::detail` thunk that re-dispatches to `f_7005237b30` | C |
| `0x7004d54c80` | passes the call to `f_7005237b40` without edits (`nn::socket::detail`) | C |
| `0x7004d54c90` | `nn::socket::detail` tail thunk to `f_7005237b60` | C |
| `0x7004d54ca0` | `nn::socket::detail` stub jumping to `f_7005237b70` | C |
| `0x7004d54cb0` | 16-byte thunk into `nn::socket::detail` at `f_7005237b80` | C |
| `0x7004d54cc0` | `nn::socket::detail` alias for `f_7005237b90`, arguments unchanged | C |
| `0x7004d54cd0` | zeroes `x4` and `x5`, then tail-jumps to `nn::socket::detail` `f_7005237ba0` | C |
| `0x7004d54ce0` | clears `x4` and `x5` before branching to `f_7005237bb0` (`nn::socket::detail`) | C |
| `0x7004d54cf0` | plain `nn::socket::detail` thunk to `f_7005237ba0`, `x4`/`x5` left as the caller set them | C |
| `0x7004d54d00` | plain `nn::socket::detail` thunk to `f_7005237bb0` | C |
| `0x7004d54d10` | `nn::socket::detail` jump stub to `f_7005237bd0` | C |
| `0x7004d54d20` | `nn::socket::detail` thunk forwarding to `f_7005237bf0` | C |
| `0x7004d54d30` | `nn::socket::GetNameInfo:` clears `x7` and the stack options slot, then calls `f_7005237c00` | C |
| `0x7004d54d60` | `nn::socket::GetNameInfo` second entry: zero `x7` and stack slot, calls `f_7005237c10` | C |
| `0x7004d54d90` | `nn::socket::GetNameInfo` variant that reloads the stack options slot into `x8` and tail-calls f_7005... | C |
| `0x7004d54da0` | same stack-slot reload as `x8`, tail-jump to `nn::socket::GetNameInfo` `f_7005237c10` | C |
| `0x7004d54db0` | zeroes `x1` and `x2`, then tail-jumps to `f_7005237c30` (`nn::socket::detail`) | C |
| `0x7004d54dc0` | clears `x1` and `x2` before the tail call to `f_7005237c40` | C |
| `0x7004d54dd0` | plain forwarding thunk to `f_7005237c30`, `x1`/`x2` untouched | C |
| `0x7004d54de0` | plain `nn::socket::detail` thunk to `f_7005237c40` | C |
| `0x7004d54df0` | zeroes `x3` and `x4`, then tail-jumps to `f_7005237c60` (`nn::socket::detail`) | C |
| `0x7004d54e00` | clears `x3` and `x4` before branching to `f_7005237c70` | C |
| `0x7004d54e10` | argument-preserving `nn::socket::detail` thunk to `f_7005237c60` | C |
| `0x7004d54e20` | `nn::socket::detail` thunk to `f_7005237c70`, 16 bytes | C |
| `0x7004d54e30` | jump stub into `nn::socket::detail` `f_7005237c90` | C |
| `0x7004d54e40` | `nn::socket::detail` entry forwarding to `f_7005237cb0` | C |
| `0x7004d54e50` | 16-byte `nn::socket::detail` thunk to `f_7005237cc0` | C |
| `0x7004d54e60` | tail-jump to `f_7005237ce0` (`nn::socket::detail`), arguments as received | C |
| `0x7004d54e70` | `nn::socket::detail` stub for `f_7005237cf0` | C |
| `0x7004d54e80` | forwards the call to `f_7005237d10` in `nn::socket::detail` | C |
| `0x7004d54e90` | `nn::socket::detail` thunk to `f_7005237d30`; no frame use | C |
| `0x7004d54ea0` | 16-byte alias of `nn::socket::detail` `f_7005237d50` | C |
| `0x7004d54eb0` | `nn::socket::detail` tail thunk to `f_7005237d60` | C |
| `0x7004d54ec0` | jump stub to `nn::socket::detail` `f_7005237d70` | C |
| `0x7004d54ed0` | `nn::socket::detail` thunk forwarding to `f_7005237d80` | C |
| `0x7004d54ee0` | 16-byte `nn::socket::detail` entry for `f_7005237da0` | C |
| `0x7004d54ef0` | `nn::socket::detail` thunk to `f_7005237dc0`, arguments unchanged | C |
| `0x7004d54f00` | tail-jump into `nn::socket::detail` at `f_7005237dd0` | C |
| `0x7004d54f10` | `nn::socket::detail` stub to `f_7005237df0` | C |
| `0x7004d54f20` | forwards to `f_7005237e00` (`nn::socket::detail`) as a tail call | C |
| `0x7004d54f30` | 16-byte `nn::socket::detail` thunk to `f_7005237e10` | C |
| `0x7004d54f40` | `nn::socket::detail` jump stub for `f_7005237e30` | C |
| `0x7004d54f50` | moves `x2` into `x0` and tail-jumps to `f_7005237e40` (`nn::socket::detail`), dropping `x0` and `x1` | C |
| `0x7004d54f70` | `nn::socket::detail` thunk to `f_7005237e50` | C |
| `0x7004d54f80` | tail-jump to `f_7005237e60` in `nn::socket::detail` | C |
| `0x7004d54f90` | `nn::socket::detail` entry forwarding to `f_7005237e70` | C |
| `0x7004d54fa0` | vtable slot 12: clears +`0x2c`, +`0x38`, +`0x40` and the flag at `x0`+`0x28`, starts a mutex via `nn::os::In`... | C |
| `0x7004d55020` | `nn::socket::Recv:` 16-byte entry thunk that tail-jumps to `f_7005237490` | C |
| `0x7004d55030` | `nn::socket::RecvFrom:` hands the call to `f_70052374c0` unchanged | C |
| `0x7004d55040` | `nn::socket::Send:` tail-jump stub over `f_70052374f0` | C |
| `0x7004d55050` | `nn::socket::SendTo:` forwards to `f_7005237520` as a tail call | C |
| `0x7004d55060` | `nn::socket::Accept:` 16-byte thunk into `f_7005237550` | C |
| `0x7004d55070` | `nn::socket::Bind:` re-dispatches to `f_7005237580` | C |
| `0x7004d55080` | `nn::socket::Connect:` tail-jumps to `f_70052375b0`, arguments as received | C |
| `0x7004d55090` | `nn::socket::GetPeerName:` thunk over `f_70052375e0` | C |
| `0x7004d550a0` | `nn::socket::GetSockName:` tail-jump thunk to `f_7005237610` | C |
| `0x7004d550b0` | `nn::socket::GetSockOpt:` 16-byte forwarding thunk to `f_7005237640` | C |
| `0x7004d550c0` | `nn::socket::Listen:` tail-jumps to `f_70052329b0` with `x0`..`x1` intact | C |
| `0x7004d550d0` | `nn::socket::SetSockOpt:` forwards to `f_7005237680` unchanged | C |
| `0x7004d550e0` | `nn::socket::SockAtMark:` 16-byte thunk to `f_70052329c0` | C |
| `0x7004d550f0` | `nn::socket::Shutdown:` tail-jump to `f_70052376c0` | C |
| `0x7004d55100` | `nn::socket::Socket:` thunk handing the call to `f_7005237700` | C |
| `0x7004d55110` | `nn::socket::Write:` tail-jumps to `f_7005232a60` | C |
| `0x7004d55120` | `nn::socket::Read:` tail-jumps to `f_7005232a70` | C |
| `0x7004d55130` | `nn::socket::Close:` tail-jumps to `f_7005232a80` | C |
| `0x7004d55140` | `nn::socket::Select:` forwards to `f_7005237780` as a tail call | C |
| `0x7004d55150` | `nn::socket::Poll:` 16-byte thunk into `f_70052377b0` | C |
| `0x7004d55160` | nnsocketFcntl: same variadic stack frame as `nn::socket::Fcntl`, then calls `f_70052377e0` | C |
| `0x7004d55200` | `nn::socket::InetPton:` tail-jump thunk to `f_7005237850` | C |
| `0x7004d55210` | `nn::socket::InetNtop:` forwards to `f_7005237880` | C |
| `0x7004d55220` | `nn::socket::InetAton:` 16-byte thunk to `f_70052378b0` | C |
| `0x7004d55230` | `nn::socket::InetNtoa:` zero-extends `x0` to 32 bits, then tail-jumps to `f_70052378e0` | C |
| `0x7004d55240` | `nn::socket::InetHtons:` tail-jump to `f_7005232860` | C |
| `0x7004d55250` | `nn::socket::InetHtonl:` forwards to `f_7005232880` | C |
| `0x7004d55260` | `nn::socket::InetHtonll:` thunk to `f_7005232890` | C |
| `0x7004d55270` | `nn::socket::InetNtohs:` 16-byte thunk into `f_7005232870` | C |
| `0x7004d55280` | `nn::socket::InetNtohl:` tail-jump thunk to `f_70052328a0` | C |
| `0x7004d55290` | `nn::socket::InetNtohll:` forwards to `f_70052328b0` unchanged | C |
| `0x7004d552a0` | `nn::socket::GetLastErrno:` thunk to `f_7005237980` | C |
| `0x7004d552b0` | `nn::socket::SetLastErrno:` tail-jump to `f_70052379c0` | C |
| `0x7004d552c0` | `nn::socket::RecvMsg:` 16-byte thunk to `f_70052379f0` | C |
| `0x7004d552d0` | `nn::socket::SendMsg:` forwards to `f_7005237a40` | C |
| `0x7004d552e0` | `nn::socket::Ioctl:` tail-jump thunk to `f_7005237a90` | C |
| `0x7004d552f0` | `nn::socket::Open:` hands the call to `f_7005237ad0` | C |
| `0x7004d55300` | nnsocketInitialize: calls `nn::socket::Initialize` (`f_7005237b20`) and masks the result to 22 bits w... | C |
| `0x7004d55320` | nnsocketFinalize: calls `f_7005237b50` (`nn::socket::Finalize`) and masks the result with `0x3fffff` | C |
| `0x7004d55340` | `nn::socket::GetAddrInfo:` zeroes `x4` and `x5`, then tail-jumps to `f_7005237bc0` | C |
| `0x7004d55350` | `nn::socket::GetAddrInfo` second entry: plain tail-jump to `f_7005237bc0` | C |
| `0x7004d55360` | `nn::socket::GetHostByName:` zeroes `x1` and `x2`, then tail-jumps to `f_7005237c50` | C |
| `0x7004d55370` | `nn::socket::GetHostByName` second entry: plain tail-jump to `f_7005237c50` | C |
| `0x7004d55380` | `nn::socket::GetHostByAddr:` zeroes `x3` and `x4`, then tail-jumps to `f_7005237c80` | C |
| `0x7004d55390` | `nn::socket::GetHostByAddr` second entry: plain tail-jump to `f_7005237c80` | C |
| `0x7004d553a0` | nnsocketGetNameInfo: zeroes `x7` and the stack options slot, then calls `f_7005237c20` | C |
| `0x7004d553d0` | nnsocketGetNameInfoWithOptions: passes the stack argument slot through `x8` and tail-jumps to f_700... | C |
| `0x7004d553e0` | `nn::socket::FreeAddrInfo:` tail-jump to `f_7005237be0` | C |
| `0x7004d553f0` | `nn::socket::GetHErrno:` 16-byte thunk to `f_7005237ca0` | C |
| `0x7004d55400` | `nn::socket::HStrError:` tail-jump thunk to `f_7005237cd0` | C |
| `0x7004d55410` | nnsocketResolverGetOption: tail-calls `f_7005237d20`, or stores `0x16` in errno and returns when the... | C |
| `0x7004d55440` | nnsocketResolverSetOption: tail-calls `f_7005237d40`, else sets errno to `0x16` when the handle `x0` is... | C |
| `0x7004d55470` | `nn::socket::GAIStrError:` tail-jump to `f_7005237d00` | C |
| `0x7004d55480` | `nn::socket::Sysctl:` 16-byte thunk to `f_7005237d90` | C |
| `0x7004d55490` | `nn::socket::DuplicateSocket:` tail-jump to `f_7005237db0` | C |
| `0x7004d554a0` | `nn::socket::EventFd:` forwards to `f_7005237800` | C |
| `0x7004d554b0` | `nn::socket::EventFdRead:` plain tail-jump to `f_7005237820` | C |
| `0x7004d554c0` | `nn::socket::EventFdWrite:` plain tail-jump to `f_7005237830` | C |
| `0x7004d554d0` | `nn::socket::GetResourceStatistics:` tail-jump to `f_7005237e20` | C |
| `0x7004d554e0` | `nn::socket::RegisterResourceStatisticsName:` 5-line, 4-byte body that jumps to `f_7005237de0` | C |
| `0x7004d554e4` | slot allocator: bumps the rotating index at `x0`+`0x40`, scans the 16-entry table and updates the cou... | I |
| `0x7004d557b4` | releases slot `x1`: bounds-checks it against 0xf, clears the table entry at `x8` and decrements the c... | I |
| `0x7004d557f0` | nnsocketresolverLog: formats the printf arguments with vsnprintf and `nn::util::SNPrintf` into a lo... | C |
| `0x7004d559a0` | comparison helper: returns 0 when `x1` is zero and `x2` does not exceed `x3`, and -1 otherwise | I |
| `0x7004d559b4` | loads the 32-bit address at `x1` and converts it to network order through `nn::socket::InetHtonl` | C |
| `0x7004d559bc` | loads the 16-bit port at `x1` and converts it with `nn::socket::InetHtons` | C |
| `0x7004d559c4` | loads the 32-bit value at `x1` and converts it with `nn::socket::InetNtohl` | C |
| `0x7004d559cc` | loads the 16-bit value at `x1` and converts it with `nn::socket::InetNtohs` | C |
| `0x7004d559e0` | walks the list threaded through +`0x20` of each node, calling `f_7005237f00` on every element | I |
| `0x7004d55a50` | DNSSerializer::SizeOf over a list: total starts at `0x1c` and each element is sized through f_70052... | C |
| `0x7004d55b60` | DNSSerializer::SizeOf list variant: `0x1c` base total, elements sized with `f_7005237f10` and f_70052... | C |
| `0x7004d55c64` | DNSSerializer::ToBufferInternal: stamps the `0xcafebeef` guard, copies fields with ToBuffer and joi... | C |
| `0x7004d55ea0` | DNSSerializer::ToBuffer: sizes with SizeOf, memsets the buffer and serialises the list through To... | C |
| `0x7004d5602c` | DNSSerializer::ToBufferInternal second variant: same `0xcafebeef` guard and ToBuffer fields, 158 lines | C |
| `0x7004d56270` | DNSSerializer::ToBuffer second variant: sizes with `f_7005237f10`/7f40, memsets, serialises via f_7... | C |
| `0x7004d56400` | DNSSerializer::FromBufferInternal: zero-fills the `0x30`-byte record at `x1`, rebuilds fields with Fr... | C |
| `0x7004d56710` | DNSSerializer::FromBuffer: checks element sizes with SizeOf, reports through `nn::socket::SetLastE`... | C |
| `0x7004d56890` | DNSSerializer::FromBufferInternal second variant: same `0x30`-byte clear at `x1`, fields rebuilt via... | C |
| `0x7004d56ba0` | DNSSerializer::FromBuffer second variant: SizeOf with `f_7005237f10`/7f40, SetLastError on failure,... | C |
| `0x7004d56d1c` | returns strlen(`x1`) + 1, or 1 when the string pointer `x1` is null | C |
| `0x7004d56d50` | measures a string array: clears the total through `x2`, then adds a strlen-based length per pointer... | C |
| `0x7004d56df4` | writes one string out: strlen then memmove of the bytes, guarded by null checks on `x2` and `x21` | C |
| `0x7004d56eb8` | reads one string back: strlen + 1, compares that length with `x22`, then memmoves the bytes into `x2` | C |
| `0x7004d56f80` | DNSSerializer::ToBuffer for a host record: address list plus name, written with `f_7005237f60` and... | C |
| `0x7004d570e0` | DNSSerializer::FromBuffer for a host record: clears it, rebuilds name and address list with memse... | C |
| `0x7004d57230` | resolver destructor: frees the pointer at `x0` through `f_7005237f00`, then zeroes the 16 bytes at `x19` | I |
| `0x7004d57300` | resolver destructor variant (63 lines): same `f_7005237f00` free of `LD64[x0]` and the 16-byte clear... | I |
| `0x7004d573c8` | sizes a two-field record: DNSSerializer::SizeOf on the first pointer, `f_7005238070` on the second,... | C |
| `0x7004d5743c` | same two-field size as its twin entry, but the second accessor is `f_70052380d0` | C |
| `0x7004d574b0` | reads a two-field record: clears `x1` (`0x20` bytes) then fills it via `f_7005238020`, `f_7005238090` and... | C |
| `0x7004d575d4` | same two-field reader with `f_7005238120` as the second accessor and `f_70052380b0` as the resolver h... | C |
| `0x7004d576f8` | writes the two-field record: sizes it with `f_7005237f10`/8070/80c0 and copies both fields out via... | C |
| `0x7004d57880` | DNSSerializer::ToBuffer: sizes the record with the SizeOf helpers `0x7005237f10`/`0x7005238070`/`0x700`... | C |
| `0x7004d57a08` | DNSSerializer::SizeOf for the fixed 4-byte record: returns the constant 4 | C |
| `0x7004d57a10` | DNSSerializer::SizeOf returning the constant 4, in a 16-byte body with two unreachable trap sites | C |
| `0x7004d57a20` | DNSSerializer::SizeOf: counts the linked list at `x1` into the out word at `x2`, then returns the fix... | C |
| `0x7004d57a60` | second copy of the list-counting DNSSerializer::SizeOf at `0x7004d57a20`: counts the list at `x1` int... | C |
| `0x7004d57aa0` | DNSSerializer::ToBuffer: serializes one 4-byte item (tag `0x63`) through the resolver helpers and a... | C |
| `0x7004d57b00` | DNSSerializer::ToBuffer: copies the 4-byte field at [`x3`] to the stack and serializes it at size 4 | C |
| `0x7004d57b70` | DNSSerializer::FromBuffer: zeroes the field at `x1`, reads a 4-byte value through `0x7005237ed0` into... | C |
| `0x7004d57bb0` | duplicate of the 4-byte DNSSerializer::FromBuffer at `0x7004d57b70`: clears `x1`, parses via `0x700523`... | C |
| `0x7004d57bf0` | DNSSerializer::ToBuffer: serializes a list entry in a loop, using `0x7005237f60` for the nested rec... | C |
| `0x7004d57d70` | variant of `0x7004d57bf0` with an extra null check on `x22` before the serialization loop | C |
| `0x7004d57ee0` | DNSSerializer::FromBuffer: zeroes the output at `x1` and the packet with memset, then parses it via... | C |
| `0x7004d58070` | second copy of the memset-first DNSSerializer::FromBuffer at `0x7004d57ee0`, same `0x7005237ff0`/`0x70`... | C |
| `0x7004d581fc` | DNSSerializer::SizeOf: `0x14` plus the length at `x1`+0x8 when the type word at `x1`+0x4 is `0x69`, else... | C |
| `0x7004d58220` | DNSSerializer::SizeOf: sums `0x18`- and `0x14`-byte record sizes over the arrays at `x1`/`x2`, returning... | C |
| `0x7004d58270` | DNSSerializer::ToBuffer: writes a type-`0x69` record by memcpy-ing the `0x14`-byte head from `x3`+0x8 | C |
| `0x7004d58380` | DNSSerializer::FromBuffer: parses a 4-byte value into the stack temp at `x29`+`0x1c` with `0x7005237fe`... | C |
| `0x7004d58460` | DNSSerializer::ToBuffer: rejects null `x3`/`x4` and serializes the entry through `0x70052381a0` | C |
| `0x7004d58520` | DNSSerializer::FromBuffer: parses the optional record at `x5` (null means empty), calling `0x7005237`... | C |
| `0x7004d586a4` | DNSSerializer::SizeOf: forwards to `0x7005238160` on the field at `x1`+0x4 and adds 0xc to the result | C |
| `0x7004d586c0` | twin of `0x7004d586a4`: measures `x1`+0x4 with `0x7005238170` and adds the 0xc header | C |
| `0x7004d586dc` | DNSSerializer::ToBuffer: writes a `0x10`-byte item (tag `0x3c`) via `0x7005237ea0`, then `0x7005238130` a... | C |
| `0x7004d587d8` | same `0x10`-byte DNSSerializer::ToBuffer as `0x7004d586dc` but with framing tag `0x7e` | C |
| `0x7004d588d4` | DNSSerializer::FromBuffer: clears the 16-bit temp at `x29`+`0x1c` and the word at `x29`+`0x18`, then pars... | C |
| `0x7004d589b8` | second copy of the 16-bit clear + parse FromBuffer at `0x7004d588d4`, same `0x70052380f0`/`0x7005237fe`... | C |
| `0x7004d58a9c` | DNSSerializer::SizeOf for the `0x1c`-byte record: returns the constant `0x1c` | C |
| `0x7004d58aa4` | DNSSerializer::ToBuffer: serializes the `0x1c`-byte record with tag `0x32` through the resolver helpe... | C |
| `0x7004d58bac` | DNSSerializer::FromBuffer: clears the 16-bit temp at `x29`-0x4 and the word at `sp`+8 before the `0x70`... | C |
| `0x7004d58c9c` | DNSSerializer::FromBuffer: reads a 16-bit value through `0x7005237ee0` into [`x19`] and returns the 2... | C |
| `0x7004d58cd8` | DNSSerializer::ToBuffer: serializes a 2-byte value with tag `0x35` via `0x7005237ec0` then `0x7005237ea0` | C |
| `0x7004d58d38` | DNSSerializer::FromBuffer: reads a 4-byte value through `0x7005237ed0` into the word at `x19`, returns 4 | C |
| `0x7004d58d74` | DNSSerializer::ToBuffer: serializes a 4-byte value with tag `0x60` via `0x7005237eb0` then `0x7005237ea0` | C |
| `0x7004d58dd4` | destroys the socket object: finalizes the mutex at +`0x88`, calls the virtual destructor from [`x19`+... | I |
| `0x7004d58e30` | locks the socket mutex at +`0x690`, walks the allocation list at +`0x28` with the lmem size calls and... | I |
| `0x7004d58f60` | takes the mutex at +`0x608`, reads the object pointer at +`0x78` and calls through it when it is set | I |
| `0x7004d58fb0` | memset variant of `0x7004d58e30`: under +`0x690` it clears the block and fills in lmem heap totals fo... | I |
| `0x7004d590f0` | locks +`0x690` and frees the block at `x19`-`0x10` with the routine held at +`0x6b8`, then unlocks | I |
| `0x7004d59190` | duplicates a string: strlen at `x0`, allocates len+1 through `0x70052381d0`, then strncpy into it | C |
| `0x7004d591e0` | returns 1 when the object pointer at +`0x78` is non-null, read under the mutex at +`0x608` | I |
| `0x7004d59220` | locks +`0x690` and matches the caller's handle against the socket id at +`0x30`, returning `x0` unchang... | I |
| `0x7004d59270` | reads the 32-bit socket id at +`0x30` under the mutex at +`0x690` and returns it | I |
| `0x7004d592b0` | holds the socket and its inner mutex at +`0x88`, then advances the 4-bit slot counter at [`x8`+0x8] | I |
| `0x7004d59390` | returns `0x41b` when the byte at +`0x20` reports the service already up, else 0, under the mutex at +... | I |
| `0x7004d59400` | fills a stack descriptor (0xa, `0x8000` and `0xa500` fields) and passes it to `0x7005237b40` | I |
| `0x7004d59460` | brings up bsd:a: creates the lmem exp heap under both socket mutexes, calls `0x7004d595b0` and dest... | I |
| `0x7004d595b0` | opens the bsd service: creates the transfer memory and native handles for "bsd:a", "bsd:s" and "b... | C |
| `0x7004d59980` | opens bsd:a under the socket locks, reading the service index at +`0xa8` and calling the opener 0x7... | I |
| `0x7004d59ad0` | sets up a bsd session from the name/handle in `x1` and `x2` under the +`0x608` mutex, ending in the ope... | I |
| `0x7004d59cd0` | shuts the socket subsystem down: with both mutexes held it stops the worker via `0x7004d59df0` and... | I |
| `0x7004d59df0` | stops the socket worker: drops the reference byte at +`0x600` and, at zero, waits for the thread an... | C |
| `0x7004d59ee0` | closes one bsd session: under +`0x608` it clears the flag at +`0x9c` and stops the worker with `0x7004`... | I |
| `0x7004d5a050` | locks +`0x608`, loads the object pointer at +`0x78` and calls into it when non-null (3 elided ops) | I |
| `0x7004d5a0a0` | returns the current errno, or `0x16` when the socket object at +`0x78` is missing | I |
| `0x7004d5a0f0` | second copy of the errno/`0x16` accessor at `0x7004d5a0a0`, same +`0x608` mutex and +`0x78` null test | I |
| `0x7004d5a140` | socket request taking `x0` and `x3` under the +`0x608` mutex; throws through `nn::diag` when the handle a... | I |
| `0x7004d5a330` | twin of the `0x7004d5a140` request path: same +`0x608` lock, +`0x78` handle test and `nn::diag` throw | I |
| `0x7004d5a520` | five-argument socket call under +`0x608` that dispatches through the table entry `0x7005237480` | I |
| `0x7004d5a750` | same five-argument call shape as `0x7004d5a520` but through the table entry `0x70052374a0` | I |
| `0x7004d5a980` | socket option query for handle `x0` and buffer `x2` under +`0x608`, forwarding to `0x7005237a10` | I |
| `0x7004d5aa80` | formats a socket name: rejects null `x1`/`x2`, memsets the destination and calls `0x7004d5af80` and 0x7... | I |
| `0x7004d5ae70` | repeat of the `0x7004d5a980` option query: +`0x608` lock, buffer in `x2`, call `0x7005237a10` | I |
| `0x7004d5af70` | 8-line thunk that tail-calls `0x7005237a10` with the incoming arguments unchanged | I |
| `0x7004d5af80` | clears the caller's block with memset and fills in heap totals from the lmem calls, under the mut... | I |
| `0x7004d5b0b0` | copies a socket address with memcpy and stores the address family byte 8 at [`x24`] | I |
| `0x7004d5b2f0` | converts a name: memcpy of `x2`+1 bytes, then tail-calls the lookup helper `0x7004d5b510` | I |
| `0x7004d5b510` | socket call for the resolver path: +`0x608` mutex, handle at +`0x78`, `nn::diag` on error | I |
| `0x7004d5b700` | twin of `0x7004d5b510` with no direct callers: same +`0x608` locking and diag error path | I |
| `0x7004d5b8f0` | six-argument socket request through the table entry `0x70052374e0`, holding the +`0x608` mutex | I |
| `0x7004d5bb10` | same six-argument request as `0x7004d5b8f0` but through the table entry `0x7005237500` | I |
| `0x7004d5bd30` | option query via `0x7005237a60` under +`0x608`, then tail-calls the name helper `0x7004d5be10` | I |
| `0x7004d5be10` | resolves a name: rejects null `x1`/`x2` and runs `0x7004d5af80`, `0x7004d5b0b0` and `0x7004d5b2f0` | I |
| `0x7004d5c1e0` | the `0x7004d5bd30` option query with its follow-up tail call moved to `0x7004d5c2c0` | I |
| `0x7004d5c2c0` | 8-line forwarder: tail-calls `0x7005237a60`, reached only from `0x7004d5c1e0` | I |
| `0x7004d5c2d0` | socket call under +`0x608` that releases the mutex before the work and throws through `nn::diag` | I |
| `0x7004d5c4c0` | second copy of `0x7004d5c2d0`: +`0x608` lock, early unlock, diag throw at the end | I |
| `0x7004d5c6b0` | two-argument socket call (`x0`, `x2`) under +`0x608`, checking the handle it finds at +`0x78` | I |
| `0x7004d5c870` | near-copy of `0x7004d5c6b0` with 89 elided ops: same +`0x608` lock and diag tail | I |
| `0x7004d5ca30` | third copy of the two-argument socket call at `0x7004d5c6b0`, same lock and error path | I |
| `0x7004d5cbf0` | two-argument socket call variant with 89 elided ops, +`0x608` mutex and diag error path | I |
| `0x7004d5cdb0` | single-argument socket call under +`0x608`; the result goes to the stack word at `x29`+`0x1c` and error... | I |
| `0x7004d5cf70` | twin of `0x7004d5cdb0`: same result word at `x29`+`0x1c`, mutex released before the diag call | I |
| `0x7004d5d130` | single-argument socket call with 95 elided ops, returning its value through `x29`+`0x1c` | I |
| `0x7004d5d300` | single-argument socket call variant (89 elided ops) with the same +`0x608` prologue and diag tail | I |
| `0x7004d5d4c0` | three-argument socket call (`x0`, `x1`, `x2`) under +`0x608` with the result word at `x29`+`0x1c` | I |
| `0x7004d5d680` | twin of `0x7004d5d4c0` with 92 elided ops: same `x0`/`x1`/`x2` capture and stack result word | I |
| `0x7004d5d840` | two-argument socket call (`x0`, `x1`) that loads the handle at +`0x78` before unlocking and reports thr... | I |
| `0x7004d5d9b0` | socket call that copies its `x2`..`x5` arguments into the stack frame at `x29`-`0x58` and `x29`-`0x48` before... | I |
| `0x7004d5db90` | second copy of the 4-argument socket call at `0x7004d5d9b0`, same stack argument block and diag tail | I |
| `0x7004d5dd70` | socket call capturing `x0`, `x2` and `x4` before the +`0x608` lock, with a diag throw on the error path | I |
| `0x7004d5df40` | twin of `0x7004d5dd70`: same `x0`/`x2`/`x4` capture and 93 elided ops ending in the diag throw | I |
| `0x7004d5e110` | two-argument call shaped like `0x7004d5d840`: +`0x608` lock, handle at +`0x78`, diag on failure | I |
| `0x7004d5e280` | near-copy of `0x7004d5e110` with the same two arguments and mutex at +`0x608` | I |
| `0x7004d5e3f0` | single-argument socket call that returns early when the object pointer at +`0x78` is null | I |
| `0x7004d5e560` | socket call under +`0x608` whose result is returned through the stack word at `x29`+`0x1c`, diag on error | I |
| `0x7004d5e750` | second copy of `0x7004d5e560` (same 100 elided ops), with no direct callers | I |
| `0x7004d5e940` | locks +`0x608`, sends the request through `0x7005237aa0` and tail-calls the resolver helper `0x7004d5e9b0` | I |
| `0x7004d5e9b0` | resolver core reached only from `0x7004d5e940`: builds the query and calls `0x7004d5f2d0` and `0x7004d`... | I |
| `0x7004d5ec20` | resolver send path: +`0x608` mutex prologue, then tail-calls `0x7004d5ee40` to handle the reply | I |
| `0x7004d5ee40` | resolver reply path called from `0x7004d5ec20`, tail-calling the answer checker `0x7004d5f060` | I |
| `0x7004d5f060` | answer handling core with the same body as `0x7004d5e9b0`: calls `0x7004d5f2d0` and `0x7004d5f4b0` | I |
| `0x7004d5f2d0` | validates a DNS reply key: `x9` = (ROR32(`x0`,16) & `0x1fff`), stores `x1` and `x2` through the out pointer... | I |
| `0x7004d5f4b0` | checks the reply id against `0xc0206910` (`0x6910` combined with `0xc0200000`) and jumps to the diag th... | I |
| `0x7004d5f680` | socket call under +`0x608` with 87 elided ops and the result word at `x29`-0x4 | I |
| `0x7004d5f850` | socket call whose last argument is `x2`, with 102 elided ops and the result at `x29`+`0x1c` | I |
| `0x7004d5fa50` | second copy of `0x7004d5f850`: same `x2` argument, 102 elided ops and stack result | I |
| `0x7004d5fc50` | socket call capturing `x0`, `x1` and `x2` under +`0x608`, then tail-calling `0x7004d5fdc0` | I |
| `0x7004d5fdc0` | next link of the same chain, keeping `x0`/`x1`/`x2` in `x22`/`x21`/`x20` and tail-calling `0x7004d5ff30` | I |
| `0x7004d5ff30` | chain link forwarding to `0x7004d600a0` with the same three captured arguments | I |
| `0x7004d600a0` | fourth link of the chain, ending in the strnlen-based name helper `0x7004d60210` | I |
| `0x7004d60210` | name lookup: measures `x1` with strnlen, then resolves it under +`0x608` with diag error reporting | I |
| `0x7004d603f0` | second copy of the strnlen-based name lookup at `0x7004d60210`, same +`0x608` lock and diag path | I |
| `0x7004d605d0` | single-argument socket call that returns early when the object at +`0x78` is null | I |
| `0x7004d60740` | socket call with 120 elided ops that finishes by tail-calling `0x7004d60970` | I |
| `0x7004d60970` | follow-up of `0x7004d60740`: single-argument call under +`0x608` with the usual diag error path | I |
| `0x7004d60ae0` | variant of `0x7004d60970` taking the argument in `x1`, same +`0x608` locking and diag tail | I |
| `0x7004d60c50` | empty function, 9 lines: no operations, only two unreachable trap sites | I |
| `0x7004d60c60` | second empty 16-byte stub: no operations, two unreachable trap sites | I |
| `0x7004d60c70` | 9-line thunk that clears `x2` and tail-calls the thread starter `0x7004d60c80` | I |
| `0x7004d60c80` | starts the socket worker thread: strnlen on the name, then `nn::os::CreateThread` and StartThread u... | C |
| `0x7004d60eb0` | 8-line forwarder to the thread starter `0x7004d60c80` | I |
| `0x7004d60ec0` | 203-line socket request: locks +`0x608`, captures `x0` and `x3`, reports lmem heap figures and throws v... | I |
| `0x7004d61190` | socket request whose result leaves through `x29`+`0x1c`, with the +`0x608` lock and a diag throw on fai... | I |
| `0x7004d61360` | two-argument socket call (`x0`, `x1`) that tail-calls `0x7004d614d0` after the mutex-protected prologue | I |
| `0x7004d614d0` | reads the pointer at +`0x680` out of the object at +`0x78` under the mutex at +`0x608` | I |
| `0x7004d61540` | same accessor as `0x7004d614d0` plus a zeroed stack temp: returns [`x8`+`0x680`] when the +`0x78` object... | I |
| `0x7004d615b0` | 16-byte forwarder that tail-calls `0x70052382a0` | I |
| `0x7004d615c0` | 16-byte forwarder that tail-calls `0x70052382b0` | I |
| `0x7004d615d0` | 16-byte forwarder that tail-calls `0x70052382c0` | I |
| `0x7004d615e0` | 16-byte forwarder that tail-calls `0x70052382d0` | I |
| `0x7004d615f0` | 16-byte forwarder that tail-calls `0x70052382e0` | I |
| `0x7004d61600` | 16-byte forwarder that tail-calls `0x70052382f0` | I |
| `0x7004d61610` | zero-extends the 32-bit argument (`x0` & `0xffffffff`) and tail-calls `0x7005238300` | I |
| `0x7004d61620` | zero-extends the 32-bit argument and tail-calls `0x7005238310` | I |
| `0x7004d61630` | 16-bit host-to-network conversion: bswap32, then rotate right 16 and mask `0xffff` | I |
| `0x7004d61640` | byte-swaps the 32-bit argument: returns `__builtin_bswap32`(`x0`) | I |
| `0x7004d61650` | byte-swaps the 64-bit argument: returns `__builtin_bswap64`(`x0`) | I |
| `0x7004d61660` | second 16-bit byte-swap helper: bswap32 then ROR32 by 16 masked to `0xffff` | I |
| `0x7004d61670` | second 32-bit byte-swap helper: returns `__builtin_bswap32`(`x0`) | I |
| `0x7004d61680` | second 64-bit byte-swap helper: returns `__builtin_bswap64`(`x0`) | I |
| `0x7004d61690` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238320` | I |
| `0x7004d616a0` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238330` | I |
| `0x7004d616b0` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238340` | I |
| `0x7004d616c0` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238350` | I |
| `0x7004d616d0` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238360` | I |
| `0x7004d616e0` | duplicate of `0x7004d616d0`: a second 16-byte forwarder to the same `0x7005238360` | I |
| `0x7004d616f0` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238370` | I |
| `0x7004d61700` | duplicate of `0x7004d616f0`: second forwarder to the same `0x7005238370` | I |
| `0x7004d61710` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238380` | I |
| `0x7004d61720` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238390` | I |
| `0x7004d61730` | 16-byte forwarder into the `nn::socket::resolver` routine `0x70052383a0` | I |
| `0x7004d61740` | 16-byte forwarder into the `nn::socket::resolver` routine `0x70052383b0` | I |
| `0x7004d61750` | 16-byte forwarder into the `nn::socket::resolver` routine `0x70052383c0` | I |
| `0x7004d61760` | 16-byte forwarder into the `nn::socket::resolver` routine `0x70052383d0` | I |
| `0x7004d61770` | 16-byte forwarder into the `nn::socket::resolver` routine `0x70052383e0` | I |
| `0x7004d61780` | shuffles the incoming stack word (load then store at `sp`) and tail-calls `0x70052383f0` | I |
| `0x7004d61790` | zero-extends `x3` and `x5`, rewrites the incoming stack word and tail-calls `0x7005238400` | I |
| `0x7004d617b0` | 16-byte forwarder into the `nn::socket::detail` routine `0x7005238410` | I |
| `0x7004d617c0` | frees a socket block: `0x7005237ef0` first, then releases the block at `x19`-`0x10` under the +`0x690` mu... | I |
| `0x7004d61860` | 16-byte forwarder into the `nn::socket::resolver` routine `0x7005238420` | I |
| `0x7004d61870` | 4-byte alias with the same target as `0x7004d61860`: tail-calls `0x7005238420` | I |
| `0x7004d61874` | virtual destructor slot 1 of vtable `0x7005741610`: tail-calls operator delete on `x0` | C |
| `0x7004d61878` | vtable slot 2: allocates from the exp heap held at +0x8 via `nn::lmem::AllocateFromExpHeap` | C |
| `0x7004d61880` | vtable slot 3: returns the block to the exp heap at +0x8 with `nn::lmem::FreeToExpHeap` | C |
| `0x7004d61888` | vtable slot 4: compares `x0` with `x1` and returns 1 when they are equal, 0 otherwise | I |
| `0x7004d618a0` | polls the socket worker: SleepThread with a `0x1dcd6500` ns timeout under the +`0xab8` mutex while ch... | I |
| `0x7004d619f0` | initializer at vtable `0x700573b000` slot 13: zeroes the socket state from +`0x608` and creates the m... | C |
| `0x7004d61ac0` | parses a dotted IPv4 string: strtoull per octet with isspace, then `nn::socket::InetHtonl`, reporti... | C |
| `0x7004d61d10` | second copy of the IPv4 parser at `0x7004d61ac0` with the same strtoull/isspace/InetHtonl/SetLastEr... | C |
| `0x7004d61f60` | calls the `"bsd:s"` session getter `0x7004d61f90` and copies the handle it leaves at `x29`+`0x18` into [`x19`] | C |
| `0x7004d61f90` | opens the `"bsd:s"` session through the `nn::sf::hipc` calls and allocates the session object from th... | C |
| `0x7004d62160` | session setup: opens `"bsd:s"` with `0x7004d61f90`, calls `0x7005234210` (`nn::sf::hipc`) and takes the n... | C |
| `0x7004d62320` | releases a session holder: clears the vtable at [`x0`], dispatches the virtual close at vtable+8, t... | I |
| `0x7004d62380` | clears the pointer at [`x0`] and musttail-dispatches the virtual method at vtable+8 on the object i... | I |
| `0x7004d623a0` | closes sf handle `x0`: locks the mutex at +`0x8f0`, checks the id at +`0x8e8`, diag-throws when smaller... | I |
| `0x7004d62400` | 7-line tail: adds `0x18` to `x0` and calls the `nn::sf::impl` routine `0x7005232ba0` | C |
| `0x7004d62408` | queries the sf session via `0x7005232bb0` and completes or cancels the request with the `nn::sf::hip`... | C |
| `0x7004d624d8` | returns `x0`+`0x10`: the address of the object's second field | I |
| `0x7004d624e0` | thunk: `x0` += 0x8 and tail-calls the generic writer `0x7004d62b24` with `x6` = 0 | I |
| `0x7004d624ec` | thunk: `x0` += 0x8, `x2` = 1 and tail-calls the writer at `0x7004d62c94` | I |
| `0x7004d624f8` | thunk: `x0` += 0x8 with tag `x6` = 2 into the writer `0x7004d62d94` | I |
| `0x7004d62510` | the same writer thunk as `0x7004d624f8` carrying tag `x6` = 3 | I |
| `0x7004d62528` | writes the 8-byte value loaded from [`x3`] with tag 4 into the writer `0x7004d62eb8` | I |
| `0x7004d62544` | writes with tag 5: takes the pairs at `x4`/`x5`/`x7` and the stack words at `x29`+`0x10` and `x29`+`0x18` into... | I |
| `0x7004d625b4` | writes with tag 6 (`x13` = 6) into `0x7004d63340`, passing the pairs from `x3`/`x4` and `x5`/`x6` | I |
| `0x7004d62600` | writes with tag 7 into `0x7004d63550`, taking the pairs at `x3`, `x4` and `x6` | I |
| `0x7004d62648` | thunk with tag 8: `x0` += 0x8 and tail-calls `0x7004d6377c` | I |
| `0x7004d62668` | writes with tag 9 (`x12` = 9) into `0x7004d63980`, pairs from `x4` and `x6` plus `x7` on the stack | I |
| `0x7004d626b0` | thunk with tag 0xa into the writer `0x7004d63ba0` | I |
| `0x7004d626d0` | writes with tag 0xb into `0x7004d63da0`, pairs from `x4` and `x6` | I |
| `0x7004d62714` | thunk with tag 0xc into the writer `0x7004d63fb0` | I |
| `0x7004d62730` | thunk with tag 0xd into the writer `0x7004d641bc` | I |
| `0x7004d62748` | thunk with tag 0xe into the same writer `0x7004d641bc` | I |
| `0x7004d62760` | thunk with tag 0xf into the writer `0x7004d63fb0` | I |
| `0x7004d6277c` | thunk with tag `0x10` into the writer `0x7004d63fb0` | I |
| `0x7004d62798` | writes with tag `0x11` into `0x7004d643b8`, passing `x7` on the stack | I |
| `0x7004d627dc` | thunk with tag `0x12` into the writer `0x7004d645cc` | I |
| `0x7004d627f0` | 43-line writer entry: `x0` += 0x8, pairs taken from the stack at `x29`+`0x30` and `x29`+`0x48`, calls `0x700`... | I |
| `0x7004d62888` | thunk with tag `0x14` into the shared writer `0x7004d62d94` | I |
| `0x7004d628a0` | writes with tag `0x15` into `0x7004d64984`, passing `x7` taken from [`x6`] | I |
| `0x7004d628dc` | thunk with tag `0x16` into the writer `0x7004d645cc` | I |
| `0x7004d628f0` | client stub: steps `x0` to the object at +0x8 and passes `0x17` in `x4` to `f_7004d64b88` | I |
| `0x7004d62900` | client stub: loads the pair at `x4` and passes `0x18` in `x6` to `f_7004d641bc` from the object at +0x8 | I |
| `0x7004d62918` | client stub: reads the two words at `x4` and passes `0x19` in `x6` to `f_7004d64ca0` from +0x8 | I |
| `0x7004d62930` | client stub: zeroes `x3`, steps to +0x8 and passes `0x1a` in `x4` to `f_7004d64b88` | I |
| `0x7004d62940` | client stub: forwards `x3` and passes `0x1b` in `x5` to `f_7004d64ea0` from the object at +0x8 | I |
| `0x7004d62950` | client stub: stacks the 16-byte values from `x5` and `x7` and passes `0x1c` to `f_7004d64fc0` | I |
| `0x7004d62994` | client stub: puts the pointer `x7` on the stack and passes `0x1d` to `f_7004d651ec` together with `x5` an... | I |
| `0x7004d629e0` | client stub: keeps `x5` and `x6` as arguments and stacks `0x1e` for `f_7004d653b4` | I |
| `0x7004d62a24` | client stub: keeps `x4` and tail-calls `f_7004d0d760` with `0x1f` in `x5` | I |
| `0x7004d62a34` | client stub: narrows `x5` to one bit in `x6` and tail-calls `f_7004d65568` with `0x20` in `x7` | I |
| `0x7004d62a50` | client stub: re-points `x0` to +0x8 and tail-calls `f_7004d65778` with `0x21` in `x5` | I |
| `0x7004d62a5c` | client stub: loads the pair at `x5` and tail-calls `f_7004d658b0` with `0x22` in `x7` | I |
| `0x7004d62a74` | client stub: stacks two 16-byte arguments from `x5` and `x6` and passes `0x23` to `f_7004d65ac4` | I |
| `0x7004d62ab8` | client stub: zeroes `x3` and tail-calls `f_7004d65cd8` with `0x24` in `x4` | I |
| `0x7004d62ac8` | client stub: truncates `x3` and `x4` to 16 bits, clears `x5` and tail-calls `f_7004d65df0` with `0x25` | I |
| `0x7004d62ae0` | client stub: loads the pair at `x3`, copies `x4` into `x5` and tail-calls `f_7004d62eb8` with `0x26` | I |
| `0x7004d62afc` | client stub: steps `x0` to +0x8 and tail-calls `f_7004d65f18` with `0xc8` in `x2` | I |
| `0x7004d62b08` | client stub: steps `x0` to +0x8 and tail-calls `f_7004d0d664` with `0xc9` in `x2` | I |
| `0x7004d62b14` | adjustor: returns `x0 + 0x8`, the sub-object every stub in this group operates on | I |
| `0x7004d62b1c` | adjustor: returns `x0 - 0x8`, mapping the +0x8 sub-object back to its enclosing object | I |
| `0x7004d62b24` | `nn::sf` IPC sender: reads the command word at `x0`+0x4, drives `nn::sf::hipc`/cmif and closes the nati... | C |
| `0x7004d62c94` | `nn::sf` IPC sender behind 40 callers: reads the word at `x0`+0x4 and calls the hipc/cmif helpers wit... | C |
| `0x7004d62d94` | `nn::sf` IPC sender used by four callers: loads `x0`+0x4, forwards `x22` = `x6` and runs the `nn::sf::hipc`... | C |
| `0x7004d62eb8` | `nn::sf` request handler: tests the flag byte at `x0`+0x1, calls `nn::sf::hipc` and `f_7004c9a0f0` and ca... | C |
| `0x7004d630b4` | largest handler of its group (177 lines, saves start at `sp`+`0x100`): flag test at `x0`+0x1, then nn::... | C |
| `0x7004d63340` | `nn::sf` handler of 146 lines: bit test on the byte at `x0`+0x1, then hipc/cmif calls and the "TagEEE... | C |
| `0x7004d63550` | `nn::sf` handler of 153 lines (saves from `sp`+`0x90`): flag test at `x0`+0x1 and hipc/cmif calls around... | C |
| `0x7004d6377c` | `nn::sf` handler of 143 lines that keeps a seventh argument in `x23` and runs the hipc request path f... | C |
| `0x7004d63980` | `nn::sf` handler of 150 lines: flag test at `x0`+0x1, then the hipc/`f_7004c9a0f0` sequence and the "Ta... | C |
| `0x7004d63ba0` | `nn::sf` handler of 142 lines holding a seventh argument in `x23`, then hipc/cmif and the "TagEEEvEES... | C |
| `0x7004d63da0` | `nn::sf` handler of 146 lines (saves from `sp`+`0x80`): flag test at `x0`+0x1 and the hipc request path n... | C |
| `0x7004d63fb0` | `nn::sf` handler with four callers (145 lines): `x23` = `x7`, then hipc calls and the "TagEEEvEESM_E6Ob... | C |
| `0x7004d641bc` | `nn::sf` handler with four callers (141 lines) that forwards `x22` = `x6` into the hipc path for "TagEE... | C |
| `0x7004d643b8` | `nn::sf` handler of 147 lines: flag test at `x0`+0x1, an hipc/cmif request and the "TagEEEvEESM_E6Obj... | C |
| `0x7004d645cc` | `nn::sf` IPC sender with six callers (81 lines): reads `x0`+0x4, forwards `x22` = `x5` and calls the hipc... | C |
| `0x7004d646e8` | `nn::sf` handler of 181 lines with the deepest prologue (saves start at `sp`+`0x150`), running the hipc... | C |
| `0x7004d64984` | `nn::sf` handler of 143 lines: flag test at `x0`+0x1, hipc/`f_7004c9a0f0` calls and the "TagEEEvEESM_E6... | C |
| `0x7004d64b88` | `nn::sf` IPC sender with seven callers (80 lines): reads the command word at `x0`+0x4, forwards `x22` =... | C |
| `0x7004d64ca0` | `nn::sf` handler of 142 lines: `x22` = `x6`, flag test at `x0`+0x1 and the hipc request path for "TagEEEv... | C |
| `0x7004d64ea0` | `nn::sf` IPC sender (82 lines): loads `x0`+0x4, keeps `x5` in `x22` and calls the hipc/cmif helpers for t... | C |
| `0x7004d64fc0` | `nn::sf` handler of 153 lines (saves from `sp`+`0x80`): flag test at `x0`+0x1, then hipc/cmif and the "Ta... | C |
| `0x7004d651ec` | `nn::sf` handler of 125 lines that adds `0x3f0` to the table base in `x8` before the hipc/cmif request... | C |
| `0x7004d653b4` | `nn::sf` handler of 120 lines that adds `0x40c` to the table base in `x8` and issues the hipc/cmif requ... | C |
| `0x7004d65568` | `nn::sf` handler of 146 lines keeping `x23` = `x7`, flag test at `x0`+0x1 and the hipc path named "TagEEE... | C |
| `0x7004d65778` | `nn::sf` IPC sender (88 lines): reads `x0`+0x4, keeps `x5` in `x21` and runs the hipc/cmif call sequence | C |
| `0x7004d658b0` | `nn::sf` handler of 147 lines with `x23` = `x7`: flag test at `x0`+0x1, then hipc calls and the "TagEEEvE... | C |
| `0x7004d65ac4` | `nn::sf` handler of 147 lines (saves from `sp`+`0x80`): flag test at `x0`+0x1 and the hipc request path f... | C |
| `0x7004d65cd8` | `nn::sf` IPC sender with four callers (80 lines): `x21` = `x4`, command word at `x0`+0x4, `x9` = `0x4653` and... | C |
| `0x7004d65df0` | `nn::sf` IPC sender (84 lines): loads `x0`+0x4, keeps `x6` in `x22` and runs the hipc/cmif request | C |
| `0x7004d65f18` | `nn::sf` IPC sender behind 91 callers (70 lines): reads `x0`+0x4, keeps `x2` in `x20` and calls the hipc/... | C |
| `0x7004d6600c` | tail-calls `f_7005232ba0` on the object at `x0`+`0x28`, which the map names `nn::sf::impl` | C |
| `0x7004d66014` | destroys the `nn::sf::impl` at `x0`+`0x28`: tests `f_7005232bb0`, then frees it through `f_7004cc4130` with... | C |
| `0x7004d66080` | adjustor: returns `x0 + 0x20` | I |
| `0x7004d66088` | client stub: steps `x0` to +0x8 and tail-calls `f_7004d666cc` with 0 in `x6` | I |
| `0x7004d66094` | client stub: steps `x0` to +0x8, sets `x2` = 1 and tail-calls `f_7004cc4c68` | I |
| `0x7004d660a0` | client stub: passes `x3`, `x4` and `x5` through and tail-calls `f_7004d66880` with 2 in `x6` | I |
| `0x7004d660b8` | client stub: same argument layout as its 2-stub sibling but 3 in `x6` for `f_7004d66880` | I |
| `0x7004d660d0` | client stub: loads the pair at `x3` and tail-calls `f_7004d669ec` with 4 in `x6` | I |
| `0x7004d660ec` | argument builder: gathers the pairs at `x4`, `x5`, `x7` and the frame slots `x29`+`0x10`/+`0x18` before calli... | I |
| `0x7004d6615c` | client stub: stacks the value of `x6` and passes 6 to `f_7004d66e68` along with the pairs from `x3` and `x4` | I |
| `0x7004d661a8` | client stub: puts 7 on the stack and calls `f_7004d6707c` with a 16-byte value taken from `x6` | I |
| `0x7004d661f0` | client stub: copies `x5` into `x6` and tail-calls `f_7004d672b0` with 8 in `x7` | I |
| `0x7004d66210` | client stub: stores `x7` at `sp`+0x8 and passes 9 to `f_7004d674b8` | I |
| `0x7004d66258` | client stub: copies `x5` into `x6` and tail-calls `f_7004d676d8` with 0xa in `x7` | I |
| `0x7004d66278` | client stub: stacks the pair at `x6` and passes 0xb to `f_7004d678dc` | I |
| `0x7004d662bc` | client stub: reads the pair at `x4` and tail-calls `f_7004d67aec` with 0xc in `x7` | I |
| `0x7004d662d8` | client stub: reads the pair at `x4` and tail-calls `f_7004d67cfc` with 0xd in `x6` | I |
| `0x7004d662f0` | client stub: same pair load as its 0xd sibling, but 0xe into the same `f_7004d67cfc` worker | I |
| `0x7004d66308` | client stub: reads the pair at `x4` and tail-calls `f_7004d67aec` with 0xf in `x7` | I |
| `0x7004d66324` | client stub: reads the pair at `x4` and tail-calls `f_7004d67aec` with `0x10` in `x7` | I |
| `0x7004d66340` | client stub: stores `x7` and `0x11` on the stack and calls `f_7004d67efc` | I |
| `0x7004d66384` | client stub: tail-calls `f_7004d68114` with `0x12` in `x5` and `x3`/`x4` cleared | I |
| `0x7004d66398` | argument builder: pulls the frame arguments at `x29`+`0x30` and `x29`+`0x48` and calls `f_7004d68278` | I |
| `0x7004d66430` | client stub: same layout as the 2 and 3 stubs, but `0x14` into `f_7004d66880` | I |
| `0x7004d66448` | client stub: puts `0x15` on the stack and calls `f_7004d68518` with the pair at `x6` | I |
| `0x7004d66484` | client stub: tail-calls `f_7004d68114` with `0x16` in `x5` | I |
| `0x7004d66498` | client stub: passes `0x17` in `x4` to `f_7004cd2b64` from the object at +0x8 | I |
| `0x7004d664a8` | client stub: reads the pair at `x4` and tail-calls `f_7004d67cfc` with `0x18` in `x6` | I |
| `0x7004d664c0` | client stub: reads the pair at `x4` and tail-calls `f_7004d68720` with `0x19` in `x6` | I |
| `0x7004d664d8` | client stub: passes `0x1a` in `x4` to `f_7004cd2b64` | I |
| `0x7004d664e8` | client stub: tail-calls `f_7004d68924` with `0x1b` in `x5` | I |
| `0x7004d664f8` | client stub: stacks two 16-byte values from `x5` and `x7` and passes `0x1c` to `f_7004d68a8c` | I |
| `0x7004d6653c` | client stub: stores `x7` at `sp`+0x0 and passes `0x1d` to `f_7004d68cb0` | I |
| `0x7004d66588` | client stub: stacks `0x1e` and calls `f_7004d68ecc` | I |
| `0x7004d665cc` | client stub: tail-calls `f_7004d690d4` with `0x1f` in `x5` | I |
| `0x7004d665dc` | client stub: narrows `x5` to one bit and tail-calls `f_7004d6923c` with `0x20` | I |
| `0x7004d665f8` | client stub: tail-calls `f_7004d69450` with `0x21` in `x5` | I |
| `0x7004d66604` | client stub: reads the pair at `x5` and tail-calls `f_7004d695d0` with `0x22` in `x7` | I |
| `0x7004d6661c` | client stub: stacks two 16-byte values from `x5` and `x6` and passes `0x23` to `f_7004d697e8` | I |
| `0x7004d66660` | client stub: tail-calls `f_7004d699fc` with `0x24` in `x4` | I |
| `0x7004d66670` | client stub: truncates `x3` and `x4` to 16 bits and tail-calls `f_7004d69b5c` with `0x25` | I |
| `0x7004d66688` | client stub: loads the pair at `x3` and tail-calls `f_7004d669ec` with `0x26` in `x6` | I |
| `0x7004d666a4` | client stub: passes `0xc8` in `x2` to `f_7004cc64a8` from the object at +0x8 | I |
| `0x7004d666b0` | client stub: passes `0xc9` in `x2` to `f_7004cc65d8` | I |
| `0x7004d666bc` | adjustor: returns `x0 + 0x8` | I |
| `0x7004d666c4` | adjustor: returns `x0 - 0x18`, mapping the inner pointer back to the enclosing object | I |
| `0x7004d666cc` | `nn::sf` IPC sender: takes the object at `x0`+0x8 and the word at `x0`+`0x10`, calls the hipc helpers and... | C |
| `0x7004d66880` | `nn::sf` IPC sender with four callers: object at `x0`+0x8 plus word at `x0`+`0x10`, then the hipc/cmif se... | C |
| `0x7004d669ec` | `nn::sf` handler reached from the 4 and `0x26` stubs: object at `x0`+0x8, word at `x0`+`0x10`, hipc calls a... | C |
| `0x7004d66bec` | largest handler of its class (171 lines), fed by the `f_7004d660ec` builder: `x6`/`x7` pair at `sp`+`0x38`,... | C |
| `0x7004d66e68` | `nn::sf` handler (145 lines) reached from the 6 stub: stacks the `x1`/`x2` pair and runs the request na... | C |
| `0x7004d6707c` | `nn::sf` handler (153 lines) reached from the 7 stub: `x2`/`x7` pair at `sp`+0x8, then the hipc request f... | C |
| `0x7004d672b0` | `nn::sf` handler reached from the 8 stub (142 lines): keeps `x7` in `x26` before the hipc request named... | C |
| `0x7004d674b8` | `nn::sf` handler (148 lines) reached from the 9 stub: `x2`/`x6` pair stacked and frame arguments at `x29`... | C |
| `0x7004d676d8` | `nn::sf` handler reached from the 0xa stub (141 lines): `x26` = `x7` over the hipc request named "TagEE... | C |
| `0x7004d678dc` | `nn::sf` handler (144 lines) reached from the 0xb stub: `x2`/`x6` pair stacked, frame arguments at `x29`+... | C |
| `0x7004d67aec` | `nn::sf` handler behind the 0xc, 0xf and `0x10` stubs (144 lines): `x26` = `x7`, then the hipc request na... | C |
| `0x7004d67cfc` | `nn::sf` handler behind the 0xd, 0xe and `0x18` stubs (140 lines): `x25` = `x6`, then the hipc path for "... | C |
| `0x7004d67efc` | `nn::sf` handler (146 lines) reached from the `0x11` stub: object at `x0`+0x8, `x1`/`x2` pair stacked, then... | C |
| `0x7004d68114` | `nn::sf` IPC sender with five callers (99 lines): object at `x0`+0x8, word at `x0`+`0x10`, `x5` kept in `x22`... | C |
| `0x7004d68278` | `nn::sf` handler of 180 lines with the largest frame (saves start at `sp`+`0x160`), reading `x29`+`0xa0` be... | C |
| `0x7004d68518` | `nn::sf` handler (142 lines) reached only from the `0x15` stub: `x1`/`x2` pair stacked before the request... | C |
| `0x7004d68720` | `nn::sf` handler of 141 lines reached from the `0x19` stub: `x25` = `x6` through the hipc path named "Tag... | C |
| `0x7004d68924` | `nn::sf` IPC sender (100 lines): object at `x0`+0x8, `x5` kept in `x22`, then the hipc/cmif call sequence | C |
| `0x7004d68a8c` | `nn::sf` handler (149 lines) reached from the `0x1c` stub: `x4`/`x7` pair at `sp`+`0x10` and `x29`+`0x60` read be... | C |
| `0x7004d68cb0` | `nn::sf` handler (147 lines) reached from the `0x1d` stub: `x1`/`x2` pair stacked, then the hipc/cmif pat... | C |
| `0x7004d68ecc` | `nn::sf` handler (142 lines) reached only from the `0x1e` stub: `x1`/`x2` stacked and the request named "... | C |
| `0x7004d690d4` | `nn::sf` IPC sender (100 lines): object at `x0`+0x8, `x5` kept in `x22`, word at `x0`+`0x10`, then hipc/cmif | C |
| `0x7004d6923c` | `nn::sf` handler reached from the `0x20` stub (145 lines): keeps `x7` in `x26` and runs the request named... | C |
| `0x7004d69450` | `nn::sf` IPC sender (106 lines): object at `x0`+0x8, `x5` kept in `x21` and the hipc/cmif call sequence | C |
| `0x7004d695d0` | `nn::sf` handler (146 lines) reached from the `0x22` stub: `x26` = `x7`, then the hipc request path named... | C |
| `0x7004d697e8` | `nn::sf` handler (145 lines) reached from the `0x23` stub: frame pair from `x29`+`0x60` and the request n... | C |
| `0x7004d699fc` | `nn::sf` IPC sender (98 lines): object at `x0`+0x8, `x4` kept in `x21`, then hipc/cmif via the vtable at... | C |
| `0x7004d69b5c` | `nn::sf` IPC sender (103 lines, one trap site): object at `x0`+0x8, `x6` kept in `x22`, then the hipc/cmi... | C |
| `0x7004d69cd0` | vtable slot 14 initialiser at `x19`+`0x8b0`: installs the vtable from `x8`+`0xf30`, clears +`0x18`, creates... | C |
| `0x7004d69e30` | octet formatter: splits `x0` into four byte arguments and SNPrintfs them into the 16-byte buffer at... | C |
| `0x7004d69e80` | same octet formatter with its state block at `x19`+`0xa40`: four bytes of `x0` into a 16-byte `nn::util:`... | C |
| `0x7004d69ed0` | octet formatter without a state offset: splits `x0` into four bytes and calls `nn::util::SNPrintf` at... | C |
| `0x7004d69f20` | identical twin of `0x7004d69ed0`: the same four-byte octet split and `nn::util::SNPrintf` call at `x2`+... | C |
| `0x7004d69f70` | checks `x1`/`x2` and the mode byte in `x0` against 2, copies the address with strncpy and reports failu... | C |
| `0x7004d6a040` | three-trap forwarding stub: tail-calls `f_70052382a0` (`nn::socket::detail`) with the caller's argume... | C |
| `0x7004d6a050` | digit scan for the address text: after rejecting a mode byte other than 2 it runs memchr over the... | C |
| `0x7004d6a190` | three-trap forwarding stub: tail-calls `f_70052382c0` (`nn::socket::detail`) with all arguments passe... | C |
| `0x7004d6a1a0` | copies the `0x10`-byte address record (byte, byte, halfword, word, doubleword) from `x1` to `x0` when x... | I |
| `0x7004d6a1d0` | the same `0x10`-byte address-record copy, this time guarded on `x0` instead of `x1` | I |
| `0x7004d6a200` | allocates a `0x30`-byte socket node with `f_70052381d0`, fills it via strlen and strncpy, and frees i... | C |
| `0x7004d6a340` | releases the node at `x0`: frees the members at +`0x20` and +`0x18`, the one at +`0x28` through `f_7005238`... | I |
| `0x7004d6a380` | copies a `0x80`-byte record (eight 16-byte blocks from +0x0 to +`0x70`) from `x1` to `x0` when `x1` is non-... | I |
| `0x7004d6a3d0` | the same `0x80`-byte record copy, guarded on `x0` being non-null | I |
| `0x7004d6a420` | resolver init: checks the flag byte at [`x20`+`0x210`] and installs a fresh slot through `nn::os::SdkA`... | C |
| `0x7004d6a490` | dispatch stub: masks `x0` to its 16-byte block, tests the low nibble and calls `f_70052381e0` plus tw... | I |
| `0x7004d6a510` | returns 0 unconditionally: a 16-byte stub whose whole body is `x0` = (0u / 0u), with two trap sites | I |
| `0x7004d6a520` | clears the out-word at `x0` and the out-pointer at `x29`+`0x18`, then calls `f_7004d6a560` and tests its... | I |
| `0x7004d6a560` | resolver TLS accessor: checks [x+`0x210`], reads the slot with `nn::os::GetTlsValue` and hands out st... | C |
| `0x7004d6a630` | allocates through `f_7004d6a560` and takes the fallback path when it returns 0 while leaving a poin... | I |
| `0x7004d6a6b0` | same clear-then-allocate shape as `0x7004d6a520`: zeroes `x0` and `x29`+`0x18`, then calls `f_7004d6a560` | I |
| `0x7004d6a6f0` | allocate-and-fallback wrapper around `f_7004d6a560`, 116 bytes, using the temporary at `sp`+0x8 when... | I |
| `0x7004d6a764` | zero-fills the `0x28`-byte resolver record at `x0`: word at +0x0 and 16-byte blocks from +0x8 and +`0x18` | I |
| `0x7004d6a774` | empty function: a 4-byte body with no operations at all, prologue and return only | I |
| `0x7004d6a778` | destroys the resolver record: zeroes +0x0, runs `f_7005238480`/`f_7005238490` on +`0x10` and frees the... | C |
| `0x7004d6a7c0` | measures the name at `x20` with a byte loop, then copies it with memcpy and releases the previous b... | C |
| `0x7004d6a8a0` | twin of `0x7004d6a7c0`: byte loop over `x20`, memcpy of the name, then release; 224 bytes with two tr... | C |
| `0x7004d6a980` | third instance of the measure-and-copy name loop, 216 bytes this time and with no trap sites at all | C |
| `0x7004d6aa58` | list-head constructor: self-links +0x0 and +0x8, stores `x1` at +`0x10` and tail-calls `f_70052384c0` (... | C |
| `0x7004d6aa68` | steps to the sub-object at `x0`+`0x18` and tail-calls `f_70052384d0` (`nn::socket::resolver`) | C |
| `0x7004d6aa70` | the same list-head constructor without the tail call: self-links +0x0/+0x8 and writes `x1` at +`0x10` | I |
| `0x7004d6aa7c` | allocates the resolver TLS slot under the mutex at +`0x18`, passing the key at `x1`+`0x220` to `nn::os::`... | C |
| `0x7004d6aabc` | follows the resolver pointer at `x0`+`0x228` and tail-calls `f_70052384f0`, doing nothing when `x0` is null | C |
| `0x7004d6aad4` | seeds resolver state: zero at +0x0, 0x1 in both halves at +0x8, self-referencing list heads at +0... | I |
| `0x7004d6aaf4` | resolver shutdown: locks the mutex, frees the TLS slot at +`0x18` with `nn::os::FreeTlsSlot`, runs f_... | C |
| `0x7004d6ab28` | 19-line twin of `0x7004d6aaf4`: mutex, `nn::os::FreeTlsSlot` on +`0x18`, `f_7005238500`, unlock; one extr... | C |
| `0x7004d6ab60` | walks the intrusive list bounded by `x0`+`0x30` and `x0`+`0x38`, relinking each node and returning a poin... | I |
| `0x7004d6ac38` | tiny critical section: `nn::os::SdkMutexType` lock, `f_7005238500`, then unlock as the tail call | C |
| `0x7004d6ac64` | allocates a `0x18`-byte node with `f_7005237ff0` and links it into the resolver's list while holding... | I |
| `0x7004d6ace0` | walks the list between `x19`+`0x30` and `x19`+`0x38` and frees every node with `f_7005237f00` under the mutex | I |
| `0x7004d6ad70` | resolver entry cleanup: looks the block up with `nn::os::GetTlsValue`, compares it against +0x8 and... | C |
| `0x7004d6ae60` | compares the block at +0x8 with `x21` and, when the bound check passes, unlinks and frees the node... | I |
| `0x7004d6af40` | vtable slot 15 accessor: resolves through `f_7005238550`, loads +`0x230` and tail-calls `f_7004c005c0`... | I |
| `0x7004d6af80` | returns `0x81b` when the resolver byte at +`0xa98`+4 is set, otherwise takes the lock and calls into... | I |
| `0x7004d6b030` | when the flag byte at +`0xa98`+4 is set, looks the object up with `f_7005238570` and calls `f_70052385`... | C |
| `0x7004d6b0a0` | name lookup wrapper: takes the resolver mutex and on failure sets error 0xc via `nn::socket::SetLa`... | C |
| `0x7004d6b200` | builds the DNS query: memset of the scratch area, DNSSerializer::SizeOf and ToBuffer, with errno... | C |
| `0x7004d6b4a0` | second name-lookup entry point: resolver mutex, `f_70052385a0` and error 0xc through `nn::socket::Se`... | C |
| `0x7004d6b610` | dispatches a socket request by type code (`x8`-`0x11171`, six cases) and serialises the reply with DN... | C |
| `0x7004d6b7b0` | acts only when (`x0` & `0xfffffffd`) == 1: calls `f_70052385c0` and then walks the records it returned | I |
| `0x7004d6b870` | zeroes the caller's result word, then resolves through `f_70052385c0` and fills the out-pointer it... | I |
| `0x7004d6b930` | passes `x1` and the out-pointer at `x29`+`0x18` into `f_70052385c0` and returns its result | I |
| `0x7004d6b9f0` | argument-free forwarder: clears `x1` and `x2` and tail-calls the resolver worker `f_7004d6ba00` | I |
| `0x7004d6ba00` | resolver worker: loads the resolver at `x0`+`0x228` and runs `f_7005238530`/`f_7005238580` under the nn::... | C |
| `0x7004d6bca0` | argument-free forwarder: clears `x1` and `x2` and tail-calls the second resolver worker `f_7004d6bcb0` | I |
| `0x7004d6bcb0` | 187-line twin of `0x7004d6ba00`: resolver at `x0`+`0x228`, `nn::os` mutex, `f_7005238530` and the `nn::socke`... | C |
| `0x7004d6bf50` | bare forwarder with three trap sites that tail-calls `f_7004d6ba00` | I |
| `0x7004d6bf60` | bare forwarder with three trap sites that tail-calls `f_7004d6bcb0` | I |
| `0x7004d6bf70` | clears `x3` and `x4` and tail-calls the next resolver worker `f_7004d6bf80` | I |
| `0x7004d6bf80` | resolver worker variant with the deepest frame (saves from `sp`+`0x80`): resolver at `x0`+`0x228` and the... | I |
| `0x7004d6c220` | clears `x3` and `x4` and tail-calls the 190-line worker `f_7004d6c230` | I |
| `0x7004d6c230` | 190-line twin of `0x7004d6bf80`: resolver at `x0`+`0x228`, the mutex sequence and the `x29`-0x8 stack slo... | I |
| `0x7004d6c4e0` | bare three-trap forwarder to `f_7004d6bf80` | I |
| `0x7004d6c4f0` | bare three-trap forwarder to `f_7004d6c230` | I |
| `0x7004d6c500` | clears `x4` and `x5` and tail-calls the 260-line worker `f_7004d6c510` | I |
| `0x7004d6c510` | largest resolver worker (260 lines): sets the request type at `x29`-0xc to 4 and copies the value a... | I |
| `0x7004d6c8a0` | clears `x4` and `x5` and tail-calls the 249-line worker `f_7004d6c8b0` | I |
| `0x7004d6c8b0` | 249-line twin of `0x7004d6c510`: the same request type 4 at `x29`-0xc and the same answer copy, 178 o... | I |
| `0x7004d6cc20` | bare three-trap forwarder to `f_7004d6c510` | I |
| `0x7004d6cc30` | bare three-trap forwarder to `f_7004d6c8b0` | I |
| `0x7004d6cc40` | stacks a zero seventh argument (`x7` and `sp`+0x0) and calls `f_7004d6cc70` | I |
| `0x7004d6cc70` | resolver query: serialises with DNSSerializer::SizeOf, stores the answer word at `x0` and frees the... | C |
| `0x7004d6ce30` | stacks a zero seventh argument and calls `f_7004d6ce60`, the sibling of `0x7004d6cc70` | I |
| `0x7004d6ce60` | 126-line twin of `0x7004d6cc70`: DNSSerializer::SizeOf and the resolver serialiser, the answer word... | C |
| `0x7004d6d020` | reloads the stacked seventh argument into `x8` and tail-calls `f_7004d6cc70` | I |
| `0x7004d6d030` | `nn::socket::resolver` entry stub: reloads a stack slot and tail-calls the resolver helper `f_7004d6`... | C |
| `0x7004d6d040` | `nn::socket::resolver:` loads the pointer at `x0`+`0x228` and tail-calls `f_7005238530` with it | C |
| `0x7004d6d050` | `nn::socket::resolver` trampoline: forwards its arguments unchanged to `f_7005238440` | C |
| `0x7004d6d060` | `nn::socket::resolver` trampoline forwarding unchanged arguments to `f_7005238450` | C |
| `0x7004d6d070` | calls `f_7004d6d0b0`, then returns the table pointer at `x9`+`0xad8` or the stack out-value, chosen by... | I |
| `0x7004d6d0b0` | shared resolver lookup: zeroes the caller slot, calls `f_7005238460`, scans the entry list at `x19` a... | I |
| `0x7004d6d160` | `nn::socket::resolver` getter: runs `f_7004d6d0b0` and returns the entry field at +0x8, else 0 | C |
| `0x7004d6d1a0` | `nn::socket::resolver` getter returning the entry field at +`0x10` after `f_7004d6d0b0`, else 0 | C |
| `0x7004d6d1e0` | resolver call that runs `f_7004d6d0b0`, then `f_70052380a0` on the entry and frees it via `nn::socket:`... | I |
| `0x7004d6d250` | resolver call twin of `f_7004d6d1e0` using `f_70052380b0` with the entry, then freeing via `nn::socket`... | I |
| `0x7004d6d2c0` | `nn::socket::resolver` getter returning the entry field at +`0x18` after `f_7004d6d0b0`, else 0 | C |
| `0x7004d6d300` | resolver string getter: zeroes the out slot at `x29`+`0x18`, runs `f_7004d6d0b0`, then strlen/memmove t... | I |
| `0x7004d6d3a0` | `nn::socket::resolver` getter returning the entry field at +`0x20` after `f_7004d6d0b0`, else 0 | C |
| `0x7004d6d3e0` | second string getter, identical body to `f_7004d6d300`: out slot `x29`+`0x18`, `f_7004d6d0b0`, strlen and... | I |
| `0x7004d6d480` | releases the object at `x0` through `f_7004d6d4ac`, then tail-calls the `nn::socket::detail` free f_700... | C |
| `0x7004d6d4ac` | frees the member at +0x8 (`f_70052380a0` then `f_7005237f00`), clears it, and walks a second member i... | I |
| `0x7004d6d520` | sets up the "sfdnsres" resolver service: hipc calls under a mutex plus an exp-heap allocation | C |
| `0x7004d6d600` | same service setup for the `"dns:priv"` name: hipc calls under a mutex plus an exp-heap allocation | C |
| `0x7004d6d6dc` | forwards to `nn::sf::impl` on the sub-object at `x0`+`0x18` (tail call) | C |
| `0x7004d6d6e4` | tests `nn::sf::impl` on the object at +`0x18`, then dispatches the hipc request built from fields +0x... | I |
| `0x7004d6d7b4` | returns `x0`+`0x10`: a pointer-bump accessor with no memory access | I |
| `0x7004d6d7bc` | sends CMIF command 0 through `f_7004d6dbf4`, passing the 16-byte value loaded from `x1` | I |
| `0x7004d6d7d8` | sends CMIF command 1 through `f_7004d6dd74`, taking the argument pair pointed at by `x2` | I |
| `0x7004d6d7f0` | sends CMIF command 2 through `f_7004d6def4` with pairs from `x4` and `x7` plus the stack word at `x29`+`0x10` | I |
| `0x7004d6d844` | sends CMIF command 3 through `f_7004d6e0d4` with pairs from `x3`, `x4`, `x5` and stack slots | I |
| `0x7004d6d8a0` | sends CMIF command 4 through `f_7004d6dd74` with the pair pointed at by `x2` | I |
| `0x7004d6d8b8` | sends CMIF command 5 through `f_7004d6dd74` with the pair pointed at by `x2` | I |
| `0x7004d6d8d0` | sends CMIF command 6 through `f_7004d6e2bc` with pairs from `x4` and `x5` plus the stack words at `x29`+0... | I |
| `0x7004d6d938` | sends CMIF command 7 through `f_7004d6e4b8` with pairs from `x3`, `x4`, `x5`, `x6` and a stack word | I |
| `0x7004d6d994` | tail-calls `f_7004d6e694` with method index 8 on the sub-object at `x0`+0x8 | I |
| `0x7004d6d9a0` | tail-calls `f_7004d6e7a4` with method index 9, the object at `x0`+0x8 and `x2` as argument | I |
| `0x7004d6d9b0` | sends command 0xa through `f_7004d6e8ac` with pairs from `x2`, `x3`, `x6` and the stack word at `x29`+`0x10` | I |
| `0x7004d6da14` | sends command 0xb through `f_7004d6eaf4` with pointer pairs plus the 32-bit stack value at `x29`+`0x18` | I |
| `0x7004d6da84` | builds a request from three register pairs and the stack words at `x29`+`0x10` and `x29`+`0x20`, then cal... | I |
| `0x7004d6dafc` | calls `f_7004d6efbc` with three pointer pairs, `x5`, `x7` and the stack pointer at `x29`+`0x10` | I |
| `0x7004d6db70` | tail-calls `f_7004d6f214` with method index 0xe, taking the pair pointed at by `x3` | I |
| `0x7004d6db90` | sends command 0xf through `f_7004d6f3d4` with pairs from `x4` and `x5` plus `x6`, `x7` and a stack word | I |
| `0x7004d6dbe4` | returns `x0`+0x8: plain this-pointer bump, one add and a return | I |
| `0x7004d6dbec` | returns `x0`-0x8: the reverse this-pointer adjustment, one subtract | I |
| `0x7004d6dbf4` | `nn::sf::cmif` request: reads the object id at +0x4 and the table at hipc+`0xf74`, marshals the call | C |
| `0x7004d6dd74` | same CMIF request path as `f_7004d6dbf4` but walks the table entry at +`0xf90` instead of +`0xf74` | I |
| `0x7004d6def4` | CMIF dispatch for a bigger request: marshal five pointer pairs plus the outer frame word at `x29`+`0x60` | I |
| `0x7004d6e0d4` | CMIF request forwarding `x7` and the pointer pair at `x29`+`0x68`, with the object id at +0x4 | I |
| `0x7004d6e2bc` | CMIF request with two outer pointer pairs (`x29`+`0x60` and `x29`+`0x70`) and the id at +0x4 | I |
| `0x7004d6e4b8` | CMIF request built from the pair at `x29`+`0x60`, calling `nn::sf::hipc` `f_7005232bc0` with an explicit... | I |
| `0x7004d6e694` | CMIF request carrying the header words 0x6 and `0x4653` plus the object id from +0x4; the index com... | I |
| `0x7004d6e7a4` | same 0x6/`0x4653`-header CMIF request as `f_7004d6e694`, shared by 23 callers | I |
| `0x7004d6e8ac` | tests the flag byte at `x0`+1, then runs the long hipc request path and tail-calls `f_7004d6eaf4` | I |
| `0x7004d6eaf4` | same long marshalling path as `f_7004d6e8ac`, ending in a tail call to `f_7004d6ed44` | I |
| `0x7004d6ed44` | largest marshalling variant: flag test on `x0`+1, 134 elided ops, then a tail call to `f_7004d6efbc` | I |
| `0x7004d6efbc` | flag test on `x0`+1 then a 124-op request path ending in the tail call to `f_7004d6f214` | I |
| `0x7004d6f214` | CMIF request reading the id at +0x4 and forwarding `x7` as a pair; 87 elided ops | I |
| `0x7004d6f3d4` | CMIF request whose table sits at +`0x8c`: reads the id at +0x4 and adds `0x8c` to the hipc base | I |
| `0x7004d6f5ac` | second `nn::sf::impl` forwarder, identical to `f_7004d6d6dc`: tail call on the sub-object at `x0`+`0x18` | C |
| `0x7004d6f5b4` | duplicate of `f_7004d6d6e4`: tests `nn::sf::impl` at +`0x18` then dispatches the hipc request from +0x8... | I |
| `0x7004d6f684` | returns `x0`+`0x10`, the same pointer-bump accessor as `f_7004d6d7b4` | I |
| `0x7004d6f68c` | tail-calls `f_7004d6f6d4` with method index 0 on the sub-object at `x0`+0x8 | I |
| `0x7004d6f69c` | tail-calls `f_7004d0d12c` with the constant 1 on the sub-object at `x0`+0x8 | I |
| `0x7004d6f6a8` | sends CMIF command 2 through `f_7004d6dbf4` with the 16-byte value loaded from `x1` | I |
| `0x7004d6f6c4` | returns `x0`+0x8: the pointer-bump accessor used by the command wrappers | I |
| `0x7004d6f6cc` | returns `x0`-0x8, the reverse adjustment that undoes `f_7004d6f6c4` | I |
| `0x7004d6f6d4` | CMIF wrapper used by 48 callers: header word 0x6 plus a high dword 0x9, object id from +0x4 | I |
| `0x7004d6f7d0` | vtable slot 16 initializer: creates a `0x1000`-byte exp heap for the global at +`0xae0` and initialis... | C |
| `0x7004d6f810` | tears down the resolver list at `x0`: frees each sub-object via `nn::socket::detail` and zeroes the p... | I |
| `0x7004d6f8c0` | second copy of the list teardown at `f_7004d6f810`: frees `x0`[0]'s member and clears the pointer | I |
| `0x7004d6f970` | one-time init guard: when the byte at +`0xb10` is clear, creates the event at +`0xb18` and sets the flag | C |
| `0x7004d6f9c0` | reference-counted event teardown: decrements the byte at +`0xb10` and, at zero, finalises the event... | C |
| `0x7004d6f9f0` | bumps the atomic counter at +`0xb14`, signals the event at +`0xb18` and returns bit 31 of the counter | C |
| `0x7004d6fa70` | reads the atomic counter at +`0xb14` and returns its bit 31 (load-acquire, no side effects) | I |
| `0x7004d6fa90` | decrements the atomic counter at +`0xb14` and, when it reaches zero, signals the event at +`0xb18` | C |
| `0x7004d6fae0` | waits on the event at +`0xb18` with `nn::os::WaitEvent` after testing the flag at +`0xb10` and polling... | C |
| `0x7004d6fb30` | clears the event at +`0xb18` via `nn::os::ClearEvent` and stores `x9` into the counter at +`0xb14` with a... | C |
| `0x7004d6fb70` | clears bit 31 of the atomic counter at +`0xb14` with an AND of `0x7fffffff` in a load/store-exclusive... | I |
| `0x7004d6fba0` | seeds the resolver RNG: reads `nn::os::GetSystemTick`, mixes constants `0x8965`/`0x6c07` and memsets 0x... | C |
| `0x7004d6fc90` | maps the operation state at `x0`[0] (0..`0x26`) through the table at +`0x4dc` to a name, default "Opera... | C |
| `0x7004d6fcc0` | switch over ResolverOptionKey values (`0x2710`, `0x2711` ... `0x4e1f`) returning the matching name string | C |
| `0x7004d6fdf0` | maps ResolverOptionType (`0x64`..`0x69`) through the table at +`0x578` to a name, default "ResolverOpti... | C |
| `0x7004d6fe20` | __1::uniform_int_distribution: draws a value between `x0` and `x8` from the state at `x2` using the 0x9... | C |
| `0x7004d6ffd4` | raw `svc #1` trampoline used by `nn::os::detail`; returns `x1` through the out pointer read from the stack | I |
| `0x7004d6ffec` | bare `svc #2` trampoline: one `rt_svc` site and a return, nothing written | I |
| `0x7004d6fff4` | bare `svc #3` trampoline (`rt_svc` only, nothing stored) shared by `nn::os::detail` and `nn::ro::Protect`... | I |
| `0x7004d6fffc` | bare `svc #4` trampoline: only the `rt_svc` instruction, no result handling | I |
| `0x7004d70004` | bare `svc #5` trampoline with four callers, two of them in `nn::os::detail` | I |
| `0x7004d7000c` | `svc #6` trampoline returning `x1` as a 32-bit value through the out pointer taken from the stack | I |
| `0x7004d70024` | bare `svc #7` trampoline with a single caller at `0x7004d40ed4` | I |
| `0x7004d7002c` | `svc #8` trampoline storing `x1` as 32 bits through the stack out pointer; called from `nn::os::detail` | I |
| `0x7004d70044` | bare `svc #9` trampoline called from `nn::os::detail` | I |
| `0x7004d7004c` | bare `svc #10` trampoline with the single caller `0x7004d44a50` | I |
| `0x7004d70054` | bare `svc #11` trampoline with two `nn::os::detail` callers | I |
| `0x7004d7005c` | `svc #12` trampoline writing `x1` as 32 bits to the stack out pointer; two `nn::os::detail` callers | I |
| `0x7004d70074` | bare `svc #13` trampoline called from `nn::os::detail` | I |
| `0x7004d7007c` | `svc #14` trampoline returning two results: `x1` as 32 bits and `x2` as 64 bits through two out pointers | I |
| `0x7004d7009c` | bare `svc #15` trampoline with one `nn::os::detail` caller | I |
| `0x7004d700a4` | bare `svc #16` trampoline with one `nn::os::detail` caller | I |
| `0x7004d700ac` | bare `svc #17` trampoline called from `nn::os::detail` | I |
| `0x7004d700b4` | bare `svc #18` trampoline with two `nn::os::detail` callers | I |
| `0x7004d700bc` | bare `svc #19` trampoline called from `0x7004d43bd0` (`nn::os::detail`) | I |
| `0x7004d700c4` | bare `svc #20` trampoline with four callers, among them the `nn::Result` `nn::os` helpers | I |
| `0x7004d700cc` | `svc #21` trampoline storing `x1` as 32 bits through the stack out pointer | I |
| `0x7004d700e4` | bare `svc #22` trampoline used by `nn::os::CloseNativeHandle` and `nn::os::detail` (12 callers) | I |
| `0x7004d700ec` | bare `svc #23` trampoline with six `nn::os::detail` callers | I |
| `0x7004d700f4` | `svc #24` trampoline writing `x1` as 32 bits to the stack out pointer; ten callers in `nn::os::detail` | I |
| `0x7004d7010c` | bare `svc #25` trampoline with one `nn::os::detail` caller | I |
| `0x7004d70114` | bare `svc #26` trampoline with four `nn::os::detail` callers | I |
| `0x7004d7011c` | bare `svc #27` trampoline with six `nn::os::detail` callers | I |
| `0x7004d70124` | bare `svc #28` trampoline called twice from `nn::os::detail` | I |
| `0x7004d7012c` | bare `svc #29` trampoline with two `nn::os::detail` callers | I |
| `0x7004d70134` | `svc #31` trampoline writing `x1` as 32 bits through the out pointer; called from `nn::sm::Initialize` | I |
| `0x7004d7014c` | bare `svc #33` trampoline with eight callers in `nn::sf::hipc` and `nn::sm` | I |
| `0x7004d70154` | bare `svc #34` trampoline used only by `nn::sf::hipc` | I |
| `0x7004d7015c` | `svc #35` trampoline returning `x1` as 32 bits through the stack out pointer; `nn::sf::hipc` caller | I |
| `0x7004d70174` | `svc #37` trampoline returning `x1` as a full 64-bit value through the out pointer | I |
| `0x7004d7018c` | bare `svc #38` trampoline with five callers including `nn::diag::detail` | I |
| `0x7004d70194` | bare `svc #39` trampoline called only from `nn::diag::detail` | I |
| `0x7004d7019c` | `svc #41` trampoline returning `x1` as 64 bits; 18 callers such as `nn::os::GetIdleTickCount` | I |
| `0x7004d701b4` | bare `svc #42` trampoline called from `nn::os::FlushEntireDataCache` | I |
| `0x7004d701bc` | bare `svc #44` trampoline with four callers (`nn::os::detail` and `0x7004d423ec`) | I |
| `0x7004d701c4` | bare `svc #45` trampoline with two `nn::os::detail` callers | I |
| `0x7004d701cc` | `svc #47` trampoline for `nn::os::GetLastThreadInfo:` writes six 64-bit results plus one 32-bit to ou... | I |
| `0x7004d70204` | bare `svc #50` trampoline with two `nn::os::detail` callers | I |
| `0x7004d7020c` | bare `svc #51` trampoline called from `nn::os::detail` | I |
| `0x7004d70214` | bare `svc #53` trampoline with 11 callers such as `nn::os::SignalLightEvent` | I |
| `0x7004d7021c` | bare `svc #54` trampoline with 23 callers including `nn::os::LockBusyMutex` | I |
| `0x7004d70224` | `svc #75` trampoline writing `x1` as 32 bits; called from `nn::jit::CreateJitEnvironment` | I |
| `0x7004d7023c` | `svc #80` trampoline writing `x1` as 32 bits through the stack out pointer; single caller `0x7004d43b00` | I |
| `0x7004d70254` | bare `svc #81` trampoline with two callers (`0x7004d43f60`, `0x7004d442a0`) | I |
| `0x7004d7025c` | bare `svc #82` trampoline with the single caller `0x7004d44484` | I |
| `0x7004d70264` | `svc #64` trampoline returning two 32-bit values through two out pointers; `nn::sf::hipc` caller | I |
| `0x7004d70284` | `svc #65` trampoline writing `x1` as 32 bits to the stack out pointer; called from `nn::sf::hipc` | I |
| `0x7004d7029c` | `svc #67` trampoline writing `x1` as 32 bits; three `nn::sf::hipc` callers | I |
| `0x7004d702b4` | `svc #68` trampoline writing `x1` as 32 bits; the same three `nn::sf::hipc` callers as `svc #67` | I |
| `0x7004d702cc` | `svc #69` trampoline returning two 32-bit values through two out pointers; caller `0x7004d4523c` | I |
| `0x7004d702ec` | `svc #112` trampoline returning two 32-bit values through two out pointers; called from `nn::sf::hipc` | I |
| `0x7004d7030c` | `svc #114` trampoline writing `x1` as 32 bits to the stack out pointer; `nn::sf::hipc` caller | I |
| `0x7004d70324` | bare `svc #40` trampoline, 6 lines and 8 bytes, with no callers in this batch | I |
| `0x7004d7032c` | bare `svc #52` trampoline with 13 callers, the light-event wait and send functions | I |
| `0x7004d70334` | `nn::util::nlib:` dispatches the virtual at [`x0`][+`0x18`], clears +`0x3c` and +`0x18`, returns whether th... | I |
| `0x7004d7037c` | nlib range check on `x1` against the buffer at +`0x10`, then a 28-op body that records the status at... | I |
| `0x7004d70434` | reads the status at +`0x3c`, then dispatches the virtual at [`x0`][+`0x10`] with the pair stored at +`0x28` | I |
| `0x7004d70490` | nlib buffer copy: compares the two fields at +`0x10`, memcpys, and touches the state at +`0x2c` (five... | I |
| `0x7004d706d0` | nlib path keyed on the status at +`0x3c`: memmoves the range at +`0x10` when the status is set | I |
| `0x7004d7083c` | nlib: rejects sizes above `0x400`, then memmoves and grows via `f_70052385e0`, recording the status a... | I |
| `0x7004d709ec` | checks the byte at +`0x39`, advances the 64-bit field at +`0x10` by one and sets the status at +`0x3c`... | I |
| `0x7004d70a50` | resets the nlib object: sets the 16-bit flag at +`0x38` to 1, clears +`0x3c` and zeroes the fields fr... | I |
| `0x7004d70acc` | empty function, 7 lines and 8 bytes: prologue and return only, no operations at all | I |
| `0x7004d70ad4` | empty function, 7 lines and 8 bytes: nothing stored, loaded or called | I |
| `0x7004d70adc` | nlib loop over the buffer at +`0x18` and the counter at +`0x28`, copying with memcpy (six indirect di... | I |
| `0x7004d70d04` | dispatches the virtual at [`x0`][+`0x20`] with the stack out slot at `x29`+`0x18`, which it zeroes first | I |
| `0x7004d70db4` | checks the counter at +`0x28` and the buffer at +`0x18`, then runs 54 ops with three indirect dispatches | I |
| `0x7004d70ec4` | returns 0 and stores `x8` through the pointer held in `x1` | I |
| `0x7004d70ed4` | loads the two fields at +`0x10`, takes the `0x40000000` branch when both are zero and zeroes the pair... | I |
| `0x7004d70f80` | loops over `x2` entries copying with memcpy and growing through `f_7005238600`, with 49 elided ops | I |
| `0x7004d71074` | initialises the nlib view: points +`0x10` at `x0`+`0x30`, installs the global at +`0x240` and sets the si... | I |
| `0x7004d71098` | returns the constant 1: a 7-line stub whose only operation is a constant move | I |
| `0x7004d710a0` | unreachable trap stub, 1 `rt_udf` site and no operations | I |
| `0x7004d710a4` | unreachable trap stub: a single `rt_udf` site, 4 bytes, no operations | I |
| `0x7004d710a8` | empty stub: 5 lines and 4 bytes, nothing but a return | I |
| `0x7004d710ac` | tail-calls operator delete on `x0`: a deleting-destructor thunk | C |
| `0x7004d710b0` | returns integer 1; const-shaped stub, the same answer as `f_7004d71098` | I |
| `0x7004d710b8` | stores the pointer at `x8`+`0x248`+`0x10` into `x0`[0]: installs the nlib vtable or global | I |
| `0x7004d710cc` | tail-calls operator delete on `x0`: the second deleting thunk of this window | C |
| `0x7004d710d0` | returns 1; const stub identical to `f_7004d710b0` | I |
| `0x7004d710d8` | setter: writes the pair `x1`/`x2` to +`0x28` and sets the byte at +`0x49` to 1 | I |
| `0x7004d710e8` | opens a file through `nn::fs::OpenFile` into the handle at +`0x40` with mode 1 and zeroes the positio... | C |
| `0x7004d7112c` | `nn::util::detail` buffer resize: bounds-checks `x3` against the pair at +`0x10`, grows via `f_70052385f`... | C |
| `0x7004d71244` | closes the handle at +`0x40` through `nn::fs::CloseFile` when the flag at +`0x48` is set, then clears t... | C |
| `0x7004d71274` | read path: `nn::fs::ReadFile` on the handle at +`0x40`, aborting via `nn::diag::detail` when the object... | C |
| `0x7004d71308` | closes the handle at +`0x40` if the flag at +`0x48` is set, then returns 1 | C |
| `0x7004d7133c` | advances the 64-bit byte counter at +`0x50` by `x1` | I |
| `0x7004d71350` | tail-calls operator delete on `x0` (deleting thunk, 5 lines) | C |
| `0x7004d71354` | setter: writes the pair `x1`/`x2` to +`0x18` and sets the byte at +`0x39` to 1 | I |
| `0x7004d71364` | opens a file with mode 6 via `nn::fs::OpenFile` into the handle at +`0x30` and records the flags byte... | C |
| `0x7004d713a8` | grows the buffer behind +`0x10` to hold `x2` more bytes, memcpys, and stores a 32-bit status at +`0x28` | I |
| `0x7004d7147c` | flushes the handle at +`0x30` with `nn::fs::FlushFile` after `f_7005238610`; the other path returns 0x8... | C |
| `0x7004d714d8` | closes the write handle at +`0x30` through `nn::fs::CloseFile` when the flag at +`0x38` is set | C |
| `0x7004d71508` | writes through `nn::fs::WriteFile` on the handle at +`0x30` from the buffer at +`0x40`, saving the resu... | C |
| `0x7004d715ac` | closes the handle at +`0x30` if the flag at +`0x38` is set, then returns 1 | C |
| `0x7004d715e0` | tail-calls operator delete on `x0`; the body also holds 3 unreachable trap sites | C |
| `0x7004d715f0` | sets the cancel flag byte at +0x4 under the `nn::os::SdkMutexType` lock with a store-exclusive loop... | I |
| `0x7004d71644` | returns bit 0 of the cancel flag at +0x4 (load-acquire read) | I |
| `0x7004d71654` | stores the handler `x20` at +0x8 under the mutex and invokes it through [`x0`][0] when the cancel fla... | I |
| `0x7004d7169c` | clears the handler pointer at +0x8 under the `nn::os::SdkMutexType` lock and unlocks | C |
| `0x7004d716c4` | stores `x1` into the first field at +0x0: a one-instruction setter | I |
| `0x7004d716cc` | returns the cancel flag of the object held at +0x0, or 0 when that pointer is null | I |
| `0x7004d716ec` | installs the table at +`0x260`, then destroys the system event at +`0x20` when the flag at +`0x1c` is set | C |
| `0x7004d71710` | creates the `nn::os::CreateSystemEvent` at +`0x20` (auto-clear) and sets the flag byte at +`0x1c` | C |
| `0x7004d71754` | forwards to `nn::os::GetReadableHandleOfSystemEvent` on the event at `x0`+`0x20` | C |
| `0x7004d7175c` | when the flag at +0xc is clear, calls the virtual at [`x0`][0], sets the flag and signals the syste... | I |
| `0x7004d717b8` | returns bit 0 of the byte at +`0x50` (load-acquire) | I |
| `0x7004d717c8` | copies the state at +`0x54` and +`0x58` into the holder `x8`, then marks the holder with the byte 1 | I |
| `0x7004d71800` | forwards to the `nn::os` mutex helper `f_7005236790` on the mutex embedded at `x0`+`0x18` | C |
| `0x7004d71808` | forwards to `f_7005231c90` with the mutex at `x0`+`0x18` (an `nn::os::SdkMutexType` helper) | C |
| `0x7004d71810` | forwards to `f_7005231cb0` with the mutex at `x0`+`0x18`, the counterpart of `f_7004d71808` | C |
| `0x7004d71818` | installs the table at +`0x268` and initialises the event with `nn::os::InitializeEvent` (manual, not... | C |
| `0x7004d71834` | calls the virtual at [`x0`][0]; on a non-zero result it signals the event through `nn::os::SignalEvent` | I |
| `0x7004d71880` | calls the virtual at [`x0`][+8], then takes and immediately releases the mutex at +`0x18` | I |
| `0x7004d718b8` | calls the virtual at [`x0`][+8] and returns bit 0 of the try-lock result from the mutex at +`0x18` | I |
| `0x7004d71900` | calls the virtual at [`x0`][+`0x10`] and, on the non-zero path, signals the system event and unlocks... | I |
| `0x7004d719d0` | forwards to `nn::os::InitializeMultiWaitHolder`, passing the holder at `x0`+0x8 as the second argument | C |
| `0x7004d719e0` | forwards to `nn::os::TryWaitEvent` on the event at `x0`+0x8 | C |
| `0x7004d719e8` | `nn::os::WaitEvent` forwarder: adds 0x8 to the event pointer and tail-calls `nn::os::WaitEvent` | C |
| `0x7004d719f0` | `nn::os::ClearEvent` forwarder: adds 0x8 to the argument and tail-calls `nn::os::ClearEvent` | C |
| `0x7004d719f8` | `nn::util::AsyncExecution` constructor: stores `x1` at +0x0 and clears the pointer at +0x8 | C |
| `0x7004d71a00` | `nn::util::AsyncExecution` move constructor: copies both words from `x1` into `x0`, then zeroes the source | C |
| `0x7004d71a18` | `nn::util::AsyncExecution:` when the handle at +0x8 is non-null, calls `f_70052386b0` and locks the S... | C |
| `0x7004d71a5c` | null test: returns 1 when the pointer at +0x8 is non-zero and 0 when it is null | I |
| `0x7004d71a6c` | `nn::util::AsyncExecution:` takes the SdkMutexType at (*`x0`)+`0x18` twice and clears the handle at +0x8 | C |
| `0x7004d71aa8` | swaps the two words at `x0` with a zeroed pair, bracketed by calls `f_70052386c0` and `f_70052386d0` | I |
| `0x7004d71af4` | creates the `nn::os` system event at +`0x20` (manual clear, initially signaled) and signals it; 3 unr... | C |
| `0x7004d71b80` | locks the SdkMutexType at (*`x0`)+0x8, runs the 55-op wait loop gated on the flag at +0xc, signals... | C |
| `0x7004d71c9c` | `nn::util::FileInputStream` init: zeroes +`0x10`/+`0x30`/+`0x50`, writes the +`0x38` halfword, takes the vt... | C |
| `0x7004d71cdc` | 4-byte tail thunk into `nn::util::detail` at `f_7005238650`, no argument changes | C |
| `0x7004d71ce0` | 4-byte tail thunk into `nn::util::detail` at `f_7005238620`, passing the arguments unchanged | C |
| `0x7004d71ce4` | 4-byte tail thunk into `nn::util::detail` at `f_7005238630` | C |
| `0x7004d71ce8` | 4-byte tail thunk into `nn::util::detail` at `f_7005238640` | C |
| `0x7004d71cec` | 4-byte tail thunk into `nn::util::detail` at `f_7005238650` (second entry point to the same target) | C |
| `0x7004d71cf0` | `nn::util::FileOutputStream` init: vtable from *(`x8`+`0x258`)+`0x10`, zeroes +`0x10`/+`0x20`/+`0x30`/+`0x40`/+`0x48` | C |
| `0x7004d71d1c` | 4-byte tail thunk into `nn::util::detail` at `f_70052386a0` | C |
| `0x7004d71d20` | 4-byte tail thunk into `nn::util::detail` at `f_7005238660` | C |
| `0x7004d71d24` | 4-byte tail thunk into `nn::util::detail` at `f_7005238670` | C |
| `0x7004d71d28` | 4-byte tail thunk into `nn::util::detail` at `f_7005238680` | C |
| `0x7004d71d2c` | 4-byte tail thunk into `nn::util::detail` at `f_7005238690` | C |
| `0x7004d71d30` | tail thunk into `f_70052386a0` whose 16-byte body also carries 3 unreachable trap sites | I |
| `0x7004d71d40` | `nn::util::GetTemporaryPath:` calls `f_700522f3d0` (`nn::diag::detail`) after a bare frame setup; 1 tra... | C |
| `0x7004d71d50` | `nn::util::GenerateUuidVersion5:` re-mixes the 16 input bytes, forces the version and variant bits,... | C |
| `0x7004d71da0` | `nn::util::GenerateUuid:` fills 16 stack bytes with `nn::os::GenerateRandomBytes`(`0x10`), then masks t... | C |
| `0x7004d71e0c` | IBinder::IBinder copy constructor: copies the vptr from `x1` and the secondary base pointer to `x0` +... | C |
| `0x7004d71e24` | empty function, 4 bytes: prologue and return only (IBinder::~IBinder stub) | I |
| `0x7004d71e28` | unreachable trap stub, 4 bytes: 1 `rt_udf` site and no operations (IBinder::~IBinder variant) | I |
| `0x7004d71e2c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IBinder::~IBinder variant) | I |
| `0x7004d71e30` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IBinder::~IBinder variant) | I |
| `0x7004d71e34` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth IBinder::~IBinder variant) | I |
| `0x7004d71e38` | IBinder::queryLocalInterface: stores 0 through the out pointer in `x8` | C |
| `0x7004d71e40` | IBinder::localBinder: returns null | C |
| `0x7004d71e48` | IBinder::remoteBinder: returns null | C |
| `0x7004d71e50` | IBinder::checkSubclass: returns 0 | C |
| `0x7004d71e58` | BBinder::BBinder copy constructor: installs both vptrs from `x1`, nulls +0x8 and fixes the secondar... | C |
| `0x7004d71e88` | BBinder::BBinder constructor: runs RefBase::RefBase on `x0`+`0x18`, then installs the two vptrs and s... | C |
| `0x7004d71ec4` | BBinder::isBinderAlive: returns 1 | C |
| `0x7004d71ecc` | BBinder::pingBinder: returns 0 | C |
| `0x7004d71ed4` | BBinder::getInterfaceDescriptor: lazily builds the descriptor under `__cxa_guard` and returns the S... | C |
| `0x7004d71f58` | BBinder::transact: rewinds the Parcel with setDataPosition(0), writes the code with writeInt32 an... | C |
| `0x7004d7200c` | BBinder::getNativeHandle: jumps through the vtable slot at vptr+`0x90`, no body of its own | C |
| `0x7004d72018` | empty 8-byte stub: prologue and return only (BBinder::linkToDeath) | I |
| `0x7004d72020` | empty 8-byte stub: prologue and return only (BBinder::unlinkToDeath) | I |
| `0x7004d72028` | BBinder::dump: returns 0 | C |
| `0x7004d72030` | BBinder::attachObject: allocates `0x50` bytes with NvOsAlloc, initialises its mutex, then links it... | C |
| `0x7004d72110` | BBinder::findObject: locks the mutex of the object list at +0x8 and looks the key up with f_7004d... | C |
| `0x7004d7216c` | BBinder::detachObject: locks the object-list mutex and removes the key through `f_7004d72c68` | C |
| `0x7004d721b8` | empty function, 4 bytes: prologue and return only (BBinder::localBinder stub) | I |
| `0x7004d721bc` | BBinder destructor: reinstalls the vptrs, tears down the object list with `f_7004d72b10` and frees... | C |
| `0x7004d72210` | BBinder::~BBinder complete object: resets the vptrs, frees the object list and tail-calls RefBase... | C |
| `0x7004d7226c` | BBinder::~BBinder for the base subobject (`x0` + *(vptr-`0x18`)): frees the object list, then tail-ca... | C |
| `0x7004d722d0` | BBinder deleting destructor: frees the object list and the NvOsAlloc block, then tail-calls HeapO... | C |
| `0x7004d72340` | BBinder deleting destructor (adjusted this): frees the object list and calls HeapObject::operator... | C |
| `0x7004d723c0` | BBinder::onTransact: matches the transaction codes `0x5f444d50` and `0x5f52`.. and marshals strings/f... | C |
| `0x7004d72508` | install the vptr from *(`x8`+`0xd18`)+`0x10`, call VectorImpl::finish_vector, then tail-call VectorImpl... | C |
| `0x7004d7253c` | BBinder::onGetNativeHandle: writes 0 to *`x2` and a zero byte to *`x3`, i.e. reports no native handle | C |
| `0x7004d7254c` | BpRefBase::BpRefBase: copies the vptr from `x1`, then extendObjectLifetime, incStrong and createWea... | C |
| `0x7004d725d4` | BpRefBase::BpRefBase with the embedded RefBase at `x0`+`0x20`: RefBase::RefBase, then incStrong and c... | C |
| `0x7004d72670` | BpRefBase::~BpRefBase: copies the vptrs, releases the remote object with RefBase::decStrong and t... | C |
| `0x7004d726d0` | BpRefBase::~BpRefBase for the embedded RefBase variant: releases the remote object, then tail-cal... | C |
| `0x7004d7273c` | BpRefBase::~BpRefBase for the adjusted base subobject (`x0` + *(vptr-`0x18`)): releases the object an... | C |
| `0x7004d727b0` | BpRefBase deleting destructor: releases the remote object, destroys RefBase and tail-calls HeapOb... | C |
| `0x7004d72824` | BpRefBase deleting destructor for the adjusted this: releases the object, destroys RefBase, then... | C |
| `0x7004d728a0` | android_atomic_or forwarder: passes `x0`+`0x18` as the target word and 1 as the bits, tail-calling an... | C |
| `0x7004d728ac` | BpRefBase::onFirstRef: ORs 1 into the flag word at (this + *[vptr-`0x20`])+`0x18` via android_atomic_or | C |
| `0x7004d728c4` | BpRefBase::onLastStrongRef: when the remote object at +0x8 is present, releases it with RefBase::... | C |
| `0x7004d728e4` | BpRefBase::onLastStrongRef for the adjusted this (vptr-`0x28`): releases the object at +0x8 through... | C |
| `0x7004d7290c` | BpRefBase::onIncStrongAttempted: forwards to weakref_type::attemptIncStrong on the weak ref at +0... | C |
| `0x7004d72928` | BpRefBase::onIncStrongAttempted for the adjusted this (vptr-`0x30`): attemptIncStrong on the weak r... | C |
| `0x7004d7294c` | vector deleting destructor: vptr from *(`x8`+`0xd18`)+`0x10`, finish_vector, ~VectorImpl, then tail NvO... | C |
| `0x7004d72990` | constructs `x2` String16 objects 8 bytes apart by calling String16::String16 in a loop | C |
| `0x7004d729d0` | destroys `x2` String16 objects 8 bytes apart by calling String16::~String16 in a loop | C |
| `0x7004d72a10` | copies `x3` String16 elements with the String16 copy constructor, stepping both pointers by 8; 1 tr... | C |
| `0x7004d72a60` | second String16 bulk-copy loop over `x3` elements, stepping the source by 8 per iteration | C |
| `0x7004d72aa8` | tail thunk into memmove, turning the element count `x3` into a byte count of 8*`x3` | C |
| `0x7004d72abc` | byte-identical second entry point to the memmove thunk at `0x7004d72aa8`: 8*`x3` bytes from `x1` to `x0` | C |
| `0x7004d72ad0` | builds a SortedVectorImpl of `0x20`-byte elements and installs the vtable at *(`x8`+`0x4f0`)+`0x10` | C |
| `0x7004d72b10` | destroys an object list: walks the count at +`0x10` (17 ops elided), clears the SortedVectorImpl an... | C |
| `0x7004d72b94` | inserts a keyed object into the sorted vector: SortedVectorImpl::indexOf first, SortedVectorImpl:... | C |
| `0x7004d72c14` | looks a key up in the sorted vector and returns the pointer at entry+0x8, or 0 when indexOf repor... | C |
| `0x7004d72c68` | removes a key from the sorted vector by calling SortedVectorImpl::remove | C |
| `0x7004d72c8c` | constructs the binder object: RefBase on `x0`+`0x90`, IBinder init, `nn::os::InitializeMutex`, the obje... | C |
| `0x7004d72dc8` | vtable slot 0: locks the mutex at +`0x10`, unwraps the weak ref at +`0x78` and copies a Parcel-quoted... | C |
| `0x7004d72ed8` | vtable slot 1 getter: returns 1 when the 32-bit field at +`0x30` is non-zero, else 0 | I |
| `0x7004d72ee8` | vtable slot 2: builds the request Parcel with code `0x5f50`.., dispatches through vptr+`0x28`, then r... | C |
| `0x7004d72f80` | vtable slot 3: transacts a Parcel carrying the file descriptor `x1` through Parcel::writeFileDescri... | C |
| `0x7004d7304c` | BpBinder::transact: returns early when the handle at +`0x30` is 0, else hands the request to IPCThr... | C |
| `0x7004d730c0` | BpBinder::getNativeHandle: for a non-zero handle at +`0x30` asks IPCThreadState::getNativeHandle | C |
| `0x7004d73124` | empty 8-byte stub: prologue and return only (BpBinder::linkToDeath) | I |
| `0x7004d7312c` | BpBinder::unlinkToDeath: locks the mutex at +`0x10` and returns `x9` or the 32-bit field at +`0x34` whe... | C |
| `0x7004d73174` | vtable slot 0: locks the mutex at +`0x10` and registers the death recipient in the sorted list at +... | C |
| `0x7004d731f8` | vtable slot 1: looks an entry up in the sorted list at +`0x40` under the mutex and returns the look... | C |
| `0x7004d73268` | vtable slot 2: unlinks an entry from the sorted list at +`0x40` while holding the mutex | C |
| `0x7004d732bc` | empty 4-byte vtable method: prologue and return only, no operations | I |
| `0x7004d732c0` | tears a binder down: notifies IPCThreadState (`f_7004d7fd3c`, `f_7004d7fce0`), then the String8/Strin... | C |
| `0x7004d73364` | vtable slot 1 destructor: runs `f_7004d732c0` with the global at +`0xd30`, then RefBase::~RefBase on... | C |
| `0x7004d73390` | same destructor for the adjusted this (`x0` + *(vptr-`0x18`)): `f_7004d732c0` then RefBase::~RefBase at... | C |
| `0x7004d733c8` | vtable slot 2 deleting destructor: `f_7004d732c0`, RefBase::~RefBase, then HeapObject::operator delete | C |
| `0x7004d733fc` | second deleting destructor variant for the adjusted this: `f_7004d732c0`, RefBase::~RefBase, HeapOb... | C |
| `0x7004d7343c` | BpBinder::onFirstRef: reports the handle at +0x8 to IPCThreadState through `f_7004d7fbe4` when a th... | C |
| `0x7004d73474` | BpBinder::onFirstRef for the adjusted this (vptr-`0x20`): same `f_7004d7fbe4` call with the handle fr... | C |
| `0x7004d734b4` | BpBinder::onLastStrongRef: reports the handle at +0x8 to IPCThreadState via `f_7004d7fc38` | C |
| `0x7004d734ec` | BpBinder::onLastStrongRef for the adjusted this (vptr-`0x28`): `f_7004d7fc38` with the handle at +0x8 | C |
| `0x7004d7352c` | BpBinder::onIncStrongAttempted: asks IPCThreadState::attemptIncStrongHandle for the handle at +0x... | C |
| `0x7004d73560` | BpBinder::onIncStrongAttempted for the adjusted this (vptr-`0x30`): attemptIncStrongHandle with the... | C |
| `0x7004d735a0` | small accessor returning this+`0x88`; called by IPCThreadState::getNativeHandle and four siblings | I |
| `0x7004d735a8` | small accessor returning this+`0x80`, used by android::flatten_binder | I |
| `0x7004d735b0` | installs the vptr from *(`x8`+`0xd28`)+`0x10`, calls VectorImpl::finish_vector, then tail-calls SortedV... | C |
| `0x7004d735e4` | vector deleting destructor: vptr from *(`x8`+`0xd28`)+`0x10`, finish_vector, ~SortedVectorImpl, then ta... | C |
| `0x7004d73620` | empty function, 4 bytes: prologue and return only, no operations | I |
| `0x7004d73624` | unreachable stub, 12 bytes: 2 `rt_udf` trap sites and no operations | I |
| `0x7004d73630` | copies `x3` blocks of `0x40` bytes from `x2` to `x1`, storing up to +`0x28` of each block; 2 trap sites | I |
| `0x7004d736c0` | second `0x40`-byte block copy over `x3` elements, this one also storing a pair at +`0x30`; 3 trap sites | I |
| `0x7004d73750` | copies 32-byte blocks backwards from the end of the range, count derived as `ROR64`(`x3`,59)&~`0x1f`; 3... | I |
| `0x7004d737f0` | third forward copy loop over `x3` `0x40`-byte blocks, storing through +`0x28` like the first; 3 trap sites | I |
| `0x7004d73878` | three-way comparison of the 64-bit keys at *`x1` and *`x2`, returning -1, 0 or 1 in `x0` | I |
| `0x7004d73898` | IInterface::IInterface copy constructor: copies the vptr from `x1` and fixes the secondary base poi... | C |
| `0x7004d738b0` | empty function, 4 bytes: prologue and return only (IInterface::~IInterface stub) | I |
| `0x7004d738b4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (IInterface::~IInterface variant) | I |
| `0x7004d738b8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IInterface::~IInterface variant) | I |
| `0x7004d738bc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IInterface::~IInterface vari... | I |
| `0x7004d738c0` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth IInterface::~IInterface variant) | I |
| `0x7004d738c4` | IInterface::asBinder: calls the vtable slot at vptr+`0x10` and addrefs the returned IBinder with Re... | C |
| `0x7004d73910` | twin of the asBinder wrapper at `0x7004d738c4`: vptr+`0x10` call, then RefBase::incStrong on a non-nu... | C |
| `0x7004d7395c` | asBinder variant that returns early when `x0` is null, else dispatches vptr+`0x10` and addrefs the bi... | C |
| `0x7004d739b0` | asBinder variant that loads the object from *`x0` first, dispatches vptr+`0x10` and addrefs the resul... | C |
| `0x7004d73a08` | releases a binder pointer: when the pointer at *`x0` is non-null, tail-calls RefBase::decStrong on... | C |
| `0x7004d73a28` | IMemory::fastPointer: gets the heap with HeapCache::get_heap(*(this+`0xb68`)), dispatches vptr+`0x28`... | C |
| `0x7004d73a98` | IMemory::pointer: dispatches the vtable slot at vptr+`0x20` with an offset/zero pair and releases t... | C |
| `0x7004d73b2c` | IMemory::size: dispatches vptr+`0x20` with `x1` = 0 and returns the size left at `sp`+0x8 | C |
| `0x7004d73b7c` | BpMemory::BpMemory: IInterface::IInterface on `x1`+`0x18`, BpRefBase setup, then copies the size fiel... | C |
| `0x7004d73c14` | BpMemory::BpMemory with the embedded RefBase at +`0x40`: RefBase::RefBase, IInterface init and BpRe... | C |
| `0x7004d73ca0` | BpMemory destructor: resets the vptrs from *(`x8`+`0xd68`), releases its members and tail-calls RefBa... | C |
| `0x7004d73d2c` | BpMemory destructor variant storing the base vptr at `x0`+0x0 and the +`0x20` member's vptr, then des... | C |
| `0x7004d73db8` | BpMemory destructor for the adjusted this (`x0` + *(vptr-`0x18`)): vtable fixups from a global table... | C |
| `0x7004d73e4c` | BpMemory deleting destructor: vtable fixups, member releases, RefBase::~RefBase, then HeapObject:... | C |
| `0x7004d73ee0` | BpMemory deleting destructor that stores the base vptr at `x0`+0x0 before freeing with HeapObject::... | C |
| `0x7004d73f74` | BpMemory deleting destructor for the adjusted this: vtable fixups at +`0x598` and HeapObject::opera... | C |
| `0x7004d74010` | remote heap query (120 lines): parcels the interface token, transacts, then IMemoryHeap::asInterf... | C |
| `0x7004d741b8` | 5-line accessor returning this+`0xb70`, i.e. the address of a member object | I |
| `0x7004d741c4` | IMemory::asInterface: returns the local object addrefed, else allocates a BpMemory proxy with Hea... | C |
| `0x7004d74330` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (vtable slot) | I |
| `0x7004d74334` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second vtable slot) | I |
| `0x7004d74338` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third vtable slot) | I |
| `0x7004d7433c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth vtable slot) | I |
| `0x7004d74340` | MemoryBase constructor: IInterface::IInterface on `x1`+`0x18`, then BBinder, storing the heap pointer... | C |
| `0x7004d743c0` | MemoryBase destructor: destroys the embedded BBinder at +0x8 and tail-calls IInterface::~IInterface | C |
| `0x7004d743f4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth slot of the same vtable) | I |
| `0x7004d743f8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (sixth slot of the same vtable) | I |
| `0x7004d743fc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (seventh slot of the same vtable) | I |
| `0x7004d74400` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (eighth slot of the same vtable) | I |
| `0x7004d74404` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (ninth slot of the same vtable) | I |
| `0x7004d74408` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (tenth slot of the same vtable) | I |
| `0x7004d7440c` | BnMemory::onTransact: on transaction code 1 checks the interface token, writes the strong binder... | C |
| `0x7004d74504` | adjustor thunk: subtracts 0x8 from `x0` and tail-calls BnMemory::onTransact | C |
| `0x7004d7450c` | BpMemoryHeap::BpMemoryHeap: IInterface::IInterface, BpRefBase for the remote heap, then `nn::os::I`... | C |
| `0x7004d745c0` | BpMemoryHeap constructor with the embedded RefBase at +`0x68`: RefBase::RefBase, IInterface init, B... | C |
| `0x7004d7466c` | tears a heap proxy down: close() on its fd, releases the binder, then HeapCache::free_heap and we... | C |
| `0x7004d747a0` | destructor wrapper: runs `f_7004d7466c` with the global at +`0xd78`, then RefBase::~RefBase on this+`0x68` | C |
| `0x7004d747cc` | destructor wrapper variant: adjusts this by -0x8, runs `f_7004d7466c`, then RefBase::~RefBase on th... | C |
| `0x7004d747fc` | destructor wrapper for the adjusted this (`x0` + *(vptr-`0x18`)): `f_7004d7466c` then RefBase::~RefBase... | C |
| `0x7004d74834` | deleting destructor wrapper: `f_7004d7466c`, RefBase::~RefBase at +`0x68`, then HeapObject::operator... | C |
| `0x7004d74868` | deleting destructor wrapper for the -0x8 adjusted this: `f_7004d7466c`, RefBase::~RefBase at +`0x60`,... | C |
| `0x7004d748a4` | deleting destructor wrapper for the vptr-adjusted this: `f_7004d7466c`, RefBase::~RefBase, HeapObje... | C |
| `0x7004d748e4` | fills the heap description lazily: when the field at +`0x24` is unset it runs `f_7004d74a74` under th... | C |
| `0x7004d74a74` | the IPC behind that fill: parcels the interface token, reads back the file descriptor and the int... | C |
| `0x7004d74c68` | IMemoryHeap::getInterfaceDescriptor: returns the pointer stored at +`0x278` | C |
| `0x7004d74c74` | vtable slot 0: refreshes the heap through `f_7004d748e4` and returns the 32-bit field at +`0x24` | C |
| `0x7004d74c98` | vtable slot 1: refreshes through `f_7004d748e4` and returns the 64-bit field at +`0x28` | C |
| `0x7004d74cbc` | vtable slot 2: refreshes through `f_7004d748e4` and returns the 64-bit field at +`0x30` | C |
| `0x7004d74ce0` | vtable slot 3: refreshes through `f_7004d748e4` and returns the 32-bit field at +`0x38` | C |
| `0x7004d74d04` | vtable slot 4: refreshes through `f_7004d748e4` and returns the 32-bit field at +`0x3c` | C |
| `0x7004d74d28` | IMemoryHeap::asInterface: returns the local heap addrefed, else builds a BpMemoryHeap proxy with... | C |
| `0x7004d74ebc` | IMemoryHeap::IMemoryHeap: IInterface::IInterface on `x1`+0x8 and installs both vptrs | C |
| `0x7004d74ef8` | adjustor thunk: adds 0x8 to `x1` and tail-calls IInterface::~IInterface | C |
| `0x7004d74f00` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (IMemoryHeap::~IMemoryHeap) | I |
| `0x7004d74f04` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second IMemoryHeap::~IMemoryHeap va... | I |
| `0x7004d74f08` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third IMemoryHeap::~IMemoryHeap var... | I |
| `0x7004d74f0c` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth IMemoryHeap::~IMemoryHeap va... | I |
| `0x7004d74f10` | BnMemoryHeap::BnMemoryHeap: IInterface::IInterface on `x1`+`0x18`, then BBinder, storing the heap poi... | C |
| `0x7004d74f90` | BnMemoryHeap destructor: destroys the embedded BBinder at +0x8 and tail-calls IInterface::~IInter... | C |
| `0x7004d74fc4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (BnMemoryHeap::~BnMemoryHeap) | I |
| `0x7004d74fc8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (second BnMemoryHeap::~BnMemoryHeap... | I |
| `0x7004d74fcc` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (third BnMemoryHeap::~BnMemoryHeap v... | I |
| `0x7004d74fd0` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fourth BnMemoryHeap::~BnMemoryHeap... | I |
| `0x7004d74fd4` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (fifth BnMemoryHeap::~BnMemoryHeap v... | I |
| `0x7004d74fd8` | unreachable trap stub, 4 bytes: 1 `rt_udf` site, no operations (sixth BnMemoryHeap::~BnMemoryHeap v... | I |
| `0x7004d74fdc` | BnMemoryHeap::onTransact: on code 1 checks the token and replies with the heap fd (writeFileDescr... | C |
| `0x7004d750b4` | adjustor thunk: subtracts 0x8 from `x0` and tail-calls BnMemoryHeap::onTransact | C |
| `0x7004d750bc` | heap proxy destructor: vptrs from *(`x8`+`0xd40`) and *(`x9`+`0xd48`), destroys the sorted vector and mut... | C |
| `0x7004d7512c` | heap proxy destructor for the adjusted this: vtable fixups from the two globals at +`0xd40`/+`0xd48`,... | C |
| `0x7004d751a4` | heap proxy deleting destructor: vtable fixups, finish_vector, ~SortedVectorImpl, FinalizeMutex, t... | C |
| `0x7004d75220` | second heap proxy deleting destructor, using the vptr-adjusted this before HeapObject::operator d... | C |
| `0x7004d752a4` | thunk: tail-calls HeapCache::free_heap | C |
| `0x7004d752a8` | HeapCache::free_heap: locks the cache mutex, finds the entry by indexOf, erases it with VectorImp... | C |
| `0x7004d753e8` | HeapCache::find_heap: under the cache mutex resolves the heap by indexOf and returns it addrefed... | C |
| `0x7004d756b0` | HeapCache::free_heap overload taking a weak-ref slot: promotes it with createWeak, frees the heap... | C |
| `0x7004d75718` | HeapCache::get_heap: zeroes the out slot, locks the cache mutex and returns the heap found by ind... | C |

</details>
