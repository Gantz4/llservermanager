# Historial de cambios

Todas las versiones publicadas de **LL Server Manager**, de la más nueva a la más antigua.
La app avisa sola cuando hay una versión nueva. Tus servidores y ajustes se conservan al actualizar.

<!--
  CÓMO AÑADIR UNA VERSIÓN NUEVA
  1. Copia la plantilla de abajo y pégala justo debajo de esta nota (encima de la última versión).
  2. Cambia el número, la fecha y la lista de cambios.
  3. En GitHub crea un Release con la etiqueta v<número> (por ejemplo v2.4.0),
     adjunta el instalador LLServerManager_Setup_<número>.exe y pega el mismo texto en la descripción.

  ## [X.Y.Z] - AAAA-MM-DD
  ### ✨ Nuevo
  - ...
  ### 🔧 Mejorado
  - ...
  ### 🐞 Corregido
  - ...
-->

## [2.6.2] - 2026-12-04

### ✨ Nuevo
- **Servidores de Valheim** con SteamCMD: mundo, contraseña, público, crossplay y dificultad; admins, baneos y permitidos por SteamID; apagado que guarda el mundo.
- **Mods de Thunderstore para Valheim** con BepInEx automático, e instalación de **packs** por código de perfil de r2modman o modpack de Thunderstore (mismas versiones que tus amigos).

### 🐞 Corregido
- **Project Zomboid**: el túnel de playit.gg ahora se crea con descripción y con los dos puertos UDP que necesita; antes nadie podía entrar por la IP de la app.

## [2.6.1]

### 🔧 Mejorado
- Al eliminar un servidor puedes enviar también su carpeta a la Papelera.
- Modpacks de Minecraft: botón **Quitar modpack**, y al instalar otro el anterior se quita solo (con copia).

### 🐞 Corregido
- Clave de CurseForge rechazada (403) con claves válidas.
- La pantalla de problemas ya no parpadea y no guarda errores de arranques anteriores.

> Las versiones 2.4 a 2.6.0 (Minecraft, Project Zomboid, actualizaciones automáticas, temas…) están en [Releases](https://github.com/Gantz4/llservermanager/releases).

## [2.3.1] - Primera versión estable

Crea y gestiona servidores de **Palworld** y **Hytale** en tu PC, sin comandos ni archivos raros.

### 🎮 Juegos
- **Palworld**: instalación y actualización automáticas con SteamCMD (sin cuenta de Steam). Las más de 120 opciones del mundo están en 11 categorías, con buscador y ajustes rápidos (Casual, Normal, Difícil, Hardcore…). Puedes ver jugadores, expulsar, banear y enviar anuncios.
- **Hytale**: descarga con el descargador oficial e inicio de sesión del servidor paso a paso. Incluye:
  - Configuración avanzada (mundos, lista blanca, permisos, memoria).
  - Pestaña **Mundos**: semilla, PvP, mundo por defecto y copias por mundo.
  - Jugadores con OP, lista blanca, expulsar y banear.
  - Mods de CurseForge con buscador, dependencias automáticas y auto-actualización.

### ✨ Funciones
- **Asistente** para crear servidores en pocos clics.
- **Panel en tiempo real**: estado, jugadores, CPU, RAM y red.
- **Consola en vivo** con errores resaltados.
- **Diagnóstico**: detecta problemas y ofrece arreglos automáticos.
- **Red y acceso**: tus amigos se conectan con playit.gg o tu propio VPS sin ver tu IP, o directo con UPnP.
- **Copias de seguridad** automáticas antes de cada actualización, más copias manuales con restauración en un clic.
- **Apagado limpio**: guarda el mundo antes de detener o reiniciar.
- **Automatización**: reinicios programados con avisos a los jugadores (10, 5 y 1 minuto antes).
- **Discord**:
  - avisos de encendido, apagado y caídas;
  - quién entra y sale;
  - panel de estado;
  - comandos `/estado`, `/jugadores`, `/iniciar`, `/detener` y `/reiniciar`.
- **Estadísticas**: jugadores conectados, ranking por tiempo jugado y horas con más gente.
- **Perfiles de configuración**: guárdalos, cópialos a otros servidores y vuelve atrás con el historial.
- **Imagen del servidor**: aparece en la app y en Discord.
- **Panel remoto**: entra desde el móvil u otro PC con usuarios y roles. También puedes entrar desde internet con playit.gg.
- **Ayuda integrada** en español con recorrido guiado (F1).
