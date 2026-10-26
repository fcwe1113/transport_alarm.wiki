# Welcome to the transport_alarm wiki!
This is written mostly for my own use, but it is also here for you if you wanted to learn about how the code works, and to contribute code into the project.

The wiki will be split into a few big categories, split into the uses for each file. With all starting from [main.dart](https://github.com/fcwe1113/transport_alarm/wiki/main.dart)

* Interfaces

* Services

* Locales

* Models

* Screens

* Localization 

* Alarm scheduling mechanism

* Swift code

* Server code

## Services

Here is a list of "Services", or utility methods and classes that are needed across different parts of the app.

### `LocaleSelectionService`

Fetches the app language settings and enabled locale settings from flutter's `SharedPreferences` plugin

### `ApnsTokenService`

Sets up a continuous handler for the iOS APNS token from the swift code, the token can be fetched via `getToken()`