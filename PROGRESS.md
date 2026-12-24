# Progress

## Done and tested (./test-core.sh, JDK 21):  checks pass
Giveaway engine, all 8 game modes (Trivia and Team Battle removed on request), one winner each, auto draw, commands, persistence, Twitch IRC parsing, YouTube message parsing.

## Written and compiled, NOT run against the live services
Twitch OAuth/chat client, YouTube OAuth/live chat client.

## Written, NEVER COMPILED (Fabric/Mojang repositories were unreachable)
DoomedGiveawayMod, client/*, gui/*, build.gradle, fabric.mod.json, CI workflow.
Dependency versions in gradle.properties are from memory.

## Next steps
1. Run `gradle build`; fix compile or dependency errors.
2. In game: open with G, check every tab at GUI scales 2-4, run all 8 games, compare HUD with reference screenshot, check player heads.
3. Test real Twitch and YouTube sign-in, chat, reconnect.
4. HUD now follows the reference screenshot (not yet seen running).
5. Only after 1.21.1 works: add newer Minecraft versions.
