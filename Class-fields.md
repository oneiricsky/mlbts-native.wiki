_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Every class here is identified by its vtable; the rows are the offsets its own methods read and write through `this` (`x0`). Built by `tools/map_fields.py` from the generated C plus the function roles; offsets are 1.0.20.

> Offset is the this-relative byte offset. R/W says whether the field is read or written. Uses counts the accesses found. Users names up to two functions that touch it, in plain words, so a field can be recognised before its meaning is known. A `-` means only generic code uses it.

The vtable-to-class link is provisional: the index finds tables of function pointers, and some are dispatch tables for several classes, so a group whose slots read unrelated things is probably not a class. Very large groups (150+ fields) and groups with no clear shape are left out.

## Class list

| Vtable | Slots | Fields |
|---|---|---|
| `0x700218fe60` | 9 | 80 |
| `0x70022027d8` | 4 | 80 |
| `0x7002191390` | 11 | 77 |
| `0x7002257450` | 25 | 75 |
| `0x70021d38c0` | 20 | 72 |
| `0x70022b63f8` | 55 | 72 |
| `0x7002190070` | 9 | 70 |
| `0x700222a960` | 22 | 69 |
| `0x700222aa40` | 22 | 69 |
| `0x700222ab20` | 22 | 69 |
| `0x700222ac00` | 22 | 69 |
| `0x700222ace0` | 22 | 69 |
| `0x700222adc0` | 22 | 69 |
| `0x70021ec378` | 19 | 67 |
| `0x70021f32a0` | 20 | 67 |
| `0x7002202688` | 4 | 67 |
| `0x7002236f00` | 56 | 65 |
| `0x7002182b60` | 6 | 64 |
| `0x7002202898` | 4 | 64 |
| `0x70021e42e0` | 53 | 60 |
| `0x7002260a18` | 25 | 60 |
| `0x7002175c00` | 6 | 59 |
| `0x7002199010` | 12 | 59 |
| `0x700219f1c0` | 13 | 59 |
| `0x70021ec420` | 19 | 59 |
| `0x70021c4570` | 11 | 58 |
| `0x70021c04b8` | 11 | 57 |
| `0x70021cf9d8` | 56 | 57 |
| `0x70021e48c0` | 11 | 57 |
| `0x7002265410` | 21 | 57 |
| `0x7002179490` | 8 | 56 |
| `0x7002202838` | 4 | 56 |
| `0x70021baf18` | 11 | 55 |
| `0x70021a92c0` | 11 | 54 |
| `0x70021c9c28` | 11 | 53 |
| `0x70021cf0d0` | 53 | 53 |
| `0x70021eba38` | 19 | 53 |
| `0x7002252fa0` | 53 | 53 |
| `0x7002182be0` | 6 | 52 |
| `0x70021a1838` | 11 | 52 |
| `0x70021b8ec8` | 11 | 52 |
| `0x70021e2708` | 36 | 52 |
| `0x70021ec4c8` | 19 | 52 |
| `0x70021ec570` | 19 | 52 |
| `0x70021ec618` | 19 | 52 |
| `0x70021ec6c0` | 19 | 52 |
| `0x7002235720` | 8 | 52 |
| `0x7002238d30` | 53 | 52 |
| `0x70021cfc18` | 14 | 51 |
| `0x70021ec140` | 19 | 51 |
| `0x7002206498` | 28 | 50 |
| `0x7002251498` | 14 | 50 |
| `0x70022565c0` | 3 | 50 |
| `0x700574d758` | 22 | 50 |
| `0x70021829c0` | 18 | 49 |
| `0x7002182ba0` | 6 | 49 |
| `0x7002196a90` | 20 | 49 |
| `0x70021d0520` | 13 | 49 |
| `0x70021e46d0` | 11 | 49 |
| `0x70021f2a20` | 14 | 49 |
| `0x7002201890` | 4 | 49 |
| `0x70021884f8` | 53 | 48 |
| `0x70021ec098` | 19 | 48 |
| `0x7002182b20` | 6 | 47 |
| `0x70021dcbf0` | 15 | 47 |
| `0x70021dd0b0` | 15 | 47 |
| `0x70022011e8` | 8 | 47 |
| `0x7002256610` | 3 | 47 |
| `0x7002179ef0` | 8 | 46 |
| `0x7002176e88` | 8 | 45 |
| `0x7002178d58` | 9 | 45 |
| `0x70021900c8` | 9 | 45 |
| `0x70021a4528` | 11 | 45 |
| `0x70021ad718` | 11 | 45 |
| `0x70021cedf0` | 50 | 45 |
| `0x70021ec1e8` | 11 | 45 |
| `0x70021ec310` | 11 | 45 |
| `0x70022027a8` | 4 | 45 |
| `0x7002202d78` | 5 | 45 |
| `0x7002189760` | 11 | 44 |

The field table of each class follows.

<details>
<summary><code>0x700218fe60</code> · 9 slots · 80 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 5 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| 0x0 | 8 | w | 3 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| 0x8 | 8 | r | 2 | - |
| 0x8 | 8 | w | 1 | - |
| `0x10` | 8 | r | 3 | - |
| `0x10` | 8 | w | 4 | - |
| `0x18` | 1 | w | 2 | - |
| `0x20` | 8 | w | 1 | - |
| `0x28` | 4 | w | 2 | - |
| `0x6b0` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6c0` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6c8` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6d8` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6e0` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6f0` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x6f8` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x708` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x718` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x728` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x740` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x750` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x758` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x768` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x770` | 1 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |
| `0x780` | 8 | r | 1 | vtable slot 0 teardown of trees at `+0x848`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70022027d8</code> · 4 slots · 80 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 2 | - |
| 0x8 | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| 0x8 | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| 0xc | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| 0xc | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x10` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| `0x10` | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x14` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| `0x14` | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x18` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| `0x18` | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x1c` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298` and `f_7000a05914`<sup>[I]</sup> |
| `0x1c` | 4 | w | 5 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x40` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x50` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x60` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x70` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x10c` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x130` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x134` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x138` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x13c` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x140` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x144` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x154` | 4 | w | 2 | vtable slot 3: writes object via `f_7000a00ea8` and `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes object... |

</details>
<details>
<summary><code>0x7002191390</code> · 11 slots · 77 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 20 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup>; sets vtable from `+0x830` and releas... |
| 0x0 | 8 | w | 1 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup> |
| 0x4 | 4 | r | 4 | uses "y Kelsey - DATE: %02d/%02d/%02d "<sup>[C]</sup>; uses "y Kelsey - DATE: %02d/%02d/%02d "<sup>[C]</sup> |
| 0x8 | 4 | r | 2 | uses "y Kelsey - DATE: %02d/%02d/%02d "<sup>[C]</sup>; uses "y Kelsey - DATE: %02d/%02d/%02d "<sup>[C]</sup> |
| 0x8 | 8 | r | 4 | - |
| `0x10` | 8 | r | 4 | - |
| `0x18` | 8 | r | 5 | - |
| `0x24` | 4 | w | 1 | - |
| `0x28` | 8 | r | 1 | - |
| `0x28` | 8 | w | 2 | - |
| `0x2c` | 4 | r | 1 | - |
| `0x2c` | 4 | w | 1 | - |
| `0x30` | 4 | w | 1 | - |
| `0x38` | 8 | r | 2 | - |
| `0x38` | 8 | w | 1 | - |
| `0x48` | 8 | r | 1 | - |
| `0x48` | 8 | w | 1 | - |
| `0x58` | 8 | r | 1 | - |
| `0x58` | 8 | w | 1 | - |
| `0x90` | 8 | r | 6 | - |
| `0x98` | 2 | r | 1 | uses "y Kelsey - DATE: %02d/%02d/%02d "<sup>[C]</sup> |
| `0xe8` | 8 | r | 2 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup> |
| `0xe8` | 8 | w | 3 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup> |
| `0xf0` | 8 | r | 2 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup> |
| `0xf0` | 8 | w | 3 | sets vtable from `+0x830` and releases the `+0x230` subobject<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002257450</code> · 25 slots · 75 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | w | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| 0x0 | 4 | r | 1 | draws prop when dirty bit 4 of `+0xd0` is set<sup>[I]</sup> |
| 0x0 | 4 | w | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| 0x0 | 8 | r | 39 | - |
| 0x0 | 8 | w | 1 | destructor: frees `+0xd68` and calls `f_70012b8300`<sup>[I]</sup> |
| 0x8 | 1 | r | 1 | - |
| 0x8 | 4 | r | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x10` | 4 | r | 1 | destructor gated on state `+0x10` equal 2, releasing resources<sup>[I]</sup> |
| `0x10` | 4 | w | 6 | destructor gated on state `+0x10` equal 2, releasing resources<sup>[I]</sup>; destructor gated on state `+0x10`... |
| `0x18` | 8 | r | 12 | destructor gated on state `+0x10` equal 2, releasing resources<sup>[I]</sup>; draws prop when dirty bit 4 of... |
| `0x18` | 8 | w | 4 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x28` | 8 | w | 2 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup>; main prop render pass sub... |
| `0x30` | 8 | r | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x40` | 8 | w | 2 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x48` | 1 | r | 3 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"$(WORLD_PLATFORM)/Stadiums/Props/"`<sup>[C]</sup> |
| `0x48` | 2 | w | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x50` | 8 | r | 1 | uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x58` | 8 | r | 3 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"$(WORLD_PLATFORM)/Stadiums/Props/"`<sup>[C]</sup> |
| `0x60` | 4 | r | 1 | - |
| `0x68` | 1 | r | 2 | uses `"cap_lightstructure"`<sup>[C]</sup>; per-frame prop instance update: visibility check then `f_70019df5c0`... |
| `0x68` | 8 | r | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x68` | 8 | w | 2 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup>; main prop render pass sub... |
| `0x70` | 8 | r | 1 | main prop render pass submitting draw lists with skinning matrices<sup>[C]</sup> |
| `0x74` | 4 | r | 1 | - |
| `0x74` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021d38c0</code> · 20 slots · 72 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 14 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| 0x0 | 8 | w | 7 | constructs subobjects: installs three vtable pointers at +0/+8/`+0xa0`<sup>[I]</sup>; uses "Controller Select... |
| 0x8 | 4 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| 0x8 | 8 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| 0xc | 4 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x20` | 8 | w | 5 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x24` | 4 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x26` | 1 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x70` | 4 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x74` | 4 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x308` | 8 | r | 4 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x310` | 8 | r | 2 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x318` | 8 | r | 1 | uses "CURRENT SCORE"<sup>[C]</sup> |
| `0x320` | 8 | w | 1 | uses "Controller Select"<sup>[C]</sup> |
| `0x338` | 4 | r | 1 | - |
| `0x338` | 8 | w | 1 | uses "Controller Select"<sup>[C]</sup> |
| `0x340` | 4 | w | 1 | uses "Controller Select"<sup>[C]</sup> |
| `0x350` | 8 | r | 7 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x350` | 8 | w | 2 | uses "Controller Select"<sup>[C]</sup>; teardown clearing help override, lists and field `+0x378`<sup>[C]</sup> |
| `0x358` | 8 | r | 9 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x358` | 8 | w | 2 | uses "Controller Select"<sup>[C]</sup>; teardown clearing help override, lists and field `+0x378`<sup>[C]</sup> |
| `0x360` | 8 | r | 10 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x360` | 8 | w | 2 | uses "Controller Select"<sup>[C]</sup>; teardown clearing help override, lists and field `+0x378`<sup>[C]</sup> |
| `0x368` | 8 | r | 8 | uses "Controller Select"<sup>[C]</sup>; uses "Controller Select"<sup>[C]</sup> |
| `0x368` | 8 | w | 2 | uses "Controller Select"<sup>[C]</sup>; teardown clearing help override, lists and field `+0x378`<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70022b63f8</code> · 55 slots · 72 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 1 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup> |
| 0x0 | 4 | r | 20 | - |
| 0x0 | 8 | r | 23 | - |
| 0x1 | 1 | r | 1 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup> |
| 0x4 | 4 | r | 7 | virtual: stores `x21` at `+0x20`, calls `f_700176629c`, returns 1<sup>[I]</sup>; virtual: stores `x21` at `+0x20`, ca... |
| 0x4 | 4 | w | 1 | - |
| 0x8 | 4 | r | 37 | - |
| 0x8 | 4 | w | 1 | - |
| 0x8 | 8 | r | 35 | - |
| 0xb | 1 | r | 1 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup> |
| 0xc | 4 | r | 11 | - |
| 0xc | 4 | w | 35 | virtual: state from `+0x590`, calls `f_7001678648` and `f_700165b6d8`<sup>[I]</sup>; virtual: state from `+0x590`,... |
| `0x10` | 1 | r | 1 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup> |
| `0x10` | 4 | w | 10 | virtual: state from `+0x590`, calls `f_7001678648` and `f_700165b6d8`<sup>[I]</sup>; virtual: stores `x21` at `+0x20`... |
| `0x10` | 8 | r | 7 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup>; virtual update reading `+0x59`... |
| `0x11` | 1 | r | 1 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup> |
| `0x14` | 4 | r | 1 | - |
| `0x14` | 4 | w | 32 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup>; virtual: state from `+0x590`,... |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 4 | w | 19 | virtual: state from `+0x590`, calls `f_7001678648` and `f_700165b6d8`<sup>[I]</sup>; virtual: stores `x21` at `+0x20`... |
| `0x18` | 8 | r | 1 | virtual: stores `x21` at `+0x20`, calls `f_700176629c`, returns 1<sup>[I]</sup> |
| `0x20` | 4 | w | 6 | virtual: stores `x21` at `+0x20`, calls `f_700176629c`, returns 1<sup>[I]</sup>; virtual: stores `x21` at `+0x20`, ca... |
| `0x20` | 8 | r | 1 | - |
| `0x28` | 8 | r | 2 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup>; virtual update reading `+0x59`... |
| `0x30` | 4 | r | 2 | virtual update reading `+0x590`, checks `+0x38`, calls `f_7000d1cd78`<sup>[I]</sup>; virtual update reading `+0x59`... |

