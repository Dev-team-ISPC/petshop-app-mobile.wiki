# Testing — Sprint 2

**Petshop App Mobile · Dev Team ISPC** · Responsable: Maximiliano Fernandez · Última actualización: 14/10/2026

Punto de entrada único a la documentación de calidad del proyecto.

| Documento | Enlace |
|---|---|
| Plan de Pruebas (IEEE 829) | [Abrir en Google Docs](https://docs.google.com/document/d/11p9_oaVd5-zvhFHr1-tuewePfM13K_BgU-7VuuHzkX8/edit?usp=sharing) |
| Planilla de Test Cases (hojas: Casos, Seguridad, Accesibilidad) | [Abrir en Google Sheets](https://docs.google.com/spreadsheets/d/1t8b-YALLPzPCYl_eKObw5WaSQCWDLmiNfN3-B3t4wMI/edit?usp=sharing) |
| Matriz de trazabilidad | Hoja **Trazabilidad** de la [planilla](https://docs.google.com/spreadsheets/d/1t8b-YALLPzPCYl_eKObw5WaSQCWDLmiNfN3-B3t4wMI/edit?usp=sharing) |
| Informe de Accesibilidad | [Accesibilidad](Accesibilidad) |
| Casos de prueba de seguridad | [Ciberseguridad → sección 8](Ciberseguridad) |
| Tablero Kanban | [Project del equipo](https://github.com/orgs/Dev-team-ISPC/projects/1) |
| Release entregado (APK firmado) | [v1.0.0 · Sprint 2](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2) |
| Historial de ejecuciones del pipeline | [GitHub Actions](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions) |
| Issues de automatización | [Etiqueta automatización](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues?q=label%3Aautomatización) |
| Issues de accesibilidad | [Etiqueta accesibilidad](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues?q=label%3Aaccesibilidad) |
| Bugs | [Etiqueta bug](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues?q=label%3Abug) |

---

## 1. Estrategia de automatización

### 1.1 La pirámide del proyecto

```
                    ┌───────────────────────┐
                    │   E2E (Appium): 0     │  deseable → Sprint 3
                 ┌──┴───────────────────────┴──┐
                 │ UI instrumentada: 7 tests    │  Espresso, 3 flujos
              ┌──┴──────────────────────────────┴──┐
              │ API caja negra: 53 pedidos,        │  Postman + Newman
              │ 247 verificaciones                 │
           ┌──┴────────────────────────────────────┴──┐
           │ Integración de red: 11 tests             │  MockWebServer
        ┌──┴──────────────────────────────────────────┴──┐
        │ Unitarios: 96 tests (app) + 8 tests (backend)  │  JUnit / Django
        └────────────────────────────────────────────────┘
```

La base es ancha porque los tests unitarios son rápidos (milisegundos), deterministas y baratos de mantener. Hacia arriba hay menos tests porque cada uno es más lento y más frágil, y se reservan para los flujos críticos.

### 1.2 Detalle por capa

| Capa | Herramienta | Mínimo del Sprint 2 | Implementado | Dónde |
|---|---|---|---|---|
| Unitaria local (JVM) | JUnit 4 | 6 tests (ViewModel + validador) | **96 tests** en 8 clases | `android/app/src/test` |
| Integración de red | MockWebServer + Retrofit | 2 tests (200 y 500) | **11 tests** en 2 clases | `android/app/src/test/.../data/api` |
| API (caja negra) | Postman + Newman | Sprint 3 | **53 pedidos, 247 verificaciones**, con casos negativos (`NEG`) y de seguridad (`SEG`) | `tests/api/` |
| UI instrumentada | Espresso + Screen Objects | 1 flujo crítico | **3 flujos, 7 tests**, 5 Screen Objects | `android/app/src/androidTest` |
| Accesibilidad automática | Accessibility Test Framework | Activado en el test de Espresso | Activado en **todos** los flujos (`PruebaUi`) | `soporte/PruebaUi.java` |
| Backend | Django test runner | — | **8 tests** de los registros de seguridad | `backend/api/tests.py` |
| Sistema (UI Automator) | — | Si la app lo requiere | **No aplica** (ver 1.4) | — |
| E2E (Appium) | — | Deseable | No se hizo (Sprint 3) | — |

### 1.3 Qué se automatizó y por qué

Se aplicó el checklist de decisión de la cátedra: **ejecución repetitiva**, **resultado determinista** y **costo menor que ejecutar a mano N veces**.

| Se automatizó | Por qué |
|---|---|
| Validadores (contraseña, email, peso, mensaje, duración) | Se ejecutan en cada formulario; tienen valores límite que conviene verificar en cada cambio |
| Reglas de negocio (estados del turno, próxima dosis, accesos por rol, fechas) | Lógica pura, determinista; un error pasa inadvertido en una prueba manual |
| Capa de red (token, renovación, parseo, errores 400/403/500) | Es lo que más se rompe al refactorizar y es imposible de forzar a mano (un 500 o un token vencido) |
| Contrato de la API y permisos por rol | 53 pedidos encadenados; a mano llevaría horas por ejecución |
| Flujos críticos: login, registro, mascotas → carnet | El recorrido principal del cliente y el bug de la devolución (Login → Registro) |

| No se automatizó | Por qué |
|---|---|
| Pruebas exploratorias y de usabilidad | Requieren criterio humano |
| Recorrido con TalkBack | Hay que escuchar qué se anuncia y si el orden de lectura tiene sentido |
| Auditoría con Accessibility Scanner | Es una herramienta manual sobre la app instalada |
| Casos de un solo uso (por ejemplo, la prueba de humo en Android 5) | El costo de automatizar supera al de ejecutarlos una vez |

### 1.4 Justificaciones y desviaciones

- **AUT-SYS (UI Automator): no aplica.** La app no solicita permisos peligrosos (ubicación, cámara, notificaciones) ni interactúa con otras apps. Sólo usa `INTERNET` y `ACCESS_NETWORK_STATE`, que Android concede al instalar sin mostrar ningún diálogo. No hay flujo del sistema que automatizar.
- **AUT-UNIT-02 (ViewModel con repositorio simulado): desviación documentada.** La app no usa la arquitectura ViewModel: las Activities llaman a la capa de red. En su lugar, la lógica se extrajo a clases puras (`Validaciones`, `Estados`, `Fechas`, `ReglasVacunacion`, `ReglasHome`, `ReglasSplash`) que se prueban en la JVM, y la sesión se abstrajo en la interfaz `AlmacenTokens` para poder reemplazarla por una versión en memoria. Migrar una pantalla (Login) a ViewModel con su repositorio queda planificado para el Sprint 3.
- **AUT-NET-01 ("un repositorio contra MockWebServer").** No hay clase repositorio: se prueba la interfaz `PetshopApi` armada con el **cliente real** (los mismos interceptores, el mismo authenticator y el mismo conversor que usa la app) mediante `ApiClient.construirCon(url, almacén)`. Cubre lo mismo que pide el mínimo: parseo del JSON y manejo de errores sin red real.
- **AUT-UI-03 (prohibido `Thread.sleep()`).** Ningún test usa `Thread.sleep()`. La clase `Esperar` reintenta la verificación cada 100 ms con un tope de 5 segundos, porque Espresso no espera los pedidos de red que OkHttp hace en segundo plano. Funciona sin fallos intermitentes porque el servidor es simulado y responde en milisegundos, pero sigue siendo una espera por sondeo: la solución definitiva (un `IdlingResource` de OkHttp) queda para el Sprint 3, como indica el documento de mínimos.

### 1.5 Patrón y nomenclatura

- Todos los tests siguen el patrón **AAA**, con los comentarios `// Arrange`, `// Act` y `// Assert`.
- Nombres de la forma `condicion_resultadoEsperado`, por ejemplo `password_de8Caracteres_esInvalida`.
- Los flujos de Espresso no contienen `onView` ni `withId`: los ids viven sólo en los Screen Objects (`androidTest/.../pantallas`).
- Los flujos de Espresso no dependen de internet: `PruebaUi` levanta un MockWebServer dentro del teléfono.

---

## 2. Correspondencia de códigos

El equipo numeró sus issues siguiendo el documento completo del Proyecto ABP. Esta tabla relaciona cada código del **documento de mínimos del Sprint 2** con los issues y los tests que lo cumplen.

### 2.1 Mínimos del Sprint 2 → implementación

| Mínimo | Qué pide | Cómo se cumple | Issues |
|---|---|---|---|
| AUT-UNIT-01 | Tests en `app/src/test/java`, en el paquete de la clase que prueban | Los 10 archivos de `src/test` | #74, #82, #90, #106, #120, #123 |
| AUT-UNIT-02 | ViewModel con 2 tests (caso feliz y de error) y repositorio simulado | **Desviación documentada** (1.4) | — |
| AUT-UNIT-03 | Un validador con al menos 4 tests por clases de equivalencia y valores límite | `ValidacionesAccesoTest` (16), `ValidacionesMascotaTest` (8), `ValidacionesServicioTest` (6) | #74, #82, #106 |
| AUT-UNIT-04 | Patrón AAA y nombres `condicion_resultadoEsperado` | Todos los tests | — |
| AUT-NET-01 | La capa de red contra MockWebServer, nunca contra la red real | `RedApiTest`, `RedTurnosVacunasTest` | #124, #125, #121 |
| AUT-NET-02 | Respuesta 200 que se convierte en objetos y respuesta 500 que no rompe la app | `RedTurnosVacunasTest`: `..._respuesta200_seConviertenEnObjetos` y `turnosDeMascota_respuesta500_seManejaSinRomperse` | #121 |
| AUT-UI-01 | Un flujo crítico con `ActivityScenario` | `FlujoLoginTest`, `FlujoRegistroTest`, `FlujoCarnetTest` | #75, #83, #122 |
| AUT-UI-02 | Al menos un Screen Object con las reglas del patrón | 5 Screen Objects (PR #144) | #143 |
| AUT-UI-03 | Sin `Thread.sleep()` | Cumplido (ver 1.4) | — |
| ACC-01 | `AccessibilityChecks.enable()` en el test de Espresso | En `PruebaUi`, para todos los flujos: **0 errores** | #108 |
| ACC-02 | Accessibility Scanner en 3 pantallas y al menos 2 hallazgos cargados como Issue | Ver [Accesibilidad](Accesibilidad) | #85 |

### 2.2 Códigos del equipo → tests

| Código | Issue | Test | Autor |
|---|---|---|---|
| AUT-UNIT-01 | #74 | `util/ValidacionesAccesoTest` | Francisco Junco |
| AUT-UNIT-02 | #82 | `util/ValidacionesMascotaTest` | Lautaro Ancillotti |
| AUT-UNIT-03 | #90 | `util/FechasTest` | Cesar Ramiro Ruggieri |
| AUT-UNIT-04 | #106 | `util/EstadosTest`, `util/ValidacionesServicioTest` | Carlos Ferri del Castillo |
| AUT-UNIT-05 | #120 | `util/ReglasVacunacionTest` | Maximiliano Fernandez (reasignada, PR #151) |
| AUT-UNIT-06 | #123 | `ui/home/ReglasHomeTest`, `ui/splash/ReglasSplashTest` | Maximiliano Fernandez |
| AUT-NET-01 y 02 | #124, #125 | `data/api/RedApiTest` | Maximiliano Fernandez |
| AUT-NET-03 | #121 | `data/api/RedTurnosVacunasTest` | Maximiliano Fernandez (reasignada, PR #151) |
| AUT-API-01 a 03 | #126 | `tests/api/Petshop-API.postman_collection.json` | Maximiliano Fernandez |
| AUT-UI-01 | #75 | `flujos/FlujoLoginTest` | Francisco Junco |
| AUT-UI-02 | #83 | `flujos/FlujoRegistroTest` | Lautaro Ancillotti |
| AUT-UI-03 | #122 | `flujos/FlujoCarnetTest` | Maximiliano Fernandez (reasignada, PR #151) |
| AUT-SYS-01 | #76 | No aplica (1.4) | — |
| ACC-01 a ACC-05 | #85, #86, #87, #108, #109 | Ver [Accesibilidad](Accesibilidad) | Equipo |

> Las tareas #120, #121 y #122 estaban planificadas inicialmente para Claudio Nicolás Audicio. Para completar la entrega del Sprint 2 a tiempo quedaron a cargo de Maximiliano Fernandez, como prevé la contingencia del riesgo R2 del Plan de Pruebas (el detalle está en los comentarios de cada issue).

---

## 3. Cómo ejecutar las pruebas

### 3.1 Requisitos previos

| Requisito | Versión | Notas |
|---|---|---|
| JDK | 17 | El que trae Android Studio (carpeta `jbr`) u otro JDK 17 instalado |
| Android SDK | API 34 para compilar | Lo instala Android Studio |
| Emulador o dispositivo | Android 5.0 (API 21) o superior | Los flujos se ejecutaron en un emulador Pixel 7 Pro (API 33) y en un Motorola moto g200 5G (Android 12) |
| Python | 3.12 | Sólo para los tests del backend y para levantar la API local |
| Node.js | 20 | Sólo para Newman |

### 3.2 `local.properties` (no se versiona)

```properties
# Ruta del SDK (Android Studio la completa sola al abrir el proyecto)
sdk.dir=C\:\\Users\\TU_USUARIO\\AppData\\Local\\Android\\Sdk

# Opcional: apuntar la app debug a un backend local. Sin esta línea usa Render.
# API_URL=http://10.0.2.2:8000/api/
```

No contiene secretos. Los tests de la app **no** usan esta URL: levantan su propio servidor simulado.

### 3.3 Comandos

Desde `android/`:

```powershell
# Tests unitarios y de red (JVM, sin emulador)
.\gradlew.bat testDebugUnitTest

# Una sola clase
.\gradlew.bat testDebugUnitTest --tests "com.devteamispc.petshop.util.ValidacionesAccesoTest"

# Flujos de Espresso (emulador abierto, con la pantalla encendida)
.\gradlew.bat connectedDebugAndroidTest

# Si falla con "Unknown platform error ... UTP" y NullPointerException
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.experimental.androidTest.useUnifiedTestPlatform=false"
```

> En PowerShell, los parámetros `-P` con puntos van entre comillas: si no, PowerShell los parte en dos.

Desde `backend/`:

```powershell
$env:DJANGO_SETTINGS_MODULE = "config.settings_pruebas"
python manage.py test api
```

Desde `tests/api/`, con la API levantada y los datos del `seed`:

```powershell
npm install -g newman newman-reporter-htmlextra
newman run Petshop-API.postman_collection.json -e local.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export reportes\api.html
```

### 3.4 Dónde quedan los reportes

| Suite | Reporte |
|---|---|
| Unitarios y de red | `android/app/build/reports/tests/testDebugUnitTest/index.html` |
| Espresso | `android/app/build/reports/androidTests/connected/debug/index.html` |
| Newman | `tests/api/reportes/api.html` |

### 3.5 En el pipeline

`.github/workflows/ci.yml` se ejecuta en cada push y en cada Pull Request a `main`, `develop` y `release`:

- **App · tests unitarios y de red:** `testDebugUnitTest`.
- **API · colección Postman con Newman:** levanta el backend con SQLite y los datos del `seed`, y corre la colección.

Los reportes HTML quedan como **artefactos** de cada ejecución (pestaña Actions → la ejecución → Artifacts). Los flujos de Espresso necesitan un emulador y por ahora se ejecutan en local; llevarlos al pipeline queda para el Sprint 3.

---

## 4. Resultados

### 4.1 Última ejecución completa

| Suite | Fecha | Versión | Resultado | Evidencia |
|---|---|---|---|---|
| Unitarios y de red (app) | 14/10/2026 | `main` · tag `v1.0.0-sprint2` | **107 / 107** ✅ | [Ejecución del pipeline en `main`](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions/runs/38662790917) |
| Espresso + ATF | 13/10/2026 | Ramas del Sprint 2 sobre `develop`, emulador Pixel 7 Pro API 33 | **7 / 7** ✅, 0 errores de accesibilidad | Reporte HTML de Gradle (ejecución local) |
| Espresso por integrante | 14/10/2026 | Cada flujo en su Pull Request (#148, #150, #151) | ✅ en cada PR | Reporte HTML de Gradle de cada PR |
| Backend | 13/10/2026 | PR #140 | **8 / 8** ✅ | [PR #140](https://github.com/Dev-team-ISPC/petshop-app-mobile/pull/140) |
| Newman | 14/10/2026 | `main` · tag `v1.0.0-sprint2` | **53 pedidos, 247 verificaciones, 0 fallas** ✅ | [Ejecución del pipeline en `main`](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions/runs/38662790917) |
| APK firmado (prueba de humo) | 14/10/2026 | Release v1.0.0 | Login inválido y válido, Mis mascotas, carnet, sesión persistente y cierre de sesión ✅ | [Release v1.0.0](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2) |
| Casos manuales | 14/10/2026 | Release v1.0.0 | En ejecución: cada integrante carga sus casos y resultados | Hojas **Resumen** y **Casos** de la [planilla](https://docs.google.com/spreadsheets/d/1t8b-YALLPzPCYl_eKObw5WaSQCWDLmiNfN3-B3t4wMI/edit?usp=sharing) |

### 4.2 Fallos detectados por las pruebas

| Fallo | Cómo se detectó | Estado |
|---|---|---|
| BUG01: "Registrate" volvía al Login (devolución de la Evidencia 2) | Prueba manual del docente | Corregido (PR #66); prueba de regresión automática en `FlujoRegistroTest` |
| Borrar un servicio o una vacuna en uso devolvía 500 | Revisión de seguridad del backend | Corregido: ahora 409 (PR #140), con test |
| H1: el administrador puede cambiar el estado de un turno por la API | Revisión de la matriz de autorización | Abierto, planificado para el Sprint 3 ([Ciberseguridad → 9](Ciberseguridad)) |
| H2: la lista de veterinarios expone email y teléfono | Revisión de la matriz de autorización | Abierto, planificado para el Sprint 3 |
| Hallazgos de accesibilidad | Accessibility Scanner y TalkBack | Ver [Accesibilidad](Accesibilidad) |

---

## 5. Accesibilidad

- **Automática:** el Accessibility Test Framework está activado en todos los flujos de Espresso. En cada clic o escritura revisa la pantalla completa (tamaño de las áreas táctiles, contraste, etiquetas). Criterio de aceptación: **0 errores**. Resultado: 0 errores en Login, Registro, Inicio, Mis mascotas y Carnet.
- **Manual:** auditoría con Accessibility Scanner y recorrido con TalkBack. Resultados, hallazgos e Issues en el [Informe de Accesibilidad](Accesibilidad).

---

## 6. Gestión en el tablero

- Cada requerimiento de testing tiene su Issue con su código y la etiqueta `automatización` o `accesibilidad`, dentro del Milestone **Sprint 2**.
- Un test pasa a **Done** sólo cuando entró por un Pull Request revisado y con el pipeline en verde.
- Los Pull Requests van a `develop`; los issues se cierran al mergear, con un comentario que indica el Pull Request.
- Cada integrante es autor de al menos un test automatizado, visible en su commit y en su Pull Request.
- Las ramas `feature/*`, `develop` y `release` no se borran al mergear: quedan como evidencia del proceso.
- La entrega se publica por el flujo `develop → release → main`, con una aprobación en cada paso, y se marca con un tag y un Release en GitHub.
