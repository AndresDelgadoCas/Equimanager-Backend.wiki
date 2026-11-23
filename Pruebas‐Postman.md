
# Pruebas de API con Postman — EquiManager

## 1. Objetivo

Verificar el funcionamiento de los endpoints REST de EquiManager, comprobando la autenticación, autorización, operaciones CRUD y restricciones de acceso según los roles del sistema.

Las pruebas se realizaron utilizando Postman, sin necesidad de desarrollar una interfaz frontend.

## 2. Entorno de pruebas

| Elemento | Configuración |
|---|---|
| Herramienta | Postman |
| Backend | Spring Boot |
| Base de datos | PostgreSQL 18 |
| Servidor local | http://localhost:8080 |
| Formato de intercambio | JSON |
| Autenticación | JWT Bearer Token |
| Documentación API | Swagger / OpenAPI |

## 3. Pruebas de autenticación

### PR01 — Inicio de sesión del administrador

**Endpoint:** `POST /api/auth/login`

**Datos enviados:**

- Correo: admin@equimanager.com
- Contraseña: credencial temporal de pruebas.

**Resultado:** Inicio de sesión exitoso.

El sistema devuelve:
- Token JWT.
- Tipo de autenticación Bearer.
- Tiempo de expiración de 28.800 segundos.
- Información del usuario autenticado.
- Rol ADMIN.

### PR02 — Consulta del perfil autenticado

**Endpoint:** `GET /api/auth/me`

**Rol:** ADMIN.

**Resultado:** Solicitud exitosa.

Se obtuvo la información del usuario autenticado, incluyendo nombre, apellido, correo y rol.

### PR03 — Consulta de usuarios

**Endpoint:** `GET /api/usuarios`

**Rol:** ADMIN.

**Resultado:** Solicitud exitosa.

Se recuperaron los cinco usuarios registrados en el sistema:
- ADMIN.
- ENTRENADOR.
- VETERINARIO.
- CUIDADOR.
- JINETE.

## 4. Pruebas del rol ENTRENADOR

### PR04 — Acceso restringido a usuarios

**Endpoint:** `GET /api/usuarios`

**Rol:** ENTRENADOR.

**Resultado:** 403 Forbidden.

El sistema impide que el entrenador consulte el módulo administrativo de usuarios.

### PR05 — Consulta de planes de entrenamiento

**Endpoint:** `GET /api/planes`

**Rol:** ENTRENADOR.

**Resultado:** Solicitud exitosa.

Se recuperaron tres planes de entrenamiento:
- Iniciación a la equitación.
- Salto avanzado.
- Doma clásica nivel 2.

### PR06 — Consulta de sesiones

**Endpoint:** `GET /api/sesiones`

**Rol:** ENTRENADOR.

**Resultado:** Solicitud exitosa.

Se consultaron las sesiones de entrenamiento asociadas a los planes registrados.

### PR07 — Registro de una sesión

**Endpoint:** `POST /api/sesiones`

**Rol:** ENTRENADOR.

**Resultado:** Registro creado correctamente.

Se registró una sesión de entrenamiento con:
- Plan: Iniciación a la equitación.
- Caballo: Luna.
- Jinete: Valeria Rojas.
- Duración: 45 minutos.
- Desempeño: 5.

### PR08 — Verificación de persistencia de sesiones

**Endpoint:** `GET /api/sesiones`

**Rol:** ENTRENADOR.

**Resultado:** Solicitud exitosa.

Se comprobó que los nuevos registros, identificados con los ID 11 y 12, aparecían en la consulta posterior.

### PR09 — Consulta de controles veterinarios

**Endpoint:** `GET /api/controles-veterinarios`

**Rol:** ENTRENADOR.

**Resultado:** Solicitud exitosa.

El entrenador pudo consultar los controles veterinarios de los caballos.

### PR10 — Restricción para registrar controles veterinarios

**Endpoint:** `POST /api/controles-veterinarios`

**Rol:** ENTRENADOR.

**Resultado:** 403 Forbidden.

El backend rechazó la operación porque el entrenador no tiene permisos para registrar controles veterinarios.

## 5. Pruebas del rol VETERINARIO

### PR11 — Registro de control veterinario

**Endpoint:** `POST /api/controles-veterinarios`

**Rol:** VETERINARIO.

**Resultado:** Registro creado correctamente.

Se registró un control veterinario con la siguiente información:
- Caballo: Centella.
- Veterinaria responsable: Andrea Torres.
- Tipo: REVISION.
- Diagnóstico: Revisión general de salud.
- Tratamiento: Control preventivo.
- Próximo control: 22 de febrero de 2027.

El sistema asignó automáticamente a Andrea Torres como responsable del control.

## 6. Resumen de pruebas ejecutadas

| Código | Funcionalidad | Resultado |
|---|---|---|
| PR01 | Login ADMIN | Exitoso |
| PR02 | Consultar perfil ADMIN | Exitoso |
| PR03 | Consultar usuarios ADMIN | Exitoso |
| PR04 | Consultar usuarios ENTRENADOR | 403 |
| PR05 | Consultar planes ENTRENADOR | Exitoso |
| PR06 | Consultar sesiones ENTRENADOR | Exitoso |
| PR07 | Registrar sesión ENTRENADOR | Exitoso |
| PR08 | Verificar persistencia | Exitoso |
| PR09 | Consultar controles ENTRENADOR | Exitoso |
| PR10 | Registrar controles ENTRENADOR | 403 |
| PR11 | Registrar control VETERINARIO | Exitoso |

## 7. Conclusiones

Las pruebas realizadas permitieron comprobar:

- El funcionamiento del inicio de sesión.
- La generación y validación de tokens JWT.
- La consulta de información desde PostgreSQL.
- La ejecución de operaciones de registro.
- La persistencia de los registros creados.
- El control de acceso según los roles.
- La restricción de operaciones no autorizadas.

Las pruebas demostraron que el backend responde correctamente a las solicitudes verificadas y aplica las restricciones de seguridad correspondientes.

**Nota:** Esta documentación registra las pruebas ejecutadas durante la validación local. No representa una certificación de que todos los endpoints hayan sido sometidos a pruebas automatizadas.

---

**Documentación de pruebas de API de EquiManager.**
