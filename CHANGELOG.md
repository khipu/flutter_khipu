# 1.9.1

Android moves from `khipu-client-android 2.28.5` to `2.30.1`, which brings this line what 1.7.4,
1.7.5 and 1.7.6 brought to 1.7.x. The newest piece, 2.30.1, improves how a payment is resumed
when Android kills your app's process during it. Recommended for every app that uses this plugin.

The plugin's API does not change, and neither do the values of `result` and `failureReason`.

**Your app no longer needs Khipu's Maven repository.** Khipu's client is on Maven Central from
2.30.0 on, so `google()` and `mavenCentral()`, which `flutter create` already declares, are
enough. If you added `https://dev.khipu.com/nexus/content/repositories/khenshin` to your Gradle
repositories only for this plugin, you can remove it. 1.9.0 and earlier still need it.

**Release builds no longer need Khipu's ProGuard rules in your app.** Khipu's client now ships
them inside its AAR, and R8 applies them on its own. Until now, an app built in release with
minification that had not copied those rules from docs.khipu.com built without errors, but the
payment failed as soon as it started: the payment screen closed by itself and the result came back
as an error with no events. If you copied the rules into your `proguard-rules.pro`, they do no harm,
and you can remove them.

**Your app gets smaller.** Khipu's client now decodes the QR code of a bank authorization with
ZXing instead of Google ML Kit. ML Kit's barcode scanner brought a native library,
`libbarhopper_v3.so`, into every ABI, plus its models and its telemetry. The APK stores that
library uncompressed, at 3.2 to 5.9 MB per ABI: 14.1 MB of a release APK built for three ABIs.

**One permission no longer arrives through this plugin.** ML Kit's telemetry declared
`android.permission.ACCESS_NETWORK_STATE`, and Android merged it into your app's manifest. Neither
this plugin nor Khipu's client needs it, so it is gone. If your own Android code calls
`ConnectivityManager` without declaring that permission, it was only working because of ML Kit:
declare it in your `AndroidManifest.xml`, or that call throws `SecurityException`. Likewise, any
ProGuard rule or packaging exclude you kept for ML Kit or `libbarhopper` only because of this
plugin can go.

**Xcode 27 needs iOS 15.0.** It refuses to build any target below iOS 15.0, and Flutter's app
template sets 13.0, so an app fails before this plugin is involved. The README now says what fixes
it on each packaging path: the Runner target at 15.0 always, and with CocoaPods also a
`post_install` that forces 15.0 on every pod.

The README's Android repository snippet is now Kotlin DSL, which is what `flutter create`
generates. The published package no longer includes files the repository's `.gitignore` excludes,
such as the IDE module file that 1.8.0 and 1.9.0 carried.

The iOS pin does not move: `KhipuClientIOS 2.17.1`.

# 1.9.0

Carries everything in 1.7.2 onto the current line, and adds what the maintenance line
deliberately does not get: the repository now has continuous integration.

**This is a minor release, not a patch, because the payment behaves differently on iOS.** A payer
who declines the location permission no longer ends the operation — the payment continues,
matching Android. Both native clients move forward here too: Android to
`khipu-client-android 2.28.5` and iOS to `KhipuClientIOS 2.17.1`. See the 1.7.2 entry for the
rest of what both native clients bring, including the Android crash that killed the host app's
process.

Every push now runs the analyzer, the Dart tests, the Kotlin tests and a publish dry run with a
cap on the tarball size, and builds the example for Android. iOS builds nightly, against both
Swift Package Manager and CocoaPods.

The podspec had been claiming version 0.0.1 since it was first written. A test now compares it
against the pubspec, and compares the KhipuClientIOS pin between the podspec and Package.swift, so
the two iOS packaging paths cannot drift apart.

