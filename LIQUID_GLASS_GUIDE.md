# LIQUID_GLASS_GUIDE — Sistema de Diseño Visual

## Variantes de material (`GlassMaterialRegistry`)
1. **Clear:** Alta transparencia, borde especular fino, ideal sobre fondos oscuros.
2. **Frosted:** Difuminado medio con tinte neutro para tarjetas y contenedores.
3. **Ultra:** Mayor densidad y contraste para paneles superpuestos (Control Center, menús).
4. **Dark:** Base oscura translúcida para entornos con alto brillo de fondo.
5. **Adaptive:** Ajusta opacidad y desenfoque automáticamente según el perfil de rendimiento y tema del sistema.
6. **Minimal:** Sin desenfoque costoso; usa gradientes y bordes sutiles para máximo rendimiento.
7. **Custom:** Parámetros persistentes definidos por el usuario en Glass Preview Studio.

## Degradación elegante y accesibilidad
- En Android 12+ (`API 31+`) con perfil `ULTRA` o `BALANCED`, se habilita `RenderEffect` cuando corresponde; en dispositivos con `BATTERY` o `SMOOTH` o con `Reduce Motion` activo, se sustituye por capas de gradiente translúcido sin costo de GPU extra.
- Todos los contenedores respetan escala tipográfica (`sp`), TalkBack y contraste mínimo legible.
