**1. Activity Extension**
 - here extension can define show/hide toolbar, fragment navigator, activity navigation and findviewbyid.
 - **val Activity.rootView: View**
 - Returns root view of Activity
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    rootView.setBackgroundColor(R.color.light_grey)
}
fun Activity.getViewById(@IdRes id: Int): V
```
 - Finds and casts a view that was identified by the id attribute
```kotlin
val refreshLayout: SwipeRefreshLayout
val recyclerView: RecyclerView
    
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    refreshLayout = getViewById(R.id.refresh_layout)
    recyclerView = getViewById(R.id.recycler_view)
}
```
 - Start new activity with action, flag, request code and finish current activity or not.
```kotlin
inline fun Activity.launchActivity( ... )
launchActivity<VideoActivity>(requestCode = VIDEO_ACTIVITY_REQUEST_CODE,
                              finishCurrent = false,
                              flags = Intent.FLAG_ACTIVITY_CLEAR_TOP,
                              action = VIDEO_ACTIVITY_ACTION_PICK) {
    putExtra(VIDEO_ACTIVITY_LENGTH, preferedLength)
    putExtra(VIDEO_ACTIVITY_FORMAT, preferedFormat)
}
```
- Hide/Show keyboard
- **fun Activity.hideSoftInput()**
- **fun Activity.showSoftInput(EditView)**
```kotlin
private lateinit var hideKeyboard: View

override fun onCreate(savedInstanceState: Bundle?) {
    ...
    hideKeyboard.setOnClickListener { 
        hideSoftInput()
    }
    ...
}
```
- **fun Activity.toggleSoftInput()**
```kotlin
private lateinit var toggleKeyboard: View

override fun onCreate(savedInstanceState: Bundle?) {
    ...
    toggleKeyboard.setOnClickListener { 
        toggleSoftInput()
    }
    ...
}
```