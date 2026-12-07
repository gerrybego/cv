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

## Lo que encontró opencode

**Cómo se realizó la revisión.** Por autorización del profesor, usé Claude (modelo Claude Opus 5.5) como alternativa a opencode; el encabezado conserva el nombre que pide la plataforma. Le pedí que revisara `css/generated.css` junto con `css/styles.css` e `index.html` según los cuatro principios: jerarquía, tipografía, espacio y color. La revisión se hizo en modo Plan y solo lectura, sin modificar archivos. Claude no tuvo acceso a DevTools: sus conclusiones provienen de un análisis estático de la cascada CSS y de cálculos matemáticos.

**Jerarquía.** Claude confirmó que la escala de tamaños efectiva mantiene el `h1` por encima de los `h2` y los `h3`: el nombre mide entre 32px y 48px según el ancho de la pantalla, los `h2` 25.6px y los `h3` alrededor de 18.4–18.7px. También descubrió que la propiedad `font-size` de `main h2` en `css/generated.css`, línea 26, queda anulada por `main > section > h2` de `css/styles.css` (especificidad 0,0,3 frente a 0,0,2); la `letter-spacing` de esa misma regla sí se aplica. Según el análisis de especificidad CSS, Claude tenía razón; no fue una medición directa con DevTools.

**Tipografía.** Confirmó que el CV declara una sola familia principal, Roboto (con `sans-serif` como respaldo), y que el texto de lectura continua utiliza `line-height: 1.6`. Como observación menor, señaló que los datos en cursiva de Cursos y certificaciones (`font-style: italic` en `css/styles.css`, línea 452) podrían mostrarse con una cursiva sintética, porque `index.html` solo solicita a Google Fonts los pesos 400, 500 y 700 de Roboto, sin la variante itálica. Es una posibilidad técnica pendiente de comprobación visual, no una falla nueva confirmada.

**Espacio.** Confirmó que el margen inferior de los encabezados de sección quedó corregido a 16px; sumado al `row-gap` de 20px, la separación estimada entre cada título y su contenido es de 36px, menor que la distancia de al menos 48px hacia la tarjeta anterior. También señaló que `header { padding: 24px 16px }` (`css/generated.css`, línea 10) sí se aplica y podría hacer que la barra superior deje de ocupar todo el ancho de la página. La separación se calculó a partir del CSS, y el efecto visual del encabezado no se comprobó mediante DevTools.

**Color.** Claude calculó el contraste del texto de la barra superior: antes, 2.03:1; después, 5.90:1; el mínimo requerido es 4.5:1. Concluyó que el contraste corregido cumple WCAG AA. Esta afirmación está respaldada por un cálculo matemático de luminancia relativa, no por el selector de color de DevTools. También revisó los demás pares de colores de texto y fondo del CV (títulos, menú, botones, tarjetas, certificaciones, pie de página y el texto del Perfil sobre su fondo oscuro, este último en el peor caso posible) y no identificó nuevas infracciones confirmadas de contraste.

**Observaciones adicionales.** Claude señaló también los siguientes puntos, que no considero fallas que deban corregirse por ahora:

- Fundamentado en el CSS: `.primary-btn { border-radius: 4px }` (`css/generated.css`, línea 46) gana en la cascada, así que «Ver mis proyectos» tiene esquinas de 4px mientras que «Más sobre mí», a su lado, conserva la forma de píldora. Falta verlo en el navegador.
- Fundamentado en el CSS: algunas reglas del rediseño no tienen efecto por especificidad: el borde verde `#0F5C3D` de `header` (línea 11) pierde contra `.site-header`, la regla `section` (líneas 40–43) pierde contra `main > section`, y el `font-size` de `main h2` (línea 26) pierde contra `main > section > h2`.
- Requiere comprobación en el navegador: la posible alteración visual del encabezado por el relleno de `header`.
- Requiere comprobación en el navegador: el posible uso de cursiva sintética en los datos de certificaciones.
- Riesgo futuro, sin efecto actual: `css/styles.css`, línea 78, da a `.top-bar :focus-visible` un contorno color acento (`#D5FF57`), que sobre el nuevo fondo `#EAE6DC` tendría un contraste calculado de 1.08:1. Hoy no afecta porque la barra superior no contiene controles enfocables.

**Conclusión de la revisión.** Después de las cuatro correcciones, Claude no encontró nuevas infracciones confirmadas de los principios de jerarquía, tipografía, espacio y color. Las observaciones adicionales no justifican, por ahora, modificar otros archivos. Queda pendiente la verificación directa en DevTools de los tamaños, interlineados, márgenes y contrastes calculados.
