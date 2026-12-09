---
name: frontend-web
description: Reglas de frontend de ExpenseTracker (React 19 + shadcn/ui + Tailwind 4 en App/). Usar al crear o modificar UI, estilos, formularios, tablas, diálogos, accesibilidad, modo oscuro, formato de fechas o montos, o performance del lado del cliente en App/. No usar para el backend, gRPC, Docker, CI ni infraestructura.
---

# Frontend web de ExpenseTracker

Estas son las reglas de frontend del proyecto: deciden qué se usa en esta app y cómo.

Los nombres entre backticks (`dialog`, `forms`...) son guías de [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance). Están escritas para HTML/CSS/JS sin frameworks, así que se adaptan a React y shadcn según estas reglas. Si una guía contradice una regla, gana la regla.

**Dónde leer las guías:**
- Si está instalado el skill global `modern-web-guides`, en `~/.claude/skills/modern-web-guides/guides/<id>.md` (es una copia local, sin `npx` ni telemetría).
- Si no, en GitHub, fijadas al mismo commit que la copia local: `https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance/64a6d708f5a43f2cd3fde5d4d7db3905ba1bdf65/skills/modern-web-guidance/guides/<ruta>`. La `<ruta>` de cada guía (sus carpetas más `<id>.md`) se toma completa del árbol del repo en ese mismo commit, sin armarla a mano (`https://github.com/GoogleChrome/modern-web-guidance/tree/64a6d708f5a43f2cd3fde5d4d7db3905ba1bdf65/skills/modern-web-guidance/guides`), que también sirve de índice. No leerlas de la rama principal: pueden haber cambiado sin que nadie revisara si contradicen estas reglas.
- Las guías de GitHub citan otras guías con `npx -y modern-web-guidance@latest retrieve "<id>"`. Nunca correr ese comando (baja código sin versión fija y manda telemetría): la guía citada se lee del mismo commit, igual que las demás.

Las reglas de esta página valen igual sin las guías.

## Cómo trabajar

1. Antes de escribir código en `App/`, buscar en el índice de abajo las guías del tema y leerlas enteras. Además de la guía puntual, leer la general de su disciplina cuando aplique (`forms`, `accessibility`, `css`, etc.). Si el tema no está en el índice, buscarlo en el `INDEX.md` del skill global o, sin el skill global, en el árbol de GitHub de arriba.
2. Aplicar las reglas del proyecto. Si la contradicción entre una guía y una regla parece un error de la regla, avisarle al usuario en lugar de resolverlo solo.
3. Antes de terminar, revisar el código contra la guía: atributos nativos, estados de error, foco, contraste, modo oscuro y fallbacks.
4. En el resumen final, una línea con las guías que cambiaron alguna decisión (por ejemplo: "Guías: `autofill-sign-up-form` (autocomplete `new-password`)"). Si no se aplicó ninguna, no agregar nada.

## Reglas del proyecto

### Soporte de navegadores
- Las features **Baseline Widely available** se usan sin fallback.
- Las **Newly available** o de soporte limitado se usan solo con detección de soporte y degradación aceptable. Por defecto sin dependencias: un polyfill solo con el acuerdo de la regla siguiente.
- No agregar polyfills ni librerías nuevas sin preguntar. Si se acuerda una, se instala con pnpm, nunca desde un CDN (las guías a veces sugieren `esm.sh`), y se anota en `docs/Decisiones_Tecnicas.md`.
- Tailwind 4 pide como mínimo Safari 16.4+, Chrome 111+ y Firefox 128+, y el objetivo de soporte es Baseline Widely available. El piso real es, navegador por navegador, el más alto de los dos: por debajo no se promete que la app funcione.

### Componentes interactivos: shadcn/ui (Radix)
- Dialog, AlertDialog, DropdownMenu, Select, Popover, Tooltip, Sheet y toasts salen de shadcn: `pnpm dlx shadcn@4.23.0 add <componente>` desde `App/`, y quedan en `src/components/ui`. `add` instala solo las dependencias npm del componente: antes de correrlo, ver cuáles trae con `pnpm dlx shadcn@4.23.0 view <componente>` (campo `dependencies`) y preguntar por cada paquete nuevo. La CLI va fijada a la versión con la que se armó la App; subirla se decide y se anota en `docs/Decisiones_Tecnicas.md`. Revisar el diff después de cada `add`: esta versión de la CLI ya instaló una vez el paquete `cn` en lugar de usar `@/lib/utils`. Si aparece, se saca la dependencia y el componente importa `cn` de `@/lib/utils`.
- Los toasts son `sonner` (el `toast` viejo de shadcn está deprecado). Su componente trae los paquetes `sonner` y `next-themes`, y se pregunta por los dos antes de agregarlo. `next-themes` no se usa mientras el tema siga a `prefers-color-scheme`: después del `add`, en `src/components/ui/sonner.tsx` se saca el import y el `useTheme()`, el `Toaster` pasa a `theme="system"` fijo y se quita `next-themes` del `package.json`.
- Esos componentes no se reemplazan por `<dialog>`, `popover` o `<select>` con `appearance: base-select`, aunque la guía los recomiende.
- En esos casos la guía funciona como checklist de comportamiento: cierre con `Esc` y clic afuera cuando corresponde, foco inicial y foco de vuelta al disparador, bloqueo del scroll de fondo, título accesible (`DialogTitle`) y acción destructiva que no quede con el foco por defecto.
- Fuera de esos componentes, preferir HTML nativo (`<button>`, `<a>`, `<table>`, `<details>`, `<input type=...>`) antes que `div` con `onClick`.
- Pasar a un componente nativo es una decisión técnica: se pregunta y se anota en `docs/Decisiones_Tecnicas.md`.

