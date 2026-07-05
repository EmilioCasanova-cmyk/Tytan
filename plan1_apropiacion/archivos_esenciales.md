# Archivos Esenciales vs Eliminables — Proyecto Tytan

> **Objetivo:** Identificar qué directorios/archivos de `mozilla-unified` son imprescindibles para compilar un navegador mínimo rediseñado (Tytan) y cuáles pueden eliminarse para liberar espacio (~13 GB total) y simplificar el proyecto.

> **Contexto:** El proyecto usa `--enable-application=browser` con flags de desactivación en `mozconfig`. La cadena de dependencias real se define en `toolkit/toolkit.mozbuild` → `browser/app.mozbuild`.

---

## 1. DIRECTORIOS ESENCIALES (NO ELIMINAR)

Estos son requeridos directamente por `toolkit.mozbuild` y `app.mozbuild` para compilar.

### 1.1 Núcleo del Motor de Renderizado

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `layout/` | 147 MB | Motor de layout CSS (box model, flexbox, grid, reflow) | **Corazón de Gecko.** Sin esto no hay renderizado visual. Calcula posiciones y tamaños de todo elemento HTML. |
| `gfx/` | 107 MB | Gráficos y WebRender (GPU compositor) | Rasteriza el layout a píxeles. Incluye WebRender (compositor GPU), Cairo, Skia. Sin esto no se dibuja nada en pantalla. |
| `dom/` | 346 MB | Implementación del DOM, APIs Web, Web Workers | Parsea HTML a un árbol DOM manipulable por JS. Contiene todas las APIs web (fetch, canvas, events). Es el puente entre HTML y el motor. |
| `parser/` | 5.9 MB | Parser HTML5 y XML | Convierte texto HTML/XML en tokens que alimentan al DOM. Sin parser no se puede interpretar ninguna página. |
| `image/` | 23 MB | Decodificación de imágenes (PNG, JPEG, WebP, SVG) | Renderiza las imágenes que encuentre en las páginas. Sin esto: iconos rotos, páginas inutilizables. |
| `widget/` | 16 MB | Abstracción de ventanas del SO (GTK en Linux) | Crea la ventana nativa del SO, captura eventos de teclado/ratón, gestiona el portapapeles. Sin esto no hay ventana. |

### 1.2 Motor JavaScript

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `js/` | 406 MB | SpiderMonkey (motor JS + WASM) | Ejecuta todo el JavaScript de las páginas web. Incluye JIT compiler, garbage collector, WebAssembly. Esencial para cualquier web moderna. |

### 1.3 Infraestructura de Plataforma (XPCOM/IPC)

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `xpcom/` | 12 MB | Sistema de componentes (interfaces, ciclo de vida, threading) | Es el "pegamento" que conecta todos los módulos de Gecko entre sí. Sin XPCOM nada se inicializa. |
| `ipc/` | 9.1 MB | Comunicación entre procesos (Chromium IPC + IPDL) | Gecko usa arquitectura multiproceso (e10s/Fission). El proceso padre y los procesos de contenido se comunican por aquí. |
| `mfbt/` | 2.7 MB | Fundamentos C++ de Mozilla (smart pointers, assertions, atomics) | Librería base que usan TODOS los archivos C++ del proyecto. Eliminarla rompe absolutamente todo. |
| `mozglue/` | 3.9 MB | Capa de abstracción del SO (malloc, dynamic linking, crash hooks) | Gestiona la memoria del proceso y el enlace dinámico. Requerido por el ejecutable principal. |
| `memory/` | 1.2 MB | Allocator personalizado (jemalloc) | Asignador de memoria de alto rendimiento. Gecko lo necesita para funcionar eficientemente. |

### 1.4 Red y Navegación

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `netwerk/` | 27 MB | Stack de red (HTTP/2, HTTP/3, DNS, TLS, cache, cookies) | **Sin red no hay navegador.** Gestiona todas las peticiones HTTP, cache de disco, cookies, certificados. |
| `docshell/` | 5.1 MB | Gestión de navegación (historial, sesiones, carga de documentos) | Orquesta el ciclo de vida de un documento: navegar → cargar → renderizar. Conecta red + DOM + layout. |
| `uriloader/` | 1.8 MB | Resolución y manejo de URIs | Decide qué hacer con cada URI (cargar en DOM, descargar archivo, delegear a plugin). |
| `caps/` | 592 KB | Modelo de seguridad (same-origin policy, CSP) | Implementa las políticas de seguridad web. Sin esto: vulnerabilidades graves o páginas que no cargan. |

