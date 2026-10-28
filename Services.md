Services are the pieces of code seperated out onto their own files because various parts of the code would call to it, or complex pieces of code that would be better off self contained instead of being in a file about something unrelated
# Transit data-related
## lib/transit_bootstrap.dart
downloads every enabled region’s data (first setup, full reload)
## lib/transit/services/gtfs_database.dart
each region’s SQLite timetable database: queries, atomic refresh, delete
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