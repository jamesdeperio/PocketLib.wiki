* easy to create multiple viewholder for the recyclerview.
* less boilerplates.

#### Create a Model
```kotlin
data class YOUR_DATA(
    var isHeader:Boolean = false,
    var isFooter:Boolean = false,
    var value:String? = null
)
```
#### Create an Adapter Class
```kotlin
class YOUR_ADAPTER : Adapter() {
    var dataList: MutableList<YOUR_DATA> = ArrayList()

    override fun getItemCount(): Int = dataList.size

    override fun viewTypeCondition(position: Int)
        = if(dataList[position].isHeader()) 0 // index 0 itemViewType
         else if(dataList[position].isFooter()) 1 // index 1 itemViewType
         else 2 // index 2 itemViewType
// NOTE: magic number, you can improve using enum
}
```
#### Create a ViewHolder
```kotlin
class HEADER_VIEWHOLDER( private val adapter: YOUR_ADAPTER) : ViewHolder() {
    override fun onBindViewHolder (view: View, position: Int) {
        view.findViewById(R.id.textView)!!.text = adapter.dataList[position].data.value
    }
}

class FOOTER_VIEWHOLDER( private val adapter: YOUR_ADAPTER) : ViewHolder() {
    override fun onBindViewHolder (view: View, position: Int) {
        view.findViewById(R.id.textView)!!.text = adapter.dataList[position].data.value
    }
}

class ITEM_VIEWHOLDER( private val adapter: YOUR_ADAPTER) : ViewHolder() {
    override fun onBindViewHolder (view: View, position: Int) {
        view.findViewById(R.id.textView)!!.text = adapter.dataList[position].data.value
    }
}
```
#### Declaration
```kotlin
val adapter = YOUR_ADAPTER()
val header = HEADER_VIEWHOLDER(adapter)
val footer = FOOTER_VIEWHOLDER(adapter)
val content = ITEM_VIEWHOLDER(adapter)
header.setContentView(R.layout.item_list_header)    //create xml layout for header
footer.setContentView(R.layout.item_list_footer)    //create xml layout for footer
content.setContentView(R.layout.item_list_content)  //create xml layout for content

adapter.addViewHolder(header) // index 0 itemViewType
adapter.addViewHolder(footer) // index 1 itemViewType
adapter.addViewHolder(content) // index 2 itemViewType
//Note: This is the magic number.

recyclerView.setAdapter(adapter)
recyclerView.layoutManager = LAYOUT_MANAGER
```
#### Pocketlib Layout Manager
```kotlin
import 	jdp.pocketlib.layoutManager

LinearLayoutManager(context: Context, horizontal: Int, reverseLayout: Boolean)
GridLayoutManager(context: Context, spanCount: Int, orientation: Int, reverseLayout: Boolean)
StaggeredGridLayoutManager(spanCount: Int, orientation: Int)
```