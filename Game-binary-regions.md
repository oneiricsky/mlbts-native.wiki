The game's `main` module is 28 MiB of code, so it is described in six address ranges. Each region page has a table per 256 KB window and the key functions, written from the index (strings, vtables, callers). Roles tagged inferred or guess are leads, not facts; only one function body has been read in full. See [The game binary](The-game-binary) for the overview and [Known game functions](Known-game-functions) for what is confirmed.

| Region | Addresses | What is in it |
|---|---|---|
| [Region A](Region-A) | `0x7000000000-0x70005fffff` | texture/JSON/mesh utilities and the MSDF generator, core match simulation and AI, engine core (allocator, GPU wait) |
| [Region B](Region-B) | `0x7000600000-0x7000bfffff` | serialization, create-player, rosters and franchise, UI widgets, online and Diamond Dynasty code, Road to the Show hub |
| [Region C](Region-C) | `0x7000c00000-0x7000ffffff` | league and player screens, storylines, replay vault, records and awards, play-by-play commentary |
| [Region D](Region-D) | `0x7001000000-0x70013fffff` | the 12-state game flow, stadium lighting manager, Home Run Derby, pad update |
| [Region E](Region-E) | `0x7001400000-0x70017fffff` | animation, engine base classes, online client, OpenSSL, character assets, class boilerplate |
| [Region F](Region-F) | `0x7001800000-end of main, and the sdk module` | substitution logic, Sony audio, Bink video, import thunks, the Nintendo SDK groups |
