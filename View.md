- This module utility of View/ViewGroup widget.
## 1. Visibility
- **Before** use
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    firstView.visibility = View.VISIBLE
    secondView.visibility = View.GONE
    ...
}
```
- **After** use
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    firstView.isVisible = true
    secondView.isVisible = false
    ...
}
```  
## 2. Find View
- Get component widget from view/viewgroup.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    findView<Button>(R.id.search_button) {
    }
    //get view form other ViewGroup.
    view.findView<Button>(R.id.search_button) {
    }
}
```
## 3. Auto-casting
- **Before** use
```kotlin
private lateinit var linearLayout: LinearLayout
 
override fun onCreate(savedInstanceState: Bundle) {
    linearLayout = findViewById(R.id.linearLayout) as LinearLayout
}
```
- **After** use
```kotlin
private lateinit var linearLayout: LinearLayout
 
override fun onCreate(savedInstanceState: Bundle) {
    linearLayout = getViewById(R.id.linearLayout)
}
```
## 4. Padding
- **Before** use
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    firstView.setPadding(firstView.paddingLeft, firstView.paddingTop, firstView.paddingRight, 16)
    secondView.setPadding(16, 16, 16, 16)
    ...
}
```
- **After** use
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    firstView.setOptionalPadding(bottom = 16)
    secondView.setAllPadding(16)
    ...
}
```
## 5. Post Runnables
- To use method like postLet, postDelayedLet, postApply and postDelayedApply.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    refreshLayout.postDelayed({
        refreshLayout.isRefreshing = false
        refreshLayout.clearAnimation()
    }, 3000)
    ...
}
```
- **After** use
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    refreshLayout.postDelayedApply(3000) {
        isRefreshing = false
        clearAnimation()
    }
    ...
}
``` 
## 6. Listener
- **fun View.onClick( ... )**
- **fun View.onLongClick( ... )**
- **fun EditText.onTextChange( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    refreshLayout.onClick {
    }
    refreshLayout.onLongClick {
    }
    ...
}
```
## 7. SnackBar
- Display user acknowledgement perpose for display message.
- **fun View.snackBar( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    refreshLayout.snackBar(R.string.app_name)
    ...
}
```
## 8. Height/Width
- Set view height and width in widget component.
- **fun View.height( ... )**
- **fun View.width( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    relativeLayout.width(10)
    relativeLayout.height(10)
    ...
}
```
## 9. TextView
- Set text view in text operation.
- **operator fun TextView.plusAssign( ... )**
- **operator fun TextView.minusAssign( ... )**
- **operator fun TextView.contains( ... )**
- Get Char/Index of TextView widget text
- **operator fun TextView.get( ... )**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    textView.plusAssign("10")
    ...
}
```
## 10. Bitmap
- Generate bitmap from view
- **fun View.toBitmap(): Bitmap**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    var bitmap = textView.toBitmap()
    ...
}
```
## 11. ViewGroups
- You have apply to add, remove and get operation on view.
- **val ViewGroup.views: List<View>**
- **infix operator fun ViewGroup.plusAssign( ... )**
  - Adds a child view to ViewGroup
  ```kotlin
  override fun onCreate(savedInstanceState: Bundle) {
    ...
    linearLayout + editText
    ...
   }
  ```
- **infix operator fun ViewGroup.minusAssign( ... )**
  - Removes a child view from ViewGroup
  ```kotlin
  override fun onCreate(savedInstanceState: Bundle) {
    ...
    linearLayout - editText
    ...
   }
  ```
- **operator fun ViewGroup.get( ... ): View**
- **operator fun ViewGroup.contains( ... )**
- **inline fun ViewGroup.forEach( ... )**
- **inline fun ViewGroup.forEachIndexed( ... )**
- **inline fun ViewGroup.forEachRevered( ... )**