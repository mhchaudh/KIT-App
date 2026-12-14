<p align="center"><img src="doc/KitLogo.PNG" alt="KIT App logo" width="90"></p>
<h1 align="center">KIT App</h1>
<p align="center">A native Android app for keeping track of personal belongings.</p>
<p align="center"><a href="https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu"><strong>Try the Android demo</strong></a></p>

<p align="center"><img src="https://raw.githubusercontent.com/mhchaudh/Portfolio-2/main/public/kit.png" alt="KIT App preview" width="85%"></p>

## Features

- Personal inventories with real-time Firestore synchronization.
- Barcode scanning and automatic item entry.
- Camera-based item documentation and cached barcode lookups.
- Inventory search and filtering.

Built by a team of six using Java, Android, Firebase, CameraX and Google ML Kit. The original interface mockups and design documents are in [doc/](doc/).

## Development

1. Clone the repository and open it in Android Studio.
2. Create a Firebase project with the Android package `com.example.kit`.
3. Place `google-services.json` in `app/`.
4. Enable Firebase Authentication and Firestore and configure access rules.
5. Sync Gradle and run on an emulator or device with Android API 28 or later.

[Source](app/) · [License](LICENSE)
