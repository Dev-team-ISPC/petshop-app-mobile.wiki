# Petshop App Mobile

Bienvenidos a la Wiki de **Petshop App Mobile**, proyecto desarrollado por estudiantes de la Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales del ISPC.

> **Versión actual: v1.0.1 · Sprint 2, con las correcciones de las devoluciones.** [Descargar el APK](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.1-sprint2) (Android 5.0 o superior).

## Descripción

Petshop App Mobile es una aplicación Android nativa que funciona como libreta sanitaria digital para mascotas.

La aplicación permite gestionar mascotas, consultar su carnet sanitario, registrar vacunaciones, solicitar turnos veterinarios y consultar una agenda con próximas dosis y turnos.

El sistema cuenta con acceso diferenciado para clientes, veterinarios y administradores, y consume una API REST desarrollada en Django.

> La aplicación móvil no incluye catálogo de productos, carrito ni funciones de comercio electrónico.

## Accesos rápidos

| Recurso | Enlace |
|---|---|
| APK y notas de la versión | [Release v1.0.1 · Sprint 2](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.1-sprint2) · anterior: [v1.0.0](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2) |
| Videos | [Demostración de la app](https://drive.google.com/file/d/16c9s9x3hpeIohC30naFHlJGf9KNXWGHz/view) · [Autenticación y autorización](https://drive.google.com/file/d/1WFYJksobAN51jrYDFnHipjOuClYiccB4/view) |
| API desplegada | `https://petshop-api-sk23.onrender.com/api/` (plan gratuito: puede tardar hasta un minuto en responder la primera vez) |
| Repositorio | [petshop-app-mobile](https://github.com/Dev-team-ISPC/petshop-app-mobile) |
| Índice de documentos | [[Documentación]] |
| Tablero Kanban | [Proyecto](https://github.com/orgs/Dev-team-ISPC/projects/1) |
| Milestones e Issues | [Milestones](https://github.com/Dev-team-ISPC/petshop-app-mobile/milestones) · [Issues](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues) |
| Integración continua | [GitHub Actions](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions) |

## Alcance tecnológico

### Aplicación móvil

- Android Studio.
- Java.
- Android 5.0, API 21, o superior.
- Retrofit y OkHttp.
- Gson.
- Navegación mediante Activities e Intents.

### Backend

- Django 6.
- Django REST Framework.
- Autenticación JWT mediante SimpleJWT.
- MySQL.
- Autorización por rol y propiedad de los recursos.
- Despliegue en Render con HTTPS.

### Pruebas

- Tests unitarios con JUnit.
- Tests de red con MockWebServer.
- Tests de interfaz con Espresso y Screen Objects.
- Tests del backend con Django.
- Colección de Postman ejecutada con Newman.
- Integración continua con GitHub Actions.

## Funcionalidades principales

- Registro e inicio de sesión.
- Panel personalizado según el rol.
- Gestión de mascotas.
- Carnet sanitario digital.
- Registro y consulta de vacunaciones.
- Solicitud y gestión de turnos.
- Agenda de próximas dosis y turnos.
- Gestión del perfil.
- Formulario de contacto.
- Sección institucional con contenido multimedia.
- Administración de usuarios y servicios.
- Eliminación de cuenta y datos asociados.

## Equipo de desarrollo

| Integrante | GitHub |
|---|---|
| Claudio Nicolas Audicio | [NicolasAudicio](https://github.com/NicolasAudicio) |
| Francisco Junco | [FranJL075](https://github.com/FranJL075) |
| Lautaro Ancillotti | [lnancillotti](https://github.com/lnancillotti) |
| Maximiliano Fernandez | [lanusroots](https://github.com/lanusroots) |
| Carlos Ferri del Castillo | [Carlos-Ferri-Del-Castillo](https://github.com/Carlos-Ferri-Del-Castillo) |
| Cesar Ramiro Ruggieri | [subrami22](https://github.com/subrami22) |

## Organización del proyecto

El proyecto se gestiona mediante Scrum, utilizando:

- GitHub Issues.
- Milestones.
- Tablero Kanban.
- Pull Requests con revisión obligatoria.
- Flujo de ramas `feature/*` → `develop` → `release` → `main`.
- Wiki.
- Bitácora de trabajo.
- Documento IEEE 830.

Cada Sprint registra las ceremonias Planning, Daily, Review y Retrospective.

## Sprints

| Sprint | Foco |
|---|---|
| [[Sprint 0]] | Conformación del equipo y Evidencia Evaluativa III |
| [[Sprint 1]] | Análisis, documentación, reescritura del backend y JWT |
| [[Sprint 2]] | Desarrollo de la app Android, testing automatizado, seguridad, accesibilidad y releases v1.0.0 y v1.0.1 |

## Documentación del proyecto

- [[Documentación]]: índice central con todos los documentos y sus enlaces.
- [[Testing]]
- [[Ciberseguridad]]
- [[Accesibilidad]]
- [[Bitácoras]]

## Repositorios relacionados

- [Petshop App Mobile](https://github.com/Dev-team-ISPC/petshop-app-mobile): repositorio principal de Proyecto Integrador II.
- [Petshop App](https://github.com/Dev-team-ISPC/petshop-app): sistema web desarrollado durante el módulo anterior.
- [AplicacionMovil](https://github.com/Dev-team-ISPC/AplicacionMovil): actividades prácticas de Aplicaciones Móviles.

El sistema web Angular del módulo anterior permanece como un proyecto separado y no forma parte del alcance de la aplicación Android.

## Estado del proyecto

Al cierre del Sprint 2 (14/10/2026):

- Aplicación Android completa, integrada con la API desplegada en Render mediante HTTPS y JWT.
- Roles cliente, veterinario y administrador, con autorización validada en el backend.
- Registros de seguridad en el backend.
- 130 tests automatizados (96 unitarios, 11 de red, 7 de Espresso y 16 del backend) y 53 pedidos de Postman en la integración continua.
- APK firmado y publicado en el [Release v1.0.0](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2) (14/10/2026).
- Correcciones de las devoluciones (26 y 27/10/2026): carnet, IDOR, minimización de datos, auditoría de accesibilidad con 7 hallazgos y video de autenticación. [Release v1.0.1](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.1-sprint2).

El detalle de lo realizado, las ceremonias y los pendientes para el Sprint 3 se encuentra en [[Sprint 2]].
