## 0.2.0

- **BREAKING**: migrated from `package:flutter/material.dart` to `package:material_ui/material_ui.dart`. Apps must use `material_ui` too: `material_ui` and `flutter/material` have separate `Theme`/`ThemeData` types, so the map would not pick up an app theme from `flutter/material`.
- Requires Dart `^3.13.0` and Flutter `>=3.47.0`.

## 0.1.2

- README: image links point at the `master` branch, so they show on pub.dev.

## 0.1.1

- Example is a single `example/main.dart`; macOS runner removed.
- `.pubignore` keeps tests, screenshots and tooling out of the package.

## 0.1.0

- `MetroMap` widget, vertical and horizontal.
- `layoutMetro`: pure-Dart layout of linked items by distance from the finish.
