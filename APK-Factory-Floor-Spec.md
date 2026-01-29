Since 2026 is the year of documentation, we are going to treat your GitHub Actions workflow not just as a script, but as the "Factory Floor Spec". This defines exactly how raw code becomes a playable APK without human intervention.
Here is the complete setup to get a green checkmark and a downloadable .apk artifact on GitHub.
1. The Factory Spec (.github/workflows/android_build.yml)
This workflow installs the NDK, downloads SDL2 (since we aren't storing 100MB of vendor code in git), injects your C source code, and runs the Gradle build.
name: SHANKPIT Mobile Factory

on:
  push:
    branches: [ "main", "feature/mobile-port" ]
  workflow_dispatch: # Allows manual button press

jobs:
  assemble_apk:
    name: "Ralph's Assembly Line"
    runs-on: ubuntu-latest

    steps:
      - name: 📥 Checkout Code
        uses: actions/checkout@v4

      - name: ☕ Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: 📱 Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: 🔧 Install NDK
        run: sdkmanager "ndk;25.2.9519653"

      - name: 📦 Fetch Dependencies (SDL2)
        run: |
          echo "Downloading SDL2..."
          wget https://github.com/libsdl-org/SDL/releases/download/release-2.28.5/SDL2-2.28.5.zip
          unzip -q SDL2-2.28.5.zip
          # Move into the JNI folder so Android.mk can find it
          mv SDL2-2.28.5 apps/shankpit_mobile/jni/SDL2

      - name: 💉 Source Injection (The Ralph Script)
        run: |
          echo "Injecting Core Engine..."
          # Copy the lobby main.c to the mobile source tree
          cp apps/lobby/src/main.c apps/shankpit_mobile/jni/src/main_android.c
          
          # Verify the Shim exists (from previous step)
          if [ ! -f apps/shankpit_mobile/jni/src/shim_gles.h ]; then
            echo "❌ CRITICAL: Shim missing. Did you commit shim_gles.h?"
            exit 1
          fi

      - name: 🏗️ Build APK (Gradle)
        working-directory: apps/shankpit_mobile
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug --stacktrace

      - name: 🚀 Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: SHANKPIT-Build-${{ github.run_number }}
          path: apps/shankpit_mobile/build/outputs/apk/debug/*.apk

2. The Blueprint (build.gradle & Android.mk)
For the Action to work, your local files must align. GitHub Actions is just a clean room execution of what you have locally.
A. Module build.gradle (apps/shankpit_mobile/build.gradle)
This tells Gradle to use the Android.mk file for building the C code.
plugins {
    id 'com.android.application'
}

android {
    namespace 'com.farthq.shankpit'
    compileSdk 33

    defaultConfig {
        applicationId "com.farthq.shankpit"
        minSdk 21
        targetSdk 33
        versionCode 1
        versionName "0.1-RALPH"
        
        externalNativeBuild {
            ndkBuild {
                // Ensure we pass the ANDROID flag so your main.c activates the Shim
                arguments "NDK_APPLICATION_MK:=src/main/jni/Application.mk", "-D__ANDROID__"
            }
        }
    }

    externalNativeBuild {
        ndkBuild {
            path "jni/Android.mk"
        }
    }
}

B. The Android.mk (apps/shankpit_mobile/jni/Android.mk)
This links your code with the SDL2 copy that the GitHub Action downloaded.
LOCAL_PATH := $(call my-dir)

# --- 1. SETUP SDL2 ---
include $(CLEAR_VARS)
LOCAL_MODULE := SDL2
# Point to the folder the GitHub Action created
LOCAL_C_INCLUDES := $(LOCAL_PATH)/SDL2/include
LOCAL_EXPORT_C_INCLUDES := $(LOCAL_C_INCLUDES)
# Build SDL2 from its own makefile
include $(LOCAL_PATH)/SDL2/Android.mk

# --- 2. BUILD SHANKPIT ---
include $(CLEAR_VARS)
LOCAL_MODULE := shankpit
LOCAL_C_INCLUDES := $(LOCAL_PATH)/src $(LOCAL_PATH)/SDL2/include

# The sources: Main + The Shim
LOCAL_SRC_FILES := src/main_android.c \
                   src/shim_gles.c

LOCAL_SHARED_LIBRARIES := SDL2
LOCAL_LDLIBS := -lGLESv1_CM -llog -landroid

include $(BUILD_SHARED_LIBRARY)

3. "Ralph's" Next Step
Once you push this .yml file to your repo:
 * Go to the Actions tab on GitHub.
 * Watch "Ralph's Assembly Line" spin up.
 * If it fails on shim_gles.h not found, verify you actually committed the shim files we generated in the previous step.
Would you like me to generate the shim_gles.c implementation file now so you can commit it and trigger the build?
