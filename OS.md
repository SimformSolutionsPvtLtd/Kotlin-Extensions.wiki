# 1. Api 
- Version of android operating system base perform operation
- doWithVersion(version: Int, lambda) // ==
- doWithAtLeastVersion(version: Int, lambda) // >=
- doWithAtMostVersion(version: Int, lambda) // <=
- doWithHigherVersion(version: Int, lambda) // >
- doWithLowerVersion(version: Int, lambda) // <

```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    doWithAtLeastVersion(21) {
        // Do something on Lollipop version or higher
    }
    // OR
    doWithAtLeastVersion(Api.LOLLIPOP) {
        // Do something on Lollipop version or higher
    }
    ...
}
```