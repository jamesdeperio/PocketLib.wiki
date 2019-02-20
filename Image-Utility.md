```kotlin
Bitmap.encodeToBase64String(compressFormat: Bitmap.CompressFormat=Bitmap.CompressFormat.PNG, quality: Int=80): String

String.toBitmap(): Bitmap
```
#### Usage
```kotlin
val base64String:String = bitmap.encodeToBase64String(Bitmap.Compress.JPEG,90)

val bitmap:Bitmap = base64String.toBitmap()

```