---
name: build-mobile-or-desktop-app
description: Build a mobile app or desktop app with Floot. Use when the user wants an iPhone, iPad, iOS or Android app, wants their Floot app on the App Store, TestFlight or Google Play, or wants a Windows or Mac desktop app. Not for native code projects in Swift, Kotlin, React Native, Flutter or Electron that the user already maintains.
---

# Build a mobile or desktop app with Floot

Floot builds mobile and desktop apps from a web app, so one project serves the web, phones and computers.

If Floot's tools are missing or ask for sign-in, use the `connect-floot` skill first.

## Steps

1. **No app yet:** build it with the `build-web-app` skill, designed for the target screen from the start. **Existing Floot app:** open it with `list_projects` and `list_files`.
2. Read the guide for the target: `floot-native-mobile-app` for phones, `desktop-app` for Windows and Mac.
3. Check the app suits the target:
   - Phone: touch-sized controls, no hover-only actions, safe areas, and a usable layout at phone width.
   - Desktop: works in a resizable window and with a keyboard.
4. Add device features only when the app needs them, reading that feature's guide first, such as `push-notification` or `ios-widgets`.
5. Run `typecheck` and fix any errors.

## Before starting a build

- Store submission needs the user's own Apple Developer or Google Play developer account. Say so early. The user connects them through Floot's card; never ask for those credentials in the chat.
- Builds can be limited by plan. Read `get_publish_status` first, tell the user what remains, and start a build only when they ask for one.
- Ask for the mobile or desktop build explicitly when calling `publish_app`, as the `publishing` guide describes.

## Done means

- The web version is live, the build has started, and the user knows where to follow it.
- Don't say an app is in a store until its status says so. Store review is done by Apple or Google and takes its own time.
