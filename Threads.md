- This concept use for handle thread which you want to use like,
- **runInBackground**
- **runOnUI**
- **runAfter**
- **isUiThread()** 

```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ....
    //single function to run in background
    runInBackground {
        ...
    }
    //multiple functions to run in background
    runInBackground({}, {}, {})
        
    //function to run on ui thread
    runOnUI {
        ...
    }
        
    //run's a task after 2 secounds on UI thread
    runAfter(millis = 2000, thread = RunnableThread.UI) {
        ...
    }
        
    //run's a task after 2 secounds in background
    runAfter(millis = 2000, thread = RunnableThread.BACKGROUND) {
       ...
    }
        
    //run's a task after 2 secounds on the current thread
    runAfter(millis = 2000, thread = RunnableThread.CURRENT) {
       ...
    }
        
    //run's a task after 2 secounds
    runAfter(millis = 2000) {
         ...
    }

    isUiThread() //Boolean is the current thread is UI
    ....
}
```