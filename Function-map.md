_This page is generated from `work/map/index/` (and `work/map/saves/schema.json` for Save schema) by `tools/map_functions_doc.py`, built from the game's own code and saves with `tools/map_roles.py` and `tools/save_schema.py`. Edit the tool, not this page._

This is the complete function map of MLB The Show 26 for Switch, version 1.0.20. It covers every recompiled function of both modules: 94,991 in `main` (the game) and 40,069 in `sdk` (Nintendo's SDK and the NVN driver). Each function has one row in a local index, and every one of them is counted on [Function census](Function-census) and in a region register ([A](Functions-A), [B](Functions-B), [C](Functions-C), [D](Functions-D), [E](Functions-E), [F](Functions-F), [SDK](Functions-SDK)).

A function's name *is* its address: `f_70012c54ec` is `main + 0x12c54ec`. Addresses here are 1.0.20; 1.0.15 code sits 0x20 to 0x1500 lower (`tools/addrmap.py` maps one to the other).

## How much is known

| Module | Functions | C | I | H | Read | Named | Strings | In a vtable |
|---|---|---|---|---|---|---|---|---|
| main | 94,991 | 18,195 | 76,463 | 333 | 47,308 | 7,626 | 12,803 | 33,403 |
| sdk | 40,069 | 25,656 | 8,691 | 5,722 | 0 | 26,777 | 2,015 | 5,424 |

Tags: C is confirmed by a symbol, an import name or a string inside the body; I is inferred from the shape of the generated C, a vtable slot or the call graph; H is a guess from the neighbours and the window's theme.

## What each function got

| Kind | Functions | What it means |
|---|---|---|
| boilerplate | 94,282 | no string or symbol; classified by shape, callees, callers or vtable slot |
| sdk | 18,299 | an SDK function named by the SDK's own symbol table |
| game | 11,277 | a game function that quotes a string in its body |
| import | 8,685 | a thunk into another module: the import name is the role |
| library | 2,478 | third-party code recognised by its own strings or file names |
| symbol | 39 | an exported function of `main` (malloc, operator new, nnMain...) |

An import thunk is nine lines of generated C that load a pointer from the import table and jump through it. Its row names the function it reaches, so the 724 thunks of `main` and the 7,961 of `sdk` are named exactly.

Every function with no string, symbol or shape was then read from its own code: the generated C was normalised to its meaningful operations and read in batches (47,308 functions). Those rows are on [Read roles](Read-roles); their tag says whether a string or symbol proved the role (C), the operations plainly showed it (I), or it is still a guess (H). They are leads to open a body, not verified statements; the audit on that page says how often they were right.

Those roles also label the per-class field index on [Class fields](Class-fields): every field of a class, with the functions that read and write it, in plain words.

The game's saves carry their own class and field names; [Save schema](Save-schema) lists them (35 classes, 903 field entries from the saves on this machine). They are exact names, not inferences, and searching one in the code finds the serializer that reads or writes it.

## What the bodies look like

| Shape | Main | SDK | Meaning |
|---|---|---|---|
| getter | 3,175 | 1,139 | reads a field and returns it |
| setter | 1,824 | 554 | writes a field |
| tailcall | 7,327 | 4,799 | tail-calls another function |
| thunk | 2,417 | 9,106 | jumps through a function pointer |
| dispatch | 2,744 | 1,085 | calls through a table |
| empty | 3,273 | 183 | returns immediately; an empty virtual hook |
| trap | 116 | 271 | unreachable trap (an assert stub) |
| const | 2,042 | 395 | returns a constant |
| unknown | 72,073 | 22,537 | no simple shape; counted with its caller only |

## How to look one up

```
python -I tools/map_find.py fn 0x700108b628         # size, callers, callees, strings, vtable slot
python -I tools/map_find.py str "MSDF took"          # which function quotes a message
python -I tools/map_find.py callers 0x70005a1a90     # who calls it
python -I tools/map_find.py role 0x700108b628        # this page's row (tools/map_find.py)
```

## What is not known

333 of the 94,991 `main` functions have no string and no simple shape. Their row says who calls them or which vtable slot they fill, and nothing about what they compute. Reading their bodies is the remaining work; the region notes list the biggest unknowns.

## How to rebuild

```
python -I tools/map_all.py        # index every function, its strings and its vtable slots
python -I tools/map_roles.py     # names thunks, classifies every function, writes roles.jsonl
python -I tools/wiki_build.py    # writes the wiki pages, including these
```
