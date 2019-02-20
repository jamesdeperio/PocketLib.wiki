```kotlin
String.isNumber():Boolean

String.hasNumber():Boolean 

String.isDouble():Boolean 

String.isInteger():Boolean 

String.isTimeBetween(argStartTime: String, argEndTime: String): Boolean  //FORMAT "HH:mm:ss"

Date.isTimeBetween(argStartTime: Date, argEndTime: Date): Boolean
```
#### Usage
```kotlin
if("123".isNumber())

val isValid:Boolean = "Abc123".hasNumber()

val isValid:Boolean = "14:10:30".isTimeBetween("14:00:00","15:00:00")

```