<img src="doc/KitLogo.PNG" alt="KIT App logo" width="100">

# KIT App

A native Android inventory manager for keeping track of personal items.

[Try the Android demo](https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu) · `Java` `Firebase` `CameraX` `ML Kit`

## Features

- User-specific item inventories with real-time Firestore synchronization.
- Barcode recognition using CameraX and Google ML Kit.
- Automated item entry, cached barcode lookups and camera-based documentation.
- Multi-criteria filtering for finding items.

<img src="doc/UI_Mockup.png" alt="Original KIT App interface mockups" width="800">

## Development

Built in a six-person team. My work included camera integration, barcode recognition and inventory entry.

| Layer | Tools |
| --- | --- |
| Mobile | Java, Android SDK, Android Studio |
| Data and authentication | Cloud Firestore, Firebase Authentication |
| Camera and scanning | CameraX, Google ML Kit |
| Testing | JUnit, Espresso |

## Run locally

1. Clone the repository and open it in Android Studio.
2. Create a Firebase project and register the Android package `com.example.kit`.
3. Add your `google-services.json` file under `app/`.
4. Enable Authentication and Firestore, and configure access rules for your test project.
5. Sync Gradle and run on an emulator or Android device (API 28 or later).

[Source](app/) · [Design documentation](doc/) · [License](LICENSE)
