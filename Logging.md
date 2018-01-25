- The logger module provides the following class.
- Adds a possibility to print any object using logger a very small change but saves a lot of anying toString()

- You can use it like so or just put the object
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    Logger.d(someObject.toString())
    Logger.d(5.toString())
    Logger.d(someBoolean.toString())
    ...
}
```
- you can just do like so
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    Logger.d(someObject)
    Logger.d(5)
    Logger.d(someBoolean)
    someObject.d()// no need to call Logger 
    someOtherObject.e()// no need to call Logger 
    someOtherObject.i()// no need to call Logger 
    someOtherObject.wtf()// no need to call Logger 
    someOtherObject.w()// no need to call Logger 
    ...
}
```