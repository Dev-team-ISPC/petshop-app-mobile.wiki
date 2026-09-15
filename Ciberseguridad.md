## Plan de Seguridad (Estado: Diseñado / Planificado)

El equipo realizó un análisis inicial de seguridad del proyecto Petshop App Mobile,
considerando los principios de Confidencialidad, Integridad y Disponibilidad (CIA)
y vulnerabilidades asociadas a OWASP Top 10.

## Documentación

- Documentación_Ciberseguridad_AppPetShop
  [Google Docs]

- Documentación_Ciberseguridad_AppPetShop.pdf
  [PDF]

## Autenticación

Se propone migrar el mecanismo actual de autenticación hacia JWT utilizando
SimpleJWT para Django REST Framework.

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