## Overview[](#overview)
The In The Area feature is an example of SDK capabilities presented in Shop Beautiful app. It allows user to see nearby location engagements. To use the feature, you need to enable location tracking on your device.

## How it works[](#how-it-works)

There are two possible implementations of this feature:

### RxpSdk[](#rxpsdk)

//TODO double check this, describe params, add explanation

If you use `RxpSdk` with `Bitplaces` integration, get list of nearby engagements using this request:
```java
APIResult<SliceOfMyAreaResponse> result = RXPClientProvider.client.getMyArea(
    latitude, 
    longitude, 
    distance, 
    CoordinateSystem.WGS84, 
    filter, 
    limit, 
    offset
);
```

### Legacy implementation[](#legacy)

Legacy implementation requires additional sdk module added to `build.gradle` dependencies:

```gradle
dependencies {
   implementation "com.rezolve.sdk:old-ssp-android:${Versions.rezolveSdk}"
}
```

When the dependency is added and `SspActManager` is initialized (**TODO: Add link to docs with initialization**) you can get nearby engagements using this method:

```java
/**
 * \brief Ssp method to get {@link GeolocationTriggeredEngagement} for specified location.
 * \Geolocation engagements are returned in {@link SspGeofenceEngagementsInterface#onGetSspGeofenceEngagementsSuccess(EngagementResponse)} ()}
 * <p>
 * @param locationWrapper                          Specified location details
 * @param resultCoordinateSystem                   The coordinate system name in which the result will be returned
 * @param radiusInMeters                           Maximum distance from provided location to get the engagements from (in meters)
 * @param minutesFurther                           Sets required validity period (in minutes) for engagements
 * @param since                                    Engagements start date
 * @param itemLimit                                Maximum number of items returned in response
 * @param itemOffset                               Pagination offset
 * @param geofenceEngagementsInterface             Callback interface
 */
sspActManager.getSspGeofenceEngagements(@NonNull LocationWrapper locationWrapper,
                                        @NonNull CoordinateSystem resultCoordinateSystem,
                                        int radiusInMeters,
                                        long minutesFurther,
                                        @Nullable String since,
                                        int itemLimit,
                                        int itemOffset,
                                        @NonNull final ,
                                        @NonNull final SspGeofenceEngagementsInterface geofenceEngagementsInterface);
```

The result returned in a callback will be:
```java
EngagementResponse<GeolocationTriggeredEngagement> geolocationTriggeredEngagement = result;
List<GeolocationTriggeredEngagement> list = geolocationTriggeredEngagement.sspEngagementsBundle.getData();
```

From there, you need to build a screen that shows list of results and redirects user to an engagement page when user interacts with an item from the list.