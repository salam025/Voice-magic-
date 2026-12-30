# Voice Magic: پوری ایپ کا کوڈ

یہ ڈاکومنٹ ایک ایک فائل کر کے بنتا ہے۔ ہر فائل کا نام اس کے اوپر لکھا ہے۔ گٹ ہب میں Add file پھر Create new file دباؤ، وہی نام لکھو، کوڈ پیسٹ کرو، اور Commit کرو۔ نام میں سلیش لکھو گے تو فولڈر خود بن جائے گا۔

ایپ کا نام Voice Magic ہے۔ جگانے کے الفاظ: ہے موبائل، ہیلو موبائل، اوکے موبائل۔ بند کرنے کے لیے: بائے موبائل۔

## حصہ ایک: ڈھانچہ

### فائل: settings.gradle

```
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
rootProject.name = "VoiceMagic"
include ':app'
```

### فائل: build.gradle

```
plugins {
    id 'com.android.application' version '8.5.2' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
}
```

### فائل: gradle.properties

```
android.useAndroidX=true
org.gradle.jvmargs=-Xmx2048m
```

### فائل: app/build.gradle

```
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.voicemagic.app'
    compileSdk 34

    defaultConfig {
        applicationId "com.voicemagic.app"
        minSdk 26
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.13.1'
    implementation 'androidx.appcompat:appcompat:1.7.0'
}
```

### فائل: app/src/main/AndroidManifest.xml

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.READ_CALL_LOG" />
    <uses-permission android:name="android.permission.ANSWER_PHONE_CALLS" />
    <uses-permission android:name="android.permission.CALL_PHONE" />
    <uses-permission android:name="android.permission.RECEIVE_SMS" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
    <uses-permission android:name="android.permission.ACCESS_NOTIFICATION_POLICY" />
    <uses-permission android:name="android.permission.CAMERA" />

    <application
        android:label="Voice Magic"
        android:icon="@android:drawable/ic_btn_speak_now"
        android:theme="@style/Theme.AppCompat.Light.DarkActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".VoiceService"
            android:exported="false"
            android:foregroundServiceType="microphone" />

        <receiver
            android:name=".CallReceiver"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.PHONE_STATE" />
            </intent-filter>
        </receiver>

        <receiver
            android:name=".SmsReceiver"
            android:exported="true"
            android:permission="android.permission.BROADCAST_SMS">
            <intent-filter>
                <action android:name="android.provider.Telephony.SMS_RECEIVED" />
            </intent-filter>
        </receiver>
    </application>
