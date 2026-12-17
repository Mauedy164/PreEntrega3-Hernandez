# Diseño: Fondo nuevo para el menú de comida — Opción A "Marfil y dorado"

**Fecha:** 2026-12-17 · **Estado:** pendiente de aprobación

## Intención y porqué

El usuario no le gusta el fondo actual de los paneles del menú de comida (`HTML/Menu.html`): azul fuerte `rgba(21,14,210,0.568)` y naranja fuerte `rgba(210,119,14,0.498)` con texto blanco, que choca con la elegancia del resto de la invitación (encabezado `#EDEDE9`, Playfair Display, tonos suaves). Se eligió un fondo nuevo vía mockups en navegador; la opción ganadora fue **A. Marfil y dorado**.

## Metas

- Paneles "General" y "Vegano" con crema cálido y fino borde dorado, coherentos con la invitación.
- Texto legible sobre fondo claro (hoy es blanco).

## No-metas

- No cambia el layout (dos columnas, grid móvil), ni las imágenes, ni la tipografía de títulos.
- No toca otras páginas.

## Enfoques considerados

Cuatro paletas en mockups (`.superpowers/brainstorm/24974-1797542414/`): A marfil/dorado, B salvia/rosa, C noche elegante, D minimalista blanco. **Elegida: A** — la más clásica y la que mejor sigue el encabezado `#EDEDE9`.

## Decisiones (lo que ya se definió)

En `scss/layout/_menu.scss`:

- `.menu` `color: white` → `#3B3B3B` (texto oscuro legible)
- `.menu__general` fondo → `#F6F1E7`
- `.menu__vegetariano` fondo → `#EFF0E4`
- Borde de 1px `#C6A15B` en ambos paneles
- Subtítulos de curso (`h3.titulo__menu--general`) → bronce `#A98B4F`
- Tipografía y layout intactos

## Queda a criterio de quien implemente

- Compilación: no hay SASS en el proyecto (el CSS se compiló externamente). Regenerar con `npx -y sass scss/style.scss css/style.css` para mantener SCSS y CSS en sync; el CSS compilado debe reflejar los mismos cambios.