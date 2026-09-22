# Documentación del proyecto

## Documento principal

La documentación formal de Petshop App Mobile se encuentra en la Especificación de Requisitos de Software IEEE 830.

- [Abrir Especificación de Requisitos de Software IEEE 830](https://docs.google.com/document/d/1tNxQCwJhRBz5yU1AFkkVnXpWV_L6Qbd_bNEh_NecHSw/edit?usp=sharing)

| Campo | Información |
|---|---|
| Proyecto | Petshop App Mobile |
| Versión actual | 2.0 |
| Fecha de revisión | 20/09/2026 |
| Equipo | Dev Team ISPC |
| Plataforma | Aplicación Android nativa |
| Backend | Django REST Framework |
| Autenticación | JWT mediante SimpleJWT |
| Base de datos | MySQL |

> El documento debe contar con permisos de visualización o comentario para permitir su revisión.

## Alcance actualizado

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

## Cambios respecto de la versión 1.0

- Se excluyeron el catálogo de productos, el carrito y las funciones comerciales.
- La aplicación móvil se especifica como Android nativa desarrollada en Java.
- El frontend Angular pertenece al sistema web anterior y queda fuera del alcance móvil.
- Se incorporó la entidad Servicio.
- Se incorporó la pantalla Agenda.
- El backend fue reescrito para atender los requerimientos móviles.
- Se implementó autenticación JWT.
- Se implementó autorización por rol y propiedad.
- Se agregaron requerimientos de accesibilidad, despliegue y protección de datos.
- Las Historias de Usuario funcionales fueron replanificadas para Sprint 2.

## Arquitectura

La solución se compone de:

1. Aplicación Android nativa desarrollada en Java.
2. Comunicación HTTP mediante Retrofit y OkHttp.
3. API REST desarrollada con Django REST Framework.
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

## Documentación complementaria

- [[Testing]]
- [[Ciberseguridad]]
- [[Bitácoras]]
- [[Sprint 0]]
- [[Sprint 1]]
- [[Sprint 2]]
- [Tablero Kanban](https://github.com/orgs/Dev-team-ISPC/projects/1)
- [Issues](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues)
- [Milestones](https://github.com/Dev-team-ISPC/petshop-app-mobile/milestones)

## Anexos del IEEE 830

### Anexo I

- Diagrama entidad-relación.
- Modelo relacional.
- Script actualizado de la base de datos.

### Anexo II

- Capturas de las Activities.
- Estados de las pantallas según el rol.
- Video de navegación.

### Anexo III

- Plan de Pruebas.
- Test Cases.
- Plan de Seguridad.
- Colección de Postman.
- Wiki.
- Kanban y Milestones.

## Repositorios

- [Repositorio principal](https://github.com/Dev-team-ISPC/petshop-app-mobile)
- [Sistema web anterior](https://github.com/Dev-team-ISPC/petshop-app)
- [Actividades móviles](https://github.com/Dev-team-ISPC/AplicacionMovil)