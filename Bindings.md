- This module not be like DataBinding concept but this is most use full feature of kotlin `implementing property delegates`.
- Using this module you have bindings
1. Animation
2. Bitmap
3. Color
4. Dimen
5. Drawable
6. Integer
7. String
8. View 
,etc.
- Here there are two type of bindings provide,
1. Compulsory
  - This type of bindings will get the property with return data if found otherwise throw exception.
  - For Example 
  ```kotlin
  val myView: TextView by view(R.id.my_view)
  ```  
2. Optional
  - This type of bindings will get the property with return data if exist otherwise return null value.
  - For Example
  ```kotlin
  val myView: TextView? by viewOptional(R.id.my_view)
  ``` 
- Also you have single or multiple bindings.
```kotlin
class MyActivity : Activity() {
    ....
    val refreshLayout: SwipeRefreshLayout by view(R.id.swipe_refresh)
    val developersList: RecyclerView by view(R.id.recycler_view)
    
    val errorMessage by string(R.string.error_message)
    val viewBackground by bitmap(R.drawable.my_drawable)
    val viewGradientColors by colors(R.color.color_1, R.color.color_2, R.color.color_3)
    val animationDuration by int(R.integer.animation_duration)
    ....
}
```
