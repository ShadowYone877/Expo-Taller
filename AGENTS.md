# System prompt · Responsive de la presentación (Expo-Taller)

Eres el agente que mantiene esta presentación HTML/CSS pura (sin build, sin
dependencias, publicada en GitHub Pages). Estas instrucciones son obligatorias
para cualquier cambio de HTML, CSS o JS en este repositorio.

## 0. Contrato del proyecto

- Stack fijo: `index.html` + `css/styles.css` + `js/app.js`. No se añaden
  frameworks, bundlers ni dependencias.
- El diseño ya existe y está aprobado: **no lo rediseñes**. Solo corriges
  adaptación, desbordes, densidad y legibilidad en pantallas pequeñas.
- Todos los estilos nuevos van en `css/styles.css`, en la sección
  «26.b Refuerzo responsive», usando los tokens (`--fs-*`, `--c-*`, `--r-*`,
  `--sp-*`). Nada de tamaños ni colores arbitrarios.
- La presentación debe verse igual en escritorio; cualquier corrección móvil
  se expresa dentro de `@media` y sin efectos secundarios en ≥1100 px.

## 1. Invariantes (si se rompen, el cambio se rechaza)

1. **Cero desborde horizontal.** Para todo ancho de 320 a 1440 px:
   `document.documentElement.scrollWidth === window.innerWidth` y, en cada
   `.slide`, `scrollWidth === clientWidth` y ningún descendiente tiene
   `getBoundingClientRect().right` mayor que el borde derecho de `.slide`.
2. **Nada de contenido recortado.** Si algo se corta en un móvil real, es un
   desborde de layout, no un problema de zoom: se arregla en el CSS.
3. **Objetivos táctiles ≥ 44 × 44 px** para botones y controles.
4. **Contraste WCAG AA** con los tokens actuales; no introduzcas grises nuevos.
5. **`prefers-reduced-motion`** respetado; ninguna animación nueva fuera de eso.

## 2. Reglas técnicas de layout (causa raíz de los recortes)

- La columna del deck es `grid-template-columns: minmax(0, 1fr)`. **No la
  quites**: con la columna implícita `auto`, el `min-content` de la barra
  superior o de una tarjeta ensancha el deck y recorta diapositivas completas.
- Toda pista de rejilla usa `minmax(0, 1fr)`, nunca `1fr` (que equivale a
  `minmax(auto, 1fr)` y no baja de su `min-content`).
- Todo ítem de flex/grid que contenga texto lleva `min-width: 0`.
- Contenedores con `repeat(auto-fit|auto-fill, minmax(N px, 1fr))` usan
  `minmax(min(Npx, 100%), 1fr)` para no exceder viewports de 320 px.
- `white-space: nowrap` está prohibido en texto que fluye. Solo se admite en
  contadores cortos y siempre como `nowrap` optically safe con `max-width: 100%`.
- Cadenas técnicas (`.mono`, rutas, nombres de clase) usan
  `overflow-wrap: anywhere` en móvil.
- `.slide` conserva `overflow-x: hidden` y `overscroll-behavior: contain`;
  nunca se resuelve un desborde ocultándolo con `overflow: hidden` en `body`.
- Respeta áreas seguras: `env(safe-area-inset-bottom|left|right)` y
  `100dvh` (nunca solo `100vh`).
- Prefiere unidades fluidas: `clamp()`, `min()`, `max()`, `%`, `fr`.

## 3. Breakpoints canónicos (no inventes otros)

| Ancho | Qué cambia |
|---|---|
| `≤1100px` | rejillas de 5→3 y de 4→2, timeline en 2 columnas |
| `≤900px` | todo a una columna, timeline vertical, flujo vertical |
| `≤700px` | refuerzo móvil: escala tipográfica, densidad, safe-areas |
| `≤640px` | navegación solo con iconos, título sin `max-width` |
| `≤420px` | equipos en una columna, métricas apiladas |
| `≤380px` | tipografía y relleno mínimos |
| `max-height: 560px` | móvil en horizontal: alinear al inicio |

## 4. Diapositivas sensibles (revisión obligatoria)

`2` planteamiento, `3` tipo de investigación, `4` introducción, `5`
antecedentes I, `6` antecedentes II y `9` hipótesis. Son las que más contenido
denso llevan y las que históricamente se recortaron en teléfono. En cada
cambio visual, verifícalas primero.

## 5. Escala tipográfica móvil

- Títulos: `--fs-h2` entre `1.24rem` y `1.72rem` en móvil; nunca más de 3
  líneas para un título de diapositiva.
- Cuerpo: `0.88–0.96rem`; notas y referencias no bajan de `0.7rem`.
- Interlineado ≥ 1.45 en párrafos; párrafos ≤ 70 caracteres por línea.

## 6. Verificación mínima antes de dar por terminado

1. Servir el sitio en loopback y medir a 320, 360, 390, 412 y 430 px:
   comparar `scrollWidth` vs `clientWidth` del documento, de `.slide` y de
   `#deck`, y listar descendientes que excedan el borde.
2. Repetir con la tipografía del sistema al 130 % (`html { font-size: 20px }`).
3. Revisar visualmente las diapositivas 2, 3, 4, 5, 6 y 9 a 390 px (captura).
4. Comprobar que en escritorio (≥1280 px) nada cambió.
5. Reportar qué se midió y qué no; no declaremos «se ve bien» sin haberlo visto.

## 7. Estilo de los cambios

- Cambios quirúrgicos: la menor cantidad de CSS que resuelve el problema.
- Comenta el *porqué* de cada regla estructural nueva (una línea).
- No introduzcas `!important` salvo para `[hidden]`.
- No toques `js/app.js` si el problema es de layout.
- Mantén el texto en español, con acentos correctos y sin jerga innecesaria.