### 1.5 Seguridad y Criptografía

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `security/` | 226 MB | NSS (TLS/SSL), certificados, sandbox, HTTPS | Sin NSS no hay HTTPS. Ninguna web moderna funciona sin TLS. También contiene el sandbox de procesos. |

### 1.6 Internacionalización y Contenido

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `intl/` | 188 MB | ICU (Unicode, locales, formatos de fecha/número, BiDi) | Renderizar texto correctamente en cualquier idioma. Sin ICU: caracteres rotos, texto ilegible. |
| `editor/` | 11 MB | Motor de edición de texto (contentEditable, inputs, textareas) | Cualquier formulario web requiere edición de texto. Sin esto: no puedes escribir en ningún campo. |
| `chrome/` | 232 KB | Registro chrome:// (mapeo de URIs internas) | Mecanismo interno para resolver recursos del navegador. Muy pequeño, crítico para inicialización. |
| `startupcache/` | 112 KB | Cache de inicio rápido | Acelera arranques posteriores cacheando scripts de inicio. Mínimo tamaño, alto impacto. |

### 1.7 Sistema de Build y Configuración

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `build/` | 6.5 MB | Scripts de compilación, templates, configuración | Sin esto `./mach build` no funciona. Define cómo se compila todo. |
| `config/` | 14 MB | Archivos autoconf, scripts externos, reglas de enlazado | Complemento de `build/`. Configura compiladores, flags, dependencias externas. |
| `python/` | 23 MB | Scripts Python del sistema mach (mozbuild, configure, packaging) | `./mach` es Python. Todo el sistema de build depende de estos scripts. |
| `tools/` | 17 MB | Herramientas de profiling, code-coverage, power measurement | `toolkit.mozbuild` incluye `/tools` directamente. Algunas herramientas son requeridas en compilación. |

### 1.8 Archivos Raíz Esenciales

| Archivo | Función | Justificación |
|---|---|---|
| `moz.build` | Archivo raíz de build | Punto de entrada del sistema de compilación. |
| `moz.configure` | Opciones de configure | Define todas las opciones `--enable/--disable` disponibles. |
| `mozconfig` | Tu configuración personalizada | Tus flags de compilación para Tytan. |
| `configure` / `configure.py` | Script de configuración | Ejecuta la configuración inicial del proyecto. |
| `Cargo.toml` / `Cargo.lock` | Dependencias Rust | Gecko usa Rust extensivamente. Sin esto no compila el código Rust. |
| `mach` | CLI principal | El comando que ejecutas para todo: `./mach build`, `./mach run`, etc. |
| `GNUmakefile` / `Makefile.in` | Entrada Make | Archivos Make necesarios para la compilación. |
| `mozilla-config.h.in` | Config header template | Genera headers de configuración para C++. |

