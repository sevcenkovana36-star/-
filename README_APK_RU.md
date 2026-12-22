# Сборка APK: Дима Кеша и Бобочка Егор 3D

Внутри этого архива лежит готовый Android Studio проект с актуальной 3D-версией игры (`app/src/main/assets/index.html`).

## Как собрать готовый `.apk` за 2 минуты
1. Распакуй архив `DimaKeshaAndroidAPK.zip`.
2. Открой папку в **Android Studio** (File → Open).
3. Дождись синхронизации Gradle.
4. Нажми **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Готовый файл появится в `app/build/outputs/apk/debug/app-debug.apk` — скопируй на Android и установи!

> Примечание: в облачной среде недоступны Android SDK и Gradle, поэтому напрямую бинарный `.apk` не компилируется. Этот проект полностью готов к сборке в один клик.
> Для реального входа Google Play Games (Play Games Services v2) добавь свой App ID в Google Play Console и подключи `com.google.android.gms:play-services-games-v2`.
