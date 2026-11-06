# Welcome to the transport_alarm wiki!
This is written mostly for my own use, but it is also here for you if you wanted to learn about how the code works, and to contribute code into the project. If you want details on how the app works in a macro sense, see the [user guide](https://github.com/fcwe1113/transport_alarm/wiki/User-guide) here.

The wiki will be split into a few big categories, split into the uses for each file. With all starting from [lib/main.dart](https://github.com/fcwe1113/transport_alarm/wiki/main.dart)

* [Interfaces](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces)
1. [lib/transit/locale/transit_locale.dart](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces#libtransitlocaletransit_localedart): `TransitLocale`, which every region (HK, GB) implements
2. [lib/transit/transit_provider.dart](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces#libtransittransit_providerdart): `TransitProvider`, which every operator (KMB, Citybus, BODS) implements
3. [lib/transit/services/gtfs_sync_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces#libtransitservicesgtfs_sync_servicedart): `GtfsSyncProvider`, where a region’s timetable comes from and how it’s imported
4. [lib/transit/progress_callback.dart](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces#libtransitprogress_callbackdart): `ProgressCallback`, how long tasks report progress to the loading screen
5. [lib/transit/transit_operation.dart](https://github.com/fcwe1113/transport_alarm/wiki/Interfaces#libtransittransit_operationdart): `TransitOperation`, an interface between the data operation and the `LoadingScreen`, also a simple data struct
* [Services](https://github.com/fcwe1113/transport_alarm/wiki/Services)

[Transit data-related](https://github.com/fcwe1113/transport_alarm/wiki/Services#transit-data-related)
1. [lib/transit_bootstrap.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransit_bootstrapdart): downloads every enabled region’s data (first setup, full reload)
2. [lib/transit/services/gtfs_database.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesgtfs_databasedart): each region’s SQLite timetable database: queries, atomic refresh, delete
3. [lib/transit/services/gtfs_sync_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesgtfs_sync_servicedart): syncing a provided gtfs provider's data onto device
4. [lib/transit/services/arrival_resolver.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesarrival_resolverdart): merges live and timetable arrivals for a stop
5. [lib/transit/services/api_caller.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesapi_callerdart): shared HTTP calls with retries and “last fetched” records
6. [lib/transit/services/csv_stream_parser.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicescsv_stream_parserdart): reads large GTFS CSV files without loading them whole
7. [lib/transit/services/download_progress.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesdownload_progressdart): download progress reporting
8. [lib/transit/services/locale_selection_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitserviceslocale_selection_servicedart): enabled regions, app language, setup done, locale-change rollback
9. [lib/transit/services/staleness_tracker.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesstaleness_trackerdart): when each region’s data was last refreshed
10. [lib/transit/services/stale_data_reminder.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicesstale_data_reminderdart): when to remind the user their data is out of date
11. [lib/transit/services/temp_file_cleaner.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitservicestemp_file_cleanerdart): deletes leftovers from a killed download

[Alarm scheduling related(shared)](https://github.com/fcwe1113/transport_alarm/wiki/Services#alarm-scheduling-relatedshared)

12. [lib/services/alarm_lifecycle_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesalarm_lifecycle_servicedart): create, enable, disable and delete alarms, and the iOS ping resync
13. [lib/services/alarm_storage_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesalarm_storage_servicedart): reads and writes alarms.json

[Alarm scheduling related(Android)](https://github.com/fcwe1113/transport_alarm/wiki/Services#alarm-scheduling-relatedandroid)

14. [lib/services/android_alarm_coordinator.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesandroid_alarm_coordinatordart): all Android alarm logic: checks, rings, countdown, background entry point
15. [lib/services/notification_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesnotification_servicedart): rings, countdown, notices, permissions

Alarm scheduling related(iOS)

16. [lib/services/alarm_server_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesalarm_server_servicedart): Worker calls: schedule, reschedule, cancel, update_token
17. [lib/services/apns_token_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesapns_token_servicedart): the push token from AppDelegate
18. [lib/services/ping_watchdog_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesping_watchdog_servicedart): arms and disarms the watchdog notification
19. [lib/services/orphaned_ping_store.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesorphaned_ping_storedart): pings that failed to cancel, retried later
20. [lib/services/alarm_kit_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesalarm_kit_servicedart): AlarmKit, currently unused

[General](https://github.com/fcwe1113/transport_alarm/wiki/Services#general)

21. [lib/services/app_group_storage.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesapp_group_storagedart): the shared folder (the App Group on iOS, the documents folder on Android), plus the device ID and language for the extensions
22. [lib/services/region_cleanup_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesregion_cleanup_servicedart): deletes a removed region’s data and alarms, and trims alarms with missing routes
23. [lib/services/timezone_service.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicestimezone_servicedart): the current time in a region’s time zone
24. [lib/services/geo_utils.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libservicesgeo_utilsdart): distance between two points
25. [lib/transit/cancellation.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitcancellationdart): the cancel signal, and the exception thrown when the user cancels a download
* Locales (One page per locale)
lib/locale_registry.dart: the list of supported regions

Hong Kong:

lib/transit/locale/hk/hk_locale.dart
lib/transit/locale/hk/hk_gtfs_sync_provider.dart
lib/transit/locale/hk/providers/kmb_provider.dart
lib/transit/locale/hk/providers/ctb_provider.dart

Great Britain:

lib/transit/locale/gb/gb_locale.dart
lib/transit/locale/gb/gb_gtfs_sync_provider.dart
lib/transit/locale/gb/providers/gb_bods_provider.dart (BODS, plus TfL for London)
* Models

Alarm-related
1. lib/models/transport_alarm.dart
2. lib/models/alarm_route_config.dart
3. lib/transit/models/threshold_state.dart
4. lib/transit/models/repeat_pattern.dart

Transit data-related

5. lib/transit/models/gtfs_stop.dart
6. lib/transit/models/transport_stop.dart
7. lib/transit/models/transport_route.dart
8. lib/transit/models/route_arrival.dart
9. lib/transit/models/live_eta.dart
10. lib/models/scheduled_departure.dart
11. lib/transit/models/route_colour_scheme.dart
12. lib/transit/models/locale_config.dart
13. lib/transit/refresh_result.dart: what a refresh couldn’t fetch
* Screens
1. lib/screens/alarm_list_screen.dart
2. lib/screens/add_alarm_screen.dart
3. lib/screens/map_screen.dart
4. lib/screens/ring_screen.dart (Android ring)
5. lib/screens/loading_screen.dart
6. lib/screens/setup_language_screen.dart
7. lib/screens/setup_screen.dart
8. lib/screens/settings_screen.dart
9. lib/screens/settings/about_screen.dart
10. lib/screens/settings/app_language_settings_screen.dart
11. lib/screens/settings/enabled_locale_settings_screen.dart
* Building blocks
1. lib/widgets/app_shell.dart: page frame and bottom tabs
2. lib/widgets/alarm_card.dart
3. lib/widgets/stop_routes_sheet.dart
4. lib/widgets/route_pill_strip.dart
5. lib/widgets/app_language_list.dart
6. lib/widgets/data_usage_warning.dart
7. lib/widgets/external_link.dart
* Localization 
1. lib/l10n/app_strings.dart: loads the string catalogs and looks up text
2. lib/l10n/app_languages.dart: the list of display languages
3. lib/l10n/app_language_state.dart: the current language (appLanguageCodeNotifier) and Flutter locales
* Swift code
1. ios/Runner/AppDelegate.swift: the flutter connector to native ios code
2. ios/Runner/PingAcknowledgementHandler.swift
3. ios/NotificationServiceExtention/NotificationService.swift: the extension entry point
4. ios/NotificationServiceExtention/NativePingHandler.swift: decides estimate, ring or end, and reschedules the ping
5. ios/NotificationServiceExtention/PingTiming.swift: ring timing from the learned arrival second
6. ios/NotificationServiceExtention/AlarmWindow.swift: alarm windows and next occurrences
7. ios/NotificationServiceExtention/NativeTransitETAProvider.swift: live ETA requests per operator
8. ios/NotificationServiceExtention/NativeTransitLocale.swift: per-region settings
9. ios/NotificationServiceExtention/GBLiveArrivals.swift: GB (BODS, TfL) live arrivals
* Server code
backend/index.ts

## Services

Here is a list of "Services", or utility methods and classes that are needed across different parts of the app.

### `LocaleSelectionService`

Fetches the app language settings and enabled locale settings from flutter's `SharedPreferences` plugin

### `ApnsTokenService`

Sets up a continuous handler for the iOS APNS token from the swift code, the token can be fetched via `getToken()`