### Estilos
- Solo clases de Tailwind y tokens de `src/index.css` (`bg-background`, `text-muted-foreground`, `text-destructive`, `text-success`...). No usar colores sueltos (`text-gray-500`, `#hex`) ni estilos inline. Excepción: los componentes generados en `src/components/ui` que se tematizan con variables CSS en `style` (por ejemplo `--normal-bg: var(--popover)` en `sonner.tsx`) las conservan, porque así toman los tokens y el modo oscuro.
- Para combinar clases, usar `cn()` de `@/lib/utils`.
- Mobile first: se escribe el estilo base para mobile y se agregan los breakpoints (`sm:`, `md:`) hacia arriba. Usar container queries (`@container`) cuando el componente tenga que adaptarse a su contenedor y no a la pantalla.
- El modo oscuro hoy sigue `prefers-color-scheme` y los tokens ya cambian solos. Si se agrega un selector de tema, seguir `dark-mode-toggle` y pasar a clase, juntas, las tres piezas que hoy siguen al sistema: el `@custom-variant dark` y el bloque `@media (prefers-color-scheme: dark)` de `src/index.css` donde cambian los tokens, y el `<meta name="color-scheme" content="light dark">` de `index.html` (que pasa a `color-scheme` en `:root` y `.dark`, para que scrollbars y controles nativos sigan al tema elegido). Si queda una sin mover, los colores no coinciden. El script que la guía pone inline en `<head>` va a un archivo propio en `App/public/` (un script clásico que Vite no empaqueta): inline choca con la CSP que se configure en CloudFront.
- Animaciones con `tw-animate-css` o transiciones de Tailwind, siempre respetando `motion-reduce:` / `motion-safe:` (`motion`).