</details>
<details>
<summary><code>0x7002190070</code> · 9 slots · 70 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x28` | 8 | r | 8 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 3 sets state `+0xc4`=3 and... |
| `0xc4` | 4 | w | 4 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 4 sets state 1, clears +... |
| `0x318` | 8 | r | 2 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 3 sets state `+0xc4`=3 and... |
| `0x4d0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4d8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4e0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4e8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4f0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4f8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x500` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x508` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x50c` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x510` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x514` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x660` | 1 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x670` | 8 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x678` | 1 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x688` | 8 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x690` | 1 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x6a0` | 8 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x6a8` | 1 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x6b8` | 8 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x6e8` | 1 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |
| `0x6f8` | 8 | r | 1 | vtable slot 0: installs vtable from `+0x568`, inits fields<sup>[I]</sup> |

</details>
<details>
<summary><code>0x700222a960</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x700222aa40</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x700222ab20</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x700222ac00</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x700222ace0</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x700222adc0</code> · 22 slots · 69 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 2 | r | 1 | - |
| 0x0 | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| 0x0 | 4 | w | 3 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| 0x0 | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| 0x8 | 8 | r | 7 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 1 | vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x28` | 4 | w | 5 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x38` | 4 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup> |
| `0x44` | 4 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x44` | 4 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xa8` | 8 | r | 19 | clears errno, checks `+0xa8`->`+0x104`, tails `f_7001616d70`<sup>[C]</sup>; clears errno, checks `+0xa8`->`+0x104`, t... |
| `0xb0` | 8 | r | 16 | vtable slot 1: resets `+0x840` and the `+0xb0` state<sup>[I]</sup>; vtable slot 1: resets `+0x840` and the `+0xb0`... |
| `0xb0` | 8 | w | 2 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0xc0` | 8 | r | 2 | `OpenSSL` code<sup>[C]</sup>; vtable slot 13: clears `+0xa8`/`+0xfc` and drives `f_700160d750`<sup>[I]</sup> |
| `0x100` | 8 | r | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x100` | 8 | w | 3 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x118` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x120` | 8 | w | 1 | `OpenSSL` code<sup>[C]</sup> |
| `0x140` | 8 | r | 15 | `OpenSSL` code<sup>[C]</sup>; `OpenSSL` code<sup>[C]</sup> |
| `0x188` | 8 | r | 1 | `OpenSSL` code<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021ec378</code> · 19 slots · 67 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 19 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 1 | - |
| `0x28` | 4 | r | 1 | - |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 7 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0xb0` | 8 | w | 2 | - |
| `0xb8` | 8 | r | 1 | - |
| `0xc0` | 4 | w | 1 | - |
| `0xc4` | 4 | w | 1 | - |
| `0xc8` | 4 | r | 1 | - |
| `0xc8` | 4 | w | 1 | - |
| `0xcc` | 4 | w | 1 | - |
| `0xd0` | 4 | w | 1 | - |
| `0xd4` | 4 | w | 1 | - |
| `0xd8` | 4 | r | 1 | - |
| `0xd8` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021f32a0</code> · 20 slots · 67 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | w | 2 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup>; vtable slot 8: rebuilds array at +0x... |
| 0x0 | 8 | r | 7 | vtable slot 7: resets flag `+0x448` and initialises the tree at `+0x328`<sup>[I]</sup> |
| 0x0 | 8 | w | 1 | constructor: sets vtable pointers at `+0x0`/`+0x320` and calls `f_70018c34b`<sup>[I]</sup> |
| 0x8 | 4 | r | 7 | - |
| 0x8 | 4 | w | 1 | vtable slot 7: resets flag `+0x448` and initialises the tree at `+0x328`<sup>[I]</sup> |
| 0x8 | 8 | w | 2 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup>; vtable slot 8: rebuilds array at +0x... |
| `0x10` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x18` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x20` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x28` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x30` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x38` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x40` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x48` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x50` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x58` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x60` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x68` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x70` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x78` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x80` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x88` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x90` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0x98` | 8 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |
| `0xa0` | 4 | w | 1 | vtable slot 8: rebuilds array at `+0x3a0` sized by `+0x39c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002202688</code> · 4 slots · 67 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| 0x8 | 8 | r | 1 | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and f_7000<sup>[I]</sup> |
| 0x8 | 8 | w | 9 | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ff`<sup>[I]</sup>; vtable slot 3: serial... |
| `0x10` | 4 | r | 1 | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and f_7000<sup>[I]</sup> |
| `0x10` | 4 | w | 5 | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ff`<sup>[I]</sup>; vtable slot 3: serial... |
| `0x14` | 4 | r | 1 | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and f_7000<sup>[I]</sup> |
| `0x14` | 4 | w | 5 | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ff`<sup>[I]</sup>; vtable slot 3: serial... |
| `0x18` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x28` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x30` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x40` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x48` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x58` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x60` | 4 | r | 1 | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and f_7000<sup>[I]</sup> |
| `0x60` | 4 | w | 5 | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ff`<sup>[I]</sup>; vtable slot 3: serial... |
| `0x64` | 4 | r | 1 | vtable slot 2: deserialises object from `x1` via `f_700092ce50` and f_7000<sup>[I]</sup> |
| `0x64` | 4 | w | 5 | vtable slot 3: serialises object to `x1` via `f_700092ae20` and `f_700092ff`<sup>[I]</sup>; vtable slot 3: serial... |
| `0x108` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x118` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x120` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x130` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x138` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x148` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x150` | 1 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |
| `0x160` | 8 | r | 1 | vtable slot 0: installs vtable `+0x710` and tears down fields<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002236f00</code> · 56 slots · 65 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 32 | - |
| 0x0 | 8 | w | 1 | - |
| 0x8 | 4 | r | 2 | - |
| `0x10` | 8 | w | 1 | - |
| `0x20` | 2 | r | 16 | clears `+0x17c4` then updates and submits two sub-objects<sup>[I]</sup>; clears `+0x17c4` then updates and subm... |
| `0x20` | 2 | w | 6 | clears `+0x17c4` then updates and submits two sub-objects<sup>[I]</sup>; setter for the alive bit that update... |
| `0x22` | 1 | r | 2 | - |
| `0xc0` | 4 | r | 3 | - |
| `0xc4` | 4 | r | 2 | renders only when alive and `+0x17c4` is set<sup>[I]</sup> |
| `0xd0` | 8 | r | 10 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xd0` | 8 | w | 1 | - |
| `0xd8` | 8 | w | 1 | - |
| `0xe0` | 4 | w | 1 | - |
| `0xe8` | 1 | w | 1 | - |
| `0xf0` | 8 | w | 1 | - |
| `0xfc` | 4 | r | 1 | - |
| `0xfc` | 4 | w | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x104` | 4 | w | 1 | - |
| `0x170` | 4 | r | 1 | - |
| `0x170` | 4 | w | 2 | - |
| `0xb2c` | 4 | r | 1 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xc44` | 4 | r | 1 | - |
| `0xe4c` | 4 | r | 2 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xe4c` | 4 | w | 2 | publishes the draw when both low flag bits are set<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002182b60</code> · 6 slots · 64 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| 0x0 | 8 | w | 3 | destructor: installs vtable `+0xb60`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| 0x8 | 8 | r | 6 | destructor: installs vtable `+0xb60`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| 0x8 | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x60` | 4 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x64` | 4 | r | 6 | destructor: installs vtable `+0xb60`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| `0x64` | 4 | w | 3 | destructor: installs vtable `+0xb60`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x68` | 8 | r | 2 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x68` | 8 | w | 5 | destructor: installs vtable `+0xb60`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x70` | 4 | r | 2 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x70` | 4 | w | 2 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x74` | 4 | r | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x74` | 4 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x78` | 4 | r | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x78` | 4 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x7c` | 4 | r | 2 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x7c` | 4 | w | 2 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x140` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x190` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x1e0` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x230` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x280` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x2d0` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x320` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |
| `0x370` | 8 | w | 1 | allocates and copies a node object, stores it at `+0x68`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002202898</code> · 4 slots · 64 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 2 | - |
| 0x8 | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup> |
| 0x8 | 4 | w | 5 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| 0xc | 4 | r | 4 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup>; vtable slot 3: writes objec... |
| 0xc | 4 | w | 5 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x10` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup> |
| `0x10` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x14` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup> |
| `0x14` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x18` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup> |
| `0x18` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x1c` | 4 | r | 1 | vtable slot 2: reads object via `f_7000a01298`, calls `f_70014da760`<sup>[I]</sup> |
| `0x1c` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x20` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x24` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x28` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x2c` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x30` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x34` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x38` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x3c` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x40` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x44` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x48` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x4c` | 4 | w | 2 | vtable slot 3: writes object via `f_700092ae20` and `f_700092ffac`<sup>[I]</sup>; vtable slot 3: writes object... |

