নিচে WebView অ্যাপের সব ফাইল দিলাম। ধরে নিচ্ছি আপনার চ্যাট সার্ভারের লিংক হলো `https://adda-chat.onrender.com` — নিজের লিংক বসিয়ে নেবেন।

---

## 📁 প্রজেক্ট স্ট্রাকচার

```
AddaChat/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
└── app/
 ├── build.gradle.kts
 ├── proguard-rules.pro
 └── src/main/
 ├── AndroidManifest.xml
 ├── java/com/example/addachat/MainActivity.kt
 └── res/
 ├── layout/activity_main.xml
 ├── values/strings.xml
 ├── values/themes.xml
 ├── values/colors.xml
 └── xml/network_security_config.xml
```

---

## 1️⃣ `settings.gradle.kts` (প্রজেক্ট রুট)

```kotlin
pluginManagement {
 repositories {
 google()
 mavenCentral()
 gradlePluginPortal()
 }
}
dependencyResolutionManagement {
 repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
 repositories {
 google()
 mavenCentral()
 }
}

rootProject.name = "AddaChat"
include(":app")
```

---

## 2️⃣ `build.gradle.kts` (প্রজেক্ট রুট)

```kotlin
plugins {
 id("com.android.application") version "8.5.2" apply false
 id("org.jetbrains.kotlin.android") version "1.9.24" apply false
}
```

---

## 3️⃣ `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

---

## 4️⃣ `app/build.gradle.kts`

```kotlin
plugins {
 id("com.android.application")
 id("org.jetbrains.kotlin.android")
}

android {
 namespace = "com.example.addachat"
 compileSdk = 34

 defaultConfig {
 applicationId = "com.example.addachat"
 minSdk = 24
 targetSdk = 34
 versionCode = 1
 versionName = "1.0"
 }

 buildTypes {
 release {
 isMinifyEnabled = false
 proguardFiles(
 getDefaultProguardFile("proguard-android-optimize.txt"),
 "proguard-rules.pro"
 )
 }
 }

 compileOptions {
 sourceCompatibility = JavaVersion.VERSION_17
 targetCompatibility = JavaVersion.VERSION_17
 }
 kotlinOptions {
 jvmTarget = "17"
 }
}

dependencies {
 implementation("androidx.core:core-ktx:1.13.1")
 implementation("androidx.appcompat:appcompat:1.7.0")
 implementation("androidx.webkit:webkit:1.11.0")
 implementation("com.google.android.material:material:1.12.0")
}
```

---

## 5️⃣ `app/proguard-rules.pro`

```proguard
# ডিফল্ট খালি রাখা হয়েছে
```

---

## 6️⃣ `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

 <uses-permission android:name="android.permission.INTERNET" />
 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

 <application
 android:allowBackup="true"
 android:icon="@mipmap/ic_launcher"
 android:label="@string/app_name"
 android:networkSecurityConfig="@xml/network_security_config"
 android:supportsRtl="true"
 android:theme="@style/Theme.AddaChat">

 <activity
 android:name=".MainActivity"
 android:exported="true"
 android:configChanges="orientation|screenSize|keyboardHidden"
 android:windowSoftInputMode="adjustResize">
 <intent-filter>
 <action android:name="android.intent.action.MAIN" />
 <category android:name="android.intent.category.LAUNCHER" />
 </intent-filter>
 </activity>
 </application>
</manifest>
```

---

## 7️⃣ `app/src/main/java/com/example/addachat/MainActivity.kt`

```kotlin
package com.example.addachat

