# ANDROID_COMPATIBILITY — Límites y Compatibilidad

- **SDK mínimo:** API 26 (Android 8.0) | **Target SDK:** API 34 (Android 14) | **Dispositivo referencia:** Moto G72 (Android 13, API 33).
- **Blur nativo (`RenderEffect`):** Disponible desde API 31 (Android 12). En API < 31 o modo ahorro se emplea fallback mediante shaders/gradientes translúcidos.
- **Accesos directos del sistema:** Wi-Fi, Bluetooth, Datos móviles y NFC usan paneles oficiales (`Settings.Panel`) en Android 10+ para cumplir las restricciones de seguridad de Android.
- **Pantalla de bloqueo:** `LockScreenExperienceEngine` opera exclusivamente como vista interna del launcher; no sustituye el `Keyguard` del sistema.
