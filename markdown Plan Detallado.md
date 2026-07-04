```markdown
# Plan Detallado para la Simplificación del Motor Gecko (para Agente IA)

## 1. Objetivo
Reducir el motor Gecko de Mozilla a un núcleo mínimo funcional que pueda renderizar contenido web básico, eliminando toda funcionalidad no esencial y la capa de aplicación (chrome). El resultado será un ejecutable ligero (`engine`) sin interfaz gráfica más allá del viewport del contenido.

**Aclaración fundamental**: No se eliminarán carpetas del código fuente. Toda la simplificación se realizará configurando selectivamente la compilación mediante un archivo `mozconfig` y desactivando características en tiempo de build.

---

## 2. Prerrequisitos y Entorno de Ejecución

### 2.1 Hardware recomendado
- CPU: 8+ núcleos (para compilar en un tiempo razonable)
- RAM: 16 GB mínimo (32 GB recomendado)
- Espacio en disco: 60 GB libres para el código fuente, dependencias y objetos de compilación
- Sistema operativo: Linux (Ubuntu 22.04/24.04 LTS recomendado). También es posible en macOS, pero los comandos de instalación de dependencias cambiarán.

### 2.2 Software necesario
- Git
- Python 3.8+
- Rust (instalado a través de `rustup`, la versión más reciente estable)
- Build essentials y dependencias del sistema (ver paso 3.2)

---

## 3. Preparación del Entorno

### 3.1 Clonación del repositorio correcto
El repositorio `mozilla/gecko-dev` está archivado. Usaremos el mirror activo:
```bash
cd ~  # o el directorio de trabajo deseado
git clone https://github.com/mozilla-firefox/firefox.git mozilla-unified
cd mozilla-unified
```
**Nota**: La clonación inicial puede ocupar ~15 GB y tomar más de 30 minutos según la velocidad de red.

### 3.2 Instalación de dependencias del sistema (Ubuntu/Debian)
Ejecutar el bootstrap oficial de Mozilla. Este comando instalará las dependencias necesarias y configurará el entorno.
```bash
./mach bootstrap
```
Durante el proceso, elegir la opción para desarrollo de **Firefox Desktop** (opción 1 generalmente) y confirmar la instalación de paquetes. Esto puede tardar entre 10 y 30 minutos.

**Alternativa manual** (si el bootstrap falla):
```bash
sudo apt update && sudo apt install -y \
  python3 python3-dev python3-pip \
  build-essential nodejs nasm yasm \
  libgtk-3-dev libx11-dev libxcomposite-dev libxdamage-dev \
  libxext-dev libxfixes-dev libxrandr-dev libxrender-dev \
  libxt-dev libxtst-dev libdbus-glib-1-dev \
  libpulse-dev libasound2-dev \
  libgl1-mesa-dev libdrm-dev \
  libssl-dev libsqlite3-dev \
  curl wget zip unzip \
  autoconf libtool \
  llvm-dev clang lld
```
*Nota: Dependiendo de la configuración exacta, puede que falten algunas bibliotecas; el bootstrap es más seguro.*

### 3.3 Configuración de Rust
Asegurar que `rustup` esté instalado y actualizado:
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source $HOME/.cargo/env
rustup update
```

### 3.4 Configuración de Python
El sistema de build requiere Python 3.8+. Instalar dependencias Python:
```bash
pip3 install --user psutil
```

---

## 4. Creación del archivo `mozconfig` Minimalista

Crear un archivo llamado `mozconfig` en la raíz del repositorio (`mozilla-unified/mozconfig`).  
Este archivo contendrá todas las opciones de compilación para desactivar características no esenciales y reducir el tamaño.

