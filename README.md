# Apps by @stephenjoy98

> **Moved.** The list now lives in [app-common](https://github.com/stephenjoy98/app-common)
> (`common/src/main/assets/apps/`), the one shared repo for every app. This copy is **frozen**: app versions released
> before 2026-12-13 (Toolkit 0.4.0, Mycopi 1.3.0, Location Ticker 2.73.0, Cookbook Recipes 1.1.0 and older) still read
> it, so leave it in place until those are updated, then it can be archived. Don't add new apps here.

The list of Android apps built by [@stephenjoy98](https://github.com/stephenjoy98). Every app fetches
[`apps.json`](apps.json) and shows it at the bottom of its About page: apps you have installed under **My apps**
(tap to open), the others under **More apps** (tap for what it does, its GitHub releases, and Install).

| App | What it does | Releases |
| --- | --- | --- |
| <img src="icons/location-ticker.png" width="48"> Location Ticker | A heatmap of everywhere you've been | [heat-map](https://github.com/stephenjoy98/heat-map/releases) |
| <img src="icons/mycopi.png" width="48"> Mycopi | Pictures for contacts without one | [mycopi](https://github.com/stephenjoy98/mycopi/releases) |
| <img src="icons/cookbook-recipes.png" width="48"> Cookbook Recipes | Your recipes, saved from anywhere | [recipes](https://github.com/stephenjoy98/recipes/releases) |
| <img src="icons/toolkit.png" width="48"> Toolkit | Small, private tools for your phone | [toolkit](https://github.com/stephenjoy98/toolkit/releases) |

## Adding an app

Add an entry to `apps.json` and a 256×256 PNG to `icons/` (full-bleed square, the app's adaptive icon cropped to its
safe zone; the app rounds the corners). Fields:

- `id`: short unique name; `name`; `package`: the Android application id (used to tell whether it's installed).
- `summary`: one line; `description`: a short paragraph for the details sheet.
- `icon`: path in this repository (apps load it from `https://raw.githubusercontent.com/stephenjoy98/apps/main/<icon>`).
- `repo`: `owner/name` on GitHub; Install takes the newest stable release (`releases/latest`) and downloads the asset
  whose name matches the regular expression `apk`.

Keep `"version": 1` unless the format changes in a way older apps can't read; apps ignore fields they don't know.
The repository must be public so apps can read it without signing in.
