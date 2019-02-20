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
* Add Fragment to View
```kotlin
supportFragmentManager.add {
   this.layoutID = R.id.VIEW_ID
   this.toFragment = FRAMENT_TO_ADD
   this.fromFragment = CURRENT_FRAGMENT //optional
   this.fromAnimEnter = R.anim.ANIMATION //optional
   this.fromAnimExit = R.anim.ANIMATION //optional
   this.toAnimEnter = R.anim.ANIMATION //optional
   this.toAnimExit = R.anim.ANIMATION //optional
}

supportFragmentManager.add(allowStateLoss = true,isAnimationEnabled = false) {
   this.layoutID = R.id.VIEW_ID
   this.toFragment = FRAMENT_TO_ADD
}
```
* Replace Fragment
```kotlin
supportFragmentManager.replace {
   this.layoutID = R.id.VIEW_ID
   this.toFragment = FRAMENT_TO_ADD
   this.toAnimEnter = R.anim.ANIMATION //optional
   this.toAnimExit = R.anim.ANIMATION //optional
}

supportFragmentManager.replace(allowStateLoss = true,isAnimationEnabled = false) {
   this.layoutID = R.id.VIEW_ID
   this.toFragment = FRAMENT_TO_ADD
}
```