The Android build drops its AGP 7.3.0 buildscript block, which contradicted the AGP 9 support
1.8.0 was about, moves to Java 11, and raises `compileSdk` from 34 to 36. That last change is
consumer-visible: a plugin module built against `compileSdk 36` needs a sufficiently recent AGP,
and an older AGP rejects a `compileSdk` above its own maximum unless the app sets
`android.suppressUnsupportedCompileSdk` in its `gradle.properties`. The test-only Mockito
dependency moves to a version that works under JDK 21, so the build no longer opts into Byte
Buddy's experimental instrumentation.

Nothing changes in the plugin's Dart API.

# 1.8.0

Migrates the plugin to Built-in Kotlin. It no longer applies the Kotlin Gradle Plugin (KGP)
itself: AGP 9 ships Kotlin support of its own, and applying KGP on top of it fails the build.

This raises the minimum supported version to Flutter 3.44 and Dart 3.12. The bump is not
cosmetic. Flutter applies `kotlin-android` to plugin subprojects itself, and that behaviour
landed in 3.44.0 — on anything older, a plugin that does not apply KGP has its Kotlin sources
left uncompiled. If your app is on Flutter 3.41 or earlier, stay on the 1.7.x line: it is
maintained on the `1.7.x` branch and still receives critical fixes.

Nothing changes in the plugin's API or behaviour, and the compiled bytecode still targets
Java 8. What changes is that an app using this plugin no longer gets the warning Flutter emits
for plugins that apply KGP, and will keep building once Flutter turns that warning into an
error.

# 1.7.2

**Read this before upgrading: the payment behaves differently on iOS.** Until now, a payer who
declined the location permission ended the operation there. From this release the payment
continues instead, which is what Android has always done. If you relied on the old behaviour,
this changes what your users experience. It is a patch release only because the 1.7.x line has
no minor number available below the already-published 1.8.0.

Both native clients move forward: Android to `khipu-client-android 2.28.5` and iOS to
`KhipuClientIOS 2.17.1`. On Android, the pinned Khenshin protocol library was missing
a `FailureReasonType` constant the iOS library already had, and an unknown value there does not
degrade — the generated parser throws, and that throw escaped uncaught onto the socket's event
thread and took the host app's process with it. The Khipu client now guards every socket
listener, treats all four terminal message types as terminal, and returns a result to the
merchant even when it cannot parse the message that ended the operation. It also synchronizes
its cookie jar, which held cookies in an unsynchronized set while OkHttp called it from several
dispatcher threads at once; the resulting `ConcurrentModificationException` surfaced on a
background thread, uncaught, and killed the host app's process — leaving no callback and no
exception behind. On iOS, besides the
location change above, a failure inside CoreLocation used to leave the payment spinning with no
error and no way out; it now reports null coordinates and carries on. The iOS client also fixes
a force-cast of a socket frame and a force-unwrap of an optional decryption result, neither of
which the surrounding `do`/`catch` could contain because a Swift trap is not an `Error`, and
pins Starscream so the CocoaPods and Swift Package Manager graphs cannot drift apart.

The plugin-side hardening is separate and had no known trigger — the SDK's exits all carry a
result, including the back button, which opens Khipu's own abort dialog — but each path left the
Dart `Future` unresolved if it ever fired, and a payment that never answers is the worst thing
this plugin can do quietly.

The plugin now validates before it stores the pending result, answers from the payload rather
than the result code, treats a missing or malformed payload as an explicit `NO_RESULT` instead of
throwing inside the listener, and removes its activity result listener on detach instead of
accumulating one per screen rotation. A configuration change still leaves an operation in flight
untouched; only a permanent detach ends it.

New `PlatformException` codes: `NO_ACTIVITY`, `OPERATION_IN_PROGRESS`, `INVALID_OPTIONS`,
`LAUNCH_FAILED`, `NO_RESULT`, `ACTIVITY_DETACHED`. All of them, and the ones that already existed,
are now documented in the README — including which exist on only one platform.

On iOS, a second `startOperation` while Khipu is on screen is rejected with
`OPERATION_IN_PROGRESS` instead of presenting Khipu on top of Khipu.

