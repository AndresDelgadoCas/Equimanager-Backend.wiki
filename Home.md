
# 🐴 EquiManager

## Descripción del proyecto

EquiManager es un sistema web interno para la gestión de un centro ecuestre. Su objetivo es centralizar la administración de caballos, jinetes, entrenamientos, controles veterinarios, alimentación y actividades.

El sistema cuenta con cinco roles de usuario: Administrador, Entrenador, Veterinario, Cuidador y Jinete.

## Objetivo general

Desarrollar una solución tecnológica que permita gestionar eficientemente las operaciones de un centro ecuestre, garantizando la seguridad de la información y el acceso según los permisos de cada usuario.

## Tecnologías utilizadas

- Java 17+
- Spring Boot 3.5
- Spring Security
- JWT (autenticación y autorización)
- Spring Data JPA / Hibernate
- PostgreSQL
- Maven
- Swagger / OpenAPI
- Postman

## Roles del sistema

| Rol | Responsabilidad |
|---|---|
| ADMIN | Administración de usuarios y módulos |
| ENTRENADOR | Gestión de planes y sesiones de entrenamiento |
| VETERINARIO | Controles de salud y estado de los caballos |
| CUIDADOR | Alimentación y actividades diarias |
| JINETE | Consulta de sus planes, sesiones y actividades |

## Módulos principales

1. Autenticación y seguridad.
2. Gestión de usuarios y roles.
3. Gestión de caballos.
4. Gestión de jinetes.
5. Planes de entrenamiento.
6. Sesiones de entrenamiento.
7. Controles veterinarios.
8. Alimentación.
9. Actividades.
10. Estadísticas.

## Arquitectura

El backend utiliza una arquitectura por capas:

- **Controller:** recibe las solicitudes HTTP.
- **Service:** implementa la lógica del negocio.
- **Repository:** realiza el acceso a PostgreSQL.
- **Model:** representa las entidades.
- **DTO:** estructura los datos de entrada y salida.
- **Security:** gestiona la autenticación y los permisos.

## Documentación del proyecto

- [Requerimientos funcionales](Requerimientos-funcionales)
- [Requerimientos no funcionales](Requerimientos-no-funcionales)
- [Historias de usuario](Historias-de-usuario)
- [Arquitectura del sistema](Arquitectura)
- [Roles y permisos](Roles-y-permisos)
- [Documentación de la API](Documentacion-API)
- [Pruebas con Postman](Pruebas-Postman)
- [Despliegue](Despliegue)

## Estado del proyecto

- Base de datos PostgreSQL: estructura y datos de prueba comprobados.
- Backend: implementado y compilado correctamente.
- API REST: endpoints probados localmente con Postman.
- Seguridad: autenticación JWT y permisos por roles comprobados.
- Frontend: fuera del alcance de esta entrega.
- Despliegue: pendiente.

---
**Proyecto académico EquiManager.**
