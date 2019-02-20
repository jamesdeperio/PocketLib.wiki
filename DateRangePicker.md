```xml
   <jdp.pocketlib.widget.DateRangePicker
            android:id="@+id/DATE_RANGE_PICKER"
            app:date_range_hint="Filter Date"
            app:date_range_hint_size="13"
            android:background="#fff"
            android:padding="10dp"
            android:layout_margin="15dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>
```
#### XML Atrributes
```java
app:date_range_text
app:date_range_hint
app:date_range_font      // string value (name of font family located in assets folder)
app:date_range_font_color
app:date_range_text_size // integer value
app:date_range_hint_color
app:date_range_hint_size // integer value
app:date_range_bottomline_color
app:date_range_background_color
app:date_range_gravity   
app:date_range_hint_gravity
```
```kotlin
   val dateRangePicker = findViewById<DateRangePicker>(R.id.DATE_RANGE_PICKER).apply {
        this.setOnDateRangeSelectedListener { start, end ->
            print("${start.get(Calendar.MONTH)} ${start.get(Calendar.DAY_OF_MONTH)} , ${start.get(Calendar.YEAR)}")
            print("${start.time}")
            print("${end.get(Calendar.MONTH)} ${end.get(Calendar.DAY_OF_MONTH)} , ${end.get(Calendar.YEAR)}")
            print("${end.time}")
        }
        this.setOnDateRangeInvalidListener {
            // override error dialog
            print("start date should not be greater than end date")
        }
    }
```