The README also documents, for the first time, that Khipu's Android client declares location
permissions that the manifest merger adds to your app, when that flow actually fires, and what you
have to declare because of it.

Nothing changes in the plugin's Dart API.

# 1.7.1

Fixes how the plugin finds the view controller to present Khipu from on iOS. It used
`UIApplication.windows`, deprecated since iOS 15, which reports windows across every
connected scene; it now goes through the foreground-active window scene instead.

It also no longer presents from the root view controller unconditionally. If your app is
already presenting something of its own when you call `startOperation`, UIKit rejects
presenting on top of it and Khipu never appears. The plugin now walks up to whatever is
actually presented. Measured against real UIKit: with a modal on screen the old code
returned a controller that was already presenting, while the new code returns the modal.

Nothing changes when no modal is present — both resolve to the same controller.

# 1.7.0

iOS now supports Swift Package Manager alongside CocoaPods, so an app whose every plugin supports
SPM can drop CocoaPods entirely. The minimum iOS version is now 13.0 and the Khipu client for iOS
was bumped to 2.16.5.

That client version carries fixes for two crashes this plugin's migration surfaced: a Keychain
failure aborting the payment when "remember my credentials" was on, and force-unwrapped optional
protocol fields aborting the closing screens.

Fixes a crash where a payment whose `exitUrl` came back empty threw `type 'Null' is not a subtype
of type 'String'` from `KhipuResult.fromJson` instead of returning a result. Every `KhipuResult`
and `KhipuEvent` field was already declared nullable; the JSON parsing now matches.

The example app was rewritten to let every option be toggled before launching Khipu, instead of
launching automatically with a hardcoded operation id.

# 1.6.1

Khipu clients for iOS bumped to 2.16.2 and Android bumped to 2.27.0

# 1.6.0

add skipExitSuccessPage option and update Khipu SDK dependencies (Android 2.26.0, iOS 2.16.0)

# 1.5.13

Khipu clients for iOS bumped to 2.14.0 and Android bumped to 2.25.0

# 1.5.12

MethodChannel.Result can sometimes be null, this version fixes that

# 1.5.11

Khipu clients for iOS bumped to 2.13.7 and Android bumped to 2.24.0

# 1.5.10

Khipu clients for iOS bumped to 2.13.6 and Android bumped to 2.23.1

# 1.5.9

Khipu clients for iOS bumped to 2.12.1

## 1.5.8

Khipu clients for iOS bumped to 2.12.0 and Android bumped to 2.19.0

## 1.5.7

Khipu clients for iOS bumped to 2.11.0, compatible with XCode 26

## 1.5.6

Khipu clients for iOS bumped to 2.10.1 and Android bumped to 2.18.0

## 1.5.5

Khipu clients for iOS bumped to 2.9.4 and Android bumped to 2.16.1

## 1.5.4

Khipu clients for iOS bumped to 2.9.3 and Android bumped to 2.16.0

## 1.5.3

Khipu clients for iOS bumped to 2.8.0

## 1.5.2

Khipu client for android bumped to 2.7.6

## 1.5.1

Khipu clients for android bumped to 2.7.5 and iOS bumped to 2.7.7

## 1.5.0

Khipu clients for android bumped to 2.7.4 and iOS bumped to 2.7.6

## 1.4.0

Added LGPL LICENCE

## 1.3.1

Khipu clients for iOS bumped to 2.7.5

## 1.3.0

Khipu clients for android bumped to 2.7.3 and iOS bumped to 2.7.4

## 1.2.0

Khipu clients for android and iOS bumped to 2.7.2

## 1.0.2

Information about the sourceCompatibility and targetCompatibility options

## 1.0.1

Suggest to use the Android Gradle plugin Upgrade Assistant

## 1.0.0

First version of the Flutter plugin for Khipu, it implements the screens needed for a payer to authorize payments in iOS and Android devices