</details>
<details>
<summary><code>0x70021e42e0</code> · 53 slots · 60 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 1 | - |
| 0x0 | 4 | w | 1 | rebuilds an array from the `+0x20` count, calls `f_7000d55e08`<sup>[I]</sup> |
| 0x0 | 8 | r | 28 | jumps through a function pointer<sup>[I]</sup> |
| 0x8 | 8 | r | 6 | - |
| `0x10` | 8 | r | 10 | destructor: restores vtable `+0x2b0`, frees `+0x10` via `f_700178a5a4`<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | uses `"$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd"`<sup>[C]</sup> |
| `0x18` | 4 | w | 2 | - |
| `0x1c` | 4 | r | 2 | - |
| `0x20` | 8 | r | 18 | - |
| `0x20` | 8 | w | 1 | - |
| `0x23` | 1 | r | 1 | - |
| `0x23` | 1 | w | 1 | - |
| `0x24` | 4 | r | 1 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| `0x28` | 4 | r | 1 | - |
| `0x30` | 4 | w | 2 | - |
| `0x32` | 1 | r | 1 | - |
| `0x32` | 1 | w | 1 | - |
| `0x33` | 1 | w | 1 | - |
| `0x34` | 4 | r | 2 | - |
| `0x38` | 8 | r | 7 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x40` | 8 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x4c` | 4 | r | 2 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x50` | 1 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x58` | 1 | r | 14 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x60` | 8 | r | 12 | uses "Dialog Scene %d"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x7002260a18</code> · 25 slots · 60 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | w | 1 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup> |
| 0x0 | 4 | w | 1 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup> |
| 0x0 | 8 | r | 39 | - |
| 0x0 | 8 | w | 1 | sub-object destructor: destroys `+0xde0` and `+0xda0`, tail-calls base f_7<sup>[I]</sup> |
| 0x8 | 1 | r | 1 | - |
| `0x10` | 4 | w | 4 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x18` | 8 | r | 9 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x18` | 8 | w | 4 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x28` | 8 | w | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup>; large vtable slot-8 m... |
| `0x30` | 8 | r | 1 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup> |
| `0x40` | 8 | w | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup> |
| `0x48` | 1 | r | 3 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"$(WORLD_PLATFORM)/Stadiums/Props/"`<sup>[C]</sup> |
| `0x48` | 2 | w | 1 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup> |
| `0x50` | 8 | r | 1 | uses `"cap_lightstructure"`<sup>[C]</sup> |
| `0x58` | 8 | r | 3 | uses `"cap_lightstructure"`<sup>[C]</sup>; uses `"$(WORLD_PLATFORM)/Stadiums/Props/"`<sup>[C]</sup> |
| `0x60` | 4 | r | 1 | - |
| `0x68` | 1 | r | 2 | uses `"cap_lightstructure"`<sup>[C]</sup>; per-frame prop instance update: visibility check then `f_70019df5c0`... |
| `0x68` | 8 | w | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup>; large vtable slot-8 m... |
| `0x70` | 8 | r | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup>; large vtable slot-8 m... |
| `0x74` | 4 | r | 1 | - |
| `0x74` | 4 | w | 1 | - |
| `0x7c` | 1 | r | 3 | - |
| `0x7c` | 1 | w | 1 | - |
| `0x80` | 8 | w | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup>; large vtable slot-8 m... |
| `0x88` | 2 | w | 2 | large vtable slot-8 method: reads `+0xd90`, calls `f_7001a1df10`, allocate<sup>[I]</sup>; large vtable slot-8 m... |

</details>
<details>
<summary><code>0x7002175c00</code> · 6 slots · 59 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 2 | - |
| 0x0 | 8 | r | 1 | - |
| 0x0 | 8 | w | 1 | destructor: installs the `+0xea0+0x10` vtable and frees `+0x278`<sup>[I]</sup> |
| 0x8 | 8 | r | 2 | - |
| 0x8 | 8 | w | 4 | - |
| 0xe | 2 | r | 1 | - |
| `0x70` | 8 | w | 1 | - |
| `0x78` | 4 | w | 1 | - |
| `0x80` | 8 | w | 1 | - |
| `0x88` | 1 | w | 1 | - |
| `0x120` | 4 | r | 1 | - |
| `0x1f0` | 4 | r | 2 | - |
| `0x210` | 8 | r | 1 | - |
| `0x210` | 8 | w | 2 | - |
| `0x218` | 8 | r | 1 | - |
| `0x218` | 8 | w | 2 | - |
| `0x220` | 8 | r | 1 | - |
| `0x220` | 8 | w | 2 | - |
| `0x228` | 8 | r | 1 | - |
| `0x228` | 8 | w | 2 | - |
| `0x230` | 8 | r | 1 | - |
| `0x230` | 8 | w | 2 | - |
| `0x238` | 8 | r | 1 | - |
| `0x238` | 8 | w | 2 | - |
| `0x240` | 8 | r | 1 | - |

</details>
<details>
<summary><code>0x7002199010</code> · 12 slots · 59 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 2 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| 0x0 | 8 | w | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| 0x8 | 4 | w | 1 | uses "CNetSoloGame : Async match join progress - (%d) %s "<sup>[C]</sup> |
| 0x8 | 8 | r | 1 | - |
| `0x10` | 8 | r | 1 | - |
| `0x10` | 8 | w | 1 | - |
| `0x20` | 8 | w | 1 | - |
| `0x30` | 8 | w | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0xa8` | 8 | r | 1 | - |
| `0xc0` | 4 | w | 1 | slot 5: copies 16-byte key to `+0x330`, calls `f_700094311c`<sup>[I]</sup> |
| `0xc8` | 4 | w | 1 | slot 5: copies 16-byte key to `+0x330`, calls `f_700094311c`<sup>[I]</sup> |
| `0x168` | 8 | r | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x170` | 8 | w | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x180` | 8 | w | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x1d0` | 8 | r | 4 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup>; locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x1d0` | 8 | w | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x1d8` | 8 | r | 1 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x238` | 8 | r | 4 | - |
| `0x238` | 8 | w | 1 | - |
| `0x240` | 8 | r | 3 | locks `+0x10`, builds node via `f_700094fa90`<sup>[I]</sup> |
| `0x248` | 8 | r | 2 | - |
| `0x248` | 8 | w | 1 | - |
| `0x258` | 8 | w | 1 | - |
| `0x260` | 8 | w | 1 | - |
| `0x268` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x700219f1c0</code> · 13 slots · 59 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 30 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup>; uses "unhandled state"<sup>[C]</sup> |
| 0x0 | 8 | w | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| 0x8 | 1 | r | 2 | uses "unhandled state"<sup>[C]</sup>; uses "unhandled state"<sup>[C]</sup> |
| 0x8 | 4 | r | 7 | uses "unhandled state"<sup>[C]</sup>; uses "unhandled state"<sup>[C]</sup> |
| `0x38` | 8 | r | 2 | uses "CPluginAuth::SetState %s => %s "<sup>[C]</sup>; forwards object at `+0x38` to `f_7001536284`<sup>[I]</sup> |
| `0x40` | 8 | w | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0x48` | 8 | r | 11 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup>; uses "unhandled state"<sup>[C]</sup> |
| `0x50` | 4 | r | 10 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup>; sets vtable from `+0x8e8` and drives the... |
| `0x54` | 1 | r | 1 | uses "unhandled state"<sup>[C]</sup> |
| `0x58` | 4 | r | 5 | uses "unhandled state"<sup>[C]</sup>; uses "unhandled state"<sup>[C]</sup> |
| `0x5c` | 4 | r | 15 | uses "CPluginAuth::SetState %s => %s "<sup>[C]</sup>; uses "CPluginAuth::SetState %s => %s "<sup>[C]</sup> |
| `0x5c` | 4 | w | 9 | uses "CPluginAuth::SetState %s => %s "<sup>[C]</sup>; uses "CPluginAuth::SetState %s => %s "<sup>[C]</sup> |
| `0x60` | 8 | w | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0x68` | 1 | r | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0x78` | 4 | r | 1 | uses "unhandled state"<sup>[C]</sup> |
| `0x78` | 8 | r | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0x98` | 8 | r | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0xa0` | 1 | r | 2 | uses "unhandled state"<sup>[C]</sup>; uses "unhandled state"<sup>[C]</sup> |
| `0xa0` | 8 | w | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0xb0` | 8 | r | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0xb8` | 8 | w | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |
| `0xd0` | 8 | r | 1 | uses "unhandled state"<sup>[C]</sup> |
| `0x158` | 4 | r | 1 | uses "unhandled state"<sup>[C]</sup> |
| `0x158` | 4 | w | 4 | uses "unhandled state"<sup>[C]</sup>; uses "unhandled state"<sup>[C]</sup> |
| `0x160` | 1 | r | 1 | sets vtable from `+0x8e8` and drives the `+0xee0` object<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021ec420</code> · 19 slots · 59 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 20 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 1 | - |
| `0x28` | 8 | r | 5 | - |
| `0x38` | 8 | r | 4 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0xb0` | 8 | w | 2 | - |
| `0xb8` | 8 | r | 1 | - |
| `0xc8` | 4 | r | 1 | - |
| `0xd8` | 4 | r | 1 | - |
| `0xe8` | 4 | r | 1 | - |
| `0xf0` | 4 | w | 1 | - |
| `0xf4` | 4 | w | 1 | - |
| `0xf8` | 4 | w | 1 | - |
| `0xfc` | 4 | w | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021c4570</code> · 11 slots · 58 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 4 | w | 1 | erases an element, allocating an array with operator new[]<sup>[I]</sup> |
| `0xb8` | 8 | r | 1 | erases an element, allocating an array with operator new[]<sup>[I]</sup> |
| `0xb8` | 8 | w | 3 | erases an element, allocating an array with operator new[]<sup>[I]</sup>; erases an element, allocating an... |
| `0xc0` | 4 | w | 1 | erases an element, allocating an array with operator new[]<sup>[I]</sup> |
| `0xc8` | 1 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0xd8` | 8 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0xe0` | 8 | r | 2 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup>; destructor: frees the vector at... |
| `0xe8` | 8 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0xe8` | 8 | w | 2 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup>; erases the vector at `+0x150` and... |
| `0xf8` | 1 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x108` | 8 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x110` | 1 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x120` | 8 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x128` | 1 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x138` | 8 | r | 1 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup> |
| `0x140` | 1 | w | 1 | erases an element, allocating an array with operator new[]<sup>[I]</sup> |
| `0x141` | 1 | r | 1 | uses `"^c%d^"`<sup>[C]</sup> |
| `0x141` | 1 | w | 1 | erases an element, allocating an array with operator new[]<sup>[I]</sup> |
| `0x148` | 8 | w | 1 | erases the vector at `+0x150` and frees each element<sup>[I]</sup> |
| `0x150` | 8 | r | 1 | erases the vector at `+0x150` and frees each element<sup>[I]</sup> |
| `0x150` | 8 | w | 1 | erases the vector at `+0x150` and frees each element<sup>[I]</sup> |
| `0x158` | 8 | r | 2 | destructor: frees the vector at `+0x158`, tail-calls base dtor<sup>[I]</sup>; destructor: frees the vector at... |

</details>
<details>
<summary><code>0x70021c04b8</code> · 11 slots · 57 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 4 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0xa8` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0xb0` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0xc0` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0xc8` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0xd8` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0xe0` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0xf0` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0xf8` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x108` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x110` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x120` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x128` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x138` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x140` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x150` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x158` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x168` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x170` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x180` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |
| `0x188` | 1 | r | 2 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup>; destructor: checks flags `+0x2a8`... |
| `0x198` | 8 | r | 1 | destructor: checks flags `+0x2a8`/`+0x290`, frees, resets vtable<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021cf9d8</code> · 56 slots · 57 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 28 | clears `+0x17c4` then updates and submits two sub-objects<sup>[I]</sup>; clears `+0x17c4` then updates and subm... |
| 0x0 | 8 | w | 1 | zeroes `+0xe58`, `+0x10c0` and `+0x1678` fields then tail `f_70017550b4`<sup>[I]</sup> |
| 0x8 | 4 | r | 2 | - |
| `0x10` | 8 | w | 1 | zeroes `+0xe58`, `+0x10c0` and `+0x1678` fields then tail `f_70017550b4`<sup>[I]</sup> |
| `0x20` | 2 | r | 13 | clears `+0x17c4` then updates and submits two sub-objects<sup>[I]</sup>; clears `+0x17c4` then updates and subm... |
| `0x20` | 2 | w | 4 | clears `+0x17c4` then updates and submits two sub-objects<sup>[I]</sup>; setter for the alive bit that update... |
| `0x22` | 1 | r | 2 | - |
| `0xc0` | 4 | r | 2 | - |
| `0xd0` | 8 | r | 10 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xd8` | 8 | w | 1 | - |
| `0xe0` | 4 | w | 1 | - |
| `0xe8` | 1 | w | 1 | - |
| `0xf0` | 8 | w | 1 | - |
| `0xfc` | 4 | r | 1 | - |
| `0xfc` | 4 | w | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x104` | 4 | w | 1 | - |
| `0x170` | 4 | r | 1 | - |
| `0x170` | 4 | w | 2 | - |
| `0xb2c` | 4 | r | 1 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xc44` | 4 | r | 1 | - |
| `0xe4c` | 4 | r | 2 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xe4c` | 4 | w | 2 | publishes the draw when both low flag bits are set<sup>[I]</sup> |
| `0xe4d` | 1 | r | 1 | - |
| `0xe50` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021e48c0</code> · 11 slots · 57 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 3 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x0 | 1 | w | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x0 | 4 | r | 4 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x0 | 8 | r | 10 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x0 | 8 | w | 9 | uses "SetLineupCompareHighlights"<sup>[C]</sup> |
| 0x4 | 1 | r | 1 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x4 | 2 | r | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x8 | 2 | r | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0x8 | 4 | r | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| 0xc | 4 | r | 11 | uses "MOST VALUABLE PLAYER"<sup>[C]</sup>; uses "MOST VALUABLE PLAYER"<sup>[C]</sup> |
| `0x10` | 1 | r | 4 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x10` | 2 | r | 3 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x10` | 4 | r | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x10` | 8 | r | 3 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x14` | 1 | r | 1 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x18` | 1 | r | 1 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x20` | 8 | w | 8 | - |
| `0x2c` | 4 | r | 4 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x32` | 2 | r | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x47` | 1 | r | 1 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0x70` | 4 | r | 1 | uses "MOST VALUABLE PLAYER"<sup>[C]</sup> |
| `0x98` | 2 | r | 2 | uses "MOST VALUABLE PLAYER"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0xa0` | 1 | r | 1 | uses "MOST VALUABLE PLAYER"<sup>[C]</sup> |
| `0xb8` | 8 | r | 1 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |
| `0xff` | 1 | w | 2 | uses "REGULAR SEASON COMPARISON"<sup>[C]</sup>; uses "REGULAR SEASON COMPARISON"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x7002265410</code> · 21 slots · 57 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 2 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup>; uses "`SetDebug`: Set `%s` createLightingEnvi... |
| 0x0 | 8 | r | 20 | uses "One and two are %s and %s "<sup>[C]</sup>; draws a Texture when the `+0x70` flag bit 3 is set<sup>[C]</sup> |
| 0x0 | 8 | w | 1 | destructor: resets the vtable, clears state, tail `f_7001a2dfa0`<sup>[I]</sup> |
| 0x8 | 8 | w | 1 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0x48` | 1 | r | 2 | - |
| `0x70` | 1 | r | 5 | uses "One and two are %s and %s "<sup>[C]</sup>; uses "One and two are %s and %s "<sup>[C]</sup> |
| `0x70` | 4 | r | 3 | uses "One and two are %s and %s "<sup>[C]</sup>; uses "One and two are %s and %s "<sup>[C]</sup> |
| `0x71` | 1 | r | 1 | - |
| `0xb8` | 4 | r | 8 | uses "One and two are %s and %s "<sup>[C]</sup>; uses "One and two are %s and %s "<sup>[C]</sup> |
| `0xbc` | 4 | r | 2 | draws a Texture when the `+0x70` flag bit 3 is set<sup>[C]</sup>; updates SDFChalkline geometry when flag bit... |
| `0x180` | 8 | r | 1 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0x4a8` | 8 | r | 1 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0x5a8` | 8 | w | 1 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0x90c` | 4 | w | 1 | uses "One and two are %s and %s "<sup>[C]</sup> |
| `0xaa0` | 8 | r | 3 | uses "toplighting"<sup>[C]</sup>; uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0xb34` | 4 | w | 1 | uses "One and two are %s and %s "<sup>[C]</sup> |
| `0xd80` | 8 | r | 2 | - |
| `0xe98` | 8 | w | 1 | updates the phbase set at `+0xa230`, reading flag byte `+0x159`<sup>[C]</sup> |
| `0xea0` | 8 | w | 1 | updates the phbase set at `+0xa230`, reading flag byte `+0x159`<sup>[C]</sup> |
| `0xfe0` | 1 | r | 1 | uses "DebugSet %s Deresident lighting "<sup>[C]</sup> |
| `0xfe0` | 1 | w | 1 | uses "SetDebug: Set %s createLightingEnvironment "<sup>[C]</sup> |
| `0x1000` | 8 | r | 2 | uses "Set %s, Destroyed IDL Sample %s! "<sup>[C]</sup>; uses "Set %s, Destroyed IDL Sample %s! "<sup>[C]</sup> |
| `0x1000` | 8 | w | 1 | uses "Set %s, Destroyed IDL Sample %s! "<sup>[C]</sup> |
| `0x1008` | 8 | r | 1 | uses "Set %s, Destroyed IDL Sample %s! "<sup>[C]</sup> |
| `0x1008` | 8 | w | 1 | uses "Set %s, Destroyed IDL Sample %s! "<sup>[C]</sup> |

