# HAVocabularyKit

The words Home Assistant uses for its entities, as the server and the frontend spell them:

- `Domain` (`light`, `input_select`…), read from an entity id with `Domain(entityId:)`, and `Domain.State`;
- `Service`, the actions a card or a control performs (`turn_on`, `select_option`…);
- `DeviceClass`;
- the feature flags each kind of entity reports in `supported_features` (`FanFeature`, `MediaPlayerFeature`,
  `VacuumFeature`, `ClimateEntityFeature`…), each with `isSupported(by:)`;
- a thermostat's modes and its controls' state (`ClimateHvacMode`, `ClimateControlState`).

Foundation only, so anything that talks about entities can depend on it without a database or a UI framework.
Used by the [Home Assistant app for Apple platforms](https://github.com/home-assistant/iOS) and developed here.

```swift
.package(url: "https://github.com/bgoncal/HAVocabularyKit.git", from: "0.2.0")
```

## Tests

```sh
swift test
```

The snapshot tests write tables of every domain, action, device class and flag to `Tests/__Snapshots__`. To
record them again after a deliberate change, run with `SNAPSHOT_TESTING_RECORD=all`.

## Demo

`Examples/HAVocabularyKitDemo` is an app to browse the vocabulary: type an entity id to see its domain, turn a
`supported_features` number into flags and back. Open `HAVocabularyKitDemo.xcodeproj` (or `xcodegen generate` from
its `project.yml`) and run it in a simulator.
