```kotlin
FragmentManager.add(allowStateLoss:Boolean=false,isAnimationEnabled: Boolean = true,properties: FragmentTransaction.() -> Unit) 

FragmentManager.replace(allowStateLoss:Boolean=false,isAnimationEnabled: Boolean = true,properties: FragmentTransaction.() -> Unit)

FragmentManager.createViewPager(properties: PageBuilder.() -> Unit) 

FragmentManager.useGallery(noinline callback:(bitmap:Bitmap) -> Unit)

FragmentManager.useCamera(noinline callback:(bitmap:Bitmap) -> Unit)

FragmentManager.useMultipleSelectGallery(noinline callback:(uris:ArrayList<Uri>) -> Unit)

FragmentManager.requestPermissions(vararg permission: String, noinline callback:(result:ArrayList<PermissionResult>) -> Unit)
```
#### Usage
