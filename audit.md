# Sesión 11 · css/generated.css

## Falla 1

- **Principio:** Jerarquía visual.
- **Línea:** `css/generated.css`, línea 26, regla `main h2`.
- **Qué falla:** El rediseño asignaba `font-size: 2.25rem` (36px) a los títulos secundarios, un tamaño que podía competir con el nombre principal del CV, cuyo `h1` mide entre 32px y 48px según el ancho de la pantalla.
- **Por qué:** En una jerarquía correcta el `h1` debe destacar sobre los `h2`; con 2.25rem, en pantallas angostas un `h2` podía quedar más grande que el nombre. Al revisar la cascada también detecté que `main > section > h2` de `styles.css` (especificidad 0,0,3) es más específica que `main h2` (0,0,2), por lo que en este CV prevalecía el tamaño original de 1.6rem de los títulos secundarios.
- **Cómo la corregí:** Le indiqué a Claude que cambiara únicamente `2.25rem` por `1.5rem`; comprobé con `git diff` que solo cambió una línea y guardé la corrección en el commit `382ab36`. Según mi análisis de la cascada, la regla corregida sigue anulada por la regla más específica de `styles.css`, así que no produce un cambio visual en este CV; no lo medí con DevTools.

## Falla 2

- **Principio:** Tipografía.
- **Línea:** `css/generated.css`, línea 37, regla `main p, main li`.
- **Qué falla:** Los párrafos y las listas tenían `line-height: 1.1`, lo que dejaba muy poco espacio entre los renglones.
- **Por qué:** Los textos de lectura continua necesitan un interlineado cómodo, normalmente entre 1.4 y 1.6, para que no se vean comprimidos y el ojo encuentre con facilidad el inicio del siguiente renglón. En la revisión del CSS también identifiqué Roboto como la única familia tipográfica principal declarada (con `sans-serif` como respaldo).
- **Cómo la corregí:** Le indiqué a Claude que cambiara `line-height: 1.1` por `1.6`; revisé la cascada CSS (ninguna regla más específica declara `line-height` para esos párrafos y listas), comprobé con `git diff` que solo cambió una línea y lo guardé en el commit `9b4906d`. La aplicación visual la deduje del CSS; no la medí con DevTools.

## Falla 3

- **Principio:** Espacio y proximidad visual.
- **Línea:** `css/generated.css`, línea 32, regla `.row > h2`.
- **Qué falla:** Los títulos de las seis secciones del CV tenían `margin-bottom: 64px`, por lo que quedaban demasiado separados de su contenido.
- **Por qué:** Cada sección es un contenedor flex que ya usa un `row-gap` de 20px, y ese gap se suma al margen; esto producía una separación estimada de 84px y rompía el principio de proximidad entre el título y los elementos que encabeza.
- **Cómo la corregí:** Le pedí a Claude, primero mediante un plan y después autorizando la implementación, que cambiara exclusivamente `margin-bottom: 64px` por `16px`, respetando la escala de espaciado; revisé su `git diff`, que confirmó una sola línea modificada, y guardé el commit `3358c34`. La separación final estimada es de 36px; no la medí directamente en DevTools.

## Falla 4

- **Principio:** Color y contraste accesible.
- **Línea:** `css/generated.css`, línea 21, regla `.top-bar p`; el fondo se define en la línea 15, regla `.top-bar`.
- **Qué falla:** El texto `#A8A29A` sobre el fondo `#EAE6DC` tenía un contraste de aproximadamente 2.03:1.
- **Por qué:** El texto mide 14px, así que WCAG AA lo considera texto normal y exige un contraste mínimo de 4.5:1; con 2.03:1 su lectura era difícil, sobre todo con baja visión o con mucha luz.
- **Cómo la corregí:** Le pedí a Claude que analizara la cascada y calculara el contraste antes de modificar el código; después de revisar su plan, autoricé cambiar exclusivamente el color del texto a `#5C554B`, conservando el fondo. Con la fórmula de luminancia relativa de WCAG calculó un contraste de 5.90:1, que cumple el mínimo; comprobé el cambio con `git diff` y quedó en el commit `7ff93bc`. La comprobación fue matemática, no con el selector de color de DevTools.
