# Frequently Asked Questions

## General

### Do I need a CarPlay entitlement from Apple?

**For simulator development**: You can test with CarPlay Simulator without an approved device provisioning profile, but configure the entitlement key for your app category. The host still restricts template availability.

**For physical-device builds and distribution**: Yes. Request the appropriate entitlement from [Apple](https://developer.apple.com/contact/carplay/) and use a matching provisioning profile. This applies to device testing, TestFlight, Ad Hoc and App Store builds. See [iOS Setup](iOS-Setup).

---

### Does this work with Android Auto?

Yes. Android Auto support was added in v1.2.0. v1.7.0 supports List, Grid, Tab Bar, Alert, Message, Long Message and Pane templates with separate `AA` models and the `FlutterAndroidAuto` controller. Category and host API restrictions still apply; Tab Bar requires Car App API level 6 or later. See [Android Auto Setup](Android-Auto-Setup) and [Android Auto Templates](Templates#android-auto-templates).

---

### Can I test CarPlay without a real car?

Yes! Use the CarPlay Simulator:
- **Xcode**: I/O → External Displays → CarPlay
- **Standalone**: Xcode → Open Developer Tool → CarPlay Simulator

---

### What iOS version is required?

iOS 14.0 or later for basic CarPlay support. Voice action buttons, voice navigation bar controls and the conversational app category require iOS 26.4; the controls also need Xcode 26.4 or later. The approved app category determines availability. See [Voice Control Template](Templates#voice-control-template).

### What Flutter and Dart versions are required?

Flutter 3.44.0 or later and Dart 3.12.0 or later. These minimums were raised in v1.6.6 and are unchanged in v1.7.0.

---

## Features

### How do I show album art / images?

Use the `image` property on list items:

```dart
CPListItem(
  text: 'Song',
  image: 'assets/album.png',     // Asset
  // Or: image: 'https://...jpg',  // URL
);
```

Remote raster images are loaded asynchronously. Flutter asset SVGs are rasterized before reaching the host; remote SVGs and file SVGs are not. Voice presentation waits for its images to load.

---

### How do I update list items dynamically?

Use the controller to update both the displayed native template and the Dart model without recreating the template:

```dart
await carplay.updateListTemplateSections(
  elementId: listTemplate.uniqueId,
  sections: [CPListSection(items: newItems)],
);
```

Here `carplay` is the retained `FlutterCarplay` instance. The model's `updateSections()` alone updates the Dart collection, not the displayed native template.

---

### Can I hide the A-Z section index?

Yes. In v1.7.0, set `sectionIndexEnabled` on each `CPListSection`, not on `CPListTemplate`:

```dart
CPListTemplate(
  sections: [
    CPListSection(
      sectionIndexEnabled: false,
      items: [CPListItem(text: 'Item')],
    ),
  ],
);
```

---

### How do I navigate to a new screen?

Use `push` and `pop`:

```dart
// Navigate forward
FlutterCarplay.push(template: detailTemplate, animated: true);

// Go back
FlutterCarplay.pop(animated: true);

// Back to root
FlutterCarplay.popToRoot(animated: true);
```

---

### How do I show an alert/dialog?

```dart
FlutterCarplay.showAlert(
  template: CPAlertTemplate(
    titleVariants: ['Alert Title'],
    actions: [
      CPAlertAction(
        title: 'OK',
        onPress: () => FlutterCarplay.popModal(animated: true),
      ),
    ],
  ),
);
```

---

### How do I launch Apple Maps for navigation?

This isn't built into the package, but you can use URL schemes:

```dart
import 'package:url_launcher/url_launcher.dart';

void launchMaps(double lat, double lng) {
  final url = 'maps://?daddr=$lat,$lng';
  launchUrl(Uri.parse(url));
}
```

---

## Limitations

### Are Search and Voice Control supported?

Yes. [Search](Templates#search-template) was added in v1.4.0 and can be a root or pushed template. [Voice Control](Templates#voice-control-template) was added in v1.7.0 and is modal only. Their availability still depends on the approved app category.

### Does Voice Control include speech recognition, TTS or Siri activation?

No. The template provides visual states and controls, not audio capture, transcription, spoken responses, microphone permissions or Siri/hands-free activation. The [optional example](Templates#optional-speech-example) uses `speech_to_text` and `flutter_tts` separately, requires an explicit microphone action, keeps text on the phone and cleans up audio on cancellation, background and disconnect. Car microphone routing must be validated on a real host.

### Why does voice state activation return false?

Activation only applies to the currently presented voice template and a known state identifier. CarPlay rate limits rapid changes. `true` means the native `activeStateIdentifier` matched immediately after the call, not that recognition or speech playback started. Handle `false` without starting an operation that depends on an unconfirmed indicator.

### What templates are NOT supported yet?

CarPlay Map Template support remains planned. Android Auto Map, Search, Point of Interest and Voice Control templates are not implemented by this package. See the [README roadmap](https://github.com/oguzhnatly/flutter_carplay/blob/v1.7.0/README.md#road-map).

---

### Can I display custom Flutter UI on CarPlay?

No. CarPlay uses Apple's template system, not Flutter rendering. You can only use the provided templates (List, Grid, etc.).

This is an Apple restriction, not a package limitation.

---

### Can I play video on CarPlay?

This package does not expose video playback or arbitrary video UI on CarPlay. Use the supported templates and follow Apple's requirements for your app category.

---

### Does CarPlay work when the app is in background?

Yes, if configured correctly with the shared Flutter engine. See [iOS Setup](iOS-Setup).

---

### How many tabs can I use?

CarPlay validates against the native `CPTabBarTemplate.maximumTabCount`; the category and host control availability. Do not assume an automatic fifth Now Playing tab. Use `FlutterCarplay.showSharedNowPlaying()` for the shared media screen. Android Auto Tab Bar supports two to four tabs on Car App API level 6 or later.

---

## Troubleshooting

### Why does my app show a blank screen on CarPlay?

See [Troubleshooting](Troubleshooting#carplay-shows-blank-screen).

### Why does the loader spin forever?

You forgot to call `complete()`. See [Troubleshooting](Troubleshooting#loader-spins-forever-on-list-item-tap).

### More questions?

- Check [Troubleshooting](Troubleshooting) for common issues
- Search [GitHub Issues](https://github.com/oguzhnatly/flutter_carplay/issues)
- Ask on [Discord](https://discord.gg/Xz6WVezFfh)
