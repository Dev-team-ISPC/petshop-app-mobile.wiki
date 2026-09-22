# 1 Plan de Pruebas inicial

### 1.1 Objetivo

Verificar que las funciones seleccionadas para Petshop App Mobile cumplan los requerimientos funcionales y los criterios de aceptación, y que la navegación no exponga datos ni acciones no autorizadas.

### 1.2 Alcance

Durante el Sprint 1 se planifican pruebas de registro, autenticación JWT, roles, mascotas, carnet digital, agenda y contacto.

Los doce Test Cases iniciales se ejecutarán durante el Sprint 2, cuando se encuentre disponible la aplicación Android y el backend desplegado.

### 1.3 Fuera de alcance inicial

Durante el Sprint 1 quedan fuera del alcance:

- La ejecución de los Test Cases.
- Las pruebas de carga con múltiples usuarios.
- Las pruebas sobre el backend desplegado mediante HTTPS.
- La automatización con Appium.
- La evaluación definitiva de accesibilidad.

Estas actividades se realizarán durante el Sprint 2.

### 1.4 Estrategia

- Pruebas funcionales de caja negra.
- Pruebas negativas de validación.
- Pruebas de navegación y traspaso de información.
- Pruebas básicas de autorización.
- Registro de bugs mediante GitHub Issues con etiqueta `bug`.

### 1.5 Ambiente

- Aplicación Android nativa desarrollada en Java.
- Android Studio.
- Dispositivo físico o emulador con Android 5.0 o superior.
- Cliente HTTP Retrofit sobre OkHttp.
- Gson para serialización.
- Backend Django REST Framework.
- Autenticación JWT mediante SimpleJWT.
- Base de datos MySQL.
- Datos de prueba sin información personal real.

### 1.6 Criterios de entrada

- Requerimientos y criterios de aceptación aprobados.
- Versión identificable en una rama o commit.
- Ambiente iniciado y datos de prueba disponibles.

### 1.7 Criterios de salida del Sprint 1

- Los doce Test Cases deben quedar planificados.
- Cada caso debe tener un responsable.
- Cada caso debe estar vinculado con un requerimiento y una Historia de Usuario.
- La página Testing debe estar publicada en la Wiki.
- La ejecución, los resultados, las evidencias y los bugs se completarán durante el Sprint 2.

### 1.8 Severidad de defectos

| Severidad | Definición |
|---|---|
| Crítica | Impide iniciar la app, acceder o continuar el recorrido principal; o expone datos sensibles |
| Alta | Una función principal falla sin alternativa razonable |
| Media | La función presenta un error con alternativa disponible |
| Baja | Error visual, textual o de usabilidad que no impide operar |

### 1.9 Responsabilidades

Cada integrante diseña y ejecuta dos casos. Quien detecta un defecto crea el Issue; quien implementa la corrección no debería ser la única persona que valide el cierre.

## 2 Plantilla de Test Case

```markdown
### TCXX Título
- Requerimiento e historia:
- Responsable:
- Prioridad:
- Tipo:
- Precondiciones:
- Datos de prueba:
- Pasos:
  1.
  2.
- Resultado esperado:
- Resultado obtenido: Completar al ejecutar
- Estado: No ejecutado / Aprobado / Fallido / Bloqueado
- Evidencia: URL de captura, video o log
- Bug relacionado: #Issue o No aplica
```

## 3 Casos de prueba planificados

### Claudio Nicolas Audicio

#### TC01 Registro exitoso

- **RF/US:** RF01 / US01.
- **Prioridad y tipo:** Alta, funcional positivo.
- **Precondiciones:** El correo no existe.
- **Datos:** nombre válido, correo único, contraseña que cumple la política.
- **Pasos:** abrir Registro; completar los campos; confirmar.
- **Resultado esperado:** se crea la cuenta, se informa el éxito y no se expone la contraseña.

#### TC02 Rechazo de correo duplicado

- **RF/US:** RF01 / US01.
- **Prioridad y tipo:** Alta, funcional negativo.
- **Precondiciones:** Existe una cuenta con el correo de prueba.
- **Pasos:** intentar registrar otra cuenta con el mismo correo.
- **Resultado esperado:** el sistema rechaza la operación, informa el error y mantiene una sola cuenta.

### Francisco Junco

#### TC03 Inicio de sesión válido

- **RF/US:** RF02 / US02.
- **Prioridad y tipo:** Alta, funcional positivo.
- **Precondiciones:** Usuario activo registrado.
- **Pasos:** abrir Inicio de sesión; ingresar credenciales válidas; confirmar.
- **Resultado esperado:** se concede acceso y se abre el dashboard correspondiente al rol.

#### TC04 Inicio de sesión inválido

- **RF/US:** RF02 / US02.
- **Prioridad y tipo:** Alta, funcional negativo.
- **Pasos:** ingresar un correo válido y una contraseña incorrecta; confirmar.
- **Resultado esperado:** se deniega el acceso y se muestra un mensaje genérico sin revelar qué credencial falló.

