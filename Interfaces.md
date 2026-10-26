Interfaces are basically reusable blueprints for other classes that actually implement functionality, currently done via the `abstract class` keyword in Dart
# [lib/transit/locale/transit_locale.dart](https://github.com/fcwe1113/transport_alarm/blob/master/lib/transit/locale/transit_locale.dart)
TransitLocale, which every region implements, enforces each region to provide:
1. A list of `gtfsProvider` and `transitProvider`
2. Required information (`LocaleConfig` entry)
3. Whether operator stops have to be matched with GTFS stops (`matchingRequired`)
4. Whether the locale has a centralized arrival fetch model using GTFS ids instead of each operator having their own set of IDs (`gtfsOnly`)
5. The menu entry to be shown on the locale selection list (`menuEntry`)
# lib/transit/transit_provider.dart
TransitProvider, which every operator (KMB, Citybus, BODS) implements
# lib/transit/services/gtfs_sync_service.dart
GtfsSyncProvider, where a region’s timetable comes from and how it’s imported
# lib/transit/progress_callback.dart
ProgressCallback, how long tasks report progress to the loading screen
# lib/transit/cancellation.dart
the cancel signal, and the exception thrown when the user cancels a download