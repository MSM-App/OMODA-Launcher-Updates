# OMODA Launcher 0.1.67 — beta files

Предварительные сборки для ручного скачивания и тестирования. Это **не GitHub Release** и не стабильный релиз.

## Файлы

- [OMODA_Launcher_0.1.67-debug.apk](https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/beta/0.1.67/OMODA_Launcher_0.1.67-debug.apk) — приложение, versionCode 68 / versionName 0.1.67.
- [VehicleDiagnostics.jar](https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/beta/0.1.67/VehicleDiagnostics.jar) — отдельный OTA-модуль диагностики автомобиля (read-only).
- [SHA256SUMS.txt](https://github.com/MSM-App/OMODA-Launcher-Updates/blob/main/beta/0.1.67/SHA256SUMS.txt) — контрольные суммы файлов.

## Установка и обновление компонентов

1. Скачайте APK и установите его поверх предыдущей версии лаунчера.
2. APK 0.1.67 по умолчанию использует Beta-канал обновлений, если пользователь ранее не выбрал собственный URL.
3. Откройте **О программе → Проверить обновления**. После проверки нажмите **«Скачать и применить»** — лаунчер загрузит VehicleDiagnostics.jar и остальные файлы из OTA-манифеста.
4. Чтобы получить следующие версии модулей, повторите проверку обновлений. Переустанавливать APK для обновления JAR не требуется.

Обновление компонентов запускается пользователем через экран обновлений; автоматическая фоновая проверка при каждом старте не заявляется.

## Проверка

Загрузка модуля и открытие экрана диагностики проверены на Android-эмуляторе emulator-5554. Проверка на реальном автомобиле ещё не заявляется.

Это предварительная beta-сборка, а не стабильный релиз. GitHub Releases и стабильный OTA-манифест manifests/stable.json не изменялись.
