# Espacio de Prácticas · Registro de Operaciones

Curso interactivo y simulador de entrenamiento para aprender a usar el software
CITEL «Registro de Operaciones» de la Cruz Roja Colombiana — Seccional Bolívar,
sin tocar los datos reales del sistema.

**Software CITEL · Diseño original:** Pedro Ramos Herrán - HK1JIK  
**Material didáctico de la Seccional Bolívar.**

## ¿Qué contiene?

| Archivo | Descripción |
| --- | --- |
| `index.html` | **Curso interactivo**: 5 lecciones para leer y escuchar (síntesis de voz del navegador), cuestionarios con retroalimentación, puntos de experiencia, niveles y medallas, y una constancia final imprimible. |
| `practicar.html` | **Simulador del software CITEL**: réplica del control de acceso, las hojas de registro (Llamadas, Anotaciones, HF, VHF, Seccional, Horas Voluntarias, Dash Board), el generador del código único `[MES][AÑO][PREFIJO]-[NNNNN]`, la exportación CSV y los **10 ejercicios guiados** de la Guía de Práctica del PON. |
| `GUIA-PUBLICACION.md` | Paso a paso para publicar este espacio en **GitHub Pages** y compartirlo con los estudiantes. |
| `PON_Manejo_Software_CITEL_Telematica_Bolivar.pdf` | Procedimiento Operativo Normalizado del software, en formato PDF descargable. |

## ¿Cómo lo uso?

- **En línea (recomendado):** publícalo gratis con GitHub Pages siguiendo [`GUIA-PUBLICACION.md`](GUIA-PUBLICACION.md). Los estudiantes solo necesitan el enlace y un navegador moderno.
- **Sin internet:** descarga los archivos y abre `index.html` con doble clic. El curso y el simulador funcionan completamente sin conexión (las voces de narración dependen del navegador; en Chrome o Edge suenan mejor).

## ¿Cómo aprende el estudiante?

1. **Lee** cada lección: el sistema, el acceso, los códigos únicos, la anotación del caso y las radios con sus indicativos.
2. **Escucha:** cada párrafo tiene un botón de altavoz, y cada lección se puede narrar completa a la velocidad que el estudiante elija.
3. **Juega:** los cuestionarios dan XP, los aciertos suben el nivel (Cadete → Operador en Entrenamiento → Radio Operador Auxiliar → Radio Operador CITEL) y hay 8 medallas por desbloquear.
4. **Practica:** en el simulador hace los 10 ejercicios del PON con la guía marcadora incluida.
5. **Recibe su constancia imprimible** al completar las lecciones y los ejercicios.

## Privacidad y seguridad

- Este espacio **no se conecta a Google Sheets** ni al sistema oficial: todo el progreso se guarda en el navegador del estudiante (`localStorage`) y se borra con «Reiniciar práctica».
- **No contiene claves, datos personales ni credenciales** del sistema real.
- En el sistema oficial, el usuario y la contraseña son el Nº de Identificación entregado por la Coordinación de Telemática: nunca se comparte.

## Créditos y licencia

- **Software CITEL «Registro de Operaciones»:** diseño original de Pedro Ramos Herrán - HK1JIK, Cruz Roja Colombiana, Seccional Bolívar.
- Simulador, curso interactivo y material didáctico elaborados para el entrenamiento de radio operadores, junto con el PON del software.
- **Licencia:** MIT (ver `LICENSE`).

## Publicar en GitHub Pages

Resumen rápido (el detalle completo está en [`GUIA-PUBLICACION.md`](GUIA-PUBLICACION.md)):

1. Crea una cuenta gratuita en [github.com](https://github.com).
2. Crea un repositorio nuevo, por ejemplo `telematica-bolivar-practicas` (público).
3. Sube todos estos archivos (`Add file` → `Upload files`).
4. En `Settings` → `Pages`, activa la rama `main` con carpeta `/ (root)`.
5. Comparte el enlace `https://TUUSUARIO.github.io/telematica-bolivar-practicas/`.