### Lautaro Ancillotti

#### TC05 Alta de mascota válida

- **RF/US:** RF04 / US04.
- **Prioridad y tipo:** Alta, funcional positivo.
- **Precondiciones:** Cliente autenticado.
- **Datos:** nombre, especie, raza, peso y fecha de nacimiento válidos.
- **Pasos:** abrir Mascotas; elegir nueva mascota; completar; guardar.
- **Resultado esperado:** la mascota se registra asociada al cliente y aparece en su lista.

#### TC06 Validación de datos obligatorios de mascota

- **RF/US:** RF04 / US04.
- **Prioridad y tipo:** Alta, funcional negativo.
- **Precondiciones:** Cliente autenticado.
- **Pasos:** intentar registrar una mascota omitiendo nombre o especie.
- **Resultado esperado:** no se crea el registro y se identifican los campos que deben corregirse.

### Maximiliano Fernandez

#### TC07 Apertura del carnet correcto

- **RF/US:** RF06 / US05.
- **Prioridad y tipo:** Alta, navegación e integración.
- **Precondiciones:** Usuario autenticado con al menos dos mascotas diferenciables.
- **Pasos:** seleccionar una mascota; abrir su carnet.
- **Resultado esperado:** la ruta transfiere el ID seleccionado y el carnet muestra los datos de esa mascota.

#### TC08 Regreso desde carnet a mascotas

- **RF/US:** RF06 / US05.
- **Prioridad y tipo:** Media, navegación.
- **Precondiciones:** Carnet abierto desde Mascotas.
- **Pasos:** utilizar la acción de regresar.
- **Resultado esperado:** vuelve a Mascotas sin error y conserva un estado de navegación coherente.

### Carlos Ferri del Castillo

#### TC09 Envío válido de contacto

- **RF/US:** RF10 / US09.
- **Prioridad y tipo:** Alta, funcional positivo.
- **Datos:** nombre válido, correo válido y mensaje de al menos diez caracteres.
- **Pasos:** abrir Contacto; completar; enviar.
- **Resultado esperado:** el sistema acepta los datos y muestra confirmación visible.

#### TC10 Validación del formulario de contacto

- **RF/US:** RF10 / US09.
- **Prioridad y tipo:** Alta, funcional negativo.
- **Pasos:** ingresar un correo inválido y un mensaje menor al mínimo; enviar.
- **Resultado esperado:** se impide el envío y se muestran mensajes de validación en los campos correspondientes.

### Cesar Ramiro Ruggieri

#### TC11 Restricción de pantalla administrativa

- **RF/US:** RF03 y RF12 / US03 y US11.
- **Prioridad y tipo:** Alta, autorización.
- **Precondiciones:** Usuario autenticado con rol cliente.
- **Pasos:** intentar abrir directamente la ruta de administración de usuarios.
- **Resultado esperado:** se deniega el acceso o se redirige a una pantalla autorizada. Un guard que sólo compruebe autenticación y no rol no satisface el caso.

#### TC12 Consulta de Agenda

- **RF/US:** RF13 / US13.
- **Responsable:** Cesar Ramiro Ruggieri.
- **Prioridad y tipo:** Alta, funcional positivo.
- **Precondiciones:** Usuario autenticado con una mascota que posea un turno futuro o una vacunación con próxima dosis.
- **Datos de prueba:** Turno y próxima dosis con fechas futuras.
- **Pasos:**
  1. Iniciar sesión.
  2. Acceder al panel correspondiente.
  3. Abrir la pantalla Agenda.
  4. Consultar los registros disponibles.
- **Resultado esperado:** se muestran las próximas dosis y los turnos futuros ordenados por fecha. No se muestran registros pertenecientes a otros usuarios.
- **Estado:** No ejecutado.
- **Evidencia:** Se incorporará durante el Sprint 2.

## 4 Registro de ejecuciones

| TC | Fecha | Versión/commit | Resultado obtenido | Estado | Evidencia | Bug |
|---|---|---|---|---|---|---|
| TC01 | | | | No ejecutado | | |
| TC02 | | | | No ejecutado | | |
| TC03 | | | | No ejecutado | | |
| TC04 | | | | No ejecutado | | |
| TC05 | | | | No ejecutado | | |
| TC06 | | | | No ejecutado | | |
| TC07 | | | | No ejecutado | | |
| TC08 | | | | No ejecutado | | |
| TC09 | | | | No ejecutado | | |
| TC10 | | | | No ejecutado | | |
| TC11 | | | | No ejecutado | | |
| TC12 | | | | No ejecutado | | |

## 5 Reporte de bugs

Todo bug debe registrar: título, ambiente, versión o commit, precondiciones, pasos para reproducir, resultado actual, resultado esperado, severidad, evidencia y Test Case relacionado. Vincular el Issue con la US y moverlo a `Testing (QA)` al validar la corrección.
