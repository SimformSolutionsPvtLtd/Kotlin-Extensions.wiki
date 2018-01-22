- Here are not consept of data binding but bind some property to daily bases used like Animation, Bitmap, Color, Context Provider, Dimen, Drawable, Integer, String and view etc from both Normal and Support (Fragment/SupportFragment-Activity/AppCompatActivity-View).

**1. Animation.**
- This binding provide to get Animation base on you choice to get as required or optional.  
- **fun animation( ... )** - throws exception when not found.
- **fun animationOptional( ... )** - return null when not found.
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
        
    rootView.animation(R.anim.anim_alpha)
}
```
**2. Bitmap.**
- This binding provide to get bitmap base on you choice to get as required or optional.  
- **fun bitmap( ... )** - throws exception when not found.
- **fun bitmapOptional( ... )** - return null when not found.
**3. Color.**
- This binding provide to get color base on you choice to get as required or optional.  
- **fun color( ... )** - throws exception when not found.
- **fun colorOptional( ... )** - return null when not found.
**4. ContextProvider.**
**5. Dimen.**
**6. Drawable.**
**7. Integer.**
**8. String.**
**9. View.**

