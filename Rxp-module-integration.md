### RxpSdk[](#rxpsdk)
`RxpSdk` is a common SDK client which allows android developers to use following features:
* authentication handling
* updating access token
* manage and handle geofence engagements
* monitoring location updates
* configuration of push notifications
* and others

### Dependencies[](#dependencies)
These dependencies are required by the Rxp module. They should be added in a project `build.gradle`:
```gradle
dependencies {
   def rezolveSdk = "2616-bitplaces-5452b67" // TODO: Update it with proper, tagged version after we do the official release of new sdk.
   implementation "com.rezolve.sdk:rxp-android:$rezolveSdk"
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

Key variables
| Variable name | Description |
| ------------- | ------------- |
| APP_CONTEXT | Android application context. |
| SDK_API_KEY | Your own API key for the SDK. |
| BITPLACES_ENDPOINT | Backend URL address which is used for networking communication. |

//TODO: explain how to implement authenticator, fcmManager, etc.
The process of initialization by using the builder. Here are a list of variables which are used below:
* `authenticator` is an `OkHttp3 Authenticator` implementation
* `accessTokenFlowable` is a `Flow<String?>` instance fetching an access token //TODO review after RR-6341.
* `geofenceEngagementAlerts` is a `NotificationProperties` instance describing which is related to a push notification configuration
* `fcmManager` is a `PushNotificationProvider` implementation providing a notification manager
* `notificationHelper` is a `NotificationHelper` implementation which helps to manage a notification
* `geofenceDetector` is a `SspGeofenceDetector` implementation which handles geofence updates
* `sspActManager` is a `SspActManager` instance communicating with `SspHttpClientInterface` implementation instance inside //TODO: provide link to wiki doc page

### Rxp SDK initialization[](#initialization)

`RxpSdk` should be initialized in Android application class `onCreate()` method:

```java
@Override 
public void onCreate() {
    super.onCreate();
    RxpSdk rxpSdk = new RxpSdk.Builder(APP_CONTEXT) //TODO contract might change with RR-6341. Review this doc after the ticket is done.
        .authenticator(authenticator)
        .accessTokenFlowable(accessTokenFlowable) //TODO review after RR-6341.
        .notificationAlerts(geofenceEngagementAlerts)
        .location(locationFlow) //TODO review after RR-6341.
        .pushNotificationProvider(fcmManager)
        .notificationHelper(notificationHelper)
        .apiKey(SDK_API_KEY)
        .endpoint(BITPLACES_ENDPOINT)
        .geofenceDetector(geofenceDetector)
        .sspActManager(sspActManager)
        .build()

    RxpSdkProvider.INSTANCE.setSdk(rxpSdk);
}
```
