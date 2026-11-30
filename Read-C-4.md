_Tags: C string, symbol or import; I inferred via shape of code or call graph; H inferred via neighbours._

Region C, part 4 of 4: 2,645 functions read from their own code (512 confirmed by a string or a named callee, 2,116 inferred from the operations, 17 guesses). The roles are unverified; the audit is on [Read roles](Read-roles).

Rows are in address order, folded in 256 KB bands. The columns are the address, the role in plain words, and the tag that records what the reader relied on.

<details>
<summary><code>0x7000ec0000</code> to <code>0x7000efffff</code> · 115 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000ef94f0` | vtable slot 4: one-line tail-call to `f_7000def9b0`, the `"NAME="` setter | C |
| `0x7000ef94f4` | vtable slot 5: returns the constant 1 (single store, one trap site) | I |
| `0x7000ef9500` | formats the resize-handle names "`RSZred%d`"/"`RSZblu%d`"/"`RSZblank%d`" with sprintf | C |
| `0x7000ef9858` | returns whether `f_70007a9d74`'s float truncates to zero | I |
| `0x7000ef9878` | computes an atan2f direction and returns 6 or 7 | C |
| `0x7000ef99a8` | logs an int pair via `f_7000f43efc` using format `%d` for `%d` | C |
| `0x7000ef99d0` | constructs the "`OnlinePause`" child widget and stores it at `+0x98` of the object | C |
| `0x7000ef9a30` | sets the vtable at `+0x98` and destroys member `+0xb8` | I |
| `0x7000ef9a7c` | vtable slot 0 thunk: subtracts `0x98` from this and tail-calls the base destructor `f_7000ef9a30` | I |
| `0x7000ef9a84` | deleting destructor calling `f_7000ef9a30` then free | C |
| `0x7000ef9aa8` | secondary deleting destructor on this`-0x98` then free | C |
| `0x7000ef9ad0` | empty function, 5 lines: prologue and return only; called by `f_7000f30ccc` | I |
| `0x7000ef9ad4` | builds the "`RPM_LeftField1`"/"`RPM_CenterField1`"/"`RPM_RightField1`" widgets from the pool at +... | C |
| `0x7000ef9c38` | vtable slot 4 thunk: this`-0x98` then tail-calls the RPM field-label builder `f_7000ef9ad4` | I |
| `0x7000ef9c40` | releases the `+0x848` pointer, then sends the `+0x778` list to `f_7001086b48` with id `0x790` | I |
| `0x7000ef9ccc` | tail-calls `f_7001086b48` on the object at `+0xab0` | I |
| `0x7000ef9cdc` | vtable slot 24 twin of `f_7000ef9c40`: releases `+0x848` then dispatches the `+0x778` list via `f_700108`... | I |
| `0x7000ef9d68` | fires the "`ACT_UPDATE_ONLINE_TIMER`" action on the `+0xc0` object with mask `0xff` | C |
| `0x7000ef9d7c` | vtable slot 8: calls `f_7000df0e34` with two zero arguments (reset path) | I |
| `0x7000ef9dac` | vtable slot 9: tail-calls `f_7000df0e34` with zero `x1` and `x2` | I |
| `0x7000ef9dbc` | vtable slot 4: returns the object's own "`OnlinePause`" name string at `+0x2fd` | C |
| `0x7000ef9dc8` | vtable slot 10: fills a 3-word {name,0,id} result from the `+0xa10` slot and the `+0x718` name`+0x10` | I |
| `0x7000ef9dec` | vtable slot 1 destructor for `0x70021dc348`: tail-calls free | C |
| `0x7000ef9df0` | vtable slot 2: bounds-checks `x3` against `+0x18`, then tail-calls `f_700089b3c0` with stride `0x18` | I |
| `0x7000ef9e7c` | vtable slot 3: null/bounds-guarded indirect dispatch into the object reached through `x1+0xc0` | I |
| `0x7000ef9ecc` | vtable slot 4 getter: returns the 64-bit member at `+0x18` | I |
| `0x7000ef9ed4` | vtable slot 5 of `0x70021dc348`: returns the constant 1 | I |
| `0x7000ef9edc` | vtable slot 1 teardown: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000ef9f00` | small-object trampoline in slot 2: dispatches the callable at `+0x10`, biased by the `+0x20` flag | I |
| `0x7000ef9f20` | one-line forwarder to the `"BASE_TAB_IGNORE_INNING"` control setup `f_7000ef9f30` | C |
| `0x7000ef9f30` | fills the at-bat tab keys ("`AB_OFFSET`", "`AB_STR_SHORT`", "`AB_STR_LONG`") into the record, tai... | C |
| `0x7000efa010` | large UI element builder using `f_7000df0e34` and `f_700181cac4` | I |
| `0x7000efa6c8` | copies at most `0x7f` bytes then strcat | C |
| `0x7000efa700` | one-line forwarder to the `"MOMENT_CRITERIA_PROGRESS"` control setup `f_7000efa710` | C |
| `0x7000efa710` | fills the moment panel keys ("`MOMENT_DESCRIPTION`", "`MOMENT_CRITERIA_STATUS`") and tail-calls f... | C |
| `0x7000efac64` | builds the at-bat result text ("Out", "`Outs`", "`TRY AGAIN`", "`DEFEAT`") after a plate appearance | C |
| `0x7000efbe90` | resets the `+0xfd0` stats record via `f_7000a75740` | I |
| `0x7000efbf20` | walks `+0xfd0` records and adds an On Base entry | C |
| `0x7000efc050` | iterates `+0xfd0` stat records calling `f_7000a184f8` | I |
| `0x7000efc160` | iterates `+0xfd0` stat records calling `f_7000a18814` | I |
| `0x7000efc268` | measures a string then memmoves to insert characters | C |
| `0x7000efc35c` | assigns a string with memmove then calls `f_7000efc5ac` | C |
| `0x7000efc460` | one-line forwarder to the `"SLICE_SELECTED_TAB"` control setup `f_7000efc470` | C |
| `0x7000efc470` | fills the slider/option keys ("`SLIDER_MIN`", "`SLIDER_VALUE`", "`OPTION_CUR_INDEX`") and tail-ca... | C |
| `0x7000efc588` | vtable slot 8: calls `f_7000efc5ac` and returns its value | I |
| `0x7000efc5ac` | virtual build method creating an element then `f_7000efc85c` | I |
| `0x7000efc85c` | clears `0x60` bytes of fields then copies a label with strncpy | C |
| `0x7000efc994` | switches on `x1` (0..6) over a byte offset table | I |
| `0x7000efcaf0` | constructor: sets vtable, zeroes `+0x98`/`+0xb0`, tail `f_7000efcb4c` | I |
| `0x7000efcb4c` | allocates `0x28`-byte nodes and fills them via `f_70008b84b0` | I |
| `0x7000efd12c` | vtable slot 0: one-line tail-call to the widget constructor `f_70007e10f0` | I |
| `0x7000efd130` | deleting destructor: sets state `+0x98`=4 and clears `+0xa4` | C |
| `0x7000efd154` | sets the state word at `+0x98` to 4, clears `+0xa4` and returns 0 | I |
| `0x7000efd168` | looks up an entry by key `+0x698` and reads byte `+0x124` | I |
| `0x7000efd1a8` | parses an int argument with atoi into a request record | C |
| `0x7000efd224` | atoi argument then calls `f_7000efd610` | C |
| `0x7000efd2b4` | copies `+0xa0` into `+0xa4` and returns 0 | I |
| `0x7000efd2c4` | compares the state at `+0xa0` against 9, 7 and 3 | I |
| `0x7000efd2e0` | getter: returns the 32-bit field at `+0xa0` | I |
| `0x7000efd2e8` | returns 1 when the field at `+0xa0` equals 8, else 0 | I |
| `0x7000efd2f8` | returns 1 when the field at `+0xa0` equals 3, else 0 | I |
| `0x7000efd308` | fetches an object then tests `f_70018688e4`(3) at most 4 | I |
| `0x7000efd354` | atoi argument combined with member `+0xb8` then `f_7000efd894` | C |
| `0x7000efd3a8` | validates `+0xb8`, `+0xa0`==9 and `+0xc0` then calls `f_7000efd610` | I |
| `0x7000efd3e4` | atoi argument forwarded to `f_7000efc994` | C |
| `0x7000efd42c` | looks up by key `+0x698` and compares the index below 2 | I |
| `0x7000efd494` | initialises a list header then calls `f_700133fcc0` and `f_70013400e0` | I |
| `0x7000efd518` | option stepper: fires "`ACT_INCR_OPTION`"/"`ACT_DECR_OPTION`" from the `+0x98`, `+0xa0` and `+0xb8` state | C |
| `0x7000efd610` | builds a request via `f_7000deb60c` and copies strings | I |
| `0x7000efd87c` | vtable slot 6: prints "`Radial Wheel Activated!`" with puts | C |
| `0x7000efd888` | vtable slot 7: prints "`Radial Wheel Deactivated!`" with puts | C |
| `0x7000efd894` | queries a record via `f_7000deb60c` then calls `f_7000dec550` | I |
| `0x7000efd964` | vtable slot 4: returns the "`IG_Wheel`" name string at `+0xa46` | C |
| `0x7000efd970` | vtable slot 10: fills a 3-word {name,0,id} result from `+0x9f8` and the `+0x718` name`+0x10` | I |
| `0x7000efd994` | vtable slot 1 teardown for `0x70021dc418`: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000efd9b8` | small-object trampoline, slot 2 (3 traps): recomputes the object from `+0x10`/`+0x20` and indirect-jumps | I |
| `0x7000efd9e0` | one-line forwarder to the "SHIFT" control setup `f_7000efd9f0` | C |
| `0x7000efd9f0` | writes a "`SHIFT`" label record (ST16 `+0x16` = 1) and tail-calls `f_7000df0950` | C |
| `0x7000efda28` | vtable slot 8 of `0x70021dc440`: calls `f_7000efda4c` and returns | I |
| `0x7000efda4c` | virtual build method calling `f_7000df0e34` and `f_7000efdb80` | I |
| `0x7000efdb80` | builds rows from the `+0x660` handle via `f_70000c4290` | I |
| `0x7000efde00` | constructor: memsets a member and tail-calls `f_7000efde6c` | C |
| `0x7000efde6c` | allocates `0x28`-byte list nodes and zeroes tail fields | I |
| `0x7000efe1ac` | sets the vtable at `+0x98` and destroys member `+0xb8` | I |
| `0x7000efe1f8` | vtable slot 0 thunk: this`-0x98` then the cleanup `f_7000efe1ac` | I |
| `0x7000efe200` | deleting destructor calling `f_7000efe1ac` then free | C |
| `0x7000efe224` | secondary deleting destructor on this`-0x98` then free | C |
| `0x7000efe24c` | vtable slot 6: sets the byte at `+0xd0` to 1 | I |
| `0x7000efe258` | vtable slot 7: clears the byte at `+0xd0` | I |
| `0x7000efe260` | reads the `+0xc00` record and passes field `+0x8` to `f_7000a59138` | I |
| `0x7000efe2d8` | virtual call vtable`+0x60` then `f_70013400e0` with `0xff` | I |
| `0x7000efe330` | getter: returns the byte at `+0xe2` | I |
| `0x7000efe338` | switches on the int at `+0xc00` up to value 6 | I |
| `0x7000efe394` | compares a name against "`default`" and either allocates `0x25e` units or calls `f_7000efeca4` | C |
| `0x7000efe44c` | strcmps the argument against a table name then dispatches | C |
| `0x7000efe528` | stores an atoi argument in byte `+0xe2` | C |
| `0x7000efe568` | builds a request, sets state `+0x104`=9, calls `f_7000efeca4` | I |
| `0x7000efe8ec` | stores an atoi argument in byte `+0xe0` | C |
| `0x7000efe930` | stores an atoi argument in byte `+0xe4` | C |
| `0x7000efe970` | clears byte `+0xe1` and resets container `+0xc0` | I |
| `0x7000efe9bc` | vtable slot 11: returns 1 when the byte at `+0xe0` is zero | I |
| `0x7000efe9cc` | vtable slot 24: returns 1 when the byte at `+0x48` is zero | I |
| `0x7000efe9dc` | looks up a team then builds stat rows via `f_7000160824` | I |
| `0x7000efebc8` | compares record pairs at `+0x118`/`+0x1e0` and `+0x12c`/`+0x1f4` | I |
| `0x7000efec9c` | vtable slot 17 thunk: this`-0x98` then tail-calls `f_7000efebc8` | I |
| `0x7000efeca4` | dispatches on state `+0x104` == 9 calling `f_7000160824` | I |
| `0x7000efef04` | vtable slot 4: returns the "`QUICKSHIFT`" name string at `+0xd3d` | C |
| `0x7000efef10` | vtable slot 10: fills a 3-word {name,0,id} result from `+0x530` and the `+0x718` name`+0x10` | I |
| `0x7000efef34` | compares two records by byte `+0x10` and qword +0 | I |
| `0x7000efef6c` | vtable slot 1 teardown for `0x70021dc5e8`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000efef90` | small-object trampoline, slot 2: rebuilds the object from `+0x10`/`+0x20` and indirect-jumps | I |
| `0x7000efefb0` | one-line forwarder to the `"HEADLINE_LOGO_TAB"` control setup `f_7000efefc0` | C |
| `0x7000efefc0` | fills the headline panel keys ("`SERIES_HEADER`", "`MLB_RECORD`", "`HEADLINE_TEXT`") and tail-cal... | C |
| `0x7000eff50c` | vtable slot 8: calls the pre-game-show builder `f_7000eff530` (formats "%d-%d (%s in %s)") | C |
| `0x7000eff530` | builds the pre-game show tab labels ("`Pitchers`", "`Batters`", "`Games`", "`Usage`", "`Date`") | C |

