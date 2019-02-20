# Device Utility

```kotlin
getIPAddress(): String? 

getCPUTemperature(): Float

String.getAvailablelStorageSize(): String 

String.getTotalStorageSize(): String

Context.getRamInfo(): String    // 1,024 MB of 2,048 MB

Context.isNetworkConnectionAvailable(): Boolean

WindowManager.getScreenSize(): Point

Activity.lockOrientation()

Activity.unlockOrientation() 

Context.setVolume(volume:Int)

View.enableFullscreen()
```