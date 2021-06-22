Splash screen adalah hal yang dasar dan sederhana pada pembuatan aplikasi baik berupa image ataupun animasi. Namun banyak sekali komplain user terhadap runtime dari splashscreen yang lama, sebenarnya apa yang terjadi saat launch apps dan splash screen ini?

Kegunaan splash screen sendiri adalah sebagai tampilan pertama untuk menyapa user / pengguna, namun di belakang ternyata ada beberapa hal yang secara paralel dilakukan oleh sistem diantaranya : 
* Define user `Authentification` dan `Authorization` (mengenali user dan privilege yang dimilikinya)
* Basic security purpose, semisal `root check`, `emulator check`, `apps encryption`
* Subscribe / init beberapa service semisal `fcm`, `remote config`, `update apps validation`

# UI/UX Guideline
Di bawah ini adalah cheatsheets untuk design splashscreen sehingga splash kamu tetap bisa menarik user kamu
### Keep it simple, but interesting
Biasanya apps besar menggunakan splash screen seperti logo apps mereka dengan tampilan yang clean dan menarik. Terlalu banyak informasi di tampilan depan malah akan membuat user kamu berpikir jika aplikasimu terlalu rumit dan sulit digunakan. Untuk referensi kamu bisa lihat di bawah ini

<img src="https://miro.medium.com/max/2400/1*Ad08umGlLWzJz0CPG_Zx2g.png" alt="splashscreen" height="400"/>

### Keep it fast, as quickly as possible
Pada dasarnya jangan biarkan user menunggu terlalu lama untuk menikmati apps yang kamu punya, maka membuat splash screen lebih cepat lebih baik. Tetapi terlalu cepat juga tidak baik karena impact experience ke user kurang berdampak sehingga brand kamu kurang di notice, rata-rata dari apps yang adalah **2s hingga 3s**.

Jika kamu masih melakukan fetching ke api yang berat maka lebih baik kamu pindahkan saja ke scheme skeleton loading seperti berikut 

<img src="https://miro.medium.com/max/600/1*gzXsf-S8oQR0VWFSNkHhZg.gif" alt="splashscreen" height="400"/>

### Kurangi Anxiety user
Masih tetap harus menunggu lama pada splashscreen mungkin membuat user kamu stress out dan depressed cobalah menambahkan animasi pada icon untuk distract user kamu sehingga menunggu tidak terlihat membosankan.

<img src="https://s3.amazonaws.com/www-inside-design/uploads/2019/07/splash-screens-12-zocdoc.gif" alt="splashscreen" height="400"/>

# Implementation
Ada 4 method untuk implementasi splash screen yang biasa dilakukan diantaranya : 
* Using a Launcher Theme (The good)
* Using a Launcher Theme with a Dedicated Splash Activity (The okay)
* Using Timers (The bad)
* Using Smart Timers (The ugly)

Biasanya developer lebih memilih menggunakan method ke **2** karena ada beberapa hal yang biasanya akan dilakukan saat splashscreen ini muncul di belakang layar sehingga dedicated activity biasanya dipilih.

1. Tambahkan Launcher Theme dengan extend ke [Full Screen Activity Theme](https://github.com/dwiputrarf/codelabs/wiki/Basic-Question)
``` xml
    <style name="Theme.Codelabs.Fullscreen" parent="@style/Theme.AppCompat.Light.NoActionBar">
        <item name="android:windowNoTitle">true</item>
        <item name="android:windowActionBar">false</item>
        <item name="android:windowFullscreen">true</item>
        <item name="android:windowContentOverlay">@null</item>
    </style>

    <style name="Theme.Codelabs.Launcher" parent="Theme.Codelabs.Fullscreen">
    <item name="android:windowBackground">@color/lightSurface</item>
    </style>
```
2. Buat activity baru `SplashScreenActivity` dan ganti theme di `AndroidManifest.xml` ke `Theme.Codelabs.Launcher`
``` xml
        <activity
            android:name=".ui.SplashScreenActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@style/Theme.Codelabs.Launcher">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.LAUNCHER" />

            </intent-filter>
        </activity>
```
3. Customize layout di `activity_splash_screen.xml`
``` xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".ui.SplashScreenActivity">

    <de.hdodenhof.circleimageview.CircleImageView
        android:id="@+id/ic_app_logo"
        android:layout_width="@dimen/ic_72dp"
        android:layout_height="@dimen/ic_72dp"
        android:src="@mipmap/ic_launcher_round"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

Source : 
* https://www.invisionapp.com/inside-design/splash-screens/
* https://medium.com/android-news/the-complete-android-splash-screen-guide-c7db82bce565

