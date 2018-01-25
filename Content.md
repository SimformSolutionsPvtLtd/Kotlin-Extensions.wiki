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
# 2. Permission
- Simple ways to apply runtime permission.
```kotlin
val callback = object : (Int, Array<Permission>) -> Unit {
    override fun invoke(resultCode: Int, list: Array<Permission>) {
        when (resultCode) {
            PermissionExtensions.PERMISSION_GRANTED -> openGallery()
            PermissionExtensions.PERMISSION_RATIONALE -> alert(getString(R.string.permission_desc_rational), getString(R.string.permission_title), getString(R.string.btn_proceed), false, callback = {
                PermissionExtensions.instance.requestPermission(applicationContext, list, callback = this)
            })
            PermissionExtensions.PERMISSION_SETTING -> alert(getString(R.string.permission_desc_setting), getString(R.string.permission_title), getString(R.string.btn_setting), false, callback = {
                launchActivity(PermissionExtensions.settingIntent(applicationContext))
            })
            PermissionExtensions.PERMISSION_FAILED -> longToast(R.string.permission_error)
        }
    }
}
val arrays: Array<Permission> = arrayOf(Permission.READ_EXTERNAL_STORAGE, Permission.WRITE_EXTERNAL_STORAGE)
PermissionExtensions.instance.checkAndRequestPermission(applicationContext, arrays, callback)
```
- **Before** you have check permission used
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE) == PackageManager.PERMISSION_GRANTED &&
            ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
        ...  
    }
    ...
}
```
- **After** you have check permission used
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    if (isPermissionsGranted(Permission.WRITE_EXTERNAL_STORAGE, Permission.ACCESS_FINE_LOCATION)) {
        ...        
    }
    ...
}
```
# 3. Services
- **Before** you have initialisation of system service like
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val inflater = getSystemService(Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater
    val sharedPreferences = PreferenceManager.getDefaultSharedPreferences(this)
    ...
}
```
- **After** you have initialisation of system service like
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val inflater = layoutInflater
    val sharedPreferences = defaultSharedPreferences
    ...
}
```
# 4.General use
- **Before**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val color = ContextCompat.getColor(this, R.color.cyan)
    val drawable = ContextCompat.getDrawable(this, R.drawable.background)
    val stateList = ContextCompat.getColorStateList(this, R.drawable.state_list)
    ...
}
```
- **After**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val color = getThemedColor(R.color.cyan)
    val drawable = getThemedDrawable(R.drawable.background)
    val stateList = getThemedColorStateList(R.drawable.state_list)
    ...
}
```