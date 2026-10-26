Interfaces are basically reusable blueprints for other classes that actually implement functionality, currently done via the `abstract class` keyword in Dart
# [lib/transit/locale/transit_locale.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit/locale/transit_locale.dart)
TransitLocale, which every region implements, enforces each region to provide:
1. A list of `gtfsProvider` and `transitProvider`
2. Required information (`LocaleConfig` entry)
3. Whether operator stops have to be matched with GTFS stops (`matchingRequired`)
4. Whether the locale has a centralized arrival fetch model using GTFS ids instead of each operator having their own set of IDs (`gtfsOnly`)
5. The menu entry to be shown on the locale selection list (`menuEntry`)
# [lib/transit/transit_provider.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit/transit_provider.dart)
TransitProvider, which every operator(or centralized data feed) implements, enforces each provider to provide:
1. Code to be used as ID along with their locale code (`providerCode`)
2. Display name (`providerName`)
3. Mode of transport this provider is providing for (`transportMode`)
4. Default icon and text colour to use for displaying a route of this provider (`defaultIconColor` and `defaultTextColor`)
5. The data import method (`refresh`)
6. Data staleness checker (`isStale`)
7. `RouteColourScheme` getter for a provided route of this provider (`coloursForRoute`)
8. Stop display name cleaner (`cleanDestination`)
9. Matcher for cleaned display name of 2 provided stop IDs (`destinationMatches`, currently only used for matching destination)
10. Live ETA fetcher per stop, grabs full list of ETA at a given stop (`fetchLiveEta`)
11. Live ETA fetcher per stop, grabs list of ETA at a given stop, filters it by provided route (`fetchLiveEtaForRoute`)
12. Resolver for API URL endpoint for alarms to fetch ETAs from without running code from the main app, persisted into the alarm config file when saving an alarm (`alarmEtaUrl`)
# lib/transit/services/gtfs_sync_service.dart
GtfsSyncProvider, where a region’s timetable comes from and how it’s imported
# lib/transit/progress_callback.dart
ProgressCallback, how long tasks report progress to the loading screen
# lib/transit/cancellation.dart
the cancel signal, and the exception thrown when the user cancels a download