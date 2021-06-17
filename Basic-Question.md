# Add Fullscreen Activity
Add a theme on your project:
```
    <style name="Theme.Codelabs.Fullscreen" parent="@style/Theme.AppCompat.Light.NoActionBar">
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowActionBar">false</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowContentOverlay">@null</item>
    </style>
```
and then use it on your activity theme in `AndroidManifest.xml`
```
    <activity
        android:name=".ui.SplashScreenActivity"
        android:theme="@style/Theme.Codelabs.Fullscreen">
```