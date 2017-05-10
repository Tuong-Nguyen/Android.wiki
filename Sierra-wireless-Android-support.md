# Integrate google map to Android app
References:
* https://developers.google.com/maps/documentation/android-api/start
* https://developers.google.com/maps/documentation/android-api/config
* [Code demo](https://github.com/googlemaps/android-samples/tree/master/ApiDemos)
## Steps
### Project configuration
* Install Android SDK
* Add Google Play services package to project https://developers.google.com/android/guides/setup
* Get a Google Maps API key
* Add settings to app's manifest
   * Specify API key
   * Add Android permissions
      * Location permission `android.permission.ACCESS_COARSE_LOCATION` or `android.permission.ACCESS_FINE_LOCATION`
      * External storage permission `android.permission.WRITE_EXTERNAL_STORAGE`
      * Internet access `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE` *(will be merged automatically because we used Google Play services)*
### Create Google Maps activity
* Use Android Studio wizard
* https://developers.google.com/maps/documentation/android-api/map
# Sync Data from Server
[Sync Adapter](https://developer.android.com/training/sync-adapters/creating-sync-adapter.html)