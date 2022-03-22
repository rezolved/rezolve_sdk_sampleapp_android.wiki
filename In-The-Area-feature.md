## Overview[](#overview)
The In The Area feature is an example of SDK capabilities presented in Shop Beautiful app. It allows user to see nearby location engagements. To use the feature, you need to enable location tracking on your device.

## How it works[](#how-it-works)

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

