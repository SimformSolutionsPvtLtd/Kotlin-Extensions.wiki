- This is use for check device in internet available or not.
- **val Context.hasConnection: Boolean**
- **val Context.isConnectedToWifi: Boolean**
- **inline val Context.isConnectedToMobile: Boolean**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    if(hasConnection) {
        ...
    }
    ...
}
```
