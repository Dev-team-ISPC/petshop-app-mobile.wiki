## Plan de Seguridad (Estado: Diseñado / Planificado)

El equipo realizó un análisis inicial de seguridad del proyecto Petshop App Mobile, considerando los principios de Confidencialidad, Integridad y Disponibilidad (CIA), y vulnerabilidades asociadas a OWASP Top 10.

## Principales medidas planificadas

- Variables de entorno para secretos.
- DEBUG deshabilitado en producción.
- Configuración restrictiva de CORS.
- Autenticación para endpoints privados.
- Autorización y validación de propiedad de recursos.
- Revisión periódica de dependencias.
- Contraseñas robustas y almacenadas mediante hash.
- Access Token y Refresh Token.
- Control de sesiones.
- SSL/TLS.
- Auditorías de seguridad.

## Objetivo

Proteger los datos de cuentas, credenciales y registros asociados a las mascotas mediante controles de confidencialidad, integridad y disponibilidad.

## Documentación

- [Documento colaborativo del Plan de Seguridad](URL)
- [PDF revisado por el equipo](URL)
- [Curso Introducción a Ciberseguridad y evidencias](URL)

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

### Estado actual

El backend utiliza una autenticación custom que cubre registro e inicio de sesión básicos. No debe describirse como JWT implementado.

### Diseño propuesto

Se propone usar JWT con Django REST Framework SimpleJWT porque la aplicación cliente consume una API REST y necesita presentar una credencial en solicitudes posteriores sin reenviar la contraseña. El diseño debe contemplar access token de corta duración, refresh token, expiración, revocación o rotación según la configuración elegida y transmisión por HTTPS.

### Contraseñas

- Al menos ocho caracteres como requisito inicial, sujeto a revisión del equipo.
- Validación del lado servidor.
- Almacenamiento mediante hash del framework.
- Nunca registrar ni devolver la contraseña.
- Mensajes de autenticación que no revelen si el correo o la contraseña fue el dato incorrecto.

## Issues vinculadas

- #SEC01 Variables de entorno.
- #SEC02 DEBUG por ambiente.
- #SEC03 CORS restrictivo.
- #SEC04 Autenticación de endpoints.
- #SEC05 Autorización por propietario y rol.
- #SEC06 Auditoría de dependencias.
- #SEC07 Migración a JWT.
- #SEC08 Política de contraseñas.
- #SEC09 Respaldo y recuperación.

## Evidencias de implementación

Completar en iteraciones posteriores con Pull Requests, commits, pruebas, capturas y bugs vinculados. Diferenciar siempre entre controles diseñados, implementados y verificados.

