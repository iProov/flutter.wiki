## Upgrading to v2.0

### Migrate from callback to `Stream<IProovEvent>`

The iProov SDK now returns a `Stream<IProovEvent>` instead of having a `Function(IProovEvent)` callback.

This means you can now use iProov more idiomatically from Dart, with better integration into the Dart/Flutter ecosystem, enabling, for example, direct usage with [`StreamBuilder`](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html).

**Old API:**

```dart
IProov.launch(streamingUrl: '< YOUR STREAMING URL', token: '< YOUR TOKEN >', callback: (event) {
  ...
});
```

**New API:**

```dart
final stream = IProov.launch(streamingUrl: '< YOUR STREAMING URL', token: '< YOUR TOKEN >');

stream.listen((event) {
  ...
});
```

### Migrate `Options` to new structure

`Options` are now built via `const` constructors rather than setting properties on a mutable object.

**Old API:**

```dart
final options = Options();
options.ui.title = 'Example';
options.ui.floatingPromptEnabled = true;
options.ui.genuinePresenceAssurance.autoStartDisabled = true;
options.ui.genuinePresenceAssurance.notReadyTintColor = Colors.grey;
options.ui.genuinePresenceAssurance.readyTintColor = Colors.green;
options.ui.genuinePresenceAssurance.progressBarColor = Colors.blue;
```

**New API:**

```dart
const options = Options(
    ui: UiOptions(
        title: 'Example',
        floatingPromptEnabled: true,
        genuinePresenceAssurance: GenuinePresenceAssuranceUiOptions(
            autoStartDisabled: true,
            notReadyTintColor: Colors.grey,
            readyTintColor: Colors.green,
            progressBarColor: Colors.blue)));
```

### Rename `IProovEventProgress` to `IProovEventProcessing`

`IProovEventProgress` is now renamed to `IProovEventProcessing` to better align with our other SDKs. Its properties and behavior remain unchanged.

**Old API:***

```dart
if (event is IProovEventProgress) {
  final progress = event.progress;
  final message = event.message;
}
```

**New API:***

```dart
if (event is IProovEventProcessing) {
  final progress = event.progress;
  final message = event.message;
}
```