[Base class for MVP_Architecture_With_Dependency_Injection pattern](https://github.com/jamesdeperio/MVP_Architecture_With_Dependency_Injection)

#### BaseActivity
```kotlin
 class ACTIVITY: BaseActivity(){
  
    override fun onInitialization(savedInstanceState: Bundle?) {
       // first method to be called
       // reset variables here
    }

    override fun onViewDidLoad(savedInstanceState: Bundle?) {
     
    }

}
```
#### NFCActivity
* nfc is automatically disabled on activity on pause
```kotlin
 class ACTIVITY: BaseActivity(){
  
    override fun onInitialization(savedInstanceState: Bundle?) {
       // first method to be called
       // reset variables here
    }

    override fun onViewDidLoad(savedInstanceState: Bundle?) {
       
    }

    override fun onResume() {
        super.onResume()
    }
    override fun onTagReadListener(tag: String) {
    
   }

    //Available Methods
    // isNFCEnabled(): Boolean
    // enableNFC()

}
```

#### BaseFragment
```kotlin
 class FRAGMENT: BaseFragment(){
  
    override fun onInitialization(savedInstanceState: Bundle?) {
       // first method to be called
       // reset variables here
    }

    override fun onViewDidLoad(savedInstanceState: Bundle?) {
     
    }

}
```

#### BaseSwipeFragment
* swipe back to close the fragment
```kotlin
 class FRAGMENT: BaseSwipeFragment(){
  
    override fun onInitialization(savedInstanceState: Bundle?) {
       // first method to be called
       // reset variables here
    }

    override fun onViewDidLoad(savedInstanceState: Bundle?) {
     
    }

}
```