</details>
<details>
<summary><code>0x7000f00000</code> to <code>0x7000f3ffff</code> · 891 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000f0053c` | constructor: sets vtables at +0 and `+0x110` | I |
| `0x7000f00604` | constructor body zeroing `+0xe4`..`+0x11a` and building lists | I |
| `0x7000f00b90` | pre-game-show destructor: rebinds the vtables at `+0x0`/`+0x98`, releases members, tail-calls f_70007... | C |
| `0x7000f00f64` | vtable slot 0 thunk: this`-0x98` then the pre-game-show destructor `f_7000f00b90` | I |
| `0x7000f00f6c` | deleting destructor calling `f_7000f00b90` then free | C |
| `0x7000f00f90` | secondary deleting destructor on this`-0x98` then free | C |
| `0x7000f00fb8` | vtable slot 6: prints "`PreGameShow activated`" with puts | C |
| `0x7000f00fc4` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021dc610` slot 7) | I |
| `0x7000f00fc8` | sets the state word at `+0xe4` to 2 and returns 0 | I |
| `0x7000f00fd8` | sets the state word at `+0xe4` to 3 and returns 0 | I |
| `0x7000f00fe8` | formats the Last percent-d Games line by state `+0xf8` | C |
| `0x7000f010e8` | clears `+0xfc` when state-1 is at most 2 | I |
| `0x7000f01104` | checks masked field `+0x26` equals `0x13` then parses | I |
| `0x7000f01154` | stores an atoi argument at `+0xf8` | C |
| `0x7000f011a0` | sets the state word at `+0xe4` to 3, clears `+0xf8` and returns 0 | I |
| `0x7000f011b4` | stores an atoi argument at `+0x100` after clearing `+0xfc` | C |
| `0x7000f01200` | resets the container at `+0x110` via `f_7000898620` | I |
| `0x7000f01220` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021dc610` slot 11) | I |
| `0x7000f01224` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021dc688` slot 4) | I |
| `0x7000f01228` | reads the flag at `+0x680` then queries `f_700066c704` and `f_700066c6bc` | I |
| `0x7000f013cc` | initialises panel state and formats Series Tied percent-d-percent-d | C |
| `0x7000f01434` | formats the series line ("`Game 1 of %d`" / "`Series Tied %d-%d`") into the caller's buffer | C |
| `0x7000f01560` | builds the roster/transaction line "`#%d MLB,`" and appends the level text ("between AA/AAA") | C |
| `0x7000f02460` | builds the season result text "`Defeated %s (%d-%d)`" and handles the "Season hasn't started" case | C |
| `0x7000f02d10` | clears stat arrays and formats Last percent-d Appearances | C |
| `0x7000f02fa0` | virtual update reading `+0x7d8`, `+0xb70` and layout `+0x20` | I |
| `0x7000f03148` | vtable slot 24 thunk: this`-0x98`, calls `f_7000f02fa0` and returns 0 | I |
| `0x7000f03164` | builds the batting line with strcat/strrchr ("2B,", "3B,") from the `+0x4` stat bits | C |
| `0x7000f03400` | builds the player summary block ("`ETA: %d`", "`Prospect Ranks: #%d MLB`", "... | C |
| `0x7000f03de8` | builds the pitcher appearance summary and its grade words ("`elite`", "`strong`", "`moderate`", "... | C |
| `0x7000f04ef0` | builds the batter split summary ("`against LHP`", "`against RHP`", "`with RISP`") into the `+0x208`... | C |
| `0x7000f06730` | formats a "`%d-%d`" record line into the buffer at `x2+0x528` and returns 1 | C |
| `0x7000f068d0` | builds a stats text block from `f_7000def868` and references the assert text "... | C |
| `0x7000f06c80` | allocates a `0x2a30`-byte array and fills it via `f_7000f09120` | C |
| `0x7000f06eb0` | switches on `x1` (0..3) building 16-byte entries | I |
| `0x7000f07450` | switches on `x1` filling entries at `+0x1058` | I |
| `0x7000f07678` | builds the batter scouting comment ("`Elite threat, pitch carefully throughout`", "... | C |
| `0x7000f0843c` | picks the pitcher availability comment ("`Rested and available to throw today`", "Has pitched 3 c... | C |
| `0x7000f087d8` | picks the opposing-starter comment ("`Opener, expect 1-2 innings before passing to the bullpen`",... | C |
| `0x7000f08f2c` | returns whether the `+0x120` record first int is non-zero | I |
| `0x7000f08f54` | vtable slot 4: returns the "`PreGameShow`" name string at `+0xe4e` | C |
| `0x7000f08f60` | vtable slot 10: fills {name,0,id} from `+0x960` and the `+0x718` name`+0x10`; 3 trap sites | I |
| `0x7000f08f90` | reallocates a buffer with operator new[], memset and free | C |
| `0x7000f090d8` | vtable slot 1 teardown for `0x70021dc7b8`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000f090fc` | small-object trampoline, slot 2 (2 traps): rebuilds the object from `+0x10`/`+0x20` and indirect-jumps | I |
| `0x7000f09120` | deep-copies a record: strcpy strings and operator new[] | C |
| `0x7000f099d0` | one-line forwarder to the `"CURRENT_TEAM_AWAY_SCORE_HL"` control setup `f_7000f099e0` | C |
| `0x7000f099e0` | fills the scoreboard keys ("`CURRENT_TEAM_HOME_SCORE`", "`NEXT_TEAM_AWAY_SCORE`", the `_HL` variant... | C |
| `0x7000f09ffc` | builds the scores/leaders labels ("`SCORES`", "`ASG VOTE`", "`NL LEADERS`") and the MLB attributi... | C |
| `0x7000f0ae48` | constructor zeroing six flags and setting vtable from `+0x1f0` | I |
| `0x7000f0aeb0` | destructor clearing members then freeing the object | C |
| `0x7000f0b05c` | stops sound ids `0x236`, `0x235` and `0x5e` | I |
| `0x7000f0b138` | deleting destructor calling `f_7000f0aeb0` then free | C |
| `0x7000f0b160` | builds coloured chat lines ("`^c23^`", "`^c45^`", "`^c20^`") for the "OnlineChatView", using oper... | C |
| `0x7000f0b9b0` | bounds-checks an atoi argument below 3 then `f_7000898620` | C |
| `0x7000f0baf0` | advances counter `+0x80`, clamps `+0x88`, sets flag `+0xb6` | I |
| `0x7000f0bb2c` | increments `+0x84` and clamps it to the limit at `+0x10` | I |
| `0x7000f0bb54` | increments `+0x8c` and clamps to the count at `+0xc50` | I |
| `0x7000f0bb8c` | increments `+0x90` and clamps to the count at `+0x468` | I |
| `0x7000f0bbc0` | advances index `+0x88` into the `0x120`-stride array at `+0x18` | I |
| `0x7000f0bc00` | three-state machine on `+0xdc`, ends in state 1 | I |
| `0x7000f0bc94` | increments `+0xa8` against the table at `+0x78` | I |
| `0x7000f0bcc4` | increments `+0x94` and sets flag `+0xb7` | I |
| `0x7000f0bcf8` | increments `+0x98` and clamps it to `+0x20` | I |
| `0x7000f0bd20` | increments `+0x9c` and sets flag `+0xb8` | I |
| `0x7000f0bd54` | increments `+0xa0` and clamps it to `+0x30` | I |
| `0x7000f0bd7c` | moves the "`Modifiable_Scroll_Text`" child's "`Current_Text`" into "`Next_Text`" | C |
| `0x7000f0be34` | same scroll swap for the "`Headline_Scroll_Text`" child ("`Current_Text`" to "`Next_Text`") | C |
| `0x7000f0befc` | atoi argument handled against state `+0xe4` == 2 | C |
| `0x7000f0bf4c` | resets indices and calls `f_7000f0c5f0` | I |
| `0x7000f0bfa4` | returns constant 0 | I |
| `0x7000f0bfac` | registers sound ids `0x236` and `0x235` then tail `f_700089d4e0` | I |
| `0x7000f0c0bc` | fires "`ACT_HEADLINE_SCROLLING_TEXT`"/"`ACT_ON_SCROLLING_TEXT`" from the `+0xb4` flag and the `+0xd8`... | C |
| `0x7000f0c108` | drives the headline/score/standings carousel actions ("`ACT_PLAY_HEADLINES_TO_SCORES`", "... | C |
| `0x7000f0c4a4` | fires "`ACT_PLAY_SCORES_TO_STANDINGS`" when `+0x20` is set, else calls `f_7000899ae4` with -1.0f | C |
| `0x7000f0c4d4` | fires "`ACT_STANDINGS_TO_LEADERS`" when `+0x30` is set, else calls `f_7000899ae4` with -1.0f | C |
| `0x7000f0c504` | selects the "`ACT_LEADERS_TO_MODIFIABLE`" transition from the `+0xdc` state and stores a value at +... | C |
| `0x7000f0c57c` | state test on `+0xdc` consulting `+0x40` and `+0x60` | I |
| `0x7000f0c5f0` | large panel build copying records from `+0xc40` | C |
| `0x7000f0cf6c` | formats the "`%s EST`" start-time label with sprintf/strlen into the widget text | C |
| `0x7000f0d160` | builds the pitcher record line "W: %s (%d-%d) L: %s (%d-%d)" plus "`, HR (%d)`" | C |
| `0x7000f0d6c0` | rebuilds a `0x120`-stride string array with new[], strcpy, free | C |
| `0x7000f0ddb0` | builds the standings projection rows ("`STANDINGS`", "`PROJ. FINISH`", "`+%2.1f`") with operator... | C |
| `0x7000f0e5d0` | allocates records and fills them via `f_7000f106d0` | C |
| `0x7000f0e750` | builds the projected leaders table ("`AL P WAR`", "`NL Wins`", "`PROJ. LEADERS`") formatting with... | C |
| `0x7000f0f260` | allocates records and fills them via `f_7000f10814` | C |
| `0x7000f0f3c0` | allocates and fills a ranked-list row text ("%s%d. %s%s %s (%s)") with strcpy | C |
| `0x7000f0fa80` | memset then builds text entry list via `f_700047f10c` | I |
| `0x7000f0fc90` | compares pair at `+0x0`/`+0x4`, grows `0x100`-stride string buffer | I |
| `0x7000f101dc` | clears byte `+0xc4` then counts list entries at `+0xda8` | I |
| `0x7000f10294` | guards on pointer `+0x8` then virtual-dispatches through vtable | I |
| `0x7000f1042c` | dispatches on the presentation id and fires "`ACT_PAUSED_EOI_OFF`"/"`ACT_PAUSED_EOI_ON`" for "... | C |
| `0x7000f10688` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021dc7e0` slot 5) | I |
| `0x7000f1068c` | empty virtual method, 5 lines: prologue and return only (vtable `0x70021dc7e0` slot 4) | I |
| `0x7000f10690` | vtable slot 1 teardown for `0x70021dc840`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000f106b4` | small-object trampoline, slot 2: rebuilds the object from `+0x10`/`+0x20` and indirect-jumps | I |
| `0x7000f106d0` | copies two C strings into fields `+0x0` and `+0x10` | I |
| `0x7000f10814` | copies strings then runs long update using state `+0x398` | I |
| `0x7000f10968` | opens the "`BullpenActionBox`" prompt that leads to "`ACT_BullpenExitToGame`" | C |
| `0x7000f11098` | builds the bullpen table ("`Bullpen_Table`", "`OpponentBullpen`") and parses an index with atoi | C |
| `0x7000f11814` | getter: returns the 32-bit field at `+0x398` | I |
| `0x7000f1181c` | returns constant 0 | I |
| `0x7000f11824` | tests three predicates then builds substitution prompts | C |
| `0x7000f119ec` | tests for the "`Bullpen_Table`" child at `+0x4b8` and returns 0/1 | C |
| `0x7000f11ad4` | calls `f_7000d9b550` when flag `+0x39c` set, then sets `+0x23` | I |
| `0x7000f11b0c` | gates on flags `+0x134`, `+0x131`, `+0x132` then updates view | I |
| `0x7000f11d5c` | toggles the `+0x108` `Starters`/`Relievers` flag ("`Starters`", "`Relievers`") and refreshes the list | C |
| `0x7000f11ed0` | atoi argument then applies to state via `f_7000f34654` | I |
| `0x7000f11fd4` | sets flag `+0x110` when mode `+0x50` equals 3 | I |
| `0x7000f12014` | returns constant 0 | I |
| `0x7000f1201c` | returns early unless the `+0x104` flag is set, then runs the "`ACT_BullpenExitToGame`" path on the... | C |
| `0x7000f12248` | queries state with value `+0x128`, returns boolean | I |
| `0x7000f122c8` | parses int then returns boolean query result | I |
| `0x7000f12314` | picks entry `+0x248` or `+0x158` by flag `+0x108` | I |
| `0x7000f12338` | parses int then calls boolean query `f_7000d19fd0` | I |
| `0x7000f12388` | indexes array at `+0x360` by atoi value, returns handle | I |
| `0x7000f12488` | returns 0 early when `f_70008e04b0` non-null | I |
| `0x7000f124ec` | sets byte `+0x2d` on manager from `f_7000d81dd8` | I |
| `0x7000f1250c` | compares current id with `+0x128` then calls `f_7000d47d14` | I |
| `0x7000f12554` | getter: returns the byte at `+0x113` | I |
| `0x7000f1255c` | getter: returns the byte at `+0x119` | I |
| `0x7000f12564` | parses int then returns inverted flag `+0x154` | I |
| `0x7000f125c0` | returns 1 when the 32-bit field at `+0x154` is zero (value inverted, then bit-tested) | I |
| `0x7000f125d0` | fills entry at `+0x628`/`+0x636` then tails `f_7000df0950` | I |
| `0x7000f12780` | one-line forwarder to the `"BULLPEN_HOT_COLD"` control setup `f_7000f12790` | C |
| `0x7000f12790` | fills the bullpen hot/cold keys ("`SELECTION`", "`PITCHER`", "`SLOT1`", "`WARMTH`") and tail-call... | C |
| `0x7000f12f44` | constructor: stores vtable at `+0x0`, clears `+0x4a8`, allocates | I |
| `0x7000f130f0` | stores the slot at `+0x136` and fires "`ACT_Slot1Out`"/"`ACT_Slot2Out`" (or "`ACT_BullpenExitToGame`") | C |
| `0x7000f13480` | fills the pitching-change action list ("`Warm Up`", "`Stretch and Toss`", "`Cancel`") into the me... | C |
| `0x7000f137c4` | bullpen widget destructor: re-seats the vtables at `+0x0` and `+0x98`, frees members, tail-calls f_70... | I |
| `0x7000f138cc` | vtable slot 0 thunk: this`-0x98` then the bullpen destructor `f_7000f137c4` | I |
| `0x7000f138d4` | destructor: runs `f_7000f137c4` then frees this | I |
| `0x7000f138f8` | destructor: this`-0x98` cleanup then free | I |
| `0x7000f13920` | vtable slot 8: calls `f_7000f13944`, the builder of the "Suggested (Warm)" list | C |
| `0x7000f13944` | builds the bullpen action rows ("`BullpenActionBox`", "`Suggested (Warm)`", "`^c%d^`" colour codes) | C |
| `0x7000f14a38` | clamps index `+0xe8` against `+0x10c` then refreshes list | I |
| `0x7000f14b54` | looks up key `0xd06` in table `+0x760`, creating entry | I |
| `0x7000f14bf8` | vtable slot 7: clears the byte at `+0x140` | I |
| `0x7000f14c00` | fires "`ACT_SET_PITCH_TYPES_BP`" unless the `+0x142` flag is already set | C |
| `0x7000f14cb4` | slot 23 twin of the "`ACT_SET_PITCH_TYPES_BP`" guard, reading the byte at `+0xaa` | C |
| `0x7000f14d74` | vtable slot 12: looks up the element at index`+0x7e90` via `f_70008898c4` and calls `f_70008a0ff8` on it | I |
| `0x7000f14e10` | vtable slot 24 twin of `f_7000f14d74`: same `+0x7e90` element lookup, then `f_70008a0ff8` | I |
| `0x7000f14eac` | builds the "`Cancel Scheduled Pitcher`"/"`Continue`" confirmation and the Player Lock warning | C |
| `0x7000f15590` | builds the warm-up / put-in-game confirmation prompts ("... | C |
| `0x7000f16980` | refills the "`Starters`"/"`Relievers`" list from the roster (memset + `f_700184bf70`) and clears +0... | C |
| `0x7000f17060` | refreshes the "`Bullpen_Table`" widget from the `+0x778` roster and re-reads the `+0x6f5` string | C |
| `0x7000f17420` | sets flag `+0xbb` then picks slot by `+0x108` | I |
| `0x7000f17518` | vtable slot 14: picks the pitcher entry from `+0x158`/`+0x248` using the `+0xe8` index and the `+0x108` flag | I |
| `0x7000f1753c` | vtable slot 31 twin: picks from `+0xc0`/`+0x1b0` using the `+0x50` index and the `+0x70` flag | I |
| `0x7000f17560` | when `x1` nonzero builds text via `f_7001843da0`, else 0 | I |
| `0x7000f1763c` | passes pair `+0xfc` to `f_7000d87334`, clears `+0x398` | I |
| `0x7000f176d8` | matches id from `f_7000d1e7b8` then tails `f_70002062c4` | I |
| `0x7000f177d0` | resizes 4-byte-element array using count at `+0x0` | I |
| `0x7000f17914` | selects indexed slot by `+0xe8` and `+0x108` | I |
| `0x7000f17ae8` | fires "`ACT_Slot1Out`"/"`ACT_Slot2Out`" after comparing `+0x788` with the `+0xfc` value | C |
| `0x7000f17bd4` | checks flags `+0x104`/`+0x22` then fills label, tails `f_7000df0950` | I |
| `0x7000f17c4c` | fires "`ACT_BullpenExitToGame`" on the `+0xc0` object when that pointer exists | C |
| `0x7000f17c68` | setter: stores pointer `x2` into the `+0x368` array at index `x1` | I |
| `0x7000f17c74` | vtable slot 4: returns the "`Bullpen`" name string at `+0x548` | C |
| `0x7000f17c80` | vtable slot 10: fills a 3-word {name,0,id} result from `+0x2b8` and the `+0x718` name`+0x10` | I |
| `0x7000f17ca4` | vtable slot 13 getter: returns the 32-bit field at `+0x128` | I |
| `0x7000f17cac` | vtable slot 32 getter: returns the 32-bit field at `+0x90` | I |
| `0x7000f17cb4` | vtable slot 1 destructor for `0x70021dcda8`: tail-calls free | C |
| `0x7000f17cb8` | vtable slot 2 of `0x70021dcda8`: bounds-checks `x3` against `+0x18`, then `f_700089b3c0` with stride `0x18` | I |
| `0x7000f17d44` | vtable slot 3 of `0x70021dcda8`: null/bounds-guarded indirect dispatch through `x1+0xc0` | I |
| `0x7000f17d94` | vtable slot 4 of `0x70021dcda8` getter: returns the 64-bit member at `+0x18` | I |
| `0x7000f17d9c` | vtable slot 5 of `0x70021dcda8`: returns the constant 1 | I |
| `0x7000f17da4` | vtable slot 1 teardown for `0x70021dcde8`: `f_700088feb8` then tail `f_70008b8530` | I |
| `0x7000f17dc8` | small-object trampoline, slot 2: rebuilds the object from `+0x10`/`+0x20` and indirect-jumps | I |
| `0x7000f17de4` | vtable slot 1 destructor for `0x70021dce10`: tail-calls free | C |
| `0x7000f17de8` | small-object trampoline, slot 2 with 3 trap sites: rebuilds the object and indirect-jumps | I |
| `0x7000f17e10` | one-line forwarder to the `"BEST_DUEUP_PLAYER"` control setup `f_7000f17e20` | C |
| `0x7000f17e20` | fills the due-up batter keys ("`PLAYER_AB_STAT`", "`BATTER_INDEX`", "`TODAYS_RESULTS`") and clear... | C |
| `0x7000f17f04` | adds several entries via `f_7000df0e34`/df0aa0/df0dd4 calls | I |
| `0x7000f1817c` | walks list at `+0x10` into two output counters | I |
| `0x7000f18320` | resets many fields then fills rows via `f_70001fffc0` | I |
| `0x7000f183a4` | empty function, 5 lines: prologue and return only; called by `f_7000f1dae4` | I |
| `0x7000f183a8` | builds a batter line ending in "`%d RBI`" from the player record at `+0x30` | C |
| `0x7000f18720` | builds a " - %s, %s" player line (callers pass "IP %s H %d SO %d BB %d ER %d") and logs it | C |
| `0x7000f18d2c` | picks the plate-appearance heading ("`First Plate Appearance:`", "`Two Plate Appearances:`") from... | C |
| `0x7000f19094` | tests count `+0x344` then rebuilds rows via `f_70002059d0` | I |
| `0x7000f19140` | assembles the multi-line batter summary from `f_7000f18d2c` and `f_7000f183a8` | C |
| `0x7000f193ec` | walks `+0x348` list formatting `%s`(E%d) labels | C |
| `0x7000f19538` | stores element i of `0x110`-stride array at `+0x10` into *`x1` | I |
| `0x7000f19550` | initialises fields `+0x1c4`..`+0x210` then starts float step | I |
| `0x7000f19754` | returns `+0x1c8` or `+0x1c8`+2 by flag `+0x39d` | I |
| `0x7000f19778` | creates `ClosedCaption` element under manager | C |
| `0x7000f19800` | toggles int flag at `+0x1cc` | I |
| `0x7000f19818` | toggles flag `+0x1cc` then tails `f_7000f19850` | I |
| `0x7000f19830` | getter: returns the 32-bit field at `+0x1cc` (body holds 2 trap sites) | I |
| `0x7000f19840` | one-line forwarder to the `"NUM_FIELD_RESULTS"` control setup `f_7000f19850` | C |
| `0x7000f19850` | fills the result-tab keys ("`MODE`", "`CURRENT_TAB`", "`INNING`", "`RESULT`") from the `+0x398`/+0x... | C |
| `0x7000f19aec` | vtable slot 8: calls the RTTSSummary row builder `f_7000f19b10` | C |
| `0x7000f19b10` | builds the "RTTSSummary" rows with "`%d RBI`" totals; 3 indirect calls, 287 elided ops | C |
| `0x7000f19fdc` | zeroes `0x12c` bytes at `+0x98` after base construct | I |
| `0x7000f1a0a0` | looks up the help text "`HLP_%d`" and writes it into the widget, logging with `f_7000000f10` | C |
| `0x7000f1a550` | builds a highlight label with "`HL_%d`": memsets the struct then runs the `f_700088e520` / `f_700089`... | C |
| `0x7000f1a958` | queries score then calls `f_700047af10` (`"%d-%d"`) | C |
| `0x7000f1a994` | looks up the "`ACT_SR_EXIT`" action and, if it is present, plays it with `x2` = `0xff` | C |
| `0x7000f1a9d4` | dispatches RTTS table or `PlayerCard` view by argument count | C |
| `0x7000f1aa98` | constructs view storing vtable from `+0xf68`, calls `f_70004375c0` | I |
| `0x7000f1aae4` | RTTS Scouting Report slot 6: reads field `+0xac` of the table at `+0x728` and tails `f_7000f26054` | C |
| `0x7000f1ab14` | 4-byte trampoline: passes its arguments unchanged to `f_70007df4d0` | I |
| `0x7000f1ab18` | resolves the "`RTTS_SR_Table`" resource and builds it through `f_700047ac0c` / `f_700089de28` | C |
| `0x7000f1abbc` | destructor: `f_70007e10f0` then free | I |
| `0x7000f1abe0` | slot 4 name getter: returns `x0 + 0xa42`, the "`RTTSSummary`" panel caption | C |
| `0x7000f1abec` | slot 10 accessor: writes a string pointer from `+0x718+0x10` and the object at `+0x398` into the `x8` r... | I |
| `0x7000f1ac10` | destructor: `f_70007e10f0` then free | I |
| `0x7000f1ac34` | slot 4 name getter: returns `x0 + 0x87d`, the "`RTTS Scouting Report`" panel caption | C |
| `0x7000f1ac40` | slot 10 accessor: returns the string at `+0x718+0x10` with the object at `+0x3a0` through `x8` | I |
| `0x7000f1ac64` | vtable `0x70021dcfe0` slot 1: frees the object | C |
| `0x7000f1ac68` | ordered-container comparator: compares the double key at `+0x18` with `x3` and tails `f_700089b3c0` whe... | I |
| `0x7000f1acf4` | container visitor: bails on null `x1`, out-of-order key or missing `+0xc0`, else tail-dispatches thro... | I |
| `0x7000f1ad44` | getter: returns the 64-bit field at `+0x18` | I |
| `0x7000f1ad4c` | constant predicate: always returns 1 for this container slot | I |
| `0x7000f1ad54` | slot 1 of `0x70021dd020`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f1ad78` | virtual thunk: adjusts this to (`x0` + `x9`>>1) and dispatches through the vtable slot held in `x4` | I |
| `0x7000f1ad94` | vtable `0x70021dd048` slot 1: frees the object | C |
| `0x7000f1ad98` | second comparator copy: double key at `+0x18` vs `x3`, then tails `f_700089b3c0` with the payload at `+0x10` | I |
| `0x7000f1ae24` | second visitor copy: null / key-order / `+0xc0` guards, then tail-dispatch through `x1` | I |
| `0x7000f1ae74` | getter on the second container: returns the 64-bit field at `+0x18` | I |
| `0x7000f1ae7c` | constant predicate on the second container: always returns 1 | I |
| `0x7000f1ae84` | slot 1 of `0x70021dd088`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f1aea8` | thunk: this-adjust to (`x0` + `x9`>>1) and indirect dispatch through `x4`; 3 unreachable trap sites | I |
| `0x7000f1aed0` | 16-byte trampoline forwarding to the big label builder `f_7000f1aee0` | I |
| `0x7000f1aee0` | lays out the `CONTACT_TITLE_STR` / `PITCH_COUNT` / `BULLPEN` label quads in the `+0xb50` block, the... | C |
| `0x7000f1b7ec` | clears byte `+0xd9` and pointers at `+0x60`..`+0x80` | I |
| `0x7000f1b888` | returns two subobject pointers, tails `f_7000dc8610` | I |
| `0x7000f1b8e4` | thunk: subtracts 8 from this and forwards to `f_7000f1b888` | I |
| `0x7000f1b8ec` | destructor: `f_7000f1b888` then free | I |
| `0x7000f1b910` | destructor: this`-0x8` cleanup then free | I |
| `0x7000f1b938` | fills the batting-breakdown panel (`BATTING BREAKDOWN` / `SWING` / `1 Pitch` / `SOLO HOME RUN` ro... | C |
| `0x7000f1cc94` | `OnlineChatView` slot 2: allocates the caption children and fills the `ClosedCaption` line list | C |
| `0x7000f1d678` | halves signed field `+0x20` and adds one | I |
| `0x7000f1d694` | constant return: always 1 | I |
| `0x7000f1d69c` | getter: returns the 32-bit field at `+0x208` | I |
| `0x7000f1d6a4` | atoi argument stored at `+0x210` | I |
| `0x7000f1d6ec` | atoi argument stored at `+0x208` | I |
| `0x7000f1d738` | looks up row then stores count at `+0x20c` | I |
| `0x7000f1d7a4` | forwards current id to `f_7000f458a0` when `+0x368` set | I |
| `0x7000f1d7dc` | forwards current id to `f_7000f45990` when `+0x368` set | I |
| `0x7000f1d814` | resolves object then returns index capped at 5 | I |
| `0x7000f1d8b0` | looks up key then maps result via `f_70006e19e0`, else 8 | I |
| `0x7000f1d990` | same lookup via `f_700181cac4`, maps to value or 8 | I |
| `0x7000f1da64` | atoi argument stored at `+0x220` | I |
| `0x7000f1dab0` | calls Target handler `f_7000f1e410` and returns 0 | C |
| `0x7000f1dac8` | sets the `+0xc4` state word to 2 and returns 0 | I |
| `0x7000f1dad8` | clears the `+0xc4` state word and returns 0 | I |
| `0x7000f1dae4` | destructor: releases pitcher quirks then frees | C |
| `0x7000f1dccc` | compares the module name at `+0x38` against debug command strings (`GetInningsPitched`,... | C |
| `0x7000f1de1c` | per-frame update (slot 6): advances the headline scrolling text and interactive prompt, then writ... | I |
| `0x7000f1e1d8` | clears bit 3 of the `+0x4e0` flags on the object at `+0x38` when the global byte at `+0xa34` is set | I |
| `0x7000f1e218` | handles key codes `0x13f`/`0x47`, moves focus by 0.5 | C |
| `0x7000f1e290` | resolves player at `+0x530` then tails `f_7000f564b4` | I |
| `0x7000f1e32c` | `ACT_EXIT` predicate: compares the float at `+0xc8` with the `+0xa48` threshold and returns 1/0 for the... | C |
| `0x7000f1e410` | resolves the "`Target`" name for the object at `+0x60` and calls `f_7000dc8bf8` only when the `+0xc4` s... | C |
| `0x7000f1e560` | returns 0 while `+0xc0` is set; otherwise starts the pitcher/batter bars out animation via `f_7000f5`... | C |
| `0x7000f1e644` | checks input `0x5b` then triggers `ACT_PITCHER_BATTER_BARS_OUT` | C |
| `0x7000f1e6ac` | checks input `0x5b` and returns bars-hidden flag | C |
| `0x7000f1e710` | two-level getter: returns the byte at `+0x10` of the object pointed to by `+0x70` | I |
| `0x7000f1e71c` | sets widget `+0x10` off via `f_7000898620`/`f_700089c720` | I |
| `0x7000f1e780` | when `x1` and `+0x20` are set, walks `+0x798` to an object and dispatches its vtable, wrapped in f_7000... | I |
| `0x7000f1e800` | skips when `+0x220`==1, else needs `+0x20` and uses `0x790` | I |
| `0x7000f1e878` | input handler: gates on the `+0xbd8` byte, then drives `f_700108dd14` / `f_7000f564ac` and returns 1 on... | I |
| `0x7000f1e988` | stores boolean argument at byte `+0x408` | I |
| `0x7000f1e99c` | returns boolean argument unchanged | I |
| `0x7000f1e9a4` | forwards subobject `+0x88` to action handler `f_7000f0c108` | C |
| `0x7000f1e9b4` | if `f_7001824b74`(`0x13`)==6, locks mutex and calls `f_7000a1e2a0` | C |
| `0x7000f1ea14` | slot 6 of vtable `0x70021dd138`: tail-forwards to `f_7000f1e9b4`, the class's `nn::os::UnlockMutex` for... | C |
| `0x7000f1ea18` | when `+0x208`==3 and arg set, calls `f_7000898620`/`f_7000898ac0` | I |
| `0x7000f1eaa0` | when `+0x208`!=3 and `+0x20` set, uses `x11`=`0x790` | I |
| `0x7000f1eb30` | calls `f_7000899ae4` with -1.0f, type 2, field `+0x698`+1 | I |
| `0x7000f1eb60` | calls `f_7000899ae4` type `0x18` on element `+0x50` | I |
| `0x7000f1eb90` | forwards element `+0x48` to `f_7000898990` | I |
| `0x7000f1eba4` | forwards element `+0x58` to `f_7000898990` | I |
| `0x7000f1ebb8` | queries the "`ClosedCaption`" object at `+0x30` for the name at `+0xc1c` and returns 0/1 | C |
| `0x7000f1ec14` | when `+0x98` set, calls `f_7000f482d8`,`f_7000f32490` with `0x64` | I |
| `0x7000f1ec9c` | forwards subobject `+0xa0` to `f_7000f01228` | I |
| `0x7000f1ecac` | calls `f_7000f013cc` then clears element `+0x58` | I |
| `0x7000f1ed00` | forwards `+0xb0` to `f_7000efe970` or virtual slot `0x58` | I |
| `0x7000f1ed10` | thunk: if the object at `+0xb0` is non-null, dispatches through its vtable slot `+0x58` | I |
| `0x7000f1ed28` | returns whether byte `+0xe4` of object `+0xb0` is set | I |
| `0x7000f1ed48` | clears byte `+0xe4` of object `+0xb0` | I |
| `0x7000f1ed58` | forwards subobject `+0x70` to `f_7000f5107c` | I |
| `0x7000f1ed60` | slot 1 of `0x70021dd198`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f1ed84` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through the slot held in `x4` | I |
| `0x7000f1eda0` | 16-byte trampoline forwarding to `f_7000f1edb0`, which registers the `IS_PLAYING` node | I |
| `0x7000f1edb0` | registers the "`IS_PLAYING`" text node at `+0xc38` (string `+0x952`) and tail-calls `f_7000df0950` | C |
| `0x7000f1ede8` | compares id with `+0xc18+0x1c` then calls `f_7000df0dd4` | I |
| `0x7000f1ee48` | sets vtable from `+0xbb8` and clears `+0x10`/`+0x18` | I |
| `0x7000f1ee94` | teardown: rewires the two subobjects taken from `+0x478` (`+0x10` and `+0x98`) and tail-calls `f_7000dc8610` | I |
| `0x7000f1ef7c` | thunk: subtracts 8 from this and forwards to `f_7000f1ee94` | I |
| `0x7000f1ef84` | destructor: `f_7000f1ee94` then free | I |
| `0x7000f1efa8` | destructor: this`-0x8` cleanup then free | I |
| `0x7000f1efd0` | empty function, 5 lines: prologue and return only; unused slot 13 stub | I |
| `0x7000f1efd4` | empty function, 5 lines: prologue and return only; unused slot 5 stub | I |
| `0x7000f1efd8` | forwards the child object at `+0x10` to `f_7000dc8fa8` | I |
| `0x7000f1efe0` | forwards the child object at `+0x8` to `f_7000dc8fa8` | I |
| `0x7000f1efe8` | slot 12 predicate: negates `f_7000eb0bf4`'s answer for the object at `+0x18`, and returns it | I |
| `0x7000f1f07c` | slot 9 copy of the same predicate: inverts `f_7000eb0bf4` for the `+0x18` object on the `0x70021dd248`... | I |
| `0x7000f1f110` | queries `f_7000d88258`(`0x25`) then sets flag bit 8 in `+0x18` | I |
| `0x7000f1f5d4` | sets flag bit 0x8 at halfword `+0x18` | I |
| `0x7000f1f5e8` | clears flag bit 0x8 at halfword `+0x18` | I |
| `0x7000f1f5fc` | sets flag bit `0x1000` at halfword `+0x18` | I |
| `0x7000f1f610` | clears flag bit `0x1000` at halfword `+0x18` | I |
| `0x7000f1f624` | returns bit 9 of the 16-bit flags at `+0x18` | I |
| `0x7000f1f630` | validates atoi result then stores selector at `+0x520` | I |
| `0x7000f1f764` | triggers `SELECT_RETREAT` when manager `+0xaa0` set | C |
| `0x7000f1f790` | calls `f_7000899ae4` with -1.0f then tails `f_7000f1f110` | I |
| `0x7000f1f7d4` | thunk: subtracts 8 from this and forwards to `f_7000f1f110` | I |
| `0x7000f1f7dc` | checks flag bit 3 in `+0x18` then calls `f_7000f2ba64` | I |
| `0x7000f1f8f0` | empty function, 5 lines: no operations at all (slot 4 stub) | I |
| `0x7000f1f8f4` | empty function, 5 lines: no operations at all (slot 5 stub) | I |
| `0x7000f1f8f8` | returns 1 when either of bits 4-5 (mask `0x30`) is set in the `+0x18` flags | I |
| `0x7000f1f908` | returns 1 when either of bits 6-7 (mask `0xc0`) is set in the `+0x18` flags | I |
| `0x7000f1f918` | saves a debug movie: enforces the one-second minimum, then reports success or the save-error dialog | C |
| `0x7000f1fc80` | empty function, 5 lines: no operations at all (slot 11 stub) | I |
| `0x7000f1fc84` | empty function, 5 lines: no operations at all (slot 3 stub) | I |
| `0x7000f1fc88` | slot 1 of `0x70021dd2c8`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f1fcac` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through the slot held in `x4` | I |
| `0x7000f1fcc8` | slot 1 of `0x70021dd2f0`: frees the object | C |
| `0x7000f1fccc` | thunk: this-adjust to (`x0` + `x9`>>1) and indirect dispatch; 2 unreachable trap sites | I |
| `0x7000f1fcf0` | builds coloured text runs with "`^c%d^`" (snprintf) for the panel, resetting the `+0x98` state first | C |
| `0x7000f202bc` | reads `LD32[f_700181c83c()+0xc]` then calls `f_7000887d88`(1) | I |
| `0x7000f20320` | clears `+0xa4`, reads setting 1, refreshes rows | I |
| `0x7000f203b4` | state machine on `+0x98`: returns 0 while the state is 4, otherwise advances `f_70012e88c0` and retur... | I |
| `0x7000f205ec` | sets the `+0x1c6` byte to 1 and returns 0 | I |
| `0x7000f205fc` | switches on `+0x9c` (2/3) then calls `f_7000894c2c`/`f_70008952f0` | I |
| `0x7000f2077c` | constructs All-Star view, zeroes `0x12f` bytes | I |
| `0x7000f207b8` | allocates the `0x1c8`-byte All-Star exit loading-screen widget and registers its loading screens | C |
| `0x7000f20908` | empty function, 5 lines: no operations; one caller from the flow at `0x7000e2ef50` | I |
| `0x7000f2090c` | empty function, 5 lines: no operations; one caller from the flow at `0x7000e2eadc` | I |
| `0x7000f20910` | 16-byte trampoline forwarding to `f_7000f20920`, the winner-team-name block | I |
| `0x7000f20920` | lays out the winning team's `TEAM_NAME` / `TEAM_CITY` / `TEAM_RECORD_STR` text nodes at `+0xe0c` | C |
| `0x7000f20bfc` | slot 8 wrapper that calls `f_7000f20c20` to build the All-Star winner line | C |
| `0x7000f20c20` | composes the All-Star result caption, falling back to "`*UNKNOWN*`" when the league or team is unset | C |
| `0x7000f21130` | getter: returns the byte at `+0x1c6` | I |
| `0x7000f21138` | counts the "`DynamicLoadingScreens_IG`" entries via `f_70008e0510` / `f_70008c9788` and compares the... | C |
| `0x7000f2129c` | clears the `+0x98` pointer and the `+0x1c6` byte | I |
| `0x7000f212a8` | destructor: `f_70007e10f0` then free | I |
| `0x7000f212cc` | slot 4 name getter: returns `x0 + 0x496`, the "`LoadingScreens_IG`" screen name | C |
| `0x7000f212d8` | slot 10 accessor: returns the string at `+0x718+0x10` with the object at `+0x4e8` | I |
| `0x7000f212fc` | vtable `0x70021dd410` slot 1: frees the object | C |
| `0x7000f21300` | comparator copy for `0x70021dd410`: double key at `+0x18` vs `x3`, then tails `f_700089b3c0` | I |
| `0x7000f2138c` | visitor copy for `0x70021dd410`: null / order / `+0xc0` guards, then musttail dispatch through `x1` | I |
| `0x7000f213dc` | getter: returns the 64-bit key at `+0x18` on the `0x70021dd410` view | I |
| `0x7000f213e4` | constant predicate: always returns 1 | I |
| `0x7000f213ec` | slot 1 of `0x70021dd450`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f21410` | thunk: this-adjust to (`x0` + `x9`>>1) and indirect dispatch; 1 trap site | I |
| `0x7000f21430` | registers the small-field hit labels (`Field_Small_1B` .. `Field_Small_1Bto2B`) and clears the fl... | C |
| `0x7000f21d84` | getter: returns the 32-bit field at `+0x208` | I |
| `0x7000f21d8c` | constructs view with vtable `+0x2e0`, clears `+0xd8` | I |
| `0x7000f21e24` | constructs the widget by tail-calling `f_70007e10f0` as vtable slot 0 | I |
| `0x7000f21e28` | destructor: `f_7000f21e24` then free | I |
| `0x7000f21e4c` | resets `+0x208` then rebuilds menu, tests id `0x83` | I |
| `0x7000f21ef4` | collects two lists and fills layout, tails `f_7000df0950` | I |
| `0x7000f22028` | slot 7 trampoline forwarding to `f_70007df4d0`; 1 unreachable trap site | I |
| `0x7000f22030` | 16-byte trampoline forwarding to `f_7000f22040`, the career-player stat block | I |
| `0x7000f22040` | fills the career-player row (`CR_PLYR_NAME` / POS / NUM and `CR_PLYR_STAT_VAL`) at `+0x258`, then t... | C |
| `0x7000f22394` | delegates to `PLAYOFF` `STATS` builder | C |
| `0x7000f223b8` | career-player stats page (slot 9): fills the `SEASON` / `SPRING` / `PLAYOFF STATS` table rows | C |
| `0x7000f23034` | slot 4 name getter: returns `x0 + 0xa03`, the "`Career Players Last Game`" caption | C |
| `0x7000f23040` | slot 10 accessor: returns the string at `+0x718+0x10` with the object at `+0x2f0` | I |
| `0x7000f23064` | vtable `0x70021dd510` slot 1: frees the object | C |
| `0x7000f23068` | comparator copy for `0x70021dd510`: double key at `+0x18` vs `x3`, then tails `f_700089b3c0` | I |
| `0x7000f230f4` | visitor copy for `0x70021dd510`: guards, then musttail dispatch through `x1` | I |
| `0x7000f23144` | getter: returns the 64-bit key at `+0x18` on the `0x70021dd510` view | I |
| `0x7000f2314c` | constant predicate: always returns 1 | I |
| `0x7000f23154` | slot 1 of `0x70021dd550`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f23178` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through `x4` | I |
| `0x7000f23194` | builds save and stat text rows after clearing `+0x270` | C |
| `0x7000f231e0` | constructs card view then calls `f_7000f23458` | I |
| `0x7000f23230` | 16-byte trampoline forwarding to `f_7000f23240`, the winning-space tab block | I |
| `0x7000f23240` | registers the winning-space rows (`INNING_STR`, `PITCHER_STR`, `SAVE_STR`, `NOTABLE_PLAYER`) at +... | C |
| `0x7000f23434` | slot 8 of the LS_FinalLineScore widget: builds the line score by calling `f_7000f23458` | C |
| `0x7000f23458` | adds child elements and lays out row list | I |
| `0x7000f238a0` | loops calling snprintf over items from `f_7000ed2780` | I |
| `0x7000f23980` | builds the "`SAVE: %s %s (%d)`" closer line, falling back to "`No Player`" | C |
| `0x7000f23f90` | assembles the save/notables text with "`Save ^n^%s %s`" and the `HOME_NOTABLES` / `ROAD_NOTABLES`... | C |
| `0x7000f247fc` | formats the pitcher line "`IP %s H %d SO %d BB %d ER %d`" into `+0x268` of the widget | C |
| `0x7000f249f0` | clears two output buffers then builds table | I |
| `0x7000f24ba8` | appends the pitcher's earned-run text ("`%d ER,` ") to a buffer using strlen/strcat and `f_7001859b50` | C |
| `0x7000f24d54` | destructor: `f_70007e10f0` then free | I |
| `0x7000f24d78` | slot 4 name getter: returns `x0 + 0xe01`, the "`LS_FinalLineScore`" caption | C |
| `0x7000f24d84` | slot 10 accessor: returns the string at `+0x718+0x10` with the object at `+0x358` | I |
| `0x7000f24da8` | vtable `0x70021dd5f8` slot 1: frees the object | C |
| `0x7000f24dac` | comparator copy for `0x70021dd5f8`: double key at `+0x18` vs `x3`, then tails `f_700089b3c0` | I |
| `0x7000f24e38` | visitor copy for `0x70021dd5f8`: guards, then musttail dispatch through `x1` | I |
| `0x7000f24e88` | getter: returns the 64-bit key at `+0x18` on the `0x70021dd5f8` view | I |
| `0x7000f24e90` | constant predicate: always returns 1 | I |
| `0x7000f24e98` | slot 1 of `0x70021dd638`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f24ebc` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through the slot in `x4` | I |
| `0x7000f24ed8` | constructs derived view with vtable `+0x650`, clears `+0x210` | I |
| `0x7000f24f0c` | thunk: forwards to the widget constructor `f_7000f21e24` as slot 0 | I |
| `0x7000f24f10` | destructor: `f_7000f24f0c` then free | I |
| `0x7000f24f34` | copies byte `+0x32` of the object at `+0x350` into `+0x210` of the widget, zeroing it when absent | I |
| `0x7000f24f84` | slot 7 trampoline forwarding to `f_7000f22028`; 2 unreachable trap sites | I |
| `0x7000f24f90` | 16-byte trampoline forwarding to `f_7000f24fa0`, the combine-day node | I |
| `0x7000f24fa0` | registers the "`COMBINE_DAY`" text node at `+0x498` (string `+0x8ef`) and tail-calls `f_7000df0950` | C |
| `0x7000f24fd8` | slot 8 table builder: brackets the fill with `f_7000df0e34` / `f_7000df0aa0` and copies rows via f_70... | I |
| `0x7000f2508c` | slot 9 sibling of the combine-day builder: same `f_7000df0e34` bracket and `f_7000f22394` fill | I |
| `0x7000f25138` | slot 4 name getter: returns `x0 + 0x7f3`, the "`LS_RttsCombineMode`" caption | C |
| `0x7000f25144` | slot 10 accessor: returns the string at `+0x718+0x10` with the object at `+0x670` | I |
| `0x7000f25168` | returns global at `+0x4a0`, stores it to *`x0` | I |
| `0x7000f25194` | constructs object and registers it in global `+0x4a0` | I |
| `0x7000f251d0` | returns vtable`+0x518+0x10`, clears slot `+0x510` | I |
| `0x7000f251f0` | destructor: `f_7000f251d0` then free | I |
| `0x7000f25220` | jump-table dispatcher on (`x0` - 1) for 0..0xb via the byte table at `+0x9a7`; the default path tails... | I |
| `0x7000f252e0` | handles key codes 0xf/0xd, lazily initialises static | I |
| `0x7000f25550` | forwards the object at `+0x510` to `f_7000db72ac` with the widget itself in `x1` (slot 12 binding) | I |
| `0x7000f25570` | forwards the object at `+0x510` to `f_7000db8dbc` (slot 14 binding) | I |
| `0x7000f25590` | forwards the object at `+0x510` to `f_7000db9df4` (slot 16 binding) | I |
| `0x7000f255b0` | forwards the object at `+0x510` to `f_7000db9fa8` (slot 18 binding) | I |
| `0x7000f255d0` | forwards the object at `+0x510` to `f_7000dba2f4` on the `0x70021dd768` view | I |
| `0x7000f255f0` | forwards the object at `+0x510` to `f_7000dbaa38` (`0x70021dd768` slot 2) | I |
| `0x7000f25610` | forwards the object at `+0x510` to `f_7000db8fa8` on the `0x70021dd788` view | I |
| `0x7000f25630` | forwards the object at `+0x510` to `f_7000dbaa74` (`0x70021dd788` slot 6) | I |
| `0x7000f25650` | forwards the object at `+0x510` to `f_7000dbab5c` (`0x70021dd788` slot 2) | I |
| `0x7000f25670` | forwards the object at `+0x510` to `f_7000dbb464` (`0x70021dd788` slot 4) | I |
| `0x7000f25690` | forwards the object at `+0x510` to `f_7000db96bc` (`0x70021dd788` slot 8) | I |
| `0x7000f256b0` | forwards the object at `+0x510` to `f_7000dbb5f0` (`0x70021dd788` slot 10) | I |
| `0x7000f256d0` | forwards the object at `+0x510` to `f_7000db8c4c` (`0x70021dd788` slot 12) | I |
| `0x7000f256f0` | forwards the object at `+0x4a0` to `f_7000db7360` (slot 13) | I |
| `0x7000f25700` | forwards the object at `+0x4a0` to `f_7000db8e08` (slot 15) | I |
| `0x7000f25710` | forwards the object at `+0x4a0` to `f_7000db9e38` (slot 17) | I |
| `0x7000f25720` | forwards the object at `+0x4a0` to `f_7000dba564` (`0x70021dd768` slot 1) | I |
| `0x7000f25730` | forwards the object at `+0x4a0` to `f_7000db91cc` (`0x70021dd788` slot 1) | I |
| `0x7000f25740` | forwards the object at `+0x4a0` to `f_7000dbaab4` (`0x70021dd788` slot 7) | I |
| `0x7000f25750` | forwards `+0x4a0` to `f_7000dbac6c` with `x1` = (field `+0x24` of the `+0xbf0` object equals 10) | I |
| `0x7000f25780` | forwards the object at `+0x4a0` to `f_7000dbb49c` (`0x70021dd788` slot 5) | I |
| `0x7000f25790` | forwards the object at `+0x4a0` to `f_7000db98f4` (`0x70021dd788` slot 9) | I |
| `0x7000f257a0` | forwards the object at `+0x4a0` to `f_7000dbb628` (`0x70021dd788` slot 11) | I |
| `0x7000f257b0` | forwards the object at `+0x4a0` to `f_7000db8c64` (`0x70021dd788` slot 13) | I |
| `0x7000f257c0` | allocates `0x28` bytes and initialises fields `+0x10`/`+0x20`/`+0x24` | I |
| `0x7000f258e0` | constant return: always 1 | I |
| `0x7000f258e8` | forwards two virtual calls when argument set | I |
| `0x7000f25924` | empty function, 5 lines: no operations (slot 3 stub of the pitch-count widget) | I |
| `0x7000f25928` | slot 4 thunk: dispatches through vtable slot `+0x58` of the object in `x0` | I |
| `0x7000f25934` | initialises the OSD widget: zeroes `+0x28`, stores `f_7000f25a10`'s result into `+0x28`, then dispatche... | I |
| `0x7000f2598c` | maps arg to menu id 1..`0x12`, tails `f_7000f25dc4` | I |
| `0x7000f259f0` | slot 6: calls `f_7000f25a10` then tail-calls the pitch-count OSD formatter `f_7000f25dc4` | C |
| `0x7000f25a10` | large handler reading pair `+0x24` and dispatching actions | I |
| `0x7000f25dc4` | formats and shows "`Pitcher Pitch Count OSD: %d (%d-%d)`" when `f_70000a8c50` and `f_70000ab0a0` both... | C |
| `0x7000f25e7c` | returns menu index `+0x2c` unless flag `+0xc0` set | I |
| `0x7000f25ec0` | returns 1 when the state word at `+0x30` is non-zero | I |
| `0x7000f25ed0` | reads two layout values then calls `f_7000887d88`(1) | I |
| `0x7000f25f3c` | reads counters `+0x788`/`+0x9e0` then calls `f_7000887d88`(2) | I |
| `0x7000f25fc8` | reads counters `+0x788`/`+0x9e0` then calls `f_7000887d88`(2) | I |
| `0x7000f26054` | reads setting `0x15` twice then calls `f_7000887d88`(4) | I |
| `0x7000f260b8` | compares row `+0xc` with arg then calls `f_7000887d88`(4) | I |
| `0x7000f26118` | checks `f_7001824b74`(`0x13`)==6 then calls `f_7000887d88`(5) | I |
| `0x7000f261ec` | queries id 8 twice then forwards float to `f_7000f1e9a4` | I |
| `0x7000f26230` | slot 16: with `x0`'s low bit set, runs a vtable `+0x80` call on the `+0xad0` object, then `f_7000ed2780`... | I |
| `0x7000f26270` | runs a vtable `+0xf8` call on the object at `+0x798`, then tail-calls the "Exit" handler `f_7000ecfd8c` | C |
| `0x7000f26350` | if the object at `+0xac8` exists, forwards the low bit of `x0` to `f_7000f1e99c`; otherwise returns tha... | I |
| `0x7000f26380` | forwards the float at `+0xac8+0xcd0` to `f_7000f1e9a4` when `+0xac8` is non-null | I |
| `0x7000f263b0` | looks up challenge then calls `HideChallenge` | C |
| `0x7000f26400` | forwards the low bit of `x0` to the `ACT_EXIT` handler `f_7000f1e32c` when `+0xac8` is non-null | C |
| `0x7000f26430` | forwards the float at `+0xac8+0xcd0` to the "Target" query `f_7000f1e410` when `+0xac8` exists | C |
| `0x7000f26460` | resolves the object at `+0x128` via `f_7000d1f640`, reads its `+0x10` field, then tail-calls `f_7000ecd940` | I |
| `0x7000f26570` | indexes the `0x790`-byte record array by the byte at `+0x680` and passes bit 13 of `+0x14` to `f_7000ecdb94` | I |
| `0x7000f265c0` | returns the low bit of `x0`; body is only that mask | I |
| `0x7000f265d0` | forwards boolean to object `+0xac8` via `f_7000f1e878` | I |
| `0x7000f265f4` | empty function, 5 lines: no operations; called from `0x70010947cc` | I |
| `0x7000f265f8` | slot 10: after `f_7000dbb838`, sets the widget at `+0x538` to index 3 for element ids `0x43`, `0x47` and... | I |
| `0x7000f26824` | large switch on the pitch result code (`x0` vs `0xe0`, and the `0x71`..`0x94` range) that fills the resul... | C |
| `0x7000f26eb4` | slot 11: after `f_7000dbc008`, hides (`x2` = 0) element ids `0x43`, `0x47` and further ids in the widget... | I |
| `0x7000f27074` | reads setting 2 then calls `f_70008875ec`/`f_7000887ac8` | I |
| `0x7000f27134` | slot 7 reset: calls `f_7000d931e0` with 0 and zeroes the `+0x28` field | I |
| `0x7000f2715c` | returns 1 when the dword at `+0x24` is in 1..4 (value minus one within 3) | I |
| `0x7000f27170` | vtable `0x70021dd888` slot 1: frees the object | C |
| `0x7000f27174` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through the slot in `x4` | I |
| `0x7000f27190` | 16-byte trampoline forwarding to `f_7000f271a0`, the offense-rows block | I |
| `0x7000f271a0` | registers the manager-action rows (`ACTION_STR`, `ACTION_COUNT`, `STRATEGY_STR`) at `+0x628` and ta... | C |
| `0x7000f27308` | constructs list `+0x18`..`+0x34` and tails `f_7000dc8610` | I |
| `0x7000f27360` | teardown: installs the vtable pointer from `+0x540+0x10` and releases the `+0x8` child via `f_7000dc8610` | I |
| `0x7000f273dc` | destructor: `f_7000f27360` then free | I |
| `0x7000f27400` | fills the manager-mode action list ("`Play Ball`", "`Set Batter Action`", "... | C |
| `0x7000f27804` | slot 2: queries `f_7000d88258`(`0x21`) on `+0x8` and, if true, runs the list build through `f_700089b3c0` | I |
| `0x7000f27b50` | sets `+0x10` / `+0x30` to 1, plays the manager-mode exit transition (`f_700133fcc0`) and returns 0 | C |
| `0x7000f27c00` | clears `+0x10`, promotes state 4 to 7, calls `f_7000f29718` | I |
| `0x7000f27cf8` | calls state step `f_7000f28c80` with 0 | I |
| `0x7000f27d14` | calls state step `f_7000f28c80` with 1 | I |
| `0x7000f27d30` | calls state step `f_7000f28c80` with 0 | I |
| `0x7000f27d4c` | reads walkup state then calls `f_700108b500` | C |
| `0x7000f27f08` | handles walkup input then sets mode `+0x50`=3 | I |
| `0x7000f281b0` | stores atoi result at `+0x30`, retries while 1 | I |
| `0x7000f28248` | when state `+0x30` is 5 applies choice via `f_7000f260b8` | I |
| `0x7000f282b4` | queries virtual predicate `+0x148` then falls through | I |
| `0x7000f28328` | empty function, 5 lines: no operations; called from `0x700108c1a0` | I |
| `0x7000f2832c` | rebuilds menu via `f_7000f28400` and applies selection | I |
| `0x7000f28400` | resets `+0x90` and builds rows from lookup tables | I |
| `0x7000f28640` | when the `+0x10` byte is set, runs the "`Exit`" transition (`f_700133fcc0`) then `f_700089d4e0` with `0xff` | C |
| `0x7000f2868c` | sets the `+0x30` state to 7 and runs the same "`Exit`" transition (`f_700133fcc0`, then `f_700089d4e0`... | C |
| `0x7000f286d0` | main update gated by `+0x10`, calls `f_7000f28b3c`/`f_70000c38a0` | I |
| `0x7000f28b0c` | looks up `+0xf10` then forwards to `f_700032a000` | I |
| `0x7000f28b3c` | increments entry 3 of object `+0x660` by one | I |
| `0x7000f28be4` | increments index at `+0x820` when it is not -1 | I |
| `0x7000f28c80` | saves previous state, stores step `+0x80`, tails `f_7000f29534` | I |
| `0x7000f29534` | jump-table dispatch on key code to sub-handlers | I |
| `0x7000f29718` | jump-table dispatch on the `+0x34` state (0..`0x1f`) via the byte table at `+0xb2`; the default tails f... | I |
| `0x7000f297f0` | tests state `+0x30` in range 3..5 | I |
| `0x7000f29804` | when active calls `f_700108b500` then `f_7000f286d0` | C |
| `0x7000f29980` | reads setting `0x15` then builds row via `f_7001849974` | I |
| `0x7000f29b10` | reads setting `0x15` then builds row via `f_700184a010` | I |
| `0x7000f29c00` | reads setting `0x15`==2 then builds row `f_700184a010` | I |
| `0x7000f29dac` | reads entry 1 of `+0x660` and updates it | I |
| `0x7000f29e88` | resolves object then calls `f_70002e2348` and `f_70002ed918` | I |
| `0x7000f29f64` | returns mode field `+0x50` from manager | I |
| `0x7000f29f7c` | empty function, 5 lines: no operations (slot 3 stub of the manager-mode widget) | I |
| `0x7000f29f80` | slot 1 of `0x70021ddb68`: cleanup call `f_700088feb8` then free via `f_70008b8530` | I |
| `0x7000f29fa4` | virtual thunk: this-adjust to (`x0` + `x9`>>1) then dispatch through the slot in `x4` | I |
| `0x7000f29fc0` | libc++ `std::vector` length_error path: reports the error for the `vector` at `+0x4c0`, then calls f_... | C |
| `0x7000f29fd4` | updates view from count `+0x698` and subobject `+0xa0` | I |
| `0x7000f2a018` | zeroes the u32 at `+0x390` and calls `f_7001340400` twice, the second time on `x19-0x268`, to set a dis... | I |
| `0x7000f2a05c` | forwards the child at `+0x310` to `f_7000dc8fa8` (slot 18 of the pause widget) | I |
| `0x7000f2a064` | forwards the child at `+0x8` to `f_7000dc8fa8` (`0x70021de860` slot 8) | I |
| `0x7000f2a06c` | returns global at `+0x630` into out pointer | I |
| `0x7000f2a090` | sets the `+0x3a0` byte to 1 and returns 0 | I |
| `0x7000f2a0a0` | logs "`Pausemenu screen inactive`", then clears `+0x398` when the `+0x310` child and the `+0x39d` flag... | C |
| `0x7000f2a0ec` | advances state `+0x398` from 1 to 2 | I |
| `0x7000f2a108` | sets the `+0x398` int field of the object at `x0` to 1 and returns 0 | I |
| `0x7000f2a118` | clears the `+0x398` int field of the object at `x0` to zero and returns 0 | I |
| `0x7000f2a124` | resolves entry via `f_700088e530` then calls `f_7000f260b8` | I |
| `0x7000f2a260` | calls virtual `+0x68` on object `+0x350`, returns 2 | I |
| `0x7000f2a2c4` | calls virtual `+0x108` on object `+0x6a8`, returns 2 | I |
| `0x7000f2a318` | calls virtual `+0x108` on object `+0x6a8`, returns 2 | I |
| `0x7000f2a36c` | resets `+0x398` then calls `f_7000a2fcf0` when `+0x58` set | I |
| `0x7000f2a3d8` | sets state 5 then calls `f_7000df2bb0` and `f_7000df7b28` | I |
| `0x7000f2a450` | calls virtual `+0x90` then sets byte `+0x5c` | I |
| `0x7000f2a4a4` | sets `+0x690`=5 then calls `f_70000a7660` and `f_7000eb2640` | I |
| `0x7000f2a57c` | strcmps an argument string with "`concede`" and, on a match, writes 2 into the `+0x690` field of th... | C |
| `0x7000f2a648` | when `+0x318` set, calls `f_7000a2fcf0`(0) and `f_70013400e0` | I |
| `0x7000f2a6ac` | stores `0x3e8` at `+0x68c` then handles setting `0x13`==4 | I |
| `0x7000f2a73c` | stores 7 at `+0x68c` after `f_70008a78ac` lookup | I |
| `0x7000f2a770` | returns constant 0 | I |
| `0x7000f2a778` | forwards boolean query to `f_7000f335a0` with 1 | I |
| `0x7000f2a794` | returns 5 when `f_7000ee0104` true, else checks manager | I |
| `0x7000f2a8ac` | checks `+0x69d` then calls `f_7000f32cb4` with `0x20` | C |
| `0x7000f2a8ec` | calls home run handler `f_7000f33780` | C |
| `0x7000f2a904` | returns 1 when setting `0x13` equals 4 | I |
| `0x7000f2a948` | tests an argument string with strstr for "`Menu`" and sets the byte flag at `+0x3a3` when it is found | C |
| `0x7000f2a994` | zeroes the 16-bit field at `+0x3a3` of the object at `x0` and returns 0 | I |
| `0x7000f2a9a4` | tests byte `+0x3a3` and returns inverted flag | I |
| `0x7000f2a9b8` | sets `+0x388`=10, virtual slot `0x80`(9), calls `f_7001091fb4` | C |
| `0x7000f2a9f8` | combines two predicates with setting `0x15` value | I |
| `0x7000f2aa34` | returns predicate result from `f_7000edf038` | I |
| `0x7000f2aa50` | returns whether state `+0xe58` is 0xc or 0xd | I |
| `0x7000f2aa8c` | tests row id `+0xc` equals `0x81`, else relooks up | I |
| `0x7000f2aae4` | returns whether `+0xe58` is 8 and `+0x1100` clear | I |
| `0x7000f2ab28` | returns whether `+0xe58` is 8 and `+0x1100` clear | I |
| `0x7000f2ab70` | returns whether setting `0x13` equals 5 | I |
| `0x7000f2ab94` | returns the byte field at `+0x69d` of the object at `x0` | I |
| `0x7000f2ab9c` | sets state `+0x388` to 6 | I |
| `0x7000f2aba4` | writes 6 into the `+0x388` field of the object at `x0` and returns 0 | I |
| `0x7000f2abb4` | returns constant 0 | I |
| `0x7000f2abbc` | checks state `+0x384` equals 2, sets it to 4, rebuilds list | I |
| `0x7000f2ac1c` | writes 2 into the `+0x388` field of the object at `x0` and returns 0 | I |
| `0x7000f2ac2c` | writes 3 into the `+0x388` field of the object at `x0` and returns 0 | I |
| `0x7000f2ac3c` | mound-visit flow: indexes the player by the `+0x698` int, tests the byte at `+0x124`, then calls the... | C |
| `0x7000f2ad60` | calls `f_7000f34894` then returns 0 | I |
| `0x7000f2ad78` | looks up entry at `+0x998` when `+0x338` set; returns 0 | I |
| `0x7000f2adc4` | sets state `+0x384` to 2 and byte `+0x140` on `+0x338` | I |
| `0x7000f2ade0` | starts bullpen flow: sets `+0x398`/`+0x3a0`, stores state `+0x384` | I |
| `0x7000f2ae40` | queries object `0x15`, clears `+0x50` and `+0x398`, calls `f_70013400e0` | I |
| `0x7000f2aea0` | resolves id from `+0x788` in container `+0xda0`, acts on hit | I |
| `0x7000f2afc4` | validates argument with `f_700088e520` then applies through `f_700089de28` | I |
| `0x7000f2b05c` | virtual call slot `+0x58` on object `+0x6a8`, returns low bit | I |
| `0x7000f2b090` | converts argument with atoi and forwards to `f_7000f30020` | I |
| `0x7000f2b0d0` | calls `f_7000f43dc0` with object `+0x368`, `+0x698` and 3 | I |
| `0x7000f2b0fc` | calls `f_7000f43dc0` with object `+0x368`, `+0x698` and 2 | I |
| `0x7000f2b128` | clears flag `+0x398` and conditionally byte `+0x39c` | I |
| `0x7000f2b140` | resets `+0x398` and drives widget `+0x798` through vtable `+0x78` | I |
| `0x7000f2b1ec` | empty stub returning 0 | H |
| `0x7000f2b1f4` | posts event `0xce` through `f_70005e6b40` | I |
| `0x7000f2b224` | posts event `0xd8` through `f_70005e6b40` | I |
| `0x7000f2b254` | calls `f_7001340450` with 4 | I |
| `0x7000f2b270` | atoi(argument) then `nn::hid::SetSupportedNpadStyleSet` | C |
| `0x7000f2b2a4` | tests bit 7 of `+0x698` against descriptor byte, returns bit 4 | I |
| `0x7000f2b2f0` | empty stub returning 0 | H |
| `0x7000f2b2f8` | returns low bit of `f_7000427f28` | I |
| `0x7000f2b310` | forwards `+0x530` to `f_7000a5f1f8` then `f_7000f1e290` | I |
| `0x7000f2b360` | atoi(argument) then long handler reading `+0xc00` | I |
| `0x7000f2b4d0` | parses the argument with atoi and builds the "`player_complaint.create`" request, copying its str... | C |
| `0x7000f2b7f8` | checks object `+0x128` with `f_7000d1b870`, then `f_7000d1cc04` | I |
| `0x7000f2b848` | reads `+0xfd0`, calls `f_7000a6d050`/`f_7000a6edc0`, tests byte `+0x1b` | I |
| `0x7000f2b8a0` | compares `+0xfd0+0x70` after `f_70008e0510`, returns bool | I |
| `0x7000f2b930` | guards on `+0xfd0`/`+0x70` then calls `f_7000a6d050`, `f_7000d1f898` | I |
| `0x7000f2b994` | tests field `+0x10` of object `+0x778`, returns comparison flag | I |
| `0x7000f2b9bc` | calls `f_700076c6b0` and tests value`-0x9b` below `0x21` | I |
| `0x7000f2b9e0` | double-checks `f_70003e53e0` then returns `f_70003e5598` result | I |
| `0x7000f2ba04` | checks virtual slot `+0x10` equals 3 else returns `f_70000a7360` | I |
| `0x7000f2ba64` | tests mode `+0xc0` equals 3 then calls `f_700108656c`, `f_7001086770` | I |
| `0x7000f2bb00` | resolves object via `f_700177dde0` then calls `f_7001878f48` on `+0x338` | I |
| `0x7000f2bb40` | empty stub returning 0 | H |
| `0x7000f2bb48` | posts event `0xce` through `f_70005e6b40` | I |
| `0x7000f2bb78` | tail-calls `f_7000f48774` on `+0xac8`->`+0x98` when present | I |
| `0x7000f2bb94` | reads word `+0xa4` of object `+0xac8`->`+0xb8` | I |
| `0x7000f2bbb8` | forwards `+0xab0` to `f_7000f29f64` else reads bytes `+0x39c`/`+0x39d` | I |
| `0x7000f2bbd0` | returns the byte field at `+0x39c` of the object at `x0` | I |
| `0x7000f2bbd8` | returns the byte field at `+0x39d` of the object at `x0` | I |
| `0x7000f2bbe0` | stores atoi(argument) nonzero as byte flag `+0x39d` | I |
| `0x7000f2bc30` | returns whether `+0x50` of `f_7000d81dd8`() is nonzero | I |
| `0x7000f2bc50` | compares a role string against "`BATTER`"/"`PITCHER`" and fills the matching player card or next-... | C |
| `0x7000f2be34` | looks up container `+0x998` and compares result with `+0x6b8` | I |
| `0x7000f2be78` | when `+0x330` set, `f_7000d8af28` then `BoxScore` handler `f_70004eb59c` | C |
| `0x7000f2beec` | atoi(argument) indexes table `+0x308` and applies entry | I |
| `0x7000f2bf7c` | sets the `+0x68c` mode to 2, then strcmps the argument against the Move* action names ("`MoveMM`",... | C |
| `0x7000f2c0a8` | stores atoi(argument) into word `+0x68c` | I |
| `0x7000f2c0f4` | resets `+0x398` and calls virtual slot `+0x98` on `+0x5e0` | I |
| `0x7000f2c164` | setter: atoi(argument) stored into word `+0x38c` | I |
| `0x7000f2c1a4` | returns the int at `+0x38c` of the object at `x0` | I |
| `0x7000f2c1ac` | setter: atoi(argument) stored into word `+0x390` | I |
| `0x7000f2c1ec` | returns the int at `+0x390` of the object at `x0` | I |
| `0x7000f2c1f4` | when object id `0x13` returns 4, drives substitution menus | I |
| `0x7000f2c344` | refreshes the help panel: tests the `+0x5a7` flag, then feeds the `+0x6c0` object to the help text se... | C |
| `0x7000f2c3dc` | returns the byte flag at `+0x5a7` of the object at `x0` | I |
| `0x7000f2c3e4` | atoi(argument) then 122 further ops, returns 0 | I |
| `0x7000f2c424` | updates the wind HUD: queries the wind value, subtracts 2 from a float and drives the "`WIND`"/"... | C |
| `0x7000f2c624` | empty stub returning 0 | H |
| `0x7000f2c62c` | empty stub returning 0 | H |
| `0x7000f2c634` | zeroes sixteen qwords `+0x5f8`..`+0x670` then calls snprintf | I |
| `0x7000f2c6f0` | increments counter `+0x1fe0` and builds text via `f_700153b110` | I |
| `0x7000f2c8c0` | returns 0 when the 64-bit field at `+0x1fe0` is -1 (adds 1 and tests for zero), otherwise 1 | I |
| `0x7000f2c8d0` | when `f_70000a7360`, reads record `+0xc00` and calls `f_7000a59138` | I |
| `0x7000f2c9d0` | returns the int at `+0x5c0` of the object at `x0` | I |
| `0x7000f2c9d8` | returns boolean from `f_70000a7f80` | I |
| `0x7000f2c9f0` | posts event `0x2da` with payload 9 through `f_70005e6b40` | I |
| `0x7000f2ca2c` | posts event `0x2da` with payload 10 through `f_70005e6b40` | I |
| `0x7000f2ca68` | returns the int at `+0x5e0` of the object at `x0` | I |
| `0x7000f2ca70` | clamps atoi(argument) to 2 and stores at `+0x5e0` | I |
| `0x7000f2cabc` | looks up id from `+0x6a0` in `+0xda0`, stores field `+0xc` | I |
| `0x7000f2cb30` | looks up entry in `+0xda0` via `f_700181cbdc`, maps to 0 or 8 | I |
| `0x7000f2cc10` | looks up entry in `+0xda0` via `f_700181cac4`, maps to 0 or 8 | I |
| `0x7000f2cce4` | returns whether `f_70008e0510`() is nonzero | I |
| `0x7000f2cd00` | returns byte `+0x2b` of `f_7000ed2780`()->`+0x18` | I |
| `0x7000f2cd34` | branches twice on `f_70000a8230` and returns 0 or 2 | I |
| `0x7000f2cdd0` | empty stub returning 0 | H |
| `0x7000f2cdd8` | virtual call slot `+0x30` on object `+0x1e8`, then re-reads it | I |
| `0x7000f2ce2c` | empty stub returning 0 | H |
| `0x7000f2ce34` | converts `f_70007a9d74`() to int at `+0x5b0`, tests above 2 | I |
| `0x7000f2ce64` | calls `f_7000415ebc` and returns 0 | I |
| `0x7000f2ce80` | pure forwarder: tail-jumps to `f_7000f2ce90` without touching any field | I |
| `0x7000f2ce90` | one-jump wrapper into `f_7000f2cea0`, the `"LINEUP_FROM_TEAM_POS_STR"` table builder | C |
| `0x7000f2cea0` | builds UI-table slot 626: the double constants plus the `SUMMARY_PITCHER`/`DEF_POS`/`WL_RECORD` r... | C |
| `0x7000f2dabc` | constructs subobject at `+0x69c` with `f_70007e0f90` and memset | I |
| `0x7000f2dc8c` | tears down object: frees and calls `f_7000dc8610`/`f_70007e10f0` | I |
| `0x7000f2dd1c` | destructor thunk: rebases `x0` by `-0x98` and tail-jumps to `f_7000f2dc8c` | I |
| `0x7000f2dd24` | destructor thunk: rebases `x0` by `-0xa0` and tail-jumps to `f_7000f2dc8c` | I |
| `0x7000f2dd2c` | destructor thunk: rebases `x0` by `-0x308` and tail-jumps to `f_7000f2dc8c` | I |
| `0x7000f2dd34` | deleting destructor: calls `f_7000f2dc8c` then frees this | I |
| `0x7000f2dd58` | deleting destructor: shifts this by `-0x98`, calls `f_7000f2dc8c`, frees | I |
| `0x7000f2dd80` | deleting destructor: shifts this by `-0xa0`, calls `f_7000f2dc8c`, frees | I |
| `0x7000f2dda8` | deleting destructor: shifts this by `-0x308`, calls `f_7000f2dc8c`, frees | I |
| `0x7000f2ddd0` | pause-menu vtable slot 8: calls `f_7000f2ddf4` to build the "Quick Manage" screen | C |
| `0x7000f2ddf4` | builds the "`Quick Manage`" pause screen: 2403 lines of widget setup with 5 indirect calls, then... | C |
| `0x7000f30020` | large menu update: tests `f_70005398c0` on `0xbbbd` d089 and runs handlers | I |
| `0x7000f30a58` | strncpys the "`Next Appearance`" label (`0xff` bytes) into a stack buffer, then builds the... | C |
| `0x7000f30c20` | reads table `+0x678`, ids `0x9c8`/`0x9cc`, calls `f_7000a5905c` | I |
| `0x7000f30ccc` | large virtual update building menu state via `f_70008c29a8`, `f_700089aae8` | I |
| `0x7000f31d1c` | allocates `0x28`-byte block via `f_70008b84b0`, clears `+0x48`, returns 1 | I |
| `0x7000f31edc` | replay-vault action dispatcher: routes `ACT_REPLAY` / `ACT_DO_REPLAY` / `ACT_DELETE_HDD_FILES` to... | C |
| `0x7000f32460` | posts event `0x2e8` through `f_70005e6b40`, returns 1 | I |
| `0x7000f32490` | stores the argument into the `+0x388` field of `x0`; 14 call sites use it to set the menu mode | I |
| `0x7000f32498` | interface thunk: rebases `x0` by `-0x308` and tail-jumps to `f_7000f30ccc` | I |
| `0x7000f324a0` | clears the `+0x6a8` pointer, then sets up the screen display-name override with handle `0x2e7` and th... | C |
| `0x7000f325e4` | empty function, 5 lines: prologue and return only, called once from `0x7000ecb97c` | I |
| `0x7000f325e8` | interface thunk: rebases `x0` by `-0x308` and tail-jumps to the screen-name-override setup `f_7000f324a0` | C |
| `0x7000f325f0` | slot 16: forwards the `+0x350` pointer to `f_7000f49a04` when it is non-null | I |
| `0x7000f32600` | slot 4 of the `0x70021de860` table: forwards the `+0x48` pointer to `f_7000f49a04` when non-null | I |
| `0x7000f32610` | handles message `0x2e7`, copies text via `f_70008a7d30` | I |
| `0x7000f32688` | when the `+0x5a8` flag is set and the `+0x320` object exists, sends the "`ForcedExit`" action with le... | C |
| `0x7000f32710` | pause-menu activation hook: prints "`Pause Menu activated`", then runs the `SaveUtil` and `BootFlowC`... | C |
| `0x7000f32754` | deactivation hook: prints "`Pause Menu deactivated`", resets the online keyboard state and refres... | C |
| `0x7000f32798` | clears fields `+0x638`..`+0x670` then formats text with snprintf | I |
| `0x7000f327f8` | builds the player-complaint record: reads the `+0x1a0` player id and fills the `player_id` / `uuid`... | C |
| `0x7000f32ad0` | serialises a record: takes the `+0x440` string block, memmove/strlen it into a buffer and dispatche... | I |
| `0x7000f32cb4` | save/simulate confirmation used by 16 callers: picks the "`Do you want to save changes?`" or the... | C |
| `0x7000f335a0` | when object id `0x13` returns 4, drives field-position UI | I |
| `0x7000f33764` | stores the argument into the `+0x68c` field; 15 callers set the pause mode through it | I |
| `0x7000f3376c` | stores the argument into the `+0x698` index and sets the `+0x39c` flag byte | I |
| `0x7000f33780` | builds the at-bat result text ("`single`"/"`double`"/"`triple`"/"`home run`") from the `+0x5d0` buf... | C |
| `0x7000f33cd0` | allocates and strcpy's text, compares entry id `0x214` | I |
| `0x7000f340d8` | copies `+0x128` into `+0x698` and reconfigures widget `+0x310` | I |
| `0x7000f34134` | virtual-call thunk: loads the `+0x360` object and dispatches its vtable entry at `+0x58` | I |
| `0x7000f3414c` | handles `PauseMenu` option via `f_7000f25f3c` and `f_700066cdf0` | C |
| `0x7000f343d4` | shows widget `+0x310` with alpha -1.0 via `f_7000899ae4` | I |
| `0x7000f343f4` | clears the `+0x398` field to zero; called once from `0x70004e1820` | I |
| `0x7000f343fc` | when `+0x69e` clear and `+0x5f0` set, updates widget `+0x310` | I |
| `0x7000f34460` | sends "`ACT_EXIT_ONLINE_SCREEN`" when the `+0x69e` flag and the `+0x5f0` object are both live | C |
| `0x7000f344c0` | sends "`ACT_SWITCH_PITCHER`" to the `+0x310` ui object and stores the return value back into `+0x398` | C |
| `0x7000f34504` | sends "`ACT_MM_BULLPEN`" and copies the argument's low bit into the byte at `+0x104` of the returne... | C |
| `0x7000f34554` | sends "`ACT_MM_PINCH_HIT`" to the `+0x310` ui object and stores the result in `+0x398` | C |
| `0x7000f34598` | sets the `+0x698` index, flags `+0x398` = 1, then resets the `+0x310` ui object through two virtual calls | I |
| `0x7000f34654` | stores argument `x1` into `+0x698` after `f_70000a7360` | I |
| `0x7000f3467c` | game-state gate reading byte `+0x7e92`, returns boolean | I |
| `0x7000f3485c` | destroys object `+0x6a8` via vtable `+0xf0` and clears the slot | I |
| `0x7000f34894` | sets `+0x384` to 1 and runs the mound-visit sequence (`f_7000d47d14`, `f_7000d1cd78`, `f_7000205ff8`) | C |
| `0x7000f34910` | resets `+0x398` and hides widget `+0x310` via `f_7000898620` | I |
| `0x7000f34968` | configures input `0x14` then tail-calls `f_700108710c` | I |
| `0x7000f349e4` | substitutes via object `+0xac8`->`+0x98` when argument is 3 | I |
| `0x7000f34ab0` | bounds-checks the argument minus 1 against 5 and switches (jump table at `+0x2d0`) to the bullpen a... | I |
| `0x7000f34bd0` | marks `+0x39c`, stores `+0x5c0`, tail-calls widget update `f_700089c720` | I |
| `0x7000f34c48` | sets `+0x39c` and updates widget through `f_700089c720` | I |
| `0x7000f34cb8` | looks up the replay-vault entry, logs "Replay Vault could NOT find a valid entry" when missing, a... | C |
| `0x7000f34dc0` | virtual calls slots `+0x78` and `+0x70` then dispatches `[x8+0x80]` | I |
| `0x7000f34e40` | maps currency id up to 0xb through table `+0x2d6`, calls `f_7000f3d960` | C |
| `0x7000f34fe0` | drives object `+0xb30` through `f_7000d6d808` and `f_7000d6d82c` | I |
| `0x7000f350b0` | shows widget `+0x310` with alpha -1.0, sets `+0x398`/`+0x39e` | I |
| `0x7000f350d4` | tests pointer at `+0x58` for null, returns flag | I |
| `0x7000f350ec` | stores the argument byte into the `+0x5a7` flag field; two callers | I |
| `0x7000f350f4` | stores the argument byte into the `+0x5a8` flag field; two callers | I |
| `0x7000f350fc` | sets byte `+0x5a9`, else formats text through `f_700089d4e0` | I |
| `0x7000f35140` | tail-sends the "`ACT_SAVE_GAME`" action to the `+0x310` ui object when it exists | C |
| `0x7000f3515c` | clears `+0x69d` and tail-calls prompt `f_7000f32cb4` with `0x20` | I |
| `0x7000f35168` | compares `+0x818`->`+0x18` with 2 then drives widget `+0x798` | I |
| `0x7000f352f4` | gates on `f_70000a7360` and `f_70000a78f0` then calls `f_70000a7990` | I |
| `0x7000f353cc` | reads id at `+0x6a0` and resolves it via `f_700181c83c` | I |
| `0x7000f35488` | queries `f_700066cdf0` and calls `f_70018450e8` when result null | I |
| `0x7000f354dc` | tests `f_70005398c0` on `0xbbbd` d089 then calls `f_7000f4a5a8` | I |
| `0x7000f355ec` | tests `f_7000ee0104` then virtual slot `+0x78` on `+0xab0` | I |
| `0x7000f35684` | post-game screen: sets `+0x3a3`, formats pitching line via `f_7000f35764` | C |
| `0x7000f35764` | formats the pitcher line "`IP %s H %d SO %d BB %d ER %d`" after incrementing the counter at `+0xa3c` | C |
| `0x7000f35c68` | game-over: tests `f_7000f35d80`, sets `+0x68c`=2, formats text | C |
| `0x7000f35d80` | builds the notables panel: memsets a label buffer, then sets `HOME_NOTABLES` / `ROAD_NOTABLES` te... | C |
| `0x7000f36320` | runs three ui-object resets on the `+0x310` handle, then tail-sends "`ACT_INJURY_SUB`" | C |
| `0x7000f36380` | resolves via `f_7000f25ed0` and stores `+0xa08` field into `+0x68c` | I |
| `0x7000f36418` | drives widget from `+0x5d8` through `f_7000f25ed0` and `+0xad0` | I |
| `0x7000f364c4` | resets the `+0x310` ui object twice, then tail-sends "`ACT_MM_BULLPEN`" | C |
| `0x7000f3650c` | one-line tail call that sends "`ACT_INJURY_SUB`" to the `+0x310` ui object | C |
| `0x7000f36520` | clears `+0x398` and tail-sends "`ACT_Set_DoubleSwitch`" to the `+0x310` ui object | C |
| `0x7000f36538` | slot 19: reads the `+0x5a7` flag, then compares the mode from `f_7001824b74` with 9 and calls f_70004... | I |
| `0x7000f36594` | slot 2 of the `0x70021de818` table: the same mode-9 test, reading its flag byte at `+0x507` instead | I |
| `0x7000f365f0` | posts event `0x2da`, queries `f_70008898c4`, clears `+0x398` | I |
| `0x7000f3667c` | runs `ACT_DEF_POS_EXIT_MENU` action when flag `+0x1fc8` is set | C |
| `0x7000f36900` | dispatches ACT_BullpenExitToGame through `f_7000f1201c` when `+0x1fc8` set | C |
| `0x7000f36a2c` | slot 11: unless `+0x398` == 1, fetches the object at `+0xac0` and touches its `+0x58` field | C |
| `0x7000f36aa0` | `MovieSprite` slot 2: the same `+0xac0` lookup keyed on the `+0x300` state; the body also holds 3 trap... | C |
| `0x7000f36b20` | builds a large struct of stat strings, calls `f_700183e8e0` | I |
| `0x7000f36cd8` | writes `+0x28` of object `+0x6a8` into caller out-param | I |
| `0x7000f36cfc` | picks the trend caption ("`MY PITCHING TRENDS`", "`BATTING BREAKDOWN`") from the record's `+0x1c` v... | C |
| `0x7000f36dc4` | installs fields: stores `x19` at `+0x28` and `+0x8d0+0x10` at +0 | I |
| `0x7000f36dfc` | destructor: resets vtable from `+0x658` and clears `+0x18` | I |
| `0x7000f36e44` | deleting destructor: calls `f_7000f36dfc` then frees this | I |
| `0x7000f36e68` | returns the int at `+0x48` of the object at `x0` | I |
| `0x7000f36e70` | stores atoi(argument) into word `+0x4c` | I |
| `0x7000f36eb8` | stores atoi(argument) into word `+0x48` | I |
| `0x7000f36f04` | when (`+0x48` or 2) equals 2, calls `f_7000f458a0` with widget `+0x778` | I |
| `0x7000f36f70` | for `+0x48` in 1..3 calls `f_7000f45990` after `f_7000d1e7b8` | I |
| `0x7000f36fdc` | slot 24: returns 1 when the `+0x48` state is 4 and exits early when it is 5 | I |
| `0x7000f37070` | returns the address of the "`Pause_Root`" name at `+0xe15` of the object | C |
| `0x7000f3707c` | slot 10: fills a `0x18`-byte output with the `+0x718` string pointer and the pointer from `+0x648` | I |
| `0x7000f370a0` | constant getter: vtable slot 12 returns 11 | I |
| `0x7000f370a8` | returns the address `+0xd60` of the object, its "`eTutorialMoviePlayerClient`" sub-object | C |
| `0x7000f370b4` | constant getter: `MovieSprite` vtable slot 3 returns 11 | I |
| `0x7000f370bc` | returns the `+0xd60` sub-object of `MovieSprite`, its `eTutorialMoviePlayerClient` member | C |
| `0x7000f370c8` | unreachable trap stub, 5 lines with 1 `rt_udf` site and no callers | I |
| `0x7000f370cc` | deleting destructor thunk: tail-calls free on its argument | I |
| `0x7000f370d0` | slot 2: when `+0x18` exceeds `x3`, copies a `0x18`-byte element from `+0x10` and tail-calls `f_700089b3c0` | I |
| `0x7000f3715c` | slot 3: with `x1` non-null and `+0x18` > `x3`, dispatches the callback at `x1+0xc0` over a `0x18`-stride el... | I |
| `0x7000f371ac` | getter: returns the element count at `+0x18` of the container | I |
| `0x7000f371b4` | constant getter: slot 5 returns 1 | I |
| `0x7000f371bc` | slot 1: calls `f_700088feb8` and then tail-calls `f_70008b8530`, the usual init pair | I |
| `0x7000f371e0` | virtual thunk: adds half of `+0x20` to the pointer at `+0x10` and dispatches through the result | I |
| `0x7000f371fc` | slot 1 of the `0x70021deab0` table: the same `f_700088feb8` / `f_70008b8530` init pair | I |
| `0x7000f37220` | virtual thunk of the `0x70021deab0` table: same `+0x10`/`+0x20` adjust and dispatch | I |
| `0x7000f3723c` | deleting destructor thunk for the `0x70021dead8` table: tail-calls free | I |
| `0x7000f37240` | virtual thunk of the `0x70021dead8` table: adjusts `+0x10` by half of `+0x20` and dispatches | I |
| `0x7000f3725c` | allocates `0x20` bytes and fills them with the `+0xaf0+0x10` string, the pointer from `+0x8` and a 16-b... | I |
| `0x7000f372a0` | slot 1: hands its own pointer to `f_7001541118`, the matching deallocator | I |
| `0x7000f372c4` | virtual thunk of the `0x70021deb00` table: dispatches with `+0x8` adjusted by half of `+0x18` | I |
| `0x7000f372e0` | slot 4 equality test: matches `+0x8` and the 16-byte value at `+0x10` of two objects, returns 1 or 0 | I |
| `0x7000f37320` | slot 1 of the `0x70021deb38` table: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000f37344` | virtual thunk of the `0x70021deb38` table: `+0x10`/`+0x20` pointer adjust and dispatch | I |
| `0x7000f37360` | builds the team-select rotation: sprintf of "`TS_P%d_%s_BOT_INIT`"/"`TS_P%d_%s_TOP_INIT`" for... | C |
| `0x7000f3773c` | empty stub returning 0 | H |
| `0x7000f37744` | strcmps an incoming team string against "`AWAY`" and "`HOME`" and returns 1 on a match | C |
| `0x7000f377d8` | resolves the `TS_CONTROLLER_BR`/BL widgets for the current team and sprintf's the "... | C |
| `0x7000f37a4c` | resolves the `TS_CONTROLLER_M%d` widget and sprintf's the mid-inning move labels ("... | C |
| `0x7000f37d20` | calls `f_7001340450` with 4 and returns 0 | I |
| `0x7000f37d3c` | constant getter: returns 1 | I |
| `0x7000f37d44` | atoi(argument), sets `+0xe1` flag, calls `f_7000f38860` | I |
| `0x7000f37ea0` | virtual `+0x198` on `+0x798`, then `f_7001826280` and `f_7000f386b8` | I |
| `0x7000f37f98` | stores atoi(argument) into byte `+0xe0` | I |
| `0x7000f37fd8` | constructor: installs vtable, operator new, sets `+0x128` | I |
| `0x7000f3828c` | compares `+0x150` with `+0x128` after `f_7000d1cd98`, then `f_70007e10f0` | I |
| `0x7000f38424` | `TeamSelectGame` destructor: resets the vtables from `+0x318`, frees the `+0x110` buffer and calls f_70... | C |
| `0x7000f38498` | destructor thunk: rebases `x0` by `-0x98` and tail-jumps to the `0x70021dec50` destructor `f_7000f38424` | I |
| `0x7000f384a0` | deleting destructor: calls `f_7000f38424` then frees this | I |
| `0x7000f384c4` | deleting destructor: shifts this by `-0x98`, calls `f_7000f38424`, frees | I |
| `0x7000f384ec` | empty function, 5 lines: vtable slot 6 of the `0x70021dec50` table is a bare return | I |
| `0x7000f384f0` | slot 7: looks up handle `0x172`, reads the byte at `+0x125` of the `+0x728` object's sub-object and cal... | I |
| `0x7000f38594` | slot 11: dispatches virtual `+0x118` with the int at (global`+0xf28`)`+0x14`, then returns 0 | I |
| `0x7000f385c4` | slot 24 of the `0x70021decc0` table: the same `+0xf28` virtual dispatch, through the vtable at `+0x0` | I |
| `0x7000f385f4` | tests `f_70005398c0`, queries object 0xf, clears byte `+0xe0` | I |
| `0x7000f386b8` | formats text with sprintf and drives `f_70004d28a0` | I |
| `0x7000f387f4` | queries object `0x38` via `f_7001824b74` and compares with argument | I |
| `0x7000f38860` | large controller handler driving `TS_CONTROLLER` slots via `f_70002030d0` | C |
| `0x7000f38d08` | returns the address of the "`TeamSelectGame`" name at `+0x6bb` | C |
| `0x7000f38d14` | slot 10: fills the `0x18`-byte descriptor with the `+0x718` string pointer and the pointer from `+0x330` | I |
| `0x7000f38d38` | deleting destructor thunk for the `0x70021dedf0` table: tail-calls free | I |
| `0x7000f38d3c` | slot 2 of the `0x70021dedf0` table: bounds-checks `+0x18` against `x3` and tail-calls `f_700089b3c0` with... | I |
| `0x7000f38dc8` | slot 3 of the `0x70021dedf0` table: dispatches the `+0xc0` callback of `x1` when the `0x18`-element range... | I |
| `0x7000f38e18` | getter: returns the element count at `+0x18` | I |
| `0x7000f38e20` | constant getter: slot 5 of the `0x70021dedf0` table returns 1 | I |
| `0x7000f38e28` | slot 1 of the `0x70021dee30` table: calls `f_700088feb8` then tail-calls `f_70008b8530` | I |
| `0x7000f38e4c` | virtual thunk of the `0x70021dee30` table: `+0x10`/`+0x20` pointer adjust and dispatch | I |
| `0x7000f38e68` | deleting destructor thunk for the `0x70021dee58` table: tail-calls free | I |
| `0x7000f38e6c` | virtual thunk of the `0x70021dee58` table; the body also holds 2 trap sites | I |
| `0x7000f38e90` | virtual slot 4: strcpy of argument `+0x60` text then `f_7000f34e40` | I |
| `0x7000f39380` | virtual slot 5: resets text via `f_7000f32798`, strcpy, `f_7000f3485c` | I |
| `0x7000f3968c` | empty function, 5 lines: slot 4 of the `0x70021deee8` table is a bare return | I |
| `0x7000f39690` | empty function, 5 lines: slot 5 of the same `0x70021deee8` table, also a bare return | I |
| `0x7000f39694` | deleting destructor thunk for the `0x70021dee80` table: tail-calls free | I |
| `0x7000f39698` | constant getter: slot 10 of the `0x70021dee80` table returns 0 | I |
| `0x7000f396a0` | deleting destructor thunk for the `0x70021deee8` table: tail-calls free | I |
| `0x7000f396a4` | returns 0 from slot 10 of the `0x70021deee8` table; the body has 1 trap site | I |
| `0x7000f396b0` | one-jump wrapper into `f_7000f396c0`, the `"NUM_INF_SHIFTS"` table builder | C |
| `0x7000f396c0` | builds UI-table slot 627: writes the `QUICK_SHIFT` / `CURRENT_SHIFT` option rows into the `+0xbb8`... | C |
| `0x7000f397d8` | vtable slot 8: calls `f_7000f397fc` to build the "Saved Shift (Custom)" list | C |
| `0x7000f397fc` | builds the defensive-positioning list (`At Bat` / `Batting Lineup` / `Custom` / `Shift Duration`)... | C |
| `0x7000f39f10` | saves custom shift via virtual `f_70000c4290` and operator new[] | C |
| `0x7000f3ac20` | scans array `+0x250` while count `+0x248` below 2, calls `f_7000f3f340` | I |
| `0x7000f3ac9c` | indexes `0x14`-byte records by `+0x124` and reads bytes `+0x349`..`+0x34e` | I |
| `0x7000f3ae14` | constructor: installs vtable, memsets, tail-calls `f_7000f3ae9c` | I |
| `0x7000f3ae9c` | resets `+0x120`/`+0x124` and registers buffers via `f_70008b84b0` | I |
| `0x7000f3b4e8` | destructor: resets vtables from `+0xc08` and tears down `+0x258` | I |
| `0x7000f3b58c` | destructor thunk: rebases `x0` by `-0x98` and tail-jumps to `f_7000f3b4e8` | I |
| `0x7000f3b594` | deleting destructor: calls `f_7000f3b4e8` then frees this | I |
| `0x7000f3b5b8` | deleting destructor: shifts this by `-0x98`, calls `f_7000f3b4e8`, frees | I |
| `0x7000f3b5e0` | empty function, 5 lines: slot 6 of the `DefPositioning` table is a bare return | C |
| `0x7000f3b5e4` | empty function, 5 lines: slot 7 of the same `DefPositioning` table, also a bare return | C |
| `0x7000f3b5e8` | slot 12: compares the `+0x698` mode with (global`+0x7d8`) and branches on bit 15 of `x20` before the sa... | I |
| `0x7000f3b6a0` | slot 24 of the `0x70021defe8` table: the same `+0x698` vs `+0x7d8` compare and bit-15 branch, then f_70... | I |
| `0x7000f3b758` | slot 13: if the `+0x80` virtual check passes, sends action 0xf through the `+0x778`/`+0x310` ui object | C |
| `0x7000f3b7c0` | slot 27 of the other `DefPositioning` vtable: the same action`-0xf` send, object taken at `x0-0x98` | C |
| `0x7000f3b828` | getter: returns the pointer at `+0x270` | I |
| `0x7000f3b830` | getter: returns the pointer at `+0x1d8` of the interface view | I |
| `0x7000f3b838` | bounds-checks an action id against 8 and switches (table at `+0x37e`) to the reset /... | C |
| `0x7000f3bf68` | defensive alignment coordinator: clamps record index `+0x124` to 9 | C |
| `0x7000f3c1e4` | looks up handle `0x25f`, tests the `+0x50` field, then sends the "`ACT_DEF_POS_EXIT_MM`"/"... | C |
| `0x7000f3c26c` | applies a positioning selection: switches on the `+0x238` table id and writes the "`Set shift for`"... | C |
| `0x7000f3cad8` | virtual check at `+0x80`, then `f_7001086eb0`, the exit-menu action send and the save/simulate prompt | C |
| `0x7000f3cba8` | branches on `+0x50` of `f_7000d81dd8` and posts events via `f_70005e6b40` | I |
| `0x7000f3cc48` | parses the argument with atoi and looks up the "`DEF_POS_Table1`" entry, returning 0 on failure | C |
| `0x7000f3ccf0` | table rebuild for the positioning screen: when the `+0x23e` flag is set it formats each entry via f... | C |
| `0x7000f3d1b0` | when the `+0x23d` flag is clear, sends "`ACT_DP_HELP_OFF`", sets the pause mode to 7 and refreshes... | C |
| `0x7000f3d290` | getter: returns the positioning table id at `+0x238` | I |
| `0x7000f3d298` | calls `f_7000f3c26c` (left fielder text) and returns 0 | C |
| `0x7000f3d2b0` | strcmps the argument against "`default`", then routes to `ACT_RESET_TO_CURRENT` /... | C |
| `0x7000f3d40c` | the other reset variant: same strcmp, looks up handle `0x25f` and sends "`ACT_RESET_TO_CURRENT`" af... | C |
| `0x7000f3d558` | thunk that dispatches vtable slot `+0x80` and returns the low bit of the result | I |
| `0x7000f3d578` | clears bytes `+0x246` and `+0x241` when atoi(argument) is nonzero | I |
| `0x7000f3d5d4` | atoi(argument) then writes derived state, returns 0 | I |
| `0x7000f3d648` | calls `f_7000f3f184` with 1 | I |
| `0x7000f3d664` | when `f_70000a75a0`, reads record `+0xc00` and calls `f_7000a59138` | I |
| `0x7000f3d6dc` | getter: returns the byte flag at `+0x241` | I |
| `0x7000f3d6e4` | reads word at `+0xc00` and compares it with 6 | I |
| `0x7000f3d740` | computes `+0x241` from `+0x243` shift then dispatches virtually | I |
| `0x7000f3d764` | second `+0x80` dispatch thunk, also returning the masked low bit of the call | I |
| `0x7000f3d784` | copies `0x14`-byte record `+0x278` to `+0x340` and calls `f_7000f3bf68` | I |
| `0x7000f3d8b8` | memcpy `0xc8` bytes from `+0x340` to `+0x278` then `f_7000f3bf68` | I |
| `0x7000f3d8f4` | slot 11: strcasecmp against the "`DefPositioning`" help text fetched from the `+0x310` ui object of... | C |
| `0x7000f3d960` | rebuilds defensive positioning: resets `+0x234`/`+0x120`, calls `f_7000f3dd2c` | C |
| `0x7000f3dcc0` | slot 4 of the `0x70021defe8` table: the same "`DefPositioning`" help lookup, one op longer | C |
| `0x7000f3dd2c` | matches bytes `+0x1`..`+0x3` of two records and writes outputs | I |
| `0x7000f3df50` | builds defensive-position record list through `f_7000f3f758` | I |
| `0x7000f3e8b0` | slot 14: when the `+0x121` flag is set, applies the `+0x238` shift/depth choice and redraws via f_700... | I |
| `0x7000f3e8f0` | sets mode bytes `+0x234`/`+0x120` then calls `f_7000f3df50` | I |
| `0x7000f3ef30` | slot 26: the interface-offset copy of the shift/depth apply, flag at `+0x89` and id at `+0x1a0` | I |
| `0x7000f3ef74` | restores defensive table entry from `+0x278` via `f_70001603a4` | I |
| `0x7000f3f184` | when bit 0 of `x1` is set, dispatches vtable `+0x78` and runs the next-play helpers (`f_7001868ff8`, f_... | I |
| `0x7000f3f340` | indexes tables `+0x3cc`/`+0x408` by argument up to 0xe, calls `f_7000f3f758` | I |
| `0x7000f3f4b4` | compares records `+0x278`/`+0x340` and `+0x28c`/`+0x354` with `f_7000efef34` | I |
| `0x7000f3f588` | interface thunk: rebases `x0` by `-0x98` and tail-jumps to `f_7000f3f4b4` | I |
| `0x7000f3f590` | loads record at `+0x278` keyed by `+0x788` via `f_70001603a4` | I |
| `0x7000f3f6d4` | snapshots `0xc8` bytes from `+0x340` into `+0x278` with memcpy, then re-applies the selection and close... | I |
| `0x7000f3f758` | virtual call `f_70000c4290` to build or save a record | I |
| `0x7000f3f87c` | returns the address of the "`DefPositioning`" help string at `+0x375` | C |
| `0x7000f3f888` | slot 10: fills the `0x18`-byte descriptor with the `+0x718` string pointer and the `+0xcb8` pointer | I |
| `0x7000f3f8ac` | slot 1 of the `0x70021df118` table: the `f_700088feb8` / `f_70008b8530` init pair | I |
| `0x7000f3f8d0` | virtual thunk of the `0x70021df118` table: `+0x10`/`+0x20` pointer adjust and dispatch | I |
| `0x7000f3f8ec` | destructor: resets vtable from `+0x658` and clears `+0x18` | I |
| `0x7000f3f934` | deleting destructor: calls `f_7000f3f8ec` then frees this | I |
| `0x7000f3f958` | initializer: stores argument at `+0x28`, -1 at `+0x54`, reads `+0x310` | I |
| `0x7000f3f98c` | slot 24: when `f_70008898c4` reports the state, walks the `0x7e90` table, sets the mode and calls f_7... | I |
| `0x7000f3fde0` | slot 31: when the `+0x50` count is 1, converts the text buffer at `+0x60` with `f_700181cbdc` and retur... | I |
| `0x7000f3fe30` | stores atoi(argument) into word `+0x50` | I |
| `0x7000f3fe7c` | getter: returns the int at `+0x68`; the body also holds 3 trap sites | I |
| `0x7000f3fe90` | one-jump wrapper into `f_7000f3fea0`, the `"PITCH_COUNT_STRIKES"` table builder | C |
| `0x7000f3fea0` | fills UI-table slot 628 with the `PITCH_COUNT_BALLS`/`STRIKES` and `STRIKE_PCNT` columns, then ta... | C |

</details>
<details>
<summary><code>0x7000f40000</code> to <code>0x7000f7ffff</code> · 516 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000f404b4` | slot 8: builds the `PitcherBatterStatus` screen by calling `f_7000f404d8` | C |
| `0x7000f404d8` | builds the whole `PitcherBatterStatus` screen: 1713 lines of layout, `SEASON`/`GAME` tabs and a pro... | C |
| `0x7000f41ccc` | walks list from index `+0x108`, calling `f_7000f45f18` | I |
| `0x7000f41da0` | iterates from index `+0x108` and processes entries via `f_700181c784` | I |
| `0x7000f41e64` | appends the stat suffixes ("`, %d 3B`", "`, %d 2B`", "`, %d SB`", "`, %d BB`") to a label with st... | C |
| `0x7000f421bc` | formats the "`Pitch %d`" column header (`0xff`-byte strncpy) and fills the pitch list rows | C |
| `0x7000f4244c` | virtual lookup `f_70000c38a0` on `+0x660` then `f_7000329c8c` | I |
| `0x7000f42764` | constructor: installs vtable from `+0xa08` and stores through pointer | I |
| `0x7000f42808` | destructor: resets vtables from `+0x668` and frees `+0xc0` | I |
| `0x7000f42878` | destructor thunk: rebases `x0` by `-0x98` and tail-jumps to `f_7000f42808` | I |
| `0x7000f42880` | deleting destructor: calls `f_7000f42808` then frees this | I |
| `0x7000f428a4` | deleting destructor: shifts this by `-0x98`, calls `f_7000f42808`, frees | I |
| `0x7000f428cc` | constructor: initializes subobjects at `+0x98` and `+0x30658`, registers buffers | I |
| `0x7000f430fc` | mode 1: clears `+0xec`, sets flag `+0x30658` and `+0xf8`=1 | I |
| `0x7000f4311c` | sets `+0xeb`=1, clears `+0xed` and flag `+0x30658` | I |
| `0x7000f43140` | resets `+0x124`, calls `f_7000d1e7b8`, sets mode `+0xec`=1 | I |
| `0x7000f43210` | sets the `+0xec` byte and the `+0xf8` mode to 1 and returns 0 | I |
| `0x7000f43224` | sets mode byte `+0xed`=1 | I |
| `0x7000f43240` | handles the `ACT_PB_HANDEDNESS` toggle: copies the `+0x788` value into `+0x12c` and refreshes the bat... | C |
| `0x7000f43320` | switches the panel to batter analysis: mode `+0xf8` = 3, stores the `+0x118` pointer and loads the "... | C |
| `0x7000f43460` | pitcher analysis view: mode `+0xf8` = 2, byte at `+0x30662` = 1, then the "`PITCHERANALYSIS`" label a... | C |
| `0x7000f43568` | mode 2: sets `+0xf8`=2, `+0x130`=1, flags `+0x30658`/`+0x30662` | I |
| `0x7000f43594` | mode 3: sets `+0xf8`=3, `+0x130`=1, flags `+0x30658`/`+0x30662` | I |
| `0x7000f435c0` | empty stub returning 0 | H |
| `0x7000f435c8` | empty stub returning 0 | H |
| `0x7000f435d0` | stores atoi(argument) into word `+0x124` | I |
| `0x7000f4361c` | empty stub returning 0 | H |
| `0x7000f43624` | tests 16-bit field at `+0x185e8` masked `0xffe` below `0x19` | I |
| `0x7000f43640` | getter: returns the int at `+0x114` | I |
| `0x7000f43648` | returns `+0xf8` or `+0xf8`+2 depending on `+0x130` | I |
| `0x7000f43660` | atoi(argument) then returns `f_7000edf028` of `f_7000ed2780` | I |
| `0x7000f436a0` | getter: returns the int at `+0x134` | I |
| `0x7000f436a8` | stores atoi at `+0x134` then updates `BatText` and Zone_%d widgets | C |
| `0x7000f43718` | stores atoi at `+0x138`, updates Zone_%d text, sets `+0x144` | C |
| `0x7000f437c0` | clears the `+0x124` int and returns 0 | I |
| `0x7000f437cc` | sets the `+0x144` byte flag to 1 and returns 0 | I |
| `0x7000f437dc` | atoi(argument) then `ACT_PB_HANDEDNESS` handler `f_7000f448c0` | C |
| `0x7000f43820` | cycles the stat page on `ACT_BATTER_TO_AVG` / `ACT_AVG_TO_SLUG` / `ACT_SLUG_TO_PLOT` and rebuilds... | C |
| `0x7000f43acc` | picks "`ACT_EXIT_PB_STATS`" or "`ACT_EXIT_TO_GAME`" from the `+0xf4`/`+0x144` flags and sends it | C |
| `0x7000f43b00` | when the `+0x100` count is non-zero, snprintf's "`Zone_%d`" names for the grid at `+0x18000` and crea... | C |
| `0x7000f43db8` | interface thunk: rebases `x0` by `-0x98` and tail-jumps to the stat-page cycler `f_7000f43820` | C |
| `0x7000f43dc0` | edits defensive alignment and formats text via `f_7000f43efc` | C |
| `0x7000f43efc` | composes the pitcher-batter history text: dispatches `+0x78`, formats "`%d for %d`" and snprintfs a... | C |
| `0x7000f448c0` | jump-table dispatch on the `+0x124` page index (table at `+0x4cc`) that rebuilds the handedness view | I |
| `0x7000f44c74` | refreshes the bat-text panel: picks the pitch history at `+0x18650` and rebuilds the "PitchHistory_... | C |
| `0x7000f45230` | updates lineup UI keyed by `+0x108` through `f_700184bf70` | I |
| `0x7000f45490` | updates lineup UI keyed by `+0x10c` through `f_700184bf70` | I |
| `0x7000f45750` | tests arg bit 0 and writes bar layout from `+0x120` | I |
| `0x7000f458a0` | sets state `+0xf8`=3 and stat `+0x12c`, resets `+0x100` | I |
| `0x7000f45990` | sets state `+0xf8`=2 and `+0x12c`, rebuilds `BatText` labels | I |
| `0x7000f45a50` | snprintf's "`PitchHistory_%d`" widget names and fills the pitch-history rows | C |
| `0x7000f45d64` | clamps float argument near 1.33/-1.25, formats pitch history | I |
| `0x7000f45f18` | gated on state `+0xf8`==2, then virtual dispatch | I |
| `0x7000f460f4` | returns the address of the "`PitcherBatterStatus`" screen name at `+0x4e3` | C |
| `0x7000f46100` | slot 10: fills the `0x18`-byte descriptor with the `+0x718` string pointer and the `+0x750` pointer | I |
| `0x7000f46124` | deleting destructor thunk for the `0x70021df740` table: tail-calls free | I |
| `0x7000f46128` | empty function, 5 lines: slot 4 of the `0x70021df740` table is a bare return | I |
| `0x7000f4612c` | empty function, 5 lines: slot 5 of the same table, also a bare return | I |
| `0x7000f46130` | slot 1 of the `0x70021df7a0` table: the `f_700088feb8` / `f_70008b8530` init pair | I |
| `0x7000f46154` | virtual thunk of the `0x70021df7a0` table: `+0x10`/`+0x20` pointer adjust and dispatch | I |
| `0x7000f46170` | formats label with snprintf from fields of `+0xde8` | C |
| `0x7000f463e4` | constructor: calls `f_70007e0f90`, clears `+0x98`/`+0xa8`/`+0xb8` | I |
| `0x7000f46438` | `PlayerOfTheGame` destructor thunk: tail-calls `f_70007e10f0` on the object | C |
| `0x7000f4643c` | deleting destructor: calls `f_7000f46438` then free | I |
| `0x7000f46460` | one-jump wrapper into `f_7000f46470`, the `"PLAYER_TEAM_INX"` row builder | C |
| `0x7000f46470` | fills UI-table slot 629 with the `PLAYER` / `PLAYER_TEAM_INX` / `STAT_STR` rows and its doubles,... | C |
| `0x7000f46674` | vtable slot 8 wrapper that calls the sibling 1064-op geometry method `f_7000f46698` and returns its... | I |
| `0x7000f46698` | calls `f_7000df0e34` then 1064 float geometry ops | I |
| `0x7000f46848` | returns the address of the "`PlayerOfTheGame`" text field at `+0xcc6` of `x0` | C |
| `0x7000f46854` | writes a three-word pair at `x8`: `x10` (from `+0x718` + `0x10`) at `+0x0`, zero at `+0x8`, `LD64[x9+0x0]` wher... | I |
| `0x7000f46878` | vtable `0x70021df848` delete-stub: tail-calls free on `x0` with no field access | C |
| `0x7000f4687c` | slot 2 of vtable `0x70021df848`: compares the key at `+0x18` with `x3`, then tail-calls the container i... | I |
| `0x7000f46908` | guarded virtual dispatch: calls through `x1` only when `x1`, its `+0xc0` pointer and the `+0x18` key all... | I |
| `0x7000f46958` | returns the pointer field at `+0x18` (vtable `0x70021df848` slot 4) | I |
| `0x7000f46960` | constant virtual of vtable `0x70021df848` slot 5 that returns 1 (true) | I |
| `0x7000f46968` | vtable `0x70021df888` slot 1: calls `f_700088feb8` then tail-calls the container teardown `f_70008b8530` | I |
| `0x7000f4698c` | adjustor thunk: this = `+0x10` + (`+0x20` >> 1), adds the vtable slot from `+0x0` when bit 0 is set, th... | I |
| `0x7000f469b0` | tail-calls `f_7000f469c0`, which builds the bullpen panel's `"NUM_PITCHERS_IN_PEN"` element | C |
| `0x7000f469c0` | builds the bullpen widget element table ("`PITCHER`", "`HOT_COLD`", "`MENU_LABEL`", "`W_STATUS`")... | C |
| `0x7000f46d2c` | vtable slot 8 wrapper that calls `f_7000f46d50` to build the opponent's bullpen panel | C |
| `0x7000f46d50` | builds the opponent's bullpen substitution panel with the "`SUBSTITUTION`", "`CONTACT`" and "... | C |
| `0x7000f4785c` | tests flags 1, 2 and 3 via `f_7000edf028` | I |
| `0x7000f478a0` | constructor: installs vtable, calls `f_7000ecaad8`, tail `f_7000f47900` | I |
| `0x7000f47900` | initialises widget fields `+0xe0`/`+0xe2`/`+0xe8` and children | I |
| `0x7000f47d14` | destructor: installs vtable, releases `+0x108`, tail `f_70007e10f0` | I |
| `0x7000f47d84` | destructor thunk: subtracts `0x98` from this and tail-calls `f_7000f47d14` | I |
| `0x7000f47d8c` | deleting destructor: calls `f_7000f47d14` then free | I |
| `0x7000f47db0` | deleting destructor for interior pointer `x0-0x98` then free | I |
| `0x7000f47dd8` | prints the log text at `+0x3fb` ("`QuickMenu activated`") with puts | C |
| `0x7000f47de4` | empty function, 5 lines: prologue and return only (vtable `0x70021df8b0` slot 7) | I |
| `0x7000f47de8` | sets the mode field at `+0xe8` to 2 and returns 0 | I |
| `0x7000f47df8` | clears `+0x398` on singleton and sets state `+0xe8`=3 | I |
| `0x7000f47e18` | returns the 32-bit field at `+0xf0` | I |
| `0x7000f47e20` | resets `+0xf8`, accepts event id (&`0x3f`)==`0x1d` | I |
| `0x7000f47e78` | parses int argument with atoi, then three setters | C |
| `0x7000f47f50` | calls `f_7000d1e7b8`, `f_700181c784` on `+0x998`, `f_7000eded8c` | I |
| `0x7000f47f94` | the "`@@A@@AAAAAAAAAAAAAA`" menu handler: atoi of the argument into `+0xf8`, then `f_7000f48678` and... | C |
| `0x7000f48120` | clears `+0xe8` and returns 1 when `+0xf8` nonzero | I |
| `0x7000f4813c` | tests two predicates then builds text from `+0x6b8` | I |
| `0x7000f48220` | compares `+0x778` and `+0x420` singletons, sets `+0xf8`=13 | I |
| `0x7000f48280` | returns whether input flags 1 or 2 are set | I |
| `0x7000f482d0` | empty function, 5 lines: prologue and return only (vtable `0x70021df8b0` slot 11) | I |
| `0x7000f482d4` | empty function, 5 lines: prologue and return only (vtable `0x70021df930` slot 4) | I |
| `0x7000f482d8` | reads `+0x124` flag, stores at `+0xe8`, tail `f_7000f48368` | I |
| `0x7000f48368` | clears `+0x110`/`+0x120` and calls three UI setters | I |
| `0x7000f4842c` | virtual update: tests `f_70008898c4`, reads byte at `+0x7e92` | I |
| `0x7000f48670` | adjustor thunk: this -= `0x98` then tail-calls `f_7000f4842c` | I |
| `0x7000f48678` | looks up entry at `+0x998` then virtual dispatch | I |
| `0x7000f48774` | returns the 32-bit menu row index at `+0xf8`; two callers, `0x7000f2bb78` and `0x7001098538` | I |
| `0x7000f4877c` | returns the address of the "`GoToMenu`" menu-name string at `+0x2f1` | C |
| `0x7000f48788` | writes a three-word pair at `x8` from `+0x7f8` and `+0x718` (pointer, zero, object word) | I |
| `0x7000f487ac` | returns the 32-bit field at `+0xe4` (vtable `0x70021df8b0` slot 13) | I |
| `0x7000f487b4` | returns the 32-bit field at `+0x4c` (vtable `0x70021df930` slot 32) | I |
| `0x7000f487bc` | vtable `0x70021dfa60` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f487e0` | adjustor thunk of vtable `0x70021dfa60`: this = `+0x10` + (`+0x20` >> 1), optional vtable add, dispatch... | I |
| `0x7000f487fc` | reads byte `+0x98` minus 1 and compares with float | I |
| `0x7000f48858` | checks `+0xe0` then queries `f_700088e520` and `f_70008bb200` | I |
| `0x7000f488cc` | stores argument at `+0xe0` and clears `+0xe8`/`+0xea` | I |
| `0x7000f48910` | clears the flag bytes at `+0xe8`/`+0xea` and the pointer at `+0xe0`, then returns 0 | I |
| `0x7000f48924` | sets flag `+0xe8`=1, refreshes via `f_7000f49a30` | I |
| `0x7000f48964` | tests byte `+0x2d70` and `+0xf8`, calls `f_7000f34cb8` | I |
| `0x7000f489b0` | resets the "`FILTERED RESULTS`" filter state: mode 2 at `+0xec` and a `0x144`-byte `0xff` fill at `+0x124` | C |
| `0x7000f48ab8` | advances counter `+0x10c` clamped, memsets `0x144` bytes | I |
| `0x7000f48b28` | decrements `+0x10c` with floor 1, memsets buffer | I |
| `0x7000f48b8c` | clamps `+0x110` against `+0x6b8` count, memsets buffer | I |
| `0x7000f48c08` | clamps `+0x110` to half of `+0x20` count, memsets | I |
| `0x7000f48c7c` | advances `+0x114` index while `+0x124` table entry nonnegative | I |
| `0x7000f48cc0` | decrements `+0x114` index and scans `+0x128` table | I |
| `0x7000f48d18` | advances `+0x118` up to 14 then memsets and refreshes | I |
| `0x7000f48d7c` | steps `+0x118` down, memsets buffer, stores at `+0x22f8` | I |
| `0x7000f48de8` | initialises the `ReplayVault` list: calls `f_7000f49a30`, stores the result at `+0xf4` and hands `+0xb`... | C |
| `0x7000f48e34` | switches the vault into the "`SELECTED REPLAYS`" mode: `+0xec` = 1, `+0xe8` = 1, `+0x22e8` cleared | C |
| `0x7000f48f3c` | zeroes the replay filter indices at `+0xf4` and `+0x2d6c` | I |
| `0x7000f48f50` | tail-calls `f_7000f48f60`, which builds the `"RV_FILTER_REPLAY_TYPE"` filter row | C |
| `0x7000f48f60` | builds the replay-vault row element table ("`RV_ITEM`", "`RV_FILTER`", "`REPLAY_VAULT_ROWS`", "... | C |
| `0x7000f490e8` | vtable slot 8 wrapper that calls `f_7000f4910c` to build the `ReplayVault` filter panel | C |
| `0x7000f4910c` | builds the `ReplayVault` filter panel with the "`All Players`", "`Both`" and "`All Innings`" filter... | C |
| `0x7000f49470` | fills the "`All Plays`" filter description: batter index from `+0xf4`, formatted via `f_7000f4a0a4` t... | C |
| `0x7000f495a0` | fills a replay entry's description, falling back to "`no description available`" and logging a va... | C |
| `0x7000f496ec` | builds the replay comment buffer at `+0x2268` (operator new[] + memset) and stores the "`not set`"... | C |
| `0x7000f49834` | resets the replay filter selection: `+0xec` = 0, `+0xe8` = 0, clears the `+0x10c` buffer and points +0x... | I |
| `0x7000f498fc` | destructor: installs vtable, calls `f_700107ea3c`, tail `f_70007e10f0` | I |
| `0x7000f499b0` | destructor thunk: this -= `0x98` then tail-calls `f_7000f498fc` | I |
| `0x7000f499b8` | deleting destructor: calls `f_7000f498fc` then free | I |
| `0x7000f499dc` | deleting destructor via `x0-0x98` adjust, then free | I |
| `0x7000f49a04` | zeroes the 32-bit field at `+0x120`; reached from the two callers `0x7000f325f0` and `0x7000f32600` | I |
| `0x7000f49a0c` | empty function, 5 lines: prologue and return only (vtable `0x70021dfc38` slot 6) | I |
| `0x7000f49a10` | empty function, 5 lines: prologue and return only (vtable `0x70021dfc38` slot 7) | I |
| `0x7000f49a14` | returns 0 (null) as the slot 11 virtual of the `ReplayVault` view | I |
| `0x7000f49a1c` | returns 0; the body also holds 3 unreachable trap sites (`rt_udf`) | I |
| `0x7000f49a30` | rebuilds replay list, measuring strings with strlen | C |
| `0x7000f49dbc` | shows the "`RV_ExitSprite`" sprite: tests the pointer at `+0xe0` and drives the sprite via `f_700088`... | C |
| `0x7000f49eec` | adjustor thunk for the RV_ExitSprite method: this -= `0x98` then tail-calls `f_7000f49dbc` | C |
| `0x7000f49ef4` | updates the "`By_FilterFocusSprite`" focus sprite from the byte at `+0x98` and returns 1 | C |
| `0x7000f49fcc` | slot 28 copy of the focus-sprite routine: drives "`By_FilterFocusSprite`" from the byte at `+0x98`... | C |
| `0x7000f4a0a4` | formats a batter's name into the description buffer, writing "`batter not found`" when the index... | C |
| `0x7000f4a1d0` | reads the sprite handle at `+0xe0` and fills the two 16-bit out values through `f_70008bb110` and f_7... | I |
| `0x7000f4a254` | reads the sprite handle at `+0x48` and fills the two 16-bit out values through `f_70008bb110`/f_70008... | I |
| `0x7000f4a2e0` | builds filtered results list, calls `f_7000f49a30` | I |
| `0x7000f4a5a8` | tail `f_7000d71c14` on singleton at `+0xb60` | I |
| `0x7000f4a5b8` | returns the address of the "`ReplayVault`" title string at `+0x4c2` | C |
| `0x7000f4a5c4` | writes a three-word pair at `x8` from `+0x818` and `+0x718` (pointer, zero, object word) | I |
| `0x7000f4a5e8` | constant virtual returning 1 (true) at vtable `0x70021dfc38` slot 14 | I |
| `0x7000f4a5f0` | stores `x1` into the pointer field at `+0xe0` | I |
| `0x7000f4a5f8` | constant virtual returning 1 (true) at vtable `0x70021dfcd0` slot 26 | I |
| `0x7000f4a600` | stores `x1` into the pointer field at `+0x48` | I |
| `0x7000f4a608` | operator-delete stub for vtable `0x70021dfe00`: tail-calls free on `x0` | C |
| `0x7000f4a60c` | slot 2 of vtable `0x70021dfe00`: compares `+0x18` with `x3` then tail-calls the container insert f_7000... | I |
| `0x7000f4a698` | guarded virtual dispatch through `x1` when `x1`, its `+0xc0` pointer and the `+0x18` key all pass (vtable... | I |
| `0x7000f4a6e8` | returns the pointer field at `+0x18` (vtable `0x70021dfe00` slot 4) | I |
| `0x7000f4a6f0` | constant virtual returning 1 (true) at vtable `0x70021dfe00` slot 5 | I |
| `0x7000f4a6f8` | vtable `0x70021dfe40` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f4a71c` | adjustor thunk of vtable `0x70021dfe40`: this = `+0x10` + (`+0x20` >> 1), optional vtable add, dispatch... | I |
| `0x7000f4a740` | tail-calls `f_7000f4a750`, which builds the scoreboard's `"PITCHES_IN_INNING"` element | C |
| `0x7000f4a750` | builds the home-run/scoreboard element table ("`SPEED`", "`SPEED2`", "`HR_TEAM`", "`HR_DIST`", "... | C |
| `0x7000f4b784` | large linescore formatter: builds the box-score text rows ("`SOLO`", "`LEFT ON BASE`", "... | C |
| `0x7000f4faf4` | tests `+0x1169` flag via `f_70008e0510` then `f_70009b69f8` | I |
| `0x7000f4fb3c` | compares pointer pairs `+0x758`/`+0x760` and `+0x780`/`+0x788` | I |
| `0x7000f4fbdc` | installs vtable from `+0xcb8` and calls `f_70015410b4` | I |
| `0x7000f4fca8` | clears `+0x65`/`+0x169`/`+0x570`, memsets `0x1f0`, tail `f_7000f4fe0c` | I |
| `0x7000f4fe0c` | registers sounds `0x11e` and `0x65` via `f_70005e6830` | I |
| `0x7000f500e0` | runs `f_7000f50160` then frees list items, clears `+0x570` | I |
| `0x7000f50160` | unregisters sounds `0x11e` and `0x65` via `f_70005e69d0` | I |
| `0x7000f5039c` | event switch on the animation id (`0x166`/`0xdc`/`0x47`): dispatches the batter-bar swap, pitch-speed a... | C |
| `0x7000f5107c` | copies three ints from `+0x818` into `+0x814`/`+0x818`/`+0x81c` | I |
| `0x7000f510a4` | hides the pitcher/batter bars: checks the enabled byte at `+0x10` and fires the "... | C |
| `0x7000f51160` | brings in the final-inning pitcher bar when the mode field at `+0x808` equals 2, tail-calling f_700... | C |
| `0x7000f511d0` | picks the team crowd/home-run callout ("`LET'S GO RED SOX!`", "`GOODBYE HOMERUN!`", "`Grand Slam`... | C |
| `0x7000f518a8` | builds the "`First AB`" player-card stat line, formatting a rate with the `"%1.2f"` helper `f_700185`... | C |
| `0x7000f51a38` | maps a panel name ("`:STARTING_LINEUP`", "`:STARTING_PITCHER`", "`:REPLAY`") to its title ("... | C |
| `0x7000f51c70` | panel switch (compares `x2` with `0x16`) that fills the box-score totals rows ("`:TOTALLEFTONBASE`",... | C |
| `0x7000f5249c` | formats the pitch speed with snprintf and pushes it into the "`ACT_PITCH_SPEED`" label | C |
| `0x7000f525a8` | checks moment payoff state and calls `f_7000e28bd8` | C |
| `0x7000f52658` | starts the scorebar quick-off set ("`ACT_HR_ANIM_QUICK_OFF`", "`ACT_SLIDEOUT_OUT`", "... | C |
| `0x7000f528f8` | marks the interactive prompt closed at `+0x64` and brings in the next slideout when the counter at... | C |
| `0x7000f52944` | drives the pitch clock prompt: turns "`ACT_PITCH_CLOCK_ON`"/"`ACT_PITCH_CLOCK_OFF`" and triggers... | C |
| `0x7000f52c00` | rebuilds home-run text widget at `+0x610`, freeing string | I |
| `0x7000f52e48` | large panel builder using operator new[] and free | C |
| `0x7000f54568` | parses the "`Scorebar state %d`" argument with atoi and animates the scorebar into the requested... | C |
| `0x7000f548a8` | clears the flag byte at `+0x3d` and returns 0 | I |
| `0x7000f548b4` | sets the flag byte at `+0x11` to 1 and returns 0 | I |
| `0x7000f548c4` | chooses which stolen-base indicator ("`SB_FIRST_BASE`", "`SB_SECOND_BASE`", "`SB_THIRD_BASE`") to... | C |
| `0x7000f549e8` | returns the 32-bit field at `+0x48` (scorebar object) | I |
| `0x7000f549f0` | parses "`STARTING`"/"`LEAVING`" with atoi and starts or ends the pitcher/batter bars via `f_700058`... | C |
| `0x7000f54c4c` | tests `f_70000a7360` then updates scene via `f_70008e0510` | I |
| `0x7000f54d88` | returns the 32-bit field at `+0x570` | I |
| `0x7000f54d90` | returns the 32-bit field at `+0x4c` of the scorebar object | I |
| `0x7000f54d98` | returns 1 unless the field at `+0x584` equals -1 (its +1 overflows to zero) | I |
| `0x7000f54da8` | maps a defensive-position index to its label: 1 selects "`DP_LF`"/"`DP_CF`"/"`DP_RF`", otherwise... | C |
| `0x7000f5531c` | clears `+0x5f8`/`+0x600` flags and tests `+0x5fc`==2 | I |
| `0x7000f55340` | returns 1 when the field at `+0x5fc` equals 2 | I |
| `0x7000f55350` | returns true when object `+0xe58` equals 11 | I |
| `0x7000f55388` | returns the 32-bit field at `+0x60c` | I |
| `0x7000f55390` | returns whether singleton `+0x9e0` equals 1 | I |
| `0x7000f553a8` | calls `f_7000d1cd78` then `f_700015f5f0`, clamps to `0xfd` | I |
| `0x7000f553e4` | returns 1 when the field at `+0x588` is non-zero | I |
| `0x7000f553f4` | calls `f_7001824b74` with `0x3c` and returns nonzero | I |
| `0x7000f55414` | hides the batter bars when the mode at `+0x60` is set and the state at `+0x808` differs; returns 1 ot... | C |
| `0x7000f55490` | returns the 32-bit field at `+0x58c` | I |
| `0x7000f55498` | tail-calls `f_7000d7412c` on singleton `+0xab0`, masks bit 0 | I |
| `0x7000f554bc` | tests setting 0 via `f_7001824b74` then `f_700074bad0` | I |
| `0x7000f554fc` | parses atoi argument and stores at `+0x30` | C |
| `0x7000f55550` | sets `+0x828`=2 and builds string via operator new[]/strcpy | C |
| `0x7000f556a0` | returns `ClosedCaption` flag via `f_7000f1ebb8` on `+0xac8` | C |
| `0x7000f556c4` | returns 1 when the mode field at `+0x60` equals 5 | I |
| `0x7000f556d4` | toggles byte `+0x3d` and updates via `f_70002e2348` | I |
| `0x7000f55720` | plays "`Scorebar_SlideUps`" on the `LineupTable` sub-object and stores the value in `+0xe54`; 3 tra... | C |
| `0x7000f55880` | builds the batter-info databars: names "`BatterInfo%d`", "`Databar%d`" and their "`Bar%d`"/"... | C |
| `0x7000f55ca8` | returns the 32-bit field at `+0x804` | I |
| `0x7000f55cb0` | atoi of "`STARTING`"/"`LEAVING`" then `f_700058a0e0`, gated on the byte at `+0x3b` | C |
| `0x7000f55dd4` | atoi of "`STARTING`"/"`LEAVING`" then `f_700058a0e0`, gated on the byte at `+0x3b` (second 292-byte c... | C |
| `0x7000f55ef8` | fires the home/away score scroll ("`ACT_HOME_SCORE_SCROLL`", "`ACT_AWAY_SCORE_SCROLL`") when the... | C |
| `0x7000f55f58` | copies ints `+0x8`/`+0xc` from `+0x818` to `+0x830`/`+0x834` | I |
| `0x7000f55f7c` | virtual call slot `+0x1b0` on `+0x798` object with 1 | I |
| `0x7000f55fac` | returns the 32-bit field at `+0x83c` | I |
| `0x7000f55fb4` | queries `f_7000edd844` then compares against `+0xa44` byte | I |
| `0x7000f55ffc` | returns the byte field at `+0xa44` | I |
| `0x7000f56004` | stores atoi argument at `+0xa48` | C |
| `0x7000f56050` | atoi of a slide-up index, then sets the "`ModifiableText`" label on the "`Scorebar_SlideUps`" object | C |
| `0x7000f56168` | returns the byte field at `+0xa4c` | I |
| `0x7000f56170` | calls `f_7000898620` on `+0x8` with 0 | I |
| `0x7000f56190` | sets byte `+0x35`=1 and makes virtual call on `+0xab0` | I |
| `0x7000f561c8` | returns the byte field at `+0x35` | I |
| `0x7000f561d0` | tests `f_7000e28ba4` then calls `f_7000e28c1c` | C |
| `0x7000f56204` | parses atoi argument and calls `f_7000a6d7a0` | C |
| `0x7000f562ac` | reads `f_70009b69f8` result and tests its bound | I |
| `0x7000f56388` | returns early on `+0xa4c`, else calls `f_70000bb41c` | I |
| `0x7000f563f4` | tests `+0x20`-1 below 2 and byte `+0x42` | I |
| `0x7000f56410` | stops the "`ACT_HR_ANIM_QUICK_OFF`" and "`ACT_SLIDEOUT_OUT`" animations when the selector at `+0xa`... | C |
| `0x7000f564ac` | returns lowest bit of the argument | I |
| `0x7000f564b4` | one-shot quick-off: hides the pitcher/batter bars, HR anim, slideout and interactive prompt toget... | C |
| `0x7000f566f0` | runs the batter-bar swap sequence (swap-set, player card on, swap-in/out) using a new[]-allocated... | C |
| `0x7000f569c4` | writes packed float constants into fields at `+0x30` | I |
| `0x7000f56a10` | operator-delete stub for vtable `0x70021dfe68`: tail-calls free on `x0` | C |
| `0x7000f56a14` | empty function, 5 lines: prologue and return only (vtable `0x70021dfe68` slot 4) | I |
| `0x7000f56a18` | empty function, 5 lines: prologue and return only (vtable `0x70021dfe68` slot 5) | I |
| `0x7000f56a1c` | vtable `0x70021dfec8` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f56a40` | adjustor thunk of vtable `0x70021dfec8` through the `+0x10`/`+0x20` pair; the body holds 1 unreachable... | I |
| `0x7000f56a60` | tail-calls `f_7000f56a70`, which builds the player-stats table's `"NUM_PLAYERS"` element | C |
| `0x7000f56a70` | builds the player-stats table element table: "`PLAYER`", "`NUM_PLAYERS`", "`NUM_STATS`", "... | C |
| `0x7000f56ee0` | looks up "`PlayerStatsTableSD`" by name and stores the resulting row index at `+0x260` | C |
| `0x7000f56f80` | looks up "`PlayerStatsTableSD`" from the `+0x28` sub-object and stores the resulting row index at +... | C |
| `0x7000f57020` | if the focus byte at `+0xd0` is set, virtual-calls slot `0x58` and returns whether the `+0x778` result... | I |
| `0x7000f57094` | if the byte at `+0x38` is set, virtual-calls slot `0x58` of `x0-0x98` and returns whether the `+0x778` re... | I |
| `0x7000f57110` | formats label when `+0x248`>=1, calls `f_700183ac6c` | I |
| `0x7000f57278` | builds list rows at `+0x278` while `+0x24c` below `0x44` | I |
| `0x7000f575c8` | vtable slot 8 wrapper that calls `f_7000f575ec` to build the "POSITION PLAYERS" stats panel | C |
| `0x7000f575ec` | builds the `PlayerStats` panel: tabs "`POSITION PLAYERS`"/"`PITCHERS`", columns "`PCLT`", "`HR/9`",... | C |
| `0x7000f57f04` | reads slot `+0x260`, gets object `+0xe0`, calls `f_70006b3748` | I |
| `0x7000f58628` | clamps list index then fills row via `f_7000f57f04` | I |
| `0x7000f588b8` | constructor: installs vtable, operator new[], tail `f_7000f58b5c` | C |
| `0x7000f58960` | destructor: installs vtable, frees `+0x268`, tail `f_70007e10f0` | I |
| `0x7000f589cc` | destructor thunk: this -= `0x98` then tail-calls `f_7000f58960` | I |
| `0x7000f589d4` | deleting destructor: calls `f_7000f58960` then free | I |
| `0x7000f589f8` | deleting destructor via `x0-0x98` adjust, then free | I |
| `0x7000f58a20` | empty function, 5 lines: prologue and return only (vtable `0x70021dff10` slot 6) | I |
| `0x7000f58a24` | probes value `0x13` through `f_7001824b74` and, when the low byte is 4, gathers the player context an... | I |
| `0x7000f58b5c` | allocates `0x28` object via `f_70008b84b0` and links it | I |
| `0x7000f58ecc` | returns whether byte `+0x256` equals `0x44` | I |
| `0x7000f58ee0` | clears `+0x257` and handles event `0x1d` via `f_7000f57278` | I |
| `0x7000f58f98` | branches on `+0x24d` to `f_7000f59460` or `f_7000f58ee0` | I |
| `0x7000f58fc8` | reads setting `0x15`, calls `f_7000f2c1f4` and `f_7000f5930c` | I |
| `0x7000f59090` | polls `f_70008bbc30` into 16-bit then updates `+0x258` | I |
| `0x7000f59130` | polls event via `f_70008bbc30` and calls `f_7000f57278` | I |
| `0x7000f591a0` | polls input, clears `+0x257`, calls `f_70008bba00` | I |
| `0x7000f59240` | sets the flag byte at `+0x255` to 1 and returns 0 | I |
| `0x7000f59250` | reads analog value via `f_70008bb110` into `+0x257` | I |
| `0x7000f59290` | polls input event and forwards to `f_7000f57278` | I |
| `0x7000f59304` | returns the byte field at `+0x24d` | I |
| `0x7000f5930c` | indexes table `+0x4ec` by arg, calls `f_7000f57110` | I |
| `0x7000f59460` | clears `+0x257` and handles event `0x1d` like `f_7000f58ee0` | I |
| `0x7000f59514` | returns the address of the "`PlayerStats`" panel title at `+0x939` | C |
| `0x7000f59520` | writes a three-word pair at `x8` from `+0xa90` and `+0x718` (pointer, zero, object word) | I |
| `0x7000f59544` | indexes the pointer table at `+0xe0` with the row counter at `+0x260` and returns that entry | I |
| `0x7000f59554` | returns the 32-bit row count at `+0x258` | I |
| `0x7000f5955c` | indexes the pointer table at `+0x48` with the row counter at `+0x1c8` and returns that entry | I |
| `0x7000f5956c` | returns the 32-bit row count at `+0x1c0` (short player-stats table) | I |
| `0x7000f59574` | vtable `0x70021e00c8` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f59598` | adjustor thunk of vtable `0x70021e00c8`: this = `+0x10` + (`+0x20` >> 1), optional vtable add, dispatch... | I |
| `0x7000f595b4` | builds the substitution screen with the `LineUp_Table` and `Bench_Table` panes plus the... | C |
| `0x7000f5a214` | backs out of the substitution screen via the cancel animations and the designated-hitter/backed-o... | C |
| `0x7000f5a3a4` | clears `+0x398` and `+0x39c` on `+0x778` object | I |
| `0x7000f5a420` | switches the substitution screen between the "`LineUp_Table`" and "`Bench_Table`" panes when the... | C |
| `0x7000f5aa78` | logs the "`Player index = %d Bench Index = %d`" pair and performs the lineup-to-bench player swap | C |
| `0x7000f5ad50` | handles a "`LineUp_Table`" row selection: atoi of the row index and an update of the selected-row... | C |
| `0x7000f5b004` | virtual dispatch slot `+0x88` then calls `f_700088e530` | I |
| `0x7000f5b194` | same virtual dispatch, stores result byte at `+0x17d` | I |
| `0x7000f5b33c` | looks up the "`LineUp_Table`"/"`Bench_Table`" object by name from `+0x27` and writes the resulting... | C |
| `0x7000f5b39c` | parses atoi argument then calls `f_70000aa6c0` | C |
| `0x7000f5b3dc` | atoi of the mode argument, then picks the `SUBSTITUTION_2P` / `CoopNonCapt` / `ManagerMode` / Retro v... | C |
| `0x7000f5b980` | tail-calls `f_7000d81dd8` and returns byte `+0x26` | I |
| `0x7000f5b998` | builds the manager-mode substitution line-up table, naming its row-count element "`_COUNT`" | C |
| `0x7000f5bd24` | returns 1 when the field at `+0x148` is non-zero | I |
| `0x7000f5bd34` | parses atoi argument into byte `+0x17e` | C |
| `0x7000f5bd74` | calls `f_7000819fc8` and masks 16 bits into `+0x16c` | I |
| `0x7000f5bda8` | parses atoi argument and compares with 1 | C |
| `0x7000f5be18` | atoi then keys `f_7000f5fc80` on `+0x16c` | C |
| `0x7000f5bea8` | atoi, bound-checks below 3, calls `f_7000f60218` | C |
| `0x7000f5bfcc` | stores atoi at `+0x198` and range-checks to 7 | C |
| `0x7000f5c048` | stores atoi argument at `+0x19c` | C |
| `0x7000f5c0c8` | returns the 32-bit field at `+0x19c` | I |
| `0x7000f5c0d0` | tail-calls `f_7000f5c0e0`, which builds the lineup/bench widget's `"SELECTED_PLAYER"` element | C |
| `0x7000f5c0e0` | builds the lineup/bench list element table ("`LINEUP`", "`BENCH`", "`LINEUP_POS`", "`BENCH_POS`",... | C |
| `0x7000f5c58c` | constructor: installs vtable, operator new(`0x28`), links helpers | C |
| `0x7000f5c6b8` | exit path of the "`LineUp_Table`" pane: dispatches the `ACT_Exit_Sub_StandAlone` animation for co... | C |
| `0x7000f5ca20` | base destructor: installs the two sub-vtables from `+0xaa0`, frees the pointer at `+0xf8` and tail-ca... | I |
| `0x7000f5cab0` | adjustor thunk: this -= `0x98` then tail-calls the substitution destructor `f_7000f5ca20` | I |
| `0x7000f5cab8` | deleting destructor: calls `f_7000f5ca20` then free | I |
| `0x7000f5cadc` | deleting destructor via `x0-0x98` adjust, then free | I |
| `0x7000f5cb04` | empty function, 5 lines: prologue and return only (vtable `0x70021e0300` slot 6) | I |
| `0x7000f5cb08` | empty function, 5 lines: prologue and return only (vtable `0x70021e0300` slot 7) | I |
| `0x7000f5cb0c` | vtable slot 8 wrapper that calls `f_7000f5cb30` to build the "OFFENSIVE SUBSTITUTION" dialog | C |
| `0x7000f5cb30` | builds the substitution dialog rows: "`LINEUP`", "`OFFENSIVE SUBSTITUTION`", "... | C |
| `0x7000f5d9d4` | resolves lineup via `+0x660`, calls `f_70000c38a0` then `f_7000329c8c` | I |
| `0x7000f5dc34` | tests `f_70008e0510` and setting 4, calls `f_70018450e8` | I |
| `0x7000f5dd10` | resolves the selected player (byte at `+0xa2`, index at `+0x198`) and tail-calls `f_700183bb94` to run... | I |
| `0x7000f5de60` | when the byte at `+0x17e` is set, looks up "`LineUp_Table`" (name at `+0x4b6`) and refills the pointe... | C |
| `0x7000f5df70` | adjustor thunk: this -= `0x98` then tail-calls the LineUp_Table method `f_7000f5de60` | C |
| `0x7000f5df78` | virtual update gated by `+0x17d`, calls `f_70000a7fa0` | I |
| `0x7000f5e2e0` | substitution validator: shows the error/confirm text ("`Cannot sub for Pitcher.`", "... | C |
| `0x7000f5f714` | adjustor thunk: this -= `0x98` then tail-calls `f_7000f5df78` | I |
| `0x7000f5f71c` | constant virtual returning 1 (true) at vtable `0x70021e0300` slot 14 | I |
| `0x7000f5f724` | constant virtual returning 1 (true) at vtable `0x70021e03a0` slot 27 | I |
| `0x7000f5f72c` | constant virtual returning 1 (true) at vtable `0x70021e0300` slot 13 | I |
| `0x7000f5f734` | constant virtual returning 1 (true) at vtable `0x70021e03a0` slot 26 | I |
| `0x7000f5f73c` | indexes the pointer table at `+0x158` with the byte at `+0x17e` and returns that entry | I |
| `0x7000f5f74c` | indexes the pointer table at `+0xc0` with the byte at `+0xe6` and returns that entry | I |
| `0x7000f5f75c` | looks up unit by `+0x174`, fills fields via `f_700184abb4` | I |
| `0x7000f5f900` | refreshes the "`LineUp_Table`" rows: reads the row count at `+0x174` and rebuilds the entries throu... | C |
| `0x7000f5fc10` | tests pointer bit 7 of `+0x25` and `+0x20`+11 bound | I |
| `0x7000f5fc80` | substitution builder keyed on `+0x174`, calls `f_700184b3a0` | I |
| `0x7000f60120` | selects the exit animation ("`ACT_Exit_Substitution`", "`ACT_Exit_Sub_Offense`", "... | C |
| `0x7000f60218` | resolves lineup object `+0x660` and rebuilds list | I |
| `0x7000f6052c` | resolves unit at `+0x174`, calls `f_7000d81dd8`, returns 9 | I |
| `0x7000f6086c` | resolves unit at `+0x174`, calls `f_700184abb4`, returns 9 | I |
| `0x7000f60b90` | builds text lines for unit `+0x174` via `f_700184a010` | I |
| `0x7000f60fec` | if arg nonzero, compares `+0x16c` and calls `f_700184abb4` | I |
| `0x7000f61090` | builds text from `+0x998` lookup via `f_700184a010` | I |
| `0x7000f6118c` | registers handle `0x195` via `f_70005e8834` and `f_70005e6b40` | I |
| `0x7000f611f8` | returns the address of the "`Substitution`" title string at `+0x932` | C |
| `0x7000f61204` | writes a three-word pair at `x8` from `+0xab8` and `+0x718` (pointer, zero, object word) | I |
| `0x7000f61228` | returns the 32-bit row count at `+0x174` (substitution line-up table) | I |
| `0x7000f61230` | stores `x1` into the pointer field at `+0xc8` | I |
| `0x7000f61238` | returns the 32-bit field at `+0xdc` | I |
| `0x7000f61240` | stores `x1` into the pointer field at `+0x30` | I |
| `0x7000f61248` | operator-delete stub for vtable `0x70021e04d0`: tail-calls free on `x0` | C |
| `0x7000f6124c` | slot 2 of vtable `0x70021e04d0`: compares `+0x18` with `x3` then tail-calls the container insert f_7000... | I |
| `0x7000f612d8` | guarded virtual dispatch through `x1` when `x1`, its `+0xc0` pointer and the `+0x18` key pass (vtable 0x7... | I |
| `0x7000f61328` | returns the pointer field at `+0x18` (vtable `0x70021e04d0` slot 4) | I |
| `0x7000f61330` | constant virtual returning 1 (true) at vtable `0x70021e04d0` slot 5 | I |
| `0x7000f61338` | vtable `0x70021e0510` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f6135c` | adjustor thunk of vtable `0x70021e0510`: this = `+0x10` + (`+0x20` >> 1), optional vtable add, dispatch... | I |
| `0x7000f61378` | operator-delete stub for vtable `0x70021e0538`: tail-calls free on `x0` | C |
| `0x7000f6137c` | adjustor thunk through the `+0x10`/`+0x20` pair; the body holds 2 unreachable trap sites | I |
| `0x7000f613a0` | tail-calls `f_7000f613b0`, which builds the player card's `"PLAYER_ETEAM"` logo element | C |
| `0x7000f613b0` | builds the player-card element table ("`LOGO`", "`PLAYER`", "`PLAYER_TEAM`", "`PLAYER_ETEAM`") th... | C |
| `0x7000f61580` | builds widget via `f_7000df0e34` and `f_70010ad2c0` | I |
| `0x7000f616dc` | constructor: clears fields, registers sound `0x7b`, tail `f_7000dc8610` | I |
| `0x7000f617a0` | custom team transition: runs the `PLAY_MOVIE` / `PLAY_MOVIE_LOOP` / `SET_MOVIE_NAME` commands and... | C |
| `0x7000f619dc` | deleting destructor: calls `f_7000f617a0` then free | I |
| `0x7000f61a00` | slot-2 teardown of the transition object: zeroes `+0x18`/`+0x38` and runs the container destructors f... | I |
| `0x7000f6203c` | sets the transition state field at `+0x58` to 2 and returns 0 | I |
| `0x7000f6204c` | clears `+0x58` and calls `f_70010ad2c0`/`f_70010b04bc` | I |
| `0x7000f6206c` | atoi argument then tail `f_7000899ae4` with float zero | C |
| `0x7000f620d8` | sets or clears bit 3 of the flag dword at `+0x4e0` of the object at `+0x18`, depending on whether it... | I |
| `0x7000f621dc` | handles the three transition exit codes `0x7a`/`0x7b`/`0x7c` and plays the "`ACT_EXIT`" animation | C |
| `0x7000f622dc` | gated on `+0x58`, calls `f_70010ad2c0` and tail `f_70003d3d50` | I |
| `0x7000f624dc` | empty function, 5 lines: prologue and return only (vtable `0x70021e0560` slot 3) | I |
| `0x7000f624e0` | operator-delete stub for vtable `0x70021e05e0`: tail-calls free on `x0` | C |
| `0x7000f624e4` | empty function, 5 lines: prologue and return only (vtable `0x70021e05e0` slot 4) | I |
| `0x7000f624e8` | empty function, 5 lines: prologue and return only (vtable `0x70021e05e0` slot 5) | I |
| `0x7000f624ec` | vtable `0x70021e0640` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f62510` | adjustor thunk of vtable `0x70021e0640`: this = `+0x10` + (`+0x20` >> 1), optional vtable add, dispatch... | I |
| `0x7000f6252c` | vtable `0x70021e0668` slot 1: call `f_700088feb8` then tail-call the container teardown `f_70008b8530` | I |
| `0x7000f62550` | virtual-call thunk: shifts the offset at `x0+0x20`, adds it to the vtable pointer at `x0+0x10` and di... | I |
| `0x7000f6256c` | tail-calls `f_70003d3d50` on the `GameAudio` sub-object at `x2+0x6e0` with length `0x80` and flag 1 | C |
| `0x7000f62584` | constructor: calls `f_7000dc8fb0`, installs vtable, `f_70003d4110` | I |
| `0x7000f62608` | destructor: calls five dtor helpers then tail `f_70003d3d70` | I |
| `0x7000f62660` | deleting-destructor slot 1: runs the class destructor `f_7000f62608`, then tails `f_70003d3d70` for b... | I |
| `0x7000f62684` | virtual update gated by `+0x10` byte, calls `GameUniScorer` | C |
| `0x7000f62980` | on the `Pause Menu` event, sets -1.0f and passes the `+0xe22` field to the `SCREAM` audio call f_7001... | C |
| `0x7000f629b0` | sets the byte at `+0x411` of the object at `x2` to 1 | I |
| `0x7000f629bc` | passes `+0x414` to `f_70003eb818` and tests state 1 | I |
| `0x7000f62a0c` | event `0x164` ("`Sub Pitcher - Game Audio`") handler: tests the byte at `x1`+1, then builds a name vi... | C |
| `0x7000f62a80` | event `0x183` handler: reads the float at `x1+0xc`, checks the `+0x345` flag and plays the... | C |
| `0x7000f62b7c` | event `0x182` handler: compares the float at `x1+0x18` and plays the `FIELDER_CATCH` /... | C |
| `0x7000f62d80` | `SCREAM` audio update: calls `f_7001aa1d70` then `f_70003e9a18` | C |
| `0x7000f63100` | calls the virtual at vtable`+0xc8`, then unless the counter at `x20` is 1 passes the `+0x560` object to... | I |
| `0x7000f63164` | registers `+0x3a0` and `+0x3d8` with `f_70003d3e5c` | I |
| `0x7000f6319c` | compares 12 bytes at `x1+0xea2` with "`<HR_EMITTER>`" after checking the value at `x1+0x10` is 1 or 2 | C |
| `0x7000f631fc` | slot 3 virtual: if the byte at `+0x46` is set, resolves `f_7000dcccc4`/`f_70003e53e0` and forwards to t... | I |
| `0x7000f63288` | slot 4 virtual: zeroes the `+0x828` pointer and runs the audio start/stop calls `f_70003e9eb0` and f_... | I |
| `0x7000f6343c` | slot 6 virtual: gated by the byte at `+0x46`, calls `f_70003ec150` and forwards a non-null result to... | I |
| `0x7000f63478` | slot 8 virtual: single tail call to `f_7000dcdb88`, nothing else | I |
| `0x7000f6347c` | slot 5 virtual: calls `f_7000dcd518`, checks the `+0x390` byte and the `+0x820` pointer, then tails f_7... | I |
| `0x7000f63670` | copies state with memcpy and calls `f_7000d6a02c` | C |
| `0x7000f63c44` | serialises a block with strcpy, memcpy and memset | C |
| `0x7000f63dc0` | `HomeRunSoundTaskClass` entry: stores the `x9+0x6e3` name pointer at `+0x28` and compares the sound id... | C |
| `0x7000f63f14` | `HomeRunSoundTaskClass` slot 4: compares the ids at `x1+0xb0` and `+0xf8` against 1, then calls f_70003... | C |
| `0x7000f6402c` | sound-task timer: compares the two floats at `+0x30`/`+0x34`, zeroes `+0x30` when not greater, and retu... | I |
| `0x7000f6404c` | `HomeRunMarkerSoundTaskClass` entry: stores the `x9+0x909` name at `+0x28` and compares the sound id at... | C |
| `0x7000f641a0` | `HomeRunMarkerSoundTaskClass` slot 4: compares the ids at `x1+0xb0` and `+0xf8` against 4 and calls f_7... | C |
| `0x7000f642b8` | marker sound-task timer: same `+0x30`/`+0x34` float compare, clearing `+0x30` when not greater and retu... | I |
| `0x7000f642d8` | deleting destructor: calls `f_70003d4138` then free | I |
| `0x7000f642fc` | deleting destructor: calls `f_70003d4138` then free | I |
| `0x7000f64320` | lazily creates the "`PlayByPlay_Griffey`" object and stores it in the `+0x228` slot of the script o... | C |
| `0x7000f6437c` | installs base vtable from `+0x760` and calls `f_70003e53f0` | I |
| `0x7000f643ac` | slot 0 of the KG_Welcome vtable: single tail call to `f_70003e5418` | C |
| `0x7000f643b0` | slot 1 destructor of the KG_Welcome object: calls `f_7000f643ac` then the base destructor `f_70003d3d70` | I |
| `0x7000f643d4` | slot 2 init: writes the pair `0x100000001` at `+0x20`, clears `+0x9c`/`+0xa4` and calls `f_70005e6830` with... | I |
| `0x7000f64418` | registers sounds `0x239` and `0x11e` via `f_70005e6830` | I |
| `0x7000f64564` | slot 4 reset: calls `f_70003e5448` and re-initialises `+0x9c`, `+0xa4` and the `+0x20` pair | I |
| `0x7000f64594` | empty function, 5 lines: prologue and return only (4-byte body) | I |
| `0x7000f64598` | reads `+0x628` object, adds 2.0f, stores at `+0x28` | I |
| `0x7000f645d4` | copies int from `+0x8` to `+0x20` | I |
| `0x7000f645e0` | empty stub: no operations at all, 4-byte body that just returns | I |
| `0x7000f645e4` | constructor: zeroes `+0x9c`/`+0x9e`/`+0x2c`, calls `f_7000dcfcd4` | I |
| `0x7000f64788` | switches on opcode `0x60`/`0x61`, calls `f_70005e69d0` | I |
| `0x7000f647e8` | sets the byte flag at `+0x9d` of the object at `x2` to 1 | I |
| `0x7000f647f4` | picks one of the KG_Pos_Def_* position-defence lines from the virtual at vtable`+0x100` compared ag... | C |
| `0x7000f64930` | chooses between `KG_Pos_Off_HR` and `KG_Pos_Off_NDHR` from the `+0x120` value and the `+0x125` byte,... | C |
| `0x7000f649c0` | checks the `+0x9c` byte and calls `f_70003e83fc` with the "`KG_Pos_Def_Generic`" line, `x2` = 0, `x3` = 0... | C |
| `0x7000f64a80` | handles event codes `0xe1` and `0x144` by calling `f_7000dcd510` and building the "`GJJJJJGJGJJJGGJJJ`"... | C |
| `0x7000f64c24` | slot 3: loads the assets at `+0xf40` (id `0x1c`) and `+0xf48` (id `0x239`) with `f_70005e69d0`, then tails... | I |
| `0x7000f64d5c` | bounds argument by 8 then calls `f_7000dcfcd4` | I |
| `0x7000f64e0c` | plays "`KG_Welcome`" when the float at `+0x28` is above zero, pulling the object at `+0x628` | C |
| `0x7000f64e84` | lazily registers the "`PlayByPlay_RF_RF`" handler in the `+0x228` slot, creating it once | C |
| `0x7000f64ee0` | initialises `+0x3850` header then tail `f_7000f93e80` | I |
| `0x7000f64f28` | constructor: installs vtable and registers `+0x2fb0` sub-object | I |
| `0x7000f64f70` | destructor-shaped slot 1: calls `f_7000f64f28` (the map's slot 0 constructor) then the base destruc... | I |
| `0x7000f64f94` | PXP slot 31: "`DoIntroLineupLeadInPXP`" — branches on the `+0x2e4` state (`0x1d`), builds the intro l... | C |
| `0x7000f658e4` | PXP slot 29: large commentary handler that starts from the `f_7000dcfcd4` context and drives f_7000... | I |
| `0x7000f67148` | PXP slot 53: branches on the `+0x68` field and runs the commentary/score path over `f_7000d1cd98`, f_... | I |
| `0x7000f6990c` | PXP slot 54: gates everything on `f_7000e41840` returning non-zero, then runs the long commentary path | I |
| `0x7000f6bcec` | PXP slot 49: early-out on the `+0x42c` byte, then dispatches through `f_7000f9bad8` near the end | I |
| `0x7000f6d8fc` | PXP slot 22: tests the `+0x68` field and calls the engine helpers `f_700181c83c` and `f_7000fa1584` for... | I |
| `0x7000f6daf0` | PXP slot 67: `StealRunnerGoes` steal commentary; builds a tagged record and dispatches a virtual... | C |
| `0x7000f6ddc0` | PXP slot 72: hit-prediction call path with `HitPredictionGRD` / `HitPredictionRISPThirdTwoOuts` /... | C |
| `0x7000f706b0` | PXP slot 71: "`BaseResultOut`" result handler; calls `f_7000dcfcd4` then `f_7000206020` and the score... | C |
| `0x7000f71d50` | PXP slot 70: sibling of the `BaseResultOut` handler with the same callees, building a `0xfffffffcfff`... | I |
| `0x7000f73410` | gated on argument 4, calls `f_7001442e18` for big update | I |
| `0x7000f7347c` | PXP slot 69: takes the high 32 bits of `x1`, calls `f_7000d1cd98`, then `f_7000206020` with the packed... | I |
| `0x7000f73988` | PXP slot 68: reads the `+0xa4` counter and drives `f_700183f6e4` and `f_7000dd2674` through the play-re... | I |
| `0x7000f74440` | PXP slot 17: "`Strikeout`" commentary branch; tests the `+0x68` field and clears two 8-byte stack s... | C |
| `0x7000f75848` | PXP slot 18: packs the constant `0x5e` / `0xb00000000` into a stack record and calls the five PXP sou... | I |
| `0x7000f75990` | PXP slot 63: turns the `+0x68` compare into two boolean flags, then calls `f_700181c83c` and `f_700032`... | I |
| `0x7000f75c2c` | PXP slot 64: builds a stack record tagged `0x66`, dispatches the engine virtual and calls `f_7000fa10f4` | I |
| `0x7000f75cec` | PXP slot 65: reads the `+0x2f4` field as argument, calls `f_7000fa0e38` with record tag `0x4e`, then a... | I |
| `0x7000f75d54` | PXP slot 66: reads `+0x68` and runs a long block over `f_7000d16568`, `f_7000d19630` and `f_700181a81c` | I |
| `0x7000f76770` | PXP slot 16: `IntentionalWalk` handler; clears the walk script phrases via `f_70003d9494` on the +0... | C |
| `0x7000f76f40` | PXP slot 26: builds a record tagged `0x36`, reads the `+0x27c` field and calls `f_7000e4bfa8` / f_7000e... | I |
| `0x7000f76fc8` | PXP slot 73: forwards to the `+0x18` object's virtual at vtable`+0x10` with tag `0x30` and null arguments | I |
| `0x7000f77008` | PXP slot 76: tests `+0x68` and calls `f_7000f98d68` and `f_7000fa0e38` on the `+0x998` sub-object | I |
| `0x7000f77264` | PXP slot 77: dispatches the `+0x18` object's virtual and stores the result in the `+0x264` field | I |
| `0x7000f772c0` | PXP slot 81: builds a record tagged `0x72` with argument `0x25` and calls the four `f_7000f9`* PXP helpers | I |
| `0x7000f77430` | empty slot 85 of the `PXP_RF` vtable, 5 lines: no operations in the body | I |
| `0x7000f77434` | PXP slot 96: passes the `+0x3a8` field with record tag `0x39` and calls the five `f_7000f99`* handlers | I |
| `0x7000f77610` | PXP slot 95: `TagOutBetweenBases` play-result handler; calls `f_70016703f0` and `f_7001662598` | C |
| `0x7000f77bc8` | PXP slot 94: calls `f_700181c83c` on `+0x998`, then dispatches the virtual with the `+0x2e70` value | I |
| `0x7000f77c74` | PXP slot 93: record tagged `0x63`; calls `f_700032a130` and `f_7000f9d764` after the engine context call | I |
| `0x7000f77d80` | PXP slot 106: calls `f_700181c83c`, then from `+0x50` of the result `f_7000f995a8` and `f_7000f99674` | I |
| `0x7000f77e28` | PXP slot 107: takes the virtual at vtable`+0x1c0` and compares it against the `+0x6b8` field at the end | I |
| `0x7000f7804c` | PXP slot 105: `CatchLinerInfielder` result handler; 423 operations, one unreachable trap site | C |
| `0x7000f78840` | PXP slot 98: calls the virtual at vtable`+0x1c0` then the `f_7000f9e`* helpers for the fielding result | I |
| `0x7000f78eb8` | PXP slot 97: with `+0x68` tested, uses the `+0xda0` object and calls `f_7000e4b258` and `f_7000f9cd7c` | I |
| `0x7000f7904c` | PXP slot 99: sets up the 0xe / `0x39` constants and runs the `f_7000e41810` plus `f_7000f9db28` result... | I |
| `0x7000f7956c` | PXP slot 118: stashes `x1`..`x4` and calls `f_70002803f0` / `f_7000281480` then `f_7000faa2a8` | I |
| `0x7000f79674` | thunk: forwards to the `+0x18` object's virtual at vtable`+0x10` with the `+0x3850` buffer and the `+0x2`... | I |
| `0x7000f7969c` | empty slot 116 of the `PXP_RF` vtable: 4-byte body, returns immediately | I |
| `0x7000f796a0` | empty slot 115 of the `PXP_RF` vtable: no operations in the 4-byte body | I |
| `0x7000f796a4` | PXP slot 114: loads the `+0x660` object and calls `f_70000c38a0` before the engine context call | I |
| `0x7000f797bc` | PXP slot 112: calls the virtual at vtable`+0x1c8`, then again the engine context, then `f_7000d16568`... | I |
| `0x7000f79960` | PXP slot 113: forwards to the `+0x18` object's virtual at vtable`+0x10` with tag `0x84` | I |
| `0x7000f799ac` | PXP slot 89: record tagged `0x1e` running `f_7000f9e648` / `f_7000f9e6ec` with `f_7000e4b258` | I |
| `0x7000f79c98` | PXP slot 111: record tagged `0x85`, tests `+0x68` and calls `f_7000f995a8` and `f_7000e43c00` | I |
| `0x7000f79d8c` | PXP slot 110: reads the `+0x1c` field of `x1` and the `+0xda0` object, then `f_7000f9e618` and `f_7000f986f8` | I |
| `0x7000f79ed0` | PXP slot 109: same argument-stash shape as slot 118 but finishing in `f_7000dd9d48` after `f_7000280`... | I |
| `0x7000f79fc8` | PXP slot 124: record tagged `0x26`, derives a boolean from `+0x68`, calls `f_7000e4b978` and `f_7000e4b258` | I |
| `0x7000f7a04c` | PXP slot 125: reads `+0x4c0` and the float at `+0x4c4`, then calls the `f_7000e4b`* sound helpers with... | I |
| `0x7000f7a110` | PXP slot 108: keys on `+0x68` and calls `f_70000c1230` and `f_7000329ec4` on the `+0x998` sub-object | I |
| `0x7000f7a448` | PXP slot 92: two booleans from `+0x68` and the `f_7000e44f4c` / `f_7000f9e4e4` / `f_7000fa1584` call chain | I |
| `0x7000f7a650` | PXP slot 91: `CatcherBlockInfoHandler` — reads the `+0x487` byte and calls `f_70000c1230` and f_70003... | C |
| `0x7000f7aa50` | PXP slot 90: takes the `+0x258` value through `f_7000d42e6c` and dispatches tag `0x37` | I |
| `0x7000f7aad4` | PXP slot 88: reads the `+0x68` state and runs `f_7000d1ea3c` and `f_7000349ad8` for the `+0x998` sub-object | I |
| `0x7000f7ad60` | PXP slot 87: pulls the `+0x6a8` manager's `+0x1730` field and calls `f_70016703f0` and `f_700165c5a8` | I |
| `0x7000f7afd8` | PXP slot 86: `HitByPitch` event handler; builds a `0x70`-tagged stack record and calls `f_7000fa20a4` | C |
| `0x7000f7b34c` | PXP slot 84: `SubPitcher` handler; reads `+0x320`, takes `x29-0x8` as an out pointer and calls f_7001... | C |
| `0x7000f7c09c` | PXP slot 83: calls the virtual at vtable`+0xe8` and passes the result to `f_7000e44008` and `f_7000f9952c` | I |
| `0x7000f7c2b4` | PXP slot 82: packs the `+0x174` and `+0x84` fields into a record tagged `0x2c` and dispatches it | I |
| `0x7000f7c328` | PXP slot 80: reads `+0x68`, then drives `f_700183f6e4` and `f_7000f97410` for the play result | I |
| `0x7000f7c764` | PXP slot 78: two flags from the `+0x68` compare, then `f_7000f995a8` / `f_7000f9956c` forward the result | I |
| `0x7000f7c938` | PXP slot 79: `+0x68` gate then `f_7000e45140` and `f_700183f6e4` in the long play-result path | I |
| `0x7000f7d308` | PXP slot 75: tests `+0x68`, calls the virtual at vtable`+0x30`, then `f_7000e4b7b4` | I |
| `0x7000f7d55c` | PXP slot 74: 479-line sibling handler that calls `f_7000dd2674` and `f_7000f9952c` and saves six vect... | I |
| `0x7000f7dc7c` | clears the byte flag at `+0x45f` of the `PXP_RF` object | I |
| `0x7000f7dc84` | PXP slot 23: the large entry that begins with `f_70003d08b8` / `f_70003de770` and runs 1981 further o... | I |

</details>
<details>
<summary><code>0x7000f80000</code> to <code>0x7000fbffff</code> · 556 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000f800a4` | PXP slot 24: biggest result handler in this batch (3302 lines, 2 traps), starting from `f_7000e43d`... | I |
| `0x7000f832a0` | PXP slot 28: 1206-line handler that ends by reading the 16-bit value at `+0x30` of the stack record | I |
| `0x7000f844a8` | PXP slot 21: `PitcherHit` handler; early-out on the `+0x402` byte and reads the float at `+0x4fc` | C |
| `0x7000f846a8` | PXP slot 61: the `PxPHitResultFoul` stop path that clears the hit-result event buffer | C |
| `0x7000f84d10` | PXP slot 33: early-outs when the `+0x433` or `+0x3e6` bytes are set, otherwise runs the `f_7000e45cf8`... | I |
| `0x7000f84f20` | PXP slot 19: `BaseHitOutfield` handler; gated on `+0x433`/`+0x3e2` and ends storing `x24` into `+0x3f2` | C |
| `0x7000f85fa8` | PXP slot 38: keys on `+0x68` and the `+0x118` bit-1 test, calling `f_7000e45140` and `f_7000e45764` | I |
| `0x7000f862ac` | empty slot 27 of the `PXP_RF` vtable: 4-byte body with no operations | I |
| `0x7000f862b0` | PXP slot 37: takes the `+0x660` object and runs the six fielding-info calls starting with `f_70000c1230` | I |
| `0x7000f86e3c` | PXP slot 36: zeroes the 16-bit field at `+0x44e` and calls `f_7000fa2140` and `f_7000fab27c` | I |
| `0x7000f87020` | PXP slot 34: requires the `+0x3530` pointer and the `+0x3cd` / `+0x10` bytes before running 861 operati... | I |
| `0x7000f87f64` | PXP slot 35: sibling of slot 34 with the same `+0x3530` / `+0x3cd` / `+0x10` guard and the `f_70018450e8`... | I |
| `0x7000f888a8` | PXP slot 14: guards on the `+0x416` and `+0x402` bytes and calls `f_70016703f0` then `f_70005e6b40` | I |
| `0x7000f88b28` | PXP slot 55: `Misplay` handler; reads the float at `+0x4bc` and writes `+0x240` and `+0x1e0` | C |
| `0x7000f897d4` | PXP slot 20: gates on the `+0x477` byte and reads `+0x1dc` / `+0x118` before `f_7000e4bb50` and `f_7000e4878c` | I |
| `0x7000f89d6c` | PXP slot 44: spills `x4`/`x5` to the stack, tests `+0x68` and calls `f_7000e44f4c` and `f_7000fa1584` | I |
| `0x7000f8a0c0` | PXP slot 39: `StealResultThrow` handler, entered only when `+0x204` is not 1; calls `f_7000e42b9c` | C |
| `0x7000f8a7f0` | PXP slot 43: `RunnerScores` / `RunnerScoresWinning` scoring commentary handler, 966 operations | C |
| `0x7000f8b8e0` | PXP slot 45: `+0x68` gate and a long `+0x998` block; 1511 lines and 2 trap sites | I |
| `0x7000f8cef0` | PXP slot 42: when `x3` is not 4 it runs 1230 operations ending in `f_7000ddded8` with the `+0x130` half... | I |
| `0x7000f8e55c` | PXP slot 32: `CatchFly` handler; 748 operations, calls `f_7000dda5f0` | C |
| `0x7000f8f330` | PXP slot 46: calls the virtual at vtable`+0x1c0` then `f_7000fa1584` and `f_7000f9956c` across 522 oper... | I |
| `0x7000f8fc30` | PXP slot 104: `+0x68` gate, then `f_7000f995a8` and `f_7000e4b978` on the `+0x998` sub-object | I |
| `0x7000f90034` | PXP slot 103: `FieldedBall` handler; calls `f_7000d1cd78` first and clears the `+0xb4` stack slot | C |
| `0x7000f9043c` | PXP slot 102: 171-line handler; `+0x68` test then `f_7000f98d68` and `f_7000f98d9c` | I |
| `0x7000f906cc` | PXP slot 101: `GreatStop` handler; loads the `+0xda0` object and calls `f_7000e467b8` | C |
| `0x7000f90934` | PXP slot 100: reads `+0x68`, then `f_7000dd9d48` and `f_7000e43c00` for the `+0x998` block | I |
| `0x7000f90bf4` | PXP slot 48: record tagged `0x41` running the same `f_7000e41810` / `f_7000f9db28` path as slot 99 | I |
| `0x7000f90f40` | PXP slot 57: calls the virtual at vtable`+0x30` then the manual-fade helpers `f_70003de770` and f_700... | I |
| `0x7000f9138c` | thunk: when the `+0x3a8` value is non-negative, forwards to the object at `+0x228` and its virtual at... | I |
| `0x7000f913b0` | PXP slot 59: early-out on the `+0x43e` byte, otherwise `f_7000dd5544` and `f_7000f995a8` | I |
| `0x7000f917f0` | PXP slot 56: scans the table at `x26` with (`x27`<<2) indexing for entries 1..7 and calls `f_700184b3a0` | I |
| `0x7000f91bc8` | PXP slot 60: indexes the object at `x0` by (`x1`&1)<<3 and calls `f_7000d16568` then `f_7000d199c0`; 3 traps | I |
| `0x7000f92200` | PXP slot 41: only when `+0x394` is 1, runs the `f_700032a7e4` / `f_7000e440f4` path and `f_70005e6b40`(0x... | I |
| `0x7000f92614` | PXP slot 40: gates on the `+0x3d5` byte and calls `f_7000ed2780`, `f_7000ed5528` and `f_70018450e8` | I |
| `0x7000f92ae8` | copies a `0x20`-byte block from `x1` into the `+0x2fe8` / `+0x2ff0` / `+0x2ff8` fields of the object at `x0` | I |
| `0x7000f92b8c` | PXP slot 15: calls `f_700181c83c` on `+0x998`, then `f_70005e6b40` with the `+0x388` value | I |
| `0x7000f92c04` | PXP slot 5: single tail call to the fielder-missed-catch handler `f_7000e472cc` | I |
| `0x7000f92c08` | PXP slot 10: audio-bank loader for `PXP_RF` — returns 0 when `f_70000a7fa0` reports already loaded,... | C |
| `0x7000f92d50` | `PxP` handler dispatching via `f_7000e488fc` No Doubt Home Run | C |
| `0x7000f937c8` | switches on 16-bit opcode `0x51`/`0xd2`/`0x284`, tail `f_70003df4b8` | I |
| `0x7000f93834` | `PXP_RF` id mapper: compares the 16-bit id at `+0x8` with `0x22d` / `0x2a7` / `0x35d` and returns a code, 0... | C |
| `0x7000f93a40` | slot 119: pushes the three fields at `x1+0x10` / `+0x18` / `+0x20` into the `+0x18` object via three f_70... | I |
| `0x7000f93a94` | slot 12 `ReloadSaveData`: re-reads `PXP_RF_SAVE.BIN` through `f_70003d5ea0` with a `__cxa_guard_acqu`... | C |
| `0x7000f93ca8` | slot 13: saves the `pxpSave` block into `PXP_RF_SAVE.BIN` via `f_70003d5aa0`, tagged with the 1.2.1... | C |
| `0x7000f93dbc` | slot 126: when `x1` is `0x170` and the word at `x2`+0 is zero, tails the manual-fade helper `f_70003df4b8` | I |
| `0x7000f93e7c` | empty slot 127 (last) of the `PXP_RF` vtable: no operations, 4-byte body | I |
| `0x7000f93e80` | resets `0x2e4`-byte buffer to `0xff` and sets `+0x3844`=19 | C |
| `0x7000f93eb8` | slot 122: with the `x2` flag bit set, calls `f_70003e5560` and then `f_70003dffac` using the `+0x472` byte | I |
| `0x7000f93f58` | slot 121: divides the low word of `x2` by the `0x623f0000a771` constant and passes the quotient with... | I |
| `0x7000f93fc8` | slot 120: takes the high word of `x2`, calls `f_7000e41a00`, then the fade and text helpers `f_70003df`... | I |
| `0x7000f94700` | slot 123: pitcher-intro script handler for the Pitcher Intro clear phrases and the HALF `INNING`... | C |
| `0x7000f96ee0` | extracts bitfield from `+0x254` and clamps to `0xc35` | I |
| `0x7000f96ef8` | reads vector at `+0x180` and clamps count to `0xc35` | I |
| `0x7000f96f74` | calls `f_70019c7290`/`f_70019c7c24` and tests `+0x4` sign | I |
| `0x7000f96fb0` | calls `f_70006d69e0`, masks 16 bits, clamps to `0x13` | I |
| `0x7000f96fd4` | returns whether `+0x328` equals argument when nonnegative | I |
| `0x7000f96fe8` | queries `f_7001822a34` and calls `f_7000e41810` | I |
| `0x7000f97084` | toggles state via `f_7000dd4280`/`f_7000dd41dc` after `f_7000dcfcd4` | I |
| `0x7000f9713c` | similar state toggling via `f_7001822db0` after `f_7000dcfcd4` | I |
| `0x7000f971fc` | calls `f_7000dd4280` then `f_7000dd41dc` on state object | I |
| `0x7000f972b0` | handles table index arg, calls `f_7000674f9c` and `f_700181c83c` | I |
| `0x7000f97360` | tests state via `f_7000dd4280` and returns 3 | I |
| `0x7000f97410` | forwards two args to `f_7000dd4280` and returns bit 0 | I |
| `0x7000f97444` | when `f_7000f974c0` returns 3, calls `f_70007464c8` | I |
| `0x7000f974c0` | classifies game state via `f_70008e0510` and `f_7000d1b870` | I |
| `0x7000f976bc` | clamps argument to at most 3 | I |
| `0x7000f976cc` | clamps argument to at most 4 | I |
| `0x7000f976dc` | indexes `+0x818` object by `f_7000d1e7b8` result | I |
| `0x7000f9772c` | clamps argument between 1 and 27 | I |
| `0x7000f97748` | keeps argument when 2 or 3, else fallback | I |
| `0x7000f97760` | `PxP` intro dispatcher calling `f_70006e2b10` when `+0x428` set | I |
| `0x7000f979ec` | tail `f_7001812590`(`0xffff`,`0xffff`) when `+0x428` set | I |
| `0x7000f97a08` | classifies `+0x314` counter as above 10 | I |
| `0x7000f97a30` | loops entries comparing via `f_700183bb44`, returns match | I |
| `0x7000f97aa8` | returns `+0x68` of `+0x6b8` object clamped to 4 | I |
| `0x7000f97ac8` | picks table `0xd6f` or `0x6ae` and clamps byte to 4 | I |
| `0x7000f97afc` | returns table entry `+0xea8`[index] for index at most 18 | I |
| `0x7000f97b1c` | gated by `+0x428`, calls `f_700183eafc`(`0x54`) then `f_7000f97b64` | I |
| `0x7000f97b64` | computes float tier from `f_700185a230` against 9.0 | I |
| `0x7000f97e7c` | computes float tier from `f_700185a230` against 5.0 | I |
| `0x7000f97fa8` | calls `f_700066cdf0` then `f_700185c230` and `f_7000455dc0` | I |
| `0x7000f9807c` | returns low 7 bits of 16-bit field `+0x2` | I |
| `0x7000f98094` | tests bits 16-22 of `+0x0` against `0xe0000` | I |
| `0x7000f980b4` | compares bitfields of `+0x0` bits 23-28 vs 12-15 | I |
| `0x7000f980d8` | extracts bits 23-28 of `+0x0` | I |
| `0x7000f980f0` | extracts bits 12-15 of `+0x0` | I |
| `0x7000f98108` | converts speed bitfields of `+0x0` to float | I |
| `0x7000f981b8` | scales bitfield of `+0x0` and truncates to int | I |
| `0x7000f98250` | calls `f_700066cdf0` then `f_700185c230`/`f_7000455dc0` | I |
| `0x7000f98324` | same helper: `f_700066cdf0` then `f_700185c230` float result | I |
| `0x7000f98504` | tests state byte `+0x8` against 11 or 13 | I |
| `0x7000f9855c` | classifies float at `+0x560` against 16.0 and 0 | I |
| `0x7000f985a0` | returns a 0..3 code by comparing a float against 20.0 | I |
| `0x7000f986b0` | returns 1 or 2 from two float comparisons with 20.0 | I |
| `0x7000f986d0` | returns 2 when `+0x3f7` set, else tests `+0x394` | I |
| `0x7000f986f8` | clamps argument `x1` into the range 0..2 | I |
| `0x7000f98714` | table lookup at `+0xd8c` for index up to 22 | I |
| `0x7000f98734` | queries `f_7001824b74`(5) and maps `0x4f`..`0x63` | I |
| `0x7000f9879c` | tests `f_7001824b74`(6) result for 2 or 3 | I |
| `0x7000f987dc` | for `x1` up to 8 selects entry from table at `+0x14d4` | I |
| `0x7000f98988` | clamps unsigned 16-bit argument up to at least 13 | I |
| `0x7000f9899c` | returns low 16 bits of `x1` if under 4, else 4 | I |
| `0x7000f989b0` | clamps unsigned 16-bit argument up to at least 6 | I |
| `0x7000f989c4` | clamps unsigned 16-bit argument up to at least 11 | I |
| `0x7000f989d8` | clamps unsigned 16-bit argument up to at least 31 | I |
| `0x7000f989ec` | returns low 16 bits of `x1` if under 4, else 4 | I |
| `0x7000f98a00` | clamps unsigned 16-bit argument up to at least 7 | I |
| `0x7000f98a14` | clamps unsigned 16-bit argument up to at least 11 | I |
| `0x7000f98a28` | loads object through `+0x820` and compares bytes `+0x6b3`/`+0xd74` | I |
| `0x7000f98a4c` | checks global flag `+0x483`, returns value or its complement | I |
| `0x7000f98a88` | clamps global field `+0x468` into 0..4 | I |
| `0x7000f98ab8` | table lookup at `+0xde8` for `f_70000aa3f0` result up to 2 | I |
| `0x7000f98af4` | queries `f_7001824b74`(`0x3f`) and returns 1 or 2 | I |
| `0x7000f98b18` | branches on `f_7001824b74`(`0x13`)==4 then builds state | I |
| `0x7000f98d68` | reads value via `f_70018659a8`/`f_7001865984`, clamps negative to 0 | I |
| `0x7000f98d9c` | tests `x1` through `f_70018659a8`/`f_70018658ec`, then `f_7000dd8cb0` | I |
| `0x7000f98e00` | reads `+0x37c` and returns 1 or the value | I |
| `0x7000f98e1c` | compares count from `f_7000203b5c`(0), then walks `f_7000329ecc` | I |
| `0x7000f98eb0` | maps low byte of `x1` range 0..7 to 7 or 8 | I |
| `0x7000f98f60` | indexes a 7-way branch by `f_7000e48eb0` minus one | I |
| `0x7000f991b0` | loads `+0x660` object, calls `f_70000c1230` with 3 | I |
| `0x7000f993f8` | resolves `+0x660` object via `f_70000c4720`, counts with `f_7000329ecc` | I |
| `0x7000f9952c` | reads signed 16-bit `+0x9c` and clamps negative to 0 | I |
| `0x7000f9956c` | forwards to `f_7000dd8c10` after `f_7000dcfcd4`, clamps negative | I |
| `0x7000f995a8` | branches on `f_7001824b74`(`0x13`) and walks objects at `+0x0` | I |
| `0x7000f99674` | returns the low 7 bits of field `+0x84` | I |
| `0x7000f996b4` | extracts 7-bit field from `+0x74`, maps `0x41`..`0x54` | I |
| `0x7000f996e4` | extracts 4-bit field from `+0x74` and tests 1..8 | I |
| `0x7000f99744` | reads `+0xda8` pointer and sign-selects `f_70018263f8` result | I |
| `0x7000f997e4` | extracts 4-bit field at `+0x20`, returns value or value-1 | I |
| `0x7000f99824` | tests nibble of `+0x20` but returns 0 unconditionally | I |
| `0x7000f99848` | queries `f_70000a8dd0`, else resolves object via `f_70018450e8` | I |
| `0x7000f998ec` | extracts 12-bit field from `+0x8c` and compares `0x7ce` | I |
| `0x7000f9992c` | branches on `f_7001824b74`(`0x13`)==6 and calls `f_700065c1f0` | I |
| `0x7000f999a4` | extracts 6-bit field from `+0x74`, defaults to `0x15` | I |
| `0x7000f999e0` | reads header `+0x70` then formats via `f_700183aa1c`/`f_70003e92f4` | I |
| `0x7000f99a84` | queries `f_7001824b74`(`0x13`) then `f_7000e41810` and `f_70003e92f4` | I |
| `0x7000f99aec` | extracts 7-bit field from `+0x8c` and tests `0x76` | I |
| `0x7000f99b48` | indexes table `+0xcca` by `x1` and `x2`, calls `f_700032a000` | I |
| `0x7000f99c80` | loads `+0x660` object, calls `f_700032a7e4` and `f_700032af00` | I |
| `0x7000f99d60` | for `x1` equal 6 tests field `+0xa4` against `0x32` | I |
| `0x7000f99db4` | dispatches virtual at `+0x208` and returns `0x12` by default | I |
| `0x7000f9a030` | calls virtual at `+0x208` and returns a boolean | I |
| `0x7000f9a0b4` | extracts 7-bit field `+0x76` and maps `0x12`..`0x2f` | I |
| `0x7000f9a11c` | clamps argument `x1` into `0x12`..`0x2f` | I |
| `0x7000f9a138` | divides (`+0x2f4` minus 1) by 11 and indexes bytes | I |
| `0x7000f9a1bc` | divides (`+0x2f4` minus 1) by 11, defaults 0xb | I |
| `0x7000f9a234` | indexes byte table from `+0x2f4` and tests zero | I |
| `0x7000f9a2a8` | adds two floats, compares with zero, returns 0 or 4 | I |
| `0x7000f9a32c` | tests `+0x84`==3 then float `+0x55c` against 10.0 | I |
| `0x7000f9a3f4` | checks `+0x84`/`+0xa0` then float `+0x55c` against 25.0 | I |
| `0x7000f9a460` | grades a float on 30/20/14 thresholds, returns 0..3 | I |
| `0x7000f9a4d0` | compares float `+0x57c` against 0.1 and 3.0 | I |
| `0x7000f9a4f8` | converts float to int, divides by 15, wraps into `0x4b0`..`0x513` | I |
| `0x7000f9a568` | subtracts `0x4b0` from `x1` when above `0x513` | I |
| `0x7000f9a578` | tests whether `x1-0x5dc` stays within `0xd3` | I |
| `0x7000f9a588` | gated on `+0x42a`, calls `f_700185bcf0` and formats | I |
| `0x7000f9a6c4` | virtual call at `+0x30` then `f_700181a6bc` and `f_70018450e8` | I |
| `0x7000f9a74c` | tests `x1` via `f_70017cd44c` then `f_70017cd4c8`/`f_70017cd4fc` | I |
| `0x7000f9a7b8` | extracts 7-bit field from `+0x7c` and tests `0x40`/`0x10` | I |
| `0x7000f9a85c` | maps `x1` through a compare ladder into 0..6 | I |
| `0x7000f9a890` | maps `x1` values 1..3 to 0..3 | I |
| `0x7000f9a8b0` | clamps `x1` to 0..`0x83` behind flag `+0x428` | I |
| `0x7000f9a8d8` | maps `x1` to 0..4 using flag `+0x428` gates | I |
| `0x7000f9a924` | clamps `x1` into 0..0xa | I |
| `0x7000f9a940` | reads `+0x668`/`+0x66c` indexed by field `+0x68` | I |
| `0x7000f9a988` | adjusts `f_7000e43d54` result by subtracting `0x1d` | I |
| `0x7000f9a9b0` | indexes `+0x670` by `+0x68` flag or `f_7000e4a6b4` | I |
| `0x7000f9aa08` | maps `x1` through `0x64`/`0x50` compare ladder | I |
| `0x7000f9aafc` | uses 1<<`x1` bitmask and tests `x1` `0x31`/`0x77` | I |
| `0x7000f9ab7c` | queries `f_7001824b74`(`0x13`), resolves `x19` via `f_7000e4a178` | I |
| `0x7000f9ac44` | gated on `+0x428`, calls `f_700183aab0` and reads `+0x54` | I |
| `0x7000f9aca4` | reads stat `0x16` via `f_700183eafc`, maps above 4 to 3 | I |
| `0x7000f9ad10` | reads stat `0x16` and returns its int value plus one | I |
| `0x7000f9ad78` | when `f_7000f974c0` returns 1, reads stat via `f_700183eafc` | I |
| `0x7000f9add8` | branches on `f_7001824b74`(`0x13`)==6, formats via `f_700181c83c` | I |
| `0x7000f9b158` | returns flag `+0x428` or an `x1`==1 test | I |
| `0x7000f9b174` | maps signed 16-bit `x1` through `0xf9f`/`0xbb8` thresholds | I |
| `0x7000f9b240` | sign-extends low 16 bits of `x1` and selects on sign | I |
| `0x7000f9b258` | gated on `+0x42a`, reads player stats via `f_700183e8e0` | I |
| `0x7000f9b3b0` | gated on `+0x42a`, formats a player stat via `f_700183e8e0` | I |
| `0x7000f9b524` | compares `f_7000e4a7c4` float against 0.398 and 0.35 | I |
| `0x7000f9b5d0` | gated on `+0x42a`, dispatches on `f_7001824b74`(`0x13`) | I |
| `0x7000f9b788` | when `+0x428` clear, reads stat through `f_700183e8e0` | I |
| `0x7000f9b874` | converts `f_700183e8e0` stat to int, caps at 0xf | I |
| `0x7000f9b914` | gated on `+0x428`, reads stat via `f_700183e8e0` | I |
| `0x7000f9b988` | gated on `+0x42a`, queries `f_700183aab0` for a stat | I |
| `0x7000f9bad8` | checks `+0x428` then compares `f_700185a230` rate with 0.5 | I |
| `0x7000f9bc00` | computes a ratio from `f_700185a230` and returns up to `0x11` | I |
| `0x7000f9be38` | gated on `+0x428`, accumulates `f_700185a230` into a total | I |
| `0x7000f9bff8` | maps `x1` through `0x63`/`0x59`/`0x13` ladder to 0..9 | I |
| `0x7000f9c094` | maps `x1` through `0x45`/`0x3b` ladder to 0..7 | I |
| `0x7000f9c120` | reads flags `+0x2ec0`/`+0x2ec8` and field `+0x130` | I |
| `0x7000f9c16c` | forwards four arguments to `f_7000dd061c` | I |
| `0x7000f9c1fc` | reads stat `0x1c` via `f_700183eafc`, returns 0 or 1 | I |
| `0x7000f9c24c` | reads stat `0x32` as int when `+0x428` set | I |
| `0x7000f9c2bc` | reads stat `0x2b`, returns 0, 1 or 2 | I |
| `0x7000f9c34c` | clamps `x1` into 0..0xb | I |
| `0x7000f9c368` | tests whether `x1` exceeds 2, returns boolean | I |
| `0x7000f9c374` | clamps `x1` into 0..0xb | I |
| `0x7000f9c390` | reads stat 0xc as int via `f_700183eafc` | I |
| `0x7000f9c3d0` | caps `x1` at `0x1c` | I |
| `0x7000f9c3e0` | clamps `x1` to 0..`0x190` behind flag `+0x428` | I |
| `0x7000f9c408` | reads stat 0xa via `f_700183e8e0` and masks it | I |
| `0x7000f9c5b4` | maps `x1` through `0x135`/`0x12b` ladder, default 1 | I |
| `0x7000f9c6a0` | clamps `x1` to 0..`0x23` behind flag `+0x428` | I |
| `0x7000f9c6c8` | maps `x1` through 0xf/0x9/0x1 ladder | I |
| `0x7000f9c734` | divides `x1` by `x2` and compares quotient with 4 | I |
| `0x7000f9c77c` | divides by 3 via `0xaaab` magic, default 0xf | I |
| `0x7000f9c7d8` | clamps `x1` to 0..`0x23` behind flag `+0x428` | I |
| `0x7000f9c800` | maps `x1` through `0x27`/`0x22` ladder to 0..8 | I |
| `0x7000f9c89c` | clamps `x1` to 0..`0x19` behind flag `+0x428` | I |
| `0x7000f9c8c4` | compares `f_700185a230` rate with 0.299 and 0.001 | I |
| `0x7000f9c968` | compares `f_700185a230` result with 1.5, returns 2 | I |
| `0x7000f9ca3c` | compares `f_700185a230` result against 0.2246 | I |
| `0x7000f9ca98` | reads stat `0x13` as int via `f_700183eafc` | I |
| `0x7000f9cad8` | caps `x1` at `0x1c` | I |
| `0x7000f9cae8` | maps `x1` through `0x383`/`0x2ed`/`0x2c` ladder | I |
| `0x7000f9cb58` | reads stat `0x13` when `+0x428` set, compares 5 | I |
| `0x7000f9cc14` | gated on `+0x42a`, reads 16-bit stat via `f_700183aab0` | I |
| `0x7000f9ccf8` | clamps `x1` into 1..8 | I |
| `0x7000f9cd14` | clamps `x1` into 0..5 | I |
| `0x7000f9cd28` | clamps `x1` into 0..5 | I |
| `0x7000f9cd44` | indexes table `+0xe1c` by field `+0x118` minus one | I |
| `0x7000f9cd6c` | getter: returns bit 0 of the inverted `+0x118` field (0x1 & ~`LD32[x0+0x118]`) | I |
| `0x7000f9cd7c` | calls `f_70002059d0`(0) and returns byte plus one | I |
| `0x7000f9cda0` | looks up `+0xda0` entry, formats at `+0x50`, returns length+1 | I |
| `0x7000f9cde0` | branches on `f_7001824b74`(0)==7 and builds text via `f_70007679b4` | I |
| `0x7000f9d224` | gated on `+0x429`, maps `f_700074bad0` result to 3 or 4 | I |
| `0x7000f9d2a4` | queries `f_700074bad0` and `f_70007464c8` to pick text | I |
| `0x7000f9d32c` | selects text from `f_700074bad0`/`f_70007464c8` family | I |
| `0x7000f9d468` | assembles text from `f_7000745e70`/`f_70007467b0` family | I |
| `0x7000f9d644` | gated on `+0x428`, compares `f_7001853010` output with `x1` | I |
| `0x7000f9d6d0` | gated on `+0x428`, tests `f_7001853010` bit | I |
| `0x7000f9d748` | clamps `x1` into 0..0xd | I |
| `0x7000f9d764` | computes a distance using sqrtf over `f_7000e4a8e4` | C |
| `0x7000f9da18` | compares two floats and returns `0x10e` or 0 | I |
| `0x7000f9da7c` | tests 16-bit field `+0x9a` against `0x395f` | I |
| `0x7000f9dad0` | tests field `+0x9a` against a `+0xd3c` table | I |
| `0x7000f9db28` | tail-calls `f_7000dd061c` after `f_7000dcfcd4` | I |
| `0x7000f9db4c` | gets `f_7000e41810`(1) value, forwards to `f_7000dd061c` | I |
| `0x7000f9dbc0` | when `f_7000f974c0` returns 1, tests `f_700185bb90` against `0x11` | I |
| `0x7000f9dc14` | combines flags `+0x400`/`+0x418` with bytes `+0x24`/`+0x23` | I |
| `0x7000f9dc54` | gated on `+0x428`, calls `f_70007679b4` with query result | I |
| `0x7000f9dca4` | clamps `x1` to 0..6 behind flag `+0x428` | I |
| `0x7000f9dccc` | reads stat `0x1b` via `f_700183ac90`/`f_700183eafc` | I |
| `0x7000f9dd44` | queries `f_7001824b74`(0) then reads stat via `f_700183eafc` | I |
| `0x7000f9ddd8` | gated on `+0x42a`, compares `f_7001824b74`(`0x13`) with 6 | I |
| `0x7000f9de70` | caps `x1` at `0x65` and compares with flag `+0x428` | I |
| `0x7000f9de98` | gated on `+0x42a`, returns 0 when `f_7001824b74`(`0x13`)==6 | I |
| `0x7000f9df30` | gated on `+0x42a`, long switch on `f_7001824b74`(`0x13`) | I |
| `0x7000f9e168` | gated on `+0x42a`, returns 0 when `f_7001824b74`(`0x13`) equals 6 | I |
| `0x7000f9e324` | gated on `+0x42a`, boolean result on `f_7001824b74`(`0x13`) | I |
| `0x7000f9e4e4` | switch on `x1`+1 via table `+0xccf`, caps `+0x11a0` at 5 | I |
| `0x7000f9e56c` | calls `f_7001678648`, tests field `+0x8` against `0x13` | I |
| `0x7000f9e590` | dispatches virtual `+0xc0` then divides result by 11 | I |
| `0x7000f9e618` | reads bytes `+0x490`/`+0x491` of global state | I |
| `0x7000f9e648` | queries `f_7001824b74`(0), then `f_70008e0510`/`f_70008d6e1c` | I |
| `0x7000f9e6ec` | selects text via `f_70007464c8`/`f_7000745e70` after `f_700074bad0` | I |
| `0x7000f9e754` | queries `f_7001824b74`(`0x13`) then `f_700181c83c` and `f_7000f974c0` | I |
| `0x7000f9e834` | caps field `+0x32c` at `0x11` | I |
| `0x7000f9e848` | caps `x1` at `0x11` | I |
| `0x7000f9e860` | dispatches virtual `+0xc0` and scans its results | I |
| `0x7000f9e9a8` | virtual call at `+0x30`, then resets object at `+0x998` | I |
| `0x7000f9e9dc` | resolves object `+0x998` and reads stat `0x3b` | I |
| `0x7000f9ea24` | virtual `+0x30` then stat lookup at `+0x998`, tests `0x31` | I |
| `0x7000f9eb28` | reads stats `0x3b`/`0x7c` via `f_700183bb94`, tests `0x31` | I |
| `0x7000f9ec18` | reads byte `+0xa` and maps `0x59`..`0x31` to 3/4 | I |
| `0x7000f9ec98` | resolves player then reads stat via `f_700183bb94` | I |
| `0x7000f9ed80` | interpolates via `f_7001868fd4`, compares against 0.5 | I |
| `0x7000f9ee2c` | reads stat `0x5a`, returns 4 or 5 | I |
| `0x7000f9eeb8` | reads stat 8, maps `0x59`/`0x13` to 1/2 | I |
| `0x7000f9ef80` | reads stat via `f_700183bb94` and tests `0x31` | I |
| `0x7000f9f008` | resolves player and reads stat via `f_700183bb94` | I |
| `0x7000f9f0d0` | resolves player, reads stat via `f_700183bb94`, tests 9 | I |
| `0x7000f9f1d8` | tests whether `x1` equals 2, returns boolean | I |
| `0x7000f9f1e4` | clamps `x1` into 0..2 | I |
| `0x7000f9f200` | clamps `x1` into 0..0xb | I |
| `0x7000f9f21c` | clamps `x1` into 0..2 | I |
| `0x7000f9f238` | clamps `x1` into 0..6 | I |
| `0x7000f9f254` | clamps `x1` into 0..6 | I |
| `0x7000f9f270` | clamps `x1` into 0..6 | I |
| `0x7000f9f28c` | clamps `x1` into 0..`0x45` | I |
| `0x7000f9f2a8` | clamps `x1` into 0..6 | I |
| `0x7000f9f2c4` | clamps `x1` into 0..`0x19` | I |
| `0x7000f9f2e0` | clamps `x1` into 0..8 | I |
| `0x7000f9f2fc` | gated on `+0x428`/`+0x42a`, loads `+0xda8`, calls `f_7000701f94` | I |
| `0x7000f9f3a4` | adds `x2` to `+0x1670`/`+0x1674` by `+0x68` flag, divides 11 | I |
| `0x7000f9f3dc` | reads `+0x3f0`, returns `0x15` above `0x14` | I |
| `0x7000f9f420` | looks up `+0xda0` text, then reads stats via `f_700183eafc` | I |
| `0x7000f9f4fc` | reads stat `0x1b`, returns 0 or 1 | I |
| `0x7000f9f54c` | caps `x1` at 6 | I |
| `0x7000f9f55c` | caps `x1` at 6 | I |
| `0x7000f9f56c` | maps `x1` of 1, 2, 3 to a small enum | I |
| `0x7000f9f590` | virtual call at vtable`+0x138` then compares result with `0x2d` | I |
| `0x7000f9f704` | rejects `x1` outside 1..3, then tests result against `0x2d` | I |
| `0x7000f9f858` | loads field `+0xda0` and tests a bit of the callee result | I |
| `0x7000f9f984` | looks up key 0xc through `f_700183bb94` and compares with `0x7c` | I |
| `0x7000f9fad8` | looks up key 5 through `f_700183bb94` and compares with `0x7c` | I |
| `0x7000f9fbac` | looks up key 0 and compares the result with `0x5e` | I |
| `0x7000f9fc50` | reads the record at `+0xda0` then `+0x50` and builds a value | I |
| `0x7000fa002c` | looks up key 0 then compares the result with `0x62` | I |
| `0x7000fa018c` | returns 2 above `0x17`, else forwards to `f_7001868fd4` | I |
| `0x7000fa0228` | clamps `x1` into the range 0 to 10 | I |
| `0x7000fa0244` | tests byte `+0x428` then derives a float near 0.001 | I |
| `0x7000fa02a0` | converts through `f_700185a230` and truncates the float to int | I |
| `0x7000fa0318` | branches a float against 0.5 and returns 2 | I |
| `0x7000fa065c` | compares a float against 0.4 and returns 4 | I |
| `0x7000fa06f8` | compares a float against 0.45 and selects a result | I |
| `0x7000fa0754` | compares a float against 0.4 and returns 2 | I |
| `0x7000fa0880` | compares a float against 0.4 and returns 0 | I |
| `0x7000fa0950` | repeats the 0.4 float test and returns 0 | I |
| `0x7000fa0a20` | maps `x1` to 0..2 using thresholds `0x63` and `0x31` | I |
| `0x7000fa0a6c` | maps `x1` to 0..2 using `0x82`, `0x78`, `0x59` thresholds | I |
| `0x7000fa0ad4` | returns min(`x1`,`0x65`) or byte `+0x428` when set | I |
| `0x7000fa0af4` | maps `x1` to 0..7 with thresholds `0x45` and `0x3b` | I |
| `0x7000fa0b80` | clamps `x1` to 0..`0xc8` when flag `+0x428` is set | I |
| `0x7000fa0ba8` | range-checks `x1`-4 against `0x36` and `x1` against `0x38` | I |
| `0x7000fa0bd4` | maps `x1` in 0..9 down to 0..3 | I |
| `0x7000fa0c0c` | reads attribute `0x13` then combines five getter results | I |
| `0x7000fa0d30` | reads attribute `0x13` and forwards to four module getters | I |
| `0x7000fa0e38` | clamps `x1` to at most `0x12` | I |
| `0x7000fa0e48` | clamps `x1` to at most 0xa | I |
| `0x7000fa0e58` | virtual call at `+0x30` then tests mask `0xc000000000` at `+0x998` | I |
| `0x7000fa0ee4` | returns bit 0 of `f_700027c760` when `f_70002845bc` is set | I |
| `0x7000fa0f08` | compares `+0x8c`+2 against `+0x194` to return a bool | I |
| `0x7000fa0f5c` | guards `+0x68` nonzero then resolves a record via five calls | I |
| `0x7000fa1068` | returns byte `+0x16` of the object found by `f_70017651d0` | I |
| `0x7000fa10a4` | tests bits 30-31 of `+0x70` against 1 | I |
| `0x7000fa10f4` | clamps `x1` to at most `0x65` | I |
| `0x7000fa1104` | clamps `x1` into the range 0 to 9 | I |
| `0x7000fa1120` | clamps `x1` to 0..5 around a `f_7000dcfcd4` call | I |
| `0x7000fa118c` | maps `x1` to 0, 1 or 2 with thresholds 0xa and `0x14` | I |
| `0x7000fa1208` | clamps `x1` to at most 0xb | I |
| `0x7000fa1218` | reads word `+0x718` then interpolates four floats | I |
| `0x7000fa1404` | reads flags `+0x2` and `+0x3` and float `+0x38` | I |
| `0x7000fa144c` | returns early for `x1` above 8 else calls `f_70013f0574` | I |
| `0x7000fa1584` | walks the list at `+0x998` for one pitch event | I |
| `0x7000fa1684` | same list walk as `0xfa1584` but limited to `x1` below 9 | I |
| `0x7000fa1784` | clamps `x1` to 0..3 and returns 0 below zero | I |
| `0x7000fa17a0` | switches on `x1` 1..3 to choose a base-running handler | I |
| `0x7000fa186c` | compares attribute 4 with the field at `+0x2f4` | I |
| `0x7000fa189c` | maps the attribute 4 byte to 0..9 by wrapped subtract | I |
| `0x7000fa18c8` | clamps `x1` into the range 0 to 7 | I |
| `0x7000fa18e4` | adds `x2` to the counters at `+0x1670` and `+0x1674` | I |
| `0x7000fa1940` | computes a step from `+0x2f4`-1 with multiplier `0xb60b0000` | I |
| `0x7000fa1b3c` | same `+0x2f4`-1 multiply then resolves a record | I |
| `0x7000fa1c80` | returns 2 for `x1` above 1 or a missing `+0x428` flag | I |
| `0x7000fa1d38` | guards `x1` and `+0x428` then queries the `+0xda0` record | I |
| `0x7000fa1de4` | guards `x1` and `+0x428` then reads the `+0xda0` record | I |
| `0x7000fa1e68` | negates a sign depending on a comparison with 2 | I |
| `0x7000fa1ec0` | virtual call at vtable`+0xf8` with argument 1 | I |
| `0x7000fa1f70` | guards `x1` then returns a comparison of two counts | I |
| `0x7000fa2004` | returns the 16-bit negation of a `f_700185d9b0` count | I |
| `0x7000fa20a4` | reads attribute 0 then dispatches five `0x0744` getters | I |
| `0x7000fa2140` | rounds a float and thresholds it at 500 and 414 | I |
| `0x7000fa220c` | rounds a float and returns 10 below threshold `0x18f` | I |
| `0x7000fa22c4` | indexes a table by `x1` below 8 through five physics getters | I |
| `0x7000fa2394` | larger table walk over the same five physics getters | I |
| `0x7000fa25b0` | reads pointer array element `x1` then compares a count | I |
| `0x7000fa25fc` | passes a 3-element 0,1,2 array to `f_7001a50134` | I |
| `0x7000fa262c` | switch on `x0`-1 in 0..5 via byte table, tail `f_70003e92f4` | I |
| `0x7000fa2764` | returns early when `x1` is above `0x99`, otherwise tail-calls `f_70003e92f4` with `x1` | I |
| `0x7000fa277c` | returns `x1` unchanged when `x1` is at most 3 | I |
| `0x7000fa278c` | indexes the dword array at `+0x698` by `f_7000dd6558` result | I |
| `0x7000fa27d0` | stores `x1` at `+0x250` when `x1` is at most `0x63` | I |
| `0x7000fa27ec` | returns `x1` when at most 4 else zero | I |
| `0x7000fa27f8` | packs `x2` and `x3` into a record and returns a capped value | I |
| `0x7000fa2880` | maps the `f_7000e4ab68` result into 4..6 | I |
| `0x7000fa28b0` | sorts a float array with qsort and reads fields | C |
| `0x7000fa2cdc` | guards `x3` and the `+0x428` flag then forwards to two helpers | I |
| `0x7000fa2d94` | same guard but reads the `+0xda0` record first | I |
| `0x7000fa2e4c` | reads a flag then queries `f_70006e8350` with 0xa and 1 | I |
| `0x7000fa2ea0` | queries `f_70006e84b0` and adjusts a float toward 0.5 | I |
| `0x7000fa3050` | queries `f_70006e8350` then scales a timing value | I |
| `0x7000fa32b4` | clamps the `f_70006e4f80` byte result to 0xb | I |
| `0x7000fa330c` | clamps the `f_70006e60b0` byte result to 0xb | I |
| `0x7000fa3384` | compares the `f_70006e85f8` result with 0.5 and returns 2 | I |
| `0x7000fa3450` | clamps the `f_70006e6270` byte result to 0xb | I |
| `0x7000fa34a8` | clamps the `f_70006e4a40` byte result to 0xb | I |
| `0x7000fa3520` | compares the `f_70006e8408` result with 0.5 and returns 2 | I |
| `0x7000fa360c` | validates a pointer and converts a float read from it | I |
| `0x7000fa373c` | same float conversion with four saved vectors | I |
| `0x7000fa389c` | reads byte `+0x47` of the `+0xda0` record and masks `0xffff` | I |
| `0x7000fa3964` | same `+0x47` byte read with mask `0xffff` | I |
| `0x7000fa3a2c` | third variant of the `+0x47` byte read and mask | I |
| `0x7000fa3af4` | large builder looping `0x19` entries through `f_70006b56c0` | I |
| `0x7000fa4014` | classifies `x1` into ranges around `0x161`, `0x2bd` and `0x333` | I |
| `0x7000fa42ac` | resolves the `+0x998` record then calls five subsystem helpers | I |
| `0x7000fa44c0` | branches when attribute `0x13` equals 6 into two builders | I |
| `0x7000fa45b0` | large event builder gated on `+0x428` calling `f_700182e2f4` | I |
| `0x7000fa492c` | virtual call at `+0x30` then four playback helpers | I |
| `0x7000fa4a0c` | reads attribute 4 then a virtual call at `+0xc0` | I |
| `0x7000fa4aa8` | checks `+0x428` then asks `f_7001853010` whether to act | I |
| `0x7000fa4b4c` | forwards `x1` and `x2` to `f_700076edf0` and returns bit 0 | I |
| `0x7000fa4b6c` | returns bit 0 of `f_7000ddd68c` when `x1` is set | I |
| `0x7000fa4b98` | maps the `f_700028e4c8` result plus 2 into 0..5 | I |
| `0x7000fa4bd4` | returns a byte from `f_7000766a10` when `x1` is at most 1 | I |
| `0x7000fa4c0c` | reads dword at `+0x6a0` then resolves the `+0xda0` record | I |
| `0x7000fa4cac` | large record builder from `+0xda0` with string indexing | I |
| `0x7000fa5240` | builds a list when `x3` is non-null, iterating its entries | I |
| `0x7000fa56f4` | compares field `+0x4bc` with the `x1` argument | I |
| `0x7000fa5720` | queries `f_700074244c` and inverts the result | I |
| `0x7000fa5780` | clamps `x1` to at most `0x15` | I |
| `0x7000fa5790` | clamps `x1` to at most `0x10` | I |
| `0x7000fa57a0` | clamps `x1` to at most `0x1e` | I |
| `0x7000fa57b0` | walks `f_7001844d48` results until an entry matches | I |
| `0x7000fa5910` | reads the `+0xda0` record and qsorts a derived array | C |
| `0x7000fa5d40` | large builder mixing the `+0xda0` record and a config flag | I |
| `0x7000fa61cc` | tests byte `+0x486` then reads a record at `+0x143e` | I |
| `0x7000fa6534` | maps the `f_7000e43d54` result to 0 or 1 | I |
| `0x7000fa655c` | compares `+0x730` with `+0x710` unless `f_70008c9788` returns 2 | I |
| `0x7000fa65c8` | forwards `x2` up to 9 to `f_7001844d48` | I |
| `0x7000fa6638` | compares a float from `x1+0x8` against 9 | I |
| `0x7000fa675c` | clamps `x1` to at most 7 | I |
| `0x7000fa676c` | enumerates pitch records through three d1xxx getters | I |
| `0x7000fa6a78` | helper shared by the `BaseResultOut` / `CatchLinerInfielder` / `CatchFly` handlers: virtual at vtable+0... | I |
| `0x7000fa6af0` | reads dword at `+0x9e0` then calls `f_70001e23d8` | I |
| `0x7000fa6bc4` | selects element 0 or 1 of a table at `+0x128`, reads `+0x30` | I |
| `0x7000fa6d1c` | same table selection, reads float `+0x18` and returns 8 | I |
| `0x7000fa6d8c` | tail-calls `f_700184b840` with 0xb on the `+0x998` record | I |
| `0x7000fa6dc0` | walks the list at `+0xda8` summing floats | I |
| `0x7000fa6ef0` | allocates a vector with operator new, fills and frees it | C |
| `0x7000fa72cc` | queries `0x32` bytes at `+0x3b8` of the `+0x998` record | I |
| `0x7000fa7328` | tests whether `+0x234` exceeds `+0x118` | I |
| `0x7000fa7340` | compares `+0x2f4` with the `f_700076ed30` result | I |
| `0x7000fa7378` | queries `f_7000e4a3c0` with kind 5 and clamps the float | I |
| `0x7000fa73c0` | queries `f_7000e4a3c0` with kind 9 and clamps the float | I |
| `0x7000fa7408` | queries `f_7000e4a3c0` with kind 0 and clamps the float | I |
| `0x7000fa7450` | reads and zeroes a pitch record through three d1xxx getters | I |
| `0x7000fa7518` | slot 52: subtracts the floats at `+0x30` and `+0x38` of the `+0x718` object, stores the difference and... | I |
| `0x7000fa7600` | tests floats `+0x574` and `+0x578` then returns 3 | I |
| `0x7000fa764c` | tail-calls `f_7001812590` with `0xffff` after a flag test | I |
| `0x7000fa7680` | builds an entry through `f_700180ef20` and `f_700180f528` | I |
| `0x7000fa7804` | branches when attribute `0x13` equals 8 then three helpers | I |
| `0x7000fa78a4` | tests bit 7 of byte `+0x25` behind `x1` | I |
| `0x7000fa792c` | resolves the pointer at `+0xf10` and tests `f_700032a7e4` | I |
| `0x7000fa7998` | reads float `+0x35a0` and scales it by 104.5 | I |
| `0x7000fa7ad4` | tests flags `+0x428` and `+0x42a` then calls `f_7001835570` | I |
| `0x7000fa7bb8` | same two-flag test with the result negated | I |
| `0x7000fa7cbc` | returns `x1` when at most 9 else `x8` | I |
| `0x7000fa7ccc` | maps `x1` to 0..10 with thresholds `0x63` and `0x59` | I |
| `0x7000fa7d78` | reads float `+0x18` of the `f_70003ec150` result, picks 1/3 or 2/3 | I |
| `0x7000fa7dc8` | returns `x1` when at most 7 else `x8` | I |
| `0x7000fa7dd8` | adds `x2` to a count from the `+0xda0` record, capped at 10 | I |
| `0x7000fa7e1c` | resolves the object from `f_70000aa160` and reads `+0x998` | I |
| `0x7000fa7fa8` | branches on attribute `0x13` equal to 6 into two builders | I |
| `0x7000fa8130` | reads a count at `+0x168` then `+0x10c` to index a table | I |
| `0x7000fa8178` | looks a record up via `f_70016703f0` and tests byte `+0xa0` | I |
| `0x7000fa82cc` | builds the `+0x998` record list for a play result | I |
| `0x7000fa8540` | maps `x1` to 0..13 with thresholds `0xa5` and `0x96` | I |
| `0x7000fa860c` | virtual call at `+0x208` with `x1`, returns 0xc above 8 | I |
| `0x7000fa86c4` | follows three pointers to `+0x148` and compares key `0xc371` | I |
| `0x7000fa8828` | queries `f_70002e90c0` and returns 14 on one branch | I |
| `0x7000fa89a0` | reads pointer `+0x660` and dispatches subtype 3 | I |
| `0x7000fa8a5c` | reads count 7 from the `+0x998` record and clamps to 5 | I |
| `0x7000fa8a9c` | maps flag `x2` bit 0 to `0x11` or `0x1c`, calls `f_700065c26c` | I |
| `0x7000fa8bc0` | maps `x1` to 0, 1, 10 or 11 by range tests | I |
| `0x7000fa8c5c` | maps `x1` to 1..4 by thresholds 3 and 1 | I |
| `0x7000fa8ca0` | maps `x1` using an unsigned compare of `x1`-1 with 7 | I |
| `0x7000fa8cb4` | large builder gated on `x3` at most 6 calling `f_70006b56c0` | I |
| `0x7000fa95b0` | parses text with atoi into two zeroed output ints | C |
| `0x7000fa978c` | extracts 9 bits of `+0x74` and subtracts `0x96` | I |
| `0x7000fa97d0` | walks the list rooted at `+0x1118` with stride `0x10b0` | I |
| `0x7000fa9a10` | reads attribute `0x13` and fills two output values | I |
| `0x7000fa9b50` | same attribute `0x13` read, second output variant | I |
| `0x7000fa9c7c` | tests the pointer at `+0xfd0` for null | I |
| `0x7000fa9c94` | returns bit 0 of the `f_700066c4f0` result | I |
| `0x7000fa9cac` | iterates to `+0x350` and keeps the minimum value | I |
| `0x7000faa158` | loads floats `+0x544` and `+0x54c` from a ball record | I |
| `0x7000faa22c` | maps `x1` to 0..8 by thresholds `0x69`, `0x63` and `0x45` | I |
| `0x7000faa2a8` | walks the list at `+0x18` with two iterator calls | I |
| `0x7000faa3a4` | same list walk returning 0..4 by iterator result | I |
| `0x7000faa440` | zeroes four locals then builds a value from `x1+0x30` | I |
| `0x7000faa560` | same build with two extra `0x01fd` getters | I |
| `0x7000faa6d0` | returns `x1` or the flag byte `+0x428` depending on a test | I |
| `0x7000faa6e8` | clamps the `f_70006e4a40` byte result to 0xb | I |
| `0x7000faa764` | returns the `f_70006e4f80` byte for key 5 | I |
| `0x7000faa7ac` | clamps the `f_70006e4f80` byte result to 0xb | I |
| `0x7000faa828` | queries keys 5 through `f_70006e4c00` and `f_70006e4dc0` | I |
| `0x7000faa8c8` | same two getters with key 0xa | I |
| `0x7000faa964` | returns the `f_70006e5140` byte for key 5 | I |
| `0x7000faa9b0` | clamps the `f_70006e5140` byte for key 0xa | I |
| `0x7000faa9f8` | returns the `f_70006e4810` byte for key 0xa | I |
| `0x7000faaa44` | returns config flag `0x10` as a bool | I |
| `0x7000faaa70` | returns config flag 4 as a bool | I |
| `0x7000faaa9c` | returns config flag `0x11` as a bool | I |
| `0x7000faaacc` | returns config flag 0xb as a bool | I |
| `0x7000faaafc` | returns config flag 3 as a bool | I |
| `0x7000faab28` | returns config flag 6 as a bool | I |
| `0x7000faab54` | returns config flag 2 as a bool | I |
| `0x7000faab80` | returns config flag 0 as a bool | I |
| `0x7000faabac` | returns config flag 0xc as a bool | I |
| `0x7000faabd8` | returns config flag 0xf as a bool | I |
| `0x7000faac04` | returns config flag 0xa as a bool | I |
| `0x7000faac34` | returns config flag 7 as a bool | I |
| `0x7000faac60` | queries `f_70006e1ae0` with `x1`=1, returns bit 0 | I |
| `0x7000faac8c` | queries `f_70006e1ae0` with `x1`=9, returns bit 0 | I |
| `0x7000faacbc` | queries `f_70006e1ae0` with `x1`=`0x12`, returns bit 0 | I |
| `0x7000faacec` | queries `f_70006e1ae0` with `x1`=5, returns bit 0 | I |
| `0x7000faad1c` | queries `f_70006e1ae0` with `x1`=0xd, returns bit 0 | I |
| `0x7000faad4c` | queries `f_70006e1ae0` with `x1`=0xe, returns bit 0 | I |
| `0x7000faad78` | computes `x1`+2*`x2`+3*`x3`+4*`x4` clamped to 0..10 | I |
| `0x7000faada4` | clamps `x1` into 0..10 | I |
| `0x7000faadc0` | clamps `x1` into 0..11 | I |
| `0x7000faaddc` | reads `+0xc8` and `+0xcc` of `f_70008e0510` object | I |
| `0x7000faae50` | checks object fields `+0xe58`==8 and `+0x1110`==3 | I |
| `0x7000faae98` | scans records matching byte `+0x10` to argument | I |
| `0x7000fab0e0` | picks record field `+0xc` or `+0x1c` by byte `+0x0`, clamps 0..14 | I |
| `0x7000fab15c` | table lookups on bytes `+0x0`/`+0x8`, result clamped 0..14 | I |
| `0x7000fab27c` | computes vector floats from `+0x28`/`+0x30`, tests `0x46` threshold | I |
| `0x7000fab34c` | maps `x1` against 0/5/9 to codes 1,10,`x1`-5 | I |
| `0x7000fab380` | null-guards args then calls `f_70001db950`/`f_70001e23d8` | I |
| `0x7000fab4a8` | compares global `+0x9e0` with `x1`, calls `f_70002803f0`/`f_700028f760` | I |
| `0x7000fab51c` | tests global `+0xe00` against 6 then runs 785-op body | I |
| `0x7000fab55c` | slot 11: calls `f_70003de770` on the `+0x18` object with 0 and returns 0 | I |
| `0x7000fab57c` | `std::vector` length-error path for the `vector` at `+0x4c0`: reports through `f_700000e650`, then f_70... | C |
| `0x7000fab590` | library-style reallocation loop over the vector elements (`x26` = `x20 - 0x4`), calling `f_7000fac1a0`... | I |
| `0x7000fac1a0` | indexes table at `+0xd22` from pointer difference, calls `f_7000fac550` | I |
| `0x7000fac550` | float-keyed record comparison reading `LD16[x0]` and `+0x4` keys | I |
| `0x7000fac6d0` | second copy of the same library loop (3088 bytes) calling `f_7000fad2e0` and `f_7000fad690` | I |
| `0x7000fad2e0` | indexes table at `+0xd34`, scales by 4, calls `f_7000fad690` | I |
| `0x7000fad690` | compares record keys at `+0x4`, reads pointer `+0x228` | I |
| `0x7000fad808` | lazily registers the `PlayByPlayMiLB` handler in the `+0x228` slot, creating it once | C |
| `0x7000fad864` | getter: returns the handler pointer stored at `+0x228` | I |
| `0x7000fad874` | stores `+0x3850`/`+0x3858` fields then tail `f_7000fd9a80` | I |
| `0x7000fad8bc` | vtable slot 0 init: stores vtable at `+0x0`, calls `f_70003d4138` | I |
| `0x7000fad904` | slot 1 destructor of the `PXP_MILB` table: calls `f_7000fad8bc` then the base destructor `f_70003d3d70` | I |
| `0x7000fad928` | `PXP_MILB` slot 31: the `DoIntroLineupLeadInPXP` variant that branches on `+0x2e4` == `0x3e` and uses r... | C |
| `0x7000fae2d0` | `PXP_MILB` slot 29: the 1300-operation commentary path twin of the RF slot 29, driving `f_7000e41810` | I |
| `0x7000fafaf0` | `PXP_MILB` slot 53: `+0x68` branch, `f_7000d1cd98` and `f_70002059d0`, then the 2003-operation commentary... | I |
| `0x7000fb1e48` | `PXP_MILB` slot 54: gated on `f_7000e41840`, ending by storing into `+0x134` of a computed pointer | I |
| `0x7000fb457c` | `PXP_MILB` slot 49: early-out on the `+0x42c` byte and 1235 operations with `f_7000ddcc6c` and `f_700032`... | I |
| `0x7000fb5d80` | `PXP_MILB` slot 67: `StealRunnerGoes` handler; stores the `0xfb` record and calls `f_7000fee620` / f_70... | C |
| `0x7000fb5f9c` | `PXP_MILB` slot 38: tag `0x97`, `+0x68` compare and the `+0x118` bit-1 test before `f_7000e45140` and f_700... | I |
| `0x7000fb6154` | `PXP_MILB` slot 72: hit-call path that adds the `NoHitterHitCall` line to the RF twin's prediction... | C |
| `0x7000fb87b0` | `PXP_MILB` slot 71: `BaseResultOut` result handler, 1256 operations and 2 trap sites | C |
| `0x7000fb9e00` | `PXP_MILB` slot 70: the RF slot 70 twin (1167 operations, one trap) with the same `f_7000d1cd98` / f_... | I |
| `0x7000fbb320` | dispatches on `x0`==4 after `f_7001442e18`, reads `+0x18` byte | I |
| `0x7000fbb38c` | `PXP_MILB` slot 69: packs the high word of `x1` (`ROR64`) and calls `f_7000d1cd98` then `f_7000206020` | I |
| `0x7000fbb8cc` | `PXP_MILB` slot 68: reads the `+0xa4` counter and runs 612 operations over `f_700183f6e4` and `f_7000dd2674` | I |
| `0x7000fbc470` | `PXP_MILB` slot 22: `+0x68` test and 155 operations ending in `f_7000fee404` for the `+0x998` block | I |
| `0x7000fbc764` | `PXP_MILB` slot 17: `Strikeout` commentary handler, 782 operations with `f_7000dd9448` | C |
| `0x7000fbd53c` | `PXP_MILB` slot 18: record tagged `0xbf` reading `+0x118` and `+0x68`, then the `f_7000ff`* helpers | I |
| `0x7000fbd684` | `PXP_MILB` slot 16: `IntentionalWalk` handler that clears the walk script phrases | C |
| `0x7000fbdde4` | `PXP_MILB` slot 26: 646 lines; `+0x68` read, stack frame at `x29-0x48`, calls `f_7000d1cd98` | I |
| `0x7000fbe7b0` | `PXP_MILB` slot 73: forwards to the `+0x18` object's virtual at vtable`+0x10` with tag `0x67` | I |
| `0x7000fbe7f0` | `PXP_MILB` slot 79: `+0x68` gate, 386 operations, ending with a test of the pointer at `x19`+`x8` | I |
| `0x7000fbef68` | `PXP_MILB` slot 80: `+0x68` test then `f_7000fe4868` and the `+0x998` helpers | I |
| `0x7000fbf3ac` | `PXP_MILB` slot 89: record tagged `0x3f` then the `f_7000febe2c` / `f_7000febe78` helpers | I |
| `0x7000fbf664` | `PXP_MILB` slot 92: two flags from `+0x68`, then `f_7000febcc8` and `f_7000fee404` | I |
| `0x7000fbf860` | `PXP_MILB` slot 98: virtual at vtable`+0x1c0` then the `f_7000feb`* fielding helpers | I |
| `0x7000fbfe54` | `PXP_MILB` slot 97: `+0x68` test, the `+0xda0` object, then `f_7000e4b258` and `f_7000fea49c` | I |
| `0x7000fbffe8` | empty slot 99 of the `PXP_MILB` vtable: no operations, 4-byte body | I |
| `0x7000fbffec` | `PXP_MILB` slot 96: passes the `+0x3a8` field with tag `0x72` and calls the four `f_7000fe6`* handlers | I |

</details>
<details>
<summary><code>0x7000fc0000</code> to <code>0x7000ffffff</code> · 567 functions</summary>

| Address | Role | Tag |
|---|---|---|
| `0x7000fc01b0` | `PXP_MILB` slot 118: stashes `x1`..`x4` and calls `f_70002803f0` / `f_7000281480` then `f_7000ff72c8` | I |
| `0x7000fc02b8` | `PXP_MILB` slot 117 thunk: forwards to the `+0x18` object's virtual with the `+0x3850` buffer and the +... | I |
| `0x7000fc02e0` | `PXP_MILB` slot 116: tag `0x96` with the `+0x29c` value forwarded to the `+0x18` virtual | I |
| `0x7000fc032c` | `PXP_MILB` slot 115: tag `0x21` with the `+0x288` value forwarded to the `+0x18` virtual | I |
| `0x7000fc0378` | `PXP_MILB` slot 114: tag `0xf1`, calls `f_7000e44f4c` then dispatches with the `+0x398` value and `x9` = 3 | I |
| `0x7000fc0404` | `PXP_MILB` slot 112: the vtable`+0x1c8` virtual then `f_7000d16568` and `f_7000d18070` | I |
| `0x7000fc05d0` | `PXP_MILB` slot 113: forwards tag `0x106` to the `+0x18` object's virtual at vtable`+0x10` | I |
| `0x7000fc061c` | `PXP_MILB` slot 95: `TagOutBetweenBases` play-result handler, 300 operations, calls `f_7000dd9448` | C |
| `0x7000fc0bb0` | `PXP_MILB` slot 94: calls `f_7000fe57e0`, keeps its result on the stack, then `f_7000e4a320` with tag 0x1 | I |
| `0x7000fc0c1c` | `PXP_MILB` slot 93: record tagged `0xc9` running `f_700032a130` / `f_7000feae84`; two unreachable trap sites | I |
| `0x7000fc0d40` | `PXP_MILB` slot 91: `PitchGetsAway` handler; reads the `+0x487` byte and calls the fielding-info helpers | C |
| `0x7000fc1268` | `PXP_MILB` slot 90: takes the `+0x258` value through `f_7000d42e6c` and dispatches tag `0x70` | I |
| `0x7000fc12ec` | `PXP_MILB` vtable slot 88: saves a frame, reads the `+0x68` mode word, offsets to `+0x998` and calls si... | I |
| `0x7000fc1554` | `PXP_MILB` slot 87: dereferences `+0x6a8` twice to reach the `+0x1730` table and forwards `x1` to f_70016... | I |
| `0x7000fc17f8` | `PXP_MILB` slot 86: play-by-play handler for the "`HitByPitch`" event; builds the event record then... | C |
| `0x7000fc1bac` | `PXP_MILB` slot 84: "`SubPitcher`" handler; reads the `+0x320` field into the stack record before the... | C |
| `0x7000fc28e8` | `PXP_MILB` slot 83: calls `f_7000dcfcd4`, then dispatches slot `+0xe8` of the object it returns | I |
| `0x7000fc2bc8` | `PXP_MILB` slot 82: packs the `+0x84` and `+0x174` fields into a stack record and dispatches through a... | I |
| `0x7000fc2c3c` | `PXP_MILB` slot 81: tests the `+0x68` mode word against zero, then calls the five commentary sub-helpers | I |
| `0x7000fc2e58` | `PXP_MILB` slot 75: compares `+0x68` with zero, then dispatches slot `+0x30` of the object at `x0` | I |
| `0x7000fc30a8` | `PXP_MILB` slot 77: calls the `+0x18` object with a `0x35` record and stores the returned id at `+0x264` | I |
| `0x7000fc3104` | `PXP_MILB` slot 78: two zero tests on `+0x68`, then the `+0x998` sub-object's check pair | I |
| `0x7000fc3244` | `PXP_MILB` slot 76: mode-word test plus a call into `f_7000fedc9c` after touching the `+0x998` sub-object | I |
| `0x7000fc3490` | `PXP_MILB` slot 74: 401-line mode-word handler whose equal and not-equal results both feed `f_7000dd`... | I |
| `0x7000fc3a90` | `PXP_MILB` slot 25: clears the byte at `+0x45f` and calls `f_7000d1cd98` with `f_70002059d0` | I |
| `0x7000fc3ce0` | `PXP_MILB` slot 23: 2361-line scene handler that calls `f_70003d08b8` first, with 29 indirect calls | I |
| `0x7000fc6054` | `PXP_MILB` slot 24: 3286-line handler that calls `f_70003d08b8` and bails out when it returns null | I |
| `0x7000fc91e0` | `PXP_MILB` slot 28: 1014-line handler reading a 16-bit `+0x34` field of a stack record before its loop | I |
| `0x7000fca108` | `PXP_MILB` slot 21: "`PitcherHit`" handler; gates on the `+0x402` byte and reads the `+0x4fc` float | C |
| `0x7000fca300` | `PXP_MILB` slot 61: foul-result handler; gates on `+0x3d8`, clears the event buffer, compares `+0x240`... | C |
| `0x7000fca928` | `PXP_MILB` slot 33: returns early when `+0x433` or `+0x3e6` is set, otherwise runs the `0x12c` case | I |
| `0x7000fcab50` | `PXP_MILB` slot 45: 762-line handler carrying `x3` and `x4`, two extra arguments, through the update | I |
| `0x7000fcb6c4` | `PXP_MILB` slot 63: mode-word handler that calls `f_70000c4650` and `f_700032a000` | I |
| `0x7000fcb944` | `PXP_MILB` slot 64: 51 lines; calls `f_7000dcfcd4` then dispatches slot 0 with a `0xcd` record | I |
| `0x7000fcb9fc` | `PXP_MILB` slot 65: passes the `+0x2f4` field to `f_7000fedc9c`, then dispatches through `+0x68` | I |
| `0x7000fcba64` | `PXP_MILB` slot 66: 596-line handler fanning out to the d16568, d19630 and fee404 sub-helpers | I |
| `0x7000fcc354` | `PXP_MILB` slot 19: "`BaseHitOutfield`" handler; gates on `+0x433` and writes the `+0x3f2` byte | C |
| `0x7000fcd330` | `PXP_MILB` slot 37: reads the `+0x660` object and calls the c1230 and 0329xxx helper set | I |
| `0x7000fcda74` | `PXP_MILB` slot 36: clears the `+0x44e` halfword and range-checks (`+0x64` - 10) against `0x2c` | I |
| `0x7000fcdbc8` | `PXP_MILB` slot 34: 704-line handler gated on the `+0x3530` pointer and the `+0x3cd` and `+0x10` bytes | I |
| `0x7000fce658` | `PXP_MILB` slot 35: 704-line twin of slot 34 with the same `+0x3530` gating and `f_70018450e8` tail | I |
| `0x7000fcf0e8` | `PXP_MILB` slot 14: gated on the `+0x416` and `+0x402` bytes, then calls `f_70005e6b40` with a computed flag | I |
| `0x7000fcf368` | `PXP_MILB` slot 55: "`Misplay`" handler; reads the `+0x4bc` float and writes `+0x240` and `+0x1e0` | C |
| `0x7000fcfee8` | `PXP_MILB` slot 20: runs only when `+0x477` is set; walks the `+0x1dc` and `+0x118` counters and zeroes a... | I |
| `0x7000fd0470` | `PXP_MILB` slot 44: mode-word handler taking the `x4` and `x5` pair as an argument on the stack | I |
| `0x7000fd076c` | `PXP_MILB` slot 39: "`StealResultThrow`" handler; early-outs when `+0x204` is 1 and sets `+0x23c` to 1 | C |
| `0x7000fd0e78` | `PXP_MILB` slot 111: short handler forwarding a `0x113`-keyed record to `f_7000fe6c18` and `f_7000e43c00` | I |
| `0x7000fd0f6c` | `PXP_MILB` slot 110: reads the `+0xda0` member and the caller's `+0x1c` field, then tests the mode word | I |
| `0x7000fd10ac` | `PXP_MILB` slot 109: saves four arguments `x1`..`x4` and calls `f_70002803f0` with `f_7000281480` | I |
| `0x7000fd118c` | `PXP_MILB` slot 124: dispatches a `0x53`-keyed record with a null `x2` into `f_7000e4b978` and `f_7000e4b258` | I |
| `0x7000fd1210` | `PXP_MILB` slot 125: reads the `+0x4c0` word and the `+0x4c4` float and forwards both; three trap sites | I |
| `0x7000fd12e0` | `PXP_MILB` slot 108: mode-word handler that dispatches the object's slot 0 and calls `f_70000c1230` | I |
| `0x7000fd165c` | `PXP_MILB` slot 107: dispatches slot `+0x1c0` on entry, then calls the e43xxx and 8dcxxx helpers | I |
| `0x7000fd1868` | `PXP_MILB` slot 106: forwards the `+0x998` sub-object to `f_700181c83c`, then dispatches its slot `+0x50` | I |
| `0x7000fd1910` | `PXP_MILB` slot 105: "`CatchLinerInfielder`" handler; 540 lines with three unreachable trap sites | C |
| `0x7000fd2150` | `PXP_MILB` slot 43: picks between the "`RunnerScores`" and "`RunnerScoresWinning`" lines for a scor... | C |
| `0x7000fd31d0` | `PXP_MILB` slot 42: switches on (`x3` - 4) and ends testing a `+0x130` halfword through `f_7000ddded8` | I |
| `0x7000fd480c` | `PXP_MILB` slot 32: "`CatchFly`" handler; 717 lines of fly-ball commentary with 13 indirect calls | C |
| `0x7000fd52f4` | `PXP_MILB` slot 46: dispatches slot `+0x1c0` first, then runs the fee404 and fe6bdc sub-helpers | I |
| `0x7000fd5b70` | `PXP_MILB` slot 104: mode-word handler that keeps a cleared stack record and calls `f_7000e4b978` | I |
| `0x7000fd5f94` | `PXP_MILB` slot 103: calls `f_7000d1cd78` up front, then works through the `+0x998` sub-object | I |
| `0x7000fd6348` | `PXP_MILB` slot 102: mode-word handler calling the `f_7000fe6488` and `f_7000e42684` pair | I |
| `0x7000fd6594` | `PXP_MILB` slot 101: "`GreatStop`" fielding-highlight handler using the `+0xda0` member | C |
| `0x7000fd6814` | `PXP_MILB` slot 100: two-way mode compare, then the `+0x998` sub-object plus `f_7000febdfc` | I |
| `0x7000fd6a98` | `PXP_MILB` slot 48: builds a `0x8a`-keyed record and calls the e43xxx and feb350 group | I |
| `0x7000fd6e74` | `PXP_MILB` slot 57: dispatches slot `+0x30`, then logs through `f_70003df4b8`, the fade-state printer | I |
| `0x7000fd72b0` | `PXP_MILB` slot 58 thunk: loads `+0x3a8` and tail-calls slot `+0x300` of the object it reaches | I |
| `0x7000fd72d4` | `PXP_MILB` slot 59: 291-line handler reading the `+0x43e` flag, calling `f_7000dd5544` and `f_7000fe6c18` | I |
| `0x7000fd7734` | `PXP_MILB` slot 56: switches on (`x1` - 1) with an upper bound of 7, then runs the `f_7000dd2674` path | I |
| `0x7000fd7a58` | `PXP_MILB` slot 60: indexes a pointer by (`x1` & 1) and returns the boolean from `f_7000d199c0` | I |
| `0x7000fd8070` | `PXP_MILB` slot 41: runs only when `+0x394` equals 1, then calls `f_70005e6b40` with `0x2e2` | I |
| `0x7000fd84a0` | `PXP_MILB` slot 47: copies `x1`'s leading fields into `x0+0x2fe8`..`+0x2ff8`, then calls `f_7000dcd510` | I |
| `0x7000fd8544` | `PXP_MILB` slot 15: calls `f_70005e6b40` with the `+0x388` field after the mode-word test | I |
| `0x7000fd85bc` | `PXP_MILB` slot 5: 5-line tail call into `f_7000e472cc`, the `FielderMissedCatchHandler` routine | C |
| `0x7000fd85c0` | `PXP_MILB` slot 10: loads the `PXP_MILB` audio bank (mrk, tbl, ctl, skx) and returns 0 on both exits | C |
| `0x7000fd8700` | reads `+0x18` pointer, calls `f_70003e5c44` then 734-op update | I |
| `0x7000fd91c8` | switches on `LD16[x0+8]` values `0xea`/`0x3f3`/`0x2f7` | I |
| `0x7000fd9234` | `PXP_MILB` bank factory: switches on the `+0x8` type over the `0x281`, `0x322` and `0x3ec` ranges | I |
| `0x7000fd9440` | `PXP_MILB` slot 119: hands the `+0xfa8`, `+0xfb0` and `+0xfb8` pointers to three audio-subsystem setters | I |
| `0x7000fd9494` | `PXP_MILB` slot 12: `ReloadSaveData_MiLB` - reloads `PXP_MILB_SAVE.BIN` behind the save-code guard | C |
| `0x7000fd96b0` | `PXP_MILB` slot 13: `pxp_MiLBSave` - writes the `PXP_MILB` progress block to `PXP_MILB_SAVE.BIN` | C |
| `0x7000fd97c4` | `PXP_MILB` slot 126: dispatch stub that tail-calls `f_70003df4b8` with `x1` = 1 | I |
| `0x7000fd9884` | `PXP_MILB` slot 127: mode-word handler that passes `x1` through and calls `f_7000e4d760` | I |
| `0x7000fd9a80` | memsets `0x2e4` bytes at object`+0x356c` to `0xff` | C |
| `0x7000fd9c34` | `PXP_MILB` slot 121: derives a bucket index from `x2` with magic `0x623f0000a771` and calls `f_70003d8e38` | I |
| `0x7000fd9ca4` | `PXP_MILB` slot 122: on an odd `x2`, passes the high 32 bits to `f_70003e5560` and inspects `+0x472` | I |
| `0x7000fd9d44` | `PXP_MILB` slot 120: 7517-line chatter dispatcher with 130 indirect calls; logs the Tsunami registr... | C |
| `0x7000fe0cd0` | `PXP_MILB` slot 123: clears defensive-lineup, pitcher-intro and sub-intro script phrases; emits HAL... | C |
| `0x7000fe3674` | `PXP_MILB` slot 51: replay-vault lookup that emits the Replay Vault error line when no entry is found | I |
| `0x7000fe3b34` | `PXP_MILB` slot 50: second replay-vault path; dispatches `+0x1c8` then resolves a catalog entry | I |
| `0x7000fe3ff0` | `PXP_MILB` slot 30: dispatches slot `+0x1c0` and builds a `0x104`-keyed commentary record | I |
| `0x7000fe43e8` | reads 25-bit field at `+0x254`, validates against `0xc35` | I |
| `0x7000fe4400` | follows `+0x180` pointer chain, calls `f_7001a20af4` | I |
| `0x7000fe447c` | calls `f_70019c7290` then `f_70019c7c24`(1/2), tests float `+0x4` | I |
| `0x7000fe44b8` | calls `f_70006d69e0`, masks 16 bits, caps at 19 | I |
| `0x7000fe44dc` | tests field `+0x328` in range 0..`x1`, returns bool | I |
| `0x7000fe44f0` | queries `f_7001822a34`/`f_7001822a8c` and returns flag bit | I |
| `0x7000fe458c` | fetches manager then calls `f_7000dd4280`(1)/`f_7000dd41dc`(0) | I |
| `0x7000fe4644` | same toggle path, final call `f_7001822db0` | I |
| `0x7000fe4704` | manager fetch then `f_7000dd4280`(1) and `f_7000dd41dc`(0) | I |
| `0x7000fe47b8` | runs toggle sequence, returns constant 3 | I |
| `0x7000fe4868` | forwards two args to `f_7000dd4280` after `f_7000dcfcd4` | I |
| `0x7000fe489c` | when `f_7000fe4918`()==3 calls `f_700074bad0` and masks `0xff` | I |
| `0x7000fe4918` | switch table at `+0x3fa` keyed by `f_7001824b74`(0) | I |
| `0x7000fe4a88` | clamps `x1` to at most 3 | I |
| `0x7000fe4a98` | clamps `x1` to at most 4 | I |
| `0x7000fe4aa8` | indexes pointer array `+0x818` by `f_7000d1e7b8` result | I |
| `0x7000fe4af8` | bounds `x1` into 1..14, treating 13 specially | I |
| `0x7000fe4b18` | returns `x8` unless `x1` is 2 or 3 | I |
| `0x7000fe4b30` | guarded `+0x428` path building `f_70006e881c`/`f_70006e2b10` calls | I |
| `0x7000fe4dbc` | when flag `+0x428` set tails `f_7001812590`(`0xffff`,`0xffff`) | I |
| `0x7000fe4dd8` | classifies `+0x314` value as 0, `x8`, or 1 | I |
| `0x7000fe4e00` | loops calling `f_7001843da0` then `f_700183bb44` per index | I |
| `0x7000fe4e78` | reads byte `+0x8` of record at `+0x900`, offset by `x1` | I |
| `0x7000fe4eac` | indexes word array at `+0x628` by `x1` <= 18 | I |
| `0x7000fe4ecc` | gates on `+0x428`, calls `f_700183eafc`(`0x54`), tails `f_7000fe4f14` | I |
| `0x7000fe4f14` | float blend via `f_700185a230` against 9.0/6.0 thresholds | I |
| `0x7000fe522c` | same float ramp with 5.0 step, returns 2 | I |
| `0x7000fe5358` | returns 7-bit field at `+0x2` | I |
| `0x7000fe5370` | tests bits 16-22 of `+0x0` against `0xe0000` | I |
| `0x7000fe5390` | compares 6-bit field of `+0x0` with 4-bit field | I |
| `0x7000fe53b4` | extracts 6-bit field (bits 23-28) of `+0x0` | I |
| `0x7000fe53cc` | extracts 4-bit field (bits 12-15) of `+0x0` | I |
| `0x7000fe53e4` | builds float from 7-bit and 6-bit fields, calls `f_700185a230` | I |
| `0x7000fe5494` | scales 7-bit field by `f_700185a230` result, truncates to int | I |
| `0x7000fe552c` | calls `f_700066cdf0` with out slot `sp+0x18`, then `f_700185c230` | I |
| `0x7000fe5600` | same out-parameter query with 100-op body | I |
| `0x7000fe57e0` | returns 1 when manager field `+0x8` is 11 or 13 | I |
| `0x7000fe5838` | classifies float at `+0x560` against 16.0, defaults to `0x38` | I |
| `0x7000fe587c` | maps float input through 20.0/13.0 thresholds to 2 or 3 | I |
| `0x7000fe598c` | reads flags `+0x3f7`/`+0x3f8` and count `+0x394` | I |
| `0x7000fe59b4` | clamps `x1` to at most 2 | I |
| `0x7000fe59d0` | indexes word table at `+0x674` by `x1` <= 22 | I |
| `0x7000fe59f0` | queries `f_7001824b74`(5), maps low byte into range | I |
| `0x7000fe5a58` | clamps `x1` to at most 10 | I |
| `0x7000fe5a74` | branches on `f_7001824b74`(`0x13`)==6, then subsystem calls | I |
| `0x7000fe5c64` | same `0x13` query branch adding `f_700185c230` call | I |
| `0x7000fe5e88` | tests float against 0 and 20.0 | I |
| `0x7000fe5ea8` | returns whether `f_7001824b74`(6) is 2 or 3 | I |
| `0x7000fe5ee8` | dispatches on `x1` <= 8 through `f_7000e45720`, table at `+0x14d4` | I |
| `0x7000fe6094` | clamps 16-bit `x1` to at most 13 | I |
| `0x7000fe60a8` | returns 4 when `x1`&`0xfffc` zero, else `x1`&`0xffff` | I |
| `0x7000fe60bc` | clamps 16-bit `x1` to at most 6 | I |
| `0x7000fe60d0` | clamps 16-bit `x1` to at most 11 | I |
| `0x7000fe60e4` | clamps 16-bit `x1` to at most 31 | I |
| `0x7000fe60f8` | clamps 16-bit `x1` to at most 31 | I |
| `0x7000fe610c` | returns 4 when `x1`&`0xfffc` zero, else `x1`&`0xffff` | I |
| `0x7000fe6120` | clamps 16-bit `x1` to at most 11 | I |
| `0x7000fe6134` | clamps 16-bit `x1` to at most 11 | I |
| `0x7000fe6148` | compares bytes `+0x6b3` and `+0xd74` of object at `+0x820` | I |
| `0x7000fe616c` | reads flag `+0x483` then returns byte or its complement | I |
| `0x7000fe61a8` | clamps manager field `+0x468` into 0..4 | I |
| `0x7000fe61d8` | table lookup at `+0x6d0` keyed by `f_70000aa3f0` low byte | I |
| `0x7000fe6214` | returns 1 or 2 from `f_7001824b74`(`0x3f`) low byte | I |
| `0x7000fe6238` | runs when `f_7001824b74`(`0x13`)==4, calls `f_7000dd8440` | I |
| `0x7000fe6488` | queries `f_70018659a8`/`f_7001865984`, clamps negative to zero | I |
| `0x7000fe64bc` | queries `f_70018659a8` and `f_70018658ec` then `f_7000dd8cb0` | I |
| `0x7000fe6520` | maps `+0x37c` value to a small flag | I |
| `0x7000fe653c` | compares `f_7000203b5c`(0) against argument after `f_7000d1cd98` | I |
| `0x7000fe65d0` | switches on `f_7000e48eb0`()-1 <= 6 with local flags | I |
| `0x7000fe6820` | dereferences `+0x660` then `f_70000c1230`(...,3) dispatch | I |
| `0x7000fe6a68` | queries `f_70000c4720` on `+0x660` object, counts `f_7000329ecc` | I |
| `0x7000fe6b9c` | returns 16-bit field `+0x9c` of `x1` dereferenced, clamped | I |
| `0x7000fe6bdc` | calls `f_7000dd8c10`(...,0) via manager, clamps result | I |
| `0x7000fe6c18` | walks linked objects when `f_7001824b74`(`0x13`)==6 | I |
| `0x7000fe6ce4` | lookup at object`+0x998` then 16-bit field `+0x9a` | I |
| `0x7000fe6d30` | returns 7-bit field `+0x84` of dereferenced `x1` | I |
| `0x7000fe6d70` | extracts 7-bit field at `+0x74`, clamps to `0x41`..`0x54` | I |
| `0x7000fe6da0` | reads 4-bit field at `+0x74` minus one, max 7 | I |
| `0x7000fe6e00` | subtracts `f_7001824f80` result from `f_70018263f8` value | I |
| `0x7000fe6ea0` | extracts 4-bit field `+0x20` minus one, clamped | I |
| `0x7000fe6ee0` | compares two 4-bit nibbles of field `+0x20` | I |
| `0x7000fe6f04` | queries `f_70000a8dd0` then compares a 64-bit value | I |
| `0x7000fe6fa8` | reads 12-bit field `+0x8c`, compares to `0x7ce` | I |
| `0x7000fe6fe8` | when `f_7001824b74`(`0x13`)==6 calls `f_700065c1f0` and clamps | I |
| `0x7000fe7060` | extracts 6-bit field at `+0x74`, max `0x15` | I |
| `0x7000fe70a0` | reads `+0x70` then calls `f_700183aa1c` and `f_70003e92f4` | I |
| `0x7000fe7144` | combines `f_7001824b74`(`0x13`) with `x1`+2, calls `f_7000e41810` | I |
| `0x7000fe71ac` | maps 7-bit field at `+0x8c`, bounded by `0x76` | I |
| `0x7000fe7208` | indexes table at `+0x409` for `x1`<=4, `x2`<=9 | I |
| `0x7000fe7340` | gets `+0x660` object, calls `f_70000c1230`(3) and `f_700032a000` | I |
| `0x7000fe7420` | for `x1` in 6..8 tests `+0xa4` against `0x32` and 2 | I |
| `0x7000fe7474` | virtual call through `+0x208` keyed by `x1`<=8, returns `0x12` | I |
| `0x7000fe76f0` | same `+0x208` virtual call, returns boolean | I |
| `0x7000fe7774` | clamps 7-bit field at `+0x76` into `0x12`..`0x2f` | I |
| `0x7000fe77dc` | clamps `x1` into `0x12`..`0x2f` | I |
| `0x7000fe77f8` | iterates `+0x2f4` count over table at `+0x68` | I |
| `0x7000fe787c` | same `+0x2f4` iteration with bound 11 | I |
| `0x7000fe78f4` | adds two floats and classifies the sum | I |
| `0x7000fe7978` | when `+0x84`==3 classifies float at `+0x55c` | I |
| `0x7000fe7a40` | checks `+0x84`/`+0xa0` then float `+0x55c` against 25.0 | I |
| `0x7000fe7aac` | maps float through 30/20/15 thresholds to 1..3 | I |
| `0x7000fe7b1c` | tests float at `+0x57c` against 0.1 and 3.0 | I |
| `0x7000fe7b44` | converts float to int, divides by 5, wraps at `0x4b0` | I |
| `0x7000fe7bb4` | wraps `x1` by subtracting `0x4b0` above `0x513` | I |
| `0x7000fe7bc4` | tests `x1-0x5dc` against a `0xd3` range | I |
| `0x7000fe7bd4` | if flag `+0x42a` clear, indexes table by `f_700185bcf0`()-6 | I |
| `0x7000fe7c14` | same `+0x42a` guard with `f_700185bcf0` and 63-op body | I |
| `0x7000fe7d50` | virtual call through manager vtable `+0x30` | I |
| `0x7000fe7dd8` | out-param query `f_70017cd44c` then `f_70017cd4c8`/`f_70017cd4fc` | I |
| `0x7000fe7e44` | extracts 7-bit field at `+0x7c`, compares `0x40`/`0x10` | I |
| `0x7000fe7ee8` | clamps `x1` into 1..4 | I |
| `0x7000fe7f04` | clamps `x1` into 0..7 | I |
| `0x7000fe7f20` | clamps `x1` to `0x83`, zero when `+0x428` clear | I |
| `0x7000fe7f48` | maps `x1` into 0..4 under flag `+0x428` | I |
| `0x7000fe7f94` | selects word `+0x668`/`+0x66c` by `+0x68`, clamps `0x1a` | I |
| `0x7000fe7fdc` | maps `f_7000e43d54` result around `0x1d`..`0x22` | I |
| `0x7000fe8004` | selects word at `+0x670` odd/even by `+0x68` | I |
| `0x7000fe805c` | maps `x1` through `0x64`/`0x50`/0xf thresholds | I |
| `0x7000fe8108` | builds bit mask from `x1`<=49 and switches | I |
| `0x7000fe8170` | branches on `f_7001824b74`(`0x13`), calls `f_7000e4a178` | I |
| `0x7000fe8238` | guarded `f_700183aab0` lookup then 16-bit field `+0x54` | I |
| `0x7000fe82d0` | returns 16-bit field `+0x54` after `f_700183aab0` | I |
| `0x7000fe8330` | reads stat `0x16` via `f_700183eafc`, returns int+1 | I |
| `0x7000fe8398` | when `f_7000fe4918`()==1 reads stat via `f_700183eafc` | I |
| `0x7000fe83f8` | decodes low byte into 1..8 range | I |
| `0x7000fe84a0` | large `f_7001824b74`(`0x13`) branch calling `f_700181c83c`/`f_700184abb4` | I |
| `0x7000fe8800` | returns flag `+0x428` or 1 depending on `x1` | I |
| `0x7000fe881c` | iterates linked list `+0x30` under `f_7001824b74`(`0x13`) result | I |
| `0x7000fe892c` | maps 16-bit `x1` through `0xf9f`/`0xbb8` thresholds to 5/6 | I |
| `0x7000fe89fc` | guarded by flag `+0x42a` then `f_7001824b74`(`0x13`) chain | I |
| `0x7000fe8bb4` | clamps `x1` low 16 bits to non-negative | I |
| `0x7000fe8bcc` | flag `+0x42a` guard then `f_7001824b74`(`0x13`)==6 branch | I |
| `0x7000fe8c98` | same `+0x42a` guard with 67-op branch cascade | I |
| `0x7000fe8df0` | compares `f_7000e4a7c4`() against 0.4 and 0.35 | I |
| `0x7000fe8e9c` | reads stat via `f_7001824b74`(0)/`f_700183e8e0` when `+0x428` set | I |
| `0x7000fe8f88` | flag `+0x428` stat path with `f_700183f6e4` | I |
| `0x7000fe8ffc` | 0.001-scaled float via `f_700185a230`, tested against 0.5 | I |
| `0x7000fe9108` | 0.001 float conversion then double math, returns `0x11` | I |
| `0x7000fe9340` | 0.001 float path via `f_700185a230` after `f_7001824b74`(0) | I |
| `0x7000fe9500` | maps `x1` through `0x63`/`0x59`/`0x13` thresholds | I |
| `0x7000fe959c` | forwards four args to `f_7000dd061c` on manager | I |
| `0x7000fe962c` | reads stat `0x1c` via `f_700183eafc`, returns >0 flag | I |
| `0x7000fe967c` | stat `0x32` via `f_700183eafc` under flag `+0x428` | I |
| `0x7000fe96ec` | reads stat `0x2b` via `f_700183eafc`, returns 2 | I |
| `0x7000fe977c` | clamps `x1` into 0..11 | I |
| `0x7000fe9798` | clamps `x1` into 0..11 | I |
| `0x7000fe97b4` | reads stat 0xc via `f_700183eafc`, returns int | I |
| `0x7000fe97f4` | clamps `x1` to at most `0x1e` | I |
| `0x7000fe9804` | clamps `x1` to `0x190`, zero when `+0x428` clear | I |
| `0x7000fe982c` | reads stat 0xa via `f_700183e8e0` then masks bits | I |
| `0x7000fe99d8` | maps `x1` through `0x135`/`0x12b` thresholds to 0xd | I |
| `0x7000fe9ac4` | clamps `x1` into 0..`0x29` with `+0x428` gate | I |
| `0x7000fe9aec` | maps `x1` through 0xf/0x9/0x1 to 3 or 5 | I |
| `0x7000fe9b58` | divides `x1` by `x2` and tests under 4 | I |
| `0x7000fe9ba0` | computes (`x1`*9)/3 under flag `+0x428` | I |
| `0x7000fe9bfc` | clamps `x1` into 0..`0x29` with flag gate | I |
| `0x7000fe9c24` | clamps `x1` into 0..`0x1a` with flag gate | I |
| `0x7000fe9c4c` | 0.001 float via `f_700185a230` compared with 0.3, returns 4 | I |
| `0x7000fe9cf0` | 0.01-scaled float via `f_700185a230`, compares 1.5, returns 2 | I |
| `0x7000fe9dc4` | reads stat `0x5b` then long float computation | I |
| `0x7000fea09c` | 0.001-scaled float tested against 0.225 | I |
| `0x7000fea0f8` | reads stat `0x13` via `f_700183eafc`, returns int | I |
| `0x7000fea138` | clamps `x1` to at most `0x1c` | I |
| `0x7000fea148` | maps `x1` through `0x383`/`0x2ed`/`0x2c` thresholds | I |
| `0x7000fea1d8` | stat `0x13` via `f_700183eafc` then filter around 5 | I |
| `0x7000fea294` | flag `+0x42a` guard then `f_7001824b74`(`0x13`)/`f_700183aab0` | I |
| `0x7000fea334` | same `+0x42a` guard, sign-extends `f_700183aab0` result | I |
| `0x7000fea418` | clamps `x1` into 1..8 | I |
| `0x7000fea434` | clamps `x1` into 0..5 | I |
| `0x7000fea448` | clamps `x1` into 0..5 | I |
| `0x7000fea464` | indexes table at `+0x704` by `+0x118`-1, returns flag | I |
| `0x7000fea48c` | inverted flag getter: returns 1 when bit 0 of the `+0x118` word is clear; 9 lines, no calls | I |
| `0x7000fea49c` | calls `f_70002059d0` and returns its low byte plus one | I |
| `0x7000fea4c0` | loads `+0xda0` object, calls `f_700181c83c`, forwards `+0x50` with length 4 | I |
| `0x7000fea500` | dispatches on `f_7001824b74`(0)==7, then PXP bonus helpers `f_70007679f4`/`f_700076760c` | I |
| `0x7000fea944` | reads flag `+0x429` then maps `f_7001824b74`(0) to 3 or 4 | I |
| `0x7000fea9c4` | when `f_7001824b74`(0)==1 calls `f_700074bad0` and `f_70007464c8` | I |
| `0x7000feaa4c` | checks flag `+0x428` then forwards to `f_7000744e84`/`f_7000745edc` | I |
| `0x7000feab88` | combines `f_7000745e70`/`f_70007467b0`/`f_7000745f48` results after state check | I |
| `0x7000fead64` | returns `x1` or `f_7001853010` result gated by flag `+0x428` | I |
| `0x7000feadf0` | queries `f_7001853010` through a stack temp, returns `x1` or clamp | I |
| `0x7000feae68` | clamps `x1` into 0..13 | I |
| `0x7000feae84` | tests base indices 0,1,2 and computes sqrtf distances between them | I |
| `0x7000feb138` | returns `0x10e` (270) when float `x0`>0 and `x2`>=0, else 0 | I |
| `0x7000feb19c` | walks a list of `f_70018450e8` objects when state `0x13` is 6 | I |
| `0x7000feb270` | larger walk of the same `f_70018450e8` list after state 6 check | I |
| `0x7000feb350` | gets the singleton via `f_7000dcfcd4` then tail-calls `f_7000dd061c` | I |
| `0x7000feb374` | calls `f_7000e41810`(1) then `f_7000dd061c` and merges results | I |
| `0x7000feb3e8` | when `f_7000fe4918`()==1 compares `f_700185bb90`(`x1`) with `0x11` | I |
| `0x7000feb43c` | reads flags `+0x400`/`+0x418` then returns byte `+0x23` or its negation | I |
| `0x7000feb47c` | maps `x1` to 1/2 then calls `f_7001824b74` and `f_70007679b4` | I |
| `0x7000feb4cc` | clamps `x1` into 0..7 when flag `+0x428` is set, else 0 | I |
| `0x7000feb4f4` | tests flag `+0x428` and calls `f_700183ac90` then `f_700183eafc`(`0x1b`) | I |
| `0x7000feb56c` | gated on `+0x42a`, compares state `0x13` with 6, returns `x1` or value | I |
| `0x7000feb604` | returns min(`x1`,100) when `x1` exceeds field `+0x428`, else the field | I |
| `0x7000feb62c` | maps `x1` bands `0x14`/0xa/0 to 3, 1, 0 when `+0x428` set | I |
| `0x7000feb66c` | gated on `+0x42a`, checks state 6 then calls `f_700183aab0` | I |
| `0x7000feb714` | long switch over state `f_7001824b74`(`0x13`) gated on `+0x42a` | I |
| `0x7000feb94c` | state `0x13`==6 predicate gated on `+0x42a` returning 0 or value | I |
| `0x7000febb08` | state `0x13`==6 predicate gated on `+0x42a` returning 0 or 1 | I |
| `0x7000febcc8` | jump table on `x1`+1 (<5) then clamps field `+0x11a0` to 5 | I |
| `0x7000febd50` | calls `f_7001678648` and compares its field `+0x8` with `0x13` | I |
| `0x7000febd74` | reads `+0x68` then dispatches vtable slot `+0xc0`, maps result-1 against 0xb | I |
| `0x7000febdfc` | returns flag `+0x490`, else byte `+0x491` of the `f_7000dcfcd4` singleton | I |
| `0x7000febe2c` | checks `f_7001824b74`(0)==1 and `f_700074bad0` byte <=`0x16` | I |
| `0x7000febe78` | after state 1 calls `f_700074bad0`, `f_70007464c8` and `f_7000745e70` | I |
| `0x7000febee0` | when state `0x13`==6 calls `f_700181c83c` and `f_7000fe4918` | I |
| `0x7000febfc0` | returns min(field `+0x32c`, 17) | I |
| `0x7000febfd4` | returns min(`x1`, 17) | I |
| `0x7000febff0` | dispatches vtable slot `+0xc0` on the singleton, branches on result-1 | I |
| `0x7000fec138` | vtable `+0x30` dispatch then `f_700181a6bc` on this`+0x998` | I |
| `0x7000fec16c` | reads object at `+0x998` and tests `f_700183bb94` result against `0x31` | I |
| `0x7000fec1b4` | vtable `+0x30` then `+0x998` lookup, returns 0/1 vs `0x31` | I |
| `0x7000fec268` | checks the `+0x998` object via `f_700183bb94`(`0x3b`) against `0x59`/`0x31` | I |
| `0x7000fec308` | reads player byte `+0xa` and maps `0x59`/`0x31` ranges to 3 or 4 | I |
| `0x7000fec388` | resolves player object (`f_70018450e8` fallback) and compares `f_700183bb94` with `0x31` | I |
| `0x7000fec460` | calls `f_7001868fd4` and compares the returned float with 0.5 | I |
| `0x7000fec50c` | calls `f_700183bb94` and maps its result around `0x5a` to 4 or 5 | I |
| `0x7000fec598` | calls `f_700183bb94`(8) and tests result against `0x59` and `0x13` | I |
| `0x7000fec660` | resolves player and returns 0/1 from `f_700183bb94` result vs `0x31` | I |
| `0x7000fec6e8` | returns 1 when `x1` equals 2 | I |
| `0x7000fec6f4` | clamps `x1` into 0..2 | I |
| `0x7000fec710` | clamps `x1` into 0..11 | I |
| `0x7000fec72c` | clamps `x1` into 0..2 | I |
| `0x7000fec748` | clamps `x1` into 0..6 | I |
| `0x7000fec764` | clamps `x1` into 0..6 | I |
| `0x7000fec780` | clamps `x1` into 0..6 | I |
| `0x7000fec79c` | clamps `x1` into 0..69 (`0x45`) | I |
| `0x7000fec7b8` | clamps `x1` into 0..6 | I |
| `0x7000fec7d4` | clamps `x1` into 0..25 (`0x19`) | I |
| `0x7000fec7f0` | clamps `x1` into 0..11 | I |
| `0x7000fec80c` | gated on `+0x428`/`+0x42a`, calls `f_7000651f40`/`f_7000701f94` on the `+0xda8` object | I |
| `0x7000fec8b4` | sums `+0x1670`/`+0x1674` conditionally then tests the total against 0xb | I |
| `0x7000fec8ec` | clamps field `+0x3f0` into 1..13 | I |
| `0x7000fec918` | resolves the `+0xda0` player for `x1`<=1 via `f_700181c83c`, returns 0 | I |
| `0x7000fec9f4` | queries the object at `x1+0x30` with `f_700183eafc`(`0x1b`), returns 0/1 | I |
| `0x7000feca44` | returns min(`x1`, 6) | I |
| `0x7000feca54` | returns min(`x1`, 6) | I |
| `0x7000feca64` | maps `x1` 1/2/3+ to 1/2/3, other values to -2 | I |
| `0x7000feca88` | vtable `+0x138` dispatch(3) then tests `f_700183bb94` result against `0x2d` | I |
| `0x7000fecb9c` | for `x1` in 1..3 dispatches the singleton and compares result with `0x2d` | I |
| `0x7000fecc90` | resolves `+0xda0` via `f_700181a81c` and tests `f_700183bb94` result <=`0x2d` | I |
| `0x7000fecd5c` | calls `f_700183bb94`(0xc) and tests the result against `0x5e` and `0x2c` | I |
| `0x7000fece50` | calls `f_700183bb94`(5) and returns 5 with a 47-op fallback | I |
| `0x7000fecf2c` | calls `f_700183bb94`(0) and tests result against `0x5e` and `0x31` | I |
| `0x7000fecfd0` | returns 2 when `x1`>`0x17`, else `f_7001868fd4` result with `x21` | I |
| `0x7000fed06c` | clamps `x1` into 0..10 | I |
| `0x7000fed088` | gated on `+0x428`, compares `f_700185a230` result with 1.0 and 0.2 | I |
| `0x7000fed0e4` | multiplies `f_700185a230`(`x1`) by 0.001 and truncates to int | I |
| `0x7000fed15c` | classifies `f_700185a230`(`x1`) against 0.5 over 242 ops, returns 2 | I |
| `0x7000fed4a0` | classifies `f_700185a230`(`x1`) result and returns 4 | I |
| `0x7000fed53c` | compares `f_700185a230`(`x1`) with 0.5 and returns one of two values | I |
| `0x7000fed598` | compares `f_700185a230`(`x1`) with 0.5 over 91 ops, returns 2 | I |
| `0x7000fed6c4` | reads `f_700185a230`(`x1`) with 0.5 comparison, returns 0 | I |
| `0x7000fed794` | reads `f_700185a230`(`x1`) with 0.5 comparison, returns 0 | I |
| `0x7000fed864` | maps `x1` over `0x63`/`0x31`/`0x1d` to 4/2/1/0 when `+0x428` set | I |
| `0x7000fed8b0` | maps `x1` over `0x82`/`0x78`/`0x59` to 6/2/1/0 when `+0x428` set | I |
| `0x7000fed918` | returns min(`x1`,100) when `+0x428` set, else the flag value | I |
| `0x7000fed938` | maps `x1` thresholds `0x59`/`0x4f` to 9, 1, 0 | I |
| `0x7000fed9e4` | maps `x1` thresholds 0..`0xc8` into `0xc9`-capped codes when `+0x428` set | I |
| `0x7000feda0c` | special-cases `x1`-4==`0x36` to `0x3a`, gated on `+0x428` | I |
| `0x7000feda38` | maps `x1` ranges 0/4/9 to 0/1/3 when `+0x428` set | I |
| `0x7000feda70` | gated on `+0x428`, builds a value from `f_7000767580` and `f_7000dd68d4` | I |
| `0x7000fedb94` | second `+0x428`-gated variant using `f_7000767580` and `f_7000dd68d4` | I |
| `0x7000fedc9c` | returns min(`x1`, 18) | I |
| `0x7000fedcac` | returns min(`x1`, 10) | I |
| `0x7000fedcbc` | vtable `+0x30` then tests bits `0xc000000000` of the `+0x998` lookup result | I |
| `0x7000fedd48` | queries `f_70002845bc` twice and returns bit 0 of `f_700027c760` | I |
| `0x7000fedd6c` | tests `+0x8c`==-2 and `+0x194` against 1 and 3 | I |
| `0x7000feddc0` | counts via `f_7000d1cd98`/`f_70002059d0` from field `+0x68` then formats with `f_70017651d0` | I |
| `0x7000fedecc` | returns byte `+0x16` of the `f_70017651d0` object, 1 when `+0x68` is zero | I |
| `0x7000fedf08` | tests the 2-bit field at `+0x70` bits 2..3 for value 1 | I |
| `0x7000fedf58` | returns min(`x1`, 100) | I |
| `0x7000fedf68` | clamps `x1` into 0..9 | I |
| `0x7000fedf84` | clamps `x1` into 0..5 on both sides of a `f_7000dcfcd4` call | I |
| `0x7000fedff0` | maps `x1` bands 0xa/`0x14` to 0/1/2 | I |
| `0x7000fee06c` | returns min(`x1`, 11) | I |
| `0x7000fee07c` | clamps `x1` into 0..2 | I |
| `0x7000fee098` | reads flag `x1+0x2` and the `+0x718` vector, calls `f_70013f0574` | I |
| `0x7000fee284` | reads flags `+0x2`/`+0x3`/`+0x5` and float `+0x38` of `x1` | I |
| `0x7000fee2cc` | passes an 8/9/10 index list to `f_70013f0574` | I |
| `0x7000fee404` | for `x1`>=8 queries the `+0x998` object via `f_70006aba2c`/`f_70006abb94` | I |
| `0x7000fee504` | for `x1`>=9 queries the `+0x998` object via `f_70006aba2c`/`f_70006abb94` | I |
| `0x7000fee604` | clamps `x1` into 0..3 | I |
| `0x7000fee620` | switch on `x1` 3/2/1 calling `f_7000dcfcd4`, `f_700032a000` and `f_7000fee504` | I |
| `0x7000fee6ec` | compares `f_7001824b74`(4) with field `+0x2f4`, returns 0/1 | I |
| `0x7000fee71c` | reads `f_7001824b74`(4) byte and returns value-1 adjusted against 9 | I |
| `0x7000fee748` | clamps `x1` into 0..7 | I |
| `0x7000fee764` | adds `x2` to `+0x1670`/`+0x1674` and picks a field by `+0x68` | I |
| `0x7000fee7b4` | maps `x1` to 1/2 then calls `f_7001824b74` and `f_7000767844` | I |
| `0x7000fee86c` | gated on `+0x428`, calls `f_700181c83c` and `f_700185d9b0` | I |
| `0x7000fee918` | gated on `+0x428`, resolves `+0xda0` player then calls `f_700185d9b0` | I |
| `0x7000fee99c` | maps `x1` to 1/2 then tests `f_7000767094` result against 2 | I |
| `0x7000fee9f4` | dispatches vtable slot `+0xf8` with argument 1 | I |
| `0x7000feeaa4` | dispatches vtable slot `+0xf8` with 1 then uses the argument | I |
| `0x7000feeb38` | gated on `+0x428`, resolves `+0xda0` and compares `f_700185d9b0` result >=`x2` | I |
| `0x7000feebcc` | negates `f_700185d9b0` result on the `+0x998` path and masks 16 bits | I |
| `0x7000feec6c` | state==1 gated; sums `f_7000746638`/`f_7000744e84`/`f_7000745edc`/`f_7000745f48` | I |
| `0x7000feed08` | rounds a float by +/-0.5 to int, tests 500 and 414 | I |
| `0x7000feedd4` | for `x1`<=8 formats via `f_7000d1e7b8`/`f_7000d1ebb0` then calls `f_70014ade5c` | I |
| `0x7000feeea4` | longer `x1`<=8 formatting variant using `f_7000d6b0b8`/`f_7000d6a02c`/`f_70014ade5c` | I |
| `0x7000fef0c0` | indexes an 8-byte-stride table by `x1`<8, calls `f_70001b0c44`/`f_7001a50134` | I |
| `0x7000fef10c` | calls `f_7001a50134` with stack array {0,1,2}, returns `x0`==1 | I |
| `0x7000fef13c` | switch over `f_7000e4a9c4`()-1 using byte table `+0x459`, tail `f_70003e92f4` | I |
| `0x7000fef32c` | range-checked forwarder: tail-calls `f_70003e92f4` only when `x1` is at most `0x99` | I |
| `0x7000fef344` | sign-extends the low 16 bits of `f_7000660cf4`(`x1`) and tests against 2000 | I |
| `0x7000fef370` | returns `x1` when `x1`<3, otherwise the `x8` fallback | I |
| `0x7000fef380` | reads `+0x698` indexed by `f_7000dd6558` result when <=1 | I |
| `0x7000fef3c4` | stores `x1` at `+0x250` when `x1` <= `0x63` | I |
| `0x7000fef3e0` | returns `x1` when `x1`<4, else 0 | I |
| `0x7000fef3ec` | resolves `x1`'s player object, calls `f_70018450e8`/`f_70007bdeb8`, returns <=6 | I |
| `0x7000fef474` | maps `f_7000e4ab68`() result 0..5 to 1..6 | I |
| `0x7000fef4a0` | sorts a player list with qsort after `f_700183f6e4`/`f_700183e8e0` | I |
| `0x7000fef8cc` | for `x3`<=1 and `+0x428` set calls `f_7000674870` after `f_700181c83c` | I |
| `0x7000fef984` | same `+0x428`-gated `f_7000674870` call on the `+0xda0` object | I |
| `0x7000fefa3c` | adds 8 to `x1` when `x1`>=4 and `x2` bit set, else `x1`-1 | I |
| `0x7000fefa64` | maps the difference `x2`-`x1` (1..6) to codes `0x14`..`0x17` | I |
| `0x7000fefaa0` | checks `f_70006e1dc0` then reads `f_70006e8350`(10,1) against 0.25 | I |
| `0x7000fefaf4` | reads `f_70006e84b0`(10,1) and converts the value to a code | I |
| `0x7000fefca4` | samples `f_70006e8350`(10,1) and returns 10 | I |
| `0x7000feff08` | reads `f_70006e4f80`(10,1) byte, returns 0xb fallback | I |
| `0x7000feff60` | reads `f_70006e60b0`(10,1) byte, returns 0xb fallback | I |
| `0x7000feffd8` | reads `f_70006e85f8`(10,1) and returns 2 | I |
| `0x7000ff00a4` | reads `f_70006e6270`(10,1) byte, returns 0xb fallback | I |
| `0x7000ff00fc` | reads `f_70006e4a40`(10,1) byte, returns 0xb fallback | I |
| `0x7000ff0174` | reads `f_70006e8408`(10,1) and returns 2 | I |
| `0x7000ff0260` | gated on `+0x428`, resolves the `x1+0x8` list and calls `f_700185a230` | I |
| `0x7000ff0390` | larger `+0x428`-gated variant of the `x1+0x8` list and `f_700185a230` | I |
| `0x7000ff04f0` | resolves `+0xda0` object, reads byte `+0x47`, calls `f_70006e02a8` | I |
| `0x7000ff05b8` | same `+0xda0`/`+0x47` stat lookup, guarded by `f_70018450e8` | I |
| `0x7000ff0680` | third copy of the `+0xda0`/`+0x47` lookup calling `f_70006e02a8` | I |
| `0x7000ff0748` | large builder: calls `f_70006b56c0` then `f_70018450e8` over `0x19`-sized data | H |
| `0x7000ff0c68` | maps id ranges `0x2bd`/`0x161`/`0x333` into a 12-code category | I |
| `0x7000ff0f00` | resolves `+0x998` object then calls `f_7000ed2780`/`f_7000edea18` | I |
| `0x7000ff1120` | gated on state `0x13`==6, calls `f_70006b3c50` and `f_700183aa1c` | I |
| `0x7000ff1210` | gated on `+0x428`, builds a value via `f_700182e2f4` then `f_70018450e8` | H |
| `0x7000ff158c` | vtable `+0x30` dispatch then `f_7000dde6d0`/`f_7000dde4fc`/`f_7000ddcdb4` | I |
| `0x7000ff166c` | reads `f_7001824b74`(4) then dispatches vtable `+0xc0` and returns 1 | I |
| `0x7000ff1708` | gated on `+0x428`, calls `f_7001853010` then `f_700183e8e0` | I |
| `0x7000ff17ac` | forwards `x1`/`x2` to `f_700076edf0` and returns bit 0 | I |
| `0x7000ff17cc` | returns `f_7000ddd68c`(`x1`,`x2`) bit 0, or 0 when `x1` null | I |
| `0x7000ff17f8` | calls `f_700028e4c8`(1,`x1`,0) and caps `x0`+2 at 5 | I |
| `0x7000ff1834` | for `x1`<=1 with `+0x428` set calls `f_7000e41810`/`f_7000766a10` | I |
| `0x7000ff186c` | reads index at `+0x6a0` then resolves `+0xda0` player and calls `f_700184abb4` | I |
| `0x7000ff190c` | large `+0xda0` player scan using `f_7001843da0`/`f_700183bb94` queries | H |
| `0x7000ff1ea0` | builds a list from `x3`'s object via `f_700184aca0`/`f_700184a010` | H |
| `0x7000ff2354` | compares field `+0x4bc` with `x1` and returns 0/1 | I |
| `0x7000ff2380` | allocates `0x800` bytes with new[] for `0x100` entries | I |
| `0x7000ff24c0` | calls `f_700074244c`(0) then `f_70007426f0`, returns 1 on hit | I |
| `0x7000ff2520` | returns min(`x1`, 21) | I |
| `0x7000ff2530` | returns min(`x1`, 16) | I |
| `0x7000ff2540` | returns min(`x1`, 30) | I |
| `0x7000ff2550` | tests `x1`'s object with `f_7001844d48`(0,1) and walks entries | I |
| `0x7000ff26b0` | sorts the `f_7000e4a2a0` list with qsort after `f_700184a010` | H |
| `0x7000ff2ae0` | big `+0xda0` builder sampling `f_70006e6270` and `f_700184a010` | H |
| `0x7000ff2f6c` | walks the `+0x143e` sub-table when `+0x486` set, calls `f_7000dd8d2c` | I |
| `0x7000ff32d4` | maps `f_7000e43d54`() result 0/1 to 0/1 | I |
| `0x7000ff32fc` | tests `f_70008c9788`()==2 then differences `+0x730` and `+0x710` | I |
| `0x7000ff3368` | for `x2`<=9 reads byte `+0xa2` of `x1`'s object | I |
| `0x7000ff33e4` | resolves the `x1+0x8` list (`f_700183f6e4` fallback) and tests against 9 | I |
| `0x7000ff3508` | returns min(`x1`, 7) | I |
| `0x7000ff3518` | updates the `+0x998` object from `f_7000d16568`/`f_7000d19630`/`f_7000d18070` comparisons | I |
| `0x7000ff3824` | helper: asks slot `+0xf8` with `x1` = 1 for an id, then calls `f_7000fedb94` with it | I |
| `0x7000ff38a0` | reads the `+0x9e0` counter and calls `f_70001e23d8` | I |
| `0x7000ff3974` | indexes the `+0x128` array by `x1`, calls `f_7000206094`, reads `+0x30` | I |
| `0x7000ff3acc` | indexes the `+0x128` array, reads float `+0x18`, returns 8 | I |
| `0x7000ff3b3c` | for `x1`<=1 tail-calls `f_700184b840`(object`+0x998+0x50`, 0xb) | I |
| `0x7000ff3b70` | loops the `+0xda8` list calling `f_700185c230`/`f_7000e4a178` | I |
| `0x7000ff3ca0` | allocates a vector with operator new/free and tail-calls `f_7000ff407c` | I |
| `0x7000ff407c` | reads `f_7001862710`(object`+0x3b8`, `0x32`) float, returns 5 fallback | I |
| `0x7000ff40d8` | compares `+0x234` with `+0x118` and zero, returns 0/1 | I |
| `0x7000ff40f0` | compares field `+0x2f4` with `f_700076ed30`(`x1`,`x2`,3) result | I |
| `0x7000ff4128` | converts `f_7000e4a3c0`(...,5) to int against 11.0 | I |
| `0x7000ff4170` | converts `f_7000e4a3c0`(...,9) to int against 13.0 | I |
| `0x7000ff41b8` | compares a float from `f_7000e4a3c0` with 16.0 and converts to int | I |
| `0x7000ff4200` | zeroes object via `f_7000d16568`/`f_7000d19630` then `ST32[+0x0]`=0 | I |
| `0x7000ff42c8` | `PXP_MILB` slot 52: subtracts the `+0x30` and `+0x38` floats of the `+0x718` object and stores the result | I |
| `0x7000ff43b0` | returns 3 when `+0x574` and `+0x578` are positive | I |
| `0x7000ff43fc` | when `+0x428` set, calls `f_70006e2b10` then tails `f_7001812590`(`0xffff`) | I |
| `0x7000ff4430` | guards `+0x428` then formats via `f_700180ef20` and `f_700180f528` | I |
| `0x7000ff45b4` | queries script var `0x13` and branches when it is not 8 | I |
| `0x7000ff4654` | tests bit 7 of the object byte at `+0x25` | I |
| `0x7000ff46dc` | reads global `+0xf10` then tests `f_700032a7e4` bit 0 | I |
| `0x7000ff4748` | reads float at `+0x35a0` and compares with 104.5, returns `0x56` | I |
| `0x7000ff4884` | guards `+0x428`/`+0x42a` then returns `f_7001835570` result or zero | I |
| `0x7000ff4968` | guarded `+0x428`/`+0x42a` lookup returning value or its negation | I |
| `0x7000ff4a6c` | returns `x1` when below 9, else the fallback `x8` | I |
| `0x7000ff4a7c` | maps `x1` through 99 and 89 thresholds to 9/10 then masks | I |
| `0x7000ff4b28` | calls `f_70003ec150` and picks float 0.332 or 0.664 | I |
| `0x7000ff4b78` | returns `x1` when below 7, else the fallback `x8` | I |
| `0x7000ff4b88` | reads `+0xda0`, indexes field 4 via `f_700184a010`, adds `x19` | I |
| `0x7000ff4bcc` | resolves `f_70000aa160` then reads fields of the `+0x998` object | I |
| `0x7000ff4d58` | queries script var `0x13`, on 6 calls `f_700183ac90` and `f_700183eafc` | I |
| `0x7000ff4ee0` | reads `+0x168` then `+0x10c` and returns count-1 when <= 4 | I |
| `0x7000ff4f28` | when flag bit 0 set, follows `+0x8` and reads `+0xa0` | I |
| `0x7000ff507c` | tests `f_700185bc80` then builds lookup via `f_700185c420`/`f_7001860228` | I |
| `0x7000ff513c` | iterates the list at `+0x68` calling `f_700184aca0` per entry | I |
| `0x7000ff53b0` | maps `x1` through 165 and 150 thresholds to 12/13 | I |
| `0x7000ff547c` | for `x1` <= 8 dispatches vtable `+0x208`, else returns 12 | I |
| `0x7000ff5534` | compares script vars 1 and 2 fetched with `f_7001824b74` | I |
| `0x7000ff5660` | indexes a `0x2d8`-stride array, reads `+0xdd0` then `+0xb04` | I |
| `0x7000ff5724` | resolves the `+0x18`/`+0x10` chain and calls `f_700143bf44`(`0xc371`) | I |
| `0x7000ff5888` | compares the `f_70002e90c0` result and returns 10 or 0 | I |
| `0x7000ff59a0` | walks `+0x660` then calls `f_70000c1230` with 3 | I |
| `0x7000ff5a5c` | reads field 7 at `+0x998`/`+0x50` and clamps it to 5 | I |
| `0x7000ff5a9c` | picks constant `0x1c` or `0x11` from `x2` bit 0, calls `f_700065c26c` | I |
| `0x7000ff5b70` | maps `x1` to state ids, returning 10/11 near 11 | I |
| `0x7000ff5c0c` | maps `x1` to 1..4 by comparisons with 3 and 1 | I |
| `0x7000ff5c50` | returns `x1` for small `x1` else `x1`-1, compared with 7 | I |
| `0x7000ff5c64` | large `x3` <= 6 switch dispatching `f_70006b56c0` | I |
| `0x7000ff6560` | parses text with atoi into two out params and calls `f_700183aa1c` | C |
| `0x7000ff673c` | reads the 9-bit field at `+0x74`, subtracts `0x96` when >= 150 | I |
| `0x7000ff6780` | guards pointer at `+0x1118` and walks a table near `0x10b0` | I |
| `0x7000ff69c0` | checks `+0x428` then queries var `0x13` and formats via `f_700183aa1c` | I |
| `0x7000ff6b00` | same `+0x428` guard, var `0x13` lookup then `f_700183aa1c` | I |
| `0x7000ff6c2c` | returns 1 when the pointer at `+0xfd0` is non-null | I |
| `0x7000ff6c44` | returns bit 0 of `f_700066c4f0` | I |
| `0x7000ff6c5c` | maps `x1` 1/2 through `f_7000770a90` after the `+0x428` guard | I |
| `0x7000ff6ccc` | reads `+0x350` fields via `f_70006e1d48`/`f_70006e31a0`, returns clamped | I |
| `0x7000ff7178` | reads counters `+0x544`/`+0x54c` after `f_7000d1cd78`/`f_7000205444` | I |
| `0x7000ff724c` | maps `x1` through 105/99/69 thresholds into buckets 8/7/2 | I |
| `0x7000ff72c8` | reads `+0x18` then `f_70003dfee4`/`f_70003dffac`, defaults 8 | I |
| `0x7000ff73c4` | same `+0x18` lookup as ff72c8 but defaults 4 | I |
| `0x7000ff7460` | builds four stack strings then calls `f_700183e8e0`/`f_700183f6e4` | I |
| `0x7000ff7580` | same string builder plus `f_70001fd560`/`f_70001fcf68` extras | I |
| `0x7000ff76f0` | returns `x1` when `+0x428` set and `x1` < 11, else fallback | I |
| `0x7000ff7708` | calls `f_70006e4a40`(5,1) and maps the byte, else 11 | I |
| `0x7000ff7784` | returns the low byte of `f_70006e4f80`(5,1) | I |
| `0x7000ff77cc` | calls `f_70006e4f80`(5,1) and defaults to 11 | I |
| `0x7000ff7848` | calls `f_70006e4c00`/`f_70006e4dc0`(5,1), defaults 12 | I |
| `0x7000ff78e8` | calls `f_70006e4dc0`(10,1) and defaults to 12 | I |
| `0x7000ff7984` | returns the byte from `f_70006e5140`(5,1) | I |
| `0x7000ff79d0` | returns the byte from `f_70006e5140`(10,1) | I |
| `0x7000ff7a18` | calls `f_70006e4810`(10,1) and masks the byte | I |
| `0x7000ff7a64` | var `0x13` lookup then formats through `f_7000446a70` | I |
| `0x7000ff7bd4` | var `0x13` == 6 branch formatting via `f_7000e4a178` | I |
| `0x7000ff7d24` | calls `f_700066cdf0` then `f_70003fee58`, returns bit 0 | I |
| `0x7000ff7d70` | var `0x13` == 4 branch computing via `f_700043b308`/`f_7000453408` | I |
| `0x7000ff7e74` | calls `f_700066cdf0` into slot `+0x18` then `f_700042a7b4` | I |
| `0x7000ff7fd0` | for var `0x13` == 4 calls `f_70003fdc78`(`0x87`) | I |
| `0x7000ff8144` | var `0x13` == 4 branch calling `f_70003fdc78`/`f_70003fddc4`/`f_70003e92f4` | I |
| `0x7000ff84f0` | `PXP_MILB` slot 11: calls `f_70003de770` with `x1` = 0 and bounds the result by `0x128` | I |
| `0x7000ff8544` | calls `f_7000edd1b0` on the `f_70006b3c50` result and subtracts 1 | I |
| `0x7000ff85b0` | calls `f_7000edd6c0` and returns `x0`-5 clamped | I |
| `0x7000ff8610` | scans list at `+0x900` while `+0x2f4` >= 1, caps at 5 | I |
| `0x7000ff86c4` | computes a float from `+0x28`/`+0x30` and compares with 70 | I |
| `0x7000ff8794` | maps `x1` <= 9 to a flag then long 766-op body | I |
| `0x7000ff87b0` | 876-line routine with a loop at L_7000ff87dc calling `f_7000ff93c0` and `f_7000ff9770` | I |
| `0x7000ff93c0` | indexes byte table at `+0x5d0` by (`x1`-`x0`)/8 then `f_7000ff9770` | I |
| `0x7000ff9770` | compares floats at `+0x4` and stores a pointer at `x20` | I |
| `0x7000ff98e8` | lazy accessor for the "`PlayByPlay_PG`" object: creates it at `+0x228` once and returns the pointer | C |
| `0x7000ff9944` | constructs object: class ptr at `+0x0`, 0 at `+0x8`, `f_70003ef934` at `+0x20` | C |
| `0x7000ff9984` | `PGPXP` marker-pool slot 0: 5-line tail call into `f_70003e5418` | I |
| `0x7000ff9988` | `PGPXP` marker-pool slot 1: runs slot 0's routine, then tail-calls `f_70003d3d70` | I |
| `0x7000ff99ac` | `PGPXP` marker-pool slot 2: one-time init protected by `__cxa_guard_acquire`, walking `+0xc80` and `+0xc88` | C |
| `0x7000ff9a74` | helper: dispatches slot `+0x50` of the object in `x2` and stores the boolean at `+0x8` of `x19` | I |
| `0x7000ff9b9c` | `PGPXP` marker-pool slot 4: when the `+0x8` flag is set, zeroes `+0x28` and resets `+0x30` to 1:1 | I |
| `0x7000ff9bb4` | empty function, 5 lines: prologue and return only | I |
| `0x7000ff9bb8` | menu callback using "`Options Explorer`": switches on `x0 - 0x33` and reads the `+0xa8c` option index | C |
| `0x7000ff9d2c` | formats the "`[HALF INNING]`" script tag into the `+0x154` buffer and dispatches when `+0xc` is set | C |
| `0x7000ff9dd0` | walks the `+0x628` list until null and zeroes `+0x28` | I |
| `0x7000ff9e10` | virtual dispatch at vtable `+0xf8` after `f_7000dcfcd4` | I |
| `0x7000ff9ee0` | dispatch stub: for `x0` equal to `0x170` with a zero first word, tail-calls `f_70003df4b8` with `x1` = 0 | I |
| `0x7000ff9f8c` | `PGPXP` marker-pool slot 3: loads `+0xfc8`, calls `f_70005e69d0` with `0x1c`, then tail-calls `f_70003e5444` | I |
| `0x7000ffa094` | `PGPXP` marker-pool slot 5: when `+0x8` is set and the `+0x28` float is positive, follows the `+0x628` ob... | I |
| `0x7000ffa154` | `PGPXP` marker-pool slot 10: loads the `PGPXP` marker bank and its Audio Marker Pool | C |
| `0x7000ffa268` | forwards `x1+0x20` to `f_70003dfc0c` and tests the `+0xc` flag | I |
| `0x7000ffa2b4` | lazy accessor for the "`PlayByPlay`" object: allocates it at `+0x228` on first use | C |
| `0x7000ffa310` | getter: returns the pointer stored at `+0x228` of `x8`; 9 lines, no calls | I |
| `0x7000ffa320` | writes `0x131` at `+0x3850` then tails `f_700102b5c8` | I |
| `0x7000ffa368` | vtable slot 0 constructor: class ptr at `+0x0` then `+0x2fb0` init | I |
| `0x7000ffa3b0` | PXP vtable slot 1: runs the constructor-shaped `f_7000ffa368`, then tail-calls `f_70003d3d70` | I |
| `0x7000ffa3d4` | PXP slot 31: `DoIntroLineupLeadInPXP` - builds the lineup intro lead-in with strncpy and rand | C |
| `0x7000ffae90` | PXP slot 29: 1661-line state handler, 1346 ops elided, fanning out to the e41 and fe sub-helpers | I |
| `0x7000ffc7a4` | PXP slot 53: 2904-line commentary handler with 25 indirect calls and `+0x19c` and `+0x220` stack slots | I |
| `0x7000fff318` | PXP slot 54: 2452-line twin of slot 53's dispatcher, entering through `f_7000e41840` | I |

</details>

---

_Generated by `tools/map_functions_doc.py` from `work/map/index/` (and `work/map/saves/schema.json` for Save schema). `tools/map_roles.py` and `tools/save_schema.py` build that input from the game's code and saves. The pages are rebuilt on every run, so edit the tools, not the output._
