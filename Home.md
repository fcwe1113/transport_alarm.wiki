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

## [main.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/main.dart)

This is the entry point of the whole program

### Entry point/app start initialization

* iOS: AppDelegate.swift executes `return super.application(application, didFinishLaunchingWithOptions: launchOptions)`

* android: MainActivity.kt runs `FlutterActivity()`

Both starts up the Flutter engine to run the rest of the app on (there is another point within the program that the flutter engine get started from, see the notification handling section for more details), the first file ran after the engine starts is main.dart. The file does the booting setup code needed for the rest of the app to work, to list them all:

1. Get the app's display language (via `LocaleSelectionService`) in line 30

2. Load the LICENSE file from the app's directory into memory (via `LicenseRegistry`) in line 32-37

3. Load the UK BODS API key from the included value compiled at build time in line 38

4. Clean up the app's working directory for any leftover files from last run in line 41, specifically any temp files not cleared previously (like from an unfinished operation from a previous crash). While the cleanup is an async method it was unawaited to not hold up the app opening process

5. Roll back unfinished locale change in line 45

6. load the appropriate localization string (via the `AppStrings`) according to what the stored settings were (via `SelectionService`) in line 46-48

7. Do the OS specific specific startup tasks

iOS:

1. Set the correct language settings over in swift on line 63 which triggers AppDelegate.swift line xxx

2. Pass the google maps API key over to swift in line 66-73 which triggers AppDelegate.swift line xxx

3. Ensure currently enabled alarms are using the current APNS token and if not, resync/reschedule the server to use the up to date token, cancels alarms that didn't get cancelled server-side, in line 74

Android:

1. Initialize the `AndroidAlarmManager` helper class in line 80, that is necessary to schedule android alarms

2. Initialize the `NotificationService` in line 81 that sets up notification channels and handles user opening the app by clicking the notifications, also asks the device for notification permissions

3. Resumes all alarms in line 82, if there are alarms that are not scheduled but should be, usually due to user force stopping the app

4. Asks for "Alarms & Reminders" permissions again if there are enabled alarms but no required permissions, runs step 3 again if permissions are newly granted, in line 83

OS-specific branching ends here and both verisons will do the same things again below

8. Look if the user had completed first time set up in line 55, if not then jump to set up screen, otherwise jump to the alarm list screen in line 56

### Other functionalities

main.dart is also where the app routes user to each screen, in line 144-175, triggering the app to show the corresponding screen according to the provided route string

appNavigatorKey (declared in [`app_navigator.dart`](https://github.com/fcwe1113/transport_alarm/blob/master/lib/app_navigator.dart) line 7) is used to carry the screen routing functionality to other screens so other screens can just call the key to trigger a screen change

appLanguageCodeNotifier (declared in [`l10n/app_language_state.dart`](https://github.com/fcwe1113/transport_alarm/blob/master/lib/l10n/app_language_state.dart) line 4) is used in line 123 to refresh the whole app to apply the user's newly changed language settings

## Services

Here is a list of "Services", or utility methods and classes that are needed across different parts of the app.

### `LocaleSelectionService`

Fetches the app language settings and enabled locale settings from flutter's `SharedPreferences` plugin

### `ApnsTokenService`

Sets up a continuous handler for the iOS APNS token from the swift code, the token can be fetched via `getToken()`