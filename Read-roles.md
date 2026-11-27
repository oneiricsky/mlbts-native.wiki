`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

These are the functions of `main` whose role was read from their own code, in address order. The evidence for each row is in `work/map/index/roles_read.jsonl`; the per-region register on [Functions A](Functions-A) to [Functions F](Functions-F) lists the ones with a symbol, import or string.

A page holds up to 3,500 rows: `GitHub` stops rendering a wiki page past roughly a megabyte, and a whole region in one page came back cut off in testing. A region that fits is one page.

These roles are unverified. They were written by a model reading each function's normalised body in batches. In a 10-function audit, 6 were right, 1 was incomplete and 3 carried a wrong specific detail (a count, a polarity or an offset, sometimes borrowed from a callee).

The tag records what the reader relied on (C a string or a named callee, I the operations, H a guess), not whether the row was checked. Read the body before relying on a detail: `python -I tools/map_find.py fn 0xADDR`.

| Page | Functions | Range |
|---|---|---|
| [Read A](Read-A-1) | 15,237 | `0x7000000000` to `0x70005ff7a0` |
| [Read A part 2](Read-A-2) | 3500 | `0x7000169a48` to `0x700032c8cc` |
| [Read A part 3](Read-A-3) | 3500 | `0x700032c924` to `0x700046781c` |
| [Read A part 4](Read-A-4) | 3500 | `0x7000467870` to `0x700058a920` |
| [Read A part 5](Read-A-5) | 1237 | `0x700058a930` to `0x70005ff7a0` |
| [Read B](Read-B-1) | 21,726 | `0x70006003a0` to `0x7000bffff0` |
| [Read B part 2](Read-B-2) | 3500 | `0x700072be9c` to `0x700087f77c` |
| [Read B part 3](Read-B-3) | 3500 | `0x700087f88c` to `0x7000961a44` |
| [Read B part 4](Read-B-4) | 3500 | `0x70009628fc` to `0x7000a8f0ec` |
| [Read B part 5](Read-B-5) | 3500 | `0x7000a8f0f8` to `0x7000b23dc4` |
| [Read B part 6](Read-B-6) | 3500 | `0x7000b23e7c` to `0x7000bd0358` |
| [Read B part 7](Read-B-7) | 726 | `0x7000bd0360` to `0x7000bffff0` |
| [Read C](Read-C-1) | 13,145 | `0x7000c0006c` to `0x7000fff318` |
| [Read C part 2](Read-C-2) | 3500 | `0x7000ca94a0` to `0x7000d8c9b8` |
| [Read C part 3](Read-C-3) | 3500 | `0x7000d8c9e4` to `0x7000ef9468` |
| [Read C part 4](Read-C-4) | 2645 | `0x7000ef94f0` to `0x7000fff318` |
| [Read D](Read-D-1) | 8,732 | `0x70010017bc` to `0x70013ffd20` |
| [Read D part 2](Read-D-2) | 3500 | `0x700111770c` to `0x7001335adc` |
| [Read D part 3](Read-D-3) | 1732 | `0x7001335e24` to `0x70013ffd20` |
| [Read E](Read-E-1) | 7,346 | `0x7001400470` to `0x70017ff9b8` |
| [Read E part 2](Read-E-2) | 3500 | `0x70015b1af0` to `0x70017ef9ac` |
| [Read E part 3](Read-E-3) | 346 | `0x70017efa14` to `0x70017ff9b8` |
| [Read F](Read-F-1) | 5,922 | `0x7001804014` to `0x7001c1f8b0` |
| [Read F part 2](Read-F-2) | 2422 | `0x70019c8b9c` to `0x7001c1f8b0` |
| [Read SDK](Read-SDK-1) | 10,000 | `0x7004c00000` to `0x7004dcd4f8` |
| [Read SDK part 2](Read-SDK-2) | 3500 | `0x7004cd5d00` to `0x7004d719e0` |
| [Read SDK part 3](Read-SDK-3) | 3000 | `0x7004d719e8` to `0x7004dcd4f8` |
