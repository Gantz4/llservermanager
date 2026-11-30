# Historial de cambios

Todas las versiones publicadas de **LL Server Manager**, de la más nueva a la más antigua.
La app avisa sola cuando hay una versión nueva. Tus servidores y ajustes se conservan al actualizar.

<!--
  CÓMO AÑADIR UNA VERSIÓN NUEVA
  1. Copia la plantilla de abajo y pégala justo debajo de esta nota (encima de la última versión).
  2. Cambia el número, la fecha y la lista de cambios.
  3. En GitHub crea un Release con la etiqueta v<número> (por ejemplo v2.6.1),
     adjunta el instalador LLServerManager_Setup_<número>.exe y pega el mismo texto en la descripción.

  ## [X.Y.Z] - AAAA-MM-DD
  ### ✨ Nuevo
  - ...
  ### 🔧 Mejorado
  - ...
  ### 🐞 Corregido
  - ...
-->

## [2.6.0] - Primera versión estable

La primera versión pública de LL Server Manager. Crea y gestiona servidores de **Palworld** y **Hytale** sin comandos.

### 🎮 Juegos
- **Palworld**: instalación y actualización automáticas con SteamCMD (sin cuenta de Steam), todos los ajustes del mundo con formularios y gestión de jugadores (expulsar, banear, anuncios) mediante la API REST.
- **Hytale**: descarga con el descargador oficial, ayuda para instalar Java 25, inicio de sesión del servidor paso a paso, mods, mundos y configuración avanzada.

### ✨ Funciones
- Asistente para crear servidores: juego, nombre y disco de destino, con el espacio libre de cada unidad.
- Panel con el estado de cada servidor, jugadores conectados y uso de CPU, RAM, red y discos en tiempo real.
- Consola en directo, con errores y avisos resaltados y comandos.
- Diagnóstico: detecta problemas en los registros, los explica y ofrece arreglos automáticos.
- Red y acceso: conexión mediante playit.gg, un VPS propio (frp) o directa con UPnP.
- Copias de seguridad automáticas y manuales, con restauración en un clic.
- Automatización: reinicios programados, avisos a los jugadores y arranque con Windows.
- Integración con Discord.
- Gestor de mods.
- Panel remoto para controlar los servidores desde otro dispositivo de tu red.
- Alertas, estadísticas por servidor y ayuda integrada en español con recorrido guiado (F1).
- Instalador que permite elegir la carpeta de instalación y conserva tus datos al actualizar.
