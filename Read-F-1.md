_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region F, part 1 of 2: 3,500 functions read from their own code (232 confirmed by a string or a named callee, 3,261 inferred from the operations, 7 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7001800000</code> to <code>0x700183ffff</code> · 940 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001804014` | vtable thunk getter returning the 16-bit field at record`+0x0` | I |
| `0x7001804078` | vtable thunk setter storing a 16-bit value into record`+0x0` | I |
| `0x70018040e0` | vtable thunk getter returning the 16-bit field at record`+0x2` | I |
| `0x7001804144` | vtable thunk setter storing a 16-bit value into record`+0x2` | I |
| `0x70018041ac` | vtable thunk getter returning the 16-bit field at record`+0x4` | I |
| `0x7001804210` | vtable thunk setter storing a 16-bit value into record`+0x4` | I |
| `0x7001804278` | vtable thunk getter returning the 16-bit field at record`+0x6` | I |
| `0x70018042dc` | vtable thunk setter storing a 16-bit value into record`+0x6` | I |
| `0x7001804344` | vtable thunk getter returning the 16-bit field at record`+0x8` | I |
| `0x70018043a8` | vtable thunk setter storing a 16-bit value into record`+0x8` | I |
| `0x7001804410` | vtable thunk getter returning the 16-bit field at record`+0xa` | I |
| `0x7001804474` | vtable thunk setter storing a 16-bit value into record`+0xa` | I |
| `0x70018044dc` | vtable thunk getter returning the 16-bit field at record`+0xc` | I |
| `0x7001804540` | vtable thunk setter storing a 16-bit value into record`+0xc` | I |
| `0x70018045a8` | vtable thunk getter returning the 16-bit field at record`+0xe` | I |
| `0x700180460c` | vtable thunk setter storing a 16-bit value into record`+0xe` | I |
| `0x7001804674` | vtable thunk getter returning the 16-bit field at record`+0x10` | I |
| `0x70018046d8` | vtable thunk setter storing a 16-bit value into record`+0x10` | I |
| `0x7001804740` | vtable thunk getter returning the 16-bit field at record`+0x12` | I |
| `0x70018047a4` | vtable thunk setter storing a 16-bit value into record`+0x12` | I |
| `0x700180480c` | vtable thunk getter returning the 16-bit field at record`+0x14` | I |
| `0x7001804870` | vtable thunk setter storing a 16-bit value into record`+0x14` | I |
| `0x70018048d8` | vtable thunk getter returning the 16-bit field at record`+0x16` | I |
| `0x700180493c` | vtable thunk setter storing a 16-bit value into record`+0x16` | I |
| `0x70018049a4` | vtable thunk getter returning the 16-bit field at record`+0x18` | I |
| `0x7001804a08` | vtable thunk setter storing a 16-bit value into record`+0x18` | I |
| `0x7001804a70` | vtable thunk getter returning the 16-bit field at record`+0x1a` | I |
| `0x7001804ad4` | vtable thunk setter storing a 16-bit value into record`+0x1a` | I |
| `0x7001804b3c` | vtable thunk getter returning the 16-bit field at record`+0x1c` | I |
| `0x7001804ba0` | vtable thunk setter storing a 16-bit value into record`+0x1c` | I |
| `0x7001804c08` | vtable thunk getter returning the 16-bit field at record`+0x1e` | I |
| `0x7001804c6c` | vtable thunk setter storing a 16-bit value into record`+0x1e` | I |
| `0x7001804cd4` | vtable thunk getter returning the 16-bit field at record`+0x20` | I |
| `0x7001804d38` | vtable thunk setter storing a 16-bit value into record`+0x20` | I |
| `0x7001804da0` | vtable thunk getter returning the 8-bit field at record`+0x22` | I |
| `0x7001804e04` | vtable thunk setter storing an 8-bit value into record`+0x22` | I |
| `0x7001804e6c` | vtable thunk getter returning the 8-bit field at record`+0x23` | I |
| `0x7001804ed0` | vtable thunk setter storing an 8-bit value into record`+0x23` | I |
| `0x7001804f38` | vtable thunk getter returning the 8-bit field at record`+0x24` | I |
| `0x7001804f9c` | vtable thunk setter storing an 8-bit value into record`+0x24` | I |
| `0x7001805004` | vtable thunk getter returning the 8-bit field at record`+0x25` | I |
| `0x7001805068` | vtable thunk setter storing an 8-bit value into record`+0x25` | I |
| `0x70018050d0` | vtable thunk getter returning the 8-bit field at record`+0x26` | I |
| `0x7001805134` | vtable thunk setter storing an 8-bit value into record`+0x26` | I |
| `0x700180519c` | vtable thunk getter returning the 8-bit field at record`+0x27` | I |
| `0x7001805200` | vtable thunk setter storing an 8-bit value into record`+0x27` | I |
| `0x7001805268` | vtable thunk getter returning the 8-bit field at record`+0x28` | I |
| `0x70018052cc` | vtable thunk setter storing an 8-bit value into record`+0x28` | I |
| `0x7001805334` | vtable thunk getter returning the 8-bit field at record`+0x29` | I |
| `0x7001805398` | vtable thunk setter storing an 8-bit value into record`+0x29` | I |
| `0x7001805400` | vtable thunk getter returning the 8-bit field at record`+0x2a` | I |
| `0x7001805464` | vtable thunk setter storing an 8-bit value into record`+0x2a` | I |
| `0x70018054cc` | vtable thunk getter returning the 8-bit field at record`+0x2b` | I |
| `0x7001805530` | vtable thunk setter storing an 8-bit value into record`+0x2b` | I |
| `0x7001805598` | vtable thunk getter returning the 8-bit field at record`+0x2c` | I |
| `0x70018055fc` | vtable thunk setter storing an 8-bit value into record`+0x2c` | I |
| `0x7001805664` | vtable thunk getter returning the 8-bit field at record`+0x2d` | I |
| `0x70018056c8` | vtable thunk setter storing an 8-bit value into record`+0x2d` | I |
| `0x7001805730` | vtable thunk getter returning the 8-bit field at record`+0x2e` | I |
| `0x7001805794` | vtable thunk setter storing an 8-bit value into record`+0x2e` | I |
| `0x70018057fc` | vtable thunk getter returning the 8-bit field at record`+0x2f` | I |
| `0x7001805860` | vtable thunk setter storing an 8-bit value into record`+0x2f` | I |
| `0x70018058c8` | vtable thunk getter returning the 8-bit field at record`+0x30` | I |
| `0x700180592c` | vtable thunk setter storing an 8-bit value into record`+0x30` | I |
| `0x7001805994` | vtable thunk getter returning the 8-bit field at record`+0x31` | I |
| `0x70018059f8` | vtable thunk setter storing an 8-bit value into record`+0x31` | I |
| `0x7001805a60` | vtable thunk getter returning the 8-bit field at record`+0x32` | I |
| `0x7001805ac4` | vtable thunk setter storing an 8-bit value into record`+0x32` | I |
| `0x7001805b2c` | vtable thunk getter returning the 8-bit field at record`+0x33` | I |
| `0x7001805b90` | vtable thunk setter storing an 8-bit value into record`+0x33` | I |
| `0x7001805bf8` | vtable thunk getter returning the 8-bit field at record`+0x34` | I |
| `0x7001805c5c` | vtable thunk setter storing an 8-bit value into record`+0x34` | I |
| `0x7001805cc4` | vtable thunk getter returning the 8-bit field at record`+0x35` | I |
| `0x7001805d28` | vtable thunk setter storing an 8-bit value into record`+0x35` | I |
| `0x7001805d90` | vtable thunk getter returning the 8-bit field at record`+0x36` | I |
| `0x7001805df4` | vtable thunk setter storing an 8-bit value into record`+0x36` | I |
| `0x7001805e5c` | vtable thunk getter returning the 8-bit field at record`+0x37` | I |
| `0x7001805ec0` | vtable thunk setter storing an 8-bit value into record`+0x37` | I |
| `0x7001805f28` | vtable thunk getter returning the 8-bit field at record`+0x38` | I |
| `0x7001805f8c` | vtable thunk setter storing an 8-bit value into record`+0x38` | I |
| `0x7001805ff4` | vtable thunk getter returning the 8-bit field at record`+0x39` | I |
| `0x7001806058` | vtable thunk setter storing an 8-bit value into record`+0x39` | I |
| `0x70018060c0` | vtable thunk getter returning the 8-bit field at record`+0x3a` | I |
| `0x7001806124` | vtable thunk setter storing an 8-bit value into record`+0x3a` | I |
| `0x700180618c` | vtable thunk getter returning the 8-bit field at record`+0x3b` | I |
| `0x70018061f0` | vtable thunk setter storing an 8-bit value into record`+0x3b` | I |
| `0x7001806258` | vtable thunk getter returning the 8-bit field at record`+0x3c` | I |
| `0x70018062bc` | vtable thunk setter storing an 8-bit value into record`+0x3c` | I |
| `0x7001806324` | vtable thunk getter returning the 8-bit field at record`+0x3d` | I |
| `0x7001806388` | vtable thunk setter storing an 8-bit value into record`+0x3d` | I |
| `0x70018063f0` | vtable thunk getter returning the 8-bit field at record`+0x3e` | I |
| `0x7001806454` | vtable thunk setter storing an 8-bit value into record`+0x3e` | I |
| `0x70018064bc` | vtable thunk getter returning the 8-bit field at record`+0x3f` | I |
| `0x7001806520` | vtable thunk setter storing an 8-bit value into record`+0x3f` | I |
| `0x7001806588` | vtable thunk getter returning the 8-bit field at record`+0x40` | I |
| `0x70018065ec` | vtable thunk setter storing an 8-bit value into record`+0x40` | I |
| `0x7001806654` | vtable thunk getter returning the 8-bit field at record`+0x41` | I |
| `0x70018066b8` | vtable thunk setter storing an 8-bit value into record`+0x41` | I |
| `0x7001806720` | vtable thunk getter returning the 8-bit field at record`+0x42` | I |
| `0x7001806784` | vtable thunk setter storing an 8-bit value into record`+0x42` | I |
| `0x70018067ec` | vtable thunk getter returning the 8-bit field at record`+0x43` | I |
| `0x7001806850` | vtable thunk setter storing an 8-bit value into record`+0x43` | I |
| `0x70018068b8` | vtable thunk getter returning the 8-bit field at record`+0x44` | I |
| `0x700180691c` | vtable thunk setter storing an 8-bit value into record`+0x44` | I |
| `0x7001806984` | vtable thunk getter returning the 8-bit field at record`+0x45` | I |
| `0x70018069e8` | vtable thunk setter storing an 8-bit value into record`+0x45` | I |
| `0x7001806a50` | vtable thunk getter returning the 8-bit field at record`+0x46` | I |
| `0x7001806ab4` | vtable thunk setter storing an 8-bit value into record`+0x46` | I |
| `0x7001806b1c` | vtable thunk getter returning the 8-bit field at record`+0x47` | I |
| `0x7001806b80` | vtable thunk setter storing an 8-bit value into record`+0x47` | I |
| `0x7001806be8` | vtable thunk getter returning the 8-bit field at record`+0x48` | I |
| `0x7001806c4c` | vtable thunk setter storing an 8-bit value into record`+0x48` | I |
| `0x7001806cb4` | vtable thunk getter returning the 8-bit field at record`+0x49` | I |
| `0x7001806d18` | vtable thunk setter storing an 8-bit value into record`+0x49` | I |
| `0x7001806d80` | vtable thunk getter returning the 8-bit field at record`+0x4a` | I |
| `0x7001806de4` | vtable thunk setter storing an 8-bit value into record`+0x4a` | I |
| `0x7001806e4c` | vtable thunk getter returning the 8-bit field at record`+0x4b` | I |
| `0x7001806eb0` | vtable thunk setter storing an 8-bit value into record`+0x4b` | I |
| `0x7001806f18` | vtable thunk getter returning the 8-bit field at record`+0x4c` | I |
| `0x7001806f7c` | vtable thunk setter storing an 8-bit value into record`+0x4c` | I |
| `0x7001806fe4` | vtable thunk getter returning the 8-bit field at record`+0x4d` | I |
| `0x7001807048` | vtable thunk setter storing an 8-bit value into record`+0x4d` | I |
| `0x70018070b0` | vtable thunk getter returning the 8-bit field at record`+0x4e` | I |
| `0x7001807114` | vtable thunk setter storing an 8-bit value into record`+0x4e` | I |
| `0x700180717c` | vtable thunk getter returning the 8-bit field at record`+0x4f` | I |
| `0x70018071e0` | vtable thunk setter storing an 8-bit value into record`+0x4f` | I |
| `0x7001807248` | vtable thunk getter returning the 8-bit field at record`+0x50` | I |
| `0x70018072ac` | vtable thunk setter storing an 8-bit value into record`+0x50` | I |
| `0x7001807314` | vtable thunk getter returning the 8-bit field at record`+0x51` | I |
| `0x7001807378` | vtable thunk setter storing an 8-bit value into record`+0x51` | I |
| `0x70018073e0` | vtable thunk getter returning the 8-bit field at record`+0x52` | I |
| `0x7001807444` | vtable thunk setter storing an 8-bit value into record`+0x52` | I |
| `0x70018074ac` | vtable thunk getter returning the 8-bit field at record`+0x53` | I |
| `0x7001807510` | vtable thunk setter storing an 8-bit value into record`+0x53` | I |
| `0x7001807578` | vtable thunk getter returning the 8-bit field at record`+0x54` | I |
| `0x70018075dc` | writes a 16-byte vtable+member descriptor into `x1` | I |
| `0x7001807644` | vtable thunk getter returning the 8-bit field at record`+0x55` | I |
| `0x70018076a8` | vtable thunk setter storing an 8-bit value into record`+0x55` | I |
| `0x7001807710` | vtable thunk getter returning the 8-bit field at record`+0x56` | I |
| `0x7001807774` | vtable thunk setter storing an 8-bit value into record`+0x56` | I |
| `0x70018077dc` | vtable thunk getter returning the 8-bit field at record`+0x57` | I |
| `0x7001807840` | bound property setter: allocates `0x10` functor, writes byte `+0x57` | I |
| `0x70018078a8` | bound property getter: allocates `0x10` functor, reads byte `+0x58` | I |
| `0x700180790c` | bound property setter: allocates `0x10` functor, writes byte `+0x58` | I |
| `0x7001807974` | bound property getter: allocates `0x10` functor, reads byte `+0x59` | I |
| `0x70018079d8` | bound property setter: allocates `0x10` functor, writes byte `+0x59` | I |
| `0x7001807a40` | bound property getter: allocates `0x10` functor, reads byte `+0x5a` | I |
| `0x7001807aa4` | bound property setter: allocates `0x10` functor, writes byte `+0x5a` | I |
| `0x7001807b0c` | bound property getter: allocates `0x10` functor, reads byte `+0x5b` | I |
| `0x7001807b70` | bound property setter: allocates `0x10` functor, writes byte `+0x5b` | I |
| `0x7001807bd8` | bound property getter: allocates `0x10` functor, reads byte `+0x5c` | I |
| `0x7001807c3c` | bound property setter: allocates `0x10` functor, writes byte `+0x5c` | I |
| `0x7001807ca4` | bound property getter: allocates `0x10` functor, reads byte `+0x5d` | I |
| `0x7001807d08` | bound property setter: allocates `0x10` functor, writes byte `+0x5d` | I |
| `0x7001807d70` | bound property getter: allocates `0x10` functor, reads byte `+0x5e` | I |
| `0x7001807dd4` | bound property setter: allocates `0x10` functor, writes byte `+0x5e` | I |
| `0x7001807e3c` | bound property getter: allocates `0x10` functor, reads byte `+0x5f` | I |
| `0x7001807ea0` | bound property setter: allocates `0x10` functor, writes byte `+0x5f` | I |
| `0x7001807f08` | bound property getter: allocates `0x10` functor, reads byte `+0x60` | I |
| `0x7001807f6c` | bound property setter: allocates `0x10` functor, writes byte `+0x60` | I |
| `0x7001807fd4` | bound property getter: allocates `0x10` functor, reads byte `+0x61` | I |
| `0x7001808038` | bound property setter: allocates `0x10` functor, writes byte `+0x61` | I |
| `0x70018080a0` | bound property getter: allocates `0x10` functor, reads byte `+0x62` | I |
| `0x7001808104` | bound property setter: allocates `0x10` functor, writes byte `+0x62` | I |
| `0x700180816c` | bound property getter: allocates `0x10` functor, reads byte `+0x63` | I |
| `0x70018081d0` | bound property setter: allocates `0x10` functor, writes byte `+0x63` | I |
| `0x7001808238` | bound property getter: allocates `0x10` functor, reads byte `+0x64` | I |
| `0x700180829c` | allocates `0x10` functor; initialises two 16-byte values at `+0x30`/`+0x50` | I |
| `0x7001808380` | parses a table of `0x20`-byte records, tag lookup, sums results | I |
| `0x7001808710` | parses records emitting `f_7000df0ce0` results, tail-recursing on itself | I |
| `0x700180a2dc` | bound bit getter: allocates `0x10` functor, reads bit 0 at +0 | I |
| `0x700180a344` | bound bit setter: allocates `0x10` functor, writes bit 0 at +0 | I |
| `0x700180a3b4` | bound bit getter: allocates `0x10` functor, reads bit 1 at +0 | I |
| `0x700180a41c` | bound bit setter: allocates `0x10` functor, writes bit 1 at +0 | I |
| `0x700180a48c` | bound bit getter: allocates `0x10` functor, reads bit 2 at +0 | I |
| `0x700180a4f4` | bound bit setter: allocates `0x10` functor, writes bit 2 at +0 | I |
| `0x700180a564` | bound bit getter: allocates `0x10` functor, reads bit 3 at +0 | I |
| `0x700180a5cc` | bound bit setter: allocates `0x10` functor, writes bit 3 at +0 | I |
| `0x700180a63c` | bound bit getter: allocates `0x10` functor, reads bit 4 at +0 | I |
| `0x700180a6a4` | bound bit setter: allocates `0x10` functor, writes bit 4 at +0 | I |
| `0x700180a714` | bound bit getter: allocates `0x10` functor, reads bit 5 at +0 | I |
| `0x700180a77c` | bound bit setter: allocates `0x10` functor, writes bit 5 at +0 | I |
| `0x700180a7ec` | bound bit getter: allocates `0x10` functor, reads bit 6 at +0 | I |
| `0x700180a854` | bound bit setter: allocates `0x10` functor, writes bit 6 at +0 | I |
| `0x700180a8c4` | bound bit getter: allocates `0x10` functor, reads bit 7 at +0 | I |
| `0x700180a92c` | bound bit setter: allocates `0x10` functor, writes bit 7 at +0 | I |
| `0x700180a99c` | bound bit getter: allocates `0x10` functor, reads bit 8 at +1 | I |
| `0x700180aa04` | bound bit setter: allocates `0x10` functor, writes bit 8 at +0 | I |
| `0x700180aa74` | bound bit getter: allocates `0x10` functor, reads bit 9 at +0 | I |
| `0x700180aadc` | bound bit setter: allocates `0x10` functor, writes bit 9 at +0 | I |
| `0x700180ab4c` | bound bit getter: allocates `0x10` functor, reads bit 10 at +0 | I |
| `0x700180abb4` | bound bit setter: allocates `0x10` functor, writes bit 10 at +0 | I |
| `0x700180ac24` | bound bit getter: allocates `0x10` functor, reads bit 11 at +0 | I |
| `0x700180ac8c` | bound bit setter: allocates `0x10` functor, writes bit 11 at +0 | I |
| `0x700180acfc` | bound bit getter: allocates `0x10` functor, reads bit 12 at +0 | I |
| `0x700180ad64` | bound bit setter: allocates `0x10` functor, writes bit 12 at +0 | I |
| `0x700180add4` | bound bit getter: allocates `0x10` functor, reads bit 13 at +0 | I |
| `0x700180ae3c` | bound bit setter: allocates `0x10` functor, writes bit 13 at +0 | I |
| `0x700180aeac` | bound bit getter: allocates `0x10` functor, reads bit 14 at +0 | I |
| `0x700180af14` | bound bit setter: allocates `0x10` functor, writes bit 14 at +0 | I |
| `0x700180af84` | bound bit getter: allocates `0x10` functor, reads bit 15 at +0 | I |
| `0x700180afec` | bound bit setter: allocates `0x10` functor, writes bit 15 at +0 | I |
| `0x700180b05c` | bound bit getter: allocates `0x10` functor, reads bit 16 at +2 | I |
| `0x700180b0c4` | bound bit setter: allocates `0x10` functor, writes bit 16 at +0 | I |
| `0x700180b134` | bound bit getter: allocates `0x10` functor, reads bit 17 at +0 | I |
| `0x700180b19c` | bound bit setter: allocates `0x10` functor, writes bit 17 at +0 | I |
| `0x700180b20c` | bound bit getter: allocates `0x10` functor, reads bit 18 at +0 | I |
| `0x700180b274` | bound bit setter: allocates `0x10` functor, writes bit 18 at +0 | I |
| `0x700180b2e4` | bound bit getter: allocates `0x10` functor, reads bit 19 at +0 | I |
| `0x700180b34c` | bound bit setter: allocates `0x10` functor, writes bit 19 at +0 | I |
| `0x700180b3bc` | bound bit getter: allocates `0x10` functor, reads bit 20 at +0 | I |
| `0x700180b424` | bound bit setter: allocates `0x10` functor, writes bit 20 at +0 | I |
| `0x700180b494` | bound bit getter: allocates `0x10` functor, reads bit 21 at +0 | I |
| `0x700180b4fc` | bound bit setter: allocates `0x10` functor, writes bit 21 at +0 | I |
| `0x700180b56c` | bound bit getter: allocates `0x10` functor, reads bit 22 at +0 | I |
| `0x700180b5d4` | bound bit setter: allocates `0x10` functor, writes bit 22 at +0 | I |
| `0x700180b644` | bound bit getter: allocates `0x10` functor, reads bit 23 at +0 | I |
| `0x700180b6ac` | bound bit setter: allocates `0x10` functor, writes bit 23 at +0 | I |
| `0x700180b71c` | bound bit getter: allocates `0x10` functor, reads bit 24 at +3 | I |
| `0x700180b784` | bound bit setter: allocates `0x10` functor, writes bit 24 at +0 | I |
| `0x700180b7f4` | bound bit getter: allocates `0x10` functor, reads bit 25 at +0 | I |
| `0x700180b85c` | bound bit setter: allocates `0x10` functor, writes bit 25 at +0 | I |
| `0x700180b8cc` | bound bit getter: allocates `0x10` functor, reads bit 26 at +0 | I |
| `0x700180b934` | bound bit setter: allocates `0x10` functor, writes bit 26 at +0 | I |
| `0x700180b9a4` | bound bit getter: allocates `0x10` functor, reads bit 27 at +0 | I |
| `0x700180ba0c` | bound bit setter: allocates `0x10` functor, writes bit 27 at +0 | I |
| `0x700180ba7c` | bound bit getter: allocates `0x10` functor, reads bit 28 at +0 | I |
| `0x700180bae4` | bound bit setter: allocates `0x10` functor, writes bit 28 at +0 | I |
| `0x700180bb54` | bound bit getter: allocates `0x10` functor, reads bit 29 at +0 | I |
| `0x700180bbbc` | bound bit setter: allocates `0x10` functor, writes bit 29 at +0 | I |
| `0x700180bc2c` | bound bit getter: allocates `0x10` functor, reads bit 30 at +0 | I |
| `0x700180bc94` | bound bit setter: allocates `0x10` functor, writes bit 30 at +0 | I |
| `0x700180bd04` | bound bit getter: allocates `0x10` functor, reads bit 31 at +0 | I |
| `0x700180bd6c` | allocates a `0x10` functor with vtable `0x700224a618` and captured pointer | I |
| `0x700180c0a0` | decodes a record byte via 12-way table dispatch, stores via `f_7000df0dd4` | I |
| `0x700180cb48` | bound property getter: allocates `0x10` functor, reads byte +0 | I |
| `0x700180cbac` | bound property setter: allocates `0x10` functor, writes byte +0 | I |
| `0x700180cc14` | bound property getter: allocates `0x10` functor, reads byte +1 | I |
| `0x700180cc78` | bound property setter: allocates `0x10` functor, writes byte +1 | I |
| `0x700180cce0` | bound property getter: allocates `0x10` functor, reads byte +2 | I |
| `0x700180cd44` | bound property setter: allocates `0x10` functor, writes byte +2 | I |
| `0x700180cdac` | bound property getter: allocates `0x10` functor, reads byte +3 | I |
| `0x700180ce10` | bound property setter: allocates `0x10` functor, writes byte +3 | I |
| `0x700180ce78` | bound property getter: allocates `0x10` functor, reads byte +4 | I |
| `0x700180cedc` | bound property setter: allocates `0x10` functor, writes byte +4 | I |
| `0x700180cf44` | bound property getter: allocates `0x10` functor, reads byte +5 | I |
| `0x700180cfa8` | bound property setter: allocates `0x10` functor, writes byte +5 | I |
| `0x700180d010` | bound property getter: allocates `0x10` functor, reads byte +6 | I |
| `0x700180d074` | bound property setter: allocates `0x10` functor, writes byte +6 | I |
| `0x700180d0dc` | bound property getter: allocates `0x10` functor, reads byte +7 | I |
| `0x700180d140` | bound property setter: allocates `0x10` functor, writes byte +7 | I |
| `0x700180d1a8` | bound property getter: allocates `0x10` functor, reads byte +8 | I |
| `0x700180d20c` | bound property setter: allocates `0x10` functor, writes byte +8 | I |
| `0x700180d274` | bound property getter: allocates `0x10` functor, reads byte +9 | I |
| `0x700180d2d8` | bound property setter: allocates `0x10` functor, writes byte +9 | I |
| `0x700180d340` | bound property getter: allocates `0x10` functor, reads byte `+0xa` | I |
| `0x700180d3a4` | bound property setter: allocates `0x10` functor, writes byte `+0xa` | I |
| `0x700180d40c` | bound property getter: allocates `0x10` functor, reads byte `+0xb` | I |
| `0x700180d470` | bound property setter: allocates `0x10` functor, writes byte `+0xb` | I |
| `0x700180d4d4` | opens `schedule_constants.bin` via `f_700180d4f8` after `f_700180d72c` | C |
| `0x700180d5c4` | returns whether the 64-bit value at +0 is non-zero | I |
| `0x700180d5f4` | gathers bytes +0,+1,+8,+9 and calls `f_7001813730` | I |
| `0x700180d61c` | gathers bytes `+0xa`/`+0xb`/+8/+9, calls `f_7001813730`, adds 1 | I |
| `0x700180d648` | gathers bytes `+0x10`/`+0x11`/+8/+9, calls `f_7001813730`, adds 1 | I |
| `0x700180d674` | gathers bytes `+0x6`/`+0x7`/+8/+9, calls `f_7001813730`, adds 1 | I |
| `0x700180d6a0` | gathers bytes `+0xc`..`+0xf` with LD16 at `+0x12`, calls `f_7001813820` | I |
| `0x700180d6d4` | gathers bytes `+0x2`/`+0x3`/+8/+9, calls `f_7001813730`, adds 1 | I |
| `0x700180d700` | gathers bytes `+0x4`/`+0x5`/+8/+9, calls `f_7001813730` | I |
| `0x700180d738` | constructor: zeroes +0, +8 and `+0x10` of the object | I |
| `0x700180da90` | decodes a `0x12`-size record through `f_7000df0e34` and `f_7000df0d20` | I |
| `0x700180dee0` | decodes the record at `+0x1f0`, compares its field count with 0xc | I |
| `0x700180e028` | initialises a record: `0xffff` and `0xff` sentinels, zeroed fields | I |
| `0x700180e054` | maps `x0` (<=`0x95`) to a table entry at `+0xa48` | I |
| `0x700180e0a0` | maps `x0` (<=`0x95`) to a table entry at `+0xa48` | I |
| `0x700180e0ec` | returns byte at `x0`+`x1`+2 when (`x1` & `0xfc`) is zero | I |
| `0x700180e108` | stores byte `x2` at `x0`+`x1`+2 when (`x1` & `0xfc`) is zero | I |
| `0x700180e120` | copies `0x10` bytes into `+0xf` with strncpy, then terminates | C |
| `0x700180e150` | copies `0x10` bytes into `+0x1f` with strncpy, then terminates | C |
| `0x700180e1f0` | parses `0x20`-byte records, tag lookup, logs failures via puts | I |
| `0x700180e4d8` | maps `x0` (<=`0x1d`) to a table entry at `+0xbf8` | I |
| `0x700180e51c` | maps `x0` (<=`0x1d`) to a table entry at `+0xbf8` | I |
| `0x700180e560` | reads 16-bit entry `x0`+(`x1`&`0xff`)*2, else `0xffff` | I |
| `0x700180e580` | writes `x2` to 16-bit entry `x0`+(`x1`&`0xff`)*2 | I |
| `0x700180e59c` | returns 32-bit entry `x0`+(`x1`&`0xff`)*4, else zero | I |
| `0x700180e5b8` | copies 0xf bytes into `+0x8`, clearing `+0x24` | C |
| `0x700180e5d0` | copies 0xf bytes into `+0x8`, clearing `+0x34` | C |
| `0x700180e5e8` | zeroes 32-bit entry `x0`+(`x1`&`0xff`)*4, tail-calls `f_700180ea4c` | I |
| `0x700180e620` | initialises the object: clears +0..`+0x45`, stores count `+0x20` | I |
| `0x700180e920` | decodes a 9-entry tag table, builds `0x20`-byte text at `+0xd98` | I |
| `0x700180eaa0` | parses an award-struct table, logging failures with puts | I |
| `0x700180eef0` | returns whether the 64-bit value at +0 is non-zero | I |
| `0x700180ef20` | returns whether the 64-bit value at +0 is non-zero | I |
| `0x700180ef50` | initialises an 80-entry array by calling `f_700180e598` repeatedly | I |
| `0x700180f368` | subtracts `0x19` from `x2`, indexes a jump table, writes 16-bit value | I |
| `0x700180f450` | subtracts `0x19` from `x2`, indexes table `+0x5ae` into `x4` out-param | I |
| `0x700180f528` | subtracts `0x19` from `x2`, indexes table `+0x5b3` into `x4` out-param | I |
| `0x700180f600` | returns whether the 64-bit value at +0 is non-zero | I |
| `0x700180f630` | returns whether the 64-bit value at +0 is non-zero | I |
| `0x700180f660` | resolves a `0x1d`-indexed record with mask checks into the `x3` out-param | I |
| `0x700180f6dc` | resolves a `0x1d`-indexed record with mask checks into the `x3` out-param | I |
| `0x700180f7e0` | parses records with tag lookup, logs failures, builds `0x20`-byte text | I |
| `0x700180fe30` | parses `D_TMP_STBS_INFO` records, logging failures with puts | I |
| `0x7001810104` | initialises a stats record: `0xffff`/0 fills, then loads tables | I |
| `0x70018102e0` | decodes a 6-field record via `f_7000df0aa0` and `f_7000df0d00` | I |
| `0x70018103d0` | parses `D_SBS_PITCHERS` records, logging failures via puts | I |
| `0x7001810660` | parses `D_SBS_PITCHERS` records, logging failures via puts | I |
| `0x70018108f0` | parses `D_TMP_STBS_INFO` records with `f_7000df0d40`, logs via puts | I |
| `0x7001810c20` | clears the `0xa750`-byte block at `+0x11000`, then memsets | C |
| `0x7001810cd8` | destroys sub-objects at `+0x10`..`+0x3dc` via `f_70018103c8` | I |
| `0x7001810f1c` | zeroes buffers with memset `0x1a08` then `0x7fd4` | C |
| `0x70018113c4` | fetches the value at `+0xf88` through the out-arg, returns success | I |
| `0x70018113ec` | fetches the pointer at `+0xf88` and stores its target through `x0` | I |
| `0x7001811414` | resolves `x1`<=`0x5e` and `x2`<=`0xbd` to a record, returns bool | I |
| `0x7001811478` | resolves `x1`<=`0x5e` and `x2`<=`0xbd` to a record, returns bool | I |
| `0x70018114e4` | resolves `x1`<=`0x5e` and `x2`<=`0xbd` to a record, returns bool | I |
| `0x7001811548` | resolves `x1`<=`0x5e` and `x2`<=`0xbd` to a record, returns bool | I |
| `0x70018115ac` | stores `x3` into a `0x2f8`-stride row at column `x2` | I |
| `0x70018115d4` | reads 32-bit entry at `0xda0000`/`0x99e0` plus `x1`*4 | I |
| `0x70018115fc` | writes `x2` at `0xda0000`/`0x99e0` plus `x1`*4 | I |
| `0x700181161c` | writes `x0` + `x1`*`0x3e8` through the `x2` out-arg | I |
| `0x7001811658` | writes `x0` + `x1`*`0x12` through the `x2` out-arg | I |
| `0x7001811694` | writes `x0` + `x1`*`0x12` through the `x2` out-arg | I |
| `0x70018116d0` | parses `D_SBS_PITCHERS` records, tag lookup, logs failures via puts | I |
| `0x70018118e0` | writes `x0` + `x1`*16 through the `x2` out-arg when `x1`<=`0x27` | I |
| `0x700181190c` | writes `x0` + `x1`*0xc through `x2` out-arg when `x1`<=`0x1d` | I |
| `0x70018119b0` | maps index `x0` (<=0xb) through table `+0x604`, adjusts by mask | I |
| `0x7001811a40` | scans the 16-bit slot mask, calling `f_7001824f80` and `f_70018263f8` | I |
| `0x7001811bf0` | walks the mask via the `+0xda8` loader, returns a byte | I |
| `0x7001811df0` | validates two ids via `f_70018260f0`, then resolves sub-records | I |
| `0x7001812470` | looks up a record through `f_7001811bf0`, returns value minus `0x23` | I |
| `0x7001812550` | calls `f_7001812190` and returns the byte it wrote to the stack | I |
| `0x7001812590` | reads two values, returns a signed 16-bit difference | I |
| `0x7001812610` | calls `f_7001812190` and returns the 32-bit value it wrote | I |
| `0x7001812650` | walks the set bits of two masks through table `+0x604` | I |
| `0x70018127d0` | iterates every set bit of the slot mask, calling `f_7001811df0` | I |
| `0x70018128c0` | validates two ids via `f_70018260f0`, then scans the mask | I |
| `0x7001812b50` | sums the four bytes written by `f_7001811df0`, returns sum minus 1 | I |
| `0x7001812bb0` | sums the eight bytes written by `f_7001811df0`, returns sum minus 1 | I |
| `0x7001812c40` | calls `f_7001812190` with two out-params and compares them | I |
| `0x7001812c90` | calls `f_7001812190` and `f_7001812d20`, returns whether both succeed | I |
| `0x7001812d20` | 16-way jump-table dispatch on `x0`, then calls record loaders | I |
| `0x7001813690` | calls `f_7001811bf0`(`x2`,`x3`), compares `x0` float to 1, returns 1 | I |
| `0x7001813730` | blends `x1` bits, subtracts two floats, calls `f_7001824f80` and `f_70018263f8` | I |
| `0x7001813820` | dispatches to four handlers via tail calls `f_7001814330`/`f_7001814404`/`f_7001813b08`/`f_7001813b4c` | I |
| `0x7001813b08` | zeroes record fields +4..`+0x32` after call `f_70017e13f0` | I |
| `0x7001813b4c` | zeroes record fields +4..`+0x32` after call `f_70017e13f8` | I |
| `0x7001814120` | formats one argument through four `f_7000df0`* helpers, switch dispatch | I |
| `0x700181660c` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x4` | I |
| `0x7001816670` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x4` | I |
| `0x70018166d8` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x6` | I |
| `0x700181673c` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x6` | I |
| `0x70018167a4` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x8` | I |
| `0x7001816808` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x8` | I |
| `0x7001816870` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0xa` | I |
| `0x70018168d4` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0xa` | I |
| `0x700181693c` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0xc` | I |
| `0x70018169a0` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0xc` | I |
| `0x7001816a08` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0xe` | I |
| `0x7001816a6c` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0xe` | I |
| `0x7001816ad4` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x10` | I |
| `0x7001816b38` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x10` | I |
| `0x7001816ba0` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x12` | I |
| `0x7001816c04` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x12` | I |
| `0x7001816c6c` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x14` | I |
| `0x7001816cd0` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x14` | I |
| `0x7001816d38` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x16` | I |
| `0x7001816d9c` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x16` | I |
| `0x7001816e04` | getter thunk: new(`0x10`) reference, reads 16-bit field at `+0x18` | I |
| `0x7001816e68` | setter thunk: new(`0x10`) reference, writes 16-bit field at `+0x18` | I |
| `0x7001816ed0` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1a` | I |
| `0x7001816f34` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1a` | I |
| `0x7001816f9c` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1b` | I |
| `0x7001817000` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1b` | I |
| `0x7001817068` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1c` | I |
| `0x70018170cc` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1c` | I |
| `0x7001817134` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1d` | I |
| `0x7001817198` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1d` | I |
| `0x7001817200` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1e` | I |
| `0x7001817264` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1e` | I |
| `0x70018172cc` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x1f` | I |
| `0x7001817330` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x1f` | I |
| `0x7001817398` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x20` | I |
| `0x70018173fc` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x20` | I |
| `0x7001817464` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x21` | I |
| `0x70018174c8` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x21` | I |
| `0x7001817530` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x22` | I |
| `0x7001817594` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x22` | I |
| `0x70018175fc` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x23` | I |
| `0x7001817660` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x23` | I |
| `0x70018176c8` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x24` | I |
| `0x700181772c` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x24` | I |
| `0x7001817794` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x25` | I |
| `0x70018177f8` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x25` | I |
| `0x7001817860` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x26` | I |
| `0x70018178c4` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x26` | I |
| `0x700181792c` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x27` | I |
| `0x7001817990` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x27` | I |
| `0x70018179f8` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x28` | I |
| `0x7001817a5c` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x28` | I |
| `0x7001817ac4` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x29` | I |
| `0x7001817b28` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x29` | I |
| `0x7001817b90` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2a` | I |
| `0x7001817bf4` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2a` | I |
| `0x7001817c5c` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2b` | I |
| `0x7001817cc0` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2b` | I |
| `0x7001817d28` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2c` | I |
| `0x7001817d8c` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2c` | I |
| `0x7001817df4` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2d` | I |
| `0x7001817e58` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2d` | I |
| `0x7001817ec0` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2e` | I |
| `0x7001817f24` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2e` | I |
| `0x7001817f8c` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x2f` | I |
| `0x7001817ff0` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x2f` | I |
| `0x7001818058` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x30` | I |
| `0x70018180bc` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x30` | I |
| `0x7001818124` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x31` | I |
| `0x7001818188` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x31` | I |
| `0x70018181f0` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x32` | I |
| `0x7001818254` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x32` | I |
| `0x70018182bc` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x33` | I |
| `0x7001818320` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x33` | I |
| `0x7001818388` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x34` | I |
| `0x70018183ec` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x34` | I |
| `0x7001818454` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x35` | I |
| `0x70018184b8` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x35` | I |
| `0x7001818520` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x36` | I |
| `0x7001818584` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x36` | I |
| `0x70018185ec` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x37` | I |
| `0x7001818650` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x37` | I |
| `0x70018186b8` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x38` | I |
| `0x700181871c` | setter thunk: new(`0x10`) reference, writes 8-bit field at `+0x38` | I |
| `0x7001818784` | getter thunk: new(`0x10`) reference, reads 8-bit field at `+0x39` | I |
| `0x70018187e8` | setter thunk for `+0x39`: new(`0x10`) reference then throws unsupported access | I |
| `0x70018188f4` | zero-initialises record fields at +0,+8,`+0x18`,`+0x28` and byte `+0x38` | I |
| `0x700181890c` | copies `0x39`-byte record from `x1` to `x0` | I |
| `0x7001818938` | duplicate of `0x70018188f4`: zero-initialises same `0x39`-byte record | I |
| `0x7001818950` | stores owner at `+0x30`, calls virtual [vtable`+0x88`], stores byte `+0x38` | I |
| `0x7001818988` | indexed getter: byte index <=5, returns slot at `x0`+`x1`*8 | I |
| `0x70018189b8` | duplicate getter: byte index <=5, returns slot at `x0`+`x1`*8 | I |
| `0x70018189e8` | indexed setter: stores pointer in slot <=5 and 16-bit count `+0x152` | I |
| `0x7001818a30` | rejects null args then builds message via `f_7000df1b00`/`f_7000df1d00`/`f_7000df1d30` | I |
| `0x7001818fb4` | calls `f_70017e296c`, conditionally `f_700181907c`, advances by `0x1a8` | I |
| `0x700181907c` | memcpy two `0x1a8`-byte blocks from `x19` to `x20` | I |
| `0x70018190f0` | iterates elements calling `f_70018c1360` then `f_70018c16b0` | I |
| `0x70018193e0` | seeds vector float 1.0, calls `f_70018c1360` then `f_70018190f0`/`f_70018c16b0` | I |
| `0x70018195d4` | range-checks two indices <=3, writes byte to table `+0x198` from `x4` | I |
| `0x7001819648` | switch on table byte `+0x664` (index <=5), returns byte at `+0x190` | I |
| `0x70018196e4` | returns byte at `+0x198` indexed by `x1` when `x1`<=3, else 0 | I |
| `0x7001819704` | range-checks (index-5)<=`0x3a`, table switch returns `0xc350`/`0x4240` | I |
| `0x7001819798` | index <=5 table lookup via `f_7001819704`, selects one of two results | I |
| `0x7001819908` | strncpy 15 bytes into `+0x15c` and terminates at `+0x16b` | I |
| `0x7001819934` | strncpy 15 bytes into `+0x16c` and terminates at `+0x17b` | I |
| `0x7001819960` | returns byte at `+0x17c` indexed by `x1` (<=3), else `0xff` | I |
| `0x7001819980` | returns byte at `+0x184` indexed by `x1` (<=3), else `0xff` | I |
| `0x70018199a0` | returns byte at `+0x18c` indexed by `x1` (<=3), else `0xff` | I |
| `0x70018199c0` | returns byte at `+0x194` (index <=3) else `0xff`, tail `f_70017e2a50` | I |
| `0x7001819a10` | builds string record: sentinel `0xffff` at `+0x10`, tail `f_7001820b4c` | I |
| `0x7001819a64` | initialises record: `0xffff` at `+0x10`, zeroes field, tail `f_7001820b4c` | I |
| `0x7001819a9c` | stores byte to `+0x578` when index <=`0x1d` | I |
| `0x7001819ab8` | sums byte counters at `+0x11`/`+0x11c`/`+0x227`/`+0x332` and tests total | I |
| `0x7001819bcc` | adds six byte counters `+0x11`..`+0x548`, returns base+sum | I |
| `0x7001819cd0` | one-time table init via `__cxa_guard_acquire`, entry stride `0x10b` at `+0xff0` | C |
| `0x7001819d80` | returns table entry at `+0xff0` (stride `0x10b`) for index <=`0x1d` | I |
| `0x7001819dc0` | duplicate of `0x7001819d80`: table entry at `+0xff0`, stride `0x10b` | I |
| `0x7001819e00` | checks key byte `+0x11` against table, stores pointer at `+0x570` | I |
| `0x700181a144` | copies 15-byte string from `x1` and terminates at `+0xf` | I |
| `0x700181a5a8` | compares key `LD32[+0x1c]`, tail `f_7001820d00` or `f_7001820b58` | I |
| `0x700181a698` | zeroes `0x40`-byte record fields, stores pointer at +0, virtual call | I |
| `0x700181a730` | compares 64-bit key after virtual [vtable`+0x38`], calls `f_70018450e8` | I |
| `0x700181a7e8` | hot getter: count `+0x38` bounds-check, record at `+0x10` + idx*`0x138` | I |
| `0x700181a850` | virtual [vtable`+0x10`] into temp then tail-call [vtable`+0x28`] | I |
| `0x700181a8cc` | bounds-check count `+0x40`, returns record at `+0x18` + idx*`0x1a8` | I |
| `0x700181a904` | bounds-check `+0x40`, returns record at `+0x18` + clamped idx*`0x550` | I |
| `0x700181a970` | loops virtual count from [vtable`+0x38`], calls `f_700183aef0` per entry | I |
| `0x700181aa00` | same loop as `0x700181a970` without direct callee: virtual [vtable`+0x38`] iteration | I |
| `0x700181aa90` | virtual [vtable`+0x40`] then reads `+0x40`, `+0x3c`, `+0x28` chain | I |
| `0x700181ab38` | memsets `0x1e8`-byte records (stride `0x550`) via `f_700185d214` | I |
| `0x700181aba8` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181abe8` | duplicate of `0x700181aba8`: index guard vs `+0x3c`, record pointer stride `0x550` | I |
| `0x700181ac28` | bounds-checks index <=`0x1d` then tail `f_7001838580` on slot `+0x48` | I |
| `0x700181ac54` | returns slot at `+0x48` + `x1`*8 when index <=`0x1d`, else 0 | I |
| `0x700181ac8c` | bounds-checks index <=`0x1d` then tail `f_70018385d0` on slot `+0x48` | I |
| `0x700181acb8` | returns slot at `+0x48` + `x1`*8 when index <=`0x1d`, else 0 (twin) | I |
| `0x700181acf0` | signed index check vs `+0x3c`, returns pointer from `+0x8` array | I |
| `0x700181ad34` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181ad74` | signed index check vs `+0x3c`, returns pointer from `+0x8` array (53 callers) | I |
| `0x700181adb8` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181adf8` | index guard then tail `f_700185d9b0` on record `+0x8` + idx*`0x550` | I |
| `0x700181ae2c` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181ae6c` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181aeac` | signed index guard vs `+0x3c`; stores pointer from `+0x8` array | I |
| `0x700181aeec` | signed index guard vs `+0x3c`; stores pointer from `+0x8` array | I |
| `0x700181af2c` | signed index guard vs `+0x3c`; stores pointer from `+0x8` array | I |
| `0x700181af70` | returns slot at `+0x138` + `x1`*8 when index <=`0x1d`, else 0 | I |
| `0x700181afa8` | bounds-checks index <=`0x1d` then tail `f_7001838600` on slot `+0x48` | I |
| `0x700181afd4` | bounds-checks index <=`0x1d` then tail `f_700183862c` on slot `+0x48` | I |
| `0x700181b000` | scans slots `0xced`..`0xd00`/`0xd01` for free entry via `f_70018450e8` | I |
| `0x700181b140` | allocates `0x28`-byte nodes with `MemAlign` into `+0xd00` table, clears via `f_700185d214` | C |
| `0x700181b370` | walks records at `+0x48` (stride `0x550`), clears via `f_700185d214` and `f_7001838538` | I |
| `0x700181b4c0` | roster load: flags `+0x44`, allocates via `f_700055a820`, fills `f_700185d104`, then `f_700181b140` | C |
| `0x700181bbb0` | walks entries via virtual [vtable`+0x38`], calls `f_70018450e8` per index | I |
| `0x700181bc60` | loops `+0x738` list calling `f_700181bd60` and `f_7001828354` | I |
| `0x700181bd60` | validates record header `0xd06` at `+0x98`, dispatches to `f_7001828`* helpers | I |
| `0x700181bfe0` | logs Failed to open `%s` when bit set, memcpy records, `f_700185d024` | C |
| `0x700181c0b0` | walks virtual count, calls `f_7001843de8` and `f_700183bb94`, tail `f_700181ab38` | I |
| `0x700181c1b0` | loops index 2..count(`+0x3c`) calling `f_7001858dac` per record | I |
| `0x700181c280` | checks `+0x98` word, copies fields via `f_700184abb4` and `f_700184aca0` | I |
| `0x700181c784` | copies field at record(`x1`)`+0x50` via `f_700184aca0`, stride `0x550` | I |
| `0x700181c7b4` | signed index check vs `+0x3c`, returns pointer from `+0x8` array | I |
| `0x700181c7f8` | signed index check vs `+0x3c` then tail `f_700185d214` on record stride `0x550` | I |
| `0x700181c884` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181c8c4` | byte index (`x1`&`0xff`) returns record at `+0x8` + idx*`0x550` | I |
| `0x700181c8f8` | index guard vs count `+0x3c`; stores record pointer (stride `0x550`) or 0 | I |
| `0x700181c938` | byte index (`x1`&`0xff`) returns record at `+0x8` + idx*`0x550` (twin) | I |
| `0x700181c96c` | signed index guard vs `+0x3c`; stores pointer from `+0x8` array | I |
| `0x700181c9b0` | compares record via virtual [vtable`+0x38`], then calls `f_70018450e8` | I |
| `0x700181ca80` | reads pointer at `+0xe58` and tail-calls `f_7001833900` with it | I |
| `0x700181caa4` | stores 32-bit `x2` through pointer at `+0x1e8` or `+0x1e0` | I |
| `0x700181cac4` | checks mode word at `+0x6a0` <=1, tail `f_700184abb4` on record`+0x50` | I |
| `0x700181cb1c` | copies field at record(`x1`)`+0x50` via `f_700184abb4`, stride `0x550` | I |
| `0x700181cb64` | index from `+0x6a0` checked vs count `+0x3c`, tail `f_700184abb4` | I |
| `0x700181cbdc` | byte index from `+0x1d8` selects record, tail `f_700184aca0` at `+0x50` | I |
| `0x700181cc14` | stores bit `x1` into byte array at `+0x28`, index <=1 | I |
| `0x700181cc30` | reads flag byte at `+0x9f1`+`x0` (index <=1), returns nonzero | I |
| `0x700181cc60` | sets loaded flag `+0x44`, virtual [vtable`+0xb8`], loops `0x50` records via `f_700181cdc0` | I |
| `0x700181cd80` | loops index 0..`0x4f` calling `f_700181cdc0` | I |
| `0x700181cdc0` | builds one record: virtual [vtable`+0x10`] then `f_700183350c`..`f_70018338b4` | I |
| `0x700181d1b0` | writes 1,0,0 to flags at `+0x788`/`+0x6a0`/`+0x1e0` | I |
| `0x700181d298` | copies byte `+0xc` to `+0x1d8`, derives `+0x6a0` flag and `+0x788` | I |
| `0x700181d2cc` | tail `f_70005e6830`(`0x122`, pointer at `+0x38`, 0, 3) | I |
| `0x700181e700` | iterates `+0x738` list calling `f_70018284a4`, `f_70018284e4`, `f_7001828524` | I |
| `0x700181e810` | iterates `+0x738` list guarded by pointer `+0x6c0`, calls `f_70018443e8` | I |
| `0x700181e8e0` | opens file via `f_700181dfe0`, then activates roster via `f_700181e700` | C |
| `0x700181e920` | sets 12-bit tag at +0 (mask `0xfff`), clears +4, tail `f_700181e950` | I |
| `0x700181e990` | formats message with `f_7000df1b00`/`f_7000df1d30` then prints with puts | C |
| `0x700181f264` | getter thunk: new(`0x10`) reference, returns low 12 bits of word +0 | I |
| `0x700181f2cc` | setter thunk: new(`0x10`) reference, writes low 12 bits of word +0 | I |
| `0x700181f33c` | getter thunk: new(`0x10`) reference, returns bits 12+ of word +0 | I |
| `0x700181f3a4` | setter thunk: new(`0x10`) reference, writes 32-bit +0 and 16-bit +4 | I |
| `0x700181f42c` | getter thunk: new(`0x10`) reference, returns 7-bit field at +2 | I |
| `0x700181f494` | setter thunk: new(`0x10`) reference, writes 32-bit +0 and 16-bit +4 (second) | I |
| `0x700181f51c` | vtable slot 2 getter: allocates `0x10` proxy, extracts bits 23-28, tails `f_70005b19d0` | I |
| `0x700181f584` | vtable slot 2: allocates `0x10`, stores dword at +0, word at +4 | I |
| `0x700181f60c` | vtable slot 2 getter: allocates `0x10`, extracts 3-bit field at bit 29 | I |
| `0x700181f674` | vtable slot 2: allocates `0x10`, stores 6-byte value at +0 and +4 | I |
| `0x700181f6f8` | vtable slot 2 getter: allocates `0x10`, returns low 5 bits of +4 | I |
| `0x700181f760` | vtable slot 2: allocates `0x10`, stores 48-bit value at +0 and +4 | I |
| `0x700181f7e8` | vtable slot 2 getter: allocates `0x10`, extracts bits 5-10 of +4 | I |
| `0x700181f850` | vtable slot 2: allocates `0x10`, stores dword at +0, word at +4 | I |
| `0x700181f8d8` | vtable slot 2 getter: allocates `0x10`, extracts 21 bits from +4 | I |
| `0x700181f940` | bit-field writer: packs `x10` into `0x7ff` bits and stores word at +4 | I |
| `0x700181f9c0` | compares floats at `+0x8` of both arguments, returns ordered 0/1 | I |
| `0x700181f9f0` | compares floats at `+0x8`, returns 0/1, tails `f_70018200f0` | I |
| `0x700181fa24` | calls `f_7001820284` then tail-calls `f_70018202f0` | I |
| `0x700181fa4c` | validates handle byte at most `0xc7`, writes token through `x1`, returns 0 | I |
| `0x700181fa94` | validates handle byte at most `0xc7`, writes token through `x1`, returns 0 | I |
| `0x700181fadc` | copies 32 bytes from `+0x50`/`+0x60` to `+0x1d8`/`+0x1e8`, runs three sub-inits | I |
| `0x700181ff40` | range-checks arguments, reads dword at `x1`, formats via `f_7000df0aa0` family | I |
| `0x7001820284` | initialises sub-objects at `+0x58`, `+0x78` and `+0x16c`, clears `+0x1f` | I |
| `0x70018202f0` | links `+0x50` to `+0x58`, initialises `+0x78` and `+0x1c4` sub-objects | I |
| `0x700182034c` | writes global at `+0xb70` into `x0`, returns whether non-zero | I |
| `0x700182037c` | writes global at `+0xb70` into `x0`, returns whether non-zero | I |
| `0x70018203ac` | returns byte at `x0`+index when index at most `0x1d`, else `0x1e` | I |
| `0x70018203c4` | stores byte `x2` at `x0`+index when index at most `0x1d` | I |
| `0x70018203d4` | returns byte at `x0`+index`+0x1e` when index at most `0x1d` | I |
| `0x70018203f0` | stores byte `x2` at `x0`+index`+0x1e`, then tails `f_7001820420` | I |
| `0x7001820470` | text-dumps a record through puts and `f_7000df1d30`/`f_7000df1d00` | C |
| `0x7001820748` | clears fields at `+0x0`, `+0x8`, `+0x18`, `+0x28` and `+0x38` | I |
| `0x7001820760` | clears fields `+0x0` to `+0x38` then tail-calls `f_7001820790` | I |
| `0x7001820a40` | range-checks arguments then serialises record via `f_7000df0aa0`/`f_7000df0ce0` | I |
| `0x7001820b58` | stores byte `x2` at `x0`+index when index at most 0xb | I |
| `0x7001820b68` | writes global at `+0xbc0` into `x0`, returns whether non-zero | I |
| `0x7001820b98` | when global `+0xbc0` set, dispatches through six callees after index check | I |
| `0x7001820d00` | returns byte at `x0`+index for index at most 0xb, tails `f_7001820d30` | I |
| `0x7001821300` | compares id at `x1` with descriptor `+0x78` field `+0x1c`, formats via `f_7000df0dd4` | I |
| `0x70018215d0` | matches id against descriptor at `+0x80`, calls `f_7000df0cc0` and `f_7000df0dd4` | I |
| `0x7001821690` | text-dumps a season record via puts and `f_7000df1d30` | C |
| `0x70018219b8` | matches id against descriptor at `+0x88`, formats via `f_7000df0ce0` | I |
| `0x7001821c00` | dispatches property lookup at descriptor `+0x90` to `f_7001821300`/`f_70018215d0` | I |
| `0x7001822978` | memsets `0x5c0` bytes at `+0x44` and clears header fields | C |
| `0x7001822a0c` | tests `x0`, `+0xb0` pointer and its first field, writes out-param, returns flag | I |
| `0x7001822a5c` | clears fields then memsets `0x578` bytes at `+0x44` | C |
| `0x7001822a8c` | computes entry at `x0`+`x1`*`0x54`+`x2`*12`+0x44`, reads word at `+0x26` | I |
| `0x7001822ab8` | returns `x0`+`x1`*`0x134`+`x2`*`0x2c+0xec` | I |
| `0x7001822ad0` | returns `x0`+`x1`*`0x134`+`x2`*`0x2c+0x354` | I |
| `0x7001822ae8` | copies an entry name with strncpy into the `x1`*0xe array, calls `f_700183eafc` | C |
| `0x7001822d54` | clears `0x48` bytes at `x0+0x5bc` | I |
| `0x7001822d70` | bounds-checks `x1` and `x2`, stores pointer and word at `+0x5bc`/`+0x5c4` | I |
| `0x7001822db0` | bounds-checks `x1`<=1 and `x2`<=2, then writes pointer via `x3` | I |
| `0x7001822e00` | maps codes `0x4f`..`0x62` via `+0x710` table, stores byte at `+0xe` | I |
| `0x7001822e88` | maps codes `0x2b`, `0x3e` and `0x54`, stores byte at `+0xe` | I |
| `0x7001822ef0` | copies `0x1c`-byte record from `x2` into `x0`+`x1`*`0x1c+0x604` | I |
| `0x7001822f18` | copies 3 bytes from `x2` into `x0`+2*`x1+0x63c` | I |
| `0x7001822f38` | returns pointer `x0`+`x1`*3`+0x63c`, index clamped to 1 | I |
| `0x7001822f50` | returns `x0`+`x1`*`0x40`+`x2`*16`+0x644` or null | I |
| `0x7001822f80` | large routine over entries at `+0x644`, calls `f_700185bc80` and `f_70018334c0` | I |
| `0x7001823560` | returns byte at `x0`+index`+0x6c4` for index at most `0x19` | I |
| `0x7001823580` | returns byte at `x0`+3*`x1`+`x2+0x6de` | I |
| `0x70018235b4` | stores byte `x2` at `x0`+3*`x1`+`x3+0x6de` | I |
| `0x70018235e0` | initialises `0x2b`-byte record: `0xffff` at `+0x1f`, `0xff` at `+0x21` | I |
| `0x7001823610` | writes global at `+0x140` into `x0`, returns whether non-zero | I |
| `0x7001823640` | writes global at `+0x140` into `x0`, returns whether non-zero | I |
| `0x7001823670` | tests byte at `x0`+index`+0xc` for index at most 2 | I |
| `0x7001823698` | returns byte at `x0`+2*`x1`+`x2+0x1b` | I |
| `0x70018236c4` | returns byte at `x0`+index`+0x17` for index at most 1 | I |
| `0x70018236e4` | returns byte at `x0`+index`+0x19` for index at most 1 | I |
| `0x7001823704` | returns byte at `x0`+index`+0xf` for index at most 2 | I |
| `0x7001823724` | returns byte at `x0`+index`+0x12` for index at most 2 | I |
| `0x7001823744` | returns byte at `x0`+index`+0x15` for index at most 1 | I |
| `0x7001823764` | returns byte at `x0`+2*`x1`+`x2+0x27` | I |
| `0x7001823790` | returns byte at `x0`+index`+0x23` for index at most 1 | I |
| `0x70018237b0` | returns byte at `x0`+index`+0x25` for index at most 1 | I |
| `0x70018237d0` | stores byte `x2` at `x0`+index`+0x23` for index at most 1 | I |
| `0x70018237e8` | stores byte `x2` at `x0`+index`+0x25` for index at most 1 | I |
| `0x7001823800` | returns dword at `x0`+4*index+4 for index at most 1 | I |
| `0x7001823820` | initialises `0x2b`-byte record: `0xffff` at `+0x1f`, `0xff` at `+0x21` | I |
| `0x7001823850` | stores byte `x3` at `x0`+2*`x1`+`x2+0x1b` | I |
| `0x7001823874` | stores byte `x3` at `x0`+2*`x1`+`x2+0x27` | I |
| `0x7001823898` | stores byte `x2` at `x0`+index`+0x17` for index at most 1 | I |
| `0x70018238b0` | stores byte `x2` at `x0`+index`+0x19` for index at most 1 | I |
| `0x70018238c8` | stores byte `x2` at `x0`+index`+0xf` for index at most 2 | I |
| `0x70018238e0` | stores low bit of `x2` at `x0`+index`+0xc` | I |
| `0x70018238fc` | stores byte `x2` at `x0`+index`+0x12` for index at most 2 | I |
| `0x7001823914` | stores dword `x2` at `x0`+4*index+4 for index at most 1 | I |
| `0x700182392c` | stores byte `x2` at `x0`+index`+0x15`, then tails `f_7001823960` | I |
| `0x7001823c80` | range-checks arguments then formats record through `f_7000df0aa0`/`f_7000df0d60` | I |
| `0x7001824b14` | loads global at `+0x350`, returns word at `+0x2c` or `+0x3c` | I |
| `0x7001824c18` | maps code `0x1b` to `0x63` via `+0x768` table, stores word at `+0x36`/`+0x38` | I |
| `0x7001824cbc` | initialises record: `0x519` at `+0x3c`, clears `+0x0` to `+0xe4` | I |
| `0x7001824d40` | resets global object fields and writes `0x519` and `0x7ea` constants | I |
| `0x7001824e54` | fills `+0xb0` to `+0xc2` with space bytes `0x20` | I |
| `0x7001824e70` | conditionally clears `+0x0`/`+0x10`, then clears `+0x10` and `+0x20` | I |
| `0x7001824e94` | returns byte at `x0`+`x2+0xba` when `x1` is `0x59` or `0x5a` | I |
| `0x7001824ed0` | stores byte `x3` at `x0`+`x2+0xba` when `x1` is `0x59` or `0x5a` | I |
| `0x7001824f08` | tests global at `+0x350` field `+0x3e` equals 3 | I |
| `0x7001824f30` | returns dword at `x0`+4*index for index at most 8 | I |
| `0x7001824f50` | compares and rewrites dword slot `x0`+4*index, stores `0x7ea` nearby | I |
| `0x7001824fa0` | sets flag 9 at `+0x42` when `x1`==4, writes code at `+0x3c` | I |
| `0x7001824ff0` | stores byte `x2` at `x0`+index`+0x92` for index at most `0x1d` | I |
| `0x7001825004` | checks `f_7001819ab8` bit and `+0x970` flag, returns a byte | I |
| `0x700182504c` | copies `0x27` bytes with strncpy and clears `+0x8`/`+0x18`/`+0xc4` | C |
| `0x7001825064` | sets or clears bit index in dword at `+0x28` | I |
| `0x70018250a0` | tests global `+0x350` field `+0x4d` against 0 and 1 | I |
| `0x7001825110` | switches mode at most 3 through `+0x7b1` table, returns byte at `+0x50` | I |
| `0x70018251a0` | switches mode at most 3 through `+0x7b5` table, stores byte at `+0x50` | I |
| `0x7001825230` | sets `+0x4d` and `+0x50` from the `x0` argument | I |
| `0x70018252a0` | guarded lazy init via `f_7001824cbc`, dispatches on `+0x28` bits 0-2 | C |
| `0x7001825660` | guarded lazy init via `f_7001824cbc`, reads bit flags at `+0x28` | C |
| `0x7001825c20` | extracts bits 0-3 of field `+0x28` after guarded init | C |
| `0x7001825e00` | returns `+0x5b` when (`+0x52` and `0xfe`) is 2, else 1 | I |
| `0x7001825e40` | tests (`+0x52` and `0xfe`) equals 2 | I |
| `0x7001825e70` | reads `+0x52` and `+0x5b`, calls `f_700180d5c4` and `f_700180d6a0` | I |
| `0x7001825f20` | calls `f_700180d5c4` and conditionally `f_700180d6d4` | I |
| `0x7001825f60` | tests `+0x51` equals 5 and `+0x52` equals 6 | I |
| `0x7001825fa0` | guarded init then compares `+0x52` via `f_700180d5c4` and `f_700180d6d4` | C |
| `0x7001826090` | tests byte `+0x52` equals 1 | I |
| `0x70018260c0` | tests byte `+0x52` equals 3 | I |
| `0x70018260f0` | tests byte `+0x52` in range 9 to 15 | I |
| `0x7001826120` | calls `f_700185c420` then reads global `+0x350` and `+0xda8` | I |
| `0x70018261d0` | reads global `+0x350`, indexes via `+0xfe0` table and `+0xda8` | I |
| `0x7001826280` | switches mode at most 3 through `+0x7b9` table, returns byte at `+0x50` | I |
| `0x7001826310` | returns `+0x54` when field `+0x3e` is 8, else 4 | I |
| `0x7001826340` | maps `+0x77` (at most 3) to 1+(v<<1), else 5 | I |
| `0x7001826380` | maps `+0x78` (at most 3) to 1+(v<<1), else 5 | I |
| `0x70018263c0` | maps `+0x79` (at most 2) to 1+(v<<1), else 7 | I |
| `0x70018263f8` | guarded one-time init, formats into buffer at `+0xfe8` via `f_7001c1fc20` | C |
| `0x70018264b8` | returns whether `x0` exceeds `0x6a3`, tails `f_70017e4710` | I |
| `0x70018264cc` | calls `f_70017e4990` then tail-calls `f_70017e49c4` | I |
| `0x70018264f4` | copies `0xb0` bytes, then fields at `+0xb0`/`+0xb8` and byte `+0x10a` | C |
| `0x7001826560` | validates handle at most `0x31` then writes token through `x1` | I |
| `0x70018265ac` | validates handle at most `0x31` then writes token through `x1` | I |
| `0x7001826600` | large constructor: initialises `+0x104000+0x61c` region, then tails `f_7001827f00` | I |
| `0x7001827d00` | memsets `0x708` bytes then inits sub-objects at `+0x708`/`+0x720`/`+0x9c0` | C |
| `0x7001827e14` | runs `f_700182b194` on five sub-objects at `+0xe6`, `+0x1cc`, `+0x2b2` | I |
| `0x7001827f00` | initialises `+0x104000+0x87c` and `+0x1a0000+0xbb0`, calls `f_7001851558` | I |
| `0x700182821c` | allocates via `MemAlign` `f_700055a820` and caches object at `+0xe0` | C |
| `0x7001828290` | validates id at most `0xd07` and builds pointer with `0x14f0000` offset | I |
| `0x70018282e0` | computes `x0`+id*`0x58+0x1a40000` into `x2` | I |
| `0x7001828318` | computes `x0`+id*`0x1a8+0x7c8` for id at most `0x2cf` | I |
| `0x7001828354` | bounds-checks ids `0x12b` and `0xc7` then writes pointer via `x3` | I |
| `0x70018283ac` | computes `x0`+id*`0x84+0xd0` for id at most `0xd06` | I |
| `0x70018283e8` | computes `x0`+id*`0x66+0xec8` for id at most `0xd06` | I |
| `0x7001828424` | computes element pointer `x0`+id*`0x66` for id at most `0xd06` | I |
| `0x7001828464` | computes element pointer `x0`+id*`0x66` for id at most `0xd06` | I |
| `0x70018284a4` | clears `x2`, returns `x0`+id*`0x58` element for id at most `0xd06` | I |
| `0x70018284e4` | clears `x2`, returns `x0`+id*`0xf4` element for id at most `0xd06` | I |
| `0x7001828524` | clears `x2`, returns `x0`+id*`0x58` element for id at most `0xd06` | I |
| `0x7001828564` | clears `x2`, returns `x0`+id*`0x70` element for id at most `0xd06` | I |
| `0x70018285a4` | clears `x2`, returns `x0`+id*`0x70` element for id at most `0xd06` | I |
| `0x70018285e4` | clears `x2`, returns `x0`+id*`0x70` element for id at most `0xd06` | I |
| `0x7001828624` | clears `x2`, returns `x0`+id*`0x1e` element for id at most `0xd06` | I |
| `0x7001828664` | clears `x2`, returns `x0`+id*`0xb0` element for id at most `0xd06` | I |
| `0x70018286a4` | clears `x2`, returns `x0`+id*`0xb0` element for id at most `0xd06` | I |
| `0x700182b194` | initialises record: `0xffff` at +0, `0xff` at +2, calls `f_700185275c` | I |
| `0x700182b610` | range-checks arguments then formats record via `f_7000df0aa0`/`f_7000df0d00` | I |
| `0x700182b820` | stores pointer at +0/`+0x8`/`+0x10`, calls `f_70017da440` on `+0x28` and `+0x38` | I |
| `0x700182b878` | packs constant fields `0x1b` and `0x4d` then calls `f_70017da45c` | I |
| `0x700182bbd0` | range-checks arguments then formats via `f_7000df0d40` and `f_7000df0ce0` | I |
| `0x700182bda0` | loops over the `0x6978`-size region calling `f_70018653b0`, then memsets | C |
| `0x700182be50` | initialises regions at `+0xb6d0` and `+0x7080` via `f_70018653d4` | I |
| `0x700182bf60` | text-dumps player transaction record at `+0xb6d0` via puts | C |
| `0x700182c740` | range-checks arguments then formats via `f_7000df0aa0` and `f_7000df0d00` | I |
| `0x700182ca90` | formats via `f_7000df0d20`/`f_7000df0ce0` then clears 5-byte out struct | I |
| `0x700182cb78` | writes dword at +0 and zero byte at +4, tails `f_700182cba0` | I |
| `0x700182cd9c` | memsets `0x150` bytes then stores tagged value at `+0x150` | C |
| `0x700182cdd0` | loops calling `f_700182cd9c` over an array after memsets | C |
| `0x700182ced0` | memclears a buffer then loops `0x64` times | C |
| `0x700182cfc0` | copies and clears string buffers with memcpy, memset and strncpy | C |
| `0x700182d170` | copies a sub-range with memcpy, length from byte at `x0`+`x2` | C |
| `0x700182d230` | compares `x1` against byte at `x0`+index and returns 0/1 | I |
| `0x700182d2a0` | searches byte table at `x0` for a match, handles `0x1e` boundary | I |
| `0x700182d5a0` | clears via `f_700182cd9c`, memcpy, stores bounds at `+0x80` and `+0x90` | C |
| `0x700182d7a0` | memsets `0x258` bytes, sets count at `+0x258`, calls `f_7001824b74` | C |
| `0x700182d870` | memsets `0x258` bytes, calls `f_7001824b74`, reads byte at `+0x96` | C |
| `0x700182d954` | clears byte at `x0`+`x1+0x78` and flag `+0x25c` | I |
| `0x700182d988` | tests byte at `x0`+`x1+0x78` is non-zero | I |
| `0x700182d9ac` | scans bytes and sets dword at `+0x258` to 0 or -1 | I |
| `0x700182da90` | iterates `0x6ae`-size records via pointer at `+0x900`, clearing fields | I |
| `0x700182db1c` | computes index arithmetic with `x0`*`0x60b7` mod `0x13`, tails `f_7000df0950` | I |
| `0x700182dc00` | text-dumps league leader record via puts and `f_7000df1d30` | C |
| `0x700182ddb0` | loops 20 times calling `f_70017e96a4` on records at stride `0xc0` | I |
| `0x700182e204` | bounds-checks type at most 9 then writes element pointer through `x3` | I |
| `0x700182e278` | bounds-checks type at most 9 then writes element pointer through `x3` | I |
| `0x700182e2f4` | bounds-checks type at most 9 then writes element pointer through `x3` | I |
| `0x700182e374` | writes global at `+0x828` into `x0`, returns whether non-zero | I |
| `0x700182e3ac` | calls `f_70018308a8` then tail-calls `f_7001830ae8` | I |
| `0x700182e3d4` | writes global at `+0x860` into `x0`, returns whether non-zero | I |
| `0x700182e410` | dispatches on index at most `0x1c`, calls `f_700185c9d0` and `f_700184c1e4` | I |
| `0x700182eaf0` | builds record text with strncpy and `f_700183e8e0`, `x0` set to `0x13` | C |
| `0x700182ee10` | strncpy into record, calls `f_700184e4bc`, then tails `f_700182f160` | C |
| `0x700182f160` | loops up to `0x1c` entries formatting names via `f_700185be70` | I |
| `0x700182f320` | formats entries via `f_700185be70`/`f_700185bc80` guarded by first byte | I |
| `0x700182f494` | validates byte at most `0x2d` then writes pointer with `+0x860` base | I |
| `0x700182f4f0` | formats a win/loss/save summary via `f_700185be70` and `f_70017cf010` | I |
| `0x700182f640` | formats entries via `f_700185be70`/`f_700185bc80` guarded by first byte | I |
| `0x700182f790` | formats entries via `f_700185be70`/`f_700185bc80` guarded by first byte | I |
| `0x700182f8e0` | formats entries via `f_700185be70`/`f_700185bc80` guarded by first byte | I |
| `0x700182fa30` | formats a summary via `f_700185be70` and `f_70017cefb0` | I |
| `0x700182fb90` | counts matching entries, calling `f_700185be70`/`f_700185bc80` per entry | I |
| `0x700182fc90` | iterates entries formatting each via `f_700185be70`/`f_700185bc80` | I |
| `0x700182fd84` | forwards five arguments to `f_700182f160` | I |
| `0x700182fdf0` | guards byte `+0x0`, calls `f_700185be70` and `f_700185bc80` | I |
| `0x700182ff50` | guards byte `+0x0`, calls four helpers incl `f_7001824b74` | I |
| `0x70018300e0` | loops comparing float difference, increments counter each pass | I |
| `0x7001830210` | guards byte `+0x0`, returns byte at `+0x6` | I |
| `0x7001830338` | one-time init via cxa guard, returns static at `+0x868` | C |
| `0x7001830398` | compares against one-time static, formats `0x20` bytes via `f_7000df0950` | I |
| `0x70018304a0` | writes record fields via df1d30 and prints with puts | C |
| `0x7001830724` | writes one 32-bit field, count 1, to serializer | I |
| `0x70018308a8` | iterates fixed-stride records calling `f_70017cee9c` | I |
| `0x7001830ae8` | clears byte, releases records via `f_70017ceec0` | I |
| `0x7001830d20` | installs pointers into globals `+0x2c8`, `+0xda8`, `+0x88340` | I |
| `0x7001830f30` | reads a `D_AWARD_WINNERS` record via df1590 and df15bc | C |
| `0x7001830fe4` | null-guards then tail-calls `f_7001831b70` on `D_AWARD_WINNERS` | C |
| `0x7001831000` | guards `x1` and `x3`, tail-calls `f_7001831030` for `D_PLYR_CONTRACT` | C |
| `0x700183158c` | guards `x1`, `x3`, `x4`, tail-calls `f_70018315b0` for `D_UNIFORM_HEADER` | C |
| `0x7001831b34` | clears *`x0`, then copies pointer found at `+0xe58` | I |
| `0x7001833428` | index under 0xa lookup, writes table entry to *`x2` | I |
| `0x7001833474` | index under 2 lookup, writes table entry to *`x2` | I |
| `0x70018334c0` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x700183350c` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833558` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x70018335a4` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x70018335f0` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x700183363c` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833688` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x70018336d4` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833720` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x700183376c` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x70018337b8` | two-level index checks `0x1b` and `0x4f`, writes entry to *`x3` | I |
| `0x700183381c` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833868` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x70018338b4` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833900` | index under `0x50` lookup, writes table entry to *`x2` | I |
| `0x7001833948` | index under `0x50` lookup used by at-bat event code | I |
| `0x7001833990` | index under 4 lookup, returns tagged value at `+0x10` and `+0x18` | I |
| `0x7001833a50` | writes `D_TEAM_TRD_BLK` record fields via df1d30 and puts | C |
| `0x7001833cf4` | zeroes 32-bit +0, byte `+0x34` and eight qwords from `+0x4` | I |
| `0x7001833f90` | writes one 32-bit field, size 4, then `f_7000df0950` | I |
| `0x70018340d0` | writes `D_SERIES_RECAP` record fields, prints via puts | C |
| `0x70018347c0` | writes `0x13`-byte field then tail-calls `f_7001834600` | I |
| `0x70018348f8` | calls `f_700181e910` then tail-calls `f_700181e920` | I |
| `0x7001834930` | queries id `0x14` via `f_7001824b74`, true when value is 4 | I |
| `0x7001834970` | resolves table entry through `f_70018450e8` into *`x2` | I |
| `0x7001834ac0` | resolves table entry through `f_70018450e8` into *`x2` | I |
| `0x7001834c10` | clears four qwords then copies 16 bytes from `x2` | I |
| `0x7001834f40` | compares field with global `+0x1c` then writes via df0dd4 | I |
| `0x7001835020` | writes `D_MLB_RECORD` record fields, prints via puts | C |
| `0x7001835508` | loads global pointer `+0x268` into *`x0`, returns non-null | I |
| `0x700183553c` | loads global pointer `+0x268` into *`x0`, returns non-null | I |
| `0x7001835570` | computes `0x28`-stride indexed address into *`x2` | I |
| `0x70018355c8` | computes `0x28`-stride indexed address, tail `f_700182b720` | I |
| `0x7001835624` | calls `f_700182b820` then tail-calls `f_700182b878` | I |
| `0x700183564c` | loads global pointer `+0x298` into *`x0`, returns non-null | I |
| `0x700183567c` | loads global pointer `+0x298` into *`x0`, returns non-null | I |
| `0x70018356ac` | writes 16-bit value into 2-byte table entry, index under 8 | I |
| `0x70018356d0` | reads 16-bit value from table entry, index under 8 | I |
| `0x70018356fc` | index under 2 into `+0x298` table, stores pointer to *`x1` | I |
| `0x7001835740` | index under 2 lookup then formats via `f_7000df0950` | I |
| `0x7001835860` | writes `D_COACH_CT_OFFER` fields, stores `0xff` byte at `+0x8` | I |
| `0x7001835bc0` | reads `D_COACH_CT_OFFER` fields via df0d00 and df1d30 | C |
| `0x7001835f24` | constructs three 12-byte records, sets 16-bit `+0x24` | I |
| `0x7001835f7c` | fills three 12-byte slots with `0xff` sentinels | I |
| `0x7001835fa8` | index under `0x2cf` into `0x28`-stride table at `+0x118` | I |
| `0x7001835fe8` | index under `0x2cf` into `0x28`-stride table at `+0x118` | I |
| `0x7001836028` | index under 3 into 12-byte stride table, stores element | I |
| `0x700183605c` | index under 3 into 12-byte stride table, stores element | I |
| `0x7001836400` | reads fields then virtual call through pointer at `+0x60` | I |
| `0x70018367f0` | initialises record and constructs string at `+0x8` | I |
| `0x7001836824` | copies `0x14` bytes from `x1` to `x0` | I |
| `0x7001836a00` | writes many record fields via df0d20, df0d40, df0d60 | I |
| `0x7001837654` | constructs three `0x14`-byte records at +0, `+0x14`, `+0x28` | I |
| `0x70018376e4` | frees strings at `+0x8` and `+0x1c`, resets counters | I |
| `0x7001837734` | resets fields `+0x3c` to `+0x4f` and frees string `+0x8` | I |
| `0x70018377b0` | increments byte counters `+0x5` and `+0x2d` unless `0xff` | I |
| `0x70018377fc` | compares float fields, copies `0x14` bytes, returns equal flag | I |
| `0x70018378a4` | matches byte `+0x4` against key, copies `0x14`-byte record | I |
| `0x7001837984` | counts non`-0xff` bytes at `+0x4`, `+0x18`, `+0x2c` | I |
| `0x70018379ac` | tests bytes `+0x4`, `+0x18`, `+0x2c` all equal `x1` | I |
| `0x70018379cc` | index under 3 into 20-byte stride table, stores element | I |
| `0x7001837a00` | index under 3 into 20-byte table, tail `f_70005b19d0` | I |
| `0x7001837a3c` | vtable thunk: allocates `0x10` box returning float field | C |
| `0x7001837aa0` | vtable thunk: allocates `0x10` box, zeroes 32-bit field | C |
| `0x7001837b08` | vtable thunk: allocates `0x10` box, returns byte `+0x4` | C |
| `0x7001837b6c` | vtable thunk: allocates `0x10` box, stores byte `+0x4` | C |
| `0x7001837bd4` | vtable thunk: allocates `0x10` box, returns byte `+0x5` | C |
| `0x7001837c38` | vtable thunk: allocates `0x10` box, stores byte `+0x5` | C |
| `0x7001837ca0` | vtable thunk: allocates `0x10` box, returns 32-bit `+0x3c` | C |
| `0x7001837d04` | vtable thunk: allocates `0x10` box, stores 32-bit `+0x3c` | C |
| `0x7001837d6c` | vtable thunk: allocates `0x10` box, returns 32-bit `+0x40` | C |
| `0x7001837dd0` | vtable thunk: allocates `0x10` box, stores 32-bit `+0x40` | C |
| `0x7001837e38` | vtable thunk: allocates `0x10` box, returns 16-bit `+0x44` | C |
| `0x7001837e9c` | vtable thunk: allocates `0x10` box, stores 16-bit `+0x44` | C |
| `0x7001837f04` | vtable thunk: allocates `0x10` box, returns byte `+0x46` | C |
| `0x7001837f68` | vtable thunk: allocates `0x10` box, stores byte `+0x46` | C |
| `0x7001837fd0` | vtable thunk: allocates `0x10` box, returns bit 0 of `+0x47` | C |
| `0x7001838038` | vtable thunk: allocates `0x10` box, sets bit 0 of `+0x47` | C |
| `0x70018380a8` | vtable thunk: allocates `0x10` box, returns bit 1 of `+0x47` | C |
| `0x7001838110` | vtable thunk: allocates `0x10` box, sets bit 1 of `+0x47` | C |
| `0x7001838188` | vtable thunk: allocates `0x10` box, returns bit 2 of `+0x47` | C |
| `0x70018381f0` | vtable thunk: allocates `0x10` box, sets bit 2 of `+0x47` | C |
| `0x7001838268` | vtable thunk: allocates `0x10` box, returns bit 3 of `+0x47` | C |
| `0x70018382d0` | vtable thunk: allocates `0x10` box, sets bit 3 of `+0x47` | C |
| `0x7001838348` | vtable thunk: allocates `0x10` box, returns bit 4 of `+0x47` | C |
| `0x70018383b0` | vtable thunk: allocates `0x10` box, sets bit 4 of `+0x47` | C |
| `0x7001838428` | vtable thunk: allocates `0x10` box, returns byte `+0x48` | C |
| `0x700183848c` | vtable thunk: allocates `0x10` box, stores byte `+0x48` | C |
| `0x70018384f0` | stores four args, tests field `+0xc` under `0x1e`, calls `f_70017cd080` | I |
| `0x7001838538` | stores args, null-checks `x1`, tests `+0xc` under `0x1e` | I |
| `0x7001838580` | index under 4 into pointer array, writes entry`+0x50` | I |
| `0x70018385b0` | index under 4 pointer array, returns non-null flag | I |
| `0x70018385d0` | index under 4 into pointer array, writes entry`+0x50` | I |
| `0x7001838600` | index under 4 into pointer array, writes raw entry | I |
| `0x700183862c` | index under 4 into pointer array, writes raw entry | I |
| `0x7001838658` | forwards to `f_70018491d0` on entry`+0x50` | I |
| `0x70018386d0` | calls `f_700184d790` on pointer entries at +0 and `+0x8` | I |
| `0x7001838734` | tests entry`+0x50` via `f_700184d440`, returns 1 on hit | I |
| `0x70018387f8` | searches entries via `f_700184a7f0`, returns index or all-ones | I |
| `0x70018388f0` | queries id `0x13`, returns `0x5d` or alternate constant | I |
| `0x7001838948` | queries id `0x13`, returns `0x62` or alternate constant | I |
| `0x70018389a0` | queries id `0x13` twice, adds looked-up value to `x19` | I |
| `0x7001838a64` | queries id `0x13`, returns `0x1e` or alternate constant | I |
| `0x7001838abc` | queries id `0x13`, returns `0x3c` or alternate constant | I |
| `0x7001838b14` | queries id `0x13`, returns `0x1e` or alternate constant | I |
| `0x7001838b6c` | stores `x1`, zeroes `+0x318`, tail-calls `f_7001838b80` | I |
| `0x7001838b80` | memsets `0x310` bytes and fills pointer table from `x1` | C |
| `0x7001838ed4` | index under `0x62` into table at `+0x8`, writes entry | I |
| `0x7001838f08` | index under `0x62` lookup, tail-calls `f_70017eae84` | I |
| `0x7001838f40` | loops indices 0 to `0x5c` calling `f_7001838f78` | I |
| `0x7001838f78` | switch on id 2 to `0x2b`, updates bytes `+0x42` and `+0x43` | I |
| `0x7001839064` | bounds-checks id then tail-calls `f_7001839114` | I |
| `0x7001839114` | switch on id `0x50` to `0x5b` returning float constant | I |
| `0x70018392f0` | loads attribute byte at `+0x2c`, tail-calls `f_700183938c` | I |
| `0x700183938c` | switch on id `0x5c` to `0x60`, divides to produce float | I |
| `0x7001839540` | sums float attributes looked up via `f_7001839114` | I |
| `0x7001839650` | sums float attributes then tail-calls `f_7001839820` | I |
| `0x7001839c30` | index under `0x13` float table at `+0x8b0` | I |
| `0x7001839c80` | adds two table values plus 0.5, truncates to int | I |
| `0x7001839d20` | index under `0x12` float table at `+0x948` | I |
| `0x700183a6f4` | clears fields, sets 16-bit `+0x130` to `0xffff` | I |
| `0x700183a96c` | resolves `+0x8` with `+0x30` key, tail `f_700183f6dc` | I |
| `0x700183a9c4` | resolves `+0x8` with `+0x30` key, tail `f_700183f6e0` | I |
| `0x700183aa1c` | index under `0x1c` into pointer array `+0x38`, returns non-null | I |
| `0x700183aa50` | loads pointer `+0x118` into *`x1`, returns non-null | I |
| `0x700183aa74` | loads pointer `+0x10` into *`x1`, returns non-null | I |
| `0x700183aa98` | index under `0x1c`, stores `x2` into pointer array `+0x38` | I |
| `0x700183aab0` | loads pointer `+0x120` into *`x1`, returns non-null | I |
| `0x700183aad4` | switch on attribute enum under 5 returning float | I |
| `0x700183ac6c` | loads pointer `+0x30` into *`x1`, returns non-null | I |
| `0x700183ac90` | loads pointer `+0x8` into *`x1`, returns non-null | I |
| `0x700183acb4` | tests high 7 bits of field `+0x7c` via `f_70018450e8` | I |
| `0x700183acf0` | tests byte `+0xa6` non-zero via `f_70018450e8` | I |
| `0x700183ad2c` | clears player records via `f_7001844768` and `f_700183dda0` | I |
| `0x700183aef0` | clears bit `0x20000000` at `+0x84` then processes `x1` | I |
| `0x700183b3c0` | loads pointer +0 into *`x1`, tail `f_70005b19d0` | I |
| `0x700183b3e8` | vtable thunk: allocates `0x10` box, returns 16-bit `+0x130` | C |
| `0x700183b44c` | vtable thunk: allocates `0x10` box then tails `f_70017f3494` | C |
| `0x700183b4c4` | one-time init calls `f_700183c070`, returns static `+0x6b8` | C |
| `0x700183b5bc` | switch on attribute 0 to 8, divides float by 31 | I |
| `0x700183b6cc` | switch on attribute 0 to 8, extracts packed 5-bit field | I |
| `0x700183b764` | switch on attribute 0 to 8, divides value by 31 | I |
| `0x700183b874` | switch on attribute 0 to 8, extracts 5-bit field from `+0x18` | I |
| `0x700183b90c` | switch on attribute 0 to 8, packs fields into `+0x18`/`+0x20` | I |
| `0x700183b9fc` | switch on attribute 0 to 8 returning constant 3 or 4 | I |
| `0x700183bb44` | index under 6 reading byte at `+0x48`+i | I |
| `0x700183bb64` | index under 3 reading 32-bit at `+0x18`+i*4 | I |
| `0x700183bb80` | writes 32-bit attribute `+0x18`+i then clamps index to `0x17` | I |
| `0x700183bf50` | combines bytes `+0x48`, `+0x3c`, `+0x3d`, `+0x49` into value | I |
| `0x700183bfe4` | copies qwords from `x1` to `x0`, then calls `f_70017f4954` | I |
| `0x700183c070` | calls `f_70017f4f00`, clears pointer at `+0x50` | I |
| `0x700183c094` | calls `f_70017f4f24` then frees `+0x50` via `f_70017f4954` | I |
| `0x700183c270` | rolls value then builds pitcher atts at `+0x48` and `+0x4c` | I |
| `0x700183c534` | writes byte attribute `+0x48`+i for i under 6 | I |
| `0x700183c55c` | copies `0x14`-byte struct after `f_70017fa724` | I |
| `0x700183c590` | copies `0x14` bytes `x1` to `x0`, tail `f_70017faa8c` | I |
| `0x700183c5e8` | zeroes `0x20`-byte struct, tail-calls `f_700183c610` | I |
| `0x700183c8d0` | writes one 32-bit field, size 5, via df0dd4 | I |
| `0x700183c9c4` | constructs five `0x20`-byte records then tail `f_700183cb00` | I |
| `0x700183cb00` | loops six `0xc0`-byte records storing -1.0f sentinels | I |
| `0x700183cb84` | loads pointer from `+0x110` into *`x0`, returns non-null | I |
| `0x700183cbac` | loads pointer from `+0x110` into *`x0`, returns non-null | I |
| `0x700183cbd4` | two-level index checks 5 and 1, writes element to *`x4` | I |
| `0x700183cc34` | two-level index checks 5 and 1, writes element to *`x4` | I |
| `0x700183cca0` | writes `D_POM_STRUCT` record fields, prints via puts | C |
| `0x700183da98` | formats attribute with %1.2f via `f_7001859b50` | C |
| `0x700183dbe0` | formats comparison attribute with %1.2f string | C |
| `0x700183dd60` | resets `+0x68` then resolves via `f_7001838f3c` | I |
| `0x700183dda0` | resolves `+0x68` via `f_7001838f3c` after `f_70017ff9b8` | I |
| `0x700183de98` | returns attribute of `+0x68` or 0.0 via `f_7001839064` | I |
| `0x700183deb0` | loops 0 to `0x64` over attribute ids then `f_7001838f40` | I |
| `0x700183defc` | switch on id 2 to `0x44`, accumulates byte counters into `+0x57` | I |
| `0x700183e06c` | switch on id `0x54` to `0x63`, divides two ints as float | I |
| `0x700183e290` | switch on id `0x64` to `0x75`, forwards recursively | I |
| `0x700183e978` | bounds-checks attribute id, reads field, calls `f_700183e06c` | I |
| `0x700183ebf8` | clears flag bytes `+0x28` and `+0x30` then recomputes attributes | I |
| `0x700183ed58` | compares byte `+0x24` with `+0x27` then recomputes attributes | I |
| `0x700183f14c` | sums byte counters `+0x2c`, `+0x32`, `+0x36` then recomputes attributes | I |
| `0x700183f4d0` | sums six attribute values with a float constant | I |
| `0x700183f5d0` | sums attribute values into `f_7001839650` with float constants | I |
| `0x700183f6e4` | one-time init calls `f_700183dd60`, returns static `+0xaf0` | C |

</details>
<details>
<summary><code>0x7001840000</code> to <code>0x700187ffff</code> · 812 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001843bc4` | constructs six sub-objects, clears pointer at `+0x58` | I |
| `0x7001843c64` | packs `x1` 3 bits and `x2` 2 bits into `+0x7c`, clears `+0x90` | I |
| `0x7001843c8c` | clears bit 51 of `+0x7c`, zeroes `+0xa7`, sets `+0xa3`=`0x43ff` | I |
| `0x7001843ca8` | writes `+0x38` pointer through out-param `x1`, returns 1 | I |
| `0x7001843cc8` | writes `+0x38` pointer through out-param `x1`, returns 1 | I |
| `0x7001843ce8` | writes `+0x40` pointer through out-param `x1`, returns 1 | I |
| `0x7001843d08` | writes `+0x40` pointer through out-param `x1`, returns 1 | I |
| `0x7001843d28` | writes double field `+0x48` through `x1`, returns nonzero test | I |
| `0x7001843d4c` | writes double field `+0x48` through `x1`, returns nonzero test | I |
| `0x7001843d70` | releases `+0x40` and `+0x48` by tail-calling cleanup helpers | I |
| `0x7001843d90` | releases `+0x40` and `+0x48` by tail-calling cleanup helpers | I |
| `0x7001843db0` | resets `+0xa0` and `+0xa5`, clears flag bits in `+0x7c`, `+0x24` | I |
| `0x7001843dd4` | zeroes byte `+0xa6` and clears three flag bits of `+0x24` | I |
| `0x7001843de8` | setter helper: reads sub-object `+0x48`, tail-calls `f_700183c0c8` | I |
| `0x70018440ec` | clamps index from `+0x98`, forwards name fields `+0x50`/`+0x60` | I |
| `0x7001844170` | computes float from `+0x74` flags and `+0x48`, calls powf | I |
| `0x7001844250` | guards index <=5, forwards index`+0x26` to `f_700183bb94` | I |
| `0x70018442a0` | guards index <=5, forwards index`+0x2c` to `f_700183bb94` | I |
| `0x70018442f0` | guards index, forwards `+0x32` then `+0x26` to `f_700183c0c8` | I |
| `0x70018443a8` | forwards index`+0x32` then index`+0x2c` to `f_700183c0c8` | I |
| `0x70018443e8` | stores name pair `+0x38`, pointer `+0x48`, back-link `+0x50` | I |
| `0x70018443fc` | combined predicate from `+0x98`, `+0x24` bit 2, `+0x9a` | I |
| `0x7001844424` | copies `0xb0`-byte record, then rewrites `+0x38` and `+0x48` | I |
| `0x70018444f0` | computes float from attribute sub-object `+0x48` via six helpers | I |
| `0x7001844768` | zeroes object head, rebuilds from `+0x38`/`+0x48` via four calls | I |
| `0x7001844850` | zeroes 16-byte name at `+0x50` then strncpy 15 bytes | I |
| `0x7001844864` | zeroes `+0x60`, strncpy 15 bytes, then 167-op update | I |
| `0x7001844c7c` | branches on `x1`==2/3, writes `+0x84` and `+0x8c` fields | I |
| `0x7001844cd4` | branches on `x1`==2/3, updates `+0x74` and `+0x8c` | I |
| `0x7001844d30` | clears flag byte in `+0x84`, tests `+0xa2`, returns bit 58 | I |
| `0x7001844e1c` | returns true when `+0x74` bits 23-24 equal 2, `x1` clear | I |
| `0x7001844e48` | predicate on `+0xa2`==1 plus nested `+0x74` flag tests | I |
| `0x7001844eb8` | maps `+0xa2` and `x1` to a code, special-cases `x1`==9 | I |
| `0x7001844f94` | jump-table dispatch on mode `x1`, then edits `+0x84` bits | I |
| `0x70018450e8` | thread-safe singleton: one-time init at `+0xda8`, returns `+0xdb0` | C |
| `0x7001845154` | virtual getter: allocates closure, returns sign-extended 9-bit field `+0x70` | I |
| `0x70018451bc` | virtual setter: allocates closure, writes bits 0-8 of `+0x70` | I |
| `0x700184522c` | virtual getter: allocates closure, returns bits 9-14 of `+0x70` | I |
| `0x7001845294` | virtual setter: allocates closure, writes bits 9-14 of `+0x70` | I |
| `0x7001845304` | virtual getter: allocates closure, returns bits 21-23 of `+0x70` | I |
| `0x700184536c` | virtual setter: allocates closure, writes bits 21-23 of `+0x70` | I |
| `0x70018453dc` | virtual getter: allocates closure, returns bits 24-29 of `+0x70` | I |
| `0x7001845444` | virtual setter: allocates closure, writes bits 24-29 of `+0x70` | I |
| `0x70018454b4` | virtual getter: allocates closure, returns bits 30-31 of `+0x70` | I |
| `0x700184551c` | virtual setter: allocates closure, writes bits 30-31 of `+0x70` | I |
| `0x700184558c` | virtual getter: allocates closure, returns 9-bit field at `+0x74` | I |
| `0x70018455f4` | virtual setter: allocates closure, writes bits 0-8 of `+0x74` | I |
| `0x7001845664` | virtual getter: allocates closure, returns bits 9-15 of `+0x74` | I |
| `0x70018456cc` | virtual setter: allocates closure, writes bits 9-15 of `+0x74` | I |
| `0x7001845744` | virtual getter: allocates closure, returns 7-bit field at `+0x76` | I |
| `0x70018457ac` | virtual setter: allocates closure, writes bits 16-22 of `+0x74` | I |
| `0x7001845824` | virtual getter: allocates closure, returns bits 23-24 of `+0x74` | I |
| `0x700184588c` | virtual setter: allocates closure, writes bits 23-24 of `+0x74` | I |
| `0x7001845904` | virtual getter: allocates closure, returns bits 25-27 of `+0x74` | I |
| `0x700184596c` | virtual setter: allocates closure, writes bits 25-27 of `+0x74` | I |
| `0x70018459e4` | virtual getter: allocates closure, returns 6-bit field at `+0x78` | I |
| `0x7001845a4c` | virtual setter: allocates closure, writes bits 32-37 of `+0x74` | I |
| `0x7001845ac0` | virtual getter: allocates closure, returns bits 38-41 of `+0x74` | I |
| `0x7001845b28` | virtual setter: allocates closure, writes bits 38-41 of `+0x74` | I |
| `0x7001845b9c` | virtual getter: allocates closure, returns bits 42-47 of `+0x74` | I |
| `0x7001845c04` | virtual setter: allocates closure, writes bits 42-47 of `+0x74` | I |
| `0x7001845c78` | virtual getter: allocates closure, returns 2-bit field at `+0x7a` | I |
| `0x7001845ce0` | virtual setter: allocates closure, writes bits 48-49 of `+0x74` | I |
| `0x7001845d54` | virtual getter: allocates closure, returns bits 50-61 of `+0x74` | I |
| `0x7001845dbc` | virtual setter: allocates closure, writes bits 50-61 of `+0x74` | I |
| `0x7001845e30` | virtual getter: allocates closure, returns bits 62-63 of `+0x74` | I |
| `0x7001845e98` | virtual setter: allocates closure, writes bits 62-63 of `+0x74` | I |
| `0x7001845f08` | virtual getter: allocates closure, returns 6-bit field at `+0x7c` | I |
| `0x7001845f70` | virtual setter: allocates closure, writes bits 0-5 of `+0x7c` | I |
| `0x7001845fe0` | virtual getter: allocates closure, returns bit 7 of `+0x7c` | I |
| `0x7001846048` | virtual setter: allocates closure, writes bit 7 of `+0x7c` | I |
| `0x70018460b8` | virtual getter: allocates closure, returns 4-bit field at `+0x7d` | I |
| `0x7001846120` | virtual setter: allocates closure, writes bits 8-11 of `+0x7c` | I |
| `0x7001846190` | virtual getter: allocates closure, returns bit 12 of `+0x7c` | I |
| `0x70018461f8` | virtual setter: allocates closure, writes bit 12 of `+0x7c` | I |
| `0x7001846268` | virtual getter: allocates closure, returns bits 13-16 of `+0x7c` | I |
| `0x70018462d0` | virtual setter: allocates closure, writes bits 13-16 of `+0x7c` | I |
| `0x7001846340` | virtual getter: allocates closure, returns bits 17-20 of `+0x7c` | I |
| `0x70018463a8` | virtual setter: allocates closure, writes bits 17-20 of `+0x7c` | I |
| `0x7001846418` | virtual getter: allocates closure, returns bits 21-23 of `+0x7c` | I |
| `0x7001846480` | virtual setter: allocates closure, writes bits 21-23 of `+0x7c` | I |
| `0x70018464f0` | virtual getter: allocates closure, returns bits 26-31 of `+0x7c` | I |
| `0x7001846558` | virtual setter: allocates closure, writes bits 26-31 of `+0x7c` | I |
| `0x70018465c8` | virtual getter: allocates closure, returns 5-bit field at `+0x80` | I |
| `0x7001846630` | virtual setter: allocates closure, writes bits 32-36 of `+0x7c` | I |
| `0x70018466a4` | virtual getter: allocates closure, returns bits 37-41 of `+0x7c` | I |
| `0x700184670c` | virtual setter: allocates closure, writes bits 37-41 of `+0x7c` | I |
| `0x7001846780` | virtual getter: allocates closure, returns bits 42-43 of `+0x7c` | I |
| `0x70018467e8` | virtual setter: allocates closure, writes bits 42-43 of `+0x7c` | I |
| `0x700184685c` | virtual getter: allocates closure, returns bits 44-46 of `+0x7c` | I |
| `0x70018468c4` | virtual setter: allocates closure, writes bits 44-46 of `+0x7c` | I |
| `0x7001846938` | virtual getter: allocates closure, returns bits 47-48 of `+0x7c` | I |
| `0x70018469a0` | virtual setter: allocates closure, writes bits 47-48 of `+0x7c` | I |
| `0x7001846a14` | virtual getter: allocates closure, returns bits 49-50 of `+0x7c` | I |
| `0x7001846a7c` | virtual setter: allocates closure, writes bits 49-50 of `+0x7c` | I |
| `0x7001846af0` | virtual getter: allocates closure, returns bit 51 of `+0x7c` | I |
| `0x7001846b58` | virtual setter: allocates closure, writes bit 51 of `+0x7c` | I |
| `0x7001846bcc` | virtual getter: allocates closure, returns bit 52 of `+0x7c` | I |
| `0x7001846c34` | virtual setter: allocates closure, writes bit 52 of `+0x7c` | I |
| `0x7001846ca8` | virtual getter: allocates closure, returns bit 53 of `+0x7c` | I |
| `0x7001846d10` | virtual setter: allocates closure, writes bit 53 of `+0x7c` | I |
| `0x7001846d84` | virtual getter: allocates closure, returns bits 54-56 of `+0x7c` | I |
| `0x7001846dec` | virtual setter: allocates closure, writes bits 54-56 of `+0x7c` | I |
| `0x7001846e60` | virtual getter: allocates closure, returns bits 57-63 of `+0x7c` | I |
| `0x7001846ec8` | virtual setter: allocates closure, writes bits 57-63 of `+0x7c` | I |
| `0x7001846f38` | virtual getter: allocates closure, returns 7-bit field at `+0x84` | I |
| `0x7001846fa0` | virtual setter: allocates closure, writes bits 0-6 of `+0x84` | I |
| `0x7001847010` | virtual getter: allocates closure, returns bits 7-13 of `+0x84` | I |
| `0x7001847078` | virtual setter: allocates closure, writes bits 7-13 of `+0x84` | I |
| `0x70018470e8` | virtual getter: allocates closure, returns bits 14-20 of `+0x84` | I |
| `0x7001847150` | virtual setter: allocates closure, writes bits 14-20 of `+0x84` | I |
| `0x70018471c0` | virtual getter: allocates closure, returns bit 21 of `+0x84` | I |
| `0x7001847228` | virtual setter: allocates closure, writes bit 21 of `+0x84` | I |
| `0x7001847298` | virtual getter: allocates closure, returns bit 22 of `+0x84` | I |
| `0x7001847300` | virtual setter: allocates closure, writes bit 22 of `+0x84` | I |
| `0x7001847370` | virtual getter: allocates closure, returns bit 23 of `+0x84` | I |
| `0x70018473d8` | virtual setter: allocates closure, writes bit 23 of `+0x84` | I |
| `0x7001847448` | virtual getter: allocates closure, returns 1-bit field at `+0x87` | I |
| `0x70018474b0` | virtual setter: allocates closure, writes bit 24 of `+0x84` | I |
| `0x7001847520` | virtual getter: allocates closure, returns bit 25 of `+0x84` | I |
| `0x7001847588` | virtual setter: allocates closure, writes bit 25 of `+0x84` | I |
| `0x70018475f8` | virtual getter: allocates closure, returns bit 26 of `+0x84` | I |
| `0x7001847660` | virtual setter: allocates closure, writes bit 26 of `+0x84` | I |
| `0x70018476d0` | virtual getter: allocates closure, returns bit 27 of `+0x84` | I |
| `0x7001847738` | virtual setter: allocates closure, writes bit 27 of `+0x84` | I |
| `0x70018477a8` | virtual getter: allocates closure, returns bit 28 of `+0x84` | I |
| `0x7001847810` | virtual setter: allocates closure, writes bit 28 of `+0x84` | I |
| `0x7001847880` | virtual getter: allocates closure, returns bit 29 of `+0x84` | I |
| `0x70018478e8` | virtual setter: allocates closure, writes bit 29 of `+0x84` | I |
| `0x7001847958` | virtual getter: allocates closure, returns bit 30 of `+0x84` | I |
| `0x70018479c0` | virtual setter: allocates closure, writes bit 30 of `+0x84` | I |
| `0x7001847a30` | virtual getter: allocates closure, returns bit 31 of `+0x84` | I |
| `0x7001847a98` | virtual setter: allocates closure, writes bit 31 of `+0x84` | I |
| `0x7001847b08` | virtual getter: allocates closure, returns 4-bit field at `+0x88` | I |
| `0x7001847b70` | virtual setter: allocates closure, writes bits 32-35 of `+0x84` | I |
| `0x7001847be4` | virtual getter: allocates closure, returns bits 36-39 of `+0x84` | I |
| `0x7001847c4c` | virtual setter: allocates closure, writes bits 36-39 of `+0x84` | I |
| `0x7001847cc0` | virtual getter: allocates closure, returns 4-bit field at `+0x89` | I |
| `0x7001847d28` | virtual setter: allocates closure, writes bits 40-43 of `+0x84` | I |
| `0x7001847d9c` | virtual getter: allocates closure, returns bits 44-47 of `+0x84` | I |
| `0x7001847e04` | virtual setter: allocates closure, writes bits 44-47 of `+0x84` | I |
| `0x7001847e78` | virtual getter: allocates closure, returns 4-bit field at `+0x8a` | I |
| `0x7001847ee0` | virtual setter: allocates closure, writes bits 48-51 of `+0x84` | I |
| `0x7001847f54` | virtual getter: allocates closure, returns bits 52-55 of `+0x84` | I |
| `0x7001847fbc` | virtual setter: allocates closure, writes bits 52-55 of `+0x84` | I |
| `0x7001848030` | virtual getter: allocates closure, returns 1-bit field at `+0x8b` | I |
| `0x7001848098` | virtual setter: allocates closure, writes bit 56 of `+0x84` | I |
| `0x700184810c` | virtual getter: allocates closure, returns bit 57 of `+0x84` | I |
| `0x7001848174` | virtual setter: allocates closure, writes bit 57 of `+0x84` | I |
| `0x70018481e8` | virtual getter: allocates closure, returns bit 58 of `+0x84` | I |
| `0x7001848250` | virtual setter: allocates closure, writes bit 58 of `+0x84` | I |
| `0x70018482c4` | virtual getter: allocates closure, returns 2-bit field at `+0x8c` | I |
| `0x700184832c` | virtual setter: allocates closure, writes bits 0-1 of `+0x8c` | I |
| `0x700184839c` | virtual getter: allocates closure, returns bits 2-13 of `+0x8c` | I |
| `0x7001848404` | virtual setter: allocates closure, writes bits 2-13 of `+0x8c` | I |
| `0x7001848474` | virtual getter: allocates closure, returns bits 14-20 of `+0x8c` | I |
| `0x70018484dc` | virtual setter: allocates closure, writes bits 14-20 of `+0x8c` | I |
| `0x700184854c` | virtual getter: allocates closure, returns 4-byte field at `+0x90` | I |
| `0x70018485b0` | virtual setter: allocates closure, stores 4-byte value at `+0x90` | I |
| `0x7001848618` | virtual getter: allocates closure, returns 4-byte field at `+0x94` | I |
| `0x700184867c` | virtual setter: allocates closure, stores 4-byte value at `+0x94` | I |
| `0x70018486e4` | virtual getter: allocates closure, returns 2-byte field at `+0x98` | I |
| `0x7001848748` | virtual setter: allocates closure, stores 2-byte value at `+0x98` | I |
| `0x70018487b0` | virtual getter: allocates closure, returns 2-byte field at `+0x9a` | I |
| `0x7001848814` | virtual setter: allocates closure, stores 2-byte value at `+0x9a` | I |
| `0x700184887c` | virtual getter: allocates closure, returns 2-byte field at `+0x9c` | I |
| `0x70018488e0` | virtual setter: allocates closure, stores 2-byte value at `+0x9c` | I |
| `0x7001848948` | virtual getter: allocates closure, returns 2-byte field at `+0x9e` | I |
| `0x70018489ac` | virtual setter: allocates closure, stores 2-byte value at `+0x9e` | I |
| `0x7001848a14` | virtual getter: allocates closure, returns 2-byte field at `+0xa0` | I |
| `0x7001848a78` | virtual setter: allocates closure, stores 2-byte value at `+0xa0` | I |
| `0x7001848ae0` | virtual getter: allocates closure, returns 1-byte field at `+0xa2` | I |
| `0x7001848b44` | virtual setter: allocates closure, stores 1-byte value at `+0xa2` | I |
| `0x7001848bac` | virtual getter: allocates closure, returns 1-byte field at `+0xa3` | I |
| `0x7001848c10` | virtual setter: allocates closure, stores 1-byte value at `+0xa3` | I |
| `0x7001848c78` | virtual getter: allocates closure, returns 1-byte field at `+0xa4` | I |
| `0x7001848cdc` | virtual setter: allocates closure, stores 1-byte value at `+0xa4` | I |
| `0x7001848d44` | virtual getter: allocates closure, returns 1-byte field at `+0xa5` | I |
| `0x7001848da8` | virtual setter: allocates closure, stores 1-byte value at `+0xa5` | I |
| `0x7001848e10` | virtual getter: allocates closure, returns 1-byte field at `+0xa7` | I |
| `0x7001848e74` | virtual setter: allocates closure, stores 1-byte value at `+0xa7` | I |
| `0x7001848edc` | virtual getter: allocates closure, returns 1-byte field at `+0xa8` | I |
| `0x7001848f40` | builds 16-byte closure, tails `f_7000df0950` and `f_7000df0e34` | I |
| `0x70018490a0` | initialises four `0x13`-spaced slots at `+0x2f8` via `f_700184f15c` | I |
| `0x70018491d0` | compares 16-bit entries of tables `+0x428`/`+0x430` by index | I |
| `0x70018492c4` | copies `0x2f8` bytes, fixes pointers `+0x300`/`+0x308`/`+0x364` | I |
| `0x7001849380` | linear search of key table at `+0x0`, miss calls `f_7001849634` | I |
| `0x7001849634` | fetches slots 0xc`-0xe` via `f_700184e4bc`, then dispatches | I |
| `0x7001849708` | fetches slot 13 (`x2`=0xd) via `f_700184e4bc` and returns it | I |
| `0x700184973c` | reads `+0xa2` flag, builds record via `f_7001843da0`/`f_700183bb94` | I |
| `0x70018499a8` | stores `x8` at unaligned `+0x9` and `+0x11` | I |
| `0x70018499c0` | mode switch: 417 ops, writes flag `+0x301`, calls `f_700184a010` | I |
| `0x700184a010` | reads slot 7 via `f_700184e4bc`, walks records from `+0x18` | I |
| `0x700184a1d0` | scans list by index `x2` (0-4), writes result through `x3` | I |
| `0x700184a478` | compares field `+0x8` of two records, calls `f_70018450e8` | I |
| `0x700184a540` | slot 13 lookup, lazily fills record via `f_70018450e8` | I |
| `0x700184a720` | compares `+0x18` offset against slot 13 record | I |
| `0x700184a7f0` | linear search of `0x5e` qword keys for `x1`, returns index | I |
| `0x700184a9c0` | searches `0x5e` qword keys for `x1`, returns index plus one | I |
| `0x700184aa20` | linear search of `0x5e` qword keys, returns 1 if found | I |
| `0x700184ab44` | validates `x1`<=8 and `x3`<=4, writes result through `x2` | I |
| `0x700184abb4` | bounds-checks `x3`<=4 and `x1`<=8, stores looked-up value through `x2` | I |
| `0x700184ac24` | bounds-checks `x1`<=9 and `x3`<=4, stores result through `x2` | I |
| `0x700184ac80` | reads byte `x0`[`x1`+9] when `x1`<=9, also via `x2` | I |
| `0x700184ad00` | copy-constructs an element into `x2` after `x1`<=8 check | I |
| `0x700184ae7c` | reads byte at `+0x2f8` with row stride `0x13` (`x2`<=4, `x1`<=8) | I |
| `0x700184aeac` | reads byte `x0[x1]` when `x1`<=8 | I |
| `0x700184aecc` | scans stride`-0x13` rows (`x2`<=4) for byte `x1`, returns index | I |
| `0x700184afa0` | default-constructs element kind 0xe into `x2` via `f_700184e4bc` | I |
| `0x700184b070` | default-constructs element kind 0xe into `x2` via `f_700184e4bc` | I |
| `0x700184b140` | linear search of 94 key qwords for `x1`, returns index | I |
| `0x700184b3a0` | searches up to 94 qword keys for `x1`, returns index | I |
| `0x700184b530` | constructs element from `x1` via `f_700184e4bc` and returns it | I |
| `0x700184b5c0` | constructs element from `x1` via `f_700184e4bc` and returns it | I |
| `0x700184b650` | constructs element from `x1` via `f_700184e4bc` and returns it | I |
| `0x700184b6e0` | constructs element from `x1`, compares its `+0x18` pointer | I |
| `0x700184b7a0` | constructs element from `x1`, compares its `+0x18` pointer | I |
| `0x700184b840` | constructs element from `x1` then fills it via `f_700183e8e0`, `f_700183f6e4` | I |
| `0x700184b9f0` | constructs kind`-0xe` element then fills via `f_700183eafc`, `f_700183f6e4` | I |
| `0x700184bafc` | scans bytes at `+0x9` and `+0x12` for `x1`, returns 9 or 0 | I |
| `0x700184bc98` | reads 16-bit table entry via pointer at `+0x430`, `x0`<=`0x11` | I |
| `0x700184bcc0` | reads 16-bit table entry via pointer at `+0x428`, `x0`<=`0x11` | I |
| `0x700184bcf0` | bounds-checks `x2`<=`0x10` then writes element through `x3` | I |
| `0x700184bf70` | bounds-checks `x2`<=`0x10` then fills element `x3` from table | I |
| `0x700184c3ec` | iterates 16-bit count at `+0x360`, copies entries through `x1` | I |
| `0x700184c80c` | getter: stores qword `x0[x1]` through `x2`, returns nonzero flag | I |
| `0x700184c840` | search list at `x0` for `x1`, returns match or 4 | I |
| `0x700184c8c0` | builds kind-1 collection via `f_700184e4bc` then iterates count | I |
| `0x700184cb80` | finds key `x1` then compares against 16-bit table at `+0x428` | I |
| `0x700184cc20` | looks key `x1` up then calls `f_700184a7f0` to fetch it | I |
| `0x700184cf60` | checks byte at `+0xa2` then walks collections via `f_700185bc80`, `f_700185c420` | I |
| `0x700184d300` | fetches object via `f_7001824b74` and sets `0xff` at `+0x31d`, `+0x343` | I |
| `0x700184d41c` | sets byte `x0`[`x1`+9] to `0xff` when `x1`<=9 | I |
| `0x700184d440` | searches 94-key table for `x1` and validates a 16-bit count | I |
| `0x700184d6a0` | compares 16-bit fields at `+0x1c` of two tables, clears entries | I |
| `0x700184d790` | constructs kind`-0xe` element then calls `f_700183aef0` | I |
| `0x700184d7fc` | stores object at `+0x358` and calls its vtable `+0x88` method | I |
| `0x700184d848` | sets byte `x0[x1+0x344]`=`x2` when `x1`<=8 | I |
| `0x700184d860` | sets byte `x0[x1]`=`x2` when `x1`<=8 | I |
| `0x700184d878` | sets byte `x0`[`x1`+9]=`x2` when `x1`<=9 | I |
| `0x700184d890` | clears qword `+0x2f8` and byte `+0x300` in row `x1` | I |
| `0x700184d8b4` | clears qword +9 and 16-bit `+0x11` in row `x1` | I |
| `0x700184d8e0` | finds row by key `x1` then swaps two bytes inside it | I |
| `0x700184dde8` | swaps bytes at offsets `x1` and `x2`, three indices bounds-checked | I |
| `0x700184de40` | validates count arguments `x4` and `x2` then scans collection | I |
| `0x700184e064` | reads byte `x0`[`x1`+9], returns `0xff` when out of range | I |
| `0x700184e090` | looks key `x1` up then tail-calls `f_700184e1a4` on row `x3` | I |
| `0x700184e1a4` | compares two 9-entry byte arrays, returns a computed index | I |
| `0x700184e388` | getter: stores qword `x0[x1]` through `x2`, returns nonzero flag | I |
| `0x700184e3bc` | getter: stores qword `x0[x1]` through `x2`, returns nonzero flag | I |
| `0x700184e3f0` | returns pointer to row `x1` plus `0x2f8` through `x2` | I |
| `0x700184e458` | copies 12 bytes from `x2` into row `x1` at `+0x300` | I |
| `0x700184e490` | sets byte at row `x3` plus `x1` (`+0x2f8`) to `x2` | I |
| `0x700184e4bc` | constructs element at `x0+0x18`: memset `0x168` then fill by kind | I |
| `0x700184e510` | fills array count and header from table by kind `x2`<=`0x11` | I |
| `0x700184e730` | copies `0x18`-byte header and memcpy `0x168`-byte body | I |
| `0x700184e760` | builds element from `+0x430`/`+0x428` tables and byte `+0x356` | I |
| `0x700184ed44` | scans bytes `x0`[0..8] for `x1`, returns 8 or -1 | I |
| `0x700184edf8` | reads byte `x0[x1]` when `x1`<=8 | I |
| `0x700184ee18` | swaps bytes at `x1` and `x2` when both are <=9 | I |
| `0x700184ee54` | writes qword at +0 and byte at +8 (struct init) | I |
| `0x700184ee70` | emits record through `f_7000df0dd4`/`f_7000df1d30` writer chain with puts | I |
| `0x700184f120` | increments counter at +0, clamping at 5 | I |
| `0x700184f140` | increments counter at +0 clamped to 5, returns old value | I |
| `0x700184f15c` | calls `f_700184ed34` then clears fields at +9 and `+0x11` | I |
| `0x700184f220` | emits record via writer chain then memsets `0x564` bytes | I |
| `0x700184f534` | getter: copies qword at `+0xee8` through `x0`, returns flag | I |
| `0x700184f564` | getter: copies qword at `+0xee8` through `x0`, returns flag | I |
| `0x700184f594` | checks `x1`<=`0x1d`, `x2`<=0xe then tail-calls `f_700181a81c` on `+0x6c0` | I |
| `0x700184f5d8` | increments byte `x0[x1]` when `x0[x1+0x546]` is <=0xe | I |
| `0x700184f62c` | reads byte `x0[x1+0x546]` when `x1`<=`0x1d` | I |
| `0x700184f648` | bounds-checks `x1`<=`0x1d`, `x2`<=0xe then updates record `x0`+`x1`*0xf | I |
| `0x700184fe20` | compares record id at `x1` with `+0x1c` of object at `+0x358` | I |
| `0x700184fee0` | emits record through `f_7000df0dd4`/`f_7000df1d30` writer chain | I |
| `0x7001850240` | clears 16-bit header then memsets `0x1900` bytes at +2 | I |
| `0x7001850270` | increments 16-bit counter clamped to `0x31f` | I |
| `0x7001850330` | walks list at `+0x2e8`, adding entries via `f_700185c420` | I |
| `0x7001850420` | iterates list at `+0x2e8`, updating entries via `f_700185c420` | I |
| `0x7001850840` | serialises a 7-field record via `f_7000df0aa0` then `f_7000df0dd4` | I |
| `0x7001850960` | serialises schedule record at `+0x2f000+0xc24` via writer chain | I |
| `0x7001850e90` | loads `schedule_constants.bin` into `+0x2f000+0xc24` and initialises fields | C |
| `0x7001851030` | loads schedule data into `+0x2f000+0xc24` when `+0xf0` pointer set | C |
| `0x7001851080` | getter: copies qword at `+0x448` through `x0`, returns flag | I |
| `0x70018510a8` | getter: copies qword at `+0x448` through `x0`, returns flag | I |
| `0x70018510d0` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x7001851128` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x7001851180` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x70018511dc` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x7001851238` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x7001851294` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x70018512f0` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x2` | I |
| `0x700185134c` | getter: copies pointer at `+0xf0` through `x0`, returns nonzero flag | I |
| `0x700185137c` | getter: copies pointer at `+0xf0` through `x0`, returns nonzero flag | I |
| `0x70018513ac` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x1` | I |
| `0x70018513f4` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x1` | I |
| `0x7001851440` | getter: element `x0` (<=`0x1d`) of list at `+0xf0` through `x1` | I |
| `0x700185148c` | returns pointer to element`+0x14` of list at `+0xf0` through `x0` | I |
| `0x70018514bc` | returns list base `+0xef24` through `x0` | I |
| `0x70018514f0` | returns base `+0x11000+0xe04` through `x0` | I |
| `0x7001851524` | returns base `+0x20000+0xd14` through `x0` | I |
| `0x7001851558` | stores object at `+0xf0` and `+0x8e8`, tail `f_7001851590` | I |
| `0x7001851600` | emits record through `f_7000df0dd4`/`f_7000df1d30` writer chain | I |
| `0x7001851914` | initialises twelve 16-byte slots from `+0x00` to `+0xb0` | I |
| `0x700185194c` | sets word `x1` (<`0x20`) plus bytes `+0x80` and `+0xa0` | I |
| `0x700185197c` | reads word `x0[x1]` and byte `+0x80` into out params | I |
| `0x70018519bc` | copies object at `+0x2a0` through `x0` then fills `+0x70`/`+0x78` | I |
| `0x7001851ae0` | serialises season record via `f_7000df0dd4`/`f_7000df1d30` with puts | I |
| `0x7001851cf0` | writes team record via `f_7001852ac0`, `f_7001852ef0`, `f_70018526b4` | I |
| `0x70018520cc` | getter: element `x0` (<=`0x5e`) of list at `+0x310` through `x1` | I |
| `0x7001852118` | getter: element `x0` (<=`0x5e`) of list at `+0x310` through `x1` | I |
| `0x7001852164` | returns pointer to entry `x1` (stride 6) at `+0x43a` | I |
| `0x700185219c` | returns pointer to entry `x1` (stride 6) at `+0x43a` | I |
| `0x70018521d4` | returns pointer to entry `x1` (stride 6) at `+0x38` | I |
| `0x700185220c` | returns pointer to entry `x1` (stride 6) at `+0x38` | I |
| `0x7001852250` | initialises two `0x1c`-stride blocks and memsets `0x804` bytes | I |
| `0x70018522d4` | initialises blocks via `f_7001852c38` then memsets `0x804` bytes | I |
| `0x7001852380` | emits record through `f_7000df0dd4`/`f_7000df1d30` writer chain with puts | I |
| `0x70018526b4` | serialises a 3-field record via `f_7000df0aa0` | I |
| `0x7001852ac0` | serialises an 18-field team record via `f_7000df0aa0` | I |
| `0x7001852c20` | initialises `0x1c`-byte block, sets `+0x10`/`+0x18` to `0xffff` | I |
| `0x7001852c38` | initialises `0x1c`-byte block, sets `+0x10`/`+0x18` to `0xffff` | I |
| `0x7001852c50` | reads byte `x0[x1+0x10]` when `x1`<=9 | I |
| `0x7001852c70` | sets byte `x0[x1+0x10]` then tail-calls `f_7001852ca0` | I |
| `0x7001852ef0` | serialises a 6-field record then calls `f_7001834330`, `f_7001834424` | I |
| `0x7001852fe0` | getter: copies qword at `+0x718` through `x0`, returns flag | I |
| `0x7001853010` | getter: copies qword at `+0x718` through `x0`, returns flag | I |
| `0x7001853040` | returns pointer to record `x1` (stride `0x126`) at +4 | I |
| `0x7001853078` | memsets record `x1` (stride `0x126`) to zero | I |
| `0x70018530bc` | returns `x0`+`x1`*`0x80+0x20` when `x1`<=1, else null | I |
| `0x70018530d4` | returns `x0`+`x1`*`0x10` when `x1`<=1, else null | I |
| `0x70018530e4` | reads byte `x0[x1+0x122]` when `x1`<=1 | I |
| `0x7001853104` | reads byte `x0[x1+0x120]` when `x1`<=1 | I |
| `0x7001853124` | strncpy into record `x1` (stride `0x80`) when `x1`<=1 | I |
| `0x7001853168` | copies `0x10` bytes into entry `x1`, NUL at `+0xf` | I |
| `0x700185319c` | sets byte `x0[x1+0x122]`=`x2` when `x1`<=1 | I |
| `0x70018531b4` | sets byte `x0[x1+0x120]` then tail-calls `f_70018531e0` | I |
| `0x7001853460` | serialises a 6-field record and copies `0x20` bytes at `+0x808` | I |
| `0x70018535e0` | serialises HSV record via `f_7000df0dd4`/`f_7000df1d30` with puts | I |
| `0x700185395c` | calls `f_70017cdc18` on four fields at +0, +3, +6, +9 | I |
| `0x7001853a40` | serialises simulation history record via `f_7000df0dd4`/`f_7000df1d30` | I |
| `0x7001853de0` | packs `x1`..`x3` bitfields into flags at `+0x0`/`+0x8` | I |
| `0x7001853e40` | indexes table at `+0x318` by `x0` and copies entry through `x1` | I |
| `0x7001853ec0` | reads 16-bit entry `x0` from array at `+0x2000` of table `+0x810` | I |
| `0x7001853f00` | getter: entry `x0` (<2) of table `+0x810` through `x2` | I |
| `0x7001853f50` | getter: entry `x0` (<2) of table `+0x810` through `x2` | I |
| `0x7001853fa0` | getter: table `+0x810` entry `x0` written through `x2` | I |
| `0x7001854000` | reads 16-bit entry `x0` from array at `+0x2000` of table `+0x810` | I |
| `0x7001854040` | returns `x0`+1, or 0 when `x0` is 9 or more | I |
| `0x7001854050` | updates 8-entry array entry via `f_7001854ee0` and `f_7001854f10` | I |
| `0x7001854230` | validates `x2`<=9 then writes a field via `f_7001854f10` | I |
| `0x70018542f0` | sets byte `+0x1e` and packs `x1`+1 into high bits of `+0x0` | I |
| `0x7001854340` | packs `x1`-1 and `x3` into `+0x0` bits, writes via `f_7001854f10` | I |
| `0x7001854420` | reads flags via `f_7001854ee0` then updates entry via `f_7001854f10` | I |
| `0x70018545d0` | increments 3-bit field at bits 48-50 of `+0x0` | I |
| `0x70018545f0` | increments 3-bit field at bits 45-47 of `+0x0` | I |
| `0x7001854610` | sets flag bits at `+0x0`/`+0x8` for `x1` values 0,1,2 | I |
| `0x70018546c0` | updates 16-bit entry `x0` of array at `+0x2000`, stores `+0x10`/`+0x17` | I |
| `0x7001854750` | increments 16-bit entry `x0` of array at `+0x2000` | I |
| `0x7001854790` | increments 2-bit field at bits 14-15 of `+0x8` | I |
| `0x70018547b0` | clears counter at `+0x2000` then resets each entry via `f_7001854f00` | I |
| `0x7001854810` | clamps `x1`<=3, `x2`<=2 then packs them into `+0x0` bits | I |
| `0x7001854860` | reads entry via `f_7001854ee0`, takes absolute value, writes via `f_7001854f10` | I |
| `0x70018548f0` | sets flags at `+0x0`/`+0x8` for `x1` equal to 1 or 2 | I |
| `0x7001854950` | maps runner index `x1` from bytes `+0x19`/`+0x1a` to a flag | I |
| `0x7001854a10` | stores bytes `+0x19`/`+0x16`/`+0x15` and updates flags at `+0x0` | I |
| `0x7001854a80` | tests flag `x1`&1 and updates bitfields at `+0x0`/`+0x8` | I |
| `0x7001854db0` | serialises a 13-field record including pointer at `+0x3f8` | I |
| `0x7001854ee0` | reads byte `x0[x1+0xc]` when `x1`<=7 | I |
| `0x7001854f10` | sets byte `x0[x1+0xc]` then tail-calls `f_7001854f40` | I |
| `0x7001854f80` | emits large record via writer chain then virtual-dispatches, tail `f_70005b19d0` | I |
| `0x7001856b5c` | allocates `0x10`-byte accessor and returns bits 0-4 at `+0xde8` | I |
| `0x7001856bc4` | allocates `0x10`-byte accessor and writes bits 0-4 at `+0xe30` | I |
| `0x7001856c34` | allocates `0x10`-byte accessor and returns bits 5-9 at `+0xe78` | I |
| `0x7001856c9c` | allocates `0x10`-byte accessor and writes bits 5-9 at `+0xec0` | I |
| `0x7001856d14` | allocates `0x10`-byte accessor and returns bits 10-13 at `+0xf08` | I |
| `0x7001856d7c` | allocates `0x10`-byte accessor and writes bits 10-13 at `+0xf50` | I |
| `0x7001856df4` | allocates `0x10`-byte accessor and returns bits 14-17 at `+0xf98` | I |
| `0x7001856e5c` | allocates `0x10`-byte accessor and writes bits 14-17 at `+0xfe0` | I |
| `0x7001856ed4` | allocates `0x10`-byte accessor and returns bits 18-21 at `+0x28` | I |
| `0x7001856f3c` | allocates `0x10`-byte accessor and writes bits 18-21 at `+0x70` | I |
| `0x7001856fb4` | allocates `0x10`-byte accessor and returns bits 22-26 at `+0xb8` | I |
| `0x700185701c` | allocates `0x10`-byte accessor and writes bits 22-26 at `+0x100` | I |
| `0x7001857094` | allocates `0x10`-byte accessor and returns bits 27-30 at `+0x148` | I |
| `0x70018570fc` | allocates `0x10`-byte accessor and writes bits 27-30 at `+0x190` | I |
| `0x7001857174` | allocates `0x10`-byte accessor and returns bit 31 at `+0x1d8` | I |
| `0x70018571dc` | allocates `0x10`-byte accessor and writes bit 31 at `+0x220` | I |
| `0x7001857254` | allocates `0x10`-byte accessor and returns low 4 bits at `+0x268` | I |
| `0x70018572bc` | allocates `0x10`-byte accessor and writes bits 32-35 at `+0x2b0` | I |
| `0x7001857330` | allocates `0x10`-byte accessor and returns bits 36-39 at `+0x2f8` | I |
| `0x7001857398` | allocates `0x10`-byte accessor and writes bits 36-39 at `+0x340` | I |
| `0x700185740c` | allocates `0x10`-byte accessor and returns bits 40-42 at `+0x388` | I |
| `0x7001857474` | allocates `0x10`-byte accessor and writes bits 40-42 at `+0x3d0` | I |
| `0x70018574e8` | allocates `0x10`-byte accessor and returns bits 43-45 at `+0x418` | I |
| `0x7001857550` | allocates `0x10`-byte accessor and writes bits 43-45 at `+0x460` | I |
| `0x70018575c4` | allocates `0x10`-byte accessor and returns bits 46-48 at `+0x4a8` | I |
| `0x700185762c` | allocates `0x10`-byte accessor and writes bits 46-48 at `+0x4f0` | I |
| `0x70018576a0` | allocates `0x10`-byte accessor and returns bits 49-51 at `+0x538` | I |
| `0x7001857708` | allocates `0x10`-byte accessor and writes bits 49-51 at `+0x580` | I |
| `0x700185777c` | allocates `0x10`-byte accessor and returns bits 52-54 at `+0x5c8` | I |
| `0x70018577e4` | allocates `0x10`-byte accessor and writes bits 52-54 at `+0x610` | I |
| `0x7001857858` | allocates `0x10`-byte accessor and returns bits 55-57 at `+0x658` | I |
| `0x70018578c0` | accessor thunk: allocates `0x10`-byte functor, writes bits 50-55 | I |
| `0x7001857934` | accessor thunk: allocates `0x10`-byte functor, reads bits 58-61 | I |
| `0x700185799c` | accessor thunk: allocates `0x10`-byte functor, writes bits 54-57 | I |
| `0x7001857a10` | accessor thunk: allocates `0x10`-byte functor, reads bit 62 | I |
| `0x7001857a78` | accessor thunk: allocates `0x10`-byte functor, writes bit 62 | I |
| `0x7001857aec` | accessor thunk: allocates `0x10`-byte functor, reads bit 63 | I |
| `0x7001857b54` | accessor thunk: allocates `0x10`-byte functor, writes bit 63 | I |
| `0x7001857bc4` | accessor thunk: allocates `0x10`-byte functor, reads bit 0 at `+0x8` | I |
| `0x7001857c2c` | accessor thunk: allocates `0x10`-byte functor, writes bit 0 at `+0x8` | I |
| `0x7001857c9c` | accessor thunk: allocates `0x10`-byte functor, reads bits 1-4 | I |
| `0x7001857d04` | accessor thunk: allocates `0x10`-byte functor, writes bits 1-4 | I |
| `0x7001857d74` | accessor thunk: allocates `0x10`-byte functor, reads bit 5 | I |
| `0x7001857ddc` | accessor thunk: allocates `0x10`-byte functor, writes bit 5 | I |
| `0x7001857e4c` | accessor thunk: allocates `0x10`-byte functor, reads bits 6-13 | I |
| `0x7001857eb4` | accessor thunk: allocates `0x10`-byte functor, writes bits 6-13 | I |
| `0x7001857f24` | accessor thunk: allocates `0x10`-byte functor, reads bits 14-21 | I |
| `0x7001857f8c` | accessor thunk: allocates `0x10`-byte functor, writes bits 14-21 | I |
| `0x7001857ffc` | accessor thunk: allocates `0x10`-byte functor, reads bit 22 | I |
| `0x7001858064` | accessor thunk: allocates `0x10`-byte functor, writes bit 22 | I |
| `0x70018580d4` | accessor thunk: allocates `0x10`-byte functor, reads bit 23 | I |
| `0x700185813c` | accessor thunk: allocates `0x10`-byte functor, writes bit 23 | I |
| `0x70018581ac` | accessor thunk: allocates `0x10`-byte functor, reads bit 0 at `+0xb` | I |
| `0x7001858214` | accessor thunk: allocates `0x10`-byte functor, writes bit 24 | I |
| `0x7001858284` | accessor thunk: allocates `0x10`-byte functor, reads bit 25 | I |
| `0x70018582ec` | accessor thunk: allocates `0x10`-byte functor, writes bit 25 | I |
| `0x700185835c` | accessor thunk: allocates `0x10`-byte functor, reads bit 26 | I |
| `0x70018583c4` | accessor thunk: allocates `0x10`-byte functor, writes bit 26 | I |
| `0x7001858434` | accessor thunk: allocates `0x10`-byte functor, reads bit 27 | I |
| `0x700185849c` | accessor thunk: allocates `0x10`-byte functor, writes bit 27 | I |
| `0x700185850c` | accessor thunk: allocates `0x10`-byte functor, reads bits 28-29 | I |
| `0x7001858574` | accessor thunk: allocates `0x10`-byte functor, writes bits 28-29 | I |
| `0x70018585e4` | accessor thunk: allocates `0x10`-byte functor, reads 34-bit field | I |
| `0x700185864c` | accessor thunk building functor, then formats args via `f_7000df0950` | I |
| `0x70018587b0` | dumps bat-stat record as debug text through puts | I |
| `0x7001858a10` | dumps bat-stat record text using `f_7000df0ce0` formatter | I |
| `0x7001858d94` | zero-fills a `0x40`-byte struct at `x0` | I |
| `0x7001858dac` | zero-fills a `0x40`-byte struct at `x0` | I |
| `0x7001858dc4` | copies `0x40`-byte struct from `x1` to `x0` | I |
| `0x7001858de8` | bounds-checks index below 9, returns element pointer stride 6 | I |
| `0x7001858e1c` | bounds-checks index below 9, returns element pointer stride 6 | I |
| `0x7001858e50` | bounds-checks index below 9, returns element pointer stride 6 | I |
| `0x7001858e84` | bounds-checks index below 9, returns element pointer stride 6 | I |
| `0x7001858ecc` | byte getter at `+0x1c` when index <= `0x17` | I |
| `0x7001858eec` | byte setter at `+0x1c` when index <= `0x17` | I |
| `0x7001859170` | validates record and count, then serialises fields via `f_7000df0dd4` | I |
| `0x700185940c` | reads four 3-byte-spaced fields, formats them via `f_7000df0950` | I |
| `0x70018594f0` | dumps HSV stat record as debug text via puts | I |
| `0x70018599d8` | reads four 3-byte-spaced fields then forwards to `f_700180c19c` | I |
| `0x7001859a38` | tests five bytes at `x0`..`x0`+5 for all-zero | I |
| `0x7001859ab0` | range-checks code against base `0x54`, width 6 | I |
| `0x7001859ac0` | range-checks code against base `0x54`, width `0x10` | I |
| `0x7001859ad0` | range-checks code against base `0x50`, width 0xc | I |
| `0x7001859ae0` | range-checks code against base `0x64`, width `0x12` | I |
| `0x7001859af0` | range-checks code against base `0x5c`, width 5 | I |
| `0x7001859b00` | range-checks `0x4a`..`0x62` then tests bitmask `0x100001f` | I |
| `0x7001859b40` | range-checks base `0x4f` width 5 then reads `x1`/`x2` fields | I |
| `0x7001859d10` | range-checks `0x13`..`0x46` and tests 64-bit mask bits 49-51 | I |
| `0x7001859d70` | range-checks `0x64`..`0x75` and tests 32-bit mask | I |
| `0x7001859dd0` | maps code through `0xe000000000000` mask then formats via `f_7001859b50` | I |
| `0x7001859e30` | maps code through `0x12089` mask then formats via `f_7001859b50` | I |
| `0x7001859e90` | range-checks 0xa..`0x53`, dispatches through jump table `+0xc71` | I |
| `0x7001859ed0` | range-checks 4..`0x5a`, dispatches through jump table `+0xcbb` | I |
| `0x7001859f10` | range-checks `0x17`..`0x5d`, dispatches through jump table `+0xd13` | I |
| `0x7001859f50` | range-checks `0x1a`..`0x59` and tests 64-bit constant bit | I |
| `0x7001859f80` | range-checks `0x13`..`0x5b`, dispatches through jump table `+0xd5b` | I |
| `0x7001859fc0` | range-checks `0x19`..`0x57` and tests 64-bit constant bit | I |
| `0x7001859ff0` | range-checks `0x16`..`0x5c`, dispatches through jump table `+0xda5` | I |
| `0x700185a030` | range-checks `0x24`..`0x58` and tests 64-bit constant bit | I |
| `0x700185a060` | range-checks code against base `0x54`, width `0x22` | I |
| `0x700185a070` | range-checks code against base `0x50`, width `0x11` | I |
| `0x700185a080` | computes inverse lerp (`x1`-`x2`)/(`x3`-`x2`), -1 fallback | I |
| `0x700185a0c0` | computes clamped inverse lerp, swapping operands when reversed | I |
| `0x700185a150` | null-guards two pointers then compares packed limits `0x15ae`/`0x8071` | I |
| `0x700185a230` | clamps ratio against 1.0 and 1e-6, converts int, multiplies | I |
| `0x700185a2a0` | measures string with strlen then copies its characters | C |
| `0x700185a620` | validates record and count, serialises 6 words, forwards `f_700185a460` | I |
| `0x700185a744` | returns global object at `+0xbc8` through out pointer | I |
| `0x700185a774` | byte getter for 29x11 table at `+0x1e0` | I |
| `0x700185a7a0` | zeroes 32-bit slot `x1` of table at `x0` | I |
| `0x700185a7b0` | zeroes 32-bit slot `x1` at `+0x78` | I |
| `0x700185a7c4` | reads 32-bit slot `x1`, defaulting to 0 | I |
| `0x700185a7d8` | reads 32-bit slot `x1` at `+0x78`, default 0 | I |
| `0x700185a7f0` | zeroes 32-bit slot `x1` at `+0xf0` | I |
| `0x700185a804` | zeroes 32-bit slot `x1` at `+0x168` | I |
| `0x700185a818` | reads 32-bit slot `x1` at `+0xf0`, default 0 | I |
| `0x700185a830` | reads 32-bit slot `x1` at `+0x168`, default 0 | I |
| `0x700185a848` | byte setter at `+0x32a` for index <= `0x1d` | I |
| `0x700185a85c` | byte getter at `+0x32a` for index <= `0x1d` | I |
| `0x700185a878` | byte setter in 29x11 table at `+0x1e0` | I |
| `0x700185a89c` | writes pointer from `+0xc98` to out param | I |
| `0x700185a8e0` | writes pointer from `+0xc98` to out param | I |
| `0x700185a924` | returns list at `+0xc98` entry when index <= 1 and non-empty | I |
| `0x700185a978` | bounds-checks index <= `0x27`, returns 8-byte element pointer | I |
| `0x700185a9a4` | reads 16-bit entry at `+0x140`, `0xffff` out of range | I |
| `0x700185a9c4` | walks list at `+0xc98` to resolve entry, calls `f_7001810104` | I |
| `0x700185af60` | validates record and count, serialises words, calls `f_70018102e0` | I |
| `0x700185b1c0` | iterates list at `+0xc98`, formats record via `f_7000df0950` | I |
| `0x700185b8d0` | dumps a stat record as debug text through puts | I |
| `0x700185bb60` | byte getter at `x0`+`x1`, guarded to index below 4 | I |
| `0x700185bb78` | byte setter at `x0`+`x1`, guarded to index below 4 | I |
| `0x700185bb90` | range-checks 5..`0x1e` against mask `0x1f30000`, calls `f_7001824b74` | I |
| `0x700185bc10` | requires code `0x10` and argument >= 0xf, indexes `+0xe64` | I |
| `0x700185bcf0` | validates code 0..0xe then walks table, returns entry | I |
| `0x700185bf40` | table getter LD32 at `+0xe14` for index <= `0x13` | I |
| `0x700185bf80` | range-checks code against base `0x23`, width `0x1e` | I |
| `0x700185bf90` | range-checks code against base `0x41`, width `0x1e` | I |
| `0x700185bfa0` | table getter LD32 at `+0xedc` for index <= 6 | I |
| `0x700185bfc0` | clamps value to `0x83` then indexes table for `0x87`..`0x9a` | I |
| `0x700185c0f0` | maps value to 1, 2 or `0xffffffff` using 0xf/`0x1e` | I |
| `0x700185c110` | returns `x0` when >= `0x1e`, else `0xffffffff` | I |
| `0x700185c120` | maps code through table `+0xe14` and `0x70007` bitmask | I |
| `0x700185c1f0` | table getter LD32 at `+0x800` for index <= 3 | I |
| `0x700185c210` | reads `+0x110` table entry then classifies value ranges | I |
| `0x700185c280` | table getter LD32 at `+0xf64` for index <= 6 | I |
| `0x700185c2a0` | table getter LD32 at `+0xef8` for index <= `0x13` | I |
| `0x700185c2d0` | table getter LD32 at `+0xf48` for index <= 6 | I |
| `0x700185c2f0` | clamps to 4 then table getter for codes `0x87`..`0x9a` | I |
| `0x700185c420` | validates code below `0x1e` then calls `f_70017c1888`/`f_70017c1964` | I |
| `0x700185c580` | calls `f_7001824b74` then `f_700185c420`/`f_700185c600` over codes `0x20`..`0x23` | I |
| `0x700185c600` | range-checks `x1`<=3 then dispatches via jump table `+0xe0f` | I |
| `0x700185c7c0` | resolves object for index 0..`0x1d` via `f_70017c1888` | I |
| `0x700185c820` | queries `f_7001824b74`(`0x13`), checks type 6, calls `f_700185c420` | I |
| `0x700185c9a0` | range-checks code against base 0xf, width 1 | I |
| `0x700185c9b0` | maps 0 to `0x12`, 1 to `0x13`, else `0xffffffff` | I |
| `0x700185c9d0` | looks up entry in container at `+0x998` via `f_700181c96c` | I |
| `0x700185ca60` | looks up entry in container at `+0x760` via `f_700181aeec` | I |
| `0x700185cc34` | validates stat record, compares field with `+0x1c`, forwards `f_700185f0d0` | I |
| `0x700185d024` | stores `x1` at `+0x540` and resets objects at `+0x50`/`+0x500` | I |
| `0x700185d058` | copies `0x40`-byte record, memcpy sub-part, stores `+0x540` | C |
| `0x700185d0e4` | returns pointer field `+0x548` through out parameter | I |
| `0x700185d104` | clears record: memset at `+0x3b8`, resets three sub-objects | C |
| `0x700185d144` | clears record: memset at `+0x3b8` and resets fields | C |
| `0x700185d178` | returns guarded global array element, stride `0x550` | C |
| `0x700185d214` | returns guarded singleton at `+0xe48` | C |
| `0x700185d27c` | writes table `+0xd90` entry to out pointer, index below `0x9a` | I |
| `0x700185d2b8` | writes table `+0xd90` entry to out pointer, index below `0x9a` | I |
| `0x700185d2f4` | writes table `+0xd90` entry to out pointer, index below `0x9a` | I |
| `0x700185d334` | writes table `+0xd90` entry to out pointer, index below `0x9a` | I |
| `0x700185d380` | clears stat buffer at `+0x3b8` then recomputes 14 fields | C |
| `0x700185d540` | clears stat buffer at `+0x3b8` then recomputes 14 fields | C |
| `0x700185d730` | builds team stat record via six helpers from `+0x50` | I |
| `0x700185d9b0` | returns pointer field `+0x548` through out parameter | I |
| `0x700185d9d0` | computes 13-field stat record at `+0x50` | I |
| `0x700185db90` | computes 14-field record and calls `f_7001862848` | I |
| `0x700185dcb0` | collects stat fields, recursing into `f_700185dee0` | I |
| `0x700185dee0` | iterates 15 sub-records, formatting each via `f_7001859b50` | I |
| `0x700185e2b0` | collects fields via `f_7001859ad0`, recursing into `f_700185e4c8` | I |
| `0x700185e4c8` | iterates 11 sub-records formatting via `f_7001859b50` | I |
| `0x700185e7f4` | returns guarded singleton at `+0xe48` | C |
| `0x700185e864` | maps flag bits of `x1` to code stored at `+0x0` | I |
| `0x700185e8c8` | derives code at `+0x0` from flag bits at `+0x8` | I |
| `0x700185e90c` | advances state code at `+0x0` then formats via `f_7000df0950` | I |
| `0x700185e9e0` | dumps stat record as debug text through puts | I |
| `0x700185ecc8` | returns element pointer from table `+0x398`, index below `0x1d` | I |
| `0x700185ed0c` | returns element pointer from table `+0x398`, index below `0x1d` | I |
| `0x700185ed50` | resets three sub-objects, zeroes `+0x1a` and `+0x22` | I |
| `0x700185f0d0` | validates record and count, serialises 14 words via f_7000df0xxx | I |
| `0x700185f23c` | bounds-checks index <= 2 and returns element pointer | I |
| `0x700185f268` | initialises struct fields at `+0xc` through `+0x4a` | I |
| `0x700185f294` | copies 20-byte string to `+0x1a` with strncpy | C |
| `0x700185f2c4` | copies 20-byte string to `+0x2e` with strncpy | C |
| `0x700185f2f4` | copies 5-byte string to `+0x42` with strncpy | C |
| `0x700185f7d0` | validates record and count, serialises 10 words via f_7000df0xxx | I |
| `0x700185f8f0` | dumps previous team stat record as debug text | I |
| `0x700185fc24` | serialises 3 words then forwards to `f_700185f8f0` | I |
| `0x700185fcd0` | dumps record as debug text through puts | I |
| `0x7001860228` | returns global object at `+0x5b0` through out pointer | I |
| `0x7001860258` | returns global object at `+0x5b0` through out pointer | I |
| `0x7001860288` | links entry into `0x3c`-stride table by index pair | I |
| `0x70018602d8` | bounds-checks index pair and returns element pointer | I |
| `0x7001860324` | bounds-checks index pair and returns element pointer | I |
| `0x7001860370` | returns table `+0x5b0` element pointer for index below `0x1d` | I |
| `0x70018603b8` | returns table `+0x5b0` element pointer for index below `0x1d` | I |
| `0x7001860400` | walks `0x3c`-stride table at `+0x5b0` up to `0x741` | I |
| `0x70018615b0` | validates record and count, serialises `0x9d` words | I |
| `0x7001861e10` | loops 100 indices calling `f_7001861e64` and `f_7001861fd4` | I |
| `0x7001861e64` | switch over stat code 2..`0x3a` writing 16-bit slots | I |
| `0x7001861fd4` | switch over code 2..`0x2d` updating 16-bit fields at `+0x100` | I |
| `0x70018620c0` | switch over code `0x54`..`0x63` computing a float ratio | I |
| `0x7001862294` | switch over code `0x50`..`0x5a` computing a float ratio | I |
| `0x70018623d4` | validates code range then returns `f_70018620c0` float | I |
| `0x7001862594` | returns `f_70018620c0` value when `f_7001859ac0` accepts code | I |
| `0x70018625ec` | returns `f_7001862294` value when `f_7001859ad0` accepts code | I |
| `0x700186266c` | formats `f_70018620c0` result through `f_7001859b50` | I |
| `0x7001862710` | returns `f_7001862294` value when `f_7001859ad0` accepts code | I |
| `0x700186276c` | formats `f_7001862294` result, tests `f_7001859ab0` | I |
| `0x7001862848` | recomputes 16-bit field at `+0x2e` for code `0x17` | I |
| `0x7001862aa0` | recomputes fields at `+0x26` for codes `0x13` and `0x16` | I |
| `0x70018630e0` | recomputes field at `+0x26` for code `0x13` | I |
| `0x7001863640` | loops entries calling `f_700183e8e0` and `f_70018623d4` | I |
| `0x70018636e8` | clears two structures with memset | C |
| `0x7001863710` | returns global object at `+0xb48` through out pointer | I |
| `0x7001863740` | returns global object at `+0xb48` through out pointer | I |
| `0x7001863770` | tests byte flag at `+0xa34` for index <= `0x1d` | I |
| `0x7001863794` | reads 32-bit slot `x1`, index <= `0x1d` | I |
| `0x70018637ac` | writes 32-bit slot `x1` = `x2`, index <= `0x1d` | I |
| `0x70018637bc` | reads 32-bit slot at `+0x3c0`, index <= `0x1d` | I |
| `0x70018637d8` | writes 32-bit slot at `+0x3c0`, index <= `0x1d` | I |
| `0x70018637ec` | writes 32-bit slot in 29x7 table at `+0x78` | I |
| `0x7001863814` | reads 32-bit slot at `+0x8e8`, index <= `0x1d` | I |
| `0x7001863830` | stores 32-bit `x2` at `+0x8e8` indexed by `x1` | I |
| `0x7001863844` | returns 32-bit field at `+0x960` indexed by `x1` | I |
| `0x7001863860` | stores 32-bit `x2` at `+0x960` indexed by `x1` | I |
| `0x7001863874` | stores byte `x2` at `+0xa34` indexed by `x1` | I |
| `0x7001863888` | returns 16-bit field at `+0x9d8` indexed by `x1` | I |
| `0x70018638a4` | stores 16-bit `x2` at `+0x9d8` indexed by `x1` | I |
| `0x70018638b8` | stores 32-bit `x3` in `x1`/`x2` table at `+0x438` | I |
| `0x70018638e0` | reads 32-bit from `x1`/`x2` table at `+0x438` | I |
| `0x7001863910` | walks list at `+0xb48`, clears `0x4b0` bytes at `+0x438` | I |
| `0x70018639f4` | calls `f_7000def834`(`x1`,`x2`) and compares `x0` byte with `0x3a` | I |
| `0x7001863a4c` | returns float from table `+0x4a8` for `x0`<=`0x17`, `x1`<=8 | I |
| `0x7001863aac` | reads 32-bit from `x1`/`x2` table at `+0x78`, tail `f_7001833cf4` | I |
| `0x7001863ae0` | recomputes state byte at `+0x34` from flags at `+0x4` | I |
| `0x7001863c2c` | initializes fields with `x8`, clears `+0x34` and `+0x0` | I |
| `0x7001863c60` | returns 16-bit at `+0x4`+`x1`*2, `0xffff` if out of range | I |
| `0x7001863c80` | returns 16-bit at `+0x2c`+`x1`*2, `0xffff` if out of range | I |
| `0x7001863ca0` | stores 16-bit at `+0x4` then recomputes via `f_7001863ae0` | I |
| `0x7001863cbc` | stores 16-bit at `+0x2c` then tail `f_700183407c` | I |
| `0x7001863cd8` | zeroes `0x58`-byte record, writes `x8` at `+0x40` | I |
| `0x7001863cf8` | copies `0x58`-byte record fields from `x1` to `x0` | I |
| `0x7001863d2c` | compares two records field by field, returns 0/1 | I |
| `0x7001863f04` | copies `0x58`-byte record fields from `x1` to `x0` | I |
| `0x7001863f38` | zeroes `0x58`-byte record, writes `x8` at `+0x40` | I |
| `0x7001863f58` | gets pointer `x0`+`x1`*8 into *`x2`, returns nonzero | I |
| `0x7001863f8c` | gets pointer `x0`+`x1`*8 into *`x2`, returns nonzero | I |
| `0x7001863fc0` | gets pointer `+0x20`+`x1`*8 into *`x2`, returns nonzero | I |
| `0x7001863ff4` | gets pointer `+0x20`+`x1`*8 into *`x2`, returns nonzero | I |
| `0x7001864028` | stores pointer `x2` at `x0`+`x1`*8 for `x1`<=3 | I |
| `0x7001864040` | stores pointer `x2` at `+0x20`+`x1`*8 for `x1`<=3 | I |
| `0x7001864058` | sets `+0x14`, `+0x10` and `+0x0` fields to `0xfff` sentinel | I |
| `0x7001864078` | sets `+0x14`, `+0x10` and `+0x0` fields to `0xfff` sentinel | I |
| `0x7001864098` | compares `x1` header with `+0x14` bits, rebuilds via `f_700186412c` | I |
| `0x700186412c` | packs `x1` header bits into `+0x14` and calls `f_7001863f8c` | I |
| `0x7001864600` | writes 4-byte value via `f_7000df0aa0` then `f_7001864440` | I |
| `0x70018646f0` | returns 16-bit at `x0`+`x1`*2 for `x1`<=3 | I |
| `0x7001864710` | returns 16-bit at `+0x8`+`x1`*2 for `x1`<=3 | I |
| `0x7001864780` | dumps record fields with puts and `f_7000df1d30` helpers | C |
| `0x7001864be0` | loops slots calling `f_7001864078` to reset sentinels | I |
| `0x7001864c78` | returns pointer at `+0xbd8` through out pointer | I |
| `0x7001864ca8` | computes `x1`/`x2` table element address into *`x3` | I |
| `0x7001864cfc` | computes `x1`/`x2` table element address into *`x3` | I |
| `0x7001864d50` | copies `0x12` bytes from `x1` to `x0` | I |
| `0x7001864d64` | stores 16-bit `x2` at `x0`+`x1`*2 for `x1`<=3 | I |
| `0x7001864d7c` | stores 16-bit `x2` at `+0x8`+`x1`*2 then `f_700182c834` | I |
| `0x7001864d98` | walks list at `+0xc08` destroying via `f_7001863adc` | I |
| `0x7001864f28` | returns `+0xc08` table pointer for `x0`<=`0x1d` | I |
| `0x7001864f70` | returns `+0xc08` table pointer then tail `f_7001833c00` | I |
| `0x7001864fbc` | calls `f_700182bda0` then tail `f_700182be50` | I |
| `0x7001864fe4` | returns pointer at `+0xc10` through out pointer | I |
| `0x7001865014` | returns pointer at `+0xc10` through out pointer | I |
| `0x7001865044` | computes 6-byte stride entry address for `x1`<=`0x464` | I |
| `0x7001865078` | computes 6-byte stride entry address for `x1`<=`0x464` | I |
| `0x70018650ac` | computes `0x12`-byte stride entry address for `x1`<=`0x63` | I |
| `0x70018650e8` | computes `0x12`-byte stride entry address for `x1`<=`0x63` | I |
| `0x7001865124` | computes 4-byte element address at `+0x7080` for `x1` | I |
| `0x7001865158` | computes 4-byte element address at `+0x7080` for `x1` | I |
| `0x700186518c` | reads entry at `x1`*6 then tail `f_700185c420` | I |
| `0x7001865200` | returns byte at `+0x7082` of entry indexed `x1` | I |
| `0x700186526c` | returns byte at `+0x7083` of entry indexed `x1` | I |
| `0x70018652d8` | reads byte flag +2 then another byte of entry `x1` | I |
| `0x7001865328` | returns byte at `+0x7083` computed from entry `x1` | I |
| `0x7001865368` | reads entry byte at `+0x7083` then tail `f_700182c2b0` | I |
| `0x70018653b0` | calls `f_700182cb68` then tail `f_700182cb78` | I |
| `0x70018653d8` | copies 6-byte key from `x1` to `x0` | I |
| `0x7001865440` | dumps record fields with puts and `f_7000df1d30` helpers | C |
| `0x70018656ac` | returns pointer at `+0xc18` through out pointer | I |
| `0x70018656dc` | returns pointer at `+0xc18` through out pointer | I |
| `0x700186570c` | stores byte `x2` at `x0`+`x1` for `x1`<=`0xd06` | I |
| `0x7001865720` | reads byte at `x0`+`x1` for `x1`<=`0xd06` then `f_7001865440` | I |
| `0x7001865740` | checks flag via `f_7001824b74`(`0x13`) then calls `f_700181c83c` | I |
| `0x70018658cc` | returns pointer at `0x18`-stride table `+0x4a0` entry `x0` | I |
| `0x70018658ec` | returns pointer at `+0x4a0` table entry `x0` plus 8 | I |
| `0x7001865910` | queries `f_7001812c90`(0xf,`0xffff`,`0xffff`) and returns a flag | I |
| `0x7001865984` | returns 32-bit at `+0x14` of `0x18`-stride entry `x0` | I |
| `0x70018659a8` | range-checks `x0` against `0x29` then calls `f_700181c83c` | I |
| `0x7001865b1c` | computes `f_70018659a8`(`0x25`) modulo 6 | I |
| `0x7001865b54` | returns pointer at `+0xc50` through out pointer | I |
| `0x7001865dd0` | reads 4-byte value via `f_7000df0aa0` then `f_7001865c10` | I |
| `0x7001865e84` | returns 16-bit at `+0x8`+`x1`*2 guarded by `x1`&`0xfe` | I |
| `0x7001865ea0` | returns 16-bit at `x0`+`x1`*2 guarded by `x1`&`0xfe` | I |
| `0x7001865eb8` | returns 16-bit at `+0x4`+`x1`*2 guarded by `x1`&`0xfe` | I |
| `0x7001865ed4` | stores 16-bit `x2` at `+0x8`+`x1`*2 guarded by `x1`&`0xfe` | I |
| `0x7001865eec` | stores 16-bit `x2` at `x0`+`x1`*2 guarded by `x1`&`0xfe` | I |
| `0x7001865f00` | stores 16-bit `x2` at `+0x4`+`x1`*2 then `f_7001865f30` | I |
| `0x7001866230` | serializes uniform header record with puts and stream helpers | C |
| `0x70018668fc` | serializes sub-objects at +8, `+0x27`, `+0x5a` via `f_70017cc21c` | I |
| `0x7001866a00` | large record serializer using puts and stream helpers | C |
| `0x70018681e0` | large record serializer using puts and stream helpers | C |
| `0x70018685b0` | writes header via `f_7000df0dd4` then tail `f_70018681e0` | I |
| `0x7001868690` | clears `+0x10`..`+0xc0` fields of object reached via `+0x2d0` | I |
| `0x70018687bc` | zeroes `+0x8`..`+0xc8`, sets `+0xdd`/`+0xe5` to `x8` | I |
| `0x7001868808` | zeroes `+0x8`..`+0xc8`, sets `+0xdd`/`+0xe5` to `x8` | I |
| `0x7001868854` | stores byte `x0` at `+0xfd6`+`x0` for `x0`<=3 | I |
| `0x7001868870` | tests byte `+0xec` of `0xed`-stride record via `+0x2d0` | I |
| `0x7001868a48` | setter for setting keys `0xdd` and `0xdc` | I |
| `0x7001868a80` | getter ORing bytes `+0xdd`..`+0xe1` for key `0xdd` | I |
| `0x7001868b28` | writes byte `+0xec` of `0xed`-stride record indexed by `+0x680` | I |
| `0x7001868c50` | sets byte flag in `+0x4b0` array at index `x0` | I |
| `0x7001868cc0` | record dumper with puts and stream helpers, tail-recursive | C |
| `0x7001868f18` | returns pointer at `+0xba0` through out pointer | I |
| `0x7001868f48` | returns pointer at `+0xba0` through out pointer | I |
| `0x7001868f78` | returns byte at `x0`+`x1` for `x1`<=`0x1d` | I |
| `0x7001868f98` | stores byte `x2` at `x0`+`x1` for `x1`<=`0x1d` | I |
| `0x7001868fb0` | returns constant zero, no work performed | H |
| `0x7001868fb8` | returns constant zero, no work performed | H |
| `0x7001868fc0` | converts `x0` to float and divides by `x8` | I |
| `0x7001868ff8` | large evaluator dispatching `f_7001843da0` and `f_700185a080` | I |
| `0x7001869aa4` | builds bit mask from `x2`<=`0x3f`, returns 1.0f or 0 | I |
| `0x7001869af8` | evaluates `f_7001868ff8`(`0x11`) then reads table `+0x4b8` | I |
| `0x7001869bc8` | clamps table value `+0x980[x0]` against `0xfe` | I |
| `0x7001869c30` | returns 32-bit at `+0x980` indexed by `x0`, max `0x6c` | I |
| `0x7001869c50` | finds first 16-bit limit at `+0x970` exceeding `x0` | I |
| `0x7001869cd8` | reads 7-bit field at `+0x7c` then calls `f_700185a080` | I |
| `0x7001869df4` | large dispatcher calling `f_700065ec80`, `f_70008e04b0`, `f_70018c90e0` | I |
| `0x700186a5b0` | queries `+0xda0` player then calls `f_7001822a0c` and `f_70018128c0` | I |
| `0x700186a724` | two-level table lookup at `+0xb34` and `+0x50c` | I |
| `0x700186a76c` | reads byte `+0xa5` then tail `f_70004d26ac` | I |
| `0x700186a8a4` | reads bytes `+0xa5`/`+0xa6`, takes difference, tail `f_70004d26ac` | I |
| `0x700186a9e8` | tests byte `+0xa5` against `+0x970` limits, returns bool | I |
| `0x700186aa90` | large routine over `0x28`-stride table calling `f_700184e4bc` | I |
| `0x700186b1a0` | initializes object with 0.75f fields, stores `x1` at `+0x100` | I |
| `0x700186b524` | virtual dispatch slot `0x30` of object at `+0x100` | I |
| `0x700186b930` | checks flags +4/+7 then calls `f_700186ba90` and `f_70013f1050` | I |
| `0x700186ba90` | branches on type fields `+0xc`/`+0x8`, calls `f_70014a3cf0` | I |
| `0x700186bc90` | builds `0x49` request from byte `x1` into `+0x100` object | I |
| `0x700186c4d0` | switch on event id `x1`<=`0x16` calling `f_700185a080` | I |
| `0x700186c778` | stores `x1` at `+0xc` and dispatches virtual slot `0x18` | I |
| `0x700186c7b4` | stores byte at `+0x1c` then dispatches a virtual call | I |
| `0x700186c958` | vtable slot 17 forwarding event id to `f_700186c4d0` | I |
| `0x700186cee0` | initializes four 16-byte fields with `x8` | I |
| `0x700186cf00` | resets object then rebuilds via `f_7001823744` and `f_700181a6bc` | I |
| `0x700186d244` | dispatches virtual slot `0x78` with `x1`=1 then updates | I |
| `0x700186daf0` | copies 0xe entries at `+0x998+0x50` via `f_700184e4bc` | I |
| `0x700186dbc4` | dispatches virtual slot `0xb0` then long update | I |
| `0x700186dd5c` | long player-state routine calling `f_700181a6bc` and `f_70007695f8` | I |
| `0x700186ea50` | substitution routine rebuilding lineup via `f_700181c7b4` | I |
| `0x700186ee64` | picks vtable `0xa8`/`0xb0` by `x1`==2, calls `f_700066cdf0` | I |
| `0x700186f240` | dispatches virtual slot `0xa8` then calls `f_700184abb4` | I |
| `0x700186f740` | dispatches virtual slot `0xa8` then rebuilds via `f_700184b3a0` | I |
| `0x700186f948` | vtable slot 3 entry: virtual `0x40` then `f_700186ea50` | I |
| `0x7001870368` | large substitution routine calling `f_7001875aa0` | I |
| `0x7001873930` | loops roster slots calling `f_700187838c` and `f_700184a7f0` | I |
| `0x7001873bd0` | queries `+0xda0` player then evaluates `f_700187838c` | I |
| `0x7001873cb0` | evaluates pitching change calling `f_70018749f0` | I |
| `0x70018743d0` | dispatches slot `0xa8` then calls `f_70018746a0` | I |
| `0x70018746a0` | tests `f_70018749f0` then swaps pitcher via `f_700187838c` | I |
| `0x7001874828` | selects vtable `0xa8`/`0xb0` by `x1` bit, calls `f_7001870368` | I |
| `0x70018749f0` | returns whether `f_70000a7f00` holds, else `f_70000a7ee0` | I |
| `0x7001875630` | virtual `0x70` then rebuilds lineup via `f_700184b3a0` | I |
| `0x7001876f9c` | dispatches virtual slot `0x58` then `f_700183eafc` | I |
| `0x70018770c0` | dispatches virtual slot `0x58` then calls `f_70018263f8` | I |
| `0x7001877284` | dispatches virtual slot `0x58` then tail `f_7001875aa0` | I |
| `0x7001877570` | selects player via `f_7001824b74` and substitutes `f_700186f740` | I |
| `0x70018777c0` | virtual `0xa8` then evaluates `f_7001868ff8` and rebuilds | I |
| `0x7001877910` | lineup routine from `+0x998` calling `f_70006b9aa8`/`f_70006b3748` | I |
| `0x7001877e9c` | virtual `0x38` then `0x78`, returns field `+0x1c` | I |
| `0x7001877f1c` | virtual `0x38` then `0x78`, returns id via longer path | I |
| `0x70018781a0` | virtual `0x38` then `0x78`, returns field `+0x8` | I |
| `0x7001878258` | virtual `0x38` then reads `+0xc` of `0x20`-stride entry | I |
| `0x7001878290` | virtual `0x38` then reads `+0x10`/`+0x18` of `0x20`-stride entry | I |
| `0x7001878348` | virtual `0x38` then `0xb0`, returns 32-bit at `+0x24` | I |
| `0x700187838c` | walks pitching staff at `+0x30` calling `f_700183e8e0` | I |
| `0x700187852c` | comparator: compares `+0xc` fields of two objects | I |
| `0x70018785f4` | comparator: compares `+0xc` fields of two objects | I |
| `0x70018786c0` | long pitching-staff routine calling `f_700187838c` repeatedly | I |
| `0x7001878cd0` | virtual `0xa8` then `0xb0`, reads fields | I |
| `0x7001878d84` | frees *`x0` with free then nulls the pointer | I |
| `0x7001878db0` | formats name into new[] buffer via sprintf and strcpy | C |
| `0x7001878e20` | formats string via sprintf into new[] buffer, frees old | C |
| `0x7001878e90` | duplicates C string `x1` into a newly allocated buffer | C |
| `0x7001878ef0` | duplicates C string from *`x1` into a new buffer | C |
| `0x7001878f48` | assigns string `x1`, keeping buffer when strcmp equal | C |
| `0x7001878ff0` | assigns string from *`x1` then frees old buffer | C |
| `0x700187903c` | concatenates two strings into a new buffer | C |
| `0x70018790e8` | returns strlen of the string at *`x0` | C |
| `0x7001879104` | tail-calls `f_700187903c` with the string at *`x1` | I |
| `0x700187910c` | compares string `x1` with *`x8` via strcmp, returns equality | C |
| `0x7001879140` | compares *`x1` with *`x0` via strcmp, returns equality | C |
| `0x7001879178` | returns 1 unless strcmp of `x1` and *`x8` is equal | C |
| `0x70018791b8` | copies substring into a new buffer via strncpy | C |
| `0x7001879244` | finds substring in stored string via strstr | C |
| `0x7001879260` | clears stored string and resets its `0x30`-byte header | C |
| `0x70018792d8` | allocates `x2` bytes and stores buffer/size at `+0x20`/`+0x28` | I |
| `0x7001879324` | one-time guarded init allocating a buffer under `__cxa_guard` | C |
| `0x7001879630` | frees buffer at `+0x20` when flag +8 is set | I |
| `0x700187966c` | appends `x2`*`x3` bytes with memcpy then tail `f_7001878d84` | C |
| `0x7001879ad4` | shuts down socket then frees the object | I |
| `0x7001879af8` | fills socket address at `+0x38` using strncpy and `f_70005754b0` | I |
| `0x7001879d38` | initializes 2.0f value then calls `f_700149c950`/`f_7001678648` | I |
| `0x7001879db4` | zeroes `0x190` bytes then tail `f_70014b528c` | I |
| `0x700187a180` | applies award via `f_700188fab4` after `f_70001db950` | I |
| `0x700187a258` | awards stat via `f_700188fab4` then tail `f_7000462570` | I |
| `0x700187a328` | calls `f_7000449df0` and compares result with field `+0x14` | I |
| `0x700187b154` | long routine over object at `+0x728` calling `f_70016703f0` | I |
| `0x700187de84` | allocates `0xc88`-byte object, stores it at `+0xc28` | I |
| `0x700187dea8` | allocates `0x10`-byte node, memsets, chains via `f_700187e0c8` | I |
| `0x700187e07c` | destroys `+0xc28` object then frees it | I |
| `0x700187e0b8` | forwards object at `+0xc48` to `f_7001887d34` | I |
| `0x700187e0c8` | registers ids `0x3f`/`0x60` via `f_70005e6830` then `f_700187e3c0` | I |
| `0x700187e3c0` | unregisters `0x3f`/`0x60` via `f_70005e69d0` then dispatches vtable | I |
| `0x700187e560` | clears `+0xc64`/`+0xc6c`, calls `f_70000a86a0`, dispatches vtable`+0x48` | I |
| `0x700187e66c` | reads index at `+0x50` then field at `+0x40` | I |
| `0x700187e694` | indexes `0x60`-byte records at `+0x64` by counter `+0xc64` | I |
| `0x700187e6d0` | indexes `0x60`-byte records at `+0x84` by counter `+0xc64` | I |
| `0x700187e70c` | range-checks `+0x50` index, loads pointer array at `+0xb20` | I |
| `0x700187e7b4` | compares arg to `0x60`/`0x13f` then tails `f_700187e964` | I |
| `0x700187e964` | increments `+0x10` counter, calls challenge.post_stats and `f_70008e4170` | C |
| `0x700187ea80` | builds formatted text with sprintf in a loop, refreshes labels | C |
| `0x700187f930` | formats '`%d` x%d' text and calls `f_70013f16e0` | I |
| `0x700187fe90` | calls `f_70008e4170`, guards sign, reads object`+0x920` | I |
| `0x700187ff10` | calls `f_70008e4170` then scans `+0x920` with constant `0x6db7` | I |

</details>
<details>
<summary><code>0x7001880000</code> to <code>0x70018bffff</code> · 479 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001880020` | same as `0x700187ff10`: scans `+0x920` after `f_70008e4170` | I |
| `0x7001880124` | calls `f_70008e4170`, guards sign, reads `+0x920` | I |
| `0x70018801a4` | calls `f_70008e4170` then long `+0x920` walk (1046 ops) | I |
| `0x70018813ac` | clamps `+0xc` to 9, indexes 32-byte records at `+0x120` | I |
| `0x7001881420` | clamps `+0xc` to 9 and returns state 2 or 3 | I |
| `0x70018814c8` | reads `+0x128` and `+0x6e8`, tails `f_70017a0be0` | I |
| `0x70018815ec` | gathers `+0x128`/`+0x6e8` then calls `f_70016555e0` and `f_70018c1360` | I |
| `0x7001881758` | compares `+0x728`->`+0xb0` with arg, returns 1 on mismatch | I |
| `0x7001881dd4` | calls `f_700187e560` and `f_7001895a00`, dispatches vtable`+0x130` | I |
| `0x7001881e1c` | virtual call vtable`+0x158`, then conditionally dispatches `+0x140` | I |
| `0x7001881e90` | calls `f_700187e658` then dispatches vtable`+0x148` | I |
| `0x7001881ec8` | calls `f_700187e54c` then virtual method at `+0x58` | I |
| `0x7001881f30` | large dispatcher on `x1`, calls `f_7001671588` and `f_700166180c` | I |
| `0x700188267c` | gathers arguments then calls `f_70017651d0` and `f_70018450e8` | I |
| `0x7001882910` | reads fields at `+0x998` and calls `f_7001881f30` | I |
| `0x7001882c50` | iterates with `f_700066cdf0`/`f_700066c9d0`, adds `f_700184b3a0` entries | I |
| `0x7001882d98` | keys `+0xda0` lookup by `+0x500` value, builds `+0x50` records | I |
| `0x7001883840` | keyed lookup at `+0xda0` then tail `f_7001879db4` | I |
| `0x7001884000` | operator new path on `+0x500` key, tails `f_700188445c` | I |
| `0x700188445c` | resolves `+0xda0` lookup and calls `f_7001881f30` | I |
| `0x7001887070` | map walk: `f_7001887880` then `f_7001843da0` and `f_700183bb94` | I |
| `0x70018872e0` | iterates container keys, calls `f_7001843da0` | I |
| `0x70018875b0` | computes element distance/5 then walks with `f_7001887880` | I |
| `0x7001887880` | calls `f_70018872e0` then checks node pointer at +0 | I |
| `0x7001887a58` | returns global pointer from `+0xc48` into out param | I |
| `0x7001887a88` | initialises flags, registers itself at `+0xc48`, tails `f_700187de84` | I |
| `0x7001887af4` | clears global pointer at `+0xc48` after `f_700187e07c` | I |
| `0x7001887bd0` | frees old object via vtable`+0x8`, allocates, sets -1.0f at `+0x68` | I |
| `0x7001887d48` | tests setting `0x13` == 4, updates floats via `f_700188fb84` | I |
| `0x7001887f48` | loads global `+0xc48` then tails `f_7001881ec8` | I |
| `0x7001887f5c` | reads setting `0x13`, returns sub-value when it equals 4 | I |
| `0x7001887fbc` | reads settings `0x17` then selects result 2 or 8 | I |
| `0x70018881c0` | returns whether setting `0x13` has the expected value | I |
| `0x7001888284` | menu focus handler using setting `0x13` and `f_7001824c18` | I |
| `0x7001888378` | returns 0 when setting `0x13` equals 4, else flag | I |
| `0x70018883d4` | returns setting `0x13` value when it equals 4 | I |
| `0x7001888444` | stores arg at `+0xc`, indexes byte table at `+0xca8` | I |
| `0x700188a240` | reads flag `+0x30` and writes float pair at `+0x6e0` block | I |
| `0x700188a2a8` | if state `+0x8`==0xb calls `f_7001881420` via `+0xc28` | I |
| `0x700188a314` | clears `+0xb0`, starts state via `f_7001894de8`, plays dissolve effect | I |
| `0x700188a41c` | sets byte at `+0x7a8` then starts state 1 | I |
| `0x700188a524` | gates on setting `0x13`==4 then calls `f_700187e66c` | I |
| `0x700188a8d4` | installs two vtables and registers itself at `+0xc50` | I |
| `0x700188a970` | destructor: calls `f_700188a914` then free | I |
| `0x700188a994` | destructor with -8 adjust: `f_700188a914` then free | I |
| `0x700188b444` | operator new(`0x460`) then constructs via `f_700188b838` | I |
| `0x700188b470` | operator new(8) storing pointer derived from `+0x208` | I |
| `0x700188b498` | operator new(8) storing pointer derived from `+0xf40` | I |
| `0x700188b554` | destructor: `f_7000d2aee4` then free | I |
| `0x700188b580` | destructor with -8 adjust: `f_7000d2aee4` then free | I |
| `0x700188b7d0` | destructor: `f_7000d3209c` then free | I |
| `0x700188b838` | constructs object: vtables at +0 and `+0x320`, registers at `+0x6b0` | I |
| `0x700188b900` | installs vtables, frees `0x11e` bytes, tails `f_70018c34b4` | I |
| `0x700188b994` | destructor: `f_700188b900` then free | I |
| `0x700188b9b8` | destructor with `-0x320` adjust then free | I |
| `0x700188ba70` | rebuilds array at `+0x8c0` using operator new[] and free | I |
| `0x700188bfb0` | gated copy of `+0x64`/`+0x68`/`+0x6c` fields via `f_700187e70c` | I |
| `0x700188c0a8` | reads `+0xc58`->`+0x45c`, returns value-1 or ~0 | I |
| `0x700188c0cc` | virtual call vtable`+0x28` on the `+0x6e8` object | I |
| `0x700188c154` | reads `+0x728`->`+0xb0`, returns value or ~0 | I |
| `0x700188c17c` | resolves `+0x18`->`+0x10` then looks up id at `+0x998` | I |
| `0x700188c1d8` | stores setting-flag bit from `f_7001887f5c` | I |
| `0x700188c200` | reads `+0x6e8`->`+0x64`, returns value or ~0 | I |
| `0x700188c228` | if `+0xa8` non-negative, looks up id at `+0x998` | I |
| `0x700188c294` | tests `+0xc28`->`+0x50` against 9 | I |
| `0x700188c2b4` | copies 32-bit field at `+0x5b0` to out | I |
| `0x700188c2e0` | calls `f_700043e63c`(0), stores low byte result | I |
| `0x700188c30c` | tests `+0xc58`->`+0x450` == 0 | I |
| `0x700188c32c` | lazily builds `+0x8b8` object then stores field | I |
| `0x700188c384` | same as `0x700188c32c`: lazily builds `+0x8b8`, stores field | I |
| `0x700188c3dc` | lazily builds `+0x8b8` object, returns value without writing | I |
| `0x700188c440` | reads `+0xc50`->`+0xc0`->`+0x320` into out | I |
| `0x700188c45c` | queries `+0x8b8` object via `f_70006aba54`, stores bit | I |
| `0x700188c4a4` | queries `+0x8b8` object via `f_70006abc34`, stores bit | I |
| `0x700188c4ec` | passes `LD32[x1]` to `f_70006d69a0`, stores bit | I |
| `0x700188c518` | calls `f_70003ff400`(5), converts value+0.5f to int | I |
| `0x700188c54c` | reads `+0xc58`->`+0x454` into out | I |
| `0x700188c564` | lazily builds `+0x8b8` object then stores field | I |
| `0x700188c5b4` | maps `f_70003ff01c` result`-0x87`, capped at `0x12` | I |
| `0x700188c5e8` | tests `+0xc60` object's id in `0x87`..`0x98` range | I |
| `0x700188c66c` | reads `+0xc60` object and maps its id range | I |
| `0x700188c764` | tests setting `0x18` == 3 | I |
| `0x700188c798` | lazily builds `+0x8b8` object then stores field | I |
| `0x700188c7ec` | stores `x2` at `+0x450` then tails `f_70018c4830` | I |
| `0x700188c7f4` | stores inverted arg at `+0x450` then calls `f_70018c4830` | I |
| `0x700188c80c` | sets `+0x450` = 2 then tails `f_70018c4830` | I |
| `0x700188c820` | sets `+0x450` = 3 then tails `f_70018c4830` | I |
| `0x700188c834` | stores arg at `+0x450` then tails `f_70018c4830` | I |
| `0x700188c844` | maps message ids `0x11e`/`0x13f` into `+0x454` | I |
| `0x700188c900` | builds widget: operator new(`0x38`), stores object at `+0x80` | I |
| `0x700188ca90` | creates '`SubMenu` Selection Box 2' widget tree | C |
| `0x700188cfc0` | grows `std::vector` at `+0x9b8`, allocates `0x20` bytes | I |
| `0x700188d0f0` | handles element code 6/1 then virtual call `+0x58` | I |
| `0x700188d170` | memmoves container buffer at `+0x408` | C |
| `0x700188d22c` | destructor: `f_7000d4cd4c` then free | I |
| `0x700188d320` | constructs subobjects at `+0xd0` and `+0x158` | I |
| `0x700188d36c` | resets `+0x158` subobject and clears `+0x7c0` pointer | I |
| `0x700188d3bc` | destructor: `f_700188d36c` then free | I |
| `0x700188d438` | computes heading with atan2f and updates widget positions | C |
| `0x700188d964` | destructor: `f_7000d3ffb0` then free | I |
| `0x700188d990` | creates `+0xc70` object once via operator new, mode 6 | I |
| `0x700188da40` | frees the `+0xc70` object and clears the pointer | I |
| `0x700188dad0` | maps message ids `0x13f`/`0x6e` then calls `f_7000e23ca0` | I |
| `0x700188e950` | destructor: `f_700048a4fc` then free | I |
| `0x700188f0cc` | clears `+0x10` and checks fields `+0x14`/`+0x18`/`+0x1c` | I |
| `0x700188f11c` | maps `+0xc48`->`+0x64` into `+0x18` as 0/1/2 | I |
| `0x700188f17c` | maps `+0x13c` values 0/1/2 to 3/2/0 | I |
| `0x700188f1a4` | copies `+0x140` into `+0x13c` | I |
| `0x700188f8c0` | formats a name with strncpy, strcmp and strcpy | C |
| `0x700188fb84` | rounds float `+0x354` to int, storing when changed | I |
| `0x700188fba4` | rounds float `+0x358` to int, storing when changed | I |
| `0x700188fbc4` | rounds float `+0x35c` to int then runs 189 more ops | I |
| `0x700188ff64` | forwards to `f_700188ff80` | I |
| `0x7001890544` | destructor: `f_7000dc8610` then free | I |
| `0x7001890fa4` | calls `f_7001895a00` on `+0x7e0` object, reads `+0x398`->`+0x50` | I |
| `0x700189108c` | returns bit 4 of `+0x104` after `f_7000280c6c` | I |
| `0x70018910ac` | tests `+0x300`/`+0x30c` state of `f_70016703f0` result | I |
| `0x70018910fc` | returns bit 0 of `f_700027c760`() | I |
| `0x7001891118` | computes field`+0x10` modulo 3 with `0x5556` magic | I |
| `0x7001891154` | computes modulo-3 index then tests `+0x34` above 0 | I |
| `0x70018911b8` | compares `+0x68` with `+0xc20`->`+0x190` | I |
| `0x70018911d8` | resets `+0x29`/`+0x4d` flags, copies `+0xc7c` into `+0x44` | I |
| `0x7001891200` | resets counters `+0x44`/`+0x48`/`+0x4c`/`+0x64` | I |
| `0x7001891304` | reads `+0xc28` index then `+0xc` field, returns 1 | I |
| `0x70018913a4` | copies `+0xc20`->`+0x190` into `+0x68` | I |
| `0x70018913c0` | computes `+0x14` minus 3*(`+0x68`) from `+0x398` list | I |
| `0x7001891420` | calls `f_7001891798` (Target) then returns 0 | I |
| `0x7001891694` | branches on `+0x1c`==2 and calls `f_700028f760` | I |
| `0x7001891b18` | one-shot init gated on `+0x20`, calls `f_7000899ae4` | I |
| `0x7001891e84` | resets `+0x410`/`+0x19` then formats text via `f_7001895870` | I |
| `0x7001892074` | destructor: `f_7000dc8610` then free | I |
| `0x70018920d8` | installs vtable from `+0x980` and registers itself at `+0xea0` | I |
| `0x7001892114` | installs vtable from `+0xbb0`, clears `+0x718`, tails `f_7000db7174` | I |
| `0x7001892134` | destructor: `f_7001892114` then free | I |
| `0x700189215c` | zeroes fields then operator new(`0x740`) building sub-widgets | I |
| `0x700189323c` | resets text fields then strncpy-copies into the buffer | C |
| `0x7001893644` | destructor: `f_7000dc8610` then free | I |
| `0x7001893d30` | state machine: on flag sets `+0x10`=3 and advances | I |
| `0x700189414c` | destructor: `f_7000dc8610` then free | I |
| `0x70018941b0` | installs vtable from `+0xb70`, clears `+0xc0`, registers at `+0x14a8` | I |
| `0x70018941f0` | installs vtable from `+0xc40`, clears `+0x7e0` slot | I |
| `0x7001894210` | destructor: `f_70018941f0` then free | I |
| `0x7001894234` | initialises `+0x10`..`+0xbc` fields and allocates `0x28` bytes | I |
| `0x700189433c` | no-op unless `+0xb4`==1, then reads `+0x128`->`+0xb4` | I |
| `0x7001894408` | guards null arg then two virtual calls (`+0x58`, `+0x80`) | I |
| `0x7001894630` | reads pair at `+0xa8` and dispatches to `f_7001894f24` | I |
| `0x70018947f4` | builds string list from `+0x128`->`+0xb4` with strlen | C |
| `0x7001894de8` | switch on state 1..10: stores `+0xac`, calls `f_7001894630` | I |
| `0x7001894f04` | bit-array setter: clears three words, sets bit at `+0x37` | I |
| `0x70018956b4` | builds '`CROSS`\Movies\`%s`.%s' path from args, atoi first | C |
| `0x7001895770` | checks `f_700088e520` on first arg then loads resource | I |
| `0x7001895818` | atoi of arg, returns `0x2bc` when it is zero | C |
| `0x7001895870` | sprintf then allocates strlen`+0x10` and memcpy's the text | C |
| `0x7001895a00` | reads `+0x728`->`+0xa8`/`+0xac` and updates audio state | I |
| `0x7001896360` | copies `+0xb0` to `+0xac` and tails a jump-table target | I |
| `0x70018966c8` | returns bit of the `f_70018883d4` result | I |
| `0x70018966e0` | compares byte `+0x3` with `+0x88` counter then reads `+0x460` | I |
| `0x7001896a38` | sets up text element, selects font by mode | I |
| `0x7001896b38` | destructor: `f_7000dc8610` then free | I |
| `0x7001896ea0` | returns 0 | I |
| `0x7001896eb0` | sets state `+0x10`=2, calls `f_700149c950`, uses `+0x5e20`/`+0x1fdc` | I |
| `0x7001896f90` | clears state `+0x10` and byte at `+0x61fdc` | I |
| `0x7001896fd0` | computes base`+0x5e20` and `+0x61fdc` pointers for bank | I |
| `0x70018970a0` | returns 0 | I |
| `0x70018970a8` | returns 0 | I |
| `0x70018970b0` | releases `+0x970` object then sends message 0xc | I |
| `0x70018970f4` | stops `+0xa08` object then resets audio buffers | I |
| `0x700189734c` | destructor: `f_7000dc8610` then free | I |
| `0x70018973c8` | stores pointer derived from `+0xd58` as the vtable | I |
| `0x70018973f8` | installs vtable `+0xce0` and calls `f_70003ec2b8` and `f_7000dcfc9c` | I |
| `0x7001897684` | constructs `0x3118`-area object, clears `+0x3908` field | I |
| `0x70018976f8` | installs vtable from `+0xcf8`, destroys member at `+0x3908` | I |
| `0x7001897a54` | resets fields at `+0x3e50`..`+0x3e68` and `+0x68` | I |
| `0x7001897a74` | maps message id `0x132`/`0x135` into byte at `+0x3e39` | I |
| `0x7001897a9c` | fills a stack struct with `0xfffffffc` then draws | I |
| `0x7001897b7c` | early-outs when `+0x3e68` above 1, then builds draw list | I |
| `0x7001897e38` | virtual `+0x30` result then `+0x998` id lookup, draws | I |
| `0x7001898004` | on id `0x215` clears `+0x3e3a` text and sets `+0x3e68`=1 | I |
| `0x70018980fc` | handles ids `0x4c`/`0x47`, fills struct with `0xfffffffc` | I |
| `0x700189828c` | early-out when `+0x3e68` above 2, then packs draw args | I |
| `0x7001899320` | sets float 0.3 at `+0x18`, walks `+0x398` list | I |
| `0x7001899b18` | initialises COTW music record: `+0x8`=1, `+0x40`=0 | I |
| `0x7001899bd4` | releases `+0x48` object, clears record, tails `f_70005e6830` | I |
| `0x7001899c3c` | on flag `+0xe` starts sound `0x11e` then `0x16` | I |
| `0x7001899d20` | resets play state `+0x8`/`+0xc` and sets `+0x1c`=1 | I |
| `0x7001899de8` | on channel mode 5 sets gain 1.0 and calls `SCREAM` audio | C |
| `0x7001899e90` | reads `+0x398`->`+0x17a0` and byte `x1`+3 into out`+0x4` | I |
| `0x7001899f20` | switches on channel mode 5/7, plays or stops `SCREAM` audio | C |
| `0x700189a150` | indexes table at `+0x426` by (id-1) capped `0x2a`, 'LI Tier' | C |
| `0x700189a1f0` | guards on byte `+0xe` of the `+0x48` object, tail-calls `f_70003d20a4` | I |
| `0x700189a318` | constructor: writes `0x101` to `+0x8` and `+0x28`, float compare at `+0x40` | I |
| `0x700189a9d4` | constructs subobjects at `+0x5b0` and `+0x600`, clears byte `+0xb50` | I |
| `0x700189aa18` | destructor: tears down `+0x600` and `+0x5b0`, restores vtable | I |
| `0x700189aac4` | releases the `+0x260` pointer via virtual slot 1, then `f_70005e6830` | I |
| `0x700189ab9c` | virtual dispatch through `+0x30` after reading byte `+0x20` | I |
| `0x700189ad10` | builds a 0xe/`0x400000000` key, virtual `+0x30`, tail `f_70003d3d50` | I |
| `0x700189afc8` | sets vtable from `+0x150`, clears `+0x39c` and `+0x2b8` | I |
| `0x700189b000` | slot 0 destructor: vtable from `+0xdd0`, tail `f_7000dc90a4` | I |
| `0x700189b110` | reads `+0x39c`, calls `f_70003eb818`, compares float `+0x0` with 1 | I |
| `0x700189b290` | constructor: vtable from `+0x1b0`, clears `+0x8`, stores result `+0x18` | I |
| `0x700189b4e4` | reads the id at `+0xc` through the `+0x398` and `+0x128` records | I |
| `0x700189b5c8` | compares `+0x304` with the `+0x64` field of a `+0x6e8` record | I |
| `0x700189b684` | reads counter `+0xa8` of the `+0x728` record, tail `f_70006abc34` | I |
| `0x700189b6d0` | sets byte `+0x308` to 1, then tail `f_70003e56bc` | I |
| `0x700189b80c` | resolves the `+0x128` record, returns the low bit of the lookup | I |
| `0x700189b9d8` | memsets `0x2e4` bytes at `+0x20` to `0xff`, links `+0x284` | I |
| `0x700189ba1c` | indexes the `+0x20` table by id, skipping negative entries | I |
| `0x700189bba0` | `TrainCrowdSound` constructor: installs the vtable from `+0x218` | I |
| `0x700189bc74` | tail-calls `f_70005e6830` with id `0x11e` and the `+0x6d0` field | I |
| `0x700189bd78` | `TrainMusic` constructor: stores `f_70003d08b8` result, clears `+0x78` | I |
| `0x700189be0c` | releases via `f_70003d0924`, clears `+0x78`, tail `f_70005e6830` | I |
| `0x700189be4c` | when byte `+0xe` is set, calls `f_70005e6830` with `0x11e` | I |
| `0x700189bf80` | writes status 4 from a flag byte, calls `f_70003d22b0` | I |
| `0x700189c180` | tests id `0x35` with sub-id 0xc, builds a `0x16` command | I |
| `0x700189c2b4` | guards on byte `+0xe`, tail `f_70003d2ca4` (PA Music Boost) | C |
| `0x700189c8ac` | dispatches ids `0x13d`/`0x135`/`0x132`, sets byte `+0x28` | I |
| `0x700189ca54` | slot 1 destructor: calls `f_7000d54c68` then frees | I |
| `0x700189ca78` | slot 2: calls `f_7000d74584` with 5, allocates a `0x10`-byte object | I |
| `0x700189cc44` | dispatches ids `0x11a`/`0x16c`/`0x135`, tail `f_7000d74150` | I |
| `0x700189d3b8` | slot 1 destructor: resets the `+0x9d0` vtable, tail `f_7000d74150` | I |
| `0x700189d79c` | clears `+0x20` for id `0xdc`, tail `f_70005e69d0` | I |
| `0x700189efbc` | post-pitch train update: passes `+0x18` to `f_7000e23cec` | I |
| `0x700189f2f4` | train post-pitch path: loads `+0x688` record, compares 12.5f | I |
| `0x700189f798` | train post-pitch update walking the `+0x688` record | I |
| `0x70018a0a40` | allocates via `f_70013403f0`, tails `f_7001386058`, frees | I |
| `0x70018a0c30` | copies three bytes then XORs a key stream into dest | I |
| `0x70018a0de0` | forwards to `f_70018a0c30`, stores 16 bytes at `+0xf0` | I |
| `0x70018a0e10` | byte-wise XOR transform of a buffer, writes byte `+0xf` | I |
| `0x70018a1380` | XORs key bytes from `+0xe0` into the buffer at [0] | I |
| `0x70018a17f0` | runs `f_70018a0e10` per element, writes results at `+0xf0` | I |
| `0x70018a1980` | loops calling `f_70018a1380`, zeroes `+0x38` through `+0x68` | I |
| `0x70018a1b40` | guarded lazy init allocating arrays for `AnimAnimation` loading | I |
| `0x70018a1ee8` | computes a float from the `+0x18` array with count `+0x60` | I |
| `0x70018a2034` | zero-initialises the object's fields `+0x0` through `+0x68` | I |
| `0x70018a2060` | allocates a `0x78`-byte object and zero-initialises it | I |
| `0x70018a2150` | copies the `+0x0` pointer out and iterates the `+0x20` count | I |
| `0x70018a21c0` | samples sinf/cosf around a circle while angle below limit | I |
| `0x70018a25a0` | walks the `x4` array while its value stays below `x5` | I |
| `0x70018a27f0` | accumulates a float sum over count+1 elements | I |
| `0x70018a2980` | accumulates the difference of bytes `+0x36` and `+0x37` | I |
| `0x70018a2a9c` | frees the pointers at `+0x8` and `+0x10` | I |
| `0x70018a31b4` | allocates a `0x38`-byte node and links it via `f_70018a2060` | I |
| `0x70018a323c` | clears `+0x0` then tails `f_70018a27f0` on `+0x8` | I |
| `0x70018a325c` | copies node contents via `f_70018a2150`, clears the source count | I |
| `0x70018a32c0` | adds float at `+0x0` into an accumulator, tail `f_70018a2980` | I |
| `0x70018a32e4` | forwards to `f_70018a25a0` with limit `0x63` | I |
| `0x70018a3320` | forwards to `f_70018a21c0` with count from `+0x20` | I |
| `0x70018a35e0` | copies 4 bytes from `x1-0x8` to the output | I |
| `0x70018a35f0` | linear search of the `+0x18` array by 4-byte key | I |
| `0x70018a3690` | linear search of the `+0x18` array, returning the index | I |
| `0x70018a38a0` | case-folds a string with tolower in a loop | I |
| `0x70018a3df0` | resolves the thread-local `+0xe20` via `GetCurrentThread` | I |
| `0x70018a3ed4` | resolves thread-local `+0xe20`, tail `f_7000573d04` | I |
| `0x70018a3fc0` | case-insensitive string lookup indexed by a table | I |
| `0x70018a41c0` | searches the `+0x18` array, returns the `+0x8` field | I |
| `0x70018a42b0` | compares two 32-bit ids against the `+0xea8` global | I |
| `0x70018a45a0` | hashes a string with xor and rotate into a 32-bit out | I |
| `0x70018a45dc` | recursively frees both children of a tree node | I |
| `0x70018a4758` | initialises container fields and frees three sublists | I |
| `0x70018a47d4` | lazily allocates the `+0xa90` node via `f_70018a4758` | I |
| `0x70018a6750` | rebuilds an array with operator new[] and frees the old | I |
| `0x70018a6ad0` | rebuilds an array of records, freeing the old buffer | I |
| `0x70018a6de0` | rebuilds the array with a `0x28`-byte element stride | I |
| `0x70018a70a0` | grows the array, copying elements through `f_70018a7ec0` | I |
| `0x70018a7280` | rebuilds a sorted array using a stack buffer | I |
| `0x70018a75f0` | reallocates the array and frees the old buffer | I |
| `0x70018a776c` | bounds-checks the index, returns an element with `0x40` stride | I |
| `0x70018a77fc` | bounds-checks `+0x10`, indexes `+0x18` with `0x30` stride | I |
| `0x70018a784c` | bounds-checks `+0x20`, indexes `+0x28` with `0x28` stride | I |
| `0x70018a7878` | zeroes six output ints, then returns 1 | I |
| `0x70018a7ae0` | frees the `+0x8` pointer when flag bit 0 of `x1` is set | I |
| `0x70018a7be0` | same guarded free of `+0x8` as `0x70018a7ae0`, separate override | I |
| `0x70018a7cd0` | same guarded free of `+0x8` as `0x70018a7ae0`, third copy | I |
| `0x70018a7dc0` | tests `+0x8`/`+0x4`, rebuilds storage via `f_7001878ff0` | I |
| `0x70018a7ec0` | copies the record, memsets payload, tail `f_7001878ff0` | I |
| `0x70018a805c` | resets the character asset block at `+0x10000`, clears flag `+0x10008` | I |
| `0x70018a8210` | builds a heap copy of a name with strncpy and strcpy | I |
| `0x70018a8560` | copies a name string, forwards to `f_70018a8750` | I |
| `0x70018a8750` | replaces the stored string with a strcpy'd copy | I |
| `0x70018a8900` | acquires a guard, walks the list, tails `f_70018a89d0` | I |
| `0x70018a89d0` | zeroes `0x60`-byte records starting at `+0xaa8` | I |
| `0x70018a8a24` | allocates a `0x40`-byte object and initialises it | I |
| `0x70018a8af8` | clears then calls `f_70018a8d90` when flag `+0x20` is set | I |
| `0x70018a8cb4` | virtual `+0x10` call when flag `+0x38` is set, then memsets | I |
| `0x70018a8d90` | virtual call through `+0x58` when flag `+0x50` is set | I |
| `0x70018a9188` | matches `x1` against `+0x18` and `+0x30`, then clears | I |
| `0x70018a9290` | validates count `+0x4` and runs three sub-updates | I |
| `0x70018a9688` | gates on flags `+0x70`/`+0xd80`, refreshes two lookups | I |
| `0x70018a96f0` | guarded singleton init at `+0xfb8`, tail `f_70018abb50` | I |
| `0x70018a98f0` | guarded singleton init at `+0xf60`, tail `f_70018b2efc` | I |
| `0x70018a9af0` | guarded singleton init at `+0x48`, tail `f_70018b3eb0` | I |
| `0x70018a9cf0` | guarded init at `+0xf10` for the devkit listener | I |
| `0x70018a9ef0` | frees every node of a singly-linked list | I |
| `0x70018a9f44` | sets byte `+0x19` to 5 when the `+0x70` flag is set | I |
| `0x70018a9f6c` | increments the 64-bit counter at `+0x58` | I |
| `0x70018aa074` | calls `f_70018aa09c` with a stack flag and returns it | I |
| `0x70018aa350` | guarded singleton init at `+0x78`, tail `f_70018c7c10` | I |
| `0x70018aa550` | copies a string into a new heap buffer with memcpy | I |
| `0x70018aa770` | atomically increments the 64-bit counter at `+0x60` | I |
| `0x70018aa788` | increments the counter at `+0x68` | I |
| `0x70018aa798` | zero-initialises the object, calls `f_70018aa980` if `x1` | I |
| `0x70018aa880` | destroys list nodes via `f_700054b114`, called by ~`HalyardClient` | I |
| `0x70018aa980` | destroys objects reached through `+0xd08`, freeing them | I |
| `0x70018aabd0` | destroys the second list via `f_700054b114`/`f_7000602130` | I |
| `0x70018aacd0` | second destructor path freeing the `+0xd08` objects | I |
| `0x70018aae74` | releases the `+0x24` member, then frees the host | I |
| `0x70018aaec4` | frees `+0xa8` when flagged, releases the `+0xc` member | I |
| `0x70018aaf80` | grows a hash table, rehashing through `f_70018ab2f0` | I |
| `0x70018ab2f0` | allocates node storage; calls bad_array_new_length on overflow | I |
| `0x70018ab550` | hash-table lookup comparing keys with memcmp | I |
| `0x70018ab780` | frees the list headed at `+0x18`, clears `+0x8` | I |
| `0x70018ab800` | hash lookup with memcmp, returns the bucket entry | I |
| `0x70018abb50` | constructs the object, clears `+0x90`, sets `+0xb0` | I |
| `0x70018abba0` | frees the `+0x10` list, clearing the head | I |
| `0x70018abc18` | destroys the `HalyardClient` object, then frees it | C |
| `0x70018abc44` | installs the vtable, tail-calls `std::__shared_weak_count` | I |
| `0x70018abc58` | slot 1: releases shared_weak_count, frees self | I |
| `0x70018abc90` | slot 2: destroys the `+0x78` sub-object and its table | I |
| `0x70018abd20` | grows the hash map, rehashing with memcmp keys | I |
| `0x70018ac1e0` | allocates a new bucket array, tail `f_70018ac440` | I |
| `0x70018ac620` | initialises the container and refreshes via `f_70018a9688` | I |
| `0x70018ac880` | clears the `+0x38` list and frees its nodes | I |
| `0x70018ac91c` | builds a string stream and serialises via `f_70018af1c0` | I |
| `0x70018acbd0` | socket shutdown path: frees buffers, calls `f_7001879a3c` | C |
| `0x70018ace10` | serialises a versioned request with the current thread id | I |
| `0x70018ad88c` | parses a response string into fields with memcmp | I |
| `0x70018adb20` | dispatches the response via `f_70018ae320`, frees buffers | I |
| `0x70018ae070` | deep-copies a string into a new heap buffer | I |
| `0x70018ae234` | allocates and links a request object via `f_70018b2d80` | I |
| `0x70018ae320` | tests a string flag then calls `f_70018b73a0` | I |
| `0x70018ae4b0` | parses a value from an istream using locale facets | I |
| `0x70018ae670` | destroys a node list via three helpers | I |
| `0x70018ae770` | destructor path releasing the `+0xd08` objects | I |
| `0x70018ae8a0` | writes the request into an ostream string | I |
| `0x70018aeb90` | grows the map with `MemAlign`-allocated buckets | I |
| `0x70018aef20` | allocates aligned bucket storage through `MemAlign` | I |
| `0x70018af1c0` | dispatches on a type byte (<=7) to five parsers | I |
| `0x70018af400` | recursive parse emitting a '>' (`0x3e`) separator | I |
| `0x70018af8f0` | parser branch guarded by flag bit `x3` and count `x4`, scanning strings | I |
| `0x70018afdb0` | parses an element and attributes through `f_70018b0bb0` | I |
| `0x70018b0060` | parser branch handling another node type | I |
| `0x70018b03b0` | parser branch emitting '=' and then a value | I |
| `0x70018b0830` | parser branch for text content | I |
| `0x70018b0bb0` | writes an element's text into the output stream | I |
| `0x70018b12e0` | loops while the two pointers differ, copying string records | I |
| `0x70018b17d0` | releases a bucket entry and its shared count | I |
| `0x70018b18e0` | computes a 64-bit hash and looks up the bucket | I |
| `0x70018b1a20` | marks a bucket occupied and stores the key | I |
| `0x70018b1b80` | serialises the request into a string stream | I |
| `0x70018b1e70` | grows a vector-like buffer from `0x100`, moving elements | I |
| `0x70018b2390` | reallocates storage and memmoves the elements | I |
| `0x70018b2520` | reallocates and copies elements, tail `f_70018b26a4` | I |
| `0x70018b26a4` | builds a halyard::`XmlRequestResult` and dispatches it | C |
| `0x70018b27e4` | constructs halyard::`XmlRequestResult`, notifies `f_7000600fbc` | C |
| `0x70018b29a8` | copies a three-pointer record, clears flag `+0x40` | I |
| `0x70018b2a30` | initialises request fields, calls `f_700054aabc` | I |
| `0x70018b2a70` | destroys a range of 3-word elements (divides by 3) | I |
| `0x70018b2b20` | compares two strings via `std::string` helpers | I |
| `0x70018b2c00` | copies a string into a new vector-backed record | I |
| `0x70018b2d20` | scans elements for a set flag bit, returns 1 | I |
| `0x70018b2d64` | sets the byte at `+0x58` to 1 | I |
| `0x70018b2d80` | initialises a two-flag record and links it into a list | I |
| `0x70018b2e80` | constructs the sub-record, stores the owner at `+0x18` | I |
| `0x70018b2eb0` | sets a flag, walks the `+0xa8` list, tail `f_700000e2f0` | I |
| `0x70018b2efc` | guarded init at `+0xf48` via `f_70018ac620` | I |
| `0x70018b2f4c` | destroys the second client object, then frees it | I |
| `0x70018b2fd0` | releases the `+0x58` chain and its strings | I |
| `0x70018b324c` | guarded singleton init at `+0xea0`, tail `f_70018bf9f8` | I |
| `0x70018b3450` | destroys the vector of nodes calling `f_70018b2fd0` | I |
| `0x70018b3910` | frees the `+0x28` storage after `f_70018b3a40` | I |
| `0x70018b3a40` | releases bucket storage, tail `f_70018b3c20` | I |
| `0x70018b3eb0` | constructs the devkit socket object, clears `+0x24` | I |
| `0x70018b4158` | destroys the `+0x24` member and frees the host | I |
| `0x70018b41a8` | slot 2: allocates a `0x10`-byte wrapper from vtable `+0x330` | I |
| `0x70018b4204` | vtable `+0x378` wrapper: allocates `0x10` bytes, tail `f_70005dd7b0` | I |
| `0x70018b4280` | constructs the devkit file-serving client, clearing `+0x18` to `+0x90` | I |
| `0x70018b4550` | sends getDevkitFileServingDirectoryRequest through the client | C |
| `0x70018b47a0` | large routine using the devkit listener singleton to drive requests | I |
| `0x70018b5240` | copies a record with memmove into a new string | I |
| `0x70018b53e0` | frees a singly-linked list of nodes | I |
| `0x70018b5434` | builds a request string from `+0x8f8` and sends it | I |
| `0x70018b5728` | destroys via `f_70018aaec4`, then frees | I |
| `0x70018b5750` | slot 2: allocates a `0x10`-byte wrapper from vtable `+0x410` | I |
| `0x70018b57ac` | vtable `+0x458` wrapper: allocates `0x10` bytes, tail `f_70005dd7b0` | I |
| `0x70018b5830` | grows a second hash table, rehashing through `f_70018b5ba0` | I |
| `0x70018b5ba0` | allocates the bucket array for the hash table | I |
| `0x70018b5e00` | copies three 16-byte fields from the `+0x3d0` block | I |
| `0x70018b5eb4` | forwards to `ProcessResponseAndDispatch` with the `+0x8` record | C |
| `0x70018b5efc` | forwards to `ProcessResponseAndDispatch` after `f_70018a96f0` | C |
| `0x70018b5f44` | adjusts this to `+0x8` then tail-forwards to `f_70018ad520` | I |
| `0x70018b5f90` | frees the node chain at `+0x10` and clears the head pointer | I |
| `0x70018b6010` | unordered_map insert: memcmp key, operator new buckets, `__next_prime` | I |
| `0x70018b64d0` | allocates an aligned array of `x1` elements, throws bad_array_new_length | I |
| `0x70018b6888` | calls `f_70018a98f0` then tail-forwards this`+0x8` to `f_70018acbd0` | I |
| `0x70018b68b0` | calls `f_70018b324c` then tail-forwards this`+0x8` to `f_70018acbd0` | I |
| `0x70018b68d8` | calls `f_70018a96f0` then tail-forwards this`+0x8` to `f_70018acbd0` | I |
| `0x70018b6900` | frees the node chain at `+0x10` and clears the head pointer | I |
| `0x70018b6980` | unordered_map insert for Perforce commands: memcmp, operator new, `__next_prime` | I |
| `0x70018b6e40` | allocates an aligned array, throws bad_array_new_length when misaligned | I |
| `0x70018b7260` | allocates a new[] buffer of aligned size from `+0x8` plus `0x38` | I |
| `0x70018b73b0` | allocates new[] and copies the `x1`/`x2` byte range | I |
| `0x70018b7610` | hashes a C string with a rotate loop, then tail `f_7000573a90` | I |
| `0x70018b7c68` | compares two packed doubles at `+0x8`, returns -1/0/1 | I |
| `0x70018b7c90` | iterates a count at `+0x18`, then reads `+0xc80` and frees | H |
| `0x70018b805c` | builds a cache path `%s`/CACHE_%08X through `f_70018b8120` | C |
| `0x70018b8480` | calls virtual slot `+0x130` then releases a buffer with `f_7001c1fb20` | I |
| `0x70018b8a04` | allocates a `0x1858`-byte object, constructs it, initialises counters | I |
| `0x70018b8a60` | frees the pointer at `+0x0` and clears it | I |
| `0x70018b8a8c` | lazily allocates the `0x18`-byte singleton stored at `+0x3c8` | I |
| `0x70018b8ad8` | release: decrements refcount at `+0x10` and destroys at zero | I |
| `0x70018b8b30` | initialises the object fields from `+0x170` through `+0x1618` | I |
| `0x70018b90f0` | tests state word `+0x1850` then tail-dispatches virtual slot `+0x50` | I |
| `0x70018b9250` | compares key `+0x8`, stores result at `+0x188`, sets `+0x1850` | I |
| `0x70018b9330` | compares field `+0x18` of two objects, returns -1/0/1 | I |
| `0x70018b9350` | walks the next chain at `+0x8` then tail-calls `f_70018b9390` | I |
| `0x70018b9390` | sorts entries with qsort and rebuilds the list through `f_70018b9ea0` | I |
| `0x70018b96e0` | compares value `+0x8` with the argument, returns 1 or 0 | I |
| `0x70018b9720` | clears counter `+0x18` across the sorted entry array | I |
| `0x70018b9920` | checks state `+0x1850` and refreshes the list via `f_70018b9390` | I |
| `0x70018b9c80` | increments counter `+0x1748`, clamps index `+0x18`, calls `f_70018b9ea0` | I |
| `0x70018b9d20` | searches the chain at `+0x8` for an entry equal to `x1` | I |
| `0x70018b9de0` | decrements count `+0x18`, calls `f_70005477d0`, stores result at `+0x0` | I |
| `0x70018ba008` | vtable slot 2: checks byte `+0x1744` then copies the record with memcpy | I |
| `0x70018ba150` | vtable slot 2 alt: copies the record, frees the copy, returns 0/1 | I |
| `0x70018ba2e4` | lazily loads first/last name lists at `+0x3d0`, logging open failures | C |
| `0x70018bac80` | frees the name-list table at `+0x3d0` and memsets `0x1d528` bytes | I |
| `0x70018bacc0` | copies the 8-byte value behind `+0xe8` into the out parameter | I |
| `0x70018bace8` | returns the 32-bit table entry at `+0x1d520` or `+0x1d524` by flag | I |
| `0x70018bad1c` | indexes the 7-entry 32-bit array at `+0x1d50c` | I |
| `0x70018bad50` | indexes `0x14`-byte records from the `+0xe8` table, max id `0x9c4` | I |
| `0x70018bad80` | reads 16-bit field `+0x10` of the `0x14`-byte record for id `x0` | I |
| `0x70018badb8` | indexes `0x14`-byte records at `+0xc350`, max id `0xdac` | I |
| `0x70018badf0` | reads 16-bit field `+0xc360` of the `0x14`-byte record for id `x0` | I |
| `0x70018bae2c` | indexes the 5-entry 32-bit array at `+0x1d50c` | I |
| `0x70018bae60` | scales index `x1`+1 and returns the table entry via `f_70018c1360` | I |
| `0x70018bb020` | variant of `f_70018bae60` adding a column offset before the lookup | I |
| `0x70018bb1e0` | looks up the record and optionally writes the result to *`x2` | I |
| `0x70018bb24c` | registers two Method_Broadcaster handlers from fields `+0x190` and `+0x198` | C |
| `0x70018bb534` | allocates a `0x30`-byte broadcaster and registers it, tail `f_70018b2df0` | I |
| `0x70018bb744` | sets state byte `+0x38` to 3 when `f_70018b2ef4` returns true | I |
| `0x70018bb77c` | resolves a name via `f_70018bb8c0` then sets state byte `+0x38` | I |
| `0x70018bb7c8` | sets flag `+0x3c` to 1 and state `+0x38` to 5 or 0 | I |
| `0x70018bb808` | sets state `+0x38` and `+0x3c` to 4 when `f_70018b2ef4` true | I |
| `0x70018bb840` | compares state byte `+0x38` with 6 after `f_70018b2ef4` | I |
| `0x70018bb88c` | sets state byte `+0x38` to 2 when `f_70018b2ef4` returns true | I |
| `0x70018bb8c0` | looks up a name in the map at `+0x30` via `f_70018bc410` | I |
| `0x70018bbad0` | frees the linked nodes chained at `+0x10` | I |
| `0x70018bbb30` | frees the linked nodes chained at `+0x10` | I |
| `0x70018bbb90` | destroys a vector: frees the [`x0`,+8) buffer then `f_7000602130` | I |
| `0x70018bbd00` | destructor freeing the `+0x10` chain and container storage | I |
| `0x70018bc1dc` | virtual destructor: two `f_700054b114` calls then tail `f_700061ccc0` | I |
| `0x70018bc240` | virtual clone: allocates `0x30` bytes and constructs the copy | I |
| `0x70018bc2f0` | virtual destructor: two `f_700054b114` calls then tail `f_70018b2df0` | I |
| `0x70018bc354` | virtual clone allocating `0x30` bytes then `f_700000e650` at `+0x4c0` | I |
| `0x70018bc410` | compares map keys with memcmp inside the hash bucket lookup | I |
| `0x70018bc590` | unordered_map insert: memcmp key, operator new, `__next_prime` | I |
| `0x70018bc940` | allocates an aligned array, throws bad_array_new_length when misaligned | I |
| `0x70018bcba0` | hash table rehash: popcount bucket sizing then `f_70018bcf10` | I |
| `0x70018bcf10` | allocates the aligned bucket array, throws bad_array_new_length | I |
| `0x70018bd170` | vtable slot 953: sets a flag then inserts entries via `f_70018bc590` | I |
| `0x70018bd4e4` | dispatches Method_Broadcaster handlers from fields `+0x108` and `+0x1c0` | C |
| `0x70018bd9ac` | looks up an unordered_map key through `f_70018bdb30` | C |
| `0x70018bdfbc` | clears byte `+0x78` and sets flag `+0x18` when `f_70018b2ef4` is true | I |
| `0x70018be210` | resets byte `+0x78` and copies a buffer via `f_700055b040` | I |
| `0x70018be3f8` | map lookup `f_70018bdb30` with pool TLS housekeeping around it | I |
| `0x70018be788` | moves three words plus byte `+0x18` from `x1` to `x0` | I |
| `0x70018be7b0` | frees the `+0x10` node chain then destroys the containers | I |
| `0x70018bebbc` | virtual destructor: two `f_700054b114` calls then tail `f_70018b2df0` | I |
| `0x70018bec20` | virtual clone: allocates `0x30` bytes and copies the fields | I |
| `0x70018becd0` | virtual destructor: two `f_700054b114` calls then tail `f_700061ccc0` | I |
| `0x70018bed34` | virtual clone allocating `0x30` bytes then `f_700000e650` at `+0x4c0` | I |
| `0x70018bee00` | allocates a buffer sized from the [`x0`,`x0`+8) range then `f_70018bef80` | I |
| `0x70018bef80` | grows the vector: allocates then rehashes via `f_70018bf060` | I |
| `0x70018bf060` | hash-table node insert: bucket index, links node, sets used byte | I |
| `0x70018bf1c0` | rehashes the table: `__next_prime` sizing then `f_70018bf530` | I |
| `0x70018bf530` | allocates the aligned bucket array, throws bad_array_new_length | I |
| `0x70018bf790` | vtable slot 954: clears fields at `+0x160` and rehashes via `f_70018bf1c0` | I |
| `0x70018bf9a0` | writes the string member to the ostream, else `f_7000017780` | I |
| `0x70018bf9f8` | builds a setRelativePathDirectoryRequest from the string at `+0x248` | C |

</details>
<details>
<summary><code>0x70018c0000</code> to <code>0x70018fffff</code> · 416 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70018c07a0` | serialises request fields into a stream, frees the temporaries | I |
| `0x70018c0a90` | bucket lookup: hashes the 32-bit key and returns the matching node | H |
| `0x70018c0bd0` | hash-table insert: bucket via popcount, link node, set used byte | I |
| `0x70018c0d30` | serialises the changelist request into a stream, tail `f_70000001d0` | I |
| `0x70018c1320` | copies the pointer pair and increments the refcount at `+0x8` | I |
| `0x70018c1344` | returns this`+0x10` as the subobject pointer | I |
| `0x70018c134c` | returns this`+0x40` as the subobject pointer | I |
| `0x70018c1360` | per-thread float value: `GetCurrentThread` plus `f_70012b3530`, FMA math | C |
| `0x70018c1540` | passes the `f_70018c1360` result to `f_70013f1050` with float 1.0 | I |
| `0x70018c15a0` | returns the per-thread slot at index*`0x9d0` from the TLS base | I |
| `0x70018c16b0` | hashes the current thread id with an xor-shift into 32 bits | I |
| `0x70018c1870` | multiplies the per-thread value by a float constant | I |
| `0x70018c1a40` | forwards the call to the per-thread handler `f_70018c1b60` | I |
| `0x70018c1b60` | searches the per-thread records at `+0x9c8` for a match | I |
| `0x70018c1cf0` | adds a per-thread float base and an offset, returns float | I |
| `0x70018c1f90` | initialises the loadscreen-wait state, calling `f_70005748e0` when `x0` is 0 | I |
| `0x70018c2430` | constructs the `0x420`-byte object: memsets regions, calls `f_70018c15a0` | I |
| `0x70018c2880` | appends the 8-byte value into the `0x400`-byte buffer at `+0x410` | I |
| `0x70018c2960` | memsets the `0x400`-byte buffer of the `0x420`-byte object | I |
| `0x70018c2a40` | allocates the `0x420`-byte object, constructs it, stores at `+0x558` | I |
| `0x70018c2a74` | allocates the `0x420`-byte object, memsets it, stores at `+0x558` | I |
| `0x70018c2ac0` | frees the pointer at `+0x558` and clears the slot | I |
| `0x70018c2af0` | initialises the record: magic words at `+0x0`..`+0x20`, count `+0x28` | I |
| `0x70018c2b50` | appends an entry to the 64-slot array at `+0x28` with memcpy | I |
| `0x70018c2c30` | byte-swaps the 32-bit input fields and stores the pair at `+0x20` | I |
| `0x70018c2e00` | appends to the 64-entry table at `+0x2c`: memset slot then `f_70018c2c30` | I |
| `0x70018c3000` | fills a record, copies it with memcpy, then tail `f_70018a8af8` | I |
| `0x70018c3140` | calls `f_70018a8ea8` on this`+0x8` and returns true | I |
| `0x70018c3160` | returns this`+0x8` as a member pointer | I |
| `0x70018c3168` | calls `f_70018a8ea8` on this`+0x8` and returns true | I |
| `0x70018c318c` | calls `f_70018a8ea8` on this`+0x8` and returns true | I |
| `0x70018c324c` | installs the vtable, clears `+0x8`, memsets `0x20c` bytes at `+0x110` | I |
| `0x70018c3290` | appends a pointer to the 32-entry array at `+0x10`, returns bool | I |
| `0x70018c32c0` | searches backward through the array at `+0x10` for a match | I |
| `0x70018c3370` | validates the tree-param record and dispatches on its 16-bit type | I |
| `0x70018c34b4` | vtable slot 0 constructor: installs vptrs at `+0x0`/`+0x320`, builds `+0x328` | I |
| `0x70018c35d0` | vtable slot 7: resets flag `+0x448` and initialises the tree at `+0x328` | I |
| `0x70018c36c0` | rebuilds the 16-byte entries at `+0x3b0` for index `x1` | I |
| `0x70018c3990` | indexes the `0x30`-byte record at `+0x348` by `x1`, calls `f_70018c16b0` | I |
| `0x70018c3b00` | copies the name with strncpy into a new buffer, updates the tree | I |
| `0x70018c3db4` | releases the four sub-arrays at `+0x328`, `+0x3c8`, `+0x358`, `+0x3f8` | I |
| `0x70018c4830` | vtable slot 4 update: walks the tree calling `f_70018c3370` and helpers | I |
| `0x70018c4f90` | iterates the tree params, calling `f_70018c3370` for each | I |
| `0x70018c5270` | decodes the 32-bit key, calls `f_70018c5460`, then reads flag `+0x970` | I |
| `0x70018c5460` | memsets a `0x800`-byte block then decodes the key via `f_70018c16b0` | I |
| `0x70018c573c` | returns the constant 0, a no-op stub | I |
| `0x70018c5744` | initialises the handle: zeroes fields, stores `+0x30` pointer, sets `+0x44` | I |
| `0x70018c5780` | loads a file: new[] buffer, calls `f_70018c59f0` and `f_70018c5fc0` | I |
| `0x70018c59f0` | opens the stream through virtual `+0x140` and allocates the read buffer | I |
| `0x70018c5b10` | duplicates the path with strcpy and copies fields into the new entry | I |
| `0x70018c5d50` | copies a file entry: new[] buffer, virtual `+0x30` read, `f_70005475d8` | I |
| `0x70018c5fc0` | resets reader state `+0x10` and rebinds the stream at `+0x140` | I |
| `0x70018c60bc` | destroys the reader: frees the buffer at `+0x130` and zeroes the range | I |
| `0x70018c6108` | deleting destructor: calls `f_70018c60bc` then frees the object | I |
| `0x70018c6130` | calls the virtual seek/read at `+0x140` vtable slot `+0x20` | I |
| `0x70018c625c` | copies the name with strcpy then calls two virtuals on the stream | I |
| `0x70018c62e0` | opens a file in rbFS mode through `f_70018c66d0` and reads it | C |
| `0x70018c68c0` | reads through the virtual `+0x140` slot `+0x20` with the given mode | I |
| `0x70018c6990` | reads via the virtual `+0x140` slot then updates `f_70005475d8` | I |
| `0x70018c6ad0` | searches the `+0x130` entries by 32-bit id `x1`, returns bool | I |
| `0x70018c6d34` | installs the vtable pointers at `+0x8`/`+0x30` and calls `f_7000536658` | I |
| `0x70018c6d90` | constructs the buffer holder: allocates new[] and copies the input | I |
| `0x70018c7000` | destroys the buffer keyed by `+0xd08` with pool TLS cleanup | I |
| `0x70018c71fc` | copies a string buffer allocated with new[] under the memory pool | I |
| `0x70018c73c0` | compares the name with strcmp and rebuilds the path via `f_70018c71fc` | I |
| `0x70018c7600` | locates the extension dot with strrchr and inspects the preceding byte | I |
| `0x70018c7690` | formats a string with vsprintf into the fixed stack buffer | I |
| `0x70018c7730` | finds a substring with strstr and returns the pointer past it | I |
| `0x70018c77b0` | lowercases every character of the string with tolower | I |
| `0x70018c7908` | creates the socket with `f_70018798f8` and builds its name string | C |
| `0x70018c79f4` | sends the queued packet through the socket pointer at `+0x40` | I |
| `0x70018c7a6c` | allocates a connection object and opens it via `f_70018c7908` | I |
| `0x70018c7c10` | initialises the handle: zeroes fields and stores the two pointer members | I |
| `0x70018c80e8` | copies a string with memmove then inserts it via `f_70018c8230` | I |
| `0x70018c81c0` | frees the connection node: its name string and `+0x18` chain | I |
| `0x70018c8230` | hash-map lookup of a connection name using memcmp on the key | I |
| `0x70018c8460` | unordered_map insert for connections: memcmp, `__next_prime`, `f_70018c8940` | I |
| `0x70018c8940` | allocates the aligned map storage, throws bad_array_new_length | I |
| `0x70018c8ba0` | constructs the map sentinel: vtable at `+0x0`, count at `+0x8` | I |
| `0x70018c8bbc` | deleting destructor: calls `f_70018c8bb8` then frees the object | I |
| `0x70018c8bf8` | checks flag `+0x762` then calls `f_70005398c0` to size a block | I |
| `0x70018c8e04` | formats a message with vsprintf and sends it via `f_70018c79f4` | I |
| `0x70018c8ec8` | reads the descriptor at `+0x2f8` and the object at `+0xdc8`, copies it | I |
| `0x70018c90b4` | returns the handle from `+0x768` and clears its `+0x0`/`+0x28` fields | I |
| `0x70018c9100` | expands the string buffer through `f_70013df4e0` and `f_70013df800` | C |
| `0x70018c91e0` | lazy static init guarded by `__cxa_guard_acquire`, builds via `f_70018c9100` | C |
| `0x70018c9320` | looks up a name via `f_70013e1390` and returns 0 when missing | I |
| `0x70018c9460` | looks up an object via `f_70013de940`, falling back to `x19` | I |
| `0x70018c9490` | looks up the descriptor by name via `f_70013e1390`, returns bool | I |
| `0x70018c9510` | appends bytes into a `std::string`, reallocating with `MemAlign` | I |
| `0x70018c9a60` | string assignment: `f_70018c96c0` then memmove into a new buffer | I |
| `0x70018c9b90` | resolves the descriptor by name and copies the string via `f_70018c9510` | I |
| `0x70018c9d40` | resolves the descriptor and copies the string with an extra argument | I |
| `0x70018c9f70` | copies the named string into the container, tail `f_700055b040` | I |
| `0x70018ca1d0` | splits the delimited string with memchr and stores the pieces | I |
| `0x70018ca450` | copies a `std::string`, inline or heap, into a new buffer | I |
| `0x70018ca570` | parses space-separated floats with atof into a vector | I |
| `0x70018ca770` | splits the string into tokens, copying each into the vector | I |
| `0x70018cabb0` | copies the parsed float vector out with memcpy | I |
| `0x70018cac40` | uppercases the string copy with toupper and stores it | I |
| `0x70018cadf0` | uppercases via toupper and assigns through `f_70018c96c0` | I |
| `0x70018cafa0` | parses an int with atoi from offset `+0x581` and stores it | I |
| `0x70018cb070` | looks up an uppercased name via `f_70013de940`, returns bool | I |
| `0x70018cb0f0` | parses the looked-up string as float with atof, else 0.0 | I |
| `0x70018cb120` | parses an optional value via `f_70018cb160`, returns value plus flag | I |
| `0x70018cb160` | parses a value from the stringstream into a `std::string` member | I |
| `0x70018cb330` | parses a float with atof from offset `+0xae` and stores it | I |
| `0x70018cb400` | parses the optional value via `f_70018cb160`, combining flag bits | I |
| `0x70018cb4e0` | parses the looked-up string as int with atoi, else 0 | I |
| `0x70018cb6b0` | resets the container: zeroes fields, calls `f_700154104c` and `f_70015410b4` | I |
| `0x70018cb750` | destructor: vtable from `+0x308`, destroys vector at `+0x8` | I |
| `0x70018cb7f0` | deleting destructor: calls `f_70018cb750` then frees the object | I |
| `0x70018cb820` | adds a member: reads flag at `+0x20`, appends via `f_70018cc224` | I |
| `0x70018cb980` | removes a member: scans vector `+0x8` and memmoves entries down | I |
| `0x70018cba00` | rebuilds member entries: walks vector `+0x8`, appends via `f_70018cc224` | I |
| `0x70018cbbf0` | stores byte at `+0x20` and notifies each entry at `+0x8` | I |
| `0x70018cbc40` | scans vector `+0x8` for an entry with `+0x58` set | I |
| `0x70018cbc80` | returns whether a `+0x8` vector entry matches a 32-bit value | I |
| `0x70018cbce0` | returns whether a `+0x8` vector entry field is zero | I |
| `0x70018cbd40` | writes boolean `x2`&1 into `+0x59` of a vector entry | I |
| `0x70018cbd90` | walks vector `+0x8` calling `f_70018ce638` and `f_70018ce648` | I |
| `0x70018cbe20` | walks vector `+0x8` forwarding `x1` to `f_70018ce638` | I |
| `0x70018cbeb0` | finds first non-null pointer in vector `+0x8`, else null | I |
| `0x70018cbf00` | updates every member, ending with `f_700000e650` at `+0x4c0` | I |
| `0x70018cc240` | under lock reads `+0x778` and compares key at `+0x10` | I |
| `0x70018cc314` | under lock adds the player's `+0x408` object to `VoiceChat` | C |
| `0x70018cc5bc` | allocates `0x58` bytes for `+0x778` and builds two sub-objects | I |
| `0x70018cc684` | destroys and clears the object at `+0x778` via `f_70018cc6d0` | I |
| `0x70018cc6d0` | erases container entries at `+0x408` using memmove | I |
| `0x70018cc80c` | locks, runs member refresh `f_70018cc860`/`f_70018cbf00`, unlocks | I |
| `0x70018ccad4` | locks, tests `+0x10` then forwards flag to `f_70018cbbf0` | I |
| `0x70018ccb44` | locks, compares `+0x10` with `x20`, rebuilds via `f_70018cba00` | I |
| `0x70018ccbbc` | builds a `0x28`-byte object with vtable from `+0x350` | I |
| `0x70018ccc50` | dispatches to `f_70018cd500` when `+0x28` set; `0xa0a1` sentinel | I |
| `0x70018ccdb8` | deleting destructor: calls `f_70018ccc0c` then `f_7001541118` | I |
| `0x70018ccdf0` | allocates `0x20` bytes, vtable `+0x330`, starts `f_70018ccf20` | I |
| `0x70018ccf20` | virtual dispatch on `+0x10` then runs `f_70018cd110` under lock | I |
| `0x70018ccfd0` | allocates `0x20` bytes with vtable `+0x340`, starts `f_70018cd100` | I |
| `0x70018cd100` | empty stub: no operations, returns immediately | H |
| `0x70018cd110` | builds a basic_string from range `+0x8`, calls `f_70018cd890` | I |
| `0x70018cd2a0` | fills the 16 bytes at `+0x20` with `0xa0a1` sentinels | I |
| `0x70018cd3e0` | iterates range `+0x8` calling `f_70018ce638` and `f_70018ce648` | I |
| `0x70018cd48c` | returns 32-bit field `+0x5c` via `f_70018cbeb0` lookup | I |
| `0x70018cd4c4` | null-checked tail call into `f_70018cbc80` | I |
| `0x70018cd4d4` | null-checked tail call into `f_70018cbce0` | I |
| `0x70018cd4e4` | null-checked tail call `f_70018cbd40` with bool `x2` | I |
| `0x70018cd500` | validates table at `+0x28` against `0xa0a1`, returns boolean | I |
| `0x70018cd890` | grows table at `+0x20` past `0x66`, moving entries | I |
| `0x70018cde20` | inserts `0x18`-byte elements into container `+0x10` via memmove | I |
| `0x70018cdfb0` | inserts `0x18`-byte elements into container `+0x0` via memmove | I |
| `0x70018ce154` | constructs headset object (vtable `+0x358`) and spawns Headset Thread | C |
| `0x70018ce41c` | constructs member object with vtable `+0x358` and copies strings | I |
| `0x70018ce53c` | destructor: vtable `+0x358`, virtual teardown of `+0x8` | I |
| `0x70018ce60c` | deleting destructor: calls `f_70018ce53c` then `f_7001541118` | I |
| `0x70018ce648` | null-checked tail call `f_70018cfbd0` on `+0x10` | I |
| `0x70018ce658` | Member::`OnHeadsetUpdated`: vcall then recompute encoder state, tail `f_7001539cc0` | C |
| `0x70018ce90c` | virtual call then stores byte flag at `+0xa9` | I |
| `0x70018ce9f8` | forwards three arguments to `f_70018d1a7c` after vcall | I |
| `0x70018ceaa0` | reads queue at `+0xee0`, compares via `f_7001524610`, tail `f_70018d12d0` | I |
| `0x70018ceea4` | returns sample rate at `+0x80`, default `0xbb80` | I |
| `0x70018ceeb8` | returns channel count at `+0x84`, default 2 | I |
| `0x70018cf124` | tail call `f_70018cfc00` on pointer at `+0x10` | I |
| `0x70018cf12c` | virtual dispatch on `+0x8` then reads `+0x8` field | I |
| `0x70018cf270` | when `+0x58` equals 0xf, tail `f_70018cf2f0` with `+0x1b0` | I |
| `0x70018cf2f0` | allocates strlen`+0x10` bytes and copies the headset name | I |
| `0x70018cf8b0` | resizes the buffer at `+0x8` to `x1` entries via memset | I |
| `0x70018cf9dc` | virtual deleting stub forwarding to `f_7001541118` | I |
| `0x70018cfb48` | sets flag `+0x1c` and calls `f_7001538140` | I |
| `0x70018cfba4` | deleting destructor: calls `f_70018cfb48` then `f_7001541118` | I |
| `0x70018cfbdc` | tail `nn::audio::GetAudioOutChannelCount` on `+0x150` | C |
| `0x70018cfbe8` | tail `nn::audio::GetAudioOutSampleRate` on `+0x150` | C |
| `0x70018cfbf4` | tail `f_700153b7c4` on the object at `+0x20` | I |
| `0x70018cfc10` | clears the byte flag at `+0x1f` | I |
| `0x70018cfc1c` | audio-out teardown: checks `+0x1e`, `StopAudioOut`, tail `f_7001538054` | C |
| `0x70018cfc84` | deleting audio-out destructor: `StopAudioOut`, sets `+0x18`=1, frees | C |
| `0x70018cfe9c` | closes audout and releases buffer via `GetAudioOutBufferDataPointer` | C |
| `0x70018cff0c` | opens audio out: `InitializeAudioOutParameter`, `OpenAudioOut`, sleep, query format | C |
| `0x70018d00e0` | audio-out pump: sleeps 0x2710us, takes released buffers | C |
| `0x70018d0340` | sets flag `+0x1c` with vtable `+0x370` and calls `f_7001538140` | I |
| `0x70018d039c` | deleting destructor: calls `f_70018d0340` then `f_7001541118` | I |
| `0x70018d03c8` | stores byte `x1` at `+0x20` of the object `+0x8` | I |
| `0x70018d03d4` | stores byte `x1` at `+0x21` of the object `+0x8` | I |
| `0x70018d03e0` | returns max(1, `GetAudioInChannelCount`()) on the audin object | C |
| `0x70018d0408` | returns `GetAudioInSampleRate`() defaulting to `0x1f40` | C |
| `0x70018d0434` | maps `GetAudioInSampleFormat`() to an internal format, default 2 | C |
| `0x70018d0478` | computes the audin frame count from `GetAudioInSampleRate`, default `0x50` | C |
| `0x70018d04b8` | tail `f_700153b740` on the object at `+0x28` | I |
| `0x70018d04c4` | clamps requested size to the maximum from `f_700153b740` | I |
| `0x70018d0544` | clears the byte flag at `+0x1f` | I |
| `0x70018d0550` | audio-in teardown: `StopAudioIn`, closes, tail `f_7001538054` | C |
| `0x70018d05c4` | deleting audio-in destructor: `StopAudioIn` then frees the object | C |
| `0x70018d0650` | audio-in state machine: `ListAudioIns`, open, `StartAudioIn`, store state | C |
| `0x70018d07dc` | closes audin at `+0x1078` and releases buffer at `+0x11e8` | C |
| `0x70018d085c` | opens default audin: `InitializeAudioInParameter`, `OpenDefaultAudioIn`, query rate/format | C |
| `0x70018d0aa0` | audin pump: sleeps, gets released input buffer, appends for capture | C |
| `0x70018d0bd4` | initialises an `x1`*`x2` sample buffer with vtable `+0x380` | I |
| `0x70018d0c08` | clears the sample ring at `+0x18` and resets `+0x10` | I |
| `0x70018d0c30` | pushes a sample into the ring, incrementing count at `+0x10` | I |
| `0x70018d0ca0` | returns whether the ring holds more than the target size | I |
| `0x70018d0d58` | destructor: vtable `+0xc00`, frees the buffer at `+0x18` | I |
| `0x70018d0da4` | deleting destructor: vtable `+0x380`, frees buffer at `+0x18` | I |
| `0x70018d0e00` | Microphone Thread body: zeroes `0x100c` buffer, inits libfvad | C |
| `0x70018d0e84` | destructor: releases the vad instance at `+0x8` | I |
| `0x70018d0ec0` | deleting destructor: calls `f_70018d0e84` then `f_7001541118` | I |
| `0x70018d0efc` | appends PCM into the `0x1000` buffer at `+0x10` | I |
| `0x70018d0f50` | runs libfvad vad over buffered PCM, returns speech flag | I |
| `0x70018d1258` | consumes `x1` bytes from the capture buffer, memmoves the rest | I |
| `0x70018d1294` | destructor: vtable `+0x390`, calls `f_700153b6e4`/`f_700153b62c` | I |
| `0x70018d12d0` | copies samples to buffer`+0x6` and sets the size | I |
| `0x70018d1330` | takes 8 entries from the buffer at `+0x8` and memcopies rest | I |
| `0x70018d1404` | starts Microphone Thread and sizes the capture buffer | C |
| `0x70018d14a0` | capture callback: sizes a frame from audin rate/format, copies PCM | I |
| `0x70018d1724` | wraps `x1`/`x2` samples into a buffer via `f_70018d1db4` | I |
| `0x70018d17b4` | destructor: vtable `+0x3a0`, tears down encoder at `+0x48` | I |
| `0x70018d1850` | encode callback: reads frame size `+0x7c`, copies encoded bytes | I |
| `0x70018d1a7c` | returns half of `f_700153b740`(object`+0x48`) | I |
| `0x70018d1a98` | forwards the even byte count from `x1` to `f_700153b95c` | I |
| `0x70018d1bf4` | builds codec pair: vtable `+0xce8`, calls `f_70018d85e0` when `x1`/`x2` given | I |
| `0x70018d1c7c` | destructor: vtable `+0xce8`, frees object at `+0x8` | I |
| `0x70018d1cb8` | deleting destructor: calls `f_70018d1c7c` then `f_7001541118` | I |
| `0x70018d1ce4` | decodes a frame via `f_70018d83f0`, returns 0/1 | I |
| `0x70018d1d34` | reinitialises codec: frees `+0x8` then calls `f_70018d85e0` | I |
| `0x70018d1db4` | constructor: vtable `+0x310`, allocates via `f_7001908800` | I |
| `0x70018d1e20` | destructor: vtable `+0xd08`, frees object at `+0x8` | I |
| `0x70018d1e88` | reports kind 2 and half of `LD32[x4]` via `f_7001909b50` | I |
| `0x70018d1ee8` | reinitialises codec at `+0x8` with `f_7001908800`/`f_7001908870` | I |
| `0x70018d1f50` | allocates/initialises the `0x2f8`-byte vad state via `f_70018d2190` | I |
| `0x70018d2500` | resets `0xb80`-byte frame history and rebuilds via `f_70018d25c0` | I |
| `0x70018d25c0` | vad frame step: runs libfvad `f_70018d35e0` on frame at `+0x2dc` | I |
| `0x70018d2fd0` | computes band energies over `0x1e0`/`0xf0`/`0xa0` samples | I |
| `0x70018d3070` | zeroes the ten 16-byte fields from `+0x0` to `+0x90` | I |
| `0x70018d30a0` | downsamples a band to `x1`/2 16-bit coefficients | I |
| `0x70018d3210` | computes a decimated band and writes result to `x2` | I |
| `0x70018d3320` | sums a band over tables at `+0x4` and `+0x30` | I |
| `0x70018d3520` | filters a band with six fixed coefficients into 16-bit output | I |
| `0x70018d4010` | derives a bit index from `x2` by smearing and scaled division | I |
| `0x70018d4130` | halves `x2`, adds `0x20000`, divides by `x2` | I |
| `0x70018d4200` | signed divide `x0` by `x1` when low 16 bits nonzero | I |
| `0x70018d4220` | accumulates 16-bit samples, then calls `f_7001c1fef0` | I |
| `0x70018d4620` | validates frame length against 3, calls `f_70018d9620`/`f_70018f2bc0` | I |
| `0x70018d46a0` | initialises codec: rejects lengths above `0x3e7f`, memsets, calls `f_70018f9730` | I |
| `0x70018d49a0` | zeroes a table of `x2` 4-byte words at `x1` | I |
| `0x70018d4b60` | computes sqrt-based float curve from ratio `x2`/`x1` | I |
| `0x70018d4e40` | returns whether a float division of `x1`*`x2` is positive | I |
| `0x70018d4f00` | codec dispatcher: switches on `0x4fc`/`0x3774` sizes, calls transforms | I |
| `0x70018d7790` | derives a rate from `+0x90`/`+0xa4` with `0x3e8` guard | I |
| `0x70018d7810` | packs two small fields into `x0` using `0x190` steps | I |
| `0x70018d78a0` | recursive splitter: halves `x2`-1 and re-enters `f_70018d4f00` | I |
| `0x70018d7bc0` | scores `x2`/`x3` against `0xc8`/`0x28` bounds, clamped to `0x101` | I |
| `0x70018d7c50` | scales `x1`/`x6` by `0x9a7`/`0x1062`, stores kind 5 | I |
| `0x70018d7d90` | converts int to float, divides, stores the 4-band result | I |
| `0x70018d7ed0` | interpolates a gain from `x0`/`x5` against `0x2ee0` and `+0x78` | I |
| `0x70018d7ff0` | computes frame counts from sample rate `0xbb80` and `x6` | I |
| `0x70018d81f0` | computes a 0.5/1.0 float ramp from the `0xbb80` rate | I |
| `0x70018d82e0` | tests a 0.1 float threshold and writes kind 10 | I |
| `0x70018d83f0` | wraps `f_70018d4f00`, scaling `+0x90` by 1/100 | I |
| `0x70018d85e0` | encoder setup: zeroes state, seeds defaults, calls `f_70018d7790` | I |
| `0x70018d9630` | resets the `0x4f28`-byte codec state at `+0x4f10` | I |
| `0x70018d9750` | main encode entry: reads `+0x44`, writes bits, ends `+0x60` | I |
| `0x70018daca0` | clears `0x2768` bytes of frame state, seeds via `f_70018dacf0` | I |
| `0x70018dacf0` | converts `x0` to fixed-point by clz scaling, adds `0xf80` | I |
| `0x70018dad60` | initialises codec limits `0x4b0`/`0x9c4` and zeroes fields | I |
| `0x70018dadd0` | quantiser: reads block count `+0x11e8`, calls `f_70018dba00`/`f_70018dbad0` | I |
| `0x70018dba00` | packs two 16-bit gains into `x2`/`x3` with `0xfc00` bounds | I |
| `0x70018dbad0` | clamps `x0` to plus/minus `0xbf` and indexes 32/16-bit tables | I |
| `0x70018dbb50` | maps `+0x8` through `0x5dbf`/`0x3e80`/`0xac43` thresholds to a code | I |
| `0x70018dbd30` | copies header fields from `x1` into `+0x17d0` and quantises | I |
| `0x70018dc360` | runs the subband pass over `+0x11e0` via `f_70018dc720` | I |
| `0x70018dc5a0` | divides `+0x11e0` by 1000 and stores at `+0x38` | I |
| `0x70018dc720` | zeroes a `0x130`-byte block and links buffer at `+0xd3c` | I |
| `0x70018dcac0` | scales block `+0xa8` by `+0x11c`/`+0x124` factors, copies | I |
| `0x70018dcc20` | inverse-quantises `x3` coefficients into 16-bit values | I |
| `0x70018dcd80` | dequantises the `0x130`-byte block using `+0x10c`/`+0x114` scales | I |
| `0x70018dd410` | accumulates a 16-bit weighted sum `x4` times into `+0x4` | I |
| `0x70018dd470` | inverse transform pass calling `f_70018dcc20` with `+0x10c` | I |
| `0x70018dd660` | initialises the bit reader base `x1`, size `x2`, zeroed counters | I |
| `0x70018dd690` | bit reader: divides `+0x20` by `x3`, advances `+0x24` | I |
| `0x70018dd7f0` | bit reader variant shifting by `x3`, updates `+0x24`/`+0x2c` | I |
| `0x70018dd960` | bit reader peeking `x2` bits, updating `+0x24` | I |
| `0x70018ddaa0` | bit writer: emits low `x1` bits from byte table `x2` | I |
| `0x70018ddc10` | chooses a bit width from `x2` up to `0x100`, calls `f_70018dd690` | I |
| `0x70018ddd30` | byte-aligns the bit buffer when `+0x10`+`x2` exceeds `0x21` | I |
| `0x70018dddd0` | masks `x2` low bits from `+0x24` and ORs `x1` | I |
| `0x70018dde60` | memmoves the buffer tail at `+0x0` and stores new length | I |
| `0x70018ddea0` | bulk bit read: shifts by clz32 of `+0x20`, stores width `+0x30` | I |
| `0x70018de530` | codes one subband: `0x24`-byte stride over the `0x17e8` region | I |
| `0x70018de920` | scales the count at `+0x2` by `x3` over table `+0x28` | I |
| `0x70018de9d0` | encodes a band group: rounds `x4` to 16, writes bits | I |
| `0x70018df650` | packs the triple at `x1+0x0`/`+0x8`/`+0x10` into bits | I |
| `0x70018df950` | reads scale tables `+0xae8`/`+0xaf0`/`+0xb00` and decodes | I |
| `0x70018dfdd0` | initialises a decoder bit reader with base, size, flag | I |
| `0x70018dfef0` | computes count `+0x28` by dividing `+0x20` by `x1` | I |
| `0x70018dff10` | computes `+0x28` as `+0x20` shifted by `x1`, returns when covered | I |
| `0x70018dff40` | subtracts scaled counts from the accumulator at `+0x24` | I |
| `0x70018e0000` | peeks `x1` bits from `+0x20`, conditionally updates `+0x24` | I |
| `0x70018e00c0` | decodes a multi-bit value from byte table `x1` | I |
| `0x70018e0180` | derives a bit width from `x1`-1 up to `0x100`, stores `+0x30` | I |
| `0x70018e03d0` | consumes `x1` bits when available, advancing `+0x18` | I |
| `0x70018e0450` | writes an 8-plus-bit escape using the table at `+0xb08` | I |
| `0x70018e0700` | decodes an 8-plus-bit escape symbol using table `+0xb08` | I |
| `0x70018e0ab0` | computes a code from bytes `+0x2`/`+0x5`, tail bit writer | I |
| `0x70018e0b60` | tail-calls the bit writer with byte `x1` and table `+0xa00` | I |
| `0x70018e0b80` | when byte `+0x11bd` is 2, scales `+0x11e0` by `x9` | I |
| `0x70018e0ce0` | encodes the header from `x1`-4 and `+0x70` fields | I |
| `0x70018e1570` | computes field lengths via bit counts, stores the minimum | I |
| `0x70018e1930` | counts the bits of `x3` as `0x1f`-clz, accumulating | I |
| `0x70018e1a40` | sums shifted halves of `x3` into a total bit count | I |
| `0x70018e1ae0` | encodes one value against the 16-bit table at `+0x9f0` | I |
| `0x70018e1dd0` | quantises the region at `+0x13fa` via `f_70018dadd0` | I |
| `0x70018e1e80` | top-level codec routine: reads `+0x120c`, runs six sub-passes | I |
| `0x70018e2c60` | reads count at `+0xc`, calls `f_70018e2e40` when nonzero | I |
| `0x70018e2e40` | unpacks one 32-bit word into `0x3fff` and `0x7fff` fields | I |
| `0x70018e2f30` | large setup calling five helpers, stores state 2 at `+0xf0` | I |
| `0x70018e31b0` | fills a float table advancing the pointer by `0x10` | I |
| `0x70018e3270` | takes min of two counts, calls `f_70018e32f0` | I |
| `0x70018e32f0` | double-precision multiply-accumulate loop over `x2` elements | I |
| `0x70018e3400` | loops abs(`x2`)+1 times and handles the odd tail | I |
| `0x70018e35b0` | walks `x2` elements negating and storing constant 4 | I |
| `0x70018e36c0` | branches on `x1` and tail-calls memset | I |
| `0x70018e3a70` | large loop memsets buffers and calls five helpers | I |
| `0x70018e5a30` | computes a 16-bit value and stores it at `x1` | I |
| `0x70018e5af0` | reads fields including `+0x990`, calls `f_70018dd410` | I |
| `0x70018e5cf0` | loads object, scales by 0.5, calls two helpers | I |
| `0x70018e5f80` | zeroes a buffer of `x4` elements then fills it | I |
| `0x70018e6320` | float-multiply loop calling `f_70018e5f80` on each block | I |
| `0x70018e6920` | loop calling sqrtf over the samples in `x4` | I |
| `0x70018e70c0` | memsets a region and copies one 8-byte value | I |
| `0x70018e7310` | allocates a stack buffer with alloca and fills it | I |
| `0x70018e7760` | zeroes a buffer and iterates `x4` elements | I |
| `0x70018e7c70` | copies `x5` elements then calls `f_70018e5f80` | I |
| `0x70018e7e50` | float fma over a short array of `x1` elements | I |
| `0x70018e7f20` | writes values into a 32-bit array at `x1` | I |
| `0x70018e8110` | large routine using exp and log10 to fill a table | I |
| `0x70018e9850` | zeroes many stack slots then loops over 8-byte entries | I |
| `0x70018e9a60` | tests `+0x11e4` then calls five helpers | I |
| `0x70018e9d00` | copies 32-bit words and stores constant 2 | I |
| `0x70018e9de0` | guarded four-call sequence over a vector | I |
| `0x70018e9f00` | forwards the sub-array at `x0`+(`x8`<<2) to a helper | I |
| `0x70018e9f70` | indexes backwards from `x2`-1 and calls two float helpers | I |
| `0x70018ea150` | walks pairs of 32-bit words adding offsets | I |
| `0x70018ea210` | loops with 0.5 constant calling `f_70018ea9c0` | I |
| `0x70018ea270` | calls `f_70018eb990` then iterates over the results | I |
| `0x70018ea330` | calls `f_70018ec550` and checks the count at `+0x1220` | I |
| `0x70018ea3f0` | guards on `+0x11e4` and `+0x121c` then calls two drivers | I |
| `0x70018ea820` | scales a field by `0x19` and calls `f_70018f0de0` | I |
| `0x70018ea9c0` | huge stack routine calling `f_70018eb930` in nested loops | I |
| `0x70018eb930` | multiplies 32-bit words by a factor and rotates them | I |
| `0x70018eb990` | loops blocks calling three block helpers | I |
| `0x70018ebee0` | processes rows calling `f_70018eb930` for each | I |
| `0x70018ec1d0` | iterates `x1` items accumulating into `x11` | I |
| `0x70018ec550` | sets pointers from `+0x12ad` and calls four helpers | I |
| `0x70018ec700` | computes a clamped 16-bit ratio and stores it | I |
| `0x70018ec7f0` | accumulates a quarter of 16-bit samples into `x0` | I |
| `0x70018ec830` | reads struct `x2` and dispatches to six helpers | I |
| `0x70018ecb50` | scans a 16-bit table with a doubling index | I |
| `0x70018ecfa0` | writes values into a 32-bit array in a loop | I |
| `0x70018ed170` | halves an accumulator until it becomes zero | I |
| `0x70018ed1d0` | tail-calls memset for a size rounded to four | I |
| `0x70018ed2a0` | copies rows described by stack arguments `+0x60` and `+0x68` | I |
| `0x70018ed9f0` | reads a byte flag then calls two lookup helpers | I |
| `0x70018edb30` | large merge using memmove and memset over `+0x1214` data | I |
| `0x70018eec60` | copies blocks of `0x38`-byte records | I |
| `0x70018efb50` | fills a 16-bit range then zeroes the remainder | I |
| `0x70018efd20` | shifts records with memmove and refills the gap | I |
| `0x70018f0de0` | builds a table via `f_70018f1310` and copies it | I |
| `0x70018f1310` | encodes a sample index into a packed 32-bit value | I |
| `0x70018f1380` | reads four words from `x5` and calls `f_70018dacf0` | I |
| `0x70018f15a0` | stores an 8-bit state and follows a jump table | I |
| `0x70018f1620` | mixes two buffers sized `x5` and `x7`+`x5` | I |
| `0x70018f1710` | guarded by `+0x11ec`, dispatches six helpers | I |
| `0x70018f1a70` | allocates `x3`*`x2` floats and fills them with sqrt math | I |
| `0x70018f2370` | mixes ranges ending at `x6`+`x4` | I |
| `0x70018f24b0` | computes exp and exp2 curves, clears `+0x2b4` | I |
| `0x70018f2800` | loops writing encoded indices via `f_70018f1310` | I |
| `0x70018f2990` | loops calling `f_70018f1310` with accumulator starting at zero | I |
| `0x70018f2a80` | sums the bytes of a buffer | I |
| `0x70018f2b00` | stores a handle at `+0x1200` and clears `+0x127c` | I |
| `0x70018f2bc0` | queries 48000/960 format, returns an offset from the result | I |
| `0x70018f2c10` | queries the 48000/960 format then zeros the buffer | I |
| `0x70018f2d20` | huge format dispatcher calling six block helpers | I |
| `0x70018f6530` | mixes four helpers over a block, branches on `LD32[x10]` | I |
| `0x70018f6a40` | allocates a stack buffer and computes square roots | I |
| `0x70018f6f90` | builds a stack record then tails into memset | I |
| `0x70018f7320` | compares fields against 1 and returns 0 or 1 | I |
| `0x70018f7600` | large table fill using exp and memcpy | I |
| `0x70018f8600` | scales values by 0.5 and calls `f_70018fb220` | I |
| `0x70018f8d80` | computes log-based gain values from stack arguments | I |
| `0x70018f9730` | fills a block from stack arguments and memsets the rest | I |
| `0x70018f9fe0` | classifies 48000-Hz sample counts and stores the class | I |
| `0x70018fa040` | maps sample counts `0x3e80`/`0xbb80` to an enum | I |
| `0x70018fa0c0` | moves elements with memmove and flags state 7 | I |
| `0x70018fa2d0` | walks the count at `+0x8` over the array at `+0x20` | I |
| `0x70018fa340` | computes a log2-like index from bits at `+0x20` | I |
| `0x70018fa390` | finds the first positive entry in a 32-bit array | I |
| `0x70018fa420` | computes a linear hash of `x0` with two constants | I |
| `0x70018fa440` | square-root table over `x3` elements | I |
| `0x70018fa630` | reads pointer and count pair and scales by 1.0 | I |
| `0x70018fa780` | memsets a region derived from the pointer at `+0x20` | I |
| `0x70018fa910` | exp and sqrt shaping over a block | I |
| `0x70018faf20` | indexes 16-bit entries from the pointer at `+0x20` | I |
| `0x70018fb220` | mixes a 32-bit array into the destination | I |
| `0x70018fb360` | large mix routine calling `f_70018fc3c0` | I |
| `0x70018fc3c0` | six-way audio block dispatcher | I |
| `0x70018fcf00` | block driver reading stack args and calling `f_70018fe0c0` | I |
| `0x70018fd660` | allocates `x1`*`x2` bytes on the stack and copies | I |
| `0x70018fd880` | processes a block through `f_7001900e80` and four helpers | I |
| `0x70018fdea0` | allocates a product-sized stack buffer and copies into it | I |
| `0x70018fe0c0` | large block routine clearing a slot value | I |
| `0x70018feb10` | copies and processes a block via `f_70018ff090` | I |
| `0x70018ff090` | three-helper block transform | I |
| `0x70018ff410` | forwards a block to `f_70018ddd30` | I |
| `0x70018ff590` | returns early when `x1` >= `x2` else calls `f_70018ddd30` | I |
| `0x70018ff800` | calls three helpers to prepare a block | I |
| `0x70018ffa20` | forwards a sub-range to `f_70018e03d0` | I |
| `0x70018ffb30` | loops within a range then calls `f_70018e03d0` | I |
| `0x70018ffd10` | computes log-scaled values over the block | I |

</details>
<details>
<summary><code>0x7001900000</code> to <code>0x700193ffff</code> · 230 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001900030` | computes a clamped `0x7fe0`/`0x4000` ratio then tails | I |
| `0x7001900120` | compares sizes then calls `f_70018dff40` | I |
| `0x7001900210` | cosine window table generator | I |
| `0x7001900a60` | zeros a stack array then fills it in pairs | I |
| `0x7001900e80` | windowing helper using cos and sqrt | I |
| `0x70019010d0` | paired window computation calling the cosine helper | I |
| `0x70019012d0` | square root over `x1` elements, unrolled by four | I |
| `0x7001901410` | square-root normalisation of `x3` elements | I |
| `0x7001901780` | accumulates a signed word then tails into `f_70018ddc10` | I |
| `0x7001901850` | picks min and max indices and interpolates two doubles | I |
| `0x7001901a80` | rounds `x0` up to a power-of-two boundary | I |
| `0x7001901ad0` | large block routine reading a stack count | I |
| `0x70019029b0` | walks entries at `+0x28` calling `f_7001902fa0` | I |
| `0x7001902d50` | iterates a table at `+0x28` calling `f_7001902fa0` | I |
| `0x7001902fa0` | core table element routine reading count at `+0x8` | I |
| `0x7001903700` | packs a run of values then tails into `f_7001902fa0` | I |
| `0x7001903770` | zeroes a `0x36a8`-byte pool after storing its owner | I |
| `0x70019037a0` | computes percentages from counters at `+0x1d14` and `+0x1d18` | I |
| `0x7001903d50` | prepares arguments then tails into `f_70019037a0` | I |
| `0x7001903e80` | very large scene updater using log and sqrt | I |
| `0x7001906540` | copies a block and clears one float | I |
| `0x7001906870` | walks count `+0x14` over data `+0x10`, selects 6 or 17 | I |
| `0x7001906b60` | processes rows at `+0x18` and clears the `+0x4` word | I |
| `0x70019075f0` | tests flag `+0x4`, reads a byte, calls three helpers | I |
| `0x7001907710` | inserts or removes elements with memmove | I |
| `0x7001907bf0` | inserts one element using memmove and two helpers | I |
| `0x7001907ce0` | rescales an `x1`-by-`x2` table after null guards | I |
| `0x7001908140` | splits a small value into two bytes at `x1` | I |
| `0x7001908180` | computes a scaled value from byte fields at `x0` | I |
| `0x7001908230` | expands packed byte flags into an output array | I |
| `0x7001908800` | bounds-checks an id then calls two lookups | I |
| `0x7001908870` | selects on `0x3e7f`/`0x3e80` then calls five helpers | I |
| `0x7001908a40` | validates a range, calls three helpers, stores `+0x48` | I |
| `0x7001908db0` | large setup writing `+0x44` from helper results | I |
| `0x7001909b50` | loops `x4` times calling `f_7001908a40` | I |
| `0x7001909d00` | classifies a byte into 1, 2 or 3 | I |
| `0x7001909d50` | computes a 48000/`x6` stride and writes `0x2198` | I |
| `0x7001909e70` | initialises two sub-objects at +0 and `+0x10c0` | I |
| `0x7001909eb0` | constructor storing arguments at `+0x28` and `+0x30` | I |
| `0x700190aaf0` | clears a `0x10c0`-byte object and sets two flags | I |
| `0x700190ab40` | derives reciprocals from `+0x924` and stores at `+0x104c` | I |
| `0x700190abd0` | shifts a buffer indexed by `+0x90c` and memsets the tail | I |
| `0x700190b300` | derives a stride at `+0x1064` from count `+0x918` | I |
| `0x700190b330` | rebuilds the table only when `+0x90c` differs from `+0x10b4` | I |
| `0x700190b580` | resamples a buffer using counters `+0x920` and `+0x918` | I |
| `0x700190be00` | guards on `+0x1058` then calls `f_70018e1930` | I |
| `0x700190bfe0` | makes an `x6`-halfword stack buffer and calls `f_70018e1930` | I |
| `0x700190c100` | scales a table of 16-bit values in place | I |
| `0x700190c170` | builds 5-word records for `x1` entries | I |
| `0x700190c320` | reads eight fields at `+0xb86` and stores two | I |
| `0x700190c460` | reads eight fields at `+0xb9f` and stores one | I |
| `0x700190c490` | dispatcher over five table helpers keyed by `+0x918` | I |
| `0x700190c640` | looks up the entry at `+0x970` and loads its fields | I |
| `0x700190c9f0` | reads two arrays and calls three field helpers | I |
| `0x700190cec0` | copies the table at `+0x908` and rescales it | I |
| `0x700190d100` | selects one of four pointers by size codes 4 and 8 | I |
| `0x700190d1f0` | resamples into the buffer at `+0x920` | I |
| `0x700190dc70` | copies two header words and scales a 16-bit array | I |
| `0x700190dee0` | queries the 48000/960 format and returns offset `+0x818` | I |
| `0x700190df30` | resets the 48000/960 stream state via `f_7001911480` | I |
| `0x700190e020` | very large formatter building an output buffer | I |
| `0x700190f710` | large routine mixing six helpers and memmove | I |
| `0x70019109e0` | branches on `x3` being 2 and multiplies floats | I |
| `0x7001910f90` | reads stack arguments and builds a block via a helper | I |
| `0x7001911480` | prepares a large stack block and memsets it | I |
| `0x70019119ac` | replaces a string: allocates strlen+1, copies, frees | C |
| `0x7001911ad0` | creates a `0x10`-byte handle and initialises it | I |
| `0x7001911bb0` | prints the string at `+0x852` then tails into a dump | C |
| `0x7001911cec` | initialises a handle: pointer, capacity `0x14` | I |
| `0x7001911d04` | grows a string buffer when capacity is too small | C |
| `0x7001911ddc` | sets capacity `0x14` and tails into the string copy | I |
| `0x7001911df4` | frees the string when it is not inline | C |
| `0x70019123c8` | forwards the pointer at `+0x8` to `f_700192ae24` | I |
| `0x70019123d0` | fills a small struct with constant ids 0 to 4 | I |
| `0x7001912428` | registers a vtable and constructs sub-objects | I |
| `0x7001912a40` | constructs a sub-object and tails into `f_70019e417c` | I |
| `0x7001912ba0` | reloads an environment asset list and frees old strings | I |
| `0x7001913858` | builds a heap copy of a string then calls a helper | C |
| `0x7001913954` | rebuilds an asset, consulting the `ForceRebuild` helper | C |
| `0x70019143f0` | tests a null pointer then walks the list at `+0x900` | I |
| `0x7001914540` | allocates and registers an asset entry | I |
| `0x70019148bc` | toggles flag `+0x2c0` and notifies four systems | I |
| `0x7001914a00` | moves an asset record and rebuilds it | I |
| `0x7001914ce4` | routes an asset event and reports hangs | I |
| `0x7001914d78` | rebuilds a vector of asset entries | I |
| `0x7001915e10` | replaces a list entry, rebuilding through `f_7001914a00` | I |
| `0x7001916598` | copies a `0x230`-byte descriptor block from `+0xbf0` | I |
| `0x70019167d0` | sets bit `0x100000` when an id is 7 or 8 | I |
| `0x70019167f0` | refreshes assets keyed by the byte at `+0x1b8d` | I |
| `0x7001916bd0` | frees the list at `+0x1448` and rebuilds it | I |
| `0x7001916fd0` | destroys the vector at `+0x1440` and frees its block | I |
| `0x7001917280` | loads stadium environments by index using env_%lu paths | C |
| `0x70019187c8` | dispatches on state 6 to four asset helpers | I |
| `0x7001918950` | rebuilds a vector of 128-byte entries at `+0xcf0` | I |
| `0x700191a8e0` | builds prop from JSON via `f_700193bf80`, allocating vectors | I |
| `0x700191dbb0` | reallocates element vector, copying entries with memmove | I |
| `0x700191e900` | rebuilds prop collection; reads object `+0xf98` and `+0x15a8` | I |
| `0x700191edd0` | compares two doubles, skips work when equal; uses `+0xad8` | I |
| `0x700191ef08` | takes snapshot, writes 1.0f pairs at `+0x60`, calls `f_70019207e0` | I |
| `0x70019207e0` | publishes render-state block at `+0x940` via g_pRenderState | I |
| `0x7001920a70` | publishes render-state block at `+0x94c` behind `+0x998` flag | I |
| `0x7001922680` | rebuilds prop list; resolves empty_prop, `ForceRebuild`, `f_70013f1050` | I |
| `0x70019249cc` | reads floats at `+0x2d0`..`+0x2d8`, forwards to `f_70013efe2c` | I |
| `0x7001924c90` | dispatches prop rebuild to six helpers keyed by empty_prop | I |
| `0x7001924efc` | builds four-int stack block 0,1,2,3 for `f_70013ebc04` | I |
| `0x7001925180` | reads pointer at `+0x800`, updates prop entry via `f_700193b958` | I |
| `0x7001925d68` | picks `+0x1a78` or `+0x1a88` record by flags, tail `f_7001934a38` | I |
| `0x7001925da0` | resets grain stream: frees nodes, re-inits map at `+0xd08` | I |
| `0x7001925ff0` | assigns caller vector from list at `+0x1610` via memmove | I |
| `0x7001926160` | computes 12-byte element count from `+0x0`/`+0x10`, allocates | I |
| `0x7001926280` | capacity check for 128-byte elements, allocates via `MemAlign` | I |
| `0x70019263d0` | allocates prop shell via `f_70019266d0` when `+0x1340` set | I |
| `0x7001926a20` | vector insert of 8-byte elements using memmove, operator new | I |
| `0x7001926c60` | copies prop range; reads pool `+0xd08`, forwards `f_70019e4650` | I |
| `0x7001926eb0` | resizes prop array at `+0xd08` with memmove, frees old | I |
| `0x7001927434` | constructs vector from range `x1`; zeroes `+0x0` and `+0x8` | I |
| `0x70019274c0` | vector copy constructor allocating and copying 12-byte elements | I |
| `0x7001927790` | computes count/12, compares to 1.0f, returns 0 or 1 | I |
| `0x7001927830` | inserts 12-byte elements using memmove and operator new | I |
| `0x7001927af0` | destroys vector: frees block at `+0x0` when non-null | I |
| `0x7001927b6c` | parses env_%lu asset path with strrchr and strncpy | C |
| `0x7001928b70` | switches on byte at `+0x0` (1..8) through jump table | I |
| `0x7001928c94` | forwards member `+0x10` and vtable `+0xf38` to `f_700055b040` | I |
| `0x7001928cbc` | copies placement fields into new record, fixes `+0x150` | I |
| `0x7001928e80` | grows 8-byte-element vector: memmove plus operator new | I |
| `0x70019290c0` | appends element to list at `+0x1328`, reallocating if needed | I |
| `0x7001929300` | builds node from `+0x1660` and allocates aligned storage | I |
| `0x70019296c0` | checks member `+0x10` against field `+0xa8`, frees temp | I |
| `0x7001929830` | tests float `+0x158` above zero and pointer `+0x30` | I |
| `0x7001929940` | tests whether `+0x98` pointer pair differs and `+0x30` set | I |
| `0x7001929a50` | copies prop entry list, allocating block after empty_prop lookup | I |
| `0x700192a500` | computes vertex angle with acosf, rebuilds prop shape | C |
| `0x700192a840` | dispatches shape rebuild for entry at `+0x1340` | I |
| `0x700192aa90` | reads state `+0xf58`, applies via `f_7001939bd8`, returns 1 | I |
| `0x700192ac70` | appends `PropPieceGroup` to list at `+0x900` | I |
| `0x700192ae10` | stores pointer at `+0x1bd0`, forwards `+0x1bd8` to `f_700054a348` | I |
| `0x700192ae24` | recursively frees tree nodes, freeing `+0x28` when flagged | I |
| `0x700192ae74` | destructor: sets vtable at `+0x148`, releases member `+0x20` | I |
| `0x700192ae94` | destructor: resets vtable `+0x440`, frees `+0x20` then self | I |
| `0x700192aed0` | recursively deletes tree through allocator at `+0xf38` | I |
| `0x700192af40` | assigns 12-byte element vector, reusing or reallocating storage | I |
| `0x700192b0e0` | copies 12-byte prop records into fresh container | I |
| `0x700192b290` | constructs prop record: copies fields at `+0x0` and `+0x18` | I |
| `0x700192b540` | fills iterator range with string records, growing container | I |
| `0x700192b660` | assigns 12-byte-record vector, reallocating and copying elements | I |
| `0x700192b7d8` | assigns record vector with 128-byte stride, reallocating | I |
| `0x700192b920` | unlinks node when `+0x8` matches, then frees it | I |
| `0x700192b9d4` | recursively destroys node tree through allocator `f_700055b040` | I |
| `0x700192ba28` | recursively deletes nodes, testing flag byte `+0x20` | I |
| `0x700192ba78` | recursively deletes both children then frees node | I |
| `0x700192bab8` | recursively frees nodes plus member at `+0x28` | I |
| `0x700192bb08` | recursively deletes nodes, testing flag byte `+0x20` | I |
| `0x700192bb58` | recursively deletes both children then frees node | I |
| `0x700192bb98` | recursively deletes tree nodes, then asserts file line `0x122` | I |
| `0x700192bda0` | loads `OutfieldWall` JSON properties into record at `+0xd08` | I |
| `0x700192c1d0` | reads Count JSON integer into record via `f_700192c340` | I |
| `0x700192c600` | reads second Count JSON property via `f_700192c770` | I |
| `0x700192c990` | compares strings with memcmp, honouring tag bit at `+0x0` | C |
| `0x700192caa0` | allocates hash table buckets sized by `std::__next_prime` | C |
| `0x700192ce40` | allocates aligned node block, throwing when pointer misaligned | I |
| `0x700192d0a0` | popcounts set bits and links new node, flag `+0x10` | I |
| `0x700192d200` | hash lookup: computes index from ROR32(key,29) and compares | I |
| `0x700192d340` | popcounts table entries and inserts node marking `+0x10` | I |
| `0x700192d4a0` | allocates hash table with prime bucket count, calls `f_7000eb6e10` | C |
| `0x700192d850` | hash table probe for key, returning node or null | I |
| `0x700192d990` | popcounts entries and inserts node marking flag `+0x10` | I |
| `0x700192daf0` | allocates prime-sized hash table then initialises nodes | C |
| `0x700192dea0` | allocates aligned node array; throws via `f_7000011b30` | I |
| `0x700192e130` | deep copies 12-byte element vector with operator new, memcpy | I |
| `0x700192e348` | reserves 8-byte element capacity and copies via memmove | I |
| `0x700192e6a0` | reads groupName JSON strings into field record at `+0xd08` | I |
| `0x700192e890` | JSON type dispatch on byte `+0x0`, freeing temporaries | I |
| `0x700192ebd0` | hash table init using prime bucket count, nodes via `f_700192ef70` | C |
| `0x700192ef70` | allocates aligned node array for map, throw path | I |
| `0x700192f1f0` | allocates aligned node array, throwing on misalignment | I |
| `0x700192f450` | compares keys with memcmp over list at `+0xd08` | C |
| `0x70019315b0` | case-insensitive name match comparing property tag at `+0x150` | C |
| `0x7001931a80` | scans prop list at `+0x900` matching names with strcasecmp | C |
| `0x7001932050` | matches one of five name slots using strcasecmp | C |
| `0x7001932510` | resets lookup result, zeroes `+0x8`/`+0x10`, calls `f_70000001d0` | I |
| `0x70019328fc` | zero-initialises `+0x8`..`+0x60` and links pool `+0xd08` | I |
| `0x7001932994` | destroys object: frees `+0x18`, resets `+0x8` and `+0x10` | I |
| `0x70019329e4` | destroys object: frees `+0x18` member and resets `+0x10` | I |
| `0x7001932b80` | iterates chalkline entries at `+0x18` with count `+0x10` | I |
| `0x7001932f9c` | tests `+0x60` non-zero or `+0x148` flag, then processes | I |
| `0x70019333a0` | constructs object with vtable `+0x418`, initialising `+0x58` | I |
| `0x7001933448` | virtual destructor: resets `+0x418` vtable, hashes `+0x48` | I |
| `0x70019334e0` | deleting destructor calling `f_7001933448` then operator delete | I |
| `0x7001933560` | allocates array filling constants 5 and 4 from `+0x0` | I |
| `0x70019336d0` | builds 10-entry array from `+0x760`, forwards `f_7001933960` | I |
| `0x7001933960` | expands vertex list at `+0x8` using count at `+0x2e` | I |
| `0x7001933e30` | writes 16-bit indices into stream `x2`, masking source index | I |
| `0x7001934050` | releases vertex buffer at `+0x808` when `+0x50` clear | I |
| `0x7001934404` | destructor: sets vtable at `+0x1a0`, calls `f_7001197814` | I |
| `0x700193442c` | deleting destructor: `f_7001934404` then operator delete | I |
| `0x7001934598` | constructs object with vtable `+0x418` and allocates member | I |
| `0x700193466c` | destructor: resets vtable `+0x428`, frees member at `+0x60` | I |
| `0x7001934734` | deleting destructor: `f_700193466c` then operator delete | I |
| `0x7001934948` | forwards `+0x28` with constants 5.0, 1.0 and 0.03125 | I |
| `0x7001934964` | copies transform fields `+0x110`..`+0x124` into output record | I |
| `0x7001934a48` | indexes `0x790`-byte table at `+0x7d8` by byte id | I |
| `0x7001934bcc` | frees pointer at `+0x0` and clears the slot | I |
| `0x7001934bf0` | recomputes prop geometry when pool at `+0xd08` present | I |
| `0x70019353d0` | parses `DetailPieces` JSON into detail record via `f_70019352a0` | I |
| `0x7001935d50` | string assign into field `+0x50`, reallocating with operator new | I |
| `0x7001935e70` | resets object: copies `+0x0` to `+0x8`, clears `+0x50` | I |
| `0x7001936200` | packs two vectors plus flags 0 and 1 for `f_70019dcdd8` | I |
| `0x7001936300` | iterates entries at `+0x18` applying `f_70013efec8` | I |
| `0x7001936590` | clamps input to 1.0, computes acosf angle, forwards | C |
| `0x7001936c14` | computes angle from floats at `+0x9e0` using acosf | C |
| `0x7001937530` | builds wall-surface geometry: memset buffers, acosf, `f_7001936c14` | C |
| `0x7001938bb0` | rebuilds 128-byte prop slot, setting flag bits at `+0x1b88` | I |
| `0x7001939680` | instantiates prop shell for entry at `+0x1340` | I |
| `0x7001939a30` | scans list `+0xd18`..`+0xd20` for type 6, stores `+0xf58` | I |
| `0x7001939bd8` | resolves empty_prop entry then applies `f_70013f0100` | I |
| `0x7001939cf0` | rebuilds prop at `+0x1340`, rounding a float with frint_s | I |
| `0x700193a010` | maps type 6 to index 2 and rebuilds prop entry | I |
| `0x700193a1a0` | applies prop state change for slot, testing `+0x18` | I |
| `0x700193a514` | selects 128-byte slot (`x1`<<7) and resets `+0x44` | I |
| `0x700193a830` | looks up `0x110`-stride slot at `+0xd00` by index | I |
| `0x700193aa70` | one-time init under `__cxa_guard_acquire` copying static table | C |
| `0x700193ac60` | rebuilds prop slot list: free, allocate, memmove | I |
| `0x700193b6a0` | grows 8-byte-element vector then fills via `f_700193b958` | I |
| `0x700193b958` | fills output record 2,0,1 from slot field `+0x38` | I |
| `0x700193ba6c` | stores two ints at `+0x50` of slot then tail `f_700193ac60` | I |
| `0x700193bc10` | sets bit (1<<`x1`) of flags `+0x1b88`, rebuilds slot | I |
| `0x700193bd20` | finds entry by id at `+0x18` and rebuilds via `f_7001939cf0` | I |
| `0x700193bdb0` | checks slot list `+0xd00`..`+0xd08` non-empty, calls `f_70019fb430` | I |
| `0x700193be40` | compares bounding floats `+0xce8`, `+0xcf0`, `+0xd68`, returns flag | I |
| `0x700193bf80` | top-level prop rebuild: allocates, calls `f_70019263d0` and `f_70019eea88` | I |

</details>
<details>
<summary><code>0x7001940000</code> to <code>0x700197ffff</code> · 224 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70019403b8` | destructor: resets vtable `+0x270`, frees block at `+0x48` | I |
| `0x70019404b4` | constructor: sets vtable `+0x210`, zeroes members `+0x10`..`+0xb4` | I |
| `0x70019405a4` | deleting destructor: `f_70019404f0` then operator delete | I |
| `0x70019405c8` | constructs 4-byte-element vector from count `x2` | I |
| `0x7001940634` | frees pointer at `+0x0` and clears the slot | I |
| `0x700194064c` | destructor: resets vtable `+0x440`, releases `+0x20` and self | I |
| `0x7001940690` | builds node list from range with `0xf0f0` stride mask | I |
| `0x7001940d40` | destructor: resets vtable `+0x548`, frees block at `+0x48` | I |
| `0x7001940d80` | assigns 8-byte-element vector, reallocating and copying | I |
| `0x7001940ee0` | rebuilds 12-byte-element list, allocating and copying nodes | I |
| `0x70019412b0` | reserves 8-byte element capacity, throwing on overflow | I |
| `0x70019416a0` | parses `DetailPieces` JSON into record at `+0xd08` | I |
| `0x70019418b0` | JSON type dispatch on byte `+0x0` value 1 or 2 | I |
| `0x7001941bf0` | vector insert of 32-byte elements using memmove | I |
| `0x70019420f0` | reads Count JSON integer via `f_7001942260`, tail `f_7001942530` | I |
| `0x7001942530` | parses `DetailPieces` array into record via JSON helpers | I |
| `0x70019426a4` | assigns 32-byte element vector, reallocating and copying | I |
| `0x70019427e8` | recursively deletes both children then frees node | I |
| `0x7001942830` | rebuilds 12-byte element vector, keeping existing capacity | I |
| `0x70019435d0` | sorts three nodes by float at `+0x44`, swapping pointers | I |
| `0x7001943770` | sorts up to five nodes via jump table on element count | I |
| `0x7001943d40` | inserts nodes at 16-byte stride, reallocating storage | I |
| `0x7001943fc0` | erases node range with memmove over 16-byte stride | I |
| `0x7001944410` | parses `WallType` JSON into record via `f_7001944780` | I |
| `0x7001944780` | parses snappedSides JSON array into list at `+0x18` | I |
| `0x7001945280` | copies pointer at `+0x6b0` into `+0x698` when field 0 is 1 | I |
| `0x7001945310` | tests id `0x45`, decrements byte, calls fireworks pool handler | I |
| `0x70019454f0` | stores int at `+0x728`, clears enable byte at `+0xb68` | I |
| `0x7001945574` | sets byte at `+0x6a8` and clears `+0xb6a` | I |
| `0x7001945598` | sets byte at `+0x6b0` and clears `+0xb6b` | I |
| `0x70019455bc` | range-checks type 8..13 then calls `f_7001946340` | I |
| `0x7001945610` | compares kind 2 and walks list at `+0x730` | I |
| `0x7001945d30` | recomputes when pool `+0xd08` present, calls `f_70019efb20` | I |
| `0x7001945ec0` | releases object, freeing nodes from `+0xa80` and `+0xa88` lists | I |
| `0x70019468bc` | clears `+0xb68` enable byte then calls `f_7001945c9c` twice | I |
| `0x70019489b8` | zeroes `0x260`-byte struct and allocates from `+0xa18` | I |
| `0x7001948b90` | frees sub-objects from `+0xa80` and `+0xa88` lists | I |
| `0x7001948d60` | core update: forwards state and age fields to `f_70018c1360` | I |
| `0x7001948f40` | loads `+0x560`, `+0x568`, `+0x580` and calls `f_70018c1360` | I |
| `0x7001949100` | updates core with fields `+0x560`, `+0x568` and `+0x580` | I |
| `0x70019492e0` | sets -1.0f sentinel and calls `f_70018c1360`, `f_70018c16b0` | I |
| `0x7001949500` | stores `x8` at `+0x38` and calls `f_70018c1360` | I |
| `0x7001949690` | writes 1.5f pair at `+0x4`, tail `f_70005c1610` | I |
| `0x70019498c4` | constructs augment view, calls `f_700194e100` with `+0x8` arg | I |
| `0x7001949a20` | destroys object, walking and freeing node chain at `+0x38` | I |
| `0x7001949b10` | one-shot cleanup gated by `+0xa8`, rebuilds via `f_7001949ed0` | I |
| `0x7001949db0` | frees `+0x18` member when `+0x4` set, clears `+0xa40` | I |
| `0x7001949eb8` | sets flag byte at `+0x780` | I |
| `0x7001949ed0` | rebuilds data writing `+0x4e8`, freeing via `f_700194dc98` | I |
| `0x700194b230` | resizes flagcompute buffer: memset then frees old block | I |
| `0x700194b3d0` | dispatches g4flag compute, setting `+0x2a0`=7 and `+0x2a8`=1 | I |
| `0x700194b96c` | copies `+0x8` and `+0x18` into `+0x208`, sets `+0x308` byte | I |
| `0x700194bc50` | per-frame setup: clears `+0x309` when `+0x308` set, kicks GPU | I |
| `0x700194c26c` | runs GPU state update, calls `f_70018c1a40` and kicks queue | I |
| `0x700194c680` | renders pre-player pass when `+0x7c`/`+0x7d` set, kicks | I |
| `0x700194c730` | renders a set when visible, logs via `f_700060163c` | I |
| `0x700194cf7c` | maps material id `+0x50` (`0x80`) to Null or `FlagConstrainedBuf` | I |
| `0x700194d628` | rebuilds map at `+0xd08` using `f_700194ea00` | I |
| `0x700194d840` | looks up entry in map at `+0x28`, returns `+0x18` | I |
| `0x700194d870` | computes sinf/cosf rotation and writes 16-bit at `+0x308` | C |
| `0x700194dc98` | destroys two containers at `+0x38` and `+0x78` | I |
| `0x700194e2c0` | allocates hash table with prime bucket count, nodes `f_700194e660` | C |
| `0x700194e660` | allocates aligned node array for map, throws on misalignment | I |
| `0x700194e8c0` | hash lookup: probes bucket for key, returns node or null | I |
| `0x700194ea00` | mixes a 64-bit key with shift/mask hashing, tail `f_70000001d0` | I |
| `0x700194ed70` | releases the buffer at `+0x10` and clears the field | I |
| `0x700194edd8` | gathers fields at `+0x30` and `+0x38`, calls `f_700175d0d0` | I |
| `0x700194ef80` | guards on flag byte `+0xa1`, runs setup, tails `f_700194faec` | I |
| `0x700194faec` | writes a three-float vertex and count 3 at `+0x10` | I |
| `0x700194fc58` | initialises a small struct: base pointer, zeros, one float constant | I |
| `0x700194fcd0` | builds crowd shadow texture entries, calling `f_70019502b0` per index | I |
| `0x70019502b0` | pops a 16-bit stack entry and decrements the count at `[x3]` | I |
| `0x7001950540` | large copy/serialise routine using memcpy and the empty-string helper | I |
| `0x7001951a50` | looks up a crowd entry by handle index, else zero | I |
| `0x7001951aec` | fills a `0x40`-byte descriptor from two source vectors | I |
| `0x7001951b40` | returns crowd entry index*`0x50` from the table at `+0xdf8` | I |
| `0x7001951bd4` | returns the entry's `+0x4b0` field from the table at `+0xdf8` | I |
| `0x7001951c70` | builds a hash table sized with `__next_prime` from the `+0x8` container | I |
| `0x7001952470` | rehashes the map, allocating through g_currentMemoryPool and `f_7001951c70` | I |
| `0x70019527b8` | frees the pointer at `+0x0` through the `+0xf38` pool | I |
| `0x70019527e0` | looks up an entry by index stride `0x98`, tails `f_70005d45e4` | I |
| `0x7001952830` | allocates a vector and hands it to `f_7001952984` | I |
| `0x7001952984` | frees the vector at `+0xd0` and its pool allocation | I |
| `0x7001952b50` | releases graphics-pool resources referenced from `+0xc50` | I |
| `0x7001952d10` | loads a resource list then calls the graphics registration helpers | I |
| `0x7001953e60` | copies a `std::string` using the short/long test at +0 | I |
| `0x7001954194` | frees the string payload at `+0x10` when the union is long | I |
| `0x70019541c4` | frees the pointer at `+0x0` through the `+0xd00` pool | I |
| `0x70019541ec` | frees the pointer at `+0x0` through the `+0xd00` pool | I |
| `0x7001954214` | destroys a long string, freeing `+0x10` through the `+0xd00` pool | I |
| `0x700195423c` | writes state id `0x48` and a float pair to render state | I |
| `0x7001954b80` | resizes the vector at `+0x1178`, guarding zero length | I |
| `0x7001955230` | builds a stadium path string, copying entries via `f_7001955900` | I |
| `0x7001955900` | copies a string and upper-cases it, tail `f_70019559ec` | I |
| `0x7001955a30` | one-time (`__cxa_guard`) setup of the `AX_COLLEGE_CSUF` table | C |
| `0x7001956550` | builds the crowd shader resource set from `+0x900`, tails `f_7001957748` | I |
| `0x7001957748` | frees the buffers at `+0x138` and `+0x120` | I |
| `0x700195784c` | hash-probes the map at `+0x840` and bumps the `+0x9c8` counter | I |
| `0x700195791c` | releases the map at `+0x10` when the byte at `+0x30` is set | I |
| `0x7001957970` | frees the list at `+0x10` through the `+0xd00` pool | I |
| `0x7001957a10` | frees the `+0x10` list, then destroys a vector via `f_700198c100` | I |
| `0x7001958470` | copies a group name string and inserts it into a metadata map | I |
| `0x7001958c30` | builds a colour-map weight list, copying strings with memmove | I |
| `0x7001959040` | assigns a `std::string` with a small-buffer test and memmove | I |
| `0x70019591f0` | looks up the map at `+0x744` and copies the found node | I |
| `0x700195a490` | forms a 12-byte lookup key and upper-cases it before lookup | I |
| `0x700195a940` | appends to the vector using `f_7000011658`, growing with `MemAlign` | I |
| `0x700195ab90` | formats /`%s`/%sShape%c and `%s`-`%s` keys for the group at `+0x250` | C |
| `0x700195af40` | inserts into the hash table at `+0x0`, growing when slots run out | I |
| `0x700195b420` | stores a head-bucket entry at `+0x8` unless excludeFromGenericGameplay blocks it | C |
| `0x700195b500` | one-time init of the head table at `+0xb88` via `f_7001981d10` | I |
| `0x700195bc30` | compares a key string against the list at `+0x2f8` using memcmp | I |
| `0x700195be7c` | orders two records by the flag bit at `+0x1a` | I |
| `0x700195c40c` | vtable slot 1: sets vtable, clears `+0x70`, tails `f_70019866c0` | I |
| `0x700195c424` | deleting destructor: calls `f_700195c40c` then frees the object | I |
| `0x700195d26c` | releases the pool allocations reached from `+0xa08` via `f_700058d1e0` | I |
| `0x700195d3e0` | case-insensitive head lookup when the `+0xed8` flag is clear | I |
| `0x700195d9dc` | builds the crowd model set with `CrowdShader` in the graphics pool | C |
| `0x7001961390` | releases the vector storage at `+0x0`, count (end-start)>>3 | I |
| `0x7001962020` | copies string entries into the map, filling with `0xaa` sentinels | I |
| `0x7001962440` | frees the crowd head resources at `+0x968` and their pool blocks | I |
| `0x700196282c` | clamps `x0` to 30..100, adds 5, stores the value mod 10 | I |
| `0x7001962870` | libwebp decode helper: allocates row buffers and runs four webp routines | C |
| `0x7001962f7c` | dispatches on an integer 1..6 and builds one of several strings | I |
| `0x700196a80c` | selects the `+0x38` or `+0xd8` list and copies a string into it | I |
| `0x700196aa30` | case-insensitive lookup in the table at `+0xd0`, then insert | I |
| `0x700196ac00` | copies a string key into the name map via `f_7001987920` | I |
| `0x700196afe0` | assigns a temporary `std::string` from a short or long source | I |
| `0x700196b210` | builds a string key then compares it via `f_700196b390` | I |
| `0x700196b390` | compares length then memcmp, returning 1 on match | I |
| `0x700196b400` | copies the pair list at `+0x28` into a new vector | I |
| `0x700196b6a0` | clears the vector at `+0x8` and shrinks its storage | I |
| `0x700196b960` | builds a /`%s`/%sShape%c key and looks it up | C |
| `0x700196bc80` | upper-cases and compares a name against the list at `+0x0` | I |
| `0x700196c4a0` | frees the `+0x78` buffer when it differs from `+0x80` | I |
| `0x700196c5d0` | builds the crowd geometry arrays, count from `+0x42`, into vectors | I |
| `0x700196cd40` | bounds-checks a 16-bit index against (end-start)>>1 | I |
| `0x700196ce20` | computes crowd instance transforms using atan2f and f_70013f0xxx helpers | I |
| `0x700196d8c0` | indexes the 16-byte-element list at `+0x0`, returning its slot | I |
| `0x700196d998` | vtable slot 2: restores vtable, frees `+0x10` through `+0xf38` | I |
| `0x700196d9d0` | initialises an 8-element descriptor via `f_700194fcc0` and stores it | I |
| `0x700196e170` | constructor: sets vtable, runs `f_700196e2e0`, clears both lists | I |
| `0x700196e2e0` | tears down the crowd object, freeing GPU resources via `f_70019aa530` | I |
| `0x700196e790` | releases the sub-objects at `+0x730` through `+0x900` | I |
| `0x700196e88c` | deleting destructor: calls `f_700196e170` then frees | I |
| `0x700196e8b0` | posts command ids `0xb3` and `0x122` when the `+0x9` flag is set | I |
| `0x700196e998` | resolves a crowd object via `f_70019d6e50` then updates it | I |
| `0x700196eb24` | releases the `+0xb90` and `+0xbb0` lists plus the `+0xb88` object | I |
| `0x700196ebac` | frees the block at `+0x10a0` with the memory pool | I |
| `0x700196ed14` | wraps the crowd shadow pass: builds `CrowdShadowTex`, runs two passes | C |
| `0x700196edfc` | clamps two interpolants to [0,1] with max-num before rendering | I |
| `0x700196f950` | copies vertex data with memcpy and frees four temporary arrays | I |
| `0x700196fc60` | computes the shadow camera matrices and submits them via `f_70019d6b0c` | I |
| `0x700196fe44` | forwards three stack arguments to the crowd shadow entry, index 1 | I |
| `0x700196fe90` | frees the six temporary vectors based at `+0x80` | I |
| `0x70019700a0` | resets the crowd counters at `+0x10a8` and `+0x1190` | I |
| `0x70019702d0` | fills the shadow instance list, pushing into the stack at `+0xe20` | I |
| `0x7001970f20` | zeroes a large block with memset and hands it to `f_70013e91ac` | I |
| `0x7001971230` | frees the block counted at `+0x10`, then clears `+0xd` | I |
| `0x70019713d0` | encodes a crowd entry handle from its index*`0x50` and id bits | I |
| `0x70019715a0` | frees the `+0x10` buffer through g_currentMemoryPool | I |
| `0x7001971734` | one-time setup of the render sub-objects at `+0xa98`, tails `f_70005af808` | I |
| `0x70019718b8` | binds the render state at `+0x208` and issues three render calls | I |
| `0x7001971b50` | large per-frame crowd submission driven by the `+0x90` state object | I |
| `0x7001973e00` | clears the `0x48`-byte struct: zeros `+0x0`, `+0x18`, `+0x28`, `+0x38` | I |
| `0x7001973e20` | frees the block at `+0x10` through g_currentMemoryPool | I |
| `0x7001973fb4` | frees the `+0x10` storage and its dependent buffer | I |
| `0x7001974310` | builds the sprite buffer records via `f_70019a920c` and `f_70019a9220` | I |
| `0x70019746a0` | appends a `CrowdShadowCam` record to the vector | C |
| `0x7001974c70` | allocates a `0x18`-byte node and adds it to the crowd list | I |
| `0x7001975090` | crowd build step: allocates instances and registers them via `f_70019a0b60` | I |
| `0x7001975e58` | posts command `0x9a` with mode 3 when the `+0x9` flag is set | I |
| `0x7001975f74` | handles command `0xb3` by storing one byte into the `+0xa98` state | I |
| `0x7001976710` | submits a 3-primitive draw batch when the count argument is non-zero | I |
| `0x70019767f0` | guards on `+0x1318` then tails the crowd update `f_7001970f20` | I |
| `0x70019768e0` | loads a knot curve: allocates knot arrays sized by count `+0x10` | I |
| `0x7001976ba0` | allocates and fills a second knot array for the curve | I |
| `0x7001976e10` | allocates a third knot array and initialises it via `f_7001977fdc` | I |
| `0x7001977090` | resets the curve at `+0x290` and rebuilds its sample arrays | I |
| `0x70019777f4` | frees the array at `+0x10` with operator delete[] | I |
| `0x700197798c` | frees the array at `+0x10` through the memory pool | I |
| `0x7001977b20` | releases the buffer at `+0x10` of the curve object | I |
| `0x7001977cb4` | destructor helper freeing the `+0x10` array | I |
| `0x7001977e48` | frees the `+0x10` array via g_currentMemoryPool | I |
| `0x7001977fdc` | frees the `+0x10` array and clears the length at `+0xd` | I |
| `0x7001978170` | frees the curve arrays, tests type field at `+0x0` against 3 | I |
| `0x7001978684` | returns the crowd light direction scaled by `+0xf30` and `+0xf34` | I |
| `0x70019786f0` | per-model crowd update: transforms instances via the `f_70019d6b` helpers | I |
| `0x7001979118` | wires the graphics resource at `+0x1088` into the render list | I |
| `0x70019792f0` | main crowd render pass: issues every crowd draw, 4397 ops | I |
| `0x700197d680` | constructs a vector at `+0x0` by memmove from the source range | I |
| `0x700197d7ac` | locks/unlocks the mutex at `+0x1240` via `nn::os` thread calls | C |
| `0x700197d8e0` | indexes the 24-byte records at `+0x0`, tails the save routine `f_7001950540` | I |
| `0x700197da24` | resolves a crowd object and its `+0x30` sub-object, rejecting failure | I |
| `0x700197da64` | updates instance transforms at `+0x180` and stores the shadow matrix | I |
| `0x700197dd60` | allocates and releases free-list slots in the crowd table at `+0xe00` | I |
| `0x700197e07c` | tests whether a crowd handle lies in range, returning 1 or 0 | I |
| `0x700197e0dc` | reads the `+0xed0` object and returns one of its floats | I |
| `0x700197e1d8` | registers a 4-slot GPU buffer when the `+0xed0` object exists | I |
| `0x700197e2d0` | sorts crowd entries with qsort and copies the sorted range | I |
| `0x700197e460` | collects up to `0x400` sorted indices into the output array | I |
| `0x700197e5e0` | constructs a sort record: vtable, span at `+0x10`, clamp to 17 | I |
| `0x700197e798` | compare predicate on the float field at `+0x4` | I |
| `0x700197e7b0` | compare predicate on the float field at `+0x8` | I |
| `0x700197e7d0` | builds a crowd batch: weights 1.0/0.0 then calls `f_700196c5d0` | I |
| `0x700197e944` | fills per-index crowd attributes from the float table at `+0xed8` | I |
| `0x700197ebf0` | pops entries from the stack at `+0xe40`, calling `f_70019502b0` per entry | I |
| `0x700197ed18` | allocates and zeroes a table sized by the fields at `+0x20`/`+0x28` | I |
| `0x700197ef58` | frees the `+0x10` buffer of the list object | I |
| `0x700197f0ec` | frees the `+0x10` buffer via g_currentMemoryPool | I |
| `0x700197f280` | releases the `+0x10` buffer and clears the length | I |
| `0x700197f414` | destructor helper freeing the `+0x10` array | I |
| `0x700197f5a8` | frees the `+0x10` array of the list object | I |
| `0x700197f73c` | returns element (`x1`+`x8`) of the `0x30`-byte array at `+0x40` | I |
| `0x700197f760` | sorts the entry list with qsort, count from `+0x48` | I |
| `0x700197f8f0` | compare predicate on the float field at `+0x8` | I |
| `0x700197f908` | clears the `0xe0`-byte struct fields at `+0xd`, `+0x28`, `+0x48`, `+0x68` | I |
| `0x700197f960` | destroys the five sub-lists at `+0x60` through `+0xc0` | I |
| `0x700197f9b0` | bounds-checked 32-bit lookup in the table at `+0x60` | I |
| `0x700197f9dc` | returns the 128-byte row (`x1`-1) of the table at `+0x20` | I |
| `0x700197fb14` | bounds-checked 16-bit lookup in the table at `+0x60` | I |
| `0x700197fb5c` | frees the `+0x10` buffer through the memory pool | I |
| `0x700197fcf0` | releases the `+0x10` buffer and zeroes the length | I |
| `0x700197fe84` | frees the `+0x10` array with the pool allocator | I |

</details>
<details>
<summary><code>0x7001980000</code> to <code>0x70019bffff</code> · 335 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7001980020` | allocates the entry vector at `+0x30` and fills it via `f_70019802b0` | I |
| `0x70019802b0` | computes the entry's float bounds from `+0x84`/`+0x8c` with span 24.0 | I |
| `0x7001980460` | inserts a terrain cell: queries `f_7001988910` and copies its vector | I |
| `0x7001980820` | appends an entry after the bounds check `f_700196cd40`, copying with memmove | I |
| `0x7001980db0` | scans the table at `+0xdf8` updating a 16-bit field at `+0x4` | I |
| `0x7001980f00` | frees the buffer at `+0x60` through the `+0xf38` pool | I |
| `0x700198105c` | pointer accessor returning the object plus `0xc00` | I |
| `0x7001981064` | clears four flag bytes at `+0x0`, `+0x28`, `+0x30`, `+0x40` | I |
| `0x7001981080` | releases the list at `+0x30` when the `+0x40` flag is set | I |
| `0x7001981290` | frees the linked list at `+0x10` node by node when `+0x28` set | I |
| `0x7001981c00` | frees the buffer at `+0x10` through the `+0xd00` pool | I |
| `0x7001981c78` | frees `+0x30` only when the `+0x38` and `+0x20` bit0 flags are set | I |
| `0x7001981cf4` | sets the enabled byte at `+0x10a8` and stores the mode at `+0x1330` | I |
| `0x7001981d10` | inserts key `0x29` into the map at `+0xb80` | I |
| `0x7001981db0` | frees the buffer at `+0x10` via the `+0xf38` pool | I |
| `0x7001981e28` | copies a name string into a `std::string` when `+0x18` is set | I |
| `0x7001981f24` | formats the object into a string stream (ostream plus stringbuf) | C |
| `0x7001982110` | string equality test: length then memcmp, returns 1 or 0 | I |
| `0x70019822e4` | copies the key string and inserts the node, tails `f_7001812c90` | I |
| `0x70019824dc` | queries the stadium object and loads its data via `f_7001955c94` | C |
| `0x70019827b0` | clears `0x198` bytes of the sub-object at `+0x70` with memset | I |
| `0x70019828e8` | copies a 16-byte key, tail-calls `f_70019828f8` | I |
| `0x70019828f8` | copies a short or long string into the entry, tails `f_7001982a60` | I |
| `0x7001982a60` | returns constant 1 (vtable slot 0 stub) | I |
| `0x7001982a70` | walks and frees the hash buckets of the map at `+0x0` | I |
| `0x7001982d00` | compares the given path key against map entries with memcmp | I |
| `0x7001982f30` | inserts a texture path into the hash map, sizing with `__next_prime` | C |
| `0x70019833e0` | allocates the bucket array (count*8 bytes), tails `f_7001983c70` | I |
| `0x7001983ae0` | compares two map nodes by their `+0x18` key with memcmp | I |
| `0x7001983c70` | compares two node keys at `+0x18` with memcmp | I |
| `0x7001983de0` | compares the entry's short or long key against the probe key | I |
| `0x7001984040` | erases a map node: unlinks it, matches the key, frees it | I |
| `0x7001984350` | rehashes the map: moves nodes and rewrites bucket links | I |
| `0x7001984630` | map find/insert returning a node via the compare helpers | I |
| `0x7001984910` | find helper: compares a key against the node at the bucket | I |
| `0x7001984ad0` | find helper looping over probe positions comparing keys | I |
| `0x7001984d10` | copy-assigns the bucket array when at least two nodes remain | I |
| `0x7001984fd0` | destroys a range of map nodes, branching below `0x19` remaining | I |
| `0x7001985150` | destroys one map node and clears its key with memcmp | I |
| `0x70019852a0` | destroys the node's `0x18`-byte key block with memcmp | I |
| `0x7001985400` | compares `x0` with `x1` and `x0+0x18` with `x19`, then memcmp | I |
| `0x7001985620` | builds a 4-tagged stack key then tail-calls `f_7001985a30` to insert | I |
| `0x7001985a30` | splits a string with memchr and copies the pieces into a node | I |
| `0x7001985c80` | copies a container then merges its nodes with `f_7001985fb0` | I |
| `0x7001985fb0` | walks the container at `+0x0` and appends copies via `f_7001959040` | I |
| `0x70019863c4` | constructor: installs vtable from `+0x948` and builds member vectors | I |
| `0x70019864e0` | constructor: zeroes members then allocates and copies a vector | I |
| `0x700198662c` | virtual stub returning the constant zero | I |
| `0x7001986634` | deleting destructor: `f_70019866c0` then free(), returns 3 | I |
| `0x7001986660` | deleting destructor: `f_70019866c0` then free(), returns 4 | I |
| `0x700198668c` | deleting destructor: `f_70019866c0` then free(), returns 2 | I |
| `0x70019866c0` | destructor: reinstalls vtable, releases field at `+0x20`, frees self | I |
| `0x70019867b4` | deleting destructor: `f_70019866c0` then free() | I |
| `0x70019867d8` | destructor: installs vtable from `+0xa10` and releases child at `+0x4c0` | I |
| `0x7001986af0` | empty stub, 16-byte body with no operations | H |
| `0x7001986b00` | releases the object at `+0x1c0` then calls `f_700055b040` | I |
| `0x7001986f30` | walks range +8..`+0x10` calling `f_7001986b00` per element | I |
| `0x7001987320` | grows the vector at `+0x38` with `MemAlign` and memmove | I |
| `0x7001987620` | grows the vector at `+0x38` then tail-calls `f_700198790c` | I |
| `0x7001987920` | case-insensitive compare of two strings using toupper | I |
| `0x7001987a80` | string-key compare: short/long flag test then memcmp | I |
| `0x7001987cb0` | string-key compare: short/long flag test then memcmp | I |
| `0x7001987ee0` | releases the object at `+0x10`, clears it, calls `f_700055b040` | I |
| `0x7001987f9c` | registers the pointer at `+0x88` with the `+0xf38` allocator, returns 1 | I |
| `0x70019881a8` | destructor: releases the object at `+0x10` and returns 0 or 1 | I |
| `0x7001988910` | rebuilds a record from floats at `x1`+4 via `f_7001988c28` | I |
| `0x7001988c40` | string-key compare: short/long flag test then memcmp | I |
| `0x7001988e70` | hashes the key at `x1` with murmur mixing constants | I |
| `0x7001988fc0` | allocates a bucket array with operator new and frees the old | I |
| `0x7001989220` | rehashes the table: `__next_prime` bucket count, operator new buckets | I |
| `0x70019895d0` | moves a hash table through g_currentMemoryPool and relinks nodes | I |
| `0x70019898fc` | splices the node list: moves head pointers and clears links | I |
| `0x7001989a70` | replaces the node at `+0x8` and frees the old one | I |
| `0x7001989b20` | hashes bytes at `+0xc`..`+0xd` and searches the bucket chain | I |
| `0x7001989ce0` | inserts a byte-keyed entry, growing buckets via `__next_prime` | I |
| `0x700198a130` | allocates a pool-backed node and links it into a bucket | I |
| `0x700198a3f0` | reallocates a 20-byte-element vector with `MemAlign` and memmove | I |
| `0x700198a650` | inserts a 16-byte key whose hash xors `LD64[x1]` and `+0x10` | I |
| `0x700198aa30` | allocates a pool node, links it, tail-calls `f_700198acf8` | I |
| `0x700198ad0c` | builds a pair on the stack, inserts it, frees the temporary | I |
| `0x700198adac` | constructs a `std::string` copy with the `+0xd00` pool allocator | I |
| `0x700198aee4` | extracts the string key pointer and calls `f_700198b040` | I |
| `0x700198b040` | finds a key in the hash table, rehashing via `__next_prime` | I |
| `0x700198b380` | allocates a hash node and links it into the bucket array | I |
| `0x700198b620` | builds a key pair, inserts it, frees the temporary | I |
| `0x700198b6c0` | builds a key pair, inserts it, frees the temporary | I |
| `0x700198b760` | constructs a `std::string` copy with the `+0xd00` allocator | I |
| `0x700198b890` | extracts the string key then calls `f_700198b9f0` | I |
| `0x700198b9f0` | hash lookup with memcmp, growing through `__next_prime` | I |
| `0x700198bd30` | allocates a hash node and links it into the bucket array | I |
| `0x700198bfd0` | constructs a `std::string` key then tail-calls `f_700198c100` | I |
| `0x700198c120` | lookup/insert for a string key with memcmp and rehash | I |
| `0x700198c5ac` | constructs a string key using the `+0xf38` allocator | I |
| `0x700198c6d0` | allocates a hash node and links it into the bucket array | I |
| `0x700198c970` | builds a 4-tagged stack key then tail-calls `f_700198cd80` | I |
| `0x700198cd80` | hash lookup using `f_7001981f24` and `f_7001982110` | I |
| `0x700198cee0` | builds a 4-tagged stack key then tail-calls `f_700198d32c` | I |
| `0x700198d340` | reallocates a pointer buffer with operator new, memmove and free | I |
| `0x700198d5f0` | resizes the vector at `+0x0`, freeing the old buffer | I |
| `0x700198d770` | grows the vector at `+0x0` and calls `f_700198d754` | I |
| `0x700198d900` | string-key insert into the `+0xd00` table with rehash | I |
| `0x700198dda0` | allocates a hash node and links it into the bucket array | I |
| `0x700198e040` | string-key emplace: allocates nodes and rehashes via `f_700198e500` | I |
| `0x700198e500` | allocates a bucket array, guarding size with bad_array_new_length | I |
| `0x700198e760` | string-key compare: flag test then memcmp | I |
| `0x700198e990` | string-key compare: flag test then memcmp | I |
| `0x700198ebc0` | string-key emplace with operator new and table rehash | I |
| `0x700198f02c` | swaps the container pointers at `x0` and `x1`, calls `f_700055b040` | I |
| `0x700198f170` | frees a hash node chain using the `+0xd00` allocator | I |
| `0x700198f230` | creates N elements in the vector at `+0x8` (operator new, memset) | I |
| `0x700198f420` | hash lookup for an integer key, growing via `__next_prime` | I |
| `0x700198f800` | allocates a hash node and links it into the bucket array | I |
| `0x700198faa0` | reserves `x1` elements in the vector at `+0x8` with operator new | I |
| `0x700198fcd0` | resizes the 2-byte-element vector at `+0x8` (memset, operator new) | I |
| `0x700198fde8` | tests flags at `+0xb0`, `+0x90`, `+0x70` then calls `f_700055b040` | I |
| `0x700198fef0` | grows a container elementwise, rebuilding entries via `f_700198fde8` | I |
| `0x7001990530` | grows the vector at `+0x38` then tail-calls `f_700199081c` | I |
| `0x7001990830` | grows the vector at `+0x38` then tail-calls `f_7001990b1c` | I |
| `0x7001990b30` | string-key lookup: memcmp, splitting to `f_7001990fbc` and `f_70019910d0` | I |
| `0x7001990fbc` | constructs a string key with the `+0xf38` allocator | I |
| `0x70019910d0` | hash node allocation and linking, 1535 operations inlined | I |
| `0x7001992860` | calls `f_7001993260` then compares the type byte at `+0x9` | I |
| `0x7001992b40` | compares 32-bit fields at `+0x8` and keys with memcmp | I |
| `0x7001992ef0` | checks a 5-element range then compares the element at `+0x10` | I |
| `0x7001993260` | linear search comparing records with `f_7001992b40` and memcmp | I |
| `0x7001993e00` | bounds-checks up to 5 elements then calls `f_7001994150` | I |
| `0x7001994150` | dispatches a virtual call through the pointer at `LD64[x4]` | I |
| `0x70019942a0` | returns early on equal pointers, else selects on a low bit | I |
| `0x7001994700` | rebuilds a vector of strings with `MemAlign` and memmove | I |
| `0x7001994c30` | string-key compare routine with 1687 operations inlined | I |
| `0x70019965e0` | calls `f_70019970d0` then compares two 32-bit fields | I |
| `0x7001996950` | indexes `0x28`-byte records at `LD64[x3]+0x78` and compares ids | I |
| `0x7001996cf0` | bounds-checks a 4-entry table then compares 32-bit ids | I |
| `0x70019970d0` | resolves a record then walks its `0x28`-byte entries | I |
| `0x7001998090` | bounds-checks a 2-byte pair range then swaps via `f_7001998510` | I |
| `0x7001998510` | swaps two 16-bit indices after a `0x1fff` range check | I |
| `0x7001999380` | bounds-checks a 2-byte pair range then swaps via `f_7001999800` | I |
| `0x7001999800` | swaps two 16-bit indices after a `0x1fff` range check | I |
| `0x7001999f50` | compares float keys with cmp_s then the 8-byte payloads | I |
| `0x700199a0d0` | compares the float key then clears the element tag at `-0x10` | I |
| `0x700199a240` | walks `0x10`-byte entries clearing tags and returns a found flag | I |
| `0x700199a380` | bounds-checks an index table then compares via `f_7001999f50` | I |
| `0x700199a690` | compares two float keys after calling `f_7001999f50` | I |
| `0x700199a8c0` | checks capacity (n-2) before filling `0x10`-byte elements | I |
| `0x700199aa10` | extends a `0x10`-byte element array while capacity allows | I |
| `0x700199ab98` | reads count at `+0x10` and fills an array via `f_7001971230` | I |
| `0x700199ad8c` | reads count at `+0x10` and fills an array via `f_70019715a0` | I |
| `0x700199af80` | reads count at `+0x10` and fills an array via `f_7001973fb4` | I |
| `0x700199b1f8` | reads count at `+0x10` and fills an array via `f_7001973e20` | I |
| `0x700199b414` | frees the buffer when count `+0x10` is set, clears `+0xd` | I |
| `0x700199b5ac` | reads count at `+0x10` and fills an array via `f_700197ef58` | I |
| `0x700199b7a0` | reads count at `+0x10` and fills an array via `f_700197f5a8` | I |
| `0x700199b9c0` | clones a 16-byte object: operator new, copies, frees the box | I |
| `0x700199ba20` | fills a `0xf00`-byte table from 16-bit fields of the key | I |
| `0x700199bfd8` | creates an object, runs build step `f_700199c050`, returns 1 | I |
| `0x700199c050` | large update pass calling `f_70013f0100`, `f_70013f0038`, `f_70019d6b44` | I |
| `0x700199ce50` | clones a 16-byte object with vtable pointer from `+0x7f8` | I |
| `0x700199ceb0` | copies a record with memcpy and updates the `f_7001974310` table | I |
| `0x700199d208` | creates an object with vtable `+0x840`, returns 1 | I |
| `0x700199d380` | creates an object with vtable `+0x888` then runs 224 inlined ops | I |
| `0x700199d74c` | reads count at `+0x10` and fills an array via `f_7001977e48` | I |
| `0x700199d954` | reads count at `+0x10` and fills an array via `f_7001977cb4` | I |
| `0x700199db48` | reads count at `+0x10` and fills an array via `f_7001977b20` | I |
| `0x700199dd3c` | reads count at `+0x10` and fills an array via `f_700197798c` | I |
| `0x700199df50` | reads count at `+0x10` and fills an array via `f_70019777f4` | I |
| `0x700199e1bc` | creates an object and calls `f_700199e230`, returns 1 | I |
| `0x700199e230` | large per-object update calling `f_70019d6fa0` and `f_700197d7ac` | I |
| `0x700199f180` | resizes the vector at `+0x8` with `MemAlign` and memset | I |
| `0x700199f328` | reads count at `+0x10` and fills an array via `f_700197f0ec` | I |
| `0x700199f520` | reads count at `+0x10` and fills an array via `f_700197f280` | I |
| `0x700199f714` | reads count at `+0x10` and fills an array via `f_700197f414` | I |
| `0x700199f910` | resizes the 128-byte-element vector at `+0x8` (`MemAlign`, memset) | I |
| `0x700199fae0` | resizes the 128-byte-element vector at `+0x8`, memset then `f_700192e114` | I |
| `0x700199fca0` | resizes the vector at `+0x8` (`0xaaab` stride) then `f_700199fe50` | I |
| `0x700199fe70` | resizes an 8-byte-element vector at `+0x8` then calls `f_700199ffbc` | I |
| `0x700199ffd0` | resizes a 4-byte-element vector at `+0x8` then calls `f_70011ce3d0` | I |
| `0x70019a0120` | resizes an 8-byte-element vector at `+0x8` via `f_70019a0328` | I |
| `0x70019a033c` | reads count at `+0x10` and fills an array via `f_700197fe84` | I |
| `0x70019a0530` | reads count at `+0x10` and fills an array via `f_700197fcf0` | I |
| `0x70019a0724` | reads count at `+0x10` and fills an array via `f_700197fb5c` | I |
| `0x70019a0930` | resizes a 24-byte-element vector at `+0x8` with `f_70019a0b48` | I |
| `0x70019a0b60` | resizes and fills the 24-byte-element vector at `+0x8` | I |
| `0x70019a1a30` | bounds-checks a 2-byte pair range then swaps via `f_70019a1eb0` | I |
| `0x70019a1eb0` | swaps two 16-bit indices after a `0x1fff` range check | I |
| `0x70019a2020` | appends elements to the vector at `+0x0` with `MemAlign` and memmove | I |
| `0x70019a2270` | looks up a 1-byte key, rehashing via `__next_prime` | I |
| `0x70019a25f0` | allocates a bucket array with operator new and frees the old | I |
| `0x70019a2850` | compares a string key with memcmp after computing its hash | I |
| `0x70019a29d0` | string-key emplace with operator new and table rehash | I |
| `0x70019a2d80` | allocates a bucket array then tail-calls `f_70019a2fe0` | I |
| `0x70019a2fe0` | releases the element at `+0x10` using the `+0xd00` allocator | I |
| `0x70019a3060` | copies a C string into `std::string` with SSO size check | I |
| `0x70019a3220` | string-key compare: short/long flag test then memcmp | I |
| `0x70019a3448` | allocates `0x18`-byte nodes from the `+0xd00` pool and inserts | I |
| `0x70019a35f0` | rehashes: `__next_prime` bucket count then calls `f_70019a3840` | I |
| `0x70019a3840` | allocates and links hash nodes into the bucket array | I |
| `0x70019a3ae0` | hash lookup using `f_7001981f24` and `f_7001982110` | I |
| `0x70019a3c40` | composite-key lookup with memmove and rehash via `f_70019a4200` | I |
| `0x70019a3fe8` | copies a `std::string:` SSO flag test then memmove | I |
| `0x70019a4200` | allocates and links hash nodes into the bucket array | I |
| `0x70019a44a0` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a4840` | allocates and links a hash node from the `+0xd00` pool | I |
| `0x70019a4ae0` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a4e80` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a5220` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a55c0` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a5960` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a5d00` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a60a0` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a6440` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a67e0` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a6b80` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a6f20` | inserts an int-keyed entry into the hash table at `+0x8` | I |
| `0x70019a72c0` | inserts an int-keyed entry, node allocator `f_70019a7660` | I |
| `0x70019a7660` | allocates and links hash nodes from the `+0xf38` pool | I |
| `0x70019a7900` | inserts an int-keyed entry, node allocator `f_70019a7660` | I |
| `0x70019a8cc0` | computes atan2/cos/sin then indexes the table at `+0x178` | I |
| `0x70019a9220` | ANDs mask `+0x4b8` with field `+0x160`, tests sign of `+0x4bc` | I |
| `0x70019a9250` | updates a transition length, calling `f_7001346e24` and `f_7001349790` | C |
| `0x70019a94d0` | rebuilds per-index data when count `+0x168` is at least 1 | I |
| `0x70019a95e0` | copies the flag at `+0x90` into count `+0x168` and clears pointers | I |
| `0x70019a96a0` | resets state `+0x168` and stores unit scale at `+0x130` | I |
| `0x70019a98e0` | installs vtable, forwards the object at `+0x180` to `f_70005b2da0` | I |
| `0x70019a98f8` | deleting destructor: `f_70019a98e0` then free() | I |
| `0x70019a99c0` | queues a graphics command via `f_70005afbc4` on the `+0xc50` list | I |
| `0x70019a9b90` | resolves a KineCore_MT object from the `+0xd00` map, calls `f_70013ad46c` | C |
| `0x70019a9c68` | destroys the element at `+0x10` then clears the pointer | I |
| `0x70019a9cb8` | reads three 21-bit random values and fuses them into a float | I |
| `0x70019a9d14` | reads a 30-bit random value and scales it to a float | I |
| `0x70019a9d3c` | returns a pseudo-random value modulo the argument `x19` | I |
| `0x70019a9d68` | fetches the KineCore_MT helper from the `+0xd00` table | C |
| `0x70019a9e10` | initialises the crowd-shadow object at `+0x28000` and its buffers | I |
| `0x70019aa188` | clears the state block, storing 2.0f pairs at `+0x114` | I |
| `0x70019aa3cc` | resets a second state block with zero stores and 2.0f pairs | I |
| `0x70019aa530` | tears down the crowd-shadow object and unlinks it from `+0xf80` | I |
| `0x70019aa5e0` | destroys the resource block at `+0x27000+0xda0` | I |
| `0x70019aa858` | releases three sub-lists at `+0x1a0`, `+0x1e0` and `+0x200` | I |
| `0x70019aa940` | frees buffers at `+0x40` and `+0x50`, clears count at `+0x228` | I |
| `0x70019aacc0` | rebuilds the list at `+0x27000+0xf44` with memmove | I |
| `0x70019ab500` | copies and extends the buffer at `+0x27000+0xf40` via memmove | I |
| `0x70019acab0` | copies count entries at `+0x18`, sorts with `__sort`, frees buffer | I |
| `0x70019acc90` | walks container at `+0xb58` and tears it down, freeing buffers | I |
| `0x70019afd50` | assigns the `+0xb28` array: operator new[] then memcpy | I |
| `0x70019afeb0` | assigns the `+0xb80` array: operator new[] then memcpy | I |
| `0x70019afff8` | increments refcount at `+0x27000+0xdb0` then builds the object | I |
| `0x70019b0810` | clears the struct fields at `+0x28000+0x668` | I |
| `0x70019b0940` | copies element records with memmove and decrements a counter | I |
| `0x70019b0f40` | grows a container: alloc, memmove, memset, then `f_70019bb170` | I |
| `0x70019b14a0` | per-instance update chain: `f_700197e2d0`, `f_70019b21e4`, `f_700197da64` | I |
| `0x70019b16c0` | runs `f_700197e460` and `f_7001951a50` chain ending in `f_70019b2494` | I |
| `0x70019b1ae0` | updates sub-object at `+0x27000+0xdc0`, then `f_70019b5270` | I |
| `0x70019b1d20` | resets flag `+0xdc0+0x864` and clears counter at `+0x868` | I |
| `0x70019b1eb0` | swaps the two flags at `+0xdc0+0x864` and `+0x865` | I |
| `0x70019b1fd0` | copies the element whose vtable `+0x28` is `x1`, via memcpy | I |
| `0x70019b21e4` | guarded on `+0x4e0`: clears `+0x4d8` and runs `f_7001346e24` batch | I |
| `0x70019b2494` | guarded on `+0x4e0`: runs `f_700134f0f4` and `f_70019b8f10` | I |
| `0x70019b2724` | releases the `+0x4e0` object via `f_700196e998`, clears `+0x4d8` | I |
| `0x70019b2780` | finds the `0x550`-stride element whose `+0x500` float equals `x1` | I |
| `0x70019b27e0` | scans up to `0x78` stride`-0x550` elements, tail-calls `f_70019b281c` | I |
| `0x70019b281c` | builds a record from bytes at `x3`, calls `f_70019b80cc` | I |
| `0x70019b2a00` | same stride`-0x550` scan, tail-calls `f_70019b2a40` with int key | I |
| `0x70019b2a40` | stores `x1` at `+0x1c` and runs `f_70019b8f10` and `f_70019a9250` | I |
| `0x70019b2c10` | allocates and clears the tile buffer, fills it via `f_70019b3844` | I |
| `0x70019b3844` | computes tile stride from `+0x4d0`/`+0x4e4`/`+0x4f8` and fills grid | I |
| `0x70019b46c4` | comparator: subtracts the `+0x170` words of two objects | I |
| `0x70019b4960` | vtable slot 16 copy guarded on `x2+0x18`, uses memcpy | I |
| `0x70019b4bd0` | if `+0x280` is set, copies elements with memcpy via `+0x20` | I |
| `0x70019b4f60` | forwards to `f_70019b4bd0` and `f_70019a8cc0` when `+0x280` set | I |
| `0x70019b50a8` | tests bits at `x1+0x1ec` and `+0xbc` then calls `f_70019b5270` | I |
| `0x70019b5270` | increments 16-bit counter at `+0x28a` and memcpy's a record | I |
| `0x70019b5484` | virtual dispatch through `x2` member `+0x28`, then copies via `f_70019b1fd0` | I |
| `0x70019b5600` | qsorts the tile list at `+0x27000+0xdb0`, calls `f_70019b50a8` | I |
| `0x70019b58a0` | checks flag `+0xda0+0x87c` then rebuilds tiles via `f_70019b2c10` | I |
| `0x70019b5ad4` | stores key `x1` at `+0x0` and the byte `x2` at `+0x4` | I |
| `0x70019b5ae4` | zero-initialises a `0x20`-byte begin/end/size container | I |
| `0x70019b5b00` | appends an entry: capacity check, `f_70019b5ad4`, realloc `f_70019ba278` | I |
| `0x70019b5c50` | frees both owned buffers and zeroes the pointers | I |
| `0x70019b5ca0` | erases an element with memmove and decrements count at `+0x18` | I |
| `0x70019b6110` | stores key `x1` at `+0x0` and copies the byte `x2` to `+0x4` | I |
| `0x70019b6120` | zero-initialises a `0x20`-byte begin/end/size container | I |
| `0x70019b6140` | appends an entry, reallocating through `f_70019bc644` | I |
| `0x70019b6290` | frees both owned buffers and zeroes the pointers | I |
| `0x70019b62d4` | initialises fields up to `+0x2a4` then tail-calls `f_70005b2da0` | I |
| `0x70019b6538` | vtable slot 1 destructor: calls `f_70019b64a4` then frees object | I |
| `0x70019b6594` | resets -1.0f state at `+0x168`, clears `+0x4c8`, calls `f_70019a9250` | I |
| `0x70019b69d0` | copies the `+0xbc` bit into `+0x1ec` and zeroes `+0x4c8` | I |
| `0x70019b6a30` | tests sign of `+0x508` then refreshes via `f_70019b6ae4` | I |
| `0x70019b6ae4` | re-initialises record with 15.0f default, tail-calls `f_70005b2da0` | I |
| `0x70019b6d20` | vtable slot 1 destructor: calls `f_70019b6c8c` then frees object | I |
| `0x70019b6e50` | guarded on `+0x4e0`, indexes `+0x168` and calls `f_70019b8bc4` | I |
| `0x70019b7004` | switches on state `+0x4cc` == 3 and calls `f_7000574c40` with `0x1adf` | I |
| `0x70019b7540` | builds the draw record from `+0x140` and calls `NaN` check `f_70019b7250` | I |
| `0x70019b774c` | if `+0x4f0` set, copies its `+0x10`/`+0x18` floats and clears `+0x148` | I |
| `0x70019b7844` | scales the `+0x10`/`+0x18` vector by count-1 when `x1` is set | I |
| `0x70019b788c` | main update: builds `+0x140` record, calls `f_70019b7e40` and `f_70019b7540` | I |
| `0x70019b7e40` | guarded on `+0x4e0`, reads `+0xc`, tail-calls `f_70019a9250` with -1.0f | I |
| `0x70019b8034` | passes `+0x4f8` and `+0x538` to `f_70019b8284` then `f_70019b8444` | I |
| `0x70019b80cc` | same draw build, ends with the `NaN` check `f_70019b7250` | I |
| `0x70019b8284` | evaluates a float chain `f_70000102d0` to `f_7000010760` | I |
| `0x70019b8444` | computes from `x1`+4 with 0.1f constant, tail-calls `f_70019a9250` | I |
| `0x70019b866c` | state `+0x4cc` == 11 branch that builds the draw record | I |
| `0x70019b8a00` | jump table lookup by state `+0x4cc` at `+0xcbc` | I |
| `0x70019b8bc4` | validates `x1` against the count at +8, sets the `+0x1ec` bit | I |
| `0x70019b8df0` | clears flag bits at `+0x4c0+0x4b8` and at `+0x4b8` | I |
| `0x70019b8f10` | flag/state update chain through `f_70019a94d0` and `f_70019a95e0` | I |
| `0x70019b9374` | picks sub-object from `+0x198` by `+0x178`+4 and stores at `+0x540` | I |
| `0x70019b968c` | stores owner at `+0x1e0` and tests flag `+0xdc0+0x85f` | I |
| `0x70019b97a0` | builds a vector entry using constants 8/9 and reads `+0x4c0` | I |
| `0x70019b9ef8` | vtable slot 0: registers via `+0xb90` and `f_70005b2da0` | I |
| `0x70019b9f7c` | vtable slot 1 destructor: calls `f_70019b9ef8` then frees | I |
| `0x70019ba1c0` | 8-byte stub with no real operations of its own | H |
| `0x70019ba2c0` | hashes the key at `x1` and compares it with memcmp | I |
| `0x70019ba4f0` | second key hash and memcmp comparison routine | I |
| `0x70019ba720` | copies the array at `+0xf38` with operator new[] and memcpy | I |
| `0x70019ba9c0` | grows a vector: `MemAlign`, memset, then `f_70019babc8` | I |
| `0x70019babe0` | walks the bucket list at `[x0]` and releases the pool | I |
| `0x70019bacf0` | vector grow: `MemAlign` plus memset then `f_70019baf3c` | I |
| `0x70019baf50` | large vector rebuild: `MemAlign` and memset then `f_70019bb158` | I |
| `0x70019bbe30` | compares a range of 5-element records via `f_70019bc2c0` | I |
| `0x70019bc2c0` | indexes `0x24`-byte records, compares `+0xc` floats, swaps indices | I |
| `0x70019bc450` | writes the `+0x20` object: clears `+0xc0`, stores byte at `+0xc1` | I |
| `0x70019bc780` | decrements the refcount at `+0x58` and releases at zero | I |
| `0x70019bc7dc` | sets the byte at `+0xacc` then tail-calls the `GrassPattern` setup | C |
| `0x70019bcc40` | destroys object at `+0x0` and frees lists at `+0x128`/`+0x130` | I |
| `0x70019bce14` | releases the resource at `+0x90` and clears `+0x98` | I |
| `0x70019bd650` | frees the object at `+0x180` then tail-calls `f_70005d4564` | I |
| `0x70019bd6c0` | releases the object at `+0x188` and clears the pointer | I |
| `0x70019bd740` | looks up `+0xc10` then drops a reference via `f_7000602130` | I |
| `0x70019bd7a4` | constructs the grass object, loads the Grass path via `f_70019bcee8` | C |
| `0x70019bda4c` | destroys the grass object, frees `+0xdc8` and `+0xd18` data | I |
| `0x70019be6fc` | stores `x0`/`x1`/`x2` through the `+0xbd8` and `+0xbe8` pointers | I |
| `0x70019be724` | runs the msdfgen pass via `f_70019be7b0` after `f_7001824b74` | C |
| `0x70019bf370` | allocates an array and fills it with sinf/cosf values | I |
| `0x70019bf520` | generates a sin/cos point ring into a vector via `f_700193338c` | I |
| `0x70019bf840` | builds a sin/cos sampled array with operator new and frees old | I |

</details>
<details>
<summary><code>0x70019c0000</code> to <code>0x70019fffff</code> · 64 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x70019c000c` | zero-initialises the object and sets the u16 at `+0xed` to 1 | I |
| `0x70019c0050` | destroys objects at `+0x0` and `+0x20`, clears `+0x100` | I |
| `0x70019c01a0` | hex sampling loop: operator new[], sinf/cosf, `f_700131c118` | I |
| `0x70019c0b20` | resizes the element array to `x1` using the u16 at `+0x4` | I |
| `0x70019c0e40` | vector grow to `x1` elements: `MemAlign`, memset, `f_70019c0f8c` | I |
| `0x70019c0fa0` | copy-constructs a container: operator new, memcpy, `f_70000912ac` | I |
| `0x70019c10b0` | assigns a container: operator new, free old, `f_70000a1868` | I |
| `0x70019c1220` | allocates a node and stores a 16-byte vector at `+0x28` | I |
| `0x70019c1620` | indexes the `StadiumExtras`.bin table at `+0x478` by id | C |
| `0x70019c1710` | same `StadiumExtras` table read through `+0x478` with operator new[] | C |
| `0x70019c1880` | same table access returning the bytes at `+0xf7`/`+0xf8` | C |
| `0x70019c1a04` | strcmp's the key at `x1+0x1d3` against the name at `+0xf9` | I |
| `0x70019c1a78` | returns byte at `+0xd9`+index divided by the table length | I |
| `0x70019c1ab0` | returns byte +1 as a fraction of byte +0 | I |
| `0x70019c1acc` | returns byte +2 as a fraction of byte +0 | I |
| `0x70019c1b04` | extracts a 2-bit field from `+0xd4` at shift `0x0f`/`0x11`/`0x13` | I |
| `0x70019c1b34` | extracts a 2-bit field from `+0xd4` at shift `0x15`/`0x18`/`0x1b` | I |
| `0x70019c20e8` | reads a persistent JSON id via `f_70019c1de0` then destroys object | C |
| `0x70019c2380` | serialises one field into JSON with nlohmann `f_700001331c` | C |
| `0x70019c26d0` | reads a JSON value with nlohmann `f_700001331c` | C |
| `0x70019c28c0` | switches on the JSON type byte at `+0x0`, then `f_70019c2a40` | C |
| `0x70019c2c10` | imports a range into a vector: operator new, memmove, free | I |
| `0x70019c3000` | JSON read path: `f_70005695a8` then nlohmann `f_700001331c` | C |
| `0x70019c3660` | scans the `0x20`-byte records in the `0x6a0`-byte `+0xc48` table | I |
| `0x70019c36a8` | hash probe of the `+0xc48` table, returns 1 if slot used | I |
| `0x70019c3714` | hash lookup returning the 16-byte slot at `+0xc48` | I |
| `0x70019c3770` | qsorts the phroofclosedalpha parameter list built with operator new[] | C |
| `0x70019c4470` | creates the object stored at `+0xc78` via `f_700054aab8` | I |
| `0x70019c4638` | binary-searches `0x35` entries of `0x20` bytes at `+0xc48` | I |
| `0x70019c46b4` | push: bumps count at `+0x544` and copies the 16-byte entry | I |
| `0x70019c46e4` | pop: decrements the count at `+0x544` | I |
| `0x70019c46fc` | sets bits of the `+0xc60` entry indexed by the `+0xc58` counter | I |
| `0x70019c4730` | tail-calls strcasecmp on the two dereferenced strings | I |
| `0x70019c4738` | bsearch in `+0xc48`, returns the found entry plus 8 | I |
| `0x70019c4770` | bsearch then compares the `+0xc58`/`+0xc60` table value | I |
| `0x70019c47d0` | tail-calls strcasecmp on the two dereferenced strings | I |
| `0x70019c47e0` | bsearch of the `+0xc48` table by index `x1` when `x1` >= 1 | I |
| `0x70019c4890` | ORs the flag bits `x0` into byte `+0x8` of current entry | I |
| `0x70019c48b8` | clears the flag bits `x0` from the current entry's qword | I |
| `0x70019c57b4` | builds a descriptor from `x1`/`x2`/`x3` and registers via `f_70005e6b40` | I |
| `0x70019c644c` | creates two `0x100`-square `0x20`-format textures then `f_70019c64a8` | I |
| `0x70019c64a8` | registers resource ids `0x267` and `0x264` with type 3 | I |
| `0x70019c65cc` | loads the `JT_SIZZLESTAGE` movie via `f_70019c5818` | C |
| `0x70019c6618` | loads the `STADIUMS`/`COMMON`/`MOVIES` path via `f_70019c5b30`, builds textures | C |
| `0x70019c68f0` | lazily allocates the `0x80`-byte object at `+0xec8` and builds textures | I |
| `0x70019c6a34` | stores `x0` into the `+0x2f8` object and rebuilds its textures | I |
| `0x70019c6b78` | fills the four ints at `+0x4` to `+0x10` with 0,1,2,3 | I |
| `0x70019c6b8c` | compares thread id at `x1+0x10` with `+0x678` then calls render helpers | I |
| `0x70019c6ef8` | zeroes a node and binds the broker at `+0x8` via `f_70019c9010` | I |
| `0x70019c6f40` | releases the event list at `+0x20`/`+0x28` after `f_70019c7080` | I |
| `0x70019c7080` | destroys the `+0x0` object and its `+0x28` member via `f_70019c7570` | I |
| `0x70019c7310` | destroys the `+0x0` object and frees the `+0x28` buffer | I |
| `0x70019c7570` | releases `[x0]` when its `+0x40` bit field is set | I |
| `0x70019c7690` | vector grow: operator new for `x1` elements, frees old, `f_70019c91c8` | I |
| `0x70019c7790` | builds the node array from `x1` entries via `f_70019c7ad0` | I |
| `0x70019c7bf0` | searches the sorted tree at `+0x8`/`+0x10` for key `x1` | I |
| `0x70019c7c50` | releases the referenced object and its list via `f_70005f5fe0` | I |
| `0x70019c7e60` | dispatches the `+0xcd0` broadcaster through `f_70019c7ef0` | C |
| `0x70019c80f4` | vtable slot 1 teardown: two releases then free via `f_70006104f0` | I |
| `0x70019c8158` | vtable slot 4: allocates a `0x30`-byte node and registers it | I |
| `0x70019c85bc` | dispatches the `+0xcf0` and `+0xcf8` broadcasters | C |
| `0x70019c8a24` | vtable slot 1 teardown: two releases then free via `f_7000607480` | I |
| `0x70019c8a88` | vtable slot 4: allocates a `0x30`-byte node for this broadcaster | I |
| `0x70019c8b38` | vtable slot 1 teardown: two releases then free via `f_7000607a80` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
