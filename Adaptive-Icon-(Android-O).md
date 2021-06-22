Android O memperkenalkan format assets baru untuk icon apps. Menghapuskan kemungkinan apps memiliki berbagai macam bentuk yang beragam jika setiap apps dapat melakukan custom terhadap `ic_launcher` nya masing-masing. Untuk membuat tampilan yang lebih seragam adalah tujuan utama dibuatnya adaptive icon.

Sebenarnya pada Android 7.1 sudah diperkenalkan `roundIcon` namun ini hanya dapat mensupport bentuk bulat saja sehingga kurang menarik untuk pasaran dan membatasi kreatifitas apps dalam menentukan designnya, sampai akhirnya adaptive icon diperkenalkan.

<img src="https://developer.android.com/guide/practices/ui_guidelines/images/NB_Icon_Mask_Shapes_Ext_01.gif" alt="adaptive icon" height="200"/>
<img src="https://developer.android.com/guide/practices/ui_guidelines/images/NB_Icon_Mask_Shapes_Ext_02.gif" alt="adaptive icon" height="200"/>

# Design Fundamental
<img src="https://developer.android.com/guide/practices/ui_guidelines/images/NB_Icon_Layers_3D_03_ext.gif" alt="adaptive icon" height="200"/>

ilustrasi di atas menunjukan bagaimana cara sistem melakukan masking untuk memperoleh bentuk bentuk yang menarik untuk user apps. namun bagaimana cara sistem dapat melakukan perubahan bentuk pada iconnya dalam adpative icon? Hal ini dapat dijelaskan melalui ilustrasi dibawah ini

<img src="https://miro.medium.com/max/875/1*Ux68LkeiKsCYTldLWaaHCQ.png" alt="adaptive icon" height="200"/>

Icon dibagi menjadi dua bagian yaitu background dan foreground dimana nantinya akan ada layer dalam sistem android kita yang akan melakukan masking terhadap icon kita tersebut. Oleh karena itu, untuk dapat melakukan masking dengan berbagai macam bentuk icon seperti terlihat di atas ini maka ada beberapa cheatsheets yang perlu kamu penuhi terlebih dahulu sebagai dasar pembuatan icon sebagai berikut :  
1. Size foreground dan background harus sama yaitu 108x108 dp
2. Size masking maksimum adalah 72 dp sehingga icon harus ada dalam radius masking
3. Dikarenakan handling masking tiap device berbeda-beda tiap manufaktur maka diambil 66 dp untuk safe zone icon

<img src="https://miro.medium.com/max/405/1*d3ieGM2uVdKjrlF9y-G-0w.png" alt="adaptive icon" height="200"/>

Jika kamu tertarik untuk membuat design sendiri kamu bisa pakai template adobe xd [ini](https://github.com/faizmalkani/adaptive-icon-template-xd) dan jika sudah dibuat dapat langsung dicoba [di sini](https://www.adaptiveicon.com/).

# Membuat adaptive icon di XML
Untuk menambahkan adaptive icon kamu harus define `icon` menggunakan `drawable resource` untuk Apps compatibility dengan OS dibawah Oreo dan `roundIcon` ditambahkan hanya jika kamu memiliki design khusus untuk masking circular/bulat pada `AndroidManifest.xml`.

``` xml
<application
    …
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    …>
</application>
```

Selanjutnya tambahkan resource baru untuk Android O (API level 26) pada `res/mipmap-anydpi-v26/ic_launcher.xml` di dalam file tersebut nantinya akan didefine foreground dan background dari adaptive icon yang akan kita gunakan.

``` xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@drawable/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>
```
source :
* https://medium.com/google-design/designing-adaptive-icons-515af294c783
* https://developer.android.com/guide/practices/ui_guidelines/icon_design_adaptive?hl=en
