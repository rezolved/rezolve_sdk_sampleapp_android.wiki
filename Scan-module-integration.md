### Dependencies
These dependencies are required by the Scan module. They should be added in a project `build.gradle`:
```gradle
dependencies {
    def sdkScanVersion = "3.0.1"
    implementation "com.rezolve.sdk:scan-android:$sdkScanVersion"
    implementation "com.rezolve.sdk:scan-android-x86:$sdkScanVersion"
}
```

### Permissions
These permission are required for the Scan module usage. The module uses device camera and audio. The sample demonstrates how it can be implemented:
```java
if (!PermissionChecker.checkSelfPermission(context, Manifest.permission.CAMERA) == PermissionChecker.PERMISSION_GRANTED) {
   String[] permissions = { Manifest.permission.CAMERA; };
   requestPermissions(permissions, PERMISSION_CODE);
}  else if(!PermissionChecker.checkSelfPermission(context, Manifest.permission.RECORD_AUDIO) == PermissionChecker.PERMISSION_GRANTED) {
   String[] permissions = { Manifest.permission.RECORD_AUDIO; };
   requestPermissions(permissions, PERMISSION_CODE);
}
```

Permissions result can be handled by `onRequestPermissionsResult`:
```java
@Override
public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
   for (int i = 0; i < permissions.length; i++) {
      if(Manifest.permission.CAMERA.equals(permissions[i]) && grantResults[i] == PermissionChecker.PERMISSION_GRANTED) {
         // cam permission was granted
      }
      if(Manifest.permission.RECORD_AUDIO.equals(permissions[i]) && grantResults[i] == PermissionChecker.PERMISSION_GRANTED) {
         // micpermission was granted
      }
   }
   super.onRequestPermissionsResult(requestCode, permissions, grantResults);
}
```

### Implementation

`RezolveScanView` view component allows to appear scanning in UI by using XML:
```xml
<com.rezolve.sdk.views.RezolveScanView
      android:id="@+id/rezolve_scan_view"
      android:layout_width="match_parent"
      android:layout_height="match_parent" />
```

`RezolveScanView` instance can be found by using `findViewById`:
```java
RezolveScanView scanView = findViewById(R.id.rezolve_scan_view);

```

`AudioScanManager ` and `VideoScanManager ` instances allow to manipulate and use the functionality of the Scan module. `AudioScanManagerProvider.getAudioScanManager()` returns an `AudioScanManager ` instance, and `VideoScanManagerProvider.getVideoScanManager()` returns a `VideoScanManager ` instance. Those managers are needed to manage the module and handle data:
```java
private AudioScanManager audioScanManager = AudioScanManagerProvider.getAudioScanManager();
private VideoScanManager videoScanManager = VideoScanManagerProvider.getVideoScanManager();
```

### Scan module usage

Creating `unresolvedListener` to handle a `payload` by implementing `UnresolvedListener ` interface. For example, it can be used to handle `QRCODE`:
```java
private final UnresolvedListener unresolvedListener = payload -> {
   if ("QRCODE".equals(payload.getProtocol())) {
      String payloadValue = payload.getBaseValue();
      // handle payload
   }
}
```

Adding your vide scan manager listener (or audio scan manager listener) by using `videoManager` (or `audioScanManager`). `ScanResultProcessorProvider` allows to get a scan result processor by using `getScanResultProcessor()`. That processor allows to add unresolved listener:
```java
@Override
public void onStart() {
   videoManager.addVideoScanManagerListener(yourVideoScanManagerListener);
   audioScanManager.addAudioScanManagerListener(yourAudioScanManagerListener);
   ScanResultProcessorProvider.getScanResultProcessor().addUnresolvedListener(unresolvedListener);    
}
```

Setting torch mode for the video scan by using `videoScanManager`:
```java
videoScanManager.setTorch(false);
```

In order to start audio scan `startAudioScan()` should be called from `audioScanManager`. `audioScanManager.clearCache()` allows to clear a cache from an aduio scan manager.
```java
@Override
public void onResume() {
   super.onResume();
   audioScanManager.clearCache();
   audioScanManager.startAudioScan();
   ...
}
```

In order to start videio scan `startCamera()` should be called from `videoScanManager`. `videoScanManager.clearCache()` allows to clear a cache from a video scan manager.
```java
public void onResume() {
   super.onResume();
   videoScanManager.clearCache();
   videoScanManager.startCamera();
   ...
}
```

In order to stop video scanning you should call `detachReader()` and `stopCamera()` of a video scan manager. `detachReader()` detaches a render from the view. `stopCamera()` stops the video scan.
```java
@Override
public void onPause() {
   videoScanManager.detachReader();
   videoScanManager.stopCamera();
}
```

To stop audio scanning you should call `stopAudioScan()` and `destroy()` of a audio scan manager. `stopAudioScan()` stops the audio scan and `destroy()` cleans internal module instances and dependencies.
```java
@Override
public void onPause() {
   audioScanManager.stopAudioScan();
   audioScanManager.destroy();
}
```

All listeners used inside scan module have to be unsibescribed. That mechanism allows to avoid memory leaks. Those listeners can be unsubscribed like that:
```java
@Override
public void onStop() {
   ScanResultProcessorProvider.getScanResultProcessor().removeUnresolvedListener(unresolvedListener);
   videoScanManager.removeVideoScanManagerListener(videoScanManagerListener);
   audioScanManager.removeAudioScanManagerListener(audioScanManagerListener);
   super.onStop();
}
```

Also `destroyImageReader()` of a video scan manager should be called as well. `destroyImageReader()` allows to clean internal sources of video scan manager.
```java
@Override
public void onDestroy() {
   videoScanManager.destroyImageReader();
}
```

### Video scan sample
Small sample of video scanning by using `videoScanManager` demonstrates how it can be used. By tapping down on the button there is a video scanning. `videoScanManager.clearCache()` and `videoScanManager.attachReader()` methods allow to start a scan process. `videoScanManager.detachReader()` method stops the video scan process. That happens after tap up.
```java
button.setOnTouchListener(new View.OnTouchListener() {
   @Override
   public boolean onTouch(View v, MotionEvent event) {
      switch (event.getAction()) {
         case MotionEvent.ACTION_DOWN:
            // video scan started
            videoScanManager.clearCache();
            videoScanManager.attachReader();
            return true;

         case MotionEvent.ACTION_OUTSIDE:
         case MotionEvent.ACTION_UP:
            // video scan stop
            videoScanManager.detachReader();
            return true;
      }
         
      return false;
   }
});
```