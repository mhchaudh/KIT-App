<h1 align="center"><img src="readme-assets/title.svg" alt="KIT" width="100%"></h1>

<p align="center">
  <a href="https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu">Emulator</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#setup">Setup</a> &nbsp;·&nbsp;
  <a href="#tests">Tests</a>
</p>

**KIT** is a native Android app for keeping a personal inventory. Each item has a value, photos, tags and identifying details. The inventory shows the total value of whichever items match the current filters.

## Features

| Area | Capabilities |
| --- | --- |
| Inventory | Create and edit items with a description, acquisition date, make, model, serial number, value and comments. |
| Camera | Photograph items, select existing images or scan a barcode to start an entry. |
| Organization | Create colour-coded tags and apply them to several items at once. |
| Search | Combine keywords, tags, make, date and value ranges. Sort the results and review their combined value. |
| Accounts | Sign in with email and password to sync personal items and tags through Firestore. |

<details>
<summary><strong>Inventory preview</strong> · Item photos, tags and totals</summary>

[![KIT inventory showing tagged household items, prices and a total valuation](readme-assets/inventory.webp)](https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu)

[Original UI mockup](doc/UI_Mockup.png) · [Screen flow](doc/TotalFrame.png)

</details>

## Implementation

The app uses Java and Android Views. [ItemListController](app/src/main/java/com/example/kit/ItemListController.java) applies filters and sorting, while [ItemSet](app/src/main/java/com/example/kit/data/ItemSet.java) adds item values using `BigDecimal`. [Firestore listeners](app/src/main/java/com/example/kit/data/source/ItemDataSource.java) update the list when data changes.

I worked on the camera and barcode workflow in a six-person team. [CameraX feeds frames to ML Kit](app/src/main/java/com/example/kit/ScannerActivity.java), which returns a barcode to the item form. Matching codes fill in details from a [small local catalogue](app/src/main/java/com/example/kit/data/source/BarcodeDataSource.java). For an unknown code, the form fills only the serial number.

## Setup

Use Android Studio with JDK 17 and Android SDK 34. The minimum device version is Android 9 (API 28).

1. Open the repository in Android Studio and register `com.example.kit` in a Firebase project.
2. Enable email/password authentication and create a Cloud Firestore database. Restrict personal item and tag records to their owners.
3. Replace `app/google-services.json` locally with your project's configuration. Keep that change out of commits.
4. Sync Gradle and run the `app` configuration on an emulator or phone. Barcode scanning requires camera access.

## Tests

With an emulator or device connected, run the instrumented suite from the repository root.

```sh
sh gradlew connectedDebugAndroidTest
```

[ItemSetTest](app/src/androidTest/java/com/example/kit/ItemSetTest.java) covers collection operations and totals. [MainActivityTest](app/src/androidTest/java/com/example/kit/MainActivityTest.java) covers item editing, tags, filters and deletion.

[MIT license](LICENSE)
