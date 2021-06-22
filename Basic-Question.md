# Menambahkan Fullscreen Activity
Fullscreen activity terkadang dibutuhkan untuk melakukan custom untuk keseluruhan UI pada xml dengan menghilangkan statusbar dan appbar yang menjadi default saat pengembangan. Biasanya hal ini ada pada login, home atau pada splashscreen, untuk melakukan ini bisa dengan menambahkan satu theme pada folder res di project kamu:

``` xml
    <style name="Theme.Codelabs.Fullscreen" parent="@style/Theme.AppCompat.Light.NoActionBar">
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowActionBar">false</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowContentOverlay">@null</item>
    </style>
```

Kemudian tinggal implement theme yang sudah dibuat tadi pada activity yang kamu inginkan di `AndroidManifest.xml`
``` xml
    <activity
        android:name=".ui.SplashScreenActivity"
        android:theme="@style/Theme.Codelabs.Fullscreen">
```