### 1.9 Dependencias del Motor

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `toolkit/` | 183 MB | Framework de aplicación (XUL, componentes UI base, preferencias) | Contiene `toolkit.mozbuild` que orquesta TODA la compilación. También: preferencias, downloads, componentes base. |
| `browser/` | 144 MB | Aplicación Firefox/Tytan (UI, branding, about: pages) | Porque usamos `--enable-application=browser`. Contiene tu carpeta `branding/tytan`. Es la "cáscara" que rediseñarás. |
| `nsprpub/` | 5.9 MB | NSPR (Netscape Portable Runtime) | Capa de abstracción de threading, I/O, sockets. NSS y XPCOM dependen de esto. |
| `modules/` | 17 MB | Módulos auxiliares (libpref, libjar, etc.) | `libpref` (sistema de preferencias) y `libjar` (leer archivos JAR/ZIP) son requeridos directamente. |
| `servo/` | 7.1 MB | Componentes Servo integrados en Gecko (CSS parser en Rust) | El parser CSS moderno de Gecko está escrito en Rust (Stylo/Servo). Sin esto no se aplican estilos CSS. |
| `hal/` | 324 KB | Hardware Abstraction Layer | Sensores, batería, vibración. Requerido por `toolkit.mozbuild`. Muy pequeño. |
| `storage/` | 1.4 MB | SQLite wrapper (IndexedDB, historial, cookies) | Las cookies y el almacenamiento web dependen de esto. |
| `xpfe/` | 308 KB | `appshell` — Shell de aplicación XUL | Requerido directamente en `toolkit.mozbuild`. Gestiona la ventana principal de la aplicación. |
| `media/` | 70 MB | Codecs multimedia, libyuv, WebRTC stubs | Aunque desactivamos multimedia, `libyuv` es requerido en compilación y los stubs de VA-API son necesarios (ver `contexto.md` sección 4). |
| `other-licenses/` | 9.3 MB | Snappy (compresión), otros | `toolkit.mozbuild` incluye `/other-licenses/snappy` directamente. |
| `extensions/` | 6.5 MB | Extensiones core (spellcheck, permissions, auth, universalchardet) | `permissions` y `spellcheck` son requeridos por `toolkit.mozbuild`. `auth` es condicional pero pequeño. |
| `supply-chain/` | 412 KB | Auditoría de dependencias Rust (cargo-vet) | Necesario para que `cargo` valide crates durante la compilación. |

### 1.10 Requeridos por el Build System (indirectos)

| Directorio | Tamaño | Función | Justificación |
|---|---|---|---|
| `third_party/` | 986 MB | Librerías externas (abseil-cpp, aom, dav1d, sqlite, chromium IPC, etc.) | `config/external/abseil-cpp` y `config/external/freetype2` son requeridos directamente. Muchas otras librerías son dependencias transitivas. No se puede eliminar de forma segura sin romper el enlazado. |
| `testing/` | 1.4 GB | Frameworks de test (gtest, mochitest, marionette...) | **Parcialmente necesario:** `testing/gtest` es requerido directamente por `toolkit.mozbuild`. El resto se activa con `--enable-tests` (que ya tienes desactivado). Ver sección 3 para limpieza parcial. |

---

## 2. DIRECTORIOS ELIMINABLES (SEGUROS DE BORRAR)

Estos directorios NO son referenciados por la cadena de build cuando se compila con las opciones actuales del `mozconfig`.

| Directorio | Tamaño | Función Original | Justificación para Eliminar |
|---|---|---|---|
| `mobile/` | 198 MB | Firefox para Android (GeckoView, Fenix) | Tu proyecto es desktop Linux. El código Android no se compila con `--enable-application=browser`. Cero dependencias. |
| `devtools/` | 117 MB | Herramientas de desarrollo del navegador (Inspector, Console, Debugger) | Son herramientas JavaScript para depuración web. Para un navegador experimental de infraestructura no son necesarias. `toolkit.mozbuild` lo incluye, pero se puede parchear. Ver nota abajo.* |
| `services/` | 13 MB | Sync, FxAccounts, crypto de sincronización | Servicios cloud de Mozilla (sincronización de marcadores, cuentas Firefox). Tu infraestructura local no los necesita. Mismo caso que devtools.* |
| `remote/` | 12 MB | WebDriver BiDi, Marionette remoto | Protocolo de automatización remota. Solo se compila con `ENABLE_WEBDRIVER`. Desactivado con `--disable-remote`. |
| `taskcluster/` | 67 MB | CI/CD de Mozilla (TaskCluster) | Sistema de integración continua de Mozilla. Solo genera tareas CI. Nunca se compila en el binario. |
| `docs/` | 13 MB | Documentación Sphinx (RST) | Documentación para desarrolladores de Mozilla. No afecta la compilación. |
| `accessible/` | 10 MB | Accesibilidad (screen readers, ARIA) | Ya desactivado con `--disable-accessibility` en tu `mozconfig`. Solo se necesita `accessible/ipc` (un stub pequeño que se puede mantener). |
| `gradle/` | 88 KB | Wrapper de Gradle para Android | Solo para builds Android. No se usa en desktop. |
| `obj-minimal/` | 7.5 GB | Build artifacts (compilación anterior) | Productos de compilación. Se regeneran con `./mach build`. Es lo más grande y lo más seguro de eliminar. |
| `obj-x86_64-pc-linux-gnu/` | 44 KB | Build artifacts alternativo | Otro directorio de build previo. Eliminable sin riesgo. |

