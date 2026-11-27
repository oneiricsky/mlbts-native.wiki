`_Generated` by `tools/wiki_build.py` from `docs/map/README.md` in the repo. The page is rewritten on every build._

A function-level map of this repo and the game binary it runs. Built by scripts in `tools/`, so it can be regenerated and checked.

## Rebuild and check

```
python -I -m pip install libclang --target work/pylib      # once; libclang for the C/C++ parse
python -I tools/map_source.py --out work/map/index                # hand-written and vendored source
python -I tools/map_generated.py                                  # recompiled game code (needs work/gen)
python -I tools/map_binary.py                                     # names + check vs the original code
python -I tools/map_strings.py                                    # strings per game function + vtables
python -I tools/map_all.py                                        # all of the above in order, then docs + coverage
python -I tools/map_find.py fn 0x700108b628                       # look up a game function (see its docstring)
python -I tools/map_docs.py                                       # writes docs/map/
python -I tools/map_coverage.py                                   # exits 1 if anything is unmapped
```

See `docs/map/coverage.md` for the last result.

## What is in the repo

| Area | Functions | Page |
|---|---|---|
| `installer` | 168 | `docs/map/source/installer.md` |
| `recomp` | 263 | `docs/map/source/recomp.md` |
| `runtime/core` | 1159 | `docs/map/source/runtime-core.md` |
| `runtime/gfx` | 3054 | `docs/map/source/runtime-gfx.md` |
| `runtime/mlb` | 378 | `docs/map/source/runtime-mlb.md` |
| `runtime/shaders` | 18 | `docs/map/source/runtime-shaders.md` |
| `runtime/third_party` | 1859 | `docs/map/source/runtime-third_party.md` |
| `tools` | 655 | `docs/map/source/tools.md` |
| `tools/equipment` | 173 | `docs/map/source/tools-equipment.md` |
| `tools/linktest` | 7 | `docs/map/source/tools-linktest.md` |
| `tools/packages` | 195 | `docs/map/source/tools-packages.md` |
| `tools/vendor` | 3421 | `docs/map/source/tools-vendor.md` |
| `tools/xlate` | 35 | `docs/map/source/tools-xlate.md` |

Total: 11385 source functions. C/C++ come from a libclang parse (a real compiler front end, same defines and include paths as the build), Python from `ast`, vendored C# and GLSL from a regex (lower fidelity).

## The game binary

See [The game binary](The-game-binary): 135,060 recompiled functions in the `main` and `sdk` modules, address ranges, SDK namespaces and the functions the repo already names.

the region pages holds one note per address range of `main` (A to F, with the `sdk` module in F): subsystem per 256 KB window and key functions, every claim tagged confirmed, inferred or guess. The `.claude/skills/mlbts-game-code` skill is the entry point for future sessions. the game flow pages holds notes from reading function bodies (the 12 game-state classes and six subsystem passes), each report spot-checked against the generated C.

A complete function map is generated from the same index: [Function map](Function-map) has the method and the totals, [Function census](Function-census) counts every function in every 256 KB window, and `Functions-A` to `Functions-F` plus `Functions-SDK` list every function that carries a symbol, an import or a string. `tools/map_roles.py` names the import thunks from the relocation table and classifies every body; `tools/map_functions_doc.py` writes the pages. Both read `work/map/index/`, so those pages are rebuilt locally like the index and are not committed.

The functions with no string, symbol or simple shape are read from their own code. `tools/map_read_prep.py` normalises each generated body to its meaningful operations and writes dossiers in batches; the batches are read by subagents that write `out-<n>.jsonl`; `tools/map_read_merge.py` validates them into `work/map/index/roles_read.jsonl`; `tools/map_roles.py` applies that overlay, so the census and the `Read roles` pages carry what the read found. That pass covered 47,308 `main` functions; the completeness pass reads every remaining body, `sdk` included (see [Reading every function body](Reading-every-function-body)).

The game's saves carry their own class and field names. `tools/save_schema.py` reads that schema out of the zlib-compressed Flux archive in a save and writes `work/map/saves/schema.json`; the wiki's `Save schema` page lists the classes and fields, and searching one of those names in the code finds the function that reads or writes it.

## Subsystem guide

| Area | What it is |
|---|---|
| `runtime/core` | Generic Switch-OS host: CPU state, memory, kernel services, audio, filesystem |
| `runtime/gfx` | NVN-to-Vulkan graphics layer, shader handling, textures, upscalers, UI |
| `runtime/mlb` | MLB-specific hooks: input, saves, resolution, dev harness |
| `runtime/shaders` | Shader sources |
| `runtime/third_party` | Vendored Dear `ImGui` and AMD `FidelityFX` headers |
| `recomp` | Recompiler: ARM64 lifter and C emitter (`gen.py`) |
| `installer` | Setup and updater |
| `tools` | Build, dev harness, test and analysis scripts |
| `tools/xlate`, `tools/vendor` | Shader translator built on vendored Ryujinx C# |
| `tools/packages`, `tools/equipment` | Offline package and equipment tooling |
