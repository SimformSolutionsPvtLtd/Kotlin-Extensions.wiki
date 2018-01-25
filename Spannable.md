- This module use for simplify to use of SpannableStringBuilder(wrappers).
- **Supported Spans:**
1. AbsoluteSizeSpan 
1. AlignmentSpan 
1. BackgroundColorSpan 
1. BulletSpan 
1. ClickableSpan 
1. DrawableMarginSpan 
1. ForegroundColorSpan 
1. IconMarginSpan 
1. ImageSpan 
1. LeadingMarginSpan 
1. MaskFilterSpan 
1. QuoteSpan 
1. RelativeSizeSpan 
1. ScaleXSpan 
1. StrikethroughSpan 
1. StyleSpan 
1. SubscriptSpan 
1. SuperscriptSpan 
1. TextAppearanceSpan
1. FontfaceSpan 
1. TypefaceSpan 
1. URLSpan 
1. UnderlineSpan
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    ...
    val span = span {
       text("Regular text\n")
       +"Or with the 'plus operator'\n"

       /*Nested spans*/
       bold {
         backgroundColor(Color.BLACK) {
             foregroundColor(Color.BLUE) {
                 +"Nested spans"
             }
         }
         +" works too!\n"
       }

       /*Click callback*/
       quote(Color.RED) {
         url("https://google.com", { println(it.url); /*redirect?*/ true }) {
             monospace {
                 +"Google"
             }
         }
       }

       /*Anonymous Span classes*/
       strikethrough(object : StrikethroughSpan() {
         override fun updateDrawState(ds: TextPaint?) {
             super.updateDrawState(ds)
             ds?.alpha = 50
         }
       }) {
         +"\nstrikethrough with alpha"
       }
    }
    textView.text = span.build()    
    ...
}
```