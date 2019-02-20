```kotlin
supportFragmentManager.useCamera {
   val bitmap:Bitmap =it
}
        
supportFragmentManager.useGallery {
   val bitmap:Bitmap =it
}
        
supportFragmentManager.useMultipleSelectGallery {
   val uris:ArrayList<Uri> =it
}

```
