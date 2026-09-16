# Especificación de Requisitos de Software IEEE 830

## Petshop App Mobile

**Versión:** 1.0  
**Fecha:** 15 de septiembre de 2026  
**Equipo:** Dev Team ISPC

### Control de versiones

| Versión | Fecha | Descripción |
|---|---|---|
| 1.0 | 15/09/2026 | Documento inicial para Sprint 0 y Sprint 1 |

## 1 Introducción

### 1.1 Propósito

Este documento especifica los requerimientos funcionales y no funcionales de Petshop App Mobile. Sirve como acuerdo de alcance, fuente del Product Backlog y referencia para diseño, desarrollo, pruebas y seguridad.

### 1.2 Alcance

Petshop App Mobile es una libreta digital para mascotas. Centraliza datos de los animales, vacunaciones, próximas dosis y turnos, y ofrece acceso según los roles cliente, veterinario y administrador. Complementa el sistema desarrollado durante el módulo Programador Web y busca que la información pueda consultarse desde dispositivos móviles.

El incremento de Sprint 1 prioriza la navegación entre pantallas, la pantalla de contacto, la revisión del modelo relacional y API, la planificación de pruebas y el diseño de seguridad. JWT se diseña en este sprint, pero no se declara implementado.

### 1.3 Definiciones y abreviaturas

| Término | Definición |
|---|---|
| API REST | Interfaz HTTP utilizada por el frontend para comunicarse con el backend |
| Activity | Pantalla o vista navegable de la aplicación móvil |
| JWT | Token firmado para autenticar solicitudes sin reenviar la contraseña |
| RF | Requerimiento funcional |
| RNF | Requerimiento no funcional |
| US | Historia de usuario |
| TC | Caso de prueba |
| CIA | Confidencialidad, integridad y disponibilidad |

### 1.4 Referencias

