# Anvil Organizer (Español)

Un gestor de mods nativo para Linux — la alternativa de código abierto a Mod Organizer 2.

> ⚠️ **Desarrollo temprano** — Anvil Organizer está en desarrollo activo. Se esperan errores y cambios.

## Juegos compatibles

| Juego | Motor | Estado |
|-------|-------|--------|
| Cyberpunk 2077 | REDengine 4 | ✅ Soporte completo |
| Baldur's Gate 3 | Divinity Engine | ✅ Soporte completo |
| The Witcher 3 | REDengine 3 | ✅ Soporte completo |
| Red Dead Redemption 2 | RAGE | ✅ Soporte completo |
| Skyrim Special Edition | Creation Engine | 🔧 En desarrollo (sistema de load-order pendiente) |
| Fallout 4 | Creation Engine | ✅ Soporte completo (F4SE Proton Shim, empaquetado BA2) |
| Starfield | Creation Engine 2 | ✅ Soporte completo (SFSE Proton Shim, Address Library) |
| Fallout: New Vegas | Gamebryo | ⚠️ Plugin listo (no probado) |
| Fallout 3 | Gamebryo | ⚠️ Plugin listo (no probado) |
| Morrowind | Gamebryo | ⚠️ Plugin listo (no probado) |
| Oblivion Remastered | Unreal Engine 5 | ⚠️ Plugin listo (no probado) |
| Elden Ring | FromSoftware Engine | ⚠️ Plugin listo (no probado) |
| Mount & Blade II: Bannerlord | TaleWorlds Engine | ⚠️ Plugin listo (no probado) |
| Stardew Valley | Custom (SMAPI) | ⚠️ Plugin listo (no probado) |

## Características

- Aplicación nativa de Linux (Python + PySide6/Qt)
- Soporte multi-juego mediante sistema de plugins
- Sistema de perfiles con mods activos por perfil (¡mejor que MO2!)
- Despliegue basado en enlaces simbólicos (sin sistema de archivos virtual)
- Integración de la API de Nexus Mods (SSO-Login, clave API, descargas directas, enlaces nxm://)
- Pestaña de información Nexus — obtener detalles del mod con un clic, ver en el diálogo de detalles
- Detección de conflictos con indicadores visuales
- Categorías de mods con asignación primaria/secundaria
- Detección automática de frameworks e instalación directa (CET, RED4ext, F4SE, SFSE, etc.)
- Framework Reverse-Sync — detecta versiones más nuevas de frameworks y las preserva
- Separadores desplegables con colores personalizados
- Arrastrar y soltar con selección múltiple: mover varios mods a la vez
- Panel de filtros con chips de propiedades y categorías
- Copia de seguridad y restauración (ZIP con preservación de meta.ini)
- Comprobación automática de actualizaciones (GitHub Releases)
- Navegador de partidas guardadas (ver saves, abrir en gestor de archivos)
- Resaltado de conflictos de mods (clic en mod → ganadores verde, perdedores rojo)
- Diálogo de detalles de mod con navegación siguiente/anterior y pestaña de imágenes
- Gestor de enlaces NXM (descargas con un clic desde Nexus Mods)
- Bloqueo de juego activo — la interfaz se bloquea mientras un juego está en ejecución
- F4SE Proton Shim (habilita F4SE en Linux/Proton — ¡primicia mundial!)
- SFSE Proton Shim (habilita SFSE en Linux/Proton)
- BG3 lista de mods unificada con auto-deploy a modsettings.lsx
- BG3 soporte de frameworks (NativeModLoader, BG3WASD)
- Multilingüe (7 idiomas: EN, DE, ES, FR, IT, PT, RU)
- Panel de registros para depuración

## Páginas

- [Instalación](Installation-‐-español)
