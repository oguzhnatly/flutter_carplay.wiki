# Flutter CarPlay & Android Auto

Welcome to the **flutter_carplay** wiki! This package brings CarPlay and Android Auto support to your Flutter apps.

## Quick Links

| Topic | Description |
|-------|-------------|
| [Getting Started](Getting-Started) | Installation and basic setup |
| [iOS Setup](iOS-Setup) | CarPlay entitlements, Info.plist, SceneDelegate |
| [Android Auto Setup](Android-Auto-Setup) | Android Auto configuration |
| [Templates](Templates) | CarPlay and Android Auto template examples |
| [Search Template](Templates#search-template) | Native CarPlay search and result callbacks |
| [Voice Control Template](Templates#voice-control-template) | Modal voice states and optional conversational example |
| [Now Playing](Now-Playing) | Audio app integration |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |
| [FAQ](FAQ) | Frequently asked questions |
| [Contributing](Contributing) | How to contribute |

## Supported Templates

### CarPlay (iOS)
- ✅ [Tab Bar Template](Templates#tab-bar-template)
- ✅ [List Template](Templates#list-template)
- ✅ [Grid Template](Templates#grid-template)
- ✅ [Alert Template](Templates#alert-template)
- ✅ [Action Sheet Template](Templates#action-sheet-template)
- ✅ [Information Template](Templates#information-template)
- ✅ [Point of Interest Template](Templates#point-of-interest-template)
- ✅ [Now Playing Template](Now-Playing)
- ✅ [Search Template](Templates#search-template)
- ✅ [Voice Control Template](Templates#voice-control-template) (modal only)
- 🚧 Map Template (planned)

The app category Apple approved determines template availability. Basic CarPlay support requires iOS 14. Voice action buttons and navigation bar controls require iOS 26.4 and Xcode 26.4 or later; conversational apps also need the approved conversational entitlement. Voice templates do not provide speech recognition, TTS, Siri activation or microphone routing.

### Android Auto
- ✅ [List Template](Templates#list-template-android-auto)
- ✅ [Grid Template](Templates#grid-template-android-auto)
- ✅ [Tab Bar Template](Templates#tab-bar-template-android-auto) (Car App API level 6 or later)
- ✅ [Alert Template](Templates#alert-template-android-auto)
- ✅ [Message Template](Templates#message-template-android-auto)
- ✅ [Long Message Template](Templates#long-message-template-android-auto)
- ✅ [Pane Template](Templates#pane-template-android-auto)
- ✅ [Now Playing](Now-Playing) through the Android media framework, not a package-rendered template

Android Auto uses separate `AA` models and a compatible Android Auto host. It does not turn the normal Flutter UI into Android Automotive OS templates.

## Resources
- 📦 [pub.dev package](https://pub.dev/packages/flutter_carplay)
- 🐛 [Issue tracker](https://github.com/oguzhnatly/flutter_carplay/issues)
- 💬 [Discord community](https://discord.gg/Xz6WVezFfh)
- 📖 [Apple CarPlay Documentation](https://developer.apple.com/carplay/)
- 📖 [Android Auto Documentation](https://developer.android.com/training/cars)

## Version

Current release: **[v1.7.0](https://github.com/oguzhnatly/flutter_carplay/releases/tag/v1.7.0)**

Requires Flutter **3.44.0 or later** and Dart **3.12.0 or later**, unchanged from v1.6.6. See [Getting Started](Getting-Started) for installation and [the changelog](https://github.com/oguzhnatly/flutter_carplay/blob/v1.7.0/CHANGELOG.md) for release details.