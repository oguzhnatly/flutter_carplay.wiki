# Android Auto Setup

Android Auto is a projected, host-rendered template experience. It is different from Android Automotive OS (AAOS), where launching a normal Flutter app displays its regular Android activity. This package does not convert that activity into AAOS templates.

## Prerequisites

- Flutter 3.44.0 or later and Dart 3.12.0 or later
- Android API level 21 or later for the plugin's `minSdk`, subject to your app and dependency requirements
- Android Auto app installed on device/emulator
- A compatible Android Auto host and an app category supported by the Android for Cars App Library

## Step 1: Update AndroidManifest.xml

Add the Android Auto metadata and service to `android/app/src/main/AndroidManifest.xml`. This example uses the media category; choose the category and permissions appropriate for your app using the [Android for Cars setup guide](https://developer.android.com/training/cars/apps):

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-feature
        android:name="android.software.car.app.library"
        android:required="false" />
    <uses-permission android:name="androidx.car.app.MEDIA_TEMPLATES" />

    <application
        android:label="your_app">
        
        <!-- Android Auto metadata -->
        <meta-data
            android:name="com.google.android.gms.car.application"
            android:resource="@xml/automotive_app_desc" />
        <meta-data
            android:name="androidx.car.app.minCarApiLevel"
            android:value="1" />
        <service
            android:name="com.oguzhnatly.flutter_android_auto.AndroidAutoService"
            android:exported="true">
            <intent-filter>
                <action android:name="androidx.car.app.CarAppService" />
                <category android:name="androidx.car.app.category.MEDIA" />
            </intent-filter>
        </service>
            
        <!-- Your other activities and services -->
        
    </application>
</manifest>
```

## Step 2: Create automotive_app_desc.xml

Create `android/app/src/main/res/xml/automotive_app_desc.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<automotiveApp>
    <uses name="template" />
    <uses name="media" />
</automotiveApp>
```

## Step 3: Usage in Dart

Android Auto uses a separate controller from CarPlay:

```dart
import 'package:flutter_carplay/flutter_carplay.dart';
import 'dart:io';

class CarPlayManager {
  FlutterCarplay? _carplay;
  FlutterAndroidAuto? _androidAuto;

  void init() {
    if (Platform.isIOS) {
      _carplay = FlutterCarplay();
      _setupCarPlay();
    } else if (Platform.isAndroid) {
      _androidAuto = FlutterAndroidAuto();
      _setupAndroidAuto();
    }
  }

  void _setupCarPlay() {
    FlutterCarplay.setRootTemplate(
      rootTemplate: _buildRootTemplate(),
      animated: true,
    );
  }

  void _setupAndroidAuto() {
    FlutterAndroidAuto.setRootTemplate(
      template: AAListTemplate(
        title: 'Home',
        sections: [
          AAListSection(
            title: 'My App',
            items: [
              AAListItem(
                title: 'Item 1',
                subtitle: 'Description',
                onPress: (complete, item) => complete(),
              ),
            ],
          ),
        ],
      ),
    );
  }

  CPListTemplate _buildRootTemplate() {
    return CPListTemplate(
      sections: [
        CPListSection(
          header: 'My App',
          items: [
            CPListItem(
              text: 'Item 1',
              detailText: 'Description',
              onPress: (complete, item) {
                complete();
              },
            ),
          ],
        ),
      ],
      title: 'Home',
      systemIcon: 'house.fill',
    );
  }
}
```

Use `CP` models with the CarPlay controller and `AA` models with the Android Auto controller. Keep the selected controller alive for events and close its connection when its owner is disposed.

## Step 4: Reuse the Flutter Engine

The Android Auto service creates and caches an engine when necessary. Reuse that engine in your phone activity, and cache an existing activity engine so the service can share it. Adapt the package name in `MainActivity.kt`:

```kotlin
package com.example.your_app

import android.content.Context
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.embedding.engine.FlutterEngineCache
import com.oguzhnatly.flutter_android_auto.FAAConstants

class MainActivity : FlutterActivity() {
    override fun provideFlutterEngine(context: Context): FlutterEngine? {
        return FlutterEngineCache.getInstance().get(FAAConstants.flutterEngineId)
    }

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        FlutterEngineCache.getInstance().put(FAAConstants.flutterEngineId, flutterEngine)
        super.configureFlutterEngine(flutterEngine)
    }
}
```

## Feature Comparison

| Feature | CarPlay (iOS) | Android Auto |
|---------|---------------|--------------|
| List Template | ✅ | ✅ |
| Tab Bar Template | ✅ | ✅, Car App API level 6 or later |
| Grid Template | ✅ | ✅ |
| Alert Template | ✅ | ✅, full-screen message |
| Action Sheet Template | ✅ | ❌ |
| Information Template | ✅ | ✅ via Pane Template |
| Message / Long Message | Use other CarPlay templates | ✅ |
| POI Template | ✅ | ❌ |
| Now Playing | ✅ | ❌ (use audio_service) |
| Map Template | 🚧 Planned | 🚧 Planned |
| Search Template | ✅ | 🚧 Planned |
| Voice Control Template | ✅, modal and category-restricted | ❌ |

See [Templates](Templates) for examples. Android Auto Tab Bar expects two to four tabs; older hosts fall back to the first tab's content. Voice action buttons and navigation bar controls on CarPlay require iOS 26.4 and Xcode 26.4 or later. Supported Dart models do not override platform category restrictions.

## Testing Android Auto

### Using Desktop Head Unit (DHU)

1. Install Android Auto on your device/emulator
2. Download the [Desktop Head Unit](https://developer.android.com/training/cars/testing) from Android Studio
3. Enable developer mode in Android Auto app
4. Run: `./desktop-head-unit`

### Using a Real Car

Connect your phone to a car with Android Auto support. Your app should appear in the launcher.

## Now Playing on Android Auto

For audio apps, Android Auto's Now Playing is handled through the `audio_service` package, not `flutter_carplay`. This is because Android Auto has its own media framework.

See the [audio_service package](https://pub.dev/packages/audio_service) for media app integration.

## Troubleshooting

See [Troubleshooting](Troubleshooting) for common Android Auto issues.
