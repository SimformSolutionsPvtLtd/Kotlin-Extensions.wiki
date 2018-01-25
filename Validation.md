- You have bind validation in your object directly using RxJava and DataBinding. 
```xml
<string name="login_msg_please_enter_your_password">Please enter your password.</string>
<string name="login_msg_must_contain_capital_letters">Must contain capital letters.</string>
<string name="login_msg_must_contain_digits">Must contain digits.</string>
<string name="login_msg_must_contain_small_letters">Must contain small letters.</string>
<string name="login_msg_eight_or_more_characters">Eight or more characters.</string>
<string name="login_msg_no_more_then_sixteen_characters">No more then sixteen characters.</string>
<string name="login_msg_please_enter_your_regs_email_address">Please enter your registered email address.</string>
<string name="login_msg_please_enter_valid_email_address">Please enter valid email address.</string>
<string name="login_msg_no_internet">To log in, you need an active internet connection. Please try again later.</string>
<string name="login_msg_incorrect_email_password">Incorrect email address or password, please try again.</string>
```
```Kotlin
var email : ValidatedObservableField<String>
var password : ValidatedObservableField<String>
override fun onCreate(savedInstanceState: Bundle) {
    ...
    email = ValidatedObservableField<>("",
               RuleCommand.Builder<String>()
                   .withRule(RegexRule("[\\S]+", getString(R.string.login_msg_please_enter_your_regs_email_address)))
                   .withRule(RegexRule("^([a-zA-Z0-9_.-])+@([a-zA-Z0-9_.-])+\\.([a-zA-Z])+([a-zA-Z])+", getString(R.string.login_msg_please_enter_valid_email_address)))
                   .build());

    password = ValidatedObservableField<>("",
                  RuleCommand.Builder<String>()
                      .withRule(RegexRule("[\\S]+", getString(R.string.login_msg_please_enter_your_password)))
                      .withRule(RegexRule(".*[A-Z]+.*", getString(R.string.login_msg_must_contain_capital_letters)))
                      .withRule(RegexRule(".*[0-9]+.*", getString(R.string.login_msg_must_contain_digits)))
                      .withRule(RegexRule(".*[a-z]+.*", getString(R.string.login_msg_must_contain_small_letters)))
                      .withRule(MinimumLengthRule(8, getString(R.string.login_msg_eight_or_more_characters)))
                      .withRule(MaximumLengthRule(16, getString(R.string.login_msg_no_more_then_sixteen_characters)))
                      .build());
    ...
}
```
```xml
<EditText
      android:id="@+id/edt_email"
      android:layout_width="@dimen/_0sdp"
      android:layout_height="wrap_content"
      android:textSize="@dimen/_12ssp"
      android:background="@drawable/bg_login_edt"
      android:textColor="@color/login_btn_bg"
      android:textColorHint="@color/dialog_login_edt_hint"
      android:hint="@string/edt_hint_email_address"
      android:maxLines="1"
      android:padding="@dimen/_5sdp"
      android:inputType="textEmailAddress"
      android:layout_marginTop="@dimen/_5sdp"
      android:text="@={viewModel.email.value}"
      android:imeOptions="flagNoExtractUi"
      app:font="@{@string/font_lucida_console_regular}"
      app:layout_constraintHorizontal_chainStyle="spread_inside"
      app:layout_constraintVertical_chainStyle="packed"
      app:layout_constraintBottom_toTopOf="@+id/txt_error_email"
      app:layout_constraintTop_toBottomOf="@+id/guideline_top"
      app:layout_constraintLeft_toLeftOf="@+id/guideline_left"
      app:layout_constraintRight_toRightOf="@+id/guideline_right"/>

<TextView
      android:id="@+id/txt_error_email"
      android:layout_width="@dimen/_0sdp"
      android:layout_height="wrap_content"
      android:textSize="@dimen/_8ssp"
      android:paddingLeft="@dimen/_5sdp"
      android:paddingRight="@dimen/_5sdp"
      android:paddingBottom="@dimen/_5sdp"
      android:paddingTop="@dimen/_1sdp"
      android:textColor="@color/cancel_btn_bg"
      android:maxLines="1"
      tools:text="@string/app_name"
      android:text="@{viewModel.email.errorMessage}"
      app:font="@{@string/font_lucida_console_regular}"
      app:layout_constraintLeft_toLeftOf="@+id/guideline_left"
      app:layout_constraintRight_toRightOf="@+id/guideline_right"
      app:layout_constraintTop_toBottomOf="@+id/edt_email"
      app:layout_constraintBottom_toTopOf="@+id/edt_password"/>

<EditText
      android:id="@+id/edt_password"
      android:layout_width="@dimen/_0sdp"
      android:layout_height="wrap_content"
      android:textSize="@dimen/_12ssp"
      android:background="@drawable/bg_login_edt"
      android:textColor="@color/login_btn_bg"
      android:textColorHint="@color/dialog_login_edt_hint"
      android:hint="@string/edt_hint_password"
      android:maxLines="1"
      android:padding="@dimen/_5sdp"
      android:inputType="textPassword"
      android:imeOptions="flagNoExtractUi"
      android:text="@={viewModel.password.value}"
      app:font="@{@string/font_lucida_console_regular}"
      app:layout_constraintLeft_toLeftOf="@+id/guideline_left"
      app:layout_constraintRight_toRightOf="@+id/guideline_right"
      app:layout_constraintTop_toBottomOf="@+id/txt_error_email"
      app:layout_constraintBottom_toTopOf="@+id/txt_error_password"/>

<TextView
      android:id="@+id/txt_error_password"
      android:layout_width="@dimen/_0sdp"
      android:layout_height="wrap_content"
      android:textSize="@dimen/_8ssp"
      android:paddingLeft="@dimen/_5sdp"
      android:paddingRight="@dimen/_5sdp"
      android:paddingBottom="@dimen/_5sdp"
      android:paddingTop="@dimen/_1sdp"
      android:textColor="@color/cancel_btn_bg"
      android:maxLines="1"
      tools:text="@string/app_name"
      android:text="@{viewModel.password.errorMessage}"
      app:font="@{@string/font_lucida_console_regular}"
      app:layout_constraintLeft_toLeftOf="@+id/guideline_left"
      app:layout_constraintRight_toRightOf="@+id/guideline_right"
      app:layout_constraintTop_toBottomOf="@+id/edt_password"
      app:layout_constraintBottom_toTopOf="@+id/txt_forgot_password"/>
```