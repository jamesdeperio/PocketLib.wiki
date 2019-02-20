* store encrypted data on a file
#### Usage
```kotlin
///Declare on Application Layer/Module
val userPrefManager = UserPrefManager(context,"your_unique_hash_token")
```
#### Example Model
```kotlin
data class YOUR_MODEL( var name:String= "", var age:Int =0)
```
#### Save
```kotlin
userPrefManager.set<YOUR_MODEL>(key = "KEY_VALUE",value = YOUR_MODEL("Juan dela Cruz", 20))
```
#### Load
```kotlin
val model:YOUR_MODEL = userPrefManager.get<YOUR_MODEL>(key = "KEY_VALUE")
```