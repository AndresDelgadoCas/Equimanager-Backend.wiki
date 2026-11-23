
# Roles y permisos — EquiManager

## 1. Introducción

EquiManager implementa un sistema de autenticación y autorización basado en roles (RBAC), utilizando Spring Security y JSON Web Tokens (JWT).

Cada usuario tiene asignado un rol que determina los módulos y operaciones a los que puede acceder.

El control de permisos se encuentra centralizado en la clase `SecurityConfig.java`.

## 2. Roles del sistema

| Rol | Descripción |
|---|---|
| ADMIN | Administra los usuarios, roles y módulos del sistema. |
| ENTRENADOR | Gestiona planes y sesiones de entrenamiento, consulta información de caballos y controles veterinarios. |
| VETERINARIO | Gestiona controles veterinarios y actualiza el estado de salud de los caballos. |
| CUIDADOR | Gestiona alimentación y actividades, y consulta información necesaria para el cuidado de los caballos. |
| JINETE | Consulta su perfil, sus planes de entrenamiento, sesiones y actividades asignadas. |

## 3. Matriz de permisos

La siguiente tabla presenta los permisos configurados en Spring Security.

| Módulo | ADMIN | ENTRENADOR | VETERINARIO | CUIDADOR | JINETE |
|---|:---:|:---:|:---:|:---:|:---:|
| Autenticación (login) | Sí | Sí | Sí | Sí | Sí |
| Perfil y contraseña propia | Sí | Sí | Sí | Sí | Sí |
| Usuarios y roles | CRUD | No | No | No | No |
| Consultar caballos | Sí | Sí | Sí | Sí | Sí |
| Gestionar caballos | CRUD | No | No | No | No |
| Cambiar estado del caballo | Sí | No | Sí | No | No |
| Consultar jinetes | Sí | Sí | No | Sí | No |
| Gestionar jinetes | CRUD | No | No | No | No |
| Consultar planes | Sí | Sí | No | No | Solo propios |
| Gestionar planes | CRUD | Sí | No | No | No |
| Consultar sesiones | Sí | Sí | No | No | Solo propias |
| Gestionar sesiones | CRUD | Sí | No | No | No |
| Consultar controles veterinarios | Sí | Sí | Sí | Sí | No |
| Gestionar controles veterinarios | CRUD | No | CRUD | No | No |
| Consultar alimentación | Sí | Sí | Sí | Sí | No |
| Gestionar alimentación | CRUD | No | No | CRUD | No |
| Consultar actividades | Sí | Sí | Sí | Sí | Solo propias |
| Gestionar actividades | CRUD | Sí | No | CRUD | No |
| Consultar estadísticas | Sí | Sí | Sí | Sí | No |

**CRUD:** crear, consultar, actualizar y eliminar.

Nota: La consulta de datos propios del jinete se filtra adicionalmente en los servicios del backend. No basta con tener permiso para acceder a una ruta: también se verifica qué información puede consultar.

## 4. Detalle de permisos por rol

### 4.1 Administrador (ADMIN)

Tiene acceso administrativo a todos los módulos.

Puede:
- Gestionar usuarios y roles.
- Registrar y administrar caballos y jinetes.
- Crear y administrar planes y sesiones.
- Gestionar controles veterinarios.
- Administrar alimentación y actividades.
- Consultar estadísticas.

### 4.2 Entrenador (ENTRENADOR)

Puede:
- Consultar caballos y jinetes.
- Consultar controles veterinarios.
- Consultar y gestionar planes de entrenamiento.
- Consultar y registrar sesiones.
- Consultar alimentación.
- Consultar y gestionar actividades.
- Consultar estadísticas.

No puede administrar usuarios ni registrar controles veterinarios.

### 4.3 Veterinario (VETERINARIO)

Puede:
- Consultar caballos.
- Cambiar el estado de los caballos.
- Consultar controles veterinarios.
- Registrar, consultar, actualizar y eliminar controles veterinarios.
- Consultar alimentación.
- Consultar estadísticas.

No puede administrar usuarios ni planes de entrenamiento.

### 4.4 Cuidador (CUIDADOR)

Puede:
- Consultar caballos y jinetes.
- Consultar controles veterinarios.
- Consultar y gestionar alimentación.
- Consultar y gestionar actividades.
- Consultar estadísticas.

No puede administrar usuarios, planes ni sesiones de entrenamiento.

### 4.5 Jinete (JINETE)

Puede:
- Consultar su propio perfil.
- Consultar sus planes de entrenamiento.
- Consultar sus sesiones.
- Consultar sus actividades asignadas.
- Consultar caballos.

No puede acceder a la administración de usuarios ni modificar los módulos administrativos.

## 5. Autenticación mediante JWT

El proceso de autenticación funciona de la siguiente manera:

1. El usuario envía su correo y contraseña al endpoint `POST /api/auth/login`.
2. El backend valida las credenciales utilizando BCrypt.
3. Si las credenciales son correctas, se genera un token JWT firmado.
4. El cliente recibe el token y lo utiliza en las siguientes solicitudes.
5. El token se envía mediante el encabezado HTTP `Authorization: Bearer`.
6. Spring Security valida el token y determina el usuario y su rol.
7. El backend consulta el estado y rol actual del usuario en la base de datos antes de autorizar el acceso.

La duración predeterminada del token es de 8 horas.

## 6. Códigos de respuesta de seguridad

| Código HTTP | Significado |
|---|---|
| 200 OK | Solicitud procesada correctamente. |
| 201 Created | Registro creado correctamente. |
| 400 Bad Request | Datos enviados incorrectos o inválidos. |
| 401 Unauthorized | No existe autenticación válida o el token es inválido o expiró. |
| 403 Forbidden | El usuario está autenticado, pero su rol no tiene permiso para realizar la operación. |
| 404 Not Found | El recurso solicitado no existe. |
| 409 Conflict | Existe un conflicto con los datos o registros relacionados. |

## 7. Configuración de seguridad

El control de acceso se implementa mediante:

- `SecurityConfig.java`: centraliza las reglas de autorización.
- `JwtService.java`: genera y gestiona los tokens JWT.
- `JwtUsuarioConverter.java`: convierte los datos del token en la autenticación de Spring Security.
- `RestSecurityHandlers.java`: gestiona las respuestas de autenticación y acceso denegado.
- `UsuarioActual.java`: representa al usuario autenticado.

La aplicación utiliza una política de sesión sin estado (STATELESS), por lo que las solicitudes protegidas deben enviar el token correspondiente.

## 8. Verificación de permisos

Los permisos fueron comprobados mediante Postman.

Pruebas realizadas:

| Prueba | Resultado |
|---|---|
| Inicio de sesión como ADMIN | 200 OK |
| Consulta de usuarios como ADMIN | 200 OK |
| Consulta de usuarios como ENTRENADOR | 403 Forbidden |
| Consulta de planes como ENTRENADOR | 200 OK |
| Consulta de sesiones como ENTRENADOR | 200 OK |
| Registro de sesiones como ENTRENADOR | Registro creado |
| Consulta veterinaria como ENTRENADOR | 200 OK |
| Creación de control veterinario como ENTRENADOR | 403 Forbidden |
| Creación de control veterinario como VETERINARIO | Registro creado |

Las pruebas documentadas corresponden a las operaciones ejecutadas durante la validación del proyecto.

---

**Documentación de roles y permisos de EquiManager.**
