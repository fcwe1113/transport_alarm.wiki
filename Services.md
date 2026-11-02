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
    9. Map of currently open database connections so incoming calls can be routed here instead of opening new connections (`_opening`)
* Instance fields
    1. The locale code (`locale`)
    2. The explicit database path, used while a staging database is present, can be `null` (`_explicitDatabasePath`)
    3. A cache to store the current stop's routes, cleared on database change (`_routesForStopCache`)
* Getters
    1. `_cacheKey`: Resolve into `_explicitDatabasePath`, if its `null` then returns the locale code signifying no staging database is present
    2. `database`: Returns an open `sqflite` connection to this instance's locale code, will await for any mutex lock in place in `_replaceBarrier` before yielding the connection, behaviour changes depending on present database state, for details see (insert non existent at the time of writing wiki page)
### Methods
* Connections and generation stamps
    1. `_open()`: Opens and caches this instance's file, only called in `database` getter
        * Live instance: restore from an old `.backup` or legacy copy, throws `LocaleDataMissingException` when all else fails
        * Staging instance: creates parent folder
    2. `_generationFile(dir)`: Returns `File('<dir>/<locale>.generation')`
    3. `_readGeneration()`: Reads the generation file, returns `null` if file not present or read error occurred
    4. `_replacedElsewhere()`: Returns `false` if `_generationCheckInterval` had not elapsed since last chack, and if the check returned the same generation value as before. Updates `_generationCheckedAt` on each check. Only live database getters call this.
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
    9. `_createStopMappingTable(db)`: Valled when upgrading a version <3 database into version 3
* Writes
    * Bulk GTFS import
    1. `_insertRows(db, table, columns, rows, {replace = false})`: Pack `999 ~/ columns.length` into each `INSERT` (`INSERT OR REPLACE` if replace is `true`) due to SQLite's 999 parameter limit on older android
    2. `_contentsChanged()`: Clears `_routesForStopCache`
    3. `_insertGtfsRows(fileName, table, header, rows, columns, { replace = true, keep })`: takes in the rows provided by `batchInsertRoutes`, `batchInsertAgencies`, `batchInsertTrips`, `batchInsertCalendar`, `batchInsertCalendarDates`, `batchInsertStops` and `batchInsertStopTimes` to conduct insert operations on the provided table and fields
        * `fileName`: `String` of the filename to be read
        * `table`: `String` of the table to be written into
        * `header`: `String` of the file header, usually line 1 in the GTFS csv format
        * `rows`: `List` of rows to be read into the database
        * `columns`: `List` of columns depicted by a type of the `_GtfsColumn`
        * `replace`: Flag to tell the function to replace existing rows or not
        * `keep`: A function to tell the method which entries to be excluded from being replace
    * Operator data
    1. `upsertOperatorStops(stops)`: Insert or replace operator stops, names are saved in JSON
    2. `upsertOperatorRoutes(routes)`: Insert or replace operator routes, names are saved in JSON
    3. `deleteOperatorRoutes(ids)`: Delete routes and their stop lists
    4. `upsertRouteStops(routeId, stopIds)`: Replaces a route's stop list
    * Post-processing
    1. `interpolateMissingArrivalTimes({cancelToken})`: Fills in empty arrival times with linear interpolation, only ran for locales with the `matchingRequired` flag on
    2. `matchOperatorStopsToGtfs({maxDistanceMeters})`: Matches by English name, falling back to the nearest stop within 150m
* Reads
    * Existence checks
    1. `hasOperatorStops(providerCode)`: For if provider has >=1 operator stops
    2. `hasOperatorStop(id)`: For if a provided operator id exists
    3. `hasRouteStops(routeId)`: For if a provided route has a stop list
    4. `hasOperatorRouteStops(providerCode)`: For if any of the provider's routes have a stop list
    5. `hasUsableGtfsData()`: For if all of the 5 main GTFS tables (`gtfs_routes`, `gtfs_trips`, `gtfs_calendar`, `gtfs_stops`, `gtfs_stop_times`) have data within
    * Operator lookups
    1. `getOperatorRoutes(providerCode)`: Get all of an operator's routes
    2. `getOperatorStopIdsForProvider(providerCode)`: Get all distinct stop IDs on the given provider
    3. `getRouteNumbersForOperatorStop(id)`: Get all route numbers serving a stop
    * Stops and routes for the UI and alarms
    1. `getAllGtfsStops({languageCode})`: Gets all GTFS stops for a region, or all GTFS stops with a mapped operator stop for non GTFS-only regions
    2. `getGtfsStopById(id, {languageCode})`: get the GTFS stop of the provided `id`
    3. `getRoutesForGtfsStop(id)`: Get the cached list in `_routesForStopCache`, read from database if not present in cache, will not cache failed lookups
    4. `_queryRoutesForGtfsStop(id)`: Called when cache not present in `getRoutesForGtfsStop(id)`, leaves out routes terminating at the stop
        * GTFS-only regions: Built from trips table
        * Other regions: Uses operator specific data
    5. `getOperatorStopIds(id, {providerCode})`: Maps operator stop to the provider ID, returns manually compiled `<provider>:<stopId>` without lookup for GTFS-only regions
    6. `getOperatorStopIdForRouteAtGtfsStop(...)`: Picks the operator stop used for an alarm's live-arrival URL
    * Timetable
    1. `getUpcomingDepartures(stopId, {limit})`: Today's departures plus yesterday's trips running past midnight, merged and sorted
    2. `_departuresOnServiceDay(...)`: One service day's query, applying the weekday calendar and `calendar_dates` changes, the destination is each trip's last stop
* Time helpers
    1. `_timeToSeconds(hhmmss)`: Converts `"25:10:00"` to `90600`
    2. `_normalizedTime(raw)`: Normalize time formats to `"HH:MM:SS"`
    3. `_secondsToTime(seconds)`: Converts `90600` to `"25:10:00"`, hours past 24 aren't wrapped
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