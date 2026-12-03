name: Build Volume APK

on:
  workflow_dispatch:
  push:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Generate the Android project
        run: |
          mkdir -p app
          cat > app/build.gradle.kts <<'VOLEOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }

          android {
              namespace = "com.example.volumefloat"
              compileSdk = 34

              defaultConfig {
                  applicationId = "com.example.volumefloat"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0"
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
              implementation("androidx.appcompat:appcompat:1.6.1")
          }
          VOLEOF
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'VOLEOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

              <application
                  android:allowBackup="true"
                  android:icon="@mipmap/ic_launcher"
                  android:roundIcon="@mipmap/ic_launcher"
                  android:label="@string/app_name"
                  android:theme="@style/Theme.Volume">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".FloatingService"
                      android:exported="false"
                      android:foregroundServiceType="specialUse">
                      <property
                          android:name="android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE"
                          android:value="floating volume control overlay" />
                  </service>

              </application>
          </manifest>
          VOLEOF
          mkdir -p app/src/main/java/com/example/volumefloat
          cat > app/src/main/java/com/example/volumefloat/FloatingService.kt <<'VOLEOF'
          package com.example.volumefloat

          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.app.Service
          import android.content.Intent
          import android.content.pm.ServiceInfo
          import android.graphics.Color
          import android.graphics.PixelFormat
          import android.graphics.drawable.GradientDrawable
          import android.media.AudioManager
          import android.os.Build
          import android.os.Handler
          import android.os.IBinder
          import android.os.Looper
          import android.view.Gravity
          import android.view.MotionEvent
          import android.view.View
          import android.view.WindowManager
          import android.view.animation.OvershootInterpolator
          import android.widget.LinearLayout
          import android.widget.TextView
          import kotlin.math.abs

          class FloatingService : Service() {

              private lateinit var wm: WindowManager
              private lateinit var audio: AudioManager
              private lateinit var root: LinearLayout
              private lateinit var params: WindowManager.LayoutParams
              private lateinit var bubble: TextView
              private lateinit var panel: LinearLayout
              private lateinit var levelText: TextView
              private lateinit var streamBtn: TextView

              private val handler = Handler(Looper.getMainLooper())
              private val autoCollapse = Runnable { collapse() }
              private var expanded = false
              private var stream = AudioManager.STREAM_MUSIC

              private fun dp(v: Int) = (v * resources.displayMetrics.density).toInt()

              override fun onBind(intent: Intent?): IBinder? = null

              override fun onCreate() {
                  super.onCreate()
                  audio = getSystemService(AUDIO_SERVICE) as AudioManager
                  wm = getSystemService(WINDOW_SERVICE) as WindowManager
                  startAsForeground()
                  buildUi()
              }

              override fun onStartCommand(intent: Intent?, flags: Int, startId: Int) = START_STICKY

              override fun onDestroy() {
                  handler.removeCallbacksAndMessages(null)
                  if (::root.isInitialized) wm.removeView(root)
                  super.onDestroy()
              }

              private fun startAsForeground() {
                  val channelId = "volume_float"
                  val nm = getSystemService(NOTIFICATION_SERVICE) as NotificationManager
                  nm.createNotificationChannel(
                      NotificationChannel(channelId, "Floating volume", NotificationManager.IMPORTANCE_MIN)
                  )
                  val n = Notification.Builder(this, channelId)
                      .setContentTitle("Floating volume is on")
                      .setSmallIcon(android.R.drawable.ic_lock_silent_mode_off)
                      .build()
                  if (Build.VERSION.SDK_INT >= 34) {
                      startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_SPECIAL_USE)
                  } else {
                      startForeground(1, n)
                  }
              }

              private fun circle(color: Int) = GradientDrawable().apply {
                  shape = GradientDrawable.OVAL
                  setColor(color)
              }

              private fun roundBtn(label: String, onClick: () -> Unit) = TextView(this).apply {
                  text = label
                  textSize = 22f
                  setTextColor(Color.WHITE)
                  gravity = Gravity.CENTER
                  background = circle(Color.argb(60, 255, 255, 255))
                  layoutParams = LinearLayout.LayoutParams(dp(40), dp(40))
                  setOnClickListener {
                      animate().scaleX(0.75f).scaleY(0.75f).setDuration(80).withEndAction {
                          animate().scaleX(1f).scaleY(1f).setDuration(220)
                              .setInterpolator(OvershootInterpolator(3f)).start()
                      }.start()
                      onClick()
                      scheduleCollapse()
                  }
              }

              private fun buildUi() {
                  // Tiny transparent floating icon
                  bubble = TextView(this).apply {
                      text = "🔊"
                      textSize = 13f
                      gravity = Gravity.CENTER
                      background = circle(Color.argb(90, 20, 20, 30))
                      alpha = 0.45f
                      layoutParams = LinearLayout.LayoutParams(dp(32), dp(32))
                  }

                  // Expanding control pill
                  streamBtn = TextView(this).apply {
                      text = "🎵"
                      textSize = 16f
                      gravity = Gravity.CENTER
                      setPadding(dp(6), 0, dp(6), 0)
                      setOnClickListener {
                          stream = if (stream == AudioManager.STREAM_MUSIC)
                              AudioManager.STREAM_RING else AudioManager.STREAM_MUSIC
                          text = if (stream == AudioManager.STREAM_MUSIC) "🎵" else "🔔"
                          updateLevel()
                          scheduleCollapse()
                      }
                  }
                  levelText = TextView(this).apply {
                      textSize = 14f
                      setTextColor(Color.WHITE)
                      gravity = Gravity.CENTER
                      minWidth = dp(44)
                  }
                  panel = LinearLayout(this).apply {
                      orientation = LinearLayout.HORIZONTAL
                      gravity = Gravity.CENTER_VERTICAL
                      setPadding(dp(8), dp(6), dp(8), dp(6))
                      background = GradientDrawable().apply {
                          cornerRadius = dp(28).toFloat()
                          setColor(Color.argb(215, 22, 24, 36))
                      }
                      addView(streamBtn)
                      addView(roundBtn("−") { change(AudioManager.ADJUST_LOWER) })
                      addView(levelText)
                      addView(roundBtn("+") { change(AudioManager.ADJUST_RAISE) })
                      visibility = View.GONE
                  }

                  root = LinearLayout(this).apply {
                      orientation = LinearLayout.HORIZONTAL
                      gravity = Gravity.CENTER_VERTICAL
                      addView(bubble)
                      addView(panel, LinearLayout.LayoutParams(
                          LinearLayout.LayoutParams.WRAP_CONTENT,
                          LinearLayout.LayoutParams.WRAP_CONTENT
                      ).apply { marginStart = dp(6) })
                  }

                  params = WindowManager.LayoutParams(
                      WindowManager.LayoutParams.WRAP_CONTENT,
                      WindowManager.LayoutParams.WRAP_CONTENT,
                      WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
                      WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
                      PixelFormat.TRANSLUCENT
                  ).apply {
                      gravity = Gravity.TOP or Gravity.START
                      x = 0
                      y = dp(200)
                  }

                  bubble.setOnTouchListener(object : View.OnTouchListener {
                      var startX = 0; var startY = 0
                      var touchX = 0f; var touchY = 0f
                      var moved = false

                      override fun onTouch(v: View, e: MotionEvent): Boolean {
                          when (e.action) {
                              MotionEvent.ACTION_DOWN -> {
                                  startX = params.x; startY = params.y
                                  touchX = e.rawX; touchY = e.rawY
                                  moved = false
                                  v.animate().scaleX(0.8f).scaleY(0.8f).alpha(1f).setDuration(100).start()
                              }
                              MotionEvent.ACTION_MOVE -> {
                                  val dx = (e.rawX - touchX).toInt()
                                  val dy = (e.rawY - touchY).toInt()
                                  if (abs(dx) > dp(6) || abs(dy) > dp(6)) moved = true
                                  if (moved) {
                                      params.x = startX + dx
                                      params.y = startY + dy
                                      wm.updateViewLayout(root, params)
                                  }
                              }
                              MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
                                  v.animate().scaleX(1f).scaleY(1f)
                                      .alpha(if (expanded) 1f else 0.45f)
                                      .setDuration(200).setInterpolator(OvershootInterpolator(3f)).start()
                                  if (e.action == MotionEvent.ACTION_UP && !moved) toggle()
                              }
                          }
                          return true
                      }
                  })

                  updateLevel()
                  wm.addView(root, params)
              }

              private fun toggle() = if (expanded) collapse() else expand()

              private fun expand() {
                  expanded = true
                  updateLevel()
                  panel.visibility = View.VISIBLE
                  panel.pivotX = 0f
                  panel.pivotY = panel.height / 2f
                  panel.scaleX = 0.2f; panel.scaleY = 0.6f; panel.alpha = 0f
                  panel.animate().scaleX(1f).scaleY(1f).alpha(1f)
                      .setDuration(350).setInterpolator(OvershootInterpolator(1.6f)).start()
                  bubble.animate().rotationBy(360f).alpha(1f).setDuration(450).start()
                  scheduleCollapse()
              }

              private fun collapse() {
                  if (!expanded) return
                  expanded = false
                  handler.removeCallbacks(autoCollapse)
                  panel.animate().scaleX(0.2f).scaleY(0.6f).alpha(0f).setDuration(200)
                      .withEndAction { panel.visibility = View.GONE }.start()
                  bubble.animate().alpha(0.45f).setDuration(300).start()
              }

              private fun scheduleCollapse() {
                  handler.removeCallbacks(autoCollapse)
                  handler.postDelayed(autoCollapse, 4000)
              }

              private fun change(direction: Int) {
                  try {
                      audio.adjustStreamVolume(stream, direction, 0)
                  } catch (e: SecurityException) {
                      // Ringer can't go to silent without Do Not Disturb access
                  }
                  updateLevel()
                  levelText.animate().scaleX(1.25f).scaleY(1.25f).setDuration(90).withEndAction {
                      levelText.animate().scaleX(1f).scaleY(1f).setDuration(160).start()
                  }.start()
              }

              private fun updateLevel() {
                  val max = audio.getStreamMaxVolume(stream)
                  val cur = audio.getStreamVolume(stream)
                  levelText.text = "${cur * 100 / max}%"
              }
          }
          VOLEOF
          mkdir -p app/src/main/java/com/example/volumefloat
          cat > app/src/main/java/com/example/volumefloat/MainActivity.kt <<'VOLEOF'
          package com.example.volumefloat

          import android.Manifest
          import android.content.Intent
          import android.graphics.Color
          import android.net.Uri
          import android.os.Build
          import android.os.Bundle
          import android.provider.Settings
          import android.view.Gravity
          import android.widget.Button
          import android.widget.LinearLayout
          import android.widget.TextView
          import androidx.appcompat.app.AppCompatActivity

          class MainActivity : AppCompatActivity() {

              private lateinit var status: TextView

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)

                  val pad = (24 * resources.displayMetrics.density).toInt()
                  val layout = LinearLayout(this).apply {
                      orientation = LinearLayout.VERTICAL
                      gravity = Gravity.CENTER
                      setPadding(pad, pad, pad, pad)
                      setBackgroundColor(Color.parseColor("#12141F"))
                  }

                  val title = TextView(this).apply {
                      text = "Floating Volume"
                      textSize = 26f
                      setTextColor(Color.WHITE)
                      gravity = Gravity.CENTER
                  }
                  status = TextView(this).apply {
                      textSize = 14f
                      setTextColor(Color.parseColor("#9AA3B2"))
                      gravity = Gravity.CENTER
                      setPadding(0, pad / 2, 0, pad)
                  }
                  val start = Button(this).apply {
                      text = "Start floating icon"
                      setOnClickListener { startFloating() }
                  }
                  val stop = Button(this).apply {
                      text = "Stop"
                      setOnClickListener { stopService(Intent(this@MainActivity, FloatingService::class.java)) }
                  }

                  layout.addView(title)
                  layout.addView(status)
                  layout.addView(start)
                  layout.addView(stop)
                  setContentView(layout)
              }

              override fun onResume() {
                  super.onResume()
                  status.text = if (Settings.canDrawOverlays(this))
                      "Permission granted. Tap Start."
                  else
                      "Tap Start, then enable \"Display over other apps\"."
              }

              private fun startFloating() {
                  if (!Settings.canDrawOverlays(this)) {
                      startActivity(
                          Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName"))
                      )
                      return
                  }
                  if (Build.VERSION.SDK_INT >= 33) {
                      requestPermissions(arrayOf(Manifest.permission.POST_NOTIFICATIONS), 1)
                  }
                  startForegroundService(Intent(this, FloatingService::class.java))
                  moveTaskToBack(true)
              }
          }
          VOLEOF
          mkdir -p app/src/main/res/drawable
          cat > app/src/main/res/drawable/ic_launcher_foreground.xml <<'VOLEOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="108dp"
              android:height="108dp"
              android:viewportWidth="108"
              android:viewportHeight="108">
              <path
                  android:fillColor="#FFFFFF"
                  android:pathData="M34,46h9l11,-9v34l-11,-9h-9z" />
              <path
                  android:strokeColor="#4FD1FF"
                  android:strokeWidth="4"
                  android:strokeLineCap="round"
                  android:pathData="M61,45q8,9 0,18" />
              <path
                  android:strokeColor="#4FD1FF"
                  android:strokeWidth="4"
                  android:strokeLineCap="round"
                  android:pathData="M67,38q14,16 0,32" />
          </vector>
          VOLEOF
          mkdir -p app/src/main/res/mipmap-anydpi-v26
          cat > app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml <<'VOLEOF'
          <?xml version="1.0" encoding="utf-8"?>
          <adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
              <background android:drawable="@color/ic_bg" />
              <foreground android:drawable="@drawable/ic_launcher_foreground" />
          </adaptive-icon>
          VOLEOF
          mkdir -p app/src/main/res/values
          cat > app/src/main/res/values/colors.xml <<'VOLEOF'
          <resources>
              <color name="ic_bg">#1B1F33</color>
          </resources>
          VOLEOF
          mkdir -p app/src/main/res/values
          cat > app/src/main/# Volume-
It is an Android app which enable change volume 
