
# Arquitectura del sistema — EquiManager

## 1. Descripción general

EquiManager utiliza una arquitectura por capas basada en Spring Boot. Esta organización permite separar las responsabilidades del sistema, facilitar el mantenimiento y mejorar la organización del código.

El backend expone una API REST que permite la comunicación con PostgreSQL mediante Spring Data JPA e Hibernate.

## 2. Tecnologías utilizadas

| Tecnología | Función |
|---|---|
| Java 17 | Lenguaje de programación |
| Spring Boot 3.5 | Framework principal |
| Spring Web | Desarrollo de servicios REST |
| Spring Security | Seguridad y control de acceso |
| JWT | Autenticación mediante tokens |
| BCrypt | Cifrado hash de contraseñas |
| Spring Data JPA | Acceso a datos |
| Hibernate | Mapeo objeto-relacional |
| PostgreSQL | Sistema gestor de base de datos |
| Maven | Gestión de dependencias y compilación |
| Swagger / OpenAPI | Documentación de la API |
| Postman | Pruebas de endpoints |

## 3. Estructura del backend

El proyecto está organizado en los siguientes paquetes:

| Paquete | Responsabilidad |
|---|---|
| config | Configuración de seguridad, JWT y OpenAPI |
| controller | Recepción y gestión de solicitudes HTTP |
| dto | Objetos de transferencia de datos |
| exception | Manejo centralizado de excepciones |
| model | Entidades y modelos del sistema |
| repository | Acceso y consultas a la base de datos |
| security | Servicios JWT y utilidades de seguridad |
| service | Lógica de negocio y reglas del sistema |

## 4. Capas de la arquitectura

### 4.1 Controller

Recibe las solicitudes HTTP de los clientes y expone los endpoints REST.

Ejemplos:
- AuthController
- UsuarioController
- CaballoController
- JineteController
- PlanController
- SesionController
- ControlVeterinarioController

### 4.2 Service

Contiene la lógica de negocio, las validaciones y las reglas del sistema.

Ejemplos:
- AuthService
- UsuarioService
- CaballoService
- PlanEntrenamientoService
- SesionEntrenamientoService
- ControlVeterinarioService

### 4.3 Repository

Se encarga de interactuar con PostgreSQL mediante Spring Data JPA.

### 4.4 Model

Representa las entidades principales de EquiManager, como Usuario, Caballo, Jinete, PlanEntrenamiento y SesionEntrenamiento.

### 4.5 DTO

Define los datos que recibe y devuelve la API, evitando exponer directamente las entidades internas.

### 4.6 Security

Gestiona la autenticación JWT, la identificación del usuario autenticado y la autorización según los roles.

## 5. Flujo de funcionamiento

1. El cliente envía una petición HTTP.
2. Spring Security verifica la autenticación y los permisos.
3. El Controller recibe la solicitud.
4. El Service ejecuta la lógica de negocio.
5. El Repository consulta o modifica los datos.
6. PostgreSQL almacena o devuelve la información.
7. El backend entrega una respuesta JSON al cliente.

## 6. Seguridad

EquiManager implementa:

- Autenticación mediante JWT.
- Contraseñas protegidas con BCrypt.
- Autorización basada en roles.
- Control de acceso mediante Spring Security.
- Validación de solicitudes.
- Manejo uniforme de errores HTTP.
- Variables de entorno para la configuración sensible.

## 7. Base de datos

El sistema utiliza PostgreSQL como base de datos relacional.

La conexión se realiza mediante Spring Data JPA e Hibernate.

Las entidades se relacionan mediante claves primarias y foráneas.

## 8. Comunicación de la API

El backend utiliza una API REST que recibe y devuelve información en formato JSON.

La documentación interactiva se encuentra disponible mediante Swagger UI:

`/swagger-ui/index.html`

La especificación OpenAPI se encuentra disponible en:

`/v3/api-docs`

## 9. Ejecución

El proyecto requiere Java 17 o superior y utiliza Maven Wrapper.

Comando para compilar:

`./mvnw clean package`

Comando para ejecutar:

`./mvnw spring-boot:run`

En Windows se utiliza `mvnw.cmd`.

---

**Documentación de arquitectura del sistema EquiManager.**
