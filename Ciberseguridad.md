# Ciberseguridad

## Plan de Seguridad

El Plan de Seguridad de Petshop App Mobile se basa en los principios de confidencialidad, integridad y disponibilidad, junto con las buenas prácticas de OWASP.

El backend fue reescrito e incorpora autenticación JWT, autorización según el rol y validación de propiedad de los recursos.

## Estado de las medidas de seguridad

### Medidas implementadas

- Autenticación JWT mediante Django REST Framework SimpleJWT.
- Access token con una duración de 60 minutos.
- Refresh token con una duración de 7 días.
- Rotación y revocación de refresh tokens.
- Autorización según el rol del usuario.
- Validación de propiedad de los recursos.
- Contraseñas almacenadas mediante hash.
- Política de contraseñas validada en el backend.
- Secretos almacenados mediante variables de entorno.
- `DEBUG` deshabilitado por defecto.
- Configuración explícita de los orígenes permitidos mediante CORS.
- Limitación de solicitudes en registro, inicio de sesión y contacto.

### Medidas pendientes para Sprint 2

- Despliegue del backend mediante HTTPS con certificado válido.
- Registro de auditoría de accesos.
- Sistema de gestión de riesgos.
- Definición de frecuencia y responsables para cada política.
- Procedimiento de respaldo y recuperación de la base de datos.

## Objetivo

Proteger los datos de cuentas, credenciales y registros asociados a las mascotas mediante controles de confidencialidad, integridad y disponibilidad.

## Documentación

- [Plan de seguridad del Proyecto Integrador](https://drive.google.com/file/d/1ZJjG7XaDVn0OreO8f5tTthOGi7NgKyjL/view?usp=sharing)

## Hallazgos y políticas planificadas

| Hallazgo o riesgo | Política | Vulnerabilidad mitigada | Evidencia esperada |
|---|---|---|---|
| Exposición de secretos | Guardar claves y credenciales en variables de entorno y excluir `.env` | Configuración incorrecta y fallas criptográficas | Revisión de repositorio y `.gitignore` |
| Modo de desarrollo en producción | Configurar `DEBUG=False` por ambiente | Configuración incorrecta y fuga de información | Respuesta controlada ante error |
| Orígenes amplios | Permitir sólo orígenes autorizados | Configuración incorrecta | Configuración CORS y prueba negativa |
| Endpoints privados accesibles | Exigir autenticación consistente | Fallas de autenticación y control de acceso | Respuesta 401 sin credencial |
| Cambio manual de ID | Validar propietario y rol en el backend | Pérdida de control de acceso | Respuesta 403 o 404 ante recurso ajeno |
| Dependencias innecesarias o vulnerables | Revisar y actualizar dependencias periódicamente | Cadena de suministro | Informe de auditoría |
| Pérdida de datos | Realizar respaldos y definir recuperación | Disponibilidad | Procedimiento y prueba de restauración |

## Autenticación

El sistema implementa autenticación JWT mediante Django REST Framework SimpleJWT.

Cuando un usuario inicia sesión correctamente, el backend entrega:

- Un access token de corta duración.
- Un refresh token utilizado para renovar la sesión.

El access token se envía en las solicitudes privadas mediante el encabezado:

`Authorization: Bearer <access_token>`

Cuando el usuario cierra sesión, el refresh token se revoca para impedir su reutilización.

La autenticación se complementa con controles de autorización según el rol y la propiedad de los recursos.

### Diseño propuesto

Se propone usar JWT con Django REST Framework SimpleJWT porque la aplicación cliente consume una API REST y necesita presentar una credencial en solicitudes posteriores sin reenviar la contraseña. El diseño debe contemplar access token de corta duración, refresh token, expiración, revocación o rotación según la configuración elegida y transmisión por HTTPS.

## Política de contraseñas

Las contraseñas deben cumplir las siguientes condiciones:

- Más de ocho caracteres.
- Al menos una letra mayúscula.
- Al menos una letra minúscula.
- Al menos un número.
- Al menos un carácter especial.

La validación se realiza en el backend y las contraseñas se almacenan mediante hash. El sistema nunca registra, almacena ni devuelve contraseñas en texto plano.

## Issues vinculadas

- [#25 — Proteger secretos mediante variables de entorno](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/25)
- [#26 — Configurar DEBUG mediante el entorno](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/26)
- [#27 — Restringir la configuración CORS](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/27)
- [#28 — Proteger endpoints privados](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/28)
- [#29 — Implementar autorización por propietario y rol](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/29)
- [#30 — Revisar dependencias](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/30)
- [#31 — Configurar expiración y revocación de JWT](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/31)
- [#32 — Implementar política de contraseñas](https://github.com/Dev-team-ISPC/petshop-app-mobile/issues/32)

## Evidencias de implementación

Completar en iteraciones posteriores con Pull Requests, commits, pruebas, capturas y bugs vinculados. Diferenciar siempre entre controles diseñados, implementados y verificados.


### Sprint 2 · evidencias verificadas

*Agregado el 26/10/2026 por Maximiliano Fernandez. No modifica el resto de la página.*

| Control | Estado | Evidencia |
|---|---|---|
| **Video de demostración** (SEC-S2-07): registro con contraseña robusta y rol fijo de cliente, login fallido con mensaje genérico, sesión con access y refresh token, interfaz según el rol, 403 de la API a un cliente en `/api/usuarios/` y cierre de sesión con el refresh invalidado | Verificado | [video_autenticacion.mp4](https://drive.google.com/file/d/1WFYJksobAN51jrYDFnHipjOuClYiccB4/view) (2:47) · #111 |
| Registros de seguridad (inicios de sesión, intentos fallidos, accesos denegados, cambios de rol), sin contraseñas ni tokens | Implementado y probado | PR #140 · 8 tests de Django |
| **Autorización por propietario (IDOR):** un cliente no puede ver, modificar ni borrar recursos de otro cambiando el id (responde 404) | Implementado y probado | PR #156 · 7 tests de Django (`RecursosAjenosTest`) y 2 pedidos de Postman |
| **Minimización de datos (H2):** el selector de veterinarios devuelve sólo `id` y `nombre` | Corregido y probado | PR #156 · `VeterinariosTest` |
| Tests de seguridad en el pipeline | En cada push y Pull Request | [Ejecución del CI](https://github.com/Dev-team-ISPC/petshop-app-mobile/actions/runs/40422385353) |
