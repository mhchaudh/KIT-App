# KIT

KIT keeps a photo inventory of your belongings on Android. Tag your desk, monitor and chair as **Office**, then filter by that tag to see the total value of your setup.

**[Open emulator](https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu)** &nbsp; · &nbsp; [UI sketches](doc/UI_Mockup.png) &nbsp; · &nbsp; [Tests](app/src/androidTest/java/com/example/kit)

[![KIT showing a household inventory, colour-coded tags, item prices and a total valuation](readme-assets/inventory.webp)](https://appetize.io/app/b_slap62sbjl4o4ifhymgyjn3lbu)

## Adding an item by barcode

I worked on barcode capture for our six-person team. [ScannerActivity](app/src/main/java/com/example/kit/ScannerActivity.java) feeds CameraX frames to Google ML Kit. When it finds a barcode, it passes the value back to the [item form](app/src/main/java/com/example/kit/ItemEditFragment.java).

If the code matches an entry in the [local catalogue](app/src/main/java/com/example/kit/data/source/BarcodeDataSource.java), KIT fills in the stored details. Otherwise it puts the code in the serial number field so you can enter the rest yourself.

## Try it with a camera

The browser emulator works for exploring the inventory. To scan a physical item, run the Java app on an Android phone.

1. Open the repository in Android Studio with JDK 17 and Android SDK 34.
2. Register `com.example.kit` in your Firebase project. Enable email/password authentication and create a Cloud Firestore database.
3. Replace `app/google-services.json` in your local checkout with your own Firebase config. Set Firestore rules so each signed-in user can access their own items and tags.
4. Sync Gradle and run the `app` configuration on Android 9 (API 28) or newer. Grant camera access when prompted.
