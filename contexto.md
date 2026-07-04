# Contexto del Proyecto: Simplificación del Motor Gecko (Tytan)

Este documento detalla el estado actual, el objetivo, las decisiones técnicas y los pasos a seguir en el proyecto de simplificación de Mozilla Gecko en el entorno **Tytan**.

---

## 1. Objetivo General
El objetivo principal del proyecto es reducir el motor de renderizado **Mozilla Gecko** a un núcleo mínimo y funcional que sea capaz de renderizar contenido web básico de forma ligera. Se busca eliminar toda funcionalidad no esencial (como la interfaz de usuario pesada o "chrome", extensiones, telemetría y servicios redundantes) para obtener un ejecutable minimalista, ideal para su consumo por agentes de IA o aplicaciones empotradas que solo requieran la representación visual (viewport) del contenido.

---

## 2. Entorno y Configuración Actual
*   **Repositorio Base:** Clon de la rama activa de Firefox (`mozilla-unified`) ubicado en `/home/emilio/Escritorio/Tytan/mozilla-unified`.
*   **Sistema Operativo:** Debian Trixie (Testing) en arquitectura `x86_64`.
*   **Toolchain de Compilación:**
    *   **Rust:** Versión `1.92.0` (instalado y configurado mediante `rustup`).
    *   **Clang/LLVM & Node.js:** Suministrados de forma hermética por el entorno de desarrollo oficial de Mozilla (`.mozbuild`) tras ejecutar `./mach bootstrap`.
    *   **Librerías del Sistema:** Configurado con `autoconf` (en lugar de la versión obsoleta `autoconf2.13` que ya no existe en los repositorios de Debian Trixie).

---

## 3. Estado de la Compilación (Hito Alcanzado)
Se ha configurado y compilado con éxito el motor minimalista usando el sistema incremental de Mozilla:
*   **Banderas de Optimización:** Compilado optimizando para tamaño (`-Os`) y símbolos removidos (`--strip-all`) a través del archivo `mozconfig`.
*   **Resultados de Compilación (`obj-minimal/dist/bin/`):**
    *   **`firefox` (Ejecutable wrapper):** Reducido a **741 KB**.
    *   **`libxul.so` (Motor Gecko condensado):** Compilado con éxito con un tamaño final de **274 MB** (en comparación con los >800 MB tradicionales de una build estándar).

---

## 4. Decisiones Técnicas y Solución de Problemas
Durante la configuración inicial y la compilación, se superaron varios obstáculos importantes:
1.  **Depuración de `mozconfig`:** Muchas de las banderas de desactivación del plan original eran obsoletas en la base de código moderna de Firefox (por ejemplo, `--disable-extensions`, `--disable-telemetry`, `--enable-application=engine`, `--enable-small-device`, etc.). Se modificó la aplicación objetivo a `browser` y se comentaron las banderas inválidas para que `./mach configure` se ejecute correctamente.
2.  **Conflicto de Enlazado (Linker Error) con VA-API / FFmpeg:**
    *   *Problema:* Al definir `--disable-ffmpeg`, el compilador omitió los envoltorios de soporte multimedia. No obstante, el codec interno nativo `ffvpx` seguía requiriendo las definiciones de aceleración de video `VALibWrapper` por defecto en Linux. Esto provocó un fallo de símbolos indefinidos (`undefined hidden symbol`) al enlazar `libxul.so`.
    *   *Solución:* Se comentó la opción `--disable-ffmpeg` en el `mozconfig` para permitir la integración correcta de stubs necesarios de VA-API en Linux, logrando finalizar la compilación exitosamente.

---

## 5. Guía de Uso Rápido (Comandos)

### 5.1 Activar el Entorno
El sistema de build requiere que el compilador de Rust esté disponible en el `PATH` actual. Si abres una nueva terminal, asegúrate de activar el entorno de Rust:
```bash
source $HOME/.cargo/env
```
*(Nota: El comando `mach` de Mozilla gestiona de forma automática los entornos virtuales de Python necesarios, por lo que no es requerido activar ningún virtualenv de Python manualmente).*

### 5.2 Compilación del Proyecto
Para volver a compilar el proyecto de forma incremental (tras realizar modificaciones en el código o en el `mozconfig`), sitúate en la raíz del repositorio y ejecuta:
```bash
cd /home/emilio/Escritorio/Tytan/mozilla-unified
./mach build
```

### 5.3 Ejecución del Software
Existen dos formas principales de arrancar el motor compilado:

*   **Usando `mach` (Recomendado para pruebas):**
    ```bash
    ./mach run https://example.com
    ```
*   **Ejecución directa del binario generado:**
    ```bash
    ./obj-minimal/dist/bin/firefox https://example.com
    ```

---

## 6. Siguientes Pasos
1.  **Validar Renderizado Headless / Viewport:** Probar el arranque y funcionamiento del binario compilado cargando páginas sencillas sin cromo o en modo headless:
    ```bash
    ./mach run --headless https://example.com
    ```
2.  **Separación del Viewport:** Investigar cómo desvincular por completo la ventana de renderizado de la interfaz tradicional de Firefox utilizando componentes nativos minimalistas o stubs de XUL.
