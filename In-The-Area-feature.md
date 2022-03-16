## Overview
The In The Area feature allows you to see which engagements are in your area. To use the feature, you need to enable location tracking on your device through the app. After signing up, you will receive push notifications when the user's interests match. The interests can be selected by the user on the `Interests` screen or in the settings after the initial login. When a user clicks on the push notification, they are taken to a screen with the corresponding content.

In addition to push notifications, users can click on an engagement item to open the `Area` and `Home` screens. On the `Area` screen, you can sort items by selecting `Relevant Content` or ``Everything``. An engagement element consists of custom settings on the web page, the same data as:
* Title
* Description
* A distance from the current point to an engagement location

## InTheArea work

### Permissions
Required `AndroidManifest` permissions:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Implement site runtime permission check. The check of granted site permissions can be performed:
```java
boolean gotMapCoarsePermission = 
   PermissionChecker.checkSelfPermission(getContext(), Manifest.permission.ACCESS_COARSE_LOCATION) == PermissionChecker.PERMISSION_GRANTED;
boolean gotMapFinePermission = 
   PermissionChecker.checkSelfPermission(getContext(), Manifest.permission.ACCESS_FINE_LOCATION) == PermissionChecker.PERMISSION_GRANTED;
boolean locationPermissionGranted = gotMapCoarsePermission && gotMapFinePermission;
```

Permission check for the runtime location:
```java
if (locationPermissionGranted) {
   boolean gpsProviderEnabled = locationManager.isProviderEnabled(LocationManager.GPS_PROVIDER);
   boolean networkProviderEnabled = locationManager.isProviderEnabled(LocationManager.NETWORK_PROVIDER);
   
   if (!gpsProviderEnabled && !networkProviderEnabled) {
      // request location permission 
      startActivity(new Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS));
   }
} else {
   // should keep checking back
}
```
`locationManager` is an 'AndroidLocation' instance, [here](https://developer.android.com/reference/android/location/LocationManager) you can see how to implement it.

Permission result from an activity:
```java
@Override 
void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
   // handle permissions result
   super.onRequestPermissionsResult(requestCode, permissions, grantResults);
}
```

### Subscriptions
All the work in InTheArea works with the help of subscriptions. Retrieving `Ssp` object details using `inTheAreaItem.id` can be achieved via `sspActManager.getResolveResponseFromEngagementId(...)`. Their usage and error handling:
```java
sspActManager.getResolveResponseFromEngagementId(400, inTheAreaItem.id, new SspFromEngagementInterface {
   @Override 
   void onResponseFromEngagementSuccess(SspObject sspObject) {
      // handle sspObject 
   }
   @Override 
   void onError(RezolveError error) {
      // error handle
   }
});
```
Here `sspActManager` is a `SspActManager` implementation.

If you use `RxpSdk` with `Bitplaces` integration, do this:
```java
APIResult<SliceOfMyAreaResponse> result = RXPClientProvider.client.getMyArea(yourLatitude, yourLongitude, 
   yourDistance, CoordinateSystem.WGS84, yourFilter, yourLimit, yourOffset);
```

If you are not using `RxpSdk`, here are instructions for our legacy implementation.
Loading data can be achieved with the `sspActManager.getSspGeofenceEngagements(...)` method using the following parameters:
```java
LocationWrapper lastKnownLocation = locationHelper.getLastKnownLocation();
sspActManager.getSspGeofenceEngagements(lastKnownLocation, CoordinateSystem.WGS84, yourGeolocationEngagementsRadius,
   yourMinutesFurther, null, yourEgagementsItemLimit, yourOffset, new SspGeofenceEngagementsInterface {
      @Override 
      void onGetSspGeofenceEngagementsSuccess(EngagementResponse<GeolocationTriggeredEngagement> response) {
         List<GeolocationTriggeredEngagement> list = response.sspEngagementsBundle.getData();
      }

      @Override 
      void onError(RezolveError error) {
         // handle error 
      }
})
```
`locationHelper` is a `LocationUpdateListener` implementation.