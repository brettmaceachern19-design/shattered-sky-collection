# Shattered Sky 4 in 1 (Android)

The official app: a retro "4 in 1" compilation of the Shattered Sky series, running fully offline.

1. **Shattered Sky**: the original turn-based anime fighter.
2. **Shattered Sky: Slash**: first-person glass-cutting duels.
3. **Shattered Sky: Shardfall**: survive the horde.
4. **Shattered Sky: Convergence**: the ultra game, built on Shattered Sky with Slash and Shardfall absorbed into it. Locked until you beat the other three once each.

Every push builds the APK with GitHub Actions and publishes it under **Releases** as `ShatteredSky4in1.apk`.

## Install on your phone
1. Open this repository's **Releases** page on your Android phone and download `ShatteredSky4in1.apk`.
2. Open the file. If asked, allow your browser or Files app to install unknown apps.
3. Tap **Install**.

The phone's Back button opens "return to menu" while you're in a game. Saves live inside the app and are separate from the browser versions.

## Updating the games
Replace `app/src/main/assets/index.html` with a new build and push; a new APK appears in Releases a few minutes later.
