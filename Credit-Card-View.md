- This library is an extension of Android's InputLayout control. Its purpose is to detect the type of credit card from the numbers that are entered in it. It also provides an interface through which more patterns can be added. Once a pattern is found it displays the appropriate image next to the number.
- By default this control detects the following card types:
1. American Express
1. Card Guard
1. China Union Pay
1. Dankort
1. Diners Club
1. Discover
1. Insta Payment
1. JCB
1. Maestro
1. Master
1. Mir
1. Troy
1. Universal Air Travel Plan
1. Verve
1. Visa Electron
1. Visa

```xml
<com.widget.cardview.CardTextInputLayout
    android:id="@+id/edt_card_no"
    android:layout_width="@dimen/_0sdp"
    android:layout_height="wrap_content"
    app:errorEnabled="false"
    app:hintEnabled="false"
    app:passwordToggleEnabled="false"
    app:passwordToggleTint="@null"
    android:layout_marginTop="@dimen/_10sdp"
    android:layout_marginLeft="@dimen/_3sdp"
    android:layout_marginRight="@dimen/_3sdp"
    app:layout_constraintEnd_toEndOf="@+id/guide_right"
    app:layout_constraintStart_toEndOf="@+id/txt_card_no"
    app:layout_constraintTop_toBottomOf="@+id/txt_enter_cart_details">

    <android.support.design.widget.TextInputEditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:inputType="text"
        android:fontFamily="@font/poppins_regular"
        android:textColor="@color/darkBlueGrey"
        android:textSize="@dimen/_10ssp"
        android:background="@null"
        android:padding="@dimen/_5sdp"
        android:layout_gravity="center_vertical"
        android:drawablePadding="@dimen/_5sdp"
        android:drawableRight="@drawable/payment_ic_generic"
        android:drawableEnd="@drawable/payment_ic_generic" />

</com.widget.cardview.CardTextInputLayout>
```
```kotlin
edtCardNo.post({edtCardNo.editText?.addTextChangedListener(object :CardNumberTextWatcher(edtCardNo) {
     override fun onValidated(moveToNext :Boolean, cardPan :String, cardName :String) {
            strCardPan = cardPan
            strCardName = cardName
         }
     })
})
//Check validation in 
//-> TextUtils.isEmpty(edtCardNo.editText?.text) || !edtCardNo.hasValidInput() //Error of use
```