import android.annotation.SuppressLint
import android.graphics.Bitmap
import android.os.Bundle
import android.view.View
import android.webkit.WebResourceRequest
import android.webkit.WebView
import android.webkit.WebViewClient
import androidx.activity.OnBackPressedCallback
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

 // 👇 এখানে আপনার ডিপ্লয় করা চ্যাট সার্ভারের লিংক বসান
 private val chatUrl = "https://adda-chat.onrender.com"

 private lateinit var webView: WebView

 @SuppressLint("SetJavaScriptEnabled")
 override fun onCreate(savedInstanceState: Bundle?) {
 super.onCreate(savedInstanceState)
 setContentView(R.layout.activity_main)

 webView = findViewById(R.id.webView)

 webView.settings.apply {
 javaScriptEnabled = true
 domStorageEnabled = true          // localStorage / sessionStorage
 databaseEnabled = true
 loadWithOverviewMode = true
 useWideViewPort = true
 builtInZoomControls = false
 displayZoomControls = false
 mediaPlaybackRequiresUserGesture = false
 }

 webView.webViewClient = object : WebViewClient() {
 override fun shouldOverrideUrlLoading(
 view: WebView?,
 request: WebResourceRequest?
 ): Boolean {
 // সব লিংক অ্যাপের ভেতরেই খুলবে
 return false
 }

 override fun onPageStarted(view: WebView?, url: String?, favicon: Bitmap?) {
 super.onPageStarted(view, url, favicon)
 }
 }

 webView.loadUrl(chatUrl)

 // ব্যাক বাটনে আগের পেজে ফেরা, না থাকলে অ্যাপ বন্ধ
 onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
 override fun handleOnBackPressed() {
 if (webView.canGoBack()) {
 webView.goBack()
 } else {
 isEnabled = false
 onBackPressedDispatcher.onBackPressed()
 }
 }
 })
 }

 override fun onDestroy() {
 webView.destroy()
 super.onDestroy()
 }
}
```

---

## 8️⃣ `app/src/main/res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
 android:layout_width="match_parent"
 android:layout_height="match_parent"
 android:background="#0f1117">

 <WebView
 android:id="@+id/webView"
 android:layout_width="match_parent"
 android:layout_height="match_parent" />

</FrameLayout>
```

---

## 9️⃣ `app/src/main/res/values/strings.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
 <string name="app_name">আড্ডা ঘর</string>
</resources>
```

---

## 🔟 `app/src/main/res/values/colors.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
 <color name="bg_dark">#0F1117</color>
 <color name="blue_primary">#2563EB</color>
</resources>
```

---

## 1️⃣1️⃣ `app/src/main/res/values/themes.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools">
 <style name="Theme.AddaChat" parent="Theme.MaterialComponents.DayNight.NoActionBar">
 <item name="colorPrimary">@color/blue_primary</item>
 <item name="android:statusBarColor">@color/bg_dark</item>
 <item name="android:navigationBarColor">@color/bg_dark</item>
 <item name="android:windowBackground">@color/bg_dark</item>
 </style>
</resources>
```

---

## 1️⃣2️⃣ `app/src/main/res/xml/network_security_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
 <!-- শুধু ডেভেলপমেন্টে লোকাল HTTP টেস্টের জন্য -->
 <domain-config cleartextTrafficPermitted="true">
 <domain includeSubdomains="true">10.0.2.2</domain>
 <domain includeSubdomains="true">localhost</domain>
 </domain-config>
</network-security-config>
```

---

## 🚀 Android Studio-তে চালানোর ধাপ

1. **Android Studio** → **New Project** → **Empty Views Activity** (Kotlin) → নাম `AddaChat`, package `com.example.addachat`।
2. প্রজেক্ট তৈরি হলে উপরের ফাইলগুলোর কোড কপি করে নিজ নিজ ফাইলে বসান (একই নামে ফাইল থাকলে ওভাররাইট করুন)।
3. `MainActivity.kt`-এ `chatUrl`-এ আপনার আসল সার্ভার লিংক বসান।
4. **Sync Now** → উপরে ডানে ▶ (Run) চেপে ফোন/এমুলেটরে চালান।
5. APK বানাতে: **Build → Build Bundle(s)/APK(s) → Build APK(s)**। ফাইল পাবেন `app/build/outputs/apk/debug/` ফোল্ডারে।

---

⚠️ দুটো জিনিস মাথায় রাখুন:

- **`https://` লিংক ব্যবহার করুন।** Render/Railway ফ্রি টিয়ারে HTTPS দেয়, তাই `network_security_config`-এ কিছু যোগ করার দরকার নেই। শুধু লোকাল টেস্টে `http://10.0.2.2:3000` (এমুলেটর থেকে আপনার পিসির localhost) ব্যবহার করলে উপরের কনফিগ দরকার।
- **Render-এর ফ্রি টিয়ার ১৫ মিনিট নিষ্ক্রিয় থাকলে ঘুমিয়ে পড়ে** — প্রথম ওপেনে ৩০-৫০ সেকেন্ড লোড হতে পারে। এটা সার্ভারের সীমাবদ্ধতা, অ্যাপের সমস্যা নয়।

লিংকটা বসিয়ে চালানোর পর কোনো এরর এলে মেসেজটা দিলে ঠিক করে দেব।
