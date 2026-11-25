This is the research wiki for a personal fork of [Fastball](https://github.com/sam110411/fastball), the native Windows port of MLB The Show 26 for Switch. The fork exists to find out why the game stalls and where the port loses time, and to build tools for that work. The product is what we learn plus working tools, not releases. Fastball itself, its releases and its issues are upstream's.

Everything here was measured on one PC (an i5-12400F with an RX 6700 XT), game version 1.0.20 unless a page says otherwise. Upstream's own numbers come from a Ryzen 5 5600X with an RTX 3060 Ti and are marked where they appear. Each page says how many runs a number comes from. Where something is a guess, the page says so.

## What has been found

| Problem | Cause | State |
|---|---|---|
| [Freeze before every pitch](Walk-up-freeze) | The game baked its stadium lighting twice in a row | Fixed upstream in 0.2.0; our write-up and patch measurements |
| [Freeze at match start](Match-start-freeze) | The game spends 0.7 s proving empty space has no edges | Fixed on a research branch, not merged |
| [Stalls when something loads](Load-stalls) | Four separate causes, one of them ours | Ours fixed; the rest open |
| [Frame rate in heavy scenes](Frame-rate-and-GPU-waits) | The game waits for the GPU, so costs add up instead of overlapping | Explained, partly improved |
| [PS5 textures and the yellow face](PS5-textures) | A compute pass read the wrong part of a bigger texture | Fixed; still opt-in until more heads are checked |
| [Open upstream bugs](Upstream-bug-research) | Four issues read and ranked | Research only, nothing run |

## How complete the map is

![Function map coverage](completeness-0c6b1089.svg)

| Tag | Meaning |
|---|---|
| C | string, symbol, import |
| I | inferred via shape of code or call graph |
| H | inferred via neighbours |

The lower bar counts the bodies that were read.

![Functions by aspect of the game](aspects-c6a60a8f.svg)

The labels come from the theme the region pages give each 256 KB window, so a function is grouped by its window
rather than by anything read in its own body. Totals and the per-window census are on [Function map](Function-map)
and [Function census](Function-census).

## How far the theme labels have got

![Theme labels accepted](theming-91f49365.svg)

A separate pass labels functions one by one: two independent reads of the function's code, a machine check of the
evidence each quotes, and a third read when they disagree. Anything without checkable evidence stays unlabelled. The
chart shows the first 200-function sample, and how giving vtable methods their class moved the stubs that had nothing
of their own. The method, the numbers and the hand audit are on [Theming progress](Theming-progress).

## Table of contents

Every page of the wiki, grouped the way the sidebar groups it.

| Section | Pages |
|---|---|
| How the port works | [How the port works](How-the-port-works) · [The game binary](The-game-binary) · [Known game functions](Known-game-functions) · [Tracing playbook](Tracing-playbook) · [Dev harness and measuring](Dev-harness-and-measuring) |
| Game flow | [Game state machine](Game-state-machine) · [Intro states](Intro-states) · [Batter up state](Batter-up-state) · [Play states](Play-states) · [End states](End-states) |
| Subsystems | [Fielding](Fielding) · [Frontend](Frontend) · [Audio](Audio) · [AI actor API](AI-actor-API) · [Lighting](Lighting) · [Game modes](Game-modes) |
| Function map | [Function map](Function-map) · [Function census](Function-census) · [0x7000000000-0x70005fffff](Functions-A) · [0x7000600000-0x7000bfffff](Functions-B) · [0x7000c00000-0x7000ffffff](Functions-C) · [0x7001000000-0x70013fffff](Functions-D) · [0x7001400000-0x70017fffff](Functions-E) · [0x7001800000-0x7001c227ff](Functions-F) · [0x7004c00000-0x700524e22f](Functions-SDK) · [Read roles](Read-roles) · [Class fields](Class-fields) · [Save schema](Save-schema) · [Theming progress](Theming-progress) |
| Game binary regions | [0x7000000000-0x70005fffff](Region-A) · [0x7000600000-0x7000bfffff](Region-B) · [0x7000c00000-0x7000ffffff](Region-C) · [0x7001000000-0x70013fffff](Region-D) · [0x7001400000-0x70017fffff](Region-E) · [0x7001800000-0x7001c227ff](Region-F) |
| Findings | [Walk up freeze](Walk-up-freeze) · [Match start freeze](Match-start-freeze) · [Load stalls](Load-stalls) · [Frame rate and GPU waits](Frame-rate-and-GPU-waits) · [PS5 textures](PS5-textures) · [Upstream bug research](Upstream-bug-research) |
| Reference | [History and open questions](History-and-open-questions) · [Tools and the code map](Tools-and-the-code-map) · [Start here](Start-here) |
| Read roles detail | [Read A-1](Read-A-1) · [Read A-2](Read-A-2) · [Read A-3](Read-A-3) · [Read B-1](Read-B-1) · [Read B-2](Read-B-2) · [Read B-3](Read-B-3) · [Read B-4](Read-B-4) · [Read C-1](Read-C-1) · [Read C-2](Read-C-2) · [Read D-1](Read-D-1) · [Read D-2](Read-D-2) · [Read D-3](Read-D-3) · [Read E-1](Read-E-1) · [Read E-2](Read-E-2) · [Read E-3](Read-E-3) · [Read F-1](Read-F-1) · [Read F-2](Read-F-2) |

## Rules the work follows

Find the cause and show evidence before changing code. Ask why the game does a piece of work before trying to make it cheaper. Give numbers before and after, with the run count. No game files, keys or extracted assets are ever committed.