</details>
<details>
<summary><code>0x7002179490</code> · 8 slots · 56 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 1 | - |
| 0x0 | 8 | r | 10 | - |
| 0x0 | 8 | w | 2 | - |
| 0x4 | 4 | r | 1 | - |
| 0x8 | 8 | r | 31 | - |
| `0x10` | 1 | r | 2 | - |
| `0x10` | 8 | w | 2 | - |
| `0x18` | 1 | r | 3 | - |
| `0x18` | 4 | w | 3 | - |
| `0x19` | 1 | r | 3 | - |
| `0x19` | 1 | w | 3 | - |
| `0x1a` | 1 | r | 2 | - |
| `0x1a` | 1 | w | 1 | - |
| `0x1b` | 1 | r | 1 | - |
| `0x1b` | 1 | w | 2 | - |
| `0x1c` | 1 | r | 1 | - |
| `0x1d` | 1 | r | 1 | - |
| `0x1d` | 1 | w | 1 | - |
| `0x1e` | 1 | r | 1 | - |
| `0x1e` | 1 | w | 2 | - |
| `0x20` | 4 | r | 1 | - |
| `0x20` | 4 | w | 2 | - |
| `0x20` | 8 | r | 1 | - |
| `0x20` | 8 | w | 3 | - |
| `0x24` | 4 | r | 1 | - |

</details>
<details>
<summary><code>0x7002202838</code> · 4 slots · 56 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| 0x8 | 1 | r | 5 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup>; vtable slot 2: reads... |
| 0x8 | 1 | w | 1 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup> |
| `0x10` | 8 | r | 2 | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10`<sup>[I]</sup>; vtable slot 3: writes object... |
| `0x10` | 8 | w | 1 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup> |
| `0x18` | 8 | r | 4 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup>; vtable slot 2: reads... |
| `0x20` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x30` | 8 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x38` | 4 | r | 1 | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10`<sup>[I]</sup> |
| `0x38` | 4 | w | 5 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup>; vtable slot 3: writes object vi... |
| `0x3c` | 4 | r | 1 | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10`<sup>[I]</sup> |
| `0x3c` | 4 | w | 5 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup>; vtable slot 3: writes object vi... |
| `0x40` | 4 | r | 1 | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10`<sup>[I]</sup> |
| `0x40` | 4 | w | 5 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup>; vtable slot 3: writes object vi... |
| `0x44` | 4 | r | 1 | vtable slot 2: reads object, tests bit in `+0x8` and value `+0x10`<sup>[I]</sup> |
| `0x44` | 4 | w | 5 | vtable slot 3: writes object via `f_700092bc8c`, clears `+0x350`<sup>[I]</sup>; vtable slot 3: writes object vi... |
| `0x80` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x90` | 8 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0xb0` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0xc0` | 8 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x110` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x120` | 8 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x128` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x138` | 8 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |
| `0x148` | 1 | r | 1 | destructor slot 0: vtable `+0x748`, frees member `+0x368`, calls `f_7001541`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021baf18</code> · 11 slots · 55 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 6 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup>; constructs the widget with v... |
| 0x0 | 8 | w | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x28` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x30` | 8 | r | 2 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup>; constructs the widget with v... |
| `0x40` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x58` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x68` | 1 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x78` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x88` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 8 | r | 1 | - |
| `0x98` | 8 | w | 1 | - |
| `0xa0` | 8 | r | 2 | - |
| `0xa0` | 8 | w | 1 | - |
| `0xa8` | 8 | r | 1 | - |
| `0xb0` | 4 | r | 2 | - |
| `0x110` | 4 | r | 2 | - |
| `0x110` | 4 | w | 1 | - |
| `0x114` | 4 | r | 1 | - |
| `0x114` | 4 | w | 1 | - |
| `0x118` | 1 | r | 1 | - |
| `0x119` | 1 | r | 1 | - |
| `0x11a` | 1 | r | 1 | - |
| `0x11b` | 1 | w | 1 | - |

</details>
<details>
<summary><code>0x70021a92c0</code> · 11 slots · 54 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| 0x0 | 8 | r | 5 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup>; virtual method: reads `+0x90`, calls f_700... |
| 0x0 | 8 | w | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x28` | 8 | r | 4 | uses `"icon_theshow_logo"`<sup>[C]</sup>; uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x40` | 4 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x60` | 1 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x70` | 8 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x85` | 1 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0xb0` | 8 | w | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xb8` | 1 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xc8` | 8 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xd0` | 1 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xe0` | 8 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xe8` | 1 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0xf8` | 8 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x100` | 1 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x110` | 8 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x118` | 1 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x128` | 8 | r | 1 | destructor: vtable `+0xea0`, unlinks via `f_7000ad6c14`<sup>[I]</sup> |
| `0x130` | 4 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x130` | 8 | w | 1 | - |
| `0x138` | 4 | r | 1 | uses `"icon_theshow_logo"`<sup>[C]</sup> |
| `0x138` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021c9c28</code> · 11 slots · 53 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 6 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup>; constructs the widget with v... |
| 0x0 | 8 | w | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x28` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x30` | 8 | r | 2 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup>; constructs the widget with v... |
| `0x40` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x58` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x68` | 1 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x78` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x88` | 8 | r | 1 | constructs the widget with vtable from `+0xa28` and subtree `+0x20`<sup>[I]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 1 | r | 2 | uses "Contract Status View Data"<sup>[C]</sup>; teardown: resets fields when arg non-negative, tail f_70007... |
| `0x98` | 1 | w | 2 | uses "Contract Status View Data"<sup>[C]</sup>; teardown: resets fields when arg non-negative, tail f_70007... |
| `0x9c` | 4 | r | 2 | - |
| `0x9c` | 4 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xa0` | 1 | r | 5 | - |
| `0xa0` | 1 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xa8` | 8 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xb0` | 8 | r | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xb0` | 8 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | uses "Contract Status View Data"<sup>[C]</sup>; uses "Contract Status View Data"<sup>[C]</sup> |
| `0xb8` | 8 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xc0` | 8 | r | 2 | uses "Contract Status View Data"<sup>[C]</sup>; uses "Contract Status View Data"<sup>[C]</sup> |
| `0xc0` | 8 | w | 1 | uses "Contract Status View Data"<sup>[C]</sup> |
| `0xc8` | 8 | r | 2 | uses "Contract Status View Data"<sup>[C]</sup>; uses "Contract Status View Data"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021cf0d0</code> · 53 slots · 53 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 1 | - |
| 0x0 | 4 | w | 1 | rebuilds an array from the `+0x20` count, calls `f_7000d55e08`<sup>[I]</sup> |
| 0x0 | 8 | r | 21 | jumps through a function pointer<sup>[I]</sup> |
| 0x8 | 8 | r | 4 | - |
| `0x10` | 8 | r | 8 | destructor: restores vtable `+0x2b0`, frees `+0x10` via `f_700178a5a4`<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | uses `"$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd"`<sup>[C]</sup> |
| `0x20` | 8 | r | 18 | - |
| `0x20` | 8 | w | 1 | - |
| `0x24` | 4 | r | 1 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| `0x28` | 4 | r | 1 | - |
| `0x32` | 1 | r | 1 | - |
| `0x32` | 1 | w | 1 | - |
| `0x33` | 1 | w | 1 | - |
| `0x38` | 4 | w | 2 | - |
| `0x38` | 8 | r | 7 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x40` | 8 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x4c` | 4 | r | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x50` | 1 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x58` | 1 | r | 14 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x60` | 8 | r | 12 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x68` | 1 | r | 2 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x70` | 1 | r | 1 | - |
| `0x70` | 8 | r | 1 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x78` | 4 | r | 2 | - |
| `0x78` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021eba38</code> · 19 slots · 53 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 13 | - |
| 0x8 | 8 | r | 2 | - |
| `0x10` | 8 | r | 2 | - |
| `0x38` | 8 | r | 3 | - |
| `0x38` | 8 | w | 1 | - |
| `0x40` | 8 | r | 1 | - |
| `0x5c` | 2 | r | 1 | - |
| `0x5e` | 1 | r | 1 | - |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 1 | - |
| `0xb0` | 8 | w | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 8 | r | 1 | - |
| `0x10c` | 4 | w | 1 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x110` | 4 | r | 1 | - |
| `0x110` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x110` | 8 | r | 1 | - |
| `0x114` | 4 | r | 1 | - |
| `0x114` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002252fa0</code> · 53 slots · 53 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 1 | - |
| 0x0 | 4 | w | 1 | rebuilds an array from the `+0x20` count, calls `f_7000d55e08`<sup>[I]</sup> |
| 0x0 | 8 | r | 21 | jumps through a function pointer<sup>[I]</sup> |
| 0x8 | 8 | r | 4 | - |
| `0x10` | 8 | r | 8 | destructor: restores vtable `+0x2b0`, frees `+0x10` via `f_700178a5a4`<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | uses `"$(PLATFORM)/PRESENTATION/DialogSceneGame.dsd"`<sup>[C]</sup> |
| `0x20` | 8 | r | 18 | - |
| `0x20` | 8 | w | 1 | - |
| `0x24` | 4 | r | 1 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| `0x28` | 4 | r | 1 | - |
| `0x32` | 1 | r | 1 | - |
| `0x32` | 1 | w | 1 | - |
| `0x33` | 1 | w | 1 | - |
| `0x38` | 4 | w | 2 | - |
| `0x38` | 8 | r | 7 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x40` | 8 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x4c` | 4 | r | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x50` | 1 | w | 2 | uses `"calendar_date"`<sup>[C]</sup>; uses "RTTSQuestStart"<sup>[C]</sup> |
| `0x58` | 1 | r | 14 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x60` | 8 | r | 12 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x68` | 1 | r | 2 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x70` | 1 | r | 1 | - |
| `0x70` | 8 | r | 1 | uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x78` | 4 | r | 2 | - |
| `0x78` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x7002182be0</code> · 6 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 3 | destructor: installs vtable `+0xb70`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| 0x8 | 8 | r | 6 | destructor: installs vtable `+0xb70`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| 0x8 | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x60` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x64` | 4 | r | 6 | destructor: installs vtable `+0xb70`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| `0x64` | 4 | w | 3 | destructor: installs vtable `+0xb70`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x68` | 8 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x68` | 8 | w | 4 | destructor: installs vtable `+0xb70`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x70` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x70` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x138` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x1a0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x208` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x270` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x2d8` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x340` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x3a8` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x410` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x478` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021a1838</code> · 11 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | installs vtable `+0x5e0`, uses `+0x628`, calls `f_7000a981d0`<sup>[I]</sup> |
| 0x4 | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x70` | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 4 | r | 2 | uses `"pitches.pitch.vcount"`<sup>[C]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0xa0` | 8 | r | 12 | uses `"pitches.pitch.vcount"`<sup>[C]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0xa2` | 1 | r | 11 | uses `"pitches.pitch.vcount"`<sup>[C]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x450` | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x454` | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x458` | 1 | r | 2 | installs vtable `+0x5e0`, uses `+0x628`, calls `f_7000a981d0`<sup>[I]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x460` | 8 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x468` | 8 | r | 1 | installs vtable `+0x5e0`, uses `+0x628`, calls `f_7000a981d0`<sup>[I]</sup> |
| `0x470` | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x574` | 1 | r | 5 | uses `"pitches.pitch.vcount"`<sup>[C]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x578` | 8 | w | 1 | - |
| `0x580` | 8 | w | 1 | - |
| `0x588` | 8 | w | 1 | - |
| `0x590` | 8 | w | 1 | - |
| `0x598` | 4 | w | 1 | - |
| `0x59c` | 1 | r | 2 | uses `"pitches.pitch.vcount"`<sup>[C]</sup>; uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x59c` | 1 | w | 1 | - |
| `0x5a0` | 4 | r | 1 | uses `"pitches.pitch.vcount"`<sup>[C]</sup> |
| `0x5a0` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021b8ec8</code> · 11 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 4 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 1 | r | 14 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup>; vtable slot 8 large updater: 943 m... |
| `0x99` | 1 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0x9a` | 2 | r | 2 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup>; vtable slot 8 large updater: 943 m... |
| `0xcc` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xce` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xd0` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xd2` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xd4` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xd8` | 4 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0xdc` | 4 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0x104` | 2 | r | 1 | vtable slot 8 large updater: 943 more ops over attributes<sup>[I]</sup> |
| `0x120` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x128` | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x138` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x140` | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x150` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x158` | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x168` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x170` | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x180` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x188` | 8 | w | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |
| `0x198` | 8 | r | 1 | vtable slot 0: stores `[x8+0xab8]` subobject, frees `[x0+0x2b8]`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021e2708</code> · 36 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 22 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| 0x8 | 4 | r | 2 | per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup>; per-frame update: advances float... |
| 0x8 | 4 | w | 3 | uses "We're trying to crash 1."<sup>[C]</sup>; per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup> |
| 0x8 | 8 | r | 1 | uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x10` | 8 | r | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x14` | 1 | r | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x15` | 1 | r | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x16` | 1 | r | 3 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x17` | 1 | r | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x18` | 4 | r | 23 | uses "We're trying to crash 1."<sup>[C]</sup>; per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup> |
| `0x18` | 8 | w | 6 | uses "GAME_STATE_BATTER_UP: state = NONE"<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x1c` | 4 | r | 26 | per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup>; per-frame update: advances float... |
| `0x1c` | 4 | w | 12 | per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup>; per-frame update: advances float... |
| `0x20` | 4 | r | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x20` | 4 | w | 2 | uses "GAME_STATE_BATTER_UP: state = NONE"<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x21` | 1 | w | 1 | uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x24` | 1 | r | 7 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x24` | 1 | w | 2 | uses "GAME_STATE_BATTER_UP: state = NONE"<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x25` | 1 | w | 2 | per-frame update: advances float timer `+0x8` then resets it<sup>[I]</sup>; per-frame update: advances float... |
| `0x26` | 1 | w | 2 | uses "We're trying to crash 1."<sup>[C]</sup>; uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x28` | 1 | r | 1 | - |
| `0x28` | 1 | w | 1 | uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x29` | 1 | r | 1 | uses "We're trying to crash 1."<sup>[C]</sup> |
| `0x29` | 1 | w | 2 | uses "GAME_STATE_BATTER_UP: state = NONE"<sup>[C]</sup>; uses "GAME_STATE_BATTER_UP: state = NONE"<sup>[C]</sup> |
| `0x2b` | 1 | r | 1 | uses "We're trying to crash 1."<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021ec4c8</code> · 19 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 24 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x28` | 8 | r | 3 | - |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0xc8` | 4 | r | 1 | - |
| `0xd8` | 4 | r | 1 | - |
| `0xe8` | 4 | r | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021ec570</code> · 19 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 24 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x28` | 8 | r | 6 | - |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0xc8` | 4 | r | 2 | - |
| `0xd8` | 4 | r | 2 | - |
| `0xe8` | 4 | r | 2 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021ec618</code> · 19 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 24 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x28` | 8 | r | 6 | - |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0xc8` | 4 | r | 2 | - |
| `0xd8` | 4 | r | 2 | - |
| `0xe8` | 4 | r | 2 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021ec6c0</code> · 19 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 24 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x28` | 8 | r | 12 | - |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0xc8` | 4 | r | 4 | - |
| `0xd8` | 4 | r | 4 | - |
| `0xe8` | 4 | r | 4 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002235720</code> · 8 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 4 | - |
| 0x8 | 4 | r | 1 | - |
| 0x8 | 4 | w | 1 | - |
| `0x10` | 4 | r | 4 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x10` | 4 | w | 1 | - |
| `0x24` | 4 | r | 1 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x30` | 4 | w | 1 | - |
| `0x34` | 4 | w | 1 | - |
| `0x38` | 4 | w | 1 | - |
| `0x110` | 4 | r | 6 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x110` | 4 | w | 1 | - |
| `0x114` | 4 | r | 4 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x114` | 4 | w | 1 | - |
| `0x118` | 4 | r | 2 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x120` | 8 | r | 1 | - |
| `0x128` | 4 | r | 1 | - |
| `0x144` | 4 | r | 2 | - |
| `0x148` | 4 | r | 2 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |
| `0x14c` | 4 | r | 1 | - |
| `0x154` | 1 | r | 1 | - |
| `0x164` | 4 | r | 1 | - |
| `0x168` | 4 | r | 1 | - |
| `0x16c` | 4 | r | 1 | - |
| `0x174` | 4 | r | 7 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup>; vtable slot 2: sin/acos maths then frees its... |
| `0x174` | 4 | w | 6 | vtable slot 2: sin/acos maths then frees itself<sup>[C]</sup> |

</details>
<details>
<summary><code>0x7002238d30</code> · 53 slots · 52 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 8 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup>; uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| 0x0 | 8 | w | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x10` | 8 | r | 5 | - |
| `0x20` | 8 | r | 11 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x20` | 8 | w | 1 | - |
| `0x24` | 4 | r | 1 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| `0x32` | 1 | r | 1 | - |
| `0x32` | 1 | w | 3 | uses "TsunamiEpisodePlayed"<sup>[C]</sup>; uses "TsunamiEpisodePlayed"<sup>[C]</sup> |
| `0x32` | 2 | r | 1 | uses "TsunamiEpisodePlayed"<sup>[C]</sup> |
| `0x33` | 1 | w | 2 | uses "TsunamiEpisodePlayed"<sup>[C]</sup> |
| `0x38` | 8 | r | 6 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x40` | 8 | w | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x4c` | 4 | r | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x50` | 1 | w | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x58` | 1 | r | 4 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x58` | 2 | w | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x60` | 8 | r | 3 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x60` | 8 | w | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x68` | 1 | r | 4 | uses "Dialog Scene %d"<sup>[C]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x68` | 2 | w | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x69` | 1 | r | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |
| `0x70` | 1 | r | 1 | - |
| `0x70` | 8 | r | 3 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup>; uses "Dialog Scene %d"<sup>[C]</sup> |
| `0x70` | 8 | w | 1 | destructor clearing the `+0x480` handle, calls `f_700147f09c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021cfc18</code> · 14 slots · 51 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 7 | - |
| 0x0 | 8 | w | 1 | initialiser: sets `+0x0` from `+0xc08`, `f_7000d4c940`, zeroes `+0x818`<sup>[I]</sup> |
| `0x18` | 4 | r | 2 | - |
| `0x18` | 4 | w | 1 | - |
| `0x20` | 4 | r | 1 | - |
| `0x24` | 4 | w | 1 | - |
| `0x30` | 8 | r | 4 | - |
| `0x120` | 1 | r | 1 | - |
| `0x120` | 4 | r | 3 | - |
| `0x120` | 8 | r | 3 | - |
| `0x128` | 1 | r | 1 | - |
| `0x128` | 1 | w | 2 | - |
| `0x130` | 2 | r | 5 | - |
| `0x134` | 4 | w | 1 | - |
| `0x135` | 1 | r | 1 | - |
| `0x136` | 1 | w | 3 | - |
| `0x137` | 1 | r | 4 | - |
| `0x138` | 8 | w | 1 | - |
| `0x140` | 4 | w | 1 | - |
| `0x144` | 1 | r | 1 | - |
| `0x144` | 1 | w | 1 | - |
| `0x145` | 1 | w | 1 | - |
| `0x158` | 8 | w | 2 | - |
| `0x160` | 1 | r | 2 | reads `+0x160` and returns it<sup>[I]</sup> |
| `0x160` | 8 | w | 1 | - |

