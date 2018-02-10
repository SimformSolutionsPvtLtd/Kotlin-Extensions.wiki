- Let's you create bundles in a simple way and with operators.
```kotlin
val bundle = bundle {
    //put key(String), value(Any)
    
    //String
    put("key", "value")
    
    //Int
    put("key", 1)
    
    //Long
    put("key", 1L)
    
    //Float
    put("key", 1.5131F)
    
    //parcelable
    put("key", Parcelable) //Some parcelable object
    
    //parcelable array
    put("key", Array<Parcelable>()) //Some parcelable Array
    
    //parcelable arrayList
    put("key", ArrayList<Parcelable>())//Some parcelable ArrayList

    "key" += 5
    this += "keyPair" to 6L

    //remove
    remove("keyToRemove")
    
    this - ""

}
"key" in bundle
```