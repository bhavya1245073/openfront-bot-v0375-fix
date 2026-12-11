# OpenFront Bot — v0.37.5 fixed build

Userscript build of [Deeznull2/openfront-bot](https://github.com/Deeznull2/openfront-bot) script 0.6.3.7, rebuilt unchanged against the OpenFrontIO engine tag v0.37.5 (commit fdcc0a3e211fad86077a029a2d6a5346aa038615) by the author's own `userscript-source/build.mjs --live`. Header version bumped to 0.6.3.8.

Why: the published 0.6.3.7 build bundles engine v0.36.9. On live v0.37.5 games its shadow resync fails permanently with `SnapshotError: Player: record version 2 is newer than this build supports (1)` (v0.37 added the Player `playable` field), freezing the bot.

Build notes: the author's `hunt.ts`/`huntLogic.ts` lobby-relay modules were never committed to the repo, so they are stubbed off in this build (hunt/farm relay features disabled; the core shadow bot is unchanged). `@updateURL`/`@downloadURL` point to this repo so Tampermonkey auto-updates from here instead of reverting to the v0.36.9 build.