</details>
<details>
<summary><code>0x70021ec140</code> · 19 slots · 51 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 35 | - |
| 0x0 | 8 | w | 1 | - |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x38` | 8 | r | 3 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0x40` | 8 | r | 1 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 2 | - |
| `0x58` | 1 | w | 1 | - |
| `0x59` | 1 | r | 1 | - |
| `0x59` | 1 | w | 1 | - |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0xf0` | 4 | r | 1 | - |
| `0xf4` | 4 | r | 1 | - |
| `0xf8` | 4 | r | 1 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 1 | - |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 1 | - |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x7002206498</code> · 28 slots · 50 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| 0x0 | 8 | r | 10 | returns field from `+0x108+0xe0`, reads `+0x88`, flag at `+0xa0`<sup>[I]</sup>; locks mutex, issues request via f... |
| 0x0 | 8 | w | 3 | logs Http Result and advances request state via `f_7001519960`<sup>[C]</sup>; polls sockets with select, proc... |
| 0x8 | 8 | r | 6 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup>; polls sockets with select, p... |
| 0x8 | 8 | w | 1 | - |
| `0x10` | 4 | r | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x10` | 8 | r | 1 | returns field from `+0x108+0xe0`, reads `+0x88`, flag at `+0xa0`<sup>[I]</sup> |
| `0x10` | 8 | w | 2 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x18` | 4 | w | 2 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup>; polls sockets with select, p... |
| `0x20` | 8 | r | 3 | locks, reads `LD64[x20+0xe0]`, logs Http Result<sup>[C]</sup>; tests `LD64[x9+0xd8]`, logs Http Result under lo... |
| `0x28` | 8 | r | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x28` | 8 | w | 1 | - |
| `0x34` | 4 | w | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x38` | 1 | w | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x38` | 8 | w | 2 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup>; polls sockets with select, p... |
| `0x40` | 8 | w | 1 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup> |
| `0x48` | 8 | r | 2 | polls sockets with select, processes results, tail `f_700151a1c4`<sup>[C]</sup>; polls sockets with select, p... |
| `0x58` | 8 | w | 1 | locks mutex, issues request via `f_7001517c80`, stores span at `+0x68`<sup>[I]</sup> |
| `0x88` | 4 | r | 1 | reads `+0x88` and returns it<sup>[I]</sup> |
| `0x8c` | 1 | r | 1 | reads `+0x8c` and returns it<sup>[I]</sup> |
| `0x8c` | 1 | w | 1 | writes `+0x8c`<sup>[I]</sup> |
| `0x8d` | 1 | r | 1 | reads `+0x8d` and returns it<sup>[I]</sup> |
| `0x8d` | 1 | w | 1 | writes `+0x8d`<sup>[I]</sup> |
| `0x8e` | 1 | r | 1 | reads `+0x8e` and returns it<sup>[I]</sup> |
| `0x8e` | 1 | w | 1 | writes `+0x8e`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002251498</code> · 14 slots · 50 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 2 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; builds formatted text with `sp`... |
| 0x0 | 8 | r | 1 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup> |
| 0x0 | 8 | w | 1 | writes `+0x0`<sup>[I]</sup> |
| 0x8 | 1 | r | 1 | - |
| 0x8 | 1 | w | 1 | writes `+0x8`<sup>[I]</sup> |
| 0x8 | 4 | r | 9 | uses "Deep Fly Ball"<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| 0x8 | 8 | r | 1 | - |
| 0x8 | 8 | w | 1 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup> |
| 0xc | 4 | r | 1 | uses "Deep Fly Ball"<sup>[C]</sup> |
| 0xc | 4 | w | 1 | uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x10` | 4 | r | 4 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; builds formatted text with `sp`... |
| `0x10` | 4 | w | 1 | uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x14` | 4 | r | 3 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x14` | 4 | w | 2 | uses "Deep Fly Ball"<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x18` | 4 | r | 1 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup> |
| `0x18` | 4 | w | 2 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x4e` | 2 | r | 1 | uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x6d8` | 4 | r | 1 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup> |
| `0x918` | 8 | r | 24 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; builds formatted text with `sp`... |
| `0x920` | 8 | r | 1 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup> |
| `0x178c` | 4 | r | 1 | uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x178c` | 4 | w | 2 | uses "Deep Fly Ball"<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x1790` | 4 | r | 3 | uses "Deep Fly Ball"<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x1790` | 4 | w | 3 | uses "Deep Fly Ball"<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |
| `0x1794` | 4 | r | 3 | builds formatted text with sprintf in a loop, refreshes labels<sup>[C]</sup>; uses "Deep Fly Ball"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70022565c0</code> · 3 slots · 50 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x250` | 8 | r | 1 | reads `+0x250` and returns it<sup>[I]</sup> |
| `0x258` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x260` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x278` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x280` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x290` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x298` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2a8` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2b0` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2c8` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2d0` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2e0` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2e8` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x2f8` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x300` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x318` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x320` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x330` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x338` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x348` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x350` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x368` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x370` | 8 | w | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |
| `0x380` | 8 | r | 1 | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x700574d758</code> · 22 slots · 50 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 36 | - |
| 0x0 | 8 | w | 1 | - |
| 0x4 | 4 | r | 1 | - |
| `0x4c` | 4 | w | 1 | - |
| `0xd0` | 8 | r | 13 | - |
| `0xed8` | 4 | r | 1 | - |
| `0xed8` | 4 | w | 1 | - |
| `0xed8` | 8 | w | 1 | - |
| `0xedc` | 4 | r | 1 | - |
| `0xedc` | 4 | w | 1 | - |
| `0xee0` | 4 | r | 2 | - |
| `0xee0` | 4 | w | 1 | - |
| `0xee0` | 8 | w | 1 | - |
| `0xee4` | 4 | r | 1 | - |
| `0xee4` | 4 | w | 1 | - |
| `0xee8` | 8 | r | 1 | - |
| `0xee8` | 8 | w | 1 | - |
| `0xef0` | 4 | w | 1 | - |
| `0xef0` | 8 | w | 1 | - |
| `0xef4` | 4 | w | 1 | - |
| `0xef8` | 4 | w | 1 | - |
| `0xef8` | 8 | w | 1 | - |
| `0xefc` | 4 | w | 1 | - |
| `0xf00` | 4 | r | 1 | - |
| `0xf00` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021829c0</code> · 18 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 9 | uses "Element nesting is too deep."<sup>[C]</sup>; uses "Element nesting is too deep."<sup>[C]</sup> |
| 0x0 | 8 | w | 2 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup>; destructor walks children,... |
| 0x8 | 8 | r | 6 | uses "Element nesting is too deep."<sup>[C]</sup>; uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x10` | 8 | r | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x20` | 8 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x28` | 8 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x38` | 8 | r | 2 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x40` | 8 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x48` | 8 | r | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x50` | 8 | r | 3 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup>; destructor walks children,... |
| `0x68` | 4 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x6c` | 4 | r | 1 | uses "Element nesting is too deep."<sup>[C]</sup> |
| `0x6c` | 4 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x78` | 4 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x79` | 1 | r | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x80` | 8 | r | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x90` | 4 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x98` | 8 | r | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0x98` | 8 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0xa4` | 4 | w | 1 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup> |
| `0xa8` | 8 | r | 2 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup>; destructor walks children,... |
| `0x104` | 4 | r | 2 | destructor walks children, frees them, clears vtable from `+0xb50`<sup>[I]</sup>; destructor walks children,... |

