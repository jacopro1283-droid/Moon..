# SYSTEM_ARCHITECTURE — COMETOS OS V2

```
+-------------------------------------------------------------------+
|                        UI Layer (Jetpack Compose)                 |
|  Intro | Home | Drawer | Island | ControlCenter | AI | Settings   |
+---------------------------------+---------------------------------+
                                  |
+---------------------------------v---------------------------------+
|                     CometosSystemCore & EventBus                  |
|   CometosEventBus (SharedFlow) | UnifiedErrorHandler | Lifecycle  |
+---------------------------------+---------------------------------+
                                  |
+---------------------------------v---------------------------------+
|                   AndroidSystemBridge & Adaptation                |
| PackageManager | MediaSession | AppWidgetHost | Settings.Panel    |
+-------------------------------------------------------------------+
```
