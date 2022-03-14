### RxpSdk
`RxpSdk` is a common SDK client which allows android developers to use the client and mange all features of Rxp module by using that one:
* authentication handling
* access tocken updating
* manage and handle geofence engagement
* location updates watching
* push notifications configuration
* a lot of other helper features

### Dependencies
These dependencies are required by the Rxp module. They should be added in a project `build.gradle`:
```gradle
dependencies {
   def rezolveSdk = "2616-bitplaces-5452b67"
   implementation "com.rezolve.sdk:rxp-android:$rezolveSdk"
}
```

### Rxp SDK builder
`RxpSdk` should be initialized in Android application class `onCreate()` method:
```kotlin
override fun onCreate() {
   // your initialization
}
```

### Rxp manager helper classes and interfaces
Below the table describes `Rxp` interfaces are required to handle its state and features:
| Interface or class name  | Description |
| ------------- | ------------- |
| Authenticator  | OkHttp3 interface which allows to authenticate by using `HTTPS`. Performs either preemptive authentication before connecting to a proxy server, or reactive authentication after receiving a challenge from either an origin web server or proxy server.  |
| NotificationProperties | `Ssp` wrapper properties classes which describes notification properties the same as: `channelId`, `smallIcon`, `color`, `priority`, `defaults`, `vibrationPattern`, `sound`, `autoCancel`. All properties of them describe a notification. |
| FCMManager | Allows to manage and configure push notifications. The class is implemented by `PushNotificationProvider`. |
| FCMManagerProvider  | Sets and provides a `FCMManager`. |
| NotificationHelper | A push notification interface helper which allows to build, notify push notifications, as well as create notifitions channel if Android SDK version >= 26. |
| SspGeofenceDetector | A geofence observable wrapper interface which allows to register/unregister `Geofence` instances, as well as `SspGeofenceMonitor` instences. |
| SspActManager | A manager class allows to make `SSP GET/POST` requests and handle their responses. As well as submit answers by using `String actId`, `SspActSubmission sspActSubmission`, and `SspSubmitActDataInterface sspSubmitActDataInterface`. |

Keys variables
| Variable name | Description |
| ------------- | ------------- |
| APP_CONTEXT | Android application context. |
| SDK_API_KEY | Your own API key for the SDK. |
| BITPLACES_ENDPOINT | Backend URL address which is used for networking communication. |

The process of initialization by using the builder. Here are a list of variables which are used below:
* `authenticator` is an `OkHttp3 Authenticator` implementation
* `accessTokenFlowable` is a `Flow<String?>` instance fetching an access token
* `geofenceEngagementAlerts` is a `NotificationProperties` instance describing which is related to a push notification configuration
* `fcmManager` is a `PushNotificationProvider` implementation providing a notification manager
* `notificationHelper` is a `NotificationHelper` implementation which helps to manage a notification
* `geofenceDetector` is a `SspGeofenceDetector` implementation which handles geofence updates
* `sspActManager` is a `SspActManager` instance communicating with `SspHttpClientInterface` implementation instance inside

Rxp sdk `rxpSdk` instance creation:
```kotlin
val rxpSdk = RxpSdk.Builder(APP_CONTEXT)
   .authenticator(authenticator)
   .accessTokenFlowable(accessTokenFlowable)
   .notificationAlerts(geofenceEngagementAlerts)
   .location(locationFlow)
   .pushNotificationProvider(fcmManager)
   .notificationHelper(notificationHelper)
   .apiKey(SDK_API_KEY)
   .endpoint(BITPLACES_ENDPOINT)
   .geofenceDetector(geofenceDetector)
   .sspActManager(sspActManager)
   .build()
```

`LocationHelper` is a singleton `LocationUpdateListener` implementation which allows to handle location updates. `getInstance` method allows to get a synchronized instence of `LocationHelper` by using an application context. `observeLocationAsFlow()` is a custom extension where you can handle locations by using `LocationUpdateListener` interface implementation. A sample how it can be realized:
```kotlin
fun LocationHelper.observeLocationAsFlow() = callbackFlow {
    // sending last known location
    trySend(this@observeLocationAsFlow.lastKnownLocation)

    val listener = LocationUpdateListener { location ->
        // location handle
    }
    this@observeLocationAsFlow.addLocationListener(listener)

    // Remove callback when not used
    awaitClose {
        // Remove listeners
        this@observeLocationAsFlow.removeLocationListener(listener)
    }
}

val locationFlow = LocationHelper.getInstance(APP_CONTEXT).observeLocationAsFlow()
```

Initialization rxp sdk client by using `RxpSdkProvider` and `rxpSdk` instance:
```kotlin
RxpSdkProvider.sdk = rxpSdk
```
