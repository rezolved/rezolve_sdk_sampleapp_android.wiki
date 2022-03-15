## Overview
In The Area allows users to know which engagements are in their location. In order to use the feature users should turn locations on in their devices by using the app. After login users will fetch push notifications if users interests are matched. The interests can be chosen in the `Interests` screen after the first login, or in the settings by users. By clicking on the push notification a user is redirected to an engagement screen with its content.

Besides push notifications users can open an engagement content screen throw `Area` screen and `Home` screen by clicking on an engagement item. In The Area screen allows to sort items by choosing `Relevant Content` or `Everything`. An engagement item consists of custom set on Web side, the same data as:
* title
* description
* a distance from curernt point to an engagement place

## InTheArea work

### Permissions
Required `AndroidManifest` permissions:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

Location runtime permissions should be checked when your activity is on focus: 
```kotlin
override fun onResume() {
   super.onResume()
   // check location runtime permissions
}
```

Location runtime permission check implementation. Location permissions granted check can be achieved:
```kotlin
val gotMapCoarsePermission = 
   PermissionChecker.checkSelfPermission(context, Manifest.permission.ACCESS_COARSE_LOCATION) == PermissionChecker.PERMISSION_GRANTED
val gotMapFinePermission = 
   PermissionChecker.checkSelfPermission(context, Manifest.permission.ACCESS_FINE_LOCATION) == PermissionChecker.PERMISSION_GRANTED
val locationPermissionGranted = gotMapCoarsePermission && gotMapFinePermission
```

Runtime location permission check:
`locationManager` is a `AndroidLocation` instance
```kotlin
if (locationPermissionGranted) {
   val locationManager = requireContext().getSystemService(Context.LOCATION_SERVICE) as LocationManager
   val gpsProviderEnabled = locationManager.isProviderEnabled(LocationManager.GPS_PROVIDER)
   val networkProviderEnabled = locationManager.isProviderEnabled(LocationManager.NETWORK_PROVIDER)
   
   if (!gpsProviderEnabled && !networkProviderEnabled) {
      // request location permission 
      requireContext().startActivity(
         Intent(Settings.ACTION_LOCATION_SOURCE_SETTINGS)
      )
   }
} else {
   // should keep checking back
}
```

Permission result from an Activity:
```kotlin
override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<String?>, grantResults: IntArray) {
   // handle permissions result
   super.onRequestPermissionsResult(requestCode, permissions, grantResults)
}
```

### Subscriptions
Whole job in InTheArea works by using subscriptions. Fetching `Ssp` object details by using `inTheAreaItem.id` can be reached by using `sspActManager.getResolveResponseFromEngagementId(...)`. Usage of theme and error handling:
```kotlin
sspActManager.getResolveResponseFromEngagementId(400, inTheAreaItem.id, object : SspFromEngagementInterface {
   override fun onResponseFromEngagementSuccess(sspObject: SspObject) {
      // sspObject handle. here sspObject details screen can be showed
   }
   override fun onError(error: RezolveError) {
      // error handle
   }
})
```
Here `sspActManager` is an `SspActManager` implementation.

Loading data can be achieved by using `sspActManager.getSspGeofenceEngagements(...)` method by using next parameters:
* `locationHelper` is a `LocationUpdateListener` implementation
* `policy` is a `EngagementsUpdatePolicy` instance
```kotlin
val lastKnownLocation = locationHelper.lastKnownLocation
sspActManager.getSspGeofenceEngagements(
   lastKnownLocation,
   CoordinateSystem.WGS84,
   policy.geolocationEngagementsRadius,
   policy.minutesFurther,
   null,
   policy.engagementsItemLimit,
   0,
   object : SspGeofenceEngagementsInterface {
      override fun onGetSspGeofenceEngagementsSuccess(
         geolocationTriggeredEngagement: EngagementResponse<GeolocationTriggeredEngagement>?
      ) {
         geolocationTriggeredEngagement?.let { response ->
            // handle response - response.sspEngagementsBundle.data is a List<GeolocationTriggeredEngagement>
            // set itemOffset
            itemOffset = policy.engagementsItemLimit
            // reset total
            // total = response.sspEngagementsBundle.meta.total
         }
      }

      override fun onError(error: RezolveError) {
         // handle error 
      }
})
```
Here are resets a couple of parameters:
* `itemOffset ` is a count of items how much should be loaded more
* `total` is a common count of items

Implementation of loaging more data can be achieved by using `sspActManager.getSspGeofenceEngagements(...)` method:
```kotlin
// if itemOffset is more then total value no need to load more
if (itemOffset >= total) {
   return
}
sspActManager.getSspGeofenceEngagements(
   locationHelper.lastKnownLocation,
   CoordinateSystem.WGS84,
   policy.geolocationEngagementsRadius,
   policy.minutesFurther,
   null,
   policy.engagementsItemLimit,
   offset,
   object : SspGeofenceEngagementsInterface {
      override fun onGetSspGeofenceEngagementsSuccess(
         geolocationTriggeredEngagement: EngagementResponse<GeolocationTriggeredEngagement>?
      ) {
         geolocationTriggeredEngagement?.let { response ->
            // adding new data
            list.addAll(response.sspEngagementsBundle.data)
            // reset offset
            itemOffset = offset + policy.engagementsItemLimit
            // reset total
            total = response.sspEngagementsBundle.meta.total
         }
      }
      override fun onError(error: RezolveError) {
         // handle error
      }
   })
```

Transform a list data to `inTheAreaItems`:
```kotlin
val inTheAreaItems = Transformations.map(list) { list ->
   val filteredData = list.filter {
      it.relatedItem.itemIdInfo.let { id -> (id.isNullOrBlank() || id == "null") }
   }
   list.subtract(filteredData)
      .sortedBy { it.proximity }
      .distinctBy { it.relatedItem.itemIdInfo }
      .toMutableList()
      .apply {
         addAll(filteredData)
         sortBy { it.proximity }
      }
         .map { /* converting to a view data item */ }
}
```

### View

Scroll subscription
* `recyclerView` - is a `RecyclerView` for In The Area items
```kotlin
recyclerView.addOnScrollListener(object : RecyclerView.OnScrollListener() {
   override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
      super.onScrolled(recyclerView, dx, dy)
      (recyclerView.layoutManager as? LinearLayoutManager)?.apply {
         // load more
      }
   }
})
```