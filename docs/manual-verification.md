# Manual verification

Run `flutter pub get`, `flutter analyze` and `flutter test` locally before starting an emulator. Record actual results and device details; this checklist does not imply passing tests.

| Scenario | Expected result |
| --- | --- |
| Open app | Categories tab is selected |
| Open a cuisine and a meal | Recipe detail shows ingredients and steps |
| Tap favorite star | Star changes and addition snackbar appears |
| Open Favorites tab | Selected meal appears |
| Remove favorite | Meal disappears from Favorites |
| Enable vegan filter | Category results exclude non-vegan meals |
| Enable vegan and gluten-free filters | Results satisfy both flags |
| Disable all filters | Category browsing returns to unfiltered data |
| Restart process | Session-only favorites and filters reset |

Also inspect small-screen layouts, empty categories after filtering, and slow or unavailable network images. Dietary flags are sample data and are not a medical or allergy-safety guarantee.
