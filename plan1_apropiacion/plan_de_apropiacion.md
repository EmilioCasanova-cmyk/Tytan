# Plan de Apropiación y Rebranding del Motor Gecko

Este plan detalla los pasos ordenados para eliminar las marcas, logotipos y nombres comerciales de Mozilla/Firefox del código fuente. Siguiendo esta guía, podrás configurar el sistema de compilación para que utilice tu propia identidad visual, nombre y logotipos que vayas a diseñar.

---

## Fase 1: Creación de la Carpeta de Marca (Branding)
El motor de Firefox aísla casi todos los recursos visuales y nombres oficiales en carpetas llamadas `branding`. El primer paso es crear tu propio ecosistema de marca basado en la plantilla genérica.

1.  **Duplicar la plantilla base:** Firefox incluye una carpeta `unofficial` que sirve como plantilla libre de derechos. Cópiala y dale un nuevo nombre (por ejemplo, `tytan`):
    ```bash
    cp -r mozilla-unified/browser/branding/unofficial mozilla-unified/browser/branding/tytan
    ```
2.  **Estructura a modificar:** Dentro de esta nueva carpeta encontrarás:
    *   `configure.sh`: Define los nombres formales del programa.
    *   `content/`: Contiene los iconos vectoriales e imágenes internas de las pantallas como el `about:`.
    *   `pref/firefox-branding.js`: Configura URLs por defecto.

---

## Fase 2: Reemplazo de Logotipos e Iconos
Una vez que tengas tu diseño, deberás sustituir los gráficos existentes en `browser/branding/tytan/`. Para evitar errores de compilación o de interfaz, **debes mantener los mismos nombres de archivo y tamaños (resoluciones)**.

**Archivos críticos a sustituir:**
*   `default16.png`, `default32.png`, `default48.png`, `default64.png`, `default128.png`: Son los iconos del sistema operativo. Reemplázalos con tu nuevo logotipo adaptado a esos tamaños.
*   `content/about-logo.png` o `.svg`: La imagen principal que aparece en las páginas internas del sistema.
*   `content/about-wordmark.svg`: El texto estilizado de la marca.
*   `document.ico` y `document.png`: El icono que tomarán los archivos (como un .html) si tu programa se asocia a ellos.

---

## Fase 3: Modificación de Nombres y Metadatos
Dentro de tu nueva carpeta de branding (`browser/branding/tytan`), edita el archivo `configure.sh` para establecer tu nombre comercial.

Edita o añade las siguientes variables:
```bash
MOZ_APP_DISPLAYNAME="Tytan"     # El nombre visible para el usuario
MOZ_APP_VENDOR="Tu Empresa"     # El nombre del desarrollador o empresa
MOZ_APP_PROFILE="tytan"         # El nombre de la carpeta de perfil en el sistema
```

---

## Fase 4: Actualización del Archivo `mozconfig`
Ahora debes indicarle al sistema de compilación que ignore Firefox y use tu configuración de marca. Abre tu archivo `mozconfig` actual y añade estas banderas al final:

```bash
# === REBRANDING (APROPIACIÓN DE MARCA) ===
# 1. Ruta a la nueva carpeta de branding
ac_add_options --with-branding=browser/branding/tytan

# 2. Nombre del ejecutable (reemplaza 'firefox' por tu nombre en minúsculas)
ac_add_options --with-app-name=tytan

# 3. Nombre base del binario
ac_add_options --with-app-basename=Tytan

# 4. (Opcional) Identificador del distribuidor
ac_add_options --with-distribution-id=com.tuempresa.tytan
```

---

## Fase 5: Cambio de Textos Internos (Traducciones y Cadenas)
Aunque la carpeta de branding cambia el logo, ciertas palabras como "Firefox" pueden seguir apareciendo en los textos del código fuente. Estos se definen en los archivos de idioma (Locale).

Busca en la ruta: `mozilla-unified/browser/locales/en-US/browser/` (y en otros idiomas si compilas de forma multilenguaje).
*   En archivos como `brand.ftl` y `brand.dtd`, busca etiquetas como `-brand-short-name` o `&brandShortName;` y sustituye el valor "Firefox" por "Tytan".

---

## Fase 6: Recompilación Limpia
Debido a que el nombre del binario y los iconos son fundamentales, una compilación rápida podría ignorarlos y mezclar la marca antigua con la nueva. Debes borrar la caché antigua y compilar desde cero.

Cuando termines todos los cambios gráficos y de texto, ejecuta:
```bash
cd /home/emilio/Escritorio/Tytan/mozilla-unified
./mach clobber    # Borra la compilación anterior
./mach configure  # Aplica el nuevo mozconfig
./mach build      # Recompila con el nuevo nombre e iconos
```

Al terminar, el ejecutable ya no se llamará `firefox`, sino `tytan`, y todo el programa reflejará el nuevo diseño y marca.
