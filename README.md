# Phone Catalog (Android)

A small Android app in Java that shows a single phone's product page in two swipeable tabs: a product image and a list of specifications.

Built in August 2024 as an assignment to practice Android fundamentals (tabs, fragments, ViewModel/LiveData). The data is hard-coded; it is not connected to any API or database.

Walkthrough video: https://www.loom.com/share/768bc6218d774134b3c0ba05bfab7827?sid=22f1ee58-eb25-48df-ad88-f51dedc2ecbd

## Features

- App bar with the app title and two tabs, switchable by tapping or swiping:
  - **Display**: a product image of the phone.
  - **Information**: a scrollable list of specifications (dimensions, weight, build, colours, display, resolution, CPU, chipset).
- A floating action button that shows a contact message in a Snackbar.
- Light and dark (night) themes from the Material Components template.

## Tech stack

- Java 8 language level, Android SDK (compileSdk/targetSdk 33, minSdk 24)
- Android Gradle Plugin 7.4.2, Gradle 7.5 (wrapper included)
- AndroidX: AppCompat, ConstraintLayout, ViewPager, Lifecycle (ViewModel, LiveData)
- Material Components (TabLayout, FloatingActionButton, Snackbar)
- View Binding

## Running it

1. Open the project folder in Android Studio (a version that supports AGP 7.4, for example Electric Eel or newer) and let Gradle sync.
2. Run the `app` configuration on an emulator or a device with Android 7.0 (API 24) or later.

From the command line, with an Android SDK installed and `ANDROID_HOME` set:

```bash
./gradlew assembleDebug        # APK in app/build/outputs/apk/debug/
./gradlew installDebug         # install on a connected device or emulator
```

## Project structure

```
app/src/main/
  java/com/example/minosi/
    MainActivity.java              sets up ViewPager + TabLayout and the floating button
    ui/main/
      SectionsPagerAdapter.java    two pages: "Display" and "Information"
      PlaceholderFragment.java     one fragment class; shows an image, a list or text depending on the tab
      PageViewModel.java           maps the tab index to its content with LiveData
      RecyclerAdraptor.java        a RecyclerView adapter (written but not used by the current screens)
  res/layout/                      activity_main.xml, fragment_main.xml
  res/drawable/iphone.png          the product image
```

The package name `com.example.minosi` comes from the original Android Studio project name.

## What I learned

- Building a tabbed UI with `ViewPager`, `TabLayout` and a `FragmentPagerAdapter`.
- Separating content from views with a `ViewModel` and `LiveData` (`Transformations.map`).
- Switching a fragment between an `ImageView`, a `ListView` and a `TextView` based on its data.
- Working with Material Components and Gradle-based Android builds.

## Known limitations

- Shows one phone only; all content is hard-coded in `PageViewModel`.
- Uses `ViewPager`/`FragmentPagerAdapter`, which are deprecated in favour of `ViewPager2`.
- No tests beyond the Android Studio template tests.
- The contact address in the Snackbar is a placeholder.

## License

MIT, see [LICENSE](LICENSE).
