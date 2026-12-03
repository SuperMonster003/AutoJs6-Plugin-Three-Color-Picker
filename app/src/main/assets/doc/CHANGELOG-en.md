******

### Release history

******

# v2.0.3

###### 2026/12/04

* `Fix` When the plugin appearance differs from the system (for example a light system with the plugin following a dark AutoJs6), a cold start first showed the system's night mode and language and then jumped to the plugin's. The plugin now remembers the last AutoJs6 language, night mode and theme color, so the first screen of a cold start already uses them; on Android 12 and later it also tells the system its appearance, so from the second start after installation the splash screen uses it right away too (on Android 11 and earlier the splash screen still follows the system)

# v2.0.2

###### 2026/11/20

* `Improvement` The release history moved from a dialog to its own page that expands and collapses by version: a collapsed version shows its date and the number of entries per category, an expanded one names each category once; all versions can be expanded or collapsed at once, the newest one opens expanded, and the plugin name is shown as the subtitle
* `Improvement` Rewrote the instructions shown in Plugin Center in four parts: getting started, main features, requirements and FAQ
* `Dependency` Added Jetpack Compose BOM 2026.09.00 (release history page)
* `Dependency` Upgraded shared build plugins version 1.9.0 -> 1.9.7

# v2.0.1

###### 2026/10/17

* `Fix` Complete missing translations in update settings
* `Fix` In the Arabic interface, 3-Color Picker no longer appears reversed as Color Picker-3
* `Fix` Release history now groups changes by version with dates and change types, instead of showing raw formatting symbols
* `Improvement` Plugin Center icons use the sizes, positions, light and dark artwork, and circular backgrounds adjusted in Icon Studio, retaining reproducible sources and parameters
* `Improvement` Android App info icons share Icon Studio artwork and light/dark backgrounds while preserving transparent Plugin Center artwork and existing launcher choices

# v2.0.0

###### 2026/10/03

* `Hint` Version 2.0 uses the new application ID io.github.supermonster003.autojs6.plugin.three.color.picker. Android installs it as a separate app; the old app can remain installed and settings are not migrated automatically. Grant permissions again and use AutoJs6 versionCode 5316 or later for host integration. The AutoJs6 drawer label remains Screen color picker
* `Improvement` Screen Color Picker is now 3-Color Picker, with a new home screen, light/dark artwork and four launcher icon modes
* `Improvement` Design reference to MT Manager (bm.mt.plus) v2.26.9, acknowledgements and a rights-concern response policy are available in Settings and the project documentation
* `Improvement` Consistent visual sizing for launcher and Plugin Center icons, with transparent backgrounds and neutral black, white or grayscale artwork

# v1.2.0

###### 2026/09/30

* `Feature` Unify standalone settings with language, night mode, theme color and launcher icon in this order. Appearance follows AutoJs6 by default with system fallback, neutral surfaces and complete control tinting. Choices apply only after confirmation; add a shared HEX/RGB theme preview and make adaptive automatic the launcher default while preserving explicit choices during upgrades.

# v1.1.3

###### 2026/09/19

* `Fix` SDK XML v4 parsing warnings with AGP 9.1 and APK native alignment checks incorrectly triggered by JVM unit-test assembly tasks, using shared build plugins 1.8.3
* `Improvement` Raise targetSdk to 37 (Android 17) after compileSdk; the plugin's behavior does not depend on the new target

# v1.1.2

###### 2026/09/16

* `Fix` Release the old overlay permission dialog when the screen is recreated to prevent stale windows and focus conflicts

# v1.1.1

###### 2026/09/15

* `Improvement` Raise compileSdk to 37 (Android 17); targetSdk stays at 36 until the behavior that depends on the target is verified

# v1.1.0

###### 2026/09/13

* `Feature` Local release history is available from the interface, with localized text and an English fallback
* `Improvement` Release packages are checked for a complete signing configuration, exact APK contents and reproducible documentation
* `Improvement` Keep a base PNG launcher asset derived from the existing icon and reference it from the documentation

# v1.0.1

###### 2026/09/11

* `Fix` Prevent a ThemeEnforcement crash by giving Material buttons created from the service/application Context an explicit Material theme
* `Fix` Show the AutoJs6 drawer tool only while the plugin is enabled in Plugin Center, and restore it after re-enabling
* `Improvement` Build verification rejects accidental native dependencies and produces a JSON report

# v1.0.0

###### 2026/09/01

* `Feature` Run the same APK independently from the launcher or as the AutoJs6 Screen Color Picker extended tool
* `Feature` Use a touch-friendly floating picker with a magnified sample, coordinates, HEX, RGB, and HSL
* `Feature` Use the contract v1 Binder interface with getInfo, getState, getStartPendingIntent, and stop
* `Feature` Use the local interface and documentation in 10 languages with fully offline color processing
* `Improvement` Handle overlay, screen capture, foreground service, and notification permission flows explicitly with a stop action
* `Improvement` Support the AutoJs6 Wake protocol and minimum host version 5278 with CI and documentation drift checks
