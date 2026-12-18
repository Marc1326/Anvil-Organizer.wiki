# Anvil Organizer (Español)

Un gestor de mods nativo para Linux — la alternativa de código abierto a Mod Organizer 2.

> ✅ **Funciones terminadas** — El conjunto general de funciones está completo. El desarrollo continúa con correcciones de errores, plugins de juegos y aplicaciones auxiliares necesarias para juegos concretos.

## Juegos compatibles (7 completos + 28 Beta)

### Soporte completo

| Juego | Motor | Notas |
|-------|-------|-------|
| Cyberpunk 2077 | REDengine 4 | CET, RED4ext, REDmod |
| Red Dead Redemption 2 | RAGE | ASI Loader |
| The Witcher 3: Wild Hunt | REDengine 3 | Script Merger |
| Baldur's Gate 3 | Divinity Engine | modsettings.lsx, NativeModLoader, BG3WASD |
| Skyrim Special Edition | Creation Engine | SKSE64 Proton Shim, empaquetado BA2, plugins.txt |
| Fallout 4 | Creation Engine | F4SE Proton Shim, empaquetado BA2, plugins.txt |
| Starfield | Creation Engine 2 | SFSE Proton Shim, Address Library |

### Beta (28 juegos — plugin listo, comentarios bienvenidos)

| Juego | Motor |
|-------|-------|
| Mount & Blade II: Bannerlord | TaleWorlds Engine |
| Blade & Sorcery | Unity |
| Control | Northlight Engine |
| Dark Souls: Remastered | FromSoftware Engine |
| Darkest Dungeon | Custom Engine |
| Divinity: Original Sin Enhanced Edition | Divinity Engine |
| Dragon Age 2 | Eclipse Engine |
| Dragon Age: Origins | Eclipse Engine |
| Dragon's Dogma: Dark Arisen | MT Framework |
| Elden Ring | FromSoftware Engine |
| Fallout 3 | Gamebryo |
| Final Fantasy VII Remake | Unreal Engine 4 |
| Hogwarts Legacy | Unreal Engine 5 |
| Kingdom Come: Deliverance | CryEngine |
| Monster Hunter: World | MT Framework |
| Morrowind | Gamebryo |
| NieR: Automata | Custom Engine |
| No Man's Sky | Custom Engine |
| Oblivion Remastered | Unreal Engine 5 |
| Sekiro: Shadows Die Twice | FromSoftware Engine |
| Stardew Valley | Custom (SMAPI) |
| Stellar Blade | Unreal Engine 4 |
| Subnautica | Unity |
| The Witcher | Aurora Engine |
| The Witcher 2 | REDengine |
| Valheim | Unity |
| Fallout: New Vegas | Gamebryo |
| Ghost Recon Breakpoint | AnvilNext / Forge |

## Características

