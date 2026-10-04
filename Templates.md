# Templates

This page covers the templates supported by flutter_carplay v1.7.0. CarPlay and Android Auto have separate models and controllers. The approved app category, OS version and host determine which templates may be used.

Import `package:flutter_carplay/flutter_carplay.dart` for the examples below. Keep a `FlutterCarplay` instance alive for CarPlay interaction and connection events, or a `FlutterAndroidAuto` instance on Android. Examples with `await` belong inside an async function.

## Table of Contents

- [CarPlay Templates](#carplay-templates)
  - [Tab Bar Template](#tab-bar-template)
  - [List Template](#list-template)
  - [Grid Template](#grid-template)
  - [Alert Template](#alert-template)
  - [Action Sheet Template](#action-sheet-template)
  - [Information Template](#information-template)
  - [Point of Interest Template](#point-of-interest-template)
  - [Now Playing Template](#now-playing-template)
  - [Search Template](#search-template)
  - [Voice Control Template](#voice-control-template)
    - [Optional Speech Example](#optional-speech-example)
- [Android Auto Templates](#android-auto-templates)
  - [List Template](#list-template-android-auto)
  - [Grid Template](#grid-template-android-auto)
  - [Tab Bar Template](#tab-bar-template-android-auto)
  - [Alert Template](#alert-template-android-auto)
  - [Message Template](#message-template-android-auto)
  - [Long Message Template](#long-message-template-android-auto)
  - [Pane Template](#pane-template-android-auto)
- [Navigation](#navigation)
- [SF Symbols](#sf-symbols-ios)

---

## CarPlay Templates

Basic CarPlay support requires iOS 14 or later. Use only templates allowed for the app category Apple approved; see [iOS Setup](iOS-Setup) and the [CarPlay Developer Guide](https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf).

### Tab Bar Template

The root template for apps with multiple sections. The native host's `CPTabBarTemplate.maximumTabCount` controls the limit. Do not put voice control in a tab; it is modal only.

```dart
final tabBar = CPTabBarTemplate(
  templates: [
    CPListTemplate(
      sections: [], // Add CPListSection instances here.
      title: 'Home',
      systemIcon: 'house.fill',
    ),
    CPListTemplate(
      sections: [], // Add CPListSection instances here.
      title: 'Browse',
      systemIcon: 'magnifyingglass',
    ),
    CPListTemplate(
      sections: [], // Add CPListSection instances here.
      title: 'Library',
      systemIcon: 'books.vertical',
    ),
    CPListTemplate(
      sections: [], // Add CPListSection instances here.
      title: 'Settings',
      systemIcon: 'gear',
    ),
  ],
);

FlutterCarplay.setRootTemplate(rootTemplate: tabBar, animated: true);
```

#### Updating Tabs

```dart
// Send updated tabs to the native host and refresh the Dart model.
await carplay.updateTabBarTemplates(
  elementId: tabBar.uniqueId,
  templates: newTemplates,
);
```

---

### List Template

The most common template. Displays scrollable lists of items.

```dart
final listTemplate = CPListTemplate(
  sections: [
    CPListSection(
      header: 'Section Header',
      sectionIndexEnabled: false, // Hide this section's index title.
      items: [
        CPListItem(
          text: 'Item Title',
          detailText: 'Subtitle text',
          image: 'assets/image.png', // Asset path
          // Or use URL: image: 'https://example.com/image.png',
          onPress: (complete, item) {
            // Handle tap
            item.setDetailText('Updated!');
            complete(); // Always call complete()
          },
        ),
      ],
    ),
  ],
  title: 'My List',
  systemIcon: 'list.bullet',
  emptyViewTitleVariants: ['No items'],
  emptyViewSubtitleVariants: ['Add some items to get started'],
  showsTabBadge: false,
);
```

#### List Item Properties

```dart
CPListItem(
  text: 'Title',                    // Primary text
  detailText: 'Subtitle',           // Optional
  image: 'assets/icon.png',         // Optional, asset or URL
  playbackProgress: 0.5,            // 0.0 to 1.0, shows progress bar
  isPlaying: true,                  // Shows playing indicator
  onPress: (complete, item) => complete(), // Tap handler
);
```

#### Updating Sections

```dart
// Send new sections without recreating the template.
await carplay.updateListTemplateSections(
  elementId: listTemplate.uniqueId,
  sections: newSections,
);
```

The model's `updateSections()` and `updateTemplates()` methods update Dart collections only. Use the controller methods above to update a displayed native template as well.

---

### Grid Template

Displays items in a grid layout. Good for category selection.

```dart
final gridTemplate = CPGridTemplate(
  title: 'Categories',
  buttons: [
    CPGridButton(
      titleVariants: ['Music', 'Tunes'],
      image: 'assets/music.png',
      onPress: () {
        print('Music tapped');
      },
    ),
    CPGridButton(
      titleVariants: ['Podcasts'],
      image: 'assets/podcasts.png',
      onPress: () {
        print('Podcasts tapped');
      },
    ),
    // Add more buttons...
  ],
);
```

---

### Alert Template

Modal alert with title and action buttons.

```dart
FlutterCarplay.showAlert(
  template: CPAlertTemplate(
    titleVariants: ['Are you sure?', 'Confirm'],
    actions: [
      CPAlertAction(
        title: 'Yes',
        style: CPAlertActionStyle.destructive,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
          // Handle confirm
        },
      ),
      CPAlertAction(
        title: 'Cancel',
        style: CPAlertActionStyle.cancel,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
    ],
  ),
);
```

---

### Action Sheet Template

Bottom sheet with multiple actions.

```dart
FlutterCarplay.showActionSheet(
  template: CPActionSheetTemplate(
    title: 'Options',
    message: 'Choose an action',
    actions: [
      CPAlertAction(
        title: 'Option 1',
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
      CPAlertAction(
        title: 'Option 2',
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
      CPAlertAction(
        title: 'Cancel',
        style: CPAlertActionStyle.cancel,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
    ],
  ),
);
```

---

### Information Template

Displays information with labeled items. Good for details screens.

```dart
final infoTemplate = CPInformationTemplate(
  title: 'Details',
  layout: CPInformationTemplateLayout.leading,
  informationItems: [
    CPInformationItem(title: 'Artist', detail: 'The Beatles'),
    CPInformationItem(title: 'Album', detail: 'Abbey Road'),
    CPInformationItem(title: 'Year', detail: '1969'),
  ],
  actions: [
    CPTextButton(
      title: 'Play',
      onPress: () {
        // Handle play
      },
    ),
  ],
);

FlutterCarplay.push(template: infoTemplate, animated: true);
```

---

### Point of Interest Template

Displays locations on a map section with details.

```dart
final poiTemplate = CPPointOfInterestTemplate(
  title: 'Nearby',
  poi: [
    CPPointOfInterest(
      latitude: 37.7749,
      longitude: -122.4194,
      title: 'San Francisco',
      subtitle: 'California',
      summary: 'The City by the Bay',
      detailTitle: 'San Francisco',
      detailSubtitle: 'CA, USA',
      detailSummary: 'Population: 883,305',
      image: 'assets/pin.png',
      primaryButton: CPTextButton(
        title: 'Navigate',
        onPress: () {
          // Launch navigation
        },
      ),
      secondaryButton: CPTextButton(
        title: 'More Info',
        onPress: () {
          // Show more details
        },
      ),
    ),
  ],
);

FlutterCarplay.setRootTemplate(rootTemplate: poiTemplate, animated: true);
```

---

### Now Playing Template

Use the system's shared media playback template:

```dart
await FlutterCarplay.showSharedNowPlaying(animated: true);
```

Provide a media session and playback metadata through your audio integration. See [Now Playing](Now-Playing) for the full guide.

### Search Template

`CPSearchTemplate` provides native CarPlay search. It has been supported since v1.4.0, with root-template support since v1.6.2. Availability depends on your approved app category, not just the existence of the Dart class.

![CarPlay Search Template](https://raw.githubusercontent.com/oguzhnatly/flutter_carplay/v1.7.0/previews/search_template.png)

Return `CPListItem` results through the `update` callback in `onUpdatedSearchText`. Handle selection in `onSelectedResult` and call `complete()` after handling the result. `onSearchTemplateSearchButtonPressed` handles the keyboard's search button.

```dart
final search = CPSearchTemplate(
  onUpdatedSearchText: (searchText, update) {
    update(
      searchText.trim().isEmpty
          ? []
          : [
              CPListItem(
                text: 'Result for $searchText',
                detailText: 'Tap to select',
              ),
            ],
    );
  },
  onSelectedResult: (selectedItem, complete) {
    // Handle the selected result, then finish the native selection.
    print(selectedItem.text);
    complete();
  },
  onSearchTemplateSearchButtonPressed: () {
    // Handle the keyboard search action.
  },
);

await FlutterCarplay.push(template: search, animated: true);
// Alternatively, use this instead of push for a search root:
// await FlutterCarplay.setRootTemplate(rootTemplate: search, animated: true);
```

Keep the CarPlay controller listening so search callbacks reach Dart. The `updateResults()` model method alone does not send rows to the native host; use the `update` callback. The default example retains the parking entitlement for its Point of Interest demo. Do not change its category merely to make a template available.

### Voice Control Template

New in v1.7.0, `CPVoiceControlTemplate` provides native visual feedback for a voice interaction. Present it with `FlutterCarplay.showVoiceControl`. It is **modal only**, not a root template, a tab or a pushed screen. It does not record audio, transcribe speech, speak responses, request microphone permission or activate Siri.

![CarPlay Voice Control with an explicit microphone action](https://raw.githubusercontent.com/oguzhnatly/flutter_carplay/v1.7.0/previews/voice_control_template.png)

#### Availability and limits

- The package minimum remains iOS 14. Eligible navigation apps can use the basic voice indicator at that minimum.
- Voice action buttons and navigation bar buttons require **iOS 26.4 and Xcode 26.4 or later**. Older runtimes or SDKs reject these controls with `PlatformException(code: 'unsupported_version')`; controls are not silently removed.
- Voice based conversational apps require iOS 26.4 and the approved `com.apple.developer.carplay-voice-based-conversation` entitlement with a matching provisioning profile. This is separate from the navigation category, whose entitlement is `com.apple.developer.carplay-maps`.
- Other categories have their own OS and template restrictions. The [CarPlay Developer Guide](https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf) lists voice availability for driving task apps from iOS 26.4 and additional categories from iOS 27. Template access does not itself authorize recording. The guide's recording exception applies to navigation and conversational apps while the voice template is visible.
- Supply **one to five states** with distinct, nonempty `identifier` values. The first state is shown on presentation. If provided, `titleVariants` must contain nonempty titles. State and button collections are copied and immutable.
- A state's `actionButtons` contain `CPButton` image buttons, not `CPTextButton`. The native host checks the action count against **`CPVoiceControlState.maximumActionButtonCount`**; there is no fixed Dart action-count limit. Too many actions are rejected, not truncated.
- Each navigation bar side accepts at most **two `CPBarButton` controls**. Button identifiers must not collide. Reuse the same `CPButton` object when sharing a button across states.

#### Presenting and activating states

Keep a `FlutterCarplay` instance listening before presenting. The following indicator has no audio provider or iOS 26.4 controls:

```dart
import 'package:flutter/services.dart';
import 'package:flutter_carplay/flutter_carplay.dart';

final carplay = FlutterCarplay();
final voice = CPVoiceControlTemplate(
  voiceControlStates: [
    CPVoiceControlState(
      identifier: 'ready',
      titleVariants: ['Ready'],
    ),
    CPVoiceControlState(
      identifier: 'processing',
      titleVariants: ['Processing'],
    ),
  ],
  onDismiss: () {
    // Stop any speech recognition and playback owned by your app.
  },
);

Future<void> showVoiceIndicator() async {
  try {
    final shown = await FlutterCarplay.showVoiceControl(template: voice);
    if (!shown) return;

    final activated = await voice.activateState('processing');
    if (!activated) {
      // Do not start an operation that requires this indicator to be active.
      await FlutterCarplay.popModal();
      return;
    }
    // Perform the operation represented by the confirmed state.
    await FlutterCarplay.popModal();
  } on PlatformException catch (error) {
    print(error.message);
  }
}
```

Alternatively, call `FlutterCarplay.activateVoiceControlState(elementId: voice.uniqueId, identifier: 'processing')`. Activation applies only to the currently presented voice template. Unknown template or state identifiers return `false`.

CarPlay rate limits state changes and may ignore rapid requests. A `true` result means the native `activeStateIdentifier` matches the requested identifier immediately after activation; it does not acknowledge recognition or TTS. Handle `false` and avoid rapid transitions.

#### Action and navigation controls

This iOS 26.4 configuration adds an explicit microphone action and a Cancel navigation action. Declare the image in your app's `pubspec.yaml`; the callbacks are where your app owns permissions and audio lifecycle:

```dart
final controlledVoice = CPVoiceControlTemplate(
  voiceControlStates: [
    CPVoiceControlState(
      identifier: 'ready',
      titleVariants: ['Tap the microphone'],
      actionButtons: [
        CPButton(
          image: 'assets/microphone.svg',
          title: 'Microphone',
          onPress: () {
            // Request permissions, confirm the listening state, then capture.
          },
        ),
      ],
    ),
    CPVoiceControlState(
      identifier: 'listening',
      titleVariants: ['Listening'],
    ),
  ],
  trailingNavigationBarButtons: [
    CPBarButton(
      title: 'Cancel',
      onPress: () {
        // Stop audio immediately, even if modal dismissal later fails.
        FlutterCarplay.popModal();
      },
    ),
  ],
  onDismiss: () {
    // Release your recognizer, TTS and audio session.
  },
);

final shown = await FlutterCarplay.showVoiceControl(template: controlledVoice);
if (!shown) {
  // No audio operation should start after a rejected presentation.
  print('Voice control could not open.');
}
```

For a complete speech implementation rather than callback placeholders, use the [optional example](#optional-speech-example).

#### Results, dismissal and images

`showVoiceControl` returns the actual native presentation result. It returns `false` when disconnected, another modal is open or pending, or presentation is successfully cancelled. Invalid native payloads produce `invalid_argument`; native presentation errors produce `carplay_error`. Host rejection of an app category is reported through presentation completion. Dart constructors throw `ArgumentError` for invalid state or button definitions.

`onDismiss` runs once for native user dismissal, successful programmatic dismissal or cancellation, or disconnect. Rejected presentation and failed dismissal do not invoke it. If cancellation fails while the template remains visible, its ownership and controls remain available and dismissal can be retried. `FlutterCarplay.popModal()` returns `false` on failed native dismissal. Stop audio when cancellation begins, not only inside `onDismiss`, and handle background transitions and disconnects.

Images accept Flutter assets, file URLs and remote raster image URLs. Local asset SVGs, including nested action images, are rasterized before native presentation. File SVGs and remote SVGs are not rasterized. Presentation waits for all images; an image loading error fails presentation. State images are fitted within 150 by 150 points. `repeats` repeats an animated native image; it does not animate a static PNG or rasterized SVG.

#### Optional Speech Example

The core package has no speech recognition or TTS provider dependencies. The optional example composes `speech_to_text` and `flutter_tts` to recognize a short question and speak a local response, such as the time. Recognition may use the provider's remote services; on-device processing is not guaranteed.

Use the separate [`example/lib/voice_control_main.dart`](https://github.com/oguzhnatly/flutter_carplay/blob/v1.7.0/example/lib/voice_control_main.dart) entry point for an approved conversational app. It opens the voice interface when CarPlay launches, but recording starts only after an explicit microphone action, permission approval, successful presentation and a confirmed listening state. CarPlay displays generic activity states, never recognition or response text; transcripts and response text stay on the phone, and responses are spoken.

The default `example/lib/main.dart` and `Runner.entitlements` retain the parking category for the Point of Interest demo. Its phone Voice control button opens the optional speech page; that does not grant the parking category permission to record speech. Use the app category Apple approved.

The example includes `NSMicrophoneUsageDescription` and `NSSpeechRecognitionUsageDescription` in `example/ios/Runner/Info.plist`. Configure microphone and speech permissions on iPhone before driving. Errors and denied permissions are shown on the phone. Cancel, modal dismissal, background, disconnect and disposal trigger audio cleanup. Playback cleanup follows native completion or cancellation events, rather than treating a `speak()` method acknowledgement as completed playback.

Build the iOS 26.4 simulator configuration from the package checkout without changing the parking default:

```sh
cd example
flutter pub get
flutter build ios --config-only --simulator --debug --target lib/voice_control_main.dart
cd ios
pod install
xcodebuild -workspace Runner.xcworkspace -scheme Runner -configuration Debug \
  -sdk iphonesimulator FLUTTER_TARGET=lib/voice_control_main.dart \
  CARPLAY_ENTITLEMENTS_FILE=Conversational.entitlements
```

`CARPLAY_ENTITLEMENTS_FILE` selects the app target's `Runner/Conversational.entitlements`, which contains `com.apple.developer.carplay-voice-based-conversation`. It defaults to `Runner.entitlements` for the parking demo. Do not override `CODE_SIGN_ENTITLEMENTS` globally, because that also changes embedded frameworks. Device builds require an approved bundle identifier and matching provisioning profile. Use a navigation entitlement only for an approved navigation app.

The template does not provide Siri or hands-free activation, microphone audio or vehicle routing. Audio session ownership, interruptions, Bluetooth or USB behavior and car microphone selection belong to the speech provider and host integration. Simulator checks do not establish vehicle audio behavior. Validate it on a real host before relying on it. See the [example README](https://github.com/oguzhnatly/flutter_carplay/blob/v1.7.0/example/README.md) for provider lifecycle limitations and [Troubleshooting](Troubleshooting#voice-control-does-not-open-or-controls-are-unavailable) for common errors.

---

## Android Auto Templates

Android Auto uses `AA` models with `FlutterAndroidAuto`, not CarPlay's `CP` models. A compatible host renders the templates; it does not render arbitrary Flutter widgets. App category and Car App API level control availability. See [Android Auto Setup](Android-Auto-Setup).

### List Template (Android Auto)

```dart
final autoList = AAListTemplate(
  title: 'Home',
  sections: [
    AAListSection(
      title: 'Saved items',
      items: [
        AAListItem(
          title: 'Item 1',
          subtitle: 'Tap to open',
          onPress: (complete, item) => complete(),
        ),
      ],
    ),
  ],
  emptyViewTitleVariants: ['No saved items'],
);
await FlutterAndroidAuto.setRootTemplate(template: autoList);
```

Lists support section selection, browsable rows, toggles and trailing images. Use `androidAuto.updateListTemplateSections(elementId: autoList.uniqueId, sections: newSections)` on your retained `FlutterAndroidAuto` instance to update displayed sections; the model's `updateSections()` alone updates Dart collections.

### Grid Template (Android Auto)

```dart
final autoGrid = AAGridTemplate(
  title: 'Categories',
  buttons: [
    AAGridButton(
      titleVariants: ['Saved'],
      image: 'assets/saved.png',
      onPress: (complete, button) async {
        await complete();
      },
    ),
  ],
);
await FlutterAndroidAuto.push(template: autoGrid);
```

### Tab Bar Template (Android Auto)

Requires Car App API level 6 or later. Use two to four tabs. Older hosts display the first tab's content as a plain list; excess tabs are discarded by the native layer.

```dart
final autoTabs = AATabBarTemplate(
  tabs: [
    AAListTemplate(
      title: 'Home',
      tabTitle: 'Home',
      systemIcon: 'house.fill',
      sections: [
        AAListSection(items: [AAListItem(title: 'Welcome')]),
      ],
    ),
    AAGridTemplate(
      title: 'Browse',
      tabTitle: 'Browse',
      systemIcon: 'square.grid.2x2',
      buttons: [
        AAGridButton(titleVariants: ['Saved'], image: 'assets/saved.png'),
      ],
    ),
  ],
);
await FlutterAndroidAuto.setRootTemplate(template: autoTabs);
```

Use `autoTabs.updateTabs(newTabs)` to change the model, then `FlutterAndroidAuto.updateTabBarTemplates(template: autoTabs)` to send the update to the host.

### Alert Template (Android Auto)

Android Auto alerts are pushed full-screen `MessageTemplate` screens, not overlay modals. Only one alert can be active at a time.

```dart
await FlutterAndroidAuto.showAlert(
  template: AAAlertTemplate(
    title: 'Confirm',
    message: 'Continue with this action?',
    actions: [
      AAAlertAction(
        title: 'Cancel',
        style: AAAlertActionStyle.cancel,
        onPress: () => FlutterAndroidAuto.popModal(),
      ),
    ],
  ),
);
```

### Message Template (Android Auto)

```dart
final autoMessage = AAMessageTemplate(
  title: 'No saved places',
  message: 'Save places on your phone to access them here.',
);
await FlutterAndroidAuto.setRootTemplate(template: autoMessage);
await autoMessage.update(
  title: 'Saved places synced',
  message: 'Your saved places are now available.',
);
```

### Long Message Template (Android Auto)

```dart
final autoLongMessage = AALongMessageTemplate(
  title: 'Safety information',
  message: 'Keep your attention on the road. This screen provides longer '
      'information when the host permits it.',
);
await FlutterAndroidAuto.push(template: autoLongMessage);
```

Both message templates require nonempty messages and provide `update()` for existing screens.

### Pane Template (Android Auto)

`AAPaneTemplate` is the Android Auto equivalent for compact information screens. Rows are informational, not tappable; use actions for interaction.

```dart
final autoPane = AAPaneTemplate(
  title: 'Vehicle info',
  items: [AAPaneItem(title: 'Battery', detail: '82%')],
  actions: [
    AAPaneAction(
      title: 'Refresh',
      isPrimary: true,
      onPress: () {
        // Refresh the content.
      },
    ),
  ],
);
await FlutterAndroidAuto.push(template: autoPane);
```

Use `FlutterAndroidAuto.updatePaneTemplate(template: updatedPane)` with the same template identifier for updates. A loading pane has no rows; a non-loading pane needs at least one row. Up to two actions are supported, with at most one primary action. Android Auto Now Playing is provided by the media framework; see [Now Playing](Now-Playing).

---

## Navigation

CarPlay roots accept `CPTabBarTemplate`, `CPListTemplate`, `CPGridTemplate`, `CPInformationTemplate`, `CPPointOfInterestTemplate` and `CPSearchTemplate`. Push accepts the same screen types except the tab bar. Present alerts, action sheets and voice control through their dedicated modal methods. Voice control cannot be a root, tab or pushed screen. Category and host restrictions still apply.

### Push a Template

```dart
FlutterCarplay.push(template: newTemplate, animated: true);
```

### Pop Back

```dart
FlutterCarplay.pop(animated: true);
```

### Pop to Root

```dart
FlutterCarplay.popToRoot(animated: true);
```

### Pop Modal

```dart
FlutterCarplay.popModal(animated: true);
```

---

## SF Symbols (iOS)

For `systemIcon`, use [SF Symbols](https://developer.apple.com/sf-symbols/) names:

- `house.fill` — Home
- `magnifyingglass` — Search
- `gear` — Settings
- `person.fill` — Profile
- `heart.fill` — Favorites
- `list.bullet` — List
- `books.vertical` — Library
- `music.note` — Music

Browse all symbols in the SF Symbols app (free from Apple).
