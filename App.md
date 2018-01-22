**1. Activity/AppCopatActivity Extension**
- here extension can define show/hide toolbar, fragment navigator, activity navigation and findviewbyid.
- **val Activity.rootView: View**
- Returns root view of Activity
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    rootView.setBackgroundColor(R.color.light_grey)
}
```
- Finds and casts a view that was identified by the id attribute
- **fun Activity.getViewById(@IdRes id: Int): V**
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
- **inline fun Activity.launchActivity( ... )**
- **Activity.finishCurrentActivity()**
- Below option provide to Affinity.
- **Activity.finishAllCurrentActivity()**
```kotlin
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
- Navigate to fragment
- **Activity.addFragment( ... )**
- **Activity.replaceFragment( ... )**
- **Activity.showDialogFragment( ... )**
- **Activity.getCurrentActiveFragment( ...)**
- **Activity.clearAllFragment()**
- **Activity.onBackTrackFragment()**
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    ...
    addFragment(frameId = R.id.frame_container, 
                fragment = new HomeFragment()
    )
    replaceFragment(frameId = R.id.frame_container, 
                fragment = new HomeFragment(),
                addToBackStack = false
    )
    ...
}
```
- Allow Runtime permission for marshmallow and above
- **fun Activity.isPermissionsGranted( ... )**
- **fun Activity.requestPermissions( ... )**
- Show toast for user notify to progress result.
- **fun Activity.showShortToast( ... )**
- **fun Activity.showLongToast( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    ...
    showShortToast(R.string.msg_no_internet_available)
    showLongToast(getString(R.string.msg_no_internet_available))
    ...
}
```
**2. Fragment/SupportFragment Extension**
- here extension can define show/hide toolbar, fragment navigator, activity navigation and findviewbyid.
- Finds and casts a view that was identified by the id attribute
- **fun Fragment.findView(@IdRes id: Int): V**
```kotlin
val refreshLayout: SwipeRefreshLayout
val recyclerView: RecyclerView
    
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    refreshLayout = findView(R.id.refresh_layout)
    recyclerView = findView(R.id.recycler_view)
}
```
- Start new activity with action, flag, request code and finish current activity or not.
- **inline fun Fragment.startActivity( ... )**
- **inline fun Fragment.startService( ... )**
- **inline fun Fragment.intentFor( ... )**
```kotlin
startActivity<VideoActivity>(requestCode = VIDEO_ACTIVITY_REQUEST_CODE,
                              flags = Intent.FLAG_ACTIVITY_CLEAR_TOP,
                              action = VIDEO_ACTIVITY_ACTION_PICK) {
    putExtra(VIDEO_ACTIVITY_LENGTH, preferedLength)
    putExtra(VIDEO_ACTIVITY_FORMAT, preferedFormat)
}
```
- Hide/Show keyboard
- **fun Fragment.hideSoftInput()**
- **fun Fragment.showSoftInput(EditView)**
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
- **fun Fragment.toggleSoftInput()**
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
- Navigate to fragment
- **Fragment.addFragment( ... )**
- **Fragment.replaceFragment( ... )**
- **Fragment.showDialogFragment( ... )**
- **Fragment.getCurrentActiveFragment( ...)**
- **Fragment.clearAllFragment()**
- **Fragment.onBackTrackFragment()**
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    ...
    addFragment(frameId = R.id.frame_container, 
                fragment = new HomeFragment()
    )
    replaceFragment(frameId = R.id.frame_container, 
                fragment = new HomeFragment(),
                addToBackStack = false
    )
    ...
}
```
- Allow Runtime permission for marshmallow and above
- **fun Fragment.isPermissionsGranted( ... )**
- **fun Fragment.requestPermissions( ... )**
- Show toast for user notify to progress result.
- **fun Activity.showShortToast( ... )**
- **fun Activity.showLongToast( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    ...
    showShortToast(R.string.msg_no_internet_available)
    showLongToast(getString(R.string.msg_no_internet_available))
    ...
}
```