`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

The `sdk` module holds 40,069 functions between `0x7004c00000` and `0x700524e22f`: Nintendo's SDK (19.3.11) plus the NVN graphics driver. 25,724 carry evidence, 10,695 an inferred role and 3,650 only a caller or a shape. The 18,299 named functions are named by the SDK's own symbol table; the 7,961 import thunks are named by the relocation that fills their slot; the rest are unnamed.

## Import thunks

A thunk loads a pointer from the SDK's import table and jumps through it. The SDK has 7,961 of them, one per imported symbol. They are grouped by the library the symbol belongs to; the local index has the exact name for each (`python -I tools/map_find.py role 0xADDR`).

| Group | Thunks | Examples |
|---|---|---|
| libc and others | 2047 | `_Unwind_Resume`; strlen |
| `nn::codec` | 671 | `nn::codec::adpcm`; `nn::codec::opus` |
| `nn::audio` | 525 | `nn::audio::CreateAudioInManagerByHipc`; `nn::audio::OpenAudioIn` |
| `nn::fs` | 463 | `nn::fs::GetCurrentThreadFsContext`; `nn::fs::SetCurrentThreadFsContext` |
| `nn::mii` | 458 | `nn::mii::detail`; `nn::mii::ParamCharInfoAccessor` |
| `nn::hid` | 450 | `nn::hid::IsFirmwareUpdateNeededForNotification`; `nn::hid::ShowControllerFirmwareUpdate` |
| `nn::os` | 322 | `nn::os::SdkMutexType`; `nn::os::InitializeMultiWaitHolder` |
| `nn::settings` | 310 | `nn::settings::system`; `nn::settings::GetLanguageCode` |
| `nn::socket` | 280 | `nn::socket::InetPton`; `nn::socket::InetNtop` |
| C++ runtime | 260 | `std::__1::__throw_system_error`; `std::__1::__throw_runtime_error` |
| `nn::account` | 135 | `nn::account::IsUserRegistrationRequestPermitted`; `nn::account::detail` |
| `nn::crypto` | 130 | `nn::crypto::detail`; `nn::crypto::DecryptAes128Ctr` |
| `nn::util` | 119 | `nn::util::ReferSymbol`; `nn::util::pmr` |
| `nn::irsensor` | 98 | `nn::irsensor::detail`; `nn::irsensor::DecodeOneMarkerDetectionState` |
| `nn::nifm` | 90 | `nn::nifm::GetClientId`; `nn::nifm::IsAnyInternetRequestAccepted` |
| `nn::err` | 85 | `nn::err::InitializeContextWriterApi`; `nn::err::ShowError` |
| `nn::Result` nn | 78 | `nn::Result` `nn::os`; `nn::Result` `nn::account` |
| `nn::ec` | 77 | `nn::ec::StringToNsUid`; `nn::ec::AsyncData` |
| `nn::async` | 76 | `nn::async::detail`; `nn::async::CancellationObserver` |
| `nn::lmem` | 70 | `nn::lmem::CreateExpHeap`; `nn::lmem::AllocateFromExpHeap` |
| `nn::diag` | 68 | `nn::diag::detail`; `nn::diag::GetRequiredBufferSizeForGetAllModuleInfo` |
| `nn::time` | 67 | `nn::time::IsValidDate`; `nn::time::Initialize` |
| `nn::swkbd` | 64 | `nn::swkbd::GetInteractiveOutStorageCallback`; `nn::swkbd::ReadCloseResultAndString` |
| `nn::vi` | 63 | `nn::vi::GetIndirectImageMemoryRequirement`; `nn::vi::GetIndirectImage` |
| `nn::ssl` | 61 | `nn::ssl::detail`; `nn::ssl::Initialize` |
| `nn::sf` | 60 | `nn::sf::hipc`; `nn::sf::impl` |
| `nn::nlibsdk` | 55 | `nn::nlibsdk::LockFreePlaceHolderPool`; `nn::nlibsdk::heap` |
| `nn::friends` | 53 | `nn::friends::detail`; `nn::friends::GetBlockedUserList` |
| `nn::web` | 49 | `nn::web::ShowSharePageArg`; `nn::web::SharePageReturnValue` |
| `nn::srepo` | 48 | `nn::srepo::detail`; `nn::srepo::Struct` |
| `nn::applet` | 47 | `nn::applet::GetAppletResourceUserId`; `nn::applet::ReadFromStorage` |
| `nn::htcs` | 44 | `nn::htcs::CreateHtcsManagerByHipc`; `nn::htcs::detail` |
| `nn::image` | 42 | `nn::image::detail`; `nn::image::JpegDecoder` |
| `nn::kpr` | 39 | `nn::kpr::detail` |
| `nn::bcat` | 32 | `nn::bcat::FileName`; `nn::bcat::DirectoryName` |
| `nn::profiler` | 32 | `nn::profiler::SleepThreadInterceptEnter`; `nn::profiler::SleepThreadInterceptExit` |
| `nn::htc` | 30 | `nn::htc::Initialize`; `nn::htc::ServiceHolder` |
| `nn::nsd` | 27 | `nn::nsd::GetApplicationServerEnvironmentType`; `nn::nsd::detail` |
| `nn::edid` | 25 | `nn::edid::cea861`; `nn::edid::detail` |
| `nn::lm` | 25 | `nn::lm::Initialize`; `nn::lm::detail` |
| `nn::hidbus` | 25 | `nn::hidbus::detail`; `nn::hidbus::EnableExternalDevice` |
| `nn::ngc` | 23 | `nn::ngc::wcslen`; `nn::ngc::memset` |
| `nn::capsrv` | 22 | `nn::capsrv::GetAlbumContentsFileListForApplication`; `nn::capsrv::DeleteAlbumContentsFileForApplica`... |
| `nn::nfp` | 20 | `nn::nfp::client`; `nn::nfp::detail` |
| `nn::ntc` | 20 | `nn::ntc::shim`; `nn::ntc::detail` |
| `nn::grc` | 17 | `nn::grc::InitializeForApplication`; `nn::grc::OpenMovieLayer` |
| `nn::la` | 16 | `nn::la::CommonArgumentsWriter`; `nn::la::PushToInChannel` |
| `nn::prepo` | 15 | `nn::prepo::detail`; `nn::prepo::AsyncContext` |
| `nn::album` | 13 | `nn::album::LibraryState`; `nn::album::ConvertAlbumEntry` |
| `nn::am` | 13 | `nn::am::GetApplicationFunctions`; `nn::am::GetSelfController` |
| `nn::nfc` | 13 | `nn::nfc::client`; `nn::nfc::detail` |
| `nn::oe` | 12 | `nn::oe::Initialize`; `nn::oe::GetDesiredLanguage` |
| `nn::ro` | 10 | `nn::ro::ProtectRelro`; `nn::ro::detail` |
| `nn::mem` | 10 | `nn::mem::StandardAllocator`; `nn::mem::NumberLineAllocator` |
| `nn::aoc` | 10 | `nn::aoc::Initialize`; `nn::aoc::CheckAddOnContentMountStatus` |
| `nn::pctl` | 9 | `nn::pctl::Initialize`; `nn::pctl::detail` |
| `nn::fontll` | 9 | `nn::fontll::detail`; `nn::fontll::ScalableFontEngine` |
| `nn::ldn` | 7 | `nn::ldn::ActionFrameSettings`; `nn::ldn::detail` |
| `nn::sm` | 5 | `nn::sm::Initialize`; `nn::sm::Finalize` |
| `nn::notification` | 5 | `nn::notification::AlarmSetting`; `nn::notification::Notifier` |
| `nn::jit` | 4 | `nn::jit::GetJitService`; `nn::jit::NewJitEnvironment` |
| `nn::detail` | 2 | `nn::detail::UnexpectedDefaultImpl` |
| `nn::result` | 2 | `nn::result::detail` |
| `nn::pl` | 2 | `nn::pl::GetPlatformServiceManagerForSystem`; `nn::pl::sharedresource` |
| `nn::rocrt` | 1 | `nn::rocrt::ModuleHeader` const* nn |
| `nn::http` | 1 | `nn::http::json` |

## Named by namespace

Every named SDK function is in the local index with its demangled symbol (`tools/map_find.py name nvnQueue`). The table groups them by namespace, which is what the port's own code uses to see what the game asks of the OS.

| Namespace | Functions | First | Last |
|---|---|---|---|
| C++ runtime and libc | 4802 | `0x7004c00400` | `0x700522ce80` |
| `nn::audio` | 1365 | `0x7004de4210` | `0x7004e57204` |
| `nn::fs` | 1141 | `0x7004c9e100` | `0x7004fb2110` |
| `nn::hid` | 925 | `0x70050f0bac` | `0x7005129d70` |
| `nn::codec` | 885 | `0x7004e61ac0` | `0x7004f49890` |
| `nn::mii` | 826 | `0x7004fc48d0` | `0x7004fdfa50` |
| `nn::settings` | 607 | `0x7004fccdd0` | `0x7005020320` |
| `nn::os` | 603 | `0x7004c8dba0` | `0x7005227e40` |
| `nn::socket` | 442 | `0x7004c93620` | `0x7004d6fdf0` |
| `nn::account` | 442 | `0x7004da8fa4` | `0x7004db53fc` |
| `nn::util` | 384 | `0x7004c80590` | `0x70050f0ba0` |
| `nn::ec` | 277 | `0x7004f49e80` | `0x7004f5a130` |
| `nn::crypto` | 271 | `0x7004c00730` | `0x7004c99cf0` |
| `nn::err` | 215 | `0x7004f5a310` | `0x7004ff35e0` |
| `nn::nifm` | 192 | `0x7004fe9b60` | `0x7004ff2098` |
| `nn::web` | 187 | `0x700514da80` | `0x7005156abc` |
| `nn::vi` | 178 | `0x7005034d90` | `0x7005043ce4` |
| `nn::swkbd` | 174 | `0x7005028420` | `0x700502c330` |
| `nn::irsensor` | 173 | `0x7005129dd0` | `0x70051317e0` |
| `nn::time` | 164 | `0x700502c4a0` | `0x7005033bb0` |
| `nn::sf` | 150 | `0x7004d4cc00` | `0x7004d53e20` |
| `nn::async` | 145 | `0x7004c8bbc0` | `0x7004c90f50` |
| `nn::friends` | 143 | `0x7004fa1580` | `0x7004fad660` |
| `nn::applet` | 127 | `0x7004da9640` | `0x700512c9a0` |
| `nn::album` | 122 | `0x7004dc1a10` | `0x7004dc6180` |
| `nn::ssl` | 113 | `0x7005020390` | `0x7005028414` |
| `nn::diag` | 112 | `0x7004c14740` | `0x7004fc3300` |
| `nn::pctl` | 111 | `0x7004ff99c0` | `0x7004fffc70` |
| `nn::image` | 110 | `0x7004c4b260` | `0x7004c74250` |
| `nn::oe` | 110 | `0x7004ff60e0` | `0x7004ff97e0` |
| `nn::lmem` | 106 | `0x7004d0dae0` | `0x7004d101a0` |
| `nn::prepo` | 104 | `0x7005001d30` | `0x7005008780` |
| `nn::bcat` | 103 | `0x7004e57214` | `0x7004e5d7b0` |
| `nn::Result` nn | 94 | `0x7004d3f030` | `0x70051115a0` |
| Parcel | 92 | `0x7004d78900` | `0x7005042adc` |
| `nn::kpr` | 84 | `0x7005107e9c` | `0x7005149160` |
| `nn::htcs` | 83 | `0x7004fb32e0` | `0x7004fbff2c` |
| `nn::srepo` | 77 | `0x7005001ec8` | `0x700500a230` |
| `nn::nlibsdk` | 70 | `0x7004d1a7b0` | `0x7004d348bc` |
| `nn::nfp` | 70 | `0x7004fe29d0` | `0x7004fe7bb0` |
| `nn::ldn` | 67 | `0x70051492fc` | `0x700514aac0` |
| `SurfaceComposerClient` | 65 | `0x7004d9a938` | `0x7004d9c410` |
| `nn::ngc` | 63 | `0x7004fe7c60` | `0x700514eb70` |
| Region | 62 | `0x7004da014c` | `0x7004da21f0` |
| `nn::edid` | 58 | `0x7004c147a0` | `0x7004c16580` |
| `nn::htc` | 55 | `0x7004d0a760` | `0x7004d0c7c4` |
| `nn::nsd` | 55 | `0x7004ff35f0` | `0x7004ff83d0` |
| DNSSerializer | 53 | `0x7004d55a50` | `0x7004d58d74` |
| `nn::lm` | 47 | `0x7004c9c520` | `0x7004fc4050` |
| String8 | 47 | `0x7004da40cc` | `0x7004da5e88` |
| `nn::la` | 47 | `0x7004fc177c` | `0x7004fc2820` |
| `CommandListProcessor` | 42 | `0x7004e3bfd4` | `0x7004e3dfb0` |
| `nn::am` | 41 | `0x7004dc61c0` | `0x7004de0540` |
| `nn::hidconfig` | 39 | `0x70051131a0` | `0x7005114060` |
| `nn::hidbus` | 37 | `0x7005126fa0` | `0x7005129440` |
| `nn::fontll` | 36 | `0x7004f64140` | `0x7004f68360` |
| `nn::mem` | 35 | `0x7004d340e8` | `0x7004d37eb0` |
| `nn::nfc` | 35 | `0x7004fdfb90` | `0x7004fe2920` |
| `VectorImpl` | 33 | `0x7004da7004` | `0x7004da89a8` |
| `nn::profiler` | 33 | `0x700500a240` | `0x700500a434` |
| hid | 32 | `0x70051020d0` | `0x7005102790` |
| system | 32 | `0x70051154b0` | `0x7005115b70` |
| `nn::pl` | 30 | `0x7004fffea0` | `0x7005001750` |
| `nn::ntc` | 29 | `0x700502d960` | `0x7005034d40` |
| dsp | 28 | `0x7004e4f1a0` | `0x7004e51c60` |
| `nn::ro` | 27 | `0x7004d49f90` | `0x7004d4cb8c` |
| `ConsumerBase` | 27 | `0x7004d84ce0` | `0x7004d8d588` |
| `nn::capsrv` | 27 | `0x7004e5d7f0` | `0x7004e5fc60` |
| `nn::notification` | 27 | `0x7004ff20a0` | `0x7004ff3570` |
| jaimev2 | 26 | `0x7005134060` | `0x7005142490` |
| `SurfaceControl` | 25 | `0x7004d994bc` | `0x7004d99a60` |
| `GraphicBuffer` | 25 | `0x7004d9e35c` | `0x7004d9f084` |
| String16 | 25 | `0x7004da318c` | `0x7004da3f08` |
| `nn::grc` | 22 | `0x7004fb2400` | `0x7004fb31b0` |
| jaimev1 | 22 | `0x7005131b60` | `0x700513fd90` |
| BBinder | 21 | `0x7004d71e58` | `0x7004d7253c` |
| `nn::aoc` | 21 | `0x7004ddd600` | `0x7004dddcb0` |
| `ImageCodec2` | 18 | `0x70051390c8` | `0x700513e180` |
| `RefBase` | 17 | `0x7004da26f4` | `0x7004da2d14` |
| `ContextTraits` | 16 | `0x7004f5d970` | `0x7004f60030` |
| IInterface | 14 | `0x7004d73898` | `0x7004d946c4` |
| `BufferItem` | 14 | `0x7004d817ec` | `0x7004d84acc` |
| Thread | 14 | `0x7004da5ef4` | `0x7004da65c4` |
| android | 13 | `0x7004d784e0` | `0x7004da5e90` |
| Composer | 13 | `0x7004d9a004` | `0x7004d9a7c8` |
| `BpRefBase` | 12 | `0x7004d7254c` | `0x7004d72928` |
| Fence | 12 | `0x7004d9dc80` | `0x7004d9df90` |
| `IdString` | 11 | `0x7004cf1444` | `0x7004cf18b0` |
| `GraphicBufferMapper` | 11 | `0x7004d9fa38` | `0x7004d9fe88` |
| `nn::jit` | 11 | `0x7004fc00d0` | `0x7004fc1660` |
| nv | 11 | `0x7005052b80` | `0x70050f0b60` |
| `PulseSignal` | 11 | `0x7005143e60` | `0x70051458b8` |
| `TlsHeapCache` | 10 | `0x7004d2b16c` | `0x7004d2c37c` |
| IBinder | 10 | `0x7004d71e0c` | `0x7004d71e50` |
| `BpBinder` | 10 | `0x7004d7304c` | `0x7004d73560` |
| `BnMemoryHeap` | 10 | `0x7004d74f10` | `0x7004d750b4` |
| `GraphicBufferAlloc` | 10 | `0x7004d8d6c8` | `0x7004d8d99c` |
| `SortedVectorImpl` | 10 | `0x7004da705c` | `0x7004da8ee0` |
| detail | 9 | `0x7004c104f8` | `0x7004f5c970` |
| `nn::sm` | 9 | `0x7004d53e30` | `0x7004d545b0` |
| `BufferItemConsumer` | 9 | `0x7004d84af4` | `0x7004d85074` |
| Rect | 9 | `0x7004d9fec4` | `0x7004da0090` |
| `MemoryDealer` | 8 | `0x7004d77040` | `0x7004d773b4` |
| IPCThreadState | 8 | `0x7004d7f674` | `0x7004d7fdac` |
| IMemoryHeap | 7 | `0x7004d74c68` | `0x7004d74f0c` |
| IGraphicBufferAlloc | 7 | `0x7004d8dc04` | `0x7004d8ddc8` |
| ISurfaceComposer | 7 | `0x7004d90bb8` | `0x7004d90d7c` |
| ISurfaceComposerClient | 7 | `0x7004d94514` | `0x7004d946d8` |
| `GraphicBufferAllocator` | 7 | `0x7004d9eabc` | `0x7004d9f6bc` |
| weakref_type | 7 | `0x7004da2838` | `0x7004da2bd0` |
| `SharedBuffer` | 7 | `0x7004da2d1c` | `0x7004da3030` |
| `nn::cstd` | 6 | `0x7004c146a0` | `0x7004c14720` |
| `DisplayEDID` | 6 | `0x7004d9db64` | `0x7004d9dc30` |
| err | 6 | `0x7004f62730` | `0x7004f62960` |
| `HeartRateDriver` | 6 | `0x7005143138` | `0x7005143550` |
| `HeapCache` | 5 | `0x7004d752a4` | `0x7004d75718` |
| Blob | 5 | `0x7004d7b294` | `0x7004d7d048` |
| `ProcessState` | 5 | `0x7004d7d054` | `0x7004d7d57c` |
| Butterworth | 5 | `0x7005104930` | `0x70051062d0` |
| `XtsModeImpl` | 4 | `0x7004c136d8` | `0x7004c13bb0` |
| Domain | 4 | `0x7004d4d4e0` | `0x7004d4da90` |
| IMemory | 4 | `0x7004d73a28` | `0x7004d741c4` |
| `MemoryBase` | 4 | `0x7004d778b4` | `0x7004d77bd8` |
| `BnGraphicBufferConsumer` | 4 | `0x7004d81f44` | `0x7004d82584` |
| `BufferQueueCore` | 4 | `0x7004d87910` | `0x7004d88928` |
| `BnGraphicBufferProducer` | 4 | `0x7004d8e5f0` | `0x7004d8f1f0` |
| `BnSurfaceComposerClient` | 4 | `0x7004d946e0` | `0x7004d94eac` |
| `FrameStats` | 4 | `0x7004d9e1c4` | `0x7004d9e284` |
| `NativeHandle` | 4 | `0x7004da2604` | `0x7004da26d0` |
| `VibrationDecoder` | 4 | `0x70051070b4` | `0x7005107294` |
| `VibrationEncoder` | 4 | `0x70051072b0` | `0x70051076d0` |
| otete | 4 | `0x7005135ea0` | `0x7005138ff0` |
| strstream | 4 | `0x700520e9a0` | `0x700520eb30` |
| `ProxyConsumerListener` | 3 | `0x7004d850cc` | `0x7004d856a4` |
| Surface | 3 | `0x7004d96d3c` | `0x7004d97680` |
| `CbcMacImpl` | 2 | `0x7004c106b0` | `0x7004c10830` |
| `nn::detail` | 2 | `0x7004c9bc60` | `0x7004c9bcf0` |
| `nn::result` | 2 | `0x7004d49ef0` | `0x7004d49f30` |
| `BpMemory` | 2 | `0x7004d73b7c` | `0x7004d73c14` |
| `BnMemory` | 2 | `0x7004d7440c` | `0x7004d74504` |
| `BpMemoryHeap` | 2 | `0x7004d7450c` | `0x7004d745c0` |
| `BnServiceManager` | 2 | `0x7004d76490` | `0x7004d7669c` |
| Allocation | 2 | `0x7004d76ce8` | `0x7004d76d64` |
| HOSServiceManager | 2 | `0x7004d7eeb0` | `0x7004d7efc0` |
| `BnConsumerListener` | 2 | `0x7004d83d18` | `0x7004d83e40` |
| `BufferQueue` | 2 | `0x7004d85838` | `0x7004d85a94` |
| `BufferQueueConsumer` | 2 | `0x7004d86110` | `0x7004d87374` |
| `BnGraphicBufferAlloc` | 2 | `0x7004d8ddcc` | `0x7004d8df88` |
| `BnProducerListener` | 2 | `0x7004d907f8` | `0x7004d9085c` |
| `BnSurfaceComposer` | 2 | `0x7004d90d80` | `0x7004d91d38` |
| `ContextApiImpl` | 2 | `0x7004f60400` | `0x7004f60428` |
| `nn::pdm` | 2 | `0x7004fffcb0` | `0x7004fffda0` |
| `HeartRateCaptureState` | 2 | `0x7005143a90` | `0x7005143aac` |
| peak_detector | 2 | `0x7005143ad0` | `0x7005143ce0` |
| istrstream | 2 | `0x700520e618` | `0x700520e6d4` |
| ostrstream | 2 | `0x700520e7d0` | `0x700520e88c` |
| `FiberTaskCoordinatorBase` | 1 | `0x7004c8de40` | `0x7004c8de40` |
| `TaskCoordinatorBase` | 1 | `0x7004c8ed74` | `0x7004c8ed74` |
| `ExclusiveDirectory` | 1 | `0x7004cad6f0` | `0x7004cad6f0` |
| `nn::init` | 1 | `0x7004d0da50` | `0x7004d0da50` |
| `nn::dd` | 1 | `0x7004d3da80` | `0x7004d3da80` |
| `nn::rocrt` | 1 | `0x7004d4c040` | `0x7004d4c040` |
| IServiceManager | 1 | `0x7004d762cc` | `0x7004d762cc` |
| IGraphicBufferConsumer | 1 | `0x7004d8450c` | `0x7004d8450c` |
| `BufferQueueProducer` | 1 | `0x7004d8ba9c` | `0x7004d8ba9c` |
| IGraphicBufferProducer | 1 | `0x7004d8e428` | `0x7004d8e428` |
| `StreamSplitter` | 1 | `0x7004d96830` | `0x7004d96830` |
| util | 1 | `0x7004e57080` | `0x7004e57080` |
| `nn::http` | 1 | `0x7004fc0004` | `0x7004fc0004` |
| nerd_gillette_internal | 1 | `0x700512f850` | `0x700512f850` |
| plato | 1 | `0x7005135dc0` | `0x7005135dc0` |
| `MaximumForPeriodAndPhaseSearch` cos_fitting | 1 | `0x7005144d20` | `0x7005144d20` |
| void cos_fitting | 1 | `0x70051458d0` | `0x70051458d0` |

## Unnamed functions by shape

| Shape | Count | Meaning |
|---|---|---|
| unknown | 7701 | no simple shape; counted with its caller only |
| tailcall | 3049 | tail-calls another function |
| thunk | 750 | jumps through a function pointer |
| getter | 422 | reads a field and returns it |
| const | 255 | returns a constant |
| dispatch | 251 | calls through a table |
| trap | 224 | unreachable trap (an assert stub) |
| setter | 139 | writes a field |
| empty | 65 | returns immediately; an empty virtual hook |

The windows and counts for the whole module are on [Function census](Function-census).
