name: Build Ludo APK

on:
  workflow_dispatch:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Create Android WebView Project
        run: |
          mkdir -p android-ludo/app/src/main/java/com/ludo/pro
          mkdir -p android-ludo/app/src/main/res/values
          mkdir -p android-ludo/app/src/main/assets

          if [ -f "index.html" ]; then
            cp index.html android-ludo/app/src/main/assets/index.html
          elif [ -f "ludo.html" ]; then
            cp ludo.html android-ludo/app/src/main/assets/index.html
          else
            echo "<h1>Ludo Game</h1><p>index.html repository root mein add karein.</p>" > android-ludo/app/src/main/assets/index.html
          fi

          cat << 'EOF' > android-ludo/settings.gradle
          rootProject.name = "LudoPro"
          include ':app'
          EOF

          cat << 'EOF' > android-ludo/build.gradle
          buildscript {
              repositories {
                  google()
                  mavenCentral()
              }
              dependencies {
                  classpath 'com.android.tools.build:gradle:8.2.2'
              }
          }
          allprojects {
              repositories {
                  google()
                  mavenCentral()
              }
          }
          EOF

          cat << 'EOF' > android-ludo/gradle.properties
          org.gradle.jvmargs=-Xmx2048m
          android.useAndroidX=true
          EOF

          cat << 'EOF' > android-ludo/app/build.gradle
          plugins {
              id 'com.android.application'
          }

          android {
              namespace 'com.ludo.pro'
              compileSdk 34

              defaultConfig {
                  applicationId "com.ludo.pro"
                  minSdk 24
                  targetSdk 34
                  versionCode 1
                  versionName "1.0"
              }

              buildTypes {
                  release {
                      minifyEnabled false
                  }
              }
          }

          dependencies {
              implementation 'androidx.appcompat:appcompat:1.6.1'
          }
          EOF

          cat << 'EOF' > android-ludo/app/src/main/res/values/strings.xml
          <resources>
              <string name="app_name">Ludo Pro</string>
          </resources>
          EOF

          cat << 'EOF' > android-ludo/app/src/main/AndroidManifest.xml
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <uses-permission android:name="android.permission.INTERNET" />
              <application
                  android:label="@string/app_name"
                  android:usesCleartextTraffic="true"
                  android:theme="@style/Theme.AppCompat.Light.NoActionBar">
                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat << 'EOF' > android-ludo/app/src/main/java/com/ludo/pro/MainActivity.java
          package com.ludo.pro;

          import android.os.Bundle;
          import android.webkit.WebSettings;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;
          import androidx.appcompat.app.AppCompatActivity;

          public class MainActivity extends AppCompatActivity {
              @Override
              protected void onCreate(Bundle savedInstanceState) {
                  super.onCreate(savedInstanceState);
                  WebView webView = new WebView(this);
                  WebSettings settings = webView.getSettings();
                  settings.setJavaScriptEnabled(true);
                  settings.setDomStorageEnabled(true);
                  settings.setMediaPlaybackRequiresUserGesture(false);
                  webView.setWebViewClient(new WebViewClient());
                  webView.loadUrl("file:///android_asset/index.html");
                  setContentView(webView);
              }
          }
          EOF

      - name: Generate Gradle Wrapper & Build APK
        run: |
          cd android-ludo
          gradle wrapper --gradle-version 8.4 --distribution-type all
          ./gradlew assembleDebug --no-daemon

      - name: Upload APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: Ludo-Pro-APK
          path: android-ludo/app/build/outputs/apk/debug/app-debug.apk
          
