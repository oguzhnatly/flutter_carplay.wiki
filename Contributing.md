# Contributing

We welcome contributions to flutter_carplay! Here's how to get started.

## Ways to Contribute

- 🐛 **Report bugs**: Open an issue with reproduction steps
- 💡 **Suggest features**: Open an issue with your idea
- 📖 **Improve docs**: Edit wiki pages or README
- 🔧 **Submit PRs**: Fix bugs or add features

## Development Setup

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/flutter_carplay.git
cd flutter_carplay
```

### 2. Set Up the Example App

```bash
cd example
flutter pub get
cd ios && pod install && cd ..
```

### 3. Run the Example

```bash
flutter run
```

Then open CarPlay Simulator in Xcode (I/O → External Displays → CarPlay).

## Project Structure

```
flutter_carplay/
├── lib/                     # Dart code
│   ├── flutter_carplay.dart # Main exports
│   └── models/              # Template models
├── ios/                     # iOS native code
│   └── Classes/
│       ├── models/          # Swift template implementations
│       └── SwiftFlutterCarplayPlugin.swift
├── android/                 # Android native code
└── example/                 # Example app
```

## Making Changes

### Dart Changes

Edit files in `lib/`. The package uses a JSON-based communication layer between Dart and native code.

### iOS (Swift) Changes

Edit files in `ios/Classes/`. Key files:
- `SwiftFlutterCarplayPlugin.swift` — Main plugin entry point
- `FlutterCarPlaySceneDelegate.swift` — CarPlay scene handling
- `models/*.swift` — Template implementations

### Android (Kotlin) Changes

Edit files in `android/src/main/kotlin/`. Android Auto support is newer, so there's more room for contributions here.

## Submitting a PR

1. **Create a branch**: `git checkout -b feature/my-feature`
2. **Make your changes**
3. **Test thoroughly**: Test on CarPlay Simulator and ideally a real device
4. **Update docs**: Update README/wiki if needed
5. **Submit PR**: Describe what you changed and why

### PR Checklist

- [ ] Code follows existing style
- [ ] No breaking changes (or clearly documented)
- [ ] Tested on CarPlay Simulator
- [ ] Updated CHANGELOG.md
- [ ] Updated README if adding features

## Code Style

- **Dart**: Follow [Effective Dart](https://dart.dev/guides/language/effective-dart)
- **Swift**: Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- **No dashes in strings**: Project preference (use other punctuation)

## Testing

### CarPlay Simulator

1. Run the example app on iOS Simulator
2. Open CarPlay: **I/O → External Displays → CarPlay**
3. Test your changes

### Real Device

For the most accurate testing:
1. Run on a physical iPhone
2. Connect to a CarPlay-enabled vehicle or aftermarket unit

## Common Contribution Areas

### Good First Issues

Look for issues labeled `good first issue` on GitHub.

### Needed Features

- Map Template support
- Search Template support
- Voice Control integration
- More Android Auto templates
- Better error handling

### Documentation

- Wiki improvements
- Code comments
- Example app expansion

## Questions?

- Open a [Discussion](https://github.com/oguzhnatly/flutter_carplay/discussions)
- Join [Discord](https://discord.gg/Xz6WVezFfh)
- Ping @oguzhnatly on the PR

## Contributors

Thanks to everyone who has contributed:

- [@EArminjon](https://github.com/EArminjon) — Android Auto, major features
- [@vanlooverenkoen](https://github.com/vanlooverenkoen) — Now Playing, bug fixes
- [@APIUM](https://github.com/APIUM) — sectionIndexEnabled, URI encoding fix
- [@snipd-mikel](https://github.com/snipd-mikel) — Various improvements
- [And many more!](https://github.com/oguzhnatly/flutter_carplay/graphs/contributors)

Your name could be here! 🚀
