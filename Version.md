- Get application version code and name.
- **fun Context.getVersionCode(): Int**
- **fun Context.getVersionName(): String**

```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    var code = getVersionCode()
    var name = getVersionName()
    ...
}
```