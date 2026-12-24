# Doomed Giveaway Mod

## Build (not yet done: see PROGRESS.md)
Option A: push this folder to a GitHub repository. The `build` workflow produces the JAR as a downloadable artifact.
Option B: install JDK 21 and Gradle 8.11.1, then run `gradle build`. The JAR is in `build/libs/` (ignore `-sources`).

## Install
Install Fabric Loader for 1.21.1, put Fabric API and the mod JAR in `mods/`, start the game and press **G**.

## Twitch
1. At dev.twitch.tv/console register an application. Client type: **Public**. Redirect URL: `http://localhost`.
2. In the Chat tab paste the Client ID, press Sign in, enter the code in the browser, then Connect.
Leave Channel blank to use your own.

## YouTube
1. In Google Cloud Console create a project and enable **YouTube Data API v3**.
2. Configure the OAuth consent screen and add yourself as a test user.
3. Create an OAuth client of type **Desktop app**. Paste its ID and secret into the Chat tab.
4. Start your livestream, press Sign in, then Connect.
In "Testing" publishing status Google expires the sign-in after 7 days. Reading chat uses API quota;
raise "YT poll min" on long streams and watch usage in the Cloud Console.

## Running a giveaway
Set the prize (Rewards), pick a game (Games), press Open (Dashboard). Viewers type `!join Name`
(change the command to e.g. `!crazy` under Settings). When the timer ends the selected game starts
automatically and picks one winner. Run game draws early, or draws again if a winner does not respond.
In answer games, entered viewers type the answer in chat; if nobody solves it, the winner is random. Deliver prizes by hand and mark them in History.

## Good to know
- A typed username does not prove the viewer owns that account. Verify before delivering.
- One entry per chat account and per Minecraft name. The same person using Twitch and YouTube with two
  different names cannot be detected.
- Manual picks are labelled "(manual)" in history.
- Tokens are stored as plain text in `config/doomedgiveaway/credentials.json`. Never share that file.
- Chat replies are off by default. On YouTube they use much more quota than reading.
- Check your platform's and server's rules on giveaways before running one.

## Compatibility
Target: Minecraft 1.21.1. No version is verified yet.
