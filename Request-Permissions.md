```kotlin
supportFragmentManager.requestPermissions(Manifest.permission.INTERNET, Manifest.permission.CAMERA){
   it.forEach { permission->  
      print(permission.name) //permissions that are granted
   }
}
```