</manifest>
```

### فائل: .github/workflows/build.yml

یہ گٹ ہب کو بتاتی ہے کہ ایپ خود بنا کر اے پی کے دے۔ اس کے بعد گٹ ہب کے Actions ٹیب میں جا کر بنی ہوئی فائل ڈاؤن لوڈ ہو جائے گی۔

```
name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.7
      - run: gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: VoiceMagic-apk
          path: app/build/outputs/apk/debug/*.apk
```

## Part 2: Kotlin files

These go in the folder app/src/main/java/com/voicemagic/app/ so each file name starts with that path.

### File: app/src/main/java/com/voicemagic/app/State.kt

```
package com.voicemagic.app

import android.content.Context
import android.net.Uri
import android.provider.ContactsContract

object State {
    var lastCaller: String? = null
    var lastSms: String? = null

    fun lookupName(c: Context, num: String?): String {
        if (num.isNullOrEmpty()) return "نامعلوم نمبر"
        try {
            val uri = Uri.withAppendedPath(
                ContactsContract.PhoneLookup.CONTENT_FILTER_URI, Uri.encode(num)
            )
            c.contentResolver.query(
                uri, arrayOf(ContactsContract.PhoneLookup.DISPLAY_NAME), null, null, null
            )?.use { if (it.moveToFirst()) return it.getString(0) }
        } catch (e: Exception) {
        }
        return num
    }
}
```

### File: app/src/main/java/com/voicemagic/app/CallReceiver.kt

```
package com.voicemagic.app

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.telephony.TelephonyManager

class CallReceiver : BroadcastReceiver() {
    override fun onReceive(c: Context, i: Intent) {
        if (i.action != TelephonyManager.ACTION_PHONE_STATE_CHANGED) return
        val st = i.getStringExtra(TelephonyManager.EXTRA_STATE)
        if (st == TelephonyManager.EXTRA_STATE_RINGING) {
            val num = i.getStringExtra(TelephonyManager.EXTRA_INCOMING_NUMBER)
            if (num != null) State.lastCaller = State.lookupName(c, num)
        }
    }
}
```

### File: app/src/main/java/com/voicemagic/app/SmsReceiver.kt

```
package com.voicemagic.app

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.provider.Telephony

class SmsReceiver : BroadcastReceiver() {
    override fun onReceive(c: Context, i: Intent) {
        val msgs = Telephony.Sms.Intents.getMessagesFromIntent(i) ?: return
        val first = msgs.firstOrNull() ?: return
        val who = State.lookupName(c, first.originatingAddress)
        val body = msgs.joinToString("") { it.messageBody ?: "" }
        State.lastSms = "$who نے لکھا: $body"
    }
}
```

### File: app/src/main/java/com/voicemagic/app/MainActivity.kt

```
package com.voicemagic.app

import android.Manifest
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.provider.Settings
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(48, 48, 48, 48)
        }
        val info = TextView(this).apply {
            text = "Voice Magic\nWake: hey mobile\nStop: bye mobile"
            textSize = 20f
        }
        val perms = Button(this).apply {
            text = "1. Give permissions"
            setOnClickListener { askPermissions() }
        }
        val dnd = Button(this).apply {
            text = "2. Allow silent mode"
            setOnClickListener {
                startActivity(Intent(Settings.ACTION_NOTIFICATION_POLICY_ACCESS_SETTINGS))
            }
        }
        val start = Button(this).apply {
            text = "3. Start"
            setOnClickListener {
                ContextCompat.startForegroundService(
                    this@MainActivity, Intent(this@MainActivity, VoiceService::class.java)
                )
            }
        }
        val stop = Button(this).apply {
            text = "Stop"
            setOnClickListener {
                stopService(Intent(this@MainActivity, VoiceService::class.java))
            }
        }
        layout.addView(info)
        layout.addView(perms)
        layout.addView(dnd)
        layout.addView(start)
        layout.addView(stop)
        setContentView(layout)
    }

    private fun askPermissions() {
        val list = mutableListOf(
            Manifest.permission.RECORD_AUDIO,
            Manifest.permission.READ_PHONE_STATE,
            Manifest.permission.READ_CALL_LOG,
            Manifest.permission.ANSWER_PHONE_CALLS,
            Manifest.permission.CALL_PHONE,
            Manifest.permission.RECEIVE_SMS,
            Manifest.permission.READ_CONTACTS
        )
        if (Build.VERSION.SDK_INT >= 33) list.add(Manifest.permission.POST_NOTIFICATIONS)
        ActivityCompat.requestPermissions(this, list.toTypedArray(), 1)
    }
}
```

## Part 3: the brain (VoiceService)

This is the last file. Same folder as part 2.

### File: app/src/main/java/com/voicemagic/app/VoiceService.kt

```
package com.voicemagic.app

import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.hardware.camera2.CameraCharacteristics
import android.hardware.camera2.CameraManager
import android.media.AudioManager
import android.os.Build
import android.os.Bundle
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import android.provider.Settings
import android.speech.RecognitionListener
import android.speech.RecognizerIntent
import android.speech.SpeechRecognizer
import android.speech.tts.TextToSpeech
import android.speech.tts.UtteranceProgressListener
import android.telecom.TelecomManager
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

class VoiceService : Service(), TextToSpeech.OnInitListener {

    private val ABOUT = "میں وائس میجک ہوں۔ مجھے عبدالسلام بلوچ نے بنایا ہے، " +
        "جو اللہ دتا کے بیٹے ہیں اور پاکستان کے مشہور علاقے ڈھکی میں رہتے ہیں۔ " +
        "ڈھکی کھجوروں کے لیے مشہور ہے۔ وہ مسلمان ہیں، اور میں ایک اللہ کو ماننے والی ایپ ہوں۔"

    private val WAKE = listOf(
        "ہے موبائل", "ہیلو موبائل", "اوکے موبائل",
        "hey mobile", "hello mobile", "ok mobile", "hi mobile"
    )
    private val BYE = listOf("بائے موبائل", "bye mobile", "by mobile")

    private lateinit var tts: TextToSpeech
    private var recognizer: SpeechRecognizer? = null
    private val handler = Handler(Looper.getMainLooper())
    private var active = false
    private var speaking = false

    override fun onBind(i: Intent?): IBinder? = null

    override fun onCreate() {
        super.onCreate()
        val nm = getSystemService(NotificationManager::class.java)
        nm.createNotificationChannel(
            NotificationChannel("vm", "Voice Magic", NotificationManager.IMPORTANCE_LOW)
        )
        val n = Notification.Builder(this, "vm")
            .setContentTitle("Voice Magic")
            .setContentText("Listening: hey mobile")
            .setSmallIcon(android.R.drawable.ic_btn_speak_now)
            .build()
        if (Build.VERSION.SDK_INT >= 29) {
            startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_MICROPHONE)
        } else {
            startForeground(1, n)
        }
        tts = TextToSpeech(this, this)
    }

    override fun onInit(status: Int) {
        val r = tts.setLanguage(Locale("ur", "PK"))
        if (r == TextToSpeech.LANG_MISSING_DATA || r == TextToSpeech.LANG_NOT_SUPPORTED) {
            tts.setLanguage(Locale.ENGLISH)
        }
        tts.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
            override fun onStart(id: String?) {}
            override fun onDone(id: String?) {
                handler.post { speaking = false; listen() }
            }
            override fun onError(id: String?) {
                handler.post { speaking = false; listen() }
            }
        })
        handler.post { listen() }
    }

    private fun say(text: String) {
        speaking = true
        recognizer?.destroy()
        recognizer = null
        tts.speak(text, TextToSpeech.QUEUE_FLUSH, null, "vm")
    }

    private fun listen() {
        if (speaking) return
        if (!SpeechRecognizer.isRecognitionAvailable(this)) return
        recognizer?.destroy()
        recognizer = SpeechRecognizer.createSpeechRecognizer(this)
        recognizer?.setRecognitionListener(object : RecognitionListener {
            override fun onResults(b: Bundle?) {
                val t = b?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)?.firstOrNull()
                if (t != null) handle(t)
                handler.postDelayed({ listen() }, 300)
            }
            override fun onError(error: Int) {
                handler.postDelayed({ listen() }, 800)
            }
            override fun onReadyForSpeech(p: Bundle?) {}
            override fun onBeginningOfSpeech() {}
            override fun onRmsChanged(v: Float) {}
            override fun onBufferReceived(b: ByteArray?) {}
            override fun onEndOfSpeech() {}
            override fun onPartialResults(b: Bundle?) {}
            override fun onEvent(t: Int, b: Bundle?) {}
        })
        val i = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
            putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
            putExtra(RecognizerIntent.EXTRA_LANGUAGE, "ur-PK")
            putExtra(RecognizerIntent.EXTRA_PREFER_OFFLINE, true)
        }
        recognizer?.startListening(i)
    }

    private fun handle(text: String) {
        val t = text.lowercase().trim()
        if (!active) {
            if (WAKE.any { t.contains(it) }) {
                active = true
                say("جی، میں سن رہا ہوں")
            }
            return
        }
        if (BYE.any { t.contains(it) }) {
            active = false
            say("اللہ حافظ")
            return
        }
        say(runCommand(t))
    }

    private fun has(t: String, vararg w: String) = w.any { t.contains(it) }

    private fun runCommand(t: String): String {
        return when {
            has(t, "ٹارچ بند", "torch off", "flashlight off") -> { torch(false); "ٹارچ بند کر دی" }
            has(t, "ٹارچ", "torch", "flashlight") -> { torch(true); "ٹارچ آن کر دی" }
            has(t, "وائی فائی", "وائے فائی", "wifi", "wi-fi") ->
                openSettings(Settings.Panel.ACTION_WIFI, "وائی فائی کا پینل کھول دیا ہے")
            has(t, "ڈیٹا", "data", "انٹرنیٹ") ->
                openSettings(Settings.Panel.ACTION_INTERNET_CONNECTIVITY, "ڈیٹا کا پینل کھول دیا ہے")
            has(t, "لوکیشن", "location") ->
                openSettings(Settings.ACTION_LOCATION_SOURCE_SETTINGS, "لوکیشن کی سیٹنگ کھول دی ہے")
            has(t, "کون") && has(t, "کال") ->
                State.lastCaller?.let { "$it کی کال ہے" } ?: "مجھے کوئی کال نہیں ملی"
            has(t, "کال کاٹ", "کال کٹ", "reject") -> endCall()
            has(t, "کال اٹھا", "کال ریسیو", "answer") -> answerCall()
            has(t, "سائلنٹ", "silent") -> silent()
            has(t, "میسج", "sms") -> State.lastSms ?: "کوئی نیا میسج نہیں ہے"
            has(t, "ٹائم", "وقت", "time") ->
                "اس وقت " + SimpleDateFormat("h:mm a", Locale.ENGLISH).format(Date()) + " ہوئے ہیں"
            has(t, "کس نے بنایا", "کس نے بنائی", "who made you", "who created", "تمہارا تعارف", "تم کون") -> ABOUT
            has(t, "سلام") -> "وعلیکم السلام"
            has(t, "کیا حال", "کیسے ہو") -> "میں بالکل ٹھیک ہوں، آپ سنائیں"
            else -> "یہ کام ابھی مجھے آف لائن نہیں آتا"
        }
    }

    private fun torch(on: Boolean) {
        try {
            val cm = getSystemService(Context.CAMERA_SERVICE) as CameraManager
            val id = cm.cameraIdList.firstOrNull {
                cm.getCameraCharacteristics(it).get(CameraCharacteristics.FLASH_INFO_AVAILABLE) == true
            }
            if (id != null) cm.setTorchMode(id, on)
        } catch (e: Exception) {
        }
    }

    private fun openSettings(action: String, ok: String): String {
        return try {
            val i = Intent(action).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            startActivity(i)
            ok
        } catch (e: Exception) {
            "یہ سیٹنگ میں نہیں کھول سکا"
        }
    }

    private fun endCall(): String {
        return try {
            val tm = getSystemService(Context.TELECOM_SERVICE) as TelecomManager
            if (Build.VERSION.SDK_INT >= 28 && tm.endCall()) "کال کاٹ دی" else "کال نہیں کٹ سکی"
        } catch (e: Exception) {
            "کال کاٹنے کی اجازت نہیں ملی"
        }
    }

    private fun answerCall(): String {
        return try {
            val tm = getSystemService(Context.TELECOM_SERVICE) as TelecomManager
            tm.acceptRingingCall()
            "کال اٹھا لی"
        } catch (e: Exception) {
            "کال اٹھانے کی اجازت نہیں ملی"
        }
    }

    private fun silent(): String {
        val nm = getSystemService(NotificationManager::class.java)
        if (!nm.isNotificationPolicyAccessGranted) {
            return "پہلے ایپ میں سائلنٹ کی اجازت دو"
        }
        val am = getSystemService(Context.AUDIO_SERVICE) as AudioManager
        am.ringerMode = AudioManager.RINGER_MODE_SILENT
        return "فون سائلنٹ کر دیا"
    }

    override fun onDestroy() {
        recognizer?.destroy()
        tts.shutdown()
        super.onDestroy()
    }
}
```

### Not in this version yet

- Alarm setting by voice
- Online chat answers (needs an API key)
- Panels for Wi-Fi and data open a settings sheet. Android does not let apps flip them silently.