</details>
<details>
<summary><code>0x7002182ba0</code> · 6 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 3 | destructor: installs vtable `+0xb68`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| 0x8 | 8 | r | 6 | destructor: installs vtable `+0xb68`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| 0x8 | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x60` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x64` | 4 | r | 6 | destructor: installs vtable `+0xb68`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| `0x64` | 4 | w | 3 | destructor: installs vtable `+0xb68`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x68` | 8 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x68` | 8 | w | 4 | destructor: installs vtable `+0xb68`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x70` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x70` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x150` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x1c0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x230` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x2a0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x310` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x380` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x3f0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x460` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x4d0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002196a90</code> · 20 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| 0x0 | 8 | r | 2 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup>; uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| 0x0 | 8 | w | 2 | destructor: vtable `+0x278`, `f_70009b8e28`, clears `+0x8`<sup>[I]</sup>; destructor: vtable `+0x278`, `f_70009b8e28`... |
| 0x4 | 2 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| 0x8 | 8 | r | 4 | destructor: vtable `+0x278`, `f_70009b8e28`, clears `+0x8`<sup>[I]</sup>; uses `"playnow_game_options"`<sup>[C]</sup> |
| 0x8 | 8 | w | 2 | destructor: vtable `+0x278`, `f_70009b8e28`, clears `+0x8`<sup>[I]</sup>; uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x10` | 4 | r | 4 | uses `"playnow_game_options"`<sup>[C]</sup>; uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x18` | 8 | r | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x2a` | 1 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x2c` | 4 | r | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x30` | 1 | r | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x3b` | 1 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x50` | 8 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x58` | 4 | r | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x58` | 4 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0x9a` | 2 | r | 1 | - |
| `0xac` | 4 | w | 1 | uses `"playnow_game_options"`<sup>[C]</sup> |
| `0xc0` | 4 | r | 3 | uses `"playnow_game_options"`<sup>[C]</sup>; uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xe8` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xec` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xf0` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xf4` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xf8` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0xfc` | 4 | w | 1 | uses "CHALLENGESYSTEM: THEY ARE THE HOST "<sup>[C]</sup> |
| `0x188` | 8 | r | 3 | uses `"playnow_game_options"`<sup>[C]</sup>; uses `"playnow_game_options"`<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021d0520</code> · 13 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 3 | - |
| 0x0 | 4 | r | 2 | - |
| 0x0 | 8 | r | 6 | - |
| 0x0 | 8 | w | 1 | destructor frees buffer at `+0x20` and reinstalls base pointer<sup>[I]</sup> |
| 0x8 | 8 | r | 6 | - |
| 0xc | 1 | w | 2 | - |
| 0xc | 4 | r | 5 | - |
| 0xd | 1 | w | 2 | - |
| 0xe | 1 | w | 2 | - |
| 0xf | 1 | w | 2 | - |
| `0x10` | 4 | r | 1 | reads `+0x10` and returns it<sup>[I]</sup> |
| `0x14` | 4 | r | 3 | - |
| `0x14` | 4 | w | 2 | - |
| `0x18` | 8 | r | 4 | - |
| `0x20` | 8 | r | 15 | destructor frees buffer at `+0x20` and reinstalls base pointer<sup>[I]</sup> |
| `0x20` | 8 | w | 1 | destructor frees buffer at `+0x20` and reinstalls base pointer<sup>[I]</sup> |
| `0x24` | 4 | w | 1 | - |
| `0x28` | 4 | r | 1 | - |
| `0x28` | 8 | r | 7 | - |
| `0x28` | 8 | w | 2 | - |
| `0x2c` | 4 | r | 1 | - |
| `0x30` | 4 | r | 1 | - |
| `0x30` | 4 | w | 1 | - |
| `0x30` | 8 | r | 1 | - |
| `0x30` | 8 | w | 1 | - |

</details>
<details>
<summary><code>0x70021e46d0</code> · 11 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 2 | uses "WALKS ALLOWED"<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| 0x0 | 1 | w | 2 | uses "^j1^"<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| 0x0 | 8 | r | 8 | uses `"ACT_UPDATE_PERCENTILE_BARS"`<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| 0x0 | 8 | w | 7 | uses "GetModifiableTableSize"<sup>[C]</sup>; OSD draw path variant reusing `f_70010c2834`<sup>[I]</sup> |
| 0x4 | 1 | r | 1 | uses "^j1^"<sup>[C]</sup> |
| 0xc | 4 | r | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x14` | 1 | r | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x20` | 8 | w | 6 | OSD draw path variant reusing `f_70010c2834`<sup>[I]</sup>; OSD draw path variant reusing `f_70010c2834`<sup>[I]</sup> |
| `0x2c` | 4 | r | 9 | uses "WALKS ALLOWED"<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| `0x2c` | 4 | w | 3 | uses "^j1^"<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| `0xb8` | 8 | r | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x108` | 1 | w | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x12f` | 1 | w | 1 | uses `":CAREER=PLAYER"`<sup>[C]</sup> |
| `0x6c0` | 8 | r | 1 | uses "WALKS ALLOWED"<sup>[C]</sup> |
| `0xda0` | 8 | r | 2 | uses "WALKS ALLOWED"<sup>[C]</sup>; uses "^j1^"<sup>[C]</sup> |
| `0x1e30` | 8 | r | 24 | uses "GetModifiableTableSize"<sup>[C]</sup>; uses "GetModifiableTableSize"<sup>[C]</sup> |
| `0x1f54` | 4 | w | 1 | uses `"ACT_UPDATE_PERCENTILE_BARS"`<sup>[C]</sup> |
| `0x1f5c` | 4 | r | 1 | uses `"ACT_UPDATE_PERCENTILE_BARS"`<sup>[C]</sup> |
| `0x1f5c` | 4 | w | 1 | - |
| `0x1f60` | 4 | r | 1 | uses "WALKS ALLOWED"<sup>[C]</sup> |
| `0x1f60` | 4 | w | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x1f64` | 4 | w | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x1f74` | 4 | r | 6 | uses "WALKS ALLOWED"<sup>[C]</sup>; uses "WALKS ALLOWED"<sup>[C]</sup> |
| `0x1f78` | 4 | w | 1 | uses "^j1^"<sup>[C]</sup> |
| `0x1f7c` | 4 | w | 1 | uses "^j1^"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021f2a20</code> · 14 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 7 | - |
| 0x0 | 8 | w | 1 | initialiser: sets `+0x0` from `+0xc08`, `f_7000d4c940`, zeroes `+0x818`<sup>[I]</sup> |
| `0x18` | 4 | r | 2 | - |
| `0x18` | 4 | w | 1 | - |
| `0x20` | 4 | r | 1 | - |
| `0x24` | 4 | w | 1 | - |
| `0x30` | 8 | r | 4 | - |
| `0x120` | 4 | r | 3 | - |
| `0x120` | 8 | r | 3 | - |
| `0x128` | 1 | r | 1 | - |
| `0x128` | 1 | w | 2 | - |
| `0x130` | 2 | r | 5 | - |
| `0x134` | 4 | w | 1 | - |
| `0x135` | 1 | r | 1 | - |
| `0x136` | 1 | w | 3 | - |
| `0x137` | 1 | r | 4 | - |
| `0x138` | 8 | w | 1 | - |
| `0x140` | 4 | w | 1 | - |
| `0x144` | 1 | w | 1 | - |
| `0x145` | 1 | w | 1 | - |
| `0x158` | 8 | w | 2 | - |
| `0x160` | 1 | r | 1 | - |
| `0x160` | 8 | w | 1 | - |
| `0x161` | 1 | r | 1 | - |
| `0x162` | 1 | r | 1 | - |

</details>
<details>
<summary><code>0x7002201890</code> · 4 slots · 49 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| 0x8 | 4 | r | 1 | validates six sub-records in turn and returns 0/1<sup>[I]</sup> |
| 0x8 | 4 | w | 5 | reads six sub-records in turn, advancing the read cursor<sup>[I]</sup>; reads six sub-records in turn, adva... |
| `0x10` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x20` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x28` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x38` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1a0` | 8 | w | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1a8` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1b8` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1d0` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1e0` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1e8` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x1f8` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x210` | 8 | w | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x218` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x228` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x240` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x250` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x258` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x268` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x340` | 8 | w | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x348` | 1 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x358` | 8 | r | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |
| `0x3c8` | 8 | w | 1 | constructs from vtable `+0xc60`, calls `f_70009412a8`/`f_700094138c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021884f8</code> · 53 slots · 48 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 1 | r | 1 | - |
| 0x0 | 4 | r | 1 | - |
| 0x0 | 8 | r | 19 | - |
| 0x0 | 8 | w | 3 | formats bytes at `+0x34c`..`+0x34e` with `std::to_string`<sup>[C]</sup>; formats bytes at `+0x34c`..`+0x34e` with std... |
| `0x10` | 8 | r | 9 | destructor: releases `+0x10` object, frees, tails `f_700177df60`<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | uses `"$(PLATFORM)/PRESENTATION/DialogSceneFE.dsd"`<sup>[C]</sup> |
| `0x16` | 1 | r | 1 | - |
| `0x20` | 4 | r | 1 | - |
| `0x20` | 8 | r | 13 | - |
| `0x20` | 8 | w | 1 | - |
| `0x24` | 4 | r | 1 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup> |
| `0x32` | 1 | r | 1 | - |
| `0x32` | 1 | w | 1 | - |
| `0x32` | 2 | r | 1 | - |
| `0x33` | 1 | w | 1 | - |
| `0x38` | 8 | r | 4 | uses "2X PERFORMANCE GAINS ACTIVATED: "<sup>[C]</sup>; uses `"calendar_date"`<sup>[C]</sup> |
| `0x40` | 8 | r | 2 | - |
| `0x40` | 8 | w | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x4c` | 4 | r | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x50` | 1 | r | 1 | - |
| `0x50` | 1 | w | 1 | uses `"calendar_date"`<sup>[C]</sup> |
| `0x58` | 1 | r | 1 | - |
| `0x58` | 1 | w | 1 | - |
| `0x60` | 8 | r | 1 | - |
| `0x70` | 1 | r | 1 | - |