**Contenido completo y comentado**:
```bash
# === DIRECTORIO DE OBJETOS ===
# Mantiene los productos de compilación separados del código fuente
mk_add_options MOZ_OBJDIR=@TOPSRCDIR@/obj-minimal

# === PROYECTO A CONSTRUIR ===
# engine: solo el motor Gecko, sin interfaz de navegador
ac_add_options --enable-application=engine

# === OPTIMIZACIONES ===
# Optimizar para tamaño (reduce el binario final)
ac_add_options --enable-optimize="-Os"
# Incluir información mínima de depuración (opcional, ayuda a depurar crashes)
# ac_add_options --enable-debug-symbols=full
# Para un binario aún más pequeño, desactivar símbolos:
export STRIP_FLAGS="--strip-all"

# === DESACTIVAR CARACTERÍSTICAS NO ESENCIALES ===
# Extensiones y temas
ac_add_options --disable-extensions
ac_add_options --disable-themes

# Accesibilidad (no necesaria para un motor básico)
ac_add_options --disable-accessibility

# Pruebas, herramientas y actualizaciones
ac_add_options --disable-tests
ac_add_options --disable-updater
ac_add_options --disable-crashreporter
ac_add_options --disable-telemetry
ac_add_options --disable-maintenance-service

# Comunicaciones en tiempo real (WebRTC)
ac_add_options --disable-webrtc

# Multimedia (audio/video) - si solo se requiere HTML/CSS estático
ac_add_options --disable-ogg
ac_add_options --disable-wave
ac_add_options --disable-pulseaudio
ac_add_options --disable-alsa
ac_add_options --disable-fmp4  # MP4 fragmentado
ac_add_options --disable-ffmpeg
ac_add_options --disable-theora
ac_add_options --disable-vpx

# Impresión (elimina dependencias de impresión)
ac_add_options --disable-printing

# Geolocalización y sensores
ac_add_options --disable-geolocation
ac_add_options --disable-connscan

# Controles parentales y filtrado de contenido
ac_add_options --disable-parental-controls

# Sincronización y servicios
ac_add_options --disable-sync
ac_add_options --disable-account-management

# Reporte de crashes y profiling
ac_add_options --disable-profiling

# Herramientas de desarrollo internas (marionette, depuración remota)
ac_add_options --disable-debug
ac_add_options --disable-debug-symbols  # No generar símbolos de depuración
ac_add_options --disable-remote

# Reducción de componentes de red adicionales (FTP, WebSocket opcional)
ac_add_options --disable-negotiateauth
ac_add_options --disable-ipc-telemetry

# Desactivar código específico para móviles o plataformas no objetivo
ac_add_options --disable-android-apz
ac_add_options --disable-gamepad
ac_add_options --disable-wmf  # Windows Media Foundation (solo Windows)

# Evitar compilar herramientas CLI innecesarias
ac_add_options --disable-clang-plugin

# Opción histórica para dispositivos pequeños (reduce overhead)
ac_add_options --enable-small-device
```

**Notas sobre el mozconfig**:
- Cada línea `ac_add_options` agrega una opción a la configuración de `configure`.
- `--disable-*` desactiva una característica, `--enable-*` la activa (con posibles argumentos).
- Si durante la compilación falta alguna dependencia oculta, se ajustará el mozconfig (ver sección de Troubleshooting).

---

## 5. Configuración y Compilación

### 5.1 Configurar la build
```bash
./mach configure
```
Este paso validará las opciones del `mozconfig`, comprobará dependencias y generará los archivos de construcción.  
**Tiempo estimado**: 2-5 minutos.  
Si hay errores, se mostrarán en la terminal. Los más comunes son bibliotecas del sistema ausentes o conflictos entre opciones. Ver sección de Troubleshooting.

### 5.2 Compilar el motor
```bash
./mach build
```
- **Tiempo estimado**: 2 a 6 horas en una máquina de 8 núcleos, dependiendo de la velocidad del disco y CPU.
- **Uso de recursos**: La compilación ocupará temporalmente hasta 40-50 GB de disco.
- Para acelerar, se puede aumentar el paralelismo (ya configurado por defecto según núcleos) y asegurarse de tener suficiente RAM/swap (al menos 16 GB).

**Sugerencia para evitar bloqueos largos**: Ejecutar en una sesión `screen` o `tmux`:
```bash
screen -S gecko-build
./mach build
```
Para desconectar: `Ctrl+A D`; para reconectar: `screen -r gecko-build`.

### 5.3 Verificar el resultado
Una vez completado, el ejecutable estará en:
```
<obj-minimal>/dist/bin/engine
```
Se puede probar cargando una URL de ejemplo:
```bash
./mach run https://example.com
```
Esto abrirá una ventana sin interfaz de navegador que mostrará la página. Si el sistema no tiene entorno gráfico, la prueba visual no será posible, pero se puede comprobar que el proceso se inicia sin errores.

---

## 6. Validación del Tamaño y Funcionalidad

### 6.1 Tamaño del binario
```bash
ls -lh ./obj-minimal/dist/bin/engine
```
Comparar con un build estándar de Firefox (~100 MB para el binario principal). Se espera una reducción significativa (puede rondar los 30-50 MB o menos, dependiendo de las opciones desactivadas).