- [Repositorio principal](https://github.com/Dev-team-ISPC/petshop-app-mobile)
- [Repositorio Programador Web](https://github.com/Dev-team-ISPC/petshop-app)
- [Repositorio de actividades móviles](https://github.com/Dev-team-ISPC/AplicacionMovil)
- Documentación Ciberseguridad App Petshop Mobile (https://docs.google.com/document/d/1ya8T_t_RSZDmOsG1vNWVWRDl039tSZMJ/edit?usp=sharing&ouid=113671147371655243826&rtpof=true&sd=true)
- Proyecto ABP 2026 del ISPC Primer Cuatrimestre (https://github.com/Dev-team-ISPC/petshop-app)

### 1.5 Equipo

| Integrante | Usuario GitHub |
|---|---|
| Claudio Nicolas Audicio | NicolasAudicio |
| Francisco Junco | FranJL075 |
| Lautaro Ancillotti | lnancillotti |
| Maximiliano Fernandez | lanusroots |
| Carlos Ferri del Castillo | Carlos-Ferri-Del-Castillo |
| Cesar Ramiro Ruggieri | subrami22 |

## 2 Descripción general

### 2.1 Perspectiva del producto

La solución reutiliza y adapta el frontend Angular y el backend Django REST del proyecto web previo. El frontend consume servicios REST y el backend administra persistencia, autenticación y reglas de acceso. La versión móvil deberá conservar una navegación clara, permitir regresar desde pantallas hijas y transferir el identificador de la mascota hacia su carnet digital.

### 2.2 Funciones del producto

- Gestión de cuentas y sesiones.
- Panel según rol.
- Alta y consulta de mascotas.
- Carnet digital con vacunaciones y próximas dosis.
- Gestión de turnos.
- Catálogo de productos.
- Contacto e información institucional.
- Administración de usuarios y productos.

### 2.3 Tipos de usuario

| Rol | Capacidades esperadas |
|---|---|
| Visitante | Consultar inicio, información institucional, productos, registrarse e iniciar sesión |
| Cliente | Consultar y gestionar sus mascotas, carnets y turnos autorizados |
| Veterinario | Consultar y actualizar registros sanitarios autorizados |
| Administrador | Gestionar usuarios, productos y recursos habilitados por el sistema |

### 2.4 Entorno operativo

- Dispositivo móvil compatible con Android 5 o superior.
- Navegador moderno durante el desarrollo web.
- Frontend Angular 21 y TypeScript.
- Backend Django 6 con Django REST Framework.
- MySQL.

### 2.5 Restricciones

- Deben existir las ramas `main`, `develop` y `release`.
- La versión evaluable de cada sprint debe quedar integrada en `main`.
- Los secretos no pueden versionarse.
- Cada integrante debe registrar contribuciones en GitHub.
- Sprint 1 puede presentar pantallas navegables sin toda la lógica terminada.

### 2.6 Suposiciones y dependencias

- El backend estará disponible para las funciones que requieran persistencia.
- Los datos de una mascota se identificarán mediante su ID durante la navegación.
- La autenticación actual será reemplazada o fortalecida con JWT en una iteración posterior.

## 3 Requisitos específicos

### 3.1 Requerimientos funcionales

| ID | Requerimiento | Prioridad | Criterio verificable |
|---|---|---|---|
| RF01 | El sistema debe permitir registrar un usuario con nombre, correo único y contraseña válida. | Alta | Se crea la cuenta o se informa el motivo del rechazo. |
| RF02 | El sistema debe permitir iniciar y cerrar sesión. | Alta | Con credenciales válidas se accede al panel; al cerrar sesión se elimina la sesión local. |
| RF03 | El sistema debe mostrar un panel y opciones acordes con el rol. | Alta | Cliente, veterinario y administrador no visualizan exactamente las mismas acciones. |
| RF04 | El cliente debe poder registrar una mascota con sus datos obligatorios. | Alta | La mascota queda asociada al dueño autenticado. |
| RF05 | El usuario autorizado debe poder consultar las mascotas que puede gestionar. | Alta | La lista no expone mascotas ajenas sin autorización. |
| RF06 | El usuario autorizado debe poder abrir el carnet digital de una mascota. | Alta | La navegación transfiere el ID correcto y muestra los datos correspondientes. |
| RF07 | El usuario autorizado debe poder consultar y registrar vacunaciones. | Alta | Se muestran fecha, vacuna, próxima dosis y veterinario. |
| RF08 | El usuario autorizado debe poder consultar y registrar turnos. | Media | El turno queda asociado a la mascota seleccionada. |
| RF09 | Cualquier usuario debe poder consultar el catálogo de productos. | Media | Se muestran nombre, descripción, precio y stock disponible. |
| RF10 | El usuario debe poder enviar un formulario de contacto válido. | Alta | Se valida nombre, correo y mensaje y se confirma el envío. |
| RF11 | El visitante debe poder consultar la sección Quiénes somos. | Baja | La sección es accesible desde la navegación pública. |
| RF12 | El administrador debe poder gestionar usuarios y productos. | Media | Las operaciones administrativas sólo están disponibles para el rol autorizado. |

### 3.2 Requerimientos no funcionales

| ID | Categoría | Requerimiento | Verificación |
|---|---|---|---|
| RNF01 | Compatibilidad | La aplicación móvil debe soportar Android 5 o superior. | Prueba en dispositivo o emulador compatible. |
| RNF02 | Usabilidad | La navegación debe permitir regresar desde una pantalla hija a su pantalla de origen. | Recorrido manual documentado. |
| RNF03 | Responsive | La interfaz no debe perder ni superponer contenido desde 320 px de ancho. | Pruebas de interfaz en resoluciones definidas. |
| RNF04 | Rendimiento | En entorno local con un usuario, las respuestas principales de API deberían completarse en menos de 500 ms, excluyendo condiciones externas. | Medición con herramienta de red o Postman. |
| RNF05 | Confidencialidad | Secretos, tokens y credenciales de base de datos deben residir en variables de entorno. | Revisión del repositorio y `.gitignore`. |
| RNF06 | Contraseñas | Las contraseñas deben almacenarse mediante hash y nunca en texto plano. | Inspección de persistencia y prueba de registro. |
| RNF07 | Autenticación | Todo endpoint privado debe rechazar solicitudes no autenticadas. | Casos de prueba de API con y sin credenciales. |
| RNF08 | Autorización | El backend debe validar rol y propiedad del recurso. | Prueba de modificación de ID y respuesta 403/404. |
| RNF09 | Configuración | `DEBUG` debe estar deshabilitado en producción y depender del entorno. | Revisión de configuración y respuesta ante error. |
| RNF10 | CORS | Sólo deben permitirse orígenes autorizados. | Revisión de configuración y prueba desde origen no permitido. |
| RNF11 | Disponibilidad | Debe definirse un mecanismo de respaldo y recuperación de la base. | Evidencia del procedimiento y prueba planificada. |
| RNF12 | Mantenibilidad | Las dependencias deben revisarse y justificarse periódicamente. | Auditoría de `requirements.txt` y `package.json`. |

## 4 Historias de usuario y Product Backlog

| ID | Historia de usuario | RF | Prioridad | Sprint propuesto |
|---|---|---|---|---|
| US01 | Como visitante quiero registrarme para acceder a funciones personalizadas. | RF01 | Alta | Sprint 1 |
| US02 | Como usuario quiero iniciar sesión para acceder de forma segura a mi panel. | RF02 | Alta | Sprint 1 |
| US03 | Como usuario quiero ver un panel acorde a mi rol para utilizar sólo las funciones autorizadas. | RF03 | Alta | Sprint 1 |
| US04 | Como cliente quiero registrar y consultar mis mascotas para mantener sus datos organizados. | RF04-RF05 | Alta | Sprint 1 |
| US05 | Como usuario autorizado quiero abrir el carnet digital de una mascota para consultar su historial. | RF06 | Alta | Sprint 1 |
| US06 | Como usuario autorizado quiero consultar y registrar vacunaciones para seguir el esquema sanitario. | RF07 | Alta | Sprint 2 |
| US07 | Como cliente quiero consultar y registrar turnos para organizar la atención veterinaria. | RF08 | Media | Sprint 2 |
| US08 | Como visitante quiero consultar productos para conocer la oferta disponible. | RF09 | Media | Sprint 1 |
| US09 | Como usuario quiero enviar una consulta para comunicarme con la organización. | RF10 | Alta | Sprint 1 |
| US10 | Como visitante quiero conocer la organización para saber quién presta el servicio. | RF11 | Baja | Sprint 1 |
| US11 | Como administrador quiero gestionar usuarios para mantener el sistema. | RF12 | Media | Sprint 2 |
| US12 | Como administrador quiero gestionar productos para mantener el catálogo. | RF12 | Media | Sprint 2 |

### 4.1 Criterios de aceptación principales

**US01 Registro**

- Dado un correo no registrado y datos válidos, cuando se confirma el formulario, entonces se crea la cuenta.
- Dado un correo existente, cuando se confirma el registro, entonces se informa el error y no se duplica la cuenta.
- Dada una contraseña inválida, cuando se confirma el registro, entonces se indican los requisitos incumplidos.

**US02 Inicio de sesión**

- Dadas credenciales válidas, cuando el usuario inicia sesión, entonces accede al panel correspondiente.
- Dadas credenciales inválidas, entonces el sistema no concede acceso y muestra un mensaje genérico.

**US04 Mascotas**

- Dado un cliente autenticado, cuando completa los datos obligatorios, entonces la mascota queda asociada a su cuenta.
- Cuando consulta la lista, no debe visualizar mascotas ajenas sin autorización.

**US05 Carnet digital**

- Dada una mascota seleccionada, cuando se abre su carnet, entonces la pantalla recibe su ID y muestra el registro correcto.
- Desde el carnet se puede regresar a la lista de mascotas.

**US09 Contacto**

- Dado un formulario válido, cuando se envía, entonces se confirma la operación.
- Dado un correo inválido o un mensaje demasiado corto, entonces se impide el envío y se informa el campo a corregir.

## 5 Interfaces externas

### 5.1 Interfaz de usuario

Las pantallas mínimas del recorrido de Sprint 1 son Inicio, Registro, Inicio de sesión, Dashboard, Mascotas, Carnet digital, Productos, Quiénes somos y Contacto. Las vistas administrativas pueden incorporarse al recorrido del rol administrador.

### 5.2 Interfaz de software

El frontend se comunica con una API REST Django. Los recursos actuales incluyen usuarios, mascotas, turnos, vacunas, vacunaciones, categorías y productos.

### 5.3 Comunicaciones

En producción debe utilizarse HTTPS. Los endpoints privados deben recibir una credencial válida. Se propone JWT con access token de corta duración y refresh token, almacenados y transmitidos de forma segura.

## 6 Modelo de datos

Las entidades actuales son Usuario, Mascota, Turno, Vacuna, Vacunación, Categoría y Producto. Las relaciones principales son:

- Un Usuario posee cero o más Mascotas.
- Una Mascota posee cero o más Turnos.
- Una Mascota posee cero o más Vacunaciones.
- Un Producto pertenece a una Categoría.

Se debe revisar que todas las consultas de mascotas, turnos y vacunaciones filtren por propietario o autorización y no devuelvan colecciones globales a usuarios sin privilegios.

## 7 Seguridad

El plan se apoya en confidencialidad, integridad y disponibilidad. Incluye variables de entorno, hash de contraseñas, `DEBUG` deshabilitado en producción, CORS restrictivo, autenticación en endpoints privados, autorización por rol y propiedad, revisión de dependencias, respaldos y recuperación.

La autenticación actual utiliza un token propio. Se propone migrar a JWT con Django REST Framework SimpleJWT. Hasta que se implemente y pruebe, el estado del requisito es **diseñado y planificado**.

## 8 Plan de verificación

Cada RF tendrá al menos un caso de prueba trazable. Para Sprint 1 se planifican doce casos, dos por cada uno de los seis integrantes. Se registrarán en Wiki Testing con precondiciones, datos, pasos, resultado esperado, resultado obtenido, estado, evidencia y responsable.

## 9 Trazabilidad

| RF | US | Test Cases iniciales |
|---|---|---|
| RF01 | US01 | TC01, TC02 |
| RF02 | US02 | TC03, TC04 |
| RF03 | US03 | TC11 |
| RF04-RF05 | US04 | TC05, TC06 |
| RF06 | US05 | TC07, TC08 |
| RF09 | US08 | TC12 |
| RF10 | US09 | TC09, TC10 |

## Anexo I Arquitectura y modelos

Insertar aquí el diagrama de arquitectura, el DER y el modelo relacional actualizado. Los archivos existentes `backend/DER.jpg` y `backend/Modelo Relacional.jpg` pueden utilizarse después de verificar que coincidan con los modelos actuales.

## Anexo II Capturas de las Activities

Incorporar capturas legibles y rotuladas del recorrido:

1. Inicio.
2. Registro.
3. Inicio de sesión.
4. Dashboard por rol.
5. Mascotas.
6. Carnet digital de una mascota.
7. Productos.
8. Quiénes somos.
9. Contacto.
10. Administración de usuarios y productos, si se demuestra el rol administrador.

Añadir el enlace al video de navegación de hasta cinco minutos y la fecha de grabación.

## Anexo III Documentación complementaria

- Enlace al Plan de Pruebas y planilla de Test Cases. (En proceso)
- Enlace al Plan de Seguridad y diseño de autenticación. (En proceso)
- Enlace a la Wiki del proyecto. (En proceso)
- Enlace al Kanban y Milestones. (En proceso)
