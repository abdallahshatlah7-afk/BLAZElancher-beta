# BLAZE Launcher — early Android project

This is a Kotlin + Jetpack Compose starter project, not a finished launcher APK.

## Current prototype behavior
- Shows the BLAZE home screen and Java / Bedrock / Rust cards.
- Bedrock button opens the Telegram group URL supplied in the conversation.
- Java and Rust buttons clearly report that their launch integrations are not implemented yet.

## Important implementation notes
- A real Java launcher needs an Android-compatible runtime/renderer integration, version installation, authentication, and license-compliant integration with an open-source launcher core.
- Bedrock is proprietary. This project does not bundle Minecraft or download unauthorized game APKs.
- Volt Plus must be distributed from a source authorized by its developer. Android must show its normal installation confirmation; this project does not hide or silently install apps.
- Hiding a launcher icon is not guaranteed across Android versions and device launchers.

## Build
Open this folder in Android Studio with Android SDK 35 installed, sync Gradle, then Build > Build APK(s).
