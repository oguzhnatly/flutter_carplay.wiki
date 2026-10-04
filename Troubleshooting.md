# Troubleshooting

Common issues and solutions for flutter_carplay.

## iOS / CarPlay Issues

### CarPlay shows blank screen

**Cause**: The Flutter engine isn't properly shared between the app and CarPlay.

**Solution**: Ensure you've set up the shared Flutter engine correctly:

1. Make `flutterEngine` a global variable in `AppDelegate.swift`
2. Use the same engine in `SceneDelegate.swift`
3. Call `flutterEngine.run()` in `didFinishLaunchingWithOptions`

See [iOS Setup](iOS-Setup) for the complete code.

---

### CarPlay works only after opening the app first

**Cause**: The Flutter engine needs to run in headless mode.

**Solution**: Update your `AppDelegate.swift`:

```swift
let flutterEngine = FlutterEngine(
  name: "SharedEngine", 
  project: nil, 
  allowHeadlessExecution: true  // This is key!
)
```

The native connection hook installs the configured root. If an existing root needs a later refresh, use the retained controller after initial setup:

```dart
// Refresh an already-installed root when its content changes.
await _flutterCarplay.forceUpdateRootTemplate();
```

Do not replace the root again just before presenting voice control. The conversational example already installs its root during setup; awaiting a redundant replacement can leave presentation blocked on the host completion.

---

### "item not found" error when tapping list items

**Cause**: The template was recreated but the item references are stale.

**Solution**: Send updated sections through the retained controller instead of recreating the entire template:

```dart
// Good: Update native sections and Dart references together.
await carplay.updateListTemplateSections(
  elementId: listTemplate.uniqueId,
  sections: newSections,
);

// Avoid: Recreating the template breaks item references
// FlutterCarplay.setRootTemplate(rootTemplate: newTemplate, animated: true);
```

---

### Loader spins forever on list item tap

**Cause**: The `complete()` callback isn't being called.

**Solution**: Always call `complete()` in your `onPress` handler:

```dart
CPListItem(
  text: 'Item',
  onPress: (complete, item) {
    // Do your work
    doSomething();
    
    // ALWAYS call complete() when done
    complete();  // Don't forget this!
  },
);
```

---

### App crashes on CarPlay simulator launch

**Cause**: Usually a scene delegate configuration issue.

**Solution**: 
1. Verify `Info.plist` has both scene configurations
2. Ensure `SceneDelegate.swift` exists and is properly set up
3. Clean build: `flutter clean && flutter pub get && cd ios && pod install`

---

### Images not loading (blocking main thread)

**Cause**: Large images being loaded synchronously.

**Solution**: 
- Use appropriately sized images (CarPlay display is small)
- Remote raster images are loaded asynchronously in current releases
- Consider using asset images instead of URLs for critical UI
- Flutter asset SVGs are rasterized; file SVGs and remote SVGs are not
- Voice presentation waits for every state and action image; an image error fails presentation

---

### CarPlay not responding after app is killed

**Cause**: CarPlay connection state persists but Flutter engine is gone.

**Solution**: This is handled automatically in recent versions. If you still experience this:

1. Update to the latest version
2. Ensure you're using the shared engine pattern
3. Handle the connection callback to reinitialize state

---

### Voice control does not open or controls are unavailable

**Checks**:

1. Keep a `FlutterCarplay` instance listening and confirm CarPlay is connected
2. Present voice control only with `FlutterCarplay.showVoiceControl`, never as a root, tab or pushed screen
3. Close any existing modal or pending presentation; only one modal can be owned at a time
4. Use the app category Apple approved and a matching provisioning profile. Conversational apps need `com.apple.developer.carplay-voice-based-conversation` and iOS 26.4
5. Action and navigation buttons require iOS 26.4 and Xcode 26.4 or later. Older systems or SDKs report `unsupported_version`
6. Check one to five distinct state identifiers, nonempty supplied titles, unique button IDs, the native action-count limit and at most two navigation buttons per side
7. Check every state and action image can load before presentation

