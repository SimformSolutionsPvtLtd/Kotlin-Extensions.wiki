- Here, you have used for inflate layout
* **fun Context.inflate( ... ) : View**
* **fun ViewGroup.inflateInto( ... ) : View**
* **fun ViewGroup.inflateView( ... ) : View**
* **fun ViewGroup.inflateBindView( ... ) : ViewDataBinding**
* **fun Context.inflateBindView( ... ) : ViewDataBinding**
- **Before**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val inflater = getSystemService(Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater
    val view = inflater.inflate(R.layout.activity_man, null)
    ...
}
```
- **After**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val view = inflate(R.layout.activity_man)
    ...
}
```