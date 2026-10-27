# Informe de Accesibilidad · Sprint 2

> **Responsable:** Maximiliano Fernandez · **Versión auditada:** APK v1.0.0 ([Release v1.0.0-sprint2](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2)) · **Fecha:** 26/10/2026 · **Pautas:** WCAG 2.2 nivel AA y guías de accesibilidad de Android
>
> Volver a [[Testing]] · Issues: [etiqueta accesibilidad](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues?q=label%3Aaccesibilidad) · Evidencias: [carpeta de Drive](https://drive.google.com/drive/folders/1xq-r8aFD7GahfkI7xMDqur_zF8sDnw10)

## 1. Resumen

| Herramienta | Tipo | Dispositivo | Alcance | Resultado |
|---|---|---|---|---|
| Accessibility Test Framework (ATF) | Automática, en cada flujo de Espresso | Emulador Pixel 7 Pro · Android 13 | Login, Registro, Inicio, Mis mascotas, Carnet | **0 errores** en 7/7 tests |
| Accessibility Scanner | Manual (modo grabación) | **Motorola moto g31 · Android 12** (físico) | 8 pantallas | 39 avisos → **6 hallazgos**, 5 falsos positivos, 7 aceptados |
| TalkBack | Manual | **Motorola moto g31 · Android 12** (físico) | Login → Mis mascotas → Carnet → Turnos → Cerrar sesión | **1 hallazgo** |
| Tamaño de letra al máximo (`font_scale` 1.3) | Manual | Emulador Pixel 7 Pro · Android 13 | Carnet (cliente y veterinario), Turnos | Confirma BUG-ACC-04 |

**7 hallazgos** cargados como Issue, con pantalla, problema, impacto, medición y evidencia. **3 corregidos** en la versión 1.0.1 (PR #158) y **4 abiertos**, con la corrección propuesta.

## 2. Hallazgos

| ID | Issue | Pantalla | Problema | Medido | WCAG | Severidad | Estado |
|---|---|---|---|---|---|---|---|
| BUG-ACC-01 | #159 | Mis mascotas, Carnet | Botón + verde agua | 1,77:1 (mín. 3) | 1.4.11 | Media | ✅ Corregido (PR #158) |
| BUG-ACC-02 | #160 | Turnos, Agenda, Usuarios, Servicios, Consultas, Inicio | Texto del chip elegido | 3,65:1 (mín. 4,5) | 1.4.3 | Media | 🔲 Abierto · Sprint 3 |
| BUG-ACC-03 | #161 | Login | TalkBack no lee el error de credenciales | — | 4.1.3 | Alta | ✅ Corregido (PR #158) |
| BUG-ACC-04 | #162 | Carnet | Título y subtítulo se superponen con letra grande (barra de altura fija) | — | 1.4.4 | Media | ✅ Corregido (PR #158) |
| BUG-ACC-05 | #163 | Mis mascotas | Ícono ▶ de cada fila | 1,84:1 (mín. 3) | 1.4.11 | Baja | 🔲 Abierto · Sprint 3 |
| BUG-ACC-06 | #164 | Carnet · Turnos | La etiqueta de «Cancelar turno» no contiene el texto visible | — | 2.5.3 | Baja | 🔲 Abierto · Sprint 3 |
| BUG-ACC-07 | #165 | Login, Registro, Formulario, Mis mascotas, Carnet | Campos y botones con altura fija | — | 1.4.4 | Media | 🔲 Abierto · Sprint 3 |

### Antes de la corrección

**BUG-ACC-04 · Carnet con letra grande:** el subtítulo queda cortado. En la del veterinario se ve también el + verde agua (BUG-ACC-01).

| Cliente, letra normal | Cliente, letra grande | Veterinario, letra grande |
|---|---|---|
| [📷 bug-acc-04-antes-cliente-letra-normal.png](https://drive.google.com/file/d/1dfbIlSSJEW5LXS0C2gaAbknz31YGdkI6/view) | [📷 bug-acc-04-antes-cliente-letra-grande.png](https://drive.google.com/file/d/1w7qa0qci9vDMlKjAA_uITI4AsqmHAONn/view) | [📷 bug-acc-04-antes-vet-letra-grande.png](https://drive.google.com/file/d/1wGQBvEoynUxCedJEysYLJGauN6VwFMuh/view) |

**BUG-ACC-02 · Chip elegido:**

[📷 bug-acc-02-antes-chip-turnos.png](https://drive.google.com/file/d/1K2kiwqfKnmGQzeDwTOF20B2so0SAlcgQ/view)

### Después de la corrección

Versión 1.0.1 ([Release v1.0.1-sprint2](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.1-sprint2)), emulador Pixel 7 Pro · Android 13, 27/10/2026.

| Hallazgo | Antes (v1.0.0) | Después (v1.0.1) |
|---|---|---|
| **BUG-ACC-04** · Carnet, cliente, letra grande | [📷 subtítulo cortado](https://drive.google.com/file/d/1w7qa0qci9vDMlKjAA_uITI4AsqmHAONn/view) | [📷 «Carnet de Rocco» y la franja completa](https://drive.google.com/file/d/11gU3pKlPd64TB9k02pzUQfQ8cXZjyBFf/view) |
| **BUG-ACC-04** · Carnet, veterinario, letra grande | [📷 el dueño no se lee](https://drive.google.com/file/d/1wGQBvEoynUxCedJEysYLJGauN6VwFMuh/view) | [📷 «Perro · Labrador · Dueño: Juan Pérez» completo](https://drive.google.com/file/d/1ujZQymqXB424X3lvWiZ5Jsvy_FarKR1B/view) |
| **BUG-ACC-04** · Carnet, cliente, letra normal | [📷 título y subtítulo en la barra](https://drive.google.com/file/d/1dfbIlSSJEW5LXS0C2gaAbknz31YGdkI6/view) | [📷 una línea en la barra y franja de datos](https://drive.google.com/file/d/1ANKVI72eAWFwYagl5KCenwYW3v8q5M4I/view) |
| **BUG-ACC-01** · Botón + | [📷 verde agua, 1,77:1](https://drive.google.com/file/d/1qAlrBeMyGXy6bekyAdwaGd4Q9_78ensd/view) | [📷 azul, 5,17:1](https://drive.google.com/file/d/1RHxUBVubW6i7JInktDl7cmqA7FN4lEqh/view) |
| **BUG-ACC-03** · Error del login | Hallazgo de TalkBack, sin captura | [📷 mensaje de error](https://drive.google.com/file/d/1CJaObOcvfq7h4H4wVZNNmjJK1jwixtpn/view) · ahora con `accessibilityLiveRegion`, que hace que TalkBack lo anuncie |

En la captura de Mis mascotas todavía se ven los íconos ▶ grises: es BUG-ACC-05, que sigue abierto.

## 3. Avisos del Scanner que no son hallazgos

Una herramienta automática estima; no reemplaza la revisión. Cada aviso se verificó contra el código y se midió con la fórmula de contraste de WCAG.

| Aviso | Pantallas | Cantidad | Decisión | Por qué |
|---|---|---|---|---|
| Contraste del texto `#7B8798` sobre `#F8FAFC` = 3,48:1 | Login, Registro, Mis mascotas (buscador) | 5 | **Falso positivo** | El texto de ayuda (hint) de los campos es `#64748B` = **4,55:1** y cumple. El Scanner tomó como color del texto el del **borde del campo** (`borde_campo` = `#7B8798`), que está pegado al texto |
| «Ajuste de texto» en `action_bar` | Agenda, Formulario, Mis mascotas, Registro | 4 | **Aceptado** | Es la barra estándar de Android y en esas pantallas tiene una sola línea, que entra con letra grande. El problema real era el carnet, con dos líneas (BUG-ACC-04). Migrar a `MaterialToolbar` queda para el Sprint 3 |
| «Ajuste de texto» en `avatar` | Mis mascotas | 3 | **Aceptado** | Círculo decorativo de 52 dp con **una letra** (la inicial de la mascota); entra con letra grande |

**Total:** 39 avisos = 22 en los 6 hallazgos del Scanner (01: 2 · 02: 1 · 04: 2 · 05: 3 · 06: 2 · 07: 17) + 5 falsos positivos + 7 aceptados. Detalle completo en el [informe del Scanner](https://drive.google.com/file/d/1lH7MB17phNT2z4s_mcVs0MECA2zJb4Xa/view).

## 4. Lo que ya cumplía

- **ATF en todos los flujos de Espresso** (`PruebaUi`): 0 errores de etiquetas, tamaño táctil y contraste.
- `accessibilityLiveRegion` en los mensajes de 9 pantallas (Registro, Splash, Inicio, Carnet, Agenda, Formulario de turno, Usuarios, Servicios, Consultas): TalkBack anuncia cargas, errores y listas vacías. Faltaba en el Login (BUG-ACC-03).
- Etiquetas (`contentDescription`) en todos los botones de ícono; los íconos decorativos con `@null`.
- Correcciones de la revisión del 05/10, verificadas: borde de los campos (1,48:1 → 3,65:1), ícono del teléfono (2,55:1 → 5,17:1, en azul), subtítulo de la barra en blanco puro (5,17:1).
- Áreas táctiles de 48 dp en botones y filas: el Scanner no marcó ninguna.

## 5. Método

1. **Automático:** ATF activado con `AccessibilityChecks.enable()` en la clase base de los flujos de Espresso; un error de accesibilidad hace fallar el test.
2. **Accessibility Scanner:** modo grabación, recorriendo Login, Registro, Mis mascotas, Formulario de mascota, Carnet (Vacunas y Turnos) y Agenda, con las cuentas del `seed`.
3. **TalkBack:** recorrido completo sólo con gestos, verificando qué se lee, en qué orden y si hay elementos inalcanzables.
4. **Letra grande:** tamaño de fuente del sistema al máximo y revisión de las pantallas con más texto.
5. **Clasificación:** cada aviso se verificó en el código y se midió el contraste; los hallazgos reales se cargaron como Issue con la etiqueta `accesibilidad`.

## 6. Pendientes para el Sprint 3

- Corregir BUG-ACC-02, 05, 06 y 07.
- Migrar las barras a `MaterialToolbar` con altura variable.
- Repetir el Scanner y TalkBack sobre la versión con las correcciones, ejecutados por otro integrante.
