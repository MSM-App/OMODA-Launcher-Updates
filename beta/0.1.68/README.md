# OMODA Launcher 0.1.68 — beta

Базовый APK версии 0.1.68 (versionCode 69):
- Универсальный API расширения центрального интерфейса (API v2) для OTA JAR-модулей.
- Индикаторы Wi-Fi и мобильной сети / SIM в верхней полосе центрального виджета.
- Обновлённое управление главным лаунчером (RoleManager / Home settings).
- Клавиатурный помощник (TAB / ENTER / BACK) поверх системных окон (`NavKeyAccessibilityService` + `FloatingKeyPanel`).
- Доработанный OTA-загрузчик (отключение кэша манифеста, дельта-обновление, изолированный Safe Mode).

- Скачать OMODA_Launcher_0.1.68-debug.apk:
  https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/beta/0.1.68/OMODA_Launcher_0.1.68-debug.apk
- Контрольная сумма APK находится в SHA256SUMS.txt.

## ADB-пакет для Windows

[Скачать ADB-пакет выдачи разрешений](https://raw.githubusercontent.com/MSM-App/OMODA-Launcher-Updates/main/tools/OMODA_Launcher_ADB_Permissions.zip)

Архив отдельный, APK лаунчера в него не входит. BAT запускается на Windows после установки APK и авторизованного ADB-подключения к магнитоле. Пакет выдаёт SYSTEM_ALERT_WINDOW, включает NavKeyAccessibilityService для TAB / ENTER / BACK, сохраняет ранее включённые специальные возможности и проверяет девять пунктов настройки.
