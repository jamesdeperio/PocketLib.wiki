```xml
   <jdp.pocketlib.widget.Spinner
            android:id="@+id/SPINNER"
            app:spinner_hint="Please Select"
            app:spinner_hint_size="13"
            android:background="#fff"
            android:padding="10dp"
            android:layout_margin="15dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>
```
#### XML Atrributes
```java
app:spinner_text
app:spinner_hint
app:spinner_font      // string value (name of font family located in assets folder)
app:spinner_font_color
app:spinner_text_size // integer value
app:spinner_hint_color
app:spinner_hint_size // integer value
app:spinner_bottomline_color
app:spinner_background_color
app:_gravity   
app:spinner_hint_gravity
```
```kotlin
   data class Item (
      var id:String?=null,
      var itemName:String?=null,
      var itemDesc:String?=null
  )
```
```kotlin
   val spinner1= findViewById<Spinner<Item>>(R.id.SPINNER).apply {
      this.dialog.setOnItemSelectedListener { selectedObject, selectedItem, selectedIndex -> 

      }
   }
   val spinner2 = findViewById<Spinner<String>>(R.id.SPINNER)

   spinner1.addItem(itemObject = Item(itemName= "Option 1"),itemString = item.itemName!!)
   spinner2.addItem(itemObject = Item(itemName= "Option 2"),itemString = item.itemName!!)
   
   spinner2.addItem("Option 1")
   spinner2.addItem("Option 2")
```