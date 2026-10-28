Services are the pieces of code seperated out onto their own files because various parts of the code would call to it, or complex pieces of code that would be better off self contained instead of being in a file about something unrelated
# Transit data-related
## [lib/transit_bootstrap.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit_bootstrap.dart)
Code entry point to download every enabled region’s data (first setup, full reload).
### `initializeTransitData`
A publicly accessible call to `_refreshEnabledLocales` below, and outputs a finish message at the end into `ProgressCallback`. Currently called by first time setup and the "Reload data" settings button.
### `refreshStaleProviders`
Does the same as above but flips the `onlyStale` flag to true, currently used in the "Refresh data" settings button
### `_refreshEnabledLocales`
The main data updating loop, it will look through each enabled (or selected) `TransitLocale`:
1. Updating the GTFS timetables for each `gtfsProvider`, calling `syncFeed` if `forceRefresh` is true or if `forceRefresh` is false and locale reports data being stale, `onlyStale` flag is a circuit breaker to prevent full rebuilds from triggering async staleness check. Each individual update call is tracked by its success and failures while continuing onto the next provider if something fails, `cancelToken` is passed into provider `syncFeed` to enable mid running cancellation.
2. Updating the data for each `transitProvider` by calling their `refresh` method again with the same checks for calling `syncFeed` above. With the same non-blocking error handling and `cencelToken` passing.
3. Matches operator stops to their corresponding GTFS stop by calling `locale.db.matchOperatorStopsToGtfs()`, see [lib/transit/services/gtfs_database.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit/services/gtfs_database.dart) for more details. Locales with the `matchingRequired` flag set to false would skip this step, as well as if the locale did not change in the previous 2 steps.
Consult [lib/transit/cancellation.dart](https://github.com/fcwe1113/transport_alarm/wiki/Services#libtransitcancellationdart) for how cancelling works.
### `_rethrowIfCancelled`
Helper function to make an exception to not record cancelled network calls as failures
### `_displayName`
Helper function to get the locale's name in the current display language, fallback to English if one is not found, fallback to code if all else fails
## [lib/transit/services/gtfs_database.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit/services/gtfs_database.dart)
Defines the `GtfsDatabase` class that deals with the underlying database calls of each locale's database file.
### Member variables
* Static fields
    1. `_instances`
    2. `_databases`
## lib/transit/services/gtfs_sync_service.dart
syncing a provided gtfs provider's data onto device
## lib/transit/services/arrival_resolver.dart
merges live and timetable arrivals for a stop
## lib/transit/services/api_caller.dart
shared HTTP calls with retries and “last fetched” records
## lib/transit/services/csv_stream_parser.dart
reads large GTFS CSV files without loading them whole
## lib/transit/services/download_progress.dart
download progress reporting
## lib/transit/services/locale_selection_service.dart
enabled regions, app language, setup done, locale-change rollback
## lib/transit/services/staleness_tracker.dart
when each region’s data was last refreshed
## lib/transit/services/stale_data_reminder.dart
when to remind the user their data is out of date
## lib/transit/services/temp_file_cleaner.dart
deletes leftovers from a killed download
# Alarm scheduling related(shared)
## lib/services/alarm_lifecycle_service.dart
create, enable, disable and delete alarms, and the iOS ping resync
## lib/services/alarm_storage_service.dart
reads and writes alarms.json
# Alarm scheduling related(Android)
## lib/services/android_alarm_coordinator.dart
all Android alarm logic: checks, rings, countdown, background entry point
## lib/services/notification_service.dart
rings, countdown, notices, permissions
# Alarm scheduling related(iOS)
## lib/services/alarm_server_service.dart
Worker calls: schedule, reschedule, cancel, update_token
## lib/services/apns_token_service.dart
the push token from AppDelegate
## lib/services/ping_watchdog_service.dart
arms and disarms the watchdog notification
## lib/services/orphaned_ping_store.dart
pings that failed to cancel, retried later
## lib/services/alarm_kit_service.dart
AlarmKit, currently unused
# General
## lib/services/app_group_storage.dart
the shared folder (the App Group on iOS, the documents folder on Android), plus the device ID and language for the extensions
## lib/services/region_cleanup_service.dart
deletes a removed region’s data and alarms, and trims alarms with missing routes
## lib/services/timezone_service.dart
the current time in a region’s time zone
## lib/services/geo_utils.dart
distance between two points
## lib/transit/cancellation.dart
the cancel signal, and the exception thrown when the user cancels a download