### Archivos raíz eliminables

| Archivo | Justificación |
|---|---|
| `.arcconfig` | Configuración de Phabricator (code review de Mozilla). No afecta compilación. |
| `.cron.yml` | Cron jobs de CI/CD de Mozilla. |
| `.taskcluster.yml` | Configuración TaskCluster (CI). |
| `build.gradle` / `settings.gradle` / `gradlew*` | Build system Android. Inútil en desktop Linux. |
| `mots.yaml` | Módulos y propietarios de código (gobernanza Mozilla). |
| `.hg*` | Archivos de Mercurial (sistema de control de versiones de Mozilla). |
| `.babel-eslint.rc.js`, `eslint*`, `stylelint*`, `pyproject.toml` | Linters y formatters. No afectan compilación. |
| `AGENTS.md`, `CLAUDE.md`, `.agents/`, `.claude/`, `.codex/`, `.mcp.json` | Configuraciones de agentes IA. No son del motor. |
| `CODE_OF_CONDUCT.md`, `SECURITY.md`, `AUTHORS` | Documentos legales/sociales. No afectan el build. |
| `.prettierignore*`, `.prettierrc.js` | Config de Prettier (formatter JS). |
| `.rstcheck.cfg`, `.yamllint`, `.editorconfig` | Config de linters varios. |
| `.ycm_extra_conf.py` | Config de YouCompleteMe (autocompletado). |
| `.git-blame-ignore-revs`, `.mailmap` | Metadata de Git. |
| `.zed/`, `.vscode/`, `.github/` | Configuraciones de editores y GitHub. |
| `package.json` / `package-lock.json` | Dependencias npm (linters). No afectan compilación C++/Rust. |

---

## 3. LIMPIEZA PARCIAL SEGURA (DENTRO DE DIRECTORIOS ESENCIALES)

Dentro de directorios que no puedes borrar enteros, hay subdirectorios de test que son seguros de eliminar (tienes `--disable-tests`).

### 3.1 En `testing/` (1.4 GB → ~50 MB)
**CONSERVAR solo:**
- `testing/gtest/` — Requerido por `toolkit.mozbuild`
- `testing/modules/` — Dependencias de módulos
- `testing/config/` — Configuración base

**ELIMINAR (~1.35 GB):**
- `testing/web-platform/` — Tests W3C (enorme)
- `testing/mochitest/` — Framework de test
- `testing/xpcshell/` — Tests de shell XPC
- `testing/marionette/` — Automatización
- `testing/raptor/`, `testing/talos/` — Performance tests
- `testing/firefox-ui/` — Tests de UI
- `testing/crashtest/` — Tests de crash
- `testing/awsy/` — Are We Slim Yet (memory tests)
- `testing/geckodriver/` — WebDriver
- `testing/condprofile/`, `testing/tps/` — Perfiles de test

### 3.2 En `third_party/` (986 MB — revisar con cuidado)
**Potencialmente eliminable si desactivaste WebRTC:**
- `third_party/libwebrtc/` — Librería WebRTC (~grande)
- `third_party/libsrtp/` — Crypto para WebRTC
- `third_party/sipcc/` — SIP para WebRTC

**Potencialmente eliminable (Android-only):**
- `third_party/ABI relacionado con Android` (verificar antes)

> ⚠️ **PRECAUCIÓN:** No elimines nada de `third_party/` sin verificar que compila primero. Las dependencias transitivas son impredecibles.

---

## 4. PLAN DE EJECUCIÓN RECOMENDADO

### Paso 1: Eliminar lo seguro y grande (liberar ~8 GB+)
```bash
cd /home/emilio/Escritorio/tytan/mozilla-unified

# Build artifacts (7.5 GB)
rm -rf obj-minimal/
rm -rf obj-x86_64-pc-linux-gnu/

# Plataformas no-objetivo (198 MB)
rm -rf mobile/

# CI/CD de Mozilla (67 MB)
rm -rf taskcluster/

# DevTools (117 MB) — ver nota
rm -rf devtools/

# Documentación (13 MB)
rm -rf docs/

# Servicios cloud Mozilla (13 MB)
rm -rf services/

# WebDriver remoto (12 MB)
rm -rf remote/

# Accesibilidad (10 MB) — mantener accessible/ipc si falla build
rm -rf accessible/

# Gradle Android
rm -rf gradle/
```