### 6.2 Test funcional mínimo
Si se dispone de display (X11 o Wayland), se puede probar con una página HTML simple:
```bash
echo '<html><body><h1>Hello Gecko</h1></body></html>' > test.html
./mach run file://$(pwd)/test.html
```
Debería renderizar el texto sin menús, barras de herramientas ni pestañas.

### 6.3 Comprobación de librerías enlazadas (opcional)
```bash
ldd ./obj-minimal/dist/bin/engine
```
Permite ver qué bibliotecas dinámicas usa. Un número reducido de dependencias multimedia indica que la desactivación funcionó.

---

## 7. Posibles Errores y Soluciones (Troubleshooting)

### 7.1 Error: `configure: error: ...`
- **Causa**: Falta una biblioteca del sistema o una opción incompatible.
- **Solución**: Leer el mensaje; normalmente indica qué paquete instalar. Ejemplo: `libpulse-dev` no encontrado → instalar con `apt`.  
  Si el error indica que una característica desactivada es requerida por otra, modificar `mozconfig`: eliminar la opción conflictiva o añadir `--disable-*` del componente padre.  
  *Ejemplo típico*: `--disable-webrtc` puede fallar si `--enable-webrtc` era requerido por algún código; en ese caso, asegurar que también se desactive `--disable-webrtc` junto con `--disable-peerconnection`.

### 7.2 Error de compilación: `error: undefined reference to ...`
- **Causa**: Símbolos faltantes debido a combinación agresiva de opciones.
- **Solución**: Volver a añadir la característica faltante. Para identificarla, usar `./mach build-backend -b GnConfigStatus` y revisar dependencias. Como regla general, si el error menciona algo como `nss`, `ssl`, `gfx`, `widget`, esas son esenciales y no deben desactivarse.

### 7.3 Error: `Killed` (compilador muerto por OOM)
- **Causa**: Memoria RAM insuficiente.
- **Solución**: Reducir paralelismo. Crear un archivo `mozconfig` adicional con `mk_add_options MOZ_MAKE_FLAGS="-j4"` (o incluso `-j1`) y reiniciar `./mach build`. También se puede agregar swap.

### 7.4 El binario `engine` no se ejecuta o crashea al inicio
- **Causa**: Faltan recursos gráficos mínimos o la build no es compatible con el display actual.
- **Solución**: Ejecutar con `--headless` si se compiló con soporte (no siempre). Si no hay entorno gráfico, considerar compilar con `--enable-headless` (si existe) o probar en un entorno con Xvfb.

---

## 8. Alternativa Rápida sin Compilación Completa

Si la compilación desde cero no es viable, se puede obtener un motor mínimo usando **GeckoView** (Android) o **Gecko Embedded** (Linux). Para un agente IA que corre en Linux, la opción más directa es usar **GeckoView Desktop** (aún experimental) o un contenedor precompilado de **Servo** (otro motor de Mozilla, más ligero). Sin embargo, si se insiste en Gecko:

- Descargar **Firefox Nightly** y extraer sus bibliotecas para usarlas con una aplicación C++ propia.
- O bien, utilizar el proyecto **WebRender** standalone, aunque esto es solo el subsistema de renderizado, no el motor completo.

Dado que el objetivo es simplificar Gecko, la vía de compilación descrita es la más educativa y controlable.

---

## 9. Resumen de Pasos para el Agente

1. **Clonar** `mozilla-unified`.
2. **Instalar dependencias** con `./mach bootstrap`.
3. **Crear** el archivo `mozconfig` con el contenido dado.
4. **Ejecutar** `./mach configure` y corregir errores de dependencias.
5. **Lanzar** `./mach build` y esperar a que termine.
6. **Verificar** que `./obj-minimal/dist/bin/engine` exista y su tamaño.
7. **Probar** con `./mach run http://example.com` si hay display.
8. **Documentar** el mozconfig final y el tamaño del binario.

---

## 10. Notas Finales

- Este plan supone un agente con permisos para instalar paquetes y ejecutar comandos prolongados.
- La compilación es intensiva; programar en horarios de baja carga o usar máquinas dedicadas.
- Si se requiere iterar, modificar `mozconfig` y hacer `./mach configure && ./mach build` incremental (cambiar solo las opciones afectadas evita recompilación completa en la mayoría de los casos).
- Para un motor aún más mínimo, se podría explorar la eliminación de XPCOM y reemplazarlo por Rust puro, pero eso excede el alcance de la configuración de build.

**Resultado esperado**: Un ejecutable `engine` capaz de cargar y renderizar páginas web básicas, sin chrome, extensiones, multimedia ni servicios de sincronización, con un tamaño reducido al mínimo práctico.
```
