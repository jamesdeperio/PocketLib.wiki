```kotlin
Any.VERBOSE(message: String)
Any.DEBUG(message: String)
Any.INFO(message: String)
Any.WARNING(message: String)
Any.ERROR(message: String) 
Any.WTF(message: String)
```
#### Usage
```kotlin
VERBOSE("App is running...")

DEBUG("Test method.")

INFO("Method successfully executed.")

WARNING("Value is empty.")

ERROR("Unable to continue the process.")

WTF("This log should not be displayed.")
```