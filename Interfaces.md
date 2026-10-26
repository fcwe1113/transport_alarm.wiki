# lib/transit/locale/transit_locale.dart
TransitLocale, which every region (HK, GB) implements
# lib/transit/transit_provider.dart
TransitProvider, which every operator (KMB, Citybus, BODS) implements
# lib/transit/services/gtfs_sync_service.dart
GtfsSyncProvider, where a region’s timetable comes from and how it’s imported
# lib/transit/progress_callback.dart
ProgressCallback, how long tasks report progress to the loading screen
# lib/transit/cancellation.dart
the cancel signal, and the exception thrown when the user cancels a download