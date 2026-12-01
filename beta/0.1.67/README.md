# OMODA Launcher 0.1.67 — beta files

Предварительные сборки для ручного скачивания и тестирования. Это **не GitHub Release** и не стабильный релиз.

## Файлы

- [OMODA_Launcher_0.1.67-debug.apk](https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/beta/0.1.67/OMODA_Launcher_0.1.67-debug.apk) — приложение, versionCode 68 / versionName 0.1.67.
- [VehicleDiagnostics.jar](https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/beta/0.1.67/VehicleDiagnostics.jar) — отдельный OTA-модуль диагностики автомобиля (read-only).
- [SHA256SUMS.txt](https://github.com/MSM-App/OMODA-Launcher-Updates/blob/main/beta/0.1.67/SHA256SUMS.txt) — контрольные суммы файлов.

## Установка для тестирования

1. Скачайте APK и установите его поверх предыдущей версии лаунчера.
2. VehicleDiagnostics.jar — отдельный компонент. Для загрузки модулем лаунчера файл должен находиться во внутреннем каталоге приложения files/ota_assets/code/vehicle_diagnostics.jar.
3. **Автоматическая OTA-загрузка JAR пока не включена:** действующий manifests/beta.json намеренно не изменён. Для включения OTA потребуется отдельное обновление манифеста.

Проверка загрузки модуля и экрана диагностики выполнена на Android-эмуляторе emulator-5554. Проверка на реальном автомобиле ещё не заявляется.

GitHub Releases, теги и действующие OTA-манифесты manifests/beta.json и manifests/stable.json этой загрузкой не изменялись.
