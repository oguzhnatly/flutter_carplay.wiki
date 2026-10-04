# iOS Setup (CarPlay)

## Prerequisites

- Flutter 3.44.0 or later and Dart 3.12.0 or later
- Xcode supported by your Flutter SDK
- iOS 14.0 or later deployment target for basic CarPlay support
- iOS 26.4 and Xcode 26.4 or later for voice action buttons and navigation bar controls
- **The CarPlay entitlement Apple approved for your app category** and a matching provisioning profile for device builds and distribution

> ⚠️ Request the appropriate [CarPlay entitlement](https://developer.apple.com/contact/carplay/) before physical-device testing, TestFlight, Ad Hoc or App Store distribution. CarPlay Simulator is useful for development, but configure the category's entitlement key there too. Simulator support does not grant approval for a device build or make every template available.

## Step 1: Update Info.plist

Add the CarPlay scene configuration to your `ios/Runner/Info.plist`:

```xml
<key>UIApplicationSceneManifest</key>
<dict>
  <key>UIApplicationSupportsMultipleScenes</key>
  <false/>
  <key>UISceneConfigurations</key>
  <dict>
    <!-- CarPlay Scene -->
    <key>CPTemplateApplicationSceneSessionRoleApplication</key>
    <array>
      <dict>
        <key>UISceneConfigurationName</key>
        <string>CarPlay Configuration</string>
        <key>UISceneDelegateClassName</key>
        <string>flutter_carplay.FlutterCarPlaySceneDelegate</string>
      </dict>
    </array>
    <!-- Main App Scene -->
    <key>UIWindowSceneSessionRoleApplication</key>
    <array>
      <dict>
        <key>UISceneConfigurationName</key>
        <string>Default Configuration</string>
        <key>UISceneDelegateClassName</key>
        <string>$(PRODUCT_MODULE_NAME).SceneDelegate</string>
        <key>UISceneStoryboardFile</key>
        <string>Main</string>
      </dict>
    </array>
  </dict>
</dict>
```

## Step 2: Create SceneDelegate.swift

Create `ios/Runner/SceneDelegate.swift`:

```swift
import UIKit
import Flutter

@available(iOS 13.0, *)
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = scene as? UIWindowScene else { return }

        window = UIWindow(windowScene: windowScene)
        
        let controller = FlutterViewController(engine: flutterEngine, nibName: nil, bundle: nil)
        window?.rootViewController = controller
        window?.makeKeyAndVisible()
    }
}
```

## Step 3: Update AppDelegate.swift

Update your `ios/Runner/AppDelegate.swift` to use a shared Flutter engine:

```swift
import UIKit
import Flutter

// Global Flutter engine for sharing between app and CarPlay
let flutterEngine = FlutterEngine(name: "SharedEngine", project: nil, allowHeadlessExecution: true)

@main
@objc class AppDelegate: FlutterAppDelegate {
    override func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        // Start the Flutter engine
        flutterEngine.run()
        GeneratedPluginRegistrant.register(with: flutterEngine)
        
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }
}
```

## Step 4: Add Entitlements

Create or update `ios/Runner/Runner.entitlements` and set the app target's **Code Signing Entitlements** to that file. Use the key matching the category Apple approved. This is an audio-app example, not a universal entitlement:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.developer.carplay-audio</key>
    <true/>
</dict>
</plist>
```

Available category entitlements include:

| Entitlement | App category |
|-------------|--------------|
| `com.apple.developer.carplay-audio` | Audio playback |
| `com.apple.developer.carplay-communication` | Calling or messaging |
| `com.apple.developer.carplay-maps` | Maps and navigation |
| `com.apple.developer.carplay-parking` | Parking |
| `com.apple.developer.carplay-quick-ordering` | Quick ordering |
| `com.apple.developer.carplay-charging` | EV charging |
| `com.apple.developer.carplay-fueling` | Fuel stations |
| `com.apple.developer.carplay-driving-task` | Driving tasks |
| `com.apple.developer.carplay-voice-based-conversation` | Voice based conversational apps, iOS 26.4 or later |

Template availability is category-specific. Check the current [CarPlay Developer Guide](https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf) before choosing templates or recording audio. Adding a key does not substitute for Apple approval or a matching provisioning profile.

### Optional conversational configuration

The default example uses `com.apple.developer.carplay-parking` to keep its Point of Interest demo available. Leave that default intact. For an approved conversational app, use the separate `example/lib/voice_control_main.dart` entry point and `example/ios/Runner/Conversational.entitlements`.

Select the example's app-only build setting `CARPLAY_ENTITLEMENTS_FILE=Conversational.entitlements`. Do not override `CODE_SIGN_ENTITLEMENTS` globally, which also affects embedded frameworks. See [Optional Speech Example](Templates#optional-speech-example) for the full build command, permission keys and lifecycle requirements.

Conversational voice controls require iOS 26.4 and Xcode 26.4 or later. The basic voice indicator remains available to eligible navigation apps on the package's iOS 14 minimum, but this does not make the conversational category available on older iOS versions. The core template package supplies neither speech recognition nor TTS and does not request microphone access.

## Testing with CarPlay Simulator

1. Open Xcode
2. Run your app on a simulator
3. Go to **I/O → External Displays → CarPlay**
4. The CarPlay window will appear

Or use the standalone CarPlay Simulator:
1. Open Xcode
2. Go to **Xcode → Open Developer Tool → CarPlay Simulator**

## Running CarPlay Without Opening the App

The package supports launching CarPlay even when the app isn't running on the phone. This is handled automatically when you configure the shared Flutter engine as shown above.

The native connection hook installs the configured root. If your app needs to refresh it later, keep a controller instance and call:

```dart
_flutterCarplay.forceUpdateRootTemplate();
```

## Troubleshooting

See [Troubleshooting](Troubleshooting) for common iOS setup issues.
