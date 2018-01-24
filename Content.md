# 1. Share Preferences
- **Before** you have use like
```kotlin
class AccountRepository { 
    val sharedPreferences: SharedPreferences
 
    constructor(context: Context) {
        this.sharedPreferences = PreferenceManager.getDefaultSharedPreferences(context)
    }
 
    var currentUserId: Int = 0
        get() = sharedPreferences.getInt(CURRENT_USER_ID, 0)
        set(value) {
            sharedPreferences.edit().putInt(CURRENT_USER_ID, value).apply()
            field = value
        }
     
    companion object {
 
        const val CURRENT_USER_ID = "CURRENT_USER_ID"
    }
}
```
- **After** use like
```kotlin
class AccountRepository : SharedPreferencesProvider { 
    override val sharedPreferences: SharedPreferences
 
    var currentUserId by PreferencesDelegates.int()
     
    constructor(context: Context) {
        this.sharedPreferences = context.defaultSharedPreferences
    }
}
```
## - Shortcuts way
- **Before** you have use like
```kotlin
sharedPreferences.edit()
    .putInt(CURRENT_USER_ID, userId)
    .apply()

sharedPreferences.edit()
    .putString(BEARER_TOKEN, token)
    .commit()
```
- **After** use like
```kotlin
sharedPreferences.save(CURRENT_USER_ID, userId)

sharedPreferences.save(BEARER_TOKEN, token, force = true)
```