`_Generated` by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._

These are the functions of `main` whose role was read from their own code, in address order. The evidence for each row is in `work/map/index/roles_read.jsonl`; the per-region register on [Functions A](Functions-A) to [Functions F](Functions-F) lists the ones with a symbol, import or string.

These roles are unverified. They were written by a model reading each function's normalised body in batches. In a 10-function audit, 6 were right, 1 was incomplete and 3 carried a wrong specific detail (a count, a polarity or an offset, sometimes borrowed from a callee). The tag records what the reader relied on (C a string or a named callee, I the operations, H a guess), not whether the row was checked. Read the body before relying on a detail: `python -I tools/map_find.py fn 0xADDR`.

| Page | Functions | Range |
|---|---|---|
| [Read A](Read-A) | 15,237 | `0x7000000000` to `0x70005ff7a0` |
| [Read B](Read-B) | 21,726 | `0x70006003a0` to `0x7000bffff0` |
| [Read C](Read-C) | 13,145 | `0x7000c0006c` to `0x7000fff318` |
| [Read D](Read-D) | 8,732 | `0x70010017bc` to `0x70013ffd20` |
| [Read E](Read-E) | 7,346 | `0x7001400470` to `0x70017ff9b8` |
| [Read F](Read-F) | 5,922 | `0x7001804014` to `0x7001c1f8b0` |
| [Read SDK](Read-SDK) | 10,000 | `0x7004c00000` to `0x7004dcd4f8` |
