* a bridge to pass data from different app component and fragment.

#### Bus.Subject Type
* [subject explanation](http://reactivex.io/documentation/subject.html)
```kotlin 
   EventBusManager(Bus.PublishSubject)
   EventBusManager(Bus.AsyncSubject)
   EventBusManager(Bus.PublishSubject)
   EventBusManager(Bus.ReplaySubject)
   EventBusManager(Bus.UnicastSubject)
   EventBusManager(Bus.BehaviorSubject)
```

#### Methods
```kotlin
   subscribeReceiver(channel: String, eventReceiver: (event:Any) -> Unit): Int
   unSubscribeReceiver(channel:String,receiverID:Int)
   disposeChannel(channel:String)
   disposeAllChannel()
   sendEvent(channel:String, event: Any)
   getActiveReceiverSize(channel: String): Int
   getActiveReceiverID(channel: String): List<Int>
   getActiveChannelSize(): Int 
   getActiveChannel(): List<String>
```

#### Usage
```kotlin
   // declare on application layer/module
   val eventBusManager = EventBusManager(Bus.PublishSubject)
```

```kotlin
   /// create constant class container for channels
   object AppChannel {
      const val EVENT_CHANNEL:String = "EVENT_CHANNEL"
   }
```
#### Subscribe/Unsubscribe a channel
```kotlin
   // Example in Activity
   class ACTIVITY: AppCompatActivity() {
      private var receiverID:Int = 0 
      override fun onCreate(savedInstanceState: Bundle?) {
           super.onCreate(savedInstanceState)
           receiverID = eventBusManager.subscribeReceiver(channel = AppChannel.EVENT_CHANNEL) {
              if(it is String) print(it) //it was sent by different class
           }
     }
     
      override fun onDestroy() {
        super.onDestroy()
        // ways on disposing eventbus manager
        eventBusManager.unSubscribeReceiver(AppChannel.EVENT_CHANNEL,receiverID) // dispose specific receiver (use in fragment/service)
        eventBusManager.disposeChannel(AppChannel.EVENT) // dispose specific channel
        eventBusManager.disposeAllChannel() //dispose eventbus manager (use in main activity)
    }
   }
```
#### Send an Event
```kotlin
 eventBusManager.sendEvent(AppChannel.EVENT_CHANNEL, "Hello World")
 eventBusManager.sendEvent(AppChannel.EVENT_CHANNEL, 1234)
 eventBusManager.sendEvent(AppChannel.EVENT_CHANNEL, Data(value=12f))
```
