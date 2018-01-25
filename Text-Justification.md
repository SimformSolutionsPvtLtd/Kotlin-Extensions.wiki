- Somehow, the guys at Google thought that justified alignment was not necessary. But there can be many chances where you want to get your text justified. There are many ways available if you search for it. I found a really simple way to do it and believe me, it can't get simpler than this.
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    tvLabel.text = SpannableString(productDetailBean.description)
    TextJustification.justify(tvLabel)
    ...
}
```