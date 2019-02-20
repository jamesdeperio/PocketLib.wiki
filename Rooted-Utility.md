```kotlin
String.installAPK(): Boolean
shutdownDevice(): Boolean 
rebootDevice(): Boolean 
```

#### Usage
```kotlin
val isInstalled:Boolean = "APK ABSOLUTE PATH".installAPK()

val isSuccessFul = shutdownDevice()

val isSuccessFul = rebootDevice()
```