### Formularios (React Hook Form)
- Las reglas de validación (contraseña, monedas) son las constantes de `@expense-tracker/types`. No se duplican en la App. El paquete se crea en la historia #1, igual que se instalan React Hook Form y Zustand: si un formulario llega antes y el paquete no existe, frenar y preguntar.
- `mode: 'onTouched'`: el error se muestra después de tocar el campo o al enviar, nunca mientras se escribe por primera vez (`validate-input-after-interaction`, `required-field-feedback`).
- Cada campo lleva `<label>` asociado, `name`, el `type` correcto y `autoComplete` (así se escribe en JSX): registro con `email` + `new-password`, login con `email` + `current-password` (`autofill-sign-up-form`, `autofill-sign-in-form`).
- Con error: `aria-invalid="true"` y `aria-describedby` apuntando al mensaje. Al enviar con errores, foco en el primer campo inválido (`accessible-error-announcement`). En los campos de Radix (`Select`) manejados con `Controller`, el `field.ref` va en el disparador enfocable (`SelectTrigger`); si no, React Hook Form no puede darles el foco. Ese caso entra en el test.
- Los mensajes de error son claves de i18n, igual que en el backend. Los errores del Gateway llegan ya traducidos y se muestran tal cual, salvo el código `NETWORK` (Gateway caído o respuesta que no es JSON), que llega con `message` vacío: para ese se muestra un texto traducido de la App. Hoy el Gateway solo traduce a español (`docs/API_Frontend.md`): con la historia #10 la App le manda su idioma activo, para que el error y la interfaz salgan en el mismo idioma.
- Montos: `type="text"` con `inputMode="decimal"`, no `type="number"`. Principios: se formatea y se parsea con la locale de formato del idioma (ver "Fechas, montos e idioma"); lo ambiguo da error y nunca se adivina; el estado del formulario guarda el monto normalizado (string con punto decimal, sin miles) y, si cambia el idioma o se edita un gasto existente, el campo se vuelve a formatear desde ese valor, nunca se vuelve a parsear el texto visible. Ojo: el teclado decimal de iOS muestra el separador de la región del dispositivo, no el del idioma de la App, así que la regla tiene que dejar cargar decimales con cualquiera de los dos teclados. La regla exacta de parseo se diseña con tests en la historia de gastos (#9), no acá.
- El botón de envío queda deshabilitado mientras la mutación está pendiente (`isPending` de TanStack Query) y muestra un estado de carga accesible (`spinner`).

### Fechas, montos e idioma
- La fecha de un gasto es una **fecha de calendario sin hora ni zona**. Se maneja como string `YYYY-MM-DD` de punta a punta.
- La fecha de hoy (default de un gasto nuevo) y el mes actual (lista y totales) se arman con `getFullYear()`, `getMonth()` y `getDate()` locales, nunca con `toISOString()`: da la fecha en UTC y en Argentina, después de las 21, ya es el día siguiente.
- Nunca usar `new Date('YYYY-MM-DD')` y formatear en hora local: la interpreta como UTC y en Argentina (UTC-3) muestra el día anterior. Para mostrarla, una de dos, sin mezclarlas: `new Date(y, m - 1, d)` formateada en hora local, o `new Date(Date.UTC(y, m - 1, d))` formateada con `timeZone: 'UTC'`.
- Temporal todavía no está en Safari: no se usa sin feature detection, y no se agrega el polyfill sin decidirlo (`capture-location-agnostic-data`).
- Montos con `Intl.NumberFormat(idioma, { style: 'currency', currency })`. Nunca se concatena el símbolo a mano. Los totales van separados por moneda, sin conversión.
- Todo texto visible pasa por `react-i18next` (`es` por defecto, `en`). `<html lang>` se actualiza cuando cambia el idioma (hoy no lo hace: `index.html` fija `lang="es"` y `src/i18n/i18n.ts` no escucha `languageChanged`; se agrega con el selector de idioma, en la historia #10). `Intl` no recibe el idioma tal cual sino su locale de formato: `es` → `es-AR`, `en` → `en-US`, en un único mapa. Con `es` solo, `Intl` no agrupa miles en números de 4 cifras y pone el código al final (`1500,25 ARS` en lugar de `$ 1.500,25`). El campo de monto usa esa misma locale.

### Lista de gastos y tablas
- En desktop, `<table>` real con `<caption>` (puede ser `sr-only`) y `<th scope="col">`. En mobile, el patrón apilado de `responsive-table`, sin perder la semántica.
- Textos largos (descripción, categoría) se cortan con `truncate` y el texto completo queda accesible (`single-line-overflow`).
- Estados vacío, cargando y error siempre presentes, cada uno con su texto traducido.
- Si una lista puede crecer mucho, ver `defer-rendering-heavy-content` antes de agregar virtualización.

### Datos y seguridad
- Estado del servidor solo con TanStack Query. Zustand solo para estado de UI.
- La sesión vive en la cookie `httpOnly` que maneja el Gateway. Nunca guardar tokens ni datos personales en `localStorage`/`sessionStorage`.
- Llamadas siempre a `/api/...` en el mismo origen, a través de `src/api/apiClient.ts`.
- Nunca `dangerouslySetInnerHTML` con datos del usuario. Si alguna vez hace falta HTML, seguir `sanitize-untrusted-html`.
- Para headers (CSP y demás) en CloudFront, ver `security` y `privacy`.

### Accesibilidad
- Landmarks (`<header>`, `<nav>`, `<main>`) y jerarquía de títulos sin saltos.
- Foco visible siempre (`focus-visible:ring`). Nunca `outline: none` sin reemplazo.
- Áreas táctiles de al menos 24×24 px, idealmente 44×44 en mobile (`form-factor-adaptation`).
- Botones de solo ícono (lucide) con `aria-label` traducido; el ícono lleva `aria-hidden`.
- Contraste AA en claro y en oscuro (`color`).
- Tamaños de texto en `rem`, para respetar el tamaño de letra del sistema (`respect-os-text-scale`).

### Tests (Vitest + Testing Library)
- Consultar por rol y nombre accesible (`getByRole('button', { name: ... })`, `getByLabelText`). Si un elemento no se puede encontrar así, probablemente tenga un problema de accesibilidad.
- Se mantiene el TDD del proyecto: primero el test del comportamiento, verlo fallar, después el componente.

## Guías más usadas en esta app

| Tema | Guías |
|---|---|
| Generales | `html`, `css`, `css-layout`, `js`, `forms`, `accessibility`, `performance`, `security`, `privacy` |
| Formularios y auth | `autofill-sign-up-form`, `autofill-sign-in-form`, `validate-input-after-interaction`, `required-field-feedback`, `select-menu-interaction`, `ime-safe-enter-submit`, `style-parent-with-has` |
| Accesibilidad | `accessible-error-announcement`, `respect-os-text-scale` |
| Layout responsive | `responsive-design`, `size-aware-styling`, `form-factor-adaptation` |
| Componentes | `dialog`, `menu`, `navbar`, `card`, `spinner`, `persistent-toast-notifications`, `dark-mode-toggle` |
| Listas y tablas | `responsive-table`, `single-line-overflow`, `defer-rendering-heavy-content` |
| Movimiento | `motion`, `animate-element-entry-exit`, `prevent-page-scroll-under-modal-dialog` |
| Diseño visual | `color`, `dark-mode`, `typography` |
| UX | `natural-interactions`, `content-first-noise-reduction` |
| Fechas | `capture-location-agnostic-data` |
| Performance | `break-up-long-tasks`, `optimize-image-priority` |
| Seguridad | `sanitize-untrusted-html` |

Cuando se actualizan las guías del skill global, revisar si alguna contradice estas reglas: en ese caso, las reglas se ajustan a mano.
