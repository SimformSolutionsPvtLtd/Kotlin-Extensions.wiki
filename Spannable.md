- This module use for simplify to use of SpannableStringBuilder.
```xml
<string name="txt_param_prefix_space">&#160;%1$s:&#160;</string>
<string name="txt_param_postfix_space">%1$s:&#160;</string>
```
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val spannable = SpanBuilder()
    for(type in 0 until data.orderProductParam.size) {
        if(type == 0)
               spannable.append(String.format(getString(R.string.txt_param_postfix_space), data.orderProductParam[type].paramTypeData.type), CustomTypefaceSpan(ResourcesCompat.getFont(mContext, R.font.poppins_regular)!!))
        else
               spannable.append(String.format(getString(R.string.txt_param_prefix_space), data.orderProductParam[type].paramTypeData.type), CustomTypefaceSpan(ResourcesCompat.getFont(mContext, R.font.poppins_regular)!!))
        spannable.append(data.orderProductParam[type].type, CustomTypefaceSpan(ResourcesCompat.getFont(mContext, R.font.poppins_medium)!!))
     }
     txtOption.text = spannable    
     ...
}
```
## - Font file 
1. poppins_regular.xml 
```xml
<!-- Font path - res/font -->
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:app="http://schemas.android.com/apk/res-auto"
        app:fontProviderAuthority="com.google.android.gms.fonts"
        app:fontProviderPackage="com.google.android.gms"
        app:fontProviderQuery="Poppins"
        app:fontProviderCerts="@array/com_google_android_gms_fonts_certs">
</font-family>
```
2. poppins_medium.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<font-family xmlns:app="http://schemas.android.com/apk/res-auto"
        app:fontProviderAuthority="com.google.android.gms.fonts"
        app:fontProviderPackage="com.google.android.gms"
        app:fontProviderQuery="name=Poppins&amp;weight=500"
        app:fontProviderCerts="@array/com_google_android_gms_fonts_certs">
</font-family>
```