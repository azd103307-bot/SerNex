# SerNex

Android app **serNEX v1.2.0** (`com.sernex.series`).

## APK inspection (by Pally, 27 Dec 2026)

- Native Android app written in Kotlin (~1000 classes, 81 dex files), versionName 1.2.0.
- Screens: Welcome/Splash, Main, Details, Episodes, Player, Downloads, Search, News, Notifications, Stats, Appearance, Settings, CreateAnime, Login, UserAnime, CrashReport.
- Features seen: ExoPlayer (androidx.media3) playback, foreground download service for offline episodes, community library (AnimePack encode/decode), backup, statistics, English translation file (assets/en.json), catalog fetching from Anime3rb (jsoup).
- Permissions: INTERNET, ACCESS_NETWORK_STATE, POST_NOTIFICATIONS, FOREGROUND_SERVICE, FOREGROUND_SERVICE_DATA_SYNC, RECEIVE_BOOT_COMPLETED, WAKE_LOCK, MANAGE_EXTERNAL_STORAGE, WRITE_EXTERNAL_STORAGE, BLUETOOTH_PRIVILEGED, DUMP.
- Signed with APK Signature Scheme v2.
- Source code: not included in the APK.

File to add: `serNEX_1.2.0.apk` (10.5 MB) at the repository root.
