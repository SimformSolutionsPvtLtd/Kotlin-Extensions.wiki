# Contents
* Toasts
* SnackBars
* Alerts
* Selectors
* Progress dialogs

## 1. Toasts
- Simply shows a [Toast](https://developer.android.com/guide/topics/ui/notifiers/toasts.html) message.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
     toast("Hi there!")
     toast(R.string.message)
     longToast("Wow, such duration")
     ....
}
```

## 2. SnackBars
- Simply shows a [SnackBar](https://developer.android.com/reference/android/support/design/widget/Snackbar.html) message.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
     snackbar(view, "Hi there!")
     snackbar(view, R.string.message)
     longSnackbar(view, "Wow, such duration")
     snackbar(view, "Action, reaction", "Click me!") { doStuff() }
     ....
}
```
## 3. Alerts
- A small DSL for showing [Alert](https://developer.android.com/guide/topics/ui/dialogs.html) dialogs.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
    alert("Hi, I'm Roy", "Have you tried turning it off and on again?") {
        yesButton { toast("Oh…") }
        noButton {}
    }.show()
    ....
}
```
- The code above will show the default Android alert dialog. If you want to switch to the appcompat implementation, use the Appcompat dialog factory:
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
     alert(Appcompat, "Some text message").show()
     ....
}
```
- Android and Appcompat dialog factories are included by default, but you can create your custom factories by implementing the AlertBuilderFactory interface.

## 4. Selectors
- selector() shows an alert dialog with a list of text items:
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
     val countries = listOf("Russia", "USA", "Japan", "Australia")
     selector("Where are you from?", countries, { dialogInterface, i ->
         toast("So you're living in ${countries[i]}, right?")
     })
     ....
}
```
## 5. Progress dialogs
- progressDialog() creates and shows a [Progress](https://developer.android.com/reference/android/app/ProgressDialog.html) dialog.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
     super.onCreate(savedInstanceState)
     ....
     val dialog = progressDialog(message = "Please wait a bit…", title = "Fetching data")
     ....
}
```
- An indeterminate progress dialog is also available (see indeterminateProgressDialog()).