- You have used drawable with display notification count, for example in Dashboard screen to notification option with display count.
- This extension provide builder pattern with many property set like below.
1. **DrawableResId** - set back ground image which you have set badge count.
2. **BadgeColor** - set badge count background color with circle.
3. **BadgeSize** - set badge size.
4. **BadgePosition** - set badge position like top-left, top-right, bottom-left, bottom-right.
5. **TextColor** - set badge count text color.
6. **ShowBorder** - set badge count background with border.
7. **BadgeBorderColor** - set border color.
8. **BadgeBorderSize** - set border stroke width.
etc
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)
    
    ....
    imageView.setBackground(
        DrawableBadge.Builder(applicationContext)
            .drawableResId(backgroundImageId)
            .badgeColor(android.R.color.white)
            .badgeSize(R.dimen._10sdp)
            .badgePosition(BadgePosition.TOP_RIGHT)
            .textColor(R.color.darkBlueGrey)
            .showBorder(false)
            .badgeBorderColor(android.R.color.white)
            .badgeBorderSize(R.dimen._0sdp)
            .maximumCounter(99)
            .build()
            .get(count)
    )
    ....

}
```