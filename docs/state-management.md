# State management

`main.dart` wraps the app in `ProviderScope`. `TabScreen` watches `filteredMealProvider` for category browsing and `FavMeal` for the favorites tab.

## Data flow

- `mealProvider` exposes `dummyMeals` from `lib/data/dummy_data.dart`.
- `filtersProvider` stores four boolean dietary flags. `setFilter` copies the map before replacing one flag.
- `filteredMealProvider` watches both providers and retains meals satisfying every active flag. For n meals and four fixed flags, filtering takes O(n) time and O(n) worst-case output space.
- `FavMeal` stores a list of meals. `toggleFavMeal` returns true on addition and false on removal. The cooking screen watches the list and uses the return value to display a snackbar.

## Maintenance considerations

Favorites use object membership for detection but IDs for removal. If the dataset later creates new instances with the same ID, consider consistent ID-based membership. `Meal` does not override equality in the inspected model. `setFilters` expects a complete map because the derived provider uses non-null assertions. Neither provider persists state across process restarts.

These are source observations, not implemented fixes.
