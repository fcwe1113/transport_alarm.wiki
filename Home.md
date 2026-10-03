# Welcome to the transport_alarm wiki!
This is written mostly for my own use, but it is also here for you if you wanted to learn about how the code works, and to contribute code into the project.

The wiki will be split into a few big categories, split into the uses for each file. With all starting from main.dart*

* Interfaces

* Services

* Locales

* Models

* Screens

* Localization 

* Alarm scheduling mechanism

* Swift code

## main.dart

This is the entry point of the whole program, triggered when:

* iOS: AppDelegate.swift executes `return super.application(application, didFinishLaunchingWithOptions: launchOptions)`

* android: MainActivity.kt runs `FlutterActivity()`

Both starts up the Flutter engine to run the rest of the app on, the first file ran after the engine starts is main.dart. The file does the booting setup code needed for the rest of the app to work, to list them all:

1. get the app's display language (via `LocaleSelectionService`)

2. load the appropriate localization string (via the `AppStrings` class)

3. get the googlemaps api key

4. (iOS only) get the device's APNS token and store the token in `ApnsTokenService`

5. check if the user completed first use setup before

6. enter the main app with `runApp`

The code then builds the root widget the rest of the app lives under, it hooks up the 

## Services

Here is a list of "Services", or utility methods and classes that are needed across different parts of the app.

### `LocaleSelectionService`

Fetches the app language settings and enabled locale settings from flutter's `SharedPreferences` plugin

### `ApnsTokenService`

Sets up a continuous handler for the iOS APNS token from the swift code, the token can be fetched via `getToken()`