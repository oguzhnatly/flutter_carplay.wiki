# Getting Started

## Requirements

- Flutter 3.44.0 or later and Dart 3.12.0 or later (already required since v1.6.6)
- iOS 14.0 or later for basic CarPlay support; availability also depends on the approved app category
- iOS 26.4 and Xcode 26.4 or later for voice action buttons and navigation bar controls
- Android API level 21 or later for the plugin, subject to your Flutter app and dependency requirements

The [voice conversation example](Templates#optional-speech-example) has a separate entry point and requires the approved conversational entitlement. The default example keeps its parking entitlement.

## Installation

Add to your `pubspec.yaml`:

```yaml
dependencies:
  flutter_carplay: ^1.7.0
```

Then run:
```bash
flutter pub get
```

## Platform Setup

Before using the package, you need to configure your app for each platform:

1. **iOS (CarPlay)**: See [iOS Setup](iOS-Setup)
2. **Android (Android Auto)**: See [Android Auto Setup](Android-Auto-Setup)

## Basic Usage

### CarPlay (iOS)

```dart
import 'package:flutter/material.dart';
import 'package:flutter_carplay/flutter_carplay.dart';

class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  final FlutterCarplay _flutterCarplay = FlutterCarplay();

  @override
  void initState() {
    super.initState();
    _setupCarPlay();
  }

  void _setupCarPlay() {
    // Listen for connection changes
    _flutterCarplay.addListenerOnConnectionChange(_onConnectionChange);
    
    // Set up the root template
    FlutterCarplay.setRootTemplate(
      rootTemplate: CPTabBarTemplate(
        templates: [
          _buildHomeTab(),
          _buildSettingsTab(),
        ],
      ),
      animated: true,
    );
  }

  void _onConnectionChange(ConnectionStatusTypes status) {
    print('CarPlay connection: $status');
  }

  CPListTemplate _buildHomeTab() {
    return CPListTemplate(
      sections: [
        CPListSection(
          header: 'Welcome',
          items: [
            CPListItem(
              text: 'Hello CarPlay!',
              detailText: 'Tap to interact',
              onPress: (complete, item) {
                print('Item tapped!');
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

  CPListTemplate _buildSettingsTab() {
    return CPListTemplate(
      sections: [],
      title: 'Settings',
      systemIcon: 'gear',
    );
  }

  @override
  void dispose() {
    _flutterCarplay.removeListenerOnConnectionChange();
    _flutterCarplay.closeConnection();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(child: Text('Check CarPlay!')),
      ),
    );
  }
}
```

### Android Auto

```dart
import 'package:flutter_carplay/flutter_carplay.dart';

// Keep the controller alive for connection and interaction callbacks.
final _androidAuto = FlutterAndroidAuto();

Future<void> setupAndroidAuto() async {
  await FlutterAndroidAuto.setRootTemplate(
    template: AAListTemplate(
      title: 'Home',
      sections: [
        AAListSection(
          items: [
            AAListItem(
              title: 'Hello Android Auto!',
              subtitle: 'Tap to interact',
              onPress: (complete, item) => complete(),
            ),
          ],
        ),
      ],
    ),
  );
}
```

## Next Steps

Use `CP` models only with `FlutterCarplay` and `AA` models only with `FlutterAndroidAuto`. Call the appropriate setup on its platform, not both on every device.

- [iOS Setup](iOS-Setup) — Configure CarPlay entitlements
- [Android Auto Setup](Android-Auto-Setup) — Configure Android Auto
- [Templates](Templates) — Explore all available templates
