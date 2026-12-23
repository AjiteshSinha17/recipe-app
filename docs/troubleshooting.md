# Troubleshooting and CI

## Dependency or SDK errors

Run `flutter --version`, `flutter doctor -v` and `flutter pub get`. The package declares Dart `^3.6.0`; use a compatible Flutter SDK. Do not upgrade dependencies blindly to resolve a local SDK mismatch.

## Images and fonts

The cooking screen uses `FadeInImage` with a transparent placeholder and `NetworkImage(food.imageUrl)`. Check connectivity and the source URL when images fail. Google Fonts is used for the Lato theme. Test slow and offline conditions separately; a placeholder is not an offline cache or an error handler.

## CI observations

The existing `.github/workflows/deno.yml` runs Deno lint and tests on master pushes and pull requests targeting master. It does not establish Flutter build or test health.

For a future reviewed Flutter workflow, use a compatible Flutter SDK, then run `flutter pub get`, `flutter analyze` and `flutter test`. Add a platform build only when required and after checking available CI minutes. Do not interpret a Deno check as Flutter validation.

No workflow changes or CI execution are part of this documentation update.
