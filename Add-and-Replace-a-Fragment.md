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