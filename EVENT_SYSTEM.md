# EVENT_SYSTEM — Contrato de `CometosEventBus`

`CometosEventBus` utiliza `MutableSharedFlow<CometosEvent>` con `extraBufferCapacity = 64` para evitar bloqueos en el hilo principal.
Eventos principales: `ThemeChanged`, `WallpaperChanged`, `PerformanceProfileChanged`, `IslandActivityStarted`, `IslandActivityEnded`, `NotificationReceived`, `ControlCenterOpened`, `ControlCenterClosed`, `AssistantStateChanged`, `SettingsUpdated`, `ApplicationInstalled`, `ApplicationRemoved`, `DeviceConfigurationChanged`.
