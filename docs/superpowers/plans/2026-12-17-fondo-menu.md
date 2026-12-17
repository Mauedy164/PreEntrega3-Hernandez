# Plan: Fondo "Marfil y dorado" para el menú de comida

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Cambiar los fondos azul/naranja de los paneles del menú de comida por crema marfil con borde dorado y texto oscuro legible.

**Architecture:** Cambio puramente presentacional. Se edita `scss/layout/_menu.scss` y se refleja el mismo cambio dirigido en `css/style.css` compilado (no hay SASS en el proyecto; se evita recompilar el archivo completo para no generar un diff masivo).

**Tech Stack:** HTML/CSS estático con SCSS como fuente.

**Spec:** `docs/superpowers/specs/2026-12-17-fondo-menu-design.md`

## Global Constraints

- Colores exactos del spec: paneles `#F6F1E7` (General) y `#EFF0E4` (Vegano); borde `#C6A15B`; texto `#3B3B3B`; subtítulos de curso `#A98B4F`.
- No cambiar layout, tipografías, imágenes ni otras páginas.
- `scss/layout/_menu.scss` y `css/style.css` deben quedar en sync.
- No hay infraestructura de tests: la verificación es por grep + revisión visual en navegador.

## Review Focus

- Todo el texto dentro de `.menu` debe verse oscuro sobre crema (los `h2`/`h3` heredan el color de `.menu`; verificar que no quede texto blanco ilegible). — Se cubre en el step 5 (revisión visual).
- En móvil (≤576px) los paneles se apilan: los colores nuevos y el borde deben conservarse. — Se cubre en el step 5.
- Las fotos de comida circulares deben seguir destacando sobre el fondo crema. — Se cubre en el step 5.
- Los cambios en CSS deben tocar solo reglas del menú (ninguna otra sección). — Se cubre en el step 4 (grep) y step 6 (diff del commit).
- `css/style.css.map` quedará desincronizado en las líneas editadas; aceptado, no bloquea.

---

### Task 1: Nuevos fondos del menú (SCSS + CSS compilado)

**Files:**
- Modify: `scss/layout/_menu.scss`
- Modify: `css/style.css` (reglas `.menu` en ~línea 467)

**Interfaces:**
- Consumes: nada (primer y único task)
- Produces: nada posterior

- [ ] **Step 1: Verificar estado actual (falla la verificación post-cambio)**

Run: `grep -n "rgba(21, 14, 210\|rgba(210, 119, 14" scss/layout/_menu.scss css/style.css`
Expected: 4 coincidencias (2 por archivo). Si hay 0, el cambio ya está aplicado.

- [ ] **Step 2: Editar `scss/layout/_menu.scss`**

Dejar el bloque `.menu` así:

```scss
.menu{
    display: flex;
    color: #3B3B3B;
    width: 100%;
    &__general{
        background-color: #F6F1E7;
    }
    &__vegetariano{
        background-color: #EFF0E4;
    }
    &__general, &__vegetariano{
        flex: 1;
        padding: 10px;
        text-align: center;
        border: 1px solid #C6A15B;
        li{
            list-style-type: none;
        }
    }
}
```

Y agregar justo después de la regla `.titulo__menu`:

```scss
.titulo__menu--general{
    color: #A98B4F;
}
```

- [ ] **Step 3: Reflejar los mismos cambios en `css/style.css`**

En las reglas `.menu` (~línea 467): `color: white;` → `color: #3B3B3B;`; `background-color: rgba(21, 14, 210, 0.568);` → `background-color: #F6F1E7;`; `background-color: rgba(210, 119, 14, 0.498);` → `background-color: #EFF0E4;`; en el selector combinado `.menu__general, .menu__vegetariano {` agregar `border: 1px solid #C6A15B;`. Después de la regla `.titulo__menu { ... }` agregar:

```css
.titulo__menu--general {
  color: #A98B4F;
}
```

- [ ] **Step 4: Verificar con grep (ahora debe pasar)**

Run: `grep -n "rgba(21, 14, 210\|rgba(210, 119, 14" scss/layout/_menu.scss css/style.css` → Expected: sin coincidencias (exit 1).
Run: `grep -c "#F6F1E7\|#EFF0E4\|#C6A15B\|#3B3B3B\|#A98B4F" scss/layout/_menu.scss css/style.css` → Expected: ≥4 ocurrencias por archivo.

- [ ] **Step 5: Revisión visual en navegador**

Abrir `HTML/Menu.html` en el navegador: paneles crema con borde dorado, todo el texto oscuro y legible, subtítulos en bronce, fotos circulares intactas. Redimensionar a <576px y confirmar que el apilado conserva colores y bordes. Pedir confirmación visual al usuario.

- [ ] **Step 6: Commit**

```bash
git add scss/layout/_menu.scss css/style.css docs/superpowers/plans/2026-12-17-fondo-menu.md
git commit -m "Fondo marfil y dorado para el menú de comida"
```