## 1. Date
- Use for convert date format or Date or timestamp etc.
- **fun Date.asDateString( ... ) : String** `Convert date in given formate with return string.`
- **fun Long.asDateString( ... ) : String** `Convert timestamp in given formate with return string(Use Date).`
- **fun Long.asDate( ... ) : String** `Convert timestamp in given formate with return string(Use SimpleDateFormat).`
- **fun Long.toDateString( ... ) : String** `Timestamp convert current formate then result formate with return string.`
- **fun String.parseDate( ... ) : Date?** `Convert string to date with given formate.`
- **fun String.toDateString( ... ) : String** `Convert string date to given date formate.`
## 2. File
- Here module provide download, read, save and find real path etc extension available.
- **fun downloadFile( ... ) :Uri?** `Download file from url and return Uri.`
- **fun String.toFile() = File** `Get File from file path.`
- **fun saveFile( ... ) :File** `Save string content as file.`
- **fun File.readFile() :String** `Read file and return string content.`
- **infix fun Uri.getRealPathFromURI(context :Context) :String?** `Get real path from Uri.`
## 3. Integer
- Convert readable distance from meters.
- **fun Int.readableDistanceFromMeters(): String**
- Create string with comma separated.
- **fun ArrayList<Int>.commaSeparatedId(): String?**
- Generate random integer.
- **fun ClosedRange<Int>.random()**
## 4. Json
- General json utility function. 
## 5. HashKey
- Generate hash key for Facebook integration use
- **fun Context.getKeyHash(): String**
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    var strHash = getKeyHash()
    ...
}
```
## 6. Maps
- Here, set current location or navigation from native google man app.
## 7. Photos
- Used for get image/video from **gallery** or capture **camera**.
```kotlin
fun onImageGalleryClick(view: View) {
    PickMediaExtensions.instance.pickFromGallery(view.context, { resultCode: Int, path: String -> resultMesage(view.context, resultCode, path) })
}

fun onImageCameraClick(view: View) {
    PickMediaExtensions.instance.pickFromCamera(view.context, { resultCode: Int, path: String -> resultMesage(view.context, resultCode, path) })
}

fun onVideoGalleryClick(view: View) {
    PickMediaExtensions.instance.pickFromVideo(view.context, { resultCode: Int, path: String -> resultMesage(view.context, resultCode, path) })
}

fun onVideoCameraClick(view: View) {
    PickMediaExtensions.instance.pickFromVideoCamera(view.context, { resultCode: Int, path: String -> resultMesage(view.context, resultCode, path) })
}

private fun resultMesage(context: Context, resultCode: Int, path: String) {
    if (resultCode == PickMediaExtensions.PICK_FAILED) {
        throw SecurityException("not granted permission to pick media files")
    }

    val realPath1 = context.getRealPathFromURI(Uri.parse(path))
    if(realPath1 != null) {
        val width = realPath1.getImageWidth()
        val height = realPath1.getImageHeight()
        val degree = getPhotoOrientationDegree(realPath1)

        txtUrl.text = "uri -> $realPath1 , width -> $width , height -> $height , degree -> $degree"

        val bitmap = BitmapFactory.decodeFile(realPath1)
        imgView.setImageBitmap(bitmap)

        context.requestMediaScanner(realPath1)
    } else {
        val realPath = Uri.parse(path) getRealPath context
        val width = realPath.getImageWidth()
        val height = realPath.getImageHeight()
        val degree = getPhotoOrientationDegree(realPath)

        txtUrl.text = "uri -> $realPath , width -> $width , height -> $height , degree -> $degree"

        val bitmap = BitmapFactory.decodeFile(realPath)
        imgView.setImageBitmap(bitmap)

        context.requestMediaScanner(realPath)
    }
}
```
## 8. Streams
- This module based on InputStream to get String, File or Bitmap.
- **fun InputStream.getString(): String**
- **fun InputStream.outAsFile( ... ): File**
- **fun InputStream.outAsBitmap(): Bitmap?**
## 9. Strings
- This module allow to Compare, Check or validate of string object.
- **isValidEmail()** :- Check for email address correct or not.
- **IsUrl()** :- Check the given string is url or not.
- **IsNumeric()** :- Check the given string is alpha bate or numeric digits.
- **IsPhoneNumber()** :- Check the give string is phone number valid or not.
- etc like **random**, **toBitmap**, **ellipsize**, **toDate**, **plainText**, **isNull**, **IsEqual**, **noNumber**, **onlyNumber**, **allUpperCase**, **allLowerCase**, **atLeastOneLowerCase**, **atLeastOneUpperCase**, **atLeastOneNumber**, **startWithNonNumber**, **noSpecialCharacter** and **atLeastOneSpecialCharacter**.  
## 10. Times
- This extension use for schedule task for execute particular time.
- **operator fun Calendar.plus(other : Interval<TimeUnit>) :Calendar **
- **operator fun Calendar.minus(other :Interval<TimeUnit>) :Calendar**
- **fun Thread.sleep(interval :Interval<TimeUnit>)**
- **fun Timer.schedule(task :TimerTask, period :Interval<TimeUnit>)**
- **fun Timer.schedule(task :TimerTask, delay :Interval<TimeUnit>, period :Interval<TimeUnit>)**
- **fun Timer.schedule(task :TimerTask, firstTime :Date, period :Interval<TimeUnit>)**
- **fun Timer.scheduleAtFixedRate(task :TimerTask, delay :Interval<TimeUnit>, period :Interval<TimeUnit>)**
- **fun Timer.scheduleAtFixedRate(task :TimerTask, firstTime :Date, period :Interval<TimeUnit>)**
- **inline fun Timer.schedule(delay :Interval<TimeUnit>, crossinline action :TimerTask.() -> Unit)**
- **inline fun Timer.schedule(delay :Interval<TimeUnit>, period :Interval<TimeUnit>, crossinline action :TimerTask.() -> Unit)**
- **inline fun Timer.schedule(time :Date, period :Interval<TimeUnit>, crossinline action :TimerTask.() -> Unit)**
- **inline fun Timer.scheduleAtFixedRate(delay :Interval<TimeUnit>, period :Interval<TimeUnit>, crossinline action :TimerTask.() -> Unit)**
- **inline fun Timer.scheduleAtFixedRate(time :Date, period :Interval<TimeUnit>, crossinline action :TimerTask.() -> Unit)**
## 11. Location
- 
```kotlin
// NOTE :- Implement LifecycleOwner
override fun onViewCreated(view: View?, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    ....
    lifecycle.addObserver(MyLocationUpdateObserver(context, listener = object : MyLocationUpdateObserver.MyLocationString {
        override fun getLocation(string: String) {
            mViewModel.setCurrentLocation(string)
        }

        override fun setLocation(): String {
            return mViewModel.getCurrentLocation().value.toString()
        }

    }))
    ....
}
```