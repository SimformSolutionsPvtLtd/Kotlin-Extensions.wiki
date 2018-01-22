1. Activity Extension
 - here extension can define show/hide toolbar, fragment navigator, activity navigation and findviewbyid.
   ### val Activity.rootView: View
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