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
### Constructors
1. `GtfsDatabase._`: Actually creates a `GtfsDatabase` like a normal constructor, the other 2 constructors build upon this one
2. `GtfsDatabase.forLocale`: Creates the object using the provided locale code using the default path (just the locale code as directory name), this is the public constructor used by the wider codebase
3. `GtfsDatabase._atPath`: Creates the object using the provided locale code and path, only used for creating staging databases by `refreshAtomically`
### Member variables
* Static fields
    1. A `Map` pairing the locale code (e.g. `hk`) to their corresponding `GtfsDatabase`, forms as a unified locale to database mapper accessible publicly (`_instances`)
    2. A cache for any currently open database connections, mapped to their corresponding locale code or staging path, currently used by both the atomic data importer and when the live databases are read, `refreshAtomically` when completed successfully replaces the staging database into the completed live database (`_databases`)
    3. A key that function as a mutual exclusion (or Mutex) lock and waits for the method currently using the database to release the lock (`_replacementBarrier`)
    4. A queue for executing database calls blocked by `_replacementBarrier` (`_refreshTails`)
    5. A cache for recording any half-built staging database within a locale's data importing process, currently only GB uses this in between finishing import of one region zip and starting another (`_deferredStagingPaths`)
    6. A record to show which version of the database the class currently is using, this is to show to other isolates (currently only used when android alarm checks get triggered) that they are accessing an older version database (`_openedGeneration`)
    7. A record on when did the app last ran a generation check (`_generationCheckedAt`)
    8. How frequently should the database generations be checked (`_generationCheckInterval`)
* Instance fields
    1. The locale code (`locale`)
    2. The explicit database path, used while a staging database is present, can be `null` (`_explicitDatabasePath`)
    3. A cache to store the current stop's routes (`_routesForStopCache`)
* Getters
    1. `_cacheKey`: Resolve into `_explicitDatabasePath`, if its `null` then returns the locale code signifying no staging database is present
    2. `database`: Returns an open `sqflite` connection to this instance's locale code, will await for any mutex lock in place in `_replaceBarrier` before yielding the connection, behaviour changes depending on present database state, for details see (insert non existent at the time of writing wiki page)
### Methods
* Connections and generation stamps
    1. `_generationFile(dir)`: Returns `File('<dir>/<locale>.generation')`
    2. `_readGeneration()`: Reads the generation file, returns `null` if file not present or read error occurred
    3. `_replacedElsewhere()`: Returns `false` if `_generationCheckInterval` had not elapsed since last chack, and if the check returned the same generation value as before. Updates `_generationCheckedAt` on each check. Only live database getters call this.
* Database lifecycle
    1. `refreshAtomically(populate, {deferCommit, cancelToken})`: Refreshes the current locale database based on provided parameters, incoming new data will be installed into a staging database and only replacing the live database and writing the updated generation file when the fetch was successful, if the fetch failed, errors occurred, or if the user clicked cancel, the staging database is deleted and does not affect the live database
        * `populate` is the function to run to populate the locale's database, provided by each individual locale according to their needs
        * `deferCommit` is the flag to signify that this current task is not the last one, and to not commit the staging database
        * `cencelToken` is the trigger sent in from user clicking the "cancel" button on the UI
    2. `deleteLocaleData()`: Called when the locale is deselected, it deletes the `.db`, `-journal`, `-wal`, `-shm`, `-backup` and `.generation` files
    3. `_copyOperatorData(source, target)`: Copies over `operator_stops`, `operator_routes` and `route_stops` from the staging db to the live database, replacing preexisting rows. Also copies `stop_mapping` filtered by GTFS stops that is already in the live database
        * `source` being the staging database
        * `target` being the live database
    4. `_validateSnapshot(db)`: Throws `StateError` if any of `gtfs_routes`, `gtfs_trips`, `gtfs_calendar`, `gtfs_stops` or `gtfs_stop_times` are empty within `db`
    5. `close()`: Removes this instance's `_databases[_cacheKey]` entry and closes the connection, currently only used on staging databases
    6. `_initDB(path)`: Calls `openDatabase` with the current schema version, `_createDB` for a new file, and `onUpgrade` for an existing older one
    7. `_createDB(db, version)`: Creates all 11 tables and 5 indexes, currently declares foreign keys with `REFERENCES` but is not enforced as `PRAGMA foreign_keys=ON` is never set
    8. `_createCalendarDatesTable (DatabaseExecutor db)`/`_createAgenciesTable (DatabaseExecutor db)`: Called when upgrading a version 1 database into version 2
* Writes
    1. `_insertRows(db, table, columns, rows, {replace = false})`: Pack `999 ~/ columns.length` into each `INSERT` (`INSERT OR REPLACE` if replace is `true`) due to SQLite's 999 parameter limit on older android
    2. There are 7 `batchInsert*` each sharing the same pattern, throws `FormatException` if a required column is missing

| Method                     | Required columns                                       | Missing optional values become                      | Insert mode    |
|----------------------------|--------------------------------------------------------|-----------------------------------------------------|----------------|
| `batchInsertRoutes`        | `route_id`, `route_short_name`, `agency_id`            | —                                                   | replace        |
| `batchInsertAgencies`      | `agency_id`, `agency_name`                             | `agency_noc` → `''`                                 | replace        |
| `batchInsertTrips`         | `route_id`, `service_id`, `trip_id`                    | `direction_id` → 0                                  | replace        |
| `batchInsertCalendar`      | `service_id`, `start_date`, `end_date`                 | each weekday → 0                                    | replace        |
| `batchInsertCalendarDates` | `service_id`, `date`                                   | `exception_type` → 0                                | replace        |
| `batchInsertStops`         | `stop_id`, `stop_name`                                 | lat/lon → 0, 0                                      | replace        |
| `batchInsertStopTimes`     | `trip_id`, `arrival_time`, `departure_time`, `stop_id` | `stop_sequence` → 0; times normalised to `HH:MM:SS` | plain `INSERT` |

* Note that `agency_id` is required even if the GTFS spec allows omitting it with only 1 agency, due to other parts of the code running `INNER JOIN` on `gtfs_agencies`, make one up if there isn't one

    3. jhv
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