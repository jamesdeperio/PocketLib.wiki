```xml
   <jdp.pocketlib.widget.GaugeView
            android:id="@+id/SPINNER"
            app:gauge_progress="0"
            app:gauge_show_progress_text="true"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>
```
#### XML Atrributes
```java
gauge_progress // boolean value
gauge_angle // boolean value
gauge_width_stroke // boolean value
gauge_show_progress_text // boolean value
```
```kotlin
   val gaugeView= findViewById<GaugeView>(R.id.GAUGEVIEW).apply {
      this.progress = 50
   }
```