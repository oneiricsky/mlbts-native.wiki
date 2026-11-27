This is the research wiki for a personal fork of [Fastball](https://github.com/sam110411/fastball), the native Windows port of MLB The Show 26 for Switch. The fork exists to find out why the game stalls and where the port loses time, and to build tools for that work. What the fork produces is findings and working tools. Fastball itself, its releases and its issues are upstream's.

### Specs

```
OS: Windows 11 Education (26H2) x86_64
CPU: 12th Gen Intel(R) Core(TM) i5-12400F
GPU: AMD Radeon RX 6700 XT (12 GB)
RAM: 32GB DDR4
```

## Tag legend

Throughout the wiki, functions are tagged with the following letters to indicate how each one was mapped:

| Tag | Meaning |
|---|---|
| C | string, symbol, import |
| I | inferred via shape of code or call graph |
| H | inferred via neighbours |

---

## How complete the map is

![Function map coverage](completeness-9d489c02.svg)

<br>


![Functions by aspect of the game](aspects-39b97bbf.svg)


## How far the theme labels have got

![Theme labels accepted](theming-1b852ca6.svg)

Two independent reads and an evidence check have yielded 326 individual function labels so far, and the project's own
tracing has labelled 48 more. The continuation
accepted 234 labels across 612 functions. See the accepted labels by aspect and the evidence rules on
[Theming progress](Theming-progress).

## Table of contents

| Section | Pages |
|---|---|
| How the port works | [How the port works](How-the-port-works) · [The game binary](The-game-binary) · [Known game functions](Known-game-functions) · [Tracing playbook](Tracing-playbook) · [Dev harness and measuring](Dev-harness-and-measuring) |
| Game flow | [Game state machine](Game-state-machine) · [Intro states](Intro-states) · [Batter up state](Batter-up-state) · [Play states](Play-states) · [End states](End-states) |
| Subsystems | [Fielding](Fielding) · [Frontend](Frontend) · [Menu](Menu) · [Audio](Audio) · [AI actor API](AI-actor-API) · [Lighting](Lighting) · [Game modes](Game-modes) |
| Function map | [Function map](Function-map) · [Function census](Function-census) · [`0x7000000000-0x70005fffff`](Functions-A) · [`0x7000600000-0x7000bfffff`](Functions-B) · [`0x7000c00000-0x7000ffffff`](Functions-C) · [`0x7001000000-0x70013fffff`](Functions-D) · [`0x7001400000-0x70017fffff`](Functions-E) · [`0x7001800000-0x7001c227ff`](Functions-F) · [`0x7004c00000-0x700524e22f`](Functions-SDK) · [Read roles](Read-roles) · [Class fields](Class-fields) · [Save schema](Save-schema) · [Theming progress](Theming-progress) |
| Game binary regions | [`0x7000000000-0x70005fffff`](Region-A) · [`0x7000600000-0x7000bfffff`](Region-B) · [`0x7000c00000-0x7000ffffff`](Region-C) · [`0x7001000000-0x70013fffff`](Region-D) · [`0x7001400000-0x70017fffff`](Region-E) · [`0x7001800000-0x7001c227ff`](Region-F) |
| Findings | [Walk up freeze](Walk-up-freeze) · [Match start freeze](Match-start-freeze) · [Load stalls](Load-stalls) · [Frame rate and GPU waits](Frame-rate-and-GPU-waits) · [PS5 textures](PS5-textures) · [Upstream bug research](Upstream-bug-research) |
| Reference | [History and open questions](History-and-open-questions) · [Tools and the code map](Tools-and-the-code-map) · [Reading every function body](Reading-every-function-body) · [Start here](Start-here) |
| Read roles | [`0x7000000000-0x700016955f`](Read-A-1) · [`0x7000169a48-0x700032c8db`](Read-A-2) · [`0x700032c924-0x700046782b`](Read-A-3) · [`0x7000467870-0x700058a92f`](Read-A-4) · [`0x700058a930-0x70005ff7af`](Read-A-5) · [`0x70006003a0-0x700072bda7`](Read-B-1) · [`0x700072be9c-0x700087f78b`](Read-B-2) · [`0x700087f88c-0x7000961a53`](Read-B-3) · [`0x70009628fc-0x7000a8f0fb`](Read-B-4) · [`0x7000a8f0f8-0x7000b23dd3`](Read-B-5) · [`0x7000b23e7c-0x7000bd0367`](Read-B-6) · [`0x7000bd0360-0x7000bfffff`](Read-B-7) · [`0x7000c0006c-0x7000ca93ff`](Read-C-1) · [`0x7000ca94a0-0x7000d8c9c7`](Read-C-2) · [`0x7000d8c9e4-0x7000ef9477`](Read-C-3) · [`0x7000ef94f0-0x7000fff327`](Read-C-4) · [`0x70010017bc-0x700111769b`](Read-D-1) · [`0x700111770c-0x7001335aeb`](Read-D-2) · [`0x7001335e24-0x70013ffd2f`](Read-D-3) · [`0x7001400470-0x70015b1aef`](Read-E-1) · [`0x70015b1af0-0x70017ef9bb`](Read-E-2) · [`0x70017efa14-0x70017ff9c7`](Read-E-3) · [`0x7001804014-0x70019c8b47`](Read-F-1) · [`0x70019c8b9c-0x7001c1f8bf`](Read-F-2) · [`0x7004c00000-0x7004cd5b5f`](Read-SDK-1) · [`0x7004cd5d00-0x7004d719ef`](Read-SDK-2) · [`0x7004d719e8-0x7004dcd507`](Read-SDK-3) |


## Rules the work follows

Find the cause and show evidence before changing code. Ask why the game does a piece of work before trying to make it cheaper. Give numbers before and after, with the run count. No game files, keys or extracted assets are ever committed.
