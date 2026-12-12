# CalendarWatchFace

Готовый проект циферблата на базе **Watch Face Format (WFF)** с цифровым временем (24 часа), календарём на 2 недели, подсветкой текущей даты красным кружком и режимом AOD (время + красный кружок с датой на том же месте).

## Содержимое архива
- `.github/workflows/build.yml` — автоматическая сборка и подпись APK через `aapt2`, `zipalign` и `apksigner`.
- `app/src/main/AndroidManifest.xml` — манифест Wear OS циферблата.
- `app/src/main/res/values/strings.xml` — название циферблата (`OP 2-Week Calendar`).
- `app/src/main/res/drawable/preview_watchface.xml` — векторный ресурс.
- `app/src/main/res/raw/watchface.xml` — разметка и логика циферблата.
