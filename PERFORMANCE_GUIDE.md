# PERFORMANCE_GUIDE — Optimización en Moto G72 (Android 13)

- **Perfiles:** `ULTRA`, `BALANCED`, `SMOOTH`, `BATTERY`, `CUSTOM`.
- **Métricas reales monitorizadas:** Tiempo de frame (`FrameMetrics` / `Choreographer`), memoria heap utilizada (`Runtime.getRuntime()`), estado térmico (`PowerManager.currentThermalStatus` en API 29+) y nivel de batería (`BatteryManager`).
- **Mitigación automática:** Si `currentThermalStatus >= THERMAL_STATUS_MODERATE` o el nivel de batería es bajo en perfil adaptativo, se reducen partículas y radio de desenfoque.