</details>
<details>
<summary><code>0x70021ec098</code> · 19 slots · 48 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 23 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup>; setter toggling byte `+0x59` then notif... |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 4 | r | 2 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x18` | 4 | w | 1 | builds `%s`.%s child name and resolves object at `+0xb0`<sup>[C]</sup> |
| `0x38` | 8 | r | 5 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x40` | 8 | r | 1 | - |
| `0x50` | 8 | r | 1 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup> |
| `0x58` | 1 | r | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x58` | 1 | w | 1 | setter toggling byte `+0x58` then notifying `f_7001244194`<sup>[I]</sup> |
| `0x59` | 1 | r | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x59` | 1 | w | 1 | setter toggling byte `+0x59` then notifying `f_7001245330`<sup>[I]</sup> |
| `0x90` | 8 | w | 1 | - |
| `0x98` | 4 | w | 1 | - |
| `0xb0` | 8 | r | 8 | render pass sets GPU state from render state, calls `f_70005bd0d0`<sup>[I]</sup>; builds `%s`.%s child name and... |
| `0xb0` | 8 | w | 2 | - |
| `0x100` | 4 | r | 1 | - |
| `0x100` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x104` | 4 | r | 1 | - |
| `0x104` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x108` | 4 | r | 1 | - |
| `0x108` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x10c` | 4 | w | 1 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x110` | 4 | r | 1 | - |
| `0x110` | 4 | w | 2 | builds a 4x4 matrix from vec3s at `x1` `+0x0`..`+0x18`<sup>[I]</sup> |
| `0x114` | 4 | r | 1 | - |

</details>
<details>
<summary><code>0x7002182b20</code> · 6 slots · 47 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 3 | destructor: installs vtable `+0xb58`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| 0x8 | 8 | r | 6 | destructor: installs vtable `+0xb58`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| 0x8 | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x60` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x64` | 4 | r | 6 | destructor: installs vtable `+0xb58`, frees child list and buffer<sup>[I]</sup>; destructor: installs vtable... |
| `0x64` | 4 | w | 3 | destructor: installs vtable `+0xb58`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x68` | 8 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x68` | 8 | w | 4 | destructor: installs vtable `+0xb58`, frees child list and buffer<sup>[I]</sup>; destroying delete: clears vt... |
| `0x70` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x70` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x74` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | r | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x78` | 4 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | r | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x7c` | 4 | w | 2 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x168` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x1e0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x258` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x2d0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x348` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x3c0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x438` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x4b0` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |
| `0x528` | 8 | w | 1 | clones node: operator new, memset, copies buffers, decrements `+0x7c`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021dcbf0</code> · 15 slots · 47 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 9 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | - |
| 0xc | 4 | r | 1 | uses "Suggested (Warm)"<sup>[C]</sup> |
| `0x15` | 1 | r | 1 | uses "Suggested (Warm)"<sup>[C]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 8 | w | 2 | - |
| `0xb4` | 4 | r | 1 | - |
| `0xb8` | 8 | r | 1 | - |
| `0xc0` | 8 | r | 1 | uses "Suggested (Warm)"<sup>[C]</sup> |
| `0xe8` | 4 | r | 3 | uses "Suggested (Warm)"<sup>[C]</sup>; uses `"ACT_SET_PITCH_TYPES_BP"`<sup>[C]</sup> |
| `0xe8` | 4 | w | 2 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup>; uses `"ACT_SET_PITCH_TYPES_BP"`<sup>[C]</sup> |
| `0x108` | 4 | r | 8 | uses "Suggested (Warm)"<sup>[C]</sup>; uses "Suggested (Warm)"<sup>[C]</sup> |
| `0x108` | 8 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x10c` | 4 | r | 4 | uses "Suggested (Warm)"<sup>[C]</sup>; uses "Suggested (Warm)"<sup>[C]</sup> |
| `0x110` | 2 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x111` | 1 | r | 1 | uses `"ACT_SET_PITCH_TYPES_BP"`<sup>[C]</sup> |
| `0x114` | 4 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x120` | 8 | r | 1 | - |
| `0x128` | 4 | r | 22 | uses "Suggested (Warm)"<sup>[C]</sup>; uses "Suggested (Warm)"<sup>[C]</sup> |
| `0x128` | 8 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x134` | 1 | r | 1 | - |
| `0x136` | 2 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x138` | 8 | w | 1 | looks up key `0xd06` in table `+0x760`, creating entry<sup>[I]</sup> |
| `0x140` | 1 | w | 1 | writes `+0x140`<sup>[I]</sup> |
| `0x142` | 1 | r | 5 | uses "Suggested (Warm)"<sup>[C]</sup>; uses "Suggested (Warm)"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021dd0b0</code> · 15 slots · 47 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 10 | destructor: releases pitcher quirks then frees<sup>[C]</sup>; destructor: releases pitcher quirks then free... |
| 0x0 | 8 | w | 18 | uses "OnlineChatView"<sup>[C]</sup>; uses "OnlineChatView"<sup>[C]</sup> |
| 0x8 | 8 | r | 4 | - |
| 0x8 | 8 | w | 1 | uses "OnlineChatView"<sup>[C]</sup> |
| `0x18` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x20` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x20` | 8 | w | 18 | uses "OnlineChatView"<sup>[C]</sup>; uses "OnlineChatView"<sup>[C]</sup> |
| `0x28` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x30` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x38` | 8 | r | 2 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x40` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x48` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x50` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x58` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x60` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x68` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x70` | 8 | r | 2 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x70` | 8 | w | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x78` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x78` | 8 | w | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x80` | 8 | r | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x80` | 8 | w | 2 | uses "OnlineChatView"<sup>[C]</sup>; destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x88` | 8 | r | 2 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x88` | 8 | w | 1 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |
| `0x90` | 8 | r | 2 | destructor: releases pitcher quirks then frees<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70022011e8</code> · 8 slots · 47 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 2 | jumps through a function pointer<sup>[I]</sup> |
| 0x0 | 8 | w | 2 | jumps through a function pointer<sup>[I]</sup> |
| 0x8 | 1 | r | 3 | - |
| 0x8 | 1 | w | 1 | - |
| 0xc | 4 | w | 1 | - |
| `0x10` | 8 | r | 6 | virtual render entry: submits nodes, writes `+0x1c`<sup>[I]</sup>; virtual render entry: submits nodes, write... |
| `0x18` | 4 | r | 2 | virtual render entry: submits nodes, writes `+0x1c`<sup>[I]</sup>; virtual render entry: submits nodes, write... |
| `0x18` | 4 | w | 1 | - |
| `0x20` | 4 | r | 1 | virtual render entry: submits nodes, writes `+0x1c`<sup>[I]</sup> |
| `0x20` | 4 | w | 2 | - |
| `0x2c` | 4 | r | 1 | - |
| `0x2c` | 4 | w | 1 | - |
| `0x30` | 4 | w | 1 | - |
| `0x38` | 4 | r | 2 | - |
| `0x43` | 1 | r | 2 | virtual render entry: submits nodes, writes `+0x1c`<sup>[I]</sup> |
| `0x58` | 8 | w | 1 | - |
| `0x5c` | 4 | r | 1 | - |
| `0x5c` | 4 | w | 1 | - |
| `0x60` | 4 | w | 1 | - |
| `0x6c` | 4 | w | 1 | - |
| `0x70` | 1 | r | 1 | - |
| `0x70` | 1 | w | 2 | - |
| `0x7c` | 4 | w | 1 | - |
| `0x80` | 8 | r | 1 | virtual render entry: submits nodes, writes `+0x1c`<sup>[I]</sup> |
| `0x80` | 8 | w | 1 | - |

</details>
<details>
<summary><code>0x7002256610</code> · 3 slots · 47 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| 0x8 | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x10` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x10` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x20` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x28` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x40` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x48` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x58` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x60` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x70` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x78` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x90` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x98` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xa8` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xb0` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xc0` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xc8` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xe0` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xe8` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0xf8` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x100` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x110` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x118` | 8 | w | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |
| `0x130` | 8 | r | 1 | walks range +8..`+0x10` calling `f_7001986b00` per element<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002179ef0</code> · 8 slots · 46 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 14 | uses "PREPITCH WAIT"<sup>[C]</sup>; uses "PREPITCH WAIT"<sup>[C]</sup> |
| 0x0 | 8 | w | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| 0x8 | 4 | r | 2 | - |
| 0x8 | 8 | r | 28 | uses "PREPITCH WAIT"<sup>[C]</sup>; uses "PREPITCH WAIT"<sup>[C]</sup> |
| `0x10` | 8 | r | 3 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x10` | 8 | w | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x18` | 8 | r | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x18` | 8 | w | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x20` | 8 | r | 2 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x20` | 8 | w | 1 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup> |
| `0x24` | 4 | w | 2 | uses "PREPITCH WAIT"<sup>[C]</sup>; uses "PREPITCH WAIT"<sup>[C]</sup> |
| `0x28` | 8 | r | 11 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup>; loads `+0x1a0` and `+0xdc8`, calls TLS init... |
| `0x28` | 8 | w | 10 | loads `+0x1a0` and `+0xdc8`, calls TLS init `f_7001c1fb80`<sup>[C]</sup>; loads `+0x1a0` and `+0xdc8`, calls TLS init... |
| `0x30` | 4 | r | 5 | - |
| `0x30` | 4 | w | 4 | - |
| `0x34` | 1 | r | 5 | - |
| `0x34` | 1 | w | 2 | uses "PREPITCH WAIT"<sup>[C]</sup> |
| `0x35` | 1 | r | 1 | - |
| `0x36` | 1 | r | 1 | - |
| `0x36` | 1 | w | 2 | - |
| `0x38` | 1 | r | 1 | - |
| `0x38` | 1 | w | 1 | - |
| `0x38` | 4 | w | 1 | - |
| `0x3b` | 1 | r | 1 | - |
| `0x3b` | 1 | w | 1 | - |

</details>
<details>
<summary><code>0x7002176e88</code> · 8 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 2 | uses "PitchesThisAB: %d (%d), PitchesThisInning: %d"<sup>[C]</sup>; uses "`PitchesThisAB`: `%d` (`%d`), `PitchesTh`... |
| 0x0 | 8 | r | 23 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; multi-base destructor: stor... |
| 0x0 | 8 | w | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| 0x8 | 8 | r | 25 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x10` | 8 | r | 1 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup> |
| `0x18` | 8 | r | 1 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup> |
| `0x40` | 8 | r | 1 | uses "Stance"<sup>[C]</sup> |
| `0x44` | 4 | r | 2 | uses "Stance"<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x54` | 4 | r | 1 | uses "PitchesThisAB: %d (%d), PitchesThisInning: %d"<sup>[C]</sup> |
| `0x54` | 4 | w | 1 | uses "PitchesThisAB: %d (%d), PitchesThisInning: %d"<sup>[C]</sup> |
| `0x58` | 1 | r | 1 | uses "PitchesThisAB: %d (%d), PitchesThisInning: %d"<sup>[C]</sup> |
| `0x68` | 8 | r | 5 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; multi-base destructor: stor... |
| `0x70` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x78` | 8 | r | 1 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup> |
| `0x80` | 8 | r | 5 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x88` | 8 | r | 3 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x90` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x98` | 8 | r | 3 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xa0` | 8 | r | 3 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xa8` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xb0` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xb8` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xc0` | 8 | r | 2 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0xc8` | 8 | r | 3 | multi-base destructor: stores vtable pointers, self-tails, frees<sup>[C]</sup>; uses "Stance"<sup>[C]</sup> |
| `0x100` | 4 | w | 1 | uses "xmmmmmm"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x7002178d58</code> · 9 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 4 | r | 2 | vtable slot 8: updates transforms via `f_700134f0f4` and `f_7001346e24`<sup>[I]</sup> |
| 0x0 | 4 | w | 2 | vtable slot 8: updates transforms via `f_700134f0f4` and `f_7001346e24`<sup>[I]</sup>; vtable slot 8: updates t... |
| 0x0 | 8 | r | 28 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; destructor sets two vptrs at +0 and +0x... |
| 0x0 | 8 | w | 2 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| 0x8 | 4 | r | 2 | vtable slot 8: updates transforms via `f_700134f0f4` and `f_7001346e24`<sup>[I]</sup>; vtable slot 8: updates t... |
| 0x8 | 8 | r | 16 | uses "Catcher Pitchout"<sup>[C]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x10` | 8 | w | 1 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup> |
| `0x18` | 4 | r | 1 | - |
| `0x18` | 8 | r | 22 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x20` | 8 | r | 7 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x24` | 4 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x28` | 8 | r | 18 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x28` | 8 | w | 14 | uses "Catcher Pitchout"<sup>[C]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x30` | 4 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x38` | 8 | r | 5 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x3c` | 4 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x40` | 8 | r | 4 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x40` | 8 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x48` | 4 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x48` | 8 | r | 11 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x50` | 8 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x58` | 8 | r | 1 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup> |
| `0x60` | 8 | r | 2 | destructor sets two vptrs at +0 and `+0x10` then frees<sup>[I]</sup>; uses "Catcher Pitchout"<sup>[C]</sup> |
| `0x60` | 8 | w | 1 | uses "Catcher Pitchout"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021900c8</code> · 9 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x28` | 8 | r | 8 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 3 sets state `+0xc4`=3 and... |
| `0xc4` | 4 | w | 2 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 4 sets state 1, clears +... |
| `0x318` | 8 | r | 2 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup>; vtable slot 3 sets state `+0xc4`=3 and... |
| `0x4d0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4d8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4e0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4e8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4f0` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x4f8` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x500` | 8 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x508` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x50c` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x510` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x514` | 4 | w | 1 | vtable slot 3 sets state `+0xc4`=3 and calls `f_7000a265d0`<sup>[I]</sup> |
| `0x678` | 1 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x688` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x698` | 1 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x6a8` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x6e0` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x6e8` | 8 | w | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x6f8` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x700` | 8 | w | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x718` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |
| `0x728` | 8 | r | 1 | vtable slot 0: installs vtable `+0x588`, frees tree lists<sup>[I]</sup> |

