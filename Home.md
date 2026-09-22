# Petshop App Mobile

Bienvenidos a la Wiki de **Petshop App Mobile**, proyecto desarrollado por estudiantes de la Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales del ISPC.

## Descripción

Petshop App Mobile es una aplicación Android nativa que funciona como libreta sanitaria digital para mascotas.

La aplicación permite gestionar mascotas, consultar su carnet sanitario, registrar vacunaciones, solicitar turnos veterinarios y consultar una agenda con próximas dosis y turnos.

El sistema cuenta con acceso diferenciado para clientes, veterinarios y administradores, y consume una API REST desarrollada en Django.

> La aplicación móvil no incluye catálogo de productos, carrito ni funciones de comercio electrónico.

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
- Pull Requests.
- Wiki.
- Bitácora de trabajo.
- Documento IEEE 830.

Cada Sprint registra las ceremonias Planning, Daily, Review y Retrospective.

## Sprints

- [[Sprint 0]]
- [[Sprint 1]]
- [[Sprint 2]]

## Documentación del proyecto

- [[Documentación]]
- [[Bitácoras]]
- [[Testing]]
- [[Ciberseguridad]]
- [Documento IEEE 830](https://docs.google.com/document/d/1tNxQCwJhRBz5yU1AFkkVnXpWV_L6Qbd_bNEh_NecHSw/edit?usp=sharing)
- [Tablero Kanban](https://github.com/orgs/Dev-team-ISPC/projects/1)
- [Milestones](https://github.com/Dev-team-ISPC/petshop-app-mobile/milestones)
- [Issues](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues)

## Repositorios relacionados

- [Petshop App Mobile](https://github.com/Dev-team-ISPC/petshop-app-mobile): repositorio principal de Proyecto Integrador II.
- [Petshop App](https://github.com/Dev-team-ISPC/petshop-app): sistema web desarrollado durante el módulo anterior.
- [AplicacionMovil](https://github.com/Dev-team-ISPC/AplicacionMovil): actividades prácticas de Aplicaciones Móviles.

El sistema web Angular del módulo anterior permanece como un proyecto separado y no forma parte del alcance de la aplicación Android.

## Estado del proyecto

El Sprint 1 se concentró en:

- Análisis y documentación.
- Diseño de las pantallas.
- Actualización del modelo de datos.
- Reescritura del backend.
- Implementación de JWT.
- Planificación de pruebas.
- Plan de Seguridad.

El desarrollo de la aplicación Android y la ejecución de las pruebas se concentran en el Sprint 2.