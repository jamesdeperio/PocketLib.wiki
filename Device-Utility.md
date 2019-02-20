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

#### Usage
```kotlin
val myIP:String? = getIPAddress()
 
val availableStorage:String = "FOLDER ABSOLUTE PATH".getAvailablelStorageSize()

if(context.isNetworkConnectionAvailable())

val size:Point = windowManager.getScreenSize()
val width = size.x
val height = size.y 

context.setVolume(0)
```