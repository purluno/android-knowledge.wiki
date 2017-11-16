# AlertDialog Style Application

```kotlin
val wrapped = ContextThemeWrapper(activity, R.style.custom_style)
val dialog = AlertDialog.Builder(wrapped)
    .setView(
        activity.layoutInflater.cloneInContext(wrapped)
            .inflate(R.layout.some_layout, null)
    )
    .create()
```

# Components

## NumberPicker

* android:textColorPrimary -- text color
* android:textColorSecondary -- divider color
* android:colorControlNormal -- divider color (API level >= 21)

## AlertDialog

* android:colorAccent
* android:textColorAlertDialogListItem -- list item text color
* android:colorControlNormal -- unchecked checkbox color

## DatePicker

* android:textColorSecondary -- day-of-week name color
