# PERMISSIONS_GUIDE — Permisos y Privacidad

| Permiso / Acceso | Uso | Tipo |
| :--- | :--- | :--- |
| `QUERY_ALL_PACKAGES` | Listar e iniciar aplicaciones instaladas en el launcher | Declaración Manifest |
| `BIND_NOTIFICATION_LISTENER_SERVICE` | Mostrar notificaciones en Notification Center y Dynamic Island | Acceso especial manual |
| `SYSTEM_ALERT_WINDOW` | Mostrar Dynamic Island sobre otras aplicaciones | Acceso especial opcional |
| `RECORD_AUDIO` | Entrada de voz push-to-talk en COMETOS AI | Runtime contextual |
| `CAMERA` | Control de linterna (`CameraManager.setTorchMode`) | Runtime contextual |

Ningún permiso runtime o especial se solicita al iniciar la aplicación por primera vez; todos se piden en contexto con explicación previa.
