# Tv Town — phone standalone adaptation (initial source patch)

This patch makes Tv Town launch as an ordinary Android application instead of registering itself as the device Home/default launcher.

Changes:
- MainActivity now has a normal `MAIN` + `LAUNCHER` entry.
- Removed the `HOME` + `DEFAULT` intent filter from MainActivity.
- Kept the optional Leanback launcher entry for Android TV compatibility.
- Removed `excludeFromRecents`, `clearTaskOnLaunch`, and `stateNotNeeded` from the main activity; the app now behaves like a regular task.
- Removed the privileged `WRITE_SECURE_SETTINGS` and boot receiver declarations used to repair a Home helper automatically.
- Removed the startup call that attempted to restore the Home helper.
- Removed the logic that switched Tv Town back to the default Home when launched from the app list.
- Changed the app display name to `Tv Town`.

Important limitations:
- This is an initial standalone-launcher patch, not a complete phone UI conversion.
- The existing UI is designed around a 1920x1080 TV canvas and primarily D-pad navigation. Touch-first controls and responsive portrait layouts still need implementation and device testing.
- The app's existing activity layouts remain landscape-oriented in this initial patch.
- An APK was not built: the build environment has no Android SDK and could not download Gradle because network access to services.gradle.org is unavailable.
- Original package id remains `com.nareshjagriya.tvtown` to avoid unnecessary package/data migration.
