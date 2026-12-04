# AI@Home: descargas públicas

Este repositorio contiene la página pública, instaladores y avisos de actualización. El código de la aplicación se mantiene en un repositorio privado separado.

- [Página del proyecto](https://mtnrs.github.io/AI-Home/)
- [Descargas](https://github.com/MTNRS/AI-Home-Downloads/releases)
- [Aplicación web](https://aihome-mtnrs.duckdns.org/app/)

## Estado y límites

El modelo propio es experimental: todavía no conversa ni programa de forma fiable. El chat requiere conexión, cuenta y saldo, y se ejecuta en el servidor. No se instala un modelo local de conversación. Los equipos voluntarios reciben parámetros y datos públicos temporales para trabajos de entrenamiento verificados; las conversaciones privadas no se incorporan automáticamente al entrenamiento.

Un token de entrada o salida consume un token de saldo. La parte no utilizada de la reserva se devuelve. La campaña distribuida actual es un experimento pequeño separado del modelo conversacional mayor; no garantiza mejoras en cada ronda. Los tokens son saldo interno sin valor monetario.

## Transición de las actualizaciones

Las versiones hasta Preview 34 apuntan a las releases del antiguo repositorio, ahora privado. Instala una vez Preview 35 o posterior desde este canal. Las siguientes actualizaciones usarán este repositorio público, con comprobación del tamaño y SHA-256 del instalador. Puedes desactivarlas en Ajustes.

El instalador directo todavía no tiene firma digital; Windows puede mostrar un aviso. Microsoft Store es un canal distinto. Las dependencias y sus licencias acompañan al instalador.

## Preview 40: escritorio multiplataforma

- Windows 10/11 x64: instalador con actualizaciones automáticas.
- macOS 15+ con Apple Silicon: DMG, sin notarización; instalación manual.
- Linux x64, glibc 2.35+: paquete tar.gz e instalador por usuario, sin sudo.

[Elegir descarga](https://mtnrs.github.io/AI-Home-Downloads/#descargar) · [Instalación y diferencias](https://mtnrs.github.io/AI-Home-Downloads/platforms.html)

En macOS/Linux las actualizaciones se descargan y verifican, pero requieren abrir el paquete para aplicarlas. La colaboración de estos paquetes usa CPU. El micrófono integrado sigue siendo de Windows; los otros sistemas pueden usar dictado del sistema y respuestas habladas locales. Las recompensas de entrenamiento se liberan solo para bloques aceptados con mejoras medidas y sin regresiones.

## Preview 42: atajos de Mac y tokens de bienvenida

Mac usa Command (⌘) en buscar, guardar, nueva conversación y ajustes. Windows/Linux conservan Ctrl. Todas las cuentas reciben una sola vez 1.000.000 de tokens de bienvenida; también las existentes. No se repite al iniciar sesión ni vincular proveedores. El bono no representa trabajo de cómputo y ya está activo en el servidor. No hay nuevos pesos del modelo publicados.

## Preview 43: trackpad

Desplazamiento de precisión en chat, navegación y ajustes; panorámica horizontal y vertical del grafo de memoria, zoom con Command (Mac) o Control (Windows/Linux), botones + / − / Centrar. No incluye pellizco nativo. Verificación con trackpad físico de Mac pendiente. Sin cambios en pesos del modelo.
