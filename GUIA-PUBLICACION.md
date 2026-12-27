# Guía paso a paso: publicar el Espacio de Prácticas en GitHub Pages

**Tiempo estimado:** 15 minutos. **Costo:** gratis. **No se necesita instalar nada.**

## ¿Qué se publica?

Solo el curso y el simulador de práctica (este paquete). El software oficial
CITEL vive en Google (Apps Script + Google Sheets) y **no se publica aquí**:
además, el código del sistema real contiene claves de administración y jamás
debe subirse a un repositorio público.

## Paso 1 · Crear la cuenta de GitHub

1. Entra a https://github.com/signup.
2. Llena el formulario: usuario (por ejemplo `cruzroja-bolivar`), correo y contraseña.
3. Verifica el correo con el código que te envía GitHub.

## Paso 2 · Crear el repositorio

1. Pulsa el botón verde **New repository** (o entra a https://github.com/new).
2. **Repository name:** `telematica-bolivar-practicas`
3. Elige **Public** (necesario para que GitHub Pages sea gratis).
4. No marques ninguna casilla de inicialización (no agregues README, .gitignore ni licencia desde aquí: los archivos ya vienen en este paquete).
5. Pulsa **Create repository**.

## Paso 3 · Subir los archivos

1. Descarga y descomprime `Espacio_Practicas_Registro_Operaciones.zip` (si recibiste el paquete comprimido).
2. En la página del repositorio vacío, pulsa **uploading an existing file** (o usa **Add file → Upload files**).
3. Arrastra todo el contenido descomprimido a la zona de carga:
   - `index.html`
   - `practicar.html`
   - `README.md`
   - `GUIA-PUBLICACION.md`
   - `LICENSE`
   - `.nojekyll`
   - `PON_Manejo_Software_CITEL_Telematica_Bolivar.pdf`
4. **Importante:** arrastra los archivos, no la carpeta comprimida.
5. En **Commit changes**, deja el mensaje sugerido (por ejemplo `Primera versión del espacio de prácticas`) y pulsa **Commit changes**.

> **Nota:** el archivo `.nojekyll` está vacío a propósito: le dice a GitHub que publique los archivos tal cual. Si tu explorador lo muestra oculto, actívalo para ver archivos ocultos antes de arrastrar.

## Paso 4 · Activar GitHub Pages

1. En el repositorio, entra a **Settings** (Configuración).
2. En el menú lateral izquierdo, baja hasta **Pages** (dentro de «Code and automation»).
3. En **Branch**, selecciona: rama `main`, carpeta `/ (root)`.
4. Pulsa **Save**.

## Paso 5 · Obtener y compartir el enlace

1. Espera de 1 a 5 minutos y recarga la página de **Settings → Pages**.
2. Aparecerá: *Your site is live at* `https://TUUSUARIO.github.io/telematica-bolivar-practicas/`
3. Comparte ese enlace con los estudiantes por WhatsApp, correo o un código QR.

- El curso abre en `…/telematica-bolivar-practicas/`
- El simulador directo en `…/telematica-bolivar-practicas/practicar.html`
- El PON en PDF en `…/telematica-bolivar-practicas/PON_Manejo_Software_CITEL_Telematica_Bolivar.pdf`

## Paso 6 · Actualizar contenido más adelante

- **Editar texto:** abre el archivo en el repositorio y pulsa el ícono del lápiz (✏️ Edit this file), cambia el texto, y al final **Commit changes**. El sitio se actualiza solo en uno o dos minutos.
- **Reemplazar archivos:** usa **Add file → Upload files** con el mismo nombre y confirma el commit.

## Preguntas frecuentes

**¿Los estudiantes necesitan cuenta?**  
No. Solo el enlace y un navegador (Chrome o Edge recomendados, también funciona en el celular).

**¿Dónde queda el progreso de cada estudiante?**  
En su propio navegador (`localStorage`). Si practica en otro equipo, ese equipo tiene su propio progreso. «Reiniciar práctica» en el simulador lo borra.

**¿Funciona sin internet?**  
Una vez abierta la página, sí: el curso y el simulador no piden nada a internet. Las voces de narración usan las voces del sistema; si no hay ninguna voz en español, la página avisa y el estudiante puede leer normalmente.

**¿Es seguro publicarlo?**  
Sí: este paquete no contiene claves ni datos reales. Nunca subas a un repositorio público el código del sistema oficial (Apps Script) ni la hoja «Radio Operadores», porque contienen credenciales. Si quieres versionar el sistema real, usa un repositorio privado.

**¿Se puede mandar como QR?**  
Sí: crea el QR con cualquier generador usando la URL de tu sitio y compártelo en el cartel del CITEL o en las clases.

**¿Cuánto dura el enlace?**  
Es permanente mientras el repositorio exista. Si borras el repositorio, el enlace desaparece.

## Solución de problemas

| Síntoma | Qué revisar |
| --- | --- |
| «404 — Site not found» | Espera unos minutos y recarga; verifica que en **Settings → Pages** la rama sea `main` y la carpeta `/ (root)`. |
| El archivo `.nojekyll` no se subió | Súbelo: sin él, GitHub puede alterar las carpetas especiales. |
| No se ve en el celular | Actualiza el navegador o prueba con Chrome/Edge móvil. |
| No se escuchan las narraciones | Revisa que el volumen del sistema esté activo y que haya una voz en español instalada; usa el botón «Probar voz» del panel 🎧 Audio. |
| El botón «Descargar el PON» no funciona | Verifica que el archivo `PON_Manejo_Software_CITEL_Telematica_Bolivar.pdf` esté en la raíz del repositorio (mismo nivel que `index.html`). |