- Aplicación nativa de Linux (Python + PySide6/Qt)
- Soporte multi-juego mediante sistema de plugins
- Gestión de almacenamiento para componentes, instancias de juego y el directorio de datos completo de Anvil
- Sistema de plugins abierto — agregar nuevos juegos desde la interfaz (Archivo → Crear plugin de juego)
- Editor de plugins para modificar plugins de juegos existentes
- Definiciones de frameworks basadas en JSON
- Sistema de perfiles con mods activos por perfil (¡mejor que MO2!)
- Subseparadores: un nivel dentro de un separador, como una subcarpeta (clic derecho → Todos los mods → Crear subseparador). Aparecen con sangría y se pueden contraer, arrastrar (sus mods van con ellos), renombrar y colorear. Lo que controla un separador (compartir desde Default, carpeta de destino, perfil) sigue valiendo para todo su bloque. No para Baldur's Gate 3
- Activar los mods de un separador: clic derecho en el separador → «Activar todos en el separador» o «Desactivar todos en el separador». Incluye los mods de sus subseparadores. «Activar todos» (todo el perfil) pregunta antes.
- La primera vez que un perfil recién creado se vincula a Default, una ventana pregunta qué mods de Default recibe: copiar de otro perfil, empezar vacío o marcarlos uno a uno. Antes se hace una copia de seguridad
- Despliegue mediante enlaces simbólicos por defecto, con OverlayFS opcional
- Integración de la API de Nexus Mods (SSO-Login, clave API, descargas directas, enlaces nxm://)
- Pestaña de información Nexus — obtener detalles del mod con un clic, ver en el diálogo de detalles
- Detección de conflictos con indicadores visuales
- Categorías de mods con asignación primaria/secundaria
- Detección automática de frameworks e instalación directa (CET, RED4ext, F4SE, SFSE, SKSE64, etc.)
- Framework Reverse-Sync — detecta versiones más nuevas de frameworks y las preserva
- Crash-Helper para Cyberpunk 2077 (☰ / Herramientas → Crash-Helper): guarda los logs tras cada partida, muestra el sospechoso con pruebas, sesiones, salud y requisitos, avisa con la campana de un cierre nuevo y la «Bisección» encuentra un mod que no escribe nada en el log; la alerta temprana muestra errores nuevos de un mod («grieta») antes del cierre y propone qué hacer (desactivar el mod, activar un requisito, página de Nexus); con Advanced Crash Reporter comprueba además que cada mod activado llegue al juego; la página «Orden de carga» encuentra mods que se estorban en el juego (un parche debajo de su original, dos cuerpos, un mod de pies de más, variantes activadas a la vez …), explica por qué y ordena bien con un clic; en «Interfieren» muestra mods que reemplazan el mismo punto del juego o que Nexus marca como reemplazados o incompatibles, con «Probar por separado» (bisección solo con esos dos mods) y «Es intencionado»; varios mods para el mismo tema (conducción, tiendas de matasanos, precios, tráfico) aparecen como aviso; en rojo se marcan también dos mods que necesitan la misma ranura de ciberware (p. ej. Raven Gemini 3 y Edgerunner Expanded; un parche que libera la ranura se reconoce); al instalar y al activar un mod, la campana avisa si interfiere con uno activado
- Parches del juego en Cyberpunk 2077: una vez al día Anvil pregunta a Steam por la versión más reciente del juego (se puede desactivar: Ajustes → Lista de mods; Steam solo ve la dirección IP). Si tu juego es más antiguo, Anvil pregunta antes de descargar una actualización de mod o framework que probablemente ya está hecha para el nuevo parche («Descargar todas las actualizaciones» las deja fuera de entrada), y antes de que Steam actualice el juego al iniciarlo mientras los frameworks aún no tengan actualización. Los mods que no funcionaron en el último inicio (RED4ext los rechaza o su script no compila) muestran un reloj de arena en la columna «Versión»; desaparece en cuanto el mod vuelve a funcionar
- Comprobación propia de actualizaciones de frameworks: una vez al día en Nexus, visible en la sección de frameworks y, antes de actualizar, una ventana con la versión instalada y la nueva, la versión del juego y los cambios
- Separadores desplegables con colores personalizados
- Arrastrar y soltar con selección múltiple: mover varios mods a la vez
- Panel de filtros con chips de propiedades y categorías
- Copia de seguridad y restauración (un ZIP por instancia: orden de carga, mods activos, lista de plugins, grupos y ajustes de juego de todos los perfiles, frameworks activados/desactivados, categorías, propiedades, meta.ini y opciones FOMOD — sin archivos de mods). Al restaurar se sobrescriben en el juego los INI del perfil al que pertenecen en ese momento (normalmente el activo), salvo si el juego se está ejecutando, «INIs locales» está desactivado o falla la limpieza de la carpeta del juego
- Comprobación de actualizaciones solo al instalar desde el código fuente (git): Ayuda → Buscar actualizaciones. Las versiones Flatpak, AUR y AppImage no buscan actualizaciones por sí mismas
- Navegador de partidas guardadas (ver saves, abrir en gestor de archivos)
- Resaltado de conflictos de mods (clic en mod → ganadores verde, perdedores rojo)
- Diálogo de detalles de mod con navegación siguiente/anterior y pestaña de imágenes
- Gestor de enlaces NXM (descargas con un clic desde Nexus Mods)
- Bloqueo de juego activo — la interfaz se bloquea mientras un juego está en ejecución
- SKSE64 Proton Shim (habilita SKSE64 en Linux/Proton para Skyrim SE)
- F4SE Proton Shim (habilita F4SE en Linux/Proton — ¡primicia mundial!)
- SFSE Proton Shim (habilita SFSE en Linux/Proton)
- BG3 lista de mods unificada con auto-deploy a modsettings.lsx
- BG3 soporte de frameworks (NativeModLoader, BG3WASD)
- Despliegue nativo de archivos Forge de Ghost Recon Breakpoint con copia de seguridad y restauración verificadas
- Multilingüe (7 idiomas: EN, DE, ES, FR, IT, PT, RU)
- Panel de registros para depuración

## Páginas

- [Métodos de despliegue y OverlayFS](Deployment-Methods-‐-español)
- [Instalación](Installation-‐-español)
