# MODULE_INTEGRATION — Comunicación entre Módulos

Los módulos no se referencian directamente de forma circular; se coordinan mediante `CometosEventBus`:
- `SettingsUpdated` -> Notifica a `LiquidGlassEngine`, `DynamicIslandEngine` y `CometosPerformanceEngine`.
- `PerformanceProfileChanged` -> Ajusta calidad de blur, partículas y tasa de refresco de animaciones.
- `NotificationReceived` -> Enruta eventos autorizados hacia `NotificationCenterEngine` y `DynamicIslandEngine`.
- `AssistantStateChanged` -> Coordina UI de `CometosAIEngine` y cápsula de Dynamic Island.
