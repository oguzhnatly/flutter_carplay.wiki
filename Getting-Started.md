# Getting Started

## Installation

Add to your `pubspec.yaml`:

```yaml
dependencies:
  flutter_carplay: ^1.2.4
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

  void _onConnectionChange(CPConnectionStatusTypes status) {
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

// Android Auto uses a separate controller
final _androidAuto = FlutterAndroidAuto();

void setupAndroidAuto() {
  _androidAuto.setRootTemplate(
    rootTemplate: // your template here
  );
}
```

## Next Steps

- [iOS Setup](iOS-Setup) — Configure CarPlay entitlements
- [Android Auto Setup](Android-Auto-Setup) — Configure Android Auto
- [Templates](Templates) — Explore all available templates
