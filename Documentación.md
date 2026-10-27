# Documentación del proyecto

Esta página es el índice central de la documentación de Petshop App Mobile. Cada documento tiene su versión, su responsable y su enlace.

> Los documentos de Google Drive están compartidos con permiso de visualización para cualquier persona que tenga el enlace.

## Documentos formales

| Documento | Versión | Responsable | Enlace |
|---|---|---|---|
| Especificación de Requisitos de Software (IEEE 830) | 3.0 · Sprint 2 | Carlos Ferri del Castillo | [Abrir](https://docs.google.com/document/d/1tNxQCwJhRBz5yU1AFkkVnXpWV_L6Qbd_bNEh_NecHSw/edit?usp=sharing) |
| Plan de Pruebas (IEEE 829) | 2.0 · Sprint 2 | Maximiliano Fernandez | [Abrir](https://docs.google.com/document/d/11p9_oaVd5-zvhFHr1-tuewePfM13K_BgU-7VuuHzkX8/edit?usp=sharing) |
| Test Cases y matriz de trazabilidad | 2.0 · Sprint 2 | Equipo: cada integrante carga sus casos (coordina Maximiliano Fernandez) | [Abrir](https://docs.google.com/spreadsheets/d/1t8b-YALLPzPCYl_eKObw5WaSQCWDLmiNfN3-B3t4wMI/edit?usp=sharing) |
| Plan de Seguridad | Sprint 1 | Francisco Junco | [Abrir](https://drive.google.com/file/d/1ZJjG7XaDVn0OreO8f5tTthOGi7NgKyjL/view?usp=sharing) |
| Bitácora de trabajo | Sprint 1 | Equipo | [Abrir](https://docs.google.com/document/d/1riKSZn3TF7HOO6M_r1yird3V92ILlcVcgVzHWb9YrAw/edit?usp=sharing) |
| Evidencia Evaluativa III | Sprint 0 | Equipo | [Abrir](https://docs.google.com/document/d/1Sv0-jfaYLsTekfBGSrf6Xy53AZmUDTXZ/edit) |

## Páginas de la Wiki

| Página | Contenido |
|---|---|
| [[Testing]] | Estrategia de pruebas, tests automatizados, casos manuales y resultados |
| [[Ciberseguridad]] | Políticas, controles implementados y verificados, y hallazgos |
| [[Accesibilidad]] | Auditoría, correcciones y verificación de accesibilidad |
| [[Sprint 0]] · [[Sprint 1]] · [[Sprint 2]] | Ceremonias, avance y resultados de cada Sprint |
| [[Bitácoras]] | Documentación interna de trabajo del equipo |

## Entregables de software

| Entregable | Enlace |
|---|---|
| APK firmado v1.0.1 | [Release v1.0.1 · Sprint 2](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.1-sprint2) · anterior: [v1.0.0](https://github.com/Dev-team-ISPC/petshop-app-mobile/releases/tag/v1.0.0-sprint2) |
| README del proyecto | [README](https://github.com/Dev-team-ISPC/petshop-app-mobile#readme) |
| Colección de Postman | [`tests/api`](https://github.com/Dev-team-ISPC/petshop-app-mobile/tree/main/tests/api) |
| Integración continua | [GitHub Actions](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions) |
| Tablero y seguimiento | [Kanban](https://github.com/orgs/Dev-team-ISPC/projects/1) · [Milestones](https://github.com/Dev-team-ISPC/petshop-app-mobile/milestones) · [Issues](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues) |

## Datos del proyecto

| Campo | Información |
|---|---|
| Proyecto | Petshop App Mobile |
| Versión de la aplicación | 1.0.1 |
| Fecha de cierre del Sprint 2 | 14/10/2026 |
| Equipo | Dev Team ISPC |
| Plataforma | Aplicación Android nativa (Java) |
| Backend | Django REST Framework |
| Autenticación | JWT mediante SimpleJWT |
| Base de datos | MySQL |
| Despliegue | Render, con HTTPS |

## Alcance

Petshop App Mobile es una libreta sanitaria digital para mascotas desarrollada como aplicación Android nativa.

La aplicación permite:

- Registrar e iniciar sesión.
- Acceder a un panel según el rol.
- Gestionar mascotas.
- Consultar el carnet sanitario.
- Registrar vacunaciones.
- Solicitar y gestionar turnos.
- Consultar próximas dosis y turnos desde la Agenda.
- Gestionar el perfil.
- Enviar consultas.
- Acceder a contenido institucional.
- Gestionar usuarios y servicios como administrador.
- Eliminar la cuenta y los datos asociados.

## Arquitectura

La solución se compone de:

1. Aplicación Android nativa desarrollada en Java.
2. Comunicación HTTP mediante Retrofit y OkHttp.
3. API REST desarrollada con Django REST Framework, desplegada en Render con HTTPS.
4. Autenticación mediante access token y refresh token.
5. Persistencia de datos en MySQL.

La aplicación envía información entre Activities mediante extras de los Intents.

## Entidades principales

- Usuario.
- Mascota.
- Vacuna.
- Vacunación.
- Servicio.
- Turno.
- Consulta.

Las entidades Producto y Categoría permanecen únicamente como herencia del sistema web anterior.

## Cambios de alcance respecto de la versión 1.0 (definidos en el Sprint 1)

- Se excluyeron el catálogo de productos, el carrito y las funciones comerciales.
- La aplicación móvil se especifica como Android nativa desarrollada en Java.
- El frontend Angular pertenece al sistema web anterior y queda fuera del alcance móvil.
- Se incorporó la entidad Servicio.
- Se incorporó la pantalla Agenda.
- El backend fue reescrito para atender los requerimientos móviles.
- Se implementó autenticación JWT.
- Se implementó autorización por rol y propiedad.
- Se agregaron requerimientos de accesibilidad, despliegue y protección de datos.

## Anexos del IEEE 830

### Anexo I

- Diagrama entidad-relación.
- Modelo relacional.
- Script actualizado de la base de datos.

### Anexo II

- Capturas de las Activities.
- Estados de las pantallas según el rol.
- Videos de navegación y de autenticación.

### Anexo III

- Plan de Pruebas.
- Test Cases y matriz de trazabilidad.
- Plan de Seguridad.
- Colección de Postman.
- Wiki.
- Kanban y Milestones.

## Repositorios

- [Repositorio principal](https://github.com/Dev-team-ISPC/petshop-app-mobile)
- [Sistema web anterior](https://github.com/Dev-team-ISPC/petshop-app)
- [Actividades móviles](https://github.com/Dev-team-ISPC/AplicacionMovil)