</details>
<details>
<summary><code>0x70021a4528</code> · 11 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 6 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| 0x0 | 8 | w | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0x70` | 4 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x98` | 1 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x9b` | 1 | w | 1 | - |
| `0xa0` | 8 | r | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0xa0` | 8 | w | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0xa8` | 8 | r | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0x108` | 1 | r | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0x118` | 8 | r | 1 | destructor: stores vtable, releases `+0xe20`, frees<sup>[I]</sup> |
| `0x120` | 8 | r | 3 | uses "OVERALL: %d"<sup>[C]</sup>; uses "OVERALL: %d"<sup>[C]</sup> |
| `0x128` | 8 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x130` | 1 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x131` | 1 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x132` | 1 | r | 1 | - |
| `0x132` | 1 | w | 1 | - |
| `0x133` | 1 | w | 1 | - |
| `0x134` | 1 | w | 1 | - |
| `0x138` | 4 | r | 2 | uses "OVERALL: %d"<sup>[C]</sup>; uses "OVERALL: %d"<sup>[C]</sup> |
| `0x13c` | 4 | r | 1 | uses "OVERALL: %d"<sup>[C]</sup> |
| `0x15c` | 4 | r | 2 | uses "OVERALL: %d"<sup>[C]</sup>; uses "OVERALL: %d"<sup>[C]</sup> |
| `0x200` | 4 | r | 2 | uses "OVERALL: %d"<sup>[C]</sup>; uses "OVERALL: %d"<sup>[C]</sup> |
| `0x208` | 8 | r | 1 | - |
| `0x208` | 8 | w | 1 | - |

</details>
<details>
<summary><code>0x70021ad718</code> · 11 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 4 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0x1c` | 4 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x90` | 8 | r | 5 | virtual method: reads `+0x90`, calls `f_7000876790` and `f_70007def60`<sup>[I]</sup>; virtual method: reads `+0x90`... |
| `0xa4` | 1 | w | 2 | uses "Color Fields"<sup>[C]</sup>; uses "ArtSelectScrollBar"<sup>[C]</sup> |
| `0x120` | 1 | r | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Rot: %4.1f"<sup>[C]</sup> |
| `0x120` | 1 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x121` | 1 | r | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Rot: %4.1f"<sup>[C]</sup> |
| `0x121` | 1 | w | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Color Fields"<sup>[C]</sup> |
| `0x123` | 1 | r | 4 | uses "Color Fields"<sup>[C]</sup>; uses "Rot: %4.1f"<sup>[C]</sup> |
| `0x124` | 1 | r | 2 | uses "Rot: %4.1f"<sup>[C]</sup>; uses "Rot: %4.1f"<sup>[C]</sup> |
| `0x128` | 4 | w | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Color Fields"<sup>[C]</sup> |
| `0x12c` | 4 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x12d` | 1 | r | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Color Fields"<sup>[C]</sup> |
| `0x12f` | 1 | r | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x130` | 1 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x134` | 4 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x138` | 4 | r | 1 | uses "ArtSelectScrollBar"<sup>[C]</sup> |
| `0x138` | 4 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x13c` | 1 | r | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Color Fields"<sup>[C]</sup> |
| `0x13c` | 1 | w | 2 | uses "Color Fields"<sup>[C]</sup>; uses "Color Fields"<sup>[C]</sup> |
| `0x140` | 4 | r | 3 | uses "Rot: %4.1f"<sup>[C]</sup>; uses "Rot: %4.1f"<sup>[C]</sup> |
| `0x140` | 4 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x70c` | 2 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x70e` | 1 | w | 1 | uses "Color Fields"<sup>[C]</sup> |
| `0x715` | 1 | w | 1 | uses "Color Fields"<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021cedf0</code> · 50 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 11 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| 0x0 | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| 0x6 | 2 | r | 10 | - |
| 0x8 | 8 | r | 5 | virtual update: resets pitch state and logs no pitches thrown<sup>[C]</sup> |
| `0x10` | 1 | r | 2 | virtual reset: resets `f_7001671588` handle and zeroes counters<sup>[C]</sup>; virtual reset: resets `f_700167`... |
| `0x10` | 1 | w | 2 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x18` | 8 | r | 10 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x20` | 8 | r | 10 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x28` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x28` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x30` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x30` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x38` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x38` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x40` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x40` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x48` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x48` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x50` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x50` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x58` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x58` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x60` | 8 | r | 4 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup>; virtual reset: resets `f_7001671588` handle and z... |
| `0x60` | 8 | w | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |
| `0x68` | 8 | r | 1 | destructor: frees members at `+0x78` and `+0x28`<sup>[C]</sup> |

</details>
<details>
<summary><code>0x70021ec1e8</code> · 11 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 2 | - |
| 0x8 | 4 | r | 1 | - |
| 0x8 | 8 | r | 1 | - |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 1 | r | 3 | - |
| `0x18` | 4 | r | 3 | - |
| `0x18` | 8 | r | 1 | - |
| `0x19` | 1 | r | 2 | - |
| `0x20` | 8 | r | 1 | - |
| `0x24` | 4 | r | 2 | - |
| `0x28` | 4 | r | 4 | - |
| `0x28` | 8 | r | 3 | - |
| `0x30` | 4 | r | 2 | - |
| `0x30` | 8 | r | 1 | - |
| `0x34` | 4 | r | 1 | - |
| `0x38` | 4 | r | 2 | - |
| `0x38` | 8 | r | 1 | - |
| `0x44` | 4 | r | 4 | - |
| `0x60` | 4 | r | 2 | - |
| `0x6c` | 4 | w | 2 | - |
| `0x70` | 4 | w | 1 | - |
| `0x74` | 4 | w | 1 | - |
| `0x78` | 4 | r | 1 | - |
| `0x78` | 4 | w | 2 | - |
| `0x7c` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70021ec310</code> · 11 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 2 | - |
| 0x8 | 4 | r | 1 | - |
| 0x8 | 8 | r | 1 | - |
| `0x10` | 8 | r | 1 | - |
| `0x18` | 1 | r | 3 | - |
| `0x18` | 4 | r | 3 | - |
| `0x18` | 8 | r | 1 | - |
| `0x19` | 1 | r | 2 | - |
| `0x20` | 8 | r | 1 | - |
| `0x24` | 4 | r | 2 | - |
| `0x28` | 4 | r | 4 | - |
| `0x28` | 8 | r | 3 | - |
| `0x30` | 4 | r | 2 | - |
| `0x30` | 8 | r | 1 | - |
| `0x34` | 4 | r | 1 | - |
| `0x38` | 4 | r | 2 | - |
| `0x38` | 8 | r | 1 | - |
| `0x44` | 4 | r | 4 | - |
| `0x60` | 4 | r | 2 | - |
| `0x6c` | 4 | w | 2 | - |
| `0x70` | 4 | w | 1 | - |
| `0x74` | 4 | w | 1 | - |
| `0x78` | 4 | r | 1 | - |
| `0x78` | 4 | w | 2 | - |
| `0x7c` | 4 | w | 1 | - |

</details>
<details>
<summary><code>0x70022027a8</code> · 4 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| 0x8 | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| 0x8 | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| 0xc | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| 0xc | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| `0x10` | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| `0x10` | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| `0x14` | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| `0x14` | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| `0x18` | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| `0x18` | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| `0x1c` | 4 | r | 1 | vtable slot 2: reads members with 4-byte tokens via `f_7000a05914`<sup>[I]</sup> |
| `0x1c` | 4 | w | 5 | vtable slot 3: writes members with 4-byte tokens via `f_7000a0609c`<sup>[I]</sup>; vtable slot 3: writes memb... |
| `0x28` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x38` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x50` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x60` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x68` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x78` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x88` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0x98` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0xa0` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0xb0` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0xb8` | 1 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |
| `0xc8` | 8 | r | 1 | destructor slot 0: vtable `+0x758`, frees member `+0x238`, calls `f_7001541`<sup>[I]</sup> |

</details>
<details>
<summary><code>0x7002202d78</code> · 5 slots · 45 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | w | 2 | - |
| `0xb8` | 8 | r | 2 | - |
| `0xc0` | 8 | w | 2 | - |
| `0xd4` | 1 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0xd4` | 1 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0xd6` | 2 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0xd6` | 2 | w | 3 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0xd8` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0xd8` | 4 | w | 5 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0xdc` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0xdc` | 4 | w | 5 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0xe0` | 1 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0xe0` | 1 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1d0` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1d0` | 4 | w | 3 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1d4` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1d4` | 4 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1d8` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1d8` | 4 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1dc` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1dc` | 4 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1e0` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1e0` | 4 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |
| `0x1e4` | 4 | r | 1 | vtable slot 3: reads object, iterates comparing via `f_70015351a4`<sup>[I]</sup> |
| `0x1e4` | 4 | w | 2 | vtable slot 4: writes object via `f_70014e2db0` plus per-field writers<sup>[I]</sup>; vtable slot 4: writes o... |

</details>
<details>
<summary><code>0x7002189760</code> · 11 slots · 44 fields</summary>

| Offset | Bytes | R/W | Uses | Users |
|---|---|---|---|---|
| 0x0 | 8 | r | 10 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup>; destructor: clears owner via `f_70006cfdb`... |
| 0x0 | 8 | w | 2 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| 0x8 | 8 | r | 16 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| 0x8 | 8 | w | 2 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x10` | 8 | r | 3 | - |
| `0x10` | 8 | w | 1 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x18` | 8 | r | 2 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup>; uses "RESULT"<sup>[C]</sup> |
| `0x18` | 8 | w | 2 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x20` | 8 | r | 16 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup>; destructor: clears owner via `f_70006cfdb`... |
| `0x20` | 8 | w | 2 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x24` | 4 | w | 1 | uses "RESULT"<sup>[C]</sup> |
| `0x28` | 8 | r | 21 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x28` | 8 | w | 9 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup>; uses "IDLE"<sup>[C]</sup> |
| `0x30` | 4 | w | 1 | uses "RESULT"<sup>[C]</sup> |
| `0x38` | 8 | r | 17 | - |
| `0x38` | 8 | w | 1 | destructor: clears owner via `f_70006cfdb4` and frees<sup>[I]</sup> |
| `0x3c` | 4 | w | 1 | uses "RESULT"<sup>[C]</sup> |
| `0x40` | 4 | r | 3 | - |
| `0x40` | 4 | w | 2 | - |
| `0x40` | 8 | w | 1 | - |
| `0x44` | 4 | r | 5 | - |
| `0x44` | 4 | w | 3 | - |
| `0x48` | 1 | r | 1 | - |
| `0x49` | 1 | w | 3 | - |
| `0x4a` | 1 | r | 1 | uses "RESULT"<sup>[C]</sup> |

</details>
Classes are ordered by how many fields their methods touch. A field's meaning still has to be confirmed against the game; this page answers which code reads and writes it, not what it stores.

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