`showVoiceControl` returns `false` for disconnection, modal contention or successful cancellation. Invalid native arguments produce `invalid_argument`; native presentation failures produce `carplay_error`. Rejected presentation does not invoke `onDismiss`. See [Voice Control Template](Templates#voice-control-template) for limits and lifecycle semantics.

### Voice state activation returns false

Only the currently presented voice template can activate a known state. CarPlay rate limits changes and may ignore rapid requests. A successful return reflects the native `activeStateIdentifier` immediately after activation. Avoid rapid transitions and do not start recording or playback that depends on a rejected state.

### Voice cancellation does not dismiss the screen

Stop speech recognition and TTS as soon as cancellation begins. `popModal()` returns `false` if native dismissal fails; the still-visible template retains its controls and ownership so dismissal can be retried. `onDismiss` is not invoked for a failed dismissal. Also clean up on background, disconnect and disposal; do not rely exclusively on a successful dismissal callback.

### Speech permissions or vehicle audio do not work

The template package does not capture audio or request permissions. The optional example has microphone and speech usage descriptions and starts recording only after an explicit microphone action, permission approval and confirmed voice presentation/state. Check permissions on iPhone before driving. Errors and transcripts are phone-only.

Use the separate conversational entry point and app-only `CARPLAY_ENTITLEMENTS_FILE=Conversational.entitlements` setting described in [Optional Speech Example](Templates#optional-speech-example). The default example's parking entitlement must remain parking; it does not authorize conversational recording. Do not apply `CODE_SIGN_ENTITLEMENTS` globally to embedded frameworks.

The example waits for native speech terminal events before reusing audio providers. A `speak()` or `stop()` acknowledgement does not prove audio has finished. Car microphone selection, interruptions, Bluetooth or USB routing and other audio resumption require real-host validation; simulator results do not establish them. See the [example README](https://github.com/oguzhnatly/flutter_carplay/blob/v1.7.0/example/README.md) for provider-specific limitations.

---

## Android Auto Issues

### App doesn't appear in Android Auto

**Cause**: Missing or incorrect Android Auto configuration.

**Solution**:
1. Verify `automotive_app_desc.xml` exists in `res/xml/`
2. Check `AndroidManifest.xml` has the meta-data entry
3. Restart Android Auto completely

See [Android Auto Setup](Android-Auto-Setup).

---

### "MissingPluginException" on Android

**Cause**: Plugin not registered or platform check missing.

**Solution**: Wrap CarPlay code in platform checks:

```dart
import 'dart:io';

if (Platform.isIOS) {
  final carplay = FlutterCarplay();
  // iOS CarPlay code
} else if (Platform.isAndroid) {
  final androidAuto = FlutterAndroidAuto();
  // Android Auto code
}
```

---

### Now Playing not working on Android Auto

**Cause**: `flutter_carplay` doesn't provide Now Playing for Android Auto.

**Solution**: Use the `audio_service` package for Android Auto media integration. It provides native Now Playing support.

---

## General Issues

### Obfuscation breaks the package

**Status**: The original template-dispatch issue (#28) was fixed in v1.2.6 by using explicit type checks. v1.7.0 includes that fix.

Update older package versions before applying workarounds. If a current build still fails, report the platform, package version, obfuscation command and a minimal reproduction. Android ProGuard/R8 rules are not a workaround for Dart obfuscation.

---

### Connection status is always "unknown"

**Cause**: The connection event fires before the listener is set up.

**Solution**: Check connection status after setting up the listener:

```dart
_flutterCarplay.addListenerOnConnectionChange((status) {
  // Handle changes
});

// Also check current status
final currentStatus = FlutterCarplay.connectionStatus;
```

---

## Still Having Issues?

1. Check the [example app](https://github.com/oguzhnatly/flutter_carplay/tree/master/example) for reference
2. Search [existing issues](https://github.com/oguzhnatly/flutter_carplay/issues)
3. Open a new issue with:
   - Flutter version (`flutter --version`)
   - Package version
   - Platform (iOS/Android)
   - Minimal reproducible code
   - Error logs