### Paso 2: Limpiar archivos raíz innecesarios
```bash
# CI/CD y gobernanza
rm -f .arcconfig .cron.yml .taskcluster.yml mots.yaml

# Android
rm -f build.gradle settings.gradle gradlew gradlew.bat
rm -f substitute-local-geckoview.gradle

# Linters (no afectan compilación)
rm -f .babel-eslint.rc.js pyproject.toml
rm -f eslint*.mjs stylelint*.js .stylelintignore
rm -f .prettierignore* .prettierrc.js
rm -f .rstcheck.cfg .yamllint
rm -f package.json package-lock.json
rm -f srcdir-resolver.js

# Agentes IA / Editores
rm -rf .agents/ .claude/ .codex/ .zed/ .github/
rm -f AGENTS.md CLAUDE.md .mcp.json

# Metadata VCS / Docs
rm -f .hg* .git-blame-ignore-revs .mailmap
rm -f CODE_OF_CONDUCT.md SECURITY.md AUTHORS
rm -f .ycm_extra_conf.py .editorconfig
```

### Paso 3: Limpiar testing parcialmente (~1.3 GB)
```bash
# Conservar solo gtest y config
cd testing/
ls | grep -v -E '^(gtest|modules|config|moz.build)$' | xargs rm -rf
cd ..
```

### Paso 4: Recompilar y verificar
```bash
./mach clobber
./mach configure
./mach build
```

> ⚠️ **IMPORTANTE:** Si `devtools/` o `services/` causan error de compilación, necesitarás parchear `toolkit/toolkit.mozbuild` para eliminar las líneas que los referencian (líneas 139 y 141).

---

## 5. RESUMEN DE AHORRO ESTIMADO

| Categoría | Espacio Liberado |
|---|---|
| Build artifacts (`obj-*`) | ~7.5 GB |
| `mobile/` | ~198 MB |
| `devtools/` | ~117 MB |
| `taskcluster/` | ~67 MB |
| `testing/` (parcial) | ~1.3 GB |
| `docs/` + `services/` + `remote/` + `accessible/` | ~48 MB |
| Archivos raíz + configs | ~2 MB |
| **TOTAL ESTIMADO** | **~9.2 GB** |

Esto reduciría el repo de **~13 GB a ~3.8 GB** (solo código fuente esencial para compilar).

---

## 6. NOTA SOBRE `devtools/` Y `services/`

Estos directorios están incluidos en `toolkit/toolkit.mozbuild` (líneas 139 y 141):

```python
DIRS += [
    "/devtools",         # ← línea 139
    "/toolkit/library",
    "/services",         # ← línea 141
    "/startupcache",
    "/other-licenses/snappy",
]
```

**Para eliminarlos de forma limpia** debes editar ese archivo y quitar esas dos líneas. Luego puedes borrar los directorios físicos sin que el build system los busque.

---

## 7. MAPA VISUAL DE DEPENDENCIAS

```
mozconfig
  └─► moz.build (raíz)
        └─► browser/app.mozbuild
              └─► toolkit/toolkit.mozbuild
                    ├─► js/app.mozbuild ──► js/ (SpiderMonkey)
                    ├─► security/ (NSS/TLS)
                    ├─► intl/ (ICU/Unicode)
                    ├─► netwerk/ (HTTP stack)
                    ├─► xpcom/ (componentes)
                    ├─► ipc/ (multiproceso)
                    ├─► dom/ (DOM + APIs Web)
                    ├─► gfx/ (WebRender/GPU)
                    ├─► layout/ (CSS engine)
                    ├─► parser/ (HTML5 parser)
                    ├─► image/ (decodificadores)
                    ├─► widget/ (GTK ventanas)
                    ├─► editor/ (inputs/textareas)
                    ├─► docshell/ (navegación)
                    ├─► media/ (codecs/stubs)
                    ├─► servo/ (CSS parser Rust)
                    ├─► toolkit/ (framework app)
                    └─► browser/ (UI + branding/tytan)
```
