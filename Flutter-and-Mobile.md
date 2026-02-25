# Flutter and Mobile

Module: `scripts/bootstrap/modules/technologies/flutter.sh`

## Installed stack

- `flutter` (cask)
- `android-commandlinetools` (cask)
- `android-studio` (cask)
- `google-chrome` (cask)
- `cocoapods` (formula)

## Behavior

- Runs `flutter --version`
- Disables Flutter analytics by default

## Verification

```bash
flutter doctor -v
```

Expected result: `No issues found!`
