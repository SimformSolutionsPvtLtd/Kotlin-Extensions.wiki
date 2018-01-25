## 1. Date
- Use for convert date format or Date or timestamp etc.
- **fun Date.asDateString( ... ) : String** `Convert date in given formate with return string.`
- **fun Long.asDateString( ... ) : String** `Convert timestamp in given formate with return string(Use Date).`
- **fun Long.asDate( ... ) : String** `Convert timestamp in given formate with return string(Use SimpleDateFormat).`
- **fun Long.toDateString( ... ) : String** `Timestamp convert current formate then result formate with return string.`
- **fun String.parseDate( ... ) : Date?** `Convert string to date with given formate.`
- **fun String.toDateString( ... ) : String** `Convert string date to given date formate.`
## 2. File
## 3. Integer
- Convert readable distance from meters.
- **fun Int.readableDistanceFromMeters(): String**
- Create string with comma separated.
- **fun ArrayList<Int>.commaSeparatedId(): String?**
- Generate random integer.
- **fun ClosedRange<Int>.random()**
## 4. Json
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
## 7. Photos
## 8. Streams
## 9. Strings
## 10. Time
## 11. Location