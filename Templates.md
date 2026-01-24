# Templates

This page covers all available templates in flutter_carplay.

## Table of Contents

- [Tab Bar Template](#tab-bar-template)
- [List Template](#list-template)
- [Grid Template](#grid-template)
- [Alert Template](#alert-template)
- [Action Sheet Template](#action-sheet-template)
- [Information Template](#information-template)
- [Point of Interest Template](#point-of-interest-template)

---

## Tab Bar Template

The root template for apps with multiple sections. Supports up to 4 tabs (5 with Now Playing).

```dart
final tabBar = CPTabBarTemplate(
  templates: [
    CPListTemplate(
      sections: [...],
      title: 'Home',
      systemIcon: 'house.fill',
    ),
    CPListTemplate(
      sections: [...],
      title: 'Browse',
      systemIcon: 'magnifyingglass',
    ),
    CPListTemplate(
      sections: [...],
      title: 'Library',
      systemIcon: 'books.vertical',
    ),
    CPListTemplate(
      sections: [...],
      title: 'Settings',
      systemIcon: 'gear',
    ),
  ],
);

FlutterCarplay.setRootTemplate(rootTemplate: tabBar, animated: true);
```

### Updating Tabs

```dart
// Update the templates in a tab bar
tabBar.updateTemplates([...newTemplates]);
```

---

## List Template

The most common template. Displays scrollable lists of items.

```dart
final listTemplate = CPListTemplate(
  sections: [
    CPListSection(
      header: 'Section Header',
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
  // New in v1.2.4: Hide section index letters
  sectionIndexEnabled: false,
);
```

### List Item Properties

```dart
CPListItem(
  text: 'Title',                    // Required
  detailText: 'Subtitle',           // Optional
  image: 'assets/icon.png',         // Optional, asset or URL
  playbackProgress: 0.5,            // 0.0 to 1.0, shows progress bar
  isPlaying: true,                  // Shows playing indicator
  isEnabled: true,                  // Grays out if false
  onPress: (complete, item) {},     // Tap handler
)
```

### Updating Sections

```dart
// Update sections without recreating the template
listTemplate.updateSections([...newSections]);
```

---

## Grid Template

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

## Alert Template

Modal alert with title and action buttons.

```dart
FlutterCarplay.showAlert(
  template: CPAlertTemplate(
    titleVariants: ['Are you sure?', 'Confirm'],
    actions: [
      CPAlertAction(
        title: 'Yes',
        style: CPAlertActionStyles.destructive,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
          // Handle confirm
        },
      ),
      CPAlertAction(
        title: 'Cancel',
        style: CPAlertActionStyles.cancel,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
    ],
  ),
);
```

---

## Action Sheet Template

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
        style: CPAlertActionStyles.cancel,
        onPress: () {
          FlutterCarplay.popModal(animated: true);
        },
      ),
    ],
  ),
);
```

---

## Information Template

Displays information with labeled items. Good for details screens.

```dart
final infoTemplate = CPInformationTemplate(
  title: 'Details',
  layout: CPInformationTemplateLayout.leading,
  items: [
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

## Point of Interest Template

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